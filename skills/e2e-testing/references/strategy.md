# Strategy

How much E2E to have, what earns a test, and — the hard part here — how to test against a deployed
environment you share with yourself.

## Contents

- What E2E is actually for
- How much
- What earns an E2E test
- What does not
- Flakiness economics
- Test data in a shared environment
- The identity model
- Cleanup that survives a crash
- Testing agent-written code
- Keeping the suite alive

## What E2E is actually for

Google abandoned shape-based guidance in 2024 in favour of five dimensions in tension — speed,
maintainability, utilization, reliability, and **fidelity**. E2E tests buy fidelity and pay in all
four of the others.

That reframes the question. Not "how many E2E tests should I have" but **"what fidelity can I not
get any other way?"** Everything below follows from that.

For reference, the current published ratio is **80/15/5** (unit / integration / E2E) from
_Software Engineering at Google_ (2020) — not the 70/20/10 from the 2015 blog post that everyone
still cites. And all three major published shapes — pyramid, testing trophy, honeycomb — put E2E
at the smallest tier independently. There is no credible model advocating a large E2E suite.

## How much

**5 to 15 specs for a typical client app, each deliberately hardened.** A hundred is not defensible
at any team size, and least of all at one person.

The reason is arithmetic, not taste, and it's in the flakiness section below: an E2E test sits
below the trust threshold **by default**, and lifting it above requires per-test engineering that
does not amortize. A solo operator has nobody to absorb that cost.

The sharpest statement of the whole ratio debate is Justin Searls', quoted by Fowler:

> People love debating what percentage of which type of tests to write, but it's a distraction.
> Nearly zero teams write expressive tests that establish clear boundaries, run quickly & reliably,
> and only fail for useful reasons. Focus on that instead.

## What earns an E2E test

Three questions. A scenario needs a yes to at least one.

**1. Does it break silently?** A failure the user sees is self-reporting — someone files it within
the hour. A failure that quietly writes wrong data, skips an email, drops a webhook, or exposes
another tenant's row can run for months. **This is the strongest category**, precisely because it's
where "we'd have heard about it" fails as a substitute for testing.

**2. Does it cross a system boundary?** Auth, payment, upload, notification delivery, the
frontend-to-backend contract. These are the seams where mocks lie: every unit test passes against a
mock encoding what you _believed_ the boundary does.

Also in this bucket, and reachable by nothing smaller: CSP and CORS, cookie flags (`SameSite`,
`Secure`), redirect chains, CDN and caching behavior, env vars baked into the deployed build, and
whether the migration actually ran.

**3. Could only an E2E test catch it?** If a handler test or a component test could cover it, it
should — cheaper, faster, more precise about what broke.

Ranked, the list that earns coverage in practice: **auth end-to-end** (highest blast radius, and
structurally cross-system), **the revenue path** through to a confirmed server-side state change,
**the silent-failure set**, and **third-party callbacks** — payment webhooks, OAuth redirects,
upload callbacks.

## What does not

- **Field validation, formatting, date math, business-logic branches.** Unit tests.
- **Every CRUD variant.** Test create-and-read once at this level; test the rest at the API layer.
- **Rendering, empty, and error states.** Component tests.
- **Third-party services themselves.** Playwright's own guidance: _"Only test what you control.
  Don't try to test links to external sites or third party servers that you do not control."_ Test
  that _your_ handler reacts correctly to a payment webhook. Don't test that Stripe sends one.
- **Anything a type check covers.** That tier is free.
- **Anything you'd need `waitForTimeout` to make pass.** That's a signal the behavior isn't
  observable, and an unobservable behavior can't be reliably asserted. Fix the observability or
  drop the test.

## Flakiness economics

**A flaky test is worse than no test.** Not slightly — categorically, because it trains you to read
red as noise, which means the _next real failure_ also reads as noise. It has negative value, not
low value.

Three published numbers make this concrete, and they're worth internalizing:

- **Google's threshold is 1%.** _"As you approach 1% flakiness, the tests begin to lose value."_
  Their actual rate is 0.15%.
- **Meta measured E2E framework floors at ~10%.** Unit tests sit below 1%; _"some end-to-end
  frameworks reach 10% baseline flakiness."_
- So **a default-configured E2E suite sits roughly 10× above the rate at which tests stop being
  worth having.** An E2E test is below the trust line by default. Getting it above is per-test
  engineering work, not a framework choice.

⚠️ **Retries do not recover the signal.** An empirical study of 876,186 Python test cases found
that **95% confidence a passing test isn't flaky would require 170 reruns.** Retry-until-green
converts a red suite into a green suite of unknown meaning. It also hides genuine application race
conditions, which look exactly like flake and are real bugs your users hit.

Meta documented what a suite past the threshold does to the people running it: _"A passing test
indicates the absence of corresponding regression, while a failure is merely a hint to run the test
again."_

**Two findings that tell you where to look first:**

- **70% of flaky failures at SAP HANA were test timeouts**, and optimizing them cut flaky failures
  by 80%. Most flake is waiting done wrong — which is why "never `waitForTimeout`" is the single
  highest-yield rule in this skill.
- **75% of flaky tests belong to a cluster**, mean size 13.5. Flake is correlated, not independent.
  One root cause typically explains a dozen flaky tests, so **fix the shared cause, not the tests
  one at a time.**

Mitigations, in the order the evidence supports: fix the cause and look for its cluster → eliminate
the timeout class → **quarantine rather than retry** (quarantine preserves the signal "this test is
untrustworthy"; a retry destroys it) → delete.

## Test data in a shared environment

Standard E2E advice assumes an ephemeral environment with a fresh database per run. **That
assumption does not hold here.** The doctrine is to test the deployed environment, so the database
persists, last run's data is still sitting there, and two runs an hour apart share state.

This is a real tradeoff knowingly made — it buys fidelity and pays in isolation — and the skill
should say so rather than pretend the cost is zero. Google's own ladder is honest about it: hermetic
environments give "the least exposure to sources of concurrency and infrastructure flakiness,"
shared staging means "the test might conflict with other simultaneous uses," and production testing
means "any issues caught at this point in time are already affecting end users."

⚠️ **Test data in a deployed environment is visible data.** Google's cautionary tale is Webdriver
Torso: automated YouTube upload tests ran against a _public_ channel and produced thousands of
nonsense videos, which Wired eventually wrote up. **On client work, visible means visible to the
client.** Name your test data so that when they find it — and they will — it reads as deliberate
QA rather than as garbage in their app.

Three consequences drive the design:

**1. Never assert on absolute state.** `expect(rows).toHaveCount(3)` passes once and fails forever
after. Assert on what _this run_ created.

**2. Never depend on data another spec created.** Specs requiring a fixed order can only ever be
run one way, and the first time you run one alone to debug it, it fails for reasons unrelated to
the bug.

**3. Reads and writes are different risk categories** — which is the basis for the two tiers.

⚠️ **Never use a shared seeded account that multiple runs mutate.** It is the single most common
shortcut here and it manufactures exactly the flake the rest of this file is trying to prevent.

**Payments have a clean answer and should always use it.** Stripe sandboxes are isolated test
environments; test API keys are a hard boundary; test cards cover declines, disputes, 3DS and
fraud; and the Stripe CLI triggers webhook events on demand. Their Services Agreement _prohibits_
live-mode testing with real payment details. So the flow you most want covered and least want
mutating real data has the best available answer. (One caveat from their docs: don't load-test
against it, you'll hit rate limits.)

## The identity model

Everything a test creates carries a **unique-per-run identifier**. That one decision solves most of
the shared-environment problem.

```ts
// One per run, in a fixture or global setup.
const RUN_ID = `e2e-${Date.now().toString(36)}`;
const email = `qa+${RUN_ID}@<test-domain>`;
```

What it buys: collisions become impossible, so repeat and concurrent runs both work · assertions
become scopeable, so you can filter by `RUN_ID` and assert exact counts inside that scope,
recovering the precision you lost with the clean database · debris becomes greppable and
attributable · and cleanup becomes possible in bulk rather than per-test.

**Prefer a dedicated test tenant or organization where the app has that concept.** It's stronger
than a naming convention: real and test data end up on opposite sides of a boundary the application
itself enforces, rather than one that exists only in your head.

## Cleanup that survives a crash

⚠️ **Teardown is the strategy everyone reaches for and it fails exactly when you need it.** A
crashed or timed-out test skips its teardown — and crashes correlate with the runs that made the
most mess.

**So: unique-per-run identifiers _and_ a sweeper. Teardown is a nice-to-have, never the only line
of defense.** A scheduled job (or a one-liner you run at the start of a pass) that deletes
`e2e-*` records older than N days is the part that degrades gracefully.

**When you do write teardown, go through the app's own affordances, never direct SQL.** The best
well-built suite does exactly this, as numbered trailing specs —
`97-cycle-cleanup.spec.ts`, `98-restore-seed.spec.ts`, `99-cleanup.spec.ts` — whose header says:
_"Undoes the dev-data side effects of this pass, using the app's own affordances (no direct SQL
writes)."_ Copy that pattern. It has the useful property that the cleanup path is itself tested,
and it can't corrupt state the app would consider invalid.

That same file records the race worth knowing about:

> The detail view's action buttons render after the ticket fetch resolves. Counting immediately
> raced that on a slow dev box and skipped the cancel entirely, leaving the encumbrance behind —
> wait for the button instead of sampling once.

## Testing agent-written code

Most code under test here was written by an agent, and that changes what the first pass is for.

⚠️ **"It passes its tests" is a measurably weak signal for agent-written code.** In a 2026 study, of
43,677 generated candidates that passed public tests, **23,081 — 53% — failed hidden tests.** The
mechanism is obvious once stated: the agent wrote the code and the tests from the same
misunderstanding, so they agree with each other. This is the strongest single argument for driving
the running app at all.

**The pyramid assumes regression risk — it worked, don't break it. Agent-written code that was
never manually exercised carries never-worked risk instead.** Those are different questions:
regression testing asks "is this still true," first-execution testing asks "was this ever true."

So **the first E2E pass over agent-written code is closer to acceptance testing than regression
testing.** Walk the happy path of _every claimed feature_ before going deep on any one. An agent
reporting "implemented and working" without having driven the UI has verified compilation, not
behavior.

One structural note: agent-written code duplicates rather than refactors (copy-pasted code overtook
"moved" code for the first time on record in 2024, while refactoring fell from 25% of changed lines
to under 10%). Duplicated logic means a fix in one place silently leaves the other copies broken —
which favors organizing E2E coverage **per user-facing flow** rather than per module, since the
flow is what catches the un-updated copy.

## Keeping the suite alive

The doctrine says **commit the specs** and **never wire them into CI**. Both are right, and together
they create a real problem worth naming: a suite that only ever grows and is only ever run by hand
rots quietly, so the next pass opens by repairing tests rather than finding bugs.

**The framing is the actual problem, not the CI rule.** "The durable artifact of the pass and the
seed of an ongoing suite" describes accretion. What rots a suite is that nothing ever forces a
decision about whether a given spec still earns its slot. CI at least makes a broken test _visible_;
manual-only makes it invisible until someone runs it, and the longer since the last run, the higher
the odds it's broken for boring reasons and the lower the odds anyone bothers.

The fix is a budget and an eviction rule:

- **Cap the committed suite** at roughly 10–15 specs. A cap forces the "which of these earns its
  place" conversation that accretion avoids.
- **Every spec names the production failure it catches**, in a one-line comment at the top. That's
  the substitute for the documented ownership a team would have, sized for one person. If you can't
  name the failure, the spec doesn't go in.
- ⚠️ **Any spec that fails for a non-bug reason gets fixed in that session or deleted in that
  session.** Never committed-and-broken. This is the rule that actually prevents rot, and it covers
  staleness, not just flakiness.
- **Deleting a stale spec is a success, not a regression.** Say so in the pass report, so the
  deletion is a visible decision rather than silent shrinkage. Without this stated plainly, deletion
  feels like losing coverage and nobody does it.

**Run the existing suite first, before writing anything new.** That tells you how much rot
accumulated since last time, and separates "the app broke" from "the tests decayed" — different
findings with different fixes, and conflating them is how a pass becomes an afternoon of confusion.

**The cheap rot-catcher that costs no CI minutes:** type-check the suite in CI without running it.
One repo here already does exactly this, and it's the right compromise — specs can't silently rot
into non-compilation, and no browser is ever downloaded.

```yaml
- run: npx tsc --noEmit -p tests/e2e/tsconfig.json || true
```
