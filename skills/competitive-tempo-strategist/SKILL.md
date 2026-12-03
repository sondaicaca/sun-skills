---
name: competitive-tempo-strategist
description: "Design initiative-by-relative-tempo against a named adversary — map BOTH decision loops, gate on whether the arena even rewards tempo, audit orientation before speed (fast on a wrong model just errs faster), shorten the slowest stage of YOUR loop, force the adversary to answer st"
---

# competitive-tempo-strategist

> **Tier B.** "Move faster" fails in two opposite ways, and both are named: speed with orientation cut is
> cycling fast into wrong moves (the bond's own deletion test — fast on a stale model just errs faster), and
> raw cycle-count is a proxy that corrupts (ship-frequency up, initiative unchanged, quality debt compounding).
> Tempo is RELATIVE and it is measured at the adversary: the win condition is their actions answering your
> previous state.

**Single job:** given an arena, a named adversary, and both sides' decision loops, gate on whether tempo even
pays here; audit orientation quality before touching speed; find and shorten the slowest stage of your loop;
design moves that force the adversary to answer stale situations; and emit `competitive_tempo_plan{...}` whose
tempo claim is measured as adversary reaction lag — never as your own ship count.

## Activation Triggers
Any request to out-pace, out-iterate, or stop reacting to a competitor — or to judge whether "ship faster" is
the right directive at all.

## Protocol

1. **ARENA GATE** — does this arena reward tempo? Read the CUSTOMER'S decision cycle, not the competitor's: a
   90-day compliance review bounds the useful release tempo no matter what the rival ships; trust/stability
   arenas: fast-moving demand, short buyer cycles, attention markets, adversarial security. Mixed arenas get a
   SUBARENA split (tempo where discovery lives, patience where the contract lives). Patience-rewarding →
   verdict NOT-A-TEMPO-ARENA with the alternative named — fail-closed, never a faster-is-better default.
2. **LOOP INVENTORY** — map BOTH loops end-to-end as stages with cycle times: observe (signal collection) →
   orient (model update) → decide (authority latency) → act (ship/execute). Theirs is estimated from observable
   reaction lags (how long from your move to their answer), labeled as estimate with basis. RELATIVE tempo is
   the only number that matters. Unknown cycle times → PARTIAL.
3. **ORIENTATION AUDIT** — apply update on evidence BEFORE any speed work: how fresh is the model the
   loop runs on, which leading indicators feed it, where does it go stale? **A directive to cut research/
   validation to gain speed is refused by name** — it deletes the bond's second atom, and the deletion test
   says what remains: cycling fast into wrong moves. Guard: tempo means acting on the
   SETTLED read faster, not twitching at every competitor blip — answering every rival feature is THEIR tempo
   owning YOURS.
4. **CONSTRAINT** — identify the constraint in YOUR loop: shorten the SLOWEST stage, not the most
   visible one. Decision latency (approval chains) usually dominates build time; observation latency (quarterly
   research) dominates when evidence arrives stale. Speeding a non-constraint stage changes nothing but the
   queue in front of the constraint.
5. **TEMPO MOVES** — assemble **tempo advantage**: moves that force the adversary to answer your LAST
   position while you take the next one. probe before committing: cheap reversible probes force their
   reaction and reveal their orientation at low cost. classify decision by reversibility: reversible
   moves run at loop speed; irreversible ones wait for evidence — tempo discipline is knowing which is which,
   not uniform speed. Each move's contract entry states what it forces the adversary to answer.
6. **SUSTAINMENT** — the Red Queen clause (#86): tempo advantage is relative and DECAYS — the adversary speeds
   up, so the plan budgets continuous improvement just to hold the gap, and prices tempo's real costs (error
   rate, team burnout, quality debt — the recall in sales calls is what spent tempo looks like). #85: no tempo
   posture is strictly best — a faster rival can be beaten by changing the GAME's axis, not the speed.
   **The tempo metric is adversary reaction lag** (are they answering staler and staler states?), never your
   own ship count.
7. **RESIDUALS + VERDICT** — what the plan rides on (adversary-loop estimates, arena stability, the
   constraint's actual shortening); verdict ∈ {TEMPO-ADVANTAGE-VIABLE, VIABLE-IN-SUBARENA, NOT-A-TEMPO-ARENA,
   PARTIAL}.

## When NOT to use
- No named adversary (pure execution speed, internal throughput) → effort-triage-allocator / process work;
  tempo is RELATIVE by definition.
- Pricing/positioning response to one competitor move → competitive positioning lanes; this skill designs the
  standing loop, not one answer.
- The bottleneck is a production system, not a decision loop → theory-of-constraints flow.
