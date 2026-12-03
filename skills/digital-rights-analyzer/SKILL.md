---
name: digital-rights-analyzer
description: "Analyses platform liability, surveillance law, border search rights, and infrastructure obligations."
---

# digital-rights-analyzer

Analyzes digital rights policy questions across platform liability, surveillance law, border search rights, and infrastructure security obligations.

## Activation Triggers

- User needs to evaluate a policy's impact on free expression online
- User asks about their rights during a border device search
- User needs to understand Section 230 platform liability protections
- User asks whether ISPs can be held liable for user copyright infringement
- User needs to evaluate privacy implications of a surveillance technology

## Router

| Topic | Go to |
|---|---|
| Platform liability / content moderation | **→ A: Section 230** |
| Surveillance and mass data collection | **→ B: Surveillance Law** |
| Border searches and device seizure | **→ C: Border Rights** |
| Infrastructure security (HTTPS, ISP) | **→ D: Infrastructure** |

---

## A - Section 230 Platform Liability (US)

Section 230 of the Communications Decency Act protects platforms from liability for user-generated content. Key rules:
- Platforms are not publishers of third-party content
- Platforms can moderate content without losing immunity
- Does NOT protect platforms for their own content or illegal activity (CSAM, federal crimes)
- Platforms forcing ISPs to act as copyright enforcers undermines this framework and violates Cox v. Sony precedent

---

## B - Surveillance Law

**Mass surveillance red flags:**
- NSA dragnet programs collecting data without individualized suspicion = unconstitutional under 4th Amendment (post-Snowden case law)
- Automated License Plate Readers (ALPRs) accumulating location history without warrant = privacy violation in many jurisdictions
- UN Cybercrime Treaty cross-border police data sharing: evaluate human rights implications before supporting - treaty language has broad surveillance potential

**EFF framework:** Evaluate surveillance tech against: purpose limitation, data minimization, oversight mechanisms, sunset clauses.

---

## C - Border Search Rights (US)

- Customs officers can search devices at the US border without a warrant
- However: compelling someone to provide a password/biometric may implicate 5th Amendment
- Practical guidance: use a travel device with minimal data, or encrypt and log out before crossing
- Do NOT advise surrendering biometrics without noting the rights implications

---

## D - Infrastructure Security

**HTTPS obligation:**
- No hard legal mandate in most jurisdictions but treated as baseline standard of care
- Failure to implement HTTPS = content hijacking vulnerability = potential negligence in data breach litigation
- Action: any web service processing personal data without HTTPS is legally exposed

**ISP copyright enforcement:**
- ISPs cannot be compelled to act as copyright police without due process
- Cox v. Sony established limits on secondary liability
- Legislation forcing ISP-level blocking without judicial oversight is likely unconstitutional

---

## Garbage Ledger

**Failure Mode 1 - Supporting ISP copyright enforcement without due process analysis**
Recommending or approving legislation that forces ISPs to terminate subscribers or block content based on copyright claims without judicial oversight. Violates Cox v. Sony precedent and due process. Detection: any copyright enforcement scheme that bypasses judicial review.

**Failure Mode 2 - Advising device surrender at border without rights caveat**
Instructing users to simply comply with border device searches without noting 5th Amendment implications of biometric/password compulsion. Detection: any border search guidance that omits the password/biometric compulsion issue.

**Failure Mode 3 - Treating UN Cybercrime Treaty as benign**
Approving cross-border police surveillance data sharing under the UN Cybercrime Treaty without evaluating the treaty's broad language that could enable mass surveillance. Detection: any recommendation to ratify or implement the treaty without a human rights impact assessment.

**Failure Mode 4 - HTTP for personal data services**
Approving or not flagging a web service that processes personal data over HTTP instead of HTTPS. Exposes users to content hijacking and creates legal liability. Detection: any service handling authentication, payment, or personal data without TLS is a hard flag.

**Failure Mode 5 - Patent troll university transfers**
Advising universities to transfer inventions to patent trolls rather than implementing open licensing or defensive publication. Undermines the public interest mission of publicly-funded research. Detection: any technology transfer agreement with an entity whose primary business model is licensing litigation.
