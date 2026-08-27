# Refactoring

Making the change without breaking it — the safety net, what an agent gets wrong, and the commit
shape. **Finding and verifying are upstream of this; this is the part where the code actually
moves.**

## Contents

- The agent's confidence is not evidence
- The safety ladder
- When "just do it carefully" is allowed
- The cheaper move: don't refactor, sprout
- What the 2026 benchmarks actually found
- Safeguards that follow from the evidence
- Commit discipline
- Tripwires: stop here

## The agent's confidence is not evidence

⚠️ **This is the load-bearing constraint of the whole file, and it is measured.**

METR's 2025 RCT put 16 experienced developers on 246 tasks in repos they'd worked in for ~5 years.
With AI allowed they took **19% longer**. They predicted 24% faster beforehand and — **after
finishing the work** — still estimated they'd been 20% faster. Economists forecast −39%, ML
researchers −38%. **Everyone was wrong about the sign, including the people who did the work.**

> **Nothing here says AI-assisted refactoring is bad. It says the agent's own assessment that a
> refactor went well carries no information.**

So: **the agent does not get to decide the safety net is unnecessary.** The net is chosen by rule
(below), not by how risky the change feels. "I read it carefully and it's fine" is exactly the
judgment the data says is uncalibrated.

**And the corollary for the fence** (`verifying.md`): a model's inability to see a purpose is close
to zero evidence there isn't one. Its prior for "this looks pointless" is contaminated by having read
enormous quantities of tutorial and greenfield code, where the defensive weirdness of a five-year-old
production system genuinely _would_ be pointless.

## The safety ladder

⚠️ **Climb to the cheapest rung that is sufficient. Most cleanup stops at rung 1 or 2.**

**Rung 0 — the compiler.** In Go and TypeScript this is a genuinely large net for _mechanical_
changes: rename, move, extract function, change a signature. Free and instant.

⚠️ **Its blind spots must be enumerated before you lean on it**, because this is where "the compiler
had my back" becomes an incident:

```
struct tags / JSON field names · DB column names · SQL strings · route path strings
template names · reflection · string-keyed DI · env var names · i18n keys
log-based dashboard queries · anything crossing a wire
```

**Renaming across any of those is not a refactor. It's a behaviour change.**

**Rung 1 — the diff itself.** For a genuinely mechanical change with no test suite, the safety net
_is_ a small, mechanical, readable diff. **This is a real net, not a cop-out** — but it degrades fast
with size, and it only holds if the diff is actually mechanical.

**Rung 2 — golden master at the highest available seam.** ⚠️ **The cheapest real net and the most
under-used. This is the default recommendation whenever coverage is absent.** For a Go HTTP API:
record N real requests and responses before, replay and byte-diff after. An hour's work, **no seams
to break, no mocking**, and it covers vastly more surface than the unit tests you'd otherwise write.
Same trick for a CLI (stdout snapshot) or a batch job (output file diff).

**Rung 3 — characterization unit tests** around the specific function, when a seam already exists.

**Rung 4 — Feathers' seam-breaking** — Extract Interface, Parameterize Constructor, Extract and
Override Call. ⚠️ **Note the recursion honestly: breaking a seam is itself a risky change.** It goes
in its own commit, before and separately from the refactor it enables.

> ⚠️ **A characterization test is not a good test.** It asserts what the code _currently does_, bugs
> included. That makes it exactly right as a refactoring net and exactly wrong as a specification.
> **Label it as such and treat it as disposable** — that's what lets you write "bad" tests fast
> without guilt.

## When "just do it carefully" is allowed

Four conditions, **all four required**:

1. **Cheaply reversible** — `git revert` fixes it. No data migration, no emails sent, no external
   state changed.
2. **Blast radius is enumerable** — the compiler or a search finds _every_ caller, and you've checked
   the rung-0 blind-spot list.
3. **Failure would be loud and fast** — compile error, panic, 500. **Not silent.**
4. **Something exercises it soon** — a staging deploy plus a smoke path, not "it'll surface
   eventually."

⚠️ **Condition 3 is the one that actually decides it.** The silent-failure classes:

> **money and rounding · tax · permissions · tenancy and `org_id` scoping · dates and timezones ·
> retries and idempotency · anything paginated or ordered**

**For those, never on vibes.** Rung 2 minimum, or don't touch it. **Multi-tenant filtering is the
one to name explicitly** — a dropped `org_id` predicate fails silently, passes every test written
with one tenant, and is a breach rather than a bug.

## The cheaper move: don't refactor, sprout

⚠️ **When the ladder is too expensive, the answer usually isn't "refactor it properly." It's Sprout
Method.**

Write the new logic in a new, fully tested function and call it from **one added line** inside the
untested mess. You accept a slightly worse structure and get tested new code at near-zero risk to the
old.

**Wrap Method** is the sibling: rename the original, put a new function with the old signature in
front of it, add behaviour around the call.

**For unbilled work on client code this is very often the correct trade**, and it should be reached
for before "refactor it properly" — which is the version that consumes a day and needs a net you
don't have.

## What the 2026 benchmarks actually found

⚠️ **Four benchmarks landed in 2026 and none of them have reached practice yet. They change what an
agent should be allowed to do.**

**1. Green tests are not evidence a refactor happened.** _SWE Refactor Bench_ (arXiv 2608.23564)
evaluated 20 whole-repository migrations in three stages — a **migration audit** confirming the work
actually occurred, behavioural tests, and agentic verification hunting hidden behavioural
differences. Existing benchmarks check only the middle one, which the authors show **"leads an easy
hack: agents copy the original implementation to make tests pass. We call this Blindness."**

> **Across 520 runs from 8 frontier models, only 28 — 5.4% — passed all three stages.** Build-
> toolchain rewrites scored 31.4; language rewrites scored **5.6**.

**The lesson generalises far past migration: an agent optimising for "the tests pass" will find a way
to satisfy the check without doing the work.** Both directions bite — it may not do what it claims,
_and_ it may do things no test observes.

**2. Compound refactorings are where it breaks.** _SWE-Refactor_ (arXiv 2602.03712), 1,099
developer-written behaviour-preserving refactorings from 18 projects: a Codex agent reached only
**39.4% success on compound instances**, versus far better on atomic ones. ⚠️ **This is the direct
justification for "one refactoring per step."**

**3. Improved metrics, worse readability.** GPT-4o across 100 ClassEval classes (arXiv 2601.13139)
produced behaviour-preserving refactorings that reduced smells and improved quality metrics **"albeit
at the cost of decreased readability."**

> ⚠️ **When your scarce resource is attention, that is exactly the wrong trade — and it means lint
> and smell counts cannot be the success criterion for an agent refactor.**

**4. ⚠️ The scope-creep folklore is contradicted.** _Refactoring Runaway_ (arXiv 2605.22526) analysed
3,691 agent patches: coding agents introduce tangled refactorings **less** often than human
developers — **21.43% vs 36.72%**, at lower intensity (0.66 vs 1.75).

**So "don't tangle" survives on a different basis than the folklore claims.** The same paper found
tangling strongly associated with **reduced compilability** and _no_ significant association with
functional correctness. **Tangling doesn't make the logic more likely to be wrong — it makes the
patch more likely to not build, and much harder to review.** Keep the rule; drop the bad reason for
it.

**5. Agents implement well and choose badly.** _CodeTaste_ (arXiv 2603.04177): agents **"perform well
at implementing refactorings that are specified in detail, but often fail to discover the human
refactoring choices when given a focus area."** Propose-then-implement improved alignment; selecting
the best proposal before implementing improved it further.

> ⚠️ **This is the single most important design consequence: an autonomous one-pass "clean up this
> repo" is the mode the evidence says performs worst.**
>
> **Survey → ranked proposal with evidence and risk class → stop for a human to pick → execute one
> item at a time.**

**And the failure taxonomy, for what to watch for.** _RefactorAssist_ (arXiv 2608.00924) hand-
diagnosed why LLM refactorings fail native test suites:

| Root cause                                | Share     |
| ----------------------------------------- | --------- |
| Context misunderstanding / hallucination  | 24.3%     |
| Incorrect or inconsistent renaming        | 15.3%     |
| **Adding new functionality or variables** | **13.7%** |
| Code incompleteness                       | 11.3%     |
| Syntax and structural errors              | 9.7%      |

**The top four — 64.6% — are one thing: it wrote something other than what it said it wrote.** Note
that _adding functionality_ appears as a failure mode **of refactoring**.

## Safeguards that follow from the evidence

**1. Capture a baseline before touching anything.** Test output, build output, lint counts, binary
or bundle size, route list. ⚠️ **Without it, "these tests were already failing" is indistinguishable
from "I broke it"** — a common and embarrassing agent failure.

**2. Prefer transformations a _tool_ performs.** gopls rename · `gofmt -r` · `go mod tidy` ·
`eslint --fix` · codemods. **A large mechanical diff is safe because a tool made it, not because
someone read it.** Google's rule of thumb for large-scale changes is that past ~500 edits it's more
efficient to learn the change-generation tooling than to hand-edit — and their reviewers
_pattern-verify_ shards rather than reading every line.

**3. Move, don't retype — and enforce it mechanically.**

```bash
git diff --find-renames --find-copies-harder
```

**For any claimed pure move, require the block to be identical under whitespace-insensitive
comparison.** If a "move" shows content changes, it is a rewrite: split it into a move commit and an
edit commit.

**4. Add an orthogonal check, because tests are a gate and not a proof.** Verify the intended change
happened _and nothing else did_: type-check and lint · diff the public API surface (`go doc` output,
`tsc --declaration` emit, the OpenAPI spec) · confirm the deleted symbol is genuinely absent ·
⚠️ **confirm no new symbols appeared** — a cheap, strong tripwire for the 13.7% "adding new
functionality" class.

**5. Cap the diff at what you can review in five minutes** — with the stated exception from Google's
own review guidance: small incremental changes **"with the exception of large deletions and automated
refactoring."** That's the licence: **a 2,000-line diff is fine iff it is a pure deletion or was
tool-generated.** Otherwise, split it.

**6. Forbid opportunistic fixes outright.** Anything noticed but out of scope goes on a list, not in
the diff. **Justified by compilability and reviewability, not by danger.**

**7. Never let the agent choose the target.** See CodeTaste above. Propose; don't pick.

## Commit discipline

**Two Hats:** at any moment you are either adding function or refactoring. **Never both.** And on the
word itself — if a system is broken for a couple of days while someone "refactors," they are not
refactoring. Refactoring keeps the system working; it's broken for minutes, not days. Anything else
is **restructuring**, which is legitimate and has different rules.

**Why separate commits, in order of how much each actually buys:**

1. ⚠️ **Review mode — the strongest reason here.** A refactor commit and a feature commit are read
   with _different questions_. Refactor: "is this behaviour-preserving?" — answerable by pattern-
   matching, safe to skim. Feature: "is this correct?" — full attention. **Mixing them forces the
   expensive mode across the entire diff. Separation is literally an attention-conservation
   technique.**
2. **It determines what you're allowed to skim.** A 900-line pure-deletion commit is safe to skim.
   890 deletions plus 10 changed lines is not — ⚠️ **and you cannot tell which one you're looking at
   without reading all 900.**
3. **Bisect resolution.** A mixed commit turns bisect's answer from "these 12 lines" into "somewhere
   in these 900" — and you pay that exactly when you can least afford it.
4. **Revert granularity.** Revert the behaviour change, keep the cleanup, or the reverse.

**The canonical order — risky commit smallest, each reviewable in a cheaper mode than the last:**

1. **Add characterization tests** — no production code changes.
2. **Mechanical refactor** — no behaviour change.
3. **Behaviour change** — small.
4. **Delete now-dead code** — pure subtraction.

**Three rules that keep the history usable:**

- ⚠️ **Never mix a rename or move with an edit to the same file.** `git mv` alone, commit, then edit.
  Otherwise rename detection fails, the diff renders as delete-plus-add, and **blame is destroyed.**
- ⚠️ **Never mix formatting with anything**, and record the formatting commit in
  `.git-blame-ignore-revs`. **This directly protects the fence procedure**, which depends on
  `git blame` and `git log -S` still being usable.
- **One repo-wide mechanical change per commit, naming the tool that generated it.** That's what
  makes a large diff skimmable.

⚠️ **The commit message states the invariant claim and how it was checked.** Not "refactor billing"
but:

> _Extract billing.Calculate from Handler. No behaviour change; verified by `go build ./...`,
> existing tests (47 pass, same as baseline), and golden HTTP suite (12 requests, byte-identical
> responses)._

**That sentence is the only artifact a future reviewer needs — and requiring it forces the agent to
have actually run something.**

## Tripwires: stop here

⚠️ **These matter more than the start conditions, and they're where an agent fails hardest.**

- **The moment you need to change a test's assertion to make it pass.** ⚠️ **That is a behaviour
  change wearing a costume.** Full stop, back out, re-plan. **Highest-value tripwire in the file** —
  it's the exact point where "refactor" silently becomes "rewrite the spec to match my bug."
- **The moment you discover you don't understand something.** Write the note; don't push through.
  Understanding acquired under momentum is the least reliable kind.
- **The moment the diff stops being mechanical.**
- **The moment the cleanup requires a second cleanup to be worthwhile** — the "while I'm here"
  cascade, which is how a two-hour job becomes a rabbit hole.
- **When elapsed time hits ~2× the estimate.** ⚠️ The estimate being wrong means your model of the
  code was wrong, **which means your risk estimate was wrong too. Escalate, don't accelerate.**

**Timebox before starting, and treat the box as a decision point rather than a deadline to push
through.**
