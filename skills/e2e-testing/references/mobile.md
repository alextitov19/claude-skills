# Mobile

Maestro for React Native and native iOS. Verified against Maestro 2.6.0, Xcode 26.6, iOS 26.4
simulator.

**Scope note, stated honestly:** the practice here is real but thin — Maestro flows in four places,
one set living only in an uncommitted worktree, and **no mobile visual regression gating anything**.
This file codifies the Maestro practice that exists. It deliberately does not invent a visual
regression story, and it recommends retiring Detox rather than repairing it.

## Contents

- Before anything: the build
- The MCP server, and why it's the default
- Selectors, and the two traps
- Flow structure
- Reading results back
- Screenshots
- Simulator control
- memcap will eat your simulator
- What to avoid

## Before anything: the build

**You cannot test what isn't installed.** This is the step people underestimate, and it's where a
"quick mobile test" turns into an afternoon.

Expo's documented path is a dedicated build profile:

```json
{
  "build": {
    "e2e-test": {
      "withoutCredentials": true,
      "ios": { "simulator": true },
      "android": { "buildType": "apk" }
    }
  }
}
```

`eas build --local` needs fastlane and CocoaPods for iOS, the Android SDK/NDK for Android, an
`eas login` or `EXPO_TOKEN`, and it builds **one platform per invocation**.

**Three targets, three different behaviors:**

| Target        | Use when                          | Catch                                                                                                                                |
| ------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Expo Go**   | Flow touches no native modules    | ⚠️ You **cannot** `launchApp` with your own `appId` — the app runs inside Expo's container. Use `openLink` with the dev URL instead. |
| **Dev build** | Anything with native dependencies | The normal case. Dev menu and dev-only affordances are present.                                                                      |
| **Release**   | Pre-ship verification             | Dev affordances are gone, so flows that incidentally depended on them break.                                                         |

**You do not need a rebuild per test run — only per native-dependency change.** JS changes reload.
But budget for the first build of the day being real minutes, and see the memcap section before you
start one alongside anything else.

## The MCP server, and why it's the default

```bash
claude mcp add maestro -- maestro mcp
```

It exposes nine tools; the one that matters is **`run`, which accepts inline YAML**. That means you
can inspect the screen, decide, act, and re-inspect **without writing a flow file** — the same
explore-then-persist loop the web side gets from the Playwright MCP.

**DEFAULT: explore interactively until the selectors are real, then persist the finished flow to
`.maestro/`.** Authoring YAML blind is what produces the selector bugs in the next section.

Two operational notes:

- **`list_devices` lists shut-down devices, and `run` will not boot one** (`Device with id … is not
connected`). Boot first.
- The **first iOS run pays a one-time driver install.** On a loaded machine it times out; raise it
  with `MAESTRO_DRIVER_STARTUP_TIMEOUT` in milliseconds (180000 works).

⚠️ **Call `cheat_sheet` before authoring anything unfamiliar.** It returns the canonical command
reference straight out of the installed binary, and it is **more current than the web docs** — which
still document `maestro studio`, a subcommand 2.6.0 no longer ships.

## Selectors, and the two traps

`id:` matches iOS `accessibilityIdentifier` and Android `resource-id`. React Native's `testID` maps
to `id:` on both platforms. `text:` matches the **accessibility label**.

⚠️ **Trap 1: `text:` is a full-string regex with IGNORE_CASE. Partial strings do not match.**

```yaml
- assertVisible: { text: "Accessib" } # ❌ fails against an element labelled "Accessibility"
- assertVisible: { text: "Accessib.*" } # ✅
- assertVisible: { text: "Accessibility" } # ✅
```

This fails silently in the sense that it looks like a missing element rather than a bad selector,
and it's the first thing to check in any hand-written flow that "stopped working."

⚠️ **Trap 2: `inspect_screen` returns abbreviated keys that are not valid selector keys.** It gives
you `b` (bounds), `txt`, `rid`, `a11y`, `c` (children). You must translate: **`a11y` → `text:`,
`rid` → `id:`**. Copying the key names straight across produces a flow that matches nothing.

**Never author a selector off a screenshot.** A heart icon looks like a "Favorite" button and has no
such text anywhere in the hierarchy. Read the hierarchy, not the pixels.

## Flow structure

`.maestro/` at the repo root, one file per user journey, `tags:` per flow, shared setup extracted
into subflows.

```yaml
appId: com.example.app
tags:
  - auth
---
- launchApp:
    clearState: true
- runFlow:
    file: subflows/login.yaml
    env:
      USERNAME: ${QA_EMAIL}
- tapOn: { id: "create-order-button" }
- extendedWaitUntil:
    visible: { text: "Order confirmed" }
    timeout: 10000
```

Worth knowing: `tapOn` takes relative positioning (`below`, `above`, `leftOf`, `rightOf`) and
`containsChild` / `containsDescendants` for disambiguation · `scrollUntilVisible` takes `element`,
`direction`, `visibilityPercentage`, `centerElement` · `repeat` takes `times` or `while: {visible:}`
· `when: {visible|notVisible|platform|true:}` gates a step, ANDed when multiple · flow-level
`onFlowStart:` / `onFlowComplete:` go in the header before the `---` · override env from the CLI with
`-e KEY=VALUE`.

**Prefer `extendedWaitUntil` over bare asserts on anything asynchronous.** A failing `assertVisible`
burns roughly 15 seconds on its default timeout, so a flow full of them is slow specifically when
it's failing — the worst time for it.

## Reading results back

⚠️ **The JUnit report is worse than useless: a failed assertion serializes as
`<failure>Unknown error</failure>`.** An agent that trusts it reports "unknown error" and learns
nothing.

**The authoritative record is `commands-*.json`**, written under `--debug-output`:

```bash
maestro test .maestro/checkout.yaml --debug-output dbg
# dbg/.maestro/tests/<ts>/commands-(flowname).json   <- read this
```

It carries per-command `status`, `duration`, and the **actual failed condition** — e.g.
`{"visible":{"textRegex":"…"}}`.

⚠️ **Its array order is not execution order. Sort by `metadata.sequenceNumber`.**

Also note: **no failure screenshot is captured on local runs.** That's a Cloud feature, and the CLI
prints a banner saying so. If you want a picture of the failure, take one yourself in the flow.

## Screenshots

`assertScreenshot` is deterministic pixel comparison — not AI. It emits a match percentage and
writes `<name>_diff.png` on failure.

⚠️ **Wrap it in `waitForAnimationToEnd` on _both_ sides.** A baseline captured and asserted against
an unchanged screen scored **20.57%** because the app-open animation was still in flight. Screenshot
assertions without this aren't flaky, they're broken.

```yaml
- launchApp
- waitForAnimationToEnd
- takeScreenshot: baseline_settings
- waitForAnimationToEnd
- assertScreenshot:
    path: baseline_settings
    thresholdPercentage: 99
```

`thresholdPercentage` defaults to 95, which is loose — see `visual.md` for why a percentage budget
over a whole screen hides component-scale regressions. Use 99, paired with `cropOn`.

⚠️ **This skill does not gate on mobile visual regression, and neither should you** until some repo
actually does. `assertScreenshot` is documented here because it's useful for a deliberate check, not
because there's a baseline suite worth maintaining.

## Ban AI assertions

⚠️ **`assertWithAI` and `assertNoDefectsWithAI` must not appear in a committed flow.** The failure
mode is not "a wrong assertion passes" — it's much worse.

Verified live: asserting _"a large purple rocket ship taking off in the center of the screen"_
against Apple's Settings app returned `{"success":true,"message":"Flow executed successfully"}`. The
assertion **never ran** — `MAESTRO_CLOUD_API_KEY` wasn't configured — and the default `optional:
true` on AI commands swallowed that and reported green.

So you can ship AI assertions throughout a suite, never configure a key, and get a **permanently
green suite that asserts nothing.** With `optional: false` it fails honestly with
`` `MAESTRO_CLOUD_API_KEY` is not available ``, which also tells you these are a paid cloud feature,
not a local one.

## Simulator control

```bash
xcrun simctl shutdown all                                    # ALWAYS first
xcrun simctl boot <UDID> && xcrun simctl bootstatus <UDID> -b # boot and block
xcrun simctl status_bar <UDID> override --time "09:41" \
  --batteryState charged --batteryLevel 100 \
  --wifiMode active --wifiBars 3 --cellularBars 4 --dataNetwork wifi
xcrun simctl status_bar <UDID> clear                          # restore afterwards
```

Also available and genuinely useful:

- `xcrun simctl ui <UDID> appearance dark` — the second-theme pass from `visual.md`, Gate 8.
- `xcrun simctl ui <UDID> content_size accessibility-extra-extra-extra-large` — Dynamic Type stress.
  Both round-trip correctly; restore afterward.
- `xcrun simctl ui <UDID> increase_contrast enabled`.
- **`xcrun simctl openurl <UDID> "myapp://deep/link"`** — the cheapest way to skip navigation setup
  and land directly on the screen under test.

## memcap will eat your simulator

⚠️ **A mid-session `Device … is not connected` is usually memcap, not Maestro.** The reaper issues
`xcrun simctl shutdown all` and the resulting errors (`Failed to connect to /127.0.0.1:22087`,
`Unable to lookup in current state: Shutting Down`) look exactly like a Maestro bug. **Check
`~/.local/state/memcap/actions.log` before debugging anything else.**

The mechanism matters for how you work: memcap vetoes its own cleanup when it detects active mobile
tooling, but the check is **process-presence based**. A registered MCP server keeps one long-lived
`maestro` process alive and stays vetoed. **Short-lived one-shot CLI invocations leave gaps, and the
simulator gets reaped in between.**

**So: use the registered MCP server rather than one-shot CLI calls.** That's a second, independent
reason for the default in this file. `memcap off` for the session is the blunt fix.

And per the standing constraints: **bring Docker stacks down first** (a 6.4 GB Docker VM against a
4 GB ceiling is what pushes the machine over), boot **one** simulator at a time, cap AVDs with
`-memory 2048`, and never run a simulator, an emulator, and a Docker stack together.

## What to avoid

- ⚠️ **Detox — retire it, don't repair it.** The project is alive (20.51.4 in June 2026) but the
  Expo path is dead: the README caps support at RN 0.77–0.84 with no Expo mentions, and
  `@config-plugins/detox` is frozen at 11.0.0 and **no longer appears in the `expo/config-plugins`
  package list**. The one repo here using it already admits it can't run in its sandbox. That's
  consistent, not a local misconfiguration.
- **`react-native-owl` is dead** — last release January 2025, ~52 downloads/week. Its npm `modified`
  date is metadata churn that makes it look maintained in search results. Its README still claims
  active development. Don't believe it.
- ⚠️ **`maestro-cli` on npm is not Maestro.** Unrelated package, untouched since 2022. Maestro
  installs via its own script into `~/.maestro/bin` and never through npm. Easy way to poison a
  setup.
- **`react-test-renderer` is deprecated by the React team but not flagged on npm**, so `npm
outdated` won't warn you. Use `@testing-library/react-native`.
- **Appium is alive but irrelevant here** in 2026 — Expo documents Maestro. Only worth it for an
  existing Appium estate or a hard cross-platform WebDriver requirement.
- **Maestro's own web docs are stale in places.** Prefer `cheat_sheet` from the installed binary.

## Native iOS

Maestro drives native iOS well — `id:` (via `.accessibilityIdentifier("…")`) and `text:` both
resolve correctly against SwiftUI, same as RN `testID`.

**Use XCUITest instead when the app is SwiftUI-only and the team is Swift-native**, or when you need
`performAccessibilityAudit`, which has no Maestro equivalent. **Use Maestro when you want one tool
across React Native and native**, or when an agent is doing the driving — the inline-YAML MCP loop
has no XCUITest counterpart.

## CI

**Local only, same as the web suite.** For mobile the economics agree with the policy rather than
fighting it: Maestro Cloud is $250 per device per month, and EAS Workflows' `maestro` job type is
**alpha** and needs nested-virtualization workers for Android or macOS workers for iOS. The CLI,
Viewer, and MCP are free forever locally.

Document the EAS `maestro` job as the escape hatch for when a client is paying for it. Don't reach
for it otherwise.
