# Method

The measurement discipline. This is the spine of the skill — the language-specific files are just
where the profiler lives.

## Contents

- Why guessing fails
- The baseline
- Which number: percentiles and tail latency
- Reading a profile
- Is it worth fixing
- The experiment loop
- Proving the win
- Guarding it
- The classic traps

## Why guessing fails

The intuition that a piece of code is the bottleneck is unreliable, and it is **least** reliable in
code you wrote yourself — because you remember which part was hard to write, and difficulty of
authorship has no relationship to runtime cost.

The specific ways intuition goes wrong are worth naming, because recognizing them is faster than
re-deriving them:

- **The complicated-looking code is rarely the problem.** A dense algorithm running once costs
  nothing next to a trivial query running four hundred times.
- **The cost is usually waiting, not computing.** In a typical web service, the CPU work is a
  rounding error next to network round trips, database time, and lock contention. Optimizing the
  computation is the instinct; it is usually the wrong layer entirely.
- **The bottleneck moves.** Fix the top item and something else becomes the top item — sometimes
  something you already looked at and cleared.
- ⚠️ **In concurrent code, time spent is not the same as optimization potential.** Causal profiling
  (Coz, SOSP '15) found real wins conventional profilers missed — 9% in Memcached, 25% in SQLite,
  up to 68% across PARSEC benchmarks, mostly in **under 10 lines**. In a pipeline or a thread pool,
  **the hot function is frequently not on the critical path**, and optimizing it buys nothing.

⚠️ **The measurement apparatus lies too, if you don't randomize it.** Mytkowicz et al. (ASPLOS '09)
showed that changing the size of an **unused UNIX environment variable** shifted execution time
"frequently by about 33% and once by almost 300%" — because it moves stack alignment. Their survey
of 133 papers from four major conferences found **none adequately accounted for measurement bias.**
If peer-reviewed systems papers get this wrong, a single `time ./app` on a laptop is not evidence.

The same effect is why Stabilizer (ASPLOS '13) found, after randomizing code and heap layout, that
**the performance impact of `-O3` over `-O2` was indistinguishable from random noise.** If an entire
tier of compiler optimization is lost in the noise, your hand-inlined helper certainly is.

Knuth's line is the most misquoted sentence in the field, and the full passage says the opposite of
what the fragment implies:

> Programmers waste enormous amounts of time thinking about, or worrying about, the speed of
> noncritical parts of their programs [...] We _should_ forget about small efficiencies, say about
> 97% of the time: **premature optimization is the root of all evil.** Yet we should not pass up
> our opportunities in that critical 3%.

And, in the same paper, the sentence that is this skill in one line:

> It is often a mistake to make a priori judgments about what parts of a program are really
> critical, since the universal experience of programmers who have been using measurement tools has
> been that their intuitive guesses fail.

"Premature" means **before measuring**, not "early." Optimizing the critical 3% is the job. Guessing
which 3% is the error.

## The baseline

Before changing anything, write down four things:

1. **What** you measured — the exact endpoint, query, interaction, or benchmark.
2. **Where** — which environment, which machine, which data volume.
3. **How** — the exact command or tool, so it can be repeated identically.
4. **The number**, with units.

If any of the four is missing, the "after" number won't be comparable and the whole exercise
produces an opinion rather than a result.

⚠️ **Measure where the user is.** The single most common way a performance investigation goes wrong
is measuring against a laptop's local Postgres with fifty rows, and shipping to a small container
talking to managed Postgres across a network with two million rows. Those differ by orders of
magnitude, and they differ _non-uniformly_ — the ranking of bottlenecks changes, not just the
absolute numbers. A local profile can point you at the wrong layer entirely.

**Data volume is part of the environment.** An unindexed query on a seeded dev database is
instant. Reproduce against production-shaped data or state clearly that you did not.

## Which number: percentiles and tail latency

⚠️ **The mean is the wrong statistic and it hides exactly the problem you're chasing.** Averages are
dominated by the common case; slowness is a tail phenomenon. An endpoint averaging 80ms with a p99
of 4 seconds is an endpoint that is broken for one request in a hundred, and the mean says it's
fine.

**Report p50, p95, and p99.** p50 tells you the typical experience, p95 and p99 tell you what your
least lucky users get — and on a page making twenty requests, "one in a hundred" becomes "one in
five page loads" fast.

⚠️ **Coordinated omission** invalidates most naive load tests, and it's worth understanding because
it makes results look far better than reality. A load generator that sends a request, waits for the
response, then sends the next one **stops sending requests while the system is slow** — so the
slowest periods are the least sampled. The measured latency distribution systematically excludes the
worst behavior. Use a tool that maintains a fixed request _rate_ rather than a fixed concurrency
with sequential waits, and check whether yours corrects for this.

⚠️ **You cannot report a percentile you don't have samples for.** Working rule: **at least
100/(1−p) samples.**

| Percentile | Minimum samples for a number you can defend |
| ---------- | ------------------------------------------- |
| p50        | ~200                                        |
| p95        | ~2,000                                      |
| p99        | ~10,000                                     |
| p99.9      | ~100,000                                    |

If you ran 500 requests, quote p50 and p95 and stop. **A p99 from 500 samples is one unlucky
request wearing a statistic's clothing.**

**One run is not a measurement.** Run enough repetitions to see the variance, and compare the
variance against the difference you're claiming. If run-to-run noise is ±15% and your improvement is
10%, you have not demonstrated anything.

## Reading a profile

A flame graph is read **by width, not by height**.

- **Width = total time spent.** A wide frame is where the time went. This is the only axis that
  matters for finding a bottleneck.
- **Height = call depth.** A tall tower is a deep call stack, which looks dramatic and means
  nothing on its own.
- **A wide plateau** — one frame consuming a large share with little above it — is a single
  expensive operation. Usually the best target: one thing to fix.
- **A wide frame with many narrow children** is death by a thousand cuts, often a loop. The fix is
  usually structural (batch it, hoist it, cache it) rather than making each call faster.
- **The same function appearing in many places** means the fix has leverage across the app.

**Look at the whole path before optimizing any layer.** Backend, database, serialization, network,
client parse, client render. The symptom appears where the user is; the cause is often two layers
away. A "slow page" that is actually a slow query, and a "slow query" that is actually a connection
pool starved by a slow external API, are both routine.

**Profiling, tracing, metrics, and logging answer different questions:**

| Tool      | Answers                                  |
| --------- | ---------------------------------------- |
| Metrics   | Is it slow, and when? (aggregate, cheap) |
| Tracing   | Which part of _this request_ was slow?   |
| Profiling | Which _code_ is burning the time?        |
| Logging   | What happened in this specific case?     |

Starting with a profiler when you don't yet know which endpoint is slow is a common waste. Narrow
with metrics, isolate with a trace, then profile.

**Two checklists worth memorizing.** **USE**, for resources: for every resource check **utilization,
saturation, and errors** — where saturation means work queued that the resource can't service yet.
For us the resources that actually saturate are the **connection pool, worker pools, and queues**,
not CPU. **RED**, for services: **rate, errors, duration**, per endpoint. Brendan Gregg's framing of
the pair is right — USE is about whether your machines are happy, RED about whether your users are.

One detail from Google's golden signals that saves real confusion: **separate the latency of
successful requests from failed ones.** A slow error is worse than a fast one, and fast 500s
otherwise drag your p50 down and make a degrading service look like it's improving.

⚠️ **The anti-method to name, because it's what everyone does under client pressure:** the
_streetlight_ approach — reach for the tool you know, look for something obvious, change it. The
replacement is the **time division method**: measure total latency, divide it into sequential
components, and keep dividing until the origin is isolated. Concretely — total → network/TLS →
server queue → handler CPU → database → serialization → client parse → render. **Give every box a
millisecond number before choosing a layer**, because the box you assumed was the problem is
routinely 4% of the total.

The related trap: **fixing the layer you understand best.** The backend developer finds a backend
cause; the frontend developer finds a frontend cause. The time-division walk is the antidote.

## Is it worth fixing

| Fraction of runtime you're optimizing | Best possible speedup, even at infinite speed |
| ------------------------------------- | --------------------------------------------- |
| 5%                                    | 1.05× — 5% saved                              |
| 20%                                   | 1.25×                                         |
| 50%                                   | 2×                                            |
| 80%                                   | 5×                                            |

**Before starting, write down the fraction and the resulting ceiling. If the ceiling is under ~10%,
don't start.**

**Amdahl's law, stated usefully:** your maximum possible win is the share of total time the thing
you're optimizing represents. Make something that is 5% of the request infinitely fast and the
request gets 5% faster. **Check the share before committing a day.**

The corollary is the useful part: a 30% improvement to something that is 60% of the time beats a
10x improvement to something that is 3%.

**Does the user actually feel it?** The long-standing perceptual thresholds (Miller 1968, Card 1991,
popularized by Nielsen) hold up well:

- **~100ms** — feels instantaneous; the user perceives direct manipulation.
- **~1 second** — the limit for uninterrupted flow of thought. The user notices a delay but stays
  in context.
- **~10 seconds** — the limit for keeping attention. Past this the user switches away.

The practical read: **taking a 900ms action to 600ms is often worth less than taking a 120ms action
to 80ms**, because the second crosses a perceptual boundary and the first doesn't. And optimizing
1.2s → 1.0s is usually invisible.

⚠️ **"Fast enough, don't touch it" is a legitimate conclusion.** Report it plainly. Optimizing to
appear productive adds complexity and risk in exchange for nothing.

**Consider the cheaper lever, and run the arithmetic explicitly** — then put it in the client email:

- A day of your time at agency rates is roughly **$800–1,500**. A week of optimization is
  **$4,000–7,500**, plus permanent complexity.
- Doubling a container's CPU/memory, or moving Postgres up one tier, typically costs **$20–200 per
  month**.

⚠️ **If a resize reaches the target and costs less than ~2 days of engineering per year, resize.**
Buy the hardware, tell the client you did, and spend the saved days on features.

Engineer hours win when: the cost scales with users and you'll hit the tier limit anyway · the
problem is **algorithmic** (N+1, O(n²), missing index), so hardware buys a constant factor against a
growing exponent · it's a **client-device** constraint, where you cannot buy hardware at all · or the
slow thing is on the revenue path and far outside the thresholds above.

**One more reason not to trust "we're only at 80% CPU."** For an idealized queue, response time is
`S/(1−ρ)`: at 50% utilization you wait 2× service time, at 80% 5×, at 90% 10×, at 95% 20×. Real
systems aren't textbook queues, but **the knee is real and it sits around 70–80%**. Latency problems
very often turn out to be utilization problems one component over.

And **Little's law** sizes pools without guessing: in-flight requests = throughput × latency. 200 rps
at 500ms mean latency means 100 concurrent requests — so a 25-connection pool is your bottleneck,
and no amount of query tuning will surface until you fix it.

## The experiment loop

**One change. Measure. Keep or revert.**

Two changes at once teaches you nothing about either — including the case where one helped and the
other hurt by a similar amount, leaving a flat result and two bad conclusions.

**Keep a log on disk**, not in the conversation. An optimization session runs long, contexts
compact, and a results table that exists only in chat is lost. A plain markdown file next to the
work is enough:

```
## baseline  2026-08-26
GET /api/orders?limit=50, staging, 20 runs via k6
p50 480ms  p95 1240ms  p99 2100ms

## exp-01  add index on orders(org_id, created_at)
p50 96ms  p95 210ms  p99 380ms   → KEPT

## exp-02  cache the serializer output in-process
p50 94ms  p95 205ms  p99 375ms   → REVERTED, within noise, adds invalidation risk
```

⚠️ **Record the failures too.** The rejected experiments are the more valuable half: they stop the
same dead end being re-explored, and they are the answer when someone asks why the obvious fix
wasn't used.

**For a long run with several independent ideas, use git worktrees** so experiments don't
contaminate each other — and so experiment 3 doesn't silently end up sitting on top of 1 and 2:

```bash
git worktree add ../exp-01 -b perf/exp-01
git worktree remove ../exp-01     # when done
```

That's the whole technique; it needs no framework around it.

⚠️ **But do not run the measurements concurrently.** Parallel builds and benchmark runs contend for
CPU, memory bandwidth, cache and disk, and **that contention is larger than most of the effects you
are hunting.** Worktrees parallelize your _thinking_; measurement must be serialized on a quiet
machine — no other stack up, no dev server, no simulator, no Docker. On a 24 GB laptop this is
doubly true.

**Keep the log in a `perf/` directory, committed:**

```
perf/
  BASELINE.md    # current accepted numbers + the one command that reproduces them
  RESULTS.md     # append-only: date, hypothesis, ceiling, change, before, after, p, verdict
  DECISIONS.md   # what was tried and REJECTED, with the number and the reason
  raw/           # profiles, benchstat output, k6 summaries, flame graph SVGs
```

`DECISIONS.md` saves the most money. It's the file that says _"tried a sync.Pool for the buffer:
−1.2%, p=0.31, reverted. Don't re-try — allocation isn't the bottleneck, the DB round trip is."_

It's also the artifact you hand the client. A table of measured before/after numbers is far more
persuasive than a paragraph asserting the app is faster.

## Proving the win

Re-run **the same measurement, the same way, in the same environment**. Changing the method between
before and after produces a number that means nothing, and it's an easy mistake when the second
measurement is more convenient to take differently.

**Put both numbers side by side, with units and conditions:**

> `GET /api/orders?limit=50` against staging with ~180k rows, 20 runs:
> **p95 1240ms → 210ms**, p50 480ms → 96ms.

Not "6x faster" alone, and never "much snappier."

**Establish that the difference exceeds the noise.** For Go benchmarks that means running with
`-count=10` and using `benchstat` to get a p-value rather than eyeballing two numbers — see
`go.md`. For endpoint timings it means enough runs to see the spread. A single before-and-after pair
is an anecdote.

**Thresholds worth adopting:**

- **Under 3% with p ≥ 0.05 → noise. Revert.**
- **3–10% with p < 0.05, reproduced in a second independent run → real but small.** Keep only if the
  change is also neutral or better on readability.
- **Over 10% with p < 0.05 → keep, and record it.**
- ⚠️ **A win that appears only on your laptop and not in a prod-shaped container is not a win.**

For end-to-end latency rather than microbenchmarks, statistical significance is the wrong frame —
compare **percentile to percentile at equal offered load** (p50 vs p50, p99 vs p99), on the same
dataset. A "win" measured at a different request rate is not a comparison.

## Guarding it

A win that silently regresses was a loan. But building a performance CI pipeline is not available
here — it costs Actions minutes that are chronically exhausted, and perf tests in CI are noisy on
shared runners anyway.

The pragmatic version:

- **Leave the measurement behind.** Commit the benchmark, the k6 script, or the query with its
  `EXPLAIN`. The next person to wonder gets a one-command answer instead of starting over.
- **Write the number into a comment** at the thing you optimized, with the date. `// 2026-08-26:
this index takes p95 from 1.2s to 210ms — don't drop it` survives longer than any dashboard and is
  read by the person about to undo it.
  ⚠️ **The key move: assert on deterministic counters, not on clocks.** Wall-clock assertions on shared
  CI runners flake, you add a `// TODO: flaky` skip, and the guard is worthless within a month.
  Counters are stable on any hardware and catch the regressions that actually matter:

1. **Allocation count** — `testing.B` with `-benchmem`; assert `AllocsPerOp` on a hot path stays
   under a committed number. Catches accidental copies and boxing.
2. ⚠️ **SQL query count per request** — **the single highest-value guard in an application
   codebase.** Wrap the test DB, count queries for one request, assert `≤ N`. This catches every
   N+1 regression forever, and N+1 is the most common real cause of "it got slow again."
3. **Payload or bundle size** for a frontend route, against a committed byte budget.
4. **One coarse wall-clock smoke assertion** on the endpoint that mattered, with a generous limit —
   a tripwire for catastrophic regressions, not a precision instrument.

All four are fast, deterministic, and safe to run in CI.

## The classic traps

- ⚠️ **Optimizing the benchmark instead of the app.** The benchmark runs on warm caches with one
  concurrent user and predictable data. Real traffic is none of those. When a large benchmark win
  produces no production change, the benchmark was measuring something else.
- ⚠️ **The compiler already did it.** Manual micro-optimizations — loop unrolling, strength
  reduction, avoiding a temporary — are frequently undone or already performed by the optimizer, and
  occasionally the manual version blocks an optimization that would otherwise have applied.
- ⚠️ **A cache that hides the problem.** Caching a slow query makes the symptom go away and leaves a
  landmine: the first cold request after a deploy, and every cache miss, still pays full price. Fix
  the query, then cache if it's still worth it.
- ⚠️ **Correctness traded away quietly.** Caching that can serve one tenant's data to another is not
  an optimization. Any change that weakens isolation, consistency, or auth needs an explicit
  decision, not a footnote.
- **Optimizing something that runs once.** Startup cost, a nightly job, an admin page. Check the
  call frequency before the call cost.
- **Complexity with no measured payoff.** Every optimization is a permanent readability and
  maintenance cost. If the number didn't move, revert it — cleaner code is a separate argument, made
  under its own name.
