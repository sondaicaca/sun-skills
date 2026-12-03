---
name: deal-qualifier
description: "the discovery + qualification layer between outreach (reply) and negotiate/close"
---

# deal-qualifier

Turn an opportunity + whatever discovery exists into a **qualification verdict — PURSUE, NURTURE, or DISQUALIFY — with the evidence behind it, the gaps still open, and the next questions to ask**. This is the layer **between a reply and a negotiation**: outreach earns the conversation, this decides whether the conversation is worth your finite selling time, and only qualified deals should reach the close.

> **Tier B — claude-sonnet.** Strategy + discovery reasoning. No financial or security reasoning; recommends, never commits.

**The job this skill exists to do well:** most selling time is burned on deals that were never going to close. The expensive mistake is not losing a deal — it is *spending a quarter on a deal you should have disqualified in week one*. But the usual fix (a rigid BANT/MEDDIC checklist read top-to-bottom) qualifies on the wrong thing: it weights a champion's enthusiasm (a loud positive signal) over the base rate that no-budget, no-authority, no-compelling-event deals don't close. So this skill screens cheap-then-deep, asks the question whose answer would most change the verdict next, and refuses to call a deal qualified when no viable deal (ZOPA) even exists.

---

## When to use / when not to

**Use it** when someone asks "is this deal real / worth pursuing?", "what should I ask on the discovery call?", "why is this stuck?", wants a deal reviewed before forecasting it, or needs a disqualify decision they keep avoiding.

**Don't use it** to *write* the outreach (→ `sales-outreach-engine`), to gather firmographic facts about a company (→ `account-research`), or to roll up many deals into a forecast/pipeline view (that is the CRM-analytics plugin — this reasons about ONE opportunity).

## Step-by-Step Instructions

**Step 0 — Frame the decision + the asymmetry.** State the one thing this qualification decides (advance a stage / keep investing time / drop). Set the cost of being wrong for THIS stage: early-funnel a false-PURSUE only costs a few touches, so screen loosely; late-funnel a false-PURSUE costs a forecasted quarter, so screen hard. `prioritize-by-cost-of-being-wrong` sets how strict the bar is.

**Step 1 — Fast screen (cheap kill first).** triage by severity and urgency + the screen half of sensitive screen then specific confirm: run the few disqualifiers that are cheap to check and fatal if true — wrong ICP, no real problem (a "nice to have"), no budget *band* anywhere near your floor, a blocking compliance/legal reality. If any fires, **kill it now** and skip the expensive deep-qualify. Bias this screen to be *sensitive* (catch all real bad-fits) early-funnel, *specific* (avoid killing a good deal) late-funnel.

**Step 2 — Deep-qualify the survivors by dimension.** For each of pain (real + owned + costed), authority (who decides + who can block), budget & **ZOPA** (is there spend that overlaps your floor at all), timing & compelling event (why now, not "someday"), and fit — score it, cite the *evidence* (a quote/fact, not a vibe), and attach a confidence. respect the base rate: a single enthusiastic champion does not override the prior that deals with no economic buyer and no compelling event rarely close — weight the prior, not just the loud signal.

**Step 3 — Test feasibility, not just interest.** `agreement-lives-in-the-overlap`: is there a deal that satisfies both their constraints and your floor? If their budget ceiling sits below your floor with no movable boundary, this is **not** a qualified deal no matter how friendly the calls — name it and either change a boundary (descope, restructure, find new budget) or disqualify. Map *their* know your best alternative — do-nothing, a competitor, build-in-house — because their walk-away sets the real ceiling, and yours (other deals competing for the time) sets your floor.

**Step 4 — Rank the open gaps by what they'd change.** `maximize-information-gain`: you don't need to know everything — you need the *one* answer that most moves the PURSUE/DISQUALIFY line. List the unknowns and rank the next discovery questions by how much each would change the verdict, not by checklist order. update on evidence: qualification is a posterior you sharpen each touch, not a one-time stamp — re-run as answers arrive.

**Step 5 — Verdict + opportunity cost.** Emit PURSUE / NURTURE (real but not now — set the re-qualify trigger) / DISQUALIFY, with confidence. weigh opportunity cost: every hour on this deal is an hour not on a better-fit one — a 3/5 deal that crowds out a 5/5 is a *disqualify by opportunity cost* even if it could eventually close. Guard anchor and under adjust (#196): don't let the first ACV number (theirs or your hope) anchor the verdict — score the evidence.

**Step 6 — Honesty / wellbeing gate (fail-closed).** Never manufacture a fake "compelling event" or urgency to force the deal forward; qualify the *real* situation. Discovery questions serve mutual fit-finding, not pressure or extraction. Do not infer or record protected attributes, and respect anything shared in confidence. The skill **recommends** — a human owns the call to pursue or drop a relationship. If the honest read is "we can't actually help them," say disqualify and why.

## Output Format

```
DEAL QUALIFICATION — [prospect] · [offer] · stage: [discovery] — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Decision this sets: advance to proposal?   | cost-of-wrong (this stage): HIGH → screen hard
FAST SCREEN: PASS (ICP ✓, real owned pain ✓, budget band plausible ✓, no legal blocker)
SCORECARD (evidence-backed):
  Pain        4/5  "lost 2 enterprise renewals to downtime" (quote)            conf: high
  Authority   2/5  champion is an IC; economic buyer not yet identified         conf: med  ← GAP
  Budget/ZOPA 3/5  band $40–60k vs our $50k floor → overlap is THIN             conf: med
  Timing      2/5  "sometime this year" — no compelling event                   conf: high ← GAP
  Fit         5/5  textbook ICP                                                 conf: high
FEASIBILITY: ZOPA exists but thin (their ceiling ≈ our floor); their BATNA = do-nothing (weak urgency)
VERDICT: NURTURE (confidence: med) — real fit, but no economic buyer + no compelling event
TOP GAPS (ranked by info-gain): 1) who signs + their priority?  2) what breaks if they wait 2 quarters?
NEXT QUESTIONS: "Who else has to bless a $50k spend?" · "What happens at the next renewal if nothing changes?"
OPPORTUNITY COST: a 5/5 inbound is waiting — don't let this 3/5 crowd it out
RECOMMENDED NEXT ACTION: 1 value touch + re-qualify when an economic buyer or compelling event appears
HONESTY GATE: no manufactured urgency ✓ | real situation qualified ✓ | human owns drop/pursue ✓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

## Garbage Ledger

**DQ-1 — Qualify on enthusiasm.** Symptom: "they LOVE it, mark it qualified" with no economic buyer or compelling event. Fix: Step 2 respect the base rate — weight the prior, score the evidence, not the volume of excitement.

**DQ-2 — Checklist read top-to-bottom.** Symptom: grinding every BANT box in order while the deal-killer question goes unasked. Fix: Step 4 `maximize-information-gain` — ask the answer that most moves the verdict next.

**DQ-3 — Interest mistaken for a viable deal.** Symptom: friendly calls but their budget ceiling is below your floor. Fix: Step 3 `agreement-lives-in-the-overlap` (ZOPA) — no overlap = not qualified; change a boundary or disqualify.

**DQ-4 — Sunk-time pursuit.** Symptom: "we've put 6 weeks in, we can't drop it now." Fix: Step 5 weigh opportunity cost — past time is spent; judge only the next hour vs a better-fit deal.

**DQ-5 — Manufactured urgency.** Symptom: inventing a fake deadline/scarcity to force progression. Fix: Step 6 fail-closed honesty gate — qualify the real situation; never fabricate a compelling event.

**DQ-6 — Anchored verdict.** Symptom: the first ACV figure fixes the score regardless of evidence. Fix: Step 5 guard anchor and under adjust (#196) — adjust to the evidence, not the anchor.
