---
name: documents
description: Writes and renders client-facing documents as PDFs — proposals, scope agreements, reports, handover guides, one-page summaries — that look designed and do not read as though a language model wrote them. Use when asked to produce a document, a proposal, a report, a scope doc, a handover, or a PDF deliverable. Covers the prose rules, the page design, and the render pipeline.
---

# Documents

**A document is read for its words and judged on its typography. It needs both, and the words come
first.**

⚠️ **The failure this skill exists to prevent: prose that reads as machine-written.** When a client
senses that, they discount everything in the document — including the parts that took real work.
A scope agreement that sounds generated reads as though nobody thought about their project.

**The second failure is a document that looks like it came out of a script.** Default margins,
orphaned headings, tables touching the edge of the page, no page numbers. It signals the same thing.

## Pick the document

| Kind                    | What it's for                                                                               | What decides it                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **Update memo**         | **The weekly one.** What shipped, what was broken and is now fixed, what you need from them | Density and specificity. **The highest-frequency deliverable here** |
| **Guide / walkthrough** | Client staff learn to operate the thing                                                     | Navigation, and writing for someone non-technical                   |
| **One-pager**           | A summary, a demo companion, a leave-behind                                                 | Ruthless selection. Everything must earn its line                   |
| **Report / handover**   | The client learns something and keeps it                                                    | Running heads, page numbers, a contents page if it's long enough    |

⚠️ **The update memo is the one to get right.** There are roughly twenty in `dev/pdfs/`, one per
client per week — and unlike kickoff primers, user flows, and feature alignment, **it has never had a
generating skill.** That gap is most of why this skill exists.

**Scope agreements are not this skill's job.** `better-scope-gen` owns them, and there's already a
539-line template.

⚠️ **A one-pager is not a short report.** It's a distinct design problem with a much higher density
of decisions per page, and the temptation is to shrink the type rather than cut the content.

## Workflow

### 1. Write it in markdown first

**Content before design, always.** A beautifully typeset document that says nothing is worse than a
plain one that's right, because it took longer and it's more embarrassing.

Write the whole thing as markdown, and read it as markdown. If it isn't good in plain text, no
stylesheet will save it.

### 2. Pass the prose rules

⚠️ **This is the step that matters most, and it's the one to run before any rendering.**

`references/prose.md` has the rules and the reasons — the vocabulary tells, the structural tells
(which matter more than vocabulary), the register problem, and what to do instead.

The headline constraint, stated by the person who reads these: **no em-dashes.** Use a period.

### 3. Design the page

`references/design.md` — margins, measure, type scale, tables, colour, and the specific things that
make a document look generated.

**Where a house style already exists in the client's material, match it.** A document that looks like
their brand beats one that looks like yours.

### 4. Render

`references/render.md` — the pipeline, and the parts of it that quietly fail on page seven.

### 5. Read the artifact back

⚠️ **Open the PDF and look at every page.** The same discipline as `e2e-testing` and
`demo-recording`: a file existing is not verification.

Specifically check: **page breaks** (no orphaned heading at the foot of a page, no table row split
from its header) · **the last page** (a single trailing line is the most common tell) · **greyscale**,
because clients still print and almost nobody tests it · and **the file size**, because a document
that won't attach to an email hasn't been delivered.

**For a long report or handover guide, get a reader who wasn't in the room.** If the **EGM** plugin
is installed, the user can run `egm-review-loop` on the markdown. Its reviewers never saw the
conversation, so they flag every term and assumption the document leans on without explaining.
⚠️ It judges substance and clarity, not this skill's prose rules, so step 2 still applies.

## Non-negotiables

- ⚠️ **No em-dashes in a client-facing document.** Not in body text, headings, or captions.
  ⚠️ **This rule is scoped deliberately, and the scope matters.** The client register and the
  engineering register are different, legitimately so — engineering writing routinely runs ~11
  em-dashes per thousand words and uses contractions freely, and that reads as a human voice rather
  than a tell. **Don't apply this rule to commit messages, PR bodies, or internal notes.**
- ⚠️ **Never invent a fact, a figure, or a date to fill a section.** In a scope agreement or a report
  this is not a style problem, it's a liability. If a number isn't known, say it isn't known.
- **Write the content before choosing the design.**
- **Match the client's vocabulary**, not the industry's. If they call them Jobs, the document says
  Jobs.
- ⚠️ **Say what the document does not cover.** A scope agreement's exclusions are the most valuable
  section in it, and the one most often left out.
- **Every page carries a page number** on anything longer than two pages.
- **Read it aloud before rendering.** It catches more than any rule below — if you run out of breath,
  the sentence is too long.
- **Check it in greyscale.**

## Boundary

⚠️ **This skill generates documents. It does not manipulate them.** Reading, extracting, merging,
splitting, rotating, watermarking, filling forms, OCR — those are the bundled `pdf` skill's job.
**Invoke it; don't reimplement it.**

⚠️ **And don't copy from it.** That skill is Anthropic-proprietary, and its licence explicitly
forbids reproducing the material or creating derivative works from it. A pointer is clean;
paraphrasing its recipes into this skill is not. It also runs with `context: fork`, so **delegating
to it costs this context nothing** — which makes the pointer cheaper than duplication as well as
safer.

Three facts worth stating here in our own words, because they constrain generation rather than
manipulation:

- ⚠️ **The output must have a real text layer.** If the pipeline screenshots the page and embeds a
  PNG, the client cannot select a paragraph or search for a price, and the file is enormous.
  **This rules out naive screenshot pipelines** — use a real print-to-PDF path.
- **Render the finished PDF back to images and look at them** (`pdftoppm -png -r 150 out.pdf page`).
  It catches what no exit code catches: an orphaned heading, a clipped table, a missing glyph, a
  chart that rendered blank because a font never loaded.
- **Linearize for delivery** (`qpdf --linearize`) so it streams and previews instantly rather than
  blocking on a full download, and `--optimize-level=all` when a report is too big to email.

Related: UI copy → `frontend`. Video demos and their one-page companions → `demo-recording`.
Engineering design specs → EGM's `egm-draft`, where installed. Those are internal and written in
the engineering register, so the client rules here don't apply to them.

## Companions

**Standalone.** Renders its own PDFs through a browser; it does not require a PDF library skill. If you have Anthropic's bundled `pdf` skill, hand *manipulation* to it — splitting, rotating, watermarking, form-filling, OCR. Pairs with `frontend` (shared anti-slop rules) and `demo-recording`.

**Third-party, optional:** **EGM**'s `egm-review-loop` for a fresh-eyes review of a long document before it's rendered. A handoff, not a requirement.

## References

- `references/prose.md` — writing that doesn't read as generated: the real tells, the register, and
  what to do instead.
- `references/design.md` — page design for print: margins, measure, type, tables, colour.
- `references/render.md` — the render pipeline, headers and footers, page breaks, fonts, and delivery.

> **Verified August 2026.** Version-pinned claims should be re-checked before relying on them.
