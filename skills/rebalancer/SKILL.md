---
name: rebalancer
description: "Detects portfolio drift and generates minimum tax-aware trade set to restore target weights."
---

# rebalancer

> **Tier A — claude-opus-4-6.** Finance is Tier A. Never downgrade.

Detects portfolio drift from target weights, generates the minimum set of trades to restore target allocation, coordinates with tax-harvester for tax-aware execution, and gates the plan through risk-aggregator before any trade is proposed.

## Activation Triggers

- User asks if portfolio needs rebalancing
- Scheduled periodic check (monthly / quarterly)
- Any position drifts > 5% from target weight (threshold trigger)
- `portfolio-allocator` (F.1) updates target weights after a re-optimisation
- After a major market move (>10% in any position)

## Step-by-Step Instructions

**Step 1 — Load current weights and target weights.** Fetch current position values (from user or yfinance). Load target weights from last `portfolio-allocator` (F.1) output. Compute drift per asset:
```python
drift = current_weight - target_weight  # positive = overweight, negative = underweight
```
If all |drift| < 2% → `NO_REBALANCE_NEEDED`. Return. Do not trade unnecessarily.

**Step 2 — Threshold check.** Apply rebalancing trigger rules:
- Any single asset drift > 5% → trigger rebalance for that asset
- Total portfolio drift (sum of |drift|) > 10% → trigger full rebalance
- Periodic schedule hit (monthly/quarterly) → trigger regardless of drift magnitude
If no trigger fires → return `NO_REBALANCE_NEEDED` with next check date.

**Step 3 — Generate minimum trade set.** Calculate buy/sell amounts to restore target weights. Prefer: sell overweight positions first (generates cash), then buy underweight. Minimise number of trades — combine adjacent small drifts if total trade < $100 (not worth the cost). Express trades as: asset, direction, dollar amount, estimated shares.

**Step 4 — Tax-harvester coordination.** Pass each sell trade to `tax-harvester` (F.3): if the sell position has an unrealised loss → harvest it. If the sell has an unrealised gain → check if it can be deferred (underweight position can be funded by new cash instead of selling). Receive harvest-adjusted trade list from F.3.

**Step 5 — Risk-aggregator gate.** Pass post-rebalance target weights to `risk-aggregator` (F.5). If verdict is RISK_HIGH → pause rebalance, surface to user with explanation. If CLEARED or RISK_ELEVATED → proceed.

**Step 6 — Emit rebalance plan.** Output trade-by-trade plan with tax notes. Do not execute — output is a proposal for user review and broker execution.

## Output Format

```
REBALANCE PLAN — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Trigger:  [Drift threshold | Periodic | Manual]
Drift summary: max drift [N]% ([asset]), total drift [N]%

TRADES REQUIRED:
Action  Asset     Current%  Target%  Drift   Trade $    Tax Note
──────  ────────  ────────  ───────  ──────  ─────────  ────────────────
SELL    BTC-USD   23.0%     18.0%    +5.0%   -$3,200    HARVEST ✅ (-$800 loss)
BUY     TLT       17.0%     20.0%    -3.0%   +$1,900    No action
BUY     GLD       18.0%     20.0%    -2.0%   +$1,300    No action
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Net trades: 3  |  Total volume: $6,400
Tax harvest: $800 loss realised → est. $120 tax saving
Risk-aggregator post-rebalance: CLEARED ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️  This is a proposal only. Execute at your broker. Confirm tax implications with CPA.
```

## Integration Hooks

**Pipeline:** F.6 is the execution coordinator — calls F.3 (tax) + F.5 (risk) before emitting plan; triggers F.1 re-optimisation if weights need refreshing
**Feeds into:** user (trade proposal); `tax-harvester` (F.3) receives sell list; `risk-aggregator` (F.5) receives post-trade weights
**Fed by:** `portfolio-allocator` (F.1) provides target weights; periodic schedule or user trigger
`- **rebalancer** (F.6) — Drift-triggered rebalancing: minimum trade set, tax-harvester coordination, risk-aggregator gate, proposal-only output. Tags: #finance #rebalance #portfolio #drift`

## Garbage Ledger

**Failure Mode 1 — Over-trading on small drift.** Symptom: rebalancer triggers on 1% drift — generates transaction costs that exceed any benefit. Fix: Step 1 returns `NO_REBALANCE_NEEDED` if all |drift| < 2%; Step 3 skips trades < $100 in value.

**Failure Mode 2 — Rebalancing into a falling market.** Symptom: rebalancer mechanically buys more of an asset that is in a sustained downtrend — dollar-cost-averaging into a loser. Fix: Step 5's risk-aggregator check catches extreme scenarios; additionally, if the underweight asset has declined > 30% since last rebalance, surface a warning and require user confirmation before buying.

**Failure Mode 3 — Tax consequences ignored.** Symptom: rebalancer sells a position with a large short-term gain — generates unexpected tax bill. Fix: Step 4 tax-harvester coordination is mandatory; every sell is reviewed for tax impact before inclusion in the trade plan.

**Failure Mode 4 — Executing the proposal directly.** Symptom: agent attempts to place trades via Alpaca or broker API after generating the plan. Forbidden — rebalancer is proposal-only. Fix: output always states "proposal only — execute at your broker"; no broker API calls are permitted from this skill.

**Failure Mode 5 — Target weights not refreshed.** Symptom: rebalancer aligns to 6-month-old target weights that no longer reflect current risk tolerance or market conditions. Fix: if last F.1 output is > 90 days old, prompt user to re-run `portfolio-allocator` before rebalancing; do not rebalance against stale targets.
