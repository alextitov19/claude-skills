# Anti-slop

The first requirement on every job: output must not look AI-generated or vibe-coded.

**Slop is the absence of a decision.** When nothing specifies which direction to commit
to, the highest-probability safe look gets emitted. "Clean and modern" is not a direction
— it _is_ the slop default. Every rule here exists to force a real decision where a
default would otherwise fill in.

**The tell rotates. Ban both generations.** The 2024 signature was a purple-to-blue
gradient on a dark hero with Inter. The 2026 signature is a **warm cream background with
a serif display face and a sage or forest-green accent** — some sources name this
directly as the current Claude/Anthropic house style. Avoiding only the purple one drives
output straight into the newer cliché. Assume this list ages; the durable rule is that
any choice must be one you can state a reason for.

## Contents

- The pre-build gate
- The calibration tests
- The 2026 tell list
- What is NOT a tell
- Absolute bans
- The seven fixes, by leverage
- Typography: avoid and use
- Color: avoid and use
- Copy tells

## The pre-build gate

Before writing any component, four decisions must be stated. If any is missing, you are
about to emit a default.

1. **One reference.** A real site, brand, or screenshot. Failing that, a named direction
   from: editorial · brutalist · utilitarian-dense · warm-consumer · technical-mono ·
   expressive-brand-loud. Never "modern and clean".
2. **The color**, sourced from something concrete and defensible — a real brand color,
   a product photo, a physical object, a place.
3. **The typefaces**, display and body named separately, each with a stated reason.
4. **What the page is for**, and what the reader should do first.

## The calibration tests

Run on the plan, before code. Each catches a different tier of reflex.

**1. Category reflex, first order.** Could someone guess your palette and type from the
product category alone? Fintech → navy and gold. Dev tool → dark with a neon accent.
Wellness → sage and cream. If yes, rework until the answer isn't obvious from the domain.

**2. Category reflex, second order.** Could they guess it from category _plus_ your
anti-reference? "AI tool that isn't SaaS-cream → editorial-typographic." "Fintech that
isn't navy → terminal dark." The first reflex was avoided; the second wasn't.

**3. The competitor sentence.** Describe what you're about to build the way a competitor
would describe theirs. If that sentence fits the modal product in the category, restart.

**4. The shadcn Card test — the single best check.** _Could someone tell your Card from
the shadcn docs Card in a screenshot?_ If not, you have not themed it.

**5. The attribution test.** Could someone say "AI made that" without hesitation? For
product UI the question inverts: would someone fluent in Linear, Figma, Notion, Raycast,
or Stripe _trust_ this, or pause at every subtly-off component? Product's failure mode is
not blandness — it's strangeness without purpose.

## The 2026 tell list

**Typography** — Inter, Geist, Roboto, Space Grotesk, `system-ui`, Poppins, Montserrat
anywhere load-bearing · Instrument Serif, Fraunces, Playfair Display, Cormorant, DM Serif,
Spectral as the display face · one family across all hierarchy (no display/body split) ·
flat scale, under 1.25 between steps, so nothing dominates · a single italic-serif hero
word inside an otherwise-neutral page · crushed letter-spacing · eyebrow or pill label
above an oversized headline · all-caps section labels · 01 / 02 / 03 markers imitating
structure without adding it · full-sentence headlines at display size eating the viewport.

**Color** — AI purple: `#6366f1` `#7c3aed` `#8b5cf6` `#a855f7` `#6d28d9`, Tailwind
indigo/violet/purple 500–600, any `--primary` at hue 255–280 · the cream default:
`#faf8f5` `#f5f1e8` `#f3eee3` `#fdfbf7` `#f7f3ec`, or `stone-50/100`, `amber-50`,
`orange-50` as page background · sage/forest accent especially paired with cream:
`#15573a` `#1a4d3a`, emerald/green 700–900 · gradients on everything · gradient text
(`bg-clip-text text-transparent`) · large colored glows, `shadow-[0_0_*]`, radial halos ·
unprompted permanent dark mode · dark-mode body text failing AA · grey text on colored
backgrounds.

**Components** — the shadcn stock trio `rounded-lg border bg-card text-card-foreground
shadow-sm` shipped untouched · `components.json` still on `baseColor: slate|zinc` with
untouched `cssVars` · `rounded-2xl`/`rounded-3xl` on everything (cap cards at 12–16px) ·
`rounded-full` on every button · **a colored 3–4px stripe on one card edge — the single
most recognizable tell of AI-generated UI** · hairline border plus wide diffuse shadow
together (two conflicting elevation models) · icon-in-a-rounded-square above every
heading, the universal AI feature-card template · nested cards · reflexive glassmorphism.

**Layout** — the canonical AI page skeleton: centered hero (`text-center`, `text-5xl/6xl`,
two buttons) → `grid-cols-1 md:grid-cols-3` of icon cards → the same 3-up grid repeated
for Features, Benefits, and How It Works → three-tier pricing → four-column footer →
zero asymmetry · monotone spacing, `gap-4`/`p-6` on everything · every section weighted
equally.

**Motion** — `initial={{opacity:0, y:20}}` + `whileInView` + `whileHover={{scale:1.05}}`
boilerplate · `data-aos="fade-up"` sitewide · `hover:scale-105` on every card · the same
fade-in-up on every element · bounce/elastic easing on dialogs · pulsing status dots
faking liveness · auto-scrolling marquees · animating width/height/padding/margin ·
scrolljacking · `prefers-reduced-motion` not honored.

**Icons and imagery** — emoji as feature bullets or in headings · the worn Lucide set
(Sparkles for AI, ArrowRight, Zap, rocket, lightning, fire, lightbulb, target) · arrow
glyphs welded to every button · stock photos of diverse groups around laptops · abstract
3D blobs · AI illustrations that are slightly too smooth and too symmetrical.

**Craft tells no linter catches** — text overflowing or sitting behind its container ·
inconsistent padding (`p-3` beside `p-7` beside `mt-[37px]`) · off-by-a-pixel edges and
inconsistent gutters · missing hover states · buttons that snap without easing.

## What is NOT a tell

Do not overcorrect. These are fine when chosen deliberately, and banning them produces
its own kind of bad work:

- Dark mode itself.
- shadcn and Tailwind themselves.
- Mesh, blob, and aurora backgrounds.
- Bento grids.
- Glassmorphism as a considered choice.

Only the _untouched defaults_ and the _undesigned_ versions are the problem.

## Absolute bans

Match and refuse — rewrite the element with different structure rather than tuning it.

1. Colored side-stripe on a card edge (`border-left` > 1px as decoration).
2. Gradient text.
3. Glassmorphism as a default surface treatment.
4. The hero-metric template (big number, small label, supporting stats, gradient accent).
5. Identical repeating card grids.
6. An uppercase tracked eyebrow above every section.
7. Numbered markers on sections that aren't a real sequence.
8. Text that overflows its container at any breakpoint — test real copy at every width.

One deliberate instance is voice; the same device as page grammar is scaffolding. The
tell is the uniform reflex, not the device.

## The seven fixes, by leverage

1. **Replace the palette, don't rename it.** Aliasing `indigo` to `primary` changes
   nothing. Build a real 12-step OKLCH ramp from a chosen hue. One saturated accent used
   sparingly beats five muted ones spread evenly. Roughly three-quarters of design-led
   SaaS sites are monochrome-or-near-greyscale plus exactly one accent — the discipline
   is the restraint, not the hue.
2. **Swap the type.** A distinctive display face on headings is the most recognizable
   non-default signal available.
3. **Commit to a radius and hold it.** `0` (sharp, editorial) and `1rem` (soft, consumer)
   are both opinions. `0.5rem` everywhere is the default nobody chose.
4. **Establish spacing rhythm.** Related items tight, sections generous. Uniform gaps
   read as assembled rather than designed.
5. **Stop making every box a card.** Group with dividers, background shifts, whitespace.
6. **Vary layout density.** Break the centered-hero-then-three-columns template at least
   once, and show the actual product rather than abstract icon cards.
7. **Pick one elevation system.** Flat with borders, _or_ a 2–3 step shadow ramp with
   layered ambient + direct shadows tinted toward the background hue. Not both.

## Typography: avoid and use

**Avoid in greenfield work** (banned at model-vendor level by both Anthropic's and
OpenAI's own design skills, so these are the most saturated faces in existence):

Sans — Inter · Geist · Roboto · Space Grotesk · `system-ui` · Poppins · Montserrat ·
DM Sans · Plus Jakarta Sans · Outfit
Serif — Instrument Serif · Fraunces · Playfair Display · Cormorant · DM Serif · Spectral ·
Crimson · Lora · Newsreader (as a display face)

**Use instead** — free unless noted; Fontshare faces are free for commercial use:

| Mood                     | Picks                                                                               |
| ------------------------ | ----------------------------------------------------------------------------------- |
| Neutral workhorse (body) | Hanken Grotesk · Switzer · General Sans · Albert Sans · Public Sans · Source Sans 3 |
| Technical / product      | JetBrains Mono · Geist Mono · Fira Code · IBM Plex Mono                             |
| Editorial                | Literata · Crimson Pro · Source Serif 4 · (GT Sectra, Tiempos if budget)            |
| Warm / humanist          | Bricolage Grotesque · Satoshi (trending toward saturation)                          |
| Display                  | Clash Display · Cabinet Grotesk · Obviously                                         |
| Worth paying for         | Söhne (Klim) · GT America (Grilli Type) · ABC Diatype (Dinamo)                      |

Mono faces are safer than their sans siblings — the mono tell is much weaker. IBM Plex
_Sans_ is saturated; IBM Plex _Mono_ is fine.

**Selection procedure, every project:** write three physical-object voice words ("warm
and mechanical and opinionated", not "modern") → list the three faces you'd reach for by
reflex and reject any on the list above → browse a real catalog (Google Fonts, Fontshare,
Klim, Velvetyne, Pangram Pangram) looking for the brand as a physical object → cross-check
that your pick doesn't match your original reflex.

Product UI is the exception where a familiar workhorse is _correct_ — the interface should
disappear into the task. The ban list governs brand surfaces and greenfield identity. When
a client has already committed to a face, identity preservation wins outright.

**Metrics.** Scale ratio 1.125–1.25 for product, 1.333–1.618 for marketing/editorial;
6–9 steps; minimum 1.25 between adjacent steps or the hierarchy reads flat. Line length
45–85 characters. Pair each size with its own line-height, set as multiples of 4 so
baselines land on the spacing grid (body commonly 16/20, 20/28, 24/32).

**Loading.** WOFF2 only. One variable file instead of eight static weights. Subset to
Latin (~300KB → ~30KB). `font-display: swap` plus `<link rel="preload" as="font" crossorigin>`.
Add `size-adjust` to `@font-face` to kill the CLS jolt when fallback metrics differ.
Prefer `font-optical-sizing: auto` over raw `"opsz"`, and `font-variant-numeric: tabular-nums`
over `font-feature-settings: "tnum"` — the properties survive a non-variable fallback.

## Color: avoid and use

Ban lists are above. The method:

- Pick a **strategy** before colors (restrained / committed / full palette / drenched —
  see `design-system.md`), name a real reference, then build the ramp.
- **OKLCH, always.** HSL lightness isn't perceptually uniform — `hsl(60 100% 50%)` and
  `hsl(240 100% 50%)` claim the same lightness and look nothing alike, which is exactly
  why hand-built ramps look uneven and gradients go to mud. In OKLCH equal numeric steps
  read as equal steps at any hue. Tailwind v4 ships it natively.
- **Steal Radix Colors' 12-step semantics** even without installing it: 1 app bg · 2
  subtle bg · 3 element bg · 4 hover · 5 active/selected · 6 subtle border · 7 border and
  focus ring · 8 hover border · 9 solid fill · 10 hover solid · 11 low-contrast text ·
  12 high-contrast text. Dark mode then becomes a remapping of the same step numbers, not
  a second hand-tuned palette. Step 9 takes white text except Sky, Mint, Lime, Yellow, and
  Amber, which are built for dark foreground.
- Name tokens by function (`--color-action-primary`, `--color-feedback-success`), never
  by decoration.
- Solid fills by default; at most one restrained gradient as an accent; never gradient on
  running text.

**Contrast, and what's actually enforceable.** WCAG 2.x remains the legal standard. The
European Accessibility Act became enforceable 28 June 2025, and its presumed-compliance
route (EN 301 549) incorporates **WCAG 2.1 AA** — not 2.2, which many client-facing guides
get wrong. WCAG 3.0 is still draft, and **APCA is not normative anywhere**.

So: **assert against WCAG 2.2 AA — that is the contractual floor and the only thing to gate
on. Use APCA as an advisory design bar, and never fail a build on it.** APCA targets when
tuning a ramp by eye: Lc 90 preferred for body (and a _maximum_ for large fluent text),
Lc 75 minimum for columns of body text, Lc 60 for non-body content, Lc 45 for headlines.

Tools: oklch.com · Huetone · Adobe Leonardo (contrast-first: specify target ratios, it
solves for colors) · Radix custom palette generator · apcacontrast.com.

## Copy tells

Text gives away generated work as fast as visuals. Full treatment in `ux-copy.md`;
the headline offenders:

- Em dashes. Excessive commas. Sentences too long to scan.
- "Transform your X" · "Supercharge" · "Unleash" · "Effortlessly" · "Your X, reimagined" ·
  "Elevate" · "Seamless" · "Powerful" · "Streamline" · "Empower" · "World-class" ·
  "Enterprise-grade".
- Hedging: "may help you", "can potentially".
- Every section restating the same mood in different words.
- Naming things by implementation rather than what the user controls.
- Lorem ipsum or placeholder text shipped as real content.
