---
name: optimization
description: Makes a slow app measurably faster — Go backends, Postgres queries, React web, and React Native — by measuring first, finding the real bottleneck, and proving the win. Use when something is slow, when a client reports lag, when a query or endpoint needs speeding up, when a page or screen janks, or when an app needs to hold up under launch traffic. Refuses to optimize without a baseline measurement, because the guessed bottleneck is usually the wrong one.
---

# Optimization

**A performance claim without a measurement is a guess, and the guess is usually wrong.**

That is the whole skill. Everything below exists to stop the most common failure: spending a day
making something 40% faster that was never the bottleneck, and shipping added complexity as the
only durable result.

⚠️ **You are not done when the code looks faster. You are done when a number moved and you can
show both numbers.**

## Start from the symptom

Three different requests arrive wearing similar words. Establish which one you have before touching
anything.

| Shape          | Sounds like                        | First move                                                                              |
| -------------- | ---------------------------------- | --------------------------------------------------------------------------------------- |
| **Targeted**   | "this endpoint / screen is slow"   | Measure that specific thing. You have a target, so go straight to a baseline.           |
| **Diagnostic** | "the app feels slow"               | **You have no target yet.** Finding it _is_ the work. Do not start optimizing anything. |
| **Capacity**   | "will this hold up when we launch" | A different discipline: load test against expected traffic, find where it breaks first. |

**Diagnostic is the most common and the most misplayed**, because it's the one where the temptation
to start fixing something familiar is strongest. A vague complaint is not permission to optimize
your favourite suspect.

## Workflow

### 1. Reproduce, then measure

Get a number before changing a line. If you cannot reproduce the slowness, you cannot prove you
fixed it — and "it seems better now" is how a non-fix ships.

Write down: **what you measured, where you measured it, and what the number was.** That is the
baseline, and every later claim is relative to it.

⚠️ **Measure where the user is.** A query that runs in 3ms against local Postgres on a laptop may
run in 300ms against managed Postgres across a network from a small dyno. Dev-machine numbers
routinely mislead by an order of magnitude.

### 2. Find the real bottleneck

**Profile. Do not reason about it.**

⚠️ **First establish whether you can see anything at all.** The answer differs
sharply by stack, and getting it wrong wastes the first hour:

| Stack                         | Can you see it?                                                                                                                                                                                                                          |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Django / Next**       | **Usually yes — go look before adding anything.** Sentry performance sampling and django-debug-toolbar are common existing dependencies; check before instrumenting.                                              |
| **Go**                  | **Usually no.** Most Go services have no pprof endpoint, no request-duration middleware, and no tracing. **Bootstrap first** — `references/go.md`.                                                                |
| **An in-house framework** | **Check before assuming no.** House frameworks often already export request and query duration histograms, log a per-request `duration_ms`, and warn above a query-count threshold — usually behind a metrics flag nobody enabled. |
| **Postgres, any stack** | **Almost never.** Slow-query logging is off by default and is the cheapest instrumentation available — `references/database.md`.                                                                                  |

**Start at the database.** Not as a general principle, but as an empirical prior:
**every documented performance incident here has landed on the ORM or serializer layer of a list or
dashboard endpoint.** Feedlot reports generating 210–360 queries per request. A portfolio dashboard
at ~5N+10 queries. A browse grid, an `/auth/me`, a ratings list. Four N+1s collapsed in one PR.
That's where to look first, and only then widen.

Then look at the whole request path before optimizing any single layer — network, backend handler,
database, serialization, client render. The bottleneck is frequently one layer away from where the
symptom appears.

⚠️ **The exception that proves the rule is worth remembering**: one investigation measured TTFB at
~240ms with the two suspect queries costing 43ms combined, and concluded _"the server is not the
bottleneck — the remaining wait is all client-side asset cost."_ The culprit was a runtime CSS JIT
in the browser. The prior is strong, not certain; the measurement still decides.

- **Backend and Go** → `references/go.md`
- **Queries** → `references/database.md`
- **Web frontend** → `references/web.md`
- **React Native** → `references/native.md`
- **Nothing is instrumented and you're flying blind** → `references/observability.md`

`references/method.md` covers reading a profile: what a wide plateau means versus a tall spike, and
how to tell a real signal from noise.

### 3. Decide whether it's worth fixing

Not every slow thing should be optimized. Two questions settle most cases:

**How much of the total is it?** Amdahl's law, stated usefully: making something that is 5% of
total time infinitely fast wins you 5%. Check the share before you commit a day to it.

**Does the user feel it?** There are real perceptual thresholds, and a change that doesn't cross
one buys nothing a client will notice. `references/method.md` has the numbers.

**"This is fast enough, don't touch it" is a legitimate and often correct answer.** Say it plainly
rather than optimizing to look busy.

### 4. Change one thing

One change, then measure. Two changes at once and you've learned nothing about either — including
when one helped and the other hurt by the same amount.

Keep a **written log of what you tried and what it did**, including the failures. The rejected
experiments are the more valuable half: they stop the same dead end being re-explored next month,
and they are what you have to show when someone asks why the obvious fix wasn't used.

⚠️ **The log lives on disk, not in the conversation.** An optimization session outlives a context
window. Results that exist only in chat will be lost.

### 5. Prove the win

Re-run the same measurement, the same way, and put both numbers side by side.

⚠️ **One run is not a result.** Performance measurements are noisy, and the difference you're
looking at is often smaller than the run-to-run variance. `references/method.md` covers how many
samples and which statistic — the mean is usually the wrong one.

Report the improvement as **before → after, with the units and the conditions**. "Roughly twice as
fast" is not a result either.

**Record the conditions alongside the numbers.** The best kind of performance artifact — a
per-journey latency budget with p50/p95/p99 targets and explicit resource stop conditions — states
the rule better than I can:

> Record the immutable image tag, migration version, owner profile, k6 summary, CPU/memory/disk
> metrics, PostgreSQL connections and slow queries, and cleanup evidence. **A test without those
> fields is exploratory and cannot certify a release.**

Not every measurement needs to certify a release. But the distinction is the point: know which kind
you just did, and say so.

### 6. Guard it

A win that silently regresses next month was a loan, not a fix. The pragmatic solo-operator version
is in `references/method.md` — it does not require building a performance CI pipeline, which would
cost Actions minutes that aren't available anyway.

## Non-negotiables

- ⚠️ **No baseline, no optimization.** If you cannot measure it, the first task is making it
  measurable — that _is_ the work, not a preliminary to it.
- **Profile before you theorize.** Developer intuition about bottlenecks is unreliable, and it is
  most unreliable in code you wrote yourself.
- ⚠️ **Speed and scale findings from reading code are hypotheses.** That includes Ponytail's
  `ponytail-review` and `ponytail-audit`, `/code-review`, and your own reading. "A query per item"
  is a good lead. It becomes a target only once a profile shows the time going there.
- **One change at a time**, each measured.
- **Report both numbers, with units and conditions.** Never a bare percentage, never "much faster."
- **A change that doesn't move the number gets reverted**, even when it's obviously better code.
  Cleaner is a separate justification from faster — make it under its own name.
- **Never trade correctness for speed** without saying so explicitly and getting a decision. Caching
  that can serve another tenant's data is not an optimization, it's a breach.
- **Measure in an environment shaped like production**, or state clearly that you didn't.
- **Say what you did not investigate.** A report that names the bottleneck it found and the layers
  it never looked at is honest; one that implies the whole path was examined is not.

## Companions

**Standalone.** Pairs with `backend` and `frontend` (where the fixes land) and `cleanup` — note the boundary: removing a dependency because it's *unused* is `cleanup`; because the bundle is *slow* is this skill, and it will demand a baseline first.

**Third-party, optional:** **Ponytail**'s review and audit skills are a source of leads. A lead from either becomes a target here only once it has a baseline. A handoff, not a requirement.

## References

- `references/method.md` — the measurement discipline: baselines, percentiles and tail latency,
  reading profiles, the experiment loop, and the classic traps.
- `references/go.md` — Go service performance: pprof, benchmarking, allocation, runtime knobs.
- `references/database.md` — finding and fixing slow Postgres queries, indexing, N+1, pooling.
- `references/web.md` — React and Next.js: Core Web Vitals, bundle size, render performance.
- `references/native.md` — React Native and Expo: lists, startup, the JS thread, images.
- `references/observability.md` — instrumenting a deployed app so bottlenecks are findable at all,
  cheaply.

> **Verified August 2026.** Version-pinned claims should be re-checked before relying on them.
