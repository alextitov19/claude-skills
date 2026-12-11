---
name: bonus-features
description: Finds small, high-value additions worth making to a client project once the agreed scope is built — the things a client notices, demos to their own boss, and remembers. Use when asked what else could be added, for a value pass or quick wins before a demo or handover, or when a project is "done" and you want to know what would make it land. Separates genuine bonuses from unfinished scope, and prices the maintenance cost of each.
---

# Bonus features

**Most experienced teams already do a version of this** — often called a **"value-maximizer pass"** — SEO,
accessibility, honest states, an N+1 fix, scoped throttles, shipped with its own regression tests
including a deployed-environment Playwright spec. This skill formalises that, and adds the judgment
about what _not_ to do.

⚠️ **The measured pattern says the danger is over-delivery, not under-delivery.** Across these
projects features overrun scope by roughly 20–50%, entire excluded subsystems ship anyway, and the
Scope Change Process in the agreements is effectively never invoked — while Sentry sits without a
DSN, CI is absent until an audit forces it, and Stripe is missing behind a live price.

**So a skill that just proposes more features pushes in the direction already over-invested in.**
Its most valuable job is the opposite one: **refusing to call unfinished contracted work a bonus.**

## Three tests, in this order

**1. Is it actually a bonus, or is it the job?** ⚠️ Wiring the Sentry DSN, turning on CI, connecting
the payment provider behind a price you're already advertising — **these are the delivery, not
gifts.** Fix them, silently, and say nothing about generosity.

The Kano check is a genuinely usable version of this: ask both halves. _"How would you feel if it
had X?"_ and _"How would you feel if it didn't?"_ **If they're annoyed by the second question, you
found a gap.** If they shrug at the second and light up at the first, it's a real bonus.

⚠️ **CSV export, audit trails, and mobile layout have all crossed from delighter to must-be in B2B
tooling.** Shipping one as a "bonus" now reads as an admission it was missing.

**2. Does it add durable surface?** The mechanical gate, and the only one that doesn't bend to mood
or client charm:

> A **bonus** adds no new table or column, no new endpoint, no new permission, no new dependency, no
> new scheduled job, no new outbound message — **nothing new that can be in a wrong state at 2am.**
>
> **Anything that adds one of those is scope**, no matter how fast it was to write.

**3. Will it appear in the demo?** ⚠️ **The client's real audience is their own boss, board, or
investors** — and they'll present it without you there. Your own backlog docs already rank this way,
grading items by _demo embarrassment_. If they won't hit it in the first ten minutes of the handover
call, its goodwill value is near zero and only its cost is real.

## Bias toward subtraction

⚠️ **The best bonus is usually not a feature.** Because attention is the constraint — many concurrent
projects, one person — the highest-value additions are the ones that carry **zero support surface by
construction**: better copy, a fixed empty state, a sensible default, a removed step, a faster page.

**If this skill's output is mostly new features, it is mis-tuned.**

Two things support this. Clients overwhelmingly ask for **trust, control, and copy — almost never
architecture**; one client's entire post-demo list was data that was already there and merely
rendered badly ("shows '750'; expected '$750,000'"). And when non-experts judge software, **46% of
credibility judgments reference the visual surface** — while in one classic study aesthetics drove
perceived usability and _actual_ usability had no such effect.

**The cheapest candidate of all is a polish pass on the screen the client will demo first.** If the
**Unslop** plugin is installed, its **polish mode** (light slop: fix only what the audit found, keep
the brand) passes test 2 by construction, because it adds no table, no endpoint, nothing that can
break at 2am. ⚠️ **Its full-redesign mode is not a bonus.** A new direction the client didn't ask
for is scope, and on an existing brand it breaks `frontend`'s conform rule.

**The generator worth knowing: the best additions give an invisible property a visible readout.** An
audit log makes data integrity visible. A "saved" indicator makes persistence visible. A live count
makes sync visible. That turns the perception gap from a complaint into a source of candidates.

## Workflow

### 1. Read what was promised

Find the scope agreement or proposal. **Anything inside it is not a bonus — it's the job.** Then
check the boring half specifically: error reporting wired, CI running, payments connected,
accessibility claims actually measured rather than asserted.

### 2. Start with what's already 90% built

⚠️ **This is the cheapest value available and it's stranded in branches, not TODOs.**

```bash
git branch -r --no-merged origin/main     # where the work actually is
rg -i "coming soon|not yet available"     # then grep for the implementation behind each
```

⚠️ **Grep before believing a "coming soon" banner.** There is a documented case where
the integration was complete and credential-verified, and the component was simply never rendered —
with a "coming soon" notice sitting on top of it. TODO counts are a weak signal here; **unmerged
branches are the strong one.**

### 3. Sweep for candidates

`references/audit.md` has the twelve dimensions and the delegation table — six obvious ones belong
to skills that already exist, and running them here produces findings this skill can't act on.

The catalogs, both ranked by value-to-effort with the traps named:
`references/frontend.md` · `references/backend.md`.

**The two that recur most across these projects: CSV export (15 repos) and an audit log (14).** One
client named the audit log as most important, unprompted.

### 4. Filter

Apply the three tests, then check for **reverse quality** — additions some clients actively resent.
⚠️ Decorative animation on a data-entry screen, gamification in a serious tool, a blocking onboarding
tour, and **an AI feature that guesses wrong in front of the client's boss.** These are exactly what
an enthusiastic developer proposes.

Then correct the estimate. ⚠️ **CSV import, full-text search, dark-mode retrofits, and offline
support are routinely underestimated by 5×.** Both catalogs flag them explicitly.

Be skeptical of your own enthusiasm: at Microsoft, **only about a third of ideas improved the metric
they were designed to improve**, and the same team reports avoiding features that key stakeholders
were excited about. Builders also reliably overvalue what they built — the IKEA effect survives
meta-analysis.

### 5. Propose before you build

**One or two, not eight.** A long list reads as scope creep, or as evidence you had spare time. Two
reads as care.

⚠️ **Never spend more than about an hour of unbilled work on an unrequested feature without asking**,
and **never propose anything while the agreed scope is unfinished or unaccepted.**

Contract shape changes the answer materially — retainers are where this skill should be most
permissive, fixed-price the least. `references/judgment.md`.

### 6. Ship it the way you already do

**A value pass should ship its own regression tests**, including a Playwright spec run
against the deployed environment. Keep that — it's what makes the pass credible rather than a
cosmetic sweep.

### 7. Present it as care, not padding

Say what you did and why. ⚠️ **Do not say what it would have cost.** Naming a number converts a gift
into a discount — the client anchors to it, expects it again, and mentally deducts it from your rate.

> ✅ "While I was in the invoicing screen I noticed the empty state was blank, which made it look
> broken on a fresh account — so I put a proper one in. It'd have been the first thing your team saw
> on Monday."
>
> ❌ "Threw in a proper empty state — about an hour's work I haven't charged for."

## Non-negotiables

- ⚠️ **Never present unfinished contracted work as a bonus.** It advertises that the agreed work was
  incomplete, and it's the failure mode this skill most exists to prevent.
- ⚠️ **Never invent requirements.** _Only suggest features that have clear evidence in the codebase or
  an explicit client request._ Billing curiosity as value is how this skill would fail.
- **Every candidate must be client-visible.** If they can't perceive it, it isn't a bonus — it's
  engineering work, and it goes through the normal route.
- **Name the maintenance cost of anything you propose.** An unstated support burden is a bill you're
  sending yourself.
- ⚠️ **Never put a price on the gift**, in either direction.
- **One or two per delivery. Not a menu.**
- ⚠️ **Some things are never casual bonuses at any effort level** — impersonation, bulk delete,
  sensitive-data export, outbound webhooks, anything touching payments or auth. The blast radius is a
  breach, not a bug. `references/judgment.md` names them and explains why not charging doesn't
  disclaim the liability.
- **Anything over ~8 hours is a change order**, not absorbed goodwill. That clause is already in
  these agreements and it is never used.
- **Don't duplicate the other skills.** UI quality and copy → `frontend`. Speed → `optimization`.
  Correctness → `pr-review` and `backend`.

## Companions

**Standalone.** Pairs with `backend` and `frontend` (which implement what this skill selects), `optimization`, and `pr-review`. The boundary worth knowing: this skill calls missing empty states and missing exports *gaps*, not bonuses.

**Third-party, optional:** **Unslop** in polish mode, for the zero-surface visual pass. **Ponytail** at its `ultra` level pushes back on any part of a request the need doesn't justify, which is test 2 applied to your own proposals. Both are handoffs, not requirements.

## References

- `references/frontend.md` — the client-visible frontend catalog, ranked, with real effort and traps.
- `references/backend.md` — exports, audit trails, search, notifications, imports, webhooks.
- `references/audit.md` — the structured sweep, its twelve dimensions, and what to delegate.
- `references/judgment.md` — whether to do it at all: the maintenance tax, contract shape, unbilled
  work, presentation, the upsell path, and what to refuse.

> **Verified August 2026.** Version-pinned claims should be re-checked before relying on them.
