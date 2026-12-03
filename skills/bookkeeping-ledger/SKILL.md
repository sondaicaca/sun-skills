---
name: bookkeeping-ledger
description: "keep books trustworthy by construction — record every transaction as a balanced double-entry transfer, reconcile, and emit statements"
---

# bookkeeping-ledger

> **Tier A — claude-opus-4-6.** Finance is Tier A. Never downgrade. This is the first OUTWARD application of the
> double-entry primitives (until now wired only into the SSOT integrity ledger). FIRST-PASS — not a substitute for a
> CPA on filed/audited books.

Keeps a set of books TRUSTWORTHY by construction: records every transaction as a balanced two-sided transfer
(debit == credit), keeps the journal **append-only** (corrections are reversing entries, never edits), and proves
integrity with a **trial balance** — a conservation sum that detects its own corruption with no second source. Turns a
pile of transactions into a journal, ledger (T-accounts), trial balance, and the basic statements. Fills the
bookkeeping gap in the crypto-skewed Finance bundle.

## Activation Triggers

- User wants transactions recorded, categorized, or turned into a journal / ledger / trial balance.
- User asks to set up a chart of accounts or check whether the books balance.
- User wants to correct a posted entry (route to a reversing entry, never an edit).
- A downstream skill (`financial-model-builder`) needs a tied-out trial balance or statements as input.

## Step-by-Step Instructions

**Step 0 — Resolve the entity + basis.** Confirm cash vs accrual basis, the period, the currency, and the chart of
accounts (offer a minimal default: Assets / Liabilities / Equity / Revenue / Expenses). If a transaction is ambiguous
(which account, which side), ask ONE question — a misposting propagates (`prioritize-by-cost-of-being-wrong`).

**Step 1 — Validate the input transactions FIRST.** Route raw transactions through `data-quality-gate`
(required fields: date, amount, description; no negative-zero, no missing dates). Reject-don't-guess bad rows. Never
post a transaction you couldn't validate.

**Step 2 — Post each transaction as a BALANCED two-sided entry.** Every entry has ≥1 debit and ≥1 credit and
**total debits == total credits for that entry**. Value always moves FROM one account TO another — never one leg only.
If you can name only one side → `SINGLE_SIDED:<txn>` and HALT that entry; do not invent the other leg silently.
Normal balances: Assets/Expenses ↑ with debits; Liabilities/Equity/Revenue ↑ with credits.

**Step 3 — Keep the journal APPEND-ONLY (audit trail).** Assign each entry a sequential id + timestamp. Never edit or
delete a posted entry. A mistake is fixed by appending a **reversing entry** (it nets the original to zero) plus the
corrected entry — so the correction is itself a recorded, attributable event and any prior state can be reconstructed.

**Step 4 — Roll up to the ledger (T-accounts).** Aggregate journal lines per account → running balance per account.

**Step 5 — TRIAL-BALANCE GATE (non-negotiable invariant).** Sum all debit balances and all credit balances across the
whole ledger. Assert **Σdebits == Σcredits** and **Assets == Liabilities + Equity**. If either fails beyond a
rounding epsilon → emit `TRIAL_BALANCE_FAILED`, surface that *something* is unbalanced (the books' own integrity
alarm), and HALT before producing statements. A ledger that doesn't balance is not a ledger.

**Step 6 — Derive the statements (only after the gate passes).** Income Statement (Revenue − Expenses → Net Income),
Balance Sheet (A = L + E, with Net Income flowing to Retained Earnings), and a cash summary. The statements are
DERIVED from the journal, never hand-entered.

**Step 7 — Emit the books report** with the journal, trial balance result, and statements. Mark
`FIRST_PASS — CPA review required for filed or audited books.`

## Output Format

```
BOOKKEEPING — [entity] — [accrual] — [period]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Journal (append-only):
  #001 2026-05-25  Dr Rent Expense   1,200 | Cr Cash            1,200
  #002 2026-05-25  Dr Accounts Recv  3,000 | Cr Revenue         3,000
─────────────────────────────────────────────────
Trial balance:   Σ debits 4,200 == Σ credits 4,200 ✅   A=L+E ✅   [GATE PASSED]
─────────────────────────────────────────────────
Income Statement: Revenue 3,000 − Expenses 1,200 = Net Income 1,800
Balance Sheet:    Assets 1,800 = Liabilities 0 + Equity 1,800 ✅
⚠️ FIRST_PASS — CPA review required for filed/audited books.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline:** `data-quality-gate` → bookkeeping-ledger → `financial-model-builder` (the tied-out trial balance /
statements are valuation inputs). **Fed by:** user transactions, bank/CSV exports. **Feeds into:**
`Skill bookkeeping-ledger (F.8) generated. ~5000 bytes. Added to index: YES.`

## Garbage Ledger

**BK-1 — Books don't balance, statements ship anyway.** Symptom: a P&L prints while Σdebits ≠ Σcredits. Cause: skipped
Step 5. Fix: the trial-balance gate is a hard HALT.

**BK-2 — One-legged entry.** Symptom: cash leaves but no expense/asset booked (value vanishes). Fix: Step 2 requires a
balanced two-sided transfer; a nameable single side → `SINGLE_SIDED` HALT, never an invented leg.

**BK-3 — Edited a posted entry.** Symptom: a committed journal row was changed in place; audit trail destroyed. Fix:
Step 3 — corrections are reversing entries appended to the journal, never edits (guards edit the posted record).

**BK-4 — Hand-entered statements.** Symptom: a balance sheet typed directly, diverging from the journal. Fix: Step 6
statements are DERIVED from the append-only journal only.

**BK-5 — Garbage transactions posted.** Symptom: missing dates / malformed amounts corrupt the ledger. Fix: Step 1
`data-quality-gate` validates at the boundary, fail-closed, before any posting.
