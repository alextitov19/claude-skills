---
name: pr-review
description: Reviews a pull request, branch, or working-tree diff against this codebase's own standards — tenant isolation, the API contract, context and concurrency discipline, interface quality, and UI copy — rather than generic correctness. Use when asked to review a PR or branch, check a diff before shipping, or assess whether code that already shipped is broken. Produces a small number of verified findings with file:line evidence traced to a concrete failure, and can post them to the PR.
---

# PR review

**Assume you are the only review this code will ever get.**

That is the literal situation here, not a worst case. Across ~600 merged PRs in this org there
are 13 human review actions; 41% of PRs merge within five minutes of opening; and the PR is
usually written _after_ the code is already running in production — one of them says so
outright: _"this PR is the review of code that is live, not a proposal."_

Two consequences shape everything below.

**The question is not "should this merge." It's "is this broken right now?"** Findings framed
around mergeability, style consistency, or hypothetical future risk are worthless. A finding
that traces a concrete mechanism to a live failure is the entire product.

**Completeness is not available.** The mean PR here changes 3,263 lines and 34 of them exceeded
10,000. Attempting to cover the diff produces noise. Pick two or three load-bearing claims,
verify each exhaustively to `file:line`, and say plainly what you checked — so the reader knows
the scope of the assurance rather than assuming it was total.

**Boundary.** Claude Code's built-in `/code-review` hunts generic correctness bugs with effort
levels and `--fix`. Run both. What this one adds is what a generic reviewer cannot know: the
house standards carried by the `backend` and `frontend` skills, the repo's own `CLAUDE.md`, tenant
isolation, the OpenAPI contract, and the scope agreement.

Where the **Ponytail** plugin is installed, its `ponytail-review` is another generic pass
(correctness, risk, load, tests, and **what to delete**). ⚠️ **Over-engineering findings belong
to it, never to this skill.** "This could be smaller" is a judgment of the author's approach,
not a live failure, and the non-negotiables below rule those out here.

## Workflow

### 1. Scope

Establish exactly what is under review before reading anything.

- **A PR** → diff against the **merge base**, not the branch tip.
- **A local branch** → same, against its merge base with the default branch.
- **Uncommitted work** → the working tree and staged diff.

Diffing two-dot instead of three-dot silently pulls unrelated commits from main into the review.
Always fetch first — a stale cached ref produces a merge base that predates squash-merged work
and inflates the diff from twelve files to three hundred. **Check untracked files explicitly**;
a brand-new file is the one most worth reviewing and it is invisible to `git diff`. See
`references/mechanics.md`.

If base resolution fails, **stop**. A silently narrowed scope produces a clean review that means
nothing.

### 2. Run the gate yourself

**Do not read CI status. Run the tooling locally.**

CI here is missing, deleted, or red in most repos — two Go repos have had `.github/` removed
entirely, and one accumulated 232 consecutively failing runs before the workflows were deleted.
Actions minutes are a real budget that has already caused an outage. **And green means little:**
one repo's Go workflow was red for weeks on `govulncheck` alone while vet, lint, and test passed.

```bash
golangci-lint run ./... ; go vet ./... ; go test -race ./... ; govulncheck ./...
npx tsc --noEmit ; <pkg> run lint ; <pkg> test
```

Everything those report is **out of scope for the review** — already handled, and re-reporting
it is the fastest way to be ignored. This also gives verification teeth later: a behavioral
claim can be _checked_ by running the test.

### 3. Orient

Read, in this order:

1. **The repo's own `CLAUDE.md`.** These run 15–155KB here and encode hard-won, repo-specific
   invariants. Generic review against a repo like this misfires — a documented design decision
   turns what looks like a bug into correct behavior, and occasionally the reverse.
2. **The PR body and commits.** They are long-form here and state what shipped, its production
   status, and what was learned the hard way. A change that looks wrong is usually one whose
   purpose you don't have yet.
3. **The last week of `CHANGELOG.md`** where one exists.
4. **The house standards** for what the diff touches — `backend` for Go, `frontend` for
   React/RN/Swift.
5. **The scope agreement**, on client work. _"Does this implement what we agreed to build, and
   did it quietly add something that wasn't scoped?"_ is a question no other reviewer can ask.
6. **The design doc, if the change had one.** Read the section the diff implements and judge
   the diff against it. A repo-wide doc-versus-code sweep is not a review; that's EGM's
   `egm-drift-report`, which the user runs.

### 4. Review

Pick your targets, then go deep rather than wide. Load the lens for what the diff touches:

- `references/lenses-go.md` — Go backend
- `references/lenses-web.md` — React, React Native, TypeScript
- `references/review-craft.md` — what to look for that tools can't, and what to leave alone

Judge against the standard the codebase holds, not an ideal. An in-flight port that is
deliberately wire-compatible with its Python predecessor is not wrong for having a DRF-shaped
error body — that constraint is documented.

### 5. Verify by attacking your own findings

Before reporting anything, **try to refute it.** Read the surrounding code, follow the call
path, check whether a guard exists elsewhere. Where a fix is proposed, treat it as a hypothesis
and validate it — run the test, check the call sites.

Drop anything you cannot state as a concrete failure: specific input or state, and the wrong
outcome that follows. "This could be a problem" is not a finding.

⚠️ **Require evidence, never justification.** A `file:line` citation is grounding and reduces
invented findings. Free-form prose arguing why something is wrong is rationalization, and
measurably _increases_ them — a model asked to justify a judgment invents the justification.
That's why this step is "try to refute," not "explain the problem."

### 6. Report

Default to a terminal report. When posting to the PR, **post an issue comment via
`gh pr comment`** — that is what every working example in this org does, and inline review
comments are absent from every repo you author.

⚠️ **Never create a formal review with APPROVE or REQUEST_CHANGES.** None of the ~600 PRs here
work that way, and a review state can satisfy or block branch protection in ways nobody asked
for.

Format, voice, severity, and confidence are in `references/reporting.md`.

**If a finding turns out to be wrong after you posted it, retract it in-thread** rather than
editing it away. That's established practice here — the reasoning stays auditable.

### Re-review

When re-reviewing after fixes, **verify each prior finding end to end and say whether it is
genuinely closed**, with the trace. Suppress new nits entirely; report only blocking findings.
Otherwise a one-line fix reaches round seven on style. Findings the author declined stay
declined.

## Non-negotiables

- **The bar is "broken in production," not "could be better."**
- **Never report what a linter, type checker, or the test suite catches.** Run them first.
- **Target one to three findings.** A production reviewer running at scale averages ~1.2. Ten
  findings on a large diff means the bar slipped. The failure mode isn't missing a bug — it's
  being switched off.
- **Every finding carries `file:line` and a concrete failure scenario.** No abstract concerns.
- **Say what you checked and found clean**, so the reader knows the scope of the assurance.
- **Don't review code the diff didn't touch.** Mark adjacent problems `pre-existing`.
- **Never rewrite the author's approach as a finding.** "I'd have done this differently" is not
  a defect.
- **Never commit, push, or merge.** Report; the author decides.

## Companions

**Standalone**, and stronger with `backend` and `frontend` installed — the Go and web lenses are grounded in their references, and will cross-check against them when present. Without them the lenses still apply; they just can't cite the house reasoning.

**Third-party, optional:** **Ponytail**'s `ponytail-review` owns over-engineering findings, and **EGM**'s `egm-drift-report` owns design-doc drift across a repo. Both are handoffs, not requirements.

## References

- `references/review-craft.md` — what the evidence says about automated review, the
  overcorrection trap, volume discipline, and reviewing AI-authored code.
- `references/lenses-go.md` · `references/lenses-web.md` — the stack checklists, ordered by
  consequence.
- `references/mechanics.md` — resolving the diff correctly and the `gh` surface.
- `references/reporting.md` — severity, confidence, finding anatomy, and the house voice.

> **Verified August 2026.** Version-pinned claims should be re-checked before relying on them.
