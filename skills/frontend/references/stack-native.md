# Stack: React Native / Expo

Verified 2026-08-26 against the npm registry and Expo docs. Expo SDK 57 / RN 0.86.3 /
React 19.2.3 is current.

## Contents

- The operating rule
- Baseline
- Styling
- Component libraries
- Category picks
- Making it look native
- Testing and verification
- Verdict on the existing standards
- The un-learn list

## The operating rule

**`npm latest` is not what SDK 57 installs. Always `npx expo install`, never `npm install`,
for anything with native code.** The gap is real and breaks builds:

| Package                            | npm latest     | SDK 57 pin                     |
| ---------------------------------- | -------------- | ------------------------------ |
| react-native                       | 0.87.1         | **0.86.3**                     |
| react-native-gesture-handler       | 3.2.1          | **~2.32.0**                    |
| react-native-reanimated / worklets | 4.6.0 / 0.12.1 | **4.5.1 / 0.10.1**             |
| @shopify/react-native-skia         | —              | **2.6.2** (exact, not a caret) |

Reanimated 4.6 peer-requires worklets 0.12.x, so floating one alone breaks. FlashList is the
one safe exception — v2 has no native code at all.

**Expo Go is a prototyping toy for this stack.** Maps, VisionCamera, keyboard-controller,
MMKV, Unistyles, and Skia all need a dev build, and push notifications now _throw_ in Expo Go.
Wire EAS dev builds into sprint 1 of every engagement.

## Baseline

**Expo SDK 57 / RN 0.86.3.** New app:
`npx create-expo-app@latest --template default@sdk-57`. The template ships `src/app/`,
`@/*` → `./src/*`, typed routes, React Compiler on, and an `AGENTS.md`.

**New Architecture is not a choice.** RN 0.82 removed the bridge and Expo SDK 55 **deleted**
the legacy architecture; `newArchEnabled` is gone. Any client app on SDK ≤54 is on a dead
branch — migration is the first line item of an engagement, not optional modernization.

**Expo Router is SDK-versioned** (`expo-router@57.x`, not "v7"). SDK 56 **decoupled it from
React Navigation entirely** — it vendors its own fork and has zero `@react-navigation/*`
deps, so pinning those now does nothing. Import from `expo-router/react-navigation`.
Codemod: `npx expo-codemod sdk-56-expo-router-react-navigation-replace <src>`.

## Styling

**Default: NativeWind v4.2.6 for client work. Do not ship v5 to a client yet.**

State the tension honestly: Expo's own `expo-tailwind-setup` skill recommends NativeWind v5
preview and pins a _nightly_ build, and NativeWind's homepage leads with v5. But v5 has sat
at preview since May 2026, and 4.2.6 is what has shipped real apps. "Expo's docs say preview"
is not a defense when a client build breaks.

Why NativeWind at all: the team already writes Tailwind on web. One mental model across both
platforms beats the marginal runtime win, and it makes the web↔native component port cheap.

**Deviate when:**

- **Unistyles** is genuinely the perf pick — a C++/Nitro core that updates the ShadowTree
  without React re-renders. Costs you Expo Go (Nitro needs a dev build). Pick it when styling
  perf is a _measured_ problem, not by default.
- **Uniwind** is the interesting 2026 entrant: Tailwind v4 syntax on the Unistyles engine,
  build-time style computation, and `react-native-reusables` already supports it. ⚠️ **Its
  Pro tier is a paid commercial license** — decide before it's in three client repos.
- **Plain `StyleSheet`** is Expo's own house style, and their `expo-native-ui` skill says
  flatly that Tailwind isn't supported there. If a project leans on `@expo/ui`, Tailwind buys
  little, because you're styling via SwiftUI/Compose modifiers rather than class names.
- **Tamagui** only if you want its optimizing compiler and full web parity, and accept an
  all-in framework. Too much surface area and upgrade churn to be an agency default.

## Component libraries

**Default: `@expo/ui` — real SwiftUI on iOS, real Jetpack Compose on Android.** Stable since
SDK 56, and the universal layer works in Expo Go. This is the biggest change since the
existing standards were written. Expo's guidance is now emphatic: check `expo-ui` first.

Three layers, stop at the first that works:

1. `@expo/ui` root — universal, 18 components, one tree for iOS/Android/web
2. `@expo/ui/swift-ui` (44) or `/jetpack-compose` (49) — platform-specific
3. RN built-ins

Everything wraps in `Host`. **`@expo/ui/community/*` is the cheapest native-feel PR
available**: drop-in replacements for `@gorhom/bottom-sheet`, datetimepicker, menu,
pager-view, picker, segmented-control, slider. Change the import, delete a dependency.

Two gotchas: `/swift-ui` and `/jetpack-compose` are platform-exclusive and **crash** if
imported on the wrong platform — isolate in `.ios.tsx` / `.android.tsx` under `components/`
(Expo Router doesn't support platform extensions on route files). And `@expo/ui`'s `List` is
**not virtualized** — it's the iOS Settings-screen look for short fixed lists; use FlashList
for feeds.

**The rest, ranked by whether they give a non-templated _native_ result:**

- **react-native-reusables** — shadcn-for-RN, copy-in components on NativeWind or Uniwind.
  Good when you want to own the code and match a web shadcn system. It looks like shadcn:
  a designed look, but a recognizable one.
- **gluestack-ui v5** — copy-paste components on NativeWind. Alive and active. Same caveat.
- **react-native-paper** — alive but **JS-drawn Material**, always trailing the spec, and it
  will never be Material 3 Expressive. Only if you accept "Material everywhere," on iOS too.
- **NativeBase is npm-deprecated.** Delete on sight.

Honest summary: **nothing except `@expo/ui` produces a genuinely native-feeling result**,
because everything else draws an approximation in JS. The others give _consistency_, which is
a different goal.

## Category picks

| Job            | Default                                         | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Lists          | **FlashList v2**                                | ⚠️ v2 **removed `estimatedItemSize`** (now a no-op), is New-Arch-only and pure JS, and defaults `maintainVisibleContentPosition` **on** — so reordering `data` makes rows jump. **Deviate to Legend List for chat**: `alignItemsAtEnd` + `maintainScrollAtEnd` give bottom-aligned chat without the `inverted` hack. Its `recycleItems` defaults false, so benchmarks that don't set it are meaningless.                                                                                     |
| Animation      | **Reanimated 4.5.1 + `react-native-worklets`**  | ⚠️ **The Babel plugin moved to `react-native-worklets/plugin`** — every inherited config has the old path and it fails at _runtime_, not build time. `runOnJS`→`scheduleOnRN`, `useAnimatedGestureHandler` removed, `withSpring` duration is now perceptual. **Reanimated's CSS animations are stable** — rule: nameable start and end state → CSS props; value comes from a finger or scroll → worklet. **Moti is abandoned** (depends on framer-motion 6, breaks React 19).                |
| Gestures       | **Stay on SDK 57's 2.32**                       | RNGH 3.x moved to a hook API and is React Compiler-compatible — adopt on new builds only. 3.0 removed `gestureHandlerRootHOC`, which bites inherited codebases.                                                                                                                                                                                                                                                                                                                              |
| Bottom sheets  | **`presentation: 'formSheet'` via Expo Router** | A real `UISheetPresentationController` / Material `BottomSheetBehavior`. Zero new deps, deep-linkable, correct rubber-banding. `sheetAllowedDetents` (**Android caps at 3**), `sheetGrabberVisible`. ⚠️ `@gorhom/bottom-sheet` is going stale (unchanged since May, `v6` branch reset) — not deprecated, but stop reaching for it first. For a sheet that isn't a route: `@lodev09/react-native-true-sheet`.                                                                                 |
| Canvas / 2D    | **Skia, pinned exactly 2.6.2**                  | The Reanimated-bridge pattern is dead — Skia 2.x peer-depends on Reanimated ≥4, so pass shared values straight in and use `usePathValue`/`useClock`. Any tutorial bridging via `useDerivedValue` is pre-2.0. Web costs 2.9 MB of WASM. Static icons → `react-native-svg`.                                                                                                                                                                                                                    |
| Charts         | **victory-native (XL)**                         | The "Victory is unmaintained" belief is wrong — it shipped a major in Aug 2026 under Nearform. Skia-rendered, so 60fps scrubbing. ⚠️ **v42 needs Skia ≥2.6.0**; on SDK 56 stay on 41.x. Deviate to `react-native-gifted-charts` if there's no Skia in the project. SVG charts visibly jank past ~500 points on scrub.                                                                                                                                                                        |
| Forms          | **react-hook-form + zod**                       | ⚠️ **Kill the usual justification: RHF's "uncontrolled inputs are faster" argument does not apply to RN.** `register()` is DOM-ref-based, so `Controller` is mandatory for every `TextInput` and there are no uncontrolled inputs. It's a DX and ecosystem call, not a perf one.                                                                                                                                                                                                             |
| Chat           | **`@kesha-antonov/react-native-chat`**          | ⚠️ **`react-native-gifted-chat` is npm-deprecated** — the registry itself points here. Price in the bus factor (one maintainer). Chat _is_ the product → `stream-chat-expo`, with pricing in the SOW. Two screens and you own the backend → roll it on Legend List.                                                                                                                                                                                                                          |
| Images         | **`expo-image`**                                | `react-native-fast-image` has been dead since 2022 and doesn't declare React 19 — "use FastImage for caching" is four years stale. ⚠️ **The one prop that matters: `recyclingKey={item.id}`** — without it, recycled cells show the previous row's image until the new one decodes, which is a large share of perceived list jank. Set `cachePolicy="memory-disk"`.                                                                                                                          |
| Video / audio  | **`expo-video` + `expo-audio`**                 | **`expo-av` was removed in SDK 55**, not deprecated. ⚠️ Video caching does not work with HLS on iOS — if the client CDN is HLS there is no iOS offline cache. Design around it.                                                                                                                                                                                                                                                                                                              |
| Maps           | **`react-native-maps`**                         | Both common beliefs are wrong in opposite directions: it is _not_ unmaintained (Fabric-supported, releasing in 2026), and **`expo-maps` is still alpha in SDK 57** with breaking-change warnings. Expect expo-maps stable in SDK 58. None of them work in Expo Go.                                                                                                                                                                                                                           |
| Camera         | **`expo-camera`**                               | For most "scan a QR" tickets, `launchScanner()` + `onModernBarcodeScanned()` is the whole feature. Deviate to VisionCamera for realtime ML on frames — but v5 is a rewrite, not a bump (Nitro-based, Formats API replaced, `takePhoto()` moved).                                                                                                                                                                                                                                             |
| Haptics        | **`expo-haptics`**                              | ⚠️ **`performAndroidHapticsAsync()` is what everyone misses.** On Android, `impactAsync` is simulated with the raw Vibrator — a dumb buzz. The `AndroidHaptics` constants map to real `HapticFeedbackConstants` and respect system settings. Mapping everything to `impactAsync` is why Android haptics feel wrong in most codebases. iOS Taptic silently does nothing in Low Power Mode **or while the camera is active** — never make haptics the only success signal on a scanner screen. |
| Keyboard       | **`react-native-keyboard-controller`**          | Put it in the template. Core `KeyboardAvoidingView` is an iOS-shaped API built on an event Android doesn't have, and it **breaks under now-mandatory edge-to-edge**. `KeyboardAwareScrollView` and `KeyboardToolbar` delete the most code. `blurOnSubmit` → `submitBehavior`.                                                                                                                                                                                                                |
| Safe area      | **`react-native-safe-area-context`**            | **RN core's `SafeAreaView` is formally deprecated.** Edge-to-edge is over as a topic — the config keys were removed and Android 16 can't opt out. **Do not add `react-native-edge-to-edge` on Expo.** Apply insets as padding on the scrolling container, never margin on a wrapper.                                                                                                                                                                                                         |
| Storage        | **`react-native-mmkv`**                         | Still right, but it is **now Nitro-based**, so it requires a dev build.                                                                                                                                                                                                                                                                                                                                                                                                                      |
| OTA            | **`runtimeVersion: { policy: "fingerprint" }`** | ⚠️ The `appVersion` default is actively wrong: it doesn't move when you add a native dep, so you ship JS referencing a missing native module and brick the binary. **EAS MAU counts users who download ≥1 update**, so a chatty release cadence inflates the bill — batch fixes.                                                                                                                                                                                                             |
| Splash / icons | `expo-splash-screen` plugin                     | The top-level `splash` key is gone. **Android 12+ forces the circular-mask splash — full-bleed splash art is dead on Android, stop selling it.**                                                                                                                                                                                                                                                                                                                                             |

## Making it look native

**iOS 26 Liquid Glass: you are already opted in, and it's linkage-driven, not code-driven.**
EAS Build defaults SDK 57 to Xcode 26, and compiling against the iOS 26 SDK makes system
chrome adopt glass automatically. Every EAS-built SDK 54+ app is already Liquid Glass on iOS
26 devices. Opting out is an Info.plist key that **Apple removes in iOS 27**. Don't opt out;
design for glass.

Free wins with no code: native stack headers, Native Tabs, and form sheets all adopt glass.
On iOS 26, **drop `headerBlurEffect` and use `scrollEdgeEffects`** — using both causes
overlapping effects. The iOS 26 tab-bar tell is `minimizeBehavior: 'onScrollDown'`.

Custom glass surfaces use **`expo-glass-effect`** (`GlassView`, `glassEffectStyle`,
`isInteractive`), which works in Expo Go. ⚠️ Two gotchas that will bite: **`opacity: 0` on the
view or any ancestor kills the effect entirely** — never fade glass with opacity — and gate
rendering on `isGlassEffectAPIAvailable()`, because some iOS 26 betas lack the API and
**crash**. For accessibility, check `AccessibilityInfo.isReduceTransparencyEnabled()` and
render a solid surface.

For glass that **morphs and blends between elements**, only `@expo/ui/swift-ui` works — it
exposes the real `.glassEffect()` modifier plus `glassEffectId` and `GlassEffectContainer`.
`expo-glass-effect` cannot do that. Glass buttons are one line:
`buttonStyle('glass' | 'glassProminent')`.

**The tells, and their fixes:**

1. **JS navigation transitions.** `expo-router`'s `Stack` _is_ the native stack in SDK 57.
   ⚠️ A custom `header: () => <MyHeader/>` drops the native header **and takes the iOS pop
   gesture with it** — use `headerTitle` / `headerRight` / `Stack.Toolbar`.
2. **Scroll physics.** The biggest miss is **`contentInsetAdjustmentBehavior="automatic"`** —
   RN defaults to `'never'` while UIKit's own default is `'automatic'`, which is the root
   cause of content sitting under large titles, search bars, and tab bars. `bounces={false}`
   is the number-one "this is a webview" tell; `overScrollMode="never"` deletes the Android
   stretch.
3. **Fonts.** Don't set `fontFamily` at all — you get SF Pro and Roboto free. No `'System'`,
   no `-apple-system` (that's CSS). Variable fonts don't work: `fontVariationSettings` doesn't
   exist in RN 0.86. `dynamicTypeRamp` on `Text` is badly underused and is what makes iOS
   Dynamic Type look _right_ rather than just bigger. ⚠️ **`Text.defaultProps.allowFontScaling
= false` is dead under React 19** — a global opt-out silently stopped applying. Ship an
   `<AppText>` wrapper with `maxFontSizeMultiplier`.
4. **Colors.** Prefer platform semantic colors over maintaining light/dark hex tables —
   `PlatformColor`, and on Android 12+ the wallpaper-derived Material You palette via
   `useMaterialColors()`. Expo's own skill documents a `Color` API from `expo-router` wrapping
   this; confirm it exists in the installed version before relying on it. Centralize in
   `theme/colors.ts` with a web fallback.
5. **One design on both platforms.** Use `process.env.EXPO_OS` over `Platform.OS` — Metro
   replaces it with a string literal and **drops the dead branch at build time**. Divergences
   worth honoring: destructive choice → `ActionSheetIOS` vs M3 dialog; date entry → wheel vs
   **calendar dialog (M3 has no wheel)**; press feedback → tint dim vs ripple; primary action
   → toolbar button vs FAB.
6. **Press feedback.** The highest-leverage single line in this file:
   **`unstable_pressDelay={100}` on any pressable inside a scroll view.** UIKit delays
   highlight so a touch that becomes a scroll never lights up; RN's `delayPressIn` defaults to
   `0`, so every scroll flash-highlights rows. Use `android_ripple` with `foreground: true`.
   `TouchableOpacity` is always wrong for an Android list row.
7. **Large titles.** The option is **`headerLargeTitleEnabled`** — `headerLargeTitle` is
   deprecated and is what every tutorial still shows. Collapse needs the screen's first
   descendant scrollable to be the real content scroller, `contentInsetAdjustmentBehavior`
   set, and **no `SafeAreaView` or manual top padding above the scroller** (the usual breaker).
8. **Settings screens.** Hand-rolled grouped `View`s with borders are a top-tier tell.
   `@expo/ui/swift-ui` `List` + `Section` + `Form` renders real `UITableView` chrome.
9. **Icons.** `expo-image` with `source="sf:star.fill"` is Expo's current recommendation.
   `@expo/vector-icons` was deprecated in SDK 56 → `@react-native-vector-icons/*`.
10. **Native Tabs** (`expo-router/unstable-native-tabs`) — real `UITabBarController` /
    Material `BottomNavigationView`. Still labeled alpha, but **ship it**: `unstable_` is
    scarier than the reality and it is the single biggest native-feel win available. Max 5
    tabs on Android.
11. **Android Material 3 Expressive** comes from `@expo/ui/jetpack-compose` — actual Compose,
    so you get `LoadingIndicator` and the expressive components. **Predictive back is still
    not shippable**; keep it false and re-evaluate at rn-screens 5.0.

## Testing and verification

**E2E: Maestro**, plus the `maestro` job type on EAS Workflows. It is the only E2E path Expo
documents — their docs contain zero occurrences of "detox". **Detox is Expo-orphaned**: its
README caps support at RN 0.84 (0.86 is unsupported) and its Expo config plugin was deleted
in 2025. Keep it only where a working suite exists on RN ≤0.84 and the client isn't upgrading.
Maestro is free locally; Cloud is billed per device with no free tier. Pin `maestro_version`.

**Unit/component: `jest-expo` + Jest 29 (pin it) + `@testing-library/react-native` 13.x.**
Two sharp gotchas: `jest` is not in `bundledNativeModules.json`, so `npx expo install jest`
pulls **Jest 30** — pin `^29`. And **RNTL 14 breaks `expo-router`'s `renderRouter()`**, which
is synchronous; under v14 queries land on a Promise. **Stay on RNTL 13.x if you use
`expo-router/testing-library`.**

**Visual verification** — what an agent can actually look at:

```bash
xcrun simctl io booted screenshot /abs/path/shot.png   # '-' does NOT pipe to stdout
xcrun simctl ui booted appearance dark
xcrun simctl ui booted content_size accessibility-extra-large   # Dynamic Type stress
adb exec-out screencap -p > /abs/shot.png
```

`agent-device` (Callstack, MIT) drives a local simulator and exposes an **accessibility tree**,
so the agent reads structure instead of burning context on pixels. **Maestro's built-in
`assertScreenshot` is deterministic, non-AI, and underrated.** ⚠️ Maestro's _AI_ commands
default `optional: true`, so a failed AI assertion does **not** fail the build unless you set
it false. `react-native-owl` is dead.

Note: the `eas-simulator` skill is not about your local simulator — it starts a **remote,
billed** sim on EAS infrastructure.

**Static:** `expo/tsconfig.base` does **not** set `strict` — the template does, migrated
projects probably don't, so check. SDK 57 pins TypeScript ~6.0; don't jump to 7.
`npx expo lint` only covers `src`, `app`, and `components` by default.

## Verdict on the existing standards

| Standard                        | 2026 verdict                                                                                                                                          |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| FlashList over FlatList         | **Still right** — but v2 removed `estimatedItemSize`, is New-Arch-only, and defaults `maintainVisibleContentPosition` on. Add "Legend List for chat." |
| react-native-mmkv               | **Still right** — but now Nitro-based, so a dev build is required.                                                                                    |
| TanStack Query for server state | **Still right.**                                                                                                                                      |
| Sentry for errors               | **Still right.**                                                                                                                                      |
| expo-push-notifications         | **Needs a caveat** — push now throws in Expo Go. Dev build from sprint 1.                                                                             |

## The un-learn list

2024–25 advice that is now actively wrong, and which models will still emit:

`@gorhom/bottom-sheet` as the default sheet → `presentation: 'formSheet'` ·
`react-native-gifted-chat` → npm-deprecated · `expo-av` → **removed**, not deprecated ·
`react-native-fast-image` → dead since 2022 · Moti → abandoned · `estimatedItemSize` →
removed · `react-native-reanimated/plugin` → it's `react-native-worklets/plugin` ·
`useAnimatedGestureHandler` → removed · `edgeToEdgeEnabled` / `react-native-edge-to-edge` →
removed or absorbed · `runtimeVersion: appVersion` → use `fingerprint` ·
`headerLargeTitle` → `headerLargeTitleEnabled` · `SafeAreaView` from `react-native` →
deprecated · NativeBase → deprecated · `Text.defaultProps` → dead under React 19 ·
"Victory Native is unmaintained" → it shipped a major in Aug 2026 · "expo-maps is stable"
and "react-native-maps is dead" → both wrong, in opposite directions.

**The installed Expo plugin ships first-party skills**, invocable directly as
`expo:expo-native-ui`, `expo:expo-ui`, `expo:expo-design-system`,
`expo:expo-project-structure`, `expo:expo-router`, and `expo:expo-tailwind-setup`. These are
Expo's own authoritative opinions and are more current than any third-party write-up — read
the relevant one before overriding anything in this file. (On disk under
`~/.claude/plugins/cache/claude-plugins-official/expo/<version>/skills/` if you need the raw
text.)
