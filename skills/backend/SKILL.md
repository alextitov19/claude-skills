---
name: backend
description: Designs and builds backend services in Go (primary) and Python (secondary) — HTTP APIs, data layers, background jobs, auth, and the path to production. Use for any server-side work: adding an endpoint, designing a schema or migration, wiring a queue or webhook, setting up auth or multi-tenancy, structuring a new service, hardening one for deploy, or reviewing backend code for correctness. Covers the canonical Go stack, the API contract the TypeScript client is generated from, and the quality gate to run before calling work done.
---

# Backend

Design and build server-side systems, Go first. The goal on every job is a service another
developer can pick up in a year and change safely: obvious structure, an honest API contract,
and failure modes that were thought about rather than discovered.

Two things carry that:

- **Correctness is low-freedom.** Context propagation, error wrapping, goroutine lifetimes,
  tenant isolation, and the quality gate are the same on every project. These are not
  stylistic.
- **Structure is medium-freedom.** How much architecture a service deserves scales with its
  size and lifespan. Five layers of indirection around a CRUD app is as much a failure as no
  layers around a complex domain.

**Ponytail mode**, where it's installed, pushes the same way as the structure rule: no
interface with one implementation, stdlib before a dependency, deletion over addition.
⚠️ It gets no vote on the non-negotiables below. Tenant filtering, context propagation,
graceful shutdown and the contract entry are scope, not ceremony.

Go is the default. Reach for Python only when the reasons in `references/python.md` apply.

## Workflow

### 1. Orient

Read what exists before writing anything. In an existing service, identify: the router and
handler signature, how errors are shaped and returned, the data-access layer (sqlc? an ORM?
raw SQL?), the migration tool, how config and secrets are loaded, the auth middleware, and
whether there is an OpenAPI spec.

**Match the existing conventions.** A second pattern for the same job is worse than an
imperfect consistent one. If a convention is genuinely wrong, say so and propose changing it
everywhere rather than diverging in one file.

For greenfield, go to `references/go-structure.md` and size the structure to the project.

### 2. Contract

**The API contract is the deliverable, not a byproduct.** The TypeScript client is generated
from the OpenAPI spec, so a handler that isn't in the spec — or drifts from it — silently
breaks the frontend and is only discovered by a person.

Before implementing an endpoint, settle: path and method, request and response shapes, error
cases and their status codes, pagination, and auth requirements. Then make the spec and the
handler impossible to disagree — see `references/go-http.md` for how.

**A feature with real design decisions gets a design doc before the spec**: a new service, a
tenancy model, webhook delivery, anything touching money or auth, anything you'd have to defend
in a year. If the **EGM** plugin (Elephant-Goldfish Model) is installed, propose
`egm-brainstorm` → `egm-draft` → `egm-review`. Its reviewers read the draft and the code
without the conversation, which is how they catch the assumption you and the user both stopped
seeing. ⚠️ **EGM skills run only when the user invokes them** (`/egm:egm-review <doc>` in
Claude Code, the skill picker in Codex), so suggest the command instead of trying to call it. A
single endpoint doesn't need this, and `egm-lite` covers refactors and bug fixes. **An EGM
review does not replace the gate in step 5.**

### 3. Model

Data model before handlers. Decide the tables, keys, and constraints; push invariants into
the database where the database can enforce them (foreign keys, unique constraints, check
constraints, `NOT NULL`) rather than trusting application code to remember.

Migrations are forward-only and reviewed like code. A migration that locks a large table in
production is an outage — see `references/go-data.md`.

### 4. Build

Load the reference for the area and use its canonical picks:

- HTTP layer, OpenAPI, middleware, streaming → `references/go-http.md`
- Database, sqlc, transactions, multi-tenancy → `references/go-data.md`
- Structure, DI, interfaces, context, concurrency, shutdown → `references/go-structure.md`
- Background jobs, outbox, cron, events, webhooks → `references/go-async.md`
- Auth, authorization, API security → `references/go-security.md`
- Logging, tracing, config, Docker, deploy, CI → `references/go-production.md`
- Language and stdlib specifics, and what's now obsolete → `references/go-baseline.md`
- Python services → `references/python.md`

### 5. Verify

Run the gate. These are already wired as `make check` where the Makefile snippet from
`~/.claude/templates/go/` is installed:

```bash
golangci-lint run ./...
go vet ./...
go test ./...          # add -race whenever concurrency is touched
govulncheck ./...      # dependency/security pass
```

Passing the gate is necessary, not sufficient. Also confirm by reading:

- Every new query filters by tenant, and a test proves it fails without the filter.
- Every `context.Context` is propagated and actually checked on long operations.
- Every error path returns a wrapped error and a sensible status code — not a 500 for a
  user mistake.
- Every goroutine started has a defined way to stop.
- Every `rows`/`Body` is closed.
- The OpenAPI spec regenerates cleanly and the TS client still compiles.

Report what you ran and what it said. Don't claim a service works because it builds.

## Non-negotiables

These hold on every project regardless of size or client:

- `context.Context` is the first argument, propagated everywhere, and checked on anything
  slow. Never `context.Background()` inside a request path.
- Errors are wrapped with `%w` and inspected with `errors.Is`/`errors.As`. Never compare
  error strings.
- Never start a goroutine without a defined stop. Unbounded goroutines per request is a
  leak, not concurrency.
- Multi-tenant queries filter by tenant at the data layer, where forgetting is impossible —
  not in the handler, where forgetting is one line away.
- Secrets never appear in code, logs, error messages, or the OpenAPI spec.
- Shutdown is graceful: stop accepting, drain in flight, close pools, in that order.
- Every endpoint is in the API contract before it ships.
- Input from a client is untrusted until validated, including internal callers.

## Companions

**Standalone.** Pairs with `pr-review` (which uses this skill's rules as its Go review lens), `optimization` (when something built here turns out slow), `frontend` (the OpenAPI spec is the contract between them), and `cleanup`.

**Third-party, optional:** **EGM** for designing and goldfish-reviewing a feature before the contract step, and **Ponytail** for keeping the code small. Both are handoffs, not requirements.

## References

- `references/go-baseline.md` — language and stdlib in 2026, tooling, and the un-learn list
  of patterns that are now wrong.
- `references/go-structure.md` — project layout, dependency wiring, interfaces, context,
  concurrency patterns and their failure modes, graceful shutdown, configuration.
- `references/go-http.md` — router choice, the OpenAPI contract, middleware order, error
  responses, streaming and realtime, LLM endpoints.
- `references/go-data.md` — pgx and sqlc, migrations, transactions, multi-tenancy, caching,
  Postgres patterns worth knowing.
- `references/go-async.md` — job queues, the outbox pattern, scheduled work, events,
  webhooks in and out.
- `references/go-security.md` — authentication, authorization, and the API security checklist.
- `references/go-production.md` — slog, OpenTelemetry, Sentry, config and secrets, Docker,
  deployment targets, CI.
- `references/go-testing.md` — what to test, testcontainers without a slow suite, fakes over
  mocks, and testing the bugs that actually matter.
- `references/python.md` — when Python is the right call, and the stack to use when it is.

> **Verified August 2026.** Version-pinned claims should be re-checked before relying on them.
