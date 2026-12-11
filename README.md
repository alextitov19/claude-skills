# Nine Claude Code skills

Opinionated skills for shipping client software: **frontend · backend · pr-review · e2e-testing ·
optimization · bonus-features · demo-recording · documents · cleanup**.

They replaced about 250 installed skills. The reasoning was that a capable model already knows
generic best practice, so a skill earns its place only by carrying what a model _can't_ know: a
measured number, a tool's real failure mode, a defensible default, or a rule with the reason
attached.

> **Verified August 2026.** Version-pinned claims (Playwright 1.62.1, knip 6.32.3, Next 16, Expo SDK
> 56, Go 1.26, ffmpeg 9) were true then. This is a snapshot, not a maintained distribution — check
> anything version-specific before relying on it.

## Install

**Copy the ones you want.** That's the intended path — these are plain Markdown directories with no
build step and no dependencies.

```bash
git clone https://github.com/AlexTitov19/claude-skills.git
cp -r claude-skills/skills/cleanup ~/.claude/skills/
```

**Or install through Claude Code's plugin system:**

```
/plugin marketplace add AlexTitov19/claude-skills
/plugin install cleanup@alex-titov-skills
```

Copying is recommended over symlinking. **You are expected to disagree with some of this** — the
defaults are opinionated on purpose, and editing them locally is the point.

## The nine

| Skill              | What it does                                                                                                                             | Standalone?                           |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| **frontend**       | React web, React Native/Expo, SwiftUI. Aesthetic direction, the library stack, and an anti-slop bar to check against.                    | Yes                                   |
| **backend**        | Go-primary (Python secondary). APIs, schema, jobs, auth, multi-tenancy, production hardening. The OpenAPI spec is the contract step.     | Yes                                   |
| **pr-review**      | Reviews against a codebase's _own_ standards, not generic correctness. Deliberately small — its value is restraint.                      | Yes; richer with `backend`/`frontend` |
| **e2e-testing**    | Playwright and Maestro against a **deployed** environment, never localhost. Reads its own artifacts back instead of trusting exit codes. | Yes                                   |
| **optimization**   | Measure, find the real bottleneck, prove the win. Refuses to optimize without a baseline.                                                | Yes                                   |
| **bonus-features** | What's worth adding once scope is built — and what isn't. Prices the maintenance cost of each.                                           | Yes                                   |
| **demo-recording** | Screen capture, narration, assembly. Drives the real app rather than mocking it.                                                         | Yes                                   |
| **documents**      | Client-facing PDFs that look designed and don't read as machine-written. Renders through a browser.                                      | Yes                                   |
| **cleanup**        | Dead code, stale docs, abandoned branches — proving unreachability before deleting.                                                      | Yes; most cross-referential           |

Each skill names its companions at the bottom of its `SKILL.md`. **All cross-references are handoffs,
not requirements** — every skill works alone.

## Companion plugins

Added December 2026. Three third-party plugins are referenced where they genuinely help. **None is
required.** Each reference says what the skill does without the plugin, and draws the boundary
between them.

| Plugin                                                                              | What it is                                                                                  | Where the skills use it                                                                                                                                                                                                                                       |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Ponytail](https://github.com/DietrichGebert/ponytail)                              | "Lazy senior dev" mode: smallest complete change, stdlib first, no unrequested abstractions | `frontend`, `backend` (it governs code volume, never their non-negotiables) · `pr-review` (over-engineering findings are its job) · `cleanup` (`ponytail-audit` seeds the survey, `ponytail-debt` is the shortcut ledger) · `optimization` (its speed findings are leads that still need a baseline) · `e2e-testing` · `bonus-features` |
| [Unslop](https://github.com/heydamir/unslop)                                        | A remediation pass for UI that already looks AI-generated                                   | `frontend` (vibecoded screens) · `bonus-features` (polish mode as a zero-surface bonus) · `demo-recording` (fix before you record) · `e2e-testing` (a hand-off, not a test failure)                                                                       |
| [EGM](https://github.com/google/elephant-goldfish-model) (Elephant-Goldfish Model) | Design a feature with context, then review the design with fresh-context subagents          | `backend` (a design doc before the contract step) · `pr-review`, `cleanup` (doc-versus-code drift) · `documents` (a fresh-eyes review of a long report)                                                                                                     |

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
/plugin marketplace add heydamir/unslop
/plugin install unslop@heydamir
/plugin marketplace add google/elephant-goldfish-model
/plugin install egm@egm
```

Codex takes the same repos with `codex plugin marketplace add <repo>` and `codex plugin add <plugin>@<marketplace>`.

⚠️ **The rule that matters most: a plugin never overrides a skill's non-negotiables.** Ponytail's
"do less" doesn't get to skip an empty state or a tenant filter. And EGM's skills run only when the
user invokes them, so the skills suggest the command rather than calling it.

## How they were built

This is the part worth judging them on.

Each skill was researched by **four to seven parallel agents**, each told the current date, told
explicitly that its training data was stale, and required to **verify against primary sources** —
live package registries, official docs, the actual papers — rather than recall. Each was asked for an
opinionated **DEFAULT / WHY / WHEN-TO-DEVIATE**, not a survey, and to mark every claim VERIFIED or
EXTRAPOLATED.

At least one agent per skill **surveyed real production repositories** rather than reading
documentation, and several ran hands-on benchmarks. **That survey corrected the plan on all nine
skills** — in several cases it inverted the premise:

- The tooling numbers are measured, not estimated. `deadcode -test` cutting 110 findings to 17 · knip's
  `--production` flag _increasing_ findings 281 → 313 · vulture scoring 0-of-12 on a Django repo at
  its highest confidence setting · `jscpd`'s default threshold reporting 88 clones where 9 were real.
- Three widely-recommended JS tools turned out to be **formally dead** — archived or npm-deprecated —
  verified against the registries.
- A screen-recording benchmark found that **downscaling 1440p → 1080p multiplies text error ~12×** to
  save 23% of file size, and that the hardware encoder produces files **3.7× larger** than x264 for
  screen content.
- `bonus-features` was **inverted by its survey**: the measured risk was over-delivery, not
  under-delivery, so the skill is mostly about restraint.
- `cleanup` leads with git rather than code because the surveyed repos were clean and their
  _histories_ were not.

Where evidence was weak, the skills say so. `cleanup` carries a section on why the circulating
cost-of-technical-debt figures are **laundered vendor estimates** and shouldn't be quoted, including
the ones from peer-reviewed papers that inherited them.

### The findings that shaped their design

Four 2026 benchmarks on LLM refactoring changed how `cleanup` works, and they're worth knowing
regardless of whether you use these skills:

- **Green tests do not prove a refactor happened.** SWE Refactor Bench adds a migration audit on top
  of behavioural tests; **only 5.4% of 520 runs across 8 frontier models passed all three stages.**
  The authors call the failure _Blindness_ — agents copy the original implementation to make tests
  pass.
- **Agents implement well and choose badly.** CodeTaste found they execute detailed specifications
  competently but fail to discover the right refactorings when handed a focus area. So `cleanup`
  surveys, proposes a ranked list, and **stops for a human to pick.**
- **The scope-creep folklore is wrong.** Coding agents tangle refactorings _less_ than humans
  (21.4% vs 36.7%) — but tangling correlates with **reduced compilability**, so the rule survives on
  reviewability grounds rather than the usual one.
- **METR's RCT** found experienced developers were **19% slower** with AI on repos they'd known for
  years, while believing afterwards they'd been 20% faster. Several skills treat the agent's own
  confidence as carrying no information, and that's why.

## Conventions

- `SKILL.md` is a router, kept under 500 lines. References are exactly one level deep.
- ⚠️ marks a claim that is counterintuitive, commonly got wrong, or expensive to get wrong.
- Numbers are measured unless stated otherwise. Where a figure is folklore, the skill says so.
- Skills name their own boundaries — what belongs to a linter, to another skill, or to nobody.

## What isn't here

**No client names, project names, or organisation references.** These were generalised on purpose:
the projects they were built against are the _subject_ of the skills, not the authority for them.
Worked examples are real but anonymised.

Two skills reach outside their directory by design, which is worth knowing before you run them:
**`e2e-testing` tests a deployed URL and refuses to run against localhost**, and `optimization` may
measure a live database or endpoint. Everything else operates on the working directory and its
children.

## Licence

MIT. Use them, fork them, rewrite the parts you disagree with.
