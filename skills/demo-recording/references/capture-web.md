# Capturing a web demo

Playwright's screencast layer. **Verified hands-on** against Playwright 1.62.1 — every claim here
came from a real recording and extracted frames, not from docs.

## Contents

- The verdict
- Build it as a spec
- The two mandatory changes
- Typing
- Output, and the mandatory transcode
- Chapters
- Failure modes that destroy a recording
- Traps

## The verdict

**Good enough to hand a client — with two mandatory changes and one post step.**

⚠️ **The bare CLI annotation mode is a debugging artifact, not a demo.** `video-show-actions` renders
the raw automation verb with its literal argument — `Fill "Boiler pressure fault on the third floor
plant room."` — as a 569px pill flush to the viewport corner, on top of the page, covering the nav.
And `highlight` is worse: a heavy opaque blue box with **`locator('aria-ref=f1e15')` printed on the
page as a label.** Never put either in front of a client.

**The scripted path is genuinely client-grade.** `showChapter` renders a dark rounded card with a
real blurred backdrop and good type hierarchy. `showOverlay(html)` takes arbitrary HTML with
`pointer-events: none`, which is enough to build a proper spotlight — dim the page with
`box-shadow: 0 0 0 9999px rgba(...)`, cut out the element you care about, and label it in plain
English. That's indistinguishable from a hand-made product video.

## Build it as a spec

⚠️ **Don't drive a client demo with one-shot CLI commands.** Each `npx` round trip costs 1–2 seconds
of wall clock, so a 46-second recording contained about 12 seconds of content and long stretches of
a frozen page. The same scenario scripted ran **17.9 seconds with no dead air.**

**The best artifact, and the thing to build on: `page.screencast.*` works inside `@playwright/test`.**
A spec with `test.use({ video: 'off' })` that calls `screencast.start()`, `showChapter()`, and
`pressSequentially()` gives you the full overlay treatment in a **version-controlled, re-runnable**
file.

That's better than both alternatives. `use: { video: ... }` gives you lifecycle and repeatability but
a bare screen capture with **no chapters, no captions, no cursor, no highlights**. The CLI gives you
overlays but no repeatability and terrible pacing.

**So: use the CLI interactively to discover selectors, then write the spec.** Same pattern as
`e2e-testing` — explore with the CLI, commit the script.

```
npx playwright cli -s=demo open http://127.0.0.1:8899/
npx playwright cli -s=demo snapshot        # get element refs
npx playwright cli -s=demo close-all       # then write the spec
```

## The two mandatory changes

**1. Keep the cursor, kill the verb pill.** This is the non-obvious win:

```js
await page.screencast.showActions({
  cursor: "pointer",
  fontSize: 0,
  duration: 700,
});
```

`fontSize: 0` suppresses the automation-verb pill while **keeping the animated cursor, the click
pulse, and the element highlight** — all the things that make a recording readable, none of the
things that make it look like a test run. Verified visually and by luminance-scanning the top strip
across every frame.

⚠️ **`duration: 1` does not work** — it kills the cursor along with the pill.

**2. Write every caption yourself.** Use `showOverlay` with your own HTML, in the client's language.
"Start by naming the customer" is a caption. `Type "Northwind Ltd"` is a log line.

## Typing

⚠️ **The CLI's `type` teleports.** It uses `keyboard.type` with delay 0 — sampled frame by frame, the
field goes from **empty to complete between two consecutive frames**. There is no delay flag on the
CLI `type` or `fill` commands.

```js
await field.pressSequentially("Northwind Ltd", { delay: 55 });
```

At 25fps that's about one character every 1.4 frames, with a visible caret, which reads naturally.
Anything from 26–60ms looks fine.

## Output, and the mandatory transcode

**WebM (Matroska), VP8, yuv420p, 25fps CFR, no audio track ever.** Roughly **1.3–1.5 MB per 30
seconds**.

⚠️ **Transcoding to H.264/MP4 is not optional. AVFoundation cannot read the WebM/VP8 output at all**
— verified, it errors with "unable to read file." That means **QuickTime Player, Keynote, iMessage
preview, and Final Cut cannot open it either.** Handing a client that file is handing them something
that won't play.

```bash
ffmpeg -i in.webm -c:v libx264 -preset veryfast -crf 20 -pix_fmt yuv420p -movflags +faststart out.mp4
```

It took **0.39s for an 18-second clip and made the file smaller** — 921KB down to 373KB.

**Two capture settings worth knowing:**

- ⚠️ **`--size` is independent of the viewport, and a mismatched aspect ratio produces a grey
  letterbox bar.** Viewport 1280×800 recorded at `--size=800x600` gave 800×500 of page plus a grey
  800×100 band. **Always match the viewport's aspect ratio.**
- **Frame rate is not controllable.** There's no fps option anywhere.
- ⚠️ **The `quality` option is a trap.** It sets the intermediate JPEG capture quality, not the VP8
  bitrate — and `quality: 10` produced a **larger** file than `quality: 100`, because JPEG noise is
  harder to compress. Text stayed crisp at 2× zoom even at 10. **Leave it alone.**

## Chapters

⚠️ **`video-chapter` is purely visual** — a card burned into the pixels for `duration` ms, then
removed. `ffprobe -show_chapters` returns `[]`, and no sidecar is written. **ffmpeg and QuickTime
cannot see them, and there's no seekable chapter list.**

The in-video cards are good and worth keeping. But if you want real chapters, it's a one-command post
step:

```bash
printf ';FFMETADATA1\n[CHAPTER]\nTIMEBASE=1/1000\nSTART=0\nEND=3000\ntitle=Intro\n' > ch.txt
ffmpeg -i in.mp4 -i ch.txt -map_metadata 1 -codec copy out.mp4
```

Verified round-trip — `ffprobe -show_chapters` then reports them by name, and the file still opens in
AVFoundation.

## Failure modes that destroy a recording

- ⚠️ **Closing the browser without `video-stop` destroys the recording entirely.** Not truncated —
  **no file is written at all.** Any script must stop the recording before it exits, including on the
  error path. Wrap it.
- ⚠️ **A new tab produces a second video file.** Recording is per-page, so `tab-new` silently created
  `nav-1.webm` alongside `nav.webm`. **Multi-tab flows will not give you one continuous file** —
  design the path to stay in one tab.
- **Navigation is fine.** Same-origin, `go-back`, `reload`, and even cross-origin navigation all
  stayed in one continuous file, with annotations still working on the new page.
- Double `video-start` errors cleanly and leaves the first recording intact. `video-stop` with
  nothing recording says so and doesn't crash.

## Traps

⚠️ **`run-code --filename` wraps the file as `(<contents>)(page)`, so a trailing semicolon after the
closing brace is a `SyntaxError`.** **Prettier adds one.** Given the prettier-on-save hook in this
setup, **every demo script will break unless the file is excluded from formatting.** Add it to
`.prettierignore`.

⚠️ **The CLI writes a `.playwright-cli/` directory of snapshots and console logs into the current
working directory.** It will land wherever you happened to be. Run from the scratchpad, and clean up.

**There is never an audio track**, so any voiceover is a separate ffmpeg mux — see `voiceover.md`.
