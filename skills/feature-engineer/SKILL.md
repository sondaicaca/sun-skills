---
name: feature-engineer
description: "Routes by data type to produce a logged feature matrix and sklearn Pipeline artifact."
---

# feature-engineer

Transforms clean raw data into ML-ready features — encoding, scaling, selection, dimensionality reduction, cross features — with explicit routing by data type (tabular / time-series / NLP) and enforced training-serving skew prevention via shared pipeline artifact.

## Activation Triggers

- User has clean data (post DS.2) and needs to prepare features for modeling
- User asks how to encode categoricals, scale numerics, or reduce dimensions
- User has too many features and needs selection or PCA
- User wants to create interaction terms or crossed features
- User needs to set up a feature store for production
- User reports training-serving skew originating in the feature layer

## Step-by-Step Instructions

**Step 1 — Route by data type.**
Identify the primary data type and route to the matching subskill. Complex datasets may use multiple paths.

| Data type | Route |
|---|---|
**→ See feature-engineering-subskills.md for Subskills A (Tabular), B (Time-Series), C (NLP)**

**Step 2 — Dimensionality reduction (when feature count exceeds 50).**
Apply PCA after encoding and scaling — never before:
```python
from sklearn.decomposition import PCA
pca = PCA(n_components=0.95)  # retain 95% of variance
X_pca = pca.fit_transform(X_scaled)
print(f"Reduced from {X_scaled.shape[1]} to {X_pca.shape[1]} components")
```
Log explained variance ratio. If 95% variance is captured by <30% of original features → PCA is effective. If not → consider feature selection instead.

**Step 3 — Wrap everything in a shared Pipeline artifact.**
This is the training-serving skew prevention step. All encoders, scalers, and transformers must be inside one `sklearn.Pipeline` or `ColumnTransformer` object:
```python
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer

preprocessor = ColumnTransformer([
    ('num', StandardScaler(), numeric_cols),
    ('cat', OneHotEncoder(handle_unknown='ignore'), categorical_cols),
])
full_pipeline = Pipeline([
    ('preprocessor', preprocessor),
    ('model', model)
])
full_pipeline.fit(X_train, y_train)
# This single object is used identically at training and serving
import mlflow
mlflow.sklearn.log_model(full_pipeline, "pipeline")
```

**Step 4 — Document unused features in the Garbage Ledger.**
List every feature that was dropped, why it was dropped, and whether it should be revisited. Features not actively used must be cleaned up — unused features in production add latency and maintenance cost with no benefit.

## Output Format

```
FEATURE ENGINEERING REPORT — [dataset name]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Data type route:  [Tabular | Time-series | NLP | Mixed]

Transformations applied:
  Encoding:     [N] categorical cols → [method]
  Scaling:      [N] numeric cols → [method]
  Cross feats:  [list or none]
  Lag/rolling:  [list or none — time-series only]
  Text:         [TF-IDF | embeddings — N dims]

Feature selection:
  Input:   [N] features
  Dropped: [N] (zero-variance: N, high-corr: N, high-missing: N)
  Output:  [N] features

Dimensionality reduction:
  PCA applied: [yes — {input}→{output} components, {X}% variance | no]

Skew prevention:
  Pipeline artifact: [✓ logged to MLflow | ✗ MISSING — block deploy]

Unused features cleaned: [N] — [list]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Output: [N] features ready for ml-pipeline-builder Step 5
```

## Integration Hooks

**Upstream:** `data-cleaner` (DS.2) must return PASS before this skill runs
**Downstream:** returns feature matrix + logged Pipeline artifact to `ml-pipeline-builder` (DS.1) at Step 4
```
ENTRY: - **feature-engineer** (DS.5) — Transforms clean data to ML-ready features: encoding by cardinality, scaling by algorithm, cross features, lag/rolling for time-series, TF-IDF/embeddings for NLP, PCA for high-dimensional data. Enforces training-serving skew prevention via shared Pipeline artifact. Tags: #data-science #feature-engineering #pca
```

## Garbage Ledger

**Failure Mode 1 — Fitting transformers on the full dataset before split.**
The canonical leakage mistake at the feature layer. Symptom: validation scores are inflated; production performance degrades. Detection: check if `fit()` was called on the full dataset. Fix: Step 3's Pipeline is fit exclusively on `X_train` — the `fit_transform` call on the full dataset is always wrong.

**Failure Mode 2 — One-Hot Encoding high-cardinality columns.**
Symptom: feature matrix explodes to thousands of columns; model trains slowly and overfits. Detection: any categorical column with >10 unique values encoded via OHE. Fix: Step A.1 routes high-cardinality columns to TargetEncoder or OrdinalEncoder.

**Failure Mode 3 — Applying PCA before scaling.**
Symptom: PCA components are dominated by high-variance numeric features regardless of signal quality. Detection: check if `StandardScaler` was applied before `PCA` in the pipeline. Fix: scaling always precedes PCA in Step 2 — unscaled PCA is mathematically invalid.

**Failure Mode 4 — Temporal leakage in time-series lag features.**
Symptom: time-series model performs perfectly in evaluation, fails at inference. Cause: lag features computed without sorting by timestamp, or future data leaked into lag windows. Detection: verify `df.sort_values('timestamp')` is called before any `.shift()` or `.rolling()`. Fix: Subskill B's temporal ordering step is mandatory.

**Failure Mode 5 — Unused features left in production pipeline.**
Symptom: inference latency grows over time; pipeline becomes increasingly hard to maintain. Cause: features were added during experimentation and never removed. Detection: Step 4 document and clean step was skipped. Fix: Step 4 produces a mandatory list of dropped features — every dropped feature is logged in the artifact, not silently abandoned.
