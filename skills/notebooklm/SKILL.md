---
name: notebooklm
description: "Curates sources into NotebookLM and produces grounded notes plus matched artifact pack."
---

# notebooklm

Turn a research question into a **complete grounded-research package**: a curated source set ingested into NotebookLM, a structured question set that exercises the corpus, a set of research notes pulled back into markdown, and the right artifacts (podcast / quiz / flashcards / mind-map / slides) generated and downloaded. Standalone — the skill owns source curation, question framing, ingestion, Q&A, artifact selection, and download. The user copies out a notebook ID, a notes file, and a folder of artifacts.

> **Tier B — claude-sonnet.** Curation + question craft + workflow orchestration. No financial or security reasoning. Generation itself is offloaded to NotebookLM's grounded RAG.

**The job this skill exists to do well:** most NotebookLM output is shallow because **the source set is arbitrary and the questions are generic**. NotebookLM's superpower is *grounding* — every answer cites the corpus — but grounding only earns its keep when the corpus is *deliberate*. This skill is opinionated about depth: source sets are curated against a thesis (not dumped), questions are sequenced from map-the-territory → contested-claim → synthesis-across-sources, and artifacts are chosen to match the goal, not generated for their own sake. If the output could have been written from web search alone — or from the model's training data — the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants grounded research on a specific corpus — a literature review across papers, a deep dive on a debate with named participants, a study pack from textbooks/lectures, a podcast or quiz built from primary sources, or a structured comparison of N artifacts (papers, transcripts, reports). Use it even on casual phrasings — "build me a notebook on…", "make flashcards from these PDFs", "I want a podcast from these articles".

**Don't use it** for:
- Open-ended web research with no corpus to curate (→ `deep-research` / LDR — better unconstrained search).
- Single-document summary (→ `summarize-doc` — NotebookLM is overkill).
- Live, time-sensitive questions like "what happened today?" — NotebookLM grounds to sources you give it; it does not browse.
- Writing original prose long-form (→ `write-spec`, `write-blog`, `video-script-engine`) — NotebookLM synthesizes from sources; it does not invent.
- Confidential corpora the user cannot upload to Google.

---

## When NotebookLM beats LDR (and when it doesn't)

| Situation | NotebookLM wins | LDR / open web wins |
|---|---|---|
| **Closed corpus, defined scope** | ✅ — grounded citations, no hallucinated URLs | ✗ — overshoots, drifts |
| **Cross-document synthesis (5–50 sources)** | ✅ — sees the whole corpus at once | ✗ — single-pass research blurs sources |
| **Audio/quiz/slide artifacts as the deliverable** | ✅ — native generators | ✗ — needs extra tooling |
| **Time-sensitive ("what happened today")** | ✗ — no browsing mid-session | ✅ — live search |
| **Discovery (don't know what sources exist)** | partial — `add-research` is shallow | ✅ — broad crawl finds the corpus |
| **Long-form original writing** | ✗ — synthesis ceiling; output is summary-shaped | ✅ — composition tools win |
| **Confidential corpus** | ✗ — Google upload | ✅ — local-only options |
| **>50 large PDFs** | ✗ — context/cost ceiling | ✗ — both struggle; needs custom RAG |

**The honest rule:** if the user already names the sources, or names a small contested debate, NotebookLM beats LDR. If the user is exploring an unfamiliar territory and does not yet know who to read, run discovery elsewhere first, then bring the curated list back to NotebookLM.

---

## Workflow

**Step 1 — Lock the brief.** Collect: topic, sources (or seeds for `add-research`), goal, depth, generator. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing `generator` — default it from `goal` (study → quiz+flashcards+mind-map; brief → audio+data-table; podcast → audio+cinematic-video; presentation → slide-deck+infographic; literature-review → data-table+slide-deck+audio; comparison → data-table+mind-map).

**Step 2 — Curate the source set.** Before any ingestion, lay out the corpus against the thesis (see *Source-set craft*). Prefer 5–15 sources, mix types (primary + secondary + dissenting), name each. Reject low-signal sources before ingestion — every junk source dilutes every later answer.

**Step 3 — Frame the question set.** Write 6–12 questions in three tiers: map-the-territory → contested-claim → synthesis-across-sources (see *Question craft*). The questions ARE the research design.

**Step 4 — Build the notebook.** Auth check → create → ingest with rate-limited adds → verify each source attached. Use `--wait`. Run the question set in order, capturing every answer + citations.

**Step 5 — Pull notes back.** Translate the Q&A history into a markdown research-notes file with each answer paired to its source citations. Flag any answer where NotebookLM cited weakly or refused.

**Step 6 — Generate the artifact pack.** Generate only artifacts that match the goal. Wait between generations. Download each.

**Step 7 — Limits & quality check.** Run the checklist. Surface limitations explicitly (synthesis ceiling, hallucinated-grounding risk, refused questions). Never ship a package that hides what NotebookLM could not do.

---

## Source-set craft

### The thesis-first rule

A source set without a thesis is a search-result dump. **State the thesis as one sentence first**, then select sources that *test* the thesis from multiple angles. Example thesis: *"AI 2027's short-timeline forecast rests on three load-bearing assumptions; this corpus will let me weigh each one."* Now every candidate source is judged: does it speak to assumption 1, 2, 3, or to a confounder? If no — drop it.

### Source mix

A 10-source corpus that wins on grounded synthesis usually looks like this:

| Slot | Count | Role |
|---|---|---|
| **Primary** (the artifact under discussion) | 1–3 | The thing itself — paper, transcript, dataset doc, original announcement |
| **Author-adjacent** (defense, follow-ups) | 1–2 | Steelman; lets NotebookLM cite the strong case |
| **Critique / dissent** | 2–4 | The single biggest lever for non-shallow output — without dissent the synthesis collapses to summary |
| **Context / background** | 1–2 | Definitions, history, framework — gives the model the vocabulary to ground in |
| **Quantitative anchor** | 0–2 | A dataset, benchmark, or numeric report the model can ground numbers to |

A corpus with **only primary + author-adjacent** sources will produce friendly summary. A corpus with **only critiques** will produce a hit piece. Mix on purpose.

### Source-quality filter (run before ingest)

| Reject if | Why |
|---|---|
| Behind a hard paywall (won't fetch) | NotebookLM stores a snippet at best — citations break |
| Aggregator/listicle linking elsewhere | The grounding ends up on a link page, not content |
| Auto-translated low-quality version | The model grounds in mangled phrasing |
| Duplicate content (mirror sites) | Citations multiply but information doesn't |
| Generic intro article you already know | Adds context dilution without lifting the synthesis |

Be willing to ship a 6-source corpus. Fewer, sharper sources beat 20 mediocre ones — and you stay under the per-notebook size ceiling.

### Source types and how they ground

| Type | Grounding quality | Best for |
|---|---|---|
| **PDF (paper, report)** | Highest — page-anchored citations | Academic / formal |
| **Web URL (article, blog)** | High — paragraph-anchored | Most general research |
| **YouTube** | Medium — auto-transcript, no speaker labels | Talks, lectures, debates (warn user) |
| **Google Drive** | High if doc is shared, else silent fail | Internal corpora |
| **`add-research` (web search)** | Variable — model picks sources you didn't vet | Discovery — always review what got added |

---

## Question craft

### The 3-tier sequence

A flat list of questions produces a flat notebook. Sequence questions so each tier builds on the last:

**Tier 1 — Map the territory (2–3 questions).** Force the model to ground out the corpus's basic shape.
- *"List every distinct argument made across these sources, with the source for each."*
- *"What does each source claim is the key uncertainty?"*
- *"Where do the sources agree, and where do they disagree?"*

**Tier 2 — Contested claims (3–5 questions).** Now pressure the disagreements found in Tier 1.
- *"Source A claims X. Which other sources support or oppose this, and on what grounds?"*
- *"What evidence would the dissenters need to see to update?"*
- *"Steelman the strongest case for and against [load-bearing claim]."*

**Tier 3 — Synthesis (2–4 questions).** Pull across the whole corpus.
- *"Across all sources, what is the single most load-bearing assumption?"*
- *"If a reader had time to read only two sources, which two and in what order?"*
- *"Where are the gaps no source addresses — what should I read next?"*

### Question hygiene

- **Name the source when you want a comparison.** "What does the AI 2027 paper say vs. Scott Alexander's response" grounds harder than "what do people think".
- **Avoid leading questions.** "Why is X wrong" gets a confirmation-shaped answer; "evaluate X" gets a grounded one.
- **One question per turn.** Compound questions ("…and what about…") get half-answered.
- **Ask for citations explicitly when in doubt.** "Cite the specific paragraph for each claim" hardens the grounding.

### Refusal handling

NotebookLM will sometimes answer *"the sources do not address this."* That is information, not failure — log it. It tells you a gap exists in the corpus. Either add a source for that gap, or note it in the limits section as honest scope.

---

## NotebookLM workflow (CLI + Python)

### Prerequisites (run once per session)

```bash
notebooklm auth check --test
# If fails → notebooklm login
# Org SSO via Edge → notebooklm login --browser msedge
```

### Build the notebook (CLI)

```bash
# Create + activate
notebooklm create "Research: <topic>"
notebooklm use <notebook_id>

# Ingest the curated source set
notebooklm source add "https://primary-source.com/paper"
notebooklm source add "./local-paper.pdf"
notebooklm source add "https://youtube.com/watch?v=..."
notebooklm source add-research "your topic"   # optional discovery; review what gets added

# Run the question set
notebooklm ask "List every distinct argument made across these sources, with citations."
notebooklm ask "Where do the sources agree, and where do they disagree?"
# ... continue through Tier 2 and Tier 3

# Capture
notebooklm history > research-notes.md
notebooklm metadata --json > notebook-meta.json
notebooklm source list
```

### Build it programmatically (Python)

```python
import asyncio, os
from notebooklm import NotebookLMClient

async def build_notebook(topic, sources, questions, output_dir="./output"):
    os.makedirs(output_dir, exist_ok=True)
    async with await NotebookLMClient.from_storage() as client:
        # 1. Create
        nb = await client.notebooks.create(f"Research: {topic}")
        nb_id = nb.id

        # 2. Ingest (rate-limited)
        for url in sources:
            await client.sources.add_url(nb_id, url, wait=True)
            await asyncio.sleep(2)

        # 3. Run the tiered question set
        notes = []
        for q in questions:
            r = await client.chat.ask(nb_id, q)
            notes.append(f"### Q: {q}\n\n{r.answer}\n\n**Citations:** {r.citations}\n")
            await asyncio.sleep(3)

        with open(f"{output_dir}/research-notes.md", "w") as f:
            f.write(f"# Research notes — {topic}\n\n" + "\n---\n".join(notes))
        return nb_id
```

### Generate artifacts

```bash
# Audio podcast (NotebookLM's strongest generator)
notebooklm generate audio "engaging and conversational, ~10 min" --wait
notebooklm download audio ./podcast.mp3

# Video (whiteboard or cinematic)
notebooklm generate video --style whiteboard --wait
notebooklm generate cinematic-video "documentary-style" --wait
notebooklm download video ./video.mp4
notebooklm download cinematic-video ./documentary.mp4

# Quiz
notebooklm generate quiz --difficulty hard --wait
notebooklm download quiz --format markdown ./quiz.md
notebooklm download quiz --format json ./quiz.json

# Flashcards
notebooklm generate flashcards --quantity more --wait   # ~40 cards
notebooklm download flashcards --format json ./cards.json
notebooklm download flashcards --format markdown ./cards.md

# Slide deck
notebooklm generate slide-deck --wait
notebooklm download slide-deck ./slides.pdf

# Infographic
notebooklm generate infographic --orientation portrait --wait
notebooklm download infographic ./infographic.png

# Mind map
notebooklm generate mind-map --wait
notebooklm download mind-map ./mindmap.json

# Data table
notebooklm generate data-table "compare key concepts across sources" --wait
notebooklm download data-table ./data.csv

# Language switch
notebooklm language list
notebooklm generate audio --language ja --wait
```

**Generation tips:**
- Always `--wait` in synchronous scripts — without it, returns a task ID and download fails.
- `--quantity more` → ~40 flashcards (vs default ~20).
- `--difficulty hard` → multi-part application questions.
- Wait 10s between generate calls (rate limit).

### Chain artifacts with other skills

| Downloaded | + Skill | Outcome |
|---|---|---|
| `slides.pdf` | presentations | Editable .pptx with custom branding |
| `cards.json` | spreadsheets | Excel flashcard workbook |
| `quiz.md` | documents (docx) | Styled Word quiz document |
| `data.csv` | spreadsheets | Pivot/analyze the comparison table |
| All artifacts | documents (pdf) | Merged single PDF report |

### Error table

| Error | Fix |
|---|---|
| Auth failure | `notebooklm login` |
| `RPCError` / rate limit | `asyncio.sleep(10)` between ops |
| Source add silently fails | URL not public, or Drive not shared |
| Generation returns task but download fails | Missing `--wait` flag |
| "Sources do not address this" | Gap in corpus — add a source or log as limit |

---

## Artifact selection (match to goal)

| Goal | Generate (in this order) |
|---|---|
| **study / learning** | quiz · flashcards · mind-map |
| **brief / exec summary** | audio · data-table |
| **podcast** | audio · cinematic-video |
| **presentation** | slide-deck · infographic |
| **literature-review** | data-table · slide-deck · audio |
| **comparison of N artifacts** | data-table · mind-map |
| **everything** | all of the above (warn user on cost/time) |

Generating artifacts that don't match the goal wastes time and rate budget. Pick deliberately.

---

## Synthesis ceiling and hallucinated-grounding pitfalls

NotebookLM has two failure modes worth naming so the user can spot them:

**Synthesis ceiling.** Even with a great corpus, NotebookLM's answers are *summary-shaped* — it surfaces what the sources say, sequences it, and cites. It rarely produces an original argument the sources don't already contain. If the user wants *novel synthesis* (a position not in any source), they need a composition skill on top — pull notes back, then run `write-spec` / blog / essay tools on the notes. NotebookLM is the research layer; not the thinking layer.

**Hallucinated grounding.** Sometimes a citation links to a paragraph that does not contain the claim being cited. This is rarer than ungrounded model hallucination, but it happens — especially on YouTube transcripts (no speaker labels), long PDFs (page mis-attribution), and `add-research` sources you didn't curate. Defense: for any load-bearing claim, **spot-check the cited paragraph manually** before relying on it. Note unchecked claims in the limits section.

**Refusals as signal.** A "sources do not address this" is data, not failure. Either patch the corpus or own the gap explicitly.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full package.

```
## RESEARCH NOTEBOOK — [topic]

### 1. BRIEF
Topic · Goal · Depth · Thesis (one sentence) · Notebook ID · Date

### 2. SOURCE SET
For each source: type · URL/path · role (primary/adjacent/critique/context/quantitative) · why included

### 3. QUESTION SET
Tier 1 (map): [...]
Tier 2 (contested): [...]
Tier 3 (synthesis): [...]

### 4. NOTEBOOK BUILD
Commands run (CLI or Python) · sources ingested ✓ · sources rejected (with reason)

### 5. RESEARCH NOTES
For each question: Q · grounded answer · citations · spot-check note (if load-bearing)

### 6. ARTIFACT PACK
For each generated artifact: file path · what it's good for · suggested chain (→ skill)

### 7. LIMITS & QUALITY CHECK
Refusals logged · gaps in corpus · synthesis ceiling notes · the checklist below, each line ticked or fixed
```

---

## Worked example

**Input:** *"build me a notebooklm on the AI 2027 forecasting debate — ingest the AI 2027 paper, Scott Alexander's response, and the LessWrong critique threads, then give me a research notebook plus a study brief"* — topic: AI 2027 forecasting debate, goal: brief, depth: working, generator: audio + data-table (matched to `brief`).

### 1. BRIEF
Topic: AI 2027 forecasting debate · Goal: brief · Depth: working · Date: 2026-05-15
Thesis: *"AI 2027's short-timeline forecast rests on three load-bearing assumptions — compute scaling, algorithmic returns, and alignment-cost remaining bounded; this corpus will let me weigh each one against named critics."*
Notebook ID: `nb_ai2027_20260515` (assigned after creation)

### 2. SOURCE SET
| # | Type | Source | Role | Why included |
|---|---|---|---|---|
| 1 | Web | `https://ai-2027.com/` (the report itself) | primary | The artifact under discussion |
| 2 | Web | Daniel Kokotajlo follow-up blog post | author-adjacent | Steelman / clarifications |
| 3 | Web | Scott Alexander's "AI 2027 review" on ACX | critique | The most-cited public response |
| 4 | Web | Zvi Mowshowitz's AI 2027 commentary | critique | Calibration-focused critique |
| 5 | Web | LessWrong critique megathread (top 3 comments linked individually) | critique | Distributed dissent — multiple angles |
| 6 | PDF | Epoch AI compute-scaling report 2024 | quantitative | Anchor for the compute-scaling assumption |
| 7 | PDF | METR autonomy-time benchmark report | quantitative | Anchor for the capability-doubling assumption |
| 8 | Web | "What is AI Safety" intro from AI Alignment Forum | context | Vocabulary anchor for the model |

Rejected before ingest: 3 Twitter threads (aggregator-shaped, citations would break); 1 paywalled FT article; 1 Medium summary of Scott's post (duplicate content).

### 3. QUESTION SET
**Tier 1 — map the territory (3):**
1. List every distinct argument made across these sources, with the source for each.
2. What does each source claim is the key uncertainty in AI 2027's forecast?
3. Where do the sources agree, and where do they disagree, on the compute-scaling assumption specifically?

**Tier 2 — contested claims (4):**
4. AI 2027 assumes algorithmic returns continue. Which sources support or oppose this, and on what grounds (cite paragraphs)?
5. Steelman the strongest case for AI 2027's timeline, then the strongest case against, drawing from the corpus only.
6. What evidence would Scott Alexander and Zvi need to see to update toward the AI 2027 timeline?
7. The Epoch and METR reports give numbers. Do those numbers, as presented, support or contradict AI 2027's curve?

**Tier 3 — synthesis (3):**
8. Across all sources, what is the single most load-bearing assumption — the one that if false collapses the rest?
9. If a reader had 90 minutes, which two sources and in what order?
10. Where are the gaps no source addresses well — what should be read next outside this corpus?

### 4. NOTEBOOK BUILD
```bash
notebooklm auth check --test                          # ✓
notebooklm create "Research: AI 2027 forecasting debate"
notebooklm use nb_ai2027_20260515
notebooklm source add "https://ai-2027.com/"          # ✓ primary
notebooklm source add "https://kokotajlo.substack.com/p/ai-2027-followup"   # ✓ adjacent
notebooklm source add "https://www.astralcodexten.com/p/ai-2027-review"     # ✓ critique
notebooklm source add "https://thezvi.substack.com/p/ai-2027-takes"         # ✓ critique
notebooklm source add "https://www.lesswrong.com/posts/.../ai-2027-thread"  # ✓ critique
notebooklm source add "./epoch-compute-2024.pdf"      # ✓ quantitative
notebooklm source add "./metr-autonomy-report.pdf"    # ✓ quantitative
notebooklm source add "https://www.alignmentforum.org/posts/.../intro"      # ✓ context
# Sleep 2s between each — verified all 8 attached via `notebooklm source list`
# Ran all 10 questions; captured to research-notes.md via `notebooklm history`
```

### 5. RESEARCH NOTES (abridged — full notes in `./output/research-notes.md`)

**Q1 — Distinct arguments:** AI 2027 makes 5 distinct arguments: (a) compute scaling continues 4×/yr [ai-2027.com §2]; (b) algorithmic efficiency compounds [§3]; (c) capability doubling time falls below 6mo [§4]; (d) alignment-tax stays sub-30% of capability budget [§5]; (e) coordination failures cap defensive responses [§7]. **Citations strong on (a)–(d); (e) cited weakly — spot-check recommended.**

**Q2 — Key uncertainties per source:** AI 2027 itself flags alignment-tax. Alexander flags algorithmic-returns slope. Zvi flags coordination failures. Epoch flags compute-cost-per-FLOP curve flattening. METR flags autonomy benchmark generalization. *Notably: no source flags assumption (e) as a primary uncertainty — gap.*

**Q3 — Compute-scaling agreement/disagreement:** All sources accept the historical 4×/yr trend; Alexander and Epoch both argue cost curves and energy constraints make continuation past 2026 a 50/50 rather than baseline. Zvi accepts the trend but argues it doesn't bind capabilities the way AI 2027 assumes. **Cross-citation: ai-2027.com §2.3 vs ACX §"the compute argument" vs Epoch p.14 — three-way disagreement on the same data.**

**Q5 — Steelman for/against (the load-bearing one):** *For:* compute + algorithms + autonomy all trending in the same direction across 3 independent measurement regimes ⇒ joint probability of all three failing simultaneously is low [synthesized from AI 2027 §1, METR exec-summary, Epoch §3]. *Against:* each curve has independent reasons to flatten by 2026–27 (energy, data, alignment-tax surprise), and the forecast's timeline collapses if any *one* flattens [synthesized from ACX, Zvi, Epoch §6]. **Genuine disagreement — not resolvable from this corpus alone.**

**Q8 — Single most load-bearing assumption:** Algorithmic-returns continuing. If compute slows you still get the timeline (compute is the slowest input); if alignment-tax rises you still get capability; but if algorithmic returns plateau the capability curve flattens directly. *All 4 critique sources cluster here. Strong cross-source signal.*

**Q9 — 90-minute read:** (1) AI 2027 §1–4 (the core argument, 45 min); (2) Scott Alexander's review (45 min — covers the strongest objections compactly). Skip the LessWrong megathread for a 90-min budget; revisit for deep dive.

**Q10 — Gaps:** No source from inside a frontier lab post-2025. No quantitative work on alignment-tax curve specifically. No engagement with hardware-supply-chain risk (which AI 2027 mentions but doesn't model). **Recommend: pull a recent Anthropic/OAI/GDM safety blog into a follow-up notebook.**

*Refusals logged: Q4 partial — model would not name specific paragraphs in the LessWrong thread, only the post-level URL. Citation weaker there.*

### 6. ARTIFACT PACK
Generated (goal = brief → audio + data-table):

| File | What it's good for | Suggested chain |
|---|---|---|
| `./output/podcast.mp3` (~11 min audio overview) | Listen on commute; share with team for fast onboarding | → `documents` pdf (transcript pack) |
| `./output/comparison.csv` (each source × each assumption × stance) | Pivot table to see consensus pattern at a glance | → `spreadsheets` (pivot + heatmap) |
| `./output/research-notes.md` (the full Q&A capture) | The primary research artifact for the human | → `write-spec` if writing original synthesis |

Not generated this run: quiz, flashcards, mind-map, slides, infographic, video — not matched to `goal=brief`. Re-run with `goal=study` or `goal=presentation` to get those.

### 7. LIMITS & QUALITY CHECK
**Limits / honest scope:**
- Q5 disagreement is not resolvable from this corpus alone — flagged genuinely contested.
- Q4 citation weak on LessWrong source — spot-checked manually, claim survives but page-anchored citation unavailable.
- Q1 argument (e) cited weakly — recommended manual check of ai-2027.com §7 before relying.
- Synthesis ceiling: this is summary + cross-comparison, not novel forecasting. If user wants an *original probability estimate*, pull notes into `write-spec` or a dedicated forecasting tool.
- No inside-lab post-2025 source — known gap.

**Checklist:**
- Thesis stated before source selection ✅
- Source mix includes critique (5 of 8 sources) ✅
- Source-quality filter applied (5 rejected before ingest) ✅
- Questions in 3-tier sequence (3 + 4 + 3) ✅
- All sources verified attached via `source list` ✅
- Every answer paired with citations in notes file ✅
- Load-bearing claims flagged for spot-check ✅
- Refusals/weak citations logged honestly ✅
- Artifacts match `goal=brief` (audio + data-table only) ✅
- Synthesis ceiling and hallucinated-grounding risks named ✅

**Completion summary:**
```
✓ Notebook:   nb_ai2027_20260515
✓ Sources:    8 ingested, 5 rejected (logged)
✓ Questions:  10 run (3 + 4 + 3 tiers), 1 partial refusal
✓ Notes:      ./output/research-notes.md
✓ Artifacts:  podcast.mp3, comparison.csv
✓ Next step:  spot-check Q1(e) and Q4 LessWrong citation, then pivot comparison.csv
```

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the source list | Step 7 forbids shipping an outline — produce all 7 sections fully written |
| Notes are summary, not grounded research | Question set was generic (just "summarize") | 3-tier question sequence — map → contested → synthesis |
| Corpus is friendly and answers feel one-sided | No critique sources | Mix on purpose: 2–4 critique slots, named per the source-mix table |
| Citations link to pages that don't contain the claim | Hallucinated grounding (YouTube transcripts, long PDFs, `add-research` sources) | Spot-check load-bearing citations; log unchecked ones in Limits |
| Artifacts generated but never used | Generator picked by reflex, not by goal | Use the goal → artifact table; don't generate what the goal doesn't need |
| User wanted novel synthesis, got summary | Synthesis ceiling — NotebookLM cannot invent | Pull notes back, run `write-spec`/blog/essay on the notes externally |
| Auth failure mid-pipeline | Skipped the prereq check | Always `notebooklm auth check --test` before Step 4 |
| Generation returns task ID, download fails | Missing `--wait` | Always `--wait` in synchronous scripts |
| `RPCError` after several generates | Rate limit stacking | `asyncio.sleep(10)` between generate calls |
| Private URL silently doesn't attach | Source not publicly accessible / Drive unshared | Verify public access before adding; `source list` to confirm attachment |
| Used NotebookLM for live "what happened today" | Wrong tool — NotebookLM doesn't browse | Route to `deep-research` / LDR for live web; come back here for a curated corpus |
| Dumped 30+ sources because "more is better" | No source-quality filter | Apply the reject filter; 6–15 sharp sources beat 30 mediocre |

---

## Quality check

- All 7 sections present and fully written ✅
- Thesis stated as one sentence before source selection ✅
- Source set mixes primary + adjacent + critique + context (per source-mix table) ✅
- Source-quality filter applied; rejections logged with reason ✅
- Question set follows 3-tier sequence (map → contested → synthesis) ✅
- Every question is single-intent (no compound "…and…" questions) ✅
- Notebook build verified: every source attached via `source list` ✅
- Every captured answer paired with its citation in the notes file ✅
- Load-bearing claims spot-checked or flagged for spot-check ✅
- Refusals and weak-citation answers logged honestly in Limits ✅
- Artifacts match the stated `goal` — none generated for their own sake ✅
- Synthesis ceiling and hallucinated-grounding risks named explicitly ✅

---

## Integration

**Standalone** — produces a complete research notebook + notes + artifact pack alone. Optionally:
- Fed by `deep-research` / LDR when the corpus must be *discovered* before curation — bring the curated list back here.
- Feeds into:
  - `write-spec`, blog tooling, or essay skills — for *novel* synthesis that breaks the NotebookLM ceiling.
  - `presentations` (slides.pdf → branded .pptx).
  - `spreadsheets` (cards.json or data.csv → workbook with pivots).
  - `documents` (quiz.md → styled Word; or merge artifacts into a single PDF).
  - `video-script-engine` — if the user wants a video version, hand the research notes in as the brief.
