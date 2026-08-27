# Go structure, wiring, and concurrency

How to organize a service and the idioms that separate good Go from Go written like Java.
Verified 2026-08-26.

## Contents

- Project layout
- How much architecture
- Dependency wiring
- Interfaces
- Context
- Concurrency
- Graceful shutdown
- Configuration
- Enforcement

## Project layout

**For a service: everything is `cmd/` + `internal/`.** `pkg/` is wrong unless the same repo
also publishes an importable library, and even then prefer a separate module.
`golang-standards/project-layout` is not an official standard — its own README says so — and
`pkg/` is, in Eli Bendersky's phrase, "empty filling adding 4 characters to every import path."

The authority is [go.dev/doc/modules/layout](https://go.dev/doc/modules/layout).

```
acme-api/
  cmd/
    api/main.go                HTTP binary
    worker/main.go             background job runner
  internal/
    config/config.go           Config, Load(), Validate()
    user/                      -- domain package: everything about users
      user.go                  User, Email, ErrNotFound, invariants (no net/http, no sql)
      service.go               use cases; declares the interfaces it needs
      store.go                 Postgres impl
      handler.go               HTTP handlers + request/response DTOs
      fake.go                  in-memory store for other packages' tests
    project/ billing/          same shape
    auth/                      principal, context accessors, middleware, tokens
    postgres/                  pool open + ping, tx helper, migrate runner
    httpx/                     server, router (ALL routes in one file), middleware, respond
    jobs/                      queue + worker runtime
    telemetry/                 log, otel, health
  db/
    migrations/  queries/  sqlc.yaml
  api/openapi.yaml             the contract the TS client is generated from
```

**Domain-oriented, not layer-oriented.** No top-level `handlers/`, `services/`,
`repositories/`. A new developer opening `internal/user/` sees the whole feature. Layer
directories force every change to touch three places and make import cycles likely.

**The one discipline that keeps it honest:** `user.go` and `service.go` must not import
`net/http`, `encoding/json`, or `database/sql`. `handler.go` and `store.go` may. Enforce with
a `depguard` rule — it survives handoff in a way a review comment doesn't.

**Package naming.** Name for what it _provides_, not what it contains: `user`, not `models`;
`postgres`, not `db`. No stutter — `user.Service`, not `user.UserService`. **Banned outright:**
`utils`, `helpers`, `common`, `shared`, `models`, `types`, `interfaces`, `core`, `lib`. The Go
blog is explicit that these "provide clients with no sense of what the package contains" and
"accumulate unnecessary dependencies over time."

The fix for an existing `utils` package is **not** renaming it — push each function down into
its single caller, and extract only when there are two or more callers in different packages.

**Split a package when it has two independent reasons to change**, not because a file got long
(split the file). Go's access control is per-package, so more packages means more exported
surface and weaker encapsulation. **Import cycles are a design signal**: if `user` and
`project` need each other, one direction should become a consumer-defined interface. Creating
a `models` package to break a cycle is how god packages are born.

Keep `internal/` flat until it exceeds ~15 entries, then group — but `platform` is a
_directory_, never an import target; each leaf still needs a real name.

**Migrations live in `db/`, not `internal/`** — they aren't Go.

## How much architecture

| Project                                 | Structure                                                                                                                                       |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| < ~5k LOC, one dev, CRUD                | 3–6 domain packages. Handler → store, **no service layer**. Interfaces only at genuine external seams (email, payments, storage).               |
| ~5k–50k, 2–5 devs, real rules           | Handler → service → store. One package per domain. Consumer-defined interfaces. **~90% of agency API work lives here. Three layers, not five.** |
| > 50k, multiple teams, or ≥2 transports | Ports and adapters earns its keep.                                                                                                              |

Clean architecture's four-layer model is defensible, and its own authors note the boilerplate
"represents an investment in loose coupling" that "tiny services may not justify." The failure
mode in agency work is applying it to a CRUD app and shipping five layers of
`return s.next.Do(ctx, x)`.

**Two deletion tests, applied at review:**

1. If a layer's method body is `return s.next.Do(ctx, x)`, delete the layer.
2. If an interface has exactly one implementation and one caller, and you wouldn't fake it in
   a test, delete the interface.

DDD tactical patterns pay off where invariants are genuinely non-trivial — billing,
scheduling, inventory, permissions. Pure cost on an admin panel.

## Dependency wiring

**Manual constructor wiring in one visible chain.** Not a conservative fallback — the
alternatives have degraded.

⚠️ **Wire is unmaintained.** The repo states: "This project is no longer maintained." Shipping
a dead code generator into a codebase you're handing off is indefensible. **fx and dig** trade
compile-time errors for runtime reflection panics and force a new developer to learn a
framework before reading `main.go`; adopt only if the client already runs it fleet-wide.

Manual wiring costs about 40 lines and buys unambiguous explicitness.

```go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
    defer stop()

    // A second signal restores default handling, so a wedged drain can be escaped.
    go func() { <-ctx.Done(); stop() }()

    if err := run(ctx, os.Stdout); err != nil {
        fmt.Fprintf(os.Stderr, "fatal: %v\n", err)
        os.Exit(1)
    }
}

func run(ctx context.Context, out io.Writer) error {
    cfg, err := config.Load()
    if err != nil { return fmt.Errorf("config: %w", err) }

    log := slog.New(slog.NewJSONHandler(out, &slog.HandlerOptions{Level: cfg.LogLevel}))

    pool, err := postgres.Open(ctx, cfg.DatabaseURL)  // pings; fails fast
    if err != nil { return fmt.Errorf("postgres: %w", err) }
    defer pool.Close()

    // ---- composition root: one chain, top to bottom, no magic ----
    mailer  := email.NewPostmark(cfg.PostmarkToken, cfg.HTTPTimeout)
    tokens  := auth.NewIssuer(cfg.JWTSecret, cfg.TokenTTL)
    userSvc := user.NewService(user.NewStore(pool), tokens, mailer, log)
    projSvc := project.NewService(project.NewStore(pool), userSvc, queue, log)
    // --------------------------------------------------------------

    return serve(ctx, cfg, log, httpx.NewServer(cfg, log, userSvc, projSvc), worker)
}
```

`main` does nothing but call `run` and translate an error into an exit code — that shape makes
the whole binary testable. **No package-level state, no `func init()` doing work, no globals
for the logger or DB pool.** If `run` passes ~150 lines, extract an `App` struct with
`New`/`Run`/`Close`. Still manual, just grouped.

## Interfaces

**Interfaces belong in the package that _uses_ the values, not the one that implements them**
— that's the Go wiki position verbatim, along with "do not define interfaces before they are
used."

```go
// internal/project/service.go — the CONSUMER declares exactly what it needs
type Store interface {
    Get(ctx context.Context, id uuid.UUID) (Project, error)
    Create(ctx context.Context, p Project) error
}

func NewService(s Store, n Notifier, log *slog.Logger) *Service { ... }  // accept interfaces, return structs
```

`postgres.ProjectStore` returns a concrete `*ProjectStore` and **does not know
`project.Store` exists**. Two consumers wanting different subsets get two small interfaces —
that's the point.

**Where the rule is misapplied.** "Accept interfaces, return structs" governs _function
parameters_; it is not a mandate to interface every dependency. Name these anti-patterns:

- **Header interfaces** — `UserServiceInterface` mirroring `UserService` method for method.
- **Interfaces defined next to their implementation** — the Java shape, indirection with none
  of the decoupling.
- **An `interfaces/` or `ports/` package** for a three-layer service.
- **Returning an interface from a constructor** — hides the API and blocks adding methods.

**Premature interfaces "for testability" are the main cause of over-mocked Go.** Prefer, in
order: test against the real thing (testcontainers, `httptest`) → a hand-written fake → a
generated mock only when you must assert on call ordering or arguments of a side-effecting
collaborator.

**Consumer-side interfaces have 1–3 methods, so fakes are cheap and mocks unnecessary.**
Producer-side interfaces with 22 methods make hand-fakes painful, which drives teams to
codegen, which produces interaction-coupled tests. Over-mocking in Go is almost always a
symptom of producer-side interfaces — fix the interface and the mocking question dissolves.

## Context

`ctx context.Context` is the **first parameter, always named `ctx`, never a struct field.**
The request's ctx flows unbroken to every query, outbound call, and publish. **Any
`context.Background()` below `main` and the worker loop is a bug.**

Set a timeout at every outbound boundary — `http.Client`'s zero value has _no_ timeout. Budget
once at the edge rather than compounding: three nested `WithTimeout(ctx, 5*time.Second)` calls
silently shorten to something nobody intended.

**`context.WithoutCancel`** — where work must outlive the triggering request but stay bounded.
Always re-attach a fresh timeout:

```go
// The client disconnected, but the audit record still has to be written.
auditCtx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 5*time.Second)
defer cancel()
_ = s.audit.Record(auditCtx, ev)
```

**`context.AfterFunc`** for cleanup that must fire on cancellation without a dedicated
goroutine — releasing an advisory lock, aborting a long query. **Always call the returned
`stop` in a defer**, or you've kept a reference alive for the parent's whole lifetime.

Use `context.WithCancelCause` / `context.Cause(ctx)` to distinguish "client hung up" from "we
hit our own deadline" in logs, rather than both surfacing as a bare `context.Canceled`.

**Values in context** are for request-scoped data crossing API boundaries: request/trace ID,
authenticated principal, locale, a logger carrying those. **Not** for DB pools, services,
config, or anything a constructor should have taken.

```go
type ctxKey struct{}   // unexported: unique by type identity, zero allocation

func NewContext(ctx context.Context, p Principal) context.Context {
    return context.WithValue(ctx, ctxKey{}, p)
}
func FromContext(ctx context.Context) (Principal, bool) {
    p, ok := ctx.Value(ctxKey{}).(Principal)
    return p, ok
}
```

Never `ctx.Value("user_id")` — string keys collide across packages with no compiler help.

**The mistakes that reach production:**

| Mistake                                | Consequence                                                          |
| -------------------------------------- | -------------------------------------------------------------------- |
| `context.Background()` in a handler    | drops cancellation and trace; work continues after the client leaves |
| ctx stored in a struct at construction | per-call deadlines impossible; the ctx is usually already dead       |
| no timeout on an outbound call         | one slow upstream exhausts the connection pool                       |
| ignoring `ctx.Err()`, returning 500    | client disconnects page the on-call at 3am                           |
| request ctx used in a cleanup `defer`  | already cancelled; the cleanup silently no-ops                       |
| forgetting `cancel()`                  | leaks a timer and a goroutine                                        |

## Concurrency

**Bounded fan-out with errgroup** — the most useful pattern in an API service:

```go
out := make([]Record, len(ids))       // index-per-goroutine: race-free without a mutex

g, ctx := errgroup.WithContext(ctx)
g.SetLimit(8)                          // MUST be called before any Go()

for i, id := range ids {               // Go 1.22+: i and id are per-iteration
    g.Go(func() error {
        r, err := s.client.Fetch(ctx, id)
        if err != nil { return fmt.Errorf("fetch %s: %w", id, err) }
        out[i] = r
        return nil
    })
}
if err := g.Wait(); err != nil { return nil, err }   // ctx is dead now — do not reuse it
```

errgroup semantics people get wrong:

- The derived context is **cancelled once `Wait` returns**, success or failure. Don't reuse it.
- `Wait` returns **only the first** error. Need all of them? Collect under a mutex and `errors.Join`.
- **errgroup does not recover panics, deliberately.** One panicking worker takes the process
  down. If workers process untrusted input, wrap the body in a recover-to-error helper.
- Always cap the input length in validation _as well as_ calling `SetLimit` — a limit on
  concurrency isn't a limit on total work.

**The bugs that actually reach production:**

| Bug                                | Fix                                                                | Detection                                           |
| ---------------------------------- | ------------------------------------------------------------------ | --------------------------------------------------- |
| Goroutine leak on abandoned result | buffer the channel, or `select` on `ctx.Done()` in the send        | `goleak`, and **Go 1.27's `goroutineleak` profile** |
| Unbounded goroutines per request   | `SetLimit` **and** cap input length                                | goroutine count grows with RPS in pprof             |
| Missing ctx check in a worker loop | add `case <-ctx.Done()`                                            | deploys hang until the platform kills the pod       |
| Data race on a shared map          | `RWMutex`-guarded struct, or `atomic.Pointer` for whole-value swap | `go test -race`, always                             |
| WaitGroup misuse                   | **`wg.Go(func(){...})` (Go 1.25) eliminates the class**            | `-race`; `go fix` rewrites the old form             |
| Channel deadlock / double close    | only the sender closes; N senders → a WaitGroup plus one closer    | `-race`, `synctest`                                 |
| Unreleased mutex on a panic path   | `defer mu.Unlock()` immediately after `Lock()`                     | review                                              |

**Atomics vs mutex:** atomics for a counter, flag, or whole-pointer swap — `atomic.Pointer[Config]`
is right for copy-on-write config reload. The moment two fields must change together, it's a
mutex. Never guard a map with atomics.

**`sync.Once` trap:** a `Once` wrapping a fallible init makes the failure **permanent for the
process lifetime**. Use `sync.OnceValues` and re-derive the holder if you need retry, or build
eagerly in `run()` and fail fast.

## Graceful shutdown

The ordering is what models get wrong.

1. **Fail readiness, then wait.** Load-balancer endpoint removal is eventually consistent.
   Skipping this drain delay is the most common cause of 502s on deploy — and invisible locally.
2. **`srv.Shutdown(ctx)`.** Note it does **not** cancel in-flight request contexts and does
   **not** wait for hijacked connections (WebSocket/SSE) — track those yourself via
   `RegisterOnShutdown`, or `Shutdown` blocks until its deadline every time.
3. **Then** stop background workers. In-flight handlers can still enqueue, so stopping workers
   first drops work.
4. **Then** close outbound clients, DB pool, broker — reverse construction order. Stacked
   `defer`s in `run()` give you this free.
5. **Last**, flush telemetry.

```go
g.Go(func() error {
    <-gctx.Done()

    // gctx is already cancelled: detach so shutdown gets its own budget.
    sctx, cancel := context.WithTimeout(context.WithoutCancel(gctx), cfg.ShutdownTimeout)
    defer cancel()

    srv.SetKeepAlivesEnabled(false)
    health.SetNotReady()
    select {
    case <-time.After(cfg.DrainDelay):
    case <-sctx.Done():
    }

    if err := srv.Shutdown(sctx); err != nil {
        _ = srv.Close()
        return fmt.Errorf("http shutdown: %w", err)
    }
    return nil
})
```

**Traps worth naming:**

- ⚠️ **Never set `BaseContext` to the signal context.** Tempting and catastrophic — every
  in-flight request is cancelled the instant SIGTERM arrives, the exact opposite of graceful.
- ⚠️ **Never pass the already-cancelled ctx to `Shutdown`.** It returns immediately and drains
  nothing. `WithoutCancel` plus a fresh timeout is the fix.
- `DrainDelay + ShutdownTimeout + workerDrain` must be **less than** the platform's grace
  period, or SIGKILL wins and the drain is theater.
- `ListenAndServe` returning `http.ErrServerClosed` is the **success** path — don't log it as
  an error.

## Configuration

**Env vars for services, flags for CLIs.**

| Choice                                     | Verdict                                                                                                                                    |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| stdlib `flag` + `os.Getenv`                | Correct under ~15 settings.                                                                                                                |
| `sethvargo/go-envconfig` or `caarlos0/env` | **Default.** Struct tags, `required`, `default=`, nested prefixes.                                                                         |
| `knadh/koanf`                              | When you genuinely need file + env with precedence.                                                                                        |
| `spf13/viper`                              | **Avoid for new work.** Huge dependency tree, global state, lowercases keys, magic precedence. It's ubiquitous because Cobra pulled it in. |

```go
type Config struct {
    DatabaseURL     Secret        `env:"DATABASE_URL, required"`
    JWTSecret       Secret        `env:"JWT_SECRET, required"`
    ShutdownTimeout time.Duration `env:"SHUTDOWN_TIMEOUT, default=20s"`
    DrainDelay      time.Duration `env:"DRAIN_DELAY, default=5s"`
}

// Secret never renders, so it cannot leak via %v, slog, or a panic.
type Secret string

func (s Secret) String() string       { return "[REDACTED]" }
func (s Secret) LogValue() slog.Value { return slog.StringValue("[REDACTED]") }
func (s Secret) Reveal() string       { return string(s) }

// Validate reports every problem at once — fixing config one crash-loop at a
// time is a bad afternoon.
func (c Config) Validate() error {
    var errs []error
    if len(c.JWTSecret.Reveal()) < 32 {
        errs = append(errs, errors.New("JWT_SECRET must be at least 32 bytes"))
    }
    return errors.Join(errs...)
}
```

**Fail-fast discipline:** `os.Getenv` appears **nowhere** outside `internal/config` — grep for
it in review. Every timeout, limit, and batch size is a config field, never a magic constant in
a handler. Connect and **ping** every dependency before `ListenAndServe`; a service that boots
into a broken state and returns 500s is far worse than one that crash-loops visibly. Log the
resolved non-secret config once at startup — it ends more "works on my machine" debates than
any document.

## Enforcement

Encode the guidance in `.golangci.yml` rather than trusting review. The house config at
`~/.claude/templates/go/.golangci.yml` already covers most of this; add per-repo:

- **`depguard`** — block `net/http` and `database/sql` imports from domain files.
- `containedctx` — no context in structs.
- `exhaustive` — enum switches.
- `go test -race ./...` in CI, plus `goleak` in `TestMain`.

On Go 1.26+, run `go fix ./...` once per repo on adoption — it mechanically rewrites
`wg.Add`/`go func` to `wg.Go` and the rest of the un-learn list.
