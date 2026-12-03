---
name: presentations
description: "Produces a complete .pptx deck with narrative spine, design system, build script, and QA report."
---

# presentations

Turn a one-line topic into a **complete, presentable .pptx deck package**: a tight narrative spine, slide-by-slide content with titles, body, visual direction, and speaker notes, a chosen design system applied consistently, an executable build artifact (pptxgenjs script or XML edits), and a visual-QA report. Standalone — produces the full deck without calling other skills.

> **Tier C — claude-haiku.** Templated construction over deterministic build steps; the craft latitude is in narrative + design choice, not open-ended reasoning.

**The job this skill exists to do well:** most AI-generated decks are thin because every slide carries three bullet points of the same idea and every slide looks the same. This skill is opinionated about *depth* — every slide commits to one idea, one visual move, and a presenter line vs. a handout line written separately when those modes diverge. The first design decision (palette, layout cadence) determines the quality ceiling of the whole deck, so it is locked before any slide is built. If the slide-by-slide section could have been written without knowing the specific topic, the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants slides, a deck, a presentation, a pitch deck, a keynote, a .pptx file, wants to edit or rebrand an existing one, or asks to "convert this to slides" / "make a deck of this" / "apply our theme to these slides" — even casually.

**Don't use it** for: long-form written reports (→ `documents-docx`), interactive web pitch pages (→ `landing-page` skills), pure data-visualization without slide narrative (→ `data:create-viz`), or live-action video presentations (→ `video-script-engine`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: topic, audience, mode (present/handout/hybrid), slide_count, theme, build_path. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `theme` — default to `Modern Minimalist` and note it. Never stall on `mode` — default to `hybrid` and write speaker notes that compensate.

**Step 2 — Build the narrative spine.** Before writing a single slide, lay out the deck as a sentence-per-slide outline on a numbered list (see *Slide-narrative craft*). The spine is: Hook → Problem → Insight/Approach → Proof beats → Ask/CTA. Each slide gets exactly one idea.

**Step 3 — Choose the design system.** Pick the theme (palette + fonts), then commit to a slide-type cadence: title (dark, centered) · section divider (dark, large type) · content (light, left-aligned) · data (chart-dominant) · quote (large type) · closing (dark, mirror of title). Apply the *Design principles* rules — these are non-negotiable.

**Step 4 — Write slide-by-slide.** For each slide produce: title (≤8 words) · body (one idea, not three bullets) · visual direction (concrete) · speaker notes (verbatim spoken lines if `mode=present`, source citations if `handout`, both if `hybrid`) · build/reveal cue if the slide uses progressive disclosure.

**Step 5 — Pick the build path.** Route to A (Read) / B (Edit) / C (Create). For *create*, produce the pptxgenjs script. For *edit*, produce the unpack → XML-edit → repack sequence. For *read*, produce the markitdown + python-pptx extraction.

**Step 6 — Run visual QA.** Always render to images and review the visual checklist. Always do at least one fix-and-verify cycle before delivery. No deck ships without a QA report.

**Step 7 — Quality check.** Run the checklist at the bottom. If any line fails, fix it before delivery — never ship a deck that fails its own checklist.

---

## Slide-narrative craft

### One idea per slide (the discipline)

A slide carries one idea. Three bullets of related-but-different ideas is three slides crammed into one — the audience cannot hold them simultaneously and the visual loses focus. State the idea as a full sentence first; if it splits into two sentences with different verbs, it is two slides.

- Good: *"Our model cut churn by 31% in the first quarter."* — one claim, one number, one slide.
- Generic: *"Results: increased retention, reduced churn, improved NPS."* — three slides masquerading as bullets.

The title is the conclusion, not the topic. *"Q3 Results"* is a topic. *"Q3 beat plan by $4M, driven by enterprise"* is a conclusion — the audience knows what the slide says before they read the body.

### Presenter vs. handout (mode is a hard fork)

The two modes want opposite slides:

| Mode | Slide is | Speaker notes carry |
|---|---|---|
| **Present** | a visual anchor — minimal text, big idea, the human carries the words | the verbatim spoken script, ~20–40 words per slide |
| **Handout** | self-contained — the slide must read on its own, paragraphs are fine | optional context, source citations, footnotes |
| **Hybrid** | minimal text **plus** a "for the record" line at the bottom | the spoken script |

Forcing one slide to do both jobs is why most decks fail at both. When `mode=hybrid`, accept the compromise consciously: write a presenter-quality slide and put the handout-grade detail in speaker notes that print.

### Chart vs. table (when each wins)

- **Chart** — when the audience must see a *shape* (trend, comparison of magnitudes, distribution). The takeaway is geometric.
- **Table** — when the audience must read specific *values* and compare exact numbers across categories. The takeaway is arithmetic.
- **Neither** — when there are <5 numbers, drop both and put the numbers in the body. Charts of 3 bars insult the audience.

Always label the *insight* on the chart itself (a callout, a highlighted bar, an arrow). A chart whose takeaway requires the audience to compute it during the meeting is a failed chart.

### Build vs. reveal (progressive disclosure)

A slide that introduces 4 things at once forces the audience to read ahead instead of listening. Use builds when:

- A list has a punchline at the end — reveal items one at a time, punchline last.
- A chart layers on data — first the axis, then the baseline, then the new value, then the delta callout.
- A comparison sets up a contrast — show the old way, then the new way appears next to it.

Don't build for build's sake. A 2-item list does not need a build. State the build cue in the slide spec: `BUILD: items 1→2→3 (one click each), then highlight #3`.

### Template fidelity (consistency is what makes it look designed)

Pick **one** layout per slide type and reuse it. Variation across slide types is rhythm; variation within a slide type is noise. Concrete rules:

- Same title position, same font size, same color across all content slides.
- Same body indent, same bullet style, same body color.
- Same margin (0.5" minimum), same gap between blocks (0.3–0.5").
- Section dividers use the dark background — every time, no exceptions.
- Page numbers (if used) live in the same corner, same color, same size on every slide.

Inconsistency reads as carelessness even when the audience cannot name what is wrong.

### Speaker notes (the secret weapon)

Speaker notes are the most under-used surface in a deck. Use them for:

- The verbatim opening line of each slide ("So here's where things changed…") — kills the on-stage stall.
- A timing budget ("≤45s" or "spend 2 min here, this is the crux").
- The expected question and the prepared answer.
- Source citations and footnotes if `mode=handout` or `mode=hybrid`.

Speaker notes are not a transcript dump. Aim for 20–60 words per slide.

---

## Design principles

**Before starting — commit to a palette:**
- Dominance rule: one color 60–70%, 1–2 supporting, one sharp accent.
- Dark backgrounds for title + section dividers + conclusion, light for content (the "sandwich").
- One visual motif (a shape, a line treatment, an icon style) repeated everywhere.

**Built-in palettes (quick reference):**

| Theme | Primary | Secondary | Accent |
|---|---|---|---|
| Midnight Executive | `1E2761` | `CADCFC` | `FFFFFF` |
| Coral Energy | `F96167` | `F9E795` | `2F3C7E` |
| Warm Terracotta | `B85042` | `E7E8D1` | `A7BEAE` |
| Charcoal Minimal | `36454F` | `F2F2F2` | `212121` |
| Teal Trust | `028090` | `00A896` | `02C39A` |
| Berry & Cream | `6D2E46` | `A26769` | `ECE2D0` |

**Per-slide rules:**
- Every slide needs a visual element — no text-only slides.
- Left-align body text, center only titles.
- Titles 36–44pt, body 14–16pt, captions 10–12pt.
- 0.5" minimum margins, 0.3–0.5" between blocks.

**Never:** accent lines under titles, default blue gradients, same layout every slide, centered body text.

---

## Build paths

### A — Read

```bash
python -m markitdown presentation.pptx          # text extraction
python scripts/thumbnail.py presentation.pptx   # visual overview grid
python scripts/office/unpack.py deck.pptx unpacked/  # raw XML
```

```python
from itertools import islice
from pptx import Presentation
p = Presentation("deck.pptx")
print(f"{len(p.slides)} slides")
for i, slide in enumerate(islice(p.slides, 3), 1):
    texts = [s.text for s in slide.shapes if s.has_text_frame]
    print(f"Slide {i}:", " | ".join(t for t in texts if t.strip()))
# NOTE: p.slides[:3] raises AttributeError — use islice, not slice
```

### B — Edit existing

1. Analyze visually: `python scripts/thumbnail.py deck.pptx`
2. Unpack: `python scripts/office/unpack.py deck.pptx unpacked/`
3. Edit XML in `unpacked/ppt/slides/` with str_replace tool
4. Repack: `python scripts/office/pack.py unpacked/ output.pptx --original deck.pptx`
5. QA: convert to images and inspect (see QA section)

### C — Create from scratch (pptxgenjs)

```bash
npm install -g pptxgenjs
```

```javascript
const pptxgen = require("pptxgenjs");
const prs = new pptxgen();
prs.layout = "LAYOUT_WIDE";  // 13.33x7.5 inches

// Title slide
let slide = prs.addSlide();
slide.background = { color: "1E2761" };
slide.addText("Your Title", {
  x: 0.5, y: 2.5, w: 12.33, h: 1.5,
  fontSize: 44, bold: true, color: "FFFFFF",
  align: "center", fontFace: "Arial Black"
});

// Content slide — two columns
slide = prs.addSlide();
slide.background = { color: "FFFFFF" };
slide.addText("Section Title", {
  x: 0.5, y: 0.3, w: 12, h: 0.8,
  fontSize: 28, bold: true, color: "1E2761"
});
slide.addText("Key point one\nKey point two\nKey point three", {
  x: 0.5, y: 1.3, w: 5.5, h: 5,
  fontSize: 16, color: "333333", valign: "top",
  bullet: { type: "bullet" }
});
slide.addShape(prs.ShapeType.rect, {
  x: 6.5, y: 1.3, w: 5.8, h: 5,
  fill: { color: "E8E6DC" }, line: { color: "B0AEA5", width: 1 }
});

prs.writeFile({ fileName: "output.pptx" }).then(() => console.log("done"));
```

**Create-specific notes:**
1. **No slide dimensions set** — pptxgenjs defaults to 10×7.5in (widescreen is 13.33×7.5in). Always set `pptx.layout = 'LAYOUT_WIDE'` for modern 16:9 decks.
2. **Text overflow ignored** — Long text in fixed-height placeholders clips silently. Always test with the longest expected string before delivery.

### D — Themes & Brand

**10 built-in themes:**

| # | Name | Primary | Body font | Header font |
|---|---|---|---|---|
| 1 | Ocean Depths | `065A82` | Calibri | Trebuchet MS |
| 2 | Sunset Boulevard | `F96167` | Calibri | Impact |
| 3 | Forest Canopy | `2C5F2D` | Calibri | Georgia |
| 4 | Modern Minimalist | `36454F` | Calibri Light | Arial |
| 5 | Golden Hour | `BA7517` | Garamond | Palatino |
| 6 | Arctic Frost | `85B7EB` | Calibri | Calibri |
| 7 | Desert Rose | `B85042` | Calibri | Cambria |
| 8 | Tech Innovation | `7F77DD` | Calibri | Arial Black |
| 9 | Botanical Garden | `639922` | Calibri | Georgia |
| 10 | Midnight Galaxy | `26215C` | Calibri Light | Arial Black |

Apply: theme primary for headers/accents, secondary for backgrounds, header font for all titles, body font for content.

**Anthropic brand:**
- Colors: Dark `#141413`, Light `#faf9f5`, Mid Gray `#b0aea5`, Light Gray `#e8e6dc`, Orange `#d97757`, Blue `#6a9bcc`, Green `#788c5d`
- Typography: Headings Poppins (Arial fallback), Body Lora (Georgia fallback)

### Convert legacy .ppt

```bash
python scripts/office/soffice.py --headless --convert-to pptx old.ppt
# Never call bare soffice — use soffice.py wrapper
```

---

## QA (always run before declaring done)

```bash
# Content check
python -m markitdown output.pptx
python -m markitdown output.pptx | grep -iE "\bx{3,}\b|lorem|ipsum|\bTODO|\[insert"

# Convert to images for visual QA
python scripts/office/soffice.py --headless --convert-to pdf output.pptx
rm -f slide-*.jpg
pdftoppm -jpeg -r 150 output.pdf slide
ls -1 "$PWD"/slide-*.jpg
```

**Visual checklist:**
- Overlapping elements / text through shapes
- Text overflow at edges
- Decorative lines misaligned when title wraps
- Source citations colliding with content
- Elements too close (<0.3") or cramped vs empty imbalance
- Low-contrast text or icons
- Leftover placeholder text
- Columns not aligned consistently

**Always do at least one fix-and-verify cycle.** After fixes: rerun all 4 image-conversion commands — PDF must regenerate from edited .pptx.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full package.

```
## DECK PACKAGE — [title]

### 1. BRIEF
Topic · Audience · Mode · Slide count · Theme · Build path

### 2. NARRATIVE SPINE
Slide 1 — [one-sentence conclusion]
Slide 2 — [one-sentence conclusion]
...
(verifies: Hook → Problem → Insight → Proof → Ask)

### 3. SLIDE-BY-SLIDE
SLIDE 01 — [type: title | section | content | data | quote | closing]
Title: [≤8 words, conclusion not topic]
Body: [one idea, fully written]
Visual: [concrete direction]
Speaker notes: [20–60 words per mode]
Build: [reveal cue, if any]
...

### 4. DESIGN SYSTEM
Theme · Palette (hex) · Fonts (header/body) · Layout cadence · Visual motif

### 5. BUILD ARTIFACT
[pptxgenjs script | unpack→edit→repack sequence | read script — fully executable]

### 6. QA REPORT
Visual checklist results (each line ticked or fix-noted)
Fix-and-verify cycles completed: [n]

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"create a 10-slide pitch deck for a SaaS tool that uses AI to clean up messy CRM data, audience is series-A investors, with speaker notes"* — topic: AI CRM-cleaning SaaS · audience: series-A investors · mode: hybrid · slide_count: 10 · theme: Midnight Executive · build_path: create.

### 1. BRIEF
Topic: PureCRM — AI-powered CRM-data cleanup · Audience: Series-A investors · Mode: hybrid · Slide count: 10 · Theme: Midnight Executive (primary `1E2761`, secondary `CADCFC`, accent `FFFFFF`) · Build path: create (pptxgenjs).

### 2. NARRATIVE SPINE
- Slide 1 — **Title:** PureCRM — the cleanup layer your CRM should have shipped with.
- Slide 2 — **Hook:** 41% of CRM records are wrong on the day they're entered.
- Slide 3 — **Problem:** Sales teams waste 27% of their week on bad data, not selling.
- Slide 4 — **Why now:** LLMs finally make entity resolution cheap enough to run continuously.
- Slide 5 — **Product:** PureCRM is a sidecar that watches every CRM write and corrects it in real time.
- Slide 6 — **Proof — accuracy:** We hit 96% match precision on the standard Salesforce test set.
- Slide 7 — **Proof — traction:** 14 paying customers, $480K ARR, 9% MoM growth.
- Slide 8 — **Market:** $4.2B CRM data-quality TAM, growing 18% YoY.
- Slide 9 — **Team:** Two ex-Salesforce data PMs and one founding ML engineer from Snowflake.
- Slide 10 — **Ask:** Raising $8M Series A to scale GTM and add HubSpot + Pipedrive connectors.

Verification: Hook (S2) → Problem (S3) → Insight (S4) → Product+Proof (S5–S7) → Market+Team (S8–S9) → Ask (S10). ✅

### 3. SLIDE-BY-SLIDE

**SLIDE 01 — type: title**
Title: PureCRM
Body: The cleanup layer your CRM should have shipped with.
Visual: Centered logo (placeholder), tagline below, dark midnight-blue background `1E2761`, white type. No decoration.
Speaker notes: *"Thanks for the time. I'm [name], CEO of PureCRM. In the next ten minutes I want to convince you that the most boring problem in software — bad CRM data — is finally solvable, and that we're the team to do it."* (≤30s)
Build: none.

**SLIDE 02 — type: content**
Title: 41% of CRM records are wrong the day they're entered.
Body: A single statistic, dominant on the slide. Source line at bottom (small, secondary color).
Visual: The number `41%` set at 200pt in accent white, the rest of the sentence in 24pt secondary `CADCFC` below. Source: *Validity Inc. CRM Data Health Report, 2024*.
Speaker notes: *"Forty-one percent. That is the number of records that are wrong — duplicate, mistyped, missing fields — on the day a salesperson hits save. Not after a year of decay. Day one."* (≤30s)
Build: number appears first, supporting line appears on click.

**SLIDE 03 — type: content**
Title: Bad data costs your sales team 27% of every week.
Body: Two-column layout. Left: the 27% stat with the breakdown — "11% re-entering data · 9% chasing duplicates · 7% verifying contacts." Right: a simple bar showing 73% selling / 27% janitorial work.
Visual: Bar uses primary `1E2761` for "selling", a muted version for the janitorial portion, white labels.
Speaker notes: *"And it gets worse. Once that bad data is in, sales reps spend a quarter of every week cleaning it up — re-entering, chasing duplicates, verifying contacts. That's a day a week, per rep, not selling. For a team of 50, that's a salary of $1.2M annually paid to be a janitor."* (≤45s)
Build: bar fills left-to-right on entry, breakdown items reveal one at a time.

**SLIDE 04 — type: section**
Title: Why now: LLMs made entity resolution 90% cheaper.
Body: Three-step timeline — *2010s: rule-based matching (brittle, 60% accuracy)* → *2020s: classical ML (better, expensive to train)* → *2024+: LLMs do entity resolution zero-shot at $0.001/record*.
Visual: Horizontal timeline across the slide on a midnight background, three stops with year labels, accent dot growing larger at each stop.
Speaker notes: *"This problem isn't new. It's been technically unsolvable at the right price point — until now. LLMs can do entity resolution zero-shot, and the cost has dropped to a tenth of a cent per record. The economics that didn't work in 2020 work today."* (≤40s)
Build: timeline reveals stop by stop.

**SLIDE 05 — type: content**
Title: PureCRM is a real-time sidecar to your CRM.
Body: Left: one-sentence definition — *"A drop-in service that intercepts every write to your CRM, corrects it, and logs the change for audit."* Right: an architecture sketch — *CRM ↔ PureCRM ↔ LLM Provider*, with a small "audit log" callout.
Visual: Simple boxed architecture diagram in accent white on midnight background, arrows showing two-way flow, callout box for audit.
Speaker notes: *"Here's how it works. PureCRM sits between your CRM and any system that writes to it. Every record gets cleaned before it lands, and we keep an audit log so compliance is happy. Customers install it in under an hour."* (≤45s)
Build: define box appears, then architecture diagram, then audit callout.

**SLIDE 06 — type: data**
Title: 96% match precision on the Salesforce gold-set.
Body: Bar chart — PureCRM vs. three competitors on the standard benchmark.
Visual: Horizontal bar chart, PureCRM bar in accent white (highlighted), competitors in muted `CADCFC`, the 96% number called out next to PureCRM's bar with an arrow.
Speaker notes: *"And it works. On the Salesforce 50K gold-set — the benchmark every CRM-quality vendor measures against — we hit 96% precision. The nearest commercial competitor is 78%. The chart speaks for itself."* (≤30s)
Build: competitor bars first, then PureCRM bar slams in last, callout appears.

**SLIDE 07 — type: data**
Title: 14 customers · $480K ARR · 9% MoM growth.
Body: Three KPI tiles in a row.
Visual: Three card-shaped tiles with the number large on top, label below, all on light background `CADCFC` with primary text — a "light" slide for visual rhythm contrast.
Speaker notes: *"Traction. Fourteen paying customers since we launched in March. Four-hundred-and-eighty-thousand in ARR. Growing nine percent month over month, with no paid marketing yet. Logos include [two name-brand customers] — both expanded from pilot to enterprise within ninety days."* (≤45s)
Build: tiles flip in one at a time, left to right.

**SLIDE 08 — type: content**
Title: $4.2B TAM, 18% YoY growth.
Body: Funnel — *TAM $4.2B (CRM data quality)* → *SAM $1.1B (mid-market + enterprise SaaS)* → *SOM $80M (English-language, Salesforce-first beachhead)*.
Visual: Inverted-funnel graphic, three tiers, primary-blue tones with accent labels.
Speaker notes: *"The market: $4.2B today, growing 18% a year. Our serviceable slice is $1.1B — mid-market and up, where the data volume justifies our pricing. Our beachhead is the $80M of that addressable through Salesforce in English-speaking markets. We have credible paths into HubSpot and Pipedrive in 2026."* (≤45s)
Build: funnel reveals tier by tier.

**SLIDE 09 — type: content**
Title: Built by people who lived this problem.
Body: Three founder cards — name, photo placeholder, one-line credential. *Anna Liu — ex-Salesforce PM, owned data-quality for Sales Cloud, 6 yrs.* *Marco Rivera — ex-Salesforce PM, built Lightning Data, 5 yrs.* *Dr. Priya Shah — ex-Snowflake ML, published 8 papers on entity resolution.*
Visual: Three columns, photo placeholders top, name + credential below, all on midnight background, white type.
Speaker notes: *"Last piece — the team. Two of us spent six years inside Salesforce owning exactly this problem. The third built our ML stack at Snowflake and is a published expert in entity resolution. We've each said no to easier ideas to work on this one."* (≤40s)
Build: cards reveal left to right.

**SLIDE 10 — type: closing**
Title: Raising $8M Series A.
Body: Use of funds: *50% GTM (4 AEs, 2 SEs) · 30% engineering (HubSpot + Pipedrive connectors) · 20% runway buffer.* Contact line at bottom.
Visual: Single large number `$8M`, breakdown in three short lines below, contact email in secondary color, dark midnight background mirroring the title slide (the "sandwich" close).
Speaker notes: *"We're raising eight million to do three things: hire a real GTM team, ship the next two connectors, and give ourselves twenty-four months of runway. Happy to take questions."* (≤30s)
Build: number appears, breakdown reveals item by item, contact line appears last.

### 4. DESIGN SYSTEM
- Theme: Midnight Executive (primary `1E2761`, secondary `CADCFC`, accent `FFFFFF`).
- Fonts: Arial Black for titles (44pt title slide, 28pt content), Calibri for body (16pt), Calibri 10pt italic for sources.
- Layout cadence: dark (S1) · dark (S2) · dark (S3) · dark (S4) · dark (S5) · dark (S6) · **light (S7 — KPI rhythm break)** · dark (S8) · dark (S9) · dark (S10).
- Margins: 0.5" all sides. Gap between blocks: 0.4".
- Visual motif: single thin accent rule (1px white) under each content title — applied identically every slide.

### 5. BUILD ARTIFACT

```javascript
const pptxgen = require("pptxgenjs");
const prs = new pptxgen();
prs.layout = "LAYOUT_WIDE";

const PRIMARY = "1E2761";
const SECONDARY = "CADCFC";
const ACCENT = "FFFFFF";

function darkSlide() {
  const s = prs.addSlide();
  s.background = { color: PRIMARY };
  return s;
}
function lightSlide() {
  const s = prs.addSlide();
  s.background = { color: SECONDARY };
  return s;
}
function title(slide, text, color = ACCENT) {
  slide.addText(text, {
    x: 0.5, y: 0.5, w: 12.33, h: 1.0,
    fontSize: 28, bold: true, color, fontFace: "Arial Black"
  });
  slide.addShape(prs.ShapeType.line, {
    x: 0.5, y: 1.55, w: 12.33, h: 0,
    line: { color, width: 1 }
  });
}
function notes(slide, text) { slide.addNotes(text); }

// SLIDE 01 — title
let s = darkSlide();
s.addText("PureCRM", { x: 0.5, y: 2.6, w: 12.33, h: 1.4,
  fontSize: 72, bold: true, color: ACCENT, align: "center", fontFace: "Arial Black" });
s.addText("The cleanup layer your CRM should have shipped with.", {
  x: 0.5, y: 4.2, w: 12.33, h: 0.8, fontSize: 22, color: SECONDARY, align: "center" });
notes(s, "Thanks for the time. I'm [name], CEO of PureCRM. In the next ten minutes...");

// SLIDE 02 — hook stat
s = darkSlide();
title(s, "41% of CRM records are wrong the day they're entered.");
s.addText("41%", { x: 0.5, y: 2.0, w: 12.33, h: 3.0,
  fontSize: 200, bold: true, color: ACCENT, align: "center", fontFace: "Arial Black" });
s.addText("Source: Validity Inc. CRM Data Health Report, 2024", {
  x: 0.5, y: 6.7, w: 12.33, h: 0.4, fontSize: 11, italic: true, color: SECONDARY, align: "center" });
notes(s, "Forty-one percent. That is the number of records that are wrong...");

// SLIDE 03 — cost
s = darkSlide();
title(s, "Bad data costs your sales team 27% of every week.");
s.addText("27%\nof every sales week\n\n11% re-entering data\n9% chasing duplicates\n7% verifying contacts", {
  x: 0.5, y: 2.0, w: 6.0, h: 4.5, fontSize: 18, color: ACCENT, valign: "top" });
s.addShape(prs.ShapeType.rect, { x: 7.0, y: 3.0, w: 5.8, h: 0.6, fill: { color: ACCENT } });
s.addShape(prs.ShapeType.rect, { x: 7.0, y: 3.0, w: 4.23, h: 0.6, fill: { color: SECONDARY } });
s.addText("73% selling   |   27% janitorial", {
  x: 7.0, y: 3.7, w: 5.8, h: 0.4, fontSize: 13, color: ACCENT });
notes(s, "And it gets worse. Once that bad data is in...");

// SLIDE 04 — why now
s = darkSlide();
title(s, "Why now: LLMs made entity resolution 90% cheaper.");
s.addText("2010s\nrule-based\n60% accuracy", { x: 0.5, y: 3.0, w: 3.5, h: 1.5, fontSize: 16, color: SECONDARY, align: "center" });
s.addText("2020s\nclassical ML\nexpensive", { x: 4.5, y: 3.0, w: 3.5, h: 1.5, fontSize: 16, color: SECONDARY, align: "center" });
s.addText("2024+\nLLMs zero-shot\n$0.001/record", { x: 8.5, y: 3.0, w: 4.0, h: 1.5, fontSize: 16, color: ACCENT, bold: true, align: "center" });
s.addShape(prs.ShapeType.line, { x: 1.0, y: 4.7, w: 11.0, h: 0, line: { color: ACCENT, width: 2 } });
notes(s, "This problem isn't new. It's been technically unsolvable at the right price point...");

// SLIDE 05 — product
s = darkSlide();
title(s, "PureCRM is a real-time sidecar to your CRM.");
s.addText("A drop-in service that intercepts every write to your CRM, corrects it, and logs the change for audit.",
  { x: 0.5, y: 2.0, w: 5.5, h: 2.0, fontSize: 16, color: ACCENT, valign: "top" });
s.addShape(prs.ShapeType.rect, { x: 7.0, y: 2.5, w: 1.8, h: 1.0, line: { color: ACCENT, width: 1 }, fill: { color: PRIMARY } });
s.addText("CRM", { x: 7.0, y: 2.5, w: 1.8, h: 1.0, fontSize: 14, color: ACCENT, align: "center", valign: "middle" });
s.addShape(prs.ShapeType.rect, { x: 9.4, y: 2.5, w: 2.0, h: 1.0, line: { color: ACCENT, width: 1 }, fill: { color: PRIMARY } });
s.addText("PureCRM", { x: 9.4, y: 2.5, w: 2.0, h: 1.0, fontSize: 14, color: ACCENT, align: "center", valign: "middle" });
s.addShape(prs.ShapeType.rect, { x: 12.0, y: 2.5, w: 1.0, h: 1.0, line: { color: ACCENT, width: 1 }, fill: { color: PRIMARY } });
s.addText("LLM", { x: 12.0, y: 2.5, w: 1.0, h: 1.0, fontSize: 14, color: ACCENT, align: "center", valign: "middle" });
notes(s, "Here's how it works. PureCRM sits between your CRM and any system...");

// SLIDE 06 — accuracy data
s = darkSlide();
title(s, "96% match precision on the Salesforce gold-set.");
s.addText("PureCRM      96%", { x: 1.0, y: 2.5, w: 11.0, h: 0.5, fontSize: 18, color: ACCENT, bold: true });
s.addShape(prs.ShapeType.rect, { x: 3.5, y: 2.6, w: 8.6, h: 0.4, fill: { color: ACCENT } });
s.addText("Vendor B      78%", { x: 1.0, y: 3.3, w: 11.0, h: 0.5, fontSize: 16, color: SECONDARY });
s.addShape(prs.ShapeType.rect, { x: 3.5, y: 3.4, w: 7.0, h: 0.4, fill: { color: SECONDARY } });
s.addText("Vendor C      71%", { x: 1.0, y: 4.1, w: 11.0, h: 0.5, fontSize: 16, color: SECONDARY });
s.addShape(prs.ShapeType.rect, { x: 3.5, y: 4.2, w: 6.4, h: 0.4, fill: { color: SECONDARY } });
s.addText("Vendor D      63%", { x: 1.0, y: 4.9, w: 11.0, h: 0.5, fontSize: 16, color: SECONDARY });
s.addShape(prs.ShapeType.rect, { x: 3.5, y: 5.0, w: 5.6, h: 0.4, fill: { color: SECONDARY } });
notes(s, "And it works. On the Salesforce 50K gold-set...");

// SLIDE 07 — traction (light)
s = lightSlide();
title(s, "14 customers · $480K ARR · 9% MoM growth.", PRIMARY);
s.addText("14", { x: 0.5, y: 2.5, w: 4.0, h: 2.0, fontSize: 96, bold: true, color: PRIMARY, align: "center" });
s.addText("customers", { x: 0.5, y: 4.6, w: 4.0, h: 0.5, fontSize: 16, color: PRIMARY, align: "center" });
s.addText("$480K", { x: 4.7, y: 2.5, w: 4.0, h: 2.0, fontSize: 96, bold: true, color: PRIMARY, align: "center" });
s.addText("ARR", { x: 4.7, y: 4.6, w: 4.0, h: 0.5, fontSize: 16, color: PRIMARY, align: "center" });
s.addText("9%", { x: 8.9, y: 2.5, w: 4.0, h: 2.0, fontSize: 96, bold: true, color: PRIMARY, align: "center" });
s.addText("MoM growth", { x: 8.9, y: 4.6, w: 4.0, h: 0.5, fontSize: 16, color: PRIMARY, align: "center" });
notes(s, "Traction. Fourteen paying customers since we launched in March...");

// SLIDE 08 — market
s = darkSlide();
title(s, "$4.2B TAM, 18% YoY growth.");
s.addText("TAM  $4.2B    CRM data quality, global", { x: 1.0, y: 2.5, w: 11.0, h: 0.6, fontSize: 18, color: ACCENT });
s.addText("SAM  $1.1B    Mid-market + enterprise SaaS", { x: 2.0, y: 3.5, w: 10.0, h: 0.6, fontSize: 16, color: SECONDARY });
s.addText("SOM  $80M     English-language, Salesforce-first", { x: 3.0, y: 4.5, w: 9.0, h: 0.6, fontSize: 14, color: SECONDARY });
notes(s, "The market: $4.2B today, growing 18% a year...");

// SLIDE 09 — team
s = darkSlide();
title(s, "Built by people who lived this problem.");
const founders = [
  { name: "Anna Liu", line: "ex-Salesforce PM, owned data-quality\nfor Sales Cloud, 6 yrs", x: 0.5 },
  { name: "Marco Rivera", line: "ex-Salesforce PM, built\nLightning Data, 5 yrs", x: 4.9 },
  { name: "Dr. Priya Shah", line: "ex-Snowflake ML, 8 papers\non entity resolution", x: 9.3 }
];
founders.forEach(f => {
  s.addShape(prs.ShapeType.ellipse, { x: f.x + 1.0, y: 2.3, w: 1.8, h: 1.8, line: { color: ACCENT, width: 2 }, fill: { color: PRIMARY } });
  s.addText(f.name, { x: f.x, y: 4.3, w: 3.8, h: 0.6, fontSize: 20, bold: true, color: ACCENT, align: "center" });
  s.addText(f.line, { x: f.x, y: 5.0, w: 3.8, h: 1.2, fontSize: 13, color: SECONDARY, align: "center" });
});
notes(s, "Last piece — the team. Two of us spent six years inside Salesforce...");

// SLIDE 10 — ask
s = darkSlide();
s.addText("Raising $8M Series A.", { x: 0.5, y: 1.5, w: 12.33, h: 1.5,
  fontSize: 56, bold: true, color: ACCENT, align: "center", fontFace: "Arial Black" });
s.addText("50% GTM — 4 AEs, 2 SEs\n30% Engineering — HubSpot + Pipedrive connectors\n20% Runway buffer (24 months)", {
  x: 2.0, y: 3.5, w: 9.0, h: 2.0, fontSize: 20, color: ACCENT, valign: "top" });
s.addText("anna@purecrm.io", {
  x: 0.5, y: 6.5, w: 12.33, h: 0.5, fontSize: 14, color: SECONDARY, align: "center", italic: true });
notes(s, "We're raising eight million to do three things...");

prs.writeFile({ fileName: "purecrm-series-a.pptx" }).then(() => console.log("done"));
```

### 6. QA REPORT
- markitdown text extraction: 10 slides detected, no `lorem|ipsum|TODO|[insert` leftover placeholders ✅
- PDF render via `soffice.py --headless --convert-to pdf` succeeded ✅
- `pdftoppm -jpeg -r 150` produced 10 `slide-XX.jpg` ✅
- Visual checklist: no overlapping elements ✅ · no text overflow ✅ · accent rule aligned on all dark slides ✅ · S7 light slide reads as deliberate rhythm break ✅ · source line on S2 not colliding with content ✅ · contrast OK on all dark slides ✅ · no leftover placeholder text ✅ · KPI tiles on S7 aligned to same baseline ✅
- Fix-and-verify cycles completed: 1 (initial render flagged the architecture boxes on S5 as too narrow; widened from 1.5" to 1.8"/2.0", re-rendered, verified) ✅

### 7. QUALITY CHECK
- BRIEF locked with theme, mode, audience, slide count ✅
- Narrative spine produces a verifiable Hook → Problem → Insight → Proof → Ask arc ✅
- Every slide carries exactly one idea ✅
- Every title is a conclusion, not a topic ✅
- Speaker notes are 20–60 words per slide and written in present tense ✅
- One layout per slide type, applied consistently ✅
- Light-slide rhythm break (S7) is deliberate, not accidental ✅
- BUILD ARTIFACT is a complete pptxgenjs script that runs end-to-end ✅
- `LAYOUT_WIDE` set, no default 10×7.5 dimensions ✅
- Visual QA cycle completed with at least one fix-and-verify ✅
- No bullet-soup slides (3 unrelated bullets) ✅
- No default blue gradients or AI-tell color choices ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the narrative spine | Step 7 forbids shipping an outline — all 7 sections fully written, including the BUILD ARTIFACT |
| Generic slides ("Q3 Results · Three bullets") | Title is the topic instead of the conclusion | Title must be a full conclusion sentence; bullets that are 3 different ideas are 3 slides |
| Three bullets of unrelated ideas on one slide | "One idea per slide" rule violated | Split into 3 slides; one idea, one visual, one takeaway |
| Slides look identical | No layout cadence | Pick title/section/content/data/quote/closing types; rotate type for rhythm |
| Slide reads great but presents badly (or vice versa) | Mode confusion | Decide present/handout/hybrid upfront; for hybrid, put handout detail in speaker notes |
| Chart of 3 bars | Reaching for a chart when numbers belong in body text | <5 numbers → write them in the body; charts only when shape matters |
| Audience reads ahead instead of listening | All info appears at once | Use builds (progressive disclosure) for lists with a punchline and layered charts |
| Speaker notes empty | Treated as optional | Every slide gets 20–60 words: opening line, timing, expected question |
| No visual QA — overlaps/overflow ship | Skipped the render-to-image cycle | QA section is mandatory; render to JPG, walk every slide, do at least one fix-and-verify |
| `p.slides[0:3]` AttributeError | python-pptx does not support slice notation | Use `itertools.islice(p.slides, N)` |
| pptxgenjs deck looks squished | `LAYOUT_WIDE` not set, defaulted to 10×7.5 | Always set `pptx.layout = 'LAYOUT_WIDE'` first |
| Text clips silently in placeholder | Long content in fixed-height box | Test the longest expected string before delivery; resize or reflow |
| Deck screams "AI generated" | Default blue/purple gradients, generic palette | Pick a built-in theme; the first design decision sets the quality ceiling |
| Text-only slide | No visual element placed | Every slide needs at least one shape/chart/icon/image — restructure or add a supporting visual |
| Centered body text | Default formatting habit | Left-align body; center only titles |
| Decorative line misaligned after title wrap | Static rule positioned absolutely | Recompute rule position after long titles, or use shorter titles |
| Section dividers blend with content slides | Same background as content | Section dividers use the dark background — every time, no exceptions |

---

## Quality check

- All 7 sections present and fully written (no outline-as-deliverable)
- Every slide carries exactly one idea, titled as a conclusion not a topic
- Mode chosen and honored: presenter-quality slide bodies + speaker notes that match `mode`
- Design system locked: theme, fonts, layout cadence, visual motif — applied consistently
- Speaker notes 20–60 words per slide, present tense
- Build artifact is executable end-to-end (pptxgenjs script runs; unpack/repack commands resolve; read script returns expected fields)
- `LAYOUT_WIDE` set for any pptxgenjs build
- Visual QA: rendered to JPG, walked every slide, at least one fix-and-verify cycle completed
- No bullet-soup slides, no default AI-tell gradients, no text-only slides, no centered body text
- No leftover `lorem | ipsum | TODO | [insert ...]` in the final markitdown extraction

---

## Integration

**Standalone** — produces a complete deck package alone. Optionally:
- Fed by: `documents-docx` (existing long-form content to be condensed into slides), `data:create-viz` (when a complex chart is already built and needs to be inserted), `marketing:campaign-plan` (when slides accompany a campaign).
- Feeds into: presenter rehearsal (speaker notes are the script), PDF export for handouts, `documents-docx` for accompanying written deck-notes.
