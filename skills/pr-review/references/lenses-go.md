# Go backend review lens

Ordered by consequence. Row 1 ends a client relationship; row 20 costs an afternoon.

Grounded in the `backend` skill's references, where the reasoning behind each rule lives. **This
lens stands alone if that skill isn't installed** — it just won't cross-check against the house
baseline. Every check here is one a well-configured `.golangci.yml` does **not** catch — see "What the linter already owns" at the bottom before
reporting anything.

## Contents

- The unlinted non-negotiables
- The lens
- Second tier
- Fast pre-pass
- What the linter already owns

## The unlinted non-negotiables

Three gaps in the house config make review the _only_ enforcement for the backend skill's most
important rules. Know these before reviewing:

- **`contextcheck` is deliberately disabled** (highest false-positive rate, slowest linter in
  the set). So **context propagation — the single most-repeated non-negotiable in the backend
  skill — has zero automated enforcement.** Rows 10 and 11 are pure human review.
- **`containedctx` and `depguard` are recommended by `go-structure.md` but not enabled.** Rows
  13 and the domain-import discipline are unenforced.
- **`errcheck` does not flag `_ = f()`.** Blank assignment passes cleanly by default, so a
  deliberate-looking error swallow is invisible to tooling. Row 18.

## The lens

| #   | Check                                                                        | Why it matters                                                                                                                                                                                 | How to spot it                                                                                                                                                          | Why tooling misses it                                                                                  |
| --- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 1   | New table with `org_id` lacking `ENABLE` **and** `FORCE ROW LEVEL SECURITY`  | Table owners bypass RLS by default, so `ENABLE` alone is decorative. Silent cross-tenant breach.                                                                                               | Any `CREATE TABLE` in migrations — look for matching `ALTER TABLE … FORCE` and a policy with both `USING` and `WITH CHECK`                                              | Linters read Go, not SQL. The `pg_catalog` test is the real gate — verify it exists and runs in CI     |
| 2   | New data path bypassing the tenant transactor                                | The `Scope`/`InTenantTx` design exists so forgetting is a compile error. One raw-pool accessor reopens the hole                                                                                | A repo method taking `uuid.UUID` where siblings take `authz.Scope`; a new `pool.Begin`/`pool.Query` outside the store package                                           | Requires knowing the codebase's own capability-token convention                                        |
| 3   | `WITH CHECK` missing on a new policy                                         | `USING` filters reads only. An INSERT/UPDATE can still _write_ a row into another tenant                                                                                                       | `CREATE POLICY` with `USING` and no `WITH CHECK`                                                                                                                        | SQL, and semantic                                                                                      |
| 4   | Session-level `SET` for the tenant instead of `set_config(…, true)`          | A plain `SET` survives the connection returning to the pool. **The next request runs as the previous tenant.** A breach, not a bug                                                             | `tx.Exec(ctx, "SET app.org_id…")`, or `set_config` with the third arg `false` or omitted                                                                                | Semantic Postgres behavior, invisible to static analysis                                               |
| 5   | Background job, cron, or webhook consumer with no tenant context             | Workers run outside the request path, so the middleware that sets `app.org_id` never fires. Either it fails closed (mystery empty results) or the worker connects as owner and sees everything | A new worker or goroutine loop calling a store method without threading org through the job args                                                                        | Requires tracing where the org came from                                                               |
| 6   | New route absent from the public-routes golden file or the isolation table   | Those exhaustiveness guards are the only defense that doesn't rot. A new route silently skips both                                                                                             | Router diff adds a line; golden file and isolation cases unchanged in the same PR                                                                                       | Linters don't know the project keeps a route inventory. This is a two-file comparison                  |
| 7   | Handler fetches, then checks ownership                                       | The fetch already leaked existence via timing, and 403 confirms it. Correct order is scope-then-fetch                                                                                          | `svc.Get(ctx, id)` followed by `if got.OrgID != actor.OrgID` — read for the ordering                                                                                    | Both orderings are valid Go                                                                            |
| 8   | 403 on a cross-tenant miss                                                   | A working enumeration oracle. The contract is 404                                                                                                                                              | `StatusForbidden` in a handler that resolves a path ID                                                                                                                  | Tooling can't distinguish "wrong role, same tenant" (403, correct) from "other tenant" (404, required) |
| 9   | sqlc row struct decoded from the request body                                | Mass assignment. Client sends `{"role":"admin"}` and the UPDATE takes it. **sqlc structs are DB rows, not API types**                                                                          | `json.Unmarshal(body, &db.User{})`, a handler naming a `db.*` type, missing `DisallowUnknownFields`                                                                     | Structurally legal. Nothing knows `db.User` is privileged                                              |
| 10  | `context.Background()` below `main` or a worker loop                         | Drops cancellation and trace. Work continues after the client disconnects — a closed browser tab keeps paying for LLM tokens                                                                   | `rg 'context\.Background\(\)'` outside `cmd/` and `TestMain`                                                                                                            | **`contextcheck` is disabled.** The largest unlinted non-negotiable in the repo                        |
| 11  | ctx not threaded to the query or call it wraps                               | A handler that takes ctx then calls `q.Get(context.TODO(), …)` looks fine and cancels nothing                                                                                                  | Compare the ctx received against what's passed down                                                                                                                     | Same disabled-linter gap. `noctx` only covers `net/http` construction                                  |
| 12  | Outbound call with no timeout                                                | `http.Client`'s zero value has **no** timeout. One slow upstream exhausts the pool and takes the service down                                                                                  | `&http.Client{}` with no `Timeout`; a new SDK client built without one                                                                                                  | The zero value is legal and looks idiomatic                                                            |
| 13  | `ctx` stored as a struct field                                               | Per-call deadlines become impossible, and the stored ctx is usually already dead                                                                                                               | A struct with a `ctx context.Context` field; a constructor that keeps it                                                                                                | `containedctx` exists but **is not enabled**                                                           |
| 14  | Goroutine with no stop; `errgroup` without `SetLimit`; input length uncapped | Unbounded goroutines per request is a leak, not concurrency. `SetLimit` caps concurrency, not total work — **both are required**                                                               | Any new `go func(` outside `run()`; `errgroup.WithContext` with no `SetLimit` before the first `Go()`                                                                   | Lifetime analysis. `goleak` catches it at runtime only if a test exercises the path                    |
| 15  | New worker not wired into the shutdown ordering                              | Ordering is: fail readiness → drain HTTP → **then** stop workers → close pools. A worker stopped first drops work handlers are still enqueuing                                                 | New worker in `run()` — check for a shutdown step in the right position. Also check `BaseContext` isn't the signal ctx                                                  | Ordering is semantic                                                                                   |
| 16  | Side effect inside a transaction, or inside a retryable callback             | An HTTP call inside a tx holds a connection for the round trip. On `40001` the callback re-runs and **the customer is charged twice**                                                          | An email/Stripe/HTTP call between `Begin` and `Commit`, or inside an `InTx` closure                                                                                     | Requires knowing the callback retries and the call isn't idempotent                                    |
| 17  | Missing `40001`/`40P01` retry under a raised isolation level                 | Postgres aborts under contention and expects a retry. Without it the isolation level is a latent outage                                                                                        | A new `BeginTx` with raised isolation and no retry wrapper                                                                                                              | Semantic                                                                                               |
| 18  | Swallowed error (`_ = f()`), or `err.Error()` echoed to the client           | The first hides failure; the second leaks table names, query text, and sometimes credentials into a response                                                                                   | `rg '_ = [a-z]'`; `err.Error()` near a write/respond call                                                                                                               | **`errcheck`'s `check-blank` is off by default and unset here**                                        |
| 19  | Unwrapped `return err` at a package boundary; 500 for a user mistake         | An unwrapped error loses the call site. `ctx.Err()` returned as 500 pages the on-call every time a tab closes                                                                                  | `return err` with no `%w` at a package edge; a `default: 500` swallowing validation and cancellation                                                                    | `wrapcheck` is deliberately not enabled (noisy list). Status-code correctness is judgment              |
| 20  | N+1 introduced; migration that locks; missing FK index                       | Each is production-only. **Postgres does not auto-index foreign keys**, and a plain `CREATE INDEX` blocks writes for its duration                                                              | A store call inside a `for … range`; `CREATE INDEX` without `CONCURRENTLY` + `NO TRANSACTION`; a new `REFERENCES` with no index; `GENERATED ALWAYS AS` without `STORED` | Runtime and SQL semantics. The pgx `QueryTracer` count assertion is the durable fix                    |

## Second tier

Cheap to grep, worth a comment when present:

- `AllowOriginFunc` returning `true` — with credentials, any site can act as the logged-in user.
- `fmt.Sprintf` reaching a `Query`/`Exec` — gosec's SQL rules miss it once the string passes
  through a variable.
- Dynamic `ORDER BY` not drawn from an allow-list map.
- `os.Getenv` outside `internal/config`.
- `SELECT *` in a query file — a new column silently widens the API response.
- A webhook handler where middleware touched `r.Body` before the HMAC read, or that returns
  **500 on a bad signature** (buys a three-day retry storm).
- `pgx/v4` in go.mod (unfixed SQLi CVE-2026-41889) or `gorilla/csrf` (unfixed CVE-2025-47909).
- `ReverseProxy.Director` injecting an auth header — deprecated as fundamentally unsafe.

## Fast pre-pass

Run these first to find candidates, then read to confirm. **A grep hit is a candidate, not a
finding** — every one needs the surrounding code read before it's reported.

```bash
rg -n 'context\.Background\(\)' internal/ cmd/ -g '!*_test.go'    # near-perfect signal
rg -n '^\s+ctx\s+context\.Context' internal/                       # ctx in a struct
rg -n '_ = [a-z][A-Za-z]*\(' internal/                             # swallowed errors
rg -n 'err\.Error\(\)' internal/ -A1 | rg -i 'json|write|respond'  # leaked internals
rg -n '&http\.Client\{\s*\}' internal/                             # no timeout
rg -n 'errgroup\.WithContext' -A4 internal/ | rg -v SetLimit
rg -n 'go func\(' internal/                                        # goroutine candidates
rg -n 'CREATE TABLE' db/migrations/                                # then check for FORCE RLS
rg -n 'CREATE POLICY' -A3 db/migrations/ | rg -v 'WITH CHECK'
rg -n 'CREATE INDEX' db/migrations/ | rg -v CONCURRENTLY
rg -n 'set_config' internal/ | rg -v 'true'
rg -n 'StatusForbidden' internal/
rg -n 'fmt\.Sprintf' internal/ -A2 | rg -i 'Query|Exec'
rg -n 'AllowOriginFunc' internal/
rg -n 'os\.Getenv' internal/ -g '!internal/config/*'
```

**Needs reading, not grepping:** rows 2, 5, 6, 7, 9, 11, 15, 16, 17, 19. These turn on
_ordering_, _origin_, or _whether something else in the PR changed too_ — a pattern match finds
candidates but never verdicts. Rows 6 and 15 specifically ask "did the diff update the other
file," which is a two-file comparison.

## What the linter already owns

**Do not report these.** The house `.golangci.yml` catches them, and re-reporting is the fastest
way to become noise:

| Already caught                              | By                              |
| ------------------------------------------- | ------------------------------- |
| `rows.Close()` / `rows.Err()` missing       | `sqlclosecheck`, `rowserrcheck` |
| Response body not closed                    | `bodyclose`                     |
| `err == ErrFoo`, or `%v` where `%w` belongs | `errorlint`                     |
| `nil` returned after a non-nil error        | `nilerr`, `nilnesserr`          |
| HTTP request built without a context        | `noctx`                         |
| Sentinel/type error naming                  | `errname`                       |
| Outdated patterns from the un-learn list    | `modernize`, `exptostd`         |
| Inconsistent slog usage                     | `sloglint`                      |
| Test-assertion mistakes                     | `testifylint`                   |
