# Design system: register, tokens, contract

How to decide what the thing should look like, and how to make that decision stick
across screens and sessions. Named font/color picks live in `anti-slop.md`.

## Contents

- Register: brand vs product
- The scene sentence
- Color strategy and ramps
- Type system
- Spacing, radius, elevation
- The DESIGN.md contract
- Cross-platform tokens

## Register: brand vs product

Pick first. It changes almost every downstream rule, and mixing them is the most
common cause of UI that feels off without an obvious reason.

**Brand** — design IS the product: landing pages, marketing sites, campaigns,
portfolios, long-form content. The deliverable is the impression.

- Permission to be loud: committed or drenched color, ambitious first-load motion,
  single-purpose viewports, art direction that changes section to section.
- Fluid `clamp()` type, ratio ≥1.25, real display faces.
- Imagery is mandatory when the brief implies it. A colored rectangle where a hero
  photo belongs is a bug, not restraint.
- Failure mode: timid. Safe equals invisible. Average is no longer findable.

**Product** — design SERVES the product: app UIs, dashboards, settings, tables,
tools, anything behind a login where the user is mid-task.

- Restrained by default: tinted neutrals, one accent reserved for action/selection/state.
- Fixed rem type scale (not fluid — a heading that shrinks inside a sidebar looks
  broken), tighter ratio 1.125–1.2, usually one family.
- Motion conveys state only: 150–250ms, no page-load choreography.
- Density is allowed and often correct. Familiarity is a feature.
- Failure mode: strangeness without purpose — over-decorated buttons, invented
  affordances for standard tasks, display fonts on data labels.
- The test: would someone fluent in Linear / Figma / Notion / Raycast / Stripe sit
  down and trust this, or pause at every subtly-off component?

Client work is usually product with a brand marketing surface attached. Decide per
surface, not per project, and say which you picked.

## The scene sentence

Before choosing light/dark, density, or palette, write one sentence of physical
scene: who uses this, where, under what ambient light, in what mood.

> "Ops managers scanning a dense queue on a bright warehouse floor, glancing not reading."
> "A founder reviewing yesterday's numbers in bed at 11pm."

If the sentence doesn't force the light/dark and density answers, it isn't concrete
enough yet. Dark is never a default because tools look cool dark; light is never a
default to be safe.

## Color strategy and ramps

Pick a strategy before picking colors — this is the step that separates a designed
palette from a themed template.

| Strategy     | Surface carried by color          | Use for                      |
| ------------ | --------------------------------- | ---------------------------- |
| Restrained   | tinted neutrals + one accent ≤10% | product UI, brand minimalism |
| Committed    | one saturated color, 30–60%       | identity-driven brand pages  |
| Full palette | 3–4 named roles, each deliberate  | campaigns, data viz          |
| Drenched     | the surface IS the color          | brand heroes                 |

Product floors at Restrained. Brand should usually go further.

**Mechanics**

- Author in OKLCH. Perceptual uniformity means a ramp keeps even steps; HSL ramps
  go muddy in the middle and blow out at the ends.
- Tinted neutrals: add 0.005–0.015 chroma toward the brand hue. Don't default-tint
  warm — that's the cross-project monoculture move.
- Name a real reference before committing ("Klim orange drench", "Stripe purple-on-white
  restraint", "Vercel monochrome"). Unnamed ambition becomes beige.
- Build light and dark as one system of semantic tokens, not two hardcoded palettes.
  Every color is defined once at `:root` and redefined only by token in the dark block.
- Gray text on a colored background looks washed out. Use a darker shade of the
  background's own hue, or a transparency of the text color.
- Don't converge across clients. Each project differentiates from the last one you shipped.

## Type system

- Product: one well-tuned family usually carries headings, buttons, labels, body,
  and data. Two families minimum is a rule only when the voice needs it.
- Pair on a contrast axis (serif + sans, geometric + humanist) or use one family
  in multiple weights. Never pair two similar-but-not-identical sans faces.
- Scale ratio: ≥1.25 for brand, 1.125–1.2 for product. Flat scales (1.1×) read
  as uncommitted.
- Display ceiling: `clamp()` max ≤6rem. Letter-spacing floor ≥-0.04em.
- Light text on dark needs +0.05–0.1 line-height; light type reads as lighter weight.
- `text-wrap: balance` on h1–h3, `pretty` on long prose.
- Tabular numerals everywhere numbers align.

## Spacing, radius, elevation

- **8pt grid** — 8/16/24/32/48/64/96 — with a 4pt half-step for icon and small-text
  spacing. Snap component heights to it too (button 40px = 5×8, avatar 64px).
- Vary spacing for rhythm: related items tight, sections generous. Monotone spacing
  (`gap-4` and `p-6` on everything) is a named slop signature.
- Cards are the lazy answer. Use one only when it _is_ the affordance: clickable,
  draggable, or selectable. If removing the card styling wouldn't hurt comprehension,
  it shouldn't be a card. Nested cards are always wrong.
- Nested radii concentric: child ≤ parent. Cap card radius at 12–16px.
- Layered shadows (ambient + direct) tinted toward the background hue, plus a
  semi-transparent border for a crisp edge. One flat drop shadow reads cheap — and a
  hairline border _plus_ a wide diffuse shadow is two conflicting elevation models.
- Semantic z-index scale, never 999/9999.

**Optical alignment.** Math and perception disagree; trust the eye. Icon sets need a
keyline grid — circular and square glyphs sit inside the keyline while tall and wide
glyphs overhang into the padding, so everything reads as one size. `text-box-trim` with
`text-box-edge` trims the leading above cap height and below the baseline, so vertical
padding finally measures letters rather than the line box — it fixes "text sits low in
the button" without magic numbers.

**Responsive without breakpoint soup.** Clean rule: if the responsive behavior belongs to
the _component_, use a container query; if it belongs to the _page_, use a media query.
Container queries have >95% support in 2026 and complement rather than replace media
queries. `repeat(auto-fit, minmax(280px, 1fr))` removes most column breakpoints outright.
The full toolbox: container queries + `clamp()` fluid type + intrinsic layouts + subgrid

- `:has()`. Flex for 1D, Grid for 2D.

## Layout archetypes

**Marketing / landing.** A guided decision path: each section answers one question,
removes one risk, drives one next step. First screen = one headline, one outcome-clarifying
line, one confidence cue, one primary CTA. Value props are the largest block — typically
five to eight, each addressing a specific objection. Break the centered-hero symmetry at
least once (content left, real product screenshot or video right).

**App dashboard.** Three references worth studying separately, because they solve
different problems:

- **Linear** — navigation collapsed to a slim top bar plus command palette, nearly all
  pixels given to the work surface, ~36px rows, density from typography rather than chrome.
- **Stripe** — a dense, impeccably set table as the primary surface, charts above as
  summaries, right-aligned tabular numerals, muted gridlines, status as colored chips.
- **Grafana** — a configurable panel grid where every panel shares one anatomy (title,
  value, trend) and color encodes state.

Canonical SaaS shell: fixed top bar, sidebar folding 236px → 68px (icon-only with labels
as hover tooltips), fluid main region. Ship density as three named modes
(compact / comfortable / spacious), not one fixed row height.

**Data tables anywhere.** Tabular numerals, right-aligned numbers, frozen headers. These
are baseline, not polish.

## Where to look for real taste

Study the principles, not the surface — copying the surface is what reads as derivative.
What Linear, Stripe, Raycast, Vercel/Geist, Things, and Notion share: a precise
typographic system first · restraint and space, one idea per section · near-greyscale
plus a single sparing accent · the real product shown rather than abstract illustration ·
motion that guides attention and never decorates.

Linear's _Details Matter_ (Jan 2026) is the most concrete public craft methodology
available — optical alignment at every breakpoint, sidebar animation curves, the
keyboard-shortcut model, empty-state design.

Inspiration sources, by job — and don't swap them:

| Need                              | Source                                    |
| --------------------------------- | ----------------------------------------- |
| Structure, IA, real shipped flows | Mobbin (mobile-skewed), Refero (SaaS web) |
| Landing pages                     | Land-book                                 |
| Motion and visual ambition        | Godly                                     |
| Type in the wild                  | Typewolf                                  |

Awwwards-style galleries reward novelty and spectacle over usability. Use them for motion
and typographic ambition, never as a model for information architecture or dashboards.

### The craft canon

Where to go when a decision needs more than a rule. Listed by what each is uniquely good for.

| Source                                                                                     | Uniquely good for                                                                                                                                                                                      |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) | The machine-readable rule set. Already distilled into `quality-bar.md`; re-sync occasionally.                                                                                                          |
| [rauno.me/craft](https://rauno.me/craft)                                                   | _Why_ interactions feel good — metaphor, ergonomics, responsiveness. "Invisible Details of Interaction Design" is the canonical piece. His SwiftUI prototypes are directly relevant to the Swift lane. |
| [raunofreiberg/interfaces](https://github.com/raunofreiberg/interfaces)                    | Sharper, more opinionated ancestor of the Vercel list. "Disabled buttons should not have tooltips."                                                                                                    |
| [emilkowal.ski](https://emilkowal.ski)                                                     | The most encodable animation writing there is, by the author of Sonner and Vaul. "Great animations", "Friction as a Feature", "You Don't Need Animations", "Agents with Taste".                        |
| Refactoring UI (paid)                                                                      | The durable "does this look designed" heuristics.                                                                                                                                                      |
| [joshwcomeau.com](https://www.joshwcomeau.com)                                             | Interactive explainers for _why_ a layout misbehaves. His CSS reset is the one to actually ship.                                                                                                       |
| [ishadeed.com](https://ishadeed.com/articles/)                                             | The most current CSS writer working — container queries, subgrid, anchor positioning, `flex-wrap: balance`, `round()`, the `lh` unit.                                                                  |
| [adrianroselli.com](https://adrianroselli.com)                                             | Accessible component patterns, and the corrective to APG.                                                                                                                                              |

Refactoring UI heuristics worth holding in mind while building: establish hierarchy with
weight and color _before_ reaching for size · emphasize by de-emphasizing everything around
the thing · never grey text on a colored background · pick a systematic spacing and type
scale rather than arbitrary values · give every element a deliberate max-width.

Modern CSS worth knowing exists in 2026, because it removes whole categories of hack:
`flex-wrap: balance`, `round()` for fluid sizing, the `lh` unit, media-query range syntax,
subgrid, anchor positioning, `@starting-style`, `field-sizing`, and `linear()` timing
functions for real spring curves.

**Two platform docs an agent cannot fetch:** Apple's HIG and `m3.material.io` are both
JS-rendered and return empty shells. Don't send a subagent at them expecting content, and
don't claim to have cited them. Material 3 Expressive is the current Android standard, and
only genuinely binding when shipping Android-native.

## The DESIGN.md contract

The fix for "every screen looks slightly different" and for the client nitpick loop.

**Establish one when any of these is true:** the work spans more than one screen or
will recur; the user has nitpicked visual details more than once; someone asks for
consistency, a design system, or to stop the drift.

**Order of authority — only one source owns direction at a time:**

1. The client's existing brand kit / design system / tokens, if there is one. It owns
   direction. Read it first and comply; new surfaces conform to it. Never run a fresh
   aesthetic proposal against a surface that already has a committed identity.
2. An existing `DESIGN.md` in the repo.
3. A new `DESIGN.md` you write from `assets/DESIGN.template.md`.

**Rules**

- Write it once, then freeze it. Concrete values only — a contract with adjectives
  ("modern", "clean") instead of tokens does not stop drift.
- Read it before every build; the tokens are the source of truth.
- Never introduce a new gray, radius, or shadow the contract doesn't define. Extend
  the contract first, then use the new token, and log the change in its decisions table.
- For a genuine one-screen one-off, an inline mini-contract at the top of your plan
  is acceptable — say you did that, and offer to promote it to a file.

For an existing codebase with no contract, generate one FROM the code (read the
tokens/theme/components that exist and write down what is already true) rather than
inventing a new direction.

## Cross-platform tokens

When a client has more than one surface, the palette, type scale, spacing, and radius
must agree across web, React Native, and SwiftUI.

Semantic names must be identical across all three (`bg-subtle`, `fg-muted`,
`brand-primary`). Platform-specific values are fine; divergent _names_ guarantee drift.

**Pipeline:** author in **DTCG JSON** (stable since Oct 2025 — the only format that
survives a tool swap), build with **Style Dictionary 5** (pin ≥5.5.1; two prototype-
pollution CVEs were fixed there), emit per-platform outputs. Colors and dimensions are
objects rather than strings in DTCG; always emit the optional `hex` fallback, since that
is what makes the iOS and Android outputs trivial. Style Dictionary doesn't implement the
DTCG Resolver module, so express light and dark as separate source files with one platform
per theme rather than waiting for resolver support.

- **Web:** CSS custom properties / Tailwind `@theme`.
- **React Native:** a typed theme object. Emit **unitless numbers**, never `"16px"`
  strings. NativeWind's "CSS variables" are not CSS variables on native — `vars()` produces
  a style object that cascades down the React tree, so there is no `:root` and a variable
  only applies to descendants of the `View` it is attached to.
- **SwiftUI:** generate **`.xcassets` color sets, not `Color(red:green:blue:)` constants.**
  Not a close call: a `.colorset` gets automatic light/dark resolution, automatic Increase
  Contrast variants, and per-gamut P3 values, while a Swift constant ignores the user's
  accessibility settings entirely — a real App Store review and WCAG liability. Xcode
  generates type-safe symbols, so consumption is `Color(.brandPrimary)`. Style Dictionary
  ships no colorset action; a ~40-line custom format that reads the light and dark trees
  and emits the `appearances` array is worth building once as agency IP. Everything
  non-color goes to `ios-swift/enum.swift`. **Commit** the generated `Tokens.xcassets` and
  `Tokens.swift` — an Xcode build must never depend on Node.

**Figma:** the Variables REST API is Enterprise-only, so assume it's unavailable for SMB
clients. The Plugin API works on all plans, so the practical path is a plugin that writes
DTCG JSON and opens a PR. Never fetch Figma live in CI — that produces non-reproducible
builds that break whenever a designer renames a group.

### What NOT to tokenize

The section that saves client conversations. Tokenize **identity**; never tokenize
**convention**.

| Don't tokenize                                                                   | Because                                                                                                                                                                                              |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| iOS system semantics (`Color.primary`, `systemGray1–6`, `separator`, `Material`) | Overriding these is how an app ends up looking like a website in a web view.                                                                                                                         |
| Absolute font sizes on iOS                                                       | Map to `Font.TextStyle` + `relativeTo:` or Dynamic Type dies.                                                                                                                                        |
| UI-chrome typeface                                                               | SF Pro for nav, tabs, rows, forms. Brand face for headlines only.                                                                                                                                    |
| Platform metrics (44pt iOS / 48dp Android targets)                               | Platform law, not a brand decision.                                                                                                                                                                  |
| Motion as duration                                                               | iOS wants spring physics, web wants cubic-bezier ms. Tokenize _intent_ (`motion.emphasis`) and resolve per platform. Shipping `duration.fast: 150ms` to SwiftUI produces animations that feel wrong. |
| Shadow/elevation as one value                                                    | iOS layered shadow, Android `elevation` int, web `box-shadow`. One token, three transforms.                                                                                                          |
| Component-level tokens (`button.primary.hover.background`)                       | Where token systems die. Stop at the semantic level.                                                                                                                                                 |

Tokenize brand hue, type family, radius character, and spacing rhythm. Three apps sharing
identity while diverging on convention is the **correct** outcome. "Why doesn't iOS look
identical to the website" is a conversation to have with the client, not a bug to fix.
