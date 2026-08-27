# Go testing

Verified 2026-08-26. Backend only — frontend E2E belongs to the E2E testing skill.

## Contents

- Verdict on the existing standards
- Table-driven tests
- testing/synctest
- Assertions
- Test doubles
- Integration tests with testcontainers
- HTTP handlers
- What to test and what not
- Tenant isolation and authorization
- Flakiness
- Benchmarking and profiling
- Anti-patterns

## Verdict on the existing standards

| Standard                               | Verdict                                                                 |
| -------------------------------------- | ----------------------------------------------------------------------- |
| testify for assertions                 | **Keep for `require`/`assert`. Split the rule.**                        |
| testify for mocks                      | ⚠️ **Reverse it.** `testify/mock` is the worst option in the ecosystem. |
| testcontainers over mocks for DB tests | **Keep, sharpen** — the rule is worthless without a speed strategy.     |
| `-race` for concurrency                | **Sharpen** — `-race` on everything always, plus `-shuffle=on`.         |

## Table-driven tests

The default idiom, usually written badly. The rules that make the difference:

```go
tests := map[string]struct {
    lines   []Line
    want    Money
    wantErr error
}{
    "empty invoice is zero":                       {...},
    "rounds half to even at the total, not per line": {...},
    "mixed currencies rejected":                   {wantErr: ErrCurrencyMismatch},
}

for name, tt := range tests {
    t.Run(name, func(t *testing.T) {
        t.Parallel()
        got, err := Total(tt.lines)
        if !errors.Is(err, tt.wantErr) { t.Fatalf("error = %v, want %v", err, tt.wantErr) }
        if diff := cmp.Diff(tt.want, got); diff != "" {
            t.Errorf("mismatch (-want +got):\n%s", diff)
        }
    })
}
```

- **`map[string]struct{...}`, not a slice.** Map iteration order is random, which surfaces
  inter-case coupling for free, and duplicate case names become a compile error.
- **Case names are sentences describing behavior**, not `"case 1"`. The name is the
  documentation and is what appears in CI output.
- **The loop body must be a single call to the unit under test.** If cases need
  `if tt.setupX {...}` branches, the table is merging two tests. Split it.
- `t.Parallel()` in both outer test and subtest. Since Go 1.22 the loop-capture bug is gone —
  **delete any `tt := tt` you find.**
- **Never `t.Fatal` from a spawned goroutine** — it's only valid on the test's own goroutine.

**Lifecycle helpers worth knowing:** `t.Cleanup` (LIFO, and **always over `defer`** because it
runs after parallel subtests finish) · `t.TempDir` · `t.Setenv` (**makes the test
non-parallel** — which is why env-var config is a testability smell) · `t.Context` (cancelled
before cleanups; pass it everywhere instead of `context.Background()`) · `t.Output` (an
`io.Writer` into the test log — pass it as a slog sink so service logs interleave correctly and
appear only for failing tests) · `t.ArtifactDir` (the right home for golden-file mismatch dumps
and container logs).

## testing/synctest

**The biggest change to Go testing in years, and the highest-leverage addition to the
standards.** Stable since Go 1.25.

⚠️ **API break:** anything online using `synctest.Run(func(){...})` is the Go 1.24 experimental
form and **no longer compiles.** It is `synctest.Test(t, func(t *testing.T){...})`.

Inside a bubble, `time` runs on a fake clock that **jumps forward instantly whenever every
goroutine is durably blocked**. `Wait()` blocks until all other bubble goroutines are durably
blocked — "let the system quiesce, then assert."

```go
synctest.Test(t, func(t *testing.T) {
    start := time.Now()
    err := retry.Do(t.Context(), 4, alwaysFails)
    // Exponential backoff 1s+2s+4s. Real elapsed time: microseconds.
    if got := time.Since(start); got != 7*time.Second {
        t.Errorf("elapsed = %v, want 7s", got)
    }
})
```

**Durably blocked:** channel ops on bubble channels, `select` over them, `sync.Cond.Wait`,
`WaitGroup.Wait`, `time.Sleep`. **Not:** mutex acquisition, network I/O, syscalls — a goroutine
in any of those stops the clock advancing.

**It replaces:** `time.Sleep` as a synchronization hack, polling helpers like
`require.Eventually`, most clock injection, and test-only "the goroutine got here" channels. A
suite that spent 40 seconds sleeping now runs in milliseconds _and_ is deterministic.

**Any package with a background worker, retry loop, rate limiter, TTL cache, debouncer,
circuit breaker, or graceful-shutdown path should be tested with it.**

It does **not** replace clock injection where _behavior_ depends on wall-clock values
(business-hours logic, "expires end of month"). For HTTP inside a bubble, Go 1.27's
`httptest.NewTestServer` uses an in-memory network specifically so it works there.

## Assertions

testify is healthy and actively maintained — the "testify is abandoned" narrative is dead. It's
frozen at v1 by design. The honest position is narrower:

**`require` for control flow and error assertions. `cmp.Diff` for every comparison of a
composite value. Never `assert.Equal` on a struct.**

Where testify earns its place: `require.NoError` stops the test (the stdlib equivalent is three
lines written thousands of times, and forgetting the `return` after `t.Errorf` gives a
nil-pointer panic that obscures the real failure) · `require.ErrorIs`/`ErrorAs` ·
`assert.Len`/`Contains`/`Empty` on small values.

Where it's actively harmful: **comparing structs, slices, or maps.** `require.Equal` on a
15-field struct prints two dumps and makes a human diff them; `cmp.Diff` prints the three
fields that differ. That's minutes per failure, not a style preference. And anything with
unexported fields, floats, timestamps, or protobufs — go-cmp has `IgnoreUnexported`,
`EquateApproxTime`, `SortSlices`, `protocmp.Transform`; testify has hope.

go-cmp **panics on unexported fields by default**, which is a feature: it forces you to declare
intent rather than silently compare pointer identity.

**Add `testifylint`** to `.golangci.yml` — it catches exactly the mistakes that make testify
worse than stdlib (`assert` where `require` was meant, reversed expected/actual,
`assert.Equal(t, nil, err)`). Alongside: `thelper`, `tparallel`, `usetesting`.

⚠️ **Don't use `testify/suite`.** No parallel support (open issue, called out in its own
README), and it reintroduces xUnit setUp/tearDown inheritance that Go deliberately doesn't
have. `t.Cleanup` plus a plain helper does everything it does. Worth naming because it's what
models reach for when asked for "test organisation."

## Test doubles

**Prefer a real implementation, then a fake, then a stub. Reach for a generated mock only when
you must assert on the interaction itself.**

**The rule: assert on state, not on calls, unless the call _is_ the observable behavior.**
`mockRepo.AssertCalled(t, "Save", ...)` tests that your code calls the method you wrote it to
call — it passes trivially, fails on every refactor, and couples the test to the
implementation. The narrow legitimate case is when there's no state to inspect: "called the
payment provider exactly once for this idempotency key", "did not send the email when the flag
was off."

A hand-written fake is ~30 lines, readable at the point of failure, enforces the same
invariants as the real thing (same sentinel error, defensive copies so aliasing bugs surface),
and is mutex-guarded so parallel subtests can share it.

**A fake that small is only possible because the interface is small** — which is the
load-bearing connection to consumer-defined interfaces in `go-structure.md`.

**When codegen is justified:** the interface is large and externally owned (an SDK you don't
control), or you must assert argument-level interaction. Then **`go.uber.org/mock` with
`-typed`** — untyped mocks take `any` in `Return`, turning signature changes into runtime
panics instead of compile errors. ⚠️ **`golang/mock` is archived** — check client repos aren't
still importing it. Pin the tool with the `tool` directive in go.mod, not a `tools.go`.

**`matryer/moq`** generates plain structs with function fields — closer to a fake, no
expectation DSL, and genuinely the best choice if you want codegen without mock semantics.

⚠️ **`testify/mock` should be banned** — string-keyed method names, panics rather than compile
errors, no type safety. Existing usage is a migration target, not a pattern to extend.

⚠️ **`go-sqlmock`: don't.** It asserts on SQL strings, so it tests that you wrote the query you
wrote. It cannot catch a missing `WHERE org_id = ?` (it matches whatever regex you give it), a
constraint violation, a migration mismatch, or a serialization failure. **Every hour on sqlmock
is an hour not spent on a testcontainers test that catches all of them.** This is the most
common Go testing mistake in client codebases.

## Integration tests with testcontainers

⚠️ **The API changed.** `GenericContainer` is superseded by `Run`; the docs say so outright.
Cleanup is `testcontainers.CleanupContainer(t, ctr)` inside tests. Any example using
`defer ctr.Terminate(ctx)` is old. testcontainers-go is **still pre-1.0 and breaks across
minors — pin it exactly.**

**The speed problem is the whole game.** A naive container-per-test suite runs 2–5s per test
and nobody runs it. Apply in order:

1. **One container per package via `TestMain`.** Non-negotiable — this is the trick.
2. **Migrate once, reset cheaply per test.** Best option: **Postgres template databases.**
   Migrate a template once, then `CREATE DATABASE test_x TEMPLATE tmpl` per test — a file-level
   copy, typically 20–80ms, and each test gets a real isolated database, so it can exercise
   transactions, serialization retries, and constraint violations. The postgres module's
   `Snapshot`/`Restore` is the same idea but forces serial execution.
3. **Parallelism** follows free from template DBs.
4. **`//go:build integration`** so `go test ./...` stays fast and hermetic.

⚠️ **Transaction-rollback-per-test is a trap in this architecture.** It's fastest, but the test
cannot exercise the code's own transaction boundaries — nested `BEGIN` becomes a savepoint,
commit semantics are unobservable, and `SET LOCAL`-based tenancy behaves differently than
production. Fine for pure repository read tests; **wrong as the default**, because it silently
disables the very thing DB tests exist to check.

⚠️ **`WithOccurrence(2)` — the classic footgun.** The Postgres entrypoint starts the server,
runs init scripts, shuts down, and starts again, so "ready to accept connections" appears
twice. Waiting for occurrence 1 connects to a server about to stop, producing an intermittent
connection-refused that looks like flake but is a wait-strategy bug.
`postgres.BasicWaitStrategies()` handles it — and note **the module supplies no default wait
strategy at all**, so omitting one is on you.

⚠️ If using `Snapshot`/`Restore`, **do not name the database `postgres`** — restore drops and
recreates the database and can't drop the one it's connected to.

**Speed extras:** `-alpine` images matched to the client's production major version ·
`fsync=off`, `synchronous_commit=off` (this database is disposable) · `WithReuseByName` locally
so the second run of the day starts in under a second, guarded off in CI · keep Ryuk on locally,
since it's what stops orphaned containers accumulating.

**When Docker isn't available:** `fergusstrange/embedded-postgres` downloads a real Postgres
binary and runs it as a subprocess — no Docker, ~150MB RAM instead of a 6GB VM budget. Given
the memory constraints in the global CLAUDE.md, offer it as first-class rather than fallback.
And **skip loudly, never silently** — a test that falls back to a mock when Docker is missing
is worse than one that skips.

⚠️ **Never sqlite in place of Postgres.** Different types, different constraint semantics, no
`SELECT ... FOR UPDATE`, no RLS, different NULL ordering. A green sqlite suite against Postgres
production is a false-negative machine.

## HTTP handlers

**Exercise the router, not the bare handler.** `router.ServeHTTP` puts path params, middleware,
auth, and content negotiation in the test. Calling `handler.ServeHTTP` directly skips exactly
the middleware layer where authorization bugs live.

Direct invocation via `httptest.NewRecorder` is right for ~95% of handler tests — faster, better
stack traces. Use a real server only when the thing under test needs a real network: TLS, client
timeout/retry logic, streaming/SSE, hijacking. **Go 1.27's `httptest.NewTestServer(t, handler)`**
auto-registers cleanup, **fails the test on handler panics** rather than logging them into the
void, and works inside a synctest bubble. Prefer it over `NewServer` in new code.

**Test middleware as middleware, with a sentinel next-handler** and a `reached` flag — for auth
middleware, "did the request get through" is the security property, and it's invisible if you
only assert status codes.

**Contract testing against the OpenAPI spec** is a real gap worth closing, since the TS client
is generated from that spec. The high-leverage move isn't per-test assertions but **a
spec-conformance middleware wired into the test router only** — fifty handler tests become
fifty contract tests at no marginal authoring cost. `pb33f/libopenapi-validator` is the best
current option. If the spec is generated _from_ Go code, the equivalent guarantee is the
`git diff --exit-code` CI gate in `go-http.md`.

## What to test and what not

**Deserves an integration test** (real DB, real router): every endpoint's happy path and
primary failure path · every authorization rule · anything touching money, quantities, or dates
· anything with a transaction boundary, unique constraint, or upsert · migrations, both against
a fresh DB and a production-shaped snapshot · idempotency and webhook replay.

**Deserves a unit test:** pure functions with real logic — pricing, proration, tax, date
arithmetic, permission evaluation, state machines, parsers. Concurrency primitives, via synctest.

**Deserves nothing:** getters and constructors · thin passthrough handlers · generated code
(sqlc queries, mocks, the OpenAPI client) · `String()` methods unless the format is a contract ·
third-party libraries — you are not testing pgx · config loading beyond one required-fields test.

**Inverted pyramid, deliberately: roughly 60% integration, 35% unit, 5% end-to-end.** The
classic "many unit, few integration" advice is wrong for a CRUD-shaped Go service, because the
bugs aren't in the pure functions — they're in the SQL, the auth middleware, and the
serialization boundary. A service with 200 unit tests over mocked repositories and 5 integration
tests has excellent coverage of nothing that breaks. **State this explicitly; default model
behavior is the opposite.**

**Coverage: a target is harmful, a diff is useful.** An 80% gate produces assertion-free tests
written to hit lines. Report coverage per PR as information and let reviewers see _which_ lines
are uncovered. If you gate at all, gate specific critical packages — a high bar on three
packages beats a mediocre bar on sixty. Use `-coverpkg=./...` so integration tests credit
coverage to the packages they exercise.

## Tenant isolation and authorization

The highest-consequence bug class, and the one ordinary testing misses structurally: **a
missing `WHERE org_id = ?` makes every single-tenant test pass.** You cannot catch it with
per-endpoint tests written by the person who wrote the endpoint. Three layers, all of them.

**Layer 1 — a two-org fixture applied exhaustively.** Seed two orgs with structurally identical
data, then table over the API surface acting as org A against org B's resource IDs. Three
assertions, each catching a distinct real bug:

- **404, not 403.** A 403 confirms the resource exists, which is itself a leak and a working
  enumeration oracle.
- **No org B data in the response body**, including error messages. Seed a unique
  `SecretMarker` string into every text column of org B's fixtures, then one
  `strings.Contains` catches leaks through paths you didn't enumerate.
- **Nothing was mutated.** Snapshot org B's rows _bypassing app scoping_ before and after. This
  catches an UPDATE that already ran and then returned 404 because `RETURNING` found nothing.

**Layer 2 — the exhaustiveness guard, and this is the part that actually works.** The table
above rots the moment someone adds a route. Walk the router and fail the build for any route
without an isolation case:

```go
func TestEveryRouteHasAnIsolationCase(t *testing.T) {
    var missing []string
    chi.Walk(router, func(method, route string, _ http.Handler, _ ...func(http.Handler) http.Handler) error {
        if isPublic(method, route) { return nil }   // explicit, small, reviewed allowlist
        if !isolationCases.covers(method, route) {
            missing = append(missing, method+" "+route)
        }
        return nil
    })
    require.Empty(t, missing, "routes with no tenant-isolation test")
}
```

That converts "we remembered to test isolation" into "the build fails until you do," and
`isPublic` becomes a reviewable inventory of every unauthenticated surface. Use the same
pattern for a `(role × route)` permission matrix.

**Layer 3 — RLS at the database.** See `go-data.md`. Two things it catches that nothing else
does: the app role accidentally holding `BYPASSRLS` or table ownership (**extremely common —
it's the default if migrations run as the app user**), and a new table added without a policy.

**Also test the negative on auth itself:** for each protected route — no token → 401, expired →
401, lower role → 403, right org wrong role → 403. The happy-path test proves the endpoint
works; only these prove the guard exists.

## Flakiness

Sources, by frequency: **time, shared state between tests, map/goroutine ordering, real
network.** synctest kills the first; template-per-test databases kill the second.

**Time.** Inside a synctest bubble, time is already fake. Outside one, inject a 3-method clock
interface rather than taking a dependency — that's what makes date-boundary bugs testable at
all. ⚠️ `benbjohnson/clock` is **archived**; `jonboulle/clockwork` is the maintained option if
you want timers. **Never call `time.Now()` outside the clock**, and same for the global `rand`.

**`go test -shuffle=on` permanently in CI.** It randomises test and package order and prints
the seed on failure. Combined with map-based tables, most order coupling surfaces within a week.

**`goleak` in `TestMain`.** It's the only thing that catches a worker ignoring context
cancellation — invisible in tests, a memory leak in production. The ignore list is a liability;
each entry needs a justifying comment or it becomes where real leaks hide.

**Make `-race` the default, not a special CI mode** — local loop, pre-push, CI. It only reports
races that _actually occur_, so `t.Parallel()` everywhere materially increases hit rate. Don't
drop it from the integration suite; that's where connection-pool races live. Note `go test`
caches results, so unchanged packages cost nothing — don't defeat that with habitual `-count=1`.

```bash
go test -race -shuffle=on -covermode=atomic -coverprofile=cover.out -timeout=5m ./...
```

⚠️ **Never "fix" a flake with `t.Skip`, a retry wrapper, or a longer sleep.** A flaky test
reports a real race or ordering assumption; retrying discards the finding.

## Benchmarking and profiling

Write a benchmark rarely, and only after a profile says so. The exception worth encoding:
**benchmark the allocation count, not the time**, for anything in a per-request path — a
regression from 3 to 40 allocs/op is a meaningful low-noise signal in a way that ns/op on a
shared CI runner is not. `b.Loop()` is current; `b.N` loops are legacy.

Single-run numbers are meaningless — use `benchstat` with `-count=10` minimum. Fewer, and it
correctly reports "no statistically significant difference."

**pprof:** expose it on a **separate loopback-bound admin listener**, never the main mux.
⚠️ Importing `net/http/pprof` for its side effect registers on `http.DefaultServeMux` — if your
service serves there, you have just published heap dumps and a free CPU-exhaustion endpoint.

Order of investigation: CPU under load → heap (`?gc=1` for accurate live numbers;
`-sample_index=alloc_space` for GC pressure, since high CPU in Go is very often GC caused by
allocation rate) → goroutines (`?debug=2` for full stacks) → block/mutex profiles, where "CPU
idle but latency bad" lives → execution trace as a last resort.

**In practice the ordering of what's actually slow in an agency service is: a missing database
index, then N+1 queries, then JSON serialization of over-large responses, then everything
else.** `EXPLAIN ANALYZE` before pprof; profile before optimising Go code, because the answer
is usually not in the Go code.

## Anti-patterns

1. `sqlmock` instead of a real database.
2. `testify/mock` — string-keyed, untyped, panics instead of compiling.
3. `testify/suite` — no parallel support.
4. `assert.Equal` on a struct instead of `cmp.Diff`.
5. `assert` where the test can't continue — use `require`.
6. `time.Sleep` as synchronization — use synctest.
7. Asserting on mock call counts instead of resulting state.
8. Defining an interface only so it can be mocked.
9. `synctest.Run` — a removed experimental API.
10. `GenericContainer` / `defer ctr.Terminate(ctx)` — superseded.
11. A container per test instead of per package.
12. A Postgres wait strategy without `WithOccurrence(2)`, or none at all.
13. sqlite standing in for Postgres.
14. Calling the handler directly when auth middleware is under test.
15. Comparing JSON as strings.
16. A coverage percentage gate.
17. `t.Skip` or a retry wrapper as a flake fix.
18. `time.Now()` or global `rand` outside an injected dependency.
19. Importing `net/http/pprof` onto the public mux.
20. Cross-tenant denial returning 403 instead of 404.
21. Integration tests that silently fall back to a mock when Docker is missing.
