---
name: concentric-ring-gauntlet
description: "design a risk-adaptive cheap→expensive funnel of independent challenge rings; legit users pass passively, confirmed hostiles are captured"
---

# concentric-ring-gauntlet

> **Tier B — DEFENSIVE.** A concentric, **risk-adaptive** gauntlet: rings of independent checks arranged cheap→expensive
> (a funnel). A legitimate actor passes the whole thing **invisibly** (most rings are passive signal checks); a hostile
> actor that fails a ring is **captured** — diverted into `labyrinth-tarpit`, not shown a door to adapt to. The outer
> rings are many + cheap (shed the obvious bots for ~free); the inner rings are few + expensive (spent only on the
> persistent few who got deep). This is the control structure that ties the detector (`signal-coherence-auditor`) to the
> trap (`labyrinth-tarpit`).

**Single job:** design/run a finite sequence of concentric rings — each testing an INDEPENDENT signal dimension, ordered
cheap→expensive, friction escalating with measured suspicion — such that legit users clear all rings passively and any
actor that fails a ring (with corroboration) is captured into the tarpit. Emit `gauntlet_plan`. Fail-safe on real users.

## Two corrections that make this strong (read first)

1. **Independent signals, not N of the same lock.** "36 passwords" is 36 of ONE factor (something-you-know) — a longer
   single lock that one phish/leak/brute defeats wholesale. A ring's strength is that beating it teaches the attacker
   **nothing** about the next ring (different KIND of check: coherence, behavior/timing, proof-of-work, honeypot path,
   rate signature, possession factor). Independence across rings is the whole point (correlated layers = one layer).
2. **Risk-adaptive, or you punish real users.** A literal 9×36 challenge wall hurts humans more than bots. So most rings
   are **passive** (the actor never sees them — signal checks via `signal-coherence-auditor`); **active** challenges
   escalate ONLY as suspicion rises. A clean actor effectively skips the gauntlet; a suspicious one earns more rings.

## Step-by-Step Instructions

**Step 0 — Set the protected core + the legit-user budget.** Name what the innermost ring protects and the MAX friction
a real user may ever feel (usually: near-zero — they pass passively). The gauntlet is calibrated so its false-capture
rate on real users is ~0 (`prioritize-by-cost-of-being-wrong`); capturing a real user is the catastrophic failure.

**Step 1 — Design the rings as a cheap→expensive FUNNEL.** Order rings outer→inner by COST: outer = many cheap, high-sensitivity screens that shed the obvious bots for
almost nothing (malformed request, no JS, ignored robots.txt, impossible timing); inner = few expensive, high-specificity
confirms (proof-of-work, behavioral coherence over a session, possession factor). The "36 → 9" narrowing IS this funnel —
many cheap filters up front, a few hard gates at the core (the exact counts are tunable; what matters is independence +
cost order, not the numbers).

**Step 2 — Make each ring an INDEPENDENT signal dimension.** Assign each ring a distinct signal so passing ring k reveals
nothing about ring k+1 (see correction 1). Each ring's verdict comes from `signal-coherence-auditor` (passive) or an
active challenge (only when escalated). Record `independent_of_prior: true` per ring.

**Step 3 — Risk-adaptive escalation, seeded by `prior_risk`.** Maintain a running suspicion score from the rings
passed/failed — but DON'T start it at zero if a prior `signal-coherence-auditor` already judged this actor. If a
`coherence_report` is passed in, **seed the initial suspicion from `prior_risk`** = f(`confidence`,
`independent_contradiction_count`): an actor already flagged INCOHERENT-high with several independent contradictions
enters near the top of the suspicion range, so the gauntlet **skips redundant cheap outer rings** (they'd only
re-measure dimensions already known to contradict) and goes straight to the few expensive inner confirms or to capture.
This avoids the wasteful path the v114 live-run flagged — re-running R1..R3 on an actor the auditor already corroborated.
Crucially, `prior_risk` only RAISES the starting suspicion; it never lowers a real user's standing, and capture STILL
requires Step-4 corroboration (a high `prior_risk` is not itself a capture license — it's a head-start, fail-safe intact).
Low suspicion → remaining rings stay passive/invisible (legit users sail through). Rising → step up. With no `prior_risk`
input the gauntlet behaves exactly as before (starts cold), so the seeding is purely additive/optional.

**Step 4 — Capture on corroborated failure (→ tarpit).** A ring failure does NOT show a visible block (that teaches the
attacker to adapt). On a ring failure WITH independent corroboration (auditor INCOHERENT high-confidence + a
`honeypot-registry` `hit_check` trigger, the shared trap source, per `labyrinth-tarpit` Step 0), **divert into the tarpit**. A single ambiguous failure on a low-risk actor →
add friction / re-screen, never capture (fail-safe).

**Step 5 — Bound OUR side; only the tarpit is "infinite".** The gauntlet itself is FINITE (default ≤9 rings) and each
ring is cheap and capped — there is no infinite ring loop in our process (`bound-the-work` #133, guard
run at full utilization #111). The endless experience belongs to the captured attacker inside the tarpit, not to our
control flow.

**Step 6 — Prove the legit-user path + NO-HARM gate (fail-closed).** Trace a real user end-to-end: they must clear every
ring passively within the friction budget. Assert: perimeter-only, no counter-attack, no malware, capture is
logged+reversible, and a real user can never be captured. If the legit path can't be proven, do not deploy.

## Output Format

```
GAUNTLET PLAN — protects: [core]   ·   DEFENSIVE · risk-adaptive   ·   [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FUNNEL (outer→inner, cheap→expensive):
 R1 [passive] malformed/timing screen        cost▁  indep✅   — sheds obvious bots
 R2 [passive] coherence (auditor)            cost▁  indep✅
 R3 [passive] honeypot hit (honeypot-registry) cost▁  indep✅  — hit_check, the shared trap source
 …  (many cheap outer rings — the "36")
 R8 [active*] proof-of-work                  cost▆  indep✅   *only if suspicion high
 R9 [active*] possession/behavioral confirm  cost█  indep✅   — the core "9"
PRIOR_RISK: [if a coherence_report came in] seed suspicion from confidence×indep_count → skip redundant outer rings
ADAPTIVE:   suspicion low → rings stay passive (legit user invisible-pass) · rising → step up · (cold-start if no prior_risk)
LEGIT PATH: real user clears R1..R9 passively within friction budget ✅ (false-capture ≈ 0)
ON FAIL:    corroborated fail (auditor INCOHERENT-high + honeypot) → divert → labyrinth-tarpit
            single ambiguous fail / low-risk → add-friction, NEVER capture (fail-safe)
OUR COST:   finite rings ≤9 · each capped · no infinite loop on us (only the tarpit is ∞-to-them)
NO-HARM:    perimeter-only ✅ · logged+reversible capture ✅ · real user never captured ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline (defense):** incoming actor → **concentric-ring-gauntlet** (funnel of independent rings) → each ring uses
`signal-coherence-auditor` (passive) or an active challenge → corroborated failure → `labyrinth-tarpit` (capture) →
`threat-modeler` (learn). **Pairs with:** `firewall-configurator` (the visible block for trivially-bad traffic, before

**distinct_from:** `signal-coherence-auditor` (ONE coherence verdict; this is the multi-ring control structure that
*sequences* checks); `labyrinth-tarpit` (the trap a failure leads TO; this is the graded gate in front of it);
`firewall-configurator` (a static allow/deny; this is a risk-adaptive funnel that captures rather than blocks).

## Garbage Ledger

**SD-G1 — N of the same lock.** Symptom: "36 passwords" / many checks of one factor → one phish defeats all. Fix:
Step 2 — each ring an INDEPENDENT signal dimension; passing one reveals nothing about the next.

**SD-G2 — Blanket wall punishes humans.** Symptom: every actor faces all 9×N challenges → real users bounce. Fix:
Step 3 risk-adaptive — passive by default, active friction only as suspicion rises; Step 6 proves the legit path.

**SD-G3 — Expensive checks on everyone.** Symptom: proof-of-work / deep checks run on all traffic → self-DoS. Fix:
Step 1 funnel — cheap high-sensitivity screens first; expensive confirms only
deep, on the few who persist.

**SD-G4 — Visible block teaches the attacker.** Symptom: "Access denied" on ring fail → they adapt and retry. Fix:
Step 4 — capture (divert→tarpit) instead of announce.

**SD-G5 — Captured a real user.** Symptom: a privacy-conscious human fails a ring and gets trapped. Fix: Step 4
corroboration + Step 6 fail-safe — single ambiguous fail never captures; logged + reversible release.

**SD-G6 — Infinite loop on OUR side.** Symptom: the gauntlet itself loops/recurses unbounded. Fix: Step 5 — finite rings
(≤9), each capped; only the tarpit is infinite, and only as the attacker's experience.

**SD-G7 — Cold-start on an already-flagged actor.** Symptom: an actor the auditor already judged INCOHERENT-high is run
through every cheap outer ring from zero suspicion — wasted work re-measuring known-contradicting dimensions. Fix:
Step 3 — seed `prior_risk` from the inbound `coherence_report` (confidence × independent_contradiction_count); raises
the starting suspicion only, never lowers a real user's standing, capture still needs Step-4 corroboration.
