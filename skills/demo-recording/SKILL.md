---
name: demo-recording
description: Records a product demo video of a running app — screen capture, narration, and assembly into something a client can watch and forward. Use when asked to record a demo, make a walkthrough or feature clip, produce a video for a handover or a PR, or show a client what was built. Drives the real app rather than mocking it, and treats the client's own audience as the real viewer.
---

# Demo recording

**The client is not the audience. The client is a re-demoer.**

They will show this to their boss, their board, an investor, or their own customers — **without you
there, and without the ability to recover when something goes wrong.** Every decision below follows
from that: the video has to survive being forwarded and watched cold by someone who wasn't in the
meeting.

**The principle worth keeping from the donor skill: evidence means USING THE PRODUCT, not running
tests.** A green test suite is not a demo. Drive the real app.

## Pick the mode first

| Mode            | For                                                                      | Length  | Narration                 |
| --------------- | ------------------------------------------------------------------------ | ------- | ------------------------- |
| **Clip**        | One flow, for a PR, a Slack message, or "here's the thing you asked for" | 20–60s  | None — it's watched muted |
| **Walkthrough** | Handover. The client learns the product and forwards it to their team    | 3–5 min | Yes, with chapters        |
| **Pitch reel**  | The client shows their board or investors                                | 60–90s  | Yes, highest polish       |

**Most requests are a Clip.** Reaching for a narrated walkthrough when someone wanted a
fifteen-second proof that checkout works wastes an afternoon.

⚠️ **And sometimes the answer is no demo at all.** Skip it outright for docs-only, config-only,
CI-only, test-only, or a pure internal refactor. There is nothing to show, and manufacturing
something to show is busywork.

**A fix demos differently from a feature.** For a feature, show the hero moment. For a bug fix, show
**before and after** — and if the broken state can't be reproduced any more, capture the fixed state
and _describe_ what was broken rather than staging a fake failure.

⚠️ **The mode decides whether narration is worth doing at all.** A clip embedded in a PR is watched
with the sound off, so narration is wasted effort and burned-in captions are not.

### You already have both halves of this

**Captured** demos come from driving the real app — `references/capture-web.md`. Clips and
walkthroughs are captured.

**Composed** demos come from a Remotion + TTS pipeline — pitch reels are composed. ⚠️ **The
architecture that makes this work: narration is generated first, each clip measured with `ffprobe`,
and the resulting timings drive the visual layout.** Audio owns the timeline, not the other way
round. Build it the other way and every script edit forces a re-timing pass by hand. See
`references/voiceover.md`.

⚠️ **The two halves rarely meet.** Capture tooling and composition tooling tend to live in different
projects and never connect, which is why a folder of numbered E2E screenshots is such a common
dead end — it's the path stalled halfway. **The connective tissue this skill provides is the full
route: acceptance map → shot list → captured footage → narration script → rendered video.**

## Workflow

### 1. Make the app demoable before you record

⚠️ **This is where demos are won, and it happens before the recorder starts.**

- **Seeded data at plausible volume.** A dashboard with three rows of "Test Test" proves nothing; the
  same dashboard with a few hundred realistic rows proves the system is real. **Seeded demo data is
  the single highest-leverage thing here and it isn't a feature at all.**
- ⚠️ **But not data that could be mistaken for real customers.** Plausible, obviously fictional.
- **A known-good account and a known-good starting URL.** Open on the most impressive screen, not an
  empty dashboard.
- **Walk the path once manually.** Find the slow load, the empty state, the console error — before
  the recording finds them for you.
- **A screen on the path that looks generated gets fixed first, as its own change.** Do it through
  `frontend`, or through **Unslop**'s polish mode where it's installed. Never restyle in the
  recording branch: the demo should show code that shipped, not a costume.

Many projects already have one-click role logins and demo seed commands. **Look for them before building anything.**

### 2. Write the path before you record it

⚠️ **Look for an acceptance map first.** A file like `docs/<client>-acceptance-map.md` — a table of
_client-asked feature → where it lives in the UI → what it does in plain language → verified or
dev-only_ — **is a demo shot-list in disguise.** It already names the exact screen for each promised
feature and flags what's live. If one exists, the shot list is most of the way written. Numbered
storyboard screenshots from a previous QA pass serve the same purpose.

Decide the exact sequence of screens and actions, and what each one demonstrates. **A demo recorded
by exploring is a demo with hesitation in it**, and hesitation is the thing viewers read as "this
product is confusing."

For a narrated mode, **write the script first and drive the UI to match it.** Narrating to existing
footage means either rushing or padding, and both are audible.

⚠️ **Don't narrate what's already on screen.** Redundant narration competes with reading rather than
adding to it. The screen shows _what_; the voice says _why it matters_.

### 3. Record

- **Web** → `references/capture-web.md`. The default is Playwright's bundled CLI, which records
  natively and can annotate each action with a callout.
- **Mobile, terminal, or whole-desktop** → `references/capture-other.md`.

**Hard rules while recording:** no errors on screen · no spinner longer than a beat · **no mouse
hunting** · no dead air · nothing you'd apologise for. If any of those happen, re-record — it costs
two minutes and it's the difference between a demo and an excuse.

### 4. Narrate, if the mode calls for it

`references/voiceover.md` covers the options, what still sounds synthetic, and how to sync narration
to picture.

⚠️ **A demo narrated by an obviously robotic voice is worse than a silent one** — it cheapens the
product it's selling.

### 5. Assemble

`references/assembly.md` — trimming dead time, captions, chapters, encoding that keeps text legible,
and where to put the file so the client can actually forward it.

⚠️ **Forwardability beats production value.** A perfect video the client can't easily send to their
boss has failed at the only job that mattered.

### 6. Watch it back before you send it

The whole thing, at normal speed, with the sound as the client will hear it.

⚠️ **Then fix the worst moment, before adding anything.** A good moment is evidence about the feature
shown; **a bad moment is evidence about the whole system's reliability**, and a skeptical evaluator
is right to weight it that way. Add the re-demoer constraint and it's decisive — the defect becomes a
question the client cannot answer. **Cuts are cheap, additions are not: shorten to remove a weak
moment, don't lengthen to add a strong one.**

**And choose the last frame deliberately**, held static and silent for two to four seconds. It's what
gets described afterwards, and it's the still that ends up in their deck.

### 7. Hand over more than the file

⚠️ **The two highest-leverage things here are not video techniques.**

**Write the paragraph they send with it** — three or four sentences, in their voice, addressed to
_their_ audience. The re-demoer's hardest job isn't playing the video, it's framing it. If you don't
write that, they will write a worse one, and theirs is the first thing the boss reads.

**Give them the three questions their boss will ask, with answers.** They will be asked something
they can't answer; pre-empting it is the difference between looking in command of the project and
looking like a messenger.

## Non-negotiables

- ⚠️ **Never record against production with real customer data.** Same rule as `e2e-testing`: a demo
  is a recording that gets forwarded, so a real customer name on screen leaves the building
  permanently. Use seeded data, always.
- **Drive the real app.** No mockups presented as working software, no faked responses. If something
  isn't built, don't imply it is.
- ⚠️ **Never show an error, a stack trace, or a debug overlay.** One bad moment does more damage than
  several good ones repair.
- **Re-record rather than narrate an apology.** "Ignore that, it's just the dev environment" is the
  most expensive sentence in a demo.
- **Choose the last frame deliberately.** It's what gets described afterwards.
- **Suppress notifications before recording.** A Slack message from another client appearing on
  screen is a confidentiality incident, not just an embarrassment.
- ⚠️ **Never put demo credentials in a client-side bundle.** One project here shipped its one-click
  demo logins with **hardcoded credentials in the public bundle**, gated only by hostname —
  **hostname-gating does not keep secrets out of a build the browser downloads.** Mint short-lived
  demo sessions server-side, and keep tokens in env vars with a `: "${VAR:?}"` guard so they never
  reach git.
- ⚠️ **Don't upload a client's unreleased product to an anonymous public file host.** The donor
  skill's flow uploads to litterbox/catbox — fine for a public open-source PR, wrong for work under
  NDA. See `references/assembly.md` for delivery options.
- **Never fabricate a placeholder image or video URL.** If capture or upload fails, report the
  failure. A link to something that doesn't exist is worse than no artifact.
- ⚠️ **Never demo something that doesn't actually work.** If a flow is faked and the boss asks the
  client to show them live, the client is humiliated — that damages the relationship, not just the
  deal. It outranks every other rule here.
- ⚠️ **Never apologise on camera.** "Ignore that, it's just the dev environment" buys goodwill in a
  live meeting because you're there to contextualise it. **In a forwarded video it is a permanent,
  on-the-record confession** — and it converts something the viewer might never have noticed into an
  admission that the team knows it's unfinished. Re-record instead.
- ⚠️ **Address the final audience, not the client.** A video that opens "here's this sprint's build"
  cannot be forwarded to a board. This is the single highest-value change to how most demos are made.
- **Test the share link from a logged-out incognito window.** Every time. "You need permission" when
  the board member clicks is the most common way this whole exercise fails.
- **Say what the demo does not cover**, so nobody mistakes the recorded path for the whole product.

## Companions

**Standalone.** Pairs with `e2e-testing` — the same Playwright and Maestro drivers, pointed at capture instead of assertion — and with `documents` when the demo ships alongside a written deliverable.

**Third-party, optional:** **Unslop** cleans up a generated-looking screen before you record it. Its story video is a before-and-after reel of a redesign. That's a design artifact, not a product demo, so use it only when the redesign is the thing being shown.

## References

- `references/capture-web.md` — Playwright's native video recording, action callouts, chapters, and
  the viewport and cursor settings that make it look intentional.
- `references/capture-other.md` — iOS Simulator, Android, terminal, and whole-desktop capture, plus
  the checklist for making a Mac presentable.
- `references/voiceover.md` — narration: which voices still sound synthetic, local versus hosted,
  syncing to picture, and how to write for the ear.
- `references/assembly.md` — trimming, captions, chapters, encoding for legible text, and delivery.
- `references/craft.md` — structure, length, pacing, demo data, and what never to do.

> **Verified August 2026.** Version-pinned claims should be re-checked before relying on them.
