# Rendering

HTML with embedded CSS, printed by Chromium. **This is already the house pipeline** — it just has
never been factored out.

⚠️ **Everything here was measured** against Chrome 151 / Playwright 1.62.1, not taken
from documentation. Several widely-repeated claims about Chromium's print support are now out of
date.

## Contents

- Why this pipeline
- The render step
- The trap that ships a wrong-sized document
- Page furniture
- Fonts, and the Type 3 disaster
- Breaks and tables
- Metadata Chromium cannot write
- Images
- Verify by looking
- When to use WeasyPrint instead
- Delivery

## Why this pipeline

⚠️ **Default to hand-written HTML with embedded CSS, rendered by a throwaway Playwright script.**
Not reportlab, not pandoc, not LaTeX. **The browser is the best typesetting engine you already have**,
and it's the only one where the design and the output are the same artifact.

**The shape worth copying when this becomes more than a one-off:** a `renderer.ts` owning the browser
lifecycle, a separate `printStylesheet`, a shared `PAGE_MARGIN` constant, a job queue if it runs
in-product, and an `inspect.ts` that reads page count back out of the produced bytes — with tests
that generate through a real browser and parse the result, rather than asserting on HTML.

**Nothing needs installing.** Playwright, pandoc, WeasyPrint, pypdf, and poppler are all present.

## The render step

⚠️ **The thing to kill:** three near-identical six-line `.mjs` files in `dev/pdfs/` differing only in
two hardcoded absolute paths, copied and edited by hand every time, always dumping to `~/Downloads`.

```js
import { chromium } from "playwright";

const [, , src, out] = process.argv;
const b = await chromium.launch();
const p = await b.newPage();
await p.goto("file://" + src, { waitUntil: "networkidle" });
await p.emulateMedia({ media: "print" });
await p.evaluate(() => document.fonts.ready); // don't race webfont loading
await p.pdf({
  path: out,
  printBackground: true,
  preferCSSPageSize: true, // without this you silently ship US Letter
  tagged: true, // real StructTreeRoot and /Lang
  outline: true, // bookmarks from headings
});
await b.close();
```

Measured on a six-page proposal with a cover, a 28-row table spanning three pages, a code block and a
landscape appendix: **1.1s, 94KB, correctly tagged, correct A4.**

**Write output next to the project, not to `~/Downloads`.**

⚠️ **`playwright-core` ships no browser binaries**, and the failure surfaces only at render time,
not install time. Use the full `playwright` package.

⚠️ **`printBackground: true` is required** or every background tint, status chip, and table stripe
disappears.

⚠️ **Await `document.fonts.ready`.** `networkidle` waits for the network, not for font application,
and Chromium will happily print a proposal set in Times New Roman.

## The trap that ships a wrong-sized document

⚠️ **`preferCSSPageSize` defaults to `false`, and then Chromium ignores your `@page { size: A4 }` and
emits US Letter.** Measured: 612×792pt with it off, correct with it on.

**For a UK agency with US clients this is the single most likely way to ship a wrong-looking document
without noticing**, because nothing errors and the content still fits.

## Page furniture

⚠️ **This inverts the standard advice: `@page` margin boxes now work in Chromium 151, including page
counters.** "Page 3 of 7" is solved natively in CSS with no template hack.

```css
@page {
  size: A4;
  margin: 24mm 20mm 22mm;
  @top-right {
    content: "Your Company";           /* the authoring org */
    font:
      8pt Inter,
      sans-serif;
    color: #8a8f98;
  }
  @bottom-right {
    content: "Page " counter(page) " of " counter(pages);
    font:
      8pt Inter,
      sans-serif;
  }
}
@page cover {
  margin: 0;
  @top-right {
    content: none;
  }
  @bottom-right {
    content: none;
  }
}
.cover {
  page: cover;
  break-after: page;
}
```

Verified working in Chromium: margin boxes · `counter(page)` and `counter(pages)` · `@page :first` ·
named pages with per-page size · `orphans` / `widows`.

**Two Chromium gaps, both worth knowing precisely:**

- ⚠️ **`string-set` / `string()` running titles don't just fail to substitute — the entire margin box
  containing them vanishes from the output.** A header naming the _current section_ is impossible in
  Chromium. WeasyPrint does it correctly.
- ⚠️ **`counter(page)` in normal body content renders `0`.** It only works inside a margin box.

**On `headerTemplate` / `footerTemplate` — use `@page` margin boxes instead, and leave
`displayHeaderFooter` off.** They're now the fallback, not the default:

- **Inheritance is total.** A class defined in the page's CSS renders as plain unstyled Times in a
  template.
- ⚠️ **With no explicit `font-size` a template renders at 0.75pt — not small, invisible.** (With an
  explicit size it renders correctly, so the "fixed small scale" claim is wrong; the real hazard is
  the default.)
- **`<img src="file://…">` does not load.** A `data:` URI does.
- They **coexist with and duplicate** `@page` margin boxes — you get `Page 1 of 5` twice per page.

## Fonts, and the Type 3 disaster

⚠️ **Variable fonts are silently destroyed by Chromium's PDF export.** An embedded `InterVariable`
came out as **Type 3** fonts — one object per instance, named things like
`InterVariable_opsz100000_wght2BC0000`. Type 3 is procedural glyph drawing: bigger files, worse
rendering in some viewers, and unusable for PDF/A.

⚠️ **Faux bold triggers it too.** Setting `font-weight: 600` with only a 400 face declared produced
Type 3. **Declaring a real SemiBold face fixed it and cut the file from 163KB to 94KB — a 42%
reduction**, purely from removing glyph procedures.

> **Ship static font files, never variable, and declare a real face for every weight you use.**

**Verify it:** `pdffonts out.pdf` — every row must read **`CID TrueType`, `emb yes`, `sub yes`.**

**On licensing**, checked against actual `fsType` bits rather than lore: Georgia, Times New Roman and
Arial all permit embedding, and OFL fonts are unrestricted. SIL's FAQ confirms embedding in a
commercially sold PDF is permitted in full or subset, **and does not change the licence of the
document itself.** So Inter, Source Serif 4, IBM Plex, EB Garamond and JetBrains Mono are all safe to
ship.

⚠️ **But ship your own fonts anyway** — Georgia and Arial don't exist on a Linux box or in Docker, so
if rendering ever moves off this Mac they silently substitute and the document reflows.

## Breaks and tables

**These work, and the old "Chromium ignores orphans and widows" claim is no longer true.** An
eight-page stress document with 25 headings, five long code blocks and a 28-row table produced
**zero stranded headings and zero split code blocks**, with the table header repeating on all three
pages it spanned.

A 36-position boundary sweep, shifting the break point in 2mm steps, left **only ever 0 or 3 lines on
the page — never 1 or 2.** That's `orphans: 3` honoured exactly.

```css
thead {
  display: table-header-group;
} /* the bit that makes headers repeat */
tr {
  break-inside: avoid;
}
h2,
h3 {
  break-after: avoid;
}
p {
  orphans: 3;
  widows: 3;
}
caption {
  caption-side: top;
  text-align: left;
  break-after: avoid;
}
```

⚠️ **The failure mode on page 7 is a missing five lines of CSS, not the technology.** Without
`break-after: avoid` on headings and `display: table-header-group` on `thead`, you get stranded
headings and a table whose header appears once.

**Two limits that genuinely can't be satisfied:** a single table cell taller than a page will split,
and `break-inside: avoid` on a block taller than one page is ignored rather than looping.

## Metadata Chromium cannot write

⚠️ **Chromium writes only `Title`, `Creator` and `Producer`. There is no way to set `Author`,
`Subject`, or `Keywords`.** For a document that gets forwarded around a client's organisation,
a real author name in File → Properties is worth having.

Three lines with pypdf, and **tagging survives the round-trip**:

```python
from pypdf import PdfReader, PdfWriter
r = PdfReader("raw.pdf"); w = PdfWriter(clone_from=r)
w.add_metadata({"/Title": "…", "/Author": "<authoring org>", "/Subject": "…"})
with open("final.pdf", "wb") as f: w.write(f)
```

`tagged: true` and `outline: true` cost about +76% file size on a text-heavy document and are worth
it — a real structure tree, a language, and bookmarks from the heading hierarchy.

## Images

⚠️ **Chromium embeds images at their original resolution and gives you no way to change it.** A
3000×2000 photo landed at **433 PPI** — five times more pixels than print needs. There is no
Chromium or Playwright option for this.

> **Resize images before they reach the renderer.** Target ~150 PPI at final print size — a
> full-width A4 image at 170mm needs about 1000px. **This is the whole ballgame; everything else is
> rounding.**

Photos as JPEG, not PNG — a PNG source stayed at 971KB after downsampling where the JPEG compressed
to 103KB. Diagrams and charts as **SVG**, which stays fully vector through both engines with its text
still selectable, and is typically single-digit KB.

**A text-and-vector six-page proposal came out at 94KB. Text is never the problem; images always
are.**

## Verify by looking

```bash
pdftoppm -png -r 150 out.pdf page   # then actually read the images
pdfinfo out.pdf | grep -Ei 'title|author|pages|tagged|page size'
pdffonts out.pdf                    # every row: CID TrueType, emb yes, sub yes
pdfimages -list out.pdf             # nothing above ~200 PPI
```

**A file existing is not verification** — same discipline as `e2e-testing` and `demo-recording`.
Rendering back to images catches the orphaned heading, the clipped table, the missing glyph, and the
chart that rendered blank because a font never loaded.

**Check the last page** — a single trailing line is the most common thing to fix. **And check it in
greyscale**, since the accent colour is doing semantic work.

## When to use WeasyPrint instead

It's installed, and it's strictly better on four things:

1. ⚠️ **PDF/A and PDF/UA — Chromium simply cannot produce these.** WeasyPrint supports `--pdf-variant`
   for pdf/a-1b through 4f and pdf/ua-1 and 2. **Requires `<html lang="en">`** or it errors.
2. **Running headers naming the current section** (`string()`), which Chromium drops entirely.
3. ⚠️ **Image downsampling** — `--optimize-images -D 150 -j 80` took a 5.4MB document to **1.1MB**.
4. **Exact page geometry** (Chromium's A4 is 594.96pt against the exact 595.276).

⚠️ **WeasyPrint needs an explicit `<meta charset="utf-8">`** or it mis-decodes the file — an em-dash
came out as `â€"`. Chromium sniffs correctly.

It's a print engine, not a browser, so modern layout and anything JS-driven is out.

**Typst 0.15.1 is genuinely production-ready** — 0.5s compiles, tagged by default, exact geometry.
The reason not to adopt it is not quality: **you cannot reuse anything.** No components, no design
tokens, no devtools to iterate layout in, and the knowledge doesn't transfer. For someone whose whole
day is HTML and CSS, that's a second skill maintained for one output format.

## Delivery

⚠️ **Delivery is a manual gate. Never send a client-facing document yourself.**

**Produce the artifact, name it properly, say where it is. Do not post it, email it, or upload it** —
a document that reaches a client before its author has read it is not a time saving, it's an
incident. The person who commissioned it decides when it goes out.

**Naming:** follow whatever convention the project already uses. If there is none,
`Client_Project_DocType_YYYY-MM-DD.pdf` sorts correctly and survives being forwarded.
