---
name: e2e-testing
description: Drives a running application end to end to find out whether it actually works — Playwright for web, Maestro for React Native, including visual and accessibility checks. Use when asked to test an app, run a QA pass, verify a flow works after building it, smoke-test a deploy, or write E2E specs. Tests the deployed environment rather than localhost, reads its own artifacts back rather than trusting exit codes, and never wires the suite into CI.
---

# E2E testing

Everything else verifies that code _reads_ correctly. This verifies that the app _runs_
correctly — which is a different question, and the only one a user experiences.

**The core discipline: a test run you didn't look at proves nothing.** A green exit code means
the assertions you wrote passed, not that the app works. Read the screenshots, read the trace,
read what the app actually did.

## Pick the mode first

These are three different jobs with different budgets. Decide which one you're doing before
touching anything.

| Mode          | When                              | Budget      | Shape                                                                                               |
| ------------- | --------------------------------- | ----------- | --------------------------------------------------------------------------------------------------- |
| **Smoke**     | After a deploy                    | ~2 minutes  | A handful of read-only checks: the app loads, auth works, the main list renders, no console errors. |
| **Flow**      | Just built or changed a feature   | ~10 minutes | Drive that one flow properly, including its failure cases. This is the most common mode.            |
| **Full pass** | Before a client demo or milestone | Hours       | The whole app, systematically. See `references/full-pass.md`.                                       |

Most requests are **Flow**. Reaching for a full pass when someone asked "does the checkout work
now" wastes an hour and answers a question they didn't ask.

## Workflow

### 1. Target the environment, and confirm it's safe

**Test the deployed environment, not localhost.** Localhost tests a build that nobody will use;
the deployed app is where the config, the CDN, the real database, and the actual auth live.

Resolve the URLs before writing anything:

```bash
vercel ls / vercel inspect        # frontend
heroku apps:info -a <app>         # or: doctl apps list
```

Then confirm the frontend's `NEXT_PUBLIC_API_URL` (or equivalent) actually resolves to the
backend you intend to test — a frontend pointed at a different API silently invalidates the run.

⚠️ **Hard stops. Do not proceed if any of these are true:**

- The environment holds **real customer data**.
- Third-party services are in **live mode** — Stripe live keys, real email or SMS to non-test
  addresses, webhooks to external partners.
- The action would modify **shared infrastructure** — DNS, production schema outside a
  migration, secrets.

**If you cannot tell whether an environment is safe to write to, stop and ask.** This is the one
place in this skill where guessing is unacceptable — the downside is a client's real data.

Where the app is genuinely pre-launch with no real users, treat it as a QA environment: create,
modify, and delete freely, and make as many accounts as the flows need.

### 2. Decide what to test, and what not to

Testing everything produces a slow suite nobody runs. Risk-rank instead:

- **What breaks silently?** A failure the user sees is self-reporting. A failure that quietly
  writes wrong data, skips an email, or exposes another tenant's row is not.
- **What did this change touch, and what's two hops downstream?** Direct blast radius is
  obvious; the second hop is where missed regressions live.
- **What can only be caught here?** Auth, payment, upload, cross-role visibility, and anything
  crossing a system boundary. If a unit or integration test could cover it, it should.

See `references/strategy.md` for the coverage model and what _not_ to E2E.

### 3. Drive it

- **Web** → `references/playwright.md`
- **React Native** → `references/mobile.md`
- **Visual and accessibility checks** → `references/visual.md`

Prefer role and label locators over CSS. Fail the test on unexpected console errors and page
errors — they catch real breakage the assertions miss.

### 4. Read the artifacts back

This is the step that separates a real test pass from a green tick.

On failure, start with **`test-results/<test>/error-context.md`** — Playwright writes it
automatically on every failure and it carries the error, the full call log, and an aria snapshot of
the page at the moment it broke. It frequently ends the investigation on its own.

Then use the **headless trace inspector**, which needs no GUI:

```bash
npx playwright trace open test-results/<test>/trace.zip
npx playwright trace actions --errors-only
npx playwright trace snapshot <id>
npx playwright trace close
```

On success for anything visual, **look at the screenshot** — the assertions only checked what you
thought to assert.

⚠️ **Never trust the exit code alone.** `--reporter=json` gives you
`stats: {expected, unexpected, flaky, skipped}`. On mobile, the JUnit report is actively misleading
— read `commands-*.json` instead. See `mobile.md`.

`references/visual.md` covers how to judge a screenshot rather than merely capture one.

### 5. Fix, then re-verify

When a test catches a bug, fix it and **re-run that specific test** to confirm. A fix you
didn't re-run is a guess.

If a bug is out of scope or risky to fix in this pass — it needs a migration, a design decision,
or a third-party change — **defer it explicitly with reasoning** rather than half-fixing it.

## Non-negotiables

- ⚠️ **Never wire this suite into CI.** Not GitHub Actions, not Vercel checks, not a pre-commit
  hook, not a required check. Three reasons, all real: it runs against a shared deployed
  environment and mutates data, so concurrent runs stomp on each other; browser binaries and
  full-suite runtime are too heavy per-PR; and bugs found here get fixed interactively in the same
  session, so CI gating just produces noisy red builds.

  The best statement of this rule comes from a real CI config, and it names the incident
  rather than just asserting the policy:

  > It does NOT run tests/e2e. That suite is marked LOCAL-ONLY in its own package.json and the
  > marking is correct: it drives the SHARED dev instance, mutates its data, and sends real email
  > through the platform's SES account. Running it per-push would mean concurrent jobs fighting
  > over the same tenant, and — the sharper problem — the platform's bounce circuit breaker is
  > keyed on the ENV-STRIPPED app name, so a CI run against dev can pause sending on PRODUCTION.
  > That has happened twice. A real e2e gate needs an ephemeral instance or an isolated seeded
  > tenant first; until then, running it by hand is **the honest arrangement, not an oversight.**

  **Scope of the rule:** it targets a suite that drives a **shared deployed environment**. A suite
  that stands up its own throwaway stack, or runs against an in-process mock, is a different thing
  and the three reasons above don't apply to it. Don't rip one of those out on sight — say what you
  found and let the owner decide. **What you should remove on sight is any CI entry pointed at a
  shared deployment.**

  **The cheap rot-catcher:** type-check the specs in CI without running them
  (`npx tsc --noEmit -p tests/e2e/tsconfig.json`). No browser download, no minutes to speak of, and
  specs can't silently rot into non-compilation.

- **Never test against real customer data.** Stop and ask when unsure.
- **Third-party services in test mode only.**
- **A flaky test is worse than no test** — negative value, not low value, because it trains you to
  read red as noise, so the next _real_ failure reads as noise too. Fix it or delete it. **Never
  paper over it with a retry:** reaching 95% confidence that a passing test isn't flaky would take
  ~170 reruns, so a retry doesn't recover the signal, it just hides that you lost it.
- **Never `waitForTimeout`.** A sleep is a flake with a delay built in — and timeouts are the
  single largest flake class measured anywhere (70% of flaky failures in one large study).
- **Leave the environment usable.** Unique-per-run identifiers **and** a sweeper. Teardown is a
  nice-to-have: it doesn't run when a test crashes, and crashes correlate with the runs that made
  the most mess.
- **Commit the specs — but cap and evict.** They're the record of the pass, not a regression net
  (nothing runs them automatically). Keep roughly 10–15, have each name the production failure it
  catches, and **delete the ones that stopped earning their slot — that's a success, not lost
  coverage.**
- **Report what you did not test**, so the reader knows the boundary of the assurance.
- **"It passes its tests" is not evidence for agent-written code.** Of generated candidates that
  passed their public tests, 53% failed hidden ones — the same misunderstanding wrote both the code
  and the test. Driving the running app is the only thing that breaks that circularity.
  ⚠️ **Ponytail's "leave one small test" rule** is about unit checks on new logic. It is not a
  substitute for this, for exactly that reason.

## Companions

**Standalone.** Pairs with `frontend` and `backend` (what it verifies) and `demo-recording` (which reuses the same drivers to capture footage rather than assert on it).

**Third-party, optional:** a screen that works but looks generated is a `frontend` or **Unslop** finding, not an E2E failure. Note it in one line and hand it off rather than letting aesthetics into pass/fail.

## References

- `references/strategy.md` — how much E2E, what deserves a test, flakiness economics, and
  handling test data in a shared deployed environment.
- `references/playwright.md` — the web toolkit: selectors that survive a redesign, auth state,
  fixtures, traces, and the MCP option.
- `references/mobile.md` — Maestro for React Native, driving a simulator interactively, and
  the build you need before you can test at all.
- `references/visual.md` — visual and accessibility verification, and how an agent should judge
  a screenshot.
- `references/full-pass.md` — the systematic whole-app QA pass: risk-scoring the app, the order to
  work in, and the report format.

> **Verified August 2026.** Version-pinned claims should be re-checked before relying on them.
