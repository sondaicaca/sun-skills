---
name: pm-strategy
description: "one-page strategy: vision, north-star, bets w/ kill conditions, roadmap"
---

# pm-strategy

Turn what's known about a product, its users, and its market into a **one-page product
strategy** a whole team can act on and recite — vision, north star metric, a small set
of strategic bets, a sequenced roadmap, and the risks that would invalidate each bet.

> **Tier A — claude-opus.** Strategy is a high-stakes, architecture-class task — the
> kind of reasoning where being wrong is expensive. (The library's model-routing matrix
> puts architecture and strategy on Tier A; honor that here.)

**The job this skill exists to do well:** most "product strategy" documents are a
roadmap with a mission statement stapled to the top — a feature list dressed up. A real
strategy makes *choices*: it says what the product is for, what one number proves it's
working, what few bets the team is making *instead of* everything else, and what signal
would make the team stop. This skill is opinionated about *choice and falsifiability* —
every bet must be killable, and the vision must describe a changed world, not a backlog.

---

## When to use / when not to

**Use it** when a product needs direction set or re-set — "write our product strategy",
"what's our north star", "lay out the bets for the year", "where should we focus".

**Don't use it** for: a single feature's requirements (→ `prd`), quarter-level metric
review (→ `metrics-review`), or competitive teardown (→ `competitive-brief` /
`market-research` — those *feed* strategy, they aren't strategy).

**Stance — synthesize and commit.** Strategy that hedges every choice isn't strategy.
Pull the vision, users, and constraints from context and research; where something is
genuinely unknown, make the call and record it as a stated assumption with the risk
attached — don't dilute the document into optionality.

---

## Workflow

**Step 1 — Set the vision.** One sentence: *"{Product} enables {user} to {achieve
outcome} so that {change in their world}."* Inspiring, durable for 3–5 years, and
measurable at the *outcome* level — not the feature level.

**Step 2 — Define the north star metric.** The single metric that captures whether
users are getting value. Leading, user-centric, and actionable by the team.

**Step 3 — Define 3–5 strategic bets.** Each bet is a falsifiable hypothesis with a
success metric and a resource commitment. Three to five — if there are ten, none of
them is a real bet.

**Step 4 — Sequence the roadmap.** Order the bets: foundation first, highest-leverage
next, differentiation last. Per quarter: a theme, key deliverables, a success metric,
and explicit dependencies.

**Step 5 — Name the risks and kill switches.** For each bet: what could invalidate it,
the earliest signal you'd see, and the kill switch — the condition under which the team
stops. **For any bet that RESHAPES the market it competes in (sets a standard, creates a
new demand category, trains user expectations), close the loop:
the bet changes the environment, so the NEXT cycle must read that changed environment back
as fresh evidence — the success metric must measure the market you yourself moved, not the
one you started in. A bet that reshapes demand but never re-reads it is a one-way push with
no feedback; name the re-measurement that turns it into a loop.**

**Step 6 — Quality check.** Run the checklist. Fix any failing line before delivery.

---

## Strategy craft

### Vision — a changed world, not a feature list

A vision describes the *future state of the user's world* if the product succeeds — not
the product's capabilities. "The best support inbox, with automations and a great
mobile app" is a roadmap. "Small support teams resolve every conversation without anyone
falling through the cracks" is a vision: it's durable (still true in five years), it's
measurable at the outcome level (things falling through cracks), and it doesn't
prescribe the features. If you can't change the feature set without changing the
vision, it's not a vision yet.

### North star metric — the one number that can't be gamed by shipping

The north star answers: *are users actually getting the value the vision promises?* It
must be **leading** (it moves before revenue does), **user-centric** (it measures user
behavior, not company outcome), and **actionable** (the team can move it directly).
Revenue is the classic wrong answer — it's a lagging outcome of value, and chasing it
directly invites short-term tactics that hurt the product. Pick the behavior that, if
it goes up, means the vision is coming true. The strongest north stars also carry an
implicit quality bar (e.g. "conversations resolved" not "messages sent").

### Strategic bets — falsifiable, and chosen *instead of*

A bet is not a theme or a feature area — it's a claim that could be wrong. Frame each
one: *"We believe {action} will {result} because {evidence}. We'll know it's working
when {metric} by {date}."* Two disciplines make bets real:

- **Falsifiability** — if there's no result that would prove the bet wrong, it's a wish.
- **Opportunity cost** — a bet is a choice to *not* do other things. If the list of bets
  could all be pursued without trade-off, the team hasn't actually chosen. Three to
  five; name what's being deprioritized to fund them.

### Roadmap sequence — foundation gates leverage

Order is a strategic statement, not a calendar. **Foundation work first** (the data
model, the core flows, anything other bets depend on) — it's unglamorous and it gates
everything. **Highest-leverage bets next** — the ones that move the north star most per
unit of effort. **Differentiation last** — the distinctive, defensible work is most
valuable once the foundation can support it and the team has learned from the
high-leverage bets. Mark dependencies explicitly; wishful sequencing (differentiation in
Q1, foundation in Q3) is the most common roadmap failure.

### Risks and kill switches — make it cheap to be wrong

Every bet gets three lines: the **risk** (what would invalidate it), the **earliest
signal** (the metric or observation you'd see *first*, before it's expensive), and the
**kill switch** (the explicit condition — signal + date — under which the team stops or
pivots). Without a pre-committed kill switch, a failing bet runs on sunk cost. Deciding
the kill condition *now*, while it's hypothetical, is what makes it possible to act on
later.

---

## Output format

One page. Every section a real choice, not a hedge.

```
# Product Strategy: {product} — {time horizon}

## Vision
{one sentence — a changed world, durable, outcome-measurable}

## North Star Metric
{the metric} — {why it captures value; leading / user-centric / actionable}

## Strategic Bets
### Bet 1 — {name}
We believe {action} will {result} because {evidence}.
We'll know it's working when {metric} by {date}.
Funded by deprioritizing: {what the team is choosing not to do}

### Bet 2 — {name}
...

## Roadmap Sequence
Q1 — {theme}: {deliverables} · success: {metric} · depends on: {...}
Q2 — ...
{foundation first, leverage next, differentiation last}

## Risks & Kill Switches
Bet 1 — Risk: {...} · Earliest signal: {...} · Kill switch: {condition + date}
Bet 2 — ...

## Assumptions
{anything synthesized rather than known, each with the risk it carries}
```

---

## Worked example

**Input:** *"write a one-year product strategy for a shared support-inbox tool aimed at
small teams"* — context: small teams (3–15 agents) currently splitting support across a
shared email account; they lose track of who's handling what; they churn when the
product feels heavier than the email account it replaced.

# Product Strategy: SharedDesk — Next 12 Months

## Vision
Small support teams resolve every customer conversation without anyone falling through
the cracks — and never feel they've traded a simple shared inbox for heavyweight
software.

## North Star Metric
**Conversations resolved per active agent per week.** It is leading (it moves long
before retention or revenue), user-centric (it measures the team getting their actual
job done), and actionable (every part of the product can move it). It carries a built-in
quality bar — "resolved," not "replied to" — so the team can't game it by churning out
messages.

## Strategic Bets

### Bet 1 — Ownership clarity
We believe making it unambiguous who owns each conversation will raise resolution rate
because the dominant failure mode for small teams is collision and drop — two agents on
one ticket, or none. We'll know it's working when conversations with no owner for >1
hour drop below 5% by end of Q2.
Funded by deprioritizing: a public-facing help-center / knowledge-base module.

### Bet 2 — Time-to-value under 10 minutes
We believe a team that is resolving real conversations within 10 minutes of signup will
retain, because our churn is concentrated in teams that never finish setup and fall back
to the email account. We'll know it's working when 60% of new teams resolve their first
conversation in their first session by end of Q3.
Funded by deprioritizing: deep per-agent customization and theming.

### Bet 3 — Stay lighter than the inbox it replaces
We believe deliberately constraining surface area — saying no to feature requests that
add weight — will protect retention, because "it got too complicated" is our second
churn reason. We'll know it's working when the share of churned teams citing
"too complex/heavy" falls below 10% by year end.
Funded by deprioritizing: an automations/rules builder (revisit next year).

## Roadmap Sequence
- **Q1 — Foundation: ownership model.** Assignment, claim/release, an unowned queue.
  Success: ownership data clean enough to measure Bet 1. Depends on: nothing — this is
  the foundation the other bets read from.
- **Q2 — Leverage: ownership clarity in the UI.** Saved views, at-a-glance "who owns
  what," stale-ownership nudges. Success: Bet 1 metric. Depends on: Q1.
- **Q3 — Leverage: onboarding to first resolution.** Guided setup, sample conversation,
  email-account import. Success: Bet 2 metric. Depends on: Q1 (a team must be able to
  own a conversation to resolve one).
- **Q4 — Differentiation: the "stays light" guarantee.** Complexity budget enforced in
  the product, a focused mobile experience. Success: Bet 3 metric. Depends on: Q2–Q3
  having proven the core loop, so differentiation builds on something working.

## Risks & Kill Switches
- **Bet 1** — Risk: ownership is a workflow problem, not a tooling gap, and teams won't
  adopt assignment. Earliest signal: <30% of conversations getting an explicit owner two
  weeks after Q2 ship. Kill switch: if owner-adoption is under 30% by mid-Q3, stop
  building on assignment and re-discover the drop problem.
- **Bet 2** — Risk: the 10-minute target is the wrong bar — teams need longer to trust
  it regardless. Earliest signal: first-session resolution flat after the Q3 onboarding
  ship. Kill switch: no movement in the metric 4 weeks post-ship → re-scope onboarding
  around trust, not speed.
- **Bet 3** — Risk: "lighter" loses deals to competitors with richer feature lists, and
  the constraint costs more growth than it saves in retention. Earliest signal: sales
  win-rate drop concentrated on feature-comparison losses. Kill switch: if win-rate
  falls two quarters running with feature gaps as the cited reason, reopen the
  automations bet.

## Assumptions
- **Assumption:** churn reasons are roughly "never finished setup" and "got too heavy" in
  that order — drawn from context, not a formal study. Risk: if the real top reason is
  price or a missing integration, Bets 2 and 3 are aimed at the wrong target. Mitigation:
  confirm with a churn-reason review before Q2 planning locks.
- **Assumption:** "small team" tops out around 15 agents. Risk: if real usage skews
  larger, the "stay light" bet conflicts with genuine scale needs.

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is a roadmap with a mission statement on top | Confusing strategy with planning | Strategy makes choices — vision, one metric, few bets, kill switches. The roadmap is one section, not the document |
| Vision is a feature list | Describing the product, not the changed world | Vision describes the user's future world; you should be able to change the feature set without changing the vision |
| North star is a revenue metric | Vanity / lagging metric | Pick the leading, user-centric behavior that means the vision is coming true; revenue is its downstream effect |
| Bets aren't falsifiable | Wishes dressed as bets | Each bet states the metric and date that would prove it wrong |
| Too many bets | No real choice was made | 3–5 bets; each names what is being deprioritized to fund it |
| Roadmap has no dependencies / differentiation first | Wishful sequencing | Foundation gates leverage gates differentiation; mark every dependency |
| Bets with no kill switch | Sunk-cost trap | Every bet has risk + earliest signal + an explicit kill condition with a date |
| Assumptions made silently | No synthesis discipline | Every synthesized judgment goes in Assumptions with the risk it carries |

---

## Quality check

- Vision describes a changed user-world, is durable 3–5 years, and is outcome-measurable
- North star is a single metric — leading, user-centric, actionable; not revenue
- 3–5 strategic bets, each falsifiable (metric + date) and each naming its opportunity cost
- Roadmap is sequenced foundation → leverage → differentiation, with explicit dependencies
- Every bet has a risk, an earliest signal, and an explicit kill switch with a date
- Every synthesized judgment is captured in Assumptions with its risk
- The whole thing fits on one page and a teammate could recite the north star from it

---

## Integration

**Standalone** — synthesizes a strategy from context, research, or a brief. Optionally:
- Fed by: `pm-discovery` (pain clusters inform the vision), `jtbd` (underserved jobs
  inform the bets), `market-research` / `competitive-brief` (validate bets against the
  landscape).
- Feeds into: `prd` (strategy sets the scope constraints for each feature),
  `roadmap-update` (the roadmap sequence becomes the living roadmap),
  `metrics-review` (the north star and bet metrics become what's reviewed).
