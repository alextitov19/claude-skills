# Database performance

Postgres for Go services (sqlc + pgx v5) on managed hosting. Verified 2026-08-26 against Postgres
18.6, pgx v5.10.0, sqlc v1.31.1, PgBouncer 1.25.2.

**Start here.** In practice the overwhelming majority of performance incidents land on the query layer, and
⚠️ **slow-query logging has never been switched on anywhere** — no `pg_stat_statements`, no
`log_min_duration_statement`, no `auto_explain`. That's the cheapest instrumentation available and
it's a total blind spot.

## Contents

- The three things that matter
- Finding the slow query
- Reading EXPLAIN
- Indexing
- N+1 in Go
- Connection pooling
- Quietly expensive patterns
- When to change the architecture

## The three things that matter

At tens of thousands to low millions of rows on managed hardware, **three things account for ~80%
of real slowness**:

1. ⚠️ **A missing index, most often on a foreign key.** Postgres auto-creates an index for PRIMARY
   KEY and UNIQUE. It creates **nothing** for `REFERENCES`. Every unindexed FK makes the child-side
   join a seq scan **and makes every `DELETE` on the parent a full scan of the child** to check the
   constraint — which is the classic "why does deleting one customer take four minutes."
2. **N+1 in a Go `for` loop.** sqlc has no lazy loading, so there's no ORM to blame — but a loop
   calling a query 200 times is 200 round trips. At 1.5ms RTT that's 300ms for a query that
   individually looks fast, **and therefore hides from mean-time sorting.**
3. **A pool sized wrong** — almost always too _high_.

**Do not tune `work_mem` before you have checked foreign key indexes.**

Two repos here have concentrated N+1s (10 and 11 sites), and three have **no pool configuration at
all**. Both are on the list above.

## Finding the slow query

### `pg_stat_statements`, on, everywhere

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

⚠️ **Sort by `total_exec_time`, not `mean_exec_time`.** This is the whole point:

- A report at **4,000ms × 3 calls/day = 12s/day**. Slowest by mean, and irrelevant.
- A row lookup at **1.8ms × 900,000 calls/day = 27 minutes/day** of server time. Never appears in a
  mean-time sort, and it is what's making your p95 bad.

**An N+1 is invisible to mean sorting by construction** — each query is genuinely fast. The
signature is high `calls` with `rows_per_call ≈ 1`.

```sql
SELECT substring(query, 1, 120) AS query,
       calls,
       round(total_exec_time::numeric, 1) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       round(100 * total_exec_time / sum(total_exec_time) OVER (), 1) AS pct_total,
       round(rows::numeric / NULLIF(calls, 0), 1) AS rows_per_call
FROM pg_stat_statements
WHERE query NOT LIKE '%pg_stat_statements%'
ORDER BY total_exec_time DESC
LIMIT 20;
```

`pct_total` is the number to lead with in a client conversation: _"this one query is 34% of all
database time."_

⚠️ **Column rename in PG 17:** `blk_read_time` → `shared_blk_read_time`. Saved queries break on 17+.

**Reset before a measurement window** — cumulative-since-forever stats are dominated by last
month's backfill: `SELECT pg_stat_statements_reset();`

### The other two layers

**`log_min_duration_statement = '500ms'`** gives you individual bad executions **with their actual
parameter values** — that's how you find the one tenant with 40,000 rows whose plan flips. Never
set it to 0 on production. Pair with `log_lock_waits`, because a "slow query" that is actually a
lock wait is a different bug entirely.

**`auto_explain`** gives you the plan that actually ran in production, which is frequently not the
plan you get by hand. ⚠️ **Set `log_analyze = on` but `log_timing = off`** — you keep actual row
counts per node (what exposes planner misestimation) and drop the per-node clock reads, which the
docs warn "can have an extremely negative impact on performance."

**Provider reality:**

|                      | Heroku                                                         | DigitalOcean                         | RDS                           |
| -------------------- | -------------------------------------------------------------- | ------------------------------------ | ----------------------------- |
| `pg_stat_statements` | Extension; Diagnose tab on Standard+ — ⚠️ **not on Essential** | ✅ Supported, PG 14–18               | ✅ Usually already preloaded  |
| `auto_explain`       | ✅ Full CLI control                                            | ❌ **Not supported**                 | ✅ Via custom parameter group |
| Connection limit     | Essential 20 · Standard-0 200 · Standard-2+ 500                | **25 per GiB RAM, minus 3 reserved** | Formula on instance memory    |

⚠️ `heroku pg:outliers` relies on `heroku-pg-extras`, which is **archived**. Run the SQL directly.

## Reading EXPLAIN

**`EXPLAIN (ANALYZE, BUFFERS)` — never plain `EXPLAIN`.** On PG 18 `BUFFERS` is automatic; write it
anyway so your notes work on 14–17.

⚠️ **Why BUFFERS is non-optional: timings lie.** Run cold you get 2000ms, "fix" something, run warm
you get 40ms, and declare victory over nothing. **Buffer counts are stable, cache-independent units
of work** and comparable across runs and machines. **A fix that doesn't reduce buffer counts didn't
fix anything.** Buffers are 8KB, so `read=50000` ≈ 400MB off disk.

`ANALYZE` **actually executes** — wrap writes in `BEGIN; … ROLLBACK;`.

**Read the tree inside-out, bottom-up.** `cost=` is arbitrary planner units, useful only for
comparing two plans of the same query — never optimize the cost number. `actual time` is
**per-loop and cumulative**, including children. Total work is `rows × loops`.

**The five things to look for:**

**1. Rows estimate vs actual divergence — the root cause behind most bad plans.** `(rows=210)` with
`(actual rows=8134)` is a 39× underestimate; the planner chose a nested loop believing 210. **Fix
the estimate, don't fight the plan:** `ANALYZE tablename` (stale stats, free, often the whole
answer) → raise `SET STATISTICS` on a skewed column → **`CREATE STATISTICS` for correlated
columns**, which is genuinely underused. Postgres assumes independence, so `WHERE city = 'Boston'
AND state = 'MA'` is estimated as `P(city) × P(state)` — badly low, because city determines state.

```sql
CREATE STATISTICS stat_addr (dependencies, ndistinct) ON city, state FROM addresses;
ANALYZE addresses;
```

**2. `Seq Scan` with a high `Rows Removed by Filter`** — reading a million rows to throw away
998,000. But **don't reflexively kill every seq scan**: on a 5,000-row lookup table it's correct
and faster than an index scan.

**3. Nested Loop with a high `loops` count** — fine if the inner side is an index scan on a small
table; a quadratic disaster if it's a seq scan, and usually caused by (1).

**4. `Sort Method: external merge Disk:`** — the sort didn't fit `work_mem`. ⚠️ Raise `work_mem`
**per session or role, never globally** — it's per sort node per connection, so 256MB × 40
connections × 3 sorts is how you OOM a managed instance.

**5. `Hash Join … Batches: 8`** — the hash didn't fit, so Postgres made 8 passes. `Batches: 1` is
what you want.

**Tooling:** explain.depesz.com colors by exclusive time and estimate-vs-actual ratio, which puts
finding #1 in front of you. explain.dalibo.com is the best visual tree and **ships a standalone
offline HTML build — use that one for client data**, since the hosted versions store submitted
plans. ⚠️ Plans contain table names, column names, and with `VERBOSE` the filter constants.

## Indexing

**Index every foreign key first.** Find the missing ones:

```sql
SELECT c.conrelid::regclass AS child_table, a.attname AS fk_column,
       pg_size_pretty(pg_relation_size(c.conrelid)) AS table_size
FROM pg_constraint c
JOIN LATERAL unnest(c.conkey) WITH ORDINALITY AS k(attnum, ord) ON true
JOIN pg_attribute a ON a.attrelid = c.conrelid AND a.attnum = k.attnum
WHERE c.contype = 'f'
  AND NOT EXISTS (
    SELECT 1 FROM pg_index i
    WHERE i.indrelid = c.conrelid
      AND (i.indkey::smallint[])[0] = k.attnum AND k.ord = 1)
ORDER BY pg_relation_size(c.conrelid) DESC;
```

The `indkey[0]` check matters: an index on `(status, customer_id)` does **not** serve the FK check.

**Index types, honestly:**

- **B-tree** — the right answer ~90% of the time.
- **Partial** — reach for this more than you do. A soft-delete column (`WHERE deleted_at IS NULL`),
  a status you only ever query one value of. Often the difference between an index that fits in RAM
  and one that doesn't. ⚠️ The planner must _prove_ the query implies the index predicate — write
  `WHERE status = 'pending'` literally; `WHERE status = $1` will **not** match.
- **Covering (`INCLUDE`)** — enables index-only scans. ⚠️ **But visibility comes from the visibility
  map, which VACUUM maintains**, so on a write-heavy table it silently degrades to a normal index
  scan plus heap fetches. **Check `Heap Fetches: 0` in EXPLAIN** or you built it for nothing.
- **GIN** — jsonb containment, full-text, arrays, trigram `LIKE '%x%'`. Large and slow to update.
  ⚠️ Don't use GIN on jsonb when you always query one fixed key — a B-tree on an expression
  (`((payload->>'user_id'))`) is far cheaper.
- **BRIN** — **default no at this scale.** It needs an append-only table with genuine physical
  correlation and tens of millions of rows before B-tree size is a real problem.

**Multi-column order: equality columns first, most selective first, range/sort column last.**

```sql
CREATE INDEX CONCURRENTLY idx_orders_tenant_status_created
  ON orders (tenant_id, status, created_at DESC);
```

PG 18's **skip scan** softens this — a multi-column index can now be used when the leading column
is unconstrained — but only when that leading column is **low-cardinality**. It is not permission
to stop thinking about column order.

⚠️ **`CREATE INDEX CONCURRENTLY` is mandatory on a live table.** A normal `CREATE INDEX` locks the
table against writes — on a million-row table that's minutes of every write blocking, which is an
outage. Three things bite: **it cannot run inside a transaction block**, so your migration tool
must be told · it's slower and stalls behind long-running transactions · **on failure it leaves an
INVALID index that costs write overhead and serves no reads.** Always check afterward:

```sql
SELECT c.relname FROM pg_index i JOIN pg_class c ON c.oid = i.indexrelid WHERE NOT i.indisvalid;
```

**The write cost of over-indexing is real:** every index is maintained synchronously inside your
transaction and generates WAL. ⚠️ **Indexes also defeat HOT updates** — index a column the app
updates frequently (`last_seen_at`, `status`) and every update becomes a full tuple write plus an
entry in every index. **An index must be justified by a query on your top-20 list.**

## N+1 in Go

A real one, from a Go service's supplier-pricing store:

```go
for i := range out {
    lines, err := s.q(ctx).Query(ctx,
        `SELECT item_code, item_name, price FROM supplier_price_list_lines WHERE list_id = $1`,
        out[i].ID)
    // ...
}
```

And a worse one at `settings.go:79` — a per-row `count(*)` with `$2 = ANY(branch_access)` on an
array column, so it's N queries each doing a sequential scan. (It also discards the scan error with
`_ =`, so a failure silently yields zero.)

**Spot it:** a query call inside a `for` / `range` · high `calls` with `rows_per_call ≈ 1` in
`pg_stat_statements` · 200 sibling DB spans under one HTTP span in a trace.

### Fix 1 — `= ANY($1)`, the default

Verified against sqlc v1.31.1's own pgx/v5 fixtures: **under pgx/v5 this generates a plain
`[]int64` with no wrapper type**, because pgx encodes Go slices to Postgres arrays natively.

```sql
-- name: GetCustomersByIDs :many
SELECT id, name FROM customers WHERE id = ANY(@ids::bigint[]);
```

```go
seen := make(map[int64]struct{}, len(orders))
ids := make([]int64, 0, len(orders))
for _, o := range orders {
    if _, ok := seen[o.CustomerID]; ok { continue } // dedupe — orders repeat customers
    seen[o.CustomerID] = struct{}{}
    ids = append(ids, o.CustomerID)
}

byID := make(map[int64]GetCustomersByIDsRow, len(ids))
if len(ids) > 0 {
    custs, err := s.q.GetCustomersByIDs(ctx, ids)
    if err != nil { return nil, fmt.Errorf("get customers: %w", err) }
    for _, c := range custs { byID[c.ID] = c }
}
```

201 round trips → 2. **It also sidesteps the `IN (...)` plan-cache explosion:** `IN ($1,$2,$3)` and
`IN ($1,$2,$3,$4)` are _different_ normalized queries, so a variable-length IN-list creates
unbounded entries in `pg_stat_statements` and unbounded prepared statements in pgx's cache.
`= ANY($1)` is one shape forever. Chunk at ~1,000 ids per call.

### The other three

**JOIN** for many-to-one (order → customer) — one round trip. ⚠️ For one-to-many it **multiplies
rows**: 200 orders × 12 items = 2,400 rows with every order column repeated.

**`LATERAL`** for top-N-per-group, which JOINs cannot express. ⚠️ Needs an index on
`(customer_id, created_at DESC)` or you get a seq scan per customer — the same N+1, moved into the
database.

**`json_agg`** for genuinely nested responses. ⚠️ `COALESCE(..., '[]'::json)` is not optional, and
you lose sqlc's compile-time typing for the nested part.

⚠️ **Don't "fix" an N+1 with goroutines.** Running 200 queries concurrently doesn't remove the 200
queries — it fires them at a pool of 10 connections and you get starvation plus a harder-to-debug
version of the same problem.

## Connection pooling

```go
cfg.MaxConns = 10
cfg.MinConns = 2
cfg.MaxConnLifetime = 30 * time.Minute
cfg.MaxConnLifetimeJitter = 5 * time.Minute // avoid a synchronized reconnect storm
cfg.MaxConnIdleTime = 5 * time.Minute
```

pgxpool defaults: `MaxConns` = max(4, NumCPU), `MinConns` 0, `MaxConnLifetime` 1h, `MaxConnIdleTime`
30m. All settable from the DSN (`pool_max_conns`, `pool_max_conn_lifetime`, …), which is cleaner.

**Sizing: `MaxConns ≈ (2 × database vCPU) + 1–2`, divided across all instances.** A 2-vCPU database
wants roughly 4–8 connections per instance.

⚠️ **More connections makes things slower, and this is the counterintuitive part.** Postgres uses
**one OS process per connection**. Beyond what the CPUs can run concurrently you add
context-switching, per-connection `work_mem` allowances, lock contention, and snapshot overhead.
**With 10 connections, query #11 waits 2ms and then runs at full speed. With 100, all 100 run at
1/10th speed and every one is slow** — same throughput, ten times the p95.

**The right response to "we're running out of connections" is almost always a _smaller_ pool plus
PgBouncer, not a bigger `max_connections`.**

**Export `pgxpool.Stat()`** — `EmptyAcquireCount` climbing with material `AcquireDuration` means
you're queueing, and the cause is usually a slow query holding connections.

**Always set a per-query timeout**, plus `statement_timeout` and
`idle_in_transaction_session_timeout` on the role — an idle-in-transaction session holds a
connection _and its locks_ indefinitely and is a top cause of "everything is suddenly slow."

### PgBouncer + pgx — the advice most posts still get wrong

pgx defaults to `QueryExecModeCacheStatement`, which creates **server-side named prepared
statements**. That was historically incompatible with transaction-mode PgBouncer.

**But PgBouncer 1.21 added protocol-level prepared statement support, and 1.24 turned it on by
default** (`max_prepared_statements = 200`). So:

- **PgBouncer ≥ 1.24 → leave pgx on its default.** You get single-round-trip execution through a
  transaction-mode pooler.
- **Below 1.21, or unverifiable → `default_query_exec_mode=exec`.** ⚠️ **Not `simple_protocol`**
  (pgx says prefer `exec`), and ⚠️ **not `describe_exec`** — its two round trips are explicitly
  warned against with poolers that switch connections between them.

⚠️ **DigitalOcean's pool mode cannot be changed after creation**, and their PgBouncer version isn't
documented — verify empirically or set `exec` and stop worrying. Also: `pg_dump` through a
transaction-mode pool errors; point backups at the direct connection.

**You probably don't need PgBouncer at this scale** unless you're on Heroku Essential's 20
connections. It's a real operational component with real failure modes.

## Quietly expensive patterns

**`SELECT *`** — defeats index-only scans, ships wide TOASTed columns you never render, and ⚠️
**breaks pgx's statement cache on schema change** (adding a column can produce a burst of errors on
deployed instances). Fine for single-row PK lookups; use explicit columns on list endpoints.

**`OFFSET` pagination is O(n)** — page 500 reads and discards 10,000 rows, and it's **incorrect
under concurrent writes** (an insert shifts every later page, so users see duplicates). Use keyset:

```sql
WHERE tenant_id = $1 AND (created_at, id) < (@after_created_at, @after_id)
ORDER BY created_at DESC, id DESC LIMIT $2;
```

The **row-value comparison** is the trick — a single tuple comparison the B-tree evaluates
directly, far better than the hand-rolled `OR` form. Every page is O(limit). Keyset can't do "jump
to page 47"; if the UI needs that, cap the offset and add search — that's a product fix.

**`COUNT(*)` reads every row.** In order of preference: **don't count** (fetch `LIMIT 21` for a page
of 20 — if you got 21 there's a next page; this is right most of the time) · approximate from
`pg_class.reltuples` and render "~1.2M" · cap it (`SELECT count(*) FROM (SELECT 1 … LIMIT 1001)`,
because "1,000+" is as useful as "1,247,891").

**`DISTINCT` right after a JOIN is a bug being suppressed.** Use `EXISTS` — a semi-join that stops
at the first match and never duplicates, so nothing needs deduplicating.

**`ORDER BY` without a matching index** sorts the entire filtered set to return 20 rows. With a
matching index the plan stops after 20.

**TOAST** — large `text`/`jsonb` moves to a side table with an extra lookup and decompression per
row. **Not selecting the column skips TOAST entirely**, which is the biggest argument for explicit
column lists. Never sort or filter on a large TOASTed value.

## When to change the architecture

Stop tuning when the plan uses the right index, buffer counts are near the minimum for the rows
involved, and it's still too slow. Then, in this order, stopping as soon as it's fast enough:

1. **Move it out of the request.** A PDF export, a 200k-row CSV, a bulk email — enqueue it, return
   `202` with a job ID. **The cheapest architectural fix and the most underrated.** River is the
   right default here: Postgres-backed, uses pgx directly, and **transactional enqueue** eliminates
   a whole class of consistency bug.
2. **Cache** — with two rules: **TTL beats invalidation** (60 seconds on a dashboard is almost
   always acceptable and a fraction of the complexity), and **cache the expensive computation, not
   the row.** Caching `GetUser(id)` saves 1ms and adds a consistency bug.
3. **Materialized views** for expensive aggregates over slow-changing data. ⚠️ `REFRESH … CONCURRENTLY`
   **requires a UNIQUE index on the view** and cannot run in a transaction block — but a plain
   `REFRESH` takes an ACCESS EXCLUSIVE lock, so **all reads block for the whole refresh.**
4. **Read replicas** solve exactly one problem: read _volume_ competing with writes. ⚠️ **They do
   not make an individual slow query faster.** And you must design for replication lag —
   read-your-own-writes breaks. A real refactor; don't do it to avoid adding an index.
5. **Resize the database.** If the working set doesn't fit in RAM, no query tuning fixes that.
   Check the cache hit ratio; below ~95% on OLTP you're going to disk constantly. Two hours of your
   time costs more than a year of the next tier — recommend the upgrade plainly.

⚠️ **PG 14 goes EOL 2026-11-12.** If a client is there, that's a scheduled upgrade, not optional.
