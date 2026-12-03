---
name: recruiting-pipeline
description: "Runs a role from open to offer as a structured, bias-resistant pipeline: define the scorecard BEFORE seeing"
---

# recruiting-pipeline

> **Tier B. FIRST-PASS hiring support — never an autonomous decision-maker.** Hiring has legal exposure
> (EEOC/anti-discrimination) and high cost-of-error; a human owns every reject/offer. The skill's whole point is to
> make the process STRUCTURED so the decision is evidence-based, not vibes-based.

Runs a role from open to offer as a structured, bias-resistant pipeline: define the scorecard BEFORE seeing
candidates, write an inclusive JD, screen resumes as a high-sensitivity rule-out, run a consistent interview kit with a
competency scorecard, set the bar by cost-of-being-wrong, and render an evidence-backed decision plus a 30/60/90
onboarding plan. Fills the HR/recruiting gap (this bundle did not exist).

## Activation Triggers

- User is hiring and needs a JD, resume screen, interview kit, scorecard, decision debrief, or onboarding plan.
- User wants a structured/consistent hiring process or a rubric for a role.
- Candidate materials need evaluating against a role.

## Step-by-Step Instructions

**Step 0 — Define the scorecard FIRST (the anti-bias anchor).** Before seeing any candidate, list the role's
must-have vs nice-to-have competencies and how each is measured. Deciding criteria
*before* data is what stops post-hoc rationalization. Get hiring-manager sign-off on the bar.

**Step 1 — Write the JD.** Real requirements only (every "required" line filters candidates — over-spec'd JDs shrink
and skew the pool); inclusive, jargon-light language; say exactly what the role is and needs. Separate must-haves from nice-to-haves explicitly.

**Step 2 — Screen resumes as a high-SENSITIVITY rule-out.** The screen is cheap and should err toward ADVANCING
(sensitive screen then specific confirm, the screen half): reject only on a clear, documented must-have miss. **Never
screen on protected attributes or their proxies** (name, school-as-prestige, employment gaps, "culture fit" as
vibe) — those are confounders, not competence. Output advance / maybe / reject WITH the reason.

**Step 3 — Build the structured interview kit.** Same questions, same order, for every candidate at a stage; behavioral
("tell me about a time…") + a work-sample / competency exercise tied to the scorecard. Each interviewer scores
independently BEFORE the debrief (no anchoring on the loudest voice).

**Step 4 — Interview = the high-SPECIFICITY confirm.** Calibrate the bar by `prioritize-by-cost-of-being-wrong`: a bad
hire usually costs far more than a missed good candidate, so the confirm step is strict — but don't let one dazzling
answer override the scorecard (a single great interview is partly luck; weight the full evidence).

**Step 5 — Decide.** Aggregate the independent scorecards, then render verdict (advance / offer / reject) with the
EVIDENCE per competency, not a gestalt. Run a debrief; dissent is data. Document the reason (also your legal record).

**Step 6 — Onboarding plan** for a hire: 30/60/90-day goals, ramp resources, first-week checklist, a buddy, and the
success metric the scorecard implied.

**Step 7 — Emit** the JD, screening rubric, interview kit, scorecard template, decision memo, and (for hires) the
onboarding plan. Mark `FIRST_PASS — hiring-manager + HR own the final decision.`

## Output Format

```
HIRE — Senior Backend Engineer — [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Scorecard (set before screening):  must: distributed-systems, on-call ownership, code quality
                                   nice: Go, payments domain   |   bar signed off ✅
JD:           [inclusive, must vs nice separated]
Screen:       42 resumes → advance 11 / maybe 7 / reject 24 (reason logged; no proxy attributes)
Interview kit: 4 stages, same Qs + work-sample; independent scoring before debrief
Decision:     candidate A → OFFER (evidence: 3/3 must-haves strong; dissent noted on Go depth)
⚠️ FIRST_PASS — hiring-manager + HR own the final call.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline:** role open → recruiting-pipeline → (ATS stages) → offer → onboarding. **Feeds into:** onboarding /

## Garbage Ledger

**PO-1 — Criteria invented after seeing candidates.** Symptom: the "requirements" shift to match whoever you liked.
Fix: Step 0 — scorecard locked and signed off BEFORE screening.

**PO-2 — Hiring for correlates of past success.** Symptom: "our best engineers came from Big-Co, so filter for Big-Co"
— a CONFOUNDER (Big-Co correlates with, but doesn't cause, performance), compounded by SURVIVORSHIP (you only see the
ones who succeeded). Fix: score on the competency itself, not its proxy. *(Wire confound cause with correlate +

**PO-3 — Unstructured interview.** Symptom: different questions per candidate, gut-feel scores — low predictive
validity, high bias. Fix: Step 3 structured kit + independent pre-debrief scoring.

**PO-4 — One dazzling answer overrides everything.** Symptom: a single great moment outweighs the scorecard (partly
luck). Fix: Step 4 — weight the full evidence; the bar is the scorecard, not a highlight.

**PO-5 — Screening on protected/proxy attributes.** Symptom: rejecting on name, gap, school prestige. Fix: Step 2 bans
protected attributes and their proxies; reject only on documented must-have misses.
