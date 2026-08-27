# Voiceover

Narration: which voices still sound synthetic, how to sync to picture, how to write for the ear, and
the audio assembly. Verified 2026-08-26.

## Contents

- Three findings that shape everything
- Which voices actually pass
- Local options
- Cloning, and the terms problem
- Syncing to picture
- Writing for the ear
- Captions
- Audio assembly

## Three findings that shape everything

⚠️ **1. ElevenLabs is no longer the quality leader, and it is by far the most expensive.** On blind
pairwise human preference, Cartesia Sonic 3.6 leads at **1284.9 Elo**; Speechify Simba 3.2 is second
at **1238.2 and costs $10 per million characters**. Eleven v3 sits at **1178.3 and costs $165–182
per million** on published self-serve plans. That's a **16× price gap in the wrong direction**.

**This matters here specifically, because the existing Remotion pipeline uses ElevenLabs.** Worth
revisiting on the next project.

**2. At twenty client videos a year, character pricing is irrelevant.** Twenty three-minute demos is
about 50,000 characters — **$0.50** at Speechify, $1.81 at Gemini 3.1 Flash TTS, **$0.00** at Google
Chirp 3 HD. The real cost is the monthly plan floor. **Optimise for quality and pipeline friction,
never for character price.**

⚠️ **3. Word-level timestamps are the wrong tool for demo sync.** Generate each narration beat as its
own file, read its duration with `ffprobe`, and drive the UI to that duration. Exact sync, no
alignment step, and **a perfect caption file for free because you already know the text.**

**The existing Remotion pipeline already does exactly this** — one MP3 per paragraph, measured with
`ffprobe`, emitting a timing file the composition reads. That instinct was right. Keep it.

## Which voices actually pass

| Model                           | Elo    | $/1M chars    |
| ------------------------------- | ------ | ------------- |
| **Cartesia Sonic 3.6**          | 1284.9 | $49           |
| **Speechify Simba 3.2**         | 1238.2 | **$10**       |
| ElevenLabs v3 Conversational    | 1216.3 | $50           |
| **Gemini 3.1 Flash TTS**        | 1210.7 | ~$0.03/min    |
| ElevenLabs v3                   | 1178.3 | $165–182 list |
| OpenAI TTS-1-HD                 | 1109.4 | $30           |
| **Chatterbox HD** (local)       | 1092.9 | **$0 local**  |
| **Kokoro 82M** (local)          | 1060.0 | **$0 local**  |
| Google Chirp 3 HD               | 1056.4 | free 1M/mo    |
| Azure Neural                    | 1031.3 | $15           |
| _Polly Neural / Google Neural2_ | ~890   | —             |
| _Polly Standard_                | 818    | —             |

**Where the tell still is:**

- **Gone above ~1200.** A client won't clock these as synthetic in a 90-second demo.
- **Subtle at 1100–1200.** The giveaway is **uniform sentence rhythm** — every sentence lands with
  the same energy. Over three minutes a listener notices without being able to name it.
- **Obvious below ~1050.** Fine for an IVR, not for something forwarded to a CEO.
- ⚠️ **Below ~950 is the "worse than no narration" zone.** Every Google legacy tier, Polly Neural and
  Standard, XTTS v2, Piper.

⚠️ **The arena measures short clips of generic sentences.** Demo narration has three failure modes it
doesn't test: drift across a continuous three-minute read, **mispronouncing the client's product
nouns**, and inconsistent energy between separately-generated beats. Per-beat generation helps the
first and hurts the third — so **pin the model and voice and generate every beat in one run.**

**DEFAULT: Speechify Simba 3.2, Starter, $10/month.** Second-highest quality, cheapest serious
option, and **word-level speech marks in the plain REST response with no WebSocket plumbing** — the
least friction of any vendor.

**Deviations:** absolute top quality → Cartesia Sonic 3.6 at $5/mo, accepting a WebSocket for
timestamps · zero subscription → Gemini 3.1 Flash TTS at ~$0.03 per finished minute, no plan floor ·
drafts → local.

⚠️ **Amazon Polly is ruled out**: speech marks work on neural, long-form, and standard but **not on
the generative engine** — so its only listenable tier is also the only one that can't give you
timing. ⚠️ **OpenAI has no timestamps at all**, its single biggest disqualifier here. ⚠️ **PlayHT is
effectively unreachable** — `play.ht` has no A record and `docs.play.ai` served an expired
certificate. Don't build on it.

## Local options

**Kokoro-82M is the local default** — Apache-2.0, 82M params, and **1060 Elo puts it above Azure
Neural and level with Chirp 3 HD**, which is remarkable for a free model. Fastest thing available.
Run it through `mlx-audio` on Apple Silicon.

**Chatterbox (Resemble) is the local quality pick** — MIT, ~1093 Elo, zero-shot cloning, native
`device="mps"`. Output carries an imperceptible watermark.

⚠️ **Avoid F5-TTS**: the code is MIT but **the released checkpoints are CC-BY-NC**, which rules it out
for a paid client deliverable. ⚠️ **Avoid Piper** — flat, and its maintainers are actively seeking
replacements.

**The honest gap:** Kokoro at 1060 against Sonic 3.6 at 1285 is a **225-point difference, and it is
audible.** Local is _good_, not _indistinguishable_.

**So: local for internal clips, PR walkthroughs, and drafts you'll iterate on ten times. Hosted for
anything a client sees.** The saving doesn't justify a visible step down on the deliverable — local
wins on iteration speed and privacy, not cost.

## Cloning, and the terms problem

**Is a clone good enough?** Technically yes — a professional-grade clone is indistinguishable for a
three-minute scripted read.

**Is it worth it? For twenty videos a year, no.** A cloned voice buys personal brand continuity,
which matters when the client is buying _you_. But **the viewers are the client's stakeholders, who
have never met you and don't know the voice is meant to be yours.** You'd pay setup cost and
per-video quality risk for a signal nobody receives.

⚠️ **The terms are the real problem, and ElevenLabs' grant is unusually broad.** Their terms take "a
license to use, reproduce, modify, adapt, publish, translate, create derivative works from,
distribute, publicly or otherwise perform and display… your voice," and that licence is **"perpetual
and irrevocable," "worldwide," and "sub-licensable, through multiple tiers."** That is a real
decision, not boilerplate.

Also worth knowing: ⚠️ **free tiers forbid commercial use** (ElevenLabs Free and Cartesia Free both
explicitly) — client work needs a paid tier · **ElevenLabs professional cloning is self-only**, so
you cannot clone a client's founder even with their consent, a request that will eventually come up ·
**Speechify requires verified rather than asserted consent**, where the speaker reads an issued
phrase that is retained as the record, which is the cleanest model if a client ever asks whether the
workflow is above board · and ⚠️ **OpenAI's usage policy requires disclosing to end users that the
voice is AI-generated.** A single line in the description costs nothing and forecloses an awkward
conversation.

**Recommendation: stock voice, paid tier, disclosure line.** Revisit only if you start fronting
videos personally.

## Syncing to picture

**Script first, drive the UI to match. It is not close.**

The UI is the thing you control programmatically; the audio has a fixed duration. **Drive the
controllable thing from the fixed thing.** Deterministic, re-runnable, and when the client wants a
copy change you regenerate one beat and re-record.

Recording the UI first and narrating to it is how humans do it and it's the worst option here — you
end up with a script 8% too long, so you either speed up the read (audible) or add awkward pauses.

```bash
dur=$(ffprobe -v error -show_entries format=duration -of csv=p=0 beat_03.wav)
```

**That duration is both the dwell time for the UI action and the caption timing.** No alignment, no
timestamps API, no ASR.

**Timestamp support, where you do need it** (word-synced highlighting, or cutting on a specific
word):

| Vendor             | Granularity          | Mechanism                                                                                                                             |
| ------------------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Cartesia**       | word **and phoneme** | ⚠️ WebSocket endpoint only                                                                                                            |
| **ElevenLabs**     | **character**        | `/with-timestamps`. Use `normalized_alignment`, not `alignment` — it maps to what was actually spoken after the engine expanded "3.5" |
| **Speechify**      | word                 | `speech_marks` in the plain REST response                                                                                             |
| **Azure**          | word                 | ⚠️ DragonHDOmni only; plain DragonHD does not emit boundaries                                                                         |
| **Google**         | explicit marks only  | `<mark name="beat_03"/>` + `TimepointType=SSML_MARK`. Neatly, `<mark>` is **excluded from the billable character count**              |
| **OpenAI, Gemini** | **none**             | —                                                                                                                                     |

## Writing for the ear

**Written-good and spoken-good are different crafts.** Written prose can carry subordinate clauses
because the reader can back up. A listener cannot.

- **8 to 14 words per sentence.** One idea each. **If a sentence needs a comma to survive, it's two
  sentences.**
- **Subject and verb in the first four words.**
- ⚠️ **No em-dashes.** Both the strongest AI tell in writing _and_ an ambiguous pause of
  unpredictable length in TTS. Use a period.
- **Contractions always.** Uncontracted forms read as stiff in speech even where they look neutral
  on the page.
- **Second person, present tense, active.**
- **Cut on sight:** simply, just, easily, seamlessly, effortlessly, powerful, robust, leverage,
  streamline, comprehensive, cutting-edge, unlock, empower, dive into, let's take a look, in this
  video we'll, welcome to. **And nearly every adverb** — if the verb needs one, pick a better verb.

⚠️ **Never open with "In this video we'll…"** Open on the problem or the outcome in one sentence,
then show it.

**Numbers and units — write them the way you want them read**, because engines normalise differently
and the failure is always audible: "twenty-four seven" not "24/7" · "three point five" not "3.5" ·
"milliseconds" not "ms" · "two hundred OK" not "200 OK". Decide per acronym whether it's spelled or
said — "A P I" and "S Q L" spelled, "REST" and "JSON" said.

⚠️ **Synthesise the client's product name on its own and listen before generating anything else.
This is the highest-value thirty seconds in the whole process.**

**Pacing:** target **140 words per minute** — below conversational 160–180, because the viewer is
also reading a screen. That's roughly **840 characters per minute**, so a three-minute demo is about
2,500 characters. **Read the script aloud yourself first; if you run out of breath, the sentence is
too long.** That catches more than any other check.

**Aim for about 60% narration and 40% silence.** New operators over-narrate by roughly double, and
0.6–1.0 seconds at each transition lets the viewer's eye catch up.

**Steer the delivery in natural language** where the vendor supports it — OpenAI's `instructions`,
Azure's `mstts:express-as`. "Calm, confident, unhurried. Like explaining to a colleague, not
presenting to a room." Underused, and it moves the needle more than switching models one rung up.

## Captions

⚠️ **Don't use ASR to generate captions when you already know the script.** Whisper transcribes at
maybe 96% accuracy, and **the 4% it gets wrong is concentrated in exactly the words that matter** —
the product name, the domain jargon. Since the pipeline generates each beat from known text with a
measured duration, **build the SRT directly from that.** 100% accurate, zero cost.

Use `whisper-cli` for two other things: verifying the TTS actually said what you wrote, and
captioning any human-narrated segment.

```bash
whisper-cli -m ~/.cache/whisper/ggml-large-v3-turbo.bin -f narration.wav -osrt -ml 42 -sow -of demo
```

`-ml 42` caps line length at the standard broadcast width. The model is already downloaded.

⚠️ **The muted-viewing rule shapes the narration, not just the captions: every claim the narration
makes must have a visible correlate on screen.** If the voice says "it validates the tax ID against
the registry," the validation result must be visible — otherwise that information does not exist for
most of the audience. **Captions are the backstop, not the fix.**

⚠️ **Blocker worth checking first: a slim ffmpeg build has no libass, so the `subtitles`,
`ass`, and `drawtext` filters do not exist. Burning captions in will fail.** Two ways out:

1. `brew install ffmpeg-full` — the clean fix, keg-only at `/opt/homebrew/opt/ffmpeg-full/bin/ffmpeg`.
2. Mux soft subtitles with `-c:s mov_text`, which works today — but **not in Slack or LinkedIn
   autoplay**, so it doesn't solve the social case.

**Ship both** a clean `demo.mp4` plus `demo.vtt` for real players, and a `demo-social.mp4` with
captions burned in for anywhere with no caption UI.

## Audio assembly

**Build the narration from per-beat files with explicit gaps:**

```bash
ffmpeg -f lavfi -i anullsrc=r=24000:cl=mono -t 0.8 -c:a pcm_s16le gap.wav
{ for f in beat_*.wav; do printf "file '%s'\nfile 'gap.wav'\n" "$f"; done; } > list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy narration.wav
```

⚠️ Concat with `-c copy` requires **identical sample rate, channel layout, and codec** across every
input — generate the gap at whatever rate the TTS returns (24000 mono is typical; check `ffprobe`).

⚠️ **Two-pass loudness normalisation. One-pass `loudnorm` is a dynamic mode that pumps on speech.**

```bash
ffmpeg -i narration.wav -af loudnorm=I=-16:TP=-1.5:LRA=11:print_format=json -f null - 2>&1 | tail -14
# then apply the measured values with linear=true
```

⚠️ **Target -16 LUFS with -1.5 dBTP, not the -24 broadcast default** — -24 is far too quiet on a
laptop or phone. -16 is the spoken-web convention, close enough to YouTube's -14 that it barely gets
touched. Add `highpass=f=80` to remove room rumble if any audio is human-recorded.

**Mux onto the silent capture with pads at each end:**

```bash
ffmpeg -i screen.mp4 -i narration_norm.wav -filter_complex "\
[0:v]tpad=start_duration=0.5:start_mode=clone:stop_duration=1.5:stop_mode=clone[v];\
[1:a]adelay=500|500,apad[a]" -map "[v]" -map "[a]" -shortest \
-c:v libx264 -crf 18 -preset slow -pix_fmt yuv420p \
-c:a aac -b:a 192k -movflags +faststart demo.mp4
```

`tpad … clone` holds the first frame so the video doesn't start mid-motion and holds the last so it
doesn't cut dead on the final word. **`-pix_fmt yuv420p` is required** for Slack, QuickTime, and
every social platform, and **`+faststart`** puts the moov atom first so it streams instead of fully
downloading.

⚠️ **Don't put music on a client product demo.** It fights the narration for the same frequency band,
it dates the video within a year, and it reads as marketing rather than as a work product. The only
case is a version that autoplays muted on social — where the music is doing nothing anyway.
