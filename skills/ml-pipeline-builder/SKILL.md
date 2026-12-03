---
name: ml-pipeline-builder
description: "Orchestrates full ML lifecycle from ingest to serve, producing stage-status table and MLflow run ID."
---

# ml-pipeline-builder

Orchestrates the full ML lifecycle — ingest → clean → feature engineer → model select → train → evaluate → register → serve — with explicit research-vs-production branching at each stage.

## Activation Triggers

- User starts a new ML/data science project from scratch
- User asks how to structure or connect the stages of an ML workflow
- User needs to set up experiment tracking, model registry, or CI/CD for ML
- User is transitioning a notebook prototype to a production pipeline
- User asks about training-serving skew, pipeline jungles, or reproducibility

## Step-by-Step Instructions

**Step 1 — Validate the objective.**
Confirm the task type before touching data: classification (discrete labels) or regression (continuous target)? Define one simple, observable proxy metric now. Never start without a metric.

**Step 2 — Get the infrastructure right first.**
Spin up MLflow tracking before writing any model code:
```bash
pip install mlflow scikit-learn pandas
mlflow ui  # starts at localhost:5000
```
Create the experiment: `mlflow.set_experiment("project-name")`. Commit this structure to Git before adding complexity. Rule: infrastructure first, intelligence second.

**Step 3 — Route to `data-cleaner` (DS.2).**
Pass raw data to `data-cleaner` before any EDA or modeling. Do NOT skip. The cleaner enforces: no missing values, no schema drift, no duplicate rows, no leakage. Return here when cleaner confirms PASS.

**Step 4 — Feature engineering with training-serving skew prevention.**
Apply transformations using a shared pipeline object (e.g., `sklearn.Pipeline`) that is used identically at training time AND serving time. Never write separate preprocessing logic for each. Store the fitted pipeline artifact in MLflow alongside the model:
```python
with mlflow.start_run():
    pipeline = Pipeline([('scaler', StandardScaler()), ('model', model)])
    pipeline.fit(X_train, y_train)
    mlflow.sklearn.log_model(pipeline, "model")  # pipeline + model as one artifact
```

**Step 5 — Select model by complexity ladder.**
Start simple. Follow this ladder — only move up when performance plateaus:
1. Heuristic / rule-based baseline
2. Naive Bayes / Linear Regression
3. Logistic Regression / Ridge
4. Random Forest / XGBoost
5. Deep Learning / Ensembles

Log every experiment: `mlflow.log_param()`, `mlflow.log_metric()`. Use `mlflow.autolog()` for scikit-learn to capture everything automatically.

**Step 6 — Route to `model-evaluator` (DS.3).**
Never self-evaluate. Pass the trained model to `model-evaluator` for cross-validation, metric scoring, and bias audit. Model-evaluator returns PASS or FAIL with rationale. Only a PASS unlocks Step 7.

**Step 7 — Register the model.**
On evaluator PASS, register in MLflow model registry:
```python
mlflow.register_model(f"runs:/{run_id}/model", "ModelName")
# Promote to staging: mlflow models transition to Staging
```
Tag with: dataset version, training date, eval metrics, pipeline artifact path.

**Step 8 — Deploy with rollback capability.**
Choose deployment strategy by risk level:
- Low risk → Rolling update
- Medium risk → Canary (5% traffic to new model, monitor 24h)
- High risk / regulated → Blue-Green (full parallel environment, instant switch)

Wire automated rollback trigger: if production accuracy drops >5% vs. baseline → revert to previous registry version automatically.

**Step 9 — Monitor for drift.**
Set up two monitors post-deploy:
1. **Data drift** — compare incoming feature distributions against training baseline weekly (use Evidently AI or WhyLogs)
2. **Concept drift** — track prediction bias: does predicted label distribution match observed label distribution?

Set retraining triggers: scheduled (weekly/monthly for stable domains) OR event-driven (drift detected → trigger retraining DAG in Airflow).

## Output Format

```
ML PIPELINE — [project-name]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Stage           Status      Artifact
─────────────── ─────────── ──────────────────────────────
Infrastructure  ✓ DONE      mlflow at localhost:5000
Data            ✓ PASS      cleaner report, schema log
Features        ✓ DONE      pipeline.pkl (train=serve)
Model           ✓ SELECTED  [model name] — [why chosen]
Evaluation      ✓ PASS      [metric]: [score] vs baseline
Registry        ✓ STAGED    runs:/{run_id}/model
Deployment      ✓ LIVE      [strategy] — rollback: armed
Monitoring      ✓ ARMED     drift threshold: [N]%
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
MLflow run ID: {run_id}
Retraining: [scheduled: weekly | event-driven: drift>X%]
```

## Integration Hooks

**Upstream:** Raw data input from user or ETL pipeline
**Downstream:** `data-cleaner` (DS.2) at Step 3, `model-evaluator` (DS.3) at Step 6, `mlops-deployer` (DS.6) for advanced deployment
**Depends on:** data-cleaner must be loaded before Step 3 executes; model-evaluator before Step 6

```
ENTRY: - **ml-pipeline-builder** (DS.1) — End-to-end ML lifecycle orchestrator: ingest → clean → feature → train → evaluate → register → serve. Enforces infrastructure-first, complexity-ladder model selection, training-serving skew prevention, and automated rollback. Tags: #data-science #ml-pipeline #mlops
```

## Garbage Ledger

**Failure Mode 1 — Training-serving skew (most common silent failure).**
Symptom: model performs well in evaluation, degrades in production. Cause: separate preprocessing code paths for training and serving. Detection: compare feature distributions of training logs vs. live inference logs — they will diverge. Fix: Step 4's shared `sklearn.Pipeline` artifact is mandatory — both environments must call `pipeline.predict()`, never raw feature code.

**Failure Mode 2 — Metric misalignment.**
Symptom: model accuracy improves sprint-over-sprint but product metrics (revenue, DAU, engagement) decline. Cause: proxy metric does not correlate with business outcome. Detection: measure symmetric difference between old and new model on business metrics before release. Fix: stop the release, revisit the objective function in Step 1, add a policy layer on top of model output if necessary.

**Failure Mode 3 — Skipping the complexity ladder.**
Symptom: team spends 3 weeks on deep learning before establishing a baseline. Cause: Step 5 ladder violated — jumped to step 4 or 5 immediately. Detection: ask "what was the heuristic baseline score?" If no answer exists, ladder was skipped. Fix: build the heuristic first. The baseline is mandatory — it is the only way to know if ML is adding value.

**Failure Mode 4 — No rollback armed at deploy.**
Symptom: new model causes regression, recovery takes hours. Cause: Step 8 deployed without registering previous version as rollback target. Detection: check MLflow model registry — if only one version exists in Production, rollback is not armed. Fix: always promote to Staging first, keep previous Production version staged and ready.

**Failure Mode 5 — Pipeline jungle accumulation.**
Symptom: data prep grows to hundreds of lines of joins and scrapes; nobody understands it; any change breaks something. Cause: Step 4 transformations added ad-hoc without wrapping in the shared Pipeline artifact. Detection: if data prep code is not inside the MLflow-logged pipeline object, it's jungle. Fix: refactor all transformations into the Pipeline. If too large, invoke `sentinel-debugging-matrix` for root cause trace and clean-slate redesign.
