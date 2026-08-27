# Demo craft

What to record and why most demos fail. The mechanics are solved; this is the part that isn't.

⚠️ **There is essentially no research on product demo videos specifically.** What follows draws on
instructional-video and multimedia-learning research, which transfers partially. The transfers are
marked. Where something is craft, it says so.

## Contents

- The re-demoer constraint
- Structure
- Length is not the lever
- The first ten seconds
- The worst moment and the last frame
- What to show versus what to say
- Demo data
- Pace
- Never do these, ranked
- Recording craft
- The artifact that survives

## The re-demoer constraint

**The video is watched by someone you will never meet, with no narrator present, and it is the
client's credibility on the line.** Three consequences most demo advice misses:

1. ⚠️ **Anything the video cannot explain becomes a question the re-demoer cannot answer.** A visible
   error isn't just ugly — the boss asks "what was that?", the client wasn't there, and the answer is
   silence. **This mechanism drives the entire ranking below.**
2. ⚠️ **Verbal context does not survive forwarding.** The client will talk over the first fifteen
   seconds when presenting live, and someone watching alone gets no preamble. **Any disclaimer or
   framing delivered only in narration is effectively not there.** It must be in the frame.
3. **The client needs a one-sentence summary they can say out loud.** No spine means no sentence, and
   "it does a bunch of stuff" is what reaches the board.

## Structure

**A demo is not a feature list. It is one completed task with a visible outcome.** Shape:
**State → Action → Outcome.**

Two independent reasons. **Serial position** means first and last are recalled and the middle blurs,
so a flat sequence of equal-weight items is the worst possible shape. And the re-demoer needs a spine
to compress.

**60 seconds** — roughly 160–180 words of narration. `0–5s` product on screen, populated, doing
something · `5–15s` one sentence of context: who it's for, what it replaces · `15–50s` one task, start
to finish, near-uncut · `50–60s` the end state, **held static and silent for 2–4 seconds**. No title
card, or under 1.5s. No logo animation.

**3 minutes** — same spine, three acts. **At most three chapters, each a complete small task with its
own visible outcome.** ⚠️ A segment without an outcome is a tour stop, not a chapter.

**10 minutes** — ⚠️ **this is a different artifact and should be sold as one.** Median engagement is
at most ~6 minutes _regardless of video length_, and viewers get roughly halfway through anything
past 9 minutes. Convert it: a 60–90s cold open, then chapters with timestamps, each under 3 minutes
and independently linkable. **It's a reference document, not a persuasion device** — tell the client
that so they use it correctly.

**Narrative shapes:** _single user journey_ is the default and produces the summary sentence for
free · _before/after_ is the strongest when a genuine prior state exists, because the contrast
compresses to one sentence ("it used to take three hours") · _problem/solution_ only when the
audience doesn't already feel the problem, and state the problem in one clause **over product
footage**, never over a title card · _day-in-the-life_ only for genuinely multi-role products,
because it invites feature-touring.

## Length is not the lever

The best non-vendor evidence is Guo, Kim & Rubin (2014) — 6.9M viewing sessions, 862 videos,
127,839 students. Median engagement is at most ~6 minutes regardless of length, and **downstream
action fell steadily with length**: sessions followed by an assessment attempt ran **56% / 48% / 43% /
41% / 31%** across the 0–3, 3–6, 6–9, 9–12 and 12–40 minute buckets. The 0–3 bucket also had far less
variance.

⚠️ **Treat the vendor numbers as directional only.** Wistia's figures come from a self-selected
sample with no random assignment, where length is entangled with genre and audience, using a
proprietary metric whose definition has shifted between report years — and Guo _cites Wistia_, so the
academic and vendor lines aren't as independent as the folklore assumes.

**The practical conclusion: constrain time-to-first-value, not total length.** A four-minute video
where something useful happens at 0:08 beats a ninety-second one where it happens at 0:40, because
attention decays over time and every second before the payoff is spent at the highest-attention
moment. **Target under ten seconds to first visible product value**, and let total length follow the
content.

## The first ten seconds

⚠️ **Don't tell a client "you have 50 milliseconds."** That finding is about static page appeal, its
extension to video isn't demonstrated, and the halo claim is weaker than usually presented. **Use
primacy instead** — it's far more robust and says the same operational thing.

What has to happen: **the product is on screen in frame 1**, not a logo · **it is already
populated** — an empty state in the opening frame reads as unfinished · **something moves by ~3
seconds**, or it reads as a slideshow · the viewer knows what they're looking at by ~10 seconds.

⚠️ **The real failure of a slow open isn't that people leave.** It's that during the intro the viewer
**decides what genre this is.** A logo animation and a mission statement classifies it as marketing,
and they disengage _while continuing to watch_ — invisible to any analytics, fatal to the outcome.

And practically: **the client talks over the first fifteen seconds.** The opening must be visually
self-evident, not verbally.

## The worst moment and the last frame

Two rules survive, but ⚠️ **the peak-end rule is the weaker half of the argument for them** — it
measures remembered affect in a passive, informationless pain task, and a board member deciding
whether to fund something is not doing that.

**1. Fixing the worst moment beats adding a good one.** The stronger reason is **asymmetric
diagnosticity**: a good moment is evidence about the feature shown, while a bad moment — an error, a
nine-second spinner — is evidence about **the whole system's reliability**, and a skeptical evaluator
is correct to weight it that way. Add the re-demo layer and it's decisive. **If a client pushes back,
argue diagnosticity, not the cold-pressor study.**

- **Audit for the worst moment before adding anything.**
- ⚠️ **There is no "good enough to leave in."** If it made you wince on review, it's the thing they'll
  mention.
- **Cuts are cheap; additions are not.** Don't lengthen to add a strong moment; do shorten to remove
  a weak one.

**2. Whatever is on screen at the end is what gets described.** Recency gets you there more cleanly
than peak-end, because it's about recall of content rather than affect. ⚠️ **But recency is
eliminated by a 15–30 second distractor — and in a re-demo there is always one: the boss speaks.**

So the "end" that actually operates is **the last held frame plus whatever the client says next** —
which is the argument for writing that sentence for them.

- **Design the last frame first.** If it were the only thing they remembered, what would they say the
  product does? If that isn't the pitch, change the frame.
- **Hold it 2–4 seconds, static and silent.** It's the still that ends up in the deck.
- **Never end on** a nav menu, a spinner, a modal, a half-scrolled page, a logout screen, or an IDE.

## What to show versus what to say

**The strongest evidence base here**, from multimedia learning.

⚠️ **Never read the screen aloud.** If the button says "Generate report," don't say "I'll click
Generate report." Say what it does: "this pulls the last ninety days." This is the **redundancy
effect** in its purest form — animation plus narration _beats_ animation plus narration plus
duplicate on-screen text, and the redundant version actively hurt comprehension. **It is the single
most common demo narration mistake.**

**Narrate the why; show the what.** The screen carries state and action. The voice carries intent,
consequence, and what the viewer _cannot_ see.

**Silence is allowed and often correct.** During pure looking — a chart rendering, a list populating
— say nothing. When the visual explains itself, words are load.

⚠️ **Expertise reversal: the more your viewer knows, the more your explanatory narration costs you.**
A CTO doesn't need the UI explained. Narrate consequence to business audiences, mechanism to
technical ones, and if it's going to both, narrate consequence and let the screen carry the mechanism.

**The modality effect is a favourable transfer**, not a stretched one — spoken words beat written
ones with graphics, and the effect is strongest when material is complex and pacing is
system-controlled, which is exactly video.

**On synthetic voice:** the classic finding is that a human voice beats a synthesized one — but those
studies used far older synthesis, and ⚠️ **whether modern neural TTS still pays that penalty is
genuinely unsettled.** Don't assert it either way.

### The caption exception

⚠️ **The redundancy research assumes the audio is playing.** In the re-demo world it often isn't —
muted in a feed, played in an open office, forwarded to someone in another language.

**Ship toggleable captions (sidecar VTT), not burned-in text.** You get accessibility and muted
coverage without imposing the redundancy tax on viewers who have sound. **Where you do burn text in,
make it non-redundant** — a number, a name, a "3 hours → 4 minutes" contrast that the narration
doesn't say.

## Demo data

⚠️ **No research exists on this. It's craft** — and don't let anyone cite prototype-fidelity studies
here, which are about finding usability bugs, not persuading a buyer.

**The legal anchor is real, though.** In _FTC v. Colgate-Palmolive_ (1965), the "sandpaper shave" ads
used plexiglass with sand applied; real sandpaper needed ~80 minutes of soaking. The Court's
reasoning is the transferable part: the ad created "a misrepresentation that viewers have objective
proof of a seller's product claim… when they are not, because of the undisclosed use of mock-ups,"
and it **explicitly rejected** the argument that only substantive product qualities matter.
**Misrepresenting _how_ proof is presented is itself material.** That is precisely the risk profile of
a seeded software demo forwarded to an investor.

**Why three rows of "Test Test" fails:** it reads as "nobody has used this" · it hides every design
failure that only appears at volume · there's nothing for the viewer to recognise · every number
becomes meaningless · and in the re-demo, the boss asks "is this real?" and the client must say "no,
it's test data," which lands as **"so we don't actually know whether it works."**

**What makes seeded data convincing:**

- **Volume that forces the real UI states** — fill the viewport at least 1.5×.
- **A distribution, not a uniform block.** Real data is lumpy: a few large accounts, a long tail, some
  zeros, one outlier. **Uniform fake data reads as fake even when the viewer can't say why.**
- ⚠️ **Plausible time structure. Stale dates are the number one tell.** Generate the seed _relative to
  record time_, or the demo visibly ages and is unusable in three months.
- **Domain-correct vocabulary** — invoice numbers in the client's format, correct units and currency.
- **Deliberate imperfection** — one missing field, one very long name, one refunded order.
- ⚠️ **Internal consistency above all.** The most common credibility break is a total that doesn't
  match its rows. **A skeptical viewer will add up the column.**

**Hard rules:**

- ⚠️ **Never real customer data.** Not scrubbed production, not "just the names changed."
  Re-identification from a screenshot is trivial on a small dataset, and a forwarded video is
  uncontrolled distribution.
- **Never real companies or people.** "Nike — $2.4M contract," forwarded to an investor, is a claim
  about a customer.
- ⚠️ **Never let seeded numbers imply performance the product hasn't achieved.** A dashboard reading
  "$4.2M processed" for something that has processed nothing is the Colgate problem in software form.
  **Business metrics are the dangerous category** — revenue, throughput, user counts, accuracy.
- **Label it once, visually, where it survives forwarding** — a small persistent "Demo data" marker.
  A verbal-only disclaimer does not survive forwarding, and the label protects _the client_.

## Pace

⚠️ **The "160 words per minute optimum" is from 1967 and was measured for live lectures.** In Guo's
data, rates ranged 48–254 wpm and **students engaged most with the fastest speakers** (the 185–254
bucket highest). Their production also cut every "umm" and pause, on the reasoning that **speech
pauses are unnecessary on video because viewers can pause themselves.**

The authors' own caveat is worth keeping: speaking rate "is merely a surface feature that correlates
with enthusiasm," so **speeding up an unenthusiastic delivery won't help.**

⚠️ **Decouple narration pace from UI pace.** The voice should be brisk and tightly edited. The cursor
and UI should be _slower_ than the voice, because the viewer has to locate things on screen. **Fast
voice, unhurried hands.**

**Coverage:** 60s → one feature, one journey, maybe 5–10% of the product. 3 min → one primary journey
plus two supporting beats, 15–25%. 10 min chaptered → can approach comprehensive.

⚠️ **The feature-tour trap is usually an agency need, not a viewer need** — wanting to show all the
work that was billed. **Put the completeness evidence in the written artifact, not the video.** Show
twelve features and you get twelve chances to be asked about the thirteenth.

## Never do these, ranked

Ranked by damage to confidence in the _system_, times likelihood of being asked about, times
**how unrecoverable it is without you present.** That third multiplier drives the order.

**Above all of them: never demo something that doesn't actually work.** If a flow is faked and the
boss asks the client to show them live, the client is humiliated — and that damages the
relationship, not just the deal.

**Tier 1 — kills it. Re-record.**

1. ⚠️ **A visible error, exception, or crash.** Maximum diagnosticity, completely unrecoverable in a
   forward.
2. ⚠️ **Apologising for the state of something.** This ranks _above the flaw itself_, which is
   counterintuitive. In a live meeting an apology buys goodwill because you're present to
   contextualise it. **In a forwarded video it is a permanent, on-the-record confession with nobody
   present to soften it** — and it converts something the viewer might never have noticed into an
   admission that the team knows it's unfinished.
3. **Live-coding.** Non-recoverable failure risk, and it reframes the product from "a thing that
   exists" to "a project."

**Tier 2 — damaging, fixable in the edit.** 4. A spinner over ~2 seconds — damage scales with the
fraction of the video it occupies. 5. Dead air. 6. Mouse hunting and visible uncertainty, which
signals the presenter doesn't know their own product.

**Tier 3 — amateur signals, cheap to avoid.** Notifications · a visible bookmarks bar or personal
tabs · text too small to read · an abrupt cut with no held final frame.

## Recording craft

**Cursor.** Straight-ish movement, arrive, **pause 200–400ms before clicking** so the viewer's eye
catches up. Never circle or wiggle to point — zoom or highlight instead. ⚠️ **Park the cursor off the
element when the viewer should be reading**; an idly-moving cursor is a false signal.

**Typing.** Real typing is too slow and too error-prone. Best: pre-fill and cut to the filled state.
Acceptable: a short realistic string at steady pace. **Never show typos and backspaces.** If a form
has eight fields, show one being filled and cut to complete.

⚠️ **The phone test.** Capture at 1280×720 or 1920×1080 _logical_, not a 4K desktop shrunk down. Set
the browser to ~1280–1440 CSS px and zoom the page to **110–125%** so real UI text lands at 16–20px.
**Then play the finished video at 30–40% size — if you can't read the key numbers, zoom in on them in
post.** This is the most frequently failed item.

**Chrome.** Hide the bookmarks bar, extensions, extra tabs, profile avatar. Better, crop the chrome
out entirely — ⚠️ **`localhost:3000` in the URL bar tells the viewer this isn't real.**

**Notifications.** Focus mode _and_ fully quit Slack, Mail, and Messages — don't trust DND alone.
Check in-app toasts on timers too.

**Other tells:** a menu-bar clock reading 2:47am · a 4% battery icon · inconsistent zoom between cuts
· the OS recording indicator in frame.

**Audio.** A cheap dedicated mic beats a laptop mic by more than anything else here. ⚠️ **Record
narration separately from screen capture** — it lets you fix the words without re-recording the
screen, and cut the screen to the narration rather than the reverse.

## The artifact that survives

⚠️ **The deliverable is not a video. It is a thing that can be forwarded with one sentence.** What
gets forwarded is _a message containing a link_, so **the unit of design is the message, not the
file.**

**What makes something forwardable:**

1. ⚠️ **Zero setup.** **The single most common failure of this entire exercise is a Drive link that
   says "You need permission" when the board member clicks it.** Test the link from a logged-out
   incognito window. Every time.
2. ⚠️ **Forwardable without editing.** If it opens "Hi Sarah, here's this sprint's build," it cannot
   be forwarded to the board. **Address the final audience, not the client.** Probably the
   highest-value single change to how most demos get recorded.
3. **It carries its own context** — title, one line, date. It'll be opened with no thread history.
4. **It survives muted viewing and skimming.**
5. ⚠️ **A deliberately chosen poster frame.** It's what appears in the Slack unfurl and the email
   preview. If it's a black frame, that's what represents your work. **Almost nobody sets it; it
   costs seconds.**
6. **It doesn't expire or move.** Not a trial-account link, not one that dies when someone leaves.
7. **Small enough to attach as a fallback** — under ~25MB can be emailed.

**Ship both a hosted link and an MP4.** The file survives corporate IT blocking the link and a
boardroom with bad wifi.

**A one-page PDF is an underrated companion** — four to six annotated screenshots, one sentence each.
It does a job the video cannot: it survives being _read_, it's what gets printed into a board pack,
and it's skimmable in fifteen seconds. Very often it's what actually circulates.

### The two highest-leverage items, and neither is a video technique

⚠️ **1. Write the paragraph they send with it.** Three or four sentences, in their voice, addressed
to _their_ audience. The re-demoer's hardest job isn't playing the video, it's **framing** it — and
if you don't write it, they'll write a worse one, and their worse one is the first thing their boss
reads, colouring everything after.

⚠️ **2. Give them the three questions their boss will ask, with the answers.** They _will_ be asked
something they can't answer. Pre-empting it is the difference between the client looking in command
of the project and looking like a messenger.
