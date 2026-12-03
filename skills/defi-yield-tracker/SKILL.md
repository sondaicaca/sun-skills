---
name: defi-yield-tracker
description: "Aggregates DeFi yields across protocols and surfaces risk-adjusted APY opportunities."
---

# defi-yield-tracker

> **Tier A — claude-opus-4-6.** Finance is Tier A. Never downgrade.

## Local floor (runtime-adapter)

Aggregates DeFi yield opportunities across protocols, scores each by risk-adjusted APY, and surfaces the top opportunities with protocol risk flags before any capital commitment.

## Activation Triggers

- User asks where to stake, lend, or provide liquidity for best returns
- User wants to compare APY across DeFi protocols (Aave, Compound, Curve, etc.)
- User asks about impermanent loss, lending rates, or farming rewards
- User wants to know protocol-level risk before committing capital
- `onchain-analyst` (F.4) detects an idle wallet balance and suggests yield opportunities

## Step-by-Step Instructions

**Step 1 — Define search parameters.** Collect: asset(s) to deploy (ETH, USDC, BTC, etc.), minimum TVL threshold (default: $10M — below this, rug risk is high), minimum APY floor (user-defined, default: 3%), chain preference (Ethereum, Arbitrum, Base, Solana, etc.), risk tolerance (low/medium/high).

**Step 2 — Fetch live yield data from DeFiLlama.** DeFiLlama pools API requires no key:
```python
import requests

# Get all pools, filter by asset and chain
resp = requests.get("https://yields.llama.fi/pools")
pools = resp.json()["data"]

# Filter: asset match + TVL threshold + APY floor
filtered = [
    p for p in pools
    if asset.upper() in p.get("symbol", "").upper()
    and p.get("tvlUsd", 0) >= 10_000_000
    and p.get("apy", 0) >= min_apy
    and (chain is None or p.get("chain", "").lower() == chain.lower())
]
```

**Step 3 — Score each opportunity by risk-adjusted APY.** Apply risk multipliers:

| Risk Factor | Multiplier |
|---|---|
| TVL > $500M | 1.0× (full APY) |
| TVL $50M–$500M | 0.85× |
| TVL $10M–$50M | 0.65× |
| Audited protocol (known) | 1.0× |
| Unaudited / new protocol | 0.40× |
| Stablecoin pair (no IL) | 1.0× |
| Volatile pair (IL risk) | 0.75× |

Risk-adjusted APY = raw APY × TVL_multiplier × audit_multiplier × IL_multiplier. Sort by risk-adjusted APY descending. Surface top 5.

**Step 4 — Route to onchain-analyst for wallet verification.** Before recommending deposit, call `onchain-analyst` (F.4) to: confirm user holds the asset in wallet, check protocol contract address against known-safe list, flag if protocol had exploits in past 12 months. If F.4 returns `PROTOCOL_FLAGGED` → remove from recommendations.

**Step 5 — Emit ranked opportunities with risk flags.**

## Output Format

```
DEFI YIELD OPPORTUNITIES — [asset] on [chain] — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Rank  Protocol       Pool            Raw APY  Adj APY  TVL       Risk
────  ─────────────  ──────────────  ───────  ───────  ────────  ────
1     Aave v3        USDC            5.2%     5.2%     $2.1B     LOW
2     Compound III   USDC            4.8%     4.8%     $890M     LOW
3     Curve          3pool           4.1%     3.5%     $320M     MED  (IL)
4     Pendle         USDC-26DEC      8.3%     4.2%     $42M      MED
5     [unknown]      USDC-X         22.0%     8.8%     $12M      HIGH ⚠️
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️  Rank 5: Unaudited protocol — HIGH risk. Confirm with onchain-analyst before deposit.
Recommendation: Ranks 1–2 for low risk | Rank 3–4 for moderate yield seekers
```

## Integration Hooks

**Pipeline:** F.2 → F.4 (onchain verify) → F.5 (risk roll-up before capital commit)
**Feeds into:** `onchain-analyst` (F.4) at Step 4 for protocol safety check
**Fed by:** User direct request; `portfolio-allocator` (F.1) when yield-bearing assets are in scope
`- **defi-yield-tracker** (F.2) — DeFiLlama-powered yield aggregation: risk-adjusted APY scoring, protocol risk flags, IL detection, onchain-analyst integration. Tags: #finance #defi #yield #web3`

## Garbage Ledger

**Failure Mode 1 — APY chasing into rug pulls.** Symptom: user deposits into 200% APY pool that drains overnight. Fix: Step 1's TVL minimum ($10M) and Step 3's unaudited multiplier (0.40×) make high-risk pools unattractive by risk-adjusted score. Never surface protocols below TVL threshold regardless of APY.

**Failure Mode 2 — Impermanent loss ignored.** Symptom: user earns 8% APY in a volatile LP but loses 15% to IL on asset price divergence — net negative. Fix: Step 3 applies 0.75× multiplier to all non-stablecoin pairs; output must explicitly label IL-exposed pools.

**Failure Mode 3 — Stale APY data.** Symptom: DeFiLlama API returns yesterday's rates; protocol has since changed rewards. Fix: always call the API fresh (Step 2); never cache yield data. If API response is > 4 hours old (check `updated` field in response) → re-fetch.

**Failure Mode 4 — Skipping onchain-analyst protocol check.** Symptom: recommended protocol was exploited 3 months ago but still shows on DeFiLlama. Fix: Step 4's F.4 call is mandatory — F.4 cross-references known exploit history. Bypassing it is forbidden regardless of APY attractiveness.

**Failure Mode 5 — Chain bridge risk ignored.** Symptom: user deploys to Arbitrum pool but holds ETH on mainnet — bridge risk not surfaced. Fix: if recommended pool is on a different chain than user's current holdings (from F.4 wallet check), surface bridge risk warning and estimated bridge cost before output.

# SKILL F.3 — TAX-HARVESTER
