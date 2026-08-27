# React Native performance

Verified 2026-08-26 against RN 0.87.1, Expo SDK 57 (RN 0.86), FlashList 2.3.2, Reanimated 4.6.0,
expo-image 57.0.3.

⚠️ **Most RN performance folklore exists because people profiled a dev build**, "fixed" something,
and the dev build got faster. Read the measurement section before anything else.

## Contents

- Measure on a real device
- The removals that break existing advice
- Lists
- Startup
- The JS thread
- Images
- Storage
- Bundle
- What NOT to optimize

## Measure on a real device

⚠️ **RN's own profiling doc opens with an imperative: "Make sure that Development Mode is OFF!"** A
dev build has no Hermes bytecode precompilation, runs unminified, and pays for dev-only assertions.
**Any number from a dev build is fiction.**

**The tension, and the resolution.** React Native DevTools needs a Metro connection — a dev build.
So the tool that gives you a JS flame chart gives it to you on the build whose numbers are wrong.

⚠️ **RN 0.82 introduced a `debugOptimized` build type, and this is the single most actionable
finding here.** Measured: animations run at **~20 FPS in `debug`** versus **~60 FPS in
`debugOptimized`**. It keeps JS debugging while enabling C++ optimizations. **Profiling in plain
`debug` is the RN equivalent of benchmarking a Go binary built with `-N -l`.**

### Tier zero: the Performance Monitor overlay

Press `m` for the dev menu → Performance Monitor. It shows RAM, JS heap, view count, and **FPS for
the UI and JS threads separately**. Ten seconds of work, and **the UI-vs-JS split immediately tells
you which half of the problem you have.** Do this before opening any profiler.

It also routinely reveals that the "slow list" is a slow network call with no loading state — a UX
problem wearing a performance costume.

### Tier 1: JS flame chart via DevTools

1. Build **`debugOptimized`** and install on a **physical device**.
2. `npx expo start`, then press **`j`** to open React Native DevTools.
3. Performance panel → record → do the slow thing → stop.

The panel gives one unified timeline: JS execution, **React Performance tracks** (per-component
render detail), network events, and **custom User Timings**. Instrument the specific interaction so
it's findable rather than eyeballed — this is the highest-value trick in the panel and it's barely
documented:

```js
performance.mark("checkout:start");
await doTheSlowThing();
performance.measure("checkout", "checkout:start");
```

⚠️ **Expo caveat:** Expo apps get a separate "Expo Network" panel with **no Performance panel
integration**, so network events do not land in the unified timeline. That's a real gap for
answering "is this slow because of the request or the render" — use the User Timing marks to bridge
it.

### Tier 2: ground truth in a release build

Only this tier gives numbers you can put in a client report.

**Android** — run the app as profileable from Android Studio (release-flavored, so Hermes bytecode
and minification are real), Profiler → **Capture System Activities**, then read in Android Studio or
export to **Perfetto**. The threads nobody remembers:

- **`mqt_js`** — the JS thread
- **`mqt_native_modules`** — native module calls
- **UI thread** — measure/layout/draw
- **Render thread** — GL command generation

**The diagnosis rule:** smooth 60 FPS means all work completes inside 16ms frame boundaries. Blocks
in **`mqt_js`** spanning frame boundaries → a JS bottleneck. Blocks in **UI/Render** → a native
rendering bottleneck (too many views, image decode, shadows).

**iOS** — Xcode Instruments Time Profiler against a Release build. ⚠️ **Honest limitation: Hermes JS
work appears as C++ frames and is not symbolicated back to your JS function names.** For JS-level
attribution on iOS you're back to Tier 1; Instruments tells you which thread and which native
subsystem, not which component.

**Release stack traces need source maps.** Android's are on by default; **iOS's are off** — add
`export SOURCEMAP_FILE="$(pwd)/../main.jsbundle.map"` to the bundle build phase, and symbolicate
with the map from the **exact commit** that shipped.

## The removals that break existing advice

⚠️ **`InteractionManager` was REMOVED in RN 0.87.** It appears in an enormous amount of RN advice and
in existing client codebases. Since SDK 57 is on RN 0.86, there is **one SDK cycle** before this
breaks — worth grepping for now.

```js
InteractionManager.runAfterInteractions(() => work()); // DEAD in 0.87
requestIdleCallback(() => work()); // current
```

⚠️ **Flipper is long gone** — deprecated in 0.73, removed from core in **0.74**, roughly three years
ago. Any guide recommending it is stale enough to distrust wholesale. **Remote JS debugging was
removed in 0.79**, taking React Native Debugger with it.

⚠️ **The legacy architecture is removed, not deprecated.** 0.82 was the first release running
entirely on the New Architecture (`newArchEnabled=false` is silently ignored); 0.84 deleted the
legacy code. **If a client is stuck on ≤0.81 the migration path is fixed:** upgrade to 0.81, flip
New Arch on _there_ and verify, then jump to 0.82+. Do not cross both in one step.

**Be honest with clients about what the New Architecture buys.** For a typical CRUD app it is mostly
an internals change — there is no first-party old-vs-new benchmark, and the only published numbers
are Hermes V1's: **3.2–9% bundle load, 2.5–7.6% TTI**. Single digits. It _unblocks_ things; it
doesn't hand you a free 2×.

Also removed in 0.87: `Modal`'s `animated` prop, several `StatusBar` props, and ⚠️ **deep imports
into `react-native/Libraries/*` are now type errors** under the Strict TypeScript API. Many older
third-party libs do this; there's an escape hatch only through 0.88.

## Lists

⚠️ **FlatList typically outnumbers FlashList around 2:1 in practice — against the stated
standard.** The newest projects got it right; the older ones never migrated. Worst concentrations:
one project with 30 FlatLists, another with 19.

**DEFAULT: `@shopify/flash-list` v2 for any list that scrolls past one screen of non-trivial rows.**

⚠️ **v2 deprecated `estimatedItemSize`** — along with `estimatedListSize` and
`estimatedFirstItemOffset`. From the docs: _"FlashList does not ask for any estimates."_ **This
kills the most common piece of FlashList advice on the internet.** If you're migrating from v1,
deleting those props _is_ the migration.

New in v2: `masonry`, `maintainVisibleContentPosition` (on by default), and three hooks worth
knowing — **`useRecyclingState`** (state that resets on recycle, which fixes "the wrong item shows
expanded after scrolling"), `useLayoutState`, `useMappingHelper`.

**Three FlashList rules:**

- **`keyExtractor` matters** — the docs say it prevents glitches when scrolling **upwards**, which is
  exactly why people don't catch it in testing.
- **`getItemType`** when rows are heterogeneous; recycling only reuses like for like.
- ⚠️ **Remove explicit `key` props from inside your `renderItem` tree.** Counterintuitive — people add
  keys "to be safe" and break recycling.

**`FlatList` is fine** for bounded short lists — a settings screen, a 20-item picker. Swapping a
15-row settings list to FlashList is churn with migration risk and no measurable gain. **The symptom
that says switch now is blank cells during fast scroll**, which is `VirtualizedList` failing to
mount ahead of the viewport — structurally eliminated by recycling.

**If you must stay on FlatList:** `windowSize` defaults to 21 (the memory knob) · `getItemLayout` is
a major win but **only for uniform row heights** — a wrong one corrupts scroll position, which is
worse than the perf you were chasing · ⚠️ `removeClippedSubviews` defaults **true on Android, false
elsewhere** and can cause missing content especially on iOS, so leave it off.

**Why `renderItem` closures cause re-renders:** an inline arrow is a fresh reference every parent
render, so the row's memo comparison fails and every visible row re-renders.

```jsx
const renderItem = useCallback(({ item }) => <Row item={item} />, []);
```

⚠️ **`useCallback` and `React.memo` on the row — neither works alone.** And if the `useCallback` deps
include something unstable, you've written it for nothing. **Half-applied memoization is extremely
common and is pure overhead with zero benefit.**

## Startup

⚠️ **Hermes compiles to bytecode at build time — but only in a release build.** A dev build parses
and compiles JS at launch. **This is the largest single difference between what you test and what
users get.** Confirm the engine with `!!global.HermesInternal`.

⚠️ **`expo-updates` is the startup cost people forget.** `checkAutomatically` defaults to
**`ON_LOAD`** — a network round trip on **every single launch**, before your app renders.

**Recommendation: set `checkAutomatically: "NEVER"` and call `checkForUpdateAsync()` yourself after
first paint.** You still ship OTA updates; you stop paying for the check on the critical path. If
you keep automatic checks, set `fallbackToCacheTimeout: 0` so a slow network never holds the splash
screen.

**What dominates cold start**, in order (extrapolated from mechanics — no primary source quantifies
this, so treat it as a hypothesis to confirm per app): native init proportional to eagerly-loading
native modules → **JS bundle evaluation, dominated by module-level side effects in your import
graph rather than raw size** → the updates check → font and asset loading → first render.

**The cheapest honest measurement:** record a slow-motion video of cold launch on the target device
and count frames to first content. No tooling, no dev-build distortion, and it's the number the
client actually perceives.

## The JS thread

**Reanimated for anything gesture-driven or continuous.** JS-driven `Animated` computes on the JS
thread and pushes each frame, so any JS work — a re-render, a fetch resolving, JSON parsing — drops
frames. RN's docs note a complex re-render can take 200ms+ and drop ~12 frames. Reanimated runs the
animation as a worklet on the **UI thread**, so JS congestion doesn't touch it. That's a correctness
argument, not a micro-optimization.

⚠️ **Reanimated 4 requires the New Architecture** and split worklets into a separate package. The
migration gotchas: the Babel plugin moved to `react-native-worklets/plugin` (forgetting this gives
confusing "worklet not found" errors) · `runOnJS` → `scheduleOnRN`, `runOnUI` → `scheduleOnUI` ·
`withSpring` now takes `energyThreshold`, so **existing spring configs will feel different**.

On Expo, use the SDK-pinned versions (`npx expo install`) — manually bumping past the pin is how you
get native crashes.

⚠️ **"Native driver only works for transform and opacity" is now outdated.** RN 0.85 shipped a shared
animation backend that allows animating layout props with `useNativeDriver: true`. It's
**experimental** and needs opting into the experimental channel, and the release published **no
performance numbers** — so don't oversell it, but don't repeat the flat claim either.

**React Compiler on RN is still `@beta`** (unlike web, where it's stable). Enable via
`experiments.reactCompiler`. ⚠️ **It processes your application code only — not `node_modules`** — so
if your problem is a third-party component re-rendering, you still need `React.memo` at that
boundary.

**Two cheap wins:** ⚠️ **`console.log` is a real production bottleneck** per RN's own docs — strip it
with Terser's `drop_console`. And wrap an expensive tap handler in `requestAnimationFrame` so the
press feedback paints first — it makes nothing faster but converts "the app is frozen" into "the app
is working."

## Images

**DEFAULT: `expo-image`, unconditionally.**

⚠️ **`react-native-fast-image` is unmaintained** — latest release **2022-10-31**, nearly four years,
spanning the entire New Architecture transition. It's still recommended in live blog content.
Finding it in an inherited codebase is a migration item.

⚠️ **`recyclingKey` belongs in every FlashList row containing an image.** It resets the view before
loading a new source; without it, recycled rows briefly show the previous row's image. **This is the
cause of "wrong avatars flash while scrolling" and it's near-universally missed.**

**`placeholder` supports BlurHash and ThumbHash** — about 30 bytes stored alongside the image record,
and it makes a 400ms load feel instant. **Higher user-visible payoff than most real optimizations in
this file.**

**The Android OOM:** a decoded bitmap costs roughly `width × height × 4` bytes regardless of
compressed size. **A 4000×3000 photo is ~48MB decoded from a ~2MB JPEG.** Ten in a scrolling list
exceeds the heap on a mid-tier device. The disconnect between file size and memory cost is why this
surprises people. Keep `allowDownscaling` on, and **serve appropriately-sized images from the CDN**
rather than downscaling originals on device.

## Storage

**`react-native-mmkv` for key-value, `expo-sqlite` for anything relational.**

The "~30× faster than AsyncStorage" figure is **the library's own benchmark: reading a value 1,000
times on an iPhone 11 Pro.** A read-heavy microbenchmark on one device. Report it that way.

**The real win is architectural, not the multiplier.** AsyncStorage is async, so you cannot read
during render — which forces `useState` + `useEffect` + a loading flag + an extra render pass, and
produces the flash-of-empty-state on every launch. MMKV being synchronous deletes that entire class
of code. That generalizes; the 30× doesn't.

⚠️ **Storage is almost never the bottleneck.** A session token and some prefs is a handful of reads at
launch — migrating that to MMKV buys nothing measurable. It bites when you're persisting a large
cache and re-serializing on every write, or reading storage inside a row's render path. **If you're
persisting more than a few hundred KB of JSON on a hot path, the fix is SQLite, not a faster KV
store.** Use MMKV in new projects for the ergonomics; **don't sell a client a storage migration as a
performance engagement.**

## Bundle

```bash
EXPO_ATLAS=true npx expo start --no-dev   # --no-dev matters; dev bundles misrepresent shape
npx expo-atlas .expo/atlas.jsonl
```

Tree-shaking is **enabled by default in SDK 54+**. ⚠️ **ESM only** — `require`/`module.exports`
cannot be tree-shaken, and a large fraction of the RN ecosystem still ships CommonJS, which is why
enabling it often does less than expected. It is **not** a substitute for not importing the thing.

⚠️ **Bundle size is a second-order concern on mobile, and you should say so.** It ships inside the
binary — there's no per-visit download, and Hermes bytecode is loaded rather than parsed. **A 6MB
bundle where nothing runs at import time starts faster than a 2MB bundle with three libraries
initializing eagerly.** Use Atlas to find _surprises_ — a duplicated dependency at two versions, an
entire icon library, a locale set — not to chase a number.

## What NOT to optimize

1. ⚠️ **Don't profile a dev build and report the numbers.** It's ~3× slower before you change
   anything, and this is the origin of most RN perf folklore.
2. **Don't install Flipper.** Removed from core three years ago.
3. **Don't reach for `InteractionManager`.** Removed in 0.87.
4. **Don't tune `estimatedItemSize`.** FlashList v2 deprecated it; you'd be tuning a prop that does
   nothing.
5. **Don't repeat "native driver only works for transform and opacity."**
6. **Don't migrate a 15-item settings list to FlashList.**
7. **Don't half-apply memoization.** `useCallback` without `React.memo` on the child does nothing;
   `React.memo` with an unstable prop does nothing.
8. **Don't bill an AsyncStorage → MMKV migration as a performance fix** unless storage showed up in a
   trace.
9. **Don't chase bundle size.** Chase import-time side effects.
10. **Don't optimize before checking the Performance Monitor overlay.** Ten seconds, and the UI-vs-JS
    FPS split tells you which half to look at.
11. **Don't optimize what the user doesn't perceive — and do optimize what they do.** A blurhash
    placeholder and a `requestAnimationFrame` around a tap handler make nothing faster and both beat
    most real optimizations on perceived quality per hour spent. That's a legitimate strategy, not a
    cheat.
