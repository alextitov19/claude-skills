# The full pass

The systematic whole-app QA sweep. Hours, not minutes. Run it before a client demo, before a
milestone, or when someone asks "is this thing actually ready."

**Do not reach for this when the question is narrow.** "Does checkout work now" is a Flow test. The
full pass answers a different question: _what is broken anywhere in this app right now._

## Contents

- Where the work goes
- 1. Risk-score before writing anything
- 2. Run what already exists, first
- 3. Order: what to test first
- 4. Author, run, iterate
- 5. Stop conditions
- The report

## Where the work goes

**Commit the specs on the working branch, the way you already work.** Do not open a
`qa/full-app-test-<date>` branch and a draft PR.

That ceremony is in the original command and it is dead in practice: across 18 repos, **zero draft
QA PRs ever survived** — every one was merged — and the last `qa/full-app-test-*` branch (July 2026)
was never pushed at all. Meanwhile spec files land daily on ordinary feature branches. The ceremony
lost; the practice won.

⚠️ **What survives from that workflow is the report format**, at the end of this file. That part
is genuinely good and it's how these results get consumed. Keep it whether or not a PR exists.

**Where a PR does exist**, put the running bug checklist and the deferred list in its body. Where
one doesn't, they go in the chat report.

## 1. Risk-score before writing anything

The original command says to test everything, which is how a full pass turns into three days.
Score first, then let the score decide depth.

**Blast radius, two hops.** For each area the release touched, list what depends on it directly and
what depends on _that_. The regressions you miss are always in the second hop.

**Then score each area, likelihood × impact, 1–5 each:**

| Score | Depth                                                              |
| ----- | ------------------------------------------------------------------ |
| 20–25 | Exhaustive — happy path, every failure mode, cross-role, edge data |
| 12–19 | Heavy — happy path plus the main failure modes                     |
| 6–11  | Standard — happy path plus one failure mode                        |
| 1–5   | Smoke, or skip and say so                                          |

Impact 5 is reserved for the things that don't get a second chance: **auth or permission bypass,
cross-tenant exposure, and irreversible side effects** — money moved, inventory deducted,
notifications sent to real people.

⚠️ **Do not write a `TEST_PLAN.md`.** They rot fast — in one audit, six of thirteen were stale by two
months or more; a plan dated in May sitting next to specs edited in August is worse than no file,
because it reads as current coverage. **The scoring lives in the report**, which is dated by
construction and nobody mistakes for a live document.

## 2. Run what already exists, first

Before writing a single new spec, run the suite that's already committed.

This separates **"the app broke"** from **"the tests decayed"** — two different findings with two
different fixes, and conflating them is how a pass becomes an afternoon of confusion. It also tells
you immediately how much rot accumulated since last time.

Anything that fails for a non-bug reason gets fixed now or deleted now. See `strategy.md`.

## 3. Order: what to test first

Descending consequence, so that if the pass gets cut short you lost the cheap end.

1. **Tenant isolation and permissions.** The only category here whose failure mode is a breach
   rather than a bug. Test it by acting as A, then authenticating as B and attempting to read,
   edit, and delete A's resource **by direct ID** — not merely by checking that B's list view looks
   right. A UI that hides the row while the API still serves it is the common real finding.
2. **Auth.** Everything else is unreachable if this breaks, and session expiry is chronically
   untested.
3. **Money.** Payments, billing state transitions, webhook handling. Test mode only.
4. **Silent failures.** Emails, webhooks, background jobs, uploads that return 200 and store
   nothing. Verify the side effect, not the success toast.
5. **The core CRUD loop** per primary resource.
6. **States and viewports** — empty, error, offline, mobile, accessibility. See `visual.md`.
7. **Performance smells** on the heaviest pages: slow loads, layout shift, console errors.

## 4. Author, run, iterate

Group by area: `auth.spec.ts`, `permissions.spec.ts`, `crud-<resource>.spec.ts`. The toolkit —
config, `storageState` fixtures, locators, traces — is in `playwright.md`.

```bash
playwright test --reporter=list                       # the full pass
playwright test path/to.spec.ts --headed --trace=on   # debugging one spec
playwright show-report                                # read the results back
playwright show-trace test-results/.../trace.zip      # read one failure properly
playwright test -g "<scenario name>"                  # confirm a single fix
```

For every failure capture **steps, expected, actual, the trace or screenshot path, and any console
or network errors.** "Test failed" is not a bug report.

Fix as you go, and **re-run that specific spec** before moving on. A fix you didn't re-run is a
guess.

**Defer explicitly rather than half-fixing.** A bug needing a schema migration, a design decision,
or a third-party change goes under **Deferred** with its reasoning. An attempted fix outside the
scope of a QA pass is how the pass stops being reviewable.

## 5. Stop conditions

- **Nothing is done until every scored area has passed or been explicitly deferred with
  justification.**
- **Commit the specs**, within the cap in `strategy.md` — and delete what stopped earning its slot,
  saying so in the report.
- ⚠️ **Do not add any of this to CI.** See `SKILL.md`.

## The report

Post in chat when done. Bullets over prose.

- **Coverage** — areas tested with their risk scores, areas skipped and why, spec files added or
  deleted.
- **Bugs found and fixed** — one line each: scenario, root cause, fix, commit SHA.
- **Bugs deferred** — one line each: scenario, why, suggested next step.
- **Regressions and risks** — anything that passed but felt fragile, slow, or inconsistent. People
  skip this section and it's the one that predicts the next pass's findings.
- **Follow-ups** — refactors worth doing, monitoring worth adding. **Never suggest promoting these
  specs to CI.**
- **How to re-run** — the exact commands.

⚠️ **Report what you did not test.** A pass that quietly covered 60% of what it scored and reports
only its findings tells the reader the app is in better shape than you actually know it to be. The
boundary of the assurance is part of the result.
