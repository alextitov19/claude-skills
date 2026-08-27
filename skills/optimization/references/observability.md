# Observability for performance

You cannot optimize what you cannot see, and debugging "the app feels slow" on a deployed client app
means there is no local repro. Verified 2026-08-26.

**The typical starting position:** Sentry error reporting is wired up, but **Sentry
_performance_ sampling is live in only six — all Django**. Every Go service is errors-only (one sets
`TracesSampleRate: 0.0` explicitly). There is one OpenTelemetry service in the whole estate, whose
own docstring calls itself a template to "fan out 1:1" — it never was. **Slow-query logging has
never been enabled anywhere.**

## Contents

- The headline: OTel libraries, Sentry backend
- Layer 1: the wide log line
- Layer 2: sampled traces
- The OTel verdict
- Where to send it, on real pricing
- Frontend RUM
- Database visibility
- Alerting without noise
- What to skip

## The headline: OTel libraries, Sentry backend

**Sentry now accepts direct OTLP ingestion (open beta).** You can instrument with vendor-neutral
OpenTelemetry libraries — `otelchi`, `otelhttp`, `otelpgx` — and point the exporter at Sentry with
two environment variables. **No Sentry-specific instrumentation code in the service at all.**

That dissolves the usual OTel-versus-Sentry tradeoff: zero vendor lock-in in the code, a backend
already paid for, and failover to Grafana Cloud's free tier by changing one env var.

```bash
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="https://o<orgId>.ingest.sentry.io/api/<projectId>/integration/otlp/v1/traces"
OTEL_EXPORTER_OTLP_TRACES_HEADERS="x-sentry-auth=sentry sentry_key=<public-key>"
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

⚠️ **Beta limitations:** span events are **dropped entirely**; span links and array attributes are
ingested but not searchable or aggregatable. **Sentry does not accept OTLP metrics** at all. If the
beta disappoints, the fallback is `getsentry/sentry-go/otel`, which bridges OTel spans through the
Sentry SDK instead.

## Layer 1: the wide log line

**Do this first.** Most advice jumps straight to tracing, which is wrong at this scale — tracing at
100% is what costs money, and **head sampling cannot know in advance which request was going to be
slow.** So the layer that answers "was this endpoint slow last Tuesday at 3pm" must be unsampled,
and that's logs, which are already free on Heroku and DO.

`log/slog` alone gets you a duration and nothing else. What closes the gap is an **in-context stats
accumulator** — a struct on the request context that middleware and the DB layer both write to,
emitted as one wide line per request.

```go
type Stats struct {
	DBNanos   atomic.Int64
	DBQueries atomic.Int64
	ExtNanos  atomic.Int64
	ExtCalls  atomic.Int64
}

func RecordDB(ctx context.Context, d time.Duration) {
	if s := FromContext(ctx); s != nil {
		s.DBNanos.Add(int64(d))
		s.DBQueries.Add(1)
	}
}
```

Emitted in middleware:

```go
attrs := []slog.Attr{
	slog.String("route", chi.RouteContext(ctx).RoutePattern()), // PATTERN, never the URL
	slog.Int("status", ww.Status()),
	slog.Int64("dur_ms", dur.Milliseconds()),
	slog.Int64("db_ms", dbNanos/1e6),
	slog.Int64("db_queries", st.DBQueries.Load()),
	slog.Int64("ext_ms", extNanos/1e6),
	// The residual is YOUR code — the number that decides whether to fix the query or the handler.
	slog.Int64("app_ms", (int64(dur)-dbNanos-extNanos)/1e6),
}
if sc := trace.SpanContextFromContext(ctx); sc.IsValid() {
	attrs = append(attrs, slog.String("trace_id", sc.TraceID().String()))
}
```

**Why this shape:** `dur_ms = db_ms + ext_ms + app_ms` is a **complete decomposition of where the
wall clock went.** Six months later, grepping a log export answers "why is this endpoint slow"
without a redeploy — database, vendor API, or your own code. And **`db_queries` makes N+1
self-diagnosing**: a request doing 340 queries needs no further investigation. That's the majority
of real production slowness, and none of it needs a tracing backend.

⚠️ **Log the chi route _pattern_, not the URL.** `/users/{id}`, never `/users/9183` — the raw URL
destroys aggregation. Put a build SHA on every line too, so "did this get slower after the deploy"
is answerable.

**What logs genuinely cannot do:** name _which_ query was slow and show its SQL · show concurrency
structure (five queries in parallel versus serial — summed `db_ms` exceeding `dur_ms` looks like a
bug) · say anything about a request that didn't finish. That's a real gap, and it's exactly what a
10% trace sample covers: **you don't need every slow request traced, you need _a_ slow request
traced.**

## Layer 2: sampled traces

Roughly 60 lines of setup and four wiring lines:

```go
r.Use(otelchi.Middleware("acme-api", otelchi.WithChiRoutes(r)))

cfg.ConnConfig.Tracer = otelpgx.NewTracer(
	otelpgx.WithTrimSQLInSpanName(),    // span name "SELECT", not the whole statement
	otelpgx.WithDisableAcquireTracer(), // kills a span per pool acquire — big saving
)

httpClient := &http.Client{Transport: otelhttp.NewTransport(http.DefaultTransport)}
```

⚠️ **`WithIncludeQueryParameters` is off by default and should stay off** — it puts query arguments
into span attributes, which on a client app means customer data leaving the building.

⚠️ **The shutdown func must be called and given a few seconds**, or the last batch is lost.

**Overhead is not the concern.** Sub-millisecond per request at 10% sampling — the sampler decides
before span creation. The binary grows 8–15MB. **The real cost is maintenance**: contrib modules are
pre-1.0 and ship weekly. ⚠️ **Pin versions across all repos and bump deliberately in a batch**, not
per-Dependabot-PR — Actions minutes are a real budget here.

## The OTel verdict

**Adopt the API and instrumentation libraries. Reject the operational apparatus.**

**Adopt** — `otelchi`, `otelhttp`, `otelpgx`, the trace SDK, OTLP export. The instrumentation is
code you don't write, and backend portability is one env var.

**Reject:**

- ⚠️ **The Collector.** A separate deployed process per app, or a shared one you now operate. Export
  direct from the SDK.
- ⚠️ **OTel metrics.** Sentry won't accept them anyway, and **metrics are where cardinality
  bankruptcy lives** — one careless `user_id` label and the bill explodes. The wide log line gives
  you aggregate timings without a TSDB.
- **OTel logs in Go** — still Beta. Plain `slog` to stdout is free and already works.
- **OTel profiling** — doesn't exist for Go. Use `net/http/pprof` behind a tunnel (`go.md`).

The "enterprise machinery" worry is right about the Collector and the metrics stack, and wrong about
the tracing libraries.

## Where to send it, on real pricing

**THE PICK: Sentry Team, $26/month, one org, all 20 apps.**

⚠️ **The structural fact that decides it: Sentry quotas are org-level and pooled across projects.**
One organisation, 20 projects, one bill — **$1.30 per client app per month.** Nothing else here is
cheaper in practice once you account for 20 projects.

Also: errors and traces in one system means **an error links to the trace that produced it**, which
is the most valuable join in debugging and is free only if both live in one place. And the Insights
modules — Queries, Outbound API Requests, Caches, Queues — light up from standard OTel spans.

⚠️ **The free tier is a trap for you specifically:** 5,000 errors/month across 20 client apps will be
blown by one bad deploy on one app, and then **every** app stops reporting. $26 removes that
shared-fate failure.

**The span budget, honestly.** 5M spans included; ~8 spans per instrumented request means ~625k
traced requests/month at 100%. Set the sampler to **0.1** and you have comfortable headroom.
Overage is $2/million, so even a 3× misjudgement costs $20. Set a pay-as-you-go cap and stop
thinking about it.

**Second, in parallel: Grafana Cloud free** — 50GB traces, 50GB logs, 14-day retention, $0. Because
the instrumentation is OTLP, pointing at it costs a deploy. Insurance, and useful where 30-day
Sentry lookback isn't enough.

**Explicitly not:**

- ⚠️ **Vercel Speed Insights — the single most expensive mistake available here.** **$10 per project
  per month × 20 = $200/month** before a single event, plus $0.65/10k events. Nearly 8× the entire
  recommended budget, for a score rather than a cause. And disabling it destroys your existing data
  with no export.
- **Honeycomb** — 20M events free is real and BubbleUp is excellent, but Pro is a **$150/mo cliff**
  and 2 triggers across 20 apps is not an alerting story.
- ⚠️ **SigNoz or Uptrace self-hosted** — "free and open source" is a licence cost of zero and an
  operational cost of **a ClickHouse instance you patch, back up, and pay to host**, to save $26/mo.
  Negative value, and per the memory constraints it's not a stack you can comfortably develop
  against locally either.
- **Baselime — dead.** It has joined Cloudflare. Don't build on it.
- **Dash0** has no free tier, though at $0.60/million spans it's 30% cheaper than Sentry's overage —
  revisit only if volume grows.

## Frontend RUM

**React web: `web-vitals` attribution build → Sentry.** The three INP sub-parts are the whole game —
`inputDelay` high means something else hogged the main thread before your handler (fix that, not the
handler); `processingDuration` high means your handler; `presentationDelay` high means the render.
**Those point at three completely different fixes, and the aggregate score points at none of them.**
See `web.md`.

**Wire `tracePropagationTargets` to your own API only.** That's what joins browser spans to Go server
spans into **one trace**, so a slow page decomposes into network versus server versus render in a
single waterfall. ⚠️ Never propagate to third parties.

Keep `replaysSessionSampleRate: 0` with `replaysOnErrorSampleRate: 1.0` — replay is worth a lot for
reproducing a specific bug and almost nothing as a browsing experience, and at $0.00375 each,
session sampling across 20 apps quietly becomes the largest line on the bill.

**React Native: Sentry is the only real option.** There's no `web-vitals` equivalent. It gives the
mobile metrics that matter — **cold/warm app start, slow and frozen frames, TTID/TTFD** — and with
navigation instrumentation, screen transitions become named transactions. That turns "the app feels
slow" into "the Orders screen has a 2.1s TTFD on Android." ⚠️ Upload Hermes source maps or every
stack is minified garbage, and keep sampling at 0.1–0.2 since the SDK's own overhead is non-trivial
on low-end Android.

## Database visibility

**`pg_stat_statements` everywhere, plus a weekly top-20 sorted by `total_exec_time`** — full query
and rationale in `database.md`. Run `pg_stat_statements_reset()` after each capture so the numbers
describe last week rather than all time since the last restart.

**Three layers answer essentially every database performance question:** the wide log line says
_which endpoint_ the database time belongs to · `pg_stat_statements` says _which query_ ·
`auto_explain` or the Heroku slow log says _why that execution_.

⚠️ **Watch `pgxpool.Stat()` separately** — `AcquireDuration` and `EmptyAcquireCount`. Pool exhaustion
presents as "everything is slow at once" and `pg_stat_statements` will not show it.

## Alerting without noise

The failure mode for a solo operator isn't missing an alert — it's **alert fatigue leading to muting
the channel**, after which you're worse off than with none. So the bar is deliberately brutal.

**Exactly four page-worthy alerts per app:**

1. **The app is down** — uptime check on a real health endpoint, 2+ regions, 2 consecutive failures.
2. **Error-rate spike after a deploy** — a new unresolved issue on the new release affecting >N users
   within 30 minutes. **Almost all breakage is deploy-caused**, which makes this the highest-signal
   alert that exists.
3. **Database connections above ~85%** — pool exhaustion cascades, and nothing else catches it.
4. **Database disk above 85%** — a full Postgres disk is unrecoverable in a hurry.

**That is the whole list.** Not p95 latency. Not CPU. Not memory. Not individual slow queries.
Everything else goes in a **weekly digest**: top routes by p95 and by `sum(dur_ms)` (the second
column finds the endpoint that's mildly slow but called constantly), any route whose p95 moved >50%
week over week, the `pg_stat_statements` top 20, requests with `db_queries > 30`, and quota burn.

**The one idea from error-budget thinking that survives at n=1:**

⚠️ **Alert on _change_, not on _threshold_.** A threshold alert requires knowing the right number for
20 different apps and re-tuning it forever, and it fires constantly on the app that has always sat
at 480ms. A change alert — "p95 is 60% worse than the same weekday last week" — needs no tuning,
works identically across all 20 apps, and fires when something actually happened.

The second surviving idea: **a stated budget makes "do nothing" a legitimate decision.** Without one,
every yellow number feels like an obligation, and across 20 apps that's how a week disappears.

**If an alert fires three times without action, delete it.**

## What to skip

1. ⚠️ **Vercel Speed Insights at $200/month.**
2. **The OTel Collector.**
3. **Self-hosted anything running ClickHouse.**
4. **A metrics pipeline.** Highest effort, highest cardinality risk, lowest diagnostic value at this
   scale — and Sentry won't ingest OTLP metrics anyway.
5. **Continuous profiling.** Go ships `pprof` in the standard library; hit it when a specific service
   is actually burning CPU.
6. **Per-app custom dashboards.** 20 apps × several panels is a maintenance surface larger than the
   code. Put the bespoke thinking into the weekly digest query instead — one query, 20 apps, that
   you actually read.
7. **Formal SLOs and burn-rate alerting.** A genuinely good idea invented for teams with on-call
   rotations. For one person it's arithmetic with no decision attached.
8. **Distributed tracing sold as the point.** For a single Go service a "distributed" trace is one
   process deep. The value here is **span-level detail within one request**, not distribution.

**Total: ~$45/month for all 20 apps** — $26 Sentry Team plus $19 for 19 extra uptime monitors. About
$2.25 per app.
