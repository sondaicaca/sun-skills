---
name: pm-discovery
description: "pain-cluster Discovery Summary + ranked recommendation from raw user signal"
---

# pm-discovery

Turn a messy pile of user signal — interview notes, support tickets, sales-call transcripts, or even just a topic to investigate — into a **complete Discovery Summary**: a structured signal table, named pain clusters with evidence, crisp problem statements, a scored prioritization, and a defended recommendation of what to tackle first. The input is raw and anecdotal; the output is a document a PM hands to a PRD, a roadmap review, or a leadership deck.

> **Tier B — claude-sonnet.** Synthesis and judgment, no financial or security reasoning.

**The job this skill exists to do well:** most discovery output is thin because it stays at the level of "users said X" — a list of quotes with no synthesis, or a problem statement that is secretly a feature pitch. This skill is opinionated about *depth*: every pain cluster is traced to a distinct job-to-be-done and a distinct trigger event, every problem statement names a root cause and a quantified cost (never a solution), and every priority call shows its frequency × severity × willingness-to-pay math. If the Discovery Summary could have been written without reading the actual interviews, it failed.

---

## When to use / when not to

**Use it** whenever someone has user signal that needs to become a decision — raw interview notes, a backlog of support tickets, sales objections, churn-call transcripts — or wants to investigate a problem space before committing to a build. Also use it casually: "what's the pattern in these calls", "are we solving a real problem", "what should we build next".

**Don't use it** for: writing the spec once the problem is chosen (→ `pm-prd` / `write-spec`), structuring a single interview's job-to-be-done in depth (→ `pm-jtbd`), stress-testing a problem framing adversarially (→ `grill-me`), or designing the research plan / interview guide before any conversations happen (→ `user-research`). This skill assumes you already have signal — or a topic — in hand.

---

## Workflow

**Step 1 — Lock the brief.** Collect: the source signal, the user segment, the interview/ticket count, and the goal (explore / validate / prioritize). If the source is present but the segment is unstated, infer it from the source and mark it `[ASSUMED]` — never stall. If there is *no* source at all, ask one batched question for the raw material; do not invent interviews. Note the count honestly: fewer than 5 conversations means you report patterns as *provisional*, not confirmed.

**Step 2 — Build the signal table.** Before clustering anything, extract one row per user conversation. Each row captures five fields: job-to-be-done, current workaround, trigger event, desired outcome, pain magnitude (1–5). This is the structural pass — it forces every later claim back to a specific person.

**Step 3 — Cluster the signal.** Group rows into pain clusters by *shared job + shared trigger* (see craft below). Name each cluster. A cluster needs at least two independent rows or it stays an anecdote.

**Step 4 — Write the problem statements.** One crisp statement per cluster, in the fixed format. Each names a root cause and a quantified cost — never a feature.

**Step 5 — Score and prioritize.** Compute frequency × severity × willingness-to-pay for every cluster, show the math, rank them, and surface the top 3 with evidence.

**Step 6 — Write the recommended focus + quality check.** Pick one cluster to address first and *defend the choice* against the runners-up. Then run the checklist. If any line fails — a problem statement that smuggles in a solution, a cluster with one data point, an unscored priority — fix it before delivery. Never ship a Discovery Summary that fails its own checklist.

---

## Discovery craft

### The signal table — why every claim needs a row

The single most common discovery failure is synthesis with no traceable evidence: "users want bulk export" — which users? said when? The signal table is the antidote. Every row is one real conversation, and every later cluster, statement, and score must point back to specific rows. If you cannot fill a row's five fields from the source, you do not understand that conversation well enough to cluster it yet.

The five fields, and why each one:

| Field | What it captures | Why it matters |
|---|---|---|
| **Job-to-be-done** | What the user is ultimately trying to accomplish | Two users with the same complaint but different jobs belong in different clusters |
| **Current workaround** | What they do today instead | A painful workaround is proof the pain is real — people don't build workarounds for problems they don't have |
| **Trigger event** | The specific moment the pain fires | The trigger is what a future solution must intercept; "sometimes" is not a trigger |
| **Desired outcome** | What "solved" looks like *for them* | This is the user's success metric, not the product's — keep them separate |
| **Pain magnitude (1–5)** | How much this hurts | Calibrated in the next section — never gut-feel |

### Pain magnitude — calibrate it, don't guess it

A 1–5 score assigned by feel is noise. Anchor it to observable behavior:

- **5** — user has built or paid for a workaround, or has churned / threatened to churn over it.
- **4** — user brings it up unprompted, with emotion ("this drives me insane").
- **3** — user confirms it's a problem when asked, has a workaround they tolerate.
- **2** — user agrees it's mildly annoying, no workaround, wouldn't change anything for it.
- **1** — user is neutral; surfaced only because you asked directly.

The willingness-to-pay question is the sharpest calibrator: *"How much would you pay, or what would you give up, to make this go away?"* A shrug is a 2. "I'd switch tools" is a 5. Capture the answer verbatim where you have it — it is your strongest evidence in the prioritization.

### Clustering — shared job AND shared trigger

Cluster by the *job-to-be-done plus the trigger event*, not by surface topic. "Invoicing is painful" is a topic, not a cluster — it hides three different problems (creating invoices, chasing late payment, reconciling paid ones), each with a different job and a different trigger. Conflated clusters produce mushy problem statements that no spec can act on.

Rules:
- A cluster needs **≥2 independent rows**. One row is an anecdote — keep it in the table, note it as a watch-item, but don't elevate it to a cluster.
- If two rows share a complaint but have different jobs or different triggers, they are **two clusters**, not one.
- Name the cluster after the *job under stress*, e.g. "Chasing late payment", not after the feature ("Reminders").
- Watch for the **underserved-outcome** signal: high pain magnitude + an awkward workaround + low satisfaction with current tools = the most actionable cluster shape.

### Problem statements — describe the pain, never the product

The fixed format:

> *"[User segment] struggles to [job] because [root cause], resulting in [quantified cost/impact]."*

The discipline in each slot:
- **[job]** — a verb the user does, not a feature they lack. "struggles to *get paid on time*", not "struggles *without payment reminders*".
- **[root cause]** — *why* the job is hard, traced to the trigger and workaround in your table. Not "because the tool is bad" — because *the work itself* is structured a certain way.
- **[quantified cost]** — a number or a concrete consequence: hours/week, dollars, deals lost, users churned. "resulting in *~5 hours a week of manual chasing and an average 18-day payment delay*". A statement with no cost cannot be prioritized against anything.

The test: read the statement to an engineer. If they can immediately name the feature you "want", you've written a solution in disguise — rewrite it as pain. A good problem statement leaves the solution space wide open.

### Prioritization — show the math

Score every cluster on three axes, each 1–5, then multiply:

**Priority score = Frequency × Severity × Willingness-to-pay**

- **Frequency** — how many rows in the cluster, scaled to your sample. 5 = most users hit it; 1 = a rare edge.
- **Severity** — the cluster's average pain magnitude from the signal table.
- **Willingness-to-pay** — derived from the WTP answers: 5 = users would switch tools or pay real money; 1 = nice-to-have.

Show the three numbers and the product for every cluster in a table — the math is the argument. Then rank. The top cluster by score is your default recommendation, but the *recommended focus* section is where judgment overrides math: a slightly-lower-scored cluster may win if it's a wedge into a bigger space, unblocks other clusters, or is dramatically cheaper to address. Whatever you choose, defend it explicitly against the runner-up.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full Discovery Summary.

```
## DISCOVERY SUMMARY — [problem space]

### 1. BRIEF
Source · User segment (mark [ASSUMED] if inferred) · Conversation count · Goal · Confidence note (provisional if <5 conversations)

### 2. SIGNAL TABLE
One row per conversation: ID · Job-to-be-done · Current workaround · Trigger event · Desired outcome · Pain (1–5)

### 3. PAIN CLUSTERS
Per cluster: name · member rows · shared job · shared trigger · evidence quotes · why it's a cluster

### 4. PROBLEM STATEMENTS
One per cluster, in the fixed format, root cause + quantified cost

### 5. PRIORITIZATION
Table: cluster · Frequency · Severity · Willingness-to-pay · Score (product) · rank

### 6. RECOMMENDED FOCUS
The chosen cluster, the reasoning, and an explicit defence against the runner-up

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"I ran 6 interviews with freelance designers about invoicing — here are my notes — run pm-discovery and tell me what to build"* — source: 6 interview notes, user_segment: freelance designers, interview_count: 6, goal: prioritize.

### 1. BRIEF
**Source:** 6 user interviews (freelance graphic & web designers, solo operators) · **User segment:** freelance designers, 1-person businesses · **Conversation count:** 6 · **Goal:** prioritize — choose what to build first · **Confidence note:** 6 conversations — at the threshold; patterns below are confirmed, but single-row items are flagged as watch-items, not clusters.

### 2. SIGNAL TABLE

| ID | Job-to-be-done | Current workaround | Trigger event | Desired outcome | Pain |
|---|---|---|---|---|---|
| U1 | Get paid on time | Manually emails reminders, checks bank daily | Invoice goes 1 week overdue | Money arrives without chasing | 5 |
| U2 | Get paid on time | Adds "late fee" threat in invoice, rarely enforces | Invoice hits 2+ weeks overdue | Clients pay by due date | 5 |
| U3 | Look professional to land bigger clients | Uses a free template in Google Docs, hand-edits | Sending a first invoice to a new client | Invoice that looks like a "real agency" | 3 |
| U4 | Know if the business is actually profitable | Exports to a spreadsheet quarterly, often skips it | Tax season / quarterly check-in | See income vs. unpaid at a glance | 4 |
| U5 | Get paid on time | Calls the client, finds it awkward | Invoice overdue + rent is due | Reliable cash flow, no awkward calls | 5 |
| U6 | Reconcile which invoices are actually paid | Cross-checks bank statement against a sent-folder | Doing monthly bookkeeping | Knowing paid vs. unpaid without manual matching | 4 |

### 3. PAIN CLUSTERS

**Cluster A — Chasing late payment**
- Member rows: U1, U2, U5 (3 of 6 users)
- Shared job: get paid on time
- Shared trigger: an invoice crosses the overdue line (1–2 weeks)
- Evidence: U1 "I check my bank account every single morning, it's a sickness." · U5 "Calling a client about money is the worst part of my week — I'd rather just eat the late payment sometimes." · U2 "I put a late fee on there but I never actually charge it, I'm too scared of losing the client."
- Why it's a cluster: three independent users, same job, same trigger event, and all three have built a workaround (daily bank-checking, fake late-fee threats, awkward calls) — workarounds are proof the pain is real. Highest pain magnitudes in the sample.

**Cluster B — Not knowing if the business is profitable / reconciled**
- Member rows: U4, U6 (2 of 6 users)
- Shared job: understand the true financial state of the business
- Shared trigger: a periodic check-in (quarterly tax prep, monthly bookkeeping)
- Evidence: U4 "I genuinely don't know if last quarter was good or bad until I force myself to do the spreadsheet, and I skip it half the time." · U6 "Matching my bank statement to my sent invoices every month is an hour of pure tedium."
- Why it's a cluster: two independent users, same underlying job (financial visibility) and same periodic trigger. Distinct from Cluster A — the job is *knowing*, not *collecting*.

**Watch-item — Looking professional (U3)**
- One row only (U3). Real pain (magnitude 3) but a single conversation — held as a watch-item, not elevated to a cluster. Re-test in the next interview round.

### 4. PROBLEM STATEMENTS

**Cluster A:** Freelance designers struggle to get paid on time because invoicing tools stop at *sending* the invoice and leave all follow-up as manual, emotionally costly work — resulting in ~30–45 minutes a week of chasing per active client and, for 2 of 6 users, simply absorbing late or unpaid invoices to avoid the awkward conversation.

**Cluster B:** Freelance designers struggle to know whether their business is actually profitable because income, unpaid invoices, and bank reality live in three separate places that only get reconciled manually on a slow cadence — resulting in a roughly hour-long monthly reconciliation chore and quarter-long stretches where the user is operating blind to their own cash position.

### 5. PRIORITIZATION

| Cluster | Frequency | Severity | Willingness-to-pay | Score | Rank |
|---|---|---|---|---|---|
| A — Chasing late payment | 4 (3 of 6, and the most universal job) | 5 (avg pain 5.0) | 5 (U5 "I'd pay a real monthly fee just to never make that call"; U1 would switch tools) | **100** | 1 |
| B — Profitability / reconciliation | 3 (2 of 6) | 4 (avg pain 4.0) | 3 (U4 "I'd pay something but it's not urgent") | **36** | 2 |
| Watch-item — Professional look | 1 | 3 | 2 | 6 | 3 |

### 6. RECOMMENDED FOCUS

**Build for Cluster A — Chasing late payment — first.**

The math is decisive: a score of 100 versus 36, driven by the two axes that matter most here — every user in the segment shares the job (severity 5.0 across the cluster) and the willingness-to-pay signal is the strongest in the sample (a user volunteering to pay specifically to avoid the task). The workarounds are also the most painful and most universal: daily bank-checking, unenforced late-fee threats, and dreaded phone calls.

**Defence against the runner-up (Cluster B):** Cluster B is a real, well-evidenced problem and will likely be the *next* build — but it loses on three counts. Its trigger is periodic (monthly/quarterly), so the pain is sharp but infrequent, where Cluster A's trigger fires on every single overdue invoice. Its willingness-to-pay is softer ("not urgent"). And strategically, Cluster A is the better wedge: automated payment chasing requires the tool to track invoice status closely — which is exactly the data foundation Cluster B's reconciliation view needs. Solving A first makes B cheaper to solve later. Build A, instrument it well, revisit B and the U3 watch-item after the next interview round.

### 7. QUALITY CHECK
- All 7 sections present and fully written ✅
- Every conversation has a signal-table row with all 5 fields ✅
- Every cluster has ≥2 independent rows; the 1-row item is held as a watch-item, not a cluster ✅
- Each cluster traced to a distinct job-to-be-done AND a distinct trigger event ✅
- Every problem statement names a root cause and a quantified cost — none describe a feature ✅
- Pain magnitudes anchored to behavior (workarounds, churn threats, WTP answers), not gut feel ✅
- Prioritization shows Frequency × Severity × WTP math for every cluster ✅
- Recommended focus defends the choice explicitly against the runner-up ✅
- Confidence note flags the sample size honestly ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full Discovery Summary | Skill stopped at the structural pass | Step 6 forbids shipping an outline — always produce all 7 sections fully written |
| Summary could have been written without reading the interviews | Generic synthesis with no traceable evidence | Every cluster, statement, and score must point back to specific signal-table rows with verbatim quotes |
| Problem statement is a feature description | Solution-first thinking | Rewrite to describe the user's pain and root cause — if an engineer can name the "wanted" feature, it's a disguised solution |
| Too few conversations treated as confirmed | Rushing to a recommendation | <5 conversations → patterns are provisional; single rows stay watch-items, not clusters; flag it in the brief |
| Clusters conflated under a topic | Grouping by surface topic instead of job + trigger | Each cluster needs a distinct job-to-be-done AND a distinct trigger event — split topics into their real problems |
| Severity scored by feel | Gut-feel 1–5 | Anchor to observable behavior; ask the willingness-to-pay question and capture the answer verbatim |
| Priorities listed but not ranked | Synthesis with no decision | Show the Frequency × Severity × WTP math for every cluster and surface a defended top pick |
| Recommendation is just "highest score wins" | Math without judgment | The recommended-focus section must defend the choice against the runner-up, including wedge/sequencing logic |

---

## Quality check

- All 7 sections present and fully written — no section replaced by an outline.
- Every conversation in the source has a signal-table row with all 5 fields filled.
- Every pain cluster has ≥2 independent rows; 1-row items are held as watch-items, not elevated.
- Each cluster is traced to a distinct job-to-be-done and a distinct trigger event.
- Every problem statement names a root cause and a quantified cost — none smuggle in a solution.
- Pain magnitudes are anchored to observable behavior, not gut feel.
- Prioritization shows the Frequency × Severity × Willingness-to-pay math for every cluster.
- The recommended focus defends its pick explicitly against the runner-up.
- The brief flags sample size honestly (provisional if <5 conversations).

---

## Integration

**Standalone** — produces a complete Discovery Summary alone. Optionally:
- Fed by: `user-research` (its interview guide and research plan produce the raw notes this skill consumes).
- Feeds into: `pm-jtbd` (signal-table jobs become JTBD synthesis inputs) · `pm-prd` / `write-spec` (the chosen problem statement drops straight into the PRD's Problem Statement section) · `grill-me` (stress-test the recommended problem framing before committing to a spec).
</invoke>
