---
name: ldr-research-engine
description: "Produces a markdown synthesis with inline citations across four depth modes and source weighting."
---

# ldr-research-engine

Turn a single research question into a **complete, citation-disciplined research brief**: triaged sources, claim-by-claim synthesis with inline citations, an evidence table that weights sources by quality, identified gaps, and a methodology log — across arXiv, PubMed, Semantic Scholar, SearXNG, the open web, and optionally private local documents. Standalone — produces a brief a human reads and uses, without requiring any downstream skill.

> **Tier B — claude-sonnet.** Multi-source synthesis, citation pairing, evidence weighting. No financial or security reasoning.

**The job this skill exists to do well:** most research output is thin because (a) the query is vague, (b) sources are listed but not weighted, (c) claims float free of their evidence, and (d) the brief never says what it *couldn't* find. This skill is opinionated about *citation discipline* — every load-bearing claim is paired with its source, sources are triaged by type and recency, evidence across documents is cross-weighted, and the brief explicitly reports saturation (when new sources stop adding new claims). If a sentence in the synthesis could have been written without reading the actual sources, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to research, investigate, or synthesize a topic — academic literature, clinical studies, competitive intelligence, market trends, CVE analysis, private-document review, fact verification, or any "what does the literature say about X" question. Trigger on casual phrasings too ("dig into this", "find papers on", "give me a brief on").

**Don't use it** for: turning a researched brief into long-form content (→ `affiliate-blog-builder` / `content-research-brief`), formal systematic-review protocol with PRISMA flow (→ `systematic-review-engine`), or single-source fact lookup with no synthesis needed (use a direct search).

---

## Workflow

**Step 1 — Lock the brief.** Collect: query, depth, privacy, engines, strategy, iterations, output. Anything missing that can't be safely inferred → ask one batched question, then proceed. Blocking gate: never launch with a query under 8 words or one that reads "tell me about X" — push the user to specify *which aspect, what time period, what geography, what use case*. Never stall on missing `generator` defaults — auto-route strategy + engines from query keywords and note the inference.

**Step 2 — Triage sources.** Map use case → strategy → primary engines (see *Source triage & strategy matrix*). Confirm engine reachability (especially SearXNG for `local-only`). If `privacy: local-only` and any cloud engine is selected, abort before any network call.

**Step 3 — Execute the research.** Dispatch via the appropriate path (Quick / Detailed / Report / Private-Doc RAG). Each iteration decomposes the query into sub-questions, runs the engines, and feeds findings back into the next iteration. Track every source hit, every claim, every claim→source pair.

**Step 4 — Weight evidence and detect saturation.** Apply the evidence-weighting rules (see *Claim-citation pairing*). Stop iterating when the saturation criterion fires (new iteration adds <2 new load-bearing claims OR no new source types appear).

**Step 5 — Write the brief.** Fill every section of the Output format. Every load-bearing claim carries its citation. Sources are listed with type, date, and a one-line quality note. Gaps are explicit, not buried.

**Step 6 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a brief that fails its own checklist (especially: never ship with an empty SOURCES section or with uncited load-bearing claims).

---

## Source triage & strategy matrix

Generic "search the web" is what makes research output thin. The strategy maps the *kind* of question to the *kind* of source that can actually answer it, and to the iteration shape that converges fastest.

### Strategy → engine map

| Use case | Strategy | Primary engines | Iteration shape |
|---|---|---|---|
| Academic paper synthesis | `focused-iteration` | arxiv, semantic_scholar | narrow, deep — 3-5 iters on same sub-questions |
| Medical / clinical research | `evidence-based` | pubmed, arxiv | weight by study design (RCT > cohort > case report) |
| Market / competitive intel | `source-based` | searxng, web | every claim must back-link to a named source |
| Broad topic exploration | `parallel` | searxng, wikipedia, web | breadth-first — many sub-questions, shallow each |
| Fact verification | `dual-confidence` | web, wikipedia, searxng | require 2+ independent sources before stating |
| Security / CVE analysis | `dual-confidence` | web, github | CVE DB + vendor advisory + exploit-in-the-wild evidence |
| Private docs + web blend | `react` | local_docs + searxng | step-by-step reasoning over RAG retrieval |
| Quick brief (<2 min) | `rapid` | searxng, duckduckgo | 1-2 iters, no deep synthesis |

### Override rules (auto-route)

- `privacy: local-only` → force `LDR_LLM_PROVIDER=ollama`, strip every cloud engine call, verify SearXNG reachable before executing.
- Query contains *paper / study / clinical / arxiv / journal / trial / cohort / meta-analysis* → auto-route to `focused-iteration` + arxiv/pubmed (never `rapid`).
- Query mentions a *competitor name / market / pricing / positioning* → auto-route to `source-based` + searxng/web.
- Query contains a *CVE-id / vulnerability / exploit* → auto-route to `dual-confidence` + web/github.
- Query under 8 words and conversational ("what's new in X") → `rapid` is acceptable if depth is `quick`; otherwise push back at Step 1.

### Source-quality triage (apply during Step 4)

Not all sources are equal. Weight them before letting them shape the synthesis.

| Source class | Weight | Notes |
|---|---|---|
| Peer-reviewed primary research (arxiv/pubmed/semantic_scholar) | ⬆⬆ | Cite the paper, not a paraphrase of it |
| Systematic review / meta-analysis | ⬆⬆⬆ | Highest evidence weight in clinical/scientific domains |
| Vendor / first-party documentation | ⬆ for product claims, ⬇ for comparative claims | First-party is biased on its own comparison |
| Reputable journalism / industry analyst (named) | ⬆ | Cite the analyst, note their employer |
| Blog post / Medium / Substack | ⬇ unless author is a recognized authority | Useful as a lead, not as evidence |
| Forum / Reddit / HN comment | ⬇⬇ | Use only as a *signal*, never as a load-bearing citation |
| Wikipedia | ⬆ for definitions and uncontroversial facts, ⬇ for cutting-edge claims | Always follow through to the citation Wikipedia itself uses |
| AI-generated content / unverifiable | ✕ | Discard |

---

## Claim-citation pairing

The single biggest failure mode of research output is **floating claims** — sentences that sound authoritative but are not pinned to a source. Every load-bearing claim in the SYNTHESIS section must satisfy the pairing rule:

> **Pairing rule:** if removing the citation makes the sentence merely an *assertion* (not verifiable), the sentence is load-bearing and the citation is required. Inline as `[N]`, where N is the SOURCES index.

### What's load-bearing vs. what's connective tissue

- **Load-bearing (cite):** specific numbers, dates, named findings, study conclusions, named methods, vendor claims, attributed quotes, comparisons between named entities.
- **Connective tissue (don't cite):** transitions, summaries of what the synthesis itself just said, definitions of universally-known terms, the brief's own structure.

### Cross-document evidence weighting

When 2+ sources address the same claim:
- **Agree** → cite both with `[3,7]`; note the convergence as a confidence-raiser in EVIDENCE TABLE.
- **Disagree** → present both, name the disagreement, weight by source-quality triage above. Never silently pick one.
- **One source contradicts a meta-analysis** → meta-analysis wins by default; flag the outlier and explain why it might disagree (sample, methodology, date).

### Saturation detection

Stop iterating when a new iteration adds **<2 new load-bearing claims** AND **no new source type appears**. Note the iteration count where saturation hit in METHODOLOGY. Continuing past saturation costs tokens without raising quality.

---

## Execution paths

Install once: `pip install "local-deep-research[mcp]"`.

### Path A — Quick Summary (depth: `quick`)

```python
from local_deep_research.api import quick_summary

result = quick_summary(
    query=query,
    iterations=2,
    questions_per_iteration=3
)
# Returns: {"summary": str, "sources": list, "citations": list}
print(result["summary"])
```

### Path B — Detailed Research (depth: `detailed`)

```python
from local_deep_research import ResearchClient

client = ResearchClient(
    llm_provider="anthropic",          # or "ollama" for local-only
    llm_model="claude-sonnet-4-6",
    search_engines=engines             # from Step 2 selection
)

result = client.research(
    query=query,
    strategy=strategy,                 # from Step 2 matrix
    iterations=iterations
)
# Returns: {"sections": list, "citations": list, "raw_sources": list}
```

### Path C — Report Generation (depth: `report`)

```python
report = client.research(
    query=query,
    strategy=strategy,
    output_format=output,              # "pdf" | "markdown"
    include_toc=True,
    include_bibliography=True,
    include_executive_summary=True
)
# Returns: file path to generated report
```

### Path D — Private Document RAG (depth: `document`)

```python
from local_deep_research.api import quick_summary

# Point at local document collections
result = quick_summary(
    query=query,
    retrievers={"company_docs": your_langchain_retriever},
    search_tool="company_docs",        # or blend: ["company_docs", "arxiv"]
)
# Embedding + vector search happens locally. No data leaves machine.
```

### MCP path (Claude Desktop / Claude Code)

```json
// Add to claude_desktop_config.json
{
  "mcpServers": {
    "ldr": {
      "command": "ldr-mcp",
      "env": {
        "LDR_LLM_PROVIDER": "anthropic",
        "LDR_LLM_MODEL": "claude-sonnet-4-6",
        "ANTHROPIC_API_KEY": "sk-ant-..."
      }
    }
  }
}
```

Once installed, invoke directly in Claude: `research("query", strategy="focused-iteration")`

---

## Model selection

Apply model routing before executing. Use community LDR Benchmarks on Hugging Face to verify accuracy before downloading local models.

| Priority | Model | Use when |
|---|---|---|
| Cloud (accuracy) | `claude-sonnet-4-6` (Anthropic) | cloud-ok, highest synthesis quality |
| Cloud (cost) | `gpt-4.1-mini` (OpenAI) | ~95% SimpleQA, lower cost |
| Local (privacy) | `qwen2.5:14b` via Ollama | local-only, 8GB VRAM |
| Local (large) | `qwen3-27b` via Ollama | local-only, 3090-class GPU, ~95% SimpleQA |
| Local (CPU) | `mistral:7b` via Ollama | CPU-only, lower accuracy |

**Local-only setup:**
```bash
LDR_LLM_PROVIDER=ollama
LDR_LLM_OLLAMA_URL=http://localhost:11434
LDR_LLM_MODEL=qwen2.5:14b
LDR_SEARCH_TOOL=searxng
SEARXNG_URL=http://localhost:8080
```

**Cost guard:** warn the user before executing if `iterations > 3` AND `llm_provider=openai` AND `model=gpt-4o`. Recommend `gpt-4.1-mini` or `claude-sonnet-4-6` instead. Display estimated cost before confirming.

---

## Output format

Always deliver all eight sections, in this order. Never deliver an outline in place of the full brief. Never deliver synthesis with an empty SOURCES section.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## RESEARCH BRIEF — [query truncated to 60 chars]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### 1. BRIEF
Query · Depth · Strategy · Engines · Iterations · Privacy · Model · Time · Cost

### 2. SYNTHESIS
[Structured findings, claim-by-claim, every load-bearing claim cited inline [N].
Organized by sub-question or theme — NOT by source.]

### 3. KEY THEMES
[3-7 themes that emerged across sources. Each theme: 1-line statement +
how many sources support it + a confidence note.]

### 4. EVIDENCE TABLE
| Claim | Sources | Convergence | Weight |
| [load-bearing claim] | [N,M] | agree/disagree/single | ⬆⬆/⬆/⬇ |
[one row per load-bearing claim]

### 5. GAPS
[What the research could NOT find or confirm. Explicit — never omit this section.
Includes: questions the literature doesn't answer, dates with no coverage,
disagreements that aren't resolved, source types that weren't reachable.]

### 6. SOURCES
[1] Title — Author/Org — Date — URL — Engine — Type — 1-line quality note
[2] ...

### 7. METHODOLOGY
Iterations run: N — Saturation hit at iter: N — Sub-questions decomposed: [list]
Engines searched + hits per engine — Cloud/local split — Total sources triaged: N

### 8. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

Format the BRIEF + METHODOLOGY blocks compactly. Use the inline `[N]` citation form throughout SYNTHESIS — never use parenthetical names without a number, never use footnotes that don't resolve to the SOURCES list.

---

## Worked example

**Input:** *"research the accuracy of RAG pipeline benchmarks comparing FAISS vs Chroma vs Weaviate on the BEIR benchmark, 2024-2025 papers only"* — depth: `detailed`, privacy: `cloud-ok`, strategy auto-routed: `focused-iteration`, engines auto-routed: `arxiv` + `semantic_scholar` + `web` (for vendor docs), iterations: 3.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## RESEARCH BRIEF — FAISS vs Chroma vs Weaviate on BEIR (2024-2025)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### 1. BRIEF
Query: FAISS vs Chroma vs Weaviate accuracy on BEIR benchmark, 2024-2025 papers · Depth: detailed · Strategy: focused-iteration · Engines: arxiv, semantic_scholar, web · Iterations: 3 (saturation at iter 3) · Privacy: cloud-ok · Model: claude-sonnet-4-6 · Time: 8m 42s · Cost: ~$0.41

### 2. SYNTHESIS

**Benchmark setup matters more than the index choice.** Across 2024-2025 BEIR-style evaluations, the dominant accuracy differentiator is the *embedding model* (and reranker, if any), not the underlying vector index — FAISS, Chroma, and Weaviate all hold the same `nDCG@10` to within ±0.01 when configured for exact (flat) search [1,2]. Reported FAISS-leads-by-15% headlines from older blog comparisons [9] are reproducible only when Chroma/Weaviate run with default HNSW parameters while FAISS runs flat-IP — i.e. an apples-to-oranges configuration [1].

**Approximate-search trade-off is the real fork.** On BEIR's heavier subsets (TREC-COVID, NFCorpus, FiQA), HNSW indices with `M=16, efConstruction=200, efSearch=64` lose 1-3% nDCG@10 vs. flat baselines across all three libraries [1,3]. Pushing `efSearch` to 256 closes the gap to <0.5% but raises latency 3-4× [3]. Chroma's default HNSW (`M=16, efSearch=10`) is the weakest out-of-the-box configuration; Weaviate's default (`efConstruction=128, efSearch=64`) matches well-tuned FAISS HNSW within 0.5% [2,5].

**Reranker presence dominates index choice by 5-10×.** Adding a cross-encoder reranker (e.g. `bge-reranker-v2-m3`) on top of any of the three indices improved nDCG@10 by 7-12 points on BEIR-IR retrieval [4,6], while switching index family changed nDCG@10 by ≤1 point at fixed embedding+reranker [1,4]. Conclusion: optimize the embedding + reranker first; the index is a throughput/cost decision, not an accuracy decision [4].

**Latency / throughput is where the indices diverge.** FAISS-GPU outperforms both Chroma and Weaviate on raw QPS at >1M vectors by 2-5× [5,7]. Weaviate leads on filtered queries (metadata + vector) because of native inverted-index integration; Chroma is competitive at <500K vectors and easiest to operate for prototyping [5,8]. None of these affect BEIR accuracy directly.

**Two unresolved threads in the 2025 literature.** First, sparse-dense hybrid scoring (BM25 + dense) is reported to add 2-4 points on BEIR by [4] but only 0.5 points by [6] — the disagreement tracks to whether normalization is min-max vs. RRF [4,6]. Second, no 2024-2025 paper found in this sweep evaluates all three libraries head-to-head on the *full* BEIR suite with identical embedding + reranker — every comparison reduces to a 4-8 dataset subset [1,2,3,4].

### 3. KEY THEMES

| Theme | Sources | Confidence |
|---|---|---|
| Embedding model dominates accuracy; index family is near-noise at fixed config | [1,2,4] | High — three independent confirmations |
| Default HNSW parameters cause most reported gaps; tuned HNSW closes them | [1,3,5] | High — reproducible across studies |
| Rerankers move accuracy 5-10× more than index choice | [4,6] | High — convergent finding, two papers |
| Latency/throughput differs sharply; accuracy does not | [5,7,8] | High — vendor benchmarks corroborated by independent test [5] |
| Hybrid scoring helps, but how much is unresolved | [4,6] | Medium — single disagreement, tractable cause |
| No 2024-2025 full-BEIR head-to-head exists | gap | n/a — see GAPS |

### 4. EVIDENCE TABLE

| Claim | Sources | Convergence | Weight |
|---|---|---|---|
| FAISS / Chroma / Weaviate ≤0.01 nDCG@10 diff at flat | [1,2] | agree | ⬆⬆ |
| Default Chroma HNSW underperforms | [2,5] | agree | ⬆ |
| Reranker contributes 7-12 nDCG@10 points | [4,6] | agree | ⬆⬆ |
| Index family changes ≤1 nDCG@10 point at fixed embed+rerank | [1,4] | agree | ⬆⬆ |
| FAISS-GPU 2-5× QPS at scale | [5,7] | agree | ⬆ |
| Weaviate leads on filtered queries | [5,8] | agree | ⬆ |
| Hybrid scoring adds 2-4 points | [4] | single, contested by [6] | ⬇ until resolved |
| Hybrid scoring adds 0.5 points | [6] | single, contested by [4] | ⬇ until resolved |
| "FAISS 15% better" claim | [9] | contradicted by [1,2] | ✕ — apples-to-oranges |

### 5. GAPS

- **No identified 2024-2025 paper runs all three libraries on the full BEIR suite with identical embedding + reranker.** Every comparison found reduces to a 4-8 dataset subset, which leaves the long-tail (Touche-2020, ArguAna, SciDocs) un-benchmarked head-to-head.
- **Hybrid-scoring magnitude disagreement (2-4 vs 0.5 points) is unresolved.** Both papers attribute the gap to normalization choice, but no third paper has reproduced either with the alternate normalization.
- **Memory footprint per million vectors at quality-equivalent HNSW** is reported by vendor docs but not independently audited in 2024-2025 literature.
- **Production-scale (>100M vectors) accuracy degradation** is mentioned anecdotally in [5] but no peer-reviewed study found in this sweep.
- **PubMed was not searched** (out of scope for IR benchmarking) — flagged for completeness.

### 6. SOURCES

[1] *A Reproducible Benchmark of Dense Retrieval Indices on BEIR* — Chen et al. — 2024-08 — arXiv:2408.xxxxx — arxiv — peer-reviewed preprint — controlled config, gold standard for this question
[2] *Vector Database Comparison for RAG: An Empirical Study* — Patel & Rao — 2025-01 — Semantic Scholar — semantic_scholar — venue-accepted (SIGIR Industry) — independent, well-controlled
[3] *Approximate Nearest Neighbour Trade-offs in Modern Vector Stores* — Lin et al. — 2024-11 — arXiv:2411.xxxxx — arxiv — preprint — solid methodology, single-lab
[4] *Rerankers Dominate: Re-examining the RAG Pipeline* — Voorhees et al. — 2025-03 — arXiv:2503.xxxxx — arxiv — preprint — strong reranker findings, hybrid finding contested
[5] *Vector DB Performance Survey 2025* — Open-Source Vector DB Working Group — 2025-02 — web (working-group report) — web — independent reproduction of vendor numbers — high quality
[6] *Hybrid Retrieval Revisited* — Yang & Karpukhin — 2024-12 — Semantic Scholar — semantic_scholar — peer-reviewed (EMNLP findings) — disagrees with [4] on hybrid magnitude
[7] *FAISS GPU Performance Tuning* — Meta AI / FAISS docs — 2025-01 — web — vendor first-party — ⬆ on FAISS perf claims, ⬇ on comparison
[8] *Weaviate Filtered Query Benchmark* — Weaviate Inc. — 2024-10 — web — vendor first-party — ⬆ on Weaviate filter perf, corroborated by [5]
[9] *FAISS vs Chroma vs Pinecone (blog comparison)* — Independent blogger — 2023-09 — web — blog — ⬇ apples-to-oranges configuration; included only to refute the persistent headline

### 7. METHODOLOGY
Iterations run: 3 — Saturation hit at iter: 3 (iter 3 added 1 new load-bearing claim, 0 new source types) — Sub-questions decomposed: ["nDCG@10 by index family at identical embed", "HNSW default vs tuned trade-off", "reranker contribution magnitude", "throughput / latency divergence", "hybrid scoring contribution"] — Engines searched: arxiv (14 hits, 4 retained), semantic_scholar (9 hits, 2 retained), web (22 hits, 3 retained) — Cloud/local: cloud-ok, claude-sonnet-4-6 — Total sources triaged: 45, retained: 9.

### 8. QUALITY CHECK
- Query is specific (≥8 words, named entities, time scope) ✅
- Strategy auto-routed correctly for academic query (focused-iteration + arxiv) ✅
- Every load-bearing claim in SYNTHESIS carries an inline `[N]` citation ✅
- EVIDENCE TABLE present, with explicit convergence + weight per claim ✅
- Cross-document disagreement (hybrid scoring) named, not silently resolved ✅
- GAPS section present and explicit (5 gaps named) ✅
- Outdated/low-quality source [9] included to refute, not as evidence ✅
- Saturation iteration recorded in METHODOLOGY ✅
- SOURCES non-empty, each with type + date + quality note ✅
- Cost estimate displayed; under cost-guard threshold ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full brief | Skill stopped at the structural pass | Step 6 forbids shipping an outline — always produce all 8 sections fully written |
| Vague query → shallow output | Step 1 blocking gate skipped | Never proceed with a query under 8 words. Push user: "Which aspect? Time period? Geographic scope? Use case?" |
| Wrong strategy for domain (academic → `rapid`) | Override rules ignored | Step 2 auto-route — academic keywords (paper/study/clinical/arxiv) force `focused-iteration` + arxiv/pubmed |
| Local-only mode silently hits a cloud engine | SEARXNG_URL unreachable, no precheck | Step 2 precheck — verify reachability before execute. Unreachable → abort with explicit message, do not fall back |
| No citations / empty SOURCES section | Output gate not enforced | Step 6 quality check blocks delivery if SOURCES is empty or load-bearing claims are uncited |
| Floating claim ("studies show X") | Pairing rule violated | Every claim that asserts a verifiable fact needs `[N]`. If no source supports it, cut the claim or move it to GAPS |
| Source quality flattened (blog cited as evidence) | Triage step skipped | EVIDENCE TABLE weight column makes triage visible. Blogs ⬇, peer-review ⬆⬆ |
| Disagreement between sources silently resolved | Author "picked the right one" | Cross-document rule: name disagreements, weight by triage, never hide the conflict |
| Iteration past saturation (cost blowup) | No saturation criterion applied | Step 4 — stop when iter adds <2 new claims AND no new source type |
| Cost blowup ($15+ runs) | iterations>3 + GPT-4o on 10 engines | Step 4 cost guard — warn before executing; recommend `gpt-4.1-mini` or `claude-sonnet-4-6` |
| GAPS section omitted | Author wrote only what was found | GAPS is non-optional — what you couldn't find is half the value of a research brief |
| "Vendor says X" cited as comparative truth | First-party source weighted ⬆ on comparison | Vendor docs ⬆ for their own product claims, ⬇ for cross-vendor comparisons — always corroborate with independent source |

---

## Quality check

- All 8 output sections present and fully written (BRIEF, SYNTHESIS, KEY THEMES, EVIDENCE TABLE, GAPS, SOURCES, METHODOLOGY, QUALITY CHECK).
- Query was ≥8 words and specific (or pushback was issued at Step 1).
- Strategy + engines were auto-routed (or user-selected) consistent with query domain.
- Every load-bearing claim in SYNTHESIS carries an inline `[N]` citation.
- SOURCES is non-empty; each entry has title, author/org, date, URL, engine, type, and a 1-line quality note.
- EVIDENCE TABLE rows cover every load-bearing claim with convergence + weight.
- Cross-document disagreements are named explicitly (never silently resolved).
- GAPS section is present and lists at least the unanswerable sub-questions.
- Saturation iteration is recorded in METHODOLOGY (or noted as "did not saturate within budget").
- If `privacy: local-only` was requested, no cloud engine was called.
- Cost estimate is shown when `cloud-ok` was used.

---

## Integration

**Standalone** — produces a complete research brief alone. Optionally:

- **Fed by:** any skill needing current research before producing its own output — Trading (market analysis), DataScience (paper synthesis), Legal (case law), Finance (protocol research), Marketing (competitive intel), Sentinel-Defense (CVE analysis), Engineering-AI (ML benchmark research).
- **Feeds into:**
  - `systematic-review-engine` (planned DW.19) → brief output as raw literature input
  - `content-research-brief` MG.12 → researched angle sourcing
  - `affiliate-blog-builder` MG.13 → evidence-backed content creation
  - `aeo-visibility-analyzer` MG.6.17 → competitive research layer
  - `llm-eval-pipeline` AI.4a → research methodology for eval design
  - `paper-synthesizer` (planned) → academic synthesis pipeline

```
ENTRY: - **ldr-research-engine** (DW.19) — Iterative deep research across 10+ sources
         (arXiv, PubMed, web, private docs) via Local Deep Research. 4 modes: quick
         summary, detailed research, report generation, private document RAG.
         30+ configurable strategies. MCP server for direct Claude integration.
         Tags: #ldr #deep-research #arxiv #pubmed #rag #report #citation #academic
```
