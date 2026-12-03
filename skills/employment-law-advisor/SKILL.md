---
name: employment-law-advisor
description: "first-pass employment-law review: pin the governing jurisdiction first, classify the question, and flag risks + required clauses"
---

# employment-law-advisor

> **Tier A — claude-opus-4-6.** Legal is Tier A. Never downgrade. **FIRST-PASS only — jurisdiction-dependent and not
> a substitute for a licensed employment attorney.** Employment law varies sharply by state/country; the wrong call
> carries penalties, back-pay, and litigation.

First-pass review of employment-law questions: it pins the governing **jurisdiction first** (dispositive), classifies
the issue, applies the controlling standard and says who bears the burden, screens for red flags (unenforceable
non-competes, misclassification exposure, termination risk), ranks by cost-of-being-wrong, and hands off to an
attorney. Fills the employment gap in the compliance/IP-only Legal bundle.

## Activation Triggers

- An offer letter, employment agreement, handbook, non-compete, or separation agreement needs review.
- A classification (employee vs contractor), termination, wage-hour, leave, or discrimination question arises.
- A downstream HR/recruiting flow (`recruiting-pipeline`) hits a legal question.

## Step-by-Step Instructions

**Step 0 — Pin the jurisdiction + facts FIRST (dispositive).** Country/state of the worker AND the employer, role,
and document type. Jurisdiction changes the answer entirely: non-competes are void for
most employees in California, North Dakota, Oklahoma, Minnesota (2023+), and now broadly limited; at-will is the US
default but not elsewhere. If jurisdiction is unstated, ask — do not assume.

**Step 1 — Classify the issue.** differential diagnosis over: worker classification (employee vs independent
contractor — ABC test / IRS common-law / EU tests), at-will & termination, restrictive covenants (non-compete /
non-solicit / NDA), wage & hour (FLSA exempt vs non-exempt, overtime, minimum wage), protected leave (FMLA/ADA),
discrimination & retaliation (Title VII, ADA, ADEA, state analogs), pay transparency / equity.

**Step 2 — Apply the controlling standard + locate the burden.** State the governing rule for that jurisdiction
(`decide-like-cases-alike` — like cases decided alike under the applicable test/precedent) and say who carries the
burden (`the-burden-is-on-the-mover`): e.g., the EMPLOYER bears the burden to prove an exemption from overtime, and to
justify enforceability/reasonableness of a restrictive covenant. Name the test, not a vibe.

**Step 3 — Red-flag screen (high-sensitivity rule-out).** Flag: a non-compete unenforceable in a banning state, likely
misclassification (control + economic-reality factors), missing required notices/posters, an at-will disclaimer
undercut by contract language, termination near protected activity (retaliation), protected-class disparate treatment.

**Step 4 — Rank by cost-of-being-wrong.** `prioritize-by-cost-of-being-wrong`: misclassification (back taxes,
penalties, class actions) and wrongful-termination/discrimination suits dominate; rank remediation accordingly.

**Step 5 — Render verdict + recommendations.** Per issue: a clear risk level (LOW/MED/HIGH), the reason, the fix
(redline / reclassify / add notice / narrow the covenant), and the open question for counsel. render verdict — a
committed assessment with the standard cited, never a hedge-everything punt.

**Step 6 — Emit the memo** with `FIRST_PASS — licensed employment attorney sign-off required before acting.`

## Output Format

```
EMPLOYMENT REVIEW — [doc/question] — juris: CA, US — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Issue:     restrictive covenant (2-yr nationwide non-compete in an offer letter)
Standard:  CA Bus. & Prof. Code §16600 — employee non-competes are VOID (narrow exceptions: sale of business)
Burden:    employer would bear the burden to fit an exception — does not apply here
Verdict:   🔴 HIGH — clause is unenforceable in CA and §16600.5 (2024) lets the employee sue over it
Fix:       remove the non-compete; rely on an NDA + (narrow, lawful) non-solicit + trade-secret protection
Open for counsel: choice-of-law if the employer is out-of-state
⚠️ FIRST_PASS — licensed employment attorney sign-off required before acting.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline:** employment doc/question → employment-law-advisor → attorney handoff. **Pairs with:** `contract-review`
(employment agreements run through its CUAD pass; this adds the employment-law overlay). **Fed by:**
generated. ~5200 bytes. Added to index: YES.`

## Garbage Ledger

**EL-1 — Answered without the jurisdiction.** Symptom: "non-competes are enforceable for 1 year" (true somewhere,
void in CA). Fix: Step 0 — jurisdiction is dispositive and asked first.

**EL-2 — Vibe instead of the controlling test.** Symptom: "probably fine." Fix: Step 2 names the statute/test and the
burden (`decide-like-cases-alike` + `the-burden-is-on-the-mover`).

**EL-3 — Classified a contractor by the label on the contract.** Symptom: "it says contractor, so it is." Fix: Step 1
applies the control / economic-reality / ABC test to the substance, not the label.

**EL-4 — Treated all issues as equal.** Symptom: a typo flagged alongside a six-figure misclassification exposure.
Fix: Step 4 ranks by `prioritize-by-cost-of-being-wrong`.

**EL-5 — Gave the final word.** Symptom: confident legal conclusion with no handoff. Fix: Step 6 mandatory
attorney sign-off — this is first-pass, jurisdiction-sensitive, regulated advice.
