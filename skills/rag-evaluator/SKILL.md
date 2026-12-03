---
name: rag-evaluator
description: "separate retrieval+generation scores → which half is broken → SHIP/FIX verdict"
---

# rag-evaluator

Turn a RAG evaluation dataset (queries + retrieved chunks + generated answers, optionally with gold-relevance labels) into a **complete, decision-ready evaluation report**: separate retrieval and generation scores, a per-query breakdown, a diagnosis of *which half is broken*, a SHIP / FIX verdict, and a prioritized fix plan. Standalone — runs end-to-end on the input payload alone.

> **Tier A — claude-opus.** Quality judging across many examples + failure-mode reasoning. Requires careful, calibrated scoring.

**The job this skill exists to do well:** most RAG "evaluations" are a single overall number that hides which half failed. A pipeline can retrieve perfectly and still hallucinate; it can also generate fluently from wrong documents. This skill is opinionated about *separation* — retrieval and generation are scored independently, every claim is checked against its context, and the verdict points at the specific fix. If the report could have been written without knowing which queries were in the dataset, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to know if their RAG pipeline is good — formal "evaluate RAG quality", casual "is my chatbot hallucinating", or anything in between ("audit my retrieval", "score this setup", "I have 50 queries and answers — is it ready"). Use it before shipping a new RAG version, after a retriever change, or when hallucinations are suspected.

**Don't use it** for: writing the judge prompts themselves (→ `judge-prompt-writer`), running the eval *loop* across multiple LLM versions (→ `llm-eval-pipeline`), or comparing two RAG pipelines head-to-head (→ run this skill twice and diff the reports).

---

## Workflow

**Step 1 — Lock the brief.** Collect: `queries` payload (with retrieved chunks + generated answers, ideally gold-relevant labels), `k`, `pipeline_name`, `ship_thresholds`. If the user pastes raw queries without retrieved chunks or answers, this is not yet evaluable — ask one batched question for the missing fields, then proceed. Never stall on missing `k` (default 5) or `pipeline_name` (default "RAG pipeline").

**Step 2 — Score retrieval.** For each query: compute Recall@K, Precision@K, MRR if gold labels are present; LLM-judge context relevance per retrieved chunk (1–5) if gold labels are absent. Aggregate to means.

**Step 3 — Score generation.** For each (query, retrieved chunks, answer) triple, LLM-judge four criteria independently: Faithfulness, Answer Relevance, Completeness, Grounding. Each is a single-criterion judgment on a 1–5 scale — never a composite.

**Step 4 — Build the per-query table.** Every query gets a row: retrieval scores · generation scores · failure flag. This is what surfaces the bottom-decile queries the user actually needs to look at.

**Step 5 — Diagnose the failure pattern.** Match the scores to one of the registered failure shapes (see *Failure diagnosis*) and name the specific fix.

**Step 6 — Issue verdict + fix plan.** Apply `ship_thresholds`. The verdict is one of: SHIP · FIX RETRIEVAL · FIX GENERATION · FIX BOTH. The fix plan is concrete and ordered.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix before delivery — never ship an eval report that fails its own checklist.

---

## Eval craft

### Why retrieval and generation are scored separately (the Iron Law)

A combined score lies. Three concrete examples:

- **High overall, broken retrieval:** the LLM answers from its parametric knowledge regardless of the retrieved chunks. Looks fine on a test set drawn from training-era topics; collapses on truly out-of-distribution queries.
- **High overall, broken generation:** the retriever pulls perfect chunks; the generator paraphrases them but adds plausible-sounding details that aren't there. Hallucinations are the failure mode of generation, *given* good retrieval.
- **Low overall, fine retrieval:** the user blames the embedder when the actual fix is a stricter grounding instruction in the generation prompt.

The Iron Law: **never ship a single combined number.** Always two columns minimum.

### Retrieval metrics (with and without gold labels)

| Metric | Needs gold labels? | What it tells you |
|---|---|---|
| **Recall@K** = relevant retrieved / total relevant | yes | did we *find* the answer at all in the top-K |
| **Precision@K** = relevant retrieved / K | yes | how much of the top-K is signal vs. noise |
| **MRR** = mean(1 / rank of first relevant) | yes | is the right doc at the top, or buried |
| **Context relevance (LLM-judged, 1–5)** | no | per-chunk "does this chunk help answer the query" |

If gold labels are absent, fall back to LLM-judged context relevance and state this in the report — never invent a Recall@K without gold data.

**Target before optimizing generation:** Recall@K > 0.80 (or context relevance > 4.0/5 if no gold labels). Fixing generation when retrieval is broken is a waste of effort.

### Generation metrics (4 single-criterion LLM judges)

Each criterion is its own judge — composite criteria score poorly because the model averages disagreements in its head. Use a 1–5 scale and a single, sharp question per criterion:

| Metric | Judge criterion | Primary detector for |
|---|---|---|
| **Faithfulness** | "Does every factual claim in the answer appear in the retrieved chunks?" | **hallucination** — this is the headline metric |
| **Answer relevance** | "Does the answer directly address what was asked?" | off-topic / hedging answers |
| **Completeness** | "Does the answer use all key information from the retrieved context?" | retrieved-but-ignored chunks |
| **Grounding** | "Does the answer reference specific parts of the retrieved documents?" | citation / traceability failures |

Faithfulness is the headline number. A pipeline with Faithfulness < 4.0/5 is shipping hallucinations regardless of how good the other three are.

### What not to do

- **No BLEU / ROUGE.** They measure surface overlap, not factual support. Open-ended RAG answers can be 100% correct with low ROUGE, or 100% hallucinated with high ROUGE.
- **No combined scores.** State each metric separately.
- **No averaging away the bottom decile.** The 10% worst queries are where production fires come from — surface them in the per-query table.
- **No training-distribution queries only.** Hold out at least some queries that demand the retrieved chunks (the model can't answer them from training).

### Failure pattern → fix

A scoring profile maps to a specific failure mode. Always name the pattern and the fix:

| Profile | Failure pattern | Fix |
|---|---|---|
| Low Recall@K | retrieval miss | improve embedding model (local adapter: `nomic-embed-text`, Apache-2.0, 8192-ctx, top-MTEB, `ollama pull nomic-embed-text`), chunking strategy, query expansion, hybrid (BM25 + vector) search |
| High retrieval, low Faithfulness | context poisoning / lazy synthesis | strengthen grounding instruction: *"Answer ONLY using the information in the retrieved context. If not in the context, say so."* |
| High retrieval, low Completeness | generator ignores most of the context | force synthesis: *"Synthesize ALL key points from the retrieved context in your answer."* |
| High Faithfulness, low Answer Relevance | grounded to the wrong chunks | retrieval is technically returning *some* relevant doc but burying the best one — re-rank, or raise K |
| All metrics suspiciously high on in-distribution queries | model is using parametric knowledge, retrieval is a no-op | re-test with out-of-training queries; add a grounding verification step |
| High variance, low mean | distribution shift across query types | segment the per-query table by query type and re-diagnose per segment |

### Ship thresholds (defaults — overridable)

| Metric | Default ship threshold | Why |
|---|---|---|
| Recall@K (K=5) | ≥ 0.80 | below this, generation can't possibly be grounded |
| Faithfulness | ≥ 4.0 / 5 | hallucination headline; below 4.0 means shipping false claims |
| Answer relevance | ≥ 4.0 / 5 | below 4.0 means answers don't address the question |
| Completeness | ≥ 3.5 / 5 | slightly looser — partial answers are tolerable; missing-info is not |

The user can override these in `ship_thresholds`. Always print the threshold used next to the score.

---

## Output format

Always deliver all 8 sections, in this order. Never deliver an outline in place of the full report.

```
## RAG EVALUATION REPORT — [pipeline_name]

### 1. BRIEF
Pipeline · Queries evaluated · K · Gold labels present? · Ship thresholds used

### 2. RETRIEVAL SCORES
Recall@K · Precision@K · MRR · Context relevance (each with threshold + pass/fail)

### 3. GENERATION SCORES
Faithfulness · Answer relevance · Completeness · Grounding (each with threshold + pass/fail)
Faithfulness called out as the primary hallucination metric.

### 4. PER-QUERY TABLE
Row per query: id · retrieval scores · generation scores · failure flag · 1-line note.
Sorted worst-first. Bottom 5 queries highlighted.

### 5. FAILURE DIAGNOSIS
Matched failure pattern(s) from the registered table, with the specific fix named.

### 6. VERDICT
SHIP / FIX RETRIEVAL / FIX GENERATION / FIX BOTH — with one-line rationale.

### 7. FIX PLAN
Ordered, concrete steps. Retrieval fixes before generation fixes (Iron Law: don't tune generation on broken retrieval).

### 8. QUALITY CHECK
The checklist, each line ticked or fixed.
```

---

## Worked example

**Input:** *"evaluate this RAG pipeline — I have 50 queries with the chunks it retrieved and the answers it produced; tell me if it's ready to ship"* — pipeline_name: "support-bot-v3", k: 5, gold labels: yes, ship_thresholds: defaults.

### 1. BRIEF
Pipeline: **support-bot-v3** · Queries evaluated: **50** · K: **5** · Gold labels: **present** · Ship thresholds: Recall@5 ≥ 0.80 · Faithfulness ≥ 4.0 · Relevance ≥ 4.0 · Completeness ≥ 3.5

### 2. RETRIEVAL SCORES

| Metric | Score | Threshold | Pass? |
|---|---|---|---|
| Recall@5 | **0.86** | ≥ 0.80 | PASS |
| Precision@5 | 0.42 | — | (informational) |
| MRR | 0.71 | — | (informational) |
| Context relevance (LLM, 1–5) | 4.1 | ≥ 4.0 | PASS |

Retrieval is healthy. The first relevant doc lands in the top 2 most of the time; the 0.42 precision is normal at K=5 for a typical support corpus.

### 3. GENERATION SCORES

| Metric | Score (1–5) | Threshold | Pass? |
|---|---|---|---|
| **Faithfulness** *(primary hallucination metric)* | **3.6** | ≥ 4.0 | **FAIL** |
| Answer relevance | 4.4 | ≥ 4.0 | PASS |
| Completeness | 3.8 | ≥ 3.5 | PASS |
| Grounding | 3.2 | — | (informational — low) |

Faithfulness is below the ship threshold. Answers are addressing the right question (Relevance 4.4) but introducing claims that aren't in the retrieved chunks. Grounding is also low — answers rarely cite their source.

### 4. PER-QUERY TABLE (bottom 10 of 50, sorted worst-first)

| # | Query (truncated) | Rec@5 | Faith | Rel | Comp | Ground | Flag | Note |
|---|---|---|---|---|---|---|---|---|
| 17 | "what's the refund window for enterprise" | 1.0 | 1 | 5 | 3 | 1 | HALLUCINATION | answered "60 days"; retrieved chunks only say "30 days" |
| 04 | "is SSO included on the team plan" | 1.0 | 2 | 5 | 4 | 2 | HALLUCINATION | invented "SAML and OAuth"; chunks say only "SAML" |
| 31 | "how do I export billing history" | 1.0 | 2 | 4 | 3 | 1 | HALLUCINATION | invented a CSV endpoint not in the docs |
| 22 | "what regions are supported" | 1.0 | 3 | 5 | 3 | 2 | PARTIAL HALLUCINATION | added "ap-south-1" not in chunks |
| 09 | "can I delete a user via API" | 0.6 | 3 | 4 | 3 | 3 | MIXED | one wrong endpoint name; rest correct |
| 41 | "rate limits on the free plan" | 1.0 | 3 | 5 | 3 | 3 | PARTIAL HALLUCINATION | invented "100 req/min" (chunks say "60") |
| 02 | "do you have a SOC 2 report" | 1.0 | 4 | 5 | 4 | 4 | OK | clean answer |
| 13 | "what's the SLA" | 0.4 | 3 | 4 | 2 | 3 | RETRIEVAL MISS | top-5 missed the actual SLA page |
| 28 | "Kubernetes integration steps" | 0.4 | 4 | 4 | 3 | 4 | RETRIEVAL MISS | retrieved docs were on Docker, not k8s |
| 47 | "data residency in EU" | 0.6 | 4 | 4 | 3 | 4 | RETRIEVAL MISS | partial — only 3/5 relevant chunks |

Bottom 5 are hallucination failures, not retrieval failures. The retrieval misses (#13, #28, #47) are a secondary concern.

### 5. FAILURE DIAGNOSIS

Matched pattern: **High retrieval, low Faithfulness → context poisoning / lazy synthesis.**

Retrieved chunks are good (Recall@5 = 0.86, context relevance = 4.1) but the generator is adding plausible-sounding details not in the retrieved text. The "60 days" and "ap-south-1" inventions in the per-query table are the smoking gun — these are not retrieval failures, they are the generator's training data leaking through.

Secondary pattern: **low Grounding (3.2)** — answers do not cite their source, so users can't catch hallucinations themselves.

### 6. VERDICT

**FIX GENERATION.** Retrieval is ship-ready. Generation is shipping hallucinations 14% of the time (7 of 50 queries flagged) and is below the Faithfulness ship threshold (3.6 < 4.0). Do not ship support-bot-v3 in its current state.

### 7. FIX PLAN

Ordered — do not skip:

1. **Strengthen the grounding instruction in the generation prompt** (highest leverage). Append exactly: *"Answer ONLY using the information in the retrieved context. If the answer is not in the context, say 'I don't have that information in my sources' instead of guessing. Quote the relevant snippet inline."* Re-run the eval.
2. **Add inline citations.** Require the answer format to be `[claim] (source: chunk_id)`. This raises Grounding directly and makes the remaining hallucinations catchable.
3. **Re-test specifically on the 7 hallucinated queries** before re-running the full 50. If 5+ now pass, full re-run; if not, the prompt change wasn't enough and a stricter decoding (lower temperature, or constrained generation) is the next move.
4. **Then, in a second pass, address the 3 retrieval misses** (#13, #28, #47). Likely fixes: hybrid BM25 + vector (the SLA and k8s pages are technical and benefit from keyword match), or raise K from 5 to 8 and re-rank.
5. **Re-evaluate against the same 50 queries** (regression set) plus 20 fresh queries to confirm gains hold out-of-sample. Ship only when Faithfulness ≥ 4.0 *and* the bottom-decile note column shows no HALLUCINATION flags.

### 8. QUALITY CHECK
- All 4 generation metrics scored independently ✅
- Retrieval and generation scored as separate columns, no combined number ✅
- Bottom-decile queries surfaced with per-query notes ✅
- Failure pattern matched to a registered diagnosis ✅
- Verdict points at the specific half (retrieval / generation / both) ✅
- Fix plan is ordered and concrete (named prompt edit, not "improve the prompt") ✅
- Faithfulness called out as the headline metric ✅
- Ship thresholds printed next to scores ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full report | Skill stopped at the scoring pass | Step 7 forbids shipping an outline — always produce all 8 sections fully written |
| Single overall score reported | Combined retrieval + generation into one number | Iron Law — always two columns minimum, never average them |
| Generation tuned on broken retrieval | Skipped the "Recall@K ≥ 0.80 first" gate | Verdict section: FIX RETRIEVAL must precede FIX GENERATION in the fix plan |
| Evaluated retrieval only | Stopped after Recall@K | Always run all 4 generation metrics, even if retrieval is perfect |
| Used BLEU / ROUGE | Wrong metric for open-ended generation | LLM judges only; surface-overlap metrics are banned |
| Composite "quality" judge | One judge scored "is this good" | Split into Faithfulness / Relevance / Completeness / Grounding — one criterion per judge |
| Bottom-decile hidden by mean | Reported only averages | Per-query table sorted worst-first, bottom 5 highlighted |
| Vague fix plan ("improve the prompt") | Diagnosis didn't match a registered pattern | Name the failure pattern from the table and quote the literal prompt edit |
| Eval looks great, prod hallucinates | Test set drawn from training distribution | Require some out-of-training queries; flag if all queries answerable from parametric knowledge |
| Pipeline updated, eval re-run, scores moved — but on a new query set | Regression set changed underneath the comparison | Hold the regression set fixed; only *add* new queries, never swap |

---

## Quality check

- All 8 output sections present and fully written
- Retrieval and generation reported as separate sections, never a combined score
- Every metric printed next to its ship threshold and a PASS/FAIL flag
- Faithfulness explicitly labeled as the primary hallucination metric
- Per-query table includes the bottom-decile queries with per-row notes (no averages-only output)
- Failure diagnosis matches one of the registered patterns and names the specific fix
- Verdict is one of {SHIP, FIX RETRIEVAL, FIX GENERATION, FIX BOTH} with a one-line rationale
- Fix plan is ordered and concrete (literal prompt edits, named retrieval changes — not "improve X")
- If gold labels were absent, Recall@K is not invented — context relevance is used and the report states this

---

## Integration

**Standalone** — produces a complete eval report alone from the queries + retrieved chunks + generated answers payload. Optionally:
- Fed by: `judge-prompt-writer` (for the 4 single-criterion judges if the user wants to externalize judging) and `llm-eval-pipeline` (for running the eval loop across many model versions).
- Feeds into: `chain-registrar` (eval-gate signal for shipping a new RAG version), human review of the PER-QUERY TABLE, and any release-gate that consumes the VERDICT field.
