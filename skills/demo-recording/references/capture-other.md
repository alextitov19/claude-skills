# Capture: everything that isn't a web app

Mobile, terminal, and desktop capture. The web default is in `capture-web.md`.

**Verified hands-on** on macOS 26.6 / Xcode 26.6 / ffmpeg 9.0.1, except where marked.

## Contents

- Where the automation boundary falls
- Three rules that apply everywhere
- iOS Simulator
- Physical iPhone
- Android
- Device bezels
- Terminal
- Whole-desktop capture
- Making the Mac presentable
- Resolution

## Where the automation boundary falls

| Target            | Automatable?                           | Tool                            | Needs a permission grant? |
| ----------------- | -------------------------------------- | ------------------------------- | ------------------------- |
| Web               | ✅ fully                               | Playwright                      | no                        |
| **iOS Simulator** | ✅ fully                               | `simctl io recordVideo`         | **no**                    |
| **Terminal**      | ✅ fully                               | **vhs → mp4**                   | **no**                    |
| Android emulator  | ✅ fully                               | `adb emu screenrecord` / scrcpy | no                        |
| Android device    | ✅ after one-time USB debugging        | `adb shell screenrecord`        | no                        |
| Device frames     | ✅ fully                               | ffmpeg + Apple's bezel PNG      | no                        |
| Physical iPhone   | ⚠️ after manual trust + Developer Mode | `idb video`                     | no                        |
| **Whole desktop** | ❌ **needs a human**                   | `screencapture -v`              | **yes, GUI only**         |

**The encouraging finding: four of the five paths an agency actually needs require no TCC grant at
all.** Desktop capture is the only hard wall, and it's avoidable for most demos.

## Three rules that apply everywhere

⚠️ **1. SIGINT, never SIGTERM.** On both iOS and Android, SIGTERM produces an **unplayable file with
no moov atom** — the muxer never finalises. On iOS it additionally **wedges the simulator** (below).

⚠️ **2. Every mobile capture is variable frame rate.** Both platforms capture the framebuffer, so
frames are emitted only when the screen changes. **A static screen on iOS produced a 1-frame,
0.067-second file.** Nominal fps is meaningless, `concat` mishandles it, and a demo that pauses will
stutter. **Normalise before editing or delivering:**

```bash
ffmpeg -i rec.mov -fps_mode cfr -r 30 \
  -c:v libx264 -crf 20 -preset medium -pix_fmt yuv420p -movflags +faststart out.mp4
```

⚠️ **`-vsync` was removed in ffmpeg 9 and hard-errors.** It's `-fps_mode` now. Most recipes online are
stale.

⚠️ **3. Verify the artifact, never the exit code.** `screencapture` exits 1 silently, ffmpeg **hangs
forever** under a denied permission, and a static screen yields a one-frame file that "succeeded."
**Always probe duration and frame count before calling a recording done.**

## iOS Simulator

```
recordVideo [--codec=<h264|hevc>] [--display=<display>] [--mask=<ignored|alpha|black>] [--force] <file>
```

**Keep the HEVC default** — measured on the same clip, HEVC was **6.4 MB at 6.28 Mbps** against
h264's **8.3 MB at 9.58 Mbps**, so it's smaller _and_ higher quality. Use h264 only if something
downstream chokes.

**Always records at native resolution; there is no scaling flag.** `--mask alpha` is accepted but no
longer implemented — it renders black.

**Wait for the recording to actually start:** simctl writes **`Recording started` to stderr** once the
first frame is processed. That's the documented synchronisation point — don't guess with `sleep`.

⚠️ **Stopping it wrong wedges the simulator.** SIGTERM produces a **0-byte file** _and_ leaves
CoreSimulator believing a recording is still running — every subsequent attempt fails with
`Resource busy: Host recording is already in progress`. **There is no stray process to kill and it
does not self-clear.** The only fix is `simctl shutdown` then `boot`.

```bash
xcrun simctl shutdown all
xcrun simctl io "$UDID" recordVideo --mask black --force demo.mov &
REC=$!
# ...drive the app...
kill -INT $REC; wait $REC
```

**Pin the status bar** or every frame carries a real clock and a dying battery:

```bash
xcrun simctl status_bar "$UDID" override \
  --time "9:41" --dataNetwork 5g --wifiMode active --wifiBars 3 \
  --cellularMode active --cellularBars 4 --operatorName "" \
  --batteryState charged --batteryLevel 100
```

⚠️ **`--time` takes the literal string `9:41`.** The help claims ISO dates work, but nearly every ISO
form is **rejected** — and the one that's accepted (`…T09:41:00.000Z`, milliseconds plus `Z`)
**timezone-converts and silently renders the wrong time.**

⚠️ **Status bar overrides do not survive a reboot** — and since the SIGTERM recovery path _is_ a
reboot, re-apply them after every boot.

**Device choice:** iPhone 17 Pro is the sweet spot. Its framebuffer is **1206×2622**, which matches
Apple's bezel cutout exactly, so framing needs no scaling. Avoid Pro Max (more letterboxing) and
anything pre-15 (a dated notch reads as an old app).

## Physical iPhone

**QuickTime is still the way**, and it's not deprecated — File → New Movie Recording, pick the iPhone
as the source. ⚠️ **Continuity Camera publishes the iPhone in that same menu, so picking wrong gets
the camera feed rather than the screen.**

⚠️ **ffmpeg cannot do this, and it looks like it can.** `-list_devices` will happily list a connected
iPhone — but exposing a device's _screen_ requires setting a CoreMediaIO property first, and ffmpeg
never does. It doesn't even link CoreMediaIO. **What you'd capture is the camera.**

**The CLI answer is `idb`**, which does link CoreMediaIO and drives the same path QuickTime uses:

```bash
idb video out.mp4
idb video-stream --format h264 --fps 30 | ffmpeg -i - ...
```

⚠️ **`xcrun devicectl` has no capture capability at all** — verified against its full subcommand list.

**Needs a human once:** the "Trust This Computer" tap, the Developer Mode toggle and reboot, and
unlocking the device. After that, `idb video` forever.

## Android

⚠️ **The 3-minute cap is gone on Android 14+.** `kMaxTimeLimitSec = 180` still exists but is now only
the **default** — Android 13 hard-rejected larger values, 14 and later accept anything. **The official
docs are stale and still claim 180 is the maximum.**

⚠️ **But you must pass `--time-limit 0` explicitly**, or you still get 180 seconds.

**No audio at all** — one encoder, one track, `video/avc`. Default bitrate is 20 Mbps, which is
wasteful for UI; **8M is indistinguishable.**

⚠️ **Only SIGINT and SIGHUP are handled. SIGTERM isn't handled at all**, so it leaves an mp4 with no
moov atom. And Ctrl-C on a host-side `adb shell` kills the _local adb client_, not the device
process. **Signal on-device:**

```bash
adb shell screenrecord --time-limit 0 --bit-rate 8M /sdcard/demo.mp4 &
adb shell pkill -INT -f screenrecord
# poll until the process is gone, THEN pull
adb pull /sdcard/demo.mp4 && adb shell rm /sdcard/demo.mp4
```

**Never send a second signal** — the handler restores default disposition on the first, so the second
is fatal.

⚠️ **`FLAG_SECURE` silently blacks out client apps.** `screenrecord` creates a non-secure virtual
display, so any window with `FLAG_SECURE` — banking, health, anything calling `setSecure` —
composites as a **blank black region**. **If a client demo comes back with black rectangles, that's
this, not a broken pipeline.**

**On an emulator, prefer `adb emu screenrecord`** — scriptable, host-side, and it **records audio**:

```bash
adb emu screenrecord start --time-limit 10 out.webm   # .webm extension is mandatory
adb emu screenrecord stop
```

**scrcpy** is the strongest cross-cutting option — headless, mp4 native, and timestamps are captured
**on-device** so host lag doesn't affect the recording. ⚠️ Note `--no-display` is gone; it's
`--no-window` now.

## Device bezels

⚠️ **The argument is aspect ratio, not decoration.** A raw 1206×2622 portrait recording is a hostile
shape — dropped into an email or a deck it's a sliver, or it forces the whole layout portrait.
Compositing onto a 16:9 background makes it behave like every other video the recipient receives.

**Apple ships official bezel PNGs free**, and fastlane's mirror is **byte-identical** at ~485 KB
rather than a 265 MB DMG. For iPhone 17 Pro: **canvas 1350×2760, screen cutout 1206×2622 at offset
(72, 69)** — and because the rounded corners are baked into the opaque bezel, **overlaying it masks
the video's corners for free.**

```bash
ffmpeg -y -i rec.mov -loop 1 -i bezel.png -filter_complex "\
[0:v]scale=1206:2622:force_original_aspect_ratio=increase,crop=1206:2622,setsar=1[scr];\
[1:v]format=rgba,setsar=1[bez];\
color=c=0x101014:s=1350x2760:r=30[bg];\
[bg][scr]overlay=x=72:y=69:shortest=1[stage];\
[stage][bez]overlay=x=0:y=0:shortest=1,format=yuv420p[v]" \
 -map "[v]" -map 0:a? -fps_mode cfr -r 30 \
 -c:v libx264 -crf 20 -preset medium -movflags +faststart framed.mp4
```

**1.78 seconds to render an 8-second clip.** ⚠️ **Three things break it if changed:** `format=rgba` is
required or the alpha is dropped and the bezel becomes an opaque rectangle hiding everything ·
`shortest=1` on **both** overlays is required, because `color` and the looped PNG are infinite streams
and ffmpeg will otherwise encode forever · and `setsar=1` prevents a non-square-pixel ratio silently
skewing the overlay.

**Frame it** for anything the client forwards onward. **Don't** for internal WIP or a PR attachment —
framing throwaways trains people to expect production values.

⚠️ **One rule outranks the decision: match the frame to reality.** An iPhone bezel around an Android
build, or a mismatched aspect ratio, is **worse than no frame** — a client who notices reads it as
sloppiness, which defeats the point.

## Terminal

⚠️ **vhs is the answer, and for an agent the decisive reason is that it needs no screen-recording
permission at all** — it drives a real terminal via ttyd rather than capturing a window. It ran fine
in a sandbox where both ffmpeg and `screencapture` were permission-blocked. **It also outputs mp4
natively**, with no GIF round-trip.

```tape
Output demo.mp4
Set FontSize 48
Set Width 1920
Set Height 1080
Set Padding 60
Set WindowBar Colorful
Set Theme "Catppuccin Frappe"
Set TypingSpeed 55ms

Hide
Type "clear && export PS1='$ '" Enter
Show

Type "go test ./... -race"
Enter
Wait+Screen /ok|FAIL/ @60s
Sleep 2s
```

⚠️ **Two traps:** the **default canvas is 1200×600**, far too small for a client demo — set 1920×1080
explicitly and raise FontSize with it (**48 at 1920×1080 is the legibility sweet spot**). And **output
is 25fps regardless of `Set Framerate`**, which controls the internal capture rate, not the encode.
Transcode if you need to match other footage.

**`Wait+Screen /regex/ @timeout` synchronises on real program output** rather than guessing with
`Sleep` — that's what keeps a deploy demo from breaking when the deploy takes eight seconds instead
of five. And `Hide`/`Show` buries the setup.

**The typing animation is the real differentiator.** vhs types at a steady rate with no typos, no
backtracking, and no pause while someone remembers a flag. **asciinema replays your actual
keystrokes including hesitation**, which is the opposite of what a demo wants — keep it for
_documentation_, where the `.cast` is kilobytes and the text stays selectable.

⚠️ **GIF looks cheap, and it's technical rather than taste:** a 256-colour palette bands modern
truecolor themes exactly where clients look, and a looping GIF _reads_ as a README badge. **terminalizer
is dead** — two years stale, empty releases page.

**But ask who the audience is first.** For a restaurant owner or a county justice project, a terminal
recording is not a demo at any production value.

## Whole-desktop capture

⚠️ **This is the hardest automation boundary here, and both tools fail badly under a denied
permission:**

| Tool                     | Behaviour when denied                                      |
| ------------------------ | ---------------------------------------------------------- |
| `ffmpeg -f avfoundation` | ⚠️ **Hangs indefinitely.** No output, no error, no timeout |
| `screencapture -v`       | Exits **1**, writes nothing, prints nothing                |

**ffmpeg's silent hang is the dangerous one — an agent will sit there forever thinking it's
recording.** Always wrap it in a hard timeout and verify the file. **Prefer `screencapture`** purely
because it fails honestly via exit code.

⚠️ **Device enumeration works without permission**, which is what makes it look like it'll work.

```bash
screencapture -v -V 60 -C -k -D 1 out.mov   # -C cursor, -k show clicks, -D display
```

**The permission is granted per-binary, one time, in System Settings, and there is no CLI to grant
it.** An agent cannot self-authorise and cannot reliably detect the grant except by attempting a
capture and checking the artifact. **Make it an explicit setup step, not a surprise mid-run.**

## Making the Mac presentable

**Scriptable:** desktop icons (`defaults write com.apple.finder CreateDesktop false`) · Dock
auto-hide and recent apps · menu bar auto-hide.

⚠️ **Focus / Do Not Disturb is not directly scriptable** — the old assertions file is now
TCC-protected. The supported path is `shortcuts run "Demo Mode"`, **but the Shortcut must be created
by hand once in the GUI.** Bundle the whole checklist into it.

**A clean browser profile is one flag and far more reliable than un-configuring your real one:**

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --user-data-dir="$(mktemp -d)" --no-first-run --no-default-browser-check \
  --disable-extensions --hide-crash-restore-bubble --window-size=1440,900 "$URL"
```

No bookmarks bar, no extensions, no autofill, no logged-in personal accounts, no restore-pages
bubble. And ⚠️ **`localhost:3000` in the URL bar tells the viewer this isn't real** — crop the chrome
or use a real hostname.

**Budget one manual setup pass** — create the Shortcut, grant Screen Recording — and everything after
is automated.

## Resolution

**1920×1080 for the deliverable.** It's universal in Keynote, PowerPoint, Slack and browser embeds,
`yuv420p` at 1080p plays everywhere, and files stay emailable. 4K buys nothing for UI content, which
is flat colour and crisp edges rather than photographic detail.

⚠️ **But don't record a browser at 1920 wide.** At that width, 16px body text is under 1% of frame
height and turns to mush in a Slack preview or on a phone.

> **Record at 1280×720 and deliver at 1920×1080.** Text is 1.5× larger relative to the frame, and the
> upscale is invisible on UI content. Use 1440×900 only if the layout genuinely needs the width.

In Playwright, set `viewport: { width: 1280, height: 720 }` with `deviceScaleFactor: 2` for a crisp
2560×1440 capture, then downscale.

**This Mac reports 3840×2160 physical**, so a full-screen retina capture yields 4K — **downscale to
1080p rather than shipping it native.**
