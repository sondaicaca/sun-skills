---
name: tla-plus-specifier
description: "7th end-to-end system-composer absorption (TLA+ / PlusCal (Leslie Lamport) + TLC model checker + Apalache symbolic checker → native skill, ZERO new internal entries needed)"
---

# tla-plus-specifier

## The self-analog

## When to use which flow

| system | trigger | why |
|---|---|---|
| Distributed consensus / replication | Raft / Paxos / 2PC / 3PC / Spanner / atomic broadcast | Subtle leader-election + commit interleavings; safety NOT testable empirically |
| Cache coherence | MESI / MOESI / directory protocols | Combinatorial state space defeats enumeration; symmetry + model-check |
| Concurrent data structures | lock-free queues, RCU, hazard pointers | Linearizability proofs require state-trace reasoning |
| Membership / configuration change | joint consensus, single-server reconfig | Overlapping majorities invariant is provable in TLA+, fragile to refactor |
| Multi-region invariants | geo-replication with bounded skew | Refinement + TrueTime-style assumptions modeled as fairness |

## Anti-patterns the skill explicitly refuses to emit

- Spec without an Init predicate — refuses (transition system undefined)
- Spec without a Next action — refuses
- Safety property mixed with type predicate — warns; demands split
- Liveness asserted without fairness — refuses
- Unbounded CONSTANTS without symmetry declaration — warns; state space explodes
- Claiming Apalache results from a TLC-only run (or vice versa) — refuses
- Refinement mapping that drops a state variable — warns; usually wrong
- TLC run with -deadlock false on a protocol that should be deadlock-free — warns
- assertion free test (#110) equivalent: defining an Invariant but never adding it to the TLC config — refuses (the invariant must be IN the .cfg INVARIANTS list)
- Spec output presented as 'verified' when no TLC/Apalache run produced output — refuses

## Output

Emits one of:
- **spec**: .tla module with EXTENDS, CONSTANTS, VARIABLES, Init, Next, vars, Spec ≡ Init /\ [][Next]_vars
- **mc_config**: .cfg file with CONSTANTS bindings, SYMMETRY, INVARIANTS, PROPERTIES, deadlock flag
- **invariants**: TypeOK + safety invariants + liveness properties as separate operators with English commentary
- **all**: spec + mc_config + invariants + refinement

## Fail-closed contract

- dry_run: true by default — emits spec + config, does not invoke TLC
- Missing TypeOK invariant → REJECT (well-typedness gate)
- Liveness asserted without Fairness clause → REJECT
- State-space-bound absent for an unbounded CONSTANT → REJECT
- Deliberate-violation test absent → WARN (vacuity unchecked)
- Refinement mapping syntactically broken → REJECT

## Why this skill exists (system-composer attribution)

This is the **7th end-to-end external-system absorption** through the system-composer pattern. The TLA+ / PlusCal (Leslie Lamport) + TLC model checker + Apalache symbolic checker mechanism decomposes to 8 atoms + 4 bonds + 3 topologies + 6 leverages + 2 paradoxes; common failure modes decompose to 4 existing anti-patterns. **No new entries minted.** The skill is the composition recipe + the fail-closed gates binding it.
