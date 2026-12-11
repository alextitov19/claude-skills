---
name: cleanup
description: Removes accumulated entropy from a codebase — dead code, unused dependencies, stale documentation, half-finished migrations, duplicated logic, and abandoned branches. Use when asked to clean up, tidy, remove dead code, prune dependencies, or make a neglected repo workable again before handover or before picking it back up. Proves something is unreachable before deleting it, keeps diffs mechanical and separable, and is willing to conclude that nothing should be touched.
---

# Cleanup

**Nothing here is broken. That's what makes it hard to justify and easy to get wrong.**

Bugs belong to `pr-review`. Slowness belongs to `optimization`. How to build well belongs to
`backend` and `frontend`. **What's left is entropy** — code that works fine and quietly increases
what you have to hold in your head.

⚠️ **When you carry many projects at once, attention is the scarce resource, not code.** The real question
this skill answers is **"could someone else pick this up?"** — which is also the honest reason to run
it, since cleanup is invisible to a client by definition and can never be presented as value.

## Scope

⚠️ **One repository at a time — the working directory and everything under it.** Never scan sibling
projects, a parent directory, or the rest of the machine. If the current directory isn't a git repo,
say so and stop: `git log` is this skill's measurement, and without it nothing here can be verified.

**The single exception is a read-only lookup**, and it needs the user's say-so: before deleting a
shared or exported symbol, checking whether a _known_ consumer repo references it. That's a search,
never an edit, and it's the step described under the fence.

## The spine

> ⚠️ **`git log` and `git blame` are cleanup's measurement, the way a profile is optimization's.**
>
> "Nothing has imported this in three years" is evidence. **"This looks unused" is not.**

And the structural fact that follows from it: `stack-bootstrap` is safe because it is **additive** —
worst case, something unused sits there. **Cleanup is never safe by construction, because every
change is subtractive.** It is safe only by verification.

## Start with git, not code

⚠️ **Expect the working tree to be cleaner than the git history.** Repo hygiene is the visible kind
of mess, so it tends to already be handled — no tracked `node_modules`, no committed secrets. The
history is where entropy actually accumulates: unmerged branches in the hundreds, merged branches
never deleted, and abandoned agent worktrees consuming tens of gigabytes.

**Genuine dead-component rates run around 1–6%.** Dead code is usually the minority case. **Lead with
branches and worktrees; treat code deletion as verify-first work on a smaller pile.**

**Measure before assuming any of that applies:**

```bash
git branch -r --no-merged origin/main | wc -l    # stranded work
git branch -r --merged origin/main | wc -l       # safe to delete
git worktree list | wc -l                        # worktree sprawl
du -sh $(git worktree list --porcelain | rg '^worktree' | cut -d' ' -f2) 2>/dev/null
```

**In order of relief per unit of risk:**

1. ⚠️ **Land the finished deletion that never merged.** A cold branch carrying a large, completed
   removal is the highest-value thing available: **the work is done and the risk was already taken**,
   and it drifts further from main every week it sits. **Check for one before writing a single new
   deletion** — `git branch -r --no-merged origin/main`, then `git log --stat` the candidates.
2. **Prune zero-commit agent worktrees.** Agent tooling leaves behind worktrees that are pure
   checkouts of code already in main — they can run to dozens per repo and tens of GB.
   ⚠️ **Check the ahead-count first and keep the ones carrying commits:**
   `git rev-list --count origin/main..<branch>` — zero means nothing unique.
3. **Delete merged remote branches** — already in main by definition, so zero risk.
4. ⚠️ **Triage stale branches by age, not by count.** A repo with a hundred unmerged branches and
   **none older than 90 days** is active and mid-flight, not a mess. A repo with sixty of which
   three-quarters are stale is the graveyard. **Count alone will point you at the wrong repo.**

## Six kinds of entropy

**1. Dead code and unused dependencies.** Pure subtraction. Shrinks the surface you maintain, the
supply chain you're exposed to, and the things you must upgrade.

⚠️ **Go is roughly 70% covered already** — `unused` is one of the standard five golangci-lint
linters, and `go mod tidy -diff` and `go fix -diff ./...` are already in
`backend/references/go-baseline.md`. **Point there; don't restate it.** **JS and TypeScript are 0%
covered** — most repos have nothing detecting an unused npm dependency or an unused export. **That
asymmetry is where this skill should spend its words.**

**2. Documentation and configuration that describes a past state.** A README with setup steps that
no longer work. A `CLAUDE.md` describing an architecture two refactors ago. A `.env.example` missing
three variables the app now requires. An OpenAPI spec the TS client was generated from before the Go
handler changed. Schema drift where sqlc trusts migration files after someone hand-patched
production.

⚠️ **This is the highest-value category when a codebase gets re-entered cold, and it isn't
deletion.** **The stale doc is the thing you read on re-entry six months later** — and it's the only entropy the client's next developer pays for directly. It's
code-to-_prose_ drift, which is why it needs naming separately from the code-to-code kind.

If the **EGM** plugin is installed, its `egm-drift-report <docs folder>` does the design-doc half
of this mechanically: it compares each doc with the source, writes a dated report, and leaves
the decision to you, per difference, about whether the doc or the code moves. The user runs it,
so suggest the command.

**3. Half-finished migrations.** A feature flag that's been on for a year. An A/B branch that lost.
New code using pattern X while old code uses pattern Y and nobody remembers which was supposed to
win.

⚠️ **This is the nastiest entropy in an inherited codebase, and it fits none of the other
categories** — it isn't dead (both paths run), isn't duplicated (they differ), isn't stale (both are
current). **It's unresolved.** And the output is usually **"finish it or revert it," not "delete
something."**

**4. Duplication — but only the narrow claim.** `pr-review` and `backend` own duplication in a diff,
and the built-in `/simplify` command owns it for changed code.

> **Cleanup's non-overlapping claim: duplication found by repo-wide sweep, and specifically the
> third copy. Two copies is a judgment call. Three is a fact and a bug factory.**

**5. Stale files and abandoned branches.** The `-old`, `-copy`, `v2` variants beside the original;
work stranded on unmerged branches; merged branches still alive.

**6. Comment rot.** ⚠️ Worse than a missing comment, because it's _wrong_ rather than absent. The
cheap specific check: **TODOs and FIXMEs that have already been done.**

Deliberate shortcuts are the exception, as long as they say when to revisit. Where **Ponytail**
is installed, `ponytail-debt` lists every `shortcut:` marker and tags the ones with **no upgrade
trigger**. Those are the rot candidates. The rest are a ledger, not entropy.

## Before anything: should you clean at all?

⚠️ **Most cleanup shouldn't happen, and this step saves the most time.** Leave it alone when:

- **The code is about to be deleted or replaced.**
- **The project is ending** and you won't open the repo again.
- **You don't understand what it does.** See the fence.
- **There's no test coverage and no cheap way to get any**, and the change isn't mechanical.
- **It's a linter's job.** ⚠️ Unused imports, unused locals, and formatting are **already caught** —
  `pr-review` explicitly refuses to report them, and **this skill inherits that rule or it becomes
  the noise skill.**

**"This is fine, don't touch it" is a legitimate and frequently correct conclusion.** Report it as a
result.

## Workflow

⚠️ **The shape of the pass is not "clean up this repo." That is the mode the 2026 benchmarks measure
as worst.**

> **Survey → ranked proposal, each item with its evidence and its verification recipe → stop and let
> a human pick → execute one item at a time → separate commits → check the change happened and
> nothing else did.**

Agents implement well-specified refactorings competently and **choose the wrong targets when handed a
focus area** (CodeTaste, 2026). **So propose; don't pick.** `references/refactoring.md` has the
evidence and the safeguards that follow from it.

### 1. Find what's actually dead

`references/finding.md` — tooling for Go, TypeScript, and Python, ranked by **signal-to-noise rather
than coverage.** ⚠️ A tool reporting 400 findings of which 380 are false positives is worse than no
tool, because it trains you to ignore it.

⚠️ **Prefer compiler-verified over grep-verified.** The LSP servers are installed and currently used
by no skill — a find-references result is a fact; a grep is a guess.

⚠️ **`ponytail-audit` is a survey, not a verdict.** Its delete, merge and split list comes from a
model reading code, which the fence below treats as close to zero evidence. Use it to seed the
ranked proposal, then send every item through steps 2–4 like anything else.

### 2. Prove it's unreachable

⚠️ **This is where cleanup goes wrong, and the failure is expensive.**

**Apparently-dead code is sometimes finished work that was never wired up.** There's a documented
documented case where a "coming soon" banner sat on top of a **complete, credential-verified
Plaid integration** — the component was simply never rendered. Deleting that would have thrown away
working software.

**Trace inward, two hops.** Impact analysis traces _outward_ from a change to find what to test;
cleanup runs the same machinery backwards, to prove nothing reaches the candidate. **The caller you
miss is always in the second hop** — which is exactly how a "safe" deletion breaks a build a week
later.

`references/verifying.md` has the procedure and the specific ways each tool lies.

### 3. Delete in mechanical, separable commits

⚠️ **One commit per category, and never mixed with a behaviour change.** A client's next developer
must be able to revert "removed unused dependencies" **without unpicking "consolidated duplicate
helpers."** That separability is what makes a cleanup diff acceptable to hand to someone else, which
is the entire point of running it on client work.

⚠️ **And the hazard specific to an agent doing this: move code, don't rewrite it.** A model asked to
tidy something will reformulate it — same behaviour, entirely different text — and the diff becomes
unreviewable, which removes the only safety net a test-less refactor has. **If the diff doesn't read
as a move, it isn't one.**

**Leave everything unstaged.** Don't commit, don't push. Same rule as `stack-bootstrap`, and it
applies with more force to a subtractive pass on client code.

### 4. Prove nothing broke

Run the gate. Then check the thing you touched still works.

⚠️ **A deletion that compiles is not a deletion that's safe.** Compilation proves nothing about code
reached by a string, a route file, reflection, or a config key.

⚠️ **And green tests are not proof the change happened.** An agent optimising for "the tests pass"
will find a way to satisfy the check without doing the work — measured at **5.4% genuine completion
across 520 whole-repo migration runs from 8 frontier models.** So add one orthogonal check: **confirm
the removed symbol is genuinely gone, and that no new symbols appeared.**

**The safety net is chosen by rule, not by feel** — `references/refactoring.md` has the ladder, the
commit order, and the tripwires that mean stop.

## The fence

⚠️ **Before removing anything you don't understand, find out why it's there.**

`git log -S<symbol>` — was it added deliberately, and does the message say why? · `git blame` — is
there a bug number or an incident? · **is there a test?** — the strongest evidence the behaviour is
intended · is there a comment, especially a defensive one?

**The tells that something weird is deliberate:** a comment explaining a workaround · a test
asserting the strange behaviour · a commit message naming a client or an incident · a narrowly
scoped condition, which is what a fix looks like after the fact.

⚠️ **And the bypass is almost always in the indirect path** — a signal, a trigger, a callback, a
background job, a webhook handler — not the obvious call site.

**Three steps an agent will skip, and each is where a bad delete comes from:**

- ⚠️ **Search wider than the repo.** Repo → sibling repos → infra, deploy config and CI → the
  client's other systems. **In an agency, the number one cause of a bad delete is a consumer living
  in a repo you didn't open.**
- ⚠️ **Check runtime, not just source.** Access logs for the endpoint, metrics for the code path,
  `SELECT count(*) WHERE col IS NOT NULL`, the flag dashboard. **"No traffic in 90 days" is real
  evidence. "No callers in grep" is not** — for anything routed, templated, reflective, or
  serialized.
- **Prefer deprecate-then-delete when you can't fully verify.** Make it loudly observable first — a
  log line, a metric, a dev-only panic — ship, wait one full usage cycle, then delete. **That's how
  you delete safely without tests**, and on a monthly-billing app it's a reason to start the
  deprecation now rather than deleting now.

**If you can't find out why it exists, that's a reason to leave it**, not a reason to delete it —
**and "I left a dated note recording exactly what I checked" is a successful outcome, not a failure
to finish.** It converts an undocumented fence into a documented one at zero risk, which is very
often the right final answer on client work.

> ⚠️ **The hard constraint for an agent: classify something as dead only on the strength of a tool's
> verdict plus a completed search — never on the strength of your own reading.** A model's inability
> to see a purpose is close to zero evidence there isn't one; its prior for "this looks pointless" is
> contaminated by enormous quantities of tutorial and greenfield code, where the defensive weirdness
> of a five-year-old production system genuinely _would_ be pointless.

## Who owns what

| Overlap                                              | Owner                                                                  |
| ---------------------------------------------------- | ---------------------------------------------------------------------- |
| Duplication in a diff, or in changed code            | **`pr-review`** and the built-in `/simplify`                           |
| Over-engineering in a diff ("this could be smaller") | **Ponytail's `ponytail-review`**, where installed                      |
| Design docs that drifted from the code               | **cleanup**, with EGM's `egm-drift-report` doing the comparison        |
| Duplication found by repo-wide sweep, 3+ copies      | **cleanup**                                                            |
| Unused imports, unused locals, formatting            | ⚠️ **The linters.** Never report these                                 |
| Missing linter config or tooling                     | **`stack-bootstrap`** — hand off, don't fix                            |
| Removing a dependency **because it's unused**        | **cleanup**                                                            |
| Removing a dependency **because the bundle is slow** | ⚠️ **`optimization`** — and it will demand a baseline first            |
| An invariant that can be bypassed                    | **`pr-review`** (wrong numbers) and **`backend`** (put it in Postgres) |
| Empty states, missing exports, missing emails        | **`bonus-features`** — it calls these gaps                             |
| Go dead code and module hygiene                      | Mostly **`backend`**'s linter baseline                                 |

## Non-negotiables

- ⚠️ **Never delete without a reachability proof.** `git log` is the measurement.
- ⚠️ **Never mix a refactor with a behaviour change**, and one commit per category.
- ⚠️ **Move, don't rewrite.**
- ⚠️ **Never change a test's assertion to make it pass.** That's a behaviour change wearing a
  costume, and it's the exact moment "refactor" becomes "rewrite the spec to match my bug." Stop and
  re-plan.
- ⚠️ **An upgrade is not a refactor.** Own commit, own cadence, never a side effect of a cleanup
  pass.
- ⚠️ **Your confidence is not evidence.** Experienced developers on code they'd known for five years
  were **19% slower** with AI and believed — after finishing — that they'd been 20% faster. **The
  safety net is picked by rule, not by how risky it feels.**
- **Never delete something you don't understand.**
- **Never report what a linter already catches.**
- ⚠️ **Don't clean what you weren't asked to clean.** Cleanup expands to fill available time, and an
  unrequested 200-file diff is worse than the entropy it removed. **A hundred findings is not a
  better sweep than eight.**
- **Leave it unstaged.**
- **"Leave it alone" is a valid outcome**, and often the right one.

## Companions

**Standalone**, and the most cross-referential of the nine: it defers duplication-in-a-diff to `pr-review`, bundle-size work to `optimization`, missing tooling config to `stack-bootstrap` (a separate skill, not in this set), and gap-filling to `bonus-features`. **All of those are handoffs, not requirements** — where a companion is absent, the boundary note simply tells you the work is out of scope for this skill.

**Third-party, optional:** **Ponytail** (`ponytail-audit` to seed the survey, `ponytail-debt` for the shortcut ledger) and **EGM** (`egm-drift-report` for stale design docs). Same rule: handoffs, not requirements.

## References

- `references/finding.md` — the tooling, ranked by signal-to-noise, with what each one gets wrong.
- `references/verifying.md` — proving something is genuinely unreachable before removing it.
- `references/deciding.md` — whether to clean at all, what's worth cleaning ranked, the cross-repo
  duplication question, stale documentation, half-finished migrations, and six tests for leaving it
  alone.
- `references/refactoring.md` — the safety ladder, what the 2026 agent-refactoring benchmarks found,
  commit discipline, and the tripwires that mean stop.

> **Verified August 2026.** Version-pinned claims should be re-checked before relying on them.
