---
name: game-balance-tuner
description: "mechanic/economy → a tuned difficulty curve, economy, and progression pace (the tuning layer below game-design-architect)"
---

# game-balance-tuner

Turn a mechanic or economy into a **balance plan** — a difficulty curve that stays in the fun band, an economy whose sources and sinks don't inflate or starve, a progression pace that tracks the player's growing skill, plus the specific levers to change and how to playtest them. This is the **tuning layer below `game-design-architect`**: the architect decides *what* the game is; this makes it *feel right* to play.

> **Tier B — claude-sonnet.** Systems-tuning reasoning. No financial or security reasoning. Fail-closed on compulsion-loop / predatory-monetization dark patterns.

**The job this skill exists to do well:** a good idea plays badly when it's mistuned — too easy then a brick wall, an economy that inflates to meaninglessness, rewards that come too slow (boredom) or too fast (no stakes). Balance is a control problem: keep the player in the flow band between boredom and frustration as their skill rises, damp oscillations so difficulty doesn't yo-yo, and never tune to an engagement proxy that quietly makes the game worse (or predatory).

## When to use / when not to

**Use it** to fix a difficulty curve, balance an in-game economy, pace progression/unlocks, diagnose a churn cliff, or tune numbers before a playtest.

**Don't use it** to invent the core concept/mechanics (→ `game-design-architect`), or to set real-money pricing/business model (a business + ethics call — this tunes *play*, and hard-blocks predatory patterns).

## Step-by-Step Instructions

**Step 0 — Set the flow band.** specify then generate + defend a viable band (homeostasis): name the target experience and the band to hold — challenge slightly above current skill (flow), never far below (boredom) or far above (frustration). This band is the setpoint everything else regulates toward.

**Step 1 — Shape the difficulty curve.** `build-and-release-tension`: difficulty should rise, peak, and ease in waves — not a flat grind or a sudden wall. `act-on-the-rate-not-just-the-error` (L control / derivative): ANTICIPATE the player's skill growth (they get better as they play) and ramp ahead of it, rather than only reacting after they're bored. Locate the current churn cliff and smooth it.

**Step 2 — Balance the economy (sources vs sinks).** For each currency/resource, map sources (in) against sinks (out) and the net flow over time — runaway sources inflate, missing sinks hoard, starved sources frustrate. Guard `the-bounty-breeds-cobras` (#28/cobra) and exploit loops: a reward that can be farmed faster than intended corrupts the economy. Aim for a stable net flow in the target band.

**Step 3 — Pace progression with hysteresis.** Set unlock/reward cadence to the flow band; apply a `hysteresis-band` so difficulty/matchmaking doesn't oscillate (a tiny skill change shouldn't flip the player between trivial and brutal). Reward cadence: frequent enough to sustain, spaced enough to keep stakes.

**Step 4 — Name the specific levers + safe ranges.** Don't say "make it harder" — name the numbers/rules to change (enemy HP, drop rate, XP curve, cost), the expected effect, and a SAFE range to stay inside. decide at the margin — tune the smallest change that moves the curve, then re-measure.

**Step 5 — Playtest metric.** Define what to measure to PROVE it's in-band (completion rate per stage, time-to-clear, churn point, currency balance over a session) and the target values. update on evidence — tuning is iterative; playtest, observe, adjust. Don't ship balance on intuition alone.

**Step 6 — Proxy + wellbeing gate (fail-closed).** optimizing a proxy corrupts it (#116, Goodhart): do NOT tune to engagement/retention/ARPU at the cost of fun — a curve optimized purely for time-on-device or spend is the corruption. **Wellbeing gate (hard):** no compulsion loops, no manufactured FOMO/loss-aversion traps, no pay-to-win-by-frustration or loot-box dark patterns, age-appropriate; flag predatory monetization rather than tune it. The skill recommends — designers + players own the experience.

## Output Format

```
BALANCE PLAN — mechanic: roguelike run economy · pain: "wall at floor 5, gold inflates late" — target: challenging-but-fair — 2026-05-30
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FLOW BAND: keep clear-rate per floor ~60-75% (flow); <40% = wall, >90% = boring
DIFFICULTY CURVE: floors 1-4 ramp gently; the floor-5 spike is a WALL (clear-rate ~30%) → smooth it
  + ramp enemy scaling to ANTICIPATE skill growth (derivative), waves not a cliff
ECONOMY: gold sources (drops) outpace sinks (shop) after floor 6 → inflation. Add a scaling sink (reroll cost ↑) ;
  guard the chest-farm exploit (cobra) — cap farmable gold/floor
PROGRESSION: unlock cadence every ~2 floors; hysteresis on difficulty so a single good run doesn't spike floor 6
LEVERS (specific + safe range): floor-5 enemy HP −15% (range −10..−20%) · shop reroll cost +25%/floor · drop rate −10% post-floor-6
PLAYTEST METRIC: per-floor clear-rate in 60-75% band; session gold curve flat not rising; floor-5 churn ↓
PROXY GUARD: do NOT tune to session-length/ARPU at fun's expense (#116)
WELLBEING GATE: no compulsion loop ✓ | no FOMO/loot-box dark pattern ✓ | age-appropriate ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

## Garbage Ledger

**GBT-1 — Flat grind or brick wall.** Symptom: monotone difficulty then a sudden spike. Fix: Step 1 — build/release waves + anticipate skill growth.
**GBT-2 — Economy inflation/hoarding.** Symptom: currency becomes meaningless or starved. Fix: Step 2 — balance sources vs sinks; cap exploits (cobra).
**GBT-3 — Difficulty yo-yo.** Symptom: tiny skill changes flip trivial↔brutal. Fix: Step 3 hysteresis band.
**GBT-4 — "Just make it harder."** Symptom: vague tuning. Fix: Step 4 — specific levers + safe ranges + smallest effective change.
**GBT-5 — Engagement over fun.** Symptom: tuned for time-on-device/spend. Fix: Step 6 Goodhart proxy guard + fail-closed wellbeing gate.

## Distinct from
`game-design-architect` (invents the concept, mechanics, and systems; this TUNES the numbers/curves/economy of an existing design to feel right) · real-money pricing/monetization strategy (a business + ethics decision; this tunes play and hard-blocks predatory patterns) · `format-adapter` (renders the plan). Output type **BALANCE_PLAN** ← MECHANIC|ECONOMY.

- **titrate to the interior optimum** — defend a viable band (flow band between boredom and frustration) + decide at the margin re-measure loop = closed-loop hold at the interior optimum.
