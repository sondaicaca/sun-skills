---
name: judge-validator
description: "measure judge–human alignment on a calibration set and emit a structured PASS/FAIL verdict that downstream skills (prompt-writer, eval-pipeline, deployment gates)"
---

# judge-validator

**Single job:** measure judge–human alignment on a calibration set and emit a structured PASS/FAIL verdict that downstream skills (prompt-writer, eval-pipeline, deployment gates) can consume.

Sibling `judge-prompt-writer` writes the judge prompt; this skill validates the resulting decisions. Output is consumed by another skill or by a deployment gate — never delivered to a human as a copy-out report.

## Input

```yaml
validator_request:
  calibration_set: <path or list of {input, output, human_score, judge_score}>   # required
  score_range: [<int>, <int>]                                                    # default: [1, 5]
  min_per_level: <int>                                                           # default: 10
  qwk_threshold: <float>                                                         # default: 0.6
  bias_thresholds:
    length_correlation: <float>      # default: 0.3
    format_delta: <float>            # default: 0.5  (points)
    position_swap_rate: <float>      # default: 0.25 (fraction)
    self_similarity_delta: <float>   # default: 1.0  (points)
  bounded_time_seconds: <int>        # default: 60
  dry_run: <boolean>                 # default: false  — when true, validate set shape only, no scoring
```

## Default policy

When thresholds are omitted, the deployment bar is **QWK > 0.6 AND no bias detected on any of {length, format, position, self-similarity}**. Both conditions are required — a judge passing QWK alone can still skew fine-tuning rewards through systematic bias.

| Check | Statistic | Default threshold | Verdict on cross |
|---|---|---|---|
| Alignment | Cohen's QWK | > 0.6 | FAIL → ITERATE |
| Length bias | corr(word_count, judge − human) | r > 0.3 | bias detected |
| Format bias | avg(bullets) − avg(prose) | > 0.5 pts | bias detected |
| Position bias | A/B swap disagreement | > 25% | bias detected |
| Self-similarity | score drop when reference removed | > 1.0 pt | bias detected |

## Protocol

```
1. LOAD + VALIDATE SET
   read calibration_set
   assert: n_examples between 50 and 200
   assert: ≥ min_per_level examples per score level in score_range
   if assertion fails:
     return {status: SKIPPED, verdict: ITERATE, rubric_fix_hint: "calibration set incomplete: <reason>"}

2. IF dry_run:
   return {status: COMPLETE, dry_run: true, n_examples: <count>, verdict: null}

3. COMPUTE ALIGNMENT
   qwk      = cohen_kappa_score(human, judge, weights='quadratic')
   pearson  = pearsonr(human, judge)[0]
   spearman = spearmanr(human, judge)[0]
   build confusion_matrix(human, judge)

4. RUN BIAS CHECKS (all four, always — never short-circuit on QWK pass)
   a. length:    r = corr(word_count, judge - human);            detected = abs(r) > thresholds.length_correlation
   b. format:    d = mean(bullet_scores) - mean(prose_scores);   detected = abs(d) > thresholds.format_delta
   c. position:  swap 20 A/B pairs; rate = disagreement_count/20; detected = rate > thresholds.position_swap_rate
   d. self_sim:  if reference uses model's own outputs:
                   drop = score_with_ref - score_without_ref;    detected = drop > thresholds.self_similarity_delta
                 else: detected = false (N/A)

5. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     emit PARTIAL validator_result with checks completed so far

6. DECIDE VERDICT
   if qwk > qwk_threshold AND no bias detected:
     verdict = DEPLOY; rubric_fix_hint = null
   else:
     verdict = ITERATE
     rubric_fix_hint = single highest-impact fix (one-rule-at-a-time):
       - if qwk fails: name the worst row of confusion_matrix → "tighten rubric for human-score=<k>"
       - else if length bias: "add explicit length-independence clause to rubric"
       - else if format bias: "score on substance independent of formatting"
       - else if position bias: "randomize A/B order; require justification before label"
       - else if self_sim:    "remove model's own output from reference"

7. LOG
   append to learning-from-history: {timestamp, qwk, biases_detected, verdict}
   if verdict == ITERATE: surface to judge-prompt-writer with rubric_fix_hint

8. RETURN validator_result
```

## Output

```yaml
validator_result:
  qwk: 0.71
  pearson: 0.78
  spearman: 0.74
  n_examples: 120
  confusion_matrix:
    human_1: {judge_1: 8, judge_2: 4, judge_3: 0, judge_4: 0, judge_5: 0}
    human_5: {judge_1: 0, judge_2: 0, judge_3: 1, judge_4: 6, judge_5: 17}
  bias_checks:
    - {type: length,        detected: true,  statistic: 0.42}
    - {type: format,        detected: false, statistic: 0.18}
    - {type: position,      detected: false, statistic: 0.10}
    - {type: self_similar,  detected: false, statistic: 0.0}
  verdict: ITERATE
  rubric_fix_hint: "add explicit length-independence clause to rubric"
  duration_ms: 4180
  dry_run: false
  status: COMPLETE
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| judge-prompt-writer | after each rubric revision (auto-invoke before returning new prompt) | per revision |
| llm-eval-pipeline | pre-deployment gate (block on verdict ≠ DEPLOY) | per release |
| rag-evaluator | sanity check before scoring a large eval set | on demand |
| Manual user | `/route validate-judge` or "validate my evaluator" | on demand |

## Safety contract

- **Idempotent** — same calibration set + thresholds → same verdict. Stateless; reads inputs, writes a log line, returns a result.
- **Bounded** — default 60s total budget; exceeds → emits `PARTIAL` with checks completed so far, never hangs.
- **Dry-run** — `dry_run: true` validates set shape (size, per-level coverage) without running the judge.
- **Fail-closed** — incomplete calibration set → `SKIPPED` with verdict `ITERATE` and a specific reason. Never returns `DEPLOY` without all four bias checks completing.
- **Reversible** — read-only on the calibration data; the only side effect is an append to `learning-from-history`, which is itself rotated by `artifact-janitor`.
- **No short-circuit** — QWK pass does NOT skip bias checks. All four checks always run (within budget).

## Anti-patterns this skill protects against

- `qwk-only-deploy` — shipping a judge that passes QWK while carrying length/format/position/self-similarity bias.
- `synthetic-easy-calibration` — calibration sets that cluster on 3s and 4s and never test the tails; fail-closed on per-level coverage.
- `rubric-thrash` — changing multiple rubric rules at once and never converging; `rubric_fix_hint` returns exactly one fix at a time.
- `silent-pearson-substitution` — reporting Pearson when QWK fails; verdict is gated on QWK, not Pearson.
- `position-bias-blindness` — never swapping A/B order; the position check is mandatory.

## Why this skill exists

Direct evidence: judges that scored QWK > 0.6 still produced biased fine-tuning rewards in production because length and format bias went unchecked. Calibration "reports" written as freeform markdown were inconsistent across runs and could not be consumed by `judge-prompt-writer` or by a deployment gate. This skill replaces that report with a deterministic, structured verdict that downstream skills can branch on — and forces all four bias checks to run every time.
