---
name: signal-coherence-auditor
description: "The detector twin of the disguise lesson: a cover/identity/abstraction is betrayed by CONTRADICTION"
---

# signal-coherence-auditor

> **Tier B.** The detector twin of the disguise lesson: a cover/identity/abstraction is betrayed by CONTRADICTION
> between its signals, not by any single signal (#184). This skill cross-checks an entity's observable signals and emits
> bash-count vs file-tool-count) and **OUTWARD** (classify an external actor — a request/session/document — as likely
> spoofed/hostile when its signals don't cohere). Fail-SAFE: it would rather miss a faint fake than wrongly flag a real
> user or a healthy component.

**Single job:** given a set of observable signals about one entity, find the contradictions, and emit
`coherence_report{verdict ∈ COHERENT | INCOHERENT | INDETERMINATE, confidence, contradictions[], recommended_action}` —
with the false-positive cost made explicit so the caller chooses the response proportionately.

## Activation Triggers

- An external actor must be classified (bot/fraud/forgery/spoof) before granting or diverting it.
- A periodic self-audit of the ecosystem's own signals for drift/truncation (the stale-mount class is exactly this).
- Any "do these signals agree?" question — fraud, forged documents, inconsistent claims, config vs reality.

## Step-by-Step Instructions

**Step 0 — Frame the entity + face + stakes.** Identify what is being audited and which face: INWARD (own system) or
OUTWARD (external actor). State the **cost of a false positive** up front (`prioritize-by-cost-of-being-wrong`) — flagging
a real user or a healthy component is usually far costlier than missing one faint fake, so the verdict bar scales with it.

**Step 1 — Enumerate the signals.** List every independently-observable signal about the entity (for a session:
User-Agent, TLS/JA3, timing/latency fingerprint, JS-execution, header order, navigation path, declared vs measured
grep, bash-read vs file-tool-read). A single signal proves little — coherence lives in the SET.

**Step 2 — Cross-check pairs for CONTRADICTION.** Compare signals against each other and against a
known-consistent baseline. Flag pairs that cannot both be true of the same honest entity (UA says desktop human but

**Step 3 — Differential diagnosis (don't jump to "hostile").** For each contradiction, enumerate benign explanations
BEFORE malicious ones: a privacy extension, a corporate proxy, a stale cache, a measurement
artifact, a mid-edit truncation (#22/#40264) — vs a deliberate spoof. Rank by likelihood × cost.

**Step 4 — Root cause + verdict.** Resolve to COHERENT (signals tell one story), INCOHERENT (a
contradiction with no benign explanation that survives — a real tell), or INDETERMINATE (insufficient signals → gather
more, do not act). Attach a **confidence** and the surviving contradictions as evidence. Tag each surviving
contradiction with the signal **dimension** it tests (timing, UA-vs-stack, header-completeness, navigation, …) and emit
**`independent_contradiction_count`** = the number of DISTINCT dimensions that contradict (two timing tells count once).
This is the corroboration measure downstream gates consume — `concentric-ring-gauntlet` seeds its `prior_risk` from it
(beating one dimension reveals nothing about another, so independent corroboration is what should escalate risk, not the
raw contradiction count). Confidence rises with `independent_contradiction_count`, not with repeated tells of one kind.

**Step 5 — Recommend a PROPORTIONATE action (do not act yourself).** Emit a recommendation scaled to confidence ×
false-positive cost: INWARD → flag drift / trigger re-snapshot / halt-and-repair; OUTWARD → low conf = observe / add
friction, high conf = hand to `labyrinth-tarpit` (divert) or block. Never auto-trap a real user; INDETERMINATE never
escalates. The action is executed by another skill and must be reversible/logged.

## Output Format

```
COHERENCE REPORT — [entity]  ·  face: INWARD | OUTWARD  ·  [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIGNALS:        s1=… · s2=… · s3=… · s4=…
CONTRADICTIONS: ⚠ [s_a] ⟂ [s_b] — "[why they can't both be honest]"  (dimension: [timing|ua-stack|headers|nav|…])
DIFFERENTIAL:   benign: [proxy/cache/artifact/truncation] | malicious: [spoof] — survives? [y/n]
INDEP. COUNT:   [N] distinct dimensions contradict  → corroboration for downstream gates (gauntlet prior_risk)
VERDICT:        COHERENT ✅ | INCOHERENT 🔴 | INDETERMINATE ❓   (confidence: H/M/L)
FP-COST:        flagging a real user/component here costs: [high/med/low]
ACTION:         [observe | add-friction | re-snapshot/repair | divert→labyrinth-tarpit | block]  (proportionate)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline (defense, detect→gate→divert):** `signal-coherence-auditor` (DETECT — emits `confidence` +
`independent_contradiction_count`) → `concentric-ring-gauntlet` (GATE — seeds `prior_risk` from those two) →
`labyrinth-tarpit` (DIVERT into the maze on corroborated hostile) ; INWARD drift → `snapshot.py` re-gen / `integrity.py`
/ `cohesion_check.py` repair. **Pairs
status:** `Skill signal-coherence-auditor (SD.x) generated. ~6800 bytes. Added to index: YES.`

**distinct_from:** `health-monitor` (single-signal liveness/thresholds; this cross-checks signals for CONTRADICTION);
`integrity.py` (structural completeness of one artifact; this compares MANY signals for mutual consistency);
`cve-scanner` / `injection-hunter` (known-bad pattern match; this finds the *inconsistency*, not a known signature).

## Garbage Ledger

**SD-1 — Single-signal verdict.** Symptom: flagged on UA alone (or one count). Fix: Step 1-2 — coherence is a property
of the SET; never verdict on one signal (mechanical signal as verdict #93).

**SD-2 — Jumped to "hostile".** Symptom: a privacy extension or a stale cache misread as an attacker. Fix: Step 3
differential — benign explanations first; the false-positive on a real user is the expensive error.

**SD-3 — Fail-CLOSED on people.** Symptom: blocked a real user on weak evidence. Fix: this skill is fail-SAFE — bias
benign under uncertainty; only HIGH-confidence incoherence escalates; INDETERMINATE gathers more.

**SD-4 — Acted itself.** Symptom: the auditor blocked/diverted directly. Fix: Step 5 only RECOMMENDS; a separate,
reversible, logged skill acts.

the INWARD face is first-class — our own truncation/drift is a signal-coherence failure.
