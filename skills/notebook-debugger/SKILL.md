---
name: notebook-debugger
description: "Classifies ML failures into five types using 5-Whys trace and root-cause diagnosis."
---

# notebook-debugger

Diagnoses ML-specific failures — data drift, concept drift, training-serving skew, silent pipeline breakage, overfitting recurrence, feedback loops, and LLM hallucination spikes — using a 5-Whys trace adapted for the ML lifecycle.

## Activation Triggers

- Model performance drops in production without code changes
- User reports predictions that "used to be correct" but are now wrong
- Monitoring alerts fire on prediction bias, feature coverage, or accuracy threshold
- Silent failure suspected: pipeline runs without errors but outputs are stale or wrong
- Overfitting returns after a previously successful training run
- LLM/RAG pipeline starts hallucinating at higher rates
- `model-evaluator` returns FAIL on a model that previously PASSed

## Step-by-Step Instructions

**Step 1 — Classify the failure type.**
Before any diagnosis, identify which failure class is presenting. Ask: did the failure appear (A) immediately after a code/data change, (B) gradually over days/weeks, or (C) suddenly with no apparent cause?

| Pattern | Likely failure class |
|---|---|
| Immediate after deploy | Training-serving skew / code bug |
| Gradual degradation | Data drift or concept drift |
| Sudden with no code change | Silent pipeline failure (upstream data) |
| High variance in predictions | Feedback loop or feature leakage |
| LLM output quality drop | Prompt drift or context window misuse |

Route to the matching subskill below.

---

**Subskill A — Training-Serving Skew**
Triggers: model performs well in evaluation but degrades immediately in production.

1. Compare feature distributions between training logs and live inference logs:
```python
import pandas as pd
train_stats = pd.read_csv("train_features.csv").describe()
live_stats = pd.read_csv("live_features.csv").describe()
delta = (live_stats - train_stats).abs()
print(delta[delta > delta.quantile(0.9)])  # flag top 10% deviations
```
2. Confirm the same pipeline artifact is used at training and serving. If separate preprocessing code exists → that is the root cause. Fix: enforce shared `sklearn.Pipeline` (see DS.1 Step 4).
3. Check language/framework parity. Python training + Java serving with hand-translated logic = guaranteed skew. Fix: export model via ONNX or serve the Python pipeline directly.

---

**Subskill B — Data Drift / Concept Drift**
Triggers: gradual degradation over days or weeks.

1. Run Kolmogorov-Smirnov test on each input feature comparing current vs. training baseline:
```python
from scipy.stats import ks_2samp
for col in feature_cols:
    stat, p = ks_2samp(train_df[col].dropna(), live_df[col].dropna())
    if p < 0.05:
        print(f"DRIFT DETECTED: {col} | KS stat: {stat:.3f}")
```
2. Check prediction bias: compare predicted label distribution vs. observed label distribution. If they diverge by >5% → concept drift.
3. Identify drift type:
   - **Data drift only** (input distribution changed, relationship stable) → retrain with fresh data using same model architecture.
   - **Concept drift** (relationship between features and target changed) → retrain AND revisit feature set. Old features may no longer be predictive.
4. Trigger retraining: event-driven if drift detected mid-cycle, scheduled if domain is stable.

---

**Subskill C — Silent Pipeline Failure**
Triggers: pipeline runs without errors, no alerts, but predictions are stale or wrong.

1. Check feature coverage: count non-null values per feature. If a column that was 95% populated drops to 60% → upstream table stopped updating.
```python
coverage = live_df.notnull().mean()
baseline_coverage = pd.read_json("feature_coverage_baseline.json")
alert_cols = coverage[coverage < baseline_coverage * 0.85].index.tolist()
print(f"Coverage drop: {alert_cols}")
```
2. Check data freshness: verify `max(timestamp)` of incoming data is within expected recency window.
3. Use data lineage tools (DVC, Monte Carlo, or Airflow DAG logs) to trace which upstream table or job stopped.
4. Fix the upstream, re-validate feature coverage, and confirm predictions return to baseline before closing.

---

**Subskill D — Hidden Feedback Loop**
Triggers: model predictions become increasingly narrow, polarized, or self-reinforcing over time.

1. Plot prediction distribution over time. If diversity of predictions is shrinking (entropy decreasing) → feedback loop forming.
2. Check if model outputs feed directly back into training data (direct loop) or influence user behavior that affects future labels (indirect loop).
3. Fix: inject randomization into outputs (epsilon-greedy or contextual bandit). Set action limits — if any single output exceeds X% of all predictions → trigger human review. Isolate holdout sets from model influence entirely.

---

**Subskill E — LLM/RAG Failure**
Triggers: hallucination rate increases, relevance drops, safety filters trigger more.

1. Retrieve the last 100 completions from logs. Score faithfulness and relevance using a judge model (different family from the deployed model — never self-grade).
2. Check context window usage: if retrieved chunks are filling >80% of context → model cannot reason properly. Fix: reduce chunk size or increase context window.
3. Check for prompt drift: has the system prompt changed? Has user input distribution shifted (longer queries, different language)?
4. Apply circuit breaker: if hallucination rate exceeds threshold (e.g., >15%) → halt AI agent, gracefully degrade to deterministic fallback or human handoff.

**Step 2 — Apply sentinel-debugging-matrix 5-Whys trace.**
After subskill diagnosis, route the root cause through `sentinel-debugging-matrix` for a class-level fix. Do not patch the symptom — identify which systemic gap allowed this failure class to occur.

**Step 3 — Document and prevent recurrence.**
Log the failure class, root cause, and fix in `evolution-log.ndjson`. If the same failure class has occurred 3 times → promote to a hard gate in `data-cleaner` or `model-evaluator`.

## Output Format

```
ML DEBUG REPORT — [model/pipeline name]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Failure class:   [A: skew | B: drift | C: silent | D: feedback | E: LLM]
Pattern:         [immediate | gradual | sudden]

Diagnosis:
  Root cause: [one sentence — systemic gap, not symptom]
  Evidence:        [specific metric, column, or log that confirms it]

Fix applied:
  [exact change — file, logic, or pipeline component]

Recurrence prevention:
  [what gate or monitor now catches this class before it reaches production]

Retraining triggered: [yes — {strategy} | no — {reason}]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Upstream:** monitoring alerts, `model-evaluator` FAIL, user report
**Calls:** `sentinel-debugging-matrix` at Step 2 for 5-Whys; `data-cleaner` if Subskill C reveals upstream data corruption
```
ENTRY: - **notebook-debugger** (DS.4) — Diagnoses 5 ML failure classes: training-serving skew, data/concept drift, silent pipeline failure, feedback loops, LLM hallucination spikes. Uses 5-Whys trace for class-level root cause. Tags: #data-science #ml-debug #drift
```

## Garbage Ledger

**Failure Mode 1 — Patching symptoms instead of root cause.**
Symptom: same failure recurs monthly. Cause: Step 2 (5-Whys trace) was skipped — only the L0 symptom was fixed. Detection: check evolution-log.ndjson — if the same failure class appears more than twice → root cause was never addressed. Fix: Step 2 is mandatory. Every debug session must produce an L5 root cause and a class-level prevention gate.

**Failure Mode 2 — Missing coverage baseline.**
Subskill C cannot detect silent pipeline failure without a stored baseline. Detection: `feature_coverage_baseline.json` does not exist. Fix: generate baseline on first clean run, store in MLflow or DVC, re-validate on every pipeline execution.

**Failure Mode 3 — LLM self-grading.**
Subskill E uses the deployed model as its own judge. Detection: judge model family matches deployed model family. Fix: always use a different model family as evaluator — self-grading inflates faithfulness scores and misses systematic errors.

**Failure Mode 4 — Concept drift treated as data drift.**
Symptom: model is retrained with fresh data but performance continues to decline. Cause: relationship between features and target has fundamentally changed — old feature set is no longer predictive. Detection: retrain on fresh data; if performance does not recover, it's concept drift not data drift. Fix: revisit feature engineering, add new signals, consider full model architecture review.

**Failure Mode 5 — Feedback loop not detected until severe.**
Symptom: recommendation system becomes narrowly polarized; user complaints spike. Cause: no prediction diversity monitoring was set up. Detection: plot entropy of prediction distribution over time — declining entropy = feedback loop forming. Fix: implement action limits and randomization injection (Subskill D) from day one for any system whose outputs influence future training data.
