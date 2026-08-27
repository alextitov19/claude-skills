# Go data layer

Postgres by default. Verified 2026-08-26.

## Contents

- Driver and pool
- sqlc
- The dynamic query problem
- Migrations
- Transactions
- Postgres specifics
- Caching
- Multi-tenancy

## Driver and pool

**pgx v5 used natively via `pgxpool`, not through `database/sql`.** There is no v6 and no
signal of one. Native mode gets you LISTEN/NOTIFY, `COPY FROM` (10–100x faster than looped
INSERT), real Postgres types instead of `[]byte` round-trips, batch queries, and
`pgx.CollectRows` + `pgx.RowToStructByName` for scanning. Going through `database/sql` costs
all of that and buys only driver-swappability you will never use.

Use the `pgx/v5/stdlib` adapter only where a third-party library demands `*sql.DB` — most
migration tools do, which is fine since migrations aren't a hot path.

**Four of the six pool defaults are wrong for a real service:**

| Setting                 | Default          | Verdict                   |
| ----------------------- | ---------------- | ------------------------- |
| `MaxConns`              | max(4, NumCPU()) | ⚠️ **dangerous**          |
| `MinConns`              | 0                | cold-start spike          |
| `MaxConnLifetime`       | 1 hour           | fine                      |
| `MaxConnLifetimeJitter` | 0                | reconnect thundering herd |
| `MaxConnIdleTime`       | 30 min           | fine                      |
| `HealthCheckPeriod`     | 1 min            | fine                      |

`MaxConns` defaulting to `NumCPU()` is derived from the **app container's** CPU count, which
has nothing to do with the database's capacity. On a 2-core container you get 4 connections and
queue under load; on a 64-core node with 10 replicas you get 640 against a Postgres whose
`max_connections` defaults to 100. It fails in production but not in staging.

**Pool math:** total connections across all instances, workers, migration jobs, and admin
sessions must stay under `max_connections` minus `superuser_reserved_connections`. For OLTP
work small pools win — **10–25 per instance**. Queueing in Go is far cheaper than thrashing
Postgres's process-per-connection model. Past ~100 total, put PgBouncer in transaction mode in
front.

```go
cfg, err := pgxpool.ParseConfig(dsn)
cfg.MaxConns = 20
cfg.MinConns = 2
cfg.MaxConnLifetime = 30 * time.Minute
cfg.MaxConnLifetimeJitter = 5 * time.Minute   // avoids synchronized reconnect storms

// Server-side timeouts pgx does NOT set for you. Without statement_timeout a
// runaway query pins a connection until someone kills the backend by hand.
cfg.ConnConfig.RuntimeParams["application_name"] = "svc-api"
cfg.ConnConfig.RuntimeParams["statement_timeout"] = "15000"
cfg.ConnConfig.RuntimeParams["idle_in_transaction_session_timeout"] = "30000"
cfg.ConnConfig.RuntimeParams["lock_timeout"] = "5000"

pool, err := pgxpool.NewWithConfig(ctx, cfg)
```

⚠️ **The PgBouncer trap.** pgx defaults to `QueryExecModeCacheStatement`, which auto-prepares
statements — **incompatible with PgBouncer in transaction mode**. Behind a transaction pooler
you must set `DefaultQueryExecMode = pgx.QueryExecModeExec`. This fails _intermittently_ rather
than immediately, which is brutal to debug blind.

Every pool knob is also settable via DSN query params (`pool_max_conns`, etc.) — the better
route when the DSN comes from client infrastructure you don't control.

## sqlc

**Confirmed as the standard.** Actively maintained though slowing — one maintainer's pace, not
a funded roadmap.

```yaml
version: "2"
sql:
  - engine: "postgresql"
    schema: "db/migrations" # sqlc parses goose/migrate files directly — one source of truth
    queries: "db/queries"
    gen:
      go:
        package: "db"
        out: "internal/db"
        sql_package: "pgx/v5"
        emit_interface: true # generates Querier, the service seam
        emit_pointers_for_null_types: true # *string beats sql.NullString
        emit_empty_slices: true # JSON gets [] not null
        emit_prepared_queries: false # REQUIRED — see below
        query_parameter_limit: 0 # force param structs, never positional
```

Two of those need justification. **`emit_prepared_queries: false`** is not a preference —
prepared queries break `sqlc.slice()` and collide with PgBouncer. **`query_parameter_limit: 0`**
forces every query to take a struct rather than positional args, so adding a parameter is a
**compile error** instead of silently reordering two same-typed arguments at a call site. That
one setting has prevented more incidents than any other line in the file.

**Real limitations:** dynamic queries (next section) · IN clauses — on Postgres use
`= ANY($1::uuid[])`, and avoid `sqlc.slice()` which exists mainly for MySQL/SQLite · **no
schema drift detection** — sqlc trusts your migration files, so if someone hand-patches a
client's production DB, sqlc happily generates code for a schema that no longer exists. Pair
with a CI check comparing migrations-on-clean-DB against production's `pg_dump --schema-only`.

`sqlc.embed()` is underused — it produces nested structs (`row.Student`, `row.TestScore`)
instead of a 14-field flat struct on joins.

**The field, ranked:** sqlc (default) · **Bob** — the notable 2026 development, a generator
_and_ type-safe query builder from a former SQLBoiler maintainer, and **the only tool that
credibly solves static typing and dynamic queries in one dependency**. Pre-1.0 with breaking
changes between minors, so **watch, don't adopt**; revisit at v1.0. · Jet — type-safe builder,
solves dynamic queries natively, healthy · ent — still v0.x after six years · **SQLBoiler is in
maintenance mode** and now points at Bob.

**GORM, honestly:** by far the most popular and most criticized, and the criticism is largely
correct here — struct-tag behavior failing at runtime rather than compile time, `AutoMigrate`
that must **never** touch client production data, and silent N+1 through lazy associations.
**Not the default.** Acceptable when inheriting a GORM codebase — and then don't rewrite it;
wrap hot paths in raw SQL via `db.Raw()`.

⚠️ **Squirrel is frozen** — no release since March 2023, README badge says "Maintenance" and
"Squirrel is 'complete'." It's the reflexive answer for dynamic SQL and it's the wrong one.

## The dynamic query problem

The most common reason teams abandon sqlc, and **the maintainer's position is settled** —
dynamic support is "not a priority any time soon." Treat it as permanent and design around it.

**Tier 1 — stay in sqlc** for a small fixed set of optional filters via `sqlc.narg()`:

```sql
WHERE org_id = sqlc.arg(org_id)
  AND (sqlc.narg(status)::text IS NULL OR status = sqlc.narg(status))
```

For updates the idiom is `SET name = coalesce(sqlc.narg('name'), name)`.

⚠️ **Honest caveat:** the `IS NULL OR` pattern degrades planning on large tables — Postgres may
build a generic plan that can't prune to the index, so a query that's instant on 10k rows
seq-scans 10M. Cap at roughly three optional filters.

**Tier 2 — a ~30-line accumulator, no dependency.** This is the pattern to reach for on real
search endpoints; it keeps sqlc for the other 95% of queries.

```go
type filters struct {
    conds []string
    args  []any
}

// add appends a condition; cond must contain exactly one %d for the placeholder.
func (f *filters) add(cond string, val any) {
    f.args = append(f.args, val)
    f.conds = append(f.conds, fmt.Sprintf(cond, len(f.args)))
}

// sortable is an allow-list. User input NEVER reaches the SQL string.
var sortable = map[string]string{"created": "created_at", "name": "lower(name)"}
```

**Two load-bearing rules:** values only ever travel as `$n` parameters, and **identifiers —
sort columns, directions — only ever come from a hard-coded allow-list map.** That combination
makes SQL injection structurally impossible while keeping the query fully dynamic.

**Tier 3 — Jet or Bob** when a project is _primarily_ dynamic querying (analytics, reporting).
Don't adopt either for a handful of search endpoints.

## Migrations

**goose.** Best fit for many client projects: plain numbered `.sql` files any developer or
client DBA can read, embedded-FS support so migrations ship inside the binary, a Go API as well
as a CLI, and — critically — **sqlc parses goose migration files directly** as its schema input,
including the `-- +goose` annotations. One source of truth.

golang-migrate is still maintained but slower; fine where already in use. **Atlas** reached v1.x
and is the only tool that can _diff_ a schema and generate migrations from a desired state.
⚠️ **Licensing flag:** the most attractive features — migration linting, safety checks, and
**drift detection** — are the paid ones, at per-developer pricing that adds up across many
client projects.

**Standing rules regardless of tool:**

- Forward-only in production. Write down-migrations, but treat rollback as an emergency, not a
  workflow — rolling back a migration that dropped a column loses data either way.
- Expand-contract for breaking changes: add nullable → backfill → dual-write → switch reads →
  drop old, across separate deploys.
- **Never AutoMigrate.**
- Run migrations as a **separate CI/CD step**, not on app startup, or N replicas race.

⚠️ **The transaction gotcha:** goose and golang-migrate wrap each migration in a transaction.
`ALTER TYPE ... ADD VALUE` cannot be _used_ in the same transaction that adds it, and
`CREATE INDEX CONCURRENTLY` cannot run inside a transaction at all. Both need
`-- +goose NO TRANSACTION`. On any table large enough to matter, index creation **must** be
CONCURRENTLY — a plain `CREATE INDEX` blocks writes for the duration.

## Transactions

**A closure-based transactor that hands the callback sqlc's `*Queries`, so `pgx.Tx` never
crosses a service boundary.**

Reject both alternatives explicitly. **Context-carried transactions** (stashing a `pgx.Tx` in
`context.Value`) are popular and wrong — they make it invisible at a call site whether you're
in a transaction and produce "transaction already committed" bugs that are miserable to trace.
**Threading `*sql.Tx` through every signature** works but poisons every interface.

```go
func (s *Store) InTx(ctx context.Context, fn func(*db.Queries) error) error {
    tx, err := s.pool.Begin(ctx)
    if err != nil { return fmt.Errorf("begin tx: %w", err) }
    defer tx.Rollback(ctx)   // no-op after a successful commit; also fires on panic

    if err := fn(s.Queries.WithTx(tx)); err != nil {
        return err           // caller's error, unwrapped so errors.Is/As still work
    }
    if err := tx.Commit(ctx); err != nil { return fmt.Errorf("commit tx: %w", err) }
    return nil
}
```

**The rule that makes it compose: service methods accept a `db.Querier`, never a `*Store`.** A
service function is then agnostic about whether it's in a transaction, and composition is just
ordinary function calls.

Postgres has no true nested transactions — don't nest `InTx`. For partial rollback, `tx.Begin`
on an existing `Tx` creates a savepoint, which is the right primitive.

**Retry on serialization failure is mandatory** whenever you use SERIALIZABLE or REPEATABLE
READ. Postgres aborts with SQLSTATE `40001` under contention and expects the client to retry;
without it the isolation level is a latent outage. Retry on `40001` and `40P01` (deadlock) with
exponential backoff and jitter, using `pgerrcode` constants rather than string literals.
**The callback must be idempotent** — it will run more than once, so no sending email or
charging cards inside it.

**Isolation:** READ COMMITTED is the default and correct for ~95% of work. REPEATABLE READ when
a transaction reads the same data twice (reports, exports). SERIALIZABLE for invariants
spanning rows that a UNIQUE constraint can't express — always with the retry loop.

**`SELECT ... FOR UPDATE`** beats SERIALIZABLE for the common single-row case: pessimistic
locking has predictable latency and no retry loop. **Lock rows in a consistent order** (e.g.
`ORDER BY id`) to avoid deadlocks. `FOR UPDATE SKIP LOCKED` is the correct primitive for
queue/worker patterns.

## Postgres specifics

**Baseline: PostgreSQL 18.** Worth upgrading clients for asynchronous I/O (up to 3x on
read-heavy scans), **B-tree skip scan** (multicolumn indexes now help queries omitting the
leading equality — retroactively fixes a lot of bad index design), and `EXPLAIN ANALYZE`
including buffers by default.

⚠️ **PG18 breaking default: generated columns are now VIRTUAL, not STORED.** A
`GENERATED ALWAYS AS (...)` clause copied from an older project produces a virtual column that
**cannot be indexed**, silently breaking full-text search. Always write `STORED` explicitly.

**UUIDv7 vs bigint — the old advice has changed.** PG18 ships native `uuidv7()`. UUIDv4's
random distribution caused index-write amplification, which is why "always use bigint" was
right for a decade; **UUIDv7 is time-ordered and appends to the index like a sequence.**

- **UUIDv7** for any entity whose ID appears in a URL or API, is client-generated, or syncs
  across systems.
- **`bigint GENERATED ALWAYS AS IDENTITY`** (not `serial`, which is legacy) for internal
  high-volume append-only tables where the ID never leaves the database.
- **Never expose a bigint PK in a public URL** — it leaks row counts and enables enumeration.

**JSONB is a mistake when** you filter or join on values inside it (no statistics, so the
planner guesses), the shape is actually stable, or you update individual keys frequently (every
update rewrites the whole document). **Rule: if you're writing `->>` in a WHERE clause more
than occasionally, that key should be a column.**

**Indexing rules of thumb:**

1. ⚠️ **Postgres does not automatically index foreign keys.** The single most commonly missed
   index; it makes deletes on the parent slow and lock-heavy.
2. Composite order: equality predicates first, then range/sort columns.
3. Every multi-tenant table's indexes lead with `org_id`.
4. Partial indexes for skewed predicates — `WHERE deleted_at IS NULL` is often 10x smaller.
5. Audit with `pg_stat_user_indexes`; `idx_scan = 0` after a full business cycle means drop it.

**EXPLAIN workflow:** start from `pg_stat_statements` ordered by **`total_exec_time`, not
`mean_exec_time`** — the query that's 5ms but runs 2M times is the problem. Then
`EXPLAIN (ANALYZE, BUFFERS, VERBOSE)` and read for four things: estimated vs actual rows off by

> 10x (stale statistics), a seq scan on a large table, large "Rows Removed by Filter", and
> "Sort Method: external merge Disk" (work_mem too low).

**N+1 detection** — pgx exposes a `QueryTracer`, so build it in with ~20 lines: count queries
per request and assert a ceiling in integration tests. That fails the build the moment someone
introduces a loop-over-rows-with-a-query. The fix is almost always `= ANY($1::uuid[])` or
`sqlc.embed()` with a join.

**Full-text search: default to Postgres.** A `tsvector` generated column (**`STORED`** — see
above) with a GIN index comfortably handles millions of documents. Query with
`websearch_to_tsquery`, which accepts user-facing syntax without throwing on malformed input
the way `to_tsquery` does. Add `pg_trgm` for fuzzy matching and `pgvector` for semantic search
— that combination covers what most clients mean by "search." Reach for Elasticsearch only for
real relevance tuning or beyond ~10–50M documents; the operational cost of a second datastore
nearly always exceeds the gain.

## Caching

**go-redis against Valkey or Redis.** Chosen for ubiquity — every Go developer knows it and the
ecosystem targets it.

**Deviate to rueidis** (now under the Redis org) for high-QPS caching: auto-pipelining and
**server-assisted client-side caching** via RESP3 tracking, which is a genuine architectural
advantage rather than a constant factor. It ships a go-redis-shaped adapter, so migration is
cheap.

**Redis licensing, since it's widely misremembered:** Redis is **tri-licensed from 8.0 onward
(RSALv2 OR SSPLv1 OR AGPLv3)**. AGPLv3 was _added_, making it OSI-approved open source again.
Practically: running Redis as an internal cache inside a client's infrastructure is
unconstrained by any of these — the restrictions bite only on redistribution or offering it as
a managed service. It's a _political_ issue where a client's legal team has a blanket "no SSPL"
rule.

**Valkey is the clean escape hatch** — BSD, Linux Foundation governed, and AWS ElastiCache now
defaults to it and prices it below Redis. Migration cost is essentially zero. **Default to
Valkey on new client infrastructure**, with go-redis as the client since the wire protocol is
the same.

**In-process: otter over ristretto.** Ristretto documents in its own README that it **drops
some `Set` calls** during buffering — a deliberate throughput trade-off, but it means "I just
wrote it, then read it back and got a miss" is expected behavior. Otter has no such caveat.
Use in-process caching for small, hot, slowly-changing data (feature flags, tenant config,
permission matrices) — never for user data, where invalidation across N replicas is unsolvable
without a bus.

**Cache-aside discipline:**

1. **Every key has a TTL.** No exceptions — it's the backstop for every invalidation bug you
   haven't found yet.
2. **Invalidate by deleting, never by updating.** Write-through drifts under concurrent writers.
3. **Version the key prefix** (`v3:`) so a schema change invalidates everything in one deploy.
4. **Cache negative results** with a short TTL, or a hot missing key hammers the database.
5. **`singleflight` around the fill** so a cold key under load produces one query, not 500.
6. **Tenant ID goes first in the key** — `v3:org:{orgID}:invoice:{id}`. Structurally prevents
   cross-tenant cache poisoning and makes prefix invalidation trivial.

## Multi-tenancy

**Shared database, shared schema, row-level `org_id`, enforced by Postgres RLS — not by
discipline.**

Schema-per-tenant multiplies migration cost by tenant count and breaks connection pooling.
Database-per-tenant is right only for contractual data-residency requirements, and should be
priced accordingly.

**The failure mode is a forgotten `WHERE org_id = ?`.** Code review does not reliably catch it,
and it is the worst bug class in SaaS — it ends client relationships. So make it **not a Go
problem.** Three defenses:

### Defense 1: Postgres RLS

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE  ROW LEVEL SECURITY;   -- critical, see below

CREATE POLICY org_isolation ON invoices
  USING      (org_id = current_setting('app.org_id', true)::uuid)
  WITH CHECK (org_id = current_setting('app.org_id', true)::uuid);
```

Three details that matter:

- ⚠️ **`FORCE ROW LEVEL SECURITY` is required** because table owners bypass RLS by default. If
  your app connects as the migration user, **RLS does nothing.** The app must connect as a
  non-superuser, non-owner role. This is the default failure and it's silent.
- **`WITH CHECK`** is what stops an INSERT or UPDATE from _writing_ a row into another tenant.
  `USING` alone doesn't prevent it.
- The `true` second argument to `current_setting` is `missing_ok`: with no tenant set it
  returns NULL, the comparison is NULL, and the policy matches zero rows. **It fails closed.**

### Defense 2: a transactor that cannot be bypassed

```go
// InTenantTx is the ONLY way application code touches tenant data.
// There is no exported pool accessor on Store.
func (s *Store) InTenantTx(ctx context.Context, fn func(*db.Queries) error) error {
    orgID, ok := OrgFromContext(ctx)
    if !ok || orgID == uuid.Nil {
        return ErrNoTenant                      // fail closed
    }

    tx, err := s.pool.Begin(ctx)
    if err != nil { return fmt.Errorf("begin tenant tx: %w", err) }
    defer tx.Rollback(ctx)

    // SET LOCAL semantics: scoped to this tx, so it cannot leak through the pool.
    // set_config is used because SET LOCAL takes no bind parameters.
    if _, err := tx.Exec(ctx,
        "SELECT set_config('app.org_id', $1, true)", orgID.String()); err != nil {
        return fmt.Errorf("set tenant scope: %w", err)
    }

    if err := fn(s.Queries.WithTx(tx)); err != nil { return err }
    return tx.Commit(ctx)
}
```

⚠️ **The non-obvious part: a plain session-level `SET` will leak across tenants through the
connection pool.** That is a data breach, and it's the mistake most teams make first. `SET
LOCAL` (via `set_config(..., true)`) scopes it to the transaction.

**Keep `WHERE org_id = $1` in the SQL anyway** — for the query planner (RLS predicates alone
can produce poor plans) and as defense in depth.

### Defense 3: a CI test that makes it impossible to forget

This is what turns policy into enforcement — a catalog query that fails the build when someone
adds a table without RLS:

```go
func TestEveryTenantTableHasRLS(t *testing.T) {
    rows, err := pool.Query(t.Context(), `
        SELECT c.relname
        FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
        WHERE n.nspname = 'public' AND c.relkind = 'r'
          AND EXISTS (SELECT 1 FROM information_schema.columns col
                      WHERE col.table_name = c.relname AND col.column_name = 'org_id')
          AND (NOT c.relrowsecurity OR NOT c.relforcerowsecurity)`)
    require.NoError(t, err)
    bad, err := pgx.CollectRows(rows, pgx.RowTo[string])
    require.NoError(t, err)
    require.Empty(t, bad, "tables with org_id lacking ENABLE+FORCE row level security")
}
```

**A metadata query over `pg_catalog` is worth more than a hundred hand-written isolation
assertions, because it is exhaustive by construction and cannot rot.** Pair it with the
cross-tenant leak test in `go-testing.md`.
