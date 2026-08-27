# DESIGN.md — <project> design contract

Read before building or editing any UI. Use these tokens; never invent a one-off
value. To change the system, edit this file first, then use the new token.

**Register:** brand (design IS the product) | product (design SERVES the product)
**Platforms:** web | react-native | swiftui
**Scene:** <one sentence: who uses this, where, under what light, in what mood — this
is what forces the light/dark and density decisions. "Ops managers scanning a dense
queue on a bright warehouse floor, glancing not reading.">

## Color

Semantic tokens only. Raw values live here and nowhere else. Author in OKLCH.

| Role                              | Light | Dark |
| --------------------------------- | ----- | ---- |
| bg / base                         |       |      |
| bg / subtle                       |       |      |
| bg / muted                        |       |      |
| surface (cards, panels)           |       |      |
| fg / default                      |       |      |
| fg / muted                        |       |      |
| fg / subtle                       |       |      |
| brand / primary                   |       |      |
| fg / on-primary                   |       |      |
| border                            |       |      |
| ring (focus)                      |       |      |
| success / warning / danger / info |       |      |

- Accent is for primary action, current selection, and state — never decoration.
- State is never conveyed by color alone (pair with icon, text, or shape).
- Body text ≥4.5:1 on its background, including placeholders. UI/large text ≥3:1.

## Typography

- Families: display / body / mono →
- Scale (rem + line-height): xs · sm · base · lg · xl · 2xl · 3xl · 4xl →
- Ratio: product 1.125–1.2 fixed rem · brand ≥1.25 fluid `clamp()`
- Weights in use →
- `font-variant-numeric: tabular-nums` on all aligned numerals
- Prose max line length ~66ch

## Spacing & layout

- Base unit 4px. Scale: 4 8 12 16 24 32 48 64 96
- Container widths →
- Grid columns / breakpoints →
- Section rhythm (vary it; uniform gaps read as generated) →

## Radius & elevation

- Radius: sm / md / lg / full → (nested radii concentric: child ≤ parent)
- Elevation: layered ambient + direct shadow per level; semi-transparent border
  for crisp edges. Tint borders and shadows toward the background hue.

## Motion

- Durations: press 100–160ms · tooltip/popover 125–200ms · dropdown 150–250ms ·
  modal/drawer 200–400ms. UI transitions stay under 300ms.
- Easing tokens (custom curves; never plain `ease-in` on UI):
  `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`
  `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)`
- Transitions (interruptible) for state; keyframes only for one-shot sequences.
- Every animation has a `prefers-reduced-motion` alternative.

## Z-index

Semantic scale only — no arbitrary 999/9999:
`dropdown → sticky → modal-backdrop → modal → toast → tooltip`

## Components

Primitive source (shadcn registry / react-native-reusables / SwiftUI native) →
Per component: variants, sizes, default tokens →
One vocabulary across the whole surface: same button shape, same form controls,
same icon set and weight.

## Required states

Every interactive surface ships all of these — no happy-path-only screens:
`empty · loading (skeleton, not centered spinner) · error · hover · focus-visible ·
active · disabled · success/failure feedback`

## Accessibility baseline

Contrast 4.5:1 body / 3:1 UI · visible focus on every interactive element ·
full keyboard operation · 24px hit targets (44px touch) · survives 200% zoom ·
respects reduced motion · semantic elements before ARIA.

## Decisions log

Record direction changes here so the contract stays the single source of truth.

| Date | Change | Why |
| ---- | ------ | --- |
|      |        |     |
