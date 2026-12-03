---
name: risk-aggregator
description: "Rolls up cross-portfolio risk into a VaR figure with stress-test results and gate verdict."
---

# risk-aggregator

> **Tier A — claude-opus-4-6.** Finance is Tier A. Never downgrade.

Rolls up risk across all portfolios and DeFi positions into a single VaR figure, stress-tests against historical scenarios, and gates capital deployment when aggregate risk exceeds threshold — the financial equivalent of T.6 RISK but operating at the full-portfolio level.

## Activation Triggers

- `portfolio-allocator` (F.1) routes here before emitting final allocation
- `defi-yield-tracker` (F.2) routes here before capital commitment recommendation
- User asks for total risk exposure across all accounts
- User asks "how much could I lose in a crash"
- Any Finance bundle skill requests a risk clearance before output

## Step-by-Step Instructions

**Step 1 — Collect all positions.** Aggregate holdings from: equity portfolio (from F.1), DeFi positions (from F.2/F.4), trading positions (from T.6 if available), cash. Express every position as: asset, quantity, current value USD, asset class (equity/crypto/DeFi/bond/cash).

**Step 2 — Compute portfolio-level volatility.** Fetch price history for all assets (yfinance for equities, CoinGecko for crypto). Build combined covariance matrix. Compute:
```python
portfolio_vol = np.sqrt(weights @ cov_matrix @ weights) * np.sqrt(252)
portfolio_value = sum of all position values
```

**Step 3 — Calculate Value at Risk (VaR).** Use historical simulation (1 year of daily returns):
```python
portfolio_returns = (returns * weights).sum(axis=1)
var_95 = np.percentile(portfolio_returns, 5) * portfolio_value   # 95% VaR
var_99 = np.percentile(portfolio_returns, 1) * portfolio_value   # 99% VaR
```
Express as: "With 95% confidence, maximum 1-day loss is $X."

**Step 4 — Stress test against 3 scenarios.** Apply historical scenario shocks to current portfolio:
- **2020 COVID crash:** -34% equities, -50% crypto, -10% bonds over 33 days
- **2022 rate shock:** -20% equities, -65% crypto, -15% bonds over 12 months
- **2008 GFC:** -57% equities, N/A crypto, +10% bonds (flight to safety)
Compute portfolio loss under each scenario.

**Step 5 — Gate decision.** Apply thresholds:
- VaR(95) > 15% of total portfolio value → `RISK_ELEVATED` — surface to user, continue
- VaR(99) > 25% of total portfolio value → `RISK_HIGH` — require user confirmation before proceeding
- Any single scenario loss > 40% → `STRESS_CRITICAL` — surface scenario detail, recommend de-risking
- All clear → `CLEARED`

## Output Format

```
RISK AGGREGATOR — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total portfolio value:  $[N]
Portfolio volatility:   [N]% annualised

Value at Risk:
  VaR(95) 1-day:  $[N]  ([N]% of portfolio)
  VaR(99) 1-day:  $[N]  ([N]% of portfolio)

Stress tests:
  2020 COVID crash:  -$[N]  (-[N]%)
  2022 rate shock:   -$[N]  (-[N]%)
  2008 GFC:          -$[N]  (-[N]%)

Concentration:
  Largest position:  [asset] — [N]%
  Asset class:       Equity [N]% | Crypto [N]% | DeFi [N]% | Cash [N]%
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
VERDICT: [CLEARED ✅ | RISK_ELEVATED ⚠️ | RISK_HIGH 🔴 | STRESS_CRITICAL 🔴]
```

## Integration Hooks

**Pipeline:** F.5 is the risk gate for the entire Finance bundle — called by F.1, F.2, F.6 before capital deployment
**Feeds into:** calling skill receives CLEARED / RISK_ELEVATED / RISK_HIGH / STRESS_CRITICAL
**Fed by:** F.1 (portfolio weights), F.2 (DeFi positions), F.4 (onchain holdings), T.6 (trading positions if available)
`- **risk-aggregator** (F.5) — Cross-portfolio VaR + stress testing: 95/99% VaR, 3-scenario historical simulation, capital deployment gate. Tags: #finance #risk #var #portfolio-risk`

## Garbage Ledger

**Failure Mode 1 — DeFi positions excluded from VaR.** Symptom: risk looks manageable but DeFi exposure has hidden smart contract + IL risk not captured in price history. Fix: Step 1 explicitly includes DeFi positions; DeFi assets with < 1 year of price history use 80% annualised volatility assumption as conservative floor.

**Failure Mode 2 — Correlation assumed to be zero.** Symptom: crypto and equities modelled as independent — dramatically underestimates portfolio risk during correlated crashes. Fix: Step 2 uses the actual covariance matrix from joint price history; never assume zero correlation between asset classes.

**Failure Mode 3 — Stress test scenarios not updated.** Symptom: scenarios are static and don't reflect current rate environment or new risk factors. Fix: Step 4 scenarios are hardcoded historical events — always label them with date context; supplement with a user-specified custom scenario if portfolio has non-standard exposures.

**Failure Mode 4 — RISK_HIGH verdict bypassed.** Symptom: calling skill ignores RISK_HIGH and proceeds to capital deployment. Fix: RISK_HIGH requires explicit user confirmation message before the calling skill may proceed — this is enforced in F.1 Step 5 and F.2 Step 4; bypassing is a contract violation.

**Failure Mode 5 — Single-account view only.** Symptom: user has brokerage + crypto wallet + DeFi — risk checked only on brokerage. Fix: Step 1 explicitly requests all accounts; if user provides only one account, surface: "Are there other accounts to include? Risk-aggregator requires full portfolio view for accurate VaR."

# SKILL F.6 — REBALANCER
