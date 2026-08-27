# Go in production

Verified 2026-08-26.

## Contents

- Logging
- Tracing
- Sentry
- Metrics and health
- Config and secrets
- Containerization
- Deployment
- Runtime tuning
- CI, and the minutes problem

## Logging

**`log/slog` with `NewJSONHandler`, no exceptions.**

The zap/zerolog performance argument is dead for this workload. Those libraries win
microbenchmarks on zero-allocation encoding; a client service logging a few hundred lines a
second spends orders of magnitude more time in the DB round-trip. What you get instead: zero
dependency, zero handoff cost, and — the actual argument — **every library in the ecosystem now
targets `slog.Handler`**, so Sentry, OTel, and test capture all plug into one interface. There
is no equivalent convergence around zap.

Deviate only for a hot path emitting >50k structured events/sec where you've profiled the
encoder as a real cost. Even then keep the slog API at call sites and swap the handler.

```go
lvl := new(slog.LevelVar)          // runtime-adjustable
opts := &slog.HandlerOptions{
    Level:     lvl,
    AddSource: cfg.Env != "production",   // a per-record runtime lookup you rarely read
}
var h slog.Handler = slog.NewJSONHandler(os.Stdout, opts)
h = slog.NewMultiHandler(h, sentryHandler)   // stdlib fan-out, Go 1.26+

l := slog.New(h).With("service", cfg.ServiceName, "version", cfg.Version, "env", cfg.Env)
slog.SetDefault(l)   // so log.Printf from dependencies is captured too
```

Two things people get wrong: `AddSource: true` in production costs a `runtime.CallersFrames`
lookup per record that you rarely read (Sentry already has the stack), and forgetting
`slog.SetDefault` means every `log.Printf` inside a dependency escapes your JSON stream as
unstructured noise.

**Request-scoped loggers** go in the context, not a global or a struct field. The middleware
shape that matters correlates with the trace — **without these two fields, logs and traces are
separate products you pay for twice and can't join:**

```go
if sc := trace.SpanContextFromContext(r.Context()); sc.IsValid() {
    l = l.With("trace_id", sc.TraceID().String(), "span_id", sc.SpanID().String())
}
```

Use `LogAttrs` on hot paths — it's the allocation-free variant that skips `...any` boxing. **Log
the route pattern, never the raw path**: raw paths blow up log-index cardinality and make "which
endpoint is slow" unanswerable. `slog.Group` namespaces related fields so a backend can facet
without 40 top-level keys.

**Redaction via `LogValuer` is the highest-value slog feature and almost nobody uses it.** It
makes leaking a secret require _deleting_ code rather than remembering to add code:

```go
type Token string
func (Token) LogValue() slog.Value { return slog.StringValue("[REDACTED]") }

// Whole-struct control: logging a User can never emit Password.
func (u User) LogValue() slog.Value {
    return slog.GroupValue(slog.String("id", u.ID), slog.String("email", maskEmail(u.Email)))
}
```

**Don't log in library code.** Packages below the handler layer return errors; they don't log. A
repository that logs has no request context (so its lines are uncorrelated orphans), has decided
severity on the caller's behalf, and guarantees double-reporting when the caller also logs the
returned error. The one exception is genuinely unactionable background noise — and then take a
`*slog.Logger` as a constructor dependency, never reach for `slog.Default()` inside a library.

## Tracing

**Traces only, via `otelhttp` + `otelpgx`, OTLP-exported. Skip OTel metrics and skip OTel logs.**

Traces pay for themselves immediately and need almost no code — two wrapper calls give you a
per-request waterfall with DB spans, which answers "why is this endpoint slow," the question
clients actually ask. OTel _metrics_ duplicate what Prometheus gives you more simply. OTel
_logs_ are still Beta with a pre-1.0 bridge, so you'd adopt an unstable dependency to replace
JSON-on-stdout, which already works.

The whole instrumentation budget is about 25 lines: a `TracerProvider` with a batcher, a
resource carrying service name/version/environment, `ParentBased(TraceIDRatioBased(0.1))`
sampling, W3C `TraceContext` propagation (required for frontend→backend joins), then
`otelhttp.NewHandler` on the mux, `otelpgx.NewTracer()` on the pool config, and
`otelhttp.NewTransport` on outbound clients.

**Configure the exporter through standard `OTEL_*` env vars, never in code** — the same binary
then points at Grafana in prod, a local Jaeger in dev, and nothing at all on a client's box.

**Ceremony to refuse:** hand-written spans on every internal function, a self-hosted Collector
for a single service, custom metrics via the OTel metrics API, per-span attribute taxonomies
nobody will query. Add manual spans only around a specific slow thing you're investigating, then
usually delete them.

**Where to send it:** Grafana Cloud's free tier is the house default — 10k active series, 50 GB
traces, 3 users, 14-day retention, which is far more than a client CRUD app produces and the
retention limit is fine because nobody debugs a three-week-old trace. If log volume is the
constraint instead, Axiom's free ingest allowance is an order of magnitude more generous.

## Sentry

`sentry-go` is **still pre-1.0 and the API has churned meaningfully** across recent releases —
pin the version and read the changelog on upgrade. Notably: the OTel span processor was replaced
by an OTLP trace exporter, and the client options controlling logs and metrics were removed in
favour of a `DataCollection` config.

```go
sentry.Init(sentry.ClientOptions{
    Dsn:              os.Getenv("SENTRY_DSN"),   // empty DSN is a no-op, so dev needs no branch
    Environment:      cfg.Env,
    Release:          cfg.Version,               // the git SHA you tagged the build with
    EnableTracing:    true,
    TracesSampleRate: 0.1,
})
defer sentry.Flush(2 * time.Second)   // non-negotiable: the SDK is async
```

`Release` is the field people skip and then regret. Set it to the commit SHA, pass the same SHA
as a build arg into the Docker build, and Sentry can tell you which deploy introduced a
regression. Without it, every error is undated.

⚠️ **`Repanic: true` is mandatory** on the HTTP middleware whenever you have any other recovery
middleware or use `otelhttp`. With the default `false`, Sentry swallows the panic after
capturing it, so your outer middleware never sees it — the span is never ended, the request
logger's deferred line never fires, and the client gets a bare connection close instead of a 500. Set it true and have exactly **one** outermost recovery handler that writes the 500.

**The triple-reporting rule — exactly one component reports each error to Sentry, and it's the
HTTP edge.** Capture there, log there, and include the event ID in the log line so the two join:

```go
eventID := sentry.GetHubFromContext(r.Context()).CaptureException(err)
L(r.Context()).Error("request failed", "error", err, "sentry_event_id", string(*eventID))
```

Then configure the slog integration to send Warn/Error as **Sentry Logs** and let
`CaptureException` be the only source of **Issues**. Same event, two products, no duplication.

**Default division of labour: errors to Sentry, traces to Grafana, logs to stdout.** Three
tools, three jobs, no overlap. Add Sentry's OTLP trace exporter only when a client is paying for
the trace-to-issue linkage.

## Metrics and health

**Prometheus client, RED metrics, four metrics total:** a request counter, a duration histogram,
an in-flight gauge — labelled by **route pattern and status only** — plus whatever
`promhttp.Handler()` gives you free (goroutines, heap, GC pause), which covers the USE side for
a single-process service.

Use **native histograms** (`NativeHistogramBucketFactor`) rather than hand-picked buckets; you
stop guessing at latency ranges and the series count collapses. Label cardinality is the only
way to hurt yourself — never label with user ID, request ID, or raw path.

**`/healthz` vs `/readyz` is real and routinely botched:**

- **Liveness (`/healthz`): "is this process wedged?" — no dependency checks.** Answering slow
  or false here gets you restarted, which never fixes a DB outage.
- **Readiness (`/readyz`): "should traffic come to me right now?"** — dependencies, short
  timeout, plus a `shuttingDown` flag set on SIGTERM.

⚠️ **The failure mode to warn about: a DB check in `/healthz`.** When the database blips, every
replica fails liveness, every replica gets killed, and you've converted a recoverable dependency
outage into a full outage with a thundering-herd restart on recovery.

Only ECS and Kubernetes distinguish the two probes. Heroku, DO App Platform, and Fly give you a
single check — point it at `/readyz`. Flipping `shuttingDown` on SIGTERM _before_ you stop
accepting connections is what gives zero-downtime deploys on all four.

## Config and secrets

**Environment variables only, parsed into one struct, validated at boot, process exits on
invalid config.** `PORT` from the environment is not optional — Heroku and DO assign it
dynamically.

**Why env-only:** it's the one interface all deploy targets share. This is the answer to "how do
I avoid three code paths for EC2/Heroku/DO" — **you don't branch in Go at all.** The application
only ever reads `os.Getenv`; platform differences live entirely in how the environment gets
_populated_.

| Target          | How env is populated                          |
| --------------- | --------------------------------------------- |
| Heroku          | `heroku config:set` — native                  |
| DO App Platform | app spec `envs:` with `type: SECRET` — native |
| Fly             | `fly secrets set` — native                    |
| EC2 + Docker    | **the only one that needs work**              |

For EC2: secrets live in **SSM Parameter Store** as `SecureString` (standard parameters are
free), and a small wrapper materialises them into the environment at container start —
`ExecStartPre` fetching to a file, `EnvironmentFile` loading it. **Keeping the AWS SDK out of
the binary is what makes the same image run unchanged on Heroku and Fly.** Secrets Manager's
only real advantage is managed rotation for RDS credentials; use it for that case and SSM for
everything else.

Non-negotiables regardless: `.env` gitignored from commit one, a committed `.env.example`
listing every key, `gitleaks` in CI, rotation on developer offboarding.

## Containerization

```dockerfile
# syntax=docker/dockerfile:1
ARG GO_VERSION=1.27

FROM golang:${GO_VERSION} AS build
WORKDIR /src
ENV CGO_ENABLED=0 GOFLAGS=-trimpath

COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .

ARG VERSION=dev
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go build -ldflags="-s -w -X main.version=${VERSION}" -o /out/app ./cmd/api

FROM gcr.io/distroless/static-debian13:nonroot
COPY --from=build /out/app /app
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app"]
```

**Base image:** distroless static is the default — no shell, no package manager, ~2 MB, and it
_does_ ship CA certificates, `/etc/passwd`, and tzdata, which is exactly the set `scratch` is
missing. Pin to a maintained tag (`latest`, `nonroot`, `debug`, `debug-nonroot`); others are
deprecated and no longer updated. Alpine only when you genuinely need a shell in the container.

**`CGO_ENABLED=0` implications, where the real gotchas live:**

- **DNS** uses Go's pure-Go resolver, which reads `/etc/resolv.conf` but **ignores nsswitch.conf
  and does no mDNS or NSS plugins**. It's why a service that works locally can fail to resolve a
  `.local` or LDAP-backed hostname inside a container.
- **TLS** needs a CA bundle at a known path — distroless/static has it, `scratch` doesn't.
- **tzdata**: without it, `time.LoadLocation` fails. distroless includes zoneinfo, but
  **`import _ "time/tzdata"` embeds the database in the binary (~450 KB)** and stops you caring
  about the base image. Do this if the service does any timezone-aware scheduling.

**Size target 15–30 MB.** Over 50 MB means something large got vendored — usually a cloud SDK.
`-ldflags="-s -w"` strips DWARF and **does not** break Go stack traces, which live in pclntab.

## Deployment

**The existing house pattern** — ECR plus a single EC2 Graviton box running Caddy, driven by
`aws ssm send-command` rather than SSH, with secrets in Parameter Store — is coherent, secure
(no open port 22), and used unanimously across the current repos. **Don't rewrite working
deployments to match a recommendation.**

**For a new small client app, DO App Platform deploying the same Dockerfile is the better
default:** $5–12/mo, git-push deploys, managed TLS, managed Postgres in the same VPC, and —
decisively for an agency — a client can be handed the account and understand the bill. It reads
as a hosting invoice, not an AWS statement. Because it's the same container, it isn't lock-in.

The others, by when they're actually right: **Fly** for multi-region proximity, persistent local
disk, or the cheapest credible always-on host for a demo environment. **Heroku** when the client
already lives there — and note its Go buildpack is genuinely still maintained with a modern CNB
generation, so don't avoid it on a stale-support belief. **EC2** when the client has an existing
AWS estate or VPC-private requirements — and there, **use systemd running `docker run`, not
Compose, for a single service**: you get `Restart=always`, journald capture, `ExecStartPre` for
secrets, and boot ordering, where Compose adds a YAML file and a daemon for no benefit at n=1.

**Migration triggers, so the decision isn't vibes:** more than ~2 always-on instances behind a
load balancer → App Platform's scalable tier, then ECS · health-gated rollback the platform
can't do → ECS · VPC-private networking to resources you don't control → EC2/ECS · hosting past
~$150/mo on a PaaS → EC2 arithmetic starts winning, _if_ someone is paid to maintain it.

## Runtime tuning

⚠️ **`GOMAXPROCS` is solved — delete `automaxprocs`.** Since Go 1.25 the runtime reads the
cgroup CPU bandwidth limit and **updates it periodically as the limit changes**. That's strictly
better than `automaxprocs`, which reads the quota once at init and rounds down, so a 1.5-CPU
limit becomes `GOMAXPROCS=1` forever. The library's README carries no obsolescence notice, so
people keep adding it out of habit. On Go 1.25+, remove it.

The caveat that matters on Kubernetes: the runtime uses the CPU **limit**, not the request. A
pod with a request and no limit gets the host's core count, which on a 64-core node is a
scheduler-contention disaster. Always set a limit.

**`GOMEMLIMIT` is still manual and still worth setting — 85–90% of the container limit.** Go's
GC targets a heap ratio with no idea a hard ceiling exists, so under a burst it grows past the
cgroup limit and gets OOM-killed — **a crash with no stack trace and no Sentry event, the single
most confusing production failure mode in Go.** `GOMEMLIMIT` is a _soft_ limit: as the heap
approaches it the GC runs harder and, worst case, thrashes rather than dying. **Slow is
debuggable; SIGKILL is not.** The headroom covers goroutine stacks and runtime structures, which
sit outside the heap accounting.

**Beyond that, don't tune the GC.** Green Tea is on by default since Go 1.26 and claims 10–40%
less GC overhead; you get it free by building with a current Go. Don't touch `GOGC` without a
profile.

## CI, and the minutes problem

**Where the minutes actually go, cheapest fix first:**

1. **`concurrency` with `cancel-in-progress`.** A developer force-pushing five times to a PR
   currently pays for five full runs. Usually a 30–40% reduction for one paragraph of YAML, and
   **the first thing to check in any repo that's over budget.**
2. **`timeout-minutes` on every job.** The default is 360. One hung integration test eats six
   hours — a fifth of a monthly allowance in a single run.
3. **No matrix.** A 3-Go × 2-OS matrix is 6x the cost for a service that runs one Go version in
   one container. **Matrix testing is for libraries, not client services.** Most common source
   of accidental spend.
4. **`-race` on main only.** Roughly 2–10x slower; on PRs it taxes every push, on main it still
   catches the regression before deploy.
5. **`paths-ignore`** for markdown and docs.
6. **Docker build is the priciest remaining step.** `cache-from/to: type=gha` helps, but the
   cache is 10 GB per repo and evicts LRU. **If image builds dominate, build on the deploy
   target instead** — DO App Platform, Heroku, and Fly all build server-side from source at no
   Actions cost. That sidesteps the problem entirely and is a genuine second argument for the
   PaaS default above.

**Move to a pre-push hook or Makefile target:** `gofmt`, `go vet`, `golangci-lint`, unit tests.
Seconds on a laptop, billed minutes in CI. Keep in CI only what must gate the merge.

**If still over budget:** a self-hosted runner on a cheap droplet gives unlimited minutes for
private repos. ⚠️ **Never attach a self-hosted runner to a public repo** — forked PRs execute
arbitrary code on it.

Current action versions matter: `golangci-lint-action` v9 **requires golangci-lint v2**, and
`setup-go` v7 has **caching enabled by default** (drop any explicit `cache: true`). Use
`go-version-file: go.mod` as the single source of truth.
