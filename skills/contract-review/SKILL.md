---
name: contract-review
description: "review a contract for risk — classify the document + your position, run pre-signing integrity checks, score each clause, and surface redlines"
---

# contract-review

> **Tier A — claude-opus-4-6.** Legal is Tier A. Never downgrade. This is a FIRST-PASS reviewer, never a substitute
> for a qualified attorney on any material agreement.

Reviews a contract for risk: classifies the document and your position, runs pre-signing integrity checks, scores each
clause against the **CUAD 41-category risk taxonomy**, proposes lawyer-ready **redlines**, and gives role-aware
negotiation guidance — then hands off to a human for the specific confirm. Fills the contract-analysis gap in the
GDPR/AI-Act-only Legal bundle.

## Activation Triggers

- User pastes/uploads a contract (NDA, MSA, SOW, SaaS, employment, lease, financing) and wants it reviewed.
- User asks for risks, redlines, key-term extraction, or "what to push back on".
- User asks whether a specific clause is market-standard or whether to sign.

## Step-by-Step Instructions

**Step 0 — Classify document, position, counterparty.** Identify contract type, WHICH SIDE the user is on
(customer vs vendor, employer vs employee, startup vs enterprise), and the counterparty's leverage. Risk and
redline direction *depend entirely on position* — the same indemnity clause is good for one side, bad for the other.
If position is unstated, ask ONE question (cost-of-being-wrong is high).

**Step 1 — Pre-signing integrity checks (boundary validation).** Before any risk analysis, scan for fatal defects:
blank fields, undefined defined-terms, missing exhibits/schedules/annexes, broken cross-references, unsigned blocks,
date/party inconsistencies. Emit `PRE_SIGN_ALERT:<item>` for each. A contract with blanks is not reviewable as-is.

**Step 2 — Clause extraction + map to CUAD risk taxonomy.** Walk the document; for each material clause map to the
relevant CUAD category (e.g. *Termination for Convenience, Auto-Renewal, Limitation of Liability, Indemnification,
IP Assignment, Non-Compete, Governing Law, Most-Favored-Nation, Change of Control, Uncapped Liability, Exclusivity,
Audit Rights, Confidentiality term, Assignment, Warranty disclaimer*). Note missing-but-expected clauses too
(absence is a risk). **Where two clauses conflict or a clause is internally ambiguous, walk the interpretation
ladder: the more SPECIFIC clause governs
the general one (lex specialis) — resolve the conflict there first; only the ambiguity that SURVIVES specificity
is charged against the drafter (contra proferentem). Flag residual ambiguity as a risk whose default reading runs
against whoever held the pen — so if this side did NOT draft it, an unresolved ambiguity is leverage, and if this
side DID, it is exposure to fix in the redline.**

**Step 3 — Risk-score each finding (triage).** Assign each clause a level by the COST of getting it wrong *for the
user's side*: 🔴 Critical (unbounded/uncapped exposure, IP loss, auto-renewal traps), 🟠 Material (one-sided but
bounded), 🟡 Minor (cosmetic / standard). Sort the report Critical-first; don't bury the lede.

**Step 4 — Benchmark vs market.** For each flagged clause, state whether the term is below / at / above market for
this contract type and the user's position (e.g. "12-month auto-renew with 90-day notice is aggressive; 30-day is
market"). Be explicit when you're uncertain.

**Step 5 — Generate lawyer-ready redlines (diff).** For each Critical/Material finding, produce a *current → proposed*
edit with a one-line rationale — phrased as a tracked change a lawyer could paste. Show the delta, not a vague
"consider revising".

**Step 6 — Role-aware negotiation guidance.** Tie advice to leverage: what to insist on (your walk-away terms), what
to trade (low-cost-to-you / high-value-to-them concessions), and the cross-issue trades available. Frame it as
"here's your floor and here's where the value-creating trades are."

**Step 7 — Hand off to human (specific confirm).** Emit `FIRST_PASS — qualified-attorney review required before
signing`. Never tell the user it is safe to sign. Surface the residual items the model was unsure about explicitly.

## Output Format

```
CONTRACT REVIEW — [type] — your side: [CUSTOMER] — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Pre-sign alerts: 1 ⚠️  (Exhibit B referenced, not attached)
─────────────────────────────────────────────────
🔴 CRITICAL (2)
 • §9 Limitation of Liability — UNCAPPED for you (CUAD: Uncapped Liability)
   market: mutual cap at 12-mo fees.   redline: "...liability shall not exceed
   fees paid in the 12 months preceding the claim."
 • §3 Auto-Renewal — 12-mo auto-renew, 90-day notice (CUAD: Auto-Renewal)
   market: 30-day.   redline: "...30 days' written notice prior to renewal."
🟠 MATERIAL (3)   🟡 MINOR (4)   [full list below]
─────────────────────────────────────────────────
Negotiate: insist on liability cap + 30-day notice (your floor);
           trade longer term (cheap to you) for the lower unit price.
⚠️ FIRST_PASS — qualified-attorney review required before signing.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline:** L.7. **Fed by:** user document upload / paste. **Feeds into:** `gdpr-auditor` (data-processing clauses),
`oss-license-validator` (if IP/license terms), `safe-financing-architect` (financing docs).

## Garbage Ledger

**CR-1 — Position-blind review.** Symptom: flags a clause as "bad" that's actually good for the user's side. Cause:
skipped Step 0. Fix: Step 0 position classification gates all risk direction (`classifier-specialize`).

**CR-2 — Reviews a contract with blanks.** Symptom: confident review of a draft missing Exhibit B / defined terms.
Fix: Step 1 `PRE_SIGN_ALERT` boundary scan runs first; blanks surfaced before analysis.

**CR-3 — Buried critical risk.** Symptom: an uncapped-liability clause listed 14th alphabetically. Fix: Step 3
triage sorts Critical-first by cost-of-being-wrong.

**CR-4 — Vague "consider revising".** Symptom: flags risk but gives no usable edit. Fix: Step 5 emits a concrete
current→proposed redline diff, not advice.

**CR-5 — Implies it's safe to sign.** Symptom: "looks fine, you can sign." Fix: Step 7 mandatory `FIRST_PASS` hand-off;
the skill screens, a human attorney confirms. Never give a sign-it verdict.
