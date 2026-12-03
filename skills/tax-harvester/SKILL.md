---
name: tax-harvester
description: "Identifies harvest candidates, enforces wash-sale compliance, and calculates net tax savings."
---

# tax-harvester

> **Tier A — claude-opus-4-6.** Finance is Tier A. Never downgrade.

Identifies tax-loss harvesting opportunities in a portfolio, calculates net tax savings, enforces wash-sale rule compliance, and proposes replacement assets — without disrupting target allocation.

## Activation Triggers

- User asks how to reduce capital gains tax
- User has unrealised losses and wants to know if harvesting makes sense
- Year-end tax planning session
- `rebalancer` (F.6) triggers a sell and asks if harvest is possible on the exit position
- User holds crypto with large unrealised losses (note: wash-sale does not apply to crypto in most jurisdictions — flag this)

## Step-by-Step Instructions

**Step 1 — Load portfolio positions and cost basis.** Request from user: each position's purchase date, purchase price (cost basis), current price, and quantity. Calculate unrealised gain/loss per position:
```
unrealised_pnl = (current_price - cost_basis) * quantity
short_term = purchase_date within 365 days  → taxed as ordinary income
long_term  = purchase_date > 365 days       → taxed at LTCG rate (0/15/20%)
```

**Step 2 — Identify harvest candidates.** Flag positions where: unrealised loss > $500 (below this, transaction costs may exceed benefit) AND holding period > 31 days (wash-sale lookback window) AND position is not already scheduled for rebalancer sale. Sort by largest absolute loss first.

**Step 3 — Enforce wash-sale rule.** For each harvest candidate (equities and ETFs only — crypto exempt in most jurisdictions):
- Check if an identical or "substantially identical" security was purchased within 30 days before or after the planned sale date
- If wash-sale triggered → loss is disallowed; skip this candidate or delay sale
- Rule: do NOT repurchase the same security within 31 days of harvest sale

**Step 4 — Propose replacement assets.** For each harvested position, identify a replacement that: maintains similar market exposure, is NOT substantially identical to the sold security, is available to purchase immediately. Examples: sell SPY → buy IVV or VOO (different ETF, same exposure); sell BTC → buy ETH (no wash-sale for crypto).

**Step 5 — Calculate net tax savings.** For each harvest:
```
tax_saving = |unrealised_loss| × applicable_tax_rate
transaction_cost = brokerage_fee × 2  (sell + rebuy)
net_saving = tax_saving - transaction_cost
```
Only recommend harvest if net_saving > $0. Surface the total net tax saving across all candidates.

**Step 6 — Emit harvest plan with wash-sale compliance checklist.**

## Output Format

```
TAX HARVEST PLAN — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Position   Loss      Tax Rate  Tax Saving  Replacement    Wash-Sale?
─────────  ────────  ────────  ──────────  ─────────────  ──────────
SPY        -$4,200   15% LTCG  $630        IVV            CLEAR ✅
NVDA       -$1,800   37% ST    $666        AMD            CLEAR ✅
XYZ Corp   -$950     15% LTCG  $143        SKIP (< $500 net)
─────────────────────────────────────────────────────────────────────
Total net tax saving: $1,296
Transaction costs:    -$20
Net benefit:          $1,276
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️  Wash-sale window: do not rebuy SPY/NVDA before [date + 31 days]
⚠️  This is financial analysis, not tax advice. Confirm with a CPA.
```

## Integration Hooks

**Pipeline:** triggered by F.6 (rebalancer exit events) or user direct request
**Feeds into:** `rebalancer` (F.6) — harvest sales coordinated with rebalance trades to minimise transactions
**Fed by:** `portfolio-allocator` (F.1) provides current weights; user provides cost basis
`- **tax-harvester** (F.3) — Tax-loss harvesting: wash-sale enforcement, replacement asset proposals, net saving calculation, crypto exemption awareness. Tags: #finance #tax #tax-loss-harvesting`

## Garbage Ledger

**Failure Mode 1 — Wash-sale triggered unknowingly.** Symptom: user sells SPY at a loss then buys SPY the next day — loss disallowed, tax benefit destroyed. Fix: Step 3 checks 30-day window before AND after sale date; replacement must be confirmed non-identical before harvest is approved.

**Failure Mode 2 — Harvesting short-term losses at wrong rate.** Symptom: user harvests a short-term loss to offset a long-term gain — suboptimal (ST loss offsets LTCG at lower rate first). Fix: Step 5 calculates net saving using the correct applicable rate per holding period; always match ST losses to ST gains first, LT losses to LT gains first.

**Failure Mode 3 — Transaction costs ignored.** Symptom: harvest saves $80 in tax but costs $60 in brokerage fees per leg — net $20 gain, not worth the complexity. Fix: Step 5 deducts transaction costs; positions with net saving < $0 are skipped with explanation.

**Failure Mode 4 — Crypto wash-sale assumption.** Symptom: user assumes crypto harvest is exempt → IRS guidance changes → unexpected disallowance. Fix: output always includes caveat that crypto wash-sale rules vary by jurisdiction and are subject to change; recommend CPA confirmation for crypto harvests above $5K.

**Failure Mode 5 — Harvest disrupts target allocation.** Symptom: harvesting SPY leaves user underweight equities for 31 days — misses a rally. Fix: Step 4 replacement asset is selected immediately to maintain exposure; the sell and rebuy are coordinated same-day to minimise allocation drift.

# SKILL F.4 — ONCHAIN-ANALYST
