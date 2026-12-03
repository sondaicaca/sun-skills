---
name: ico-rights-manager
description: "Routes UK information rights requests and enforces ICO and PECR obligations separately from GDPR."
---

# ico-rights-manager

Manages UK ICO compliance obligations, routes information rights requests to the correct regulatory framework, and enforces UK-specific data protection rules separate from EU GDPR.

## Activation Triggers

- Organization needs to handle a UK Freedom of Information (FOI) request
- User asks about UK data protection obligations (distinct from EU GDPR)
- User needs to know if they must appoint a DPO in the UK
- User asks about electronic marketing rules (PECR)
- User needs to pay or renew the ICO data protection fee

## Critical Distinction - UK vs EU Regime

**UK GDPR** is governed by the ICO and the UK Data (Use and Access) Act 2025. It is a SEPARATE legal framework from EU GDPR. Never conflate them. Post-Brexit, they have diverged and will continue to diverge.

| Aspect | EU GDPR | UK GDPR |
|---|---|---|
| Regulator | EU supervisory authorities | UK ICO |
| Legislation | EU GDPR 2016/679 | UK GDPR + Data (Use & Access) Act 2025 |
| Territorial scope | EEA | United Kingdom |
| Adequacy | Mutual adequacy decision (verify current status) | |

---

## Router

| Request Type | Framework |
|---|---|
| Standard public sector information | FOI Act 2000 |
| Environmental information | Environmental Information Regulations (EIR) - NOT FOI |
| Law enforcement / intelligence | Part 3/4 of Data Protection Act 2018 - strict exemptions |
| Electronic marketing (email, SMS) | PECR (Privacy and Electronic Communications Regulations) |
| General data protection | UK GDPR |

**Never process an environmental information request under FOI.** EIR has different timescales, fees, and exemptions. This is the most common public sector error.

---

## DPO Obligation (UK)

Appoint a Data Protection Officer if ANY of:
- Public authority or body
- Core activities require large-scale systematic monitoring of individuals
- Core activities involve large-scale processing of special category data

DPO must: have expert knowledge of data protection law, be independent, report to highest management level, not be dismissed for performing DPO tasks.

---

## PECR - Electronic Marketing Rules

- **B2C marketing (email/SMS):** Requires explicit opt-in consent. Soft opt-in exception for existing customers only (same/similar products, easy opt-out offered at every message).
- **B2B marketing:** Opt-out basis acceptable for corporate subscribers. Individual employees require opt-in.
- **Cookies:** Consent required for non-essential cookies. Strictly necessary cookies exempt.

---

## ICO Data Protection Fee

All UK data controllers must pay an annual fee to ICO unless exempt. Tiers based on organization size and turnover. Failure to pay = enforcement action. Renew annually - no automatic renewal.

---

## Garbage Ledger

**Failure Mode 1 - FOI used for environmental information**
Processing an environmental information request under the Freedom of Information Act instead of the Environmental Information Regulations. EIR has different response timescales, different exemptions, and different fee rules. Detection: any request involving air, water, land, energy, noise, waste, or natural resources must be assessed under EIR first.

**Failure Mode 2 - Unpaid ICO data protection fee**
Operating as a UK data controller without paying the mandatory annual ICO fee. Unlike EU GDPR registration (which was abolished), UK organizations must actively pay. Detection: any UK data controller without a current ICO fee receipt is non-compliant.

**Failure Mode 3 - Conflating UK and EU GDPR**
Treating UK GDPR and EU GDPR as identical and applying the same compliance documentation, DPA templates, or supervisory authority to both. They are separate regimes with separate regulators. Detection: any compliance document that references "GDPR" without specifying UK or EU jurisdiction.

**Failure Mode 4 - Missing DPO for systematic monitoring**
Failing to appoint a DPO when the organization's core activities involve large-scale systematic monitoring (e.g., CCTV networks, employee monitoring, behavioral advertising). Detection: any organization doing systematic monitoring at scale without a documented DPO appointment.

**Failure Mode 5 - B2C email marketing without opt-in**
Sending marketing emails to consumers without explicit prior consent under PECR. Soft opt-in only applies to existing customers for same/similar products. Detection: any B2C email list without documented opt-in records is a PECR violation.
