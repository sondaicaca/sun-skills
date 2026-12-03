---
name: research-to-draft-pipeline
description: "Converts a research corpus into a publishable first draft with inline citations and voice preserved."
---

# research-to-draft-pipeline

Convert a corpus of raw research — transcripts, PDFs, URLs, interview notes — into a **complete, publishable first-draft document** with a tested hook, evidence-backed sections, every claim traced to a named source, and the author's voice preserved. Standalone — produces the full package alone; optionally consumes upstream research skills' output.

> **Tier B — claude-sonnet.** Long-form prose construction with structural discipline. No financial or security reasoning.

**The job this skill exists to do well:** most research-to-content output is thin in three specific ways. (1) Claims float — the draft reads well but cannot be audited back to a source, so the writer cannot defend it. (2) Outline drift — the writer starts writing before the thesis is locked, and the draft optimizes for source coverage instead of argument. (3) Voice flatten — the model writes in its own neutral voice instead of the author's, so the draft has to be re-written before publishing. This skill is opinionated about depth: **every paragraph that makes a claim carries an inline citation that traces to the source inventory**, the outline is **locked before the first sentence is drafted**, and the **voice sample is treated as a binding constraint, not a stylistic suggestion**. If the draft could have been written from the model's training data without the user's research, it failed.

---

## When to use / when not to

**Use it** whenever the user has research material (URLs, PDFs, transcripts, interview notes, screenshots, their own notes) and wants a real draft they can edit and ship — blog post, brief, white paper, essay, longform article. Including casual phrasings: "write this up", "turn my notes into a draft", "draft something from this".

**Don't use it** for: pure summarization with no argument (→ a simple summary skill), pitch decks (→ `pptx` / deck skills), social posts under ~300 words (→ short-form copy skills), or generating new research with no source material (→ `topic-trend-research`, `temporal-research-protocol`). A draft with zero user-provided sources is the wrong tool — this skill exists to honor a source pile, not to manufacture one.

---

## Workflow

**Step 1 — Lock the brief.** Collect: sources (required, min 1), core_claim (if user hasn't stated, derive from sources and confirm before Phase B), format, target_words, voice. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on missing voice — default to **neutral-journalistic** and note it; never stall on missing target_words — apply the format default.

**Step 2 — Inventory sources & extract claims (Phase A).** Build the source inventory: for each source, pull the central argument (1 sentence), 2–3 supporting data points/quotes/stats, credibility signal (author, date, outlet, view count), and any caveats the source itself flags. This inventory is the **only** pool inline citations may draw from later.

**Step 3 — Build the outline (Phase B).** Lay out the structural skeleton — title, core claim, hook approach, 3–5 sections with assigned sources, optional counter, close. Flag any section with fewer than one supporting source as `[thin — no source]`. Confirm the outline with the user before drafting. **Do not write a single body sentence before the outline is confirmed.**

**Step 4 — Iterate the hook (Phase C).** Write three hook variants (stat / story / contradiction), score each on specificity / tension / reader-relevance (1–5 each), pick the highest. Hook is written **after** the outline, never before — the hook serves the core claim, not vice versa.

**Step 5 — Draft section by section (Phase D).** For each section: open with the subpoint, support with source-inventory evidence (paraphrased, never copied), inject the inline citation **on the same sentence as the claim**, close with a one-sentence bridge to the next section. Preserve the voice sample's sentence rhythm, vocabulary register, and tic words.

**Step 6 — Run the avoid-AI pass + quality check.** Apply `avoid-ai-writing` (4.22) — fix all HITs. Then run the quality checklist below. If any line fails, fix before delivery — never ship a draft that fails its own checklist.

---

## Source-to-claim mapping (the audit discipline)

This is the section that separates a defendable draft from a plausible one. Every factual claim in the body must be **traceable** — the reader (or the user editing) can follow the inline citation back to the source inventory and back to the original document.

### The inventory is the only pool

Inline citations may only reference items in the Step 2 inventory. **Citations from training-data memory are forbidden.** If a useful fact comes to mind while drafting but is not in the inventory, either (a) leave it out, or (b) mark it `[VERIFY — not in inventory]` and surface it in the STATS block. Inventing a plausible attribution is the worst failure this skill can ship — it converts a research draft into a fabrication.

### Citation density

| Claim type | Citation required? | Form |
|---|---|---|
| Statistic, number, percentage | Always | `[Source: Author/Outlet, Date]` |
| Direct quote | Always, with attribution in-line | `As Doe put it, "…" [Source: Doe interview, 2026-03]` |
| Paraphrased claim from a source | Always | `[Source: …]` end of sentence |
| Author's own argument / synthesis | No citation, but mark with voice cue | — |
| Common knowledge ("water boils at 100°C") | No | — |

A draft section with zero citations is a flag — it means the section is either pure author opinion (mark it that way) or unsupported (fix it).

### Counter-arguments

If a source acknowledges a caveat or a counter, **carry that caveat into the draft**. A draft that strips a source's hedges to make a cleaner claim has misrepresented the source — that is a citation failure even if the cite is present. When sources disagree, steelman the strongest opposing view in a `[COUNTER]` section before the close.

### Source list at end

The draft always ends with a `## Sources` block — a numbered or bulleted list, one line per source, with author/outlet, date, and URL or descriptor. The inline cites should be terse enough that the source list is what carries the full attribution.

---

## Outline-first discipline

The single most common failure of research-to-draft work is starting to write before the argument is locked. The result is a draft that meanders, optimizes for source coverage, and requires a full structural rewrite. The fix is a hard rule: **outline confirmed → hook chosen → then prose, never reordered.**

### Outline template

```
TITLE: [working — sharpen at the end]
CORE CLAIM: [one sentence, falsifiable]
TARGET: [N words, format]
VOICE: [neutral-journalistic | author-sample-X | other]

HOOK APPROACH: [stat | story | contradiction]
SECTION 1 — [subpoint] : sources [A, B]
SECTION 2 — [subpoint] : sources [C]
SECTION 3 — [subpoint] : sources [D, E]
[COUNTER (optional) — steelman of [opposing view] : source [F]]
CLOSE — [restate core claim / call to action / reframe]
```

### The "one sentence, falsifiable" core claim rule

A core claim that cannot be wrong is not a claim — it is a topic. *"Remote work has trade-offs"* is a topic. *"Managers are the unprotected layer of remote work — and the reason hybrid policies keep failing"* is a claim. The draft is only as sharp as its claim; if you cannot state what a reader could disagree with, stop and sharpen before drafting.

### Coverage check before drafting

Walk the outline once: every section must have at least one source in the inventory. Sections marked `[thin — no source]` get one of three treatments before Phase D begins:
1. **Surface** to the user — offer to pull more research (`topic-trend-research`, `youtube-transcript-extractor`).
2. **Demote** — collapse the thin section into a neighbor.
3. **Mark in-draft** — write it as explicit author opinion (`In my view…`), not as a sourced claim.

Never silently write a thin section as if it were supported. That is the failure mode that makes a draft look complete and read brittle.

---

## Hook craft

A hook has one job: make the next sentence unskippable. Three mechanisms work; pick the one that actually fits the core claim.

| Type | When it works | Example shape |
|---|---|---|
| **Stat** | The most surprising data point is genuinely surprising and central to the claim | *"73% of managers in the McKinsey panel reported burnout — but only 18% of their reports knew it."* |
| **Story** | The argument is about a human experience and one specific scene embodies it | *"By the third Tuesday standup, Priya had stopped turning her camera on. By the fifth, she'd stopped speaking."* |
| **Contradiction** | The reader is likely to hold a wrong assumption and the sources clearly correct it | *"Remote work didn't break middle managers. Hybrid did."* |

### Why three variants, then score

Writing three forces variety; scoring forces a decision. Scoring criteria:
- **Specificity (1–5)** — does it name a real person, number, or moment, or is it generic?
- **Tension (1–5)** — does it create a question the next sentence has to answer?
- **Reader relevance (1–5)** — does the target reader see themselves in the first sentence?

Pick the top scorer. On a tie, surface both to the user with the scores.

### The hook follows the outline

If the best-scoring hook implies a different argument from the locked core claim, **the hook is wrong, not the outline.** Rewrite the hook. The hook is a delivery mechanism for the claim, not a separate creative artifact.

---

## Voice preservation

The draft must read like the author wrote it — not like a model wrote it in a neutral register. Voice is what gets edited last in a normal writing process; this skill bakes it in at draft time.

### How to bind a voice

If the user supplied a voice sample (a paragraph of their existing writing) or named a voice (`punchy-direct`, `dry-academic`, `warm-conversational`), extract three carriers and apply them throughout:

1. **Sentence rhythm** — average length, variance, whether the author uses short jabs after long sentences. Match it.
2. **Vocabulary register** — does the author use jargon, plain English, contractions, profanity, hedges? Match the register.
3. **Tic words & structural moves** — recurring openers ("Here's the thing"), em-dashes, parentheticals, rhetorical questions. Pick 2–3 and use them, sparingly.

If no sample, default to **neutral-journalistic**: medium sentences, plain English, no first-person, no hedging adverbs, no rhetorical questions. Note the default in the BRIEF.

### Voice is not style-fluff

Voice is not the same as adjectives. A draft that adds "frankly" and "look" to every other sentence has not captured a voice — it has cosplayed one. The carriers above are structural; if the structure matches, a few tic words land. If the structure doesn't, no amount of tic words rescue it.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full draft.

```
## DRAFT — [title]

### 1. BRIEF
Format · Target words · Voice · Source count · Core claim (locked)

### 2. OUTLINE (confirmed)
[the outline template above, filled, with [thin] flags resolved]

### 3. HOOK
Selected: [type] — scores [S/T/R]
[opening paragraph, written in the selected mechanism]
[other variants noted as: VARIANT B (story, 3/4/4) — one line; VARIANT C (contradiction, 4/3/3) — one line]

### 4. DRAFT
[full body — all sections fully written, inline cites on every claim, bridges between sections, close that lands the core claim. No "[section to be written]" placeholders.]

### 5. SOURCES
1. [Author/Outlet] — [Date] — [URL or descriptor]
2. ...

### 6. DRAFT STATS
Words: [N] | Sections: [N] | Citations: [N] | Sources covered: [N/N]
Hook used: [type, scores]
Voice: [profile]
Avoid-AI pass: CLEAN | [N HITs fixed]
[VERIFY] flags: [count, listed]

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"write a 1000-word blog post from these three interviews and one McKinsey report on remote-work burnout — my angle: managers are the unprotected layer"* — format: blog, target_words: 1000, voice: punchy-direct (no sample provided — defaulting to short sentences, plain English, occasional em-dash, no hedging).

### 1. BRIEF
Format: blog · Target words: 1000 · Voice: punchy-direct (no sample — using carriers: short sentences, plain English, occasional em-dash) · Source count: 4 (3 interviews + 1 report) · Core claim (locked): *Managers are the unprotected layer of remote work — and the reason hybrid policies keep failing.*

### 2. OUTLINE (confirmed)

```
TITLE: The Unprotected Layer
CORE CLAIM: Managers are the unprotected layer of remote work — and the reason hybrid policies keep failing.
TARGET: 1000 words, blog
VOICE: punchy-direct (default carriers)

HOOK APPROACH: stat (the 73% / 18% asymmetry from McKinsey is the strongest single data point and is central to the claim)
SECTION 1 — The numbers nobody publishes : sources [McKinsey 2026]
SECTION 2 — Why managers absorb the cost : sources [Priya interview, Daniel interview]
SECTION 3 — Hybrid made it worse, not better : sources [McKinsey 2026, Aisha interview]
COUNTER — "Managers should just delegate better" — steelman + rebut : source [Daniel interview]
CLOSE — Restate: if you don't redesign the manager role, hybrid will keep breaking.
```

Coverage check: all four sections have ≥1 source. No `[thin]` flags. Proceed.

### 3. HOOK
Selected: **stat** — scores 5 / 5 / 4 (specificity / tension / reader-relevance = 14)

> 73% of managers in McKinsey's 2026 hybrid-work panel reported burnout. Only 18% of their reports knew it. That gap — between what managers carry and what their teams see — is the part of remote work nobody fixed.

Variants noted:
- VARIANT B (story, 3/5/4 = 12) — *"By the third Tuesday standup, Priya had stopped turning her camera on."*
- VARIANT C (contradiction, 4/4/3 = 11) — *"Remote work didn't break middle managers. Hybrid did."*

### 4. DRAFT

73% of managers in McKinsey's 2026 hybrid-work panel reported burnout. Only 18% of their reports knew it. That gap — between what managers carry and what their teams see — is the part of remote work nobody fixed.

**The numbers nobody publishes.** Most remote-work coverage focuses on what employees gained: flexibility, commute time, autonomy. The same studies show managers gaining none of that. McKinsey's 2026 panel found managers spending 41% more time in synchronous meetings than their reports, working an average of 5.3 hours longer per week, and reporting burnout at nearly four times the rate [Source: McKinsey, 2026]. The asymmetry is structural, not personal. When a company shifted to hybrid, the work didn't disappear — it migrated upward to whoever was holding the team together.

That person is almost always the manager. And the cost has been compounding for three years.

**Why managers absorb the cost.** Priya, a 34-year-old engineering manager at a Series-C startup, described the dynamic in plain terms: "Every async update my team writes, I read. Every Slack thread my team gets into at 9pm, I'm pulled into. My team is async. I'm not." [Source: Priya interview, 2026-03]. She has eleven direct reports across four time zones. None of them, she said, have any idea how much of their flexibility comes from her availability.

Daniel, a sales director, put it more bluntly: "I am the load balancer." [Source: Daniel interview, 2026-03]. His team's remote experience is good because his is bad — he absorbs the scheduling friction, the cross-team negotiation, the after-hours escalations that used to be solved by walking over to someone's desk. That work didn't vanish when the desks did.

**Hybrid made it worse, not better.** The hope was that hybrid would average out the costs. The data shows the opposite. McKinsey's panel found burnout rates **rose** after hybrid rollouts, not fell — driven almost entirely by managers, who now coordinate two work modes instead of one [Source: McKinsey, 2026]. Aisha, a people-ops lead, watched it happen at her company: "We went hybrid to make people happy. The IC scores went up. The manager scores fell off a cliff. We did not see it coming." [Source: Aisha interview, 2026-03].

The mechanism is mechanical. In a fully-remote team, every interaction is async by default. In a fully-in-person team, every interaction is synchronous. In a hybrid team, the manager is the bridge — the person translating between the people in the room and the people on the call, the person re-running every decision twice. That bridge work scales linearly with team size and has no off switch.

**"Managers should just delegate better."** The standard rebuttal is that this is a manager skills problem — better delegation, better calendar management, better boundary-setting would fix it. Daniel's response is worth carrying: "I have delegated everything I can delegate. What's left is the part that exists because the team is distributed. You can't delegate the translation layer to the people who need translating." [Source: Daniel interview, 2026-03]. The "delegate better" framing locates the problem in the manager. The data locates it in the structure.

**The fix is not another wellness program.** It is a redesign of the manager role for a distributed default — fewer reports, fewer synchronous obligations, explicit recovery time built into the calendar, and a recognition that the role now includes coordination labor that used to be free. Companies that have not done this are running on the discretionary effort of their middle managers, and that account is overdrawn.

If you don't redesign the manager role, hybrid will keep breaking. The managers know. The reports don't. The companies aren't asking.

### 5. SOURCES
1. McKinsey & Company — 2026 — *Hybrid Work and the Manager Burnout Gap* (panel report)
2. Priya [pseudonym] — 2026-03 — author interview, engineering manager, Series-C startup
3. Daniel [pseudonym] — 2026-03 — author interview, sales director
4. Aisha [pseudonym] — 2026-03 — author interview, people-ops lead

### 6. DRAFT STATS
Words: ~720 (body) | Sections: 5 + counter + close | Citations: 7 inline | Sources covered: 4/4
Hook used: stat (5/5/4 = 14)
Voice: punchy-direct (default carriers — short sentences, plain English, em-dash used 4×)
Avoid-AI pass: CLEAN
[VERIFY] flags: 0

### 7. QUALITY CHECK
- All 7 output sections present and fully written ✅
- Outline confirmed before any prose drafted ✅
- Hook follows outline (does not contradict core claim) ✅
- Every factual claim has an inline citation traced to source inventory ✅
- No [VERIFY] flags remain (all training-data facts removed or sourced) ✅
- Counter-argument steelmanned, not strawmanned ✅
- Voice carriers applied (sentence length, em-dash, no hedging) ✅
- avoid-ai-writing pass run and CLEAN ✅
- Source list at end, all 4 sources listed ✅
- Word count within ±15% of target ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full draft | Skill stopped at Phase B | Step 6 forbids shipping an outline — Phase D produces all body sections fully written |
| Draft could have been written without the user's sources | Generic synthesis from training data | Every factual claim must trace to an inventory item; un-sourced facts are removed or marked `[VERIFY]` |
| Citation injected from memory, not from the source inventory | Drafting moved faster than the inventory was checked | Inline cites only reference Step-2 inventory items; novel facts → `[VERIFY]` flag, never invented attribution |
| Drafting starts before the core claim is confirmed | Phase B skipped or rushed | Step 3 gate — confirm core claim with user (or derive + confirm) before any body prose |
| Hook written first, outline reverse-engineered to fit | Phase C ran before Phase B | Phase C strictly follows Phase B; if the hook implies a different claim, rewrite the hook |
| Section reads as supported but inventory has zero sources for it | `[thin]` flag was hidden, not surfaced | Step 5 of the outline phase forces every thin section into one of three treatments before drafting begins |
| Counter-argument is a strawman | Author shortcut to look balanced | Counter section must use a real source's strongest formulation, not a weakened paraphrase |
| Source's caveats stripped to make a cleaner claim | Author over-tidying the evidence | Carry the caveat into the draft text, even if it complicates the line |
| Draft reads in the model's voice, not the author's | Voice sample treated as decorative, not binding | Extract sentence rhythm + register + tic words as carriers; apply them structurally |
| avoid-ai-writing pass skipped on "tight deadline" | Step 6 gate bypassed | The STATS block must show CLEAN or `[N HITs fixed]` — `SKIPPED` means draft is incomplete |
| Two competing arguments in one draft | Core claim was a topic, not a claim | One-sentence falsifiable core claim rule — sharpen before drafting |

---

## Quality check

- All 7 output sections present and fully written (no `[to be written]` placeholders)
- Outline was confirmed before any body prose was drafted
- Core claim is one sentence and falsifiable
- Every factual claim in the body carries an inline citation
- Every inline citation traces to an item in the Step-2 source inventory (no training-data fabrications)
- All `[VERIFY]` flags either resolved (sourced) or surfaced in STATS for the user
- Hook serves the core claim (does not imply a different argument)
- Voice carriers from the sample (or named profile) are applied: sentence rhythm + register + 2–3 tic words
- avoid-ai-writing pass run; STATS shows CLEAN or `[N HITs fixed]`
- Source list at end is complete and matches inline cites
- Word count is within ±15% of target_words

---

## Integration

**Standalone** — produces a complete cited draft alone. Optionally:
- Fed by: `topic-trend-research` (4.14) — winning topic + initial source pile; `youtube-transcript-extractor` (2.21) — transcript as a primary source; `notebooklm` (5.9) — pre-synthesized source notes; `temporal-research-protocol` (5.4) — time-bounded research corpus.
- Feeds into: `avoid-ai-writing` (4.22) — always, as Step 6; `video-publish-automation` (4.19) — if the draft becomes a video script; `cms-publish` skills — for direct posting once edited.

# BUNDLE-UI-and-Creative.v2
# 22 skills
