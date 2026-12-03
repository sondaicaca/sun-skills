---
name: eval-runner
description: "one phase of the eval lifecycle (audit/error-analysis/synthetic/property) → findings"
---

# eval-runner

**Single job:** execute one defined phase of the LLM eval lifecycle (audit, error analysis, synthetic data, or RAG eval) over a supplied pipeline description, and return structured findings consumable by `llm-eval-suite`, `eval-scorer`, or downstream gates.

Executor for phases A, B, C, F. Phases D (write judge) and E (validate judge) live in `eval-scorer`. The top-level router is `llm-eval-suite`. This skill owns *only* the phase execution — it does not pick which phase to run; the caller declares it.

## Input

```yaml
eval_runner_request:
  task: audit | error-analysis | synthetic-data | rag-eval | property-based   # required — one phase only (property-based added v2.1.0)
  pipeline_description: <string>                              # required — current eval setup, RAG config, or sampled failures
  sample_size: <int>                                          # default 50 (error-analysis, rag-eval); 100 (synthetic-data)
  bounded_time_seconds: <int>                                 # default 90
  dry_run: <boolean>                                          # default false — preview without committing findings to history
```

## Phase definitions (deterministic per task)

When `task` is set, run exactly the checklist for that phase. No phase blending.

| Task | Checklist (executed in order) | Output category set |
|---|---|---|
| `audit` | metric-task alignment · contamination · evaluator bias · coverage · consistency · ceiling/floor · human-AI alignment · assertion-presence (coverage≠verification — flag assertion free test #110) | structural |
| `error-analysis` | sample failures (stratified) · cluster by symptom · trace root cause · prioritize freq x impact · verify model-vs-eval failure on random sample | failure-mode |
| `synthetic-data` | strategy = perturbation | template | counterfactual | distribution-coverage · realism check · label accuracy · diversity (pairwise sim) · contamination check | synthetic-case |
| `rag-eval` | retrieval: Recall@K, Precision@K, MRR, context relevance · generation: faithfulness (per-claim), answer relevance, completeness, citations | rag-metric |
| `property-based` (v2.1.0) | declare universally-quantified properties · generate inputs from a seed · check each property AND any metamorphic relation when no absolute oracle exists · on failure SHRINK to the minimal counterexample · persist the failing seed for deterministic replay | property-violation |

## Protocol

```
1. VALIDATE INPUT
   if task not in {audit, error-analysis, synthetic-data, rag-eval, property-based}:
     return SKIPPED with reason="unknown-task; route via llm-eval-suite"
   if pipeline_description empty:
     return SKIPPED with reason="missing-pipeline-description"

2. LOAD CHECKLIST
   look up checklist for request.task (see table above)
   no blending; no inferring an adjacent phase

3. FOR EACH check IN checklist
   a. extract relevant signal from pipeline_description
   b. classify:
        severity = BLOCKS_LAUNCH | DEGRADES_RESULTS | MONITORING_ONLY
        category = (per task — see table)
   c. record:
        {id, severity, category, evidence: <quoted from input>, fix: <one-line>}
   d. accumulate into findings[]

4. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     stop iteration; emit PARTIAL with findings collected so far

5. AGGREGATE
   counts.total = len(findings)
   counts.by_severity = {BLOCKS_LAUNCH: n, DEGRADES_RESULTS: n, MONITORING_ONLY: n}

6. LOG
   if not dry_run:
     append summary to learning-from-history
   if counts.by_severity.BLOCKS_LAUNCH > 0:
     surface to caller (informational; non-blocking — eval-suite decides next step)

7. RETURN eval_runner_result
```

## Output

```yaml
eval_runner_result:
  task: audit
  findings:
    - id: F-01
      severity: BLOCKS_LAUNCH
      category: structural
      evidence: "BLEU used for open-ended summarization task"
      fix: "switch to LLM-as-Judge via eval-scorer D"
    - id: F-02
      severity: DEGRADES_RESULTS
      category: structural
      evidence: "no held-out consistency check; judge variance unknown"
      fix: "run 20-example repeat batch; report variance"
  counts:
    total: 2
    by_severity:
      BLOCKS_LAUNCH: 1
      DEGRADES_RESULTS: 1
      MONITORING_ONLY: 0
  duration_ms: 1840
  dry_run: false
  status: COMPLETE
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| `llm-eval-suite` router | task ∈ {A, B, C, F} routed here | per eval request |
| `spec-driven-dev` Phase 6 | eval pipeline declared in spec | per spec run |
| `quality-gate-universal` | pre-deploy eval audit gate | per deploy gate |
| Manual user | `/route audit-eval` or "audit my eval pipeline" | on demand |

## Safety contract

- **Idempotent** — same `pipeline_description` + same `task` → same `findings` set; re-running is a safe no-op. Findings keyed by `id` are stable across runs.
- **Bounded** — default 90s per invocation; tunable via `bounded_time_seconds`. Budget exceeded → emits `PARTIAL` with collected findings, never hangs, never returns no-result.
- **Dry-run** — `dry_run: true` runs all checks and returns findings *without* writing to `learning-from-history`. Use for preview / what-if.
- **Fail-closed** — unknown task or missing input → returns `SKIPPED` with reason. Never guesses a phase, never silently runs a different phase than requested.
- **Reversible** — findings written to history are append-only with a `run_id`; rollback = remove rows by `run_id`. No mutation of caller artifacts.

## Anti-patterns this skill protects against

- `phase-blending` — running audit checks while the caller asked for error analysis (mis-attribution of findings to the wrong category)
- `unbounded-eval-audit` — checklists running forever on a large pipeline_description; bounded budget + PARTIAL status prevents this
- `silent-skip` — returning empty findings without an explicit `SKIPPED` reason makes upstream callers assume success
- `metric-task-mismatch-accepted` — audit phase always checks metric-task alignment; BLEU/ROUGE on open-ended tasks is auto-flagged BLOCKS_LAUNCH
- `judge-deployed-without-calibration` — surfaced by audit (evaluator bias check), but the *fix* routes to `eval-scorer` E; this skill never writes a judge

## Why this skill exists

Direct evidence: the LLM eval lifecycle has 6 distinct phases (A–F). When all 6 lived in one skill (`llm-eval-suite` v1), callers got phase blending and inconsistent output shapes — an "audit" request would sometimes return judge-prompt material. Splitting executor (this skill, phases A/B/C/F) from scorer (`eval-scorer`, phases D/E) and router (`llm-eval-suite`, dispatch only) gives each layer one job and one output contract. Tha
