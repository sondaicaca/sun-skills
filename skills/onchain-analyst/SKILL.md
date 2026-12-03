---
name: onchain-analyst
description: "Analyses on-chain wallet holdings, transaction history, and protocol safety flags."
---

# onchain-analyst

> **Tier A — claude-opus-4-6.** Finance is Tier A. Never downgrade.

## Local floor (runtime-adapter)
Etherscan/DeBank chain APIs are the CEILING for live chain reads, not a dependency. Floor: a **local archive/full node** (or a **cached corpus** of prior pulls) queried **offline** via a **local fallback** — routed by `capability_router.py` (probe → best reachable → degrade to floor when no key/network). On the floor, holdings/safety analysis runs over locally-held chain data and a **local model** (Ollama/LM-Studio); cite `_tools/LOCAL-FLOOR.md`. Pattern `runtime-adapter-mandate` + `local-model-fallback`. Degraded output is honest (bounded to cached blocks), never a hard fail.

Analyses on-chain wallet holdings, transaction history, and protocol safety for a given address — surfacing risk flags before any capital is committed to DeFi protocols.

## Activation Triggers

- User provides a wallet address and asks for holdings breakdown
- `defi-yield-tracker` (F.2) requests protocol safety check before recommending a pool
- User asks if a smart contract or protocol is safe to interact with
- User wants to understand their on-chain exposure across chains and protocols
- User asks about a specific token contract's legitimacy

## Step-by-Step Instructions

**Step 1 — Classify the request.** Determine mode: (a) wallet analysis — user provides address, wants holdings; (b) protocol safety check — F.2 or user provides contract address, wants risk flags; (c) transaction history — user wants recent activity summary.

**Step 2 — Fetch wallet holdings (mode a).** Use DeBank API (free, no key for read-only):
```python
import requests
addr = "0x..."
resp = requests.get(f"https://openapi.debank.com/v1/user/all_token_list?id={addr}")
tokens = resp.json()
# Filter dust (< $10 value) to reduce noise
holdings = [t for t in tokens if t.get("amount", 0) * t.get("price", 0) > 10]
```
Group by chain. Calculate total portfolio value. Flag any token with no CoinGecko listing as UNVERIFIED.

**Step 3 — Protocol safety check (mode b).** For smart contracts, check:
- Etherscan verification: `GET /api?module=contract&action=getsourcecode&address={addr}` — unverified source = HIGH RISK
- Known exploit history: cross-reference against DeFiLlama hacks list (`GET https://defillama.com/hacks` — free)
- Contract age: deployed < 90 days = NEW_CONTRACT flag
- Proxy pattern: upgradeable proxies introduce admin key risk — flag if detected

**Step 4 — Fetch transaction history (mode c).** Use Etherscan:
```python
url = f"https://api.etherscan.io/api?module=account&action=txlist&address={addr}&sort=desc&apikey={key}"
# Free tier: 5 calls/sec, 10K transactions max
txs = requests.get(url).json()["result"][:50]  # last 50 transactions
```
Summarise: total tx count, most-interacted protocols, largest transfers, any interactions with flagged contracts.

**Step 5 — Aggregate risk score and emit report.** Score 0–100 (higher = safer): start at 100, deduct for: unverified contract (-40), exploit history (-50, capped), new contract (-20), proxy/upgradeable (-10), low TVL (-10). Surface `PROTOCOL_FLAGGED` if score < 40.

## Output Format

```
ONCHAIN ANALYSIS — [address truncated] — [chain] — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
MODE: [Wallet holdings | Protocol safety | Tx history]

[Wallet holdings]
Token      Amount      Value USD   Status
────────── ──────────  ──────────  ──────────
ETH        2.40        $7,200      VERIFIED ✅
USDC       5,000       $5,000      VERIFIED ✅
XYZ        10,000      $230        UNVERIFIED ⚠️
Total: $12,430 across [N] tokens on [chains]

[Protocol safety — if requested]
Contract:    0x...
Verified:    YES ✅ / NO ⚠️
Audited:     YES (CertiK, 2024) / UNKNOWN ⚠️
Exploit:     NONE / [date, amount lost] 🔴
Age:         [N] days
Risk score:  [N]/100 — [LOW | MEDIUM | HIGH | PROTOCOL_FLAGGED]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline:** F.4 is a dependency of F.2 (DeFi yield tracker calls F.4 for protocol safety)
**Feeds into:** `defi-yield-tracker` (F.2) — returns PROTOCOL_FLAGGED or CLEAR; `risk-aggregator` (F.5) — reports unverified token exposure
**Fed by:** User direct request; `defi-yield-tracker` (F.2) at Step 4
`- **onchain-analyst** (F.4) — On-chain wallet analytics + protocol safety scoring: Etherscan, DeBank, DeFiLlama hacks cross-reference. Tags: #finance #onchain #web3 #defi`

## Garbage Ledger

**Failure Mode 1 — Unverified contract approved.** Symptom: user deposits into contract with no verified source code — loses funds to hidden backdoor. Fix: Step 3 Etherscan verification is a hard gate; unverified = HIGH RISK, never recommend interaction regardless of APY.

**Failure Mode 2 — Dust tokens inflating portfolio value.** Symptom: wallet shows $50,000 total but $40,000 is worthless airdrop tokens with no liquidity — misleading. Fix: Step 2 filters tokens < $10 value AND requires CoinGecko listing; UNVERIFIED tokens excluded from total value calculation.

**Failure Mode 3 — Etherscan rate limit silent failure.** Symptom: API returns empty result set at free tier (5 calls/sec exceeded) — reported as "no transactions" when history exists. Fix: check `result` field for error string before processing; if rate limited → wait 1 second and retry once; if still failing → surface `DATA_INCOMPLETE` warning in output.

**Failure Mode 4 — Old exploit not caught.** Symptom: DeFiLlama hacks list only returns recent hacks; 2021 exploit missed — protocol flagged as safe. Fix: Step 3 cross-references DeFiLlama AND uses known-bad address list maintained in session state; any protocol with TVL < 50% of all-time high warrants manual check comment.

**Failure Mode 5 — Multi-chain holdings missed.** Symptom: wallet has $10K on Arbitrum but analysis only checked Ethereum mainnet — incomplete picture. Fix: DeBank API returns all-chain data by default (Step 2); group by chain and surface each chain total separately; never report single-chain total as "total portfolio value."

# SKILL F.5 — RISK-AGGREGATOR
