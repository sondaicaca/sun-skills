---
name: spaced-review-scheduler
description: "item set + recall history → a spaced-repetition review schedule (the RETENTION layer beside language-tutor's teaching)"
---

# spaced-review-scheduler

Turn a set of items to remember + their recall history into a **spaced-repetition review schedule** — what to review today, when each item comes back next, and how many new items to add — so things are reviewed *just before* they'd be forgotten, not too early (wasteful) or too late (relearning). This is the **retention layer beside `language-tutor`**: the tutor teaches and explains a concept; this makes it *stick* over weeks and months.

> **Tier B — claude-sonnet.** Scheduling + memory-science reasoning. No financial or security reasoning. Fail-closed on sustainable load / no guilt-driven dark patterns.

**The job this skill exists to do well:** cramming and re-reading feel productive but decay fast; the durable approach is spaced retrieval — revisit each item at expanding intervals timed to your forgetting curve. Reviewing too early wastes time on what you already know; too late means relearning from scratch. The schedule's job is to put each item back in front of you at the moment of maximum learning value, within a humane daily budget.

## When to use / when not to

**Use it** to build a review/study schedule, plan vocab or kanji retention, prep for a language exam by a date, decide what to review today, or set a sustainable new-item pace.

**Don't use it** to teach/explain the material or correct usage (→ `language-tutor`), or as a clinical memory intervention.

## Step-by-Step Instructions

**Step 0 — Frame goal + budget.** specify then generate + `respect-the-cognitive-budget`: the retention goal, the realistic minutes/day, and the horizon (an exam date, or open-ended). The budget caps everything — an unrealistic schedule is abandoned.

**Step 1 — Schedule each item by recall history.** Space the repetitions

**Step 2 — Review at the edge of forgetting (desirable difficulty).** `forgetting-improves-learning` (#50): the highest-value review is the one where recall is effortful-but-possible — just before you'd forget. Don't schedule reviews so early they're trivial (no learning, wasted time); a little forgetting before review strengthens memory.

**Step 3 — Build today's queue by risk + info-gain.** Cap the queue to the time budget; within it, order by what's most at-risk of being lost and `maximize-information-gain` / `weight-by-surprisal`: the items you're least sure about (recent lapses, never-passed) carry the most learning value — front them. Overdue items first, then due, then optional new.

**Step 4 — Control new-item intake.** Add new items only as fast as the review load stays inside the budget — flooding new cards spikes future review days and `respect-the-cognitive-budget` is violated. chunk to fit working memory: small, steady intro beats a big batch.

**Step 5 — Load-balance the calendar.** Spread reviews so no single day spikes (a wall of 300 reviews gets skipped). pool independent variation smooths the daily count toward the budget; nudge intervals slightly to flatten peaks.

**Step 6 — Wellbeing gate (fail-closed).** Keep the load sustainable and honest: no manipulative streak-guilt, no FOMO/"you'll lose everything" pressure, no schedule that demands unhealthy hours. Encourage consistency kindly (`the-boring-consistency-wins` #69), not compulsion. If the goal needs more than a humane daily budget allows, say so and re-scope rather than overload.

## Output Format

```
REVIEW SCHEDULE — set: 200 Spanish vocab · goal: retain for exam in 6 wks · budget: 15 min/day — 2026-05-30
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TODAY'S QUEUE (cap ~40 items / 15 min, ordered by risk):
  OVERDUE (12): items lapsed last review — shortened interval, reviewed first
  DUE (20): on-schedule recalls — successful → interval ×~2.2 next
  NEW (8): intro ramp (today → +1d → +3d), capped so review load stays in budget
PER-ITEM RULE: pass → lengthen interval (expanding); lapse → reset toward short; ease adjusts per result
EDGE-OF-FORGETTING: intervals timed just before predicted forgetting — not early (wasteful), not late (relearn) (#50)
NEW-ITEM PACE: 8/day max (keeps the 6-wk review load ≤15 min/day) — raise only if days run under budget
LOAD BALANCE: next 7 days projected 38/41/36/40/39/35/42 reviews — smoothed, no spike day
WELLBEING GATE: sustainable 15 min/day ✓ | no streak-guilt/FOMO pressure ✓ | re-scope if horizon needs >budget
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

## Garbage Ledger

**SRS-1 — Cram, then forget.** Symptom: mass review once, decay fast. Fix: Step 1 — expanding spaced intervals.
**SRS-2 — Review too early.** Symptom: drilling items you clearly know. Fix: Step 2 — review at the edge of forgetting (#50), not before.
**SRS-3 — New-card flood.** Symptom: 100 new cards → an unmanageable review pile next week. Fix: Step 4 — cap intake to the budget.
**SRS-4 — Spike days.** Symptom: 300 reviews land on one day, get skipped. Fix: Step 5 — load-balance the calendar.
**SRS-5 — Streak guilt.** Symptom: manipulative "don't break your streak" pressure. Fix: Step 6 fail-closed wellbeing gate — kind consistency, not compulsion.

## Distinct from
`language-tutor` (teaches, explains, and corrects the material; this SCHEDULES spaced review so it's retained over time) · a clinical memory intervention (medical; this is study scheduling) · `format-adapter` (renders to Anki/calendar; this computes the schedule). Output type **REVIEW_SCHEDULE** ← ITEM_SET|HISTORY.
