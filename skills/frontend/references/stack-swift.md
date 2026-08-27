# Stack: SwiftUI

Verified 2026-08-26 against Xcode 26.6 / Swift 6.3.3 / iOS 26.5 SDK. Liquid Glass APIs
below were type-checked, not recalled.

**Timing.** iOS 26 is the shipping target. iOS 27 and Xcode 27 are in beta and ship
around late September 2026 — weeks away. Default deployment target for client work is
**iOS 26.0**. Dropping to iOS 18 costs every Liquid Glass API here and forces a fallback
path; that is billable scope, not a favor.

## Contents

- Liquid Glass
- SwiftUI baseline
- Native-feel fundamentals
- The non-native tells
- Libraries
- Verification from a terminal

## Liquid Glass

Not a blur. A multi-layer real-time material: highlights that respond to device motion, a
shadow layer whose opacity varies with the content beneath, inward illumination on touch
that spreads to nearby glass, and a tint layer mapped to underlying brightness. That is
why it is expensive and why "just add a blur" fallbacks look wrong.

**Linking against the iOS 26 SDK opts the app in automatically.** Recompiling with
Xcode 26 restyles `TabView`, `NavigationStack`, toolbars, sheets, alerts, and standard
buttons with no code change. The `UIDesignRequiresCompatibility` Info.plist escape hatch
is temporary and widely reported to stop working in iOS 27 — treat opt-out as already
dead and do not sell a client an opt-out strategy.

### API surface

```swift
.glassEffect(_ glass: Glass = .regular, in shape: some Shape = .capsule, isEnabled: Bool = true)
// variants: .regular · .clear · .identity — chainable: .regular.tint(.blue).interactive()

GlassEffectContainer(spacing: CGFloat?) { ... }   // shared sampling region
.glassEffectID(_ id: Hashable, in: Namespace.ID)  // morph between glass shapes
.glassEffectUnion(id:namespace:)                  // force-merge distant glass
.glassEffectTransition(.materialize)              // .identity | .matchedGeometry | .materialize

.buttonStyle(.glass)           // secondary, translucent
.buttonStyle(.glassProminent)  // primary, opaque

.backgroundExtensionEffect()   // mirror + blur content behind sidebars/toolbars
.scrollEdgeEffectStyle(.soft, for: .top)
.safeAreaBar(edge:content:)    // replaces safeAreaInset for glass bars
.tabBarMinimizeBehavior(.onScrollDown)
.tabViewBottomAccessory { ... }
Tab("Search", systemImage: "magnifyingglass", role: .search) { ... }
.sharedBackgroundVisibility(.hidden)
ToolbarSpacer(.fixed, spacing: 20)
.clipShape(.rect(corners: .concentric(minimum: .fixed(8))))
```

**Glass cannot sample other glass.** That single mechanic is why `GlassEffectContainer`
exists: it gives grouped elements one shared sampling region, which fixes rendering
artifacts between nearby elements and is what makes morphing possible. Any two glass
elements within roughly 40pt of each other belong in one container.

### Apple's rules, from the WWDC25 "Meet Liquid Glass" session

These are stated prohibitions, not opinion. Follow them.

1. **Navigation layer only.** Glass is reserved for the layer that floats above content.
   Never on lists, tables, cards, or media — on a table view it competes with the controls
   and muddies hierarchy. The content layer uses fills and vibrancy.
2. **Never glass on glass.** Stacking makes the interface cluttered and confusing.
   Elements sitting on glass use fills, transparency, and vibrancy instead.
3. **Don't tint everything.** When every element is tinted, nothing stands out. Tint is
   semantic — one primary action — not decoration. Color belongs in the content layer.
4. **No solid fills on glass.** Opaque fills break the visual character. Tint instead.
5. **Avoid content/glass intersection at rest.** Reposition or scale so content doesn't
   sit under glass on launch. Intersections are for scrolling, not steady state.
6. **Never mix `.regular` and `.clear`** in one context.
7. **`.clear` needs all three conditions**: over media-rich content, that content tolerates
   a dimming layer, and the content above the glass is bold and bright. Otherwise
   `.regular` — it carries the adaptive legibility behaviors and `.clear` does not.
8. **Let glass rest.** Limit continuous animation. Constant motion is the single
   most-cited user complaint.

### The tasteful default

A year of shipped criticism converged on legibility, sluggishness on older devices,
battery cost, distraction, and inconsistency ("some things are flat, some are glass").
Apple shipped a user-facing opacity control in iOS 26.1, which is a tacit admission the
default was too transparent.

So: **let the system apply glass to standard chrome, and reach for `.glassEffect` manually
only for genuinely floating custom controls.** More than one or two custom glass surfaces
on a screen is the smell. The over-glassed look comes from applying it decoratively to
content, which rule 1 already forbids.

Accessibility is free and automatic — Reduce Transparency, Increase Contrast, and Reduce
Motion all adapt with zero code. Never override them. Do test with them on.

## SwiftUI baseline

**Concurrency.** Swift 6.2 introduced MainActor-by-default and new Xcode 26 app projects
already set it. Set both on **app targets**:

```
SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor
SWIFT_APPROACHABLE_CONCURRENCY = YES
```

Unannotated code becomes implicitly `@MainActor`, which is what UI code wants anyway. This
removes the `@MainActor` annotation spam and the false-positive Sendable errors that made
Swift 6 migration miserable. Opt out per-function with `@concurrent` when you genuinely
want parallelism. **Do not set this on library or package targets** — SE-0466 explicitly
cautions against it, since libraries must be callable from any isolation domain.

**Observation.** `@Observable` is the default; `ObservableObject` / `@Published` /
`@StateObject` are legacy and get no new code.

```swift
@Observable final class Model { var items: [Item] = [] }
// own:      @State private var model = Model()
// inject:   .environment(model)
// read:     @Environment(Model.self) private var model
// two-way:  @Bindable var model
```

`@Environment` injection **is** the DI container — roughly 80% of what TCA provides, free.

**Navigation.** `NavigationStack(path:)` with `.navigationDestination(for:)`.
`NavigationSplitView` for iPad and Mac. `NavigationView` is deprecated. Keep the path in
an `@Observable` router when deep links matter; `xcrun simctl openurl` then becomes the
fastest way to jump straight to a screen during verification.

**Persistence.** SwiftData for new client apps on iOS 17+. Core Data only for 50K+ record
batch operations, 30+ entity schemas, complex faulting, or iOS 15/16 support. Never
rewrite a working Core Data app to SwiftData — no client-visible benefit, real risk.

**UIKit interop still required for** rich text editing, some `PHPickerViewController`
cases, advanced camera and `AVCaptureVideoPreviewLayer`, precise collection-view layouts,
`WKWebView` bridging, and gesture-recognizer conflict resolution.

## Native-feel fundamentals

**Typography.** Use `.font(.body)`, `.font(.headline)`, and friends. **Never
`.font(.system(size: 17))`** — that one call kills Dynamic Type app-wide and is the most
common way agency iOS builds fail accessibility review. Brand faces go through
`.font(.custom("BrandSans", size: 17, relativeTo: .body))`, where `relativeTo:` is what
keeps them scaling, and only on headlines and marketing surfaces. Never on nav titles,
tab bars, list rows, or form labels.

**SF Symbols 7.2** for anything conventional. `.imageScale(.large)` matches weight to
adjacent text automatically; `.symbolRenderingMode(.hierarchical)` or `.palette`;
`.symbolEffect(.bounce, value:)` for state changes. Shipping a 24px web icon set into iOS
breaks optical alignment with text baselines.

**Color.** `Color.primary`, `.secondary`, `Color(.systemGroupedBackground)`, `.tint`, and
`Material` (`.regularMaterial`, `.thinMaterial`). These adapt to dark mode, Increase
Contrast, Reduce Transparency, and vibrancy for free. Hardcoded hex does none of that.

**Haptics.** `.sensoryFeedback(.success, trigger: value)`, also `.impact`, `.selection`,
`.warning`, `.error`. Badly under-used; a strong native tell when present and a cheap tell
when absent.

**Sheets.** `.presentationDetents([.medium, .large])` plus `.presentationDragIndicator`,
`.presentationBackground`, `.presentationCornerRadius`. A full-screen modal where a detent
belongs reads non-native.

**Concentric corners.** `.clipShape(.rect(corners: .concentric(minimum: .fixed(8))))` is
how nested rounded rectangles stay optically correct inside the device corner radius.
Apple names concentricity as one of the three Liquid Glass principles, alongside hierarchy
and harmony.

## The non-native tells

- Fixed point font sizes, so Dynamic Type is dead.
- Hardcoded hex instead of semantic colors, so dark mode is broken or hand-rolled.
- Custom back buttons, non-standard navigation, a hamburger menu instead of a tab bar.
- A "bottom sheet" that isn't a real sheet with detents.
- No haptics anywhere.
- Web-style drop shadows instead of materials.
- Custom fonts in system chrome.
- Ignored safe areas, or `.ignoresSafeArea()` used to paper over a layout bug.
- Spinners where the system uses `.redacted(reason: .placeholder)` skeletons.
- Hit targets under 44pt.
- **`.glassEffect` sprinkled on content cards** — the 2026-specific tell.
- Uniform 300ms linear animations instead of springs.

## Libraries

**An agency iOS app should ship with zero to three third-party packages.** First-party
wins almost everywhere now.

| Need              | Pick                                                                                                                                                                                                                                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Charts            | **Swift Charts**, no dependency. Covers ~95% of client dashboards. No candlestick, radar, sankey, or treemap; downsample past 10k marks yourself. iOS 26 adds `Chart3D`.                                                                                                                                     |
| Testing           | **Swift Testing** (`@Test` / `#expect`) as default. **XCTest stays mandatory** for UI automation (`XCUIApplication`) and performance (`measure`). Both run in one target — don't bulk-migrate.                                                                                                               |
| Networking        | **URLSession + async/await.** Alamofire is maintained but not warranted; its real advantages are about 100 lines of your own code.                                                                                                                                                                           |
| API client        | **`apple/swift-openapi-generator`** — the highest-leverage pick here. An SPM build plugin that generates the client from the Go backend's spec, exactly as `openapi-typescript` does on the React side. Same end-to-end type-safety story across all three platforms.                                        |
| Images            | **AsyncImage.** iOS 27 adds HTTP caching by default plus `.asyncImageURLSession(_:)`, removing the historical reason for Nuke or Kingfisher. Escalate to Nuke only on a _measured_ scroll problem or when targeting below iOS 27.                                                                            |
| Animation         | Native first: `withAnimation`, `matchedGeometryEffect`, phase and keyframe animators, `.symbolEffect`. **Lottie** when a designer hands over an After Effects asset. **Pow** (now MIT) for one-liner transitions. **Rive** only when the client pays for interactive animation.                              |
| Keychain          | **No wrapper.** KeychainAccess is effectively unmaintained with no Swift 6 story. About 60 lines over `SecItem*`.                                                                                                                                                                                            |
| Architecture / DI | **`@Observable` + `@Environment`.** **Do not use TCA** for agency work: 17 transitive dependencies, macro-heavy build times, a steep curve for whoever the client hires next, and migration churn you cannot bill. `swift-dependencies` standalone is defensible for deterministic clock/UUID/date in tests. |
| Crash reporting   | **sentry-cocoa**, matching the React and RN setup.                                                                                                                                                                                                                                                           |
| Format / lint     | **`xcrun swift-format`**, bundled with Xcode. SwiftLint in CI only, never as a build phase — it depends on prerelease swift-syntax and defeats Xcode's prebuilt cache.                                                                                                                                       |

**CocoaPods is dead.** Trunk goes permanently read-only on 2 December 2026 and Firebase
drops support in October 2026. SPM only. Inheriting a Podfile is billable migration scope.

## Verification from a terminal

The primary loop — build, launch, freeze the chrome so diffs aren't clock noise, shoot
both appearances, then **read the PNGs back**:

```bash
xcrun simctl shutdown all                      # one simulator at a time (memcap)
xcrun simctl boot "iPhone 17 Pro" || true
xcrun simctl bootstatus "iPhone 17 Pro" -b
xcodebuild -scheme MyApp -destination 'platform=iOS Simulator,name=iPhone 17 Pro' \
  -derivedDataPath /tmp/dd -configuration Debug -quiet build
xcrun simctl install "iPhone 17 Pro" "$APP"
xcrun simctl launch --terminate-running-process "iPhone 17 Pro" "$BID"

xcrun simctl status_bar "iPhone 17 Pro" override --time "9:41" \
  --batteryState charged --batteryLevel 100 --wifiBars 3 --cellularBars 4

xcrun simctl ui "iPhone 17 Pro" appearance light
xcrun simctl io "iPhone 17 Pro" screenshot --type=png /tmp/shot-light.png
xcrun simctl ui "iPhone 17 Pro" appearance dark
xcrun simctl io "iPhone 17 Pro" screenshot --type=png /tmp/shot-dark.png
```

Stress variants that catch what a default screenshot misses:

```bash
xcrun simctl ui booted content_size accessibilityExtraExtraLarge   # Dynamic Type
xcrun simctl ui booted increase_contrast enabled
xcrun simctl openurl booted "myapp://screen"                        # skip navigation
```

**Accessibility audit** catches contrast, hit-target, and Dynamic Type bugs a screenshot
will not:

```swift
try app.performAccessibilityAudit(for: [.contrast, .dynamicType, .hitRegion, .textClipped])
```

```bash
xcodebuild test -scheme MyApp -destination '...' -resultBundlePath /tmp/a11y.xcresult
xcrun xcresulttool get test-results summary --path /tmp/a11y.xcresult
```

**Snapshot regression:** `pointfreeco/swift-snapshot-testing`, `.image(precision: 0.98)`.
Pin one simulator and OS version in CI or you will chase phantom pixel diffs.

**`ImageRenderer` renders content, not platform** — it ignores safe areas, nav and tab
bars, and Liquid Glass materials. Component-level only, never as proof a screen is right.

**Worth doing when Xcode 27 ships:** it bundles seven Apple-authored Agent Skills in the
open format, exportable with `xcrun agent skills export`, including `swiftui-specialist`.
Written by the framework teams — export and vendor them rather than duplicating that work.
