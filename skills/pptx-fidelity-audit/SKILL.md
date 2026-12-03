---
name: pptx-fidelity-audit
description: "Scores a .pptx across seven fidelity dimensions and issues a SHIP/NO-SHIP verdict."
---

# pptx-fidelity-audit

Turn a freshly-generated `.pptx` plus a reference (HTML mock, design brief, or brand template) into a **complete audit report a human reads to make a ship / no-ship decision**: per-slide pass/warn/fail across 7 fidelity dimensions, a quantified overall score, a prioritized remediation list, and an explicit ship verdict with rationale. Standalone — produces the full report from one invocation.

> **Tier B — claude-sonnet.** Visual / structural diff + brand & a11y rule application. No financial or security reasoning.

**The job this skill exists to do well:** most "deck QA" is thin because it stops at "looks fine" or returns a generic checklist that could have been written without opening the file. This skill is opinionated about *depth* — every slide is scored against all in-scope fidelity dimensions, every `fail` carries the expected value, the actual value, the file location, and a copy-pasteable fix instruction. If the report could have been written without opening the specific `.pptx`, it failed.

---

## When to use / when not to

**Use it** whenever a `.pptx` has been generated from a design source (HTML mock, Figma export, design brief, brand template) and a human needs to decide whether to ship it — including casual phrasings ("is this deck ready", "does this match the brand", "check the slides before I send"). Use it after every generation pass in any pptx-producing pipeline.

**Don't use it** for: authoring the deck from scratch (→ `presentations` skill / `pptx` skill), live-presenter rehearsal feedback (→ `presentation-rehearsal`), or pure content review of messaging without visual concerns (→ `brand-review`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: `pptx_path`, at least one `reference`, `audit_scope`, `ship_threshold`, `auto_fix`. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on missing `audit_scope` — default to `full` and note it. Never stall on a missing HTML reference if a brand template OR design brief is present — fall back to partial audit (Typography + Color + Brand + A11y), log `ref: DesignBrief (partial audit)`.

**Step 2 — Inventory the deck.** Open the `.pptx`. Record slide count, slide titles, layout per slide, master/template name, and a one-line content summary per slide. This is what makes findings concrete — every finding cites the slide by number AND by title.

**Step 3 — Score per-slide across all in-scope dimensions.** For each slide, run every in-scope fidelity dimension (see *Fidelity dimensions* below). Score each as `pass | warn | fail`. A `fail` must always include: dimension, element, expected value, actual value, file location (slide N, element name), one-line fix instruction.

**Step 4 — Compute scorecard.** Per-slide score = `(pass + 0.5 × warn) / total_checks`. Overall score = mean of slide scores. Bucket by dimension to expose systemic issues ("8 of 12 slides fail Brand-Color" reads very differently from "scattered color issues").

**Step 5 — Prioritize remediations.** Group `fails` by remediation cost (one-shot template fix vs. per-slide edit) and by severity (ship-blocker vs. polish). Output a P0/P1/P2 list, not a raw dump.

**Step 6 — Render ship decision.** Apply the explicit decision rule (below). State the verdict, the score, the gating findings (if any), and the next action. This is what the human reads first.

**Step 7 — Quality check.** Run the checklist at the end. If any line fails, fix it before delivery — never ship a report that fails its own checklist.

---

## Fidelity dimensions (the depth principle)

A pptx fidelity audit that produces non-generic findings carries **seven dimensions**. Skipping any one is the most common cause of "looks fine" decks that ship and embarrass.

### 1. Brand — colors, fonts, logo

The brand template is the source of truth. Check:

- **Brand palette match.** Every fill, stroke, accent must come from the declared brand palette (±5 ΔE tolerance to absorb sRGB rounding; include alpha when transparency is in spec, written `#RRGGBBAA`). A "near miss" (`#1B1B30` instead of `#1A1A2E`, Δ4.2) is a `warn`; an off-palette color (`#FF6600` when the palette is monochrome blue) is a `fail`.
- **Font family.** Title and body fonts must match the declared brand fonts exactly. PowerPoint's silent fallback to `Calibri` is the single most common brand-fail — flag it on sight.
- **Font weight + size.** ±2pt tolerance on size; weight must match (a 600 where 700 is specified is a `warn`, a regular where bold is specified is a `fail`).
- **Logo placement.** Logo present on cover + closing slide (or per template rule), correct version (full-color vs. mono), correct min size, correct clear-space.

### 2. Layout — position, size, z-order

The deck must render where the design says it renders. Check:

- **Element position** within ±2% of viewport (PPTX uses EMUs internally; 2% of 9144000 EMU ≈ 182880 EMU tolerance).
- **Element size** within ±3% of viewport.
- **Z-order explicitly.** A position-correct element hidden behind a background is a `fail` that pure position checks miss. Verify the visible-on-render set matches the reference set.
- **Grid alignment.** Elements should snap to the template grid; off-grid placements (a textbox at x=2.37" instead of x=2.00") are `warn`s that accumulate into visual sloppiness.

### 3. Typography — readability + hierarchy

Beyond brand-font match (covered above), typography fails when readability or hierarchy breaks:

- **Line-height** within ±0.1 of spec (defaults vary between PowerPoint and HTML/CSS rendering).
- **Hierarchy preserved.** H1 must be visually larger than H2 must be larger than body, on every slide. A "title" rendered at body size is a `fail`.
- **Line length.** Body text >12 words/line on a 16:9 slide reads as a wall — `warn` over 14, `fail` over 18.

### 4. Content overflow — the silent killer

The most common ship-blocker that gets missed. Check:

- **Text overflow.** Any textbox whose rendered text extends beyond its bounding box is a `fail`. Common when the generator uses HTML line-height but the PPTX renderer uses PowerPoint's. Use python-pptx to read the textbox dimensions and compare to the rendered text extent.
- **Table overflow.** Table cells that truncate or wrap unexpectedly.
- **Image clipping.** An image cropped by its container that should not be cropped (aspect-ratio drift > 5%).
- **Off-slide elements.** Any element whose bbox extends past slide boundaries is a hard `fail`.

### 5. Gradient / Effect

Visual flourish often gets degraded in the HTML → PPTX path:

- **Gradient presence.** A flat fill where the spec says gradient = `fail`.
- **Gradient angle** within ±5°.
- **Gradient stops.** Same stop count, same colors per stop (palette rules apply).
- **Shadows / glows.** Present per spec; PPTX shadow blur values differ from CSS so use the visual reference, not the numeric value.

### 6. Image / Asset

- **Image present** and not the `Missing image` placeholder.
- **Aspect ratio preserved** within ±5% — distorted images are an instant ship-blocker.
- **Resolution sufficient** — flag any image rendered at >150% of its native resolution (will pixelate on projector).
- **Alt text present** for every non-decorative image (this overlaps with A11y but lives here for image-specific checks).

### 7. Accessibility (A11y)

A deck that ships without A11y review fails compliance and excludes screen-reader users:

- **Slide title set** for every slide (PowerPoint uses this for screen reader navigation; an empty title field is invisible visually but breaks navigation).
- **Reading order** verified — the Selection Pane order must match the visual reading order. Default insertion order rarely matches.
- **Alt text** on every image, chart, and icon that isn't purely decorative.
- **Color contrast** of every text-on-background pair meets WCAG AA: 4.5:1 for body, 3:1 for large text (≥18pt or ≥14pt bold). Brand colors that look slick on screen but fail contrast against the slide background are a recurring `fail`.
- **Chart accuracy.** Numbers in chart match numbers in source data; axes labeled; legend present when more than one series. A chart with the wrong scale is worse than no chart.

---

## Ship-decision rule (explicit, not vibes)

After scoring, apply this rule mechanically:

| Condition | Verdict |
|---|---|
| Any P0 finding (see below) present | **NO-SHIP** — block until fixed |
| Overall score < `ship_threshold` (default 0.90) | **NO-SHIP** — fix P1s, re-audit |
| Overall score ≥ `ship_threshold`, P1 count > 0 | **SHIP-WITH-CAVEATS** — list P1s in the delivery note |
| Overall score ≥ `ship_threshold`, only P2/polish | **SHIP** |

**P0 (ship-blockers, automatic NO-SHIP regardless of score):**
- Off-slide element (Dimension 4)
- Distorted image aspect ratio (Dimension 6)
- WCAG AA contrast failure on body text (Dimension 7)
- Wrong chart data or wrong scale (Dimension 7)
- Off-palette accent on a customer-facing slide (Dimension 1)

**P1 (must-fix before ship in default workflow):** any `fail` in Brand, Layout, Typography, or Content Overflow.

**P2 (polish):** `warn`s and Dimension 5 / 6 / 7 issues that don't hit P0.

---

## Auto-fix loop (when `auto_fix: true`)

Run audit → apply remediations → re-audit. Stop conditions:
- Overall score ≥ `ship_threshold`
- 2 iterations exhausted (hard cap — a fix that needs >2 iterations is masking a template issue, not an audit issue)
- A fix in iteration N worsens any dimension score by >0.1 in iteration N+1 → stop, surface the regression, hand back to human

---

## Output format

Always deliver all six sections, in this order. Never deliver a scorecard alone in place of the full package.

```
## PPTX FIDELITY AUDIT — [pptx_filename]

### 1. HEADER
File · Reference(s) · Audit scope · Slide count · Audit timestamp · Ship threshold

### 2. SCORECARD
Overall score: NN%  | Verdict: SHIP | SHIP-WITH-CAVEATS | NO-SHIP
By dimension: Brand NN% · Layout NN% · Typography NN% · Overflow NN% · Effects NN% · Image NN% · A11y NN%
P0 count: N · P1 count: N · P2 count: N

### 3. PER-SLIDE FINDINGS
Slide 1: "<title>" — slide-score NN% | F:N W:N P:N
  [P0/P1/P2] [DIMENSION] <element>: expected <X>, actual <Y> → <fix instruction>
  ...
Slide 2: ...

### 4. REMEDIATIONS (prioritized)
P0 — ship-blockers:
  1. <fix>  (slides: N, M)  | cost: template-edit | one-shot
P1 — must-fix:
  ...
P2 — polish:
  ...

### 5. SHIP DECISION
Verdict: <SHIP | SHIP-WITH-CAVEATS | NO-SHIP>
Rationale: <one paragraph citing the gating findings>
Next action: <exact next step>

### 6. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"audit my Q4-board-deck.pptx against the html mock and our brand template, full audit, decide ship/no-ship"* — pptx_path: `Q4-board-deck.pptx`, reference: `q4-mock.html` + `acme-brand-template.pptx`, audit_scope: full, ship_threshold: 0.90.

### 1. HEADER
File: `Q4-board-deck.pptx` · References: `q4-mock.html`, `acme-brand-template.pptx` · Audit scope: full (7 dimensions) · Slide count: 12 · Audit timestamp: 2026-05-15 14:22 UTC · Ship threshold: 0.90

### 2. SCORECARD
**Overall score: 78% | Verdict: NO-SHIP**
By dimension: Brand 71% · Layout 92% · Typography 88% · Overflow 75% · Effects 100% · Image 83% · A11y 58%
P0 count: 2 · P1 count: 7 · P2 count: 11

### 3. PER-SLIDE FINDINGS

**Slide 1: "Q4 2026 Board Review" — slide-score 67% | F:2 W:1 P:11**
- [P1] [Brand] Title font: expected "Inter Bold", actual "Calibri Bold" → embed Inter or update template default font
- [P1] [Brand] Accent bar fill: expected `#0B5FFF` (brand-blue-600), actual `#1E88E5` (Δ12.4) → recolor accent bar via template
- [P2] [Layout] Logo at x=0.42", expected x=0.50" (off-grid 0.08") → snap to grid

**Slide 2: "Agenda" — slide-score 83% | F:1 W:0 P:5**
- [P1] [A11y] Slide title field empty (visible title is a textbox, not the Title placeholder) → set Title placeholder to "Agenda" for screen reader nav

**Slide 3: "Revenue summary" — slide-score 60% | F:3 W:1 P:10**
- [P0] [Image] Hero chart screenshot aspect ratio distorted 1.78 → 1.42 (-20%) → re-export chart at native resolution and re-insert
- [P0] [A11y] "Total revenue $4.2M" text at `#9CA3AF` on `#F3F4F6` background — contrast 2.1:1 (fails WCAG AA 4.5:1) → darken text to `#374151` or above
- [P1] [Overflow] Bullet 3 "Mid-market expansion drove…" extends 0.3" below textbox bottom → enlarge textbox or trim copy

**Slide 4: "Customer logos" — slide-score 80% | F:1 W:1 P:8**
- [P1] [Brand] 3 of 12 customer logos use unauthorized full-color variants (template requires monochrome on dark background) → swap to mono variants from `/brand/customer-logos-mono/`
- [P2] [Image] Logo "Northwind" rendered at 187% native resolution (will pixelate on projector) → re-export at 2x

**Slide 5: "Pipeline by stage" — slide-score 75% | F:2 W:0 P:6**
- [P1] [A11y] Chart has no alt text → add alt text describing the chart trend
- [P1] [A11y] Chart legend missing for 3-series chart → enable legend in chart object

**Slide 6: "Product launches" — slide-score 100% | F:0 W:0 P:8** ✅

**Slide 7: "Hiring update" — slide-score 88% | F:0 W:2 P:14**
- [P2] [Typography] Body line length 16 words/line on left column → tighten copy or widen left margin
- [P2] [Layout] Headshot row off-grid (x=1.13" instead of x=1.00") → snap

**Slide 8: "Q1 plan" — slide-score 71% | F:2 W:1 P:11**
- [P1] [Overflow] "OKR 3 — Expand into EMEA…" textbox content extends past slide right edge by 0.4" → reflow or split into two columns
- [P1] [A11y] Slide title set to default "Slide 8" → rename to "Q1 plan"

**Slide 9: "Financial outlook" — slide-score 64% | F:2 W:2 P:10**
- [P0-adjacent → escalated to P0] [Chart accuracy] Y-axis on revenue projection chart starts at $3M instead of $0, exaggerating growth visually 4× — fails ship rule even though not strictly mis-numbered → set y-axis floor to 0 OR add explicit "axis truncated" annotation
- [P1] [A11y] Chart no alt text

**Slide 10: "Risks" — slide-score 92% | F:0 W:1 P:11**
- [P2] [Typography] Body 14pt (template default 16pt) — visually denser than rest of deck

**Slide 11: "Asks" — slide-score 100% | F:0 W:0 P:8** ✅

**Slide 12: "Thank you" — slide-score 89% | F:0 W:2 P:14**
- [P2] [Brand] Closing logo monochrome where template allows full-color on closing slide → swap if desired
- [P2] [A11y] Decorative background shape has no alt-text-decorative flag → mark decorative

### 4. REMEDIATIONS (prioritized)

**P0 — ship-blockers (2):**
1. **Re-export Slide 3 hero chart at native aspect ratio, re-insert.** (slide: 3) | cost: per-slide | ~5 min
2. **Fix Slide 3 contrast failure** — change `#9CA3AF` text to `#374151` or darker. (slide: 3) | cost: per-slide | ~2 min
3. **Fix Slide 9 chart y-axis** — set floor to 0 OR add "axis truncated" annotation. (slide: 9) | cost: per-slide | ~3 min

**P1 — must-fix (7):**
1. **Update template default font to Inter** (or embed Inter in the pptx). Affects every slide with title or body text. (slides: 1, 2, 3, 5, 7, 8, 9, 10, 11, 12) | cost: template-edit, one-shot | ~5 min
2. **Recolor accent bar via template** from `#1E88E5` to `#0B5FFF`. (slides: 1, 12) | cost: template-edit, one-shot
3. **Set empty Title placeholders** on slides where the visible title is a textbox. (slides: 2, 8) | cost: per-slide | ~2 min each
4. **Reflow Slide 3 bullet 3 overflow.** (slide: 3)
5. **Swap 3 customer logos to monochrome variants.** (slide: 4)
6. **Add chart alt text + enable legend on Slide 5.** (slide: 5)
7. **Reflow OKR 3 on Slide 8** — split into two columns or trim copy. (slide: 8)
8. **Add chart alt text on Slide 9.** (slide: 9)

**P2 — polish (11):** grid-snap micro-fixes on slides 1, 7 · resolution upscaling of Northwind logo · typography density on slide 10 · decorative-flag on slide 12 · etc.

### 5. SHIP DECISION

**Verdict: NO-SHIP**

**Rationale:** Overall score 78% is below the 0.90 ship threshold, AND three P0 findings are present that independently block ship regardless of score: a distorted hero chart on Slide 3 (will look broken at projector resolution), a WCAG AA contrast failure on Slide 3 body text (excludes low-vision viewers and fails compliance for a board audience that may include directors with vision needs), and a misleading truncated y-axis on Slide 9 (visually overstates revenue growth 4×, a credibility risk in a board context). Brand dimension at 71% indicates a systemic template issue — the default font is silently falling back to Calibri across the deck. Fix that one template issue and several P1s clear in one shot.

**Next action:** apply the 3 P0 fixes (~10 min), apply the template-level P1s (font embed + accent recolor, ~10 min), then re-run this audit. Expected post-fix overall score ≥ 92%, SHIP.

### 6. QUALITY CHECK
- Every slide has a finding line (pass or fail), not just the failing ones ✅
- Every `fail` carries dimension, element, expected, actual, location, fix ✅
- Overall score and per-dimension scores both reported ✅
- Ship verdict applies the explicit decision rule, not vibes ✅
- P0 findings are explicitly identified as ship-blockers with rationale ✅
- Remediations grouped by cost (template-edit one-shot vs. per-slide) ✅
- Report references actual slide titles, not generic "Slide N" labels ✅
- Next action is a concrete instruction, not "review with your team" ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Report is a scorecard, not a full package | Skill stopped at the SCORECARD section | Step 7 forbids shipping a scorecard alone — always produce all 6 sections |
| Findings could have been written without opening the file | Generic checklist instead of actual diff | Every `fail` MUST cite slide number + title + element + expected/actual values |
| Color false-fail on transparency | Alpha channel ignored in hex comparison | Include alpha (`#RRGGBBAA`) when transparency is in spec |
| Layout pass masks z-order break | Position correct but element hidden behind another | Dimension 2 checks z-order explicitly via Selection Pane order |
| Auto-fix loop runs forever | Fix in dimension X worsens dimension Y | Hard cap 2 iterations; abort early if any dimension score drops >0.1 |
| "Looks fine" on a deck that ships and embarrasses | Skipped Content Overflow or A11y | All 7 dimensions are mandatory in full audit — never skip silently |
| Missing HTML reference treated as fatal | No fallback path | Fall back to brand template + design brief; log `ref: partial audit (no HTML)` |
| WCAG contrast failure scored as P2 | Severity rule not applied | Body-text contrast fail is always P0 — board / customer audiences include low-vision viewers |
| Chart with misleading y-axis scored as `pass` because numbers are correct | Chart-accuracy check looked only at numbers, not at visual claim | Dimension 7 chart-accuracy includes axis scale; truncated y-axis without annotation = P0 |
| Ship verdict reads "looks good to me" | Skipped the explicit decision rule | Verdict MUST be one of {SHIP, SHIP-WITH-CAVEATS, NO-SHIP}, derived from the rule table |
| Same fix listed 12 times (once per slide) | Per-slide dump instead of remediation grouping | Step 5 groups by cost — template-edit fixes are one-shot, listed once with affected-slides list |

---

## Quality check

- All six output sections present and fully written (no "scorecard only" delivery)
- Every in-scope dimension scored on every slide (no silently-skipped dimensions)
- Every `fail` carries: dimension, element, expected, actual, slide N + title, fix instruction
- Overall score AND per-dimension scores both reported
- P0/P1/P2 classification applied to every `fail` per the explicit rule
- Ship verdict cites the decision rule and names the gating findings
- Remediations grouped by remediation cost (one-shot template vs. per-slide)
- Report references real slide titles from the deck, not generic "Slide N" placeholders
- Next action is a concrete, executable instruction

---

## Integration

**Standalone** — produces a complete audit report alone. Optionally:
- Fed by: `presentations` skill / `pptx` skill (PPTX output) · `design-brief` / `brand-template` (reference) · `pptx-generator` pipelines.
- Feeds into: human review gate · auto-fix loop (max 2 iterations) · `deploy-checklist` (deck artifacts) · `design-handoff` (post-ship archive).
