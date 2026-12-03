---
name: eu-ai-classifier
description: "Classifies AI systems under EU AI Act risk tiers and outputs mandatory compliance obligations."
---

# eu-ai-classifier

Classifies AI systems under the EU AI Act risk tiers, routes to the correct compliance obligations, and enforces documentation and registration requirements for EU market deployment.

## Activation Triggers

- User is building or deploying an AI system and needs to know their EU AI Act obligations
- User asks whether their AI is prohibited, high-risk, or general-purpose
- User needs to generate technical documentation for an AI system
- User asks about GPAI systemic risk thresholds
- User is preparing for EU AI Act enforcement deadlines

## Router

| Classification | Go to |
|---|---|
| Check if AI is prohibited | **→ A: Prohibited Practices (Art 5)** |
| High-risk system obligations | **→ B: High-Risk Compliance (Art 6/9/11)** |
| General-purpose AI (GPAI) | **→ C: GPAI Obligations (Art 51/55)** |

---

## A - Prohibited AI Practices (Art 5) - Hard Block

The following are banned in the EU regardless of use case:
- Subliminal manipulation that causes harm
- Exploitation of vulnerabilities (age, disability, social situation)
- Social scoring by public authorities
- Real-time biometric identification in public spaces (narrow law enforcement exceptions only)
- Emotion recognition in workplace or educational settings
- Biometric categorization inferring race, political opinion, religion, sexual orientation

**If the system matches any item above: STOP. Do not proceed to compliance workflow. System cannot be deployed in EU.**

---

## B - High-Risk AI System Obligations (Art 6)

High-risk categories include: biometric ID, critical infrastructure, education/vocational training, employment, essential services, law enforcement, migration/asylum, justice/democracy.

Mandatory obligations before EU market deployment:

1. **Risk Management System (Art 9)** - Document throughout lifecycle. Identify, analyze, estimate, evaluate risks.
2. **Data Governance (Art 10)** - Training data must be relevant, representative, free of errors.
3. **Technical Documentation (Art 11)** - Full system documentation per Annex IV.
4. **Logging (Art 12)** - Automatic event logging with traceability.
5. **Transparency (Art 13)** - Users must be informed they are interacting with AI.
6. **Human Oversight (Art 14)** - Humans must be able to understand, monitor, override.
7. **Accuracy/Robustness (Art 15)** - Documented accuracy metrics, cybersecurity measures.
8. **Fundamental Rights Impact Assessment (Art 27)** - Mandatory for deployers in public sector or certain private uses.
9. **EU Database Registration (Art 49/71)** - Register before deployment.

**Enforcement timeline hard-gate:** GPAI obligations active from August 2025. High-risk obligations phased - verify current deadline before advising.

---

## C - General-Purpose AI (GPAI) Obligations (Art 51/55)

Classify GPAI model:
- **Standard GPAI:** Technical documentation, copyright policy, training data summary.
- **Systemic Risk GPAI** (training compute > 10^25 FLOPs): All standard obligations PLUS adversarial testing, incident reporting to EU AI Office, cybersecurity measures, energy efficiency reporting.

Determine systemic risk threshold first. Document classification rationale.

---

## Garbage Ledger

**Failure Mode 1 - Deploying high-risk AI without FRIA**
Skipping the Fundamental Rights Impact Assessment for a high-risk AI system deployed by a public body or in sensitive private contexts. Mandatory under Art 27. Detection: any high-risk deployment without a documented FRIA on file is non-compliant.

**Failure Mode 2 - Missing EU Database registration**
Deploying a high-risk AI system without registering in the EU AI Act database. Registration is a pre-deployment requirement, not post-deployment. Detection: no registration record = deployment is illegal in EU.

**Failure Mode 3 - Missing post-market monitoring**
Treating EU AI Act compliance as a one-time checklist rather than an ongoing obligation. Art 72/73 require continuous monitoring and mandatory reporting of serious incidents. Detection: any high-risk AI system without a live monitoring plan is non-compliant.

**Failure Mode 4 - Wrong enforcement deadline**
Advising clients on deadlines without verifying the current staggered timeline. GPAI obligations (August 2025), high-risk obligations, and prohibited practices bans each have different effective dates. Always verify current date vs. applicable deadline before advising.

**Failure Mode 5 - Overlooking human oversight requirement**
