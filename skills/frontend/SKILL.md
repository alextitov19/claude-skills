---
name: frontend
description: Designs and builds frontend interfaces for React web, React Native/Expo, and SwiftUI that look professionally designed rather than AI-generated or vibe-coded. Use for any UI work — building screens or components, redesigning an existing interface, choosing a frontend library, setting up a design system or tokens, or fixing layout, typography, color, motion, and interaction quality. Covers aesthetic direction, the canonical library stack per platform, and the quality bar to verify against before shipping.
---

# Frontend

Design and build interfaces across three platforms. The goal on every job is work
that reads as deliberately designed by a person who knew what they were doing —
not as the default output of a generator.

Two things carry that, and they pull in opposite directions:

- **Taste is high-freedom.** Direction, palette, type, and composition are judgment
  calls made per project. There is no house look to apply; converging on one across
  clients is itself the failure.
- **Stack and quality bar are low-freedom.** Same library for the same job on every
  project, and a fixed mechanical checklist. Consistency here is the whole point —
  it is what buys the freedom above.

## Workflow

Run these in order. Skip a step only when it obviously does not apply, and say so.

### 1. Orient

Identify the platform (React web / React Native / SwiftUI) and scan for what already
exists before designing anything. Look for: design tokens or CSS variables, a theme
file, `tailwind.config.*` or `@theme`, a component library, font imports, a committed
color palette, an animation library, a client brand kit, `DESIGN.md`.

Classify the result — this sets how much of your own aesthetic judgment applies:

| Signals found        | Mode                | What you do                                                                                                                                  |
| -------------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 4+ across categories | **Existing system** | It owns direction. Match it. Your job is work that _belongs_, not work that stands out. Structural guidance and the quality bar still apply. |
| 1–3                  | **Partial**         | Follow what exists; apply skill defaults only where no convention was set.                                                                   |
| none                 | **Greenfield**      | Full direction-setting applies. Go to step 3.                                                                                                |
| contradictory        | **Ambiguous**       | Ask once, then proceed.                                                                                                                      |

The single most common failure in client work is redesigning something that already
had an identity. When in doubt, conform.

**A screen that already looks generated is a remediation job, not a greenfield one.**
Purple gradients, glows, emoji labels, uppercase tracked eyebrows, spacing that changes
from card to card: that screen has signals, but they're slop, not identity. If the
**Unslop** plugin is installed, run its `unslop` skill on it. It audits against a sign
list, derives a direction from the product, **stops for approval before editing**, then
fixes in ordered passes (spacing, color, icons, copy, type, layout, details, visuals,
motion). It also snapshots a live site when all you have is a URL. ⚠️ Its token values are
defaults, so in existing-system mode the project's contract wins, the same rule as above.
Without the plugin, `references/anti-slop.md` covers the same ground.

### 2. Contract

Settle where "what good looks like" lives before editing pixels. Client brand kit >
existing `DESIGN.md` > a new one you write from `assets/DESIGN.template.md`.

Establish a contract when the work spans more than one screen, will recur, or the
user has nitpicked visual details more than once. Then freeze it and build from its
tokens. See `references/design-system.md`.

### 3. Direction — greenfield and redesigns only

Skip entirely in existing-system mode.

1. Pick the **register**: brand (design IS the product) or product (design SERVES it).
   They have different rules for type, color, motion, and density.
2. Write the **scene sentence** — who uses this, where, under what light, in what
   mood. It decides light/dark and density.
3. Clear the **pre-build gate** in `references/anti-slop.md`: name one real reference,
   the color and where it came from, the display and body faces with reasons, and what
   the reader should do first. A missing answer means you are about to emit a default.
4. Draft a compact **plan**: 4–6 named colors, 2+ type roles, a layout concept, and
   the one signature element the screen will be remembered by.
5. **Calibrate the plan before writing code** — run the tests in `references/anti-slop.md`.
   If any part is what you'd produce for any other project in this category, revise it
   and say what changed and why.

Do this thinking in your head. Show the user a direction only when you have real
confidence in it.

### 4. Build

Load the stack reference for the platform and use its canonical picks. Do not
introduce a second library for a job one is already chosen for.

- **React web** → `references/stack-web.md`
- **React Native / Expo** → `references/stack-native.md`
- **SwiftUI** → `references/stack-swift.md`

Data-layer conventions (TanStack Query, zod, OpenAPI→TS codegen) are already set in
`~/.claude/templates/react/README.md` and the global engineering standards — follow
those, don't restate or contradict them.

**Write the copy as deliberately as the layout.** Every string in the interface —
buttons, labels, placeholders, empty states, errors, toasts — is part of the design and
is judged by the same standard: it must read as written by a professional, not generated.
Follow `references/ux-copy.md`. Never ship lorem ipsum or placeholder text.

### 5. Verify

Never claim a UI is done from code alone. Screenshot it and look.

Run the mechanical checklist in `references/quality-bar.md` and the commands in
`references/verification.md`, then check the result at desktop and phone widths, in both
themes, keyboard-only, and with every required state present (empty, loading, error —
not just the happy path).

Then read every string on the screen against `references/ux-copy.md` — em dashes,
marketing voice, and over-long sentences are as much a defect as a contrast failure.

Fix what you find, then report what you verified and how.

## Non-negotiables

These hold regardless of register, platform, or client taste:

- Every interactive surface ships all its states. A happy-path-only screen is unfinished.
- Contrast: 4.5:1 body text (placeholders included), 3:1 UI and large text.
- Visible focus on everything focusable. Full keyboard operation.
- Every animation has a `prefers-reduced-motion` alternative.
- Never invent a one-off color, radius, or shadow. Extend the contract, then use the token.
- Real content, never lorem. Long, short, and empty values must all survive.
- **No em dashes in UI copy.** Copy is design material: name things as the user
  recognizes them, active voice, a control says exactly what happens, errors explain
  the fix, and an action keeps the same verb through the whole flow.
- Nothing ships that would fail the **docs-example test**: if a screenshot of your
  component is indistinguishable from the component library's own docs example
  (shadcn's Card, a stock Expo screen, a default SwiftUI List), you haven't designed
  anything yet — you've assembled it.
- ⚠️ **Ponytail mode, when active, governs code volume, not design.** Every state, the
  contrast and focus rules, reduced motion, and real copy on this list are scope, never
  the "extras" it skips. Its library rule already agrees with this skill: one library per
  job, and no new dependency for a few lines.

## Companions

**Standalone.** Pairs with `pr-review` (which uses this skill's rules as its web review lens), `e2e-testing` (to verify what you built actually works), `optimization`, and `backend` (the OpenAPI spec is the contract between them).

**Third-party, optional:** **Unslop** for the remediation pass on a screen that already looks generated, and **Ponytail** for keeping the code small. Both are handoffs, not requirements.

## References

- `references/anti-slop.md` — the pre-build gate, the current AI-design tells, the ban
  list, the calibration tests, and named font/palette picks worth using instead.
- `references/ux-copy.md` — how to write the text in the interface, and the AI-writing
  tells to strip out.
- `references/design-system.md` — register, scene, color strategy, type scale, spacing,
  layout archetypes, the `DESIGN.md` contract, cross-platform tokens, taste references.
- `references/quality-bar.md` — the mechanical MUST/SHOULD checklist (interaction,
  forms, a11y, performance, motion) plus React Native and SwiftUI deltas.
- `references/stack-web.md` · `references/stack-native.md` · `references/stack-swift.md`
  — canonical library picks per platform, one default per job.
- `references/verification.md` — the commands to screenshot, audit, and check the work.
- `assets/DESIGN.template.md` — the contract template to copy into a repo.

> **Verified August 2026.** Version-pinned claims should be re-checked before relying on them.
