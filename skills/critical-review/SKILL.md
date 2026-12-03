---
name: critical-review
description: "Produces a quantified, strength-rated counter-argument with specific correction and meta-honesty for any proposal."
---

# critical-review

Turn a proposed plan, decision, or claim into a **steel-manned counter-argument** the proposer can act on: factual / assumption / context challenges, a quantified risk, a specific correction, a strength rating (STOP-SHIP / MITIGATE / NOTED / SPECULATIVE), and meta-honesty about the challenge's own weakness. The output is consumed by a human (the user, or a calling skill's human-facing report) who decides whether to stop, modify, or accept the plan.

> **Tier B — claude-sonnet.** Disciplined reasoning, not open-ended creativity.

**The job this skill exists to do well:** most "criticism" is knee-jerk objection — a list of generic risks no proposer would actually update on. This skill is opinionated about *depth*: it first reconstructs the proposal in its best form (Turing-test pass), then attacks the strongest version, quantifies the risk so the proposer can compare costs, names a specific actionable correction (not "be careful"), rates the challenge's strength so the proposer knows whether to halt, and ends with the strongest rebuttal to its own argument so the challenge stays falsifiable. If the output could have been written without knowing the specific proposal, the skill failed.

---

## When to use / when not to

**Use it** when the user explicitly invokes it ("devil's advocate", "argue against this", "push back", "talk me out of this"), when a calling skill (`decision-support`, `sentinel-debugging-matrix`, `scope-arbiter-protocol`, `nexus-dream-verification-loop`) requests a counter-perspective, or as a pre-commit gate before a high-cost / irreversible action (restore-point deletion, skill removal, production deploy, architectural switch).

**Don't use it** for: ambient "is this good?" small-talk (would make every conversation feel adversarial); decisions below the cost floor (<30 min of work, reversible, low uncertainty — wastes tokens and trains the user to bypass); pure debugging of a known error (→ `sentinel-debugging-matrix`); fact-finding where there is no actual decision pending (→ `learning-from-history`).

**Never self-activates.** Critical-review is consulted, never volunteered.

---

## Workflow

**Step 1 — Lock the brief.** Collect: proposal (required), context (stakes, reversibility, prior reasoning), caller. If proposal is missing or one-line vague → ask one batched question, then proceed. Apply the **cost floor**: if the decision is <30 min of work AND reversible AND low-uncertainty, return a one-line "below review threshold — proceed" and stop. Wasting a steel-man on tabs-vs-spaces is itself a failure mode.

**Step 2 — Pass the ideological Turing test.** Restate the proposal in the proposer's *best* terms, not a strawman. If you cannot articulate why a reasonable person would propose this, you cannot steel-man the counter. Write the restated proposal first, before any challenge.

**Step 3 — Build the three-layer challenge.** Attack the steel-manned proposal in this order: (a) **Factual** — the specific weakest claim or piece of evidence; (b) **Assumption** — the hidden premise the proposal relies on and what breaks if it's wrong; (c) **Context** — a realistic situation (not a hypothetical) where this plan fails. Each layer names a specific claim, premise, or scenario — never a generic risk.

**Step 4 — Quantify the risk.** "This could fail" is vibes. Convert to: **probability estimate × cost-if-it-happens = severity**. Estimates are explicit and bounded ("≈15% in 3 months"); cost is in real units (hours of rework, dollars, irreversibility). If you can't quantify either side, say so explicitly — false precision is worse than honest uncertainty.

**Step 5 — Specify the correction.** Not "be careful." A concrete actionable change: a line of code to add, a clause to negotiate, a guardrail to install, a precondition to verify. If there is no specific correction available, say "no concrete correction — risk must be accepted or plan abandoned" rather than fake one.

**Step 6 — Rate the strength + meta-honesty + quality check.** Pick exactly one of STOP-SHIP / MITIGATE / NOTED / SPECULATIVE per the rubric. Then write the single strongest rebuttal to your own argument — the move the proposer could make that would defuse this challenge. Run the quality check below. If any line fails, fix it before delivery. Never ship a critical review that fails its own checklist.

---

## Critical-review craft

### Steel-manning is harder than objecting

The default failure mode of "critical review" is producing a list of objections to a weak caricature of the proposal — the strawman is easier to attack, so the model drifts there. The discipline: write the **steel-manned restatement** before writing any challenge. Concretely, the restatement should pass two tests: (a) the original proposer would read it and say "yes, that's what I meant, plus a bit more articulate than I'd put it"; (b) a reader of just the restatement would not be able to tell which side of the argument the rest of the document takes.

If you can't write that restatement, you don't understand the proposal well enough to challenge it. Ask, don't bluff.

### The three layers, and why each one matters

Each layer attacks a different surface — they are not redundant:

| Layer | Surface attacked | Failure if missing |
|---|---|---|
| **Factual** | Evidence, data, citations, prior cases | Challenge can be defused by the proposer producing one citation |
| **Assumption** | Hidden premises the proposal depends on | Plan ships with a load-bearing assumption no one stress-tested |
| **Context** | Realistic scenarios where this plan meets its limit | Plan is correct in the average case but breaks in the user's actual situation |

A review with only factual challenges is brittle (one new citation defeats it). A review with only assumption challenges is abstract. Context grounds the abstraction in the user's reality. Ship all three or explicitly state which is N/A.

### Specific over generic — the deletion test

After writing a challenge, run this test: **delete the proposal from the document. Could the challenge be pasted into a critical review of a completely different proposal?** If yes, it's generic — rewrite or cut. Real critical review names the line number, the specific assumption, the actual scenario.

Bad: "MongoDB has consistency issues — be careful."
Good: "Your trading journal does single-row updates after order fills. MongoDB's default write concern is `w:1` to the primary only — a primary failure between ack and replication loses the journal entry for that fill. Postgres synchronous replication blocks the ack until the standby has the WAL record. The specific correction: if you switch, set `writeConcern: {w: 'majority', j: true}` on every journal write and budget the latency hit (~3-5ms per write at your replica geography)."

### Quantification — without it, severity is unknowable

The probability × cost frame is not a research paper — it is a forcing function. Even rough numbers ("≈20% in the next quarter, ≈1 week of rework if it happens, severity = ~2 engineer-days expected") let the proposer compare this challenge to other risks they already accepted. Without numbers, every critical review reads as equally important, which makes critical review unactionable.

When you genuinely don't know the probability, say so: "probability unknown — flag as SPECULATIVE, not MITIGATE." Honest unknowns are better than false numbers.

### Strength rating — the rubric

The four tiers map to a specific action the proposer must take:

| Tier | Meaning | Required action |
|---|---|---|
| **STOP-SHIP** | The challenge is strong enough that proceeding as planned is a *likely* (>50%) failure. | Revisit the decision before any further work. |
| **MITIGATE** | The challenge is real and likely (≈20–50%) but addressable with named changes. | Apply the specific correction, then proceed. |
| **NOTED** | The challenge is valid but the plan accepts the risk for clear reasons (cost of mitigation > cost of risk). | Proceed; document the accepted risk so future-you knows it was deliberate. |
| **SPECULATIVE** | The challenge exists in principle but evidence is thin. | Flag for monitoring; no action required now. |

Inflation (rating everything MITIGATE because it feels safe) is itself a failure — the proposer learns to discount the rating. Be willing to rate NOTED or SPECULATIVE when warranted.

### Meta-honesty — the falsifiability gate

A critical review with no acknowledged weakness is unfalsifiable, which means it's not really a review — it's a wall. The final section names the strongest rebuttal *to your own argument*: the single move the proposer could make that would defuse this challenge. This does two things — it makes the challenge falsifiable (here's what would change my mind), and it gives the proposer a head start on the response.

---

## Output format

Always deliver all 7 sections, in this order. Never deliver an outline in place of the full package.

```
━━━ CRITICAL REVIEW ━━━

### 1. PROPOSAL RESTATED (steel-manned)
[what's being proposed, in its strongest form — passes the ideological Turing test]

### 2. CHALLENGE
Factual:
  [specific weak claim, evidence, or citation — and why it's weak]
Assumption:
  [hidden premise and what breaks if it's wrong]
Context:
  [realistic scenario, not hypothetical, where this plan fails]

### 3. QUANTIFIED RISK
Probability: [estimate, with time window]
Cost-if-it-happens: [real units — hours, dollars, irreversibility]
Severity: [probability × cost in plain terms]

### 4. SPECIFIC CORRECTION
[actionable change — line of code, clause, guardrail, precondition — or "no concrete correction available; accept or abandon"]

### 5. STRENGTH
[exactly one: STOP-SHIP / MITIGATE / NOTED / SPECULATIVE]
[one sentence: required action for the proposer]

### 6. META-HONESTY
Strongest rebuttal to my own argument:
  [the single move the proposer could make that would defuse this challenge]

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Worked example

**Input:** *"devil's advocate — should we switch our trading journal from Postgres to MongoDB before the next sprint"* — caller: user; context: small team, journal currently 4M rows growing ~100k/day, supports order-fill auditing and PnL reconstruction; the proposer cites MongoDB's flexible schema for evolving fill metadata.

### 1. PROPOSAL RESTATED (steel-manned)

Switch the trading journal from Postgres to MongoDB in the next sprint. The case: fill metadata is evolving fast (new venues, new instruments, new tags) and migrating Postgres schemas under a write-heavy table is operationally painful and slows iteration. MongoDB's per-document flexibility lets each fill carry whatever metadata it needs without ALTER TABLE or backfills, and the team already has Mongo experience from another service, so onboarding cost is low. The journal is an append-mostly, read-by-key store, which plays to Mongo's strengths and avoids the relational features the team is not using.

### 2. CHALLENGE

**Factual:** The "schema migrations are painful" claim is true in general but weak here specifically. Postgres has supported `ALTER TABLE ADD COLUMN ... DEFAULT NULL` as an instant metadata-only operation since v11, and a `jsonb` column already covers the evolving-metadata use case without schema churn. The proposal does not name a migration that was actually painful — the pain is hypothetical, the cost of switching engines is concrete.

**Assumption:** The proposal assumes "append-mostly + read-by-key" describes the workload. Audit-trail and PnL reconstruction are not just key-lookups — they are range scans over time windows, joined against orders and positions. If those joins currently happen in Postgres and would have to be re-implemented application-side after the switch, the engine change leaks complexity into every reader of the journal. What breaks if the assumption is wrong: every analytics query, every reconciliation job, every regulator request.

**Context:** Realistic failure scenario — a fill is acked to the OMS at T+0, the primary fails at T+50ms, the standby promotes at T+1.2s. With Postgres synchronous replication the OMS would have blocked the ack until the WAL hit the standby. With default MongoDB `writeConcern: {w:1}` the journal entry for that fill is on the failed primary's disk only and is not on the new primary. PnL reconstruction is now wrong for that fill, and you find out at end-of-day reconciliation, not at the time of the failure.

### 3. QUANTIFIED RISK

Probability: a primary failover in the next 12 months at a small-team Mongo deployment ≈ 30–60% (replica-set failovers are routine; planned upgrades alone produce one). Probability *during* an acked-but-unreplicated write window ≈ ~1% of failovers if writes are uniform — but trading fill traffic is bursty, which raises the conditional probability around market events.
Cost-if-it-happens: 1 lost fill journal entry = ~4–16 hours of reconciliation labor + a regulator-visible audit gap. If it happens during an actual market event, the cost is qualitatively higher (real-money PnL impact, potential regulatory exposure).
Severity: expected ~1–3 lost entries per year at default write concern; severity dominated by the regulator-visible tail, not the labor cost.

### 4. SPECIFIC CORRECTION

Two correction paths, in order of preference:
1. **Don't switch.** Add a `jsonb metadata` column to the existing Postgres journal table for the evolving fields. This eliminates the schema-migration pain that motivated the proposal at near-zero cost — one DDL, no engine change, no rewriter for analytics queries.
2. **If you switch anyway**, set `writeConcern: {w: 'majority', j: true}` on every journal write (close the durability gap from the Context challenge), budget the ~3–5ms latency hit per write at your replica geography, and rewrite the analytics queries that currently rely on Postgres joins *before* cutover — not after. Cutover plan must include a 2-week dual-write period and a reconciliation script comparing PG vs Mongo journal counts daily.

### 5. STRENGTH

**STOP-SHIP** — proceeding with the switch as proposed (next sprint, no durability tuning, no analytics rewrite) is a likely failure. The cheaper alternative (jsonb column) addresses the actual stated motivation. The proposer should revisit the decision before any switch work begins.

### 6. META-HONESTY

Strongest rebuttal to my own argument: if the proposer can produce two pieces of evidence — (a) a concrete recent Postgres migration that took >2 engineer-weeks despite the v11 metadata-only ALTERs, and (b) confirmation that the analytics path does *not* rely on relational joins (it's truly key-and-time-range only) — then the schema-flexibility case strengthens and the assumption challenge weakens. The durability challenge still stands, but it downgrades from STOP-SHIP to MITIGATE because the named correction (`w:majority, j:true` + dual-write + reconciliation) is achievable inside one sprint. The decision then becomes "is the iteration speed worth the operational complexity?" rather than "should we switch at all?"

### 7. QUALITY CHECK
- Proposal restated in its strongest form, would pass the proposer's Turing test ✅
- All three challenge layers present (Factual + Assumption + Context) ✅
- Each challenge names a specific claim, premise, or scenario — not generic ✅
- Risk quantified with probability, cost-if-it-happens, and severity ✅
- Specific correction is actionable (jsonb column / write-concern + dual-write) ✅
- Strength tier picked from the four-tier rubric with required action ✅
- Meta-honesty names what would defuse the challenge ✅
- Above the cost floor (engine switch is high-cost and partly irreversible) ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the section headers | Step 6 forbids shipping an outline — always produce all 7 sections fully written |
| Adversarial by default | Skill self-dispatches on every "is this good?" query | Hardcoded rule: NEVER self-activate on ambient queries. Only on explicit invocation or named caller |
| Strawman challenges (attacks a weak version of the proposal) | Skipped Step 2; proposal not steel-manned first | Step 2 mandates a restatement that passes the proposer's Turing test BEFORE any challenge is written |
| Performative contrarianism ("have you considered…" with no substance) | Generic objections that would fit any proposal | Apply the deletion test — if the challenge survives deleting the proposal, it's generic; rewrite or cut |
| Three paragraphs of objections, no strength rating | Step 5 skipped or rating diluted into all-MITIGATE | Strength is exactly one of STOP-SHIP / MITIGATE / NOTED / SPECULATIVE per the rubric — pick honestly, don't inflate |
| Challenge with no meta-honesty (unfalsifiable wall) | Step 6 skipped because acknowledging weakness feels like losing | Step 6 is non-skippable — name the single strongest rebuttal to your own argument |
| Applied to decisions too small for it (500 tokens steel-manning tab-vs-spaces) | No cost floor enforced | Step 1 applies the cost floor — below-threshold decisions get a one-line "below review threshold — proceed" |
| Risk stated as vibes ("this could fail") | No quantification | Step 4 mandates probability × cost = severity, with explicit bounds; honest "unknown" beats false precision |
| Specific correction missing ("be careful") | Step 5 skipped or generic warning instead | Step 5 mandates an actionable correction — or explicit "no concrete correction; accept or abandon" |

---

## Quality check

Run before delivery — if any line fails, fix it.

- **Steel-manned restatement** passes the proposer's ideological Turing test (would they read it and say "yes, that's what I meant")
- **All three challenge layers present** — Factual, Assumption, Context — each naming a specific claim/premise/scenario, not a generic risk
- **Deletion test passed** — no challenge could be pasted into a critical review of a different proposal
- **Risk quantified** — probability (with time window), cost-if-it-happens (real units), severity stated; "unknown" stated explicitly if applicable
- **Specific correction** is actionable (a line of code, a clause, a guardrail, a precondition) — or explicitly "no concrete correction; accept or abandon"
- **Strength** rated exactly once from {STOP-SHIP, MITIGATE, NOTED, SPECULATIVE} per the rubric, with the required action stated
- **Meta-honesty** names the single strongest rebuttal to the challenge itself
- **Cost floor** verified — the decision is above the >30-min / irreversible / high-uncertainty threshold (or the skill no-opped at Step 1)

---

## Integration

**ADVISOR-ONLY — does not self-dispatch.** Standalone Output skill; produces a complete review without requiring a chain.

**Called by (consulted, not auto-invoked):**
- `decision-support` Step 5 — when an apparent best choice has unusually low resistance
- `sentinel-debugging-matrix` — before accepting a fix as "root cause resolved"
- `scope-arbiter-protocol` — when EXPANSION mode produces enthusiastic recommendations
- `nexus-dream-verification-loop` — when a health report looks "too clean"
- User via explicit trigger phrases ("devil's advocate", "argue against this", "talk me out of this", etc.)

**Post-completion brief** (for callers): `critical-review invoked by [caller]. Strength: [STOP-SHIP/MITIGATE/NOTED/SPECULATIVE]. Required action: [stop / mitigate with correction / note and proceed / monitor].`

**Never self-activates** on ambient queries like "is this good?" — that would make the ecosystem feel adversarial. Critical review is a consulted advisor, not a volunteered one.
