# Deciding

Whether to clean at all, what to leave alone, and when to stop.

## Contents

- Interest is only paid where you change code
- Don't quote the industry numbers
- The free-day order
- What's worth cleaning, ranked
- What would be a mistake to touch
- The cross-repo duplication question
- Stale documentation
- Half-finished migrations
- Six tests for "leave it alone"
- When to stop
- The report

## Interest is only paid where you change code

⚠️ **The one rule that kills most cleanup proposals, and it's Fowler's:**

> _"If I have a terrible area of the code base, one that's a nightmare to change, it's not a problem
> if I don't have to modify it."_

**Terrible-but-stable code is free.** Debt accrues interest only where you touch it — so the
justification for any cleanup is a **specific next change**, never a smell.

⚠️ **And the commercial consequence, which matters more here than the technical one: preparatory
refactoring is billable.**

Kent Beck's formulation — _"for each desired change, make the change easy (warning: this may be
hard), then make the easy change"_ — is not just a technique. **Cleanup framed as "make the codebase
nicer" is unbilled charity. The identical work framed as "the first half of shipping this endpoint"
is scoped work.**

> **Always prefer the second framing. It's the difference between cleanup that competes with revenue
> and cleanup that _is_ revenue.**

**The unit of cost here is re-orientation, not lines.** Standard tech-debt reasoning assumes a team
resident in one codebase. **When you re-enter a codebase cold instead, that inverts what's
expensive:**

- ⚠️ **Expensive: anything that makes you build a _wrong_ mental model and act on it.** Dead code
  that looks live · five near-identical handlers where three have diverged · a name that lies · a
  README describing an architecture that's gone · a `.env.example` missing half the vars.
- **Cheap: code that is ugly but honest.** A 200-line function you can read top to bottom costs one
  read. **A 40-line function that lies costs a debugging session.**

**So rank by "how much does this reduce what I must hold in my head, per unit of risk"** — not by
cyclomatic complexity and not by lint count.

**Target by churn, not by smell.** Cleaning a file nobody touches returns definitionally zero:

```bash
git log --format=format: --name-only | sort | uniq -c | sort -rn | head -40
```

Intersect that with file size and you have the hotspot list, with no proprietary metric involved.

## Don't quote the industry numbers

⚠️ **Most circulating cost-of-tech-debt figures are laundered vendor estimates. Don't cite them and
don't let them into a client conversation.**

- **"$2.41T cost of poor software quality"** (CISQ) — a top-down national aggregate assembled from
  prior secondary estimates, published by a consortium whose members sell code-quality tooling. It
  cannot be decomposed to one project. ⚠️ **Watch how folklore launders itself: a peer-reviewed paper
  cites it for business relevance, and then people cite the paper.**
- **Stripe's "$300B developer coefficient"**, Gartner's debt figures — self-reported vendor surveys,
  no published method.
- **"A defect costs 100× more to fix in production"** — the Boehm 1:10:100 curve. **Contested**; the
  citation chain has been traced and found thin. Don't use it as fact.

**What is actually measured, and is worth knowing:**

- **Google (FSE 2022)** ran a lagged panel analysis over 39 productivity factors: increases in
  perceived code quality are _followed by_ increased productivity, but not the reverse. **Establishes
  direction, not magnitude** — both sides are self-reported.
- **Tornhill & Borg (2022)**, 39 codebases, 30,737 files: time-in-development per file rose **+78% at
  merely "Warning"** and +124% at "Alert." ⚠️ **Caveats are serious** — the health metric is
  proprietary to the first author's company, the sample is entirely its customers, and the authors
  themselves concede they can't resolve causality.
- **Fowler is honest that his own version is intuition.** The quality-versus-speed crossover graph is
  in his words a **"pseudo-graph,"** and on payback he writes: _"The way I assess where lines cross
  is by canvassing the opinion of skilled developers that I know."_

> ⚠️ **The evidence supports "quality and delivery speed are not opposed" and "cruft costs most where
> you're working." It supports no ROI figure whatsoever.**
>
> **Any number this skill emits should be its own measurement of the repo in front of it, not a
> citation.**

## The free-day order

⚠️ **Ordered by relief per unit of risk, which is not the order that feels satisfying.**

**1. Land the finished deletion that never merged.** ⚠️ **The highest-value cleanup is usually
cleanup someone already did and never shipped** — a `chore/dead-code-removal`-style branch carrying
thousands of deleted lines, cold for months. **The work is done and the risk was already taken.**
Every week it sits it drifts further from main and gets harder to land.

**Check for one before writing a single new deletion:**

```bash
git branch -r --no-merged origin/main --format='%(refname:short)' |
  while read b; do printf '%s %s\n' "$(git log -1 --format=%cs "$b")" "$b"; done | sort
git log --stat origin/main..<candidate> | tail -5    # is it mostly deletions?
git merge-tree --write-tree origin/main <candidate>  # does it still merge? nothing is mutated
```

⚠️ **A large deletion branch usually still merges cleanly even months later**, because deletions
conflict far less than edits do. Check before assuming it's too late.

**2. Prune zero-commit agent worktrees.** ⚠️ **Check `ahead` before deleting and keep the ones
carrying commits.**

```bash
git worktree list
git rev-list --count origin/main..<branch>   # 0 = nothing unique, safe to remove
git worktree prune
```

**3. Delete merged remote branches.** Already in main by definition — zero risk, pure noise
reduction.

**4. Triage stale branches by age, not count.** ⚠️ **Branch count points at the wrong repo.** A repo
with a hundred unmerged branches and **none older than 90 days** is an active repo mid-flight. A repo
with sixty of which three-quarters are stale is the graveyard — and it will look tidier by count.

```bash
for b in $(git branch -r --no-merged origin/main --format='%(refname:short)'); do
  printf '%s %s\n' "$(git log -1 --format=%cs "$b")" "$b"
done | sort
```

**Read the names before deleting.** Most are dead; the occasional `fix/security-audit-*` deserves a
look first.

**5. Only then, code.** Genuine orphan rates typically run **1–6%**, so dead code is a minority case
and rarely where the relief is. Verify each one — `verifying.md`.

## What's worth cleaning, ranked

⚠️ **Ordered by attention recovered ÷ (risk × verification cost). Two of these sit somewhere other
than instinct puts them.**

**Tier 0 — non-code staleness.** Dead docs, a README describing a different architecture, a
`docker-compose.yml` with services that no longer exist, dead CI workflows, merged branches, TODOs
from 2023, commented-out blocks. ⚠️ **Zero behaviour risk, zero test requirement, and it sits at the
top of the funnel for a cold re-entry. For anyone reopening a repo months later, a correct README is
worth more than a refactored service layer.**

**Tier 1 — dead code and unused dependencies.** ⚠️ **This tier splits on verification asymmetry**:
unexported Go symbols, compiler-proven unreachable branches, and `go mod tidy` are near-sound; exported
library symbols, reflection, string-keyed DI, route registration, template names, generated code and
SQL are not. **The sound half is mechanical. The unsound half is fence territory.**

**Dependency removal is the only cleanup with a real security return.** Google's dependency-management
chapter puts it exactly right: _"Even if we import a dependency with no intent of upgrading it,
discovered security vulnerabilities, changing platforms, and evolving dependency networks can conspire
to force that upgrade, regardless of our intent."_ **Every dependency deleted is a future forced
upgrade you don't pay — across every client that has it.**

**Tier 2 — duplication that has actually diverged.** By the attention metric this is the highest-value
_code_ item, because divergence is precisely where the mental model breaks: you remember "we handle X
the same way everywhere," and in three of fifteen places you're wrong.

⚠️ **But the correct output is usually not deduplication.** Metz: _"duplication is far cheaper than
the wrong abstraction,"_ and her remedy for a bad one is to inline it back into every caller, delete
what each doesn't need, and only then re-extract — _"when the abstraction is wrong, the fastest way
forward is back."_

> **The deliverable of a divergence pass is (a) a written note recording that these five things differ
> and how, and (b) fixes to the divergences that are actually bugs.** Extraction is a separate, later,
> optional decision. **The note recovers most of the attention value at none of the coupling cost.**

**Tier 3 — naming, which has to be split in two.** ⚠️ **Instinct files naming as "high risk, low
visible value." That's half right and the half matters:**

- **Internal names** — unexported functions, locals, private fields, package-internal types. With
  gopls or the TS language server this is **the lowest-risk refactoring that exists**, fully
  compiler-verified. **And it's the highest-value one for a cold re-entrant**, because a lying name is
  the most expensive artifact in a codebase you don't remember. `processData()` that actually sends
  emails costs an hour every time you come back.
- ⚠️ **Boundary-crossing names** — JSON fields, DB columns, API params, event names, env vars, i18n
  keys, metric names, log fields. **These are not refactors. They are behaviour changes with unbounded
  blast radius** (Hyrum's Law), and they belong with upgrades, behind a deprecate-then-remove cycle.

**Tier 4 — structure.** Extract, move, reorganise, split files and packages. Last among code items:
the value is most subjective, and ⚠️ **this is where agent refactoring risk peaks** — see
`refactoring.md`.

**Tier 5 — modernising and upgrading.** ⚠️ **The rule isn't "do it last." It's that an upgrade is not
a refactor.** It's a behaviour change with a blast radius you don't control, on someone else's
schedule. **Do upgrades on a cadence, decoupled from feature work, never in the same commit as
anything else.** Security-driven upgrades jump the queue and still get their own commit.

**And distrust "it's only a patch bump":** SemVer rests on the maintainer's _estimate_ of
compatibility, and _"a change in isolation isn't breaking or nonbreaking — that statement can be
evaluated only in the context of how it is being used."_

⚠️ **Missing from every instinctive list, and it outranks most of it: deleting features, endpoints and
flags the client no longer uses.** Highest value per line removed of anything available, and **the
only item that needs client sign-off rather than technical judgment.** "Which of these do you still
use?" is a cheap question and only they can answer it. **Ask it.**

## What would be a mistake to touch

⚠️ **The work that _feels_ most like cleanup usually returns the least.**

**Repo hygiene.** Tracked `node_modules`, committed secrets, stray `.DS_Store` files, a missing
`.gitignore`. ⚠️ **Check it once, then stop.** It's the most visible kind of mess, which is why it's
usually already handled — and a scattering of `.DS_Store` files reclaims nothing. **Being visible is
not the same as being expensive.**

**Active repos with many branches.** See above: count is not age.

**Anything matching `*.web.tsx`, `*.native.tsx`, `*.ios.tsx`** on an unreferenced-file signal. Metro
resolves these implicitly and **a scan will always call them dead.**

**Missing linter configs.** That's `stack-bootstrap`'s job — hand it off. Worth _naming_ as a finding
if the repo has none, but adding one is a different task with different risk.

## The cross-repo duplication question

⚠️ **This is the one question that reaches outside the current repo — and the answer is usually still
"don't."**

The canonical version: several React Native projects each reinvent Button, Card, Badge and EmptyState
in different directory conventions. That looks like an obvious extraction. It isn't.

⚠️ **Different clients, different brands, separate repos with separate lifecycles and separate
handover obligations.** A shared `@org/rn-ui` means **every client's button change becomes a
cross-client release**, and it means handing a client a repo that doesn't build standalone. **The
duplication costs a few hundred lines. The coupling costs release independence across every project
that adopts it.**

**The decision rule:**

> **Extract what is invisible to the client and genuinely identical. Duplicate what is branded,
> client-specific, or part of a handover.**

So the non-visual layer — the theme-token _shape_, `formatCurrency`, haptics wrappers — is worth
extracting. The components are not.

**Name the asymmetry that makes this decidable.** Extracting a shared package converts **N independent
local decisions into one coupled global decision plus N standing upgrade obligations.** The
duplication costs attention **once, per project, on the day you open it.** The shared package costs a
coordination obligation **across every consumer, forever.**

⚠️ **And the killer: the projects are not all alive.** Some are handed over, some dormant, some now
maintained by the client's own developer. **A shared library's cost is paid on the schedule of its
worst consumer** — the one you can't easily open, can't test, and don't control. Google's answer to
this problem is Live at Head plus automated refactoring across every consumer, which **presupposes a
monorepo and CI over all of them.** Don't adopt half of it.

**Extract only if all four hold:**

1. **Correctness is not local, and the right answer is externally defined.** Signing an S3 URL,
   verifying a Stripe webhook signature, parsing a JWT, backoff with jitter, money arithmetic,
   RFC3339. ⚠️ **The test: could a client reasonably want this to behave differently? If yes, it isn't
   shared code — it's a pattern.**
2. **The interface has already stopped changing** — copy-pasted three or more times **and the last two
   copies were byte-identical or near it.**
3. **You could actually afford to fix all consumers when it changes.** Meaning you'd genuinely open
   all N repos and ship. ⚠️ **If you'd realistically only update the active ones, you haven't built a
   shared library — you've built a fleet of forks with extra ceremony**, and the version skew surfaces
   at the worst possible moment.
4. **The security case is real.** If a flaw in the copy is a breach across fifteen clients,
   centralising makes the **blast radius worse** and the **time-to-patch far better.** Choose it when
   you'd rather patch once and roll — and accept you've committed to being _able_ to roll.

> ⚠️ **Condition 2 inverts the naive rule, and it's the load-bearing part. Divergence is the thing
> that hurts your attention most, and it is _also_ the strongest reason not to extract** — divergence
> means the abstraction isn't there yet, and extracting it produces exactly the
> parameters-and-conditionals death spiral. **The divergent case gets a written note, not a package.**

**When any of the four fails, prefer in this order:**

- **A template or scaffold** — a starter repo or generator. **Copies at birth, fully independent
  thereafter: all of the "I always do it this way" value at zero ongoing coupling.** ⚠️ For fifteen
  near-identical helpers this is usually right and is badly under-used, because it feels less clever
  than a package.
- **A documented pattern plus a snippet** in the skill or `CLAUDE.md`. Costs nothing, keeps the code
  local and per-client editable.
- **A package that is deliberately read-only in practice** — pinned, never auto-upgraded, explicitly
  allowed to be vendored or forked per client. **Treat forks as the expected outcome, not as failure.**

**The scoping rule that prevents most of the pain: share things that are about the world, not about
the client.** Stripe's API, JWT, S3, RFC3339 — the world. "How we compute an invoice line" — the
client. ⚠️ **The middle cases are where agencies get burned: auth middleware, error envelopes, request
logging, pagination helpers.** They feel universal and they encode a house style that gets overridden
per client within a year.

**Stack note:** Go modules make this survivable — pinning is the default, `replace` makes forking
trivial, vendoring is first-class. **TS and React Native are meaningfully worse; prefer templates over
packages on the frontend.**

> **In one sentence: if you cannot name the person who will run the upgrade across every consumer —
> and it isn't you, with time booked — don't extract.**

**And check whether it's duplication at all.** Two things that looked like it here weren't:

- **CSV export across fifteen repos** is per-schema exporters in four languages. Same word, different
  code. The only real win was _within_ one repo, reusing a `downloadBlobAs` helper.
- ⚠️ **An "identical" S3 presign implemented twice** turned out to be **the same file counted twice**,
  because one path was a worktree of the other. **Exclude worktrees before measuring duplication or
  you'll consolidate a file with itself.**

## Stale documentation

⚠️ **The highest-value category when you re-enter a codebase cold, and it isn't deletion.**

**The stale doc is what you read on re-entry six months later** — and it's the only entropy the
client's next developer pays for directly.

What to check, in rough order of how expensive being wrong is:

- **The README's setup steps.** Do they actually work on a clean machine? This is the single most
  commonly broken thing and the first thing a new developer hits.
- **`.env.example` against what the app actually reads.** Missing variables turn a ten-minute setup
  into an afternoon.
- **`CLAUDE.md` against the current architecture.** These run 15–155KB here and encode real
  invariants — which means a stale one actively misleads, rather than merely failing to help.
- **The OpenAPI spec against the handlers**, since the TS client is generated from it. Drift here is
  silent until runtime.
- ⚠️ **Schema drift** — sqlc trusts the migration files. If anyone hand-patched a production database,
  the generated code describes a schema that no longer exists.

**Deleting a stale doc is usually wrong.** Fix it or mark it — a document that says "last verified
2026-03" is more useful than one that quietly lies.

## Half-finished migrations

⚠️ **The nastiest entropy in an inherited codebase**, because it's not dead (both paths run), not
duplicated (they differ), and not stale (both are current). **It's unresolved.**

The tells: a feature flag that's been on for a year · a `useReal ? live : mock` toggle · two patterns
side by side with no one left who knows which was supposed to win · an A/B branch that lost but never
got removed.

⚠️ **The output is "finish it or revert it," not "delete something."** And the pieces move together —
in one case here, twelve genuinely-dead mock-era components still could not be deleted independently,
because a live toggle still read the mock branch. **The components, the flag, and the fixtures go in
one commit or none.**

**This is real work, not cleanup.** Identify it, name it, estimate it — but **don't start it on a
cleanup day.**

### If it does become work: strangle, rewrite, or wrap

⚠️ **The canonical strangler write-ups are all enterprise-scale and mostly don't apply here. Three
options, and the middle one is usually right.**

**Strangler proper needs an interception point** — somewhere you can route a _subset_ of calls to the
new thing: an HTTP route, a reverse proxy, an event consumer, a flag, a tenant ID. **If you don't have
one, use Branch by Abstraction**, the in-process version, which is almost always the right scale here:
introduce an abstraction between callers and the thing being replaced → migrate callers to it
(mechanical, compiler-verified) → build the new implementation behind it → flip callers incrementally
→ delete the old one, **and usually the abstraction too.**

**Go makes this unusually cheap: "accept interfaces, return structs" is literally step 1.** You need
an interface, not a proxy. Each step is its own commit and the system builds and runs throughout.

**It only pays if at least one is true:** the subsystem can't be down or re-verified in one go (real
users, real money, real data) · the replacement takes longer than you can hold a branch · **behaviour
isn't fully known, so you need the old implementation running as a live oracle** · you want a partial
rollout by tenant or route.

⚠️ **If none holds: rewrite it in a branch, verify against a recorded characterization suite, merge in
one go.** That's cheaper, and the transitional scaffolding is cost you'd pay and then throw away.
Rough line — under ~2 days with no live-traffic risk, just rewrite; over a week, or money/auth/tenancy
involved, strangle. _(The criteria are Fowler's; the threshold is judgment.)_

**And the third option people skip, which is often best: don't replace it, wrap it.** Freeze the old
subsystem, put new behaviour outside it, never open it again. **Cheapest when the old thing works and
is merely unpleasant — and on client work, "unpleasant" isn't a business problem.**

## Six tests for "leave it alone"

**1. Change locality.** Will anyone modify this code in the next ~3 months? **If no, the debt accrues
no interest and cleanup returns nothing.**

**2. Re-entry.** Will you open this repo cold again? If yes, ⚠️ **the cleanup that pays is the one
that reduces _orientation_ time** — README, dead files, lying names, recorded divergences — **not the
one that improves structure.** Note that tests 1 and 2 give _different answers_, and with twenty
projects the re-entry test dominates.

**3. The delete test.** Is this scheduled for replacement or shutdown? Cleanup is pure loss.
⚠️ **Specifically: never polish a subsystem you're about to strangle** — an expensive and common
mistake, because a partial replacement makes the old code look worse and more irritating exactly when
it matters least.

**4. The billing test.** If the work isn't billable and isn't preparatory to billable work, **its
budget is your margin.** The defensible policy: cleanup gets whatever fits inside work you're already
paid for, plus a small fixed unbilled allowance per project, **and nothing else.** Anything larger
goes to the client as a one-paragraph proposal with a concrete reason ("this cuts the cost of the next
three features"). ⚠️ **If they decline, that is a real and final answer, not an obstacle to route
around.**

**5. The regret test.** If this breaks in production at 2am, will the cleanup have been worth it? **For
anything touching money, auth, or tenancy the answer is almost always no** — unless the cleanup _was_
the fix.

**6. Who benefits.** If the only beneficiary is a future maintainer who will never exist — no dev team,
no roadmap, already handed over — **it's aesthetics. Aesthetics are allowed; they just aren't an
argument.**

⚠️ **Reasons to start that are mistaken for good ones:** a linter complaining · a metric being red · a
smell being present · the code being unfashionable · **an agent noticing it.** None predicts value, and
the last is actively anti-correlated — see `refactoring.md`.

## When to stop

**Leave it alone when** the code is about to be replaced · the project is ending · you don't
understand it · there's no coverage and the change isn't mechanical · or a linter already owns it.

⚠️ **Cleanup expands to fill the time available.** The failure mode is a 4,000-line diff nobody can
review, produced with genuine enthusiasm.

**A hundred findings is not a better sweep than eight.** And an unrequested 200-file diff is worse
than the entropy it removed, because now someone has to review it.

**One more reassurance, and one caution.** In practice **reverts almost never follow cleanup commits** — the risk here isn't that cleanup breaks things. But note the shape of the
history: cleanup happens constantly as a _rider_ on feature commits, and the one time it got its own
branch, **it never landed.** The discipline this skill most needs to supply isn't caution. It's
**finishing.**

## The report

Say what you did in a form the reader can spot-check:

- **What was deleted, by category**, with counts — and one commit per category.
- **What was found and deliberately left**, with the reason. ⚠️ This is the more valuable half: it
  proves the sweep happened and stops the same candidate being re-examined next time.
- **What needs a decision rather than a deletion** — the half-finished migrations.
- **What's still stranded** — unmerged branches carrying real work.

**"Reviewed, nothing worth changing" is a result.** Report it plainly rather than manufacturing a
diff to show for the time.
