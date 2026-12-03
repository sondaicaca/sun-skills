---
name: saas-metrics
description: "names the ONE binding constraint + traces cause + ranked intervention plan"
---

# saas-metrics

Turn a pile of SaaS numbers — MRR, churn, LTV, CAC, NRR, activation — into a **complete growth diagnostic**: a scored health scorecard, a single named binding constraint, a root-cause trace from the lagging metric to its leading cause, a ranked intervention plan with impact/effort/signal-time, and a monitoring cadence. The input is a metrics snapshot; the output is a decision a PM or founder can act on Monday.

> **Tier B — claude-sonnet.** Diagnostic reasoning over business metrics. No live financial modeling or security reasoning — it reads a snapshot and prescribes.

> **Runtime-agnostic** — output is a portable SAAS_HEALTH_REPORT usable with any LLM including a local model (Ollama/LM-Studio); no paid dependency.

**The job this skill exists to do well:** most SaaS metric "analysis" is thin because it just restates the numbers next to benchmarks ("churn is 5.5%, that's high") and then lists every possible fix. That is a dashboard, not a diagnosis. A real SaaS business almost always has *one* binding constraint at a time — fixing anything else is wasted motion. This skill is opinionated about *sequence*: it names the single constraint, traces it to its leading cause, and only then prescribes — and it refuses to prescribe an acquisition fix when retention is the leak. If the output could have been written without the user's actual numbers, it failed.

---

## When to use / when not to

**Use it** whenever someone hands you SaaS KPIs and wants to know what they mean or what to do — a board-deck metrics page, a "why is churn high" question, an LTV:CAC sanity check, a flat-MRR investigation, or a general "is this business healthy" read. Also use it when the user names only one metric ("our NRR is 96%, is that bad?") — a single metric still gets the full constraint read, because no metric is interpretable alone.

**Don't use it** for: building the growth experiment itself once the constraint is known (→ `saas-cro` for acquisition/conversion work, `saas-growth` for retention/expansion loop design) · setting company strategy or the north-star metric (→ `pm-strategy`) · pricing-model design (→ `pricing-strategy`) · raw cohort data engineering (this skill reads cohort *summaries*, it does not build them from event logs).

---

## Workflow

**Step 1 — Lock the brief.** Collect whatever metrics the user has: MRR and MoM growth, churn rate (and logo churn if available), ARPU, LTV, CAC, NRR, activation rate, DAU/MAU. Also note segment and stage. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing metric — compute what you can (e.g. LTV ≈ ARPU ÷ churn rate if LTV absent), flag what you assumed, and note which metric would sharpen the read most.

**Step 2 — Score the scorecard.** Place every supplied metric against its benchmark *for this segment and stage* and mark it green / yellow / red. Compute the derived ratios (LTV:CAC, CAC payback). This is the structural pass — not the diagnosis.

**Step 3 — Name the binding constraint.** Apply the constraint framework: of all the red/yellow metrics, which one, if unfixed, makes every other fix worthless? There is usually exactly one. State it in a sentence.

**Step 4 — Trace the root cause.** The constraint is a *lagging* metric. Walk it back to the *leading* cause that actually moves it. Don't prescribe against the lagging metric — prescribe against the leading cause.

**Step 5 — Prescribe the intervention plan.** 3 specific interventions for the constraint (not for everything). Each gets expected impact, effort, and time-to-signal. Rank by `impact × ease ÷ time-to-signal`.

**Step 6 — Set the monitoring cadence.** Which metrics to watch weekly / monthly / quarterly, and the specific leading indicators that will tell the team early whether the plan is working.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a diagnosis that fails its own checklist.

---

## Metric craft — reading the numbers honestly

### The core reference table

Every metric is scored against a benchmark, but the benchmark *moves with segment and stage*. Use this as the baseline, then adjust per the notes below.

| Metric | Formula | Healthy benchmark |
|---|---|---|
| MRR | sum of monthly recurring revenue | growing >5% MoM (early-growth); >3% (scaling) |
| Churn rate (revenue) | lost MRR ÷ beginning MRR | <2%/mo SMB · <1%/mo mid-market · <0.5%/mo enterprise |
| Logo churn | customers lost ÷ beginning customers | tracked alongside revenue churn — they diverge |
| ARPU | MRR ÷ active customers | trend matters more than absolute |
| LTV | ARPU ÷ churn rate | only meaningful once churn is stable |
| CAC | (sales + marketing spend) ÷ new customers | judged via payback, not in isolation |
| LTV:CAC | LTV ÷ CAC | ≥ 3:1 healthy · <3:1 means a leak somewhere |
| CAC payback | CAC ÷ (ARPU × gross margin) | <12 months · <6 best-in-class |
| NRR | (beginning MRR + expansion − contraction − churn) ÷ beginning MRR | >100% net expansion · >110% excellent |
| Activation rate | users reaching the magic moment ÷ signups | no universal benchmark — track the trend, and treat it as churn's leading indicator |

### Why benchmarks must be segmented before they mean anything

A 4%/month churn rate is a crisis for an enterprise SaaS and merely "watch it" for a low-ACV SMB tool. Scoring a metric red against the wrong benchmark sends the team to fix a non-problem. Always state the segment you're scoring against — and if the user didn't give one, infer it (ARPU under ~$50/mo and churn above ~3% reads SMB; ARPU in the thousands with sub-1% churn reads enterprise) and say so.

### LTV:CAC is a liar when churn is unstable

LTV is `ARPU ÷ churn rate` — so a high churn rate doesn't just lower LTV, it makes the *whole ratio* unreliable, because churn itself is still moving. A reported LTV:CAC of 3:1 built on 5%+ monthly churn is fiction: the LTV input is a snapshot of a number that's actively falling. Rule: **if churn is red, the LTV:CAC line on the scorecard gets a caveat, not a verdict.** Fix churn, let it stabilize, *then* trust the ratio.

### Revenue churn and logo churn are different diseases

Losing 5% of MRR because one big account left is a *concentration* problem (fix: account management, contract terms). Losing 5% of MRR because lots of small accounts left is a *product-fit or onboarding* problem (fix: activation, value delivery). Same headline number, opposite interventions. Always report both if you have them; if you only have one, name which one and flag the blind spot.

### NRR only counts existing customers

NRR measures whether your *existing* book of business grows or shrinks on its own — expansion minus contraction minus churn, on customers you already had. New-logo revenue must never enter the calculation; it inflates the number and hides a retention leak. An NRR under 100% means the bucket leaks faster than it expands — you are running up a down escalator, and every new customer is partly just replacing a lost one.

### Aggregate metrics hide the truth — segment by cohort

A flat 4% aggregate churn can be a healthy 1.5% on customers older than 6 months and a disastrous 9% on the last two signup cohorts. The aggregate told you nothing actionable; the cohort split tells you onboarding broke recently. Whenever cohort data exists, read it. When it doesn't, name it as the single highest-value thing the team should start tracking.

---

## Diagnosis craft — from numbers to a decision

### Naming the binding constraint

A SaaS business is a leaky bucket with a hose running into it. At any moment, one of three things is the constraint:

| If the constraint is… | The symptom | Focus |
|---|---|---|
| **Retention** (the bucket leaks) | churn red, NRR ≤100%, LTV depressed by churn | stop the leak first — retention & activation |
| **Acquisition efficiency** (the hose is expensive) | CAC payback >12mo, LTV:CAC <3 *with churn green* | acquisition channels, messaging, conversion |
| **Monetization / expansion** (bucket holds but doesn't grow) | churn green, NRR ≤100%, ARPU flat | expansion paths, pricing, upsell |

The discipline: **a leaky bucket cannot be fixed by a bigger hose.** If churn is red, the constraint is retention — full stop — even if CAC also looks bad. Prescribing an acquisition fix while the bucket leaks just pours more money through a hole. Name one constraint, in one sentence, and justify why it outranks the others.

### Tracing the lagging metric to its leading cause

Every metric on the scorecard is a *lagging* indicator — it reports a result after the fact. You cannot directly "fix churn"; you fix the thing upstream of it. The trace:

| Lagging metric (the symptom) | Leading cause (what to actually fix) |
|---|---|
| High churn | Low activation / weak onboarding / no early value moment |
| Low NRR | No expansion path in the product · no usage-based upgrade trigger |
| High CAC / long payback | Wrong channels · weak positioning · low landing-page conversion |
| Flat ARPU | No upsell surface · pricing not aligned to value received |
| Low activation | Too-long time-to-value · unclear first-run · signup/value mismatch |

Prescribe against the right-hand column. A plan that says "reduce churn" is not a plan; "cut time-to-first-value from 4 days to under 1 hour by pre-loading a sample project" is.

### Ranking interventions

Three interventions for the constraint — no more, and none for non-constraint metrics. Score each:

`priority = (impact × ease) ÷ time-to-signal`

- **Impact** — how much it moves the leading cause (high/med/low → 3/2/1).
- **Ease** — inverse of effort; a one-sprint change beats a quarter-long rebuild (3/2/1).
- **Time-to-signal** — how many weeks until you can tell if it worked. Fast signal wins ties, because it lets the team correct course.

A high-impact fix you won't be able to evaluate for two quarters loses to a medium fix that shows signal in two weeks — momentum and learning speed are themselves leverage.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline or a bare metrics table in place of the full diagnostic.

```
## SAAS METRICS DIAGNOSTIC — [company / context]

### 1. BRIEF
Segment · Stage · Goal · Metrics supplied · Metrics inferred or assumed (with note)

### 2. METRIC SCORECARD
Table: Metric | Value | Benchmark (this segment) | Status 🟢/🟡/🔴 | Note
Derived: LTV:CAC · CAC payback

### 3. CONSTRAINT DIAGNOSIS
The one binding constraint, in a sentence + why it outranks the others.

### 4. ROOT-CAUSE TRACE
Lagging metric → leading cause → the specific upstream thing to fix.

### 5. INTERVENTION PLAN
3 interventions for the constraint. Each: what · expected impact · effort · time-to-signal · priority score. Ranked.

### 6. MONITORING CADENCE
Weekly / Monthly / Quarterly watch-list + the leading indicators that confirm the plan is working.

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"run saas-metrics — MRR $180k growing 3% MoM, monthly churn 5.5%, LTV $1,400, CAC $900, NRR 96%, activation 22%"* — segment inferred SMB (high churn, mid ARPU), stage inferred early-growth (sub-$250k MRR, single-digit growth), goal: find the binding constraint.

### 1. BRIEF
- **Segment:** SMB — inferred from 5.5% monthly churn and an implied ARPU around $90/mo (not stated; see assumptions).
- **Stage:** Early-growth — $180k MRR, 3% MoM.
- **Goal:** Identify the single binding constraint and prescribe against it.
- **Metrics supplied:** MRR, MoM growth, monthly revenue churn, LTV, CAC, NRR, activation rate.
- **Metrics inferred / assumed:** ARPU not given — implied ≈ $90/mo from LTV $1,400 ÷ (1 ÷ 0.055 ≈ 18-month lifetime). Logo churn not given — **blind spot, flagged below.** Gross margin assumed 80% for payback math. Cohort split not available — flagged as the top thing to start tracking.

### 2. METRIC SCORECARD

| Metric | Value | Benchmark (SMB, early-growth) | Status | Note |
|---|---|---|---|---|
| MRR | $180k | growing | 🟢 | Healthy absolute level for the stage |
| MoM growth | 3% | >5% | 🟡 | Below target — but this is a *symptom*, see diagnosis |
| Revenue churn | 5.5%/mo | <2%/mo | 🔴 | Severe. ~49% of revenue lost per year before any growth |
| Logo churn | not supplied | track alongside revenue churn | ⚪ | **Blind spot** — cannot tell if this is concentration or broad fit failure |
| ARPU | ≈$90/mo (implied) | trend | 🟡 | Estimated, not measured |
| LTV | $1,400 | meaningful only if churn stable | 🔴 caveat | Built on 5.5% churn — this number is *actively falling*; treat as unreliable |
| CAC | $900 | judged via payback | 🟡 | Not bad in isolation |
| LTV:CAC | 1.56:1 | ≥3:1 | 🔴 caveat | Below 3:1 — but the LTV input is fiction until churn stabilizes |
| CAC payback | ≈12.5 months | <12mo | 🟡 | $900 ÷ ($90 × 0.80). Borderline, not the crisis |
| NRR | 96% | >100% | 🔴 | Existing book shrinks ~4%/yr on its own — leaky bucket confirmed |
| Activation | 22% | track the trend | 🔴 | Low — and this is churn's leading indicator |

### 3. CONSTRAINT DIAGNOSIS
**The binding constraint is retention.** At 5.5% monthly churn the company loses roughly half its revenue base every year, and NRR at 96% confirms the existing book shrinks on its own. This outranks every other red on the board: the LTV:CAC of 1.56:1 *looks* like an acquisition problem, but LTV is `ARPU ÷ churn` — it is depressed almost entirely *by* the churn, not by a weak funnel. CAC payback at ~12.5 months is borderline, not broken. Pouring acquisition spend into a bucket leaking 5.5%/month means new customers are largely just replacing lost ones — a bigger hose cannot fix a leaking bucket. Fix retention; LTV, LTV:CAC, NRR, and even MoM growth all recover behind it.

### 4. ROOT-CAUSE TRACE
**Lagging metric:** 5.5% monthly revenue churn (and NRR 96%).
**Leading cause:** activation at 22%. Roughly four in five signups never reach the product's value moment — they were always going to churn; they just hadn't gotten around to it. Churn this high on an SMB product is almost never a competitor or a price objection. It is customers who never got far enough in to have a reason to stay.
**The specific thing to fix:** the path from signup to first realized value. The 78% who don't activate are the churn pipeline. Secondary trace: with no expansion trigger in the product, even activated customers don't grow — which is why NRR can't clear 100% even if churn improves.

### 5. INTERVENTION PLAN
Three interventions, all aimed at the leading cause (activation), ranked by `(impact × ease) ÷ time-to-signal`.

| # | Intervention | Expected impact | Effort | Time-to-signal | Priority |
|---|---|---|---|---|---|
| **1** | **Redesign first-run onboarding to hit the magic moment in the first session** — strip optional setup, pre-load a sample/template so the user *sees* value before they have to create it. | High — activation is the direct lever on churn (impact 3) | One sprint — front-end + onboarding copy (ease 3) | ~2 weeks (activation rate of new cohorts visible fast) | (3×3)÷2 = **4.5** |
| **2** | **Trigger-based onboarding emails + in-app nudges for the first 7 days** — behavior-triggered (not time-triggered), each one pushing toward the magic moment; re-engage the stalled. | High — recovers a slice of the 78% non-activators (impact 3) | Low-medium — lifecycle tooling + 4–5 messages (ease 2) | ~3 weeks (needs a cohort to age 7 days) | (3×2)÷3 = **2.0** |
| **3** | **Instrument and segment churn by signup cohort and by activation status** — not a fix itself, but it converts the activation hypothesis into a measured fact and tells you if logo churn is concentration or broad. | Medium — unblocks all future targeting (impact 2) | Low — analytics config, no product build (ease 3) | ~1 week (data starts flowing immediately) | (2×3)÷1 = **6.0** |

**Sequence:** start **#3** immediately (cheapest, fastest signal, and it de-risks #1 and #2 by confirming the diagnosis), ship **#1** in the same sprint, layer **#2** once #1's onboarding flow exists so the emails point at the new magic moment.

### 6. MONITORING CADENCE
- **Weekly:** activation rate of each new signup cohort (the leading indicator — this moves first) · new-MRR vs. churned-MRR · week-1 retention curve.
- **Monthly:** revenue churn, logo churn (once #3 ships), NRR, MoM growth, ARPU trend.
- **Quarterly:** full cohort retention curves, LTV (re-trust it only once churn has held under ~3% for two months), LTV:CAC, CAC payback.
- **The signal that the plan is working:** activation rate on post-redesign cohorts climbing toward 40%+ within 3–4 weeks, followed by a measurable bend in those cohorts' month-1 and month-2 churn. If activation moves but churn doesn't follow within ~8 weeks, the magic moment chosen for #1 was the wrong one — re-trace.

### 7. QUALITY CHECK
- All 7 sections present and fully written ✅
- Every supplied metric scored against a *segment-specific* benchmark ✅
- LTV / LTV:CAC carry the "unstable churn" caveat rather than a false verdict ✅
- Exactly one binding constraint named, with justification for why it outranks the others ✅
- Interventions prescribed against the leading cause (activation), not the lagging metric (churn) ✅
- Exactly 3 interventions, all for the constraint, each with impact / effort / time-to-signal / score ✅
- Blind spots named explicitly (logo churn missing, ARPU inferred, no cohort data) ✅
- Diagnosis is unmistakably built on *these* numbers — not reusable for a different company ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full deliverable | Skill stopped at the scorecard | Step 7 forbids shipping an outline — always produce all 7 sections fully written, including the intervention plan and cadence |
| Diagnosis could have been written without the user's numbers | Generic "watch your churn" advice instead of input-specific tracing | Every section must reference the actual values; the constraint and interventions must change if the numbers change |
| Prescribing an acquisition fix while retention is the leak | Wrong constraint named — chasing the worst-looking ratio instead of the binding one | A leaky bucket can't be fixed with a bigger hose: if churn is red, the constraint is retention, period |
| Treating LTV:CAC as a verdict when churn is unstable | LTV = ARPU ÷ churn, so a moving churn rate makes the ratio fiction | When churn is red, the LTV:CAC line gets a caveat, not a conclusion |
| Revenue churn and logo churn treated as the same thing | Metric confusion | Report both — one big account leaving is a concentration problem, many small ones is a fit problem; opposite fixes |
| NRR inflated by counting new-logo revenue | Wrong formula | NRR is *existing-customer* expansion minus contraction minus churn only — new logos never enter it |
| Aggregate churn read as the whole story | Cohort masking | Segment by signup cohort; if no cohort data exists, name it as the #1 thing to start tracking |
| Lagging-only dashboard, no early warning | No leading indicators in the cadence | Always include activation rate and weekly active usage as the early-warning signals |
| Ten interventions, none sequenced | Prescribing for every red metric instead of the constraint | 3 interventions, all for the constraint, ranked by (impact × ease) ÷ time-to-signal |

---

## Quality check

- All 7 sections present and fully written — no section reduced to a header or a "TBD".
- Every supplied metric is scored against the benchmark *for the inferred segment and stage*, not a generic one.
- Exactly one binding constraint is named, in a sentence, with a stated reason it outranks the other reds.
- The intervention plan prescribes against the *leading cause* from the root-cause trace, not against the lagging metric.
- Exactly 3 interventions, all targeting the constraint, each with impact, effort, time-to-signal, and a priority score — and they are ranked.
- LTV / LTV:CAC carry a caveat whenever churn is red rather than being reported as a verdict.
- Inferred or assumed inputs and missing metrics (logo churn, ARPU, cohorts) are named as blind spots.
- The diagnostic is unmistakably built on the user's actual numbers — swapping in a different company's metrics would produce a visibly different output.

---

## Integration

**Standalone** — produces a complete diagnostic alone. Optionally:
- Fed by `pm-strategy` — the north-star metric informs which metrics matter most and what "healthy" means for this company.
- Feeds into `saas-cro` — when the named constraint is acquisition efficiency, the intervention plan hands off there.
- Feeds into `saas-growth` — when the constraint is retention or expansion, the intervention plan hands off there for loop design and experiment build.
