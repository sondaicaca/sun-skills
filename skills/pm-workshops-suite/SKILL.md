---
name: pm-workshops-suite
description: "runnable workshop: timed agenda, facilitation script, artifact template, outputs"
---

# pm-workshops-suite

Turn a vague "let's get the team in a room about X" into a **complete, runnable workshop package**: a timed agenda, a turn-by-turn facilitation script with the actual questions to ask, a fill-in artifact template the room produces, facilitator notes for when it goes sideways, and a defined set of named outputs with owners. Covers six PM workshop formats — positioning, problem framing (MITRE), epic breakdown, feature investment, context engineering, and company research — plus a custom path. Standalone.

> **Tier B — claude-sonnet.** Structured facilitation design and product reasoning. No financial or security reasoning.

**The job this skill exists to do well:** most "workshop plans" are thin because they list *phases* ("explore, then converge") but not the *questions* — so the facilitator improvises in the room and the session drifts to "good discussion" with nothing written down. This skill is opinionated about depth: every workshop ships the **exact questions to ask in sequence**, a **concrete artifact the room fills in**, and a **close ritual that produces named outputs with owners**. If the plan could have been written without knowing the specific topic, participants, and time box, it failed.

---

## When to use / when not to

**Use it** whenever someone wants to run, facilitate, or plan a structured product session — even casually ("let's do a session on our positioning", "we need to break this epic down as a team", "can you set up a working session"). Also use it for the solo-analyst variants (feature investment, company research) that are run as a structured pass rather than a group meeting.

**Don't use it** for: general project planning or status meetings (not a structured product exercise — handle directly); writing the positioning statement / spec / research report *outside* a session (→ the relevant standalone PM skill — this skill designs the *session* that produces a draft); running discovery interviews with customers (→ `pm-discovery`); retro facilitation (→ team-retro skill if present, else handle directly).

---

## Workflow

**Step 1 — Lock the brief.** Collect: topic, workshop_type, participants, time_box, format. Infer `workshop_type` from the topic if unstated (positioning language → positioning; "too big to estimate" → epic-breakdown; "should we build" → feature-investment; etc.) and state the inference. Never stall on missing participants — assume a cross-functional PM+Eng+Design group, note the assumption, and proceed. Default time_box to 60 minutes.

**Step 2 — Pick the format and facilitation mode.** Use the router below to select the workshop format, then tag it with one of three facilitation modes (Discovery / Decision / Planning) — this sets the *shape* of the pacing. Custom topics: pick the closest mode and build rounds from scratch.

**Step 3 — Build the timed agenda.** Allocate the time box across Open → Explore (2–4 rounds) → Synthesize → Close. Give every block a clock range that sums to the time box. Front-load nothing; protect the Close.

**Step 4 — Write the facilitation script.** For each Explore round, write the *actual questions* in the order asked, plus the one-line "why this question / what good looks like" note. This is the bulk of the work — see *Facilitation craft*.

**Step 5 — Build the artifact template.** The blank canvas/table/statement the room fills in live. The artifact *is* the output — it must be fillable during the session, not written up afterward.

**Step 6 — Write facilitator notes + the close.** Anticipate the two or three ways this specific session derails and give the recovery move. Define the close ritual: named outputs, owners, next action, date.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a workshop plan that fails its own checklist.

---

## Router — pick the workshop format

| If the topic is about... | Format | Facilitation mode | Ships an artifact of... |
|---|---|---|---|
| Fuzzy messaging, "how do we describe ourselves", category confusion | **Positioning** | Decision | A two-part Geoffrey Moore positioning statement |
| "Are we even solving the right problem", pre-solution analysis | **Problem framing (MITRE)** | Discovery | A reframed problem statement (inward vs. outward gap closed) |
| An epic too big/risky/unclear to estimate or ship | **Epic breakdown** | Planning | A list of independently-shippable stories + the split seam used |
| "Should we build X", feature on the bubble, roadmap contention | **Feature investment** | Decision | A 4-factor scorecard + ROI ratio + build/hold/kill call |
| An AI workflow that is brittle, inconsistent, or over-stuffed | **Context engineering** | Decision | A context map (system/user/task) + a pruned, ordered context spec |
| Need a structured read on a competitor or acquisition target | **Company research** | Discovery | A 7-section company dossier with competitive implications |
| Anything else structured | **Custom** | Closest of the above | A named, written artifact you define up front |

**The three facilitation modes** (they set pacing shape, not content):
- **Discovery** — divergent then convergent. Explore widely, *then* synthesize. More rounds, looser questions, a synthesis round that names the pattern.
- **Decision** — convergent. Clear criteria stated up front, structured rounds that fill a scorecard or statement, an explicit recommendation at the close.
- **Planning** — sequential and time-boxed. Each round produces a chunk of the artifact; the artifact is assembled, not discovered.

**Universal rule:** every workshop ends with something *written* — even a one-sentence output. "Good discussion" is not an output. The close ritual exists to enforce this.

---

## Facilitation craft

This is what separates a runnable plan from a list of phases. A facilitator should be able to open your plan and run the session *without improvising the substance*.

### Write the questions, not the topics

A thin plan says "Round 2: explore the unmet need." A deep plan says: *"What job is this customer hiring a tool to do, and where does their current solution leave them stuck? — listen for a concrete, painful moment, not a feature wish."* The questions are the deliverable. Each Explore round gets **2–4 actual questions in sequence**, each with a one-line note: why you ask it and what a good answer sounds like. If you find yourself writing "discuss X", you have not done the work yet.

### Pace with Open → Explore → Synthesize → Close

Every format uses the same four-block spine; only the Explore rounds change.

- **Open (~10–15% of time)** — state the goal, the context, and what success looks like in one sentence. Name the artifact the room will produce. This is also where you state decision criteria for Decision-mode workshops.
- **Explore (~55–65%)** — 2–4 rounds. Adaptive: the facilitator adjusts follow-ups based on answers. Each round advances the artifact.
- **Synthesize (~15%)** — feed back what you heard, check alignment, surface disagreement *now* rather than letting it leak out after. For Decision mode this is where the recommendation gets stated and tested.
- **Close (~10%)** — the close ritual. Named outputs, owner per output, next action, date. Protect this block — if Explore overruns, cut a round, never the Close.

### Make the artifact fillable live

The artifact template is not a write-up format — it is the thing the room fills in *during* the session, visible to everyone (shared doc, whiteboard, screen). If the artifact can only be completed afterward by the PM alone, the workshop was a meeting, not a workshop. Design it as blanks, prompts, and a scorecard — something a participant can watch get filled.

### Format-specific round content

Each format below gives you the Explore rounds to drop into the script. Tune the wording to the actual topic.

**Positioning — 5 rounds (Decision mode).** Round 1 *Target customer*: "Who specifically? — push past 'enterprise' to 'mid-market HR leaders at companies with distributed teams'." Round 2 *Unmet need*: "What job are they failing to get done, and what do current solutions leave unaddressed?" Round 3 *Category*: "What box do you *want* to be in? — define it, don't inherit the one you fell into." Round 4 *Benefit*: "What measurable outcome does the customer get?" Round 5 *Differentiation*: "Unlike [specific competitor], you provide [specific capability] because [structural reason you can actually deliver it]." Artifact: a two-part Geoffrey Moore statement (value prop + differentiation).

**Problem framing — 3 phases (Discovery mode), MITRE canvas.** Phase 1 *Look inward*: gather the team's top 3 problem hypotheses with evidence for each — "what do WE think the problem is, and what's our evidence?" Phase 2 *Look outward*: play back verbatim customer signals — "what do CUSTOMERS think the problem is? where does that differ from us?" Phase 3 *Reframe*: "given the gap, what is the REAL problem? — test it: would this reframe change what we build?" Artifact: a reframed problem statement with the inward/outward gap noted.

**Epic breakdown — 3 rounds (Planning mode).** Round 1: "What's the epic, in one sentence?" Round 2: "Why can't it ship as-is — too big, too risky, or unclear?" Round 3: pick the split pattern that breaks it along the *real seam* from the table below, then enumerate the stories. Artifact: a list of independently-shippable stories + the pattern used. Test every story: "can this be deployed independently?" — if no, wrong pattern.

| # | Split pattern | Use when the seam is... |
|---|---|---|
| 1 | Workflow steps | A multi-step process — one story per step |
| 2 | Business-rule variations | A branching decision — one story per branch |
| 3 | Major effort isolated | One sub-part dwarfs the rest — split it out |
| 4 | Simple vs. complex | Happy path is shippable alone — edge cases follow |
| 5 | Variations in data | Multiple data types/sources — one story each |
| 6 | CRUD | Create / Read / Update / Delete as separate deliverables |
| 7 | Deferred quality | Core behavior now; performance/accessibility later |
| 8 | Break out a spike | Unknowns exist — time-boxed investigation story first |
| 9 | Interface variations | Web vs. mobile vs. API as separate stories |

**Feature investment — 4 rounds (Decision mode).** Round 1 *Revenue impact*: "Will this win deals, expand accounts, or reduce churn? Estimated ARR impact?" Round 2 *Cost structure*: "Engineering effort (points → weeks → cost), plus PM + design overhead." Round 3 *Strategic fit*: "Does this advance our positioning or dilute it?" Round 4 *Risk*: "What could go wrong, and how reversible is the decision?" Artifact: a 4-factor scorecard + ROI ratio + call. ROI formula:

```
Expected ARR Impact × Win Probability
─────────────────────────────────────  = Feature ROI ratio
Engineering Cost + Opportunity Cost
```

Decision rule: ROI ratio **>3× → build** · **1–3× → prioritize against alternatives** · **<1× → kill or simplify**.

**Context engineering — 4 rounds (Decision mode).** Round 1: "List everything currently going into the prompt/context." Round 2: for each piece — "does this actually change the output? if not, it's stuffing." Round 3: classify each kept piece as **system** (stable), **user** (variable), or **task** (ephemeral). Round 4: order it — most important context near the top or bottom (U-curve attention). Artifact: a context map + a pruned, ordered context spec. The five principles to apply: **Relevance** (only include what changes the output), **Recency** (recent > historical for most tasks), **Specificity** (concrete examples > abstract rules), **Ordering** (U-curve), **Separation** (system / user / task kept distinct).

| Context stuffing | Context engineering |
|---|---|
| Dump all info into the prompt | Select only what the model needs |
| Same context for every task | Task-specific context selection |
| Hope the model finds the relevant bit | Retrieve and rank before inserting |
| Bigger = better | Token efficiency = reliability |

**Company research — 7 sections (Discovery mode).** Run as a structured pass: 1) *Business model* — how do they make money, pricing, revenue sources? 2) *Product* — what do they build, core jobs-to-be-done, key differentiators? 3) *Market position* — share, category leader or challenger? 4) *Financials* (if public) — revenue growth, gross margin, burn, Rule of 40. 5) *Go-to-market* — channels, ICP, sales motion. 6) *Team/leadership* — founders, key execs, recent hires (they signal direction). 7) *Competitive implications* — where do they win vs. you, where do you win vs. them? Sources: SEC filings (10-K, S-1), Crunchbase, LinkedIn headcount trends, G2/Capterra reviews, job postings (reveal roadmap signals), press releases. Artifact: the 7-section dossier.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full package.

```
## WORKSHOP PLAN — [workshop type]: [topic]

### 1. BRIEF
Topic · Workshop type · Facilitation mode · Participants · Time box · Format · Goal (one sentence) · Artifact this session produces

### 2. AGENDA
Timed blocks summing to the time box: Open / Explore round(s) / Synthesize / Close — each with a clock range.

### 3. FACILITATION SCRIPT
For each block: the facilitator's actual words/questions in sequence.
Each Explore question carries a one-line "why / what good looks like" note.

### 4. ARTIFACT TEMPLATE
The blank fill-in canvas/table/statement the room completes live.

### 5. FACILITATOR NOTES
The 2–3 ways this specific session derails + the recovery move for each.

### 6. CLOSE & OUTPUTS
The close ritual: named output(s) · owner per output · next action · date.

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"run a positioning workshop — our dev-tooling startup's messaging feels fuzzy and sales keeps explaining us differently every time"* — workshop_type: positioning (inferred from "messaging feels fuzzy" + "explaining us differently"), participants: not stated → assume founders + PM + sales lead + marketing, noted, time_box: 60 (default), format: live (default).

## WORKSHOP PLAN — Positioning: dev-tooling startup messaging

### 1. BRIEF
- **Topic:** Our messaging is fuzzy — sales describes the product differently every call.
- **Workshop type:** Positioning
- **Facilitation mode:** Decision (convergent — we leave with a stated positioning statement)
- **Participants:** Assumed — 2 founders, head of product, sales lead, marketing lead. *Assumption noted; if the room differs, keep it ≤6 and make sure sales is present — they are the customer of the output.*
- **Time box:** 60 minutes, live
- **Goal (one sentence):** Leave with one positioning statement everyone in the room will use verbatim — so sales stops improvising.
- **Artifact this session produces:** A two-part Geoffrey Moore positioning statement (value proposition + differentiation), filled in live.

### 2. AGENDA
| Time | Block | Purpose |
|---|---|---|
| 0:00–0:08 | **Open** | State the goal, name the artifact, set the decision criterion: "we don't leave until the statement reads true to everyone." |
| 0:08–0:16 | **Explore R1 — Target customer** | Get to a specific buyer, not a segment label. |
| 0:16–0:24 | **Explore R2 — Unmet need** | Name the painful job current tools leave undone. |
| 0:24–0:32 | **Explore R3 — Category** | Choose the box we want to be in. |
| 0:32–0:40 | **Explore R4 — Benefit** | A measurable outcome the customer gets. |
| 0:40–0:48 | **Explore R5 — Differentiation** | Unlike [competitor], we [capability] because [structural reason]. |
| 0:48–0:54 | **Synthesize** | Read the assembled statement aloud; surface every objection now. |
| 0:54–1:00 | **Close** | Lock the statement, assign owners, set the rollout action. |

### 3. FACILITATION SCRIPT

**Open (0:00–0:08)** — *"We're here because our messaging is fuzzy — sales tells me they explain us differently every call, and that costs us deals. By the end of this hour we'll have one positioning statement, in two parts, that everyone in this room would say verbatim. The rule for today: we don't leave until that statement reads true to every person here. I'll fill it in on screen as we go."*

**Explore R1 — Target customer (0:08–0:16)**
- *"Who, specifically, is this for? Not the segment — the person."* — Why: "developers" or "enterprises" is uncuttable mush; positioning needs a person with a context. Good answer sounds like a role + a situation.
- *"Push it further — what's true about their team or company that makes them need us more than the next dev does?"* — Why: forces the qualifier that makes the buyer specific. Good answer: "...at companies where the platform team is fewer than 10 people and owns CI for everyone."

**Explore R2 — Unmet need (0:16–0:24)**
- *"What job is this person hiring a tool to do, and where does their current solution leave them stuck?"* — Why: positioning sells the unmet job, not the feature list. Good answer is a concrete painful moment, not a wish.
- *"What do they do today instead of using us — and what specifically breaks about that?"* — Why: names the real alternative (often a script or a spreadsheet, not a competitor).

**Explore R3 — Category (0:24–0:32)**
- *"If a buyer had to file us under one category, what do we *want* it to be?"* — Why: the category sets expectations before a word of copy is read. Good answer is a box we can credibly own.
- *"Is that the box we're actually in today, or the one we keep getting mistaken for?"* — Why: surfaces the gap that's causing the fuzzy messaging in the first place.

**Explore R4 — Benefit (0:32–0:40)**
- *"What measurable outcome does the customer get — what's different about their week after they adopt us?"* — Why: a benefit you can't measure is a slogan. Good answer has a number or a removed task.

**Explore R5 — Differentiation (0:40–0:48)**
- *"Finish this: 'Unlike [specific competitor], we provide [specific capability] — because [structural reason we can deliver it that they can't].'"* — Why: the *because* is the moat; without it, differentiation is a claim anyone can copy. Good answer's reason is structural (architecture, data, model, focus), not effort.

**Synthesize (0:48–0:54)** — *"Here's what we have assembled. I'm going to read the whole statement out loud once. As I read, flag any phrase that makes you wince or that you wouldn't say to a customer."* Read it. Capture every objection. Resolve or park each — a parked objection becomes an owned follow-up, not a silent disagreement.

**Close (0:54–1:00)** — *"This is the statement. Three things before we leave: who owns turning this into the website headline and the sales one-liner, who pressure-tests it on the next five sales calls, and when we check back. Let's name them now."*

### 4. ARTIFACT TEMPLATE

```
POSITIONING STATEMENT — [date]

PART 1 — VALUE PROPOSITION
  For ............... [target customer — role + qualifying situation]
  who ............... [unmet need / job to be done]
  our [category] .... [the category we choose]
  provides .......... [measurable benefit / outcome]

PART 2 — DIFFERENTIATION
  Unlike ............ [specific competitor or status-quo alternative]
  we provide ........ [specific capability]
  because ........... [structural reason we can deliver it and they can't]

ASSEMBLED (one paragraph, read aloud in Synthesize):
  "For [customer] who [need], our [category] provides [benefit].
   Unlike [competitor], we [capability] because [structural reason]."

PARKED OBJECTIONS (from Synthesize): ___________  → owner: ______
```

### 5. FACILITATOR NOTES
- **The room defaults to a segment, not a person** (R1 stalls at "enterprises"). Recovery: ask for the *last real deal we won* and describe that exact buyer — generalize from the concrete, don't start abstract.
- **Founders and sales disagree on the category** (R3 turns into a debate). Recovery: don't resolve it by vote — write both candidate categories down, run each through R4 and R5, and pick the one that produces the sharper *because*. Let the downstream rounds break the tie.
- **The "because" in R5 is just effort** ("because we work harder on DX"). Recovery: reject it gently — "that's something they could claim too; what's *structurally* true about us?" Keep pushing until the reason is something a competitor can't simply decide to copy.
- **Explore overruns and Close gets squeezed.** Recovery: cut R4 to three minutes (benefit is the easiest to draft async) — never cut the Close. A locked statement with no owner is not an output.

### 6. CLOSE & OUTPUTS
- **Output 1:** Locked two-part positioning statement (the artifact above, completed). — *Owner: Head of Product*
- **Output 2:** Statement converted to a website headline + a one-sentence sales pitch. — *Owner: Marketing lead — by end of week*
- **Output 3:** Statement pressure-tested verbatim on the next 5 sales calls; notes on where it landed or didn't. — *Owner: Sales lead*
- **Next action:** 20-minute check-in in 2 weeks to ratify or revise based on Output 3's call notes. — *Date: [today + 14 days]*

### 7. QUALITY CHECK
- All 7 sections present and fully written ✅
- Agenda blocks sum to the 60-minute time box ✅
- Every Explore round has actual questions, each with a why/what-good-looks-like note ✅
- Artifact template is fillable live, not a post-session write-up ✅
- Facilitator notes name *this session's* specific derail modes, not generic advice ✅
- Close produces named outputs, each with an owner and a next action + date ✅
- Workshop type and facilitation mode match the topic (positioning → Decision) ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the agenda / listed phases instead of questions | The quality step forbids shipping an outline — every Explore round must carry its actual questions, and all 7 sections must be fully written |
| Plan could have been written without the specific topic | Generic facilitation advice instead of topic-specific questions and derail modes | Every question and every facilitator note must reference the actual topic, participants, and decision on the table |
| Workshop ends with no output | No closing ritual | Section 6 is mandatory — named output + owner + next action + date; worst case the output is "our one key insight was [X]" |
| Agenda doesn't fit the time box | Blocks not summed against the time_box | Agenda block clock ranges must sum exactly to the time box; protect the Close, cut an Explore round if needed |
| Feature greenlit without ROI | "Strategic importance" used as a proxy for value | Feature-investment artifact requires estimated ARR × win probability before any >2-sprint feature can enter the roadmap |
| Problem framing skips the outward phase | Team assumes it already knows the customer | MITRE Phase 2 must use verbatim customer quotes — block time to read real signals before reframing |
| Epic "breakdown" yields stories that still can't ship | Wrong split pattern applied | Test every story: "can this be deployed independently?" — if no, pick a different pattern |
| AI workflow still inconsistent after the session | Context stuffing survived the audit | Each piece of context must pass "does this change the output?" — drop everything that doesn't |
| Artifact only the PM can fill in afterward | Artifact designed as a write-up format, not a live canvas | Build the artifact as blanks/prompts/scorecard the room watches get filled during the session |

---

## Quality check

- All 7 sections present and fully written — no section reduced to a heading.
- The agenda's timed blocks sum exactly to the time box, and the Close is protected.
- Every Explore round carries the *actual questions to ask*, in sequence, each with a one-line why / what-good-looks-like note.
- The artifact template is something the room fills in *live* — not a post-session write-up format.
- Facilitator notes name the 2–3 ways *this specific session* derails, with a concrete recovery move each — not generic facilitation tips.
- The close produces named output(s), each with an owner, a next action, and a date.
- The workshop format and facilitation mode match the topic (per the router), and the inference is stated if the type wasn't given.

---

## Integration

**Standalone** — produces a complete, runnable workshop package alone. Optionally:
- Fed by: `pm-discovery` (its interview findings can seed the customer signals for a problem-framing or positioning session); `pm-strategy-suite` (a roadmap conflict can be the topic of a feature-investment workshop).
- Feeds into: the relevant standalone PM deliverable skill — a positioning workshop's artifact becomes the input to messaging/copy work; an epic-breakdown artifact becomes input to sprint planning; a feature-investment scorecard feeds roadmap prioritization; a company-research dossier feeds competitive strategy.
</invoke>
