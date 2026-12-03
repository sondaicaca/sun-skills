---
name: jtbd
description: "jobs-to-be-done with forces, outcome statements, opportunity scores (ranked)"
---

# jtbd

Turn a pile of raw user-interview notes into a **complete, decision-ready JTBD analysis**: the underlying jobs users are trying to make progress on, each broken into its functional/emotional/social dimensions, the four progress-making forces acting on it, a set of measurable outcome statements, opportunity scores, and a ranked recommendation of where the product should invest. The input is messy qualitative research; the output is a document a PM can hand to a strategy review or turn straight into a PRD.

> **Tier B — claude-sonnet.** Synthesis and judgment over qualitative data. No financial or security reasoning.

**The job this skill exists to do well:** most JTBD output is thin because it restates features as "jobs" and stops at a tidy-sounding statement nobody can act on. This skill is opinionated about *depth* — every job is traced back to the user's own words, carries all four progress forces, is expressed as outcome statements with a measurable direction, and is scored so the analysis ends in a ranked decision, not a vocabulary exercise. If the output could have been written without reading the specific interviews, it failed.

---

## When to use / when not to

**Use it** whenever you have user-interview notes, discovery-call transcripts, support-ticket clusters, or sales-loss reasons and you need to know what users are actually trying to accomplish — even when the request is casual ("what are these people really trying to do?", "synthesize these calls", "what should we build next?"). Also use it when a roadmap debate has stalled because nobody agrees on the underlying need.

**Don't use it** for: running the interviews themselves or writing a discovery plan (→ `pm-discovery`); turning the resulting outcome statements into a spec with scope and acceptance criteria (→ `prd` / `write-spec`); company-level strategic bets across many product areas (→ `pm-strategy`); or quantitative survey analysis where the answer is a number, not a job (→ a data skill).

---

## Workflow

**Step 1 — Lock the brief.** Collect: the interview notes/transcript, the product context, who was interviewed (segment), and how many jobs to surface. The interviews are the only truly required input — everything else can be inferred from them. If the segment is genuinely unclear, ask one batched question, then proceed; never stall — default `jobs_wanted` to "as many as the data supports, usually 2–4" and note it. Read the interviews twice before writing anything.

**Step 2 — Build the job map.** Before writing a single job statement, list every distinct moment of *struggle* you see in the notes — the points where users described friction, a workaround, or an abandoned tool. Cluster them. Each cluster is a candidate job. This is the structural pass: it stops you inventing jobs that aren't in the data and stops you collapsing two real jobs into one.

**Step 3 — Write each job.** For each cluster, write the functional job statement, then its emotional and social dimensions, then map all four progress forces, then derive outcome statements. Quote the user's own words as you go — every claim should be anchored to something someone actually said.

**Step 4 — Validate against the transcript.** Re-read the notes against your draft. Do users describe the job using these words? If you imposed PM vocabulary ("optimize the workflow") where the user said something plainer ("figure out what matters"), rewrite to their language. A job statement the user wouldn't recognize is wrong even if it sounds smart.

**Step 5 — Score and rank.** Apply the opportunity score to every outcome statement, rank them, and write the recommendation — the one or two underserved jobs the product should invest in, with the reasoning visible.

**Step 6 — Quality check.** Run the checklist below. If any line fails — a job that's really a feature, a missing force, an unscored statement — fix it before delivery. Never ship a JTBD analysis that fails its own checklist.

---

## JTBD craft

### A job is a verb, never a feature

The single most common failure is dressing a feature up as a job. A job is the progress the user is trying to make, expressed independent of any solution — including yours. Write it as **`[Verb] + [Object] + [Clarifier]`**, present tense, solution-agnostic.

- Good: *"Decide what to work on this week so I'm spending effort where it matters most."*
- Feature in disguise: *"Use the prioritization dashboard."* — that names your solution, not their progress.
- Test: could a user have this job in 1995, with no software at all? If not, you've written a feature.

The clarifier carries the *why* — it's what makes two superficially similar jobs distinct. "Schedule a meeting *so the right people are in the room*" is a different job from "Schedule a meeting *without three days of back-and-forth*."

### The three dimensions of every job

A functional job is only the visible part. Every job also has an emotional dimension (how the user wants to *feel*, or stop feeling) and a social dimension (how they want to be *perceived*). Thin JTBD ignores these two — and they're usually where the real switching energy is.

| Dimension | The question | Example (from a PM prioritizing a backlog) |
|---|---|---|
| **Functional** | What progress, practically? | Decide what to work on this week |
| **Emotional** | How do they want to feel? | Confident the list is right; not anxious they missed something |
| **Social** | How do they want to be seen? | Seen as a PM who makes defensible, data-grounded calls — not arbitrary ones |

You don't need a separate outcome statement for each dimension, but naming all three keeps you from solving only the functional surface.

### The four progress-making forces

Switching behavior is a tug-of-war between four forces. Map all four for every job — a missing force means you don't yet understand why the user does or doesn't change.

- **Push** — what about the *current* situation drives them to look for something new. ("Monday mornings are chaos.")
- **Pull** — what about a *new* solution attracts them. ("A view that's already ranked by customer impact.")
- **Anxiety** — what worry holds them back from switching. ("What if the new tool's ranking is also wrong, and now I've lost my spreadsheet?")
- **Habit** — what anchors them to current behavior, friction or not. ("I've used this spreadsheet for two years; it's muscle memory.")

Push and pull create demand; anxiety and habit resist it. A product wins by *amplifying push/pull and actively reducing anxiety/habit* — so the forces aren't just description, they're the design brief.

### Outcome statements: measurable or it doesn't count

An outcome statement is how the user measures success on the job — phrased so you could, in principle, put a number on it. Two canonical forms:

- `"Minimize the [metric] when [job context]."`
- `"Increase the likelihood of [desired result] when [job context]."`

Write 3–5 per functional job. Every one needs a measurable direction (minimize / maximize / increase / decrease) and a concrete metric. "Make prioritization easier" is not an outcome statement — *"Minimize the time spent reconstructing what's important at the start of the week"* is.

### Opportunity score: end on a decision

The analysis must end ranked, or it's just notes. For each outcome statement, get two ratings (1–10) — from the interviews directly if users rated things, or estimated from the strength of language and frequency, marked as estimated:

- **Importance** — how much the user cares about this outcome.
- **Satisfaction** — how well their *current* approach delivers it.

**`Opportunity = Importance + max(Importance − Satisfaction, 0)`**

Read it: high importance + low satisfaction = underserved = where to invest. A score **> 10** flags an underserved outcome. A score **≤ 10** is either already served or not cared about — both are fine reasons *not* to build. Surface the top opportunities explicitly and say what they imply.

---

## Output format

Always deliver all six sections, in this order. Never deliver an outline in place of the full analysis.

```
## JTBD ANALYSIS — [product/area]

### 1. BRIEF
Product context · Segment interviewed · Source (N interviews / notes) · Jobs surfaced · Assumptions noted

### 2. JOB MAP
[Bulleted list of every distinct struggle moment found, clustered — one cluster = one job]

### 3. JOBS
For each job:
**Job [n] — [Verb + Object + Clarifier]**
- Functional / Emotional / Social dimensions
- Progress forces: Push · Pull · Anxiety · Habit (each anchored to user words)
- Outcome statements (3–5), each with Importance / Satisfaction / Opportunity score
- Supporting quotes

### 4. OPPORTUNITY RANKING
[All outcome statements across all jobs, sorted by opportunity score, >10 flagged underserved]

### 5. RECOMMENDATION
[The 1–2 underserved jobs to invest in, the reasoning, and what they imply for the roadmap]

### 6. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"run jtbd on these interviews: 3 PMs said they spend Monday mornings digging through Jira, Slack and email trying to figure out what's actually important this week; two said they've abandoned their backlog tool because it doesn't reflect customer pain; one said she keeps a private spreadsheet because she doesn't trust the team's priority labels"* — product context: an internal backlog / prioritization tool · segment: product managers · jobs_wanted: inferred (2–3).

### 1. BRIEF
**Product context:** internal backlog & prioritization tool for product managers · **Segment:** 6 PMs (mid-size product org, inferred from context) · **Source:** 6 short interview notes · **Jobs surfaced:** 2 · **Assumptions noted:** segment seniority not specified — treated as practicing PMs who own a backlog; importance/satisfaction ratings estimated from language strength and frequency (users did not numerically rate), marked *(est.)* throughout.

### 2. JOB MAP
Distinct struggle moments found in the notes, clustered:

- **Cluster A — "figuring out what matters":** "spend Monday mornings digging through Jira, Slack and email" (3 PMs); "trying to figure out what's actually important this week" (3 PMs). → Job 1: reconstructing the real priorities at the start of the week.
- **Cluster B — "not trusting the shared signal":** "abandoned their backlog tool because it doesn't reflect customer pain" (2 PMs); "keeps a private spreadsheet because she doesn't trust the team's priority labels" (1 PM). → Job 2: having a priority list they can actually defend and rely on.

Two distinct jobs: Cluster A is about *the cost of assembling* the picture; Cluster B is about *trusting* the picture once assembled. They're related but not the same job — solving one doesn't solve the other.

### 3. JOBS

**Job 1 — Decide what to work on this week so my effort goes where it matters most.**

- **Functional:** at the start of the week, arrive at a clear, ordered view of what's important — without manually reassembling it from scattered tools.
- **Emotional:** feel confident the list is right; stop the low-grade Monday anxiety of "I might be working on the wrong thing."
- **Social:** be seen by the team as a PM whose week has a clear, intentional shape — not someone reacting to whatever shouted loudest.

- **Progress forces:**
  - **Push:** "Monday mornings" are spent "digging through Jira, Slack and email" — the current state is manual, slow, and stressful. Three of six PMs named this unprompted.
  - **Pull:** a single place that already shows what's important this week would remove the digging entirely — the attraction is *time back and a calmer start*.
  - **Anxiety:** "what if the consolidated view is also incomplete?" — if they stop cross-checking three tools and the new view misses something, they're now *less* informed, not more.
  - **Habit:** the Monday dig is itself a ritual — checking Jira, Slack, and email by hand is how these PMs have always built their mental model; it feels thorough even though it's expensive.

- **Outcome statements:**
  1. *Minimize the time spent reconstructing what's important at the start of the week.* — Importance 9 *(est.)*, Satisfaction 2 *(est.)* → **Opportunity 16** — underserved.
  2. *Minimize the number of separate tools I have to check to feel I have the full picture.* — Importance 8 *(est.)*, Satisfaction 2 *(est.)* → **Opportunity 14** — underserved.
  3. *Increase the likelihood that nothing important is missed when I set the week's focus.* — Importance 9 *(est.)*, Satisfaction 3 *(est.)* → **Opportunity 15** — underserved.
  4. *Minimize the anxiety of starting the week unsure I'm working on the right thing.* — Importance 7 *(est.)*, Satisfaction 3 *(est.)* → **Opportunity 11** — underserved.

- **Supporting quotes:** "spend Monday mornings digging through Jira, Slack and email" · "trying to figure out what's actually important this week."

**Job 2 — Maintain a priority list I can actually trust and defend, so I'm not second-guessing the shared signal.**

- **Functional:** have an ordered backlog whose ranking reflects real customer pain — accurate enough that I act on it directly instead of rebuilding my own.
- **Emotional:** stop feeling quietly suspicious of the team's labels; feel the shared list is *mine* too, not something imposed.
- **Social:** be able to defend a prioritization call in a roadmap review with a reason — "this is ranked by customer impact" — not "the tool said so" or "my gut."

- **Progress forces:**
  - **Push:** the backlog tool "doesn't reflect customer pain" and the priority labels aren't trusted — the shared signal is actively *disbelieved*, which is worse than no signal.
  - **Pull:** a list visibly tied to customer impact would let them rely on the shared tool and drop the private workaround — the attraction is *one source of truth instead of two*.
  - **Anxiety:** "if I trust the shared list and it's wrong, I'm exposed in front of the team" — trusting a signal you've been burned by carries real career risk.
  - **Habit:** the private spreadsheet is an established coping mechanism — once a PM has built and maintained their own shadow list, abandoning it means trusting something that has already let them down.

- **Outcome statements:**
  1. *Increase the likelihood that the shared priority list reflects actual customer pain.* — Importance 10 *(est.)*, Satisfaction 2 *(est.)* → **Opportunity 18** — underserved.
  2. *Minimize the need to maintain a separate private priority list.* — Importance 8 *(est.)*, Satisfaction 1 *(est.)* → **Opportunity 15** — underserved.
  3. *Increase the likelihood that I can defend a prioritization decision with a clear reason.* — Importance 8 *(est.)*, Satisfaction 4 *(est.)* → **Opportunity 12** — underserved.
  4. *Minimize the time spent reconciling my private list against the team's labels.* — Importance 6 *(est.)*, Satisfaction 3 *(est.)* → **Opportunity 9** — adequately served / lower priority.

- **Supporting quotes:** "abandoned their backlog tool because it doesn't reflect customer pain" · "keeps a private spreadsheet because she doesn't trust the team's priority labels."

### 4. OPPORTUNITY RANKING
All outcome statements, highest opportunity first:

| # | Outcome statement | Job | Imp | Sat | Opp | |
|---|---|---|---|---|---|---|
| 1 | Increase likelihood the shared list reflects actual customer pain | 2 | 10 | 2 | **18** | underserved |
| 2 | Minimize time reconstructing what's important at week start | 1 | 9 | 2 | **16** | underserved |
| 3 | Increase likelihood nothing important is missed when setting focus | 1 | 9 | 3 | **15** | underserved |
| 4 | Minimize need to maintain a separate private priority list | 2 | 8 | 1 | **15** | underserved |
| 5 | Minimize tools to check to feel I have the full picture | 1 | 8 | 2 | **14** | underserved |
| 6 | Increase likelihood I can defend a prioritization decision | 2 | 8 | 4 | **12** | underserved |
| 7 | Minimize anxiety of starting the week unsure I'm on the right thing | 1 | 7 | 3 | **11** | underserved |
| 8 | Minimize time reconciling private list against team labels | 2 | 6 | 3 | **9** | served / low priority |

### 5. RECOMMENDATION
**Invest first in Job 2 — trust in the shared priority signal.** It carries the single highest-opportunity outcome in the set (18) and three of the top five. The data is also unambiguous about *why* the current tool fails: PMs haven't churned because the tool is slow — they've churned because it "doesn't reflect customer pain," and the rational response to an untrusted signal is to build a private one. Every Job-1 improvement (a faster, consolidated Monday view) is undermined if the underlying ranking still isn't believed — you'd just be assembling an untrusted list faster. So Job 2 is the unlock; Job 1 is the multiplier.

Concretely, the highest-leverage move is making the backlog's ranking *visibly* tied to customer-impact evidence — surfacing the "why this is ranked here" so a PM can both trust it and defend it in a review. That directly attacks outcomes #1 and #6, and removing the reason for the private spreadsheet (#4) follows.

**Sequence:** (1) make ranking customer-impact-evidenced and transparent → (2) once the shared signal is trusted, build the consolidated Monday view that pulls from it → (3) revisit outcome #8 only after; at opportunity 9 it does not justify dedicated work yet.

For the roadmap: this is one strategic bet ("a backlog you can trust"), not eight scattered features. The next step is a PRD scoped to Job 2's top three outcome statements as acceptance criteria.

### 6. QUALITY CHECK
- Every job is a verb + object + clarifier, solution-agnostic — not a feature ✅ (both jobs pass the "could exist with no software" test)
- All three dimensions named per job ✅
- All four progress forces mapped per job, each anchored to user words ✅
- Every outcome statement has a measurable direction and a concrete metric ✅
- Every outcome statement scored; ranking present; analysis ends in a recommendation ✅
- Job language matches what users actually said — checked against quotes ✅ ("figure out what's actually important", "doesn't reflect customer pain" carried through verbatim)
- Estimated ratings explicitly marked *(est.)* — not presented as user-given ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full analysis | Skill stopped at the job map | Step 6 forbids shipping an outline — always produce all six sections fully written, every job fully developed |
| Output could have been written without reading the interviews | Generic JTBD theory instead of input-specific synthesis | Anchor every job, force, and statement to a quote or paraphrase from the actual notes |
| Job statement is a feature | Wrong framing — named the solution | Jobs are verbs + objects users could have had with no product at all — "Decide what to work on" not "Use the prioritization dashboard" |
| Only the functional job captured | Skipped emotional and social dimensions | Name all three per job — switching energy usually lives in the emotional/social layer |
| Missing or partial progress forces | Treated forces as optional description | All four (push/pull/anxiety/habit) per job — a missing force means you don't yet understand the switch |
| Outcome statements are vague | No metric, no direction | Every statement needs minimize/maximize/increase/decrease + a concrete metric |
| Analysis ends in notes, not a decision | Opportunity scoring skipped or unranked | Score every statement, rank them, write the recommendation — high importance + low satisfaction is the signal to invest |
| PM vocabulary imposed over user words | Didn't validate against the transcript | Step 4 — rewrite any job the interviewed user wouldn't recognize in their own words |
| Estimated scores presented as fact | Forgot the data didn't include ratings | Mark estimated ratings *(est.)* and say what they were estimated from |

---

## Quality check

- All six sections present and fully written — BRIEF, JOB MAP, JOBS, OPPORTUNITY RANKING, RECOMMENDATION, QUALITY CHECK.
- Every job is a verb + object + clarifier, solution-agnostic, and passes the "could exist with no software" test.
- Every job carries all three dimensions (functional / emotional / social) and all four progress forces, each anchored to user words.
- Every outcome statement has a measurable direction and a concrete metric; every one is scored; the ranking is sorted and the analysis ends in a recommendation.
- Job and outcome language matches what users actually said — checked against quotes, no imposed PM vocabulary.
- Any rating not given by users directly is marked *(est.)* with its basis stated.

---

## Integration

**Standalone** — produces a complete JTBD analysis from raw interview notes alone, no chain required. Optionally:
- Fed by: `pm-discovery` (discovery interviews are the raw input); support-ticket or sales-loss clusters can substitute for interview notes.
- Feeds into: `prd` / `write-spec` (outcome statements become user stories and acceptance criteria) · `pm-strategy` (underserved jobs inform strategic bets) · `pm-artifacts-suite` (outcome statements become artifact acceptance criteria).
