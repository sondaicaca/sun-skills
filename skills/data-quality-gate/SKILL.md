---
name: data-quality-gate
description: "Declares runnable expectations (schema + value + statistical) over a dataset and validates a dataframe at the"
---

# data-quality-gate

> **Tier B.** The validator twin of `data-cleaner`: cleaning fixes what you found, this catches what you didn't.
> A bad row that slips into training is more expensive than the check.

Declares runnable **expectations** (schema + value + statistical) over a dataset and validates a dataframe at the
boundary — **fail-closed**: data that violates an expectation does not pass downstream. Fills the missing
validation half of the DataScience bundle (we clean, but never gated).

## Activation Triggers

- User wants to validate a dataframe/dataset before training, merging, or shipping.
- A pipeline consumes external/new data and needs a contract enforced at ingestion.
- User asks why a model degraded on fresh data (data drift / schema change suspicion).
- `data-cleaner` finished and the cleaned output needs a pass/fail gate before downstream use.

## Step-by-Step Instructions

**Step 1 — Declare expectations as code (not prose).** Turn data assumptions into *runnable* checks, never a
comment. Three layers: **schema** (columns present, dtypes, nullability), **value** (ranges, allowed sets, regex,
uniqueness, FK membership), **statistical** (row count band, null-rate ceiling, mean/std within tolerance,
category-share drift vs a reference profile). Prefer a declarative schema (Pandera `DataFrameSchema` /
Great-Expectations suite):
```python
import pandera as pa
schema = pa.DataFrameSchema({
  "user_id": pa.Column(int, nullable=False, unique=True),
  "amount":  pa.Column(float, pa.Check.in_range(0, 1e6)),
  "country": pa.Column(str, pa.Check.isin(ALLOWED_COUNTRIES)),
  "ts":      pa.Column("datetime64[ns]", nullable=False),
}, strict=True)  # strict=True → unexpected columns FAIL
```

**Step 2 — Validate at the boundary.** Run the suite at the ingestion/handoff point, before any consumer touches
the data. Use `lazy=True` to collect ALL failures in one pass (not just the first), so the report is complete:
```python
try:
    schema.validate(df, lazy=True)
    verdict = "PASS"
except pa.errors.SchemaErrors as e:
    failures = e.failure_cases   # column, check, failing value, count
    verdict = "FAIL"
```

**Step 3 — Schema-compatibility check (if a reference/prior schema exists).** Compare the incoming schema to the
expected one: new required column = breaking; widened type = compatible; dropped column a consumer needs =
breaking. Emit `SCHEMA_BREAK:<col>` for incompatibilities rather than silently coercing.

**Step 4 — Statistical drift screen.** Against a stored reference profile (from the last good run): flag
`DRIFT:<col>` when null-rate, mean/std, or category distribution moves beyond tolerance (e.g. PSI > 0.2 or a
KS-test p < 0.01). This catches "schema is fine but the data changed underneath you."

**Step 5 — Fail closed + report.** If any CRITICAL expectation fails → verdict FAIL, do NOT pass data downstream;
surface the failing cases (column · check · example value · count). Warnings (drift, minor) pass with a flag. Never
let a violation through silently — a validation as warning only posture is the anti-pattern this skill exists to
kill.

## Output Format

```
DATA QUALITY GATE — [dataset] — [date]   rows: 48,210
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Schema:   ✅ 8/8 columns, dtypes OK   (strict: no unexpected cols)
Values:   ❌ amount: 12 rows < 0 (Check.in_range)        [CRITICAL]
          ❌ user_id: 3 duplicates (unique)              [CRITICAL]
Stats:    ⚠️ country: 'US' share 0.61→0.78 (PSI 0.24)    [DRIFT]
          ✅ null-rate within band
Schema-compat vs prior: ✅ compatible
─────────────────────────────────────────────────
VERDICT: FAIL — 2 critical violations. Data NOT passed downstream.
Next: fix/quarantine the 15 failing rows (→ data-cleaner) then re-gate.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline:** DS.8. **Fed by:** `data-cleaner` (validate the cleaned output), raw ingestion, new-data arrival.
**Feeds into:** `feature-engineer`, `ml-pipeline-builder`, `model-evaluator` (only PASS data proceeds);
`mlops-monitoring` (drift signal). On FAIL → route failing rows back to `data-cleaner`.

## Garbage Ledger

**DQ-1 — Expectations live in prose, not code.** Symptom: a README says "amount should be positive" but nothing
enforces it. Fix: Step 1 expectations are runnable schema objects, never comments.

**DQ-2 — Validation as warning-only.** Symptom: it logs a violation then passes the data anyway; the model trains
on garbage. Fix: Step 5 fails CLOSED on critical checks; data does not move downstream on a critical failure.

**DQ-3 — First-failure-only report.** Symptom: fix one bad column, re-run, discover the next — ten times. Fix:
Step 2 `lazy=True` collects ALL failures in one pass.

**DQ-4 — Schema fine, data drifted.** Symptom: every column validates but the model still degrades. Cause: no
distribution check. Fix: Step 4 statistical drift screen vs a stored reference profile.

**DQ-5 — Silent type coercion hides a break.** Symptom: an int column arrives as string, gets coerced, a join
silently misses. Fix: Step 3 `SCHEMA_BREAK` flag + `strict=True`; surface incompatibilities, don't coerce-and-hope.
