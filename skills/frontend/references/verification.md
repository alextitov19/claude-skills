# Verification

Never claim a UI is done from code alone. Render it, look at it, and check it.

**Scope boundary:** this is _visual and interaction_ verification of design work. Full E2E
suites and regression pipelines belong to the E2E testing skill. Here Playwright is a
camera and a probe, not a test runner.

Verified 2026-08-26. Playwright 1.62.1 is current.

## Contents

- The minimum viable stack
- Screenshots: CLI vs Node API
- Structural snapshots, the better default
- How to critique your own screenshot
- Accessibility
- Contrast
- Responsive, zoom, keyboard, forced colors
- Performance
- Visual regression
- React Native
- SwiftUI
- Reporting

## The minimum viable stack

```bash
npm i -D @playwright/test @axe-core/playwright axe-core \
         eslint-plugin-jsx-a11y eslint-plugin-react-hooks@latest \
         size-limit @size-limit/preset-app
npm i -g lighthouse
npx playwright install --with-deps chromium
```

Per change, cheapest signal first: `eslint --format json` (static, free — v6+ absorbed the
React Compiler lint rules, so this is the cheapest perf signal available) → Playwright with
aria snapshots, axe, the 320px overflow probe, and the keyboard traversal probe →
`size-limit --json` → `lighthouse --output=json`.

## Screenshots: CLI vs Node API

The CLI is for a quick look:

```bash
npx playwright screenshot --viewport-size="1280,720" --color-scheme=dark \
  --full-page --wait-for-selector="#app" -b chromium http://localhost:5173 out.png
```

**The CLI cannot do reduced-motion, forced-colors, masking, or `animations=disabled`.**
Real verification needs the Node API, where all four media emulations actually flip:

```js
const ctx = await browser.newContext({
  viewport: { width: 1440, height: 900 },
  colorScheme: "dark", // 'light' | 'dark' | 'no-preference'
  reducedMotion: "reduce", // 'reduce' | 'no-preference'
  forcedColors: "active", // 'active' | 'none'
  contrast: "more", // prefers-contrast — yes, this exists
});

await page.screenshot({
  path: "shot.png",
  fullPage: true,
  animations: "disabled", // fast-forwards finite, cancels infinite
  caret: "hide",
  scale: "css", // 1 image px per CSS px regardless of DPR
  mask: [page.locator(".timestamp")],
});
```

`scale: 'css'` is what makes screenshots comparable across machines. Use it always.

**Trap:** `devices['iPhone 15'].defaultBrowserType` is **webkit**. Pairing an iPhone
descriptor with `chromium.launch()` is a lie about what you tested. Either launch webkit or
don't claim iOS coverage.

## Structural snapshots, the better default

For agent self-verification, aria snapshots beat pixels: YAML baselines that diff in git,
review in a PR, and produce zero antialiasing flake, while catching exactly the failures
agents cause (a heading vanished, a button lost its accessible name).

```js
await expect(page).toMatchAriaSnapshot(); // full-page since 1.62
const tree = await page.ariaSnapshot({ mode: "ai" }); // [ref=eN] handles, includes iframes
```

Use the pixel screenshot for what the tree cannot see: overlap, clipping, spacing,
contrast, alignment.

## How to critique your own screenshot

A screenshot alone is weak evidence. The strong pattern pairs it with structural data and
an explicit rubric.

1. **Does it match the stated direction?** Compare against the plan from step 3 of the
   workflow. If the plan said dense and near-greyscale and the screenshot is airy and blue,
   the plan lost and you should know why.
2. **Is anything broken?** Overflow, overlap, horizontal scrollbar, stretched image,
   missing asset, text behind another element.
3. **Spacing rhythm.** Varied and intentional, or is everything the same distance apart?
4. **Alignment.** Do edges line up down the page? Screenshots expose this far better than code.
5. **Hierarchy.** Squint. Does the most important thing dominate?
6. **The slop pass.** Run the tell list in `anti-slop.md` against the image, plus the
   docs-example test.
7. **Copy.** Read every visible string against `ux-copy.md`.

When handing a screenshot to a vision model, give it the rubric explicitly rather than
asking "does this look good" — a rubric turns vague critique into specific findings.

Always capture the pairs that expose real bugs: light **and** dark, 320px **and** desktop,
`forcedColors: 'active'`, and a focused state.

## Accessibility

```js
const results = await new AxeBuilder({ page })
  .withTags([
    "wcag2a",
    "wcag2aa",
    "wcag21a",
    "wcag21aa",
    "wcag22aa",
    "best-practice",
  ])
  .include("#main")
  .exclude(".third-party-widget")
  .analyze();
```

```bash
npx @axe-core/cli http://localhost:5173 --tags wcag2a,wcag2aa,wcag21aa --save results.json
npx pa11y --standard WCAG2AA --reporter json http://localhost:5173
```

**Be precise about coverage** — three different numbers get conflated:

- **57%** is Deque's figure, measured by _volume of issues_, not by success criteria.
- **30–40%** is the UK GDS audit, measured by _injected barriers detected_ across 13 tools.
- **About a third** of WCAG success criteria are machine-testable at all.

Structurally undetectable by any tool: alt-text quality, heading-hierarchy semantics,
whether focus order makes sense, whether an ARIA label actually describes its control,
error-message usefulness, keyboard operability of custom widgets. Walk the page yourself
after the tool passes.

## Contrast

**Assert against WCAG 2 AA. Never fail a build on APCA.** WCAG 3.0 is still a working
draft, APCA is not normative anywhere, and the `apca-w3` package has been stale since 2022.
Every shipping tool implements WCAG 2.x ratios: 4.5:1 normal, 3:1 large (≥18.66px bold or
≥24px).

Programmatically, `colorjs.io` does both:

```js
new Color(fg).contrast(bg, "WCAG21"); // assert on this
new Color(fg).contrast(bg, "APCA"); // report as advisory only
```

## Responsive, zoom, keyboard, forced colors

**WCAG 1.4.10 reflow (AA):** no two-dimensional scrolling at a width equivalent to 320 CSS
px. Exact viewport: `{ width: 320, height: 512 }`.

**200% zoom (WCAG 1.4.4 AA) — two of the four obvious approaches are wrong:**

| Approach                           | Result                                                                                                                              |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `deviceScaleFactor: 2`             | **Wrong.** That's DPR/retina. `innerWidth` stays 1280.                                                                              |
| CDP `Emulation.setPageScaleFactor` | **Wrong.** That's pinch zoom — scales the visual, not the layout viewport. The call succeeds, which is why people believe it works. |
| `setViewportSize({ width: 640 })`  | **Correct**, and simplest.                                                                                                          |
| `documentElement.style.zoom = '2'` | **Correct**, and text physically enlarges, so it also catches clipping.                                                             |

**Horizontal-overflow detection** needs two false-positive guards or it fires constantly:
skip elements with any ancestor whose `overflow-x` is hidden/scroll/auto/clip (otherwise
every carousel trips), and skip `position: fixed` (otherwise every off-canvas drawer trips).
Compare `documentElement.scrollWidth > clientWidth + 1` and report offenders by
tag/class/testid.

**Missing focus ring:** diff the computed style of the _same_ element focused versus blurred
(`outlineStyle`, `outlineWidth`, `outlineColor`, `boxShadow`, `backgroundColor`,
`borderColor`) with a blur/refocus round trip. Comparing against a sibling gives false
positives.

**Focus trap:** tab up to N times, keying elements by `tag#id.class`. Reaching
`document.body` proves focus escapes; the same element seen 3+ times without body appearing
is a trap.

**WCAG 2.2 SC 2.4.11 Focus Not Obscured (AA):** the focused element must not be entirely
hidden by author content — sticky headers are the classic failure. Automate by comparing
the focused element's rect against `document.elementFromPoint()` at its center.

**`forcedColors: 'active'`** catches content conveyed only by background-color, CSS-background
icons that vanish, removed borders, and custom focus rings that disappear. Read that
screenshot as "did anything become invisible", not as color-accurate — it's a synthetic
palette, not a real Windows High Contrast theme.

No maintained npm package does WCAG reflow testing. Write the ~40 lines yourself; it's less
code than auditing a dependency.

## Performance

Core Web Vitals thresholds, at the 75th percentile — unchanged in 2026:

| Metric | Good   | Poor   |
| ------ | ------ | ------ |
| LCP    | ≤2.5s  | >4.0s  |
| INP    | ≤200ms | >500ms |
| CLS    | ≤0.1   | >0.25  |

Supporting: TTFB ≤800ms, FCP ≤1.8s.

**Lighthouse does not measure INP.** INP requires real interaction; Lighthouse reports TBT
as the lab proxy. **Never claim INP is good from a Lighthouse run.**

```bash
lighthouse http://localhost:5173 --output=json --output-path=./lh \
  --chrome-flags="--headless=new --no-sandbox" --preset=desktop --quiet

npx unlighthouse --site http://localhost:5173 --no-cache   # crawls every route, better ROI
npx size-limit --json                                      # exits non-zero on regression
```

React DevTools Profiler has no headless API — it is a human tool. The only CI-automatable
React render measurement is the built-in `<Profiler onRender>` callback.

## Visual regression

Playwright's built-in covers most of the value for free:

```js
await expect(page).toHaveScreenshot("home.png", {
  fullPage: true,
  animations: "disabled",
  caret: "hide",
  scale: "css",
  mask: [page.locator(".timestamp")],
  maxDiffPixelRatio: 0.01, // prefer ratio over an absolute pixel count
});
```

**Cross-OS font rendering will break baselines.** Two fixes and no third: generate baselines
inside the CI container, or never generate them locally at all.

```bash
docker run --rm -v $(pwd):/work -w /work \
  mcr.microsoft.com/playwright:v1.62.1-noble npx playwright test --update-snapshots
```

`updateSourceMethod: 'patch'` emits a reviewable diff instead of silently rewriting baselines.

Hosted, when a client wants visual PR review: **Argos** is the pick (Playwright-native, free
tier, no Storybook required). Chromatic only if the project is already Storybook-driven.
**Lost Pixel is archived** and BackstopJS is dormant — don't start on either.

## React Native

**Maestro plus its bundled MCP is the highest-leverage thing here.** It covers iOS, Android,
and web, with native screenshot capture and baseline diffing.

```bash
brew install mobile-dev-inc/tap/maestro
claude mcp add maestro -- maestro mcp      # inspect_screen returns the hierarchy as JSON
maestro test --debug-output ./out .maestro/   # screenshot + hierarchy per step
```

```yaml
- assertScreenshot:
    path: ProductCard.png
    cropOn: { id: ProductCardContainer }
    thresholdPercentage: 98
```

Zero-dependency screenshots:

```bash
xcrun simctl io booted screenshot out.png
xcrun simctl ui booted appearance dark        # also increase_contrast, content_size
adb exec-out screencap -p > out.png
```

`performAccessibilityAudit` works on RN apps too, since they render real UIKit views.
**Abandoned:** react-native-owl. **Deprecated:** react-test-renderer (React 19 warns) — use
`@testing-library/react-native`.

## SwiftUI

The full build/launch/shoot loop lives in `stack-swift.md`. The essentials: freeze the
status bar before shooting or every diff is clock noise, capture both appearances, read the
PNGs back, and run `performAccessibilityAudit(for: [.contrast, .dynamicType, .hitRegion,
.textClipped])` — the strongest automated a11y signal on iOS, and the automatable equivalent
of the GUI-only Accessibility Inspector.

Xcode Previews are human-only and `ImageRenderer` renders content rather than platform
(no safe areas, nav bars, or Liquid Glass), so neither is proof a screen is right.

## Reporting

Report findings as `file:line`, terse, with no explanation unless the fix is non-obvious.
Mark clean files `✓ pass`. No preamble.

State plainly what you verified and never overstate it:

> Verified at 1440×900 and 390×844, light and dark, `scale: 'css'`. Aria snapshot matches.
> axe: 0 violations (wcag2aa + wcag22aa). Keyboard traversal complete, focus visible, no traps.
> Reflow clean at 320px. Empty and error states checked.
> Not verified: forced-colors, Safari/WebKit, INP under real interaction.

If something failed and you fixed it, say what it was. If it failed and you did not fix it,
say that too.
