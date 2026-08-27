# Assembly and delivery

Turning raw capture into something a client forwards. **Every command here was run and verified**
against a real screen recording — measured, not recalled. ffmpeg 9.0.1.

## Contents

- Three things that break copied snippets
- Cutting dead air
- Encoding, and the rule that contradicts everything
- Captions
- Chapters
- Title cards and branding
- Zoom and highlight
- GIF, and why it's mostly obsolete
- Delivery
- The default pipeline

## Three things that break copied snippets

⚠️ **1. `brew install ffmpeg` in 2026 is a slim build.** Homebrew split the formula — the installed
one has 11 dependencies, `ffmpeg-full` has 47. **No libass, no freetype, no libwebp**, which means
**every burned-in-caption and title-card snippet you find online fails**:

```
$ ffmpeg -filters | rg 'drawtext|subtitles|ass'
NONE FOUND
```

Two ways out: `brew install ffmpeg-full` (keg-only, needs an explicit PATH entry), or **render text
with Pillow into transparent PNGs and `overlay` them**. The Pillow route was tested end to end and
**looks better than libass defaults** while giving exact control over font, radius, shadow, and brand
colour. **Prefer Pillow** — no install prompt, no keg-only path mess, on-brand by construction.

⚠️ **2. `-vsync` was removed in ffmpeg 9.0.** `Unrecognized option 'vsync'`. Use **`-fps_mode`**
(`cfr` / `vfr` / `passthrough`). Most advice online still says `-vsync`.

⚠️ **3. `clip()` is not in ffmpeg's expression evaluator.** Use `min()`/`max()`.

## Cutting dead air

**`freezedetect` works well — but its default threshold is roughly 10× too loose for screen
capture**, because a cursor moving across a static page falls below it. Measured against a clip with
known dead air at 22–33s and 48–56s:

| `n`             | result                                     |
| --------------- | ------------------------------------------ |
| 0.003           | one bogus 8s "freeze" over active footage  |
| 0.001 (default) | **flagged the entire timeline**            |
| 0.0001          | **exactly 22–33 and 48–56. Nothing else.** |

```bash
ffmpeg -i in.mp4 -vf "freezedetect=n=0.0001:d=1.5,metadata=mode=print:file=freeze.txt" -map 0:v -f null -
```

⚠️ **`n` is source-dependent — calibrate, don't hardcode.** Real capture has encoder noise a synthetic
source doesn't. Run at 0.001, 0.0003, and 0.0001 and pick the run flagging **10–40% of the clip**.
The detect pass runs at ~10× realtime, so it's cheap.

Note `freezedetect` measures whole-frame mean difference, so **a spinner in one corner won't prevent
a freeze detection** — usually what you want, since a spinner _is_ dead air.

**Hard cuts are correct for screen content.** Keep ~0.4s of the dead stretch each side. The viewer's
brain accepts the jump because the UI state changed — **which is why screen demos don't need
crossfades.**

⚠️ **Skip `xfade` mid-flow** — crossfading two text screens produces a moment of double-exposed
illegible text. Only between chapters.

**Speed-ramping through dead air** is the honest alternative when the wait _is_ the point ("it
processes 40k rows in twelve seconds") — `setpts=(PTS-STARTPTS)/8`.

⚠️ **Stitching takes: `concat` + `-c copy` on differing geometry silently produces a broken file.**
The container reports one resolution for the whole thing while the second take renders squashed or
black. **Only stream-copy segments you produced yourself with identical settings**; normalize real
takes on ingest with `scale`/`pad`/`setsar`/`fps`.

## Encoding, and the rule that contradicts everything

⚠️ **Never downscale a screen recording. This is the most valuable finding here.** Measured on 1440p
source at crf20, SSIM taken on a cropped text region:

| output               | size    | text SSIM   |
| -------------------- | ------- | ----------- |
| **native 2560×1440** | 3398 KB | **0.99858** |
| 1920×1080 lanczos    | 2683 KB | 0.98337     |
| 1280×720 lanczos     | 979 KB  | 0.96648     |

**Downscaling to 1080p increases text error ~12× to save 23% of file size**, and the scaling filter
is irrelevant — the loss is from resampling glyphs, not the kernel.

Now compare native at crf23 (2419 KB, 0.99780) against 1080p at crf20 (2607 KB, 0.98338): **native
at a higher CRF is simultaneously smaller and dramatically sharper.**

> **When a screen recording is too big, raise CRF. Never lower resolution.**

⚠️ **Never use the hardware encoder for screen content.** `h264_videotoolbox` produced a file **3.7×
larger than x264 with worse quality on every metric** — Apple's encoder is tuned for camera footage,
and on mostly-static content its rate control wastes enormous bitrate. "Use videotoolbox for speed"
is common advice and it is wrong here.

Two more from the sweep: **`-tune stillimage` makes files bigger, not better** (+36% size for
+0.0002 SSIM). And **yuv444p was smaller _and_ sharper** than yuv420p at the same CRF — but it breaks
Safari, QuickTime, and most hardware decoders, so it's a real win you cannot cash in.

**AV1 genuinely wins on quality-per-byte** — svt-av1 at crf40 is half the size of x264 crf20 at
better text SSIM. **But delivery beats size.** Safari only decodes AV1 with a hardware decoder, and
your client's boss on a 2019 Intel MacBook gets nothing. HEVC needs `-tag:v hvc1` and has patchy
Firefox support.

**Ship H.264:**

```bash
-c:v libx264 -preset slow -crf 20 -pix_fmt yuv420p -profile:v high -movflags +faststart
```

⚠️ **`+faststart` is not optional** — verified, it moves the `moov` atom from byte 3,196,192 to byte
36, which is the difference between a browser streaming immediately and downloading the whole file
first.

**Realistic size: a 90-second 1440p demo with scrolling lands at 8–25MB** at crf20. Scrolling
segments dominate.

## Captions

⚠️ **Burn them in, and the reason isn't "people watch muted."** It's that **soft subtitles are
effectively invisible in the way a client actually opens the file.** A `mov_text` track muxes fine —
but QuickTime doesn't enable it by default, **Chrome's built-in player doesn't render it at all**,
and Slack's preview doesn't. A sidecar VTT only works on a page you control with a `<track>` element,
which is not what happens when your client forwards an attachment.

The chain is: client gets file → forwards to boss → boss opens in whatever → **no captions.**
Burned-in survives every hop, including the screen-recording-of-your-video someone pastes into a
deck.

**Emit a sidecar `.vtt` as well** — it costs nothing and it's what YouTube and Vimeo want.

```bash
ffmpeg -i demo.mp4 -vn -ar 16000 -ac 1 -c:a pcm_s16le vo16.wav
whisper-cli -m ~/.cache/whisper/ggml-large-v3-turbo.bin -f vo16.wav -l en \
  -ovtt -osrt -oj -of cap --max-len 42 --split-on-word -np
```

**17.2s of audio transcribed in 1.6s — ~10× realtime, perfect accuracy including domain nouns.**
`--max-len 42 --split-on-word` is what gives sane one-line captions instead of paragraph blobs; `-oj`
gives millisecond offsets to drive overlays from. whisper-cli only reads flac/mp3/ogg/wav, so the
extract step is mandatory.

**For a scripted demo, skip whisper entirely and build cues from the known text** — see
`voiceover.md`. A 90-second demo has about twelve cues.

**Styling that worked at 1440p:** 52px (~3.6% of frame height), white on black at 78%, 16px corner
radius, 28px padding, bottom-anchored 70px up. ⚠️ **Verify the caption band isn't covering a nav bar**
— screen recordings often have real UI near the bottom edge.

## Chapters

These genuinely work, and ffmpeg writes **both** the Nero-style `chpl` list (VLC) and a real `chap`
chapter track (QuickTime), which is why it works in both.

```bash
ffmpeg -i in.mp4 -i chapters.txt -map_metadata 1 -map_chapters 1 -c copy -movflags +faststart out.mp4
```

⚠️ **Chapters must be contiguous and gapless** — a gap makes some players ignore all of them.

⚠️ **YouTube does not read MP4 chapter atoms.** YouTube chapters come from timestamps in the video
_description_ — first must be `0:00`, minimum three, minimum 10s each. Generate both from the same
list.

For 90 seconds chapters are noise; **worth it from about four minutes up.** But since they come free
from the data that already names your cut segments, emit them anyway.

## Title cards and branding

**Pillow plus ffmpeg produces a genuinely presentable title card** in about a second of compute and
~20 lines — dark card, 96px title, 44px subtitle, thin brand accent bar. It reads as designed, not
generated.

```bash
ffmpeg -loop 1 -t 2.5 -i title.png \
  -vf "fps=30,fade=t=in:st=0:d=0.4,fade=t=out:st=2.1:d=0.4,format=yuv420p" \
  -c:v libx264 -preset veryfast -crf 18 card_in.mp4
```

⚠️ **Why this beats a video editor: the card is generated from the same metadata as the filename, the
chapter list, and the delivery email — one source of truth.** Open an editor and you're hand-typing
the client's name into a title, **which is exactly the step that ships "Acme" to Contoso.**

Keep cards at **2.5s** (2s of readable hold plus fades), and generate at the video's native
resolution so you don't force a scale pass.

## Zoom and highlight

⚠️ **`crop` cannot animate a zoom.** Its `w`/`h` expressions are evaluated **once at filter-configure
time**, so a time-varying crop either errors or silently does nothing. (`x`/`y` _do_ evaluate per
frame, so you can pan but not zoom.) Use `zoompan` — where **`d=1` is mandatory** (the default of 90
holds each input frame for 90 output frames, giving you a slideshow) and **`s=` and `fps=` must be
set explicitly** or it silently downscales to hd720/25fps.

**Spotlight beats a box** and is worth automating — dim everything, restore the region:

```bash
[0:v]split[base][hi];[base]colorlevels=rimax=0.55:gimax=0.55:bimax=0.55[dim];
[hi]crop=2030:90:460:560[reg];[dim][reg]overlay=460:560:enable='between(t,1,3)'[v]
```

One chain, needs only a rectangle and a time range, costs nothing at encode. `drawbox` also works but
**looks like a bug-report annotation.**

⚠️ **Don't automate animated zoom.** It needs pixel coordinates you can only pick by watching, it
softens text (at 2× on 1440p you're upscaling 1280×720), and it costs **~8× bitrate**. Opt-in flag at
most. If you know you'll zoom, capture at 2× retina so there are real pixels to spend.

## GIF, and why it's mostly obsolete

⚠️ **GitHub accepts MP4, MOV, and WEBM uploads in issues, pull requests, and discussions** — 10MB on
free plans, 100MB on paid. **The "post a clickable GIF that links to the MP4" pattern is dead there.
Drag the MP4 in.**

⚠️ **But README markdown is different.** GitHub's docs cover embedding **images** in `.md` files and
say nothing about video — **a video committed to the repo and referenced from a README will not
play.** For a README, GIF or a poster image linking out is still the only thing that works.

**The size penalty is brutal.** Measured on a 7-second scroll — full-frame motion, the realistic
worst case:

| format                             | size        |
| ---------------------------------- | ----------- |
| GIF 1000px 15fps                   | **9799 KB** |
| GIF 1000px 12fps                   | 8142 KB     |
| **same 7s as H.264 @1000px crf22** | **599 KB**  |

**A GIF is ~14× the size of the equivalent MP4**, and a 7-second scroll already hits GitHub's 10MB
image ceiling. On low-motion content GIFs are fine (a 10s static-page clip was 179KB).

> **GIF only for short, low-motion, no-scrolling clips. Anything with scrolling, don't.**

**fps and width are the only levers that matter** — halving fps roughly halves the file. **Don't
install gifski**: it's better, but GIF is now a README-only path and a Rust dependency for the rarest
output isn't worth it.

## Delivery

Ranked by **can the client forward this without thinking:**

**1. Direct file, under ~25MB — the default.** Nothing to sign into, works offline, works pasted into
a deck. Gmail attaches up to 25MB. **This is why the encoding rules above matter** — they're what
keeps a 90-second demo under the attachment ceiling.

**2. Vimeo, above ~40MB or for embedding.** The only hosted option that looks like a deliverable —
clean player, no recommendations, real privacy controls, custom thumbnail.

⚠️ **Avoid S3 presigned URLs.** They **expire — 7 days maximum with SigV4** — and an expired link in a
forwarded email six weeks later is worse than no link. If you use S3, use a long-lived object with an
unguessable key or CloudFront.

⚠️ **Skip YouTube unlisted for client work.** It's free and permanent, but it surrounds your
deliverable with recommendations and ads, and "unlisted means anyone with the link" is a hard
conversation with a client's security team.

**Loom** has the best forwarding UX but puts _your_ branding on your _client's_ deliverable and
implies "quick internal thing" — the opposite of a paid deliverable.

⚠️ **Name the file properly.** `acme-consignments-demo-2026-08-26.mp4`, not `FINAL.mp4` or `screen
recording 2026-08-26 at 14.32.05.mov`. **The filename is what appears in the boss's inbox.** One-line
change, disproportionate effect.

## The default pipeline

Six passes, **15 seconds of wall clock for a 67-second 1440p source.** At that speed, everything
deterministic should be automated.

1. **Detect dead air** (calibrate `n`).
2. **Cut it, normalize to CFR 30.**
3. **Burn captions and watermark.**
4. **Intro and outro cards.**
5. **Chapters plus faststart** (stream copy).

Keep intermediates at **crf16** so the final crf20 pass isn't compounding generation loss — only the
last two passes matter for output quality.

**Automate:** dead-air cutting (the biggest single quality win — 67s → 49s, and a demo with no
waiting in it feels like a different product) · encode settings · caption generation and burn-in ·
title card and watermark · a sensible filename · VFR normalization on ingest.

**Don't automate for a 90-second video:** animated zoom · crossfades · chapters as a feature · GIF
export.

⚠️ **The closing point, and it's the important one: the biggest determinant of whether a client
forwards the video is whether the _recording_ had dead air, misclicks, and hunting in it.**
Post-production can cut a twelve-second page load. **It cannot fix a demo where the operator didn't
know where the button was.** Spend more effort on the capture script than on the assembly.
