---
name: micro-app-shipper
description: "The micro-app lane orchestrator — take a validated pain point to a shipped, hardened, spend-guarded, monetization-pre-registered micro-app (web app or extension), chaining the owned build/deploy/monetize skills with kill criteria armed from day one."
---

# micro-app-shipper

> **Runtime-agnostic** — `api: none`: output is a portable MICRO_APP_SHIP_PLAN; runs fully offline with any LLM including a local model (Ollama/LM-Studio). No paid dependency.

**The job:** the corpus owns every PIECE of shipping a small app (readiness gate, deploy router, monetizer, payments) but nothing CHAINS them, so apps ship ad hoc and monetization gets bolted on after. This skill is the thin orchestrator: evidence in → registry-rowed, hardened, spend-guarded app out, with the earning test pre-registered so kill/scale is mechanical, not emotional.

## Workflow
1. **Pain-evidence gate (fail-closed).** Demand evidence required: research doc, search volume, regulator data, or live complaints. No evidence → HYPE-UNVERIFIED, stop. (The api-first check rides here too: if a free public service already solves it, the verdict is DON'T-BUILD with the pointer.)
2. **MVP scope — one week max.** One job, one page if possible. Client-first default (no backend until a feature PROVES it needs one — scam-check shipped with zero; every avoided server is an avoided liability + spend). Cut anything not needed to test the thesis.
3. **Architecture + form.** web-app (single-file HTML default) / MV3 extension / both. If hosted: route through `backend-deploy-router` (three-box placement, REQUIRED spend guard freeze on spent budget, missing budget → HOLD-FOR-BUDGET). If paid: `payments-orchestrator` step-0 MoR decision BEFORE any wiring.
4. **Distribution plan — named, not hoped.** Every app declares its loop: SEO landing pages (`utility-site-monetizer` + content-seo-architect pattern — one page per search-intent variant), a viral/share unit (the artifact users show someone), or a channel funnel. "Launch and see" is the named failure.
5. **Monetization pre-registration.** State the thesis NOW (affiliate/premium/one-time/internal-tool), the measurement, the window (e.g. 60 days), and the kill criterion. Pre-registration kills post-hoc rationalization ('s cousin: moving the goal after the shot).
6. **Hardening + ship.** `deploy-readiness-gate` inherited fail-closed (its 5 AI-built-app checks: headers · rate-limits-on-costly-endpoints · tenant-scoping · tested-restore · secrets). Extensions: store-listing requirements checked before submission.
7. **Registry row + outcome stub.** Add/extend the row in `apps/_registry.md`; outcomes flow through `dispatch-outcome-ledger` at the window date. The row is the contract.

## Anti-patterns
| Failure | Fix |
|---|---|
| Building from "I think people want this" | Evidence gate, fail-closed (HYPE-UNVERIFIED) |
| Backend by reflex | Client-first; a server must earn its existence |
| Monetization decided after launch | Pre-registered thesis + window + kill criterion at MVP time |
| Hosted piece with no spend ceiling | backend-deploy-router's HOLD-FOR-BUDGET inherited |
| Zombie apps (neither earning nor killed) | The window date forces SCALE/ITERATE/KILL via the ledger |
| Ten half-apps | One app reaches DEPLOYED before the next starts MVP |

## Integration
- Output type **MICRO_APP_SHIP_PLAN** ← PAIN_POINT|FORM|BUDGET.
- **Chains:** demand evidence (demand-miner / research dispatch) → THIS → deploy-readiness-gate → backend-deploy-router (if hosted) → utility-site-monetizer (SEO/monetize) → payments-orchestrator (if paid) → dispatch-outcome-ledger (the verdict).
- Registry: `apps/_registry.md` is the lane's single source of truth.
