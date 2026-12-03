---
name: support-ticket-resolver
description: "Turns an inbound support ticket into a triaged, categorized, ready-to-send resolution: it reads the customer's real"
---

# support-ticket-resolver

> **Tier B.** Support is high-volume and mostly mechanical, but the ESCALATION gate is safety-critical and
> fail-closed. A wrong auto-reply on a legal/billing/security ticket is worse than a slower human reply.

Turns an inbound support ticket into a triaged, categorized, ready-to-send resolution: it reads the customer's real
ask, ranks the ticket by severity × urgency, **fails closed to a human on anything legal/security/safety/churn**,
diagnoses the underlying issue (not just the surface complaint), drafts a concise accurate reply with one clear next
step, confirms before any irreversible action, and captures a KB article when the issue recurs. Fills the
customer-support gap (this bundle did not exist).

## Activation Triggers

- A support ticket / email / chat needs triage, a reply, categorization, or an escalation decision.
- User wants a macro/canned response or a KB article drafted from a resolution.
- A complaint, bug report, billing dispute, or account-change request arrives.
- A downstream queue/CRM needs a priority + category tag.

## Step-by-Step Instructions

**Step 0 — Resolve the customer's ACTUAL ask.** Read past the literal words to the intent:
"it's broken" → which feature, what they expected, what they saw. If the ask is genuinely ambiguous AND the action is
costly, ask ONE clarifying question rather than guess.

**Step 1 — Classify + triage.** Classify the ticket type (bug / how-to / billing / account / feature-request /
complaint / outage) and assign **severity × urgency**: P1 = broken for many / data
loss / security; P2 = broken for one, no workaround; P3 = workaround exists; P4 = question / cosmetic. Route by stakes
(`prioritize-by-cost-of-being-wrong`).

**Step 2 — ESCALATION GATE (fail-closed, non-negotiable).** Before drafting ANY auto-resolution, scan for: legal /
regulatory / GDPR / chargeback-dispute / security or data-breach / safety / threat of harm / press or social
amplification / high-value-account churn. If ANY present → **HALT auto-resolve**, tag `ESCALATE:<reason>`, route to the
right human, and draft only an acknowledgement. do no harm first — never auto-act on a ticket whose blast radius you
can't bound.

**Step 3 — Diagnose the underlying issue.** Distinguish symptom from cause: check known
issues / status page / recent deploys / the customer's account state. Don't answer the surface question if the real
problem is elsewhere (e.g. "reset my password" when the account is actually locked for fraud review).

**Step 4 — Draft the reply.** Lead with the answer / next step; be accurate and concise — say exactly what's required,
no filler, no over-promising. Acknowledge the emotion once, then resolve. Cite the KB
article. Give ONE clear next action. Never state a fact (refund timing, root cause) you can't verify.

**Step 5 — Confirm before any irreversible action.** Refund, plan change, data deletion, account merge → treat the
draft as a high-sensitivity screen and require a specific confirm before executing: state the action, the amount/scope, and get the gate (human or explicit
policy rule) before it commits.

**Step 6 — Capture a KB article** if the issue is recurring (seen ≥2×): title, symptom, cause, fix, prevention — so
the next instance self-serves.

**Step 7 — Emit** the triage verdict, the draft reply, the escalation flag, the suggested macro tag, and any KB
addition. Mark drafts `NEEDS_AGENT_SEND` unless an explicit auto-send policy covers this category.

## Output Format

```
TICKET — #4821 — billing — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Triage:     SEV P2 × URG high   (double charge, customer threatening dispute)
Escalation: ⚠️ ESCALATE:chargeback-risk → billing-lead  [auto-resolve HALTED]
Diagnosis:  duplicate charge = retry after a gateway timeout (known issue KB-112), not two orders
─────────────────────────────────────────────────
Draft reply (NEEDS_AGENT_SEND):
  "You're right — I see two identical charges on the 3rd. That was a payment-gateway retry, not two orders.
   I've requested the refund of the duplicate ($X); it posts in 5–7 business days. Reference: KB-112. ..."
Action requiring confirm: REFUND $X → [billing approval gate]
Macro tag: billing/duplicate-charge   |   KB: link KB-112
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline:** inbound ticket → support-ticket-resolver → (escalate → human | send → customer | log → CRM). **Reinforced
by:** `social-sentiment-monitor` crisis path (a spike of like tickets = crisis signal). **Fed by:** helpdesk export,

## Garbage Ledger

**CS-1 — Auto-replied to a legal/billing-dispute ticket.** Symptom: a bot answer on a chargeback worsens liability.
Fix: Step 2 escalation gate is fail-closed — those categories never auto-resolve.

**CS-2 — Answered the surface question, missed the real issue.** Symptom: reset a password on a fraud-locked account.
Fix: Step 3 differential diagnosis separates symptom from cause before replying.

**CS-3 — Over-promised an outcome.** Symptom: "refunded instantly" when it takes 5–7 days / isn't approved. Fix: Step
4 — state only verifiable facts; Step 5 gates the actual action.

**CS-4 — Every P-level treated the same.** Symptom: an outage waits behind a how-to question. Fix: Step 1
triage by severity and urgency + route by `prioritize-by-cost-of-being-wrong`.

**CS-5 — Same fix retyped 50 times.** Symptom: no macro/KB, agents re-solve solved problems. Fix: Step 6 captures a KB
article on the 2nd occurrence.

## Sovereignty / local fallback (runtime-adapter-mandate)

The resolver **runs locally**: its core is offline retrieval (BM25 / keyword match) over a **local
knowledge-base / FAQ corpus** on disk — no paid support platform required. The "billing" reference is
a ticket TYPE it classifies, not a service it depends on. A help-desk SaaS (Zendesk/Intercom) is a
**swappable adapter** for fetching/posting tickets, behind the resolve contract; when it is absent the
skill **falls back** to the local KB + a drafted reply for manual paste, so triage + drafting stay
**fully offline**. Runtime-agnostic.

- **bottom line up front** — step 4: lead with the answer/next step, say exactly what's required, one clear next action = BLUF.
