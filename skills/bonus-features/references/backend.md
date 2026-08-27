# Backend catalog

Client-visible backend additions for Go (chi, sqlc, pgx, Postgres) on Heroku / DigitalOcean / EC2.
Versions verified 2026-08-26.

## Contents

- Two rules that decide everything
- The five, if you can only do five
- Exports
- Audit trail
- Admin tooling
- Search
- Email and notifications
- Bulk operations and imports
- Webhooks
- Scheduled reports
- Data safety
- Usage visibility
- Looks cheap, isn't

## Two rules that decide everything

⚠️ **A backend addition earns a place here only if there is a screen, an email, or a file the client
can point at.** "We added an audit table" is backend work. "You can see who changed this invoice" is
a bonus feature. Several items below are the same code with and without the surface — **the surface
is what you're selling, and it's usually 30–40% of the effort.** Budget it.

⚠️ **Every item here that touches export, search, or admin is a place where the tenant filter gets
forgotten**, because those paths get written outside the normal repository layer. **Exports and
admin views are the two most common cross-tenant leaks in agency codebases.** Check the scoping on
every one of them before shipping.

## The five, if you can only do five

1. **Scheduled report email** — 4–8h. **Nothing else here keeps working for you after handover.** It
   reuses queries that already exist, so the marginal cost is a template and a periodic job, and it
   lands in the inbox of the person who approves your next invoice. It's also the item most likely
   to be forwarded, which is free business development. The only reason it isn't universally done is
   that it feels too small to propose.
2. **CSV export on every list view** — ~1 day for a generic streaming exporter plus all the lists.
   The most-requested post-launch feature, and **each instance eliminates a recurring unbilled
   support request.** Effort is sublinear: the fifth list costs 45 minutes.
3. **Audit trail with a readable activity feed** — 4–8h for the visible version. Best
   perception-per-hour ratio here, and it ranks this high mainly because **one table pays for three
   features**: version history and restore become near-free, and safe impersonation becomes
   defensible.
4. **Bulk actions on list views** — 4–8h. Deliberately separate from imports. Selecting 40 rows and
   archiving them in one click is **the largest felt time-saving per hour of work in this catalog**,
   and unlike import it has no parsing, no encoding, and no dry-run. Clients describe it as "you made
   the app faster."
5. **Soft delete with restore / undo** — 4–8h. Ranked on behaviour change: it removes the fear that
   makes clients cautious, and **caution is what makes a demo go badly.**

**Excluded deliberately:** PDF exports (high value, but design iterations eat days) · impersonation
(genuinely valuable, but the safe version is 1–2 days with real security risk — a scoped feature,
not a bonus) · webhooks (excellent value, but worth zero to a client with nothing to integrate —
ask first).

## Exports

**CSV** · 2–4h for the first entity, ~45min each after with one generic streaming exporter · stdlib
`encoding/csv` straight to the `ResponseWriter`. Iterate `pgx.Rows` and write row-by-row — **never
build a `[][]string`.** Flush every ~500 rows so the download starts immediately; a 20-second wait
with no feedback reads as broken.

⚠️ **Write a UTF-8 BOM (`\xEF\xBB\xBF`) first.** Without it Excel on Windows mangles every accented
character, and the client notices within an hour.

**Excel** · `excelize/v2` **v2.11.0** (pin at or above — that release fixed three CVEs). Use
`StreamWriter` past a few thousand rows. ⚠️ **Rows must be written in ascending order, `Flush` is
mandatory, and stream-mode cannot be mixed with normal-mode calls on the same worksheet** — so
column widths, merges, and styles must all be decided _before_ you write data. Discovering that
mid-implementation means a rewrite.

**PDF** · two families, chosen deliberately: `maroto/v2` **v2.4.1** for invoices and receipts
(programmatic, no external process), or **HTML→PDF via Gotenberg 8 / chromedp** for anything that
should look like the product — because you reuse the frontend's real CSS instead of re-describing
the design in Go. ⚠️ **Gotenberg is a container**: fine on DO/EC2, awkward on Heroku.

⚠️ **The presigned-URL trap that produces a real bug:** with IAM _user_ credentials the max is 7
days, but with _temporary_ credentials the URL dies when the credentials do — **`AssumeRole` defaults
to 1 hour**, regardless of the expiry you requested. An export link emailed on Friday 403s on
Monday. Either sign with a dedicated long-lived key, or serve downloads through your own
authenticated handler — which also lets you log who downloaded what.

⚠️ **Heroku kills a request at 30 seconds (H12).** Any synchronous export past a few thousand rows
must be a background job.

⚠️ **Three bugs that get shipped, fixed, and then shipped again — don't:**

- **Download with the bearer token, not a bare navigation.** A plain `window.location` to the export
  URL drops the auth header and 401s.
- **Exports must honour the active filter.** The user exported what they were looking at, not the
  whole table. This is the most common complaint.
- **Write calendar dates as dates, not midnight-UTC timestamps** — otherwise every date is off by one
  for half the world.

**The real trap isn't the code, it's the formatting.** Excel eats leading zeros, turns long IDs into
scientific notation, and reinterprets dates by the viewer's locale. **Clients spot this instantly
and it makes the whole export look untrustworthy.** Force text formatting on ID-like columns, use
ISO dates, and open the file in actual Excel before shipping.

## Audit trail

**Application-layer beats trigger-based for the visible feed**, and this is the decision that
matters more than the schema. A trigger gives you a column diff, and **a column diff is not
something a client can read** — `status: "pending" → "paid"` next to twelve other changed columns is
noise. What sells is a sentence: _"marked invoice #142 as paid."_ Write the audit row inside the
same transaction, carrying a **domain verb** plus the jsonb diff.

If a client has a genuine compliance requirement, run both: triggers for completeness, app-layer for
the feed. With triggers, set the actor on the connection — `SET LOCAL app.actor_id = '…'`, read via
`current_setting('app.actor_id', true)` — or ⚠️ **the trigger knows what changed and nothing about
who, which is exactly the question being asked.**

**Cover the 5–10 mutations a human cares about. Do not try to cover every table.**

**Four rules worth adopting wholesale**, each of them usually learned the expensive way:

- **Read-only in the admin — no add, change, or delete** — so the trail is _forensically clean_.
- ⚠️ **The audit write must never raise and never block the flow it records.** An audit failure that
  fails a customer's payment is a far worse bug than a missing audit row.
- **PII-redacted** at write time.
- **It needs a CSV export of itself.** The client asks for one the first time compliance does.

⚠️ **Traps:** a jsonb snapshot of every row on every update **will outgrow the table it audits within
months** — prune on a schedule or partition by month from day one · **PII and secrets land in
`old_record` by default**, so use a per-table column **allowlist**, never a denylist · and an
activity log showing "Record updated" with no human string gets looked at once and never again,
which means you paid the storage cost for zero perceived value.

## Admin tooling

**Three separate features people lump together, with very different risk.**

**Read-only internal view — do this first.** Staff-gated list and detail over the 3–5 core entities,
with search and the audit feed embedded. 4–8h. **Cuts your own support burden as much as theirs, and
it can't break anything.**

⚠️ **Impersonation is genuinely dangerous.** 2h for the naive version, **1–2 days for the version
that survives a security review — and that gap is the point.** The rules:

- **Never mint a token that simply _is_ the target user.** Keep the admin's real session and add a
  separate `impersonating_user_id`, so every request carries both actor and subject.
- ⚠️ **Authorize as the subject, audit as the actor.** Otherwise your audit log tells the client
  their user did something the user never did — **worse than having no audit log.**
- ⚠️ **POST with a CSRF token to start, never a GET link.** A GET endpoint is one-click account
  takeover.
- Hard expiry, 15–30 minutes, independent of the normal session.
- **Read-only by default.** Most support cases only need to see.
- **Never impersonate a peer or higher admin, and never across tenants** without a separate check —
  both are privilege-escalation paths.
- A persistent, unmissable banner with an exit button. Not a subtle badge.

Also: impersonation silently corrupts analytics and audit for everyone downstream, and under
GDPR/SOC2 there's usually a consent or notification expectation. **Ask before building — some
clients will say no.**

⚠️ **Do not build a generic table editor.** It's a week of work and a foot-gun that lets someone
violate every invariant the code enforces. Build **3–5 named actions** that call the same domain
code the app calls — "resend invite", "retry failed import", "recalculate totals", "unlock account".
1–2h each, safe by construction, and they cover ~90% of what actually goes wrong.

## Search

**The built-in path**, 3–6h for one entity done well:

```sql
ALTER TABLE docs ADD COLUMN search tsvector
  GENERATED ALWAYS AS (to_tsvector('english', coalesce(title,'') || ' ' || coalesce(body,''))) STORED;
CREATE INDEX ON docs USING GIN (search);
```

⚠️ **Parse with `websearch_to_tsquery`, not `to_tsquery`.** It accepts quoted phrases, `OR`, and
leading `-`, and — per the docs — **never raises a syntax error**, so it's safe on raw user input.
`to_tsquery` throws on an unbalanced quote and 500s your endpoint.

Rank with `ts_rank_cd`, weight fields with `setweight` (title A, body B). Typo tolerance and
substring via `pg_trgm`.

⚠️ **`ts_headline` output is documented as XSS-unsafe.** Escape or sanitize before rendering.

⚠️ **`pg_search` (ParadeDB, real BM25) is a compiled extension and is not available on Heroku
Postgres or DigitalOcean Managed Postgres.** Both allow only a fixed extension list. **Check the
client's actual database before promising anything** — on managed Postgres your ceiling is built-in
FTS plus `pg_trgm`, and the next step up is an external engine on a droplet, which is a different
and larger conversation.

**Built-in FTS is enough when:** single language, up to a few million rows, users searching for
something they know exists, no relevance expectations beyond "the thing I typed is at the top."

## Email and notifications

**Transactional email that looks designed** · 1 day for a template system plus 3–4 templates, ~1h
each after · author in **MJML**, and ⚠️ **compile at build time, committing the resulting HTML** —
runtime compilation via WASM has no filesystem access, so `<mj-include>` is silently ignored, and
it's significantly slower.

⚠️ Outlook renders with Word's engine, which is the entire reason MJML exists. Dark mode inverts
logos — supply a transparent-background mark. Always send a plain-text part and a `List-Unsubscribe`
header.

**Delivery visibility** · 3–5h on SES · a configuration set with an event destination, passing the
config set name on every send. Events: Send, Delivery, Bounce, Complaint, DeliveryDelay,
RenderingFailure, Reject, Open, Click. Wire config set → SNS → your API → an `email_events` table →
a status column on the admin screen. Remember to handle SNS's subscription-confirmation POST or
nothing ever arrives.

⚠️ **The trap that makes this cost 3× when retrofitted: you must store the provider's message ID at
send time.** Without it, the events arriving later can't be joined to anything.

⚠️ **Mailjet webhook signing is unverified** — their docs are JS-rendered and the Go SDK doesn't
cover the Event API. Until confirmed, **treat Mailjet callbacks as unsigned**: use a long random
secret path segment and validate that the payload references a message ID you actually sent.

## Bulk operations and imports

⚠️ **These are two features with a 10× cost difference. Split them before quoting.**

**Bulk operations** · 4–8h · checkboxes on a list → archive / assign / tag / change status for 40
rows, with a "40 items updated · Undo" toast. **Do this before imports every time.** Run it in one
transaction with a sane cap, and make partial failure visible rather than silent.

**CSV import** · ⚠️ **3–5 days for the first entity. Quote it as a scoped feature, never as a
bonus.** See the underestimation section. The design that works: upload → parse into `import_batches`
and `import_rows` staging → bulk-load with pgx `CopyFrom` → validate every row and classify as
create/update/skip/error → **dry-run preview** ("312 new, 88 updates, 14 errors") with a downloadable
CSV of just the failures → confirm → set-based upsert from staging.

**The preview is what makes it a client-facing feature rather than a scary black box — and it's also
what doubles the work**, because you run the entire apply path with the writes turned off.

## Webhooks

1–2 days for signing, queue, retries, and a delivery log. **Follow the Standard Webhooks spec** —
its value isn't the crypto, it's that the client's developer verifies your payloads with an
off-the-shelf library instead of reading your docs.

- Headers `webhook-id`, `webhook-timestamp`, `webhook-signature`.
- **Signed content is `{id}.{timestamp}.{payload}`** — literal periods, over the exact raw body bytes.
- HMAC-SHA256, base64, formatted `v1,<sig>`. Secrets prefixed `whsec_`.
- **Zero-downtime rotation:** sign with both secrets, send both signatures space-delimited.

⚠️ **SSRF is the big one.** The client supplies the URL. Resolve DNS yourself and reject
private/loopback/link-local ranges — **specifically `169.254.169.254`, the cloud metadata endpoint,
which hands out credentials on EC2.** Disable redirect-following or re-validate every hop.

Cap each attempt at 5–10s or a hanging client endpoint pins your workers. Auto-disable after N
consecutive failures and email the client.

⚠️ **The delivery log — request, response code, response body, and a Resend button — is the entire
difference between "we support webhooks" and "the client debugs their own integration at 2am without
emailing you." Don't skip it to save half a day.**

## Scheduled reports

4–8h **when the dashboard queries already exist** — that's the whole point, you're re-packaging work
you've already done. River **v0.45.0** periodic jobs.

⚠️ **River performs periodic insertion from the cluster's elected leader.** That is the reason to use
it over a `time.Ticker` in `main()` — **on a three-dyno Heroku app a naive ticker sends the client
three copies of their Monday report**, which is a memorably embarrassing bug. Caveat: jobs can be
skipped across a leader transition, and `RunOnStart` fires on every new leader election.

No queue at all? **Heroku Scheduler** is a legitimate shortcut for a weekly email — an hour to set
up.

⚠️ **Reuse the dashboard's query layer, don't reimplement it.** If the email says 1,247 and the
dashboard says 1,251, you lose a day explaining it and all the trust the feature bought. Also:
**"this week" means the client's week, not UTC's**, and an empty digest trains people to ignore the
email — suppress a zero-activity report.

## Data safety

`deleted_at timestamptz NULL`. ⚠️ **Unique constraints must become partial unique indexes**, or the
client can never re-use the email, slug, or SKU of something they deleted — **and they will try, on
day one.**

**Undo beats a trash bin for common actions** — a 10-second "Deleted · Undo" toast backed by a
delayed job feels better than a bin they have to remember exists, and it's less code.

**Version history is free if the audit trail stores `old_record` as jsonb** — "restore this version"
is writing that jsonb back.

⚠️ **Soft-delete leaks are the real risk with sqlc**, because you hand-write every query and one
forgotten `AND deleted_at IS NULL` makes deleted records reappear in a list, an export, or a search
index. **The mitigation that holds: define a view per table (`active_invoices`) and point the
queries at the view**, so the filter lives in one place.

⚠️ **"Are you sure" dialogs are theatre without the recovery path behind them.** Ship the restore
first; the dialog is the cheap half.

## Usage visibility

Rate limiting alone 2–3h via `go-chi/httprate` **v5.3.2**. ⚠️ **The default counter is in-memory, so
on N dynos your effective limit is N × what you configured** — use the Redis backend or implement
`LimitCounter` over Postgres.

The IETF `RateLimit` fields are **still an Internet-Draft, not an RFC**, so `X-RateLimit-*` remains
the interoperable choice. Emit both if you want to be forward-looking; don't emit only the draft.

⚠️ **Metering cannot be backfilled.** If you don't start counting on day one, the usage page launches
empty and stays that way for a month. **Add the counted-event table early even if the UI comes
later** — the table is an hour, the history is priceless.

## Looks cheap, isn't

**CSV import — the most underestimated item in this category, by a wide margin.** The naive version
is genuinely four hours and will be rejected the first time a real customer file touches it. The
actual work: **encoding** (UTF-8-with-BOM, Windows-1252, UTF-16LE from Excel "Save As Unicode Text";
European exports use **semicolons** and comma decimals) · **header mapping** with fuzzy suggestions,
saved for next time · **types** (`03/04/2025` ambiguous, `4-Mar-25`, Excel serial numbers, `$1,234.50`
vs `1.234,50 €`, phone numbers with the `+` stripped) · **partial-success semantics** the client will
change their mind about · **matching and dedup** · **referential lookups** with near-misses surfaced
rather than silently guessed · **a downloadable CSV of only the failed rows** · **idempotency**,
because they will double-click Confirm · **scale**, because someone will upload 200MB.

**Honest number: 3–5 days for the first entity, 1–2 days each after even with your own framework,
plus a support tail.** ⚠️ **Propose bulk actions instead when the budget is small — a tenth of the
cost for most of the same felt value.**

**Full-text search — underestimated for the opposite reason: the cheap part genuinely works.** The
demo is impressive at 3–6 hours. Everything expensive happens after it. **Relevance tuning is
unbounded** because the client has strong opinions and no vocabulary for them — "it should find the
obvious one first" is not a spec, and every `setweight` change fixes one complaint and creates
another. **Multi-entity search** means UNIONing `ts_rank` scores that are on incomparable scales.
**Prefix / as-you-type is not what FTS does** — users expect results after three characters, and
combining trigram similarity with tsvector ranking into one coherent ordering is the actual
engineering. **Stemming fails on exactly what people search for most**: product codes, SKUs,
"iPhone 12" versus "iphone12". **Honest number: 4–6 hours for "searchable", 3–5 days for "search the
client stops complaining about."**

**PDF that looks designed** — 4 hours for a table on a page, **2–3 days** the moment anyone says "can
we add the logo." Page-break control is the time sink, every time.

**Notification preferences** — the table is trivial; **the fan-out logic is not.** "Who receives this
event, respecting per-user, per-org and per-channel preferences, without duplicates when someone
matches two rules" is where the days go.

**Excel specifically** — CSV is 2 hours; styled header, column widths, and currency formatting is a
day, because of the StreamWriter constraint above.
