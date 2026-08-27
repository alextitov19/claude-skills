# Interface quality bar

The mechanics checklist. Aesthetics live in `anti-slop.md`; this file is the part
that is objectively right or wrong. Walk it before calling any UI done.

Adapted from Vercel Labs' Web Interface Guidelines (Apache-2.0), last synced
2026-08-26. Refresh occasionally:
`https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/AGENTS.md`

## Contents

- Keyboard & focus
- Targets & input
- Forms
- State & navigation
- Feedback
- Touch, drag & pointer
- Animation
- Layout
- Content & accessibility
- Performance
- Theming & hydration
- Visual detail
- React Native deltas
- SwiftUI deltas

## Keyboard & focus

- MUST: full keyboard support per [WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/).
- MUST: visible, unobscured focus rings (`:focus-visible`; group with `:focus-within`).
  Sticky/fixed elements never cover the focused element.
- MUST: manage focus — trap, move, return — per APG patterns.
- NEVER: `outline: none` without a visible replacement.

## Targets & input

- MUST: hit target ≥24px (≥44px touch). If the visual is smaller, expand the hit area.
- MUST: mobile `<input>` font-size ≥16px (prevents iOS zoom-on-focus).
- NEVER: disable browser zoom (`user-scalable=no`, `maximum-scale=1`).
- MUST: `touch-action: manipulation` to kill the double-tap zoom delay.
- SHOULD: set `-webkit-tap-highlight-color` to match the design.

## Forms

Forms are where sloppy UI is most visible and most expensive.

- MUST: hydration-safe inputs — no lost focus or value on mount.
- MUST: accept free text and validate after; never block typing.
- MUST: allow submitting an incomplete form to surface validation.
- MUST: errors inline next to their field; on submit, move focus to the first error.
- MUST: keep submit enabled until the request starts, then disable with a spinner
  and keep the original label. Use an idempotency key.
- MUST: Enter submits a focused input; in `<textarea>`, ⌘/Ctrl+Enter submits.
- MUST: correct `autocomplete`, `name`, `type`, and `inputmode` on every field.
- MUST: work with password managers and 2FA; allow pasting codes.
- MUST: warn on unsaved changes before navigation.
- MUST: trim values (text expansion leaves trailing spaces).
- MUST: no dead zones on checkboxes/radios — label and control share one hit target.
- NEVER: block paste in any input.
- SHOULD: disable spellcheck on emails, codes, usernames.
- SHOULD: placeholders show an example pattern and end with `…`.

## State & navigation

- MUST: the URL reflects state — filters, tabs, pagination, expanded panels are deep-linkable.
- MUST: Back/Forward restores scroll position.
- MUST: navigation uses `<a>`/`<Link>` so Cmd/Ctrl/middle-click work.
- NEVER: `<div onClick>` for navigation.

## Feedback

- MUST: confirm destructive actions, or provide an Undo window.
- MUST: polite `aria-live` for toasts and inline validation.
- SHOULD: optimistic UI, reconciled on response; on failure roll back or offer Undo.
- SHOULD: `…` for options that open a follow-up ("Rename…") and for loading ("Loading…").

## Touch, drag & pointer

- MUST: generous targets and clear affordances; if it looks clickable, it is clickable.
- MUST: delay the first tooltip; subsequent peers open instantly.
- MUST: `overscroll-behavior: contain` in modals and drawers.
- MUST: during drag, disable text selection and set `inert` on dragged elements.
- MUST: every drag/swipe/pinch gesture has a tap and keyboard alternative unless essential.

## Animation

- MUST: honor `prefers-reduced-motion` with a reduced variant (fewer and gentler,
  not necessarily zero — keep opacity/color transitions that aid comprehension).
- MUST: animate compositor-friendly properties (`transform`, `opacity`) only.
- NEVER: animate layout properties (`top`, `left`, `width`, `height`).
- NEVER: `transition: all` — list properties explicitly.
- MUST: animations are interruptible and input-driven.
- MUST: correct `transform-origin` — motion starts where it physically should.
  Popovers scale from their trigger; modals stay centered.
- MUST: autoplay motion >5s alongside other content has pause/stop/hide controls.
- SHOULD: prefer CSS > Web Animations API > JS libraries.
- SHOULD: animate only to clarify cause and effect, or as deliberate delight.

Craft rules that separate good motion from generated motion:

- Never animate from `scale(0)` — start at `scale(0.95)` with `opacity: 0`. Nothing
  in the real world appears from nothing.
- Never `ease-in` on UI. It delays movement at the exact moment the user is watching.
- Buttons get `transform: scale(0.97)` on `:active`. Pressable things must feel pressed.
- Transitions (interruptible, retargetable) over keyframes (restart from zero) for
  anything rapidly triggered: toasts, toggles, list churn.
- Asymmetric timing: slow where the user is deciding, fast where the system responds.
- Stagger list entrances 30–80ms apart; never block interaction during a stagger.
- Gate hover animations behind `@media (hover: hover) and (pointer: fine)`.
- Frequency decides existence: something seen 100+ times/day (command palette,
  keyboard actions) gets NO animation. Occasional (modal, drawer, toast) gets standard.
  Rare (onboarding, celebration) can afford delight.

## Layout

- MUST: deliberate alignment to a grid, baseline, or edge — nothing placed by accident.
- MUST: verify mobile, laptop, and ultra-wide (simulate ultra-wide at 50% zoom).
- MUST: respect safe areas (`env(safe-area-inset-*)`).
- MUST: no unwanted scrollbars; fix overflows.
- SHOULD: optical alignment — adjust ±1px when perception beats geometry.
- SHOULD: flex/grid over JS measurement.
- SHOULD: balance icon/text lockups (weight, size, spacing, color).

## Content & accessibility

- MUST: design empty, sparse, dense, and error states. No dead ends — always offer
  a next step or recovery.
- MUST: skeletons mirror final content so nothing shifts.
- MUST: `<title>` matches current context.
- MUST: redundant status cues (never color-only); icons carry text labels.
- MUST: accessible names exist even when the visual omits a label; icon-only buttons
  get a descriptive `aria-label`; decorative elements are `aria-hidden`.
- MUST: native semantics (`button`, `a`, `label`, `table`) before ARIA.
- MUST: `font-variant-numeric: tabular-nums` wherever numbers are compared.
- MUST: resilient to user-generated content — short, average, and very long.
- MUST: locale-aware dates/times/numbers (`Intl.DateTimeFormat`, `Intl.NumberFormat`).
- MUST: text containers handle long content (`truncate`, `line-clamp`, `break-words`);
  flex children need `min-w-0` to allow truncation.
- MUST: hierarchical `<h1>`–`<h6>`, `scroll-margin-top` on headings, skip-to-content link.
- MUST: media has captions/transcripts; controls are keyboard-operable.
- MUST: `…` the character, not three periods. Non-breaking spaces in `10 MB`, `⌘ K`, brand names.
- SHOULD: inline help first; tooltips last resort.
- SHOULD: curly quotes; `text-wrap: balance` on headings to avoid widows.
- SHOULD: `translate="no"` on brand names, code tokens, identifiers.

## Performance

- MUST: virtualize lists over ~50 items.
- MUST: prevent CLS — explicit image dimensions.
- MUST: preload above-fold images; lazy-load the rest.
- MUST: track and minimize re-renders; profile with CPU/network throttling.
- MUST: mutations target <500ms.
- SHOULD: prefer uncontrolled inputs; keep controlled inputs cheap per keystroke.
- SHOULD: `preconnect` to CDN domains; preload critical fonts with `font-display: swap`.
- SHOULD: `<video autoplay muted loop playsinline>` over animated GIF.
- SHOULD: test iOS Low Power Mode and macOS Safari.

## Theming & hydration

- MUST: `color-scheme: dark` on `<html>` for dark themes.
- MUST: native `<select>` needs explicit `background-color` and `color` (Windows).
- MUST: inputs with `value` need `onChange` (or use `defaultValue`).
- SHOULD: `<meta name="theme-color">` matches the page background.
- SHOULD: guard date/time rendering against hydration mismatch.

## Visual detail

- SHOULD: layered shadows (ambient + direct), not one flat drop shadow.
- SHOULD: crisp edges via semi-transparent border + shadow.
- SHOULD: nested radii concentric — child radius ≤ parent.
- SHOULD: tint borders, shadows, and muted text toward the background hue.
- MUST: increase contrast on `:hover`, `:active`, `:focus`.
- MUST: color-blind-safe chart palettes.
- SHOULD: avoid banding in dark gradients.

## React Native deltas

Same bar, different mechanics:

- Hit targets: `hitSlop` on anything below 44pt. Test with a real thumb, not a cursor.
- Focus/keyboard: `react-native-keyboard-controller` for avoidance; never hand-roll
  `KeyboardAvoidingView` offsets per screen.
- Lists: virtualize by default; stable `keyExtractor`; measure with real data volume.
- Motion: Reanimated worklets run on the UI thread — use them instead of `Animated`
  with `useNativeDriver: false`, which drops frames under load.
- Reduced motion: `AccessibilityInfo.isReduceMotionEnabled()`.
- Safe areas: `react-native-safe-area-context`, not hardcoded insets.
- Platform divergence is a feature: iOS and Android should not look identical where
  the platform conventions differ (back behavior, sheets, date pickers, haptics).

## SwiftUI deltas

- Dynamic Type must not break layout — test at the largest accessibility size.
- Use semantic colors and materials so dark mode and vibrancy come free.
- SF Symbols with correct weight/scale matched to adjacent text.
- Respect `.accessibilityReduceMotion`.
- Standard navigation, sheets with `.presentationDetents`, and native controls
  before anything custom.
