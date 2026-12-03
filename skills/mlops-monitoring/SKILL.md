---
name: mlops-monitoring
description: "Configures two-layer drift monitoring, retraining strategy, and LLM inference optimization."
---

# mlops-monitoring

**Step 4 — Set up drift monitoring (two layers).**

Layer 1 — Data drift (feature distributions):
```python
# Using Evidently AI — open source
from evidently.report import Report
from evidently.metric_preset import DataDriftPreset

report = Report(metrics=[DataDriftPreset()])
report.run(reference_data=train_df, current_data=live_df)
report.save_html("drift_report.html")
# Schedule via Airflow DAG: run weekly or on new data batch
```

Layer 2 — Prediction bias (label distribution):
```python
import numpy as np
pred_dist = np.bincount(live_predictions) / len(live_predictions)
train_dist = np.bincount(train_labels) / len(train_labels)
bias_delta = np.abs(pred_dist - train_dist).max()
if bias_delta > 0.05:
    trigger_retraining_dag()
```

**Step 5 — Configure retraining strategy.**
Select by domain stability:

```
IF domain is stable AND data volume grows steadily
  → Scheduled retraining (weekly/monthly via Airflow cron DAG)

IF data changes suddenly OR drift detected
  → Event-driven retraining (Evidently alert → Airflow DAG trigger)

IF LLM / foundation model
  → Do NOT retrain from scratch. Use:
     1. RAG with updated knowledge base (cheapest)
     2. Fine-tuning on new examples (medium cost)
     3. Full retraining (last resort — extremely expensive)
```

Airflow DAG for event-driven retraining:
```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

with DAG('retrain_on_drift', schedule_interval=None,  # triggered by sensor
         start_date=datetime(2026,1,1)) as dag:
    retrain = PythonOperator(task_id='retrain', python_callable=run_training_pipeline)
    evaluate = PythonOperator(task_id='evaluate', python_callable=run_model_evaluator)
    promote = PythonOperator(task_id='promote', python_callable=promote_if_pass)
    retrain >> evaluate >> promote
```

**Step 6 — Inference optimization for LLMs (cost control).**
Apply in order — each reduces cost before moving to the next:

1. **Prompt caching** — cache repeated system prompts and static context. AWS Bedrock, Anthropic, and Azure AI Foundry all support prompt caching natively. Up to 90% cost reduction on cached tokens.
2. **Quantization** — reduce model precision from FP32 → INT8 or INT4. 4× smaller memory footprint, 2–4× faster inference, <1% quality degradation for most tasks.
3. **Knowledge distillation** — train a smaller student model on the outputs of the large teacher model. Use when latency SLA cannot be met by the full model.
4. **Request batching** — batch multiple inference requests together. Effective for async/batch use cases, not real-time.

Monitor token consumption per request and set hard budget limits:
```python
# Anthropic SDK — set max_tokens and track usage
response = client.messages.create(model="claude-sonnet-4-6", max_tokens=1000, ...)
print(f"Input tokens: {response.usage.input_tokens}")
print(f"Output tokens: {response.usage.output_tokens}")
# Log to cost tracker and alert if daily spend exceeds threshold
```

**Step 7 — Confirm production promotion and archive.**
After 24–48h of stable canary/blue-green metrics:
```python
client.transition_model_version_stage("ModelName", new_version, "Production")
client.transition_model_version_stage("ModelName", old_version, "Archived")
# Old version moves to Archived — not deleted. Archived = rollback-available.
```
Update system-state log with: deployed model version, eval score, deploy strategy, monitoring thresholds, retraining trigger.
