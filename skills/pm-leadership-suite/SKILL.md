---
name: pm-leadership-suite
description: "PM leadership artifact (readiness/onboarding/altitude/interview), module-routed"
---

# pm-leadership-suite

Turn a vague career or leadership prompt — *"am I ready for Director?"*, *"I just got the VP job"*, *"help me prep for a product sense interview"* — into a **complete, written leadership deliverable**: a readiness assessment with a verdict, a 30-60-90 onboarding plan with named interviews and outputs, an altitude diagnosis, an AI-readiness scorecard, or a structured interview answer. One input, one finished document the user can act on this week.

> **Tier B — claude-sonnet.** Career judgment and structured writing. No financial or security reasoning.

**The job this skill exists to do well:** most PM-leadership advice is thin because it restates the framework instead of *applying* it. "Listen before you act" is true and useless; what the user needs is the actual interview list, the actual phase outputs, the actual verdict on whether they're ready and what specifically is missing. This skill is opinionated about depth — every deliverable carries a concrete diagnosis tied to the user's real situation, named artifacts with owners and dates, and an honest call. If the output could have been written without knowing who the user is, what level they're at, and what company they're in, it failed.

---

## When to use / when not to

**Use it** whenever someone is navigating a PM leadership transition or assessment — moving up the IC→Director→VP/CPO ladder, onboarding into a new senior role, diagnosing why their altitude or scope feels wrong, assessing whether they (or their org) are AI-ready, or prepping a product-sense interview answer. Trigger on casual phrasings too: *"I feel stuck"*, *"I'm in over my head"*, *"what should my first 90 days look like"*, *"I have a PM interview Thursday"*.

**Don't use it** for: writing a product strategy or roadmap itself (→ `pm-strategy` / `pm-roadmap`), running discovery or research (→ `pm-discovery`), performance reviews or hiring rubrics for a team you already manage (→ `pm-people-ops` if present), or general career coaching outside product (out of scope).

---

## Router — pick the module, then produce its deliverable

This is a suite of six related deliverables. Step 1 of the workflow classifies the request into exactly one module; the rest of the workflow produces that module's full deliverable. Don't produce a menu — produce the document.

| Module | Produces | Triggered by |
|---|---|---|
| **A — Director Readiness** | A readiness assessment: verdict + gap list + 90-day plan, scoped to one of 4 situations | "PM to Director", "am I ready for Director", "making the leap", "leadership transition" |
| **B — VP/CPO Readiness** | A readiness assessment for the org-leadership tier: market theory, org-design readiness, CEO-interview prep | "Director to VP", "CPO readiness", "executive product role" |
| **C — Executive Onboarding** | A written 30-60-90 day plan: phase goals, named interview list, phase outputs, risk log | "30-60-90 plan", "executive onboarding", "first 90 days", "I just got the role" |
| **D — Altitude Horizon** | An altitude/horizon diagnosis: where the user operates now, where the role needs them, the gap, and a reallocation plan | "altitude horizon", "strategic vs tactical", "I'm stuck in the weeds", "zoom out" |
| **E — AI Readiness** | A 5-dimension AI-readiness scorecard with scores, evidence, and a development plan | "AI readiness", "AI-shaped PM", "is my org AI-ready", "automate vs redesign" |
| **F — Product Sense Answer** | A complete, spoken-ready interview answer using the 5-step structure, fully written out | "product sense interview", "design a product", "improve [product]", "what would you build next" |

If a request spans two modules (e.g. "I'm interviewing for Director" → A in `interviewing` situation, which borrows F's structure for the practice answer), lead with the primary module and fold the second in as a section. Never just route — always deliver.

---

## Workflow

**Step 1 — Lock the brief.** Collect: the request, the user's current level/role, target level, company stage and size, team size, and timeline. Classify into one module (see router). Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on company context — default to "mid-stage B2B SaaS, Series B, ~50 people" and note the assumption so the user can correct it.

**Step 2 — Diagnose, don't describe.** Before producing the deliverable body, write a 3-5 sentence diagnosis of *this person's actual situation*: what's true, what's the real gap, what's the trap they're walking into. The diagnosis is what makes everything downstream specific. A deliverable with no diagnosis is a template.

**Step 3 — Produce the module's deliverable body.** Use the craft section for that module. Fill every artifact with a concrete name, owner, and date — not a category. "Interview the CTO about tech-debt capacity by Day 14" beats "talk to engineering."

**Step 4 — Write the risk log.** Name the 2-4 specific ways *this* user's plan goes wrong (drawn from the anti-patterns table plus their situation), each with an early-warning sign and a mitigation.

**Step 5 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a deliverable that fails its own checklist.

---

## Craft — Module A: Director Readiness

A readiness assessment is worthless without a **verdict**. End with one of: *Ready now* / *Ready in one quarter if you close X* / *Not yet — here's the 6-month path*. "It depends" is a non-answer.

**Scope the assessment to one of four situations** — the advice is different for each:

| Situation | Where they are | What the deliverable emphasizes |
|---|---|---|
| **Preparing** | Still an IC, building toward Director | Gap list + concrete reps to get before applying |
| **Interviewing** | In the process now | Interview prep: the questions below, plus a practice answer |
| **Landing** | Just got the role, first 90 days | Hand them straight to Module C (onboarding plan) |
| **Recalibrating** | 6+ months in, scope feels wrong | Altitude diagnosis (Module D) + delegation audit |

**The mindset shift is the spine of the gap list.** Score the user honestly against each row — which side do they actually operate from today?

| PM mindset | Director mindset |
|---|---|
| Deliver this feature | Set the conditions for the team to deliver |
| I know the answer | I ask better questions |
| Weekly sprint | Quarterly initiative |
| My product | My team's products |
| Customer feedback → backlog | Market signals → strategy |

**Director interview questions to prepare** (situation = interviewing): expect *"tell me about a time your team failed and what you learned"* (tests accountability — they want to hear you own it, not your report), *"how do you develop PMs"* (coaching — needs a real method, not "I give feedback"), *"how did you influence without authority"* (cross-functional leadership — needs a specific story with a named outcome). Draft one STAR-structured answer per question; don't just list the questions.

---

## Craft — Module B: VP/CPO Readiness

The Director→VP shift is a change in *what you operate on*, not just a bigger version of the same job. Assess against these four:

- Managing PMs → managing **PM managers** (leaders of leaders — you're now two layers from the product)
- Quarterly planning → **annual strategy**
- Stakeholder management → **board/investor communication**
- Product decisions → **organizational design decisions** (you change the org chart to change the product)

**The CEO interview is the real test.** A VP/CPO candidate is hired by a CEO who asks theory-of-the-business questions, not product-craft questions. Prepare a written answer to each:

1. What's your theory of the market? (Do you have a point of view, or do you just react?)
2. How do you think about product-market fit at our stage?
3. How do you build product orgs? What's your hiring philosophy?
4. Tell me about a time you had to kill a roadmap. What happened?
5. How do you manage the tension between engineering and business needs?

For the readiness verdict, the bar is: *can you answer all five with conviction and a specific example?* If not, that's the gap list.

---

## Craft — Module C: Executive Onboarding (the 30-60-90 plan)

The plan's job is to stop a new leader from doing the one thing that gets new leaders fired: **acting before they understand**. The structure enforces a listen → synthesize → act sequence.

| Phase | Focus | Output (the artifact the user produces by end of phase) |
|---|---|---|
| **Day 1-30: Listen** | Interviews, observation, data gathering | **Diagnosis** — a written doc: what's actually true here |
| **Day 31-60: Synthesize** | Patterns, hypotheses, initial proposals | **Alignment** — findings shared, feedback gathered, hypotheses tested |
| **Day 61-90: Act** | First decisions, team changes, roadmap direction | **Direction** — a clear strategy + the first 1-3 initiatives named |

**The interview list is the heart of the Listen phase — name every person and what you're extracting:** CEO (strategy + what success looks like to them), CTO (tech debt + true engineering capacity), Sales (why we win, why we lose), CS (why customers churn), top 3 customers by name (what's working, what's not), each PM (what's blocked, what's exciting), each PM manager (team health, talent gaps). Put a target date on each — "all PM 1:1s done by Day 21."

**Anti-patterns to write into the risk log:** making structural/org changes before Day 60, announcing strategy before the listen phase is done, assuming you already know the problem from the outside view you had as a candidate.

---

## Craft — Module D: Altitude Horizon

The diagnosis has two axes — plot the user on both, then name the gap and a reallocation plan.

- **Altitude** — how abstract vs. concrete the thinking is:
  - 30,000ft: vision, strategy, market
  - 10,000ft: initiatives, OKRs, themes
  - Ground: stories, bugs, releases
- **Horizon** — how far ahead the planning reaches:
  - IC PM: 1-3 sprints · Senior PM: 1 quarter · Director: 2-4 quarters · VP/CPO: 1-3 years

**Name the failure mode explicitly** — the diagnosis lands when the user recognizes themselves:

- **Altitude sickness (too high):** a Director who only talks vision but can't ship
- **In the weeds (too low):** a Director still writing stories instead of developing PMs
- **Short horizon:** can't build toward a 12-month outcome, only fights fires
- **Long horizon delusion:** a 3-year plan with no quarterly validation

The deliverable ends with a **reallocation plan**: a concrete weekly time budget that moves hours from where they are to where the role needs them — e.g. "block 2 hrs/week at 10,000ft, protected from sprint ceremonies."

---

## Craft — Module E: AI Readiness

A 5-dimension scorecard. Score each dimension 1-5, cite evidence from the user's actual context, and end with a development plan for the lowest two.

| # | Dimension | The question it answers |
|---|---|---|
| 1 | **Data Literacy** | Can you evaluate model quality and training-data requirements? |
| 2 | **Human-in-the-Loop Design** | Do you know when AI should and shouldn't make the decision? |
| 3 | **Uncertainty Management** | Can you design products where the AI is sometimes wrong? |
| 4 | **Ethical Risk Mapping** | Can you identify bias, privacy, and fairness risks? |
| 5 | **Automation vs. Redesign Judgment** | Do you know when to automate an existing workflow vs. reinvent it? |

**The automation-vs-redesign heuristic** (use it to test dimension 5):
- **Automate** when the task is repetitive, rules-based, data-rich, and error tolerance is high.
- **Redesign** when AI changes the fundamental human experience of the problem — then automating the old workflow just makes a bad process faster.

---

## Craft — Module F: Product Sense Interview Answer

Produce the **whole answer, written out and spoken-ready**, using the 5-step structure with the timings as a budget. An outline of the steps is not the deliverable — the actual answer is.

1. **Frame (30s)** — state your assumptions, clarify the question type (design / improve / build-next).
2. **Segment (60s)** — choose 1-2 user segments with explicit reasoning for why those.
3. **Pain points (90s)** — 3 pains per segment, prioritized by frequency × severity.
4. **Solutions (90s)** — 2-3 ideas per pain point; diverge before you converge.
5. **Recommendation (60s)** — pick one, state the tradeoffs you're accepting, define the success metric.

The non-negotiable ending: *"I'd build X because Y, measured by Z."* An answer with no recommendation and no metric fails the interview regardless of idea quality. Treat it as a conversation, not a written spec.

---

## Output format

Always deliver all sections, in this order. The middle section varies by module but is always *fully written*, never an outline.

```
## PM LEADERSHIP DELIVERABLE — [module name] — [user's situation in one line]

### 1. BRIEF
Request · Module · Situation · Context (level, company stage, team size, timeline) · Assumptions made

### 2. DIAGNOSIS
3-5 sentences: what's actually true for this person, the real gap, the trap they're walking into.

### 3. [DELIVERABLE BODY — title depends on module]
The full deliverable per the module's craft section. Every artifact named, owned, dated.
For readiness modules this ends in a VERDICT.

### 4. RISK LOG
2-4 specific risks · early-warning sign · mitigation — each row.

### 5. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"I just got hired as VP of Product at a 40-person Series B fintech. Give me a 30-60-90 day onboarding plan."* — Module: C (Executive Onboarding). Situation: landing. Context: VP of Product, Series B fintech, ~40 people, presumably 3-6 PMs and 0-1 PM managers, starting fresh.

## PM LEADERSHIP DELIVERABLE — Executive Onboarding (30-60-90) — new VP of Product, 40-person Series B fintech

### 1. BRIEF
Request: a 30-60-90 day onboarding plan · Module: C — Executive Onboarding · Situation: landing (just hired) · Context: VP of Product, Series B fintech, ~40 employees, likely 3-6 PMs and at most one PM manager, no prior product leader or replacing one · Assumptions made: you are the first dedicated VP of Product (or replacing a founder who held it); the team has shipped but lacks a written strategy; regulatory/compliance is a live constraint because it's fintech. Correct any of these and the interview list shifts.

### 2. DIAGNOSIS
At Series B fintech with 40 people, the product function has been run on founder intuition and momentum — that got the company here and it will not get it to Series C. The real gap is not roadmap quality, it's the absence of a *defensible point of view*: why these bets, why now, why not the others. The trap for a new VP is to mistake "I see obvious problems" for "I understand this company" — fintech especially punishes outsiders who reorganize before they learn where the compliance landmines and the load-bearing informal processes are. Your first 90 days are about earning the right to set direction, not setting it on Day 5.

### 3. THE 30-60-90 DAY PLAN

**PHASE 1 — Day 1-30: LISTEN.** Goal: produce a written **Diagnosis doc** — what is actually true about this product org, market, and team. Make zero structural changes this phase.

Interview list (every person named, with what you're extracting and a target date):
- **CEO** — what does success look like to you in 12 months; what are you most worried about; what do you wish product did differently. *By Day 5, then a standing weekly.*
- **CTO / VP Eng** — true engineering capacity, tech-debt load, where the architecture constrains the roadmap, what regulatory/security work is non-negotiable. *By Day 7.*
- **Head of Sales** — why we win deals, why we lose them, which 3 features show up most in lost-deal notes. *By Day 10.*
- **Head of CS / Support** — why customers churn, top 5 recurring complaints, where the product creates support load. *By Day 10.*
- **Compliance / Legal lead** — (fintech-specific) what regulatory constraints bound the roadmap, what's currently at risk, what review gates exist. *By Day 12.*
- **Top 3 customers, by name** — pulled with Sales/CS — what's working, what's not, what would make them expand. *By Day 21.*
- **Each PM (1:1)** — what's blocked, what's exciting, what they wish leadership understood. *All done by Day 18.*
- **The PM manager, if one exists** — team health, talent gaps, who's flight risk, who's ready for more. *By Day 14.*
- **Data/analytics owner** — what instrumentation exists, which metrics are trusted, which are theater. *By Day 16.*

Also in Phase 1: read the last 2 quarters of roadmap docs, board decks, and churn data; sit in on 3-4 customer calls; observe (don't run) one sprint planning.

End-of-Phase-1 artifact: **Diagnosis doc** — 2-3 pages: market reality, product strengths/weaknesses, team strengths/gaps, the 3-5 things that are actually broken, what you do *not* yet understand.

**PHASE 2 — Day 31-60: SYNTHESIZE.** Goal: produce **Alignment** — your read, pressure-tested against the people who'll have to execute it.

- Turn the Diagnosis into 3-4 hypotheses about where product should focus. Frame as hypotheses, not decisions.
- Share the Diagnosis doc with the CEO and CTO first; revise based on what you got wrong.
- Run a working session with the PM team on the hypotheses — they will catch the things the interviews missed.
- Identify the 1-2 quick wins that are safe to ship now (low-risk, visibly useful) to build credibility — but no org changes yet.
- Begin assessing team structure quietly: who's in the right seat, where the gap is. Decision deferred to Phase 3.

End-of-Phase-2 artifact: **Aligned hypotheses** — the Diagnosis narrowed to a focused set of bets the CEO and CTO have seen and reacted to.

**PHASE 3 — Day 61-90: ACT.** Goal: produce **Direction** — a strategy and the first initiatives, now earned.

- Write the product strategy: the point of view, the 2-3 bets for the next 2-4 quarters, what you're explicitly *not* doing.
- Name the first 1-3 initiatives with owners and rough timelines.
- Make the team/structure decisions you've been holding — now you have the evidence to defend them.
- Present Direction to the CEO and the exec team, then to the whole product org.
- Set the operating cadence: how planning, reviews, and prioritization will run going forward.

End-of-Phase-3 artifact: **Direction doc + first initiatives** — a strategy you can defend because it's built on 60 days of evidence, not Day-5 instinct.

**VERDICT (plan readiness):** This plan is executable as written. The one place it bends is fintech compliance — if a regulatory issue is actively on fire when you start, pull the Compliance interview to Day 2 and let urgent risk work jump the queue. Otherwise, hold the line: no structural changes before Day 60.

### 4. RISK LOG

| Risk | Early-warning sign | Mitigation |
|---|---|---|
| You reorganize the team before Day 60 | You're sketching org charts in week 2 | Hard rule: no structural changes until the Diagnosis is written and pressure-tested. Park every org idea in a "Phase 3" note. |
| You announce a strategy before listening | The CEO asks "so what's the plan?" in week 3 and you answer with conviction | It's fine to say "I'll have a point of view by Day 60 — right now I'm still learning." Resist the pressure to perform certainty. |
| You assume the candidate-view problem is the real problem | Your Diagnosis doc matches your Day-1 notes too closely | Explicitly list "what I believed coming in that turned out wrong" in the Diagnosis. If that list is empty, you didn't listen. |
| Compliance lands a surprise that derails the roadmap | A regulatory deadline you didn't know about surfaces in Phase 2 | Front-load the Compliance interview; ask explicitly "what don't I know that could blow up a roadmap?" |
| Quick wins become the whole job | By Day 50 you're shipping small fixes and haven't started synthesis | Time-box quick wins to a fraction of Phase 2; they buy credibility, they aren't the strategy. |

### 5. QUALITY CHECK
- All 5 sections present and fully written ✅
- Diagnosis is specific to a Series B fintech VP, not generic onboarding advice ✅
- Every interview names a person/role, what's extracted, and a target date ✅
- Each phase ends in a named, concrete artifact ✅
- Plan ends in a verdict with the one real exception called out ✅
- Risk log rows are specific to this situation, each with a warning sign and mitigation ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full deliverable | Skill stopped at the structural pass / just routed | Step 5 forbids shipping an outline — always produce every section fully written, including the deliverable body |
| Output could have been written without knowing the user | Generic framework restated instead of applied to their level, company, and situation | Step 2 diagnosis must reference the actual context; if it doesn't, the deliverable is a template |
| Readiness assessment ends in "it depends" | No verdict | Every readiness module (A, B, E) ends in an explicit verdict — ready now / ready if X / not yet + path |
| 30-60-90 plan lists categories not people | "Interview engineering" instead of named roles, extractions, and dates | Every interview line names the person/role, what you extract, and a target date |
| New Director still doing IC work | No delegation muscle | In the deliverable, list every task done last week, mark which a PM should own, hand all of them off |
| Executive acts before listening | Skipped the 30-day Listen phase | Hard rule baked into Module C: no strategy announcements or structural changes before Day 60 |
| Product-sense answer has good ideas but is rejected | No clear recommendation or metric | Every Module F answer ends in "I'd build X because Y, measured by Z" |
| AI feature shipped but users don't trust it | No uncertainty design | Module E flags it: design explicit confidence UI — probability scores, explanations, easy override |
| Director stuck at ground level | Never scheduled upward-altitude time | Module D's reallocation plan blocks protected 10,000ft time, defended from sprint ceremonies |

---

## Quality check

- All 5 output sections present and fully written — including the deliverable body, not an outline of it.
- The request was routed to exactly one primary module (a second folded in as a section only if genuinely needed).
- The Diagnosis section references the user's actual level, company stage, team size, and situation — it could not be copy-pasted to a different user.
- Every artifact, interview, or step in the deliverable body has a concrete name, owner, or date — no bare categories.
- Readiness modules (A, B, E) end in an explicit verdict; the onboarding module (C) ends in named phase artifacts; the interview module (F) ends in "build X because Y, measured by Z."
- The risk log has 2-4 rows, each specific to this situation, each with an early-warning sign and a mitigation.

---

## Integration

**Standalone** — produces a complete leadership deliverable alone. Optionally:
- Fed by: `pm-discovery` (a discovery doc can sharpen the Diagnosis for a Module C onboarding plan or a Module F answer) — optional, not required.
- Feeds into: `pm-strategy` and `pm-roadmap` (the Direction doc from a Module C plan, or the recommendation from a Module F answer, becomes their input); `pm-stakeholder-update` (the 30-60-90 plan is often shared as a stakeholder artifact).
