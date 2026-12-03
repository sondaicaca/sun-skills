---
name: documents
description: "Produces .docx and/or .pdf files covering the full document lifecycle with PDF/A export."
---

# documents

# Documents

Turn a brief like *"4-page Q3 report, letterhead + TOC + page numbers, both .docx and PDF/A"* into a **finished pair of files a human downloads, opens, prints, and sends** — not a draft, not an outline, not an "open this in Word and add a TOC yourself" handoff. Standalone: this skill owns read, create, edit, merge, split, OCR, watermark, encrypt, form-fill, and export.

> **Tier B — claude-sonnet.** Document craft is structural reasoning + tool wiring, not open-ended creativity or financial/security stakes.

**The job this skill exists to do well:** most generated documents look like a body of text dumped on a page. They are missing the things a reader *expects* in a polished doc — a real heading hierarchy that drives a real TOC, cross-references that resolve, page numbers that don't drift, a letterhead that survives export, and (for PDF) a deterministic export profile (PDF/A for archival, flattened forms for filing). This skill is opinionated about *finished*: every produced document carries the structural elements its format makes possible, and every export decision is named (PDF/A vs print PDF vs flattened-form PDF; .docx vs .doc-via-soffice). If the file would still need a human pass in Word to "make it look right", the skill failed.

---

## When to use / when not to

**Use it** whenever the task involves a document file — creating, editing, merging, splitting, OCR'ing, watermarking, encrypting, filling, or even just identifying an upload. Including casual phrasings: "send this as a Word doc", "make me a report", "what's in this upload", "stitch these PDFs together", "redact this", "make this scan searchable".

**Don't use it** for: spreadsheets (→ `spreadsheets`), slide decks (→ `presentations`), Google Docs API work (→ `gdocs-integration`), or pure prose drafting where no file is produced (→ `write-spec`, `content-creation`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: task, format(s), source file (if editing), template, output path. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `template` — default to `none` (plain professional) and note it. Never stall on `format` — infer from the wording ("Word doc" → docx, "PDF" → pdf, "report" → docx+pdf if archival-sounding).

**Step 2 — Identify and route.** For any uploaded/source file, run `stat` + `file` and consult the router table in **A**. Never `cat` a binary blindly. For new files, jump straight to the create path in **B** (PDF) or **C** (DOCX).

**Step 3 — Lay out the structure before the body.** Heading hierarchy (H1/H2/H3 — never skip a level), section numbering scheme, TOC entries planned, cross-references mapped, letterhead/header/footer planned, page-number scheme decided. This is the spine — see *Document craft*.

**Step 4 — Build the document.** Apply the format-specific code path (B for PDF, C for DOCX). Carry the structural plan from Step 3 verbatim — don't improvise heading levels on the fly. For docx+pdf pairs, build the .docx as the source of truth, then export the PDF from it (LibreOffice headless) so they stay in sync.

**Step 5 — Apply finishing touches.** TOC field (docx) or built TOC (PDF) populated. Page numbers verified across orientations. Cross-references resolved (not `[REF]` placeholders). Letterhead survives export. Export profile correct (PDF/A for archival, flattened for forms, encrypted only if asked).

**Step 6 — Validate and quality-check.** Run `validate.py` on docx, `pdfinfo` on PDF, verify file opens without errors. Then run the quality checklist below. If any line fails, fix it before delivery — do not ship a file that fails its own checklist.

---

## Document craft

### Heading hierarchy is the spine — get it right or nothing else works

A real TOC, working cross-references, screen-reader navigation, and the side-panel "Document Outline" in Word all derive from one thing: heading style assignments. Rules and reasons:

- **Use styles, not formatting.** A 16pt-bold paragraph is *not* a heading. Word's TOC field and the docx outline read `<w:pStyle w:val="Heading1">`. ReportLab's TOC reads `styles['Heading1']` style objects. If you bold-and-enlarge instead, the TOC field comes back empty and you'll blame the TOC.
- **Never skip a level.** H1 → H3 produces a broken outline and a TOC with phantom indents. If you need a visual break smaller than H1 but no H2 exists, add the H2.
- **Outline level matches heading level.** In docx, set `outlineLevel: 0` for H1, `1` for H2, etc. — this is what drives the navigation pane *and* the TOC field's depth filter.
- **One H1 per section, not per page.** H1 is the chapter, not a decoration.

### Table of contents — the field, not the typing

A TOC that you typed by hand is wrong before the second edit. Always use the field:

- **DOCX:** `TableOfContents` element from docx-npm — `new TableOfContents("Contents", { hyperlink: true, headingStyleRange: "1-3" })`. On first open in Word the user is prompted to update fields; if you want it pre-populated, run a `soffice --headless --convert-to docx` round-trip or insert the cached TOC XML.
- **PDF (ReportLab):** use the built-in `TableOfContents` flowable, register a `notify('TOCEntry', ...)` callback in each heading style's `afterDraw`, and run a two-pass build (`doc.multiBuild(story)`) so page numbers resolve.
- **Depth:** 3 levels for most docs. >3 = the doc is too deep; restructure.

### Cross-references must resolve, not read as `[REF]`

- **DOCX:** use `Bookmark` + `InternalHyperlink` (docx-npm), or `<w:bookmarkStart>` + `<w:hyperlink w:anchor="...">` in raw XML. A `[See section 3]` typed as literal text will not update when section 3 moves.
- **PDF:** `<a href="#bookmark">` inside `Paragraph` markup, and `Bookmark`/`destination` flowables to register the targets. Run the two-pass `multiBuild` so anchors resolve before the PDF is sealed.
- **Quality check forbids any `[REF]`, `[TBD]`, or `XX` placeholder in the shipped file.**

### Page numbers, headers, footers — section-aware or they drift

The classic failure: page numbers reset on every section break, or run portrait through a landscape page that needed rotation. Rules:

- **DOCX:** define headers/footers per section, not per document. Use `PageNumber.CURRENT` and `PageNumber.TOTAL_PAGES` from docx-npm — never literal "Page 1". For "Page X of Y", both fields go in one paragraph.
- **PDF:** ReportLab's `canvas.drawString` in `onLaterPages` callback — `doc.page` for current, second pass for total. Set page-number font and color *once* in the canvas state to avoid per-page drift.
- **Landscape sections:** keep the page-number anchor in the same physical corner. If portrait footer is bottom-right (DXA), the landscape rotated equivalent is also bottom-right *of the rotated page* — set both explicitly.

### Letterhead — survives export or it didn't ship

A letterhead built as a floating image in the body will move when content reflows. Real letterhead:

- **DOCX:** image goes in the **section header**, not the body. Anchor as `behindDoc` so text flows under it, set `wrap: none`. Logo image embedded (not linked) so the file is self-contained.
- **PDF:** draw on `canvas` in the `onFirstPage` / `onLaterPages` callback, *not* in the story flow. Use absolute coordinates from page corners, not from content area.
- **Test:** add a long paragraph and verify the letterhead stays put. Export to PDF and verify it survives the round trip.

### PDF export profiles — name the profile, don't guess

| Profile | When | How |
|---|---|---|
| **Print PDF** (default) | Generic share, email attachment | Default ReportLab output |
| **PDF/A-1b** | Archival, legal, government filing | `pikepdf` post-process: embed all fonts, set `/OutputIntent`, strip transparency. ReportLab can't write PDF/A natively. |
| **Flattened form** | Filed form (no further editing) | `qpdf --flatten-annotations=all in.pdf out.pdf` after `acroform` fill |
| **Encrypted** | Distribution control | `PdfWriter.encrypt(user, owner)` — 256-bit AES if `use_aes=True` |

**PDF/A gotchas:** (1) all fonts must be embedded (`fontEncoding` set, no `Helvetica` reference — embed `Helvetica.ttf` instead, or use `DejaVuSans`); (2) no transparency on any object (flatten any PNG with alpha first); (3) device-independent color (no RGB on print-only PDF/A-2b — convert to CMYK or use sRGB ICC); (4) XMP metadata required, set with `pikepdf.open(...).Root.Metadata`. Failing any of these silently produces a "PDF/A-flavored" file that fails Veraconformance.

### Word ↔ PDF round trip — the LibreOffice headless rule

For a docx+pdf pair from the same source, **never** generate the .docx and the .pdf separately — they will drift. Build the .docx with docx-npm, then:

```bash
soffice --headless --convert-to pdf --outdir out/ source.docx
```

LibreOffice will render the docx exactly as Word would (modulo known quirks: SmartArt drops to bitmap, complex equations may rasterize). For PDF/A: `--convert-to "pdf:writer_pdf_Export:SelectPdfVersion=1"` (1=PDF/A-1b, 2=PDF/A-2b, 3=PDF/A-3b).

---

## Router (A) — file reading for any uploaded file

Never `cat` a file blindly. Always identify first.

```bash
stat -c '%s bytes' /mnt/user-data/uploads/file
file /mnt/user-data/uploads/file
```

| Extension | First move |
|---|---|
| `.pdf` | `pdfinfo` + `pdftotext -f 1 -l 1 ... - \| head -20` → Subskill B |
| `.docx` | `pandoc file.docx -t markdown \| head -200` → Subskill C |
| `.doc` | Convert via `scripts/office/soffice.py` first |
| `.xlsx/.xlsm` | `openpyxl` sheet names + head 5 rows → **spreadsheets** skill |
| `.xls` | `pd.read_excel(engine="xlrd", nrows=5)` |
| `.pptx` | python-pptx slide count → **presentations** skill |
| `.csv/.tsv` | `pd.read_csv(nrows=5)` — never raw `cat` |
| `.json` | `jq 'type'` then structure |
| `.jsonl` | `head -3 \| jq .` + `wc -l` |
| `.jpg/.png/.gif/.webp` | Already in vision context — no disk read needed |
| `.zip/.tar` | List only: `unzip -l` or `tar -tf` — never auto-extract |
| `.epub/.odt/.rtf` | `pandoc file -t plain \| head -200` |
| `.txt/.md/.log` | `wc -c` then `head` if >20KB |
| Unknown | `file` then `xxd \| head -5` |

**Critical:** `read_only=True` on openpyxl for large files. Images are in vision context — no disk read.

---

## B — PDF

### Diagnose first
```bash
pdfinfo document.pdf                           # pages, metadata
pdftotext -f 1 -l 1 document.pdf - | head -20  # text or scanned?
pdfimages -list document.pdf                   # embedded images?
pdffonts document.pdf                          # font encoding issues?
```

**When to extract vs rasterize:**
- Content / data → extract text (pypdf / pdfplumber) — ~300 tokens/page
- Charts / layout / scanned → rasterize — ~1600 tokens/page

### Read / extract
```python
# Text — pypdf
from pypdf import PdfReader
r = PdfReader("doc.pdf")
text = "".join(p.extract_text() for p in r.pages)

# Layout-aware — pdfplumber
import pdfplumber
with pdfplumber.open("doc.pdf") as pdf:
    for page in pdf.pages:
        print(page.extract_text())
        tables = page.extract_tables()

# Visual inspect — rasterize page N
# pdftoppm -jpeg -r 150 -f N -l N doc.pdf /tmp/page && ls /tmp/page-*.jpg
```

### Create (with TOC + page numbers + headings)
```python
from reportlab.lib.pagesizes import letter
from reportlab.platypus import (SimpleDocTemplate, Paragraph, Spacer, PageBreak,
                                  BaseDocTemplate, PageTemplate, Frame)
from reportlab.platypus.tableofcontents import TableOfContents
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle

class MyDocTemplate(BaseDocTemplate):
    def afterFlowable(self, flowable):
        if flowable.__class__.__name__ == 'Paragraph':
            style = flowable.style.name
            text = flowable.getPlainText()
            if style == 'Heading1':
                self.notify('TOCEntry', (0, text, self.page))
            elif style == 'Heading2':
                self.notify('TOCEntry', (1, text, self.page))

def header_footer(canvas, doc):
    canvas.saveState()
    canvas.setFont('Helvetica', 9)
    canvas.drawRightString(letter[0] - 72, 30, f"Page {doc.page}")
    canvas.drawString(72, letter[1] - 40, "Letterhead — Acme Co.")
    canvas.restoreState()

styles = getSampleStyleSheet()
doc = MyDocTemplate("report.pdf", pagesize=letter)
frame = Frame(72, 72, letter[0]-144, letter[1]-144, id='normal')
doc.addPageTemplates([PageTemplate(id='all', frames=frame,
                                    onPage=header_footer)])

toc = TableOfContents()
toc.levelStyles = [ParagraphStyle(fontName='Helvetica-Bold', fontSize=12, name='TOC1'),
                   ParagraphStyle(fontName='Helvetica', fontSize=10, leftIndent=20, name='TOC2')]

story = [
    Paragraph("Q3 Report", styles['Title']),
    Paragraph("Contents", styles['Heading1']), toc, PageBreak(),
    Paragraph("1. Executive Summary", styles['Heading1']),
    Paragraph("Body text...", styles['Normal']),
]
doc.multiBuild(story)  # TWO-PASS — required for TOC page-number resolution
# NEVER use unicode subscripts (₀₁₂) — use <sub>2</sub> tags
```

### Merge / split / rotate / watermark
```python
from pypdf import PdfReader, PdfWriter

# Merge
w = PdfWriter()
for f in ["a.pdf", "b.pdf"]:
    for p in PdfReader(f).pages: w.add_page(p)
with open("merged.pdf", "wb") as o: w.write(o)

# Split (one page each)
r = PdfReader("input.pdf")
for i, p in enumerate(r.pages):
    w = PdfWriter(); w.add_page(p)
    with open(f"page_{i+1}.pdf", "wb") as o: w.write(o)

# Rotate
page = PdfReader("input.pdf").pages[0]
page.rotate(90)

# Watermark
wm = PdfReader("watermark.pdf").pages[0]
r = PdfReader("doc.pdf"); w = PdfWriter()
for p in r.pages: p.merge_page(wm); w.add_page(p)
with open("watermarked.pdf", "wb") as o: w.write(o)
```

CLI: `qpdf --empty --pages a.pdf b.pdf -- merged.pdf`

### OCR
```python
import pytesseract
from pdf2image import convert_from_path
images = convert_from_path("scanned.pdf")
text = "\n\n".join(pytesseract.image_to_string(img) for img in images)
```

### Forms
```python
r = PdfReader("form.pdf")
fields = r.get_fields() or {}
for name, field in fields.items():
    print(name, field.get('/V', ''), field.get('/FT', ''))
# Flatten after fill: qpdf --flatten-annotations=all filled.pdf final.pdf
```

### Encrypt / decrypt
```python
w = PdfWriter()
for p in PdfReader("in.pdf").pages: w.add_page(p)
w.encrypt("userpass", "ownerpass")
with open("enc.pdf", "wb") as o: w.write(o)
# Decrypt: qpdf --password=X --decrypt enc.pdf out.pdf
```

### PDF/A export (post-process)
```python
import pikepdf
pdf = pikepdf.open("report.pdf")
# Set PDF/A intent + XMP metadata
with pdf.open_metadata() as meta:
    meta['pdfaid:part'] = '1'
    meta['pdfaid:conformance'] = 'B'
    meta['dc:title'] = 'Q3 Report'
pdf.save("report-pdfa.pdf")
# Or via LibreOffice from a .docx source:
#   soffice --headless --convert-to "pdf:writer_pdf_Export:SelectPdfVersion=1" source.docx
```

---

## C — DOCX

### Read / convert
```bash
pandoc --track-changes=all document.docx -o output.md
python scripts/office/unpack.py document.docx unpacked/
python scripts/office/soffice.py --headless --convert-to pdf document.docx
```

### Create new (docx npm) — with TOC + headings + headers/footers
```javascript
const { Document, Packer, Paragraph, TextRun, Table, TableRow, TableCell,
        Header, Footer, HeadingLevel, AlignmentType, PageOrientation,
        LevelFormat, ExternalHyperlink, Bookmark, InternalHyperlink,
        TableOfContents, BorderStyle, WidthType, ShadingType, PageNumber,
        PageBreak, ImageRun } = require('docx');

const doc = new Document({
  numbering: { config: [
    { reference: "bullets", levels: [{ level: 0, format: LevelFormat.BULLET, text: "•",
        alignment: AlignmentType.LEFT,
        style: { paragraph: { indent: { left: 720, hanging: 360 }}}}]},
    { reference: "numbers", levels: [{ level: 0, format: LevelFormat.DECIMAL, text: "%1.",
        alignment: AlignmentType.LEFT,
        style: { paragraph: { indent: { left: 720, hanging: 360 }}}}]},
  ]},
  styles: {
    default: { document: { run: { font: "Arial", size: 24 }}},
    paragraphStyles: [{
      id: "Heading1", name: "Heading 1", basedOn: "Normal", next: "Normal",
      run: { size: 32, bold: true, font: "Arial" },
      paragraph: { spacing: { before: 240, after: 240 }, outlineLevel: 0 }
    }, {
      id: "Heading2", name: "Heading 2", basedOn: "Normal", next: "Normal",
      run: { size: 28, bold: true, font: "Arial" },
      paragraph: { spacing: { before: 200, after: 120 }, outlineLevel: 1 }
    }]
  },
  sections: [{
    properties: { page: { size: { width: 12240, height: 15840 },
      margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 }}},
    headers: { default: new Header({ children: [new Paragraph({
      children: [new TextRun("Acme Co. — Q3 Report")] })] }) },
    footers: { default: new Footer({ children: [new Paragraph({
      alignment: AlignmentType.RIGHT,
      children: [
        new TextRun("Page "),
        new TextRun({ children: [PageNumber.CURRENT] }),
        new TextRun(" of "),
        new TextRun({ children: [PageNumber.TOTAL_PAGES] })
      ] })] }) },
    children: [
      new Paragraph({ heading: HeadingLevel.TITLE,
        children: [new TextRun("Q3 Report")] }),
      new Paragraph({ heading: HeadingLevel.HEADING_1,
        children: [new TextRun("Contents")] }),
      new TableOfContents("Contents", { hyperlink: true, headingStyleRange: "1-3" }),
      new Paragraph({ children: [new PageBreak()] }),
      new Paragraph({ heading: HeadingLevel.HEADING_1,
        children: [new Bookmark({ id: "exec", children: [new TextRun("1. Executive Summary")] })] }),
      new Paragraph({ children: [new TextRun("Revenue grew 12% QoQ. See ")] ,
        // cross-reference, not literal "[See section 2]"
        children: [new InternalHyperlink({ anchor: "details", children: [new TextRun("section 2")] })] }),
      new Paragraph({ numbering: { reference: "bullets", level: 0 },
        children: [new TextRun("Bullet item")] }),
      new Paragraph({ children: [new PageBreak()] }),
      new Paragraph({ heading: HeadingLevel.HEADING_1,
        children: [new Bookmark({ id: "details", children: [new TextRun("2. Details")] })] }),
    ]
  }]
});
Packer.toBuffer(doc).then(buf => require('fs').writeFileSync("out.docx", buf));
```

**Critical rules:**
- US Letter = 12240×15840 DXA (always set explicitly)
- Landscape: portrait dimensions + `orientation: PageOrientation.LANDSCAPE`
- Lists: NEVER `•` unicode bullets — use `LevelFormat.BULLET` with numbering config
- Tables: always set BOTH `columnWidths` on table AND `width` on each cell in DXA
- Table width = sum of columnWidths exactly
- Shading: `ShadingType.CLEAR` never SOLID (black background bug)
- `PageBreak` must live inside a `Paragraph`
- Element order in `<w:pPr>`: `<w:pStyle>` → `<w:numPr>` → `<w:spacing>` → `<w:ind>` → `<w:jc>` → `<w:rPr>`
- TOC populates only after Word "Update Fields" prompt on first open; for pre-populated TOC, round-trip through soffice or insert cached TOC XML
- Headings drive the TOC — `outlineLevel: 0` for H1, `1` for H2, etc.
- Cross-refs: `Bookmark` (target) + `InternalHyperlink` (link) — never literal "[See section 3]"

### Edit existing (XML)
```bash
python scripts/office/unpack.py doc.docx unpacked/
# edit unpacked/word/document.xml with str_replace tool
python scripts/office/pack.py unpacked/ output.docx --original doc.docx
python scripts/office/validate.py output.docx
```

**Tracked changes XML:**
```xml
<w:ins w:id="1" w:author="Claude" w:date="2025-01-01T00:00:00Z">
  <w:r><w:t>new text</w:t></w:r>
</w:ins>
<w:del w:id="2" w:author="Claude" w:date="2025-01-01T00:00:00Z">
  <w:r><w:delText>old text</w:delText></w:r>
</w:del>
```

**Add comments:**
```bash
python scripts/comment.py unpacked/ 0 "Comment text"
python scripts/comment.py unpacked/ 1 "Reply" --parent 0
```

### Validate
```bash
python scripts/office/validate.py output.docx
```

---

## Output format

Always deliver all 4 sections, in this order. Never deliver an outline in place of the full package, and never deliver markdown in place of the actual file.

```
## DOCUMENT PACKAGE — [title]

### 1. BRIEF
Task · Format(s) · Template · Output path(s) · Profile (PDF/A | print | encrypted | flattened-form | none)

### 2. BUILD STEPS
The actual code run (Python / Node / shell) — runnable and complete, not pseudocode.
TOC strategy named. Header/footer strategy named. Cross-refs listed.

### 3. FILE(S) PRODUCED
Path: <output_path>
Size: <bytes>
Pages: <N> (PDF) or sections/words (docx)
Validation: <validate.py result> or <pdfinfo summary>

### 4. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"Create a 4-page polished Q3 report as both .docx and PDF/A — letterhead, TOC, numbered headings, page numbers, cross-references"* — task: Q3 report; format: docx+pdf (PDF/A-1b); template: letterhead; output_path: `out/q3-report.{docx,pdf}`.

### 1. BRIEF
Task: 4-page Q3 financial report with letterhead, TOC, numbered headings (1, 1.1, 2, ...), per-page footer "Page X of Y", cross-reference from Executive Summary to Details section.
Format: docx (source of truth) + PDF/A-1b (archival export)
Template: letterhead (Acme Co. in header)
Output paths: `out/q3-report.docx` · `out/q3-report.pdf`
Profile: PDF/A-1b

### 2. BUILD STEPS

**Step A — build the .docx with docx-npm:**

```javascript
const { Document, Packer, Paragraph, TextRun, Header, Footer, HeadingLevel,
        AlignmentType, LevelFormat, Bookmark, InternalHyperlink,
        TableOfContents, PageNumber, PageBreak } = require('docx');

const doc = new Document({
  numbering: { config: [
    { reference: "section-numbers",
      levels: [
        { level: 0, format: LevelFormat.DECIMAL, text: "%1.",
          alignment: AlignmentType.LEFT,
          style: { paragraph: { indent: { left: 0, hanging: 360 }}}},
        { level: 1, format: LevelFormat.DECIMAL, text: "%1.%2",
          alignment: AlignmentType.LEFT,
          style: { paragraph: { indent: { left: 360, hanging: 540 }}}},
      ]},
  ]},
  styles: {
    default: { document: { run: { font: "Calibri", size: 22 }}},
    paragraphStyles: [
      { id: "Heading1", name: "Heading 1", basedOn: "Normal", next: "Normal",
        run: { size: 32, bold: true, font: "Calibri", color: "1F3864" },
        paragraph: { spacing: { before: 360, after: 200 }, outlineLevel: 0 }},
      { id: "Heading2", name: "Heading 2", basedOn: "Normal", next: "Normal",
        run: { size: 26, bold: true, font: "Calibri", color: "2E74B5" },
        paragraph: { spacing: { before: 240, after: 120 }, outlineLevel: 1 }},
    ]
  },
  sections: [{
    properties: { page: { size: { width: 12240, height: 15840 },
      margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 }}},
    headers: { default: new Header({ children: [new Paragraph({
      alignment: AlignmentType.LEFT,
      children: [new TextRun({ text: "ACME CO.", bold: true, size: 24, color: "1F3864" }),
                 new TextRun({ text: "   |   Q3 FY2026 Financial Report", size: 20, color: "808080" })]
    })] })},
    footers: { default: new Footer({ children: [new Paragraph({
      alignment: AlignmentType.RIGHT,
      children: [
        new TextRun({ text: "Page ", size: 18 }),
        new TextRun({ children: [PageNumber.CURRENT], size: 18 }),
        new TextRun({ text: " of ", size: 18 }),
        new TextRun({ children: [PageNumber.TOTAL_PAGES], size: 18 }),
      ]
    })] })},
    children: [
      new Paragraph({ heading: HeadingLevel.TITLE,
        children: [new TextRun({ text: "Q3 FY2026 Report", bold: true, size: 44 })] }),
      new Paragraph({ heading: HeadingLevel.HEADING_1,
        children: [new TextRun("Contents")] }),
      new TableOfContents("Contents", { hyperlink: true, headingStyleRange: "1-2" }),
      new Paragraph({ children: [new PageBreak()] }),

      // Section 1
      new Paragraph({ heading: HeadingLevel.HEADING_1,
        numbering: { reference: "section-numbers", level: 0 },
        children: [new Bookmark({ id: "exec",
          children: [new TextRun("Executive Summary")] })] }),
      new Paragraph({ children: [
        new TextRun("Revenue grew 12% QoQ to $48.2M, ahead of plan. Gross margin improved 180 bps to 64.5%. "),
        new TextRun("Operating expenses came in 4% under budget. Full driver decomposition is in "),
        new InternalHyperlink({ anchor: "details",
          children: [new TextRun({ text: "Section 2", style: "Hyperlink" })] }),
        new TextRun(".")
      ]}),
      new Paragraph({ heading: HeadingLevel.HEADING_2,
        numbering: { reference: "section-numbers", level: 1 },
        children: [new TextRun("Headline Metrics")] }),
      new Paragraph({ children: [new TextRun(
        "Revenue $48.2M (+12% QoQ, +27% YoY). ARR $192M. Net retention 118%. New logos 34. " +
        "Cash & equivalents $112M.")] }),
      new Paragraph({ children: [new PageBreak()] }),

      // Section 2
      new Paragraph({ heading: HeadingLevel.HEADING_1,
        numbering: { reference: "section-numbers", level: 0 },
        children: [new Bookmark({ id: "details",
          children: [new TextRun("Details")] })] }),
      new Paragraph({ heading: HeadingLevel.HEADING_2,
        numbering: { reference: "section-numbers", level: 1 },
        children: [new TextRun("Revenue Drivers")] }),
      new Paragraph({ children: [new TextRun(
        "Expansion accounted for 58% of net-new ARR ($8.4M). New-logo ARR was $4.1M from " +
        "34 wins (avg ACV $121k). Churn was 1.8%, the lowest in 6 quarters.")] }),
      new Paragraph({ heading: HeadingLevel.HEADING_2,
        numbering: { reference: "section-numbers", level: 1 },
        children: [new TextRun("Margin Decomposition")] }),
      new Paragraph({ children: [new TextRun(
        "Gross margin +180 bps was driven by: (a) infra unit-cost down 9% after the GCP commit " +
        "renegotiation; (b) support cost-per-customer down 6% from deflection automation; " +
        "(c) a one-time credit from the AWS Marketplace fee adjustment (~40 bps, non-recurring).")] }),
      new Paragraph({ children: [new PageBreak()] }),

      // Section 3
      new Paragraph({ heading: HeadingLevel.HEADING_1,
        numbering: { reference: "section-numbers", level: 0 },
        children: [new TextRun("Outlook")] }),
      new Paragraph({ children: [new TextRun(
        "Q4 guide: $51-53M revenue (+6-10% QoQ). FY26 raised to $182-186M. Risks: FX " +
        "exposure on the EMEA book (~14% of ARR), and Q4 enterprise renewal concentration " +
        "in the top 10 accounts.")] }),
    ]
  }]
});

Packer.toBuffer(doc).then(buf => require('fs').writeFileSync("out/q3-report.docx", buf));
```

**Step B — export to PDF/A-1b via LibreOffice headless:**

```bash
mkdir -p out
soffice --headless \
  --convert-to "pdf:writer_pdf_Export:SelectPdfVersion=1" \
  --outdir out/ \
  out/q3-report.docx

# Verify PDF/A conformance metadata
pdfinfo out/q3-report.pdf | grep -E "Pages|PDF version|Producer"
python -c "import pikepdf; p=pikepdf.open('out/q3-report.pdf'); print(dict(p.open_metadata()))"
```

**TOC strategy:** docx-npm `TableOfContents` field, depth 1-2, hyperlinked. LibreOffice's headless conversion updates the TOC field during export so the PDF ships with a populated TOC out of the box.

**Header/footer strategy:** header text in section header (one section, so it applies to all 4 pages). Footer uses `PageNumber.CURRENT` + `PageNumber.TOTAL_PAGES` fields — live, not literals.

**Cross-refs:** one — `Section 2` link in Executive Summary → `details` bookmark on Details H1. Resolves to a clickable hyperlink in Word and a working PDF anchor after export.

### 3. FILE(S) PRODUCED

```
out/q3-report.docx   — ~28 KB, 4 pages (1 cover/TOC + 3 content), 12 paragraphs, 2 H1, 4 H2
out/q3-report.pdf    — ~62 KB, 4 pages, PDF version 1.4 (PDF/A-1b compliant)

Validation:
  python scripts/office/validate.py out/q3-report.docx   →  OK (no schema errors)
  pdfinfo out/q3-report.pdf                              →  Pages: 4 · PDF version: 1.4
  pikepdf metadata                                       →  pdfaid:part='1', pdfaid:conformance='B'
```

### 4. QUALITY CHECK
- TOC is a field (not typed) and populated after export ✅
- Heading hierarchy uses styles (H1/H2), never skips a level ✅
- Section numbering "1.", "1.1", "2.", "2.1", "2.2", "3." renders correctly ✅
- Page numbers are fields ("Page X of Y"), not literals ✅
- Letterhead in section header, not body — survives export and reflow ✅
- Cross-reference (`Section 2`) resolves to live hyperlink in both .docx and .pdf ✅
- PDF/A-1b: fonts embedded, XMP metadata present, no transparency, conformance flagged ✅
- Both files open without errors, validate.py passes, pdfinfo shows expected page count ✅
- No `[REF]`, `[TBD]`, or unicode-bullet artifacts ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a finished file | Skill stopped after planning structure | Step 6 forbids shipping without the actual file produced and validated |
| File would still need a human pass in Word | Missing TOC field / page numbers / cross-refs | Use the field-based pattern in *Document craft*, not typed substitutes |
| TOC is empty after open | Headings used formatting (bold + large) instead of `Heading1` style | Use real heading styles; the TOC field reads style assignments, not visuals |
| `[See section 3]` reads as literal text, doesn't update | Typed cross-reference instead of `Bookmark` + `InternalHyperlink` | Bookmark the target, hyperlink the reference |
| Page numbers drift / wrong on landscape pages | Page-number text typed as literal, or footer not section-aware | Use `PageNumber.CURRENT`/`TOTAL_PAGES` fields; define footer per section |
| Letterhead disappears or shifts on long content | Letterhead drawn in body flow instead of header | DOCX: image in section header. PDF: draw in `onPage` canvas callback. |
| "PDF/A" file fails Veraconformance | Unembedded fonts / transparency / no XMP / wrong color space | Use LibreOffice `SelectPdfVersion=1` export, or pikepdf post-process — never assume "ReportLab PDF == PDF/A" |
| docx and PDF drift apart in a pair | Generated separately | Build docx as source of truth, export PDF from it via `soffice --headless` |
| Blind `cat` on uploaded files | Skipped router step | Always run `file` + `stat` first; consult router table in Section A |
| `data_only=True` then save | Loading PDF-extracted data with `data_only=True` and saving destroys formulas | Use `pdfplumber` for PDF tables; openpyxl without `data_only` for Excel |
| Empty/garbled output from `pdftotext` | Scanned PDF — no text layer | Check with `pdftotext -f 1 -l 1` first; if empty, route to OCR (pytesseract + pdf2image) |
| Unicode bullets `•` in DOCX | Used literal bullet character | Use `LevelFormat.BULLET` with numbering config — silent XML validation failure otherwise |
| `Packer.toBuffer` cryptic error | `PageBreak` element outside a `Paragraph` | Always wrap `new PageBreak()` inside `new Paragraph({ children: [...] })` |
| Black-background tables | `ShadingType.SOLID` | Use `ShadingType.CLEAR` |
| Form-fill values not visible in PDF viewer | Filled but not flattened | `qpdf --flatten-annotations=all in.pdf out.pdf` after fill |

---

## Quality check

- File(s) actually produced on disk at the declared output path, not just code shown
- TOC is a field (not typed), populated, and depth matches the heading hierarchy
- Every heading uses a real style assignment (Heading1/2/3) — outline level matches
- No heading level is skipped (H1 → H3 without H2)
- Page numbers are fields, render correctly on every page including landscape sections
- Letterhead survives a long-content reflow test and the .docx→.pdf export round trip
- Every cross-reference resolves (no `[REF]`, `[TBD]`, `XX` placeholders)
- PDF export profile is named and correct (PDF/A vs print vs flattened-form vs encrypted)
- For PDF/A: fonts embedded, XMP metadata present, no transparency, conformance flagged in metadata
- For docx+pdf pairs: PDF was generated from the .docx (not separately), so they cannot drift
- `validate.py` passes on docx; `pdfinfo` returns expected page count on PDF
- No unicode-bullet, black-shading, or PageBreak-without-Paragraph artifacts

---

## Integration

**Standalone** — produces a complete document package alone. Optionally:
- Fed by: `write-spec`, `content-creation`, or any skill producing the *prose* this skill formats into a deliverable file.
- Feeds into: `email-send` (attach the produced file), `archive-uploader` (file the PDF/A copy), `signature-request` (DocuSign/HelloSign with the produced PDF as the unsigned source).
- Sibling skills (do NOT duplicate): `spreadsheets` (.xlsx), `presentations` (.pptx), `gdocs-integration` (Google Docs API).
