---
name: portfolio-allocator
description: "Constructs a multi-asset portfolio via MPT optimisation with target weights and risk profile."
---

# portfolio-allocator

> **Tier A — claude-opus-4-6.** Finance is Tier A. Never downgrade.

> **Runtime-agnostic** — output is a portable MPT_ALLOCATION_PLAN usable with any LLM including a local model (Ollama/LM-Studio); no hosted dependency. The optimisation reasons over supplied prices (free Yahoo/CoinGecko are interchangeable inputs, not a core dependency), so it runs offline.

Constructs a multi-asset portfolio using Modern Portfolio Theory (MPT) with user-defined constraints — risk tolerance, asset universe, concentration limits — and outputs target weights with expected return/risk profile.

## Activation Triggers

- User asks how to allocate capital across multiple assets or asset classes
- User provides a list of tickers/assets and wants optimal weights
- User wants to know how much crypto, equities, bonds, or cash to hold
- User asks about diversification, efficient frontier, or Sharpe-maximizing portfolio
- `rebalancer` (F.6) requests a fresh allocation after drift exceeds threshold
- User specifies a risk tolerance (conservative / moderate / aggressive)

## Step-by-Step Instructions

**Step 1 — Define the universe and constraints.** Collect: asset list (tickers, coins, ETFs), risk tolerance (1–10 scale or conservative/moderate/aggressive), max concentration per asset (default: 30%), any forced allocations (e.g., "minimum 10% cash"), investment horizon (months/years). Reject any universe under 3 assets — MPT requires minimum 3 for diversification math.

**Step 2 — Fetch historical return data.** Pull 2 years of daily closing prices via `yfinance`:
```python
import yfinance as yf
import numpy as np, pandas as pd

tickers = ["SPY", "BTC-USD", "GLD", "TLT"]
prices = yf.download(tickers, period="2y")["Adj Close"]
returns = prices.pct_change().dropna()
```
For crypto assets not on Yahoo Finance, use CoinGecko `/coins/{id}/market_chart` (free, no key).

**Step 3 — Compute covariance matrix and expected returns.** Use annualised figures:
```python
mu = returns.mean() * 252          # expected annual return per asset
cov = returns.cov() * 252          # annualised covariance matrix
```
Flag any asset with annualised volatility > 80% as HIGH_RISK — require explicit user confirmation before including.

**Step 4 — Run mean-variance optimisation.** Maximise Sharpe ratio subject to constraints:
```python
from scipy.optimize import minimize

def neg_sharpe(w, mu, cov, rf=0.05):
    p_ret = w @ mu
    p_vol = np.sqrt(w @ cov @ w)
    return -(p_ret - rf) / p_vol

n = len(tickers)
constraints = [{"type": "eq", "fun": lambda w: w.sum() - 1}]
bounds = [(0.0, 0.30)] * n   # 0–30% per asset, adjust per user constraint
w0 = np.ones(n) / n

result = minimize(neg_sharpe, w0, args=(mu, cov),
                  method="SLSQP", bounds=bounds, constraints=constraints)
weights = result.x
```
If optimiser fails to converge → fall back to equal-weight allocation and flag `OPTIMISER_FALLBACK`.

**Step 5 — Compute portfolio metrics and route to risk-aggregator.** Calculate: expected annual return, expected annual volatility, Sharpe ratio (rf = 5%), max drawdown estimate (95th percentile). Pass weights to `risk-aggregator` (F.5) for cross-portfolio VaR check. If F.5 returns `BLOCKED` → reduce highest-volatility weight by 5% and retry once. If still blocked → surface to user.

**Step 6 — Emit allocation report.**

## Output Format

```
PORTFOLIO ALLOCATION — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Asset          Weight    Exp. Return   Volatility
─────────────────────────────────────────────────
SPY            42.0%       12.1%         14.2%
BTC-USD        18.0%       38.4%         72.1%  ⚠️ HIGH VOL
GLD            20.0%        6.2%          9.8%
TLT            20.0%        4.1%         11.3%
─────────────────────────────────────────────────
Portfolio      100.0%      13.8%         11.2%
Sharpe ratio:  0.79  |  Max drawdown est: -18.4%
Risk profile:  MODERATE ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Risk-aggregator: CLEARED
Next rebalance check: F.6 (30-day drift trigger)
```

## Integration Hooks

**Pipeline:** F.1 → F.5 (risk check) → F.6 (sets drift baselines for rebalancer)
**Feeds into:** `risk-aggregator` (F.5) at Step 5; `rebalancer` (F.6) receives target weights as baseline
**Fed by:** `rebalancer` (F.6) when drift triggers fresh allocation; user direct request
`- **portfolio-allocator** (F.1) — MPT-based multi-asset allocation: efficient frontier, Sharpe maximisation, concentration limits, risk-aggregator integration. Tags: #finance #portfolio #MPT`

## Garbage Ledger

**Failure Mode 1 — Optimiser overfits to historical data.** Symptom: allocation heavily concentrates in the asset that happened to have the best Sharpe in the lookback window. Cause: unconstrained optimisation on short history. Fix: enforce 30% max concentration per asset (Step 4 bounds) and use 2-year minimum history (Step 2).

**Failure Mode 2 — Crypto volatility ignored.** Symptom: optimiser assigns 50%+ to BTC because of high historical return, destroying portfolio stability. Fix: Step 3's HIGH_RISK flag (vol > 80%) requires explicit user confirmation before inclusion; default max weight for HIGH_RISK assets is 20%.

**Failure Mode 3 — Stale price data used.** Symptom: allocation based on prices from days ago — misses recent regime change. Cause: yfinance cache not cleared. Fix: always call `yf.download()` with `auto_adjust=True` and `progress=False` fresh per session; never cache price data across sessions.

**Failure Mode 4 — Risk-aggregator bypass.** Symptom: allocation ships without cross-portfolio VaR check — new position blows portfolio-level risk. Fix: Step 5 F.5 call is mandatory. If F.5 is unavailable → surface `RISK_CHECK_UNAVAILABLE` and halt until resolved.

**Failure Mode 5 — Forced allocation violates optimality silently.** Symptom: user says "minimum 10% cash" but output shows 0% cash — forced constraint was dropped. Cause: constraint not wired to scipy bounds correctly. Fix: validate that every forced allocation appears in output weights before emitting; if not → abort and surface constraint violation.

# SKILL F.2 — DEFI-YIELD-TRACKER
