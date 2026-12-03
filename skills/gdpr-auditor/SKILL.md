---
name: gdpr-auditor
description: "Audits GDPR posture, routes data subject requests, and enforces breach notification timelines."
---

# gdpr-auditor

Audits GDPR compliance posture, routes data subject rights requests to correct workflow, and enforces breach notification timelines for any organization processing EU resident data.

## Activation Triggers

- User asks to check if their product, process, or policy is GDPR compliant
- A data subject submits a request (access, erasure, portability, rectification)
- A data breach has occurred and notification timeline is in question
- User needs to assign a lawful basis for a new data processing activity
- User asks whether GDPR applies to their non-EU organization

## Router

| Task | Go to |
|---|---|
| Assign lawful basis for processing | **→ A: Lawful Basis** |
| Handle data subject rights request | **→ B: Subject Rights** |
| Data breach response | **→ C: Breach Protocol** |
| Full compliance audit | **→ D: Audit Checklist** |

---

## Jurisdiction Hard-Gate

**GDPR applies extraterritorially.** Trigger for ANY organization worldwide that:
- Offers goods or services to EU residents (regardless of payment), OR
- Monitors behavior of EU residents (analytics, tracking, profiling)

Never scope GDPR only to EU-based companies. This is the most common catastrophic error.

---

## A - Lawful Basis Assignment

Six lawful bases exist. Assign exactly one per processing activity:

1. **Consent** - freely given, specific, informed, unambiguous opt-in. Withdrawable at any time. Cannot be bundled into T&Cs.
2. **Contract** - processing necessary to fulfill a contract the data subject is party to.
3. **Legal obligation** - processing required by EU or member state law.
4. **Vital interests** - life-or-death situations only. Narrow.
5. **Public task** - official authority exercising public interest functions.
6. **Legitimate interests** - requires a documented Legitimate Interests Assessment (LIA). Never use without LIA on file.

**Hard rule:** Once a lawful basis is set, do NOT switch to another if consent is withdrawn. Document basis in the Record of Processing Activities (RoPA).

---

## B - Data Subject Rights (respond within 30 days)

| Right | Action Required |
|---|---|
| Access (Art 15) | Provide copy of all personal data held. Free for first request. |
| Rectification (Art 16) | Correct inaccurate data within 30 days. |
| Erasure (Art 17) | Delete data unless legal obligation requires retention. |
| Portability (Art 20) | Export in machine-readable format (JSON/CSV). Consent or contract basis only. |
| Object (Art 21) | Stop processing for legitimate interest or direct marketing immediately. |
| Restrict (Art 18) | Pause processing while accuracy or legitimacy is disputed. |

**Never charge a fee for the first access request.** Fees only permitted for manifestly unfounded or excessive repeat requests.

---

## C - Breach Notification Protocol

1. Detect and contain breach. Log exact timestamp of discovery.
2. Assess risk to individuals: low / medium / high.
3. **If medium or high risk:** notify supervisory authority within **72 hours** of discovery. Clock starts at discovery, not containment.
4. **If high risk to individuals:** notify affected data subjects without undue delay.
5. Document breach in internal breach register regardless of notification outcome.
6. **72-hour hard gate** - missing this window triggers regulatory enforcement. No exceptions.

---

## D - Audit Checklist

- [ ] RoPA (Record of Processing Activities) exists and is current
- [ ] Lawful basis documented for every processing activity
- [ ] Privacy notice is clear, accessible, and complete (Art 13/14)
- [ ] Data Protection by Design implemented (encryption, pseudonymization, data minimization)
- [ ] Data Processing Agreements (DPAs) signed with all processors
- [ ] DPO appointed if: large-scale systematic monitoring OR special category data processed
- [ ] Data breach response procedure documented and tested
- [ ] Retention periods defined and enforced per data category
- [ ] Third-country transfer mechanisms in place (SCCs, adequacy decisions)
- [ ] EU representative appointed if org is outside EU but in scope

---

## Garbage Ledger

**Failure Mode 1 - Missing 72-hour breach window**
Notifying supervisory authority on day 4 or 5 because "investigation was still ongoing." The 72-hour clock starts at discovery, not at conclusion of investigation. Notify with known facts, update later. Detection: any breach response that waits for full forensics before notifying is a violation.

**Failure Mode 2 - Legitimate interest without LIA**
Assigning "legitimate interest" as lawful basis without a documented Legitimate Interests Assessment. Regulators treat undocumented legitimate interest as no lawful basis at all. Detection: any processing activity with legitimate interest basis and no LIA file is non-compliant.

**Failure Mode 3 - Charging for first access request**
Invoicing a data subject for their initial Subject Access Request. Prohibited. Only manifestly unfounded or excessive repeat requests can carry a reasonable fee. Detection: any fee on a first SAR is an immediate violation.

**Failure Mode 4 - Switching lawful basis after consent withdrawal**
Retroactively reassigning processing from "consent" to "legitimate interest" when a user withdraws consent, to continue processing. Prohibited - lawful basis must be determined before processing begins. Detection: any basis change that occurs after a consent withdrawal event.

**Failure Mode 5 - Missing EU representative for non-EU orgs**
Non-EU organizations in GDPR scope failing to appoint an EU representative (Art 27). Common in US SaaS companies. Detection: any non-EU org processing EU data at scale without an appointed Art 27 representative is non-compliant.
