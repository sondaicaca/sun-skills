---
name: pm-epic-hypothesis
description: "falsifiable if/then hypothesis + riskiest assumption + kill threshold"
---

# pm-epic-hypothesis

Turn a rough initiative — "we should build X" — into a **complete, falsifiable epic hypothesis card**: an if/then statement with a measurable outcome, an honest ledger of the evidence for and against it, the single riskiest assumption named explicitly, a sequenced set of cheap discovery experiments with success signals and time-boxes, and a kill threshold that will actually be honored. A PM copies this card straight into a discovery doc, a backlog ticket, or a stakeholder review.

> **Tier B — claude-sonnet.** Structured product reasoning. No financial or security stakes.

**The job this skill exists to do well:** most epic framing is thin because it dresses a decision already made up as a hypothesis — the "test" is designed to pass, the outcome is unmeasurable ("users will be happy"), and the kill threshold is missing so the team never actually stops. This skill is opinionated about *falsifiability*: a real hypothesis names what would prove it **wrong**, the riskiest assumption is surfaced and attacked first, the cheapest experiment comes before the expensive one, and the kill threshold is concrete enough that a team reading it six weeks later knows exactly when to walk away. If the card could have been written without knowing the specific idea — or if every experiment is rigged to confirm — the skill failed.

---

## When to use / when not to

**Use it** whenever someone wants to frame, de-risk, or pressure-test an initiative before it enters the backlog — "frame this epic", "should we build this", "what's the riskiest assumption", "give me a cheap way to test this", or any case where a build decision is looming and the evidence is thin. Also use it when an epic is already in the backlog but was never validated — it is never too late to write the hypothesis.

**Don't use it** for: validating that a *problem* exists in the first place (→ `pm-discovery` — that's the input to this skill); writing the full build spec once the hypothesis is confirmed (→ `prd`); breaking a confirmed epic into stories (→ `pm-story-map`); or prioritizing across many epics (→ `pm-prioritization`). This skill frames *one* initiative as a testable bet.

---

## Workflow

**Step 1 — Lock the brief.** Collect: the idea, the target persona, the desired outcome, any evidence the team already has, and how soon a build decision is needed. Persona and outcome can usually be inferred from the idea — infer them, but flag the inference in the BRIEF so the PM can correct it. Never stall waiting for evidence: if the team has none, that is itself a finding — note "no prior evidence" and let the experiments carry the full validation load. Only batch-ask if the *idea itself* is too vague to frame (e.g. "improve onboarding" with no direction).

**Step 2 — Write the if/then.** Convert the idea into one if/then sentence with a *measurable* then-clause (see *Hypothesis craft*). This is the spine — everything else tests this sentence.

**Step 3 — Build the evidence ledger.** List signal *for* and signal *against*, honestly. A ledger with only supporting evidence is a sales pitch, not a hypothesis.

**Step 4 — Name the riskiest assumption.** Of everything the hypothesis quietly assumes, identify the one that, if false, kills the epic — and that you have the *least* evidence for. This drives experiment ordering.

**Step 5 — Sequence the Tiny Acts of Discovery.** Design 2–3 experiments, cheapest first, each attacking an assumption (the riskiest first). Each gets a measurable success signal and a time-box.

**Step 6 — Set the kill threshold.** Write the concrete result that ends the epic. It must be specific enough that a team would actually honor it.

**Step 7 — Quality check.** Run the checklist below. If any line fails — unmeasurable outcome, rigged experiment, vague kill threshold — fix it before delivery. Never ship a card that fails its own checklist.

---

## Hypothesis craft

### The if/then sentence

The whole card hangs off one sentence. Its shape:

```
If we [specific action/solution] for [specific persona],
then we will [measurable outcome with a number and a direction].
```

Two halves, two common failures:

- **The "if" is too big.** "If we redesign onboarding" is an epic-sized blob. Narrow to the specific change being bet on: "if we replace the 5-step signup with a single-screen flow". A hypothesis you can't test in weeks isn't a hypothesis.
- **The "then" is unmeasurable.** "Then users will be happy / love it / be more engaged" cannot be proven wrong, so it isn't a hypothesis — it's a wish. Every then-clause needs a **metric, a number, and a direction**: "reduce time-to-first-action by 30%", "lift week-1 retention from 22% to 30%". If you can't attach a number, you don't yet understand the outcome — that's a finding.

Good vs. generic:
- Generic: *"If we improve the dashboard, then engagement goes up."*
- Good: *"If we surface the three most-changed metrics at the top of the dashboard for daily-active analysts, then we increase dashboard sessions per analyst per week from 4 to 6."*

### The evidence ledger — both columns

A hypothesis is a bet, and an honest bettor knows the case against. The ledger has two columns:

- **Signal for** — data, user quotes, support-ticket patterns, market moves, analytics that suggest the bet is sound. Cite the *source*, not a vibe: "support tickets" not "I think".
- **Signal against** — counter-evidence, failed past attempts, segments where the problem doesn't appear, reasons the outcome might not move. This column is the one people skip, and skipping it is how teams build the wrong thing confidently.

If the "for" column is empty, say so plainly — the experiments now carry the entire validation burden and should be ordered accordingly. If the "against" column is empty, you haven't looked hard enough; an epic with zero counter-evidence is suspicious.

### The riskiest assumption

Every if/then quietly assumes several things are true. List them, then pick the one that is both **most fatal if false** and **least supported by current evidence** — that intersection is the riskiest assumption. It is what Experiment 1 must attack. Common assumption types:

| Assumption type | Example | If false… |
|---|---|---|
| **Problem** | The persona actually experiences this pain | Nobody wants the solution |
| **Value** | Solving it matters enough to change behavior | They acknowledge the pain but won't act |
| **Solution** | This specific solution solves it | Right problem, wrong fix |
| **Feasibility** | We can actually build it well enough | It works in theory, not in practice |
| **Demand** | Enough people have it for the outcome to move | Real pain, too small a segment |

Naming this explicitly is what stops a team from running a cheap problem-interview while the real risk was demand size.

### Tiny Acts of Discovery — cheapest first, each attacks an assumption

An experiment exists to *change a decision*. Rules that keep them honest:

- **Cheapest test first.** Experiment 1 should be days, not weeks — an interview, a fake-door, a landing page, a prototype walkthrough. If your cheapest idea takes more than two weeks, it isn't cheap enough to be Experiment 1; find a thinner test of the same assumption.
- **Each experiment attacks a named assumption** — and Experiment 1 attacks the *riskiest* one. Running an easy experiment on a safe assumption is theater.
- **The success signal is set before the experiment, with a number and a threshold.** "4 of 5 interviewees name re-submission as a top-3 pain" — not "people seemed interested". A signal you define after seeing results is not a test.
- **It must be able to fail.** If there is no result that would make you *not* proceed, the experiment is rigged — redesign it. The point of discovery is to find out you're wrong cheaply, not to collect a permission slip.
- **Sequence as a gate.** Experiment 2 only runs if Experiment 1 passes. State that dependency explicitly so the team doesn't run all three in parallel and burn the budget.

| Test type | Cost | Tests which assumption | Typical time-box |
|---|---|---|---|
| Customer interview | Lowest | Problem, value | 2–4 days |
| Fake-door / landing page | Low | Demand, value | 3–7 days |
| Clickable prototype + usability test | Low–med | Solution | 3–7 days |
| Concierge / Wizard-of-Oz | Medium | Solution, value | 1–2 weeks |
| Feature-flagged thin slice | Highest | Solution, demand, feasibility | 1–2 weeks |

### The kill threshold

The kill threshold is the result that ends the epic — not "pauses for discussion", *ends*. It is the single most-skipped and most-important part of the card, because without it a team rationalizes every weak signal into a reason to keep going.

A real kill threshold is:
- **Concrete and measurable** — "fewer than 2 of 5 interviewees name this as a top-3 pain" — not "if it doesn't seem promising".
- **Tied to the riskiest assumption** — it should fire when the assumption you were most worried about turns out false.
- **Honored.** Write it as the team would have to act on it. If you can imagine the team seeing this result and still proceeding, the threshold is too soft — tighten it.

A useful sanity test: read the kill threshold aloud and ask "would we actually stop?" If the answer is "well, it depends…", rewrite it.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full card.

```
## EPIC HYPOTHESIS — [initiative name]

### 1. BRIEF
Idea · Target persona · Desired outcome · Time pressure · [inferred fields flagged]

### 2. HYPOTHESIS CARD
If we [action] for [persona],
then we will [measurable outcome with number + direction].

### 3. EVIDENCE LEDGER
Signal for: [cited evidence] · [cited evidence]
Signal against: [counter-evidence] · [counter-evidence]

### 4. RISKIEST ASSUMPTION
[the one assumption that, if false, kills the epic — with assumption type and why it's least supported]

### 5. TINY ACTS OF DISCOVERY
Experiment 1 (attacks: [assumption]): [cheapest test]
  Success signal: [number + threshold]
  Time-box: [days]
Experiment 2 (runs only if 1 passes — attacks: [assumption]): [next test]
  Success signal: [number + threshold]
  Time-box: [days]
[Experiment 3 if warranted]

### 6. KILL THRESHOLD
[the concrete result that ends the epic entirely]

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"epic hypothesis for adding a one-click expense re-submission flow for finance managers"* — idea: one-click expense re-submission; target persona: finance managers (stated); desired outcome: faster expense processing (inferred — flagged); known evidence: none stated; time pressure: unknown.

### 1. BRIEF
- **Idea:** Add a one-click re-submission flow so a rejected or incomplete expense report can be corrected and resent without rebuilding it from scratch.
- **Target persona:** Finance managers who review and process expense reports (stated).
- **Desired outcome:** Reduce expense processing time and rework load *(inferred from the idea — please confirm; an alternative outcome could be "reduce finance-manager frustration / churn")*.
- **Time pressure:** Unknown *(inferred default — confirm; this affects how aggressively to compress the experiment time-boxes)*.
- **Inferred fields flagged:** desired outcome, time pressure.

### 2. HYPOTHESIS CARD
If we add a one-click re-submission flow — pre-filled with the original report data and a highlighted list of what needs fixing — for finance managers,
then we will reduce median expense-report processing time by 40% (from ~6 working days to ~3.6) and cut the re-work touch count per rejected report from an average of 3 back-and-forths to 1.

*Note on measurability:* the then-clause carries two numbers and a direction each. "Processing time" is defined as submission-to-approval median; "touch count" is defined as the number of times a report changes hands after first rejection. Both are instrumentable from the existing expense system's audit log.

### 3. EVIDENCE LEDGER
**Signal for:**
- Support-ticket analysis (last quarter): ~30% of expense submissions require at least one round of re-work — a large, recurring volume.
- Three unsolicited finance-manager comments in the last NPS survey specifically mention "having to chase people to redo expenses" as a frustration.
- The current flow forces a full re-entry on rejection — a clear, concrete friction point, not a vague complaint.

**Signal against:**
- No data yet on *why* the 30% get reworked. If the cause is missing receipts or policy violations (not UI friction), a one-click resend doesn't fix the root cause — it just makes resending a still-wrong report faster.
- A similar "quick-edit" feature shipped two years ago in the reporting module saw <5% adoption — past evidence that finance managers don't reliably adopt convenience features.
- The 40% target assumes re-work is the dominant driver of the 6-day median. It may not be — approval-queue wait time could dominate, in which case the ceiling on improvement is much lower.

### 4. RISKIEST ASSUMPTION
**Assumption type: Problem / Value.** The hypothesis quietly assumes that the *re-work itself* — the act of rebuilding and resending — is a top-tier pain for finance managers, and that re-work is driven by fixable, UI-level issues rather than by missing documentation or policy breaks. We have volume evidence (30% rework rate) but **no evidence on cause or felt-severity** — this is the least-supported link in the chain, and if it's false the entire epic collapses: a faster path to resend a fundamentally-wrong report saves nobody any time. This is what Experiment 1 must attack.

### 5. TINY ACTS OF DISCOVERY
**Experiment 1 — Diagnostic interviews (attacks: the riskiest assumption — is re-work a real, fixable pain?).**
Interview 5 finance managers. Two goals: (a) confirm re-submission ranks as a top-3 daily pain, and (b) categorize the *cause* of their last 3 reworked reports — UI friction vs. missing receipts vs. policy violation.
  - **Success signal:** 4 of 5 name re-submission as a top-3 pain, **and** at least 60% of the reworked reports they describe are caused by fixable UI/data-entry issues (not missing documents).
  - **Time-box:** 3 days.

**Experiment 2 — Clickable prototype + usability test (runs only if 1 passes — attacks: the Solution assumption).**
Build a clickable prototype of the one-click re-submission flow (pre-filled data, highlighted fix list). Usability-test it with 3 finance managers using their own recently-rejected reports.
  - **Success signal:** All 3 complete a correct re-submission in under 60 seconds, and all 3 say they would use it over the current flow.
  - **Time-box:** 5 days.

**Experiment 3 — Feature-flagged thin slice (runs only if 2 passes — attacks: Demand + Feasibility).**
Ship the flow behind a flag to ~20% of finance managers for two weeks. Measure actual adoption and the real change in processing time and touch count.
  - **Success signal:** ≥40% of eligible managers use the one-click flow at least once, and processing time for reworked reports in the test group drops by ≥25% vs. control.
  - **Time-box:** 2 weeks.

### 6. KILL THRESHOLD
**Kill the epic if Experiment 1 shows either:** fewer than 3 of 5 finance managers rank re-submission as a top-3 pain, **or** fewer than 60% of their described reworked reports are caused by fixable UI/data issues (i.e. the rework is mostly missing receipts or policy violations). In that case the problem is real but this solution doesn't address its cause — stop, and redirect discovery toward the actual driver of rework. Secondary kill: if Experiment 3 adoption comes in under 15%, treat the epic as failed regardless of time-savings — a feature nobody uses moves no metric.

### 7. QUALITY CHECK
- If/then is one sentence, the "if" is a specific change, the "then" has numbers + direction ✅ (two metrics, each with a number and a direction)
- Outcome is measurable and instrumentable ✅ (defined against the existing audit log)
- Evidence ledger has both columns, each item cites a source ✅ (3 for, 3 against)
- Riskiest assumption is named, typed, and is the least-supported link ✅ (Problem/Value — cause of rework is unknown)
- Experiment 1 is the cheapest test and attacks the riskiest assumption ✅ (3-day interviews on cause + severity)
- Every experiment has a numeric success signal set in advance ✅
- Every experiment can fail — none is rigged to confirm ✅ (Exp 1 has a clear fail path)
- Experiments are sequenced as gates, not run in parallel ✅
- Kill threshold is concrete, tied to the riskiest assumption, and a team would honor it ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full deliverable | Skill stopped at the structural pass | The quality step forbids shipping an outline — always produce all 7 sections fully written |
| Card could have been written without the specific idea | Generic filler instead of idea-specific framing | Every section must reference the actual initiative, persona, and evidence — generic "users will be happier" is a red flag |
| "If we build [feature], then users will be happy" | Unmeasurable then-clause | Every outcome needs a metric, a number, and a direction; if you can't attach one, that's a finding |
| Evidence ledger has only a "for" column | Confirmation bias — building a sales pitch, not a hypothesis | The "against" column is mandatory; an epic with zero counter-evidence hasn't been examined |
| Experiment is rigged to pass | No result was defined that would stop the team | Every experiment must have a concrete fail path; if none exists, redesign it |
| Cheapest experiment isn't first | Experiments ordered by convenience, not by risk | Experiment 1 attacks the riskiest assumption with the thinnest possible test |
| Experiment 1 takes more than two weeks | Test is too heavy to be a first move | Find a thinner test of the same assumption — interview before prototype, prototype before flag |
| No kill threshold, or a vague one | Team wants an exit it never has to take | Kill threshold must be numeric, tied to the riskiest assumption, and pass the "would we actually stop?" test |
| Riskiest assumption not named | All assumptions treated as equal | Explicitly pick the one that is most fatal AND least supported — it sets the experiment order |

---

## Quality check

- All 7 sections present and fully written — no section left as a placeholder
- If/then is one sentence; the "if" is a specific change, not an epic-sized blob; the "then" carries a metric, a number, and a direction
- The outcome is measurable and you've named how it would be instrumented
- Evidence ledger has both a "for" and an "against" column, each item citing a source
- The riskiest assumption is explicitly named and typed, and is the least-supported link in the chain
- Experiment 1 is the cheapest available test and attacks the riskiest assumption
- Every experiment has a numeric success signal defined before it runs, and a real path to failure
- Experiments are sequenced as dependency gates, not designed to run all at once
- The kill threshold is concrete, numeric, tied to the riskiest assumption, and would actually be honored
- Inferred brief fields (persona, outcome) are flagged so the PM can correct them

---

## Integration

**Standalone** — produces a complete epic hypothesis card alone. Optionally:
- **Fed by:** `pm-discovery` — a validated *problem* is the ideal input; if discovery already happened, fold its findings straight into the evidence ledger.
- **Feeds into:** `prd` (hypothesis confirmed by experiments → write the full spec), `pm-story-map` (epic confirmed → map it into stories), `pm-prioritization` (the card's risk and evidence make the epic comparable against others). The kill threshold also feeds back into `pm-discovery` if the epic is killed and the underlying problem needs re-examination.
