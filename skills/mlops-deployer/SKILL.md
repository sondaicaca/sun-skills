---
name: mlops-deployer
description: "Covers model registry, rolling/canary/blue-green/shadow deployment strategy, and automated rollback."
---

# mlops-deployer

Handles the full post-evaluation production lifecycle — model versioning, safe deployment strategies, automated rollback, drift monitoring, retraining trigger logic, and inference cost optimization — for both classical ML and LLM systems.

## Activation Triggers

- `model-evaluator` issues PASS and model is ready for registry promotion
- User needs to set up monitoring, alerting, or drift detection post-deploy
- User asks when and how to retrain a model automatically
- User needs to optimize inference cost or latency for an LLM
- User needs to roll back a deployed model
- User is setting up CI/CD for an ML pipeline

## Step-by-Step Instructions

**Step 1 — Register the model in MLflow.**
Promote only PASSed models. Never register a model that has not cleared `model-evaluator`:
```python
import mlflow
from mlflow import MlflowClient

client = MlflowClient()
# Register
result = mlflow.register_model(f"runs:/{run_id}/pipeline", "ModelName")

# Tag with full lineage
client.set_model_version_tag("ModelName", result.version, "dataset_version", "v2026-04-28")
client.set_model_version_tag("ModelName", result.version, "eval_f1", str(eval_score))
client.set_model_version_tag("ModelName", result.version, "pipeline_artifact", pipeline_path)

# Transition to Staging first — never straight to Production
client.transition_model_version_stage("ModelName", result.version, "Staging")
```
Keep previous Production version in Staging as rollback target. Never delete old versions.

**Step 2 — Choose deployment strategy by risk.**

| Risk level | Strategy | Traffic split | Rollback time |
|---|---|---|---|
| Low (internal tool) | Rolling update | 100% immediately | Minutes (redeploy) |
| Medium (user-facing) | Canary | 5% → 25% → 100% | Seconds (traffic reroute) |
| High (regulated/financial) | Blue-Green | Full parallel env | Instant (DNS/LB switch) |
| Experimental | Shadow mode | 0% (log only, no user impact) | N/A |

```bash
# Canary with Kubernetes — 5% traffic to new model
kubectl apply -f canary-deployment.yaml
# canary-deployment.yaml sets replicas ratio: 1 new : 19 old = 5%
# Scale up after 24h monitoring: 25% → 100%
```

**Step 3 — Arm the automated rollback trigger.**
Define rollback thresholds before deploy, not after:
```python
ROLLBACK_TRIGGERS = {
    "accuracy_drop_pct": 5,       # if accuracy drops >5% vs baseline
    "latency_p99_ms": 500,         # if p99 latency exceeds 500ms
    "error_rate_pct": 1,           # if error rate exceeds 1%
    "prediction_bias_delta": 0.05  # if prediction distribution shifts >5%
}
# Wire to Prometheus alertmanager → triggers kubectl rollout undo
```
Confirm rollback target exists in Staging. If no previous version in Staging → block deployment until rollback target is staged.

**→ Steps 4-7 (monitoring, retraining, optimization): see mlops-monitoring.md**

## Output Format

```
MLOPS DEPLOY REPORT — [model name] v[N]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Registry:       MLflow — [model name] v[N] → Staging ✓
Strategy:       [rolling | canary | blue-green | shadow]
Traffic:        [X]% → [schedule to 100% in Nh]
Rollback armed: ✓ v[prev] in Staging | triggers: acc↓5%, latency>500ms

Monitoring:
  Data drift:       Evidently — [weekly | event-driven]
  Prediction bias:  threshold [±5%] → triggers retrain DAG
  Retraining:       [scheduled: {cron} | event-driven: drift sensor]

LLM optimization: [N/A | caching: ✓ | quantization: INT[N] | distillation: ✓]
Cost tracking:    [N/A | $X/day budget | alert at $Y]

Status: [✓ LIVE — v{N} in Production | ⏳ CANARY — {X}% traffic]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Upstream:** `model-evaluator` (DS.3) PASS required before Step 1; `ml-pipeline-builder` (DS.1) provides run_id and pipeline artifact
**Calls:** Airflow (retraining DAG), Evidently AI (drift reports), MLflow (registry), Prometheus/Grafana (alerting)
```
ENTRY: - **mlops-deployer** (DS.6) — Full post-evaluation production lifecycle: MLflow model registry, canary/blue-green/shadow deployment, automated rollback, two-layer drift monitoring (Evidently + bias delta), scheduled vs event-driven retraining, LLM inference optimization (caching/quantization/distillation). Tags: #data-science #mlops #deployment #drift-monitoring
```

## Garbage Ledger

**Failure Mode 1 — Deploying straight to Production without Staging.**
Symptom: bad model reaches 100% of users with no rollback target available. Detection: MLflow registry shows no version in Staging when new version is in Production. Fix: Step 1 enforces Staging transition first — Production promotion only after 24–48h canary validation.

**Failure Mode 2 — Rollback thresholds defined after an incident.**
Symptom: team scrambles to define what "bad enough to rollback" means during an active incident. Cause: Step 3 was skipped. Detection: check if `ROLLBACK_TRIGGERS` dict exists and is wired to alertmanager before deploy. Fix: Step 3 is pre-deploy — thresholds must exist before traffic is shifted.

**Failure Mode 3 — Monitoring only on model metrics, not data inputs.**
Symptom: model degrades due to upstream data quality issue; no alert fires because accuracy metrics lag by days. Detection: check monitoring config — if only prediction accuracy is tracked, not feature distributions, Layer 1 (data drift) is missing. Fix: Step 4's two-layer monitoring is mandatory — data drift catches upstream failures before they reach prediction quality metrics.

**Failure Mode 4 — LLM retraining from scratch when RAG would suffice.**
Symptom: team spends weeks and significant budget retraining an LLM for a knowledge update that could be solved in hours with a RAG update. Detection: ask "has the world knowledge changed, or has the model's reasoning changed?" If knowledge → RAG first. Fix: Step 5 LLM retraining ladder is strict — always exhaust RAG and fine-tuning before full retraining.

**Failure Mode 5 — Old model versions deleted from registry.**
Symptom: rollback is attempted but previous version is gone. Cause: cleanup script deleted "old" versions from MLflow. Detection: MLflow registry shows only one version. Fix: Step 7 transitions old versions to Archived, never deletes. Archived versions are always rollback-available. The only versions that may be cleaned up are those older than N-3 (keep last 3 archived minimum).
