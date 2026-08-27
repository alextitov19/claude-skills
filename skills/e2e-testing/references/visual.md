# Visual and accessibility verification

How to check that the UI actually looks right, and how an agent should judge a screenshot rather
than merely capture one.

Verified against Playwright 1.62.1 and Maestro 2.6.0.

## Contents

- The two questions, and why they need different tools
- The rubric: judging a screenshot
- Aria snapshots as the default net
- Pixel diffs: the narrow case
- Two findings that should change your defaults
- Making screenshots deterministic
- Cross-OS baselines
- Accessibility
- Mobile
- Hosted services

## The two questions, and why they need different tools

**"Is this right?"** has no baseline. It's the development question, asked about work that was just
done, and the only tool that answers it is looking at the screen.

**"Is this still what we approved?"** is the regression question. A baseline diff answers it well
and answers nothing else.

⚠️ **An agent that just changed the UI and then runs a pixel diff has confused the two.** The diff
is guaranteed to fail, and its failure carries no information — of course it changed, that was the
task. Baselines are an artifact you **produce at the end**, once you've judged the result correct.
They are not a tool for evaluating fresh work.

So the loop is:

1. Get the app into the target state.
2. Apply the determinism measures below **even for a one-off look** — a half-loaded font or a
   spinner caught mid-rotation makes you judge a frame no user will ever see.
3. Capture, and **read the image back.** `browser_take_screenshot` via the Playwright MCP returns
   the image to the model; otherwise `Read` the saved PNG.
4. Also take `browser_snapshot` (the accessibility tree). It catches what vision is worst at — an
   icon-only button with no accessible name looks perfect and is unusable.
5. Judge against intent, using the rubric below.
6. **Only after judging it correct**, commit baselines.

⚠️ **Capturing without reading back is the failure this whole file exists to prevent.** It produces
confident reports about screens nobody looked at.

## The rubric: judging a screenshot

Vision is unreliable asked "does this look good?" and reliable asked a narrow question with a
stated expectation. So work down this list. The early gates are cheap and catch the most.

**Gate 0 — did I capture what I think I captured?** Right route, right auth state, right data? A
screenshot of a login wall, an empty state, an error boundary, or a stale cached page is the most
common way an agent "verifies" work it never saw. **If the screen doesn't contain the thing that
was built, stop** — every gate below is void.

**Gate 1 — did it render at all?** Content, or a blank region where a component should be? Check
`browser_console_messages` alongside the image; a React error boundary often renders as tasteful
empty space.

**Gate 2 — clipping and overflow.** Text cut mid-glyph, an ellipsis where the full string should
fit, content escaping its container, a horizontal scrollbar that shouldn't exist. Assert it rather
than only eyeballing:

```js
await expect
  .poll(() =>
    page.evaluate(
      () =>
        document.documentElement.scrollWidth <=
        document.documentElement.clientWidth,
    ),
  )
  .toBe(true);
```

**Gate 3 — overlap and z-order.** Elements stacked on each other, a modal behind its backdrop, a
dropdown clipped by an ancestor's `overflow: hidden`, a sticky header covering content. Vision is
genuinely good at this one.

**Gate 4 — alignment and spacing rhythm.** Are related elements on a shared grid? Is spacing equal
between sibling items? Ask specifically — "are these three cards the same height and are their gaps
equal" — not "is the spacing good."

**Gate 5 — hierarchy reads correctly.** Squint. Does your eye land on the primary action first? Are
two things competing to be primary? If everything is emphasized, nothing is.

**Gate 6 — states beyond the happy path.** The screenshot shows one state. Capture the others the
change touched: loading, empty, error, and long-content (a 60-character name, a 200-item list).
Most layout bugs live in states nobody navigated to.

**Gate 7 — the second viewport.** Re-capture at 320–375px and read it back. Responsive breakage is
invisible at 1280 and is the most common real defect in agent-built UI.

**Gate 8 — the second theme.** If dark mode exists, capture both. Hardcoded `#fff` and untokenized
`color` values surface immediately and are invisible in the theme you developed in.

**Gate 9 — focus and keyboard.** Press `Tab`, capture, look. A focus ring killed by `outline: none`
passes every DOM check — and every pixel baseline you generate afterward, because the baseline
captures the broken state as correct.

**Gate 10 — compare against the intent, not the previous screenshot.** State in words what was
asked for, then check the image against that sentence. "Add a secondary action next to Save" → is
there a second button, is it visually secondary rather than competing, is it placed per platform
convention? This is the gate that distinguishes judging from diffing, and the one an agent skips
once it has convinced itself the work is done.

## Aria snapshots as the default net

**DEFAULT: `toMatchAriaSnapshot` is the standing regression net. Pixel diffs go on a short list of
deliberately chosen surfaces.**

The filenames make the argument on their own. A screenshot baseline is written as
`shot-1-desktop-chrome-darwin.png` — carrying project name **and platform**. An aria snapshot is
written as `aria-1.aria.yml` — carrying **neither**. One file serves every browser and every OS.

Aria snapshots have no antialiasing, no font, no GPU and no OS in their input, so their flake rate
is structurally zero. And updating one produces a reviewable text diff, where updating a PNG
produces a binary blob no reviewer will open. The output is genuinely legible:

```yaml
- heading "Dashboard" [level=1]
- navigation "Main":
    - link "Alpha":
        - /url: /a
- button "Save"
- textbox "Search": q
```

They catch: accessible names, roles regressing (a `button` becoming a `div`), heading levels, list
structure, controls losing labels, URLs, state attributes (`checked`/`disabled`/`expanded`), and
elements silently vanishing.

Partial matching is the default — omit a name or attribute and it matches anything. Tighten with
`/children: equal` or `deep-equal`. Handle dynamic text with regex: `- heading /Issues \d+/`.

## Pixel diffs: the narrow case

Pixel diffs catch what nothing else can: spacing, alignment, color, typography, z-order, overflow,
and **elements rendered but invisible**.

They earn their place on design-system component galleries, print and PDF output, charts and canvas
and maps where the DOM says nothing, marketing pages whose value is layout, and email templates.

Note the shape of that list: **components and static pages, not application flows.** If you are
pixel-diffing a logged-in dashboard, you have almost certainly picked the wrong tool.

The failure mode of a pixel suite is not false negatives, it's abandonment — every flake spends
trust, and the instinctive recovery move is the one that makes it blind. Which brings us to:

## Two findings that should change your defaults

These were established experimentally, not read off a blog.

⚠️ **Finding A — aria snapshots are blind to total visual collapse.** With the DOM held identical
and only CSS broken (white text on white, `h1` moved to `left:-9999px`, nav and button stacked at
`top:0;left:0`, button at `opacity:.02`), **`toMatchAriaSnapshot` passed.** Every element was
invisible, off-screen, or overlapping. `toHaveScreenshot` failed. That is the honest boundary:
aria snapshots verify semantics, not that anything is on screen. It is also Gate 1's justification.

⚠️ **Finding B — `maxDiffPixelRatio` silently disables the check.** That same catastrophic collapse
registered as **3,351 pixels — a ratio of 0.01** of the image. So `maxDiffPixelRatio: 0.02`, the
value blog posts routinely recommend to stop flake, **passes a completely broken page.**

The mechanism: a ratio budget is a fraction of the whole viewport, and a viewport is mostly empty
background, so any component-scale regression sits far below a "reasonable" ratio.

**Rule: use `maxDiffPixels` (a count), never `maxDiffPixelRatio`.** Keep it between 0 and 100. A
ratio is only defensible on a tightly `clip`ped element screenshot where the element fills the
frame.

### While you're in the options

`threshold` (default `0.2`) and `maxDiffPixels` are constantly confused, and they compose.
`threshold` is the per-pixel color-distance tolerance — the antialiasing knob. `maxDiffPixels` is
the budget of pixels that cleared that bar. Loosen `threshold` for font antialiasing noise; for a
known dynamic region, **mask it** rather than loosening either.

**Do not pass `animations`, `caret`, or `scale`.** They already default to `"disabled"`, `"hide"`,
and `"css"`. Snippets that set all three are a reliable tell that the author copied without reading
the API.

## Making screenshots deterministic

In descending order of damage:

**The scrollbar gutter — the cause nobody names.** macOS uses overlay scrollbars, so a scrollable
page reserves **no** gutter and `clientWidth` equals `innerWidth`. Linux and Windows Chromium render
a classic ~15px gutter, shifting **every centered or right-aligned element by 7–15px**. A macOS
baseline therefore fails on Linux across the entire page — and it reads as "font rendering
differences" to anyone who doesn't measure it. This is why the fix is to generate baselines in the
container, not to raise the threshold.

**Fonts still loading.** Wait for the condition, never sleep:

```js
await page.evaluate(() => document.fonts.ready);
```

Self-host fonts. A Google Fonts request makes the visual suite depend on network latency.

**Time and relative timestamps.** Freeze the clock before navigating:

```js
await page.clock.setFixedTime(new Date("2026-01-15T09:41:00Z"));
```

⚠️ Use `setFixedTime`, not `install`. `install()` sets a start time and **the clock keeps ticking**
— enough that an assertion on an exact timestamp fails by the milliseconds the page took to load.
Reach for `install()` plus `fastForward()` only when you deliberately want to skip ahead.

Pin `timezoneId` and `locale` in config, or a date renders differently on a machine in another zone.

**Remote images and avatars** — a network dependency inside your assertion:

```js
await page.route("**/*.{png,jpg,jpeg,webp,gif}", (r) =>
  r.fulfill({ path: "tests/fixtures/placeholder.png" }),
);
```

**Video and third-party embeds** — block at the network layer (`page.route(url, r => r.abort())`)
rather than masking. Faster, and it removes a flake source rather than hiding it.

**A shared stylesheet** wires most of this once:

```css
/* tests/screenshot.css */
*,
*::before,
*::after {
  animation: none !important;
  transition: none !important;
}
html {
  scrollbar-width: none !important;
}
::-webkit-scrollbar {
  display: none !important;
}
[data-testid="timestamp"] {
  visibility: hidden !important;
}
```

Prefer `visibility: hidden` over `display: none` for dynamic text — hiding preserves the box, so
surrounding layout stays identical and you keep the ability to detect layout regressions around it.

⚠️ **Don't mask your way around unstable data.** A mask hides that region from the diff
permanently, including real regressions inside it.

## Cross-OS baselines

**DEFAULT: never generate baselines locally. Generate them in the container CI would use.**

```bash
docker run --rm --ipc=host -v "$(pwd)":/work -w /work \
  mcr.microsoft.com/playwright:v1.62.0-noble \
  npx playwright test --update-snapshots
```

`--ipc=host` is required — without it Chromium exhausts its shared-memory segment and crashes. Pin
the tag to your installed Playwright version; a mismatch means Playwright cannot locate the browser
executables at all.

**Alternative, and legitimate here:** keep `{platform}` in `snapshotPathTemplate` and simply never
run the visual project on Linux. For a solo operator with no CI visual gate this is cheaper than
the Docker round-trip, and it's what the better real-world configs do.

### The `-u` rule

⚠️ **Never run `-u` to turn a red suite green.** Bare `-u` uses the `'changed'` preset and
overwrites every mismatched baseline — converting a real regression into a committed one, silently,
in a binary file nobody will review.

It is permitted only when you have read **both** the old and the new image and can state in prose
what changed and why it was intended.

**Generating a baseline is an act of approval.** Gate 9 shows why: a baseline made from an unjudged
screen permanently encodes the bug as the expected result, and every future run confirms it.

## Accessibility

`@axe-core/playwright` — run it in the same test, on the same page state, as the visual check.

```js
import AxeBuilder from "@axe-core/playwright";

const results = await new AxeBuilder({ page })
  .withTags(["wcag2a", "wcag2aa", "wcag21a", "wcag21aa"])
  .analyze();
expect(results.violations).toEqual([]);
```

⚠️ **A green axe run must never be reported as "accessible."** axe-core ships ~105 rules, of which
~64 map to WCAG A/AA — against WCAG 2.2's 55 A/AA success criteria that touches roughly a third,
and within each touched criterion only the machine-decidable subset. The widely-cited
automated-only coverage figure is ~57%. **The correct claim is "no automated violations
detected."** Use those words.

`.disableRules([...])` should be rare and commented — it's the accessibility equivalent of raising
a pixel threshold.

**Four checks that require rendering, which axe cannot do from the DOM:**

- **Reflow (1.4.10)** — set `viewport: { width: 320, height: 512 }`, capture, read it back, and
  assert `scrollWidth <= clientWidth`.
- **Resize text (1.4.4)** — 200% zoom means **halving the viewport width**. Do _not_ use
  `deviceScaleFactor`; it changes device pixel ratio and does not affect CSS layout at all.
- **Forced colors** — `use: { forcedColors: 'active' }`. Hardcoded backgrounds and
  `background-image`-only icons vanish entirely, and this is invisible to both axe and a normal
  screenshot.
- **Focus visibility (2.4.7)** — Gate 9.

Also worth pinning where relevant: `reducedMotion: 'reduce'`, `colorScheme`, `contrast: 'more'`.

## Mobile

Maestro's `assertScreenshot` is deterministic and non-AI — the right default:

```yaml
- assertScreenshot:
    path: screen.png
    cropOn:
      id: banner
    thresholdPercentage: 99
```

**`thresholdPercentage` defaults to 95**, which is loose in exactly the way Finding B describes.
**Use 99 paired with `cropOn`**, so the compared region is mostly the component under test rather
than mostly background. Sharp edge: if the value interpolates to a non-number (an unset variable
becoming an empty string) the assertion **fails** rather than falling back to the default.

Maestro also ships `assertNoDefectsWithAI` and `assertWithAI`. Both are experimental, and
`assertNoDefectsWithAI` defaults to `optional: true`, so a failure won't break anything unless you
set `optional: false`. Treat them as a development smoke aid, never a gate.

**Pin the simulator's chrome**, or every full-screen reference eventually fails on the clock:

```bash
xcrun simctl status_bar <device> override \
  --time "9:41" --dataNetwork wifi --wifiMode active --wifiBars 3 \
  --cellularMode active --cellularBars 4 --batteryState charged --batteryLevel 100
```

Pin the exact simulator model and OS version too. And per the memory rules: **one simulator at a
time** (`xcrun simctl shutdown all` first), never alongside an emulator and a Docker stack.

## Hosted services

**DEFAULT: none.** Committed aria snapshots plus built-in `toHaveScreenshot` on a handful of
surfaces costs nothing, adds no vendor, and keeps baselines reviewable in git. Hosted services
solve a problem a solo operator doesn't have — reconciling baselines across many contributors and
parallel CI shards, and giving a review UI to people who aren't you.

**WHEN-TO-DEVIATE: Argos, and only Argos.** Genuinely Playwright-native (a reporter plus an
`argosScreenshot` helper, no Storybook), free tier 5,000 screenshots/month with unlimited seats and
projects — likely enough for an entire agency practice. Reach for it when a client's design team
needs to approve visual changes, when the deliverable is a design system, or when cross-browser
rendering is contractually in scope.

The rest, checked and rejected: **Chromatic's** Playwright path still requires Storybook, so you
pay Storybook-shaped prices ($179/mo starter) for non-Storybook value. **Percy** has no self-serve
paid pricing — every tier is "contact sales." **Applitools** starts at $667/month. **Vizzly** is
still 0.x. **Lost Pixel was archived 2026-04-22** and the team went to Figma, which is why the
self-hostable column is now empty. **BackstopJS's** last release was 2024-09-07.

For React Native there is **no good self-serve hosted option in 2026** — a genuine gap. Chromatic's
RN support is waitlist-gated early access, and `react-native-owl` is dead despite a README claiming
otherwise (last publish 2025-01-14, 52 downloads/week). The honest answer is Maestro
`assertScreenshot` against committed references, plus reading screenshots back with vision.
