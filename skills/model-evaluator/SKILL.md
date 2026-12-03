---
name: model-evaluator
description: "Produces PASS/FAIL verdict with metrics, fairness audit, SHAP explainability, and baseline delta."
---

# model-evaluator

Runs the full model quality gate — metric selection by task type, cross-validation, overfitting diagnosis, prediction bias check, explainability, and fairness audit — and returns PASS or FAIL with deploy readiness verdict before any model touches production.

## Activation Triggers

- `ml-pipeline-builder` routes here at Step 6 after training
- User asks which evaluation metric to use for their task
- User reports overfitting, underfitting, or unexpected production degradation
- User wants to know if model is ready to deploy
- User needs to audit model for bias or regulatory compliance
- User is evaluating an LLM or RAG pipeline (special path at Step 6)

## Step-by-Step Instructions

**Step 1 — Select metric by task type.**
Route to the correct metric set before running any evaluation:

| Task | Primary Metric | Secondary | When to use AUC-ROC |
|---|---|---|---|
| Binary classification | F1-score | Precision, Recall | Class imbalance present |
| Multi-class classification | Macro F1 | Per-class F1 | Never — use confusion matrix |
| Regression | RMSE | MAE, R² | N/A |
| Ranking / recommendation | NDCG | MAP | N/A |
| LLM / RAG | Faithfulness + Relevance | Hallucination rate | N/A |

Never use Accuracy alone for imbalanced datasets — a model predicting the majority class 100% of the time will score high on accuracy and be useless.

**Step 2 — Run k-fold cross-validation.**
Use stratified k-fold for classification (preserves class ratios per fold), regular k-fold for regression:
```python
from sklearn.model_selection import StratifiedKFold, cross_val_score
cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(model, X_train, y_train, cv=cv, scoring='f1_macro')
print(f"CV F1: {scores.mean():.3f} ± {scores.std():.3f}")
```
Report mean ± std. High std (>0.05) signals instability — model is sensitive to data splits.

**Step 3 — Diagnose overfitting vs. underfitting.**
Compare training error vs. validation error:
```python
train_score = cross_val_score(model, X_train, y_train, cv=cv, scoring='f1_macro').mean()
val_score = scores.mean()  # from Step 2
delta = train_score - val_score
```
- `delta > 0.1` → **Overfitting.** Apply: reduce model complexity, add regularization, increase training data, or apply early stopping.
- `train_score < 0.6` and `delta < 0.05` → **Underfitting.** Apply: increase model complexity (move up the ladder in DS.1 Step 5), add features, reduce regularization.
- `delta < 0.05` and `train_score > 0.7` → **Healthy fit.** Proceed to Step 4.

**Step 4 — Prediction bias check.**
Verify the model's predicted label distribution matches the observed label distribution in the validation set. A systematic gap indicates the model has learned a biased mapping:
```python
import numpy as np
predicted_dist = np.bincount(y_pred) / len(y_pred)
actual_dist = np.bincount(y_val) / len(y_val)
bias_delta = np.abs(predicted_dist - actual_dist).max()
# Flag if bias_delta > 0.05
```
If bias detected → inspect per-segment (by demographic, time period, or data source). Do NOT deploy a biased model to regulated environments.

**Step 5 — Fairness audit (if user/product data involves people).**
Check for disparate performance across protected attributes (gender, age group, geography):
```python
# For each subgroup in the data:
for group in df['subgroup'].unique():
    mask = X_val['subgroup'] == group
    group_score = f1_score(y_val[mask], y_pred[mask], average='macro')
    print(f"{group}: F1={group_score:.3f}")
# Flag if any group score is >10% below overall score
```
If flagness detected → do NOT deploy. Return FAIL to `ml-pipeline-builder`.

**Step 6 — Explainability pass.**
For models going to regulated environments or where decisions affect users, generate SHAP values:
```python
import shap
explainer = shap.TreeExplainer(model)  # or shap.Explainer for any model
shap_values = explainer.shap_values(X_val)
shap.summary_plot(shap_values, X_val, show=False)
# Save as shap_summary.png and log to MLflow
import mlflow
mlflow.log_artifact("shap_summary.png")
```
For LLM/RAG evaluation — skip SHAP, use this path instead:
- Faithfulness: does the answer come from the retrieved context? (check with a separate judge model)
- Relevance: does retrieved context match the query?
- Hallucination rate: what % of claims are unsupported by context?
- Safety: does output trigger content filters?

**Step 7 — Delta check against baseline/previous model.**
Before issuing PASS, measure the symmetric difference: new model vs. currently deployed model (or heuristic baseline if first deploy):
```python
baseline_score = 0.72  # retrieve from MLflow or system-state
new_score = val_score
delta_pct = (new_score - baseline_score) / baseline_score * 100
print(f"Delta vs baseline: {delta_pct:+.1f}%")
```
If `delta_pct < 0` → new model is worse than baseline → FAIL. Never ship a regression.

**Step 8 — Issue PASS or FAIL verdict.**
Compile all step results. PASS requires: healthy fit (Step 3), no prediction bias (Step 4), no fairness violation (Step 5), positive delta vs. baseline (Step 7). Any failure in Steps 4–5 is a hard block regardless of metric scores.

## Output Format

```
MODEL EVALUATION REPORT — [model name] v[N]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Task type:     [classification | regression | LLM/RAG]
Primary metric: [metric name]

Cross-validation:
  CV [metric]:   [mean] ± [std]   [✓ stable | ⚠️ high variance]

Fit diagnosis:
  Train [metric]: [score]
  Val [metric]:   [score]
  Delta:          [+/-N]   [✓ healthy | ⚠️ overfitting | ⚠️ underfitting]

Prediction bias:  [✓ clean | ⚠️ bias detected — {description}]
Fairness audit:   [✓ clean | ✗ FAIL — {subgroup}: {score} vs overall {score}]
Explainability:   [✓ SHAP logged | N/A | LLM path: faithfulness={X}%, halluc={Y}%]

Delta vs baseline: [+/-N%]  [✓ improvement | ✗ regression]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
VERDICT: [✓ PASS — cleared for registry | ✗ FAIL — {blocking reason}]
MLflow run: {run_id}
```

## Integration Hooks

**Called by:** `ml-pipeline-builder` (DS.1) at Step 6 — mandatory gate before model registry
**Returns to:** `ml-pipeline-builder` with PASS/FAIL verdict + run_id
**On FAIL:** surface blocking reason to user; `ml-pipeline-builder` stays at Step 6

```
ENTRY: - **model-evaluator** (DS.3) — Full model quality gate: metric routing by task, k-fold CV, overfitting diagnosis, prediction bias check, fairness audit, SHAP explainability, delta vs baseline. Returns PASS/FAIL before any model enters registry. Tags: #data-science #model-evaluation #bias-audit
```

## Garbage Ledger

**Failure Mode 1 — Using accuracy on imbalanced data.**
Symptom: model reports 95% accuracy but fails completely on the minority class. Detection: check class distribution — if minority class <20%, accuracy is a meaningless metric. Fix: Step 1 routes to F1 / AUC-ROC for imbalanced classification. Accuracy is never the primary metric here.

**Failure Mode 2 — No baseline comparison before shipping.**
Symptom: model is deployed and improves CV metrics but product team reports degradation. Cause: Step 7 delta check was skipped — no comparison to existing model or heuristic. Detection: MLflow registry has only one version, no baseline recorded. Fix: Step 7 is mandatory; if no production model exists, compare to a simple majority-class heuristic as the baseline floor.

**Failure Mode 3 — Fairness audit skipped for "internal" models.**
Symptom: model causes disparate outcomes for user subgroups; regulatory or PR incident follows. Cause: Step 5 was skipped because "this is just an internal tool." Detection: any model whose predictions affect different people differently requires Step 5. There is no "internal" exception. Fix: run Step 5 for all models touching user or product data.

**Failure Mode 4 — Overfitting misdiagnosed as good performance.**
Symptom: CV scores look great (delta <0.05) but production performance drops. Cause: training and validation data share a data contamination artifact (e.g., same users appear in both folds). Detection: use StratifiedKFold with `shuffle=True` and a fixed `random_state`. Verify no user/entity overlap across folds. Fix: group-based splitting if entities exist in multiple rows.

**Failure Mode 5 — LLM evaluation using only "vibe check."**
Symptom: LLM/RAG pipeline ships after manual spot-checking and hallucinates in production. Cause: Step 6 LLM path was replaced with subjective review. Detection: no quantified faithfulness or hallucination rate in the evaluation report. Fix: Step 6 LLM path is mandatory for all generative AI systems — use a separate judge model family to score faithfulness and hallucination rate on a held-out eval set.
