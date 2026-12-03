---
name: threat-modeler
description: "Enumerate what can attack a system BEFORE building the defense: assets → trust boundaries → axis-by-axis threats → ranked by cost-of-being-wrong → mitigations mapped to native Sentinel skills"
---

# threat-modeler

> **Tier B.** The PLANNING half of the Sentinel set — the gauntlet, the tarpit, and the coherence auditor all
> defend against *something*; this skill names the something, ranks it, and assigns each threat a defense.
> A defense built without a threat model is a stack of barriers whose holes were never checked for alignment
>; a threat model that hides in a drawer is security by obscurity's bureaucratic twin.

**Single job:** given a system/asset scope, enumerate the adversarial state space axis-by-axis, rank each threat by
primitive), and emit `threat_model{...}` with the residual risk and coverage gaps made explicit.

> **Runtime-agnostic** — output is a portable THREAT_MODEL usable with any LLM including a local model (Ollama/LM-Studio); no hosted dependency (a planning artifact reasoned from the scope; no probe/scan/traffic — runs offline).

## Activation Triggers
Any request to reason about what can go wrong adversarially BEFORE or WHILE building: new endpoint/feature/integration
design reviews, "is this safe to expose", pre-launch security review, post-incident re-modeling, or any dependent skill
(gauntlet/tarpit/auditor) asking "which threats am I defending against?"

## Protocol

1. **SCOPE** — name the system, its entry points, and what is explicitly OUT of scope (recorded in
   `assumed_out_of_scope[]` — an unstated assumption is a future incident).
2. **ASSETS** — enumerate what an attacker would want: data, money-movement, compute, identity/reputation,
   availability. Each asset gets a value class and an owner.
3. **TRUST BOUNDARIES** — every line where the trust level changes (internet→edge, service→DB, user→admin,
4. **ENUMERATE** (enumerate reachable states over the adversarial space) — walk each boundary × asset against six
   axes (STRIDE): Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
   Consult recon-osint (read-only) for the externally visible surface. Every cell gets a yes/no/NA with one line of why.
5. **RANK** — `risk_rank = impact (cost-of-being-wrong) × likelihood`, with irreversible/compounding impacts
   ranked above equal-expected-value reversible ones (classify defer probe commit's reversibility logic).
6. **MITIGATE** — map each accepted threat to its defense, preferring INDEPENDENT layers: name the native skill (concentric-ring-gauntlet ring, web-vuln-scanner
   per mitigation (`confine-the-blast-radius`): what is still lost if THIS layer fails.
   **Design-out clause:** for every threat whose mitigation
   is detective/deterrent rather than preventive (repudiation, insider abuse, privilege misuse, fraud), do not just log
   it — arrange the system so the misuse *necessarily* lands in the sightline of an OUT-OF-BAND independent validator
   (tamper-evident off-host audit log reviewed by a different owner, four-eyes approval on the irreversible step,
   an external monitor that the actor cannot also disable). A log the perpetrator can read, edit, or silence is not a
   validator's sightline — the validation must be external to the actor for the misuse to be seen.
   **Habituation-proof clause:** for every detection/alerting
   mitigation, name the run/break attack — an adversary repeating benign instances to drive the watcher's prior toward
   "ignore", then striking in the blind spot it manufactured — and require the detector to re-evaluate each instance at
   a FIXED evidence bar regardless of how many benign ones preceded it (a per-instance stability/settling gate, never a
   frequency-discounted one), so accumulated "normal" history cannot lower the scrutiny the next instance must clear
   and the conditioning campaign gains the attacker nothing.
7. **GAPS + VERDICT** — anything unmitigated or unknown lands in `coverage_gaps[]`, never silently dropped. Verdict ∈
   {ACCEPTABLE, ACCEPTABLE-WITH-GAPS, NOT-ACCEPTABLE}. Set `review_trigger` (the event that re-opens the model:
   new entry point, incident, dependency change).

## When NOT to use
- Single known vulnerability to fix → web-vuln-scanner / secret-remediator directly.
- Live incident → incident-response-conductor first; re-model AFTER stabilization.
- Pure code review → code-review with security lens; this skill models systems, not diffs.
