---
name: market-research
description: "one-page market brief: TAM/SAM/SOM, competitors, ICP, white-space, go/no-go"
---

# market-research

Turn a one-line product idea into a **complete one-page market brief**: a bottom-up market size with the actual arithmetic shown, a competitive landscape clustered into direct / indirect / substitute, a behavioral ICP definition, a named white-space opportunity, and a go/no-go recommendation tied to evidence. Standalone — it does not need a discovery or strategy skill upstream to produce a full brief, though it composes with them.

> **Tier B — claude-sonnet.** Analytical synthesis from public sources. No financial-instrument or security reasoning.

> **Runtime-agnostic** — output is a portable MARKET_BRIEF usable with any LLM including a local model (Ollama/LM-Studio); no paid dependency.

**The job this skill exists to do well:** most market research is thin because it hides the lack of real thinking behind big unfalsifiable numbers ("a $40B market, we just need 1%"), demographic ICPs that describe no actual buyer, and competitor lists that are really just logos. This skill is opinionated about *falsifiability and decision-relevance* — every market number is built from a buyer count you can argue with, every competitor entry names a real weakness you could exploit, the ICP is defined by a trigger event and buying behavior, and the brief ends by answering one question: *should we pursue this, and what's the evidence?* If the brief could have been written without the specific idea, it failed.

---

## When to use / when not to

**Use it** whenever someone needs to understand a market before committing to it — sizing a TAM/SAM/SOM, breaking down competitors, defining the ideal customer, finding white space, or making an enter/skip call. Triggers casually too: "how big is this market", "who are we up against", "is there room here".

**Don't use it** for: writing the product spec once the market is validated (→ `write-spec` / PRD skill), pure go-to-market messaging and channel planning (→ marketing skills), user-interview synthesis from raw transcripts (→ `synthesize-research`), or financial modeling of the business itself (→ finance bundle). This skill informs those; it doesn't replace them.

---

## Workflow

**Step 1 — Lock the brief.** Collect: product/idea, target segment, business model, geography, and the decision the research must inform. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing segment or geography — pick the most likely one, label it explicitly as an assumption in the BRIEF, and move on. A brief built on a stated assumption is useful; a brief that waited is not.

**Step 2 — Size the market bottom-up.** Identify the unit buyer, count how many exist, multiply by realistic ARPU. Build TAM → SAM → SOM as three nested, defensible numbers. Show every input so a skeptic can attack a specific number, not the whole thing.

**Step 3 — Map the competitive landscape.** List the real competitors, profile each on the same dimensions, then cluster into direct / indirect / substitute. The substitutes column is mandatory — it's usually where the real competition hides.

**Step 4 — Profile the ICP.** Define the ideal customer by behavior, not demographics: the trigger event, the buying process, the decision-maker. The test: could you tell, watching a company for a week, whether it's in the ICP?

**Step 5 — Find the white space.** Cross the competitor weaknesses against the underserved segments. Name one specific gap — and tie it to a concrete product bet, or it's just an observation.

**Step 6 — Write the recommendation.** Answer the decision at stake: pursue / pursue-with-conditions / skip. Cite the evidence from the sections above. A brief with no recommendation is research for its own sake.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a brief that fails its own checklist.

---

## Market-sizing craft

### Bottom-up only — and why

Top-down sizing ("the market is $40B, we'll take 1%") is unfalsifiable: there is no input a critic can attack, and "1%" is a wish, not a plan. Bottom-up sizing forces you to name a buyer and a price, both of which can be wrong in *specific, correctable* ways. That's the point — a number you can be wrong about is a number you can improve.

The formula is always:

```
Market size = (number of potential buyers) × (annual revenue per buyer)
```

Build three nested numbers, each narrowing the buyer count with a stated reason:

| Layer | Definition | How to narrow |
|---|---|---|
| **TAM** — Total Addressable | Every entity that could *theoretically* buy if you had unlimited reach | Count the full universe of the buyer type |
| **SAM** — Serviceable Addressable | The slice you can actually reach and serve with your model, product, and geography | Filter TAM by geography, segment, business-model fit |
| **SOM** — Serviceable Obtainable | What you can realistically capture in ~3 years given competition and go-to-market | Apply a defensible capture rate to SAM, justified by channel and competitive reality |

Show the arithmetic inline for each layer. "SAM = 70,000 US startups × $6,000 ARPU = $420M" is auditable; "$420M SAM" is not.

### Pick the right buyer unit

The buyer is not always the obvious one. For SaaS sold per-seat, the unit might be *seats*, not companies — so the count is (companies × avg seats). For a marketplace, you may need to size both sides. State the unit explicitly; a sizing error here cascades through everything.

### ARPU honesty

Use a price you can defend: a competitor's published price, a plausible per-seat figure for the segment, or a stated pricing hypothesis. If pricing is unknown, give a range (low/expected/high) and size against the expected case — never quietly pick the flattering number.

### Flag the soft spots

Every bottom-up estimate rests on 2–3 load-bearing assumptions. Name them. "This assumes ~20% of startups in scope actually pursue SOC 2 in a given year" tells the reader exactly where to push back — and that honesty is what makes the rest of the number credible.

---

## Competitive-landscape craft

### Profile every competitor on the same dimensions

Inconsistent profiles ("Competitor A: well-funded. Competitor B: has a nice UI.") can't be compared. Lock the dimensions and fill all of them for each player:

- **Positioning** — the one sentence they'd use to describe themselves
- **ICP** — who they actually sell to (often narrower than they claim)
- **Pricing model** — structure and rough price point
- **Key differentiator** — the real reason a customer picks them
- **Known weakness** — the specific, exploitable gap (not "could be cheaper" — something concrete)
- **Stage / scale** — funding stage, headcount, or market traction

The *known weakness* column is the one that earns the section. A competitor breakdown with no weaknesses is a logo collage.

### Cluster into three buckets — and never skip substitutes

| Cluster | Definition | Why it matters |
|---|---|---|
| **Direct** | Same job, same segment, similar approach | The obvious fight — but rarely where you're actually losing deals |
| **Indirect** | Same job, different approach or different segment | They solve the customer's problem a different way; they can pivot toward you |
| **Substitutes** | Different job, but overlapping users — spreadsheets, manual process, "do nothing", an internal hire | Usually the *real* competition. Most new products lose to "the customer just kept using a spreadsheet," not to a funded rival. |

If the substitutes bucket is empty, you haven't looked hard enough. "Status quo" is always a competitor.

### Build the positioning map

Pick the two axes that actually matter for buyer choice in this category (e.g. *price* vs. *depth*, or *self-serve* vs. *enterprise*). Place each competitor. The empty quadrant is a candidate for white space — but only a candidate; an empty quadrant can also be empty because nobody wants to be there. Validate in Step 5.

---

## ICP craft

### Behavioral, not demographic — and why

"Mid-size US tech companies, 50–500 employees" describes a census category, not a customer. It tells a salesperson nothing about *who to call this week* and tells the product team nothing about *what to build*. A real ICP is defined by behavior and circumstance:

- **Trigger event** — the specific thing that makes them start looking *now*. (Raised a Series A → enterprise prospects demand SOC 2.) This is the single most important field; without it you can't time outreach or message it.
- **Firmographics** — size, industry, structure — but only as a *filter*, not the definition
- **Team structure** — who owns this problem internally; is there even a person?
- **Technical sophistication** — can they self-serve, or do they need hand-holding?
- **Buying process** — budget cycle, procurement friction, who signs
- **Decision-maker** — the title that actually says yes, and who else is in the room

### The one-week test

A good ICP passes this: if you watched a company for a week, could you tell whether it's in the ICP? "Has 200 employees" — you couldn't tell, and it wouldn't matter. "Just signed its first enterprise customer and got a security questionnaire" — you could tell, and it's the whole ballgame. Write ICPs that pass the test.

---

## White-space and recommendation craft

### White space must be actionable

White space is the intersection of *where competitors are weak* and *which segments are underserved*. But an observation isn't an opportunity. "No one serves early-stage startups well" is an observation. "No one serves early-stage startups well **because** existing tools price for enterprise and require a compliance hire — so a self-serve, sub-$500/mo product wins them" is an opportunity, because it names the bet. Every white-space claim links to a specific, buildable product move.

### The recommendation closes the loop

The brief exists to inform a decision. End with one of three verdicts, each backed by the evidence above:

- **Pursue** — the market is big enough, a real white space exists, and the ICP is reachable. Name the wedge.
- **Pursue with conditions** — promising but contingent. State the conditions and what would need to be true.
- **Skip** — the market is too small, too crowded with strong incumbents, or the white space is empty for a reason. Say why plainly.

A brief without a verdict made the reader do the actual work.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full brief.

```
## MARKET BRIEF — [product/idea]

### 1. BRIEF
Product/idea · Segment · Business model · Geography · Decision at stake · Stated assumptions

### 2. MARKET SIZE (bottom-up)
TAM: [buyer count] × [ARPU] = [$] — [reasoning]
SAM: [narrowed count] × [ARPU] = [$] — [filter reasoning]
SOM: [SAM] × [capture rate] = [$] — [capture justification]
Load-bearing assumptions: [the 2-3 numbers most likely to be wrong]

### 3. COMPETITIVE LANDSCAPE
Direct: [profiled competitors]
Indirect: [profiled competitors]
Substitutes: [the status-quo alternatives]
Positioning map: [two axes + placement + the empty quadrant]

### 4. ICP
Trigger event · Firmographic filter · Team structure · Technical sophistication · Buying process · Decision-maker
One-week test: [can you tell from behavior? — yes/no + why]

### 5. WHITE SPACE
The gap · Why it exists · The product bet it implies

### 6. RECOMMENDATION
Verdict: Pursue / Pursue with conditions / Skip
Evidence: [tied to sections 2-5]
The wedge (if pursue): [the specific entry point]

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"run market-research on an AI tool that auto-drafts SOC 2 evidence for early-stage startups"* — segment: early-stage (seed–Series A) startups; business model: SaaS; geography: US; decision at stake: should we pursue this.

### 1. BRIEF
Product/idea: an AI tool that auto-drafts SOC 2 audit evidence (policies, control narratives, evidence collection) for early-stage startups · Segment: US seed-to-Series-A startups, ~10–80 employees · Business model: SaaS, self-serve + low-touch · Geography: US · Decision at stake: should we build and enter this market
**Stated assumptions:** (1) US-only for v1; (2) the buyer is the company, billed as an annual subscription, not per-seat; (3) "early-stage" = seed through Series A, the band where SOC 2 first becomes a sales blocker.

### 2. MARKET SIZE (bottom-up)
**Unit buyer:** one startup, one annual subscription.

**TAM** — every US startup that could theoretically buy a SOC 2 tool. There are roughly **90,000** active US venture- or angel-backed startups across all stages. At a plausible **$6,000/yr** ARPU for a compliance automation subscription: `90,000 × $6,000 = $540M TAM`.

**SAM** — narrow to our actual reachable, fitting market: seed-to-Series-A startups in software/B2B verticals where SOC 2 is a real sales requirement. That's roughly **35%** of the universe by stage and vertical fit → ~**31,500** companies. `31,500 × $6,000 = $189M SAM`.

**SOM** — realistic 3-year capture. The space already has incumbents (see §3), and self-serve compliance has meaningful onboarding friction. A defensible 3-year capture of SAM via content-led self-serve plus partner channels (audit firms, YC-style accelerators) is **~6%** → ~1,900 customers. `1,900 × $6,000 = $11.4M SOM` (ARR at year 3).

**Load-bearing assumptions (where to push back):** (1) the 35% SAM filter — if SOC 2 urgency is narrower than assumed, SAM shrinks fast; (2) $6,000 ARPU — incumbents range $2k–$25k, so this is mid-range and contestable; (3) 6% capture — depends entirely on whether content/partner channels actually convert against funded incumbents.

### 3. COMPETITIVE LANDSCAPE

**Direct** (same job — SOC 2 automation — same segment):
- **Vanta** — *Positioning:* "automated security and compliance." *ICP:* startups through mid-market, broadened upmarket. *Pricing:* ~$8k–$25k/yr, opaque, sales-led. *Differentiator:* category leader, deep integrations, auditor network. *Known weakness:* priced and packaged for funded companies — sticker shock and a sales call are real friction for a 15-person seed startup; setup still assumes someone owns compliance. *Stage:* late-stage, well-funded.
- **Drata** — *Positioning:* "compliance on autopilot." *ICP:* startup to enterprise. *Pricing:* ~$7.5k–$20k/yr, sales-led. *Differentiator:* strong continuous-monitoring UX. *Known weakness:* same as Vanta — built for the buyer who already has budget and a security owner; the *evidence-drafting* itself is still manual templating. *Stage:* late-stage, well-funded.

**Indirect** (same job, different approach):
- **Secureframe / Thoropass / Sprinto** — same automation job, jockeying on price and service level; Sprinto in particular pushes a lower-cost angle. *Known weakness collectively:* they compete on monitoring and integrations, not on *writing the evidence* — the policy/narrative drafting is still the customer's burden or a paid add-on service.
- **Compliance consultants / vCISO firms** — solve the same job via human services. *Weakness:* $15k–$50k engagements, slow, not a fit for a cash-strapped seed startup.

**Substitutes** (different job, overlapping users — the real competition):
- **Notion/Google Docs + free policy templates** — the actual status quo for most seed startups: a founder copies open-source SOC 2 templates and fills them in by hand the week a customer asks. Free, terrible, and *extremely* common.
- **"Do nothing yet"** — many early startups simply tell prospects "SOC 2 is in progress" and stall. The trigger event (below) is what ends this.
- **A junior compliance/ops hire** — some Series A companies just assign it to a person.

**Positioning map** — axes: *price/commitment* (low ↔ high) × *evidence actually drafted for you* (you write it ↔ tool writes it). Vanta/Drata/Secureframe cluster in **high-commitment / you-still-write-it**. Templates sit in **low-commitment / you-write-it**. Consultants are **high-commitment / they-write-it**. The **low-commitment / tool-writes-it** quadrant is empty — that's the white-space candidate.

### 4. ICP
- **Trigger event:** the startup just signed (or is about to sign) its first enterprise or mid-market customer and received a security questionnaire or an explicit "we need your SOC 2 report" — compliance flips from someday to blocker overnight. This is the single sharpest signal.
- **Firmographic filter:** US, B2B software, ~10–80 employees, seed to Series A, no dedicated security or compliance hire yet.
- **Team structure:** no compliance owner — the work lands on a technical co-founder, the first ops hire, or a head of eng who does not want it.
- **Technical sophistication:** high on product/eng, low on audit process — they can wire up integrations but don't know what a "control narrative" is.
- **Buying process:** founder or eng lead can approve a sub-$500/mo tool on a credit card without procurement; multi-thousand-dollar annual contracts trigger a real budget conversation.
- **Decision-maker:** technical co-founder or first ops/eng lead; the CEO rubber-stamps anything that unblocks revenue.
- **One-week test:** *Yes* — watch the company for a week and you'd see the inbound security questionnaire, the Slack scramble, and no one who owns it. That's the ICP, unambiguously.

### 5. WHITE SPACE
**The gap:** the **low-commitment / tool-actually-drafts-the-evidence** quadrant is empty. Incumbents automate *monitoring and integration* but still leave the customer to write policies and control narratives, and they price and sell for companies that already have budget and a compliance owner.

**Why it exists:** incumbents grew upmarket chasing larger ACVs; the seed-stage segment is low-ACV and high-support, so it was rational for them to under-serve it. That's a durable structural gap, not an oversight — which makes it defensible to enter.

**The product bet it implies:** a self-serve, sub-$500/mo tool whose core feature is *AI that drafts the actual SOC 2 evidence* — policies, control narratives, gap analysis — from a short intake, not just a monitoring dashboard. Wedge on the drafting pain the incumbents ignore, land at the trigger event, expand into monitoring later.

### 6. RECOMMENDATION
**Verdict: Pursue with conditions.**

**Evidence:** SAM is real but modest ($189M) and SOM is small ($11.4M ARR at 3 years) — this is a venture-credible wedge, not a standalone billion-dollar market, so it must have an expansion path. The white space is genuine and structurally defensible (§5): incumbents won't easily reach down without cannibalizing their ACV. The ICP has an exceptionally sharp, timeable trigger event (§4), which makes content- and partner-led acquisition viable against better-funded rivals.

**Conditions:** (1) the AI evidence-drafting must be *materially* better than free templates — "slightly nicer templates" loses to the substitute; (2) there must be a credible expansion path (additional frameworks — ISO 27001, HIPAA — and an upmarket motion) or the $11.4M ceiling kills it; (3) validate the $6,000 ARPU assumption against real willingness-to-pay before committing — at sub-$500/mo the unit economics are tight and ARPU is the most fragile input in §2.

**The wedge:** self-serve AI SOC 2 evidence drafting for seed/Series-A startups, sold at the moment a security questionnaire lands, priced low enough to go on a founder's credit card.

### 7. QUALITY CHECK
- All seven sections present and fully written ✅
- Market size is bottom-up with arithmetic shown at every layer ✅
- Load-bearing assumptions named explicitly ✅
- Every competitor profiled on all six dimensions, each with a concrete weakness ✅
- Substitutes bucket filled (templates, do-nothing, junior hire) ✅
- ICP defined by trigger event + behavior, passes the one-week test ✅
- White space linked to a specific product bet ✅
- Recommendation gives a verdict with evidence tied to sections 2–5 ✅
- Brief is specific to SOC 2 / early-stage startups — could not have been written for a generic idea ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full brief | Skill stopped at the structural pass | Step 7 forbids shipping an outline — always produce all seven sections fully written |
| Brief could have been written without the specific idea | Generic filler instead of input-specific analysis | Every number, competitor, and ICP field must be specific to *this* product; the one-week test and named weaknesses force it |
| Top-down market sizing ("X% of a $Y billion market") | Lazy research; an unfalsifiable number hides the lack of thinking | Always bottom-up: count potential buyers × ARPU, show the arithmetic so a critic can attack a specific input |
| ICP is just a demographic | Shallow profiling | ICP must lead with the trigger event and buying behavior; "50–500 employees" describes a census category, not a customer |
| Missing indirect competitors and substitutes | Tunnel vision on funded rivals | The substitutes bucket is mandatory — spreadsheets, manual process, and "do nothing" are usually the real competition |
| Competitor list is a logo collage | No weakness column, inconsistent dimensions | Profile every competitor on the same six dimensions; the *known weakness* is what makes the section useful |
| White space is an observation, not an opportunity | Stopped at "no one serves X" | Every white-space claim must name *why* the gap exists and the specific product bet it implies |
| No recommendation at the end | Research treated as the deliverable | The brief exists to inform a decision — always end with Pursue / Pursue-with-conditions / Skip plus evidence |
| Stalled waiting for a missing segment or geography | Treated assumptions as blockers | Pick the most likely value, label it in the BRIEF as a stated assumption, proceed |

---

## Quality check

- All seven sections present and fully written — no section reduced to a heading
- Market size is bottom-up; the buyer count × ARPU arithmetic is shown for TAM, SAM, and SOM
- The 2–3 load-bearing assumptions behind the sizing are named explicitly
- Every competitor is profiled on all six dimensions, and each has a concrete, exploitable weakness
- The substitutes cluster is non-empty (status quo is always a competitor)
- The ICP leads with a trigger event and passes the one-week behavioral test
- White space names why the gap exists and the specific product bet it implies
- The recommendation gives a clear verdict with evidence tied back to sections 2–5
- The brief is unmistakably about *this* idea — swap in another product and the analysis would not survive

---

## Integration

**Standalone** — produces a complete market brief alone. Optionally:
- Fed by a discovery skill (pain clusters can point to which market to size) or a strategy skill (the brief validates or kills a strategic bet) — use their output as input to Step 1, but the skill does not require them.
- Feeds into: the PRD / `write-spec` skill (market context informs scope and non-goals), go-to-market and CRO skills (the positioning map and ICP inform messaging and channel choice), and pricing work (the ARPU assumption and competitive pricing are the starting point).
