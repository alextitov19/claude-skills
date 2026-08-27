# Go background work, events, and webhooks

Verified 2026-08-26.

## Contents

- Job queues
- The outbox — mostly, don't build one
- Scheduled work
- Event streaming
- Webhooks in
- Webhooks out
- Long-running HTTP work

## Job queues

**Default: River.** Postgres-backed, so `client.InsertTx(ctx, tx, args, opts)` enqueues the job
**inside the transaction that changed your data.** That single property deletes the entire
outbox problem and the whole "we committed but the email never sent" bug class. It uses
`LISTEN`/`NOTIFY` for low-latency wakeup and `SELECT … FOR UPDATE SKIP LOCKED` for
contention-free fetch — not a naive polling loop. No new infrastructure.

**Honest caveats:** still v0.x and it does break APIs between minors — pin exactly. And several
attractive features are paid — **River Pro** holds workflows, batching, concurrency limits, a
dead-letter queue, _durable_ periodic jobs, and encrypted jobs. Core is MPL-2.0 and genuinely
usable without it; just know the ceiling before promising a client a DLQ. **River UI** is a real
handoff win — a job dashboard you don't have to build.

**Deviate:**

- **asynq** only if the client already runs Redis and nobody will touch the queue code for two
  years. It's coasting (~40 commits in 12 months, 292 open issues), but the **structural flaw is
  worse than the maintenance**: you cannot atomically commit a Postgres row and a Redis enqueue,
  so you get lost jobs or phantom jobs. You need a real outbox to fix what River gives free.
- **Temporal** pays off at exactly one threshold: **multi-step, long-lived workflows with
  compensation** — a payout spanning "hold funds → ship → confirm → release → refund on dispute"
  over days, where you must survive restarts mid-flow and unwind partial work. Below that it's a
  second cluster, a determinism model the client's next developer won't understand, and
  versioning rules that make ordinary refactors dangerous. **Do not use it as a job queue.**
- **Just Postgres + `SKIP LOCKED`** is legitimate at the low end — a `jobs` table and one
  polling goroutine is ~100 lines with transactional enqueue. Move to River the moment you want
  retries with backoff, unique jobs, periodic jobs, or the UI.

🚩 **`RichardKnop/machinery` is dormant** (last commit Nov 2025). Don't start there.

## The outbox — mostly, don't build one

The failure this fixes: `tx.Commit(); go sendEmail()`. Commit succeeds, the process gets SIGTERM
during a deploy, the email never sends and nothing records it. Or the inverse — send first,
commit fails, the customer gets a receipt for an order that doesn't exist.

**If your queue lives in the same Postgres, `InsertTx` _is_ the outbox. Don't build a second
one.**

```go
tx, err := s.pool.Begin(ctx)
defer tx.Rollback(ctx)

order, err := s.q.WithTx(tx).CreateOrder(ctx, in.toParams())

// Same transaction. Rolls back with the order; invisible to workers until commit.
_, err = s.river.InsertTx(ctx, tx, SendReceiptArgs{OrderID: order.ID}, nil)
_, err = s.river.InsertTx(ctx, tx, NotifyWebhookArgs{OrderID: order.ID}, nil)

return order, tx.Commit(ctx)
```

**Build a real outbox table only when the destination is not in your Postgres** — Kafka, NATS,
SQS, or a Redis-backed queue.

```sql
CREATE TABLE outbox (
    id           bigserial PRIMARY KEY,   -- ordering
    aggregate_id uuid NOT NULL,           -- partition key downstream
    event_type   text NOT NULL,
    payload      jsonb NOT NULL,
    published_at timestamptz
);
CREATE INDEX outbox_unpublished ON outbox (id) WHERE published_at IS NULL;
```

The relay claims rows with `ORDER BY id FOR UPDATE SKIP LOCKED LIMIT 100`, publishes, marks
`published_at`, and commits. **Three rules people get wrong:**

1. **The relay is a separate goroutine or process, not a `defer` after commit.**
2. **`SKIP LOCKED` is what makes multiple replicas safe** — they never fight.
3. **Delivery is at-least-once, so the consumer needs an idempotency key.** Publishing and then
   failing to mark is a _normal outcome_, not an edge case.

Drive the loop off `LISTEN`/`NOTIFY` for latency with a one-second ticker as a safety net, and
prune published rows or the table becomes your largest. CDC (Debezium on the WAL) is the
"proper" relay and is overkill for every agency project — a Kafka Connect cluster to avoid
writing 30 lines.

## Scheduled work

🚩 **`robfig/cron` is effectively frozen — last commit January 2021, last tag 2020, 173 open
issues.** Its 14k stars make it look alive in search results; it isn't. It still works, but
don't put it in new client work.

**Default: River's periodic jobs.** If River is your queue, use it for cron too — **it has
built-in leader election**, so with N replicas only the leader inserts the scheduled job.
Distributed cron solved with zero extra machinery, and each run becomes a normal job with
retries, history, and a UI.

⚠️ **The caveat you must know:** open-source River periodic jobs are **stateless — the schedule
lives in the leader's memory — so a job can be skipped across a leader election.** Persisted run
times are Pro. For a nightly report a skip is survivable; for "bill every customer on the 1st"
it isn't.

**Design every scheduled job to be catch-up-safe and the problem disappears regardless of
scheduler**: query for _what hasn't been billed_, not _what is due right now_.

Without River, `gocron/v2` is active and has distributed elector/locker support — but ⚠️ **there
is no Postgres-native locker**, so on a Postgres-only stack you write one:

```go
// Session-level advisory lock. Held until released or the connection drops, so
// a crashed instance frees it automatically. No lease renewal to get wrong.
conn, err := s.pool.Acquire(ctx)     // MUST pin one connection for the lock's lifetime
defer conn.Release()

var got bool
conn.QueryRow(ctx, `SELECT pg_try_advisory_lock($1)`, key).Scan(&got)
if !got { return nil }               // another instance has it. Not an error.

defer func() {
    // WithoutCancel: the unlock must run even when ctx is already done.
    conn.Exec(context.WithoutCancel(ctx), `SELECT pg_advisory_unlock($1)`, key)
}()
```

⚠️ **Do not use `pg_advisory_xact_lock`** here — it releases at transaction end, useless for a
job outliving its transaction. And **this breaks under PgBouncer transaction pooling**, since
session state doesn't survive the connection returning to the pool.

Cloud-native schedulers (k8s CronJob, EventBridge) work but move the schedule _out of the repo_,
which for agency work is usually a downside — it drifts, it's invisible in code review, and the
client's next developer can't find it.

## Event streaming

**Most agency projects never justify Kafka. Say so plainly.** The ladder, in the order to climb:

1. **Postgres `LISTEN`/`NOTIFY` — start here.** Zero new infrastructure. Correct for cache
   invalidation, waking a worker, pushing a UI update. **Limits:** 8000-byte payload cap (send
   an ID, re-read), no persistence — a disconnected listener misses everything — and it fires
   only on commit. Never a queue; use it to _wake_ something that reads a table.
2. **Your job queue.** "Event streaming" in most client projects is one service telling itself
   to do something later. Don't add a broker to fan out to two consumers — insert two jobs.
3. **Redis Streams** if Redis is already there and you want consumer groups with replay.
   `XAUTOCLAIM` handles dead consumers.
4. **NATS + JetStream** — the genuinely underused option. A single ~20MB Go binary with
   persistence, consumer groups, replay, and KV/object stores built in, at _dramatically_ less
   operational burden than Kafka for 90% of what people reach for Kafka to do. **If a project
   needs a broker, this is the default — not Kafka.**
5. **Kafka** only at a real threshold: multiple independent teams consuming the same log,
   retention in weeks so consumers replay history, ordered partitioned throughput at 10k+
   msg/sec, or an org mandate. **If the answer to "who are the consumers?" is "us, and maybe us
   later," it's not Kafka.**

If forced onto Kafka: **franz-go** — pure Go, no cgo, cleanest API. confluent-kafka-go only if
you need Confluent Schema Registry and can accept cgo (which complicates cross-compilation,
Alpine, and `CGO_ENABLED=0` images). ⚠️ **Avoid `segmentio/kafka-go`** — the most-recommended in
stale blog posts, 265 open issues, still v0.x after eight years.

## Webhooks in

**Five steps, this order, no exceptions:** read the **raw body first** (before _anything_ touches
`r.Body`) → verify with `hmac.Equal` → claim the event ID in a unique-constrained table →
enqueue → return 2xx.

⚠️ **The Go bug that eats an afternoon:** any middleware that logs or binds the body leaves
`r.Body` at EOF, `io.ReadAll` returns empty, the HMAC fails, and you blame the secret. Equally
fatal: a `json.Unmarshal` → `json.Marshal` round-trip reorders keys and changes number
formatting, killing the signature. Cap the body with `MaxBytesReader` — it's an unauthenticated
endpoint.

```go
// 1. RAW body first. Nothing else may touch r.Body before this.
body, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 1<<20))

event, err := webhook.ConstructEventWithOptions(body, r.Header.Get("Stripe-Signature"), secret,
    webhook.ConstructEventOptions{Tolerance: 5 * time.Minute})
if err != nil {
    http.Error(w, "bad signature", http.StatusBadRequest)   // 400 stops retries
    return
}

// 3. Claim + enqueue in ONE transaction. Crash-safe either way.
res, err := tx.ExecContext(ctx, `
    INSERT INTO webhook_events (id, source, type, payload) VALUES ($1,'stripe',$2,$3)
    ON CONFLICT (id) DO NOTHING`, event.ID, event.Type, body)
if n, _ := res.RowsAffected(); n == 0 {
    w.WriteHeader(http.StatusOK)   // duplicate delivery — already claimed
    return
}
err = s.jobs.EnqueueTx(ctx, tx, ProcessStripeEvent{EventID: event.ID})
err = tx.Commit()
w.WriteHeader(http.StatusOK)       // 4. Fast 2xx. Zero business logic above this line.
```

**Status codes carry meaning:** **400 on bad signature** (stops retries — a forged request never
becomes valid) and **500 on a DB blip** (keeps them). A 500 on signature failure buys a
three-day retry storm.

**Stripe specifics.** Use `ConstructEventWithOptions` — it handles tolerance, constant-time
compare, and **the multiple-`v1=` case during a 24-hour secret roll** (a hand-rolled verifier
reading only the first `v1=` fails randomly during rotations). ⚠️ **Never set `Tolerance: 0` —
that disables the check rather than tightening it.**

Events that matter for subscriptions: the usual `customer.subscription.*` and `invoice.paid` /
`payment_failed`, plus **the sleeper, `invoice.finalization_failed`** — usually Stripe Tax
needing location inputs. Miss it and the subscription stays active while you cannot bill, i.e.
you serve a customer for free indefinitely. `past_due` should nag, not revoke (Smart Retries are
still running); `canceled`/`unpaid` revoke.

⚠️ **`invoice.created` is a trap** — in live mode, failing to 2xx it delays finalization of _all_
auto-collect invoices by up to 72 hours. Only subscribe if you actually mutate the invoice.

Checkout needs **one idempotent `fulfillCheckout(sessionID)`** called from
`checkout.session.completed`, `async_payment_succeeded`, _and_ the `success_url` landing page —
the customer can lose connectivity before the redirect, so webhooks are mandatory. Checkout also
**blocks the customer's redirect for up to 10 seconds** waiting on your response, which is the
second reason for fast-2xx.

**Stripe does not guarantee ordering.** Two defenses, use both: **re-fetch current state** rather
than trusting the event snapshot for anything gating access, and keep a **per-object watermark**
on `event.created`.

Stripe majors bump roughly every three months, each an import-path rewrite across every file —
budget for it. Test-mode and live-mode `whsec_` values differ _for the same URL_, so a test
secret in prod presents as 100% signature failures; check that first. And **3xx responses count
as failures** — a trailing-slash router redirect is a classic cause.

## Webhooks out

**Build it, don't buy it.** Use the **Standard Webhooks** format so your customers' languages
already have verification libraries and your integration docs become three lines. Wire format:
`webhook-id`, `webhook-timestamp`, `webhook-signature: v1,<base64 HMAC-SHA256>`, over signed
content `{id}.{timestamp}.{body}`.

The pieces that matter:

- **Sign with every non-expired secret and send all signatures in one header.** Without
  multi-secret overlap, rotation means downtime, so customers never rotate and your rotation
  feature is decorative.
- **Exponential backoff with full jitter.** Without jitter a 30-second outage produces a
  synchronized herd on recovery. Something like 5s, 30s, 2m, 10m, 1h, 6h, 24h.
- A `webhook_deliveries` table with **truncated** response bodies — a customer echoing 50MB must
  not eat your database.
- **Dead-letter after the last attempt while keeping the row.**
- **Auto-disable after N consecutive failures and email the customer** — a silently disabled
  endpoint is worse than a noisy one.
- **A replay endpoint** — the one feature that stops your support inbox filling with "can you
  resend those?"

⚠️ **Svix has a live Go blocker:** the v2 tags exist but `go.mod` at those revisions still
declares the non-`/v2` module path, so the proxy rejects them and Go consumers are stuck on v1.
Beyond that it's a paid dependency in your customers' data path. Buy it only for the hosted
customer-facing portal, which is the actual product.

**SSRF on customer-supplied destination URLs is non-negotiable** — see `go-security.md`.

## Long-running HTTP work

**Default: `POST` → 202 Accepted + `Location: /v1/jobs/{id}` + the job body; the client polls
`GET /v1/jobs/{id}`.**

It's the only shape that survives a page refresh, a closed tab, a locked phone, a deploy
mid-job, and a load balancer. **SSE and WebSockets are optimizations layered on top — you still
need the status endpoint for the reconnect case.**

**Why not hold the request open, concretely:** ALB idle timeout defaults to **60s**, Cloudflare
caps origin response around **100s**, and **Heroku hard-caps at 30s, not configurable.** Beyond
timeouts: retries silently duplicate the work, a refresh leaves the user unsure whether it
worked so they click again, and a rolling deploy kills it with no record it ever ran. Raising
the ALB timeout to 300s is a bad trade — every layer now holds state in a TCP connection and you
_still_ have no resumability.

**Status shape:** a closed state machine (`queued → running → succeeded | failed | cancelled`),
an honest `progress`, a **structured** `error` (`code`/`message`/`retryable`, not a string),
**`result` as a URL not a payload** (a 40MB CSV inlined gets re-downloaded on every poll), and
`poll_after_ms` so the server drives cadence and can shed load without a client deploy.

Make the `POST` idempotent via `Idempotency-Key` — double-clicking the button is the most common
way to get two jobs. **Tenant-scope `GET /jobs/{id}`.** Terminal jobs are immutable, so they can
carry `Cache-Control: private, max-age=3600`.

⚠️ **TanStack Query v5 changed the `refetchInterval` signature and the v4 form fails silently:**

```tsx
refetchInterval: (query) => {           // v5: receives the Query, NOT the data
  const job = query.state.data
  if (!job || TERMINAL.includes(job.state)) return false
  return job.poll_after_ms ?? 2000
},
```

**Put the job ID in the URL** (`?job=job_01JQ…`), not component state — that's the entire payoff
for making the job a resource.

**When SSE is worth it:** many progress events, or a product requirement for a smooth progress
bar. The Go gotchas are in `go-http.md`; the one specific to this pattern is the **multi-instance
problem** — the worker is on instance B, the connection landed on instance A. The best answer at
agency scale is to have the SSE handler poll the database every second and emit on change, which
moves the polling server-side where it's cheap. **Sticky sessions are the tempting wrong
answer** — they don't survive the instance being replaced, which is exactly when a three-minute
job is in flight.

**Plain polling has none of this problem, because any instance can answer from Postgres.** That's
an architecture argument for polling, not laziness.
