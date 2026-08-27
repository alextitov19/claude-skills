# Document design

Print is a different discipline from screen. Fixed page, no scrolling, no interaction, and the
reader may print it in greyscale.

## Contents

- Fonts: the legal constraint first
- Page geometry
- A4 versus Letter
- Measure, size, leading
- Hierarchy
- Tables
- Colour
- The first page
- The tells
- Density
- The one-pager
- Replacing a screen-first house style

## Fonts: the legal constraint first

⚠️ **Apple's system fonts are off-limits for client deliverables.** The licence says, verbatim:

> You may not embed the Apple Font in any software programs or other products. Except as expressly
> provided for herein, you may not use the Apple Font to create, develop, display or otherwise
> distribute any documentation, artwork, website content or **any other work product**.

The grant is "solely for creating mock-ups of user interfaces." **That rules out SF Pro, SF Mono, and
New York, unambiguously.** Helvetica Neue, Avenir, and the other Monotype faces bundled with macOS
are a murkier grey area — don't touch those either.

> ⚠️ **Never use a font because it is installed. Only use fonts the skill vendors itself, with the
> licence file alongside.**

⚠️ **Assume none of the good free faces are installed** — Source Serif, IBM Plex, Literata and
Public Sans ship with no OS. So vendoring into `assets/fonts/` with `assets/fonts/LICENSES/` is a build step, not a runtime
assumption.

**OFL is clear and safe**, verified against the licence text and FAQ: embedding in a commercially
sold PDF is permitted in full or subset · **it does not change the licence of the document** ·
attribution in the document is **not required** · and the Reserved Font Name clause only bites if you
modify and redistribute the _font software_, which subsetting explicitly is not.

**Recommended, all OFL 1.1:**

| Role           | Pick                                   | Note                                                                                      |
| -------------- | -------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Body serif** | **Source Serif 4**                     | Large x-height, sturdy at small sizes, real italics                                       |
| Alternative    | **Literata**                           | Designed for Google Play Books — optimised for exactly the screen/print hybrid case       |
| **Sans**       | **Source Sans 3** or **IBM Plex Sans** | Plex ships Sans + Serif + Mono as one system, which is the strongest single-family option |
| **Mono**       | Source Code Pro / IBM Plex Mono        | Code, hashes, and fixed-width IDs only                                                    |

⚠️ **Charter is not OFL** — it's the Bitstream/X Consortium grant, which permits embedding but
**requires the notice to travel with the font files**. Get it from practicaltypography.com, **not from
macOS**, where the installed copy is probably Apple's build.

**Avoid Inter for print.** It's excellent, and it's the single most recognisable "made by a software
company in the 2020s" signal in existence. **Avoid EB Garamond** here too — small x-height forces you
to 12pt, and it carries a literary register that reads as costumed on a commercial document.

**Five font files is all you need:** body Regular, Italic, Semibold; sans Regular, Semibold. Bold
italic in body copy stacks two emphasis signals. Light weights disintegrate at 10.5pt on a laser
printer.

⚠️ **Never synthesise a weight.** Faux bold is a smeared outline, visible at a glance in print — and
per `render.md`, it also silently converts your fonts to Type 3 and inflates the file by 40%.

## Page geometry

**Derive the page from the baseline.** Choose leading first, make the text block a whole number of
lines tall, and make every vertical measurement a multiple of it. Baseline consistency then comes
free.

**Leading 15pt, text block 44 lines = 660pt.** That's the largest round block comfortable on both
sheets:

- **A4** (595.28 × 841.89pt): margins **top 78pt, bottom 103.89pt**
- **Letter** (612 × 792pt): 66pt top and bottom

⚠️ **Bottom margin larger than top.** This single move separates a designed page from a
word-processor page more cheaply than anything else. It's the one thing worth stealing from the
Van de Graaf canon — the rest of that canon assumes facing pages and a binding gutter, which a
single-sided PDF doesn't have, and its 66mm bottom margin throws away 22% of a four-page document.

**Two layouts, chosen by length:**

**Layout A — single column**, 1–6 pages. Text block **360pt wide**, measure ~71 characters.

**Layout B — text plus margin column**, 6+ pages. Text 320pt / gutter 20pt / margin column 130pt.
Measure ~63 characters.

⚠️ **The margin column is the highest-leverage move for "a designer touched this"**, because it's the
one thing a word processor can't do without a fight. It holds section numbers, sidenotes, assumption
flags, dates, figure captions. **It must be allowed to be empty** — that's the point. Content on
roughly one page in three. A margin column full on every page is a second text column, and you've
built a newspaper.

**Two equal columns: no.** It halves the measure to ~35 characters and forces the reader to scan to
the bottom and back up.

## A4 versus Letter

**A4 is 210 × 297mm. Letter is 215.9 × 279.4mm.** So **Letter is 5.9mm wider; A4 is 17.6mm taller.**
⚠️ Worth stating explicitly because getting the direction backwards is what causes the bug below.

**Nobody's print dialog is set to actual size.** The default everywhere is fit-to-page, so an A4 PDF
on a US client's Letter printer is **scaled to 94%** — your 10.5pt body prints at 9.9pt, and every
margin and hairline shrinks with it. And if they _do_ print at 100%, an A4 page on Letter **loses the
bottom 17.6mm**, which is where your page number lives.

> ⚠️ **The universal-safe rule: keep the content block within 176mm wide and 660pt tall, centred.**
> Anything inside that survives both sheets at 100% and both fit-to-page scalings. **Put nothing
> outside it** — no bleed graphics, no full-width tinted bands, and above all **no page numbers in the
> last 15mm.**

**Declare whichever sheet the signed original will be printed on** — that's the archive copy, and it
should not be the scaled one. For a UK/EU author that's A4; for a US author, Letter. The baseline geometry above makes `size: A4` → `size: letter` a one-variable change with
identical line breaks, so **render both for a signature-bearing document going to a US client.**

⚠️ **Never use fit-to-page as a compatibility strategy, and never scale a PDF after rendering.**

## Measure, size, leading

Bringhurst's 45–75 characters is **"widely regarded as" satisfactory — his own hedge.** It's codified
practice, not an experimental result, and Butterick widens it to 45–90. **Target 62–72. Hard floor
45, hard ceiling 80.** Above 75, the fix is **more leading or a margin column, not smaller type.**

⚠️ **This is where the word-processor default fails.** Letter with 1-inch margins gives a 468pt
measure — at 11pt that's **89 characters**, 19% over Bringhurst's ceiling. The enemy is fear of white
space.

**Body size: 10.5pt.** It's mid-range in Butterick's 10–12pt band and, usefully, **no word processor
offers it as a preset.** 12pt reads as a Word document; 11pt is safe but generic; below 10pt is hard
for readers over fifty.

⚠️ **Point size is not perceived size — carry a per-font table.** Source Serif and Charter are
comfortable at 10.5pt; Literata wants 10pt; EB Garamond needs 12pt for the same apparent size.
Swapping the font without adjusting silently changes readability.

⚠️ **The laptop consideration people miss:** an A4 page at "fit page" on a 13-inch laptop renders at
roughly **72% of physical size**, so your 10.5pt reads as 7.6pt. **Leading and measure help the
squinting reader far more than a bigger point size does** — which is also why 12pt isn't the safe
choice it looks like. It buys almost nothing on screen and costs you the measure.

**Leading scales with measure**, because a long line needs more help with the return sweep:

| Measure        | Leading                                               |
| -------------- | ----------------------------------------------------- |
| ≤ 55 chars     | 125–132%                                              |
| 55–70 chars    | 135–140%                                              |
| 70–80 chars    | 140–148%                                              |
| Headings 13pt+ | 105–120% — **large type needs less relative leading** |

**Default 10.5 / 15pt = 143%**, at the open end deliberately: it suits the measure, survives the
on-screen shrink, and 15 is a clean grid unit.

## Hierarchy

**Use a small ratio — about 1.25 — and lean on non-size signals.** The web habit of a 1.5 ratio wastes
a small sheet and makes headings collide.

| Role                | Size / leading                 |
| ------------------- | ------------------------------ |
| Title               | 30 / 33pt — first page only    |
| H1                  | 16.5 / 22.5pt — sans, semibold |
| H2                  | 13 / 15pt — sans, semibold     |
| **H3**              | **10.5pt, run-in**             |
| Body                | 10.5 / 15pt                    |
| Table body          | 9.5 / 13.5pt                   |
| Caption, sidenote   | 8.5 / 12pt                     |
| Running head, folio | 8 / 12pt                       |

**Three heading levels is right. Four is a specification. Five means a structure problem typography
can't fix.**

⚠️ **The run-in heading is the move that does the most work.** Instead of a fourth size, H3 sits on
the same line as the paragraph it introduces:

> **Assumptions.** We have assumed the client provides Figma files by the date shown.

**A full hierarchy level at zero vertical cost**, and unmistakably typeset rather than
word-processed. Semibold for a structural level, italic for a softer one.

⚠️ **Space-before should be roughly 3× space-after.** A heading belongs to the text _below_ it. Most
templates give equal space, which visually detaches a heading from its own section — **the most
common single error in generated documents.**

**All-caps needs letterspacing** (4–8%) and semibold, never bold. **Real small caps** are beautiful
and cheap where the font has them; **faux small caps are visibly wrong** — the stems are too thin
against the full caps beside them.

**Number sections only where they'll be referenced** — a scope agreement, an SOW. Never past two
levels. Not in a report read front to back.

**Running heads from page 2 only.** ⚠️ **"Page 3 of 11", not a bare number** — it's how a reader of a
printed, stapled, or scanned document knows whether pages are missing, which happens constantly.

**A table of contents** at 8+ pages, or 5+ top-level sections, or where the document is a reference.
⚠️ **A TOC on a 4-page scope document is a tell** — it announces padding. The middle option is a
"what's in this document" line in the title block. **Always generate PDF bookmarks alongside**, since
the sidebar outline is how a document is actually navigated on a laptop.

## Tables

⚠️ **This is where generated documents look worst**, because it's the one element where the default
renderer output is actively bad rather than merely plain.

**Whitespace first, then rules, and striping almost never.** Start with all borders off and add back
only what legibility demands. **Increasing cell padding is the best way to improve a dense table** —
and vertical padding buys more per unit of space than horizontal.

**The booktabs convention — three rules, no more:**

- **Top rule**, heavy, above the header
- **Mid rule**, light, below the header
- **Bottom rule**, heavy, at the foot
- ⚠️ **No rules between body rows. No vertical rules ever.**

**0.75pt heavy, 0.5pt light.** ⚠️ **The 1pt default every renderer gives you is heavier than a century
of typesetting practice considers correct, and that discrepancy is visible** — it's a large part of
why default tables look cheap.

**No vertical rules** because columns are already separated by whitespace. The eye needs help staying
_on_ the row, not moving along it — and boxing every number is the visual language of a spreadsheet.

**Numbers — the highest signal per unit of effort in the whole file:**

- **Right-align numeric columns.** Never centred. Right alignment is what makes magnitude comparable.
- ⚠️ **`font-variant-numeric: tabular-nums lining-nums`.** Without it, proportional figures make digits
  different widths and columns wobble even when right-aligned.
- **Header alignment follows its data.** Getting this wrong reads as "nobody looked at this."
- **Same decimal places down every column.** £12.00, not £12.
- **Currency and units in the header, not every cell** — `Cost (£)` with `12,500` beneath.
- **Distinguish zero from absent:** `0` is measured, an em dash is not-applicable, blank is unknown.
- **A true minus sign**, not a hyphen.

⚠️ **Never a dark or saturated header fill with reversed-out white text.** It's a web-UI idiom, it
costs a stripe of toner on every page, and reversed small text fills in and becomes unreadable on a
laser printer. **One of the loudest "generated by a script" signals there is.**

**Too wide for the page**, in order: transpose it (documents are tall, and 3 records × 9 attributes
reads better as 9 rows × 3 columns) → cut columns → split into two stacked tables sharing the key
column → drop to 9pt → rotate to landscape. ⚠️ **Rotate so the reader turns the sheet clockwise** —
the table's top edge goes to the left edge of the portrait page. That's the binding convention and
getting it backwards feels wrong.

**Breaking across pages: `thead { display: table-header-group }`.** ✅ **Verified empirically in both
Chromium and WeasyPrint** — the header repeats on every page. Mark the continuation, never break with
fewer than three rows either side, and **a header row must never be the last thing on a page.**

## Colour

**One accent plus a neutral ink scale. That's the whole palette.** The accent appears **at most three
times per page** and never as body text. Two accents is a design system, and a document is too small
to teach one.

| Token           | Value                       | Note                                                                        |
| --------------- | --------------------------- | --------------------------------------------------------------------------- |
| Body ink        | `#1A1A1A`                   | ⚠️ **Not `#000`** — pure black is harsh on screen and blooms on cheap laser |
| Secondary       | `#5A6068`                   | ~4.6:1 on white. **Don't go lighter**                                       |
| Hairline        | `#D6D9DD`                   |                                                                             |
| Structural rule | `#B8BDC4`                   |                                                                             |
| Accent          | mid-to-dark, e.g. `#1F4E79` | Survives greyscale, can carry small text                                    |
| Tint            | accent at 8%                | **One tint value only**                                                     |

**Deploy the accent on structure, not content** — rules, section numbers, the folio, a table header
tint. ⚠️ **The moment it starts highlighting words in a sentence, you've built a brochure.**

⚠️ **Greyscale is not an edge case.** Office defaults, draft printing, and scan-and-return-signed all
produce it, and almost nobody tests it. Three failures: **two colours of similar luminance merge
completely** · **light tints collapse into each other and dither into a texture that fights small
type** · **reversed white-on-accent loses most of its contrast and fills in.**

**Rule of thumb: if two colours are within about 0.15 relative luminance, they will merge in print.**
Design the accent well below the secondary grey and most cases solve by construction.

**Always pair colour with a second channel** — a label, a weight, a position, a pattern. If in-scope
and out-of-scope are distinguishable only by hue, they're identical on a mono printer, and that's the
one distinction that must never collapse.

## The first page

⚠️ **No cover page under 8 pages. Use a title block occupying the top third, with content starting
immediately below it.**

**A cover on a four-page document is 25% of the document carrying no information.** The reader opens
it, sees a title, and must scroll before learning anything. And the signal inverts: a cover on a
large document says "substantial enough to need a front door"; on a small one it says **"we wanted
this to look substantial."** Covers are also where template-ness concentrates, because there's no
content to design with.

**But the function is real and must be preserved.** A scope agreement gets filed, forwarded, printed,
signed, and referenced six months later. It must state client, document type, version, date, validity,
and author. Put that in a title block: document type in small caps, the client and project as the
title, and a metadata block in the margin column.

**A cover earns its place at 8+ pages, when there's a TOC, when it'll be bound, or in a formal
procurement.** And when you build one, **give it something to look at** — a diagram, the key number,
the recommendation. A cover with only a title is a wasted page at any length.

## The tells

**Layout:** default margins (an 89-character measure _proves_ nobody chose anything) · vertical
spacing that isn't a multiple of one unit · orphans and widows · ⚠️ **a heading widowed at the foot of
a page**, which is worse than either · a final page carrying two lines · tables touching the margins ·
headings equidistant from the text above and below · no page numbers · unstyled code blocks · images
at screen resolution.

⚠️ **Micro-typography — individually tiny, collectively decisive, and what a language model gets
wrong by default:**

- **Straight quotes instead of curly.** **The single most reliable tell in existence.**
- **Hyphens standing in for en and em dashes** — `2024-2025` rather than `2024–2025`.
- **Double spaces after full stops.**
- **Justified text with hyphenation off** → rivers of white. **Ragged-right is the safer default.**
- **Faux bold and faux italic.**
- **Bold for emphasis in body copy where italic belongs.** Bold interrupts reading; italic modulates
  it.
- ⚠️ **Paragraphs with both a first-line indent and space-after.** Two solutions to one problem, and
  the word-processor default.
- **Missing hard spaces** in `Figure 3`, `£1.2m`, `10 kg` — they break across lines and look careless.

**Content:** equal column widths regardless of content · mixed heading capitalisation · inconsistent
list punctuation · screenshots with OS chrome, a menu bar, or someone's bookmarks · ⚠️ **empty PDF
metadata**, so the browser tab shows the filename — nearly invisible, and a perfect proxy for "nobody
finished this" · and the filename itself.

**What makes it look designed:** a margin column that is _sometimes empty_ — allocated space is the
clearest signal of intent · consistent baseline rhythm · real small caps and tabular figures ·
hairlines at 0.5pt · one accent used three times a page on structure · widow control that actually
ran · a last page that is deliberately full or deliberately near-empty rather than accidentally 15%.

## Density

⚠️ **Density is a function of use, not preference.**

| Document                | Coverage                                                  |
| ----------------------- | --------------------------------------------------------- |
| One-page summary        | 60–70%                                                    |
| Proposal / scope, 4–8pp | 45–55%                                                    |
| Report, 10–30pp         | 40–50%                                                    |
| Handover guide          | 55–65%                                                    |
| Signed agreement        | 60–70% — **a contract with lots of air reads as evasive** |

⚠️ **The relationship is inverse and people get it backwards: a short document with lots of white
space reads as thin. A long one reads as generous. Same white, opposite inference.**

**The failure modes are asymmetric** — a cramped document is unreadable, which is a real failure; an
over-airy one is merely unserious. **So err open**, but recognise the floor: every section starting on
a new page with no page more than half full has stopped being generous and started being evasive.

⚠️ **Forced page breaks before every H1 are almost always wrong under about 15 pages.** They create
ragged half-empty pages and inflate the page count.

**And vary density within the document** — a dense table followed by air. Uniform spacing throughout
is itself a tell, because it means spacing was set once and never reconsidered.

## The one-pager

⚠️ **A one-pager is a poster, not a page of a book.** The reader takes it in as a composition before
reading a word, and there's no next page to relieve pressure. Most of the long-form rules above are
suspended.

- **One dominant entry point** — the recommendation or the number, at 18–24pt. ⚠️ **A one-pager whose
  largest element is its own title has wasted its only advantage.**
- **Three to five blocks maximum.**
- ⚠️ **Use the whole page. Design to the page, then edit the words to fit** — that direction, never the
  reverse. Editing prose to fit a fixed space is the discipline of the form, and it makes the writing
  better.
- **A shorter measure and multiple columns are fine** — nothing here is continuous reading.
- **Tighter leading is acceptable**, 130–135%, because fatigue doesn't accumulate.
- **A bigger type ratio (1.4+) is right here**, uniquely, because there's no page-turn to signal
  structure.
- **One diagram or none.** Two visuals means two focal points and therefore none.
- **No TOC, no running head — but do include a compact footer.** It's the deliverable most likely to
  be forwarded, printed, and pinned to a wall detached from its email. **It must identify itself.**
- ⚠️ **Print it before shipping it. Every time.**

**A two-page one-pager is a failure of the form.** If it genuinely won't fit, make it a proper
two-page document rather than shaving the leading until it does.

## Replacing a screen-first house style

⚠️ **The common starting point: an existing HTML "document" style that was designed for a browser** —
dark navy gradient, glass cards, gradient headings, a coloured side-stripe on every card. If clients
have already received documents that look like this, **changing it has a real continuity cost** and
you should say so rather than silently redesigning.

⚠️ **But a style like that typically breaks four of the absolute bans in
`frontend/references/anti-slop.md`** — the coloured side-stripe (the single most recognisable tell),
gradient text, glassmorphism as the default surface, and the hero-metric template.

⚠️ **And decisively: it was never designed as a printed document.** Its entire print handling is a
five-line `@media print` block that flips everything to white — no page margins, no break control, no
orphan handling, no running footer, no page numbers. **The artifact the client actually receives has
never been designed at all.**

**What survives is the semantic section taxonomy**, as information architecture rather than CSS,
because **clients read the colour before they read the sentence:**

| Section         | Meaning                                                              |
| --------------- | -------------------------------------------------------------------- |
| **Deliverable** | In scope                                                             |
| **Constraint**  | An assumption or a dependency on the client                          |
| **Excluded**    | ⚠️ Out of scope — **the most valuable section in a scope agreement** |
| **Later**       | Phase two                                                            |

**Reimplement the treatment: a tinted background and a coloured heading. No side stripe, no blur, no
gradient.** And use the print-safe darker hues — `#059669`, `#d97706`, `#dc2626` — since the old
Tailwind-400 set is too light to hold contrast on paper.

**For continuity, keep the accent blue.** That's enough for a client to recognise the family.

⚠️ **Check the logo before rendering — this is a real and common bug.** HTML templates routinely
hot-link a remote logo, e.g. an `og_image.png` dropped into `.logo img { width: 60px; height: 60px }`.
Three faults at once: **a network fetch at print time** (which fails silently offline and in CI), an
**Open Graph social card** that is typically over a megabyte, and a **non-square asset forced into a
square box**, so it is distorted in every document ever produced that way. **Vendor the logo locally,
at its real aspect ratio, as a data URI or a checked-in file.**
