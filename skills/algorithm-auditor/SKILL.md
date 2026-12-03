---
name: algorithm-auditor
description: "Line-anchored six-dimension audit of trading, ML, crypto, or agent algorithms with deploy verdict."
---

# algorithm-auditor

Turn a snippet of algorithmic code (a trading rule, ML model, ranking function, crypto choice, or AI agent decision loop) into a **complete, line-anchored audit report** an engineer can act on: six dimensions scored, every CRITICAL/WARN tied to a specific line or function, concrete fixes, and a hard verdict (PASS / WARN / FAIL). Standalone — the report is the deliverable.

> **Tier A — claude-opus-4-6.** Security and financial auditing is Tier A. Never downgrade — audit quality is safety-critical.

**The job this skill exists to do well:** most algorithm reviews are thin because they wave at categories ("looks fine on bias") instead of pointing at lines. This skill is opinionated about *evidence* — every finding cites a specific line or function, every CRITICAL says what could break and how, every fix is a concrete code edit. If the audit could have been written without reading the actual code, it failed.

---

## When to use / when not to

**Use it** whenever a human is about to deploy, merge, or trust an algorithmic decision — trading logic going live, an ML model headed to production, a ranking change affecting users, a hand-rolled crypto routine, an AI agent that takes irreversible actions, or even a routine PR that touches scoring/ordering/selection logic. Casual triggers count: "does this look biased?", "is my backtest cheating?", "should I be worried about this hash?".

**Don't use it** for: pure code style review (→ `code-review-pr`), generic OWASP web-app vulnerabilities (→ `owasp-security-checklist`), runtime incident triage (→ `sentinel-debugging-matrix`), or model *performance* tuning where correctness is not in question (→ `ml-ops-pipeline`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: `code` (required), `target_type`, `language`, `context` (what does this algorithm decide?). Anything missing that can't be inferred → ask one batched question, then proceed. Never stall on missing `target_type` — infer from code shape (sees `shift()`, `close[i]`, `portfolio` → trading; sees `model.fit()`, `train_test_split` → ml; sees `hashlib`, `AES`, `nonce` → crypto; default `general`).

**Step 2 — Classify and set thresholds.** Use the Router below to pick which of the six dimensions are *hard-block* vs. *warn-only*. Trading and crypto are stricter: any CRITICAL in those targets blocks deployment, no exceptions.

**Step 3 — Walk the data-flow.** Before scoring dimensions, mentally trace where each input variable comes from and where it flows. Lookahead and leakage hide in *indirect* assignment — a feature derived three steps downstream of a label is still leakage.

**Step 4 — Score the six dimensions.** Run each scan below, recording status (CRITICAL / WARN / PASS) and a *specific line or function name* for every non-PASS. No abstract findings — if you can't cite the line, the finding doesn't exist.

**Step 5 — Write fixes.** Every CRITICAL gets a concrete code edit (before → after). Every WARN gets a recommended action and a rationale for why it's not blocking. Generic advice ("consider auditing") is not a fix.

**Step 6 — Issue the verdict.** Apply the verdict matrix. Surface the hard block visibly if deployment is blocked.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship an audit that fails its own checklist (especially: never ship findings without line references).

---

## Audit craft

### The six dimensions (and the *why* of each)

| Dimension | What to check | Why it matters |
|---|---|---|
| **Lookahead Bias** | Future data used in past decisions: `shift(-1)`, `close[i+1]`, `df.rolling().mean()` evaluated on future window, label-derived features at decision time | A backtest with lookahead shows fake profit; live trading instantly drawdown — the model was fitting a time-traveling oracle, not a strategy |
| **Data Leakage** | Train/test split applied *before* feature engineering? Target encoded into features? Scalers fit on full dataset before split? Time-series split done with shuffling? | A leaky pipeline scores 0.99 in eval and 0.55 in prod — the eval was grading the model against information it had memorized |
| **Statistical Bias** | Survivorship bias (failed entities filtered out of dataset), sampling skew, selection bias, look-ahead in labels themselves | Especially fatal in trading and finance — delisted stocks not in the dataset means every backtest is on "winners only" |
| **Fairness** | Protected attributes or *proxies* (zip code, name patterns, browser language, device model) used as features. Decision outcomes diverge by demographic group >5% | Both ethical and legal exposure (ECOA, GDPR Art. 22, EU AI Act). A proxy is still discrimination |
| **Determinism** | Random seeds set and logged? Parallelism producing race conditions? Floating-point reductions order-dependent? Wall-clock used in logic? Side effects in pure-looking functions? | A non-deterministic decision loop cannot be audited or reproduced — every postmortem becomes "we can't repro it" |
| **Explainability** | Can each decision be traced to ≥1 specific input feature with a sign (positive/negative influence)? Are SHAP/LIME/attention available for the production model? | Required for regulated industries, and required for a human to override the model when reality breaks the model's assumptions |

The CRITICAL/WARN/PASS bar per dimension is calibrated to **what fails in production**, not what's theoretically suboptimal.

### Severity discipline

- **CRITICAL** = output is materially wrong, or the algorithm cannot be safely deployed. Halt.
- **WARN** = output is likely correct but a known failure mode is unmitigated. Document and proceed only with explicit sign-off.
- **PASS** = no issues detected in this dimension on this code.

Audit fatigue is the enemy. WARNs on finance targets are escalated to CRITICAL — no exceptions for trading. A WARN never gets downgraded to PASS without an actual code fix.

### Router (per target type)

| Target | Dimensions emphasized | Verdict rule |
|---|---|---|
| **Trading** (T.1–T.9 bundle, backtests, live algos) | All 6, with Lookahead + Statistical Bias as primary | Any CRITICAL = hard block. Any WARN on Lookahead or Statistical Bias is escalated to CRITICAL |
| **ML model** (sklearn / pytorch / tensorflow training pipelines) | Data Leakage + Determinism + Fairness primary; Explainability for prod | Any CRITICAL = hard block. Fairness CRITICAL blocks regulated-industry deployment |
| **AI agent** (orchestrators, tool-using LLMs, autonomous actors) | Fairness + Explainability + Determinism primary | CRITICAL on Determinism blocks deployment — non-deterministic agent = non-auditable |
| **Crypto** (hashes, signatures, key derivation, custom protocols) | Determinism (constant-time?) + Explainability (named scheme?) primary | Hand-rolled crypto = CRITICAL by default; PASS only if it's a thin wrapper over a vetted library |
| **Ranking / scoring** (recsys, search ranking, ad ordering) | Fairness + Data Leakage primary; Statistical Bias secondary | Disparate impact >5% across protected groups = CRITICAL |
| **General algorithm** | Run all 6 | Issue WARN not CRITICAL by default; escalate only with deployment context |

### Line-reference discipline

Every non-PASS finding **must** include one of:
- A specific line number from the input (`Line 47:`)
- A specific function or method name (`in compute_signal():`)
- A specific code construct quoted verbatim (`the call to .shift(-1) on row 82`)

A finding like "there may be lookahead somewhere in the signal logic" is not a finding — it's a feeling. Reject it from the report.

### Verdict matrix

| Trading / Crypto target | Any other target |
|---|---|
| 0 CRITICAL → PASS (assuming ≤2 WARN) | 0 CRITICAL → PASS (assuming ≤2 WARN) |
| 1+ CRITICAL → **FAIL — deployment blocked** | 1 CRITICAL → **WARN — fix before deploy** |
| Any WARN on Lookahead or Statistical Bias → re-issue as CRITICAL → FAIL | 2+ CRITICAL → **FAIL — deployment blocked** |

`deployment_blocked: true` is set whenever verdict is FAIL.

---

## Output format

Always deliver all seven sections, in this order. Never deliver a verdict without the line-level findings table that backs it up.

```
## Algorithm Audit Report — [Algorithm Name / Snippet ID]

### 1. BRIEF
Auditor: algorithm-auditor v2.0 · Date: [YYYY-MM-DD] · Target: [trading | ml | agent | crypto | ranking | general]
Language: [...] · Context: [what this algorithm decides, who is affected]
Thresholds applied: [from Router]

### 2. DIMENSION MATRIX
| Dimension | Status | Finding (with line reference) |
|---|---|---|
| Lookahead Bias | 🔴/🟡/🟢 | ... |
| Data Leakage | 🔴/🟡/🟢 | ... |
| Statistical Bias | 🔴/🟡/🟢 | ... |
| Fairness | 🔴/🟡/🟢 | ... |
| Determinism | 🔴/🟡/🟢 | ... |
| Explainability | 🔴/🟡/🟢 | ... |

### 3. LINE-LEVEL FINDINGS
[One entry per non-PASS dimension. Each entry: dimension · severity · line reference · what's wrong · why it's wrong · what could break in production]

### 4. REQUIRED FIXES
[Numbered. Every CRITICAL → a concrete code edit (before → after). Every WARN → a recommended action + why it's not blocking.]

### 5. OVERALL VERDICT
🔴 FAIL / 🟡 WARN / 🟢 PASS — [one-sentence reason]
deployment_blocked: true | false

### 6. SCHEMA
[the YAML schema below, populated]

### 7. QUALITY CHECK
[the checklist, each line ticked or fixed]
```

### Output Schema

```yaml
verdict: "PASS" | "WARN" | "FAIL"
target_type: string
dimensions:
  - name: string
    status: "PASS" | "WARN" | "CRITICAL"
    finding: string
    line_reference: string
critical_count: number
warn_count: number
required_fixes:
  - severity: "CRITICAL" | "WARN"
    location: string
    before: string
    after: string
    rationale: string
deployment_blocked: boolean
```

---

## Worked example

**Input:** *"audit this Python backtest for lookahead bias and survivorship bias"* — target: trading, language: python, context: "ranks S&P 500 stocks daily, takes long position in top decile by momentum signal, used for paper trading account scheduled to go live next week."

```python
# momentum_backtest.py
import pandas as pd

def load_prices():
    # Pulled from current S&P 500 constituents, 2015-2024
    return pd.read_csv("sp500_current_members.csv", parse_dates=["date"])

def compute_signal(df):
    df["ret_20d"] = df["close"].pct_change(20)
    df["future_ret"] = df["close"].shift(-1) / df["close"] - 1   # next-day return
    df["signal"] = df["ret_20d"].rank(pct=True)
    return df

def backtest(df):
    df = compute_signal(df)
    top_decile = df[df["signal"] > 0.9]
    pnl = top_decile["future_ret"].sum()
    return pnl

prices = load_prices()
result = backtest(prices)
print(f"Backtest PnL: {result:.2%}")
```

### 1. BRIEF
Auditor: algorithm-auditor v2.0 · Date: 2026-05-15 · Target: trading
Language: python · Context: ranks S&P 500 stocks daily, takes long top-decile by 20-day momentum, going live next week
Thresholds applied: Trading — any CRITICAL = hard block; WARN on Lookahead or Statistical Bias escalates to CRITICAL

### 2. DIMENSION MATRIX

| Dimension | Status | Finding (with line reference) |
|---|---|---|
| Lookahead Bias | 🔴 CRITICAL | Line 11: `df["future_ret"] = df["close"].shift(-1) / df["close"] - 1` — next-day return is computed at signal time and the same row's `future_ret` is summed as PnL in `backtest()` (line 18). The strategy is "buy today, harvest the return I already know about." |
| Data Leakage | 🔴 CRITICAL | Line 18: PnL is computed from the *same* row that the signal was computed on. There is no separation between decision-time data and outcome-time data — `future_ret` is both feature-adjacent and label. |
| Statistical Bias | 🔴 CRITICAL → escalated from WARN | Line 5: `sp500_current_members.csv` is loaded as the universe. The 2015–2024 backtest uses *today's* S&P 500 membership — survivorship bias. Every delisted, bankrupt, or downgraded company is invisible. (Trading target — WARN auto-escalated to CRITICAL.) |
| Fairness | 🟢 PASS | No protected attributes; equities trading not a decision-on-people. |
| Determinism | 🟡 WARN | No `np.random.seed` / `random.seed` set. Pandas `.rank(pct=True)` with default ties handling is deterministic given identical input, but any future addition of resampling/bootstrapping would silently become non-reproducible. |
| Explainability | 🟢 PASS | Single feature (`ret_20d`), monotone rank — every position is traceable to a known 20-day return. |

### 3. LINE-LEVEL FINDINGS

**[CRITICAL] Lookahead Bias — line 11 (`compute_signal`)**
`df["close"].shift(-1)` pulls *tomorrow's* close into today's row. The signal at row `i` is computed *before* `future_ret[i]` is known in real life, but the backtest evaluates them on the same row simultaneously. In live trading this strategy cannot exist — you cannot know tomorrow's close at today's open. The reported PnL is a fitting artifact, not a strategy result. Expected live behavior: random or worse, near zero PnL minus transaction costs.

**[CRITICAL] Data Leakage — line 18 (`backtest`)**
`top_decile["future_ret"].sum()` is computed across the *same dataframe rows* whose `signal` was computed in `compute_signal`. There is no walk-forward step — no point in the code where signals are frozen as of date `T` and the outcome is read as of date `T+1` from a separate slice. Even if `future_ret` were dropped, any other feature derived from `future_ret` (none here, but a common downstream mistake) would carry the leak.

**[CRITICAL] Statistical Bias — line 5 (`load_prices`)**
`sp500_current_members.csv` reflects today's S&P 500 membership. Backtesting 2015–2024 with this universe pretends companies like SVB Financial, Bed Bath & Beyond, or any 2016-deleted constituent never existed in your tradable universe. Backtest PnL will be systematically inflated because the universe is conditioned on "survived to 2026." Required: a *point-in-time* membership table per trading day.

**[WARN] Determinism — file-level**
No random seed is set. Currently deterministic by accident (no stochastic ops in this code). Future additions — bootstrapped CIs, train/val split, model fitting — will silently become non-reproducible and the audit trail will degrade. Set `np.random.seed(...)` at module load and log the value in any backtest output.

### 4. REQUIRED FIXES

1. **[CRITICAL] Line 11 — remove lookahead from signal computation.**
   Before:
   ```python
   df["future_ret"] = df["close"].shift(-1) / df["close"] - 1
   df["signal"] = df["ret_20d"].rank(pct=True)
   ```
   After: compute the signal on data available as of `T`, and compute the realized return on data available as of `T+1`, **on different rows / different slices.**
   ```python
   df["signal"] = df.groupby("date")["ret_20d"].rank(pct=True)
   df["fwd_ret_1d"] = df.groupby("ticker")["close"].pct_change().shift(-1)
   # fwd_ret_1d at row T is the return realized between T and T+1, used ONLY when
   # the position was decided at or before T.
   ```

2. **[CRITICAL] Line 18 — restructure backtest to walk forward.**
   Before:
   ```python
   def backtest(df):
       df = compute_signal(df)
       top_decile = df[df["signal"] > 0.9]
       pnl = top_decile["future_ret"].sum()
       return pnl
   ```
   After: iterate over rebalance dates, freeze positions at each date, sum the *next* period's realized returns for those frozen positions.
   ```python
   def backtest(df, rebalance_freq="W"):
       df = compute_signal(df)
       dates = df["date"].drop_duplicates().sort_values()
       pnl = 0.0
       for t in dates:
           positions = df[(df["date"] == t) & (df["signal"] > 0.9)]["ticker"]
           realized = df[(df["date"] > t) & (df["ticker"].isin(positions))]
           realized = realized.groupby("ticker").head(1)   # next available row
           pnl += realized["fwd_ret_1d"].sum() / len(positions)
       return pnl
   ```

3. **[CRITICAL] Line 5 — replace current-membership file with point-in-time membership.**
   Source a point-in-time S&P 500 constituent table (Compustat, CRSP, Norgate, Sharadar). Load membership *as of each trading date* and intersect with the price universe at that date. Without this, no amount of fixing #1 and #2 makes the backtest honest.
   ```python
   def load_prices():
       prices = pd.read_csv("sp500_prices_full_history.csv", parse_dates=["date"])
       membership = pd.read_csv("sp500_pit_membership.csv", parse_dates=["date"])
       return prices.merge(membership, on=["date", "ticker"], how="inner")
   ```

4. **[WARN] File-level — set and log a random seed.**
   Add at the top of the module:
   ```python
   import numpy as np, random
   SEED = 42
   np.random.seed(SEED); random.seed(SEED)
   ```
   Log `SEED` alongside any backtest result so future runs are bit-reproducible.

### 5. OVERALL VERDICT
🔴 **FAIL — deployment blocked.** Three CRITICAL findings in a trading algorithm scheduled to go live in 7 days: the backtest result as reported is invalid (lookahead + leakage) and the universe is survivorship-biased. Do not paper-trade or live-trade until fixes 1–3 land and the backtest is re-run.
deployment_blocked: true

### 6. SCHEMA

```yaml
verdict: "FAIL"
target_type: "trading"
dimensions:
  - name: "Lookahead Bias"
    status: "CRITICAL"
    finding: "future_ret computed via shift(-1) and used same-row as PnL"
    line_reference: "line 11 (compute_signal) + line 18 (backtest)"
  - name: "Data Leakage"
    status: "CRITICAL"
    finding: "Signal and outcome read from same dataframe row; no walk-forward"
    line_reference: "line 18 (backtest)"
  - name: "Statistical Bias"
    status: "CRITICAL"
    finding: "Universe = current S&P 500 membership applied to 2015-2024 history (survivorship)"
    line_reference: "line 5 (load_prices)"
  - name: "Fairness"
    status: "PASS"
    finding: "No protected attributes; not a decision on people"
    line_reference: ""
  - name: "Determinism"
    status: "WARN"
    finding: "No random seed set; deterministic only by accident"
    line_reference: "file-level"
  - name: "Explainability"
    status: "PASS"
    finding: "Single monotone feature; positions traceable to ret_20d"
    line_reference: ""
critical_count: 3
warn_count: 1
required_fixes:
  - severity: "CRITICAL"
    location: "line 11"
    before: 'df["future_ret"] = df["close"].shift(-1) / df["close"] - 1'
    after: 'df["fwd_ret_1d"] = df.groupby("ticker")["close"].pct_change().shift(-1)  # used only at T+1'
    rationale: "Forbid future data at signal time; realize returns only from later rows"
  - severity: "CRITICAL"
    location: "line 18"
    before: 'pnl = top_decile["future_ret"].sum()'
    after: "walk-forward loop over rebalance dates; freeze positions at T, sum realized fwd_ret_1d at T+1"
    rationale: "Separate decision time from outcome time"
  - severity: "CRITICAL"
    location: "line 5"
    before: 'pd.read_csv("sp500_current_members.csv", ...)'
    after: "merge prices with point-in-time membership table per date"
    rationale: "Eliminate survivorship bias"
  - severity: "WARN"
    location: "file-level"
    before: "no seed"
    after: "np.random.seed(42); random.seed(42); log SEED with results"
    rationale: "Reproducibility for future stochastic additions"
deployment_blocked: true
```

### 7. QUALITY CHECK
- All 6 dimensions scored ✅
- Every non-PASS has a line reference ✅
- Every CRITICAL has a concrete before → after fix ✅
- Every WARN has a recommended action + rationale ✅
- Verdict matches the verdict matrix (trading + 3 CRITICAL = FAIL, deployment_blocked: true) ✅
- WARN on Statistical Bias auto-escalated to CRITICAL because target is trading ✅
- No abstract findings; every claim points at code ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full audit | Skill stopped after the dimension table | Step 7 forbids shipping without line-level findings + concrete fixes + verdict + schema; every section fully written |
| Findings have no line references ("possible lookahead somewhere") | Audit by vibe instead of by reading code | Reject any finding without a line, function, or quoted construct — replace with PASS if no evidence found |
| Lookahead missed in indirect assignment | Only checking variable names | Walk the data-flow graph — a variable can carry future data through a chain of derived columns |
| WARN downgraded to PASS without a code fix | Audit fatigue / pressure to ship | A WARN converts to PASS only when the fix lands. Trading WARNs on Lookahead/Statistical Bias auto-escalate to CRITICAL |
| Fairness audit skipped on "non-user-facing" systems | Scope creep | Fairness applies to any system affecting resource allocation, credit, ranking, or selection — not just user-facing UI |
| Hand-rolled crypto rated PASS | Reviewer assumed the library was a library | Hand-rolled crypto is CRITICAL by default; PASS only when it's a thin wrapper over a vetted primitive |
| Survivorship bias missed because data "looks complete" | Reviewer didn't ask where the universe came from | Always ask: is the entity list *point-in-time* or *current*? Any current-list backtest is CRITICAL on a trading target |
| Audit bypassed under time pressure | Safety gate circumvented | T.7 execution checks for an audit PASS in context — no audit = no execution. This is structural, not procedural |
| Fix is "consider auditing this further" | Fix-writer offloaded the work back to reader | A fix is a concrete code edit (before → after) or a concrete action (load this file, set this seed) — never an instruction to do more audit |

---

## Quality check

- All 6 dimensions are scored (PASS / WARN / CRITICAL) — no dimension omitted
- Every non-PASS finding cites a specific line number, function name, or quoted code construct
- Every CRITICAL has a before → after code edit, not generic advice
- Every WARN has a recommended action and a rationale for why it's not blocking
- Verdict matches the verdict matrix for the declared target_type
- For trading or crypto targets, any WARN on Lookahead or Statistical Bias has been escalated to CRITICAL
- The YAML schema is fully populated, including `deployment_blocked`
- The report references the actual input code — not generic placeholders

---

## Integration

**Standalone** — produces a complete audit alone. Optionally:
- Feeds into: T.7 trading execution (must PASS before any live trade), `ml-ops-pipeline` deploy step (gates the model promotion), `code-review-pr` (attached as a finding when the PR touches algorithmic logic).
- Fed by: any algorithm, model, or agent snippet from any bundle. Pairs well with `owasp-security-checklist` for web-app code paths and `sentinel-debugging-matrix` when an audit-flagged bug shows up in production.

# SKILL 3.16 — RECON-OSINT
