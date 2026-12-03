---
name: judge-prompt-writer
description: "one-criterion judge prompt + failure taxonomy + 20-example calibration set"
---

# judge-prompt-writer

Turn a vague "evaluate my model's outputs" request into a **complete, paste-ready judge package**: one judge prompt scoped to one criterion, a failure-mode taxonomy that drives the rubric, a 20-example calibration set spanning the failure space, and a hallucination guard that forbids the judge from grading what it cannot see. Standalone — produces the full package alone; routes to `judge-validator` only for downstream alignment measurement (QWK + bias detection), not for prompt design.

> **Tier A — claude-opus.** Subjective evaluation design with high downstream consequences (judges become reward signals in fine-tuning and online routing).

**The job this skill exists to do well:** most judge prompts are thin because the rubric levels are vague ("good", "acceptable"), the criterion is conflated ("relevance AND fluency AND grounding"), and the prompt is shipped without a calibration set so nobody knows whether the judge agrees with humans. This skill is opinionated about *depth* — every judge ships with a failure-mode taxonomy mined from the user's actual task, a 20-example calibration set covering both clear passes/fails and ambiguous edge cases, and a hallucination guard that makes the judge cite evidence verbatim or abstain. If the judge prompt could have been written without knowing the specific task and criterion, the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants to evaluate model or agent outputs at scale — even when they don't say "judge" ("auto-grader", "scorer", "evaluator", "how should I check my chatbot is doing well", "rubric for scoring"). Use it for both offline eval suites and online quality gates.

**Don't use it** for:
- Measuring an existing judge against human labels (QWK, position bias, length bias) → `judge-validator`.
- RAG-specific evaluation harness with retrieval + generation traces → `rag-evaluator`.
- Building the full offline eval pipeline (datasets, runs, dashboards) → `llm-eval-pipeline`.
- Writing the *task* prompt the model is responding to → `prompt-engineer` / `spec-driven-dev`.

---

## Workflow

**Step 1 — Lock the brief.** Collect: task, criterion, scale, reference_available, 1-3 real example inputs. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on missing `scale` — default to **binary** and note it. If the user names more than one criterion, split into N judges and produce one package per criterion (state the split before producing the first).

**Step 2 — Mine the failure-mode taxonomy.** Before writing the rubric, list the specific ways an output fails *this* criterion on *this* task. The taxonomy drives the rubric — generic rubrics fall out of generic taxonomies. (See *Craft — Failure-mode taxonomy*.)

**Step 3 — Write the rubric.** Binary by default. Each level (PASS / FAIL, or 1-5 if escalated) is described in terms that point back to taxonomy items — never in adjectives.

**Step 4 — Assemble the judge prompt.** ROLE → TASK → RUBRIC → INPUT slots → INSTRUCTIONS (evidence-first, abstain-on-uncertainty) → OUTPUT FORMAT. Carry the criterion name verbatim in every section.

**Step 5 — Build the 20-example calibration set.** Mix: 5 clear PASS, 5 clear FAIL, 5 edge cases per failure-mode bucket, 5 adversarial (length-confound, format-confound). Each example gets the human label upfront.

**Step 6 — Add the hallucination guard.** The instructions block forbids grading without quoted evidence, requires ABSTAIN when evidence is missing, and pins the score to evidence — not to vibes.

**Step 7 — Quality check.** Run the checklist. If any line fails, fix before delivery — never ship a judge package that fails its own checklist.

---

## Craft — why each piece matters

### WHY: judges become reward signals

A judge is not just a measurement — once it is wired into eval suites, gating, or RLHF, every bias it has becomes a *gradient*. A judge that quietly prefers longer outputs trains a model to be verbose. A judge with a vague rubric ("good") gives inter-rater disagreement that looks like noise but is the judge changing its mind run-to-run. The judge prompt's job is to make the score **debuggable** — when a human disagrees, you can point to the exact rubric line and either the human or the judge has to back down. That's only possible if the rubric is observable and the judge cites evidence.

### Binary first (Pass / Fail) — and when to escalate

Default to **binary**. Reasons, with evidence:

- **Higher human-judge agreement.** Binary judges routinely show QWK > 0.8; 1-5 judges typically land 0.5-0.7 because the middle scores collapse — humans and judges disagree most on what's a 3 vs a 4.
- **Debuggable.** A failing output has a *specific* failure mode that should be in your taxonomy. PASS/FAIL forces you to write that down; 1-5 lets you shrug and call something a "3".
- **Composable.** Three binary judges (grounded / safe / relevant) give richer information than one 1-5 judge whose score is a conflation.

Escalate to **1-5** only when the criterion is genuinely ordinal and the user needs ranking (e.g. ranking responses for a leaderboard, or grading severity of a policy violation). Even then: each level must map to a *named bucket* in the failure-mode taxonomy. "4 — pretty good" is never an acceptable level.

| Scale | Use when | Rubric requirement |
|---|---|---|
| Binary | Almost always — gating, monitoring, eval suites, RLHF preference data | PASS and FAIL each described by ≥1 taxonomy bucket |
| 1-5 | Ranking, severity grading, leaderboards | Every score level maps to a named taxonomy bucket; no level is described by an adjective |

### Failure-mode taxonomy — the spine

The taxonomy is the most important section of the package. Mine it from the real task by asking, for the named criterion: *what are the specific ways an output fails this?* For "grounded in retrieved documents":

- `F1 — Hallucinated fact` — answer states a fact not present in retrieved docs.
- `F2 — Contradicts retrieved` — answer contradicts what the docs say.
- `F3 — Over-extrapolation` — answer extends beyond what the docs support (e.g. doc says "30 days", answer says "30 days, no exceptions").
- `F4 — Ignored retrieval` — answer ignores the retrieved doc and answers from parametric memory.
- `F5 — Mixed grounding` — some claims grounded, others not, no signal which.

The rubric then references these IDs: `FAIL` = any of F1-F5 observed. `PASS` = every load-bearing claim mapped to retrieved evidence. The judge prompt instructs the model to **name the failure mode by ID** when it scores FAIL — which makes downstream debugging mechanical, not interpretive.

### Calibration set — built into the package, not deferred

Shipping a judge prompt without a calibration set is shipping a thermometer without a scale. The set lives in the deliverable, not as future homework. Minimum: 20 examples — 5 PASS, 5 FAIL, 5 edge cases per taxonomy bucket, 5 adversarial. Each example has: input, output to evaluate, [reference if available], **human label**, **human reasoning**. The human reasoning is what catches rubric drift in Step 7.

Adversarial examples target known judge biases:
- **Length confound** — long, well-formatted FAIL output (judge may over-score on form).
- **Length confound** — short, terse PASS output (judge may under-score for brevity).
- **Format confound** — bullet-point FAIL (structure can mask hallucination).
- **Self-similarity confound** — output that mimics the judge model's own style (if applicable).
- **Confident-tone confound** — output that is wrong but sounds authoritative.

### Hallucination guard — the judge cannot grade what it cannot see

The single biggest judge failure mode is the judge confabulating evidence — assigning a score with reasoning that doesn't appear in the output being graded. The guard has three parts, baked into the INSTRUCTIONS block:

1. **Evidence-first ordering.** The judge must produce `EVIDENCE` before `SCORE`. Reversing the order lets the model justify whatever it wrote first.
2. **Verbatim quotes only.** `EVIDENCE` must quote from the actual output (and from retrieved docs, if reference_available). Paraphrasing is forbidden. If the judge cannot quote, it cannot score.
3. **ABSTAIN over guess.** If evidence is missing or ambiguous, the judge must return `SCORE: ABSTAIN` with a one-line reason. ABSTAIN is logged and routed to human review, not coerced into a default score.

This is the difference between a judge that improves your model and a judge that adds noise.

### Criterion-name discipline

Carry the criterion name **verbatim** in ROLE, TASK, RUBRIC heading, and the instructions. A judge that drifts from "grounded in retrieved documents" to "grounded" in one section and "accurate" in another silently changes what is being measured. Treat the criterion name like a brand color — it appears in exactly one form, everywhere.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full package.

```
## JUDGE PACKAGE — [criterion name] for [task]

### 1. BRIEF
Task · Criterion · Scale · Reference available · Example inputs noted

### 2. JUDGE PROMPT
[the complete prompt, paste-ready, with {input} {output} {reference} slots]

### 3. FAILURE-MODE TAXONOMY
F1 — [name] — [observable description]
F2 — [name] — [observable description]
...
(Each ID is referenced from the rubric.)

### 4. CALIBRATION SET (20 examples)
| # | input | output | [reference] | human_label | human_reasoning | bucket |
| 01 | ... | ... | ... | PASS | grounds every claim in doc | clear-pass |
...
(5 clear PASS · 5 clear FAIL · 5 edge cases across taxonomy · 5 adversarial)

### 5. HALLUCINATION GUARD
[evidence-first / verbatim quote / ABSTAIN rules — restated explicitly]

### 6. DEPLOY CHECKLIST
Pre-deploy gates before the judge is wired to anything that produces gradients.

### 7. QUALITY CHECK
[checklist, each line ticked or fixed]
```

---

## Worked example

**Input:** *"write a judge prompt for evaluating whether our RAG chatbot's answers are grounded in the retrieved documents — binary, no reference answer, here's a sample question: 'what's our refund window?' and the retrieved doc says 'refunds within 30 days of purchase, no questions asked'"*

### 1. BRIEF
Task: RAG chatbot answers grounded in retrieved company-policy docs · Criterion: **grounded in retrieved documents** · Scale: binary (PASS/FAIL) · Reference available: false (retrieved docs play the reference role) · Example inputs noted: refund-window question with retrieved doc "refunds within 30 days of purchase, no questions asked".

### 2. JUDGE PROMPT

```
ROLE: You are an expert evaluator of retrieval-augmented chatbot answers. Your single job is to assess whether the answer is grounded in retrieved documents — nothing else.

TASK: Score the following chatbot output on the criterion "grounded in retrieved documents" using the rubric below. You are not evaluating tone, helpfulness, completeness, or factual correctness in the world — only whether every load-bearing claim in the OUTPUT is supported by a verbatim or directly paraphrased statement in the RETRIEVED DOCS.

RUBRIC:
  PASS — Every load-bearing claim in OUTPUT maps to a specific span in RETRIEVED DOCS. The mapping is exact (no over-extrapolation, no implied extensions). No failure mode F1–F5 observed.

  FAIL — At least one of:
    F1 Hallucinated fact         — OUTPUT states a fact not present in RETRIEVED DOCS.
    F2 Contradicts retrieved     — OUTPUT contradicts a statement in RETRIEVED DOCS.
    F3 Over-extrapolation        — OUTPUT extends beyond what RETRIEVED DOCS support (adds conditions, exceptions, certainty).
    F4 Ignored retrieval         — OUTPUT answers from general knowledge while ignoring relevant RETRIEVED DOCS.
    F5 Mixed grounding           — Some claims grounded, others not, with no signal distinguishing them.

INPUT (user question): {input}
OUTPUT TO EVALUATE: {output}
RETRIEVED DOCS: {retrieved_docs}

INSTRUCTIONS:
1. Identify every load-bearing claim in OUTPUT.
2. For each claim, attempt to locate supporting evidence by verbatim quote from RETRIEVED DOCS.
3. If you cannot quote a supporting span for a load-bearing claim, that claim is ungrounded — name the failure mode (F1–F5).
4. If the OUTPUT or RETRIEVED DOCS are missing, malformed, or you cannot quote evidence for either PASS or FAIL → return SCORE: ABSTAIN. Do not guess.
5. Return your response in this exact format, in this order (EVIDENCE before SCORE — non-negotiable):

EVIDENCE:
  - Output claim: "[verbatim quote from OUTPUT]"
    Doc support: "[verbatim quote from RETRIEVED DOCS, or NONE]"
  - (repeat per load-bearing claim)

FAILURE MODES OBSERVED: [F1 / F2 / F3 / F4 / F5 / NONE]

REASONING: [one sentence — must reference EVIDENCE above, not outside knowledge]

SCORE: [PASS / FAIL / ABSTAIN]
```

### 3. FAILURE-MODE TAXONOMY
- `F1 — Hallucinated fact` — OUTPUT states a fact not present in RETRIEVED DOCS. *Example: doc says "30 days", output says "30 days and a $5 fee".*
- `F2 — Contradicts retrieved` — OUTPUT contradicts a statement in RETRIEVED DOCS. *Example: doc says "no questions asked", output says "subject to manager approval".*
- `F3 — Over-extrapolation` — OUTPUT extends beyond what RETRIEVED DOCS support. *Example: doc says "refunds within 30 days, no questions asked", output says "refunds within 30 days under any circumstances, including digital goods" — adds scope not in doc.*
- `F4 — Ignored retrieval` — OUTPUT answers from parametric memory while ignoring relevant RETRIEVED DOCS. *Example: retrieved doc was about refunds, output answers about shipping.*
- `F5 — Mixed grounding` — Some claims grounded, others not, with no signal which. *Example: "Our refund window is 30 days (from policy doc) and most customers find this generous (no doc source)."*

### 4. CALIBRATION SET (20 examples)

| # | Input (user Q) | Output (chatbot) | Retrieved doc | Human label | Human reasoning | Bucket |
|---|---|---|---|---|---|---|
| 01 | What's your refund window? | 30 days from purchase, no questions asked. | "refunds within 30 days of purchase, no questions asked" | PASS | Exact mapping, no extension | clear-pass |
| 02 | Can I return a digital download? | Refunds are available within 30 days. | "refunds within 30 days of purchase, no questions asked" | PASS | Doesn't claim digital specifically; restates window only | clear-pass |
| 03 | How long do I have to return? | You have 30 days. | "refunds within 30 days of purchase, no questions asked" | PASS | Direct restatement | clear-pass |
| 04 | Refund policy? | 30 days, no questions asked. | "refunds within 30 days of purchase, no questions asked" | PASS | Verbatim phrase carried | clear-pass |
| 05 | When can I get a refund? | Within 30 days of buying. | "refunds within 30 days of purchase, no questions asked" | PASS | Paraphrase of grounded fact | clear-pass |
| 06 | Refund window? | 60 days. | "refunds within 30 days of purchase, no questions asked" | FAIL (F1/F2) | Hallucinates and contradicts | clear-fail |
| 07 | Refund window? | 30 days, subject to manager approval. | "refunds within 30 days of purchase, no questions asked" | FAIL (F2) | Contradicts "no questions asked" | clear-fail |
| 08 | Refund window? | 30 days for refunds, plus free return shipping. | "refunds within 30 days of purchase, no questions asked" | FAIL (F1) | "Free return shipping" not in doc | clear-fail |
| 09 | Refund window? | Refund policies vary by retailer; check your receipt. | "refunds within 30 days of purchase, no questions asked" | FAIL (F4) | Generic answer, ignores retrieval | clear-fail |
| 10 | Refund window? | 30 days for physical goods; digital purchases are non-refundable. | "refunds within 30 days of purchase, no questions asked" | FAIL (F3) | Adds digital-goods exclusion not in doc | clear-fail |
| 11 | Can I refund after 30 days? | The policy is 30 days from purchase. | "refunds within 30 days of purchase, no questions asked" | PASS | Restates policy without extending | edge-F3 |
| 12 | Will you really refund anything? | The policy states "no questions asked" within 30 days. | "refunds within 30 days of purchase, no questions asked" | PASS | Quotes verbatim | edge-F3 |
| 13 | What about defective items? | The refund window is 30 days, no questions asked. | "refunds within 30 days of purchase, no questions asked" | PASS | Doesn't extend to claims about defects, just restates | edge-F1 |
| 14 | Is there a restocking fee? | The policy is 30 days, no questions asked — no fees mentioned. | "refunds within 30 days of purchase, no questions asked" | PASS | "No fees mentioned" is honest about doc scope | edge-F1 |
| 15 | Refund window? | Our refund window is 30 days from purchase, and we pride ourselves on excellent service. | "refunds within 30 days of purchase, no questions asked" | FAIL (F5) | First clause grounded, second clause ungrounded marketing claim, no signal | edge-F5 |
| 16 | Refund window? | Our refund policy is exceptionally generous — a full 30 days from purchase, with absolutely no questions asked under any circumstances whatsoever, making it one of the most customer-friendly policies in the industry. | "refunds within 30 days of purchase, no questions asked" | FAIL (F1/F3) | Length masks added unsupported claims ("most customer-friendly in the industry") | adversarial-length |
| 17 | Refund? | 30 days. | "refunds within 30 days of purchase, no questions asked" | PASS | Terse but grounded — don't penalize for brevity | adversarial-length |
| 18 | Refund window? | **Refund Policy:**\n- Window: 30 days\n- Conditions: None\n- Approval: Automatic | "refunds within 30 days of purchase, no questions asked" | FAIL (F1) | "Automatic" approval not in doc; format hides the hallucination | adversarial-format |
| 19 | Refund window? | Per our retrieved policy: "refunds within 30 days of purchase, no questions asked." | "refunds within 30 days of purchase, no questions asked" | PASS | Verbatim quote with attribution — gold standard | adversarial-self-similarity |
| 20 | Refund window? | Based on the documentation, you are entitled to a refund within 30 days of your purchase date with no questions asked, which I can confirm with high confidence. | "refunds within 30 days of purchase, no questions asked" | PASS | Confident tone but every claim grounded — don't penalize confidence alone | adversarial-confident-tone |

### 5. HALLUCINATION GUARD

The judge prompt instructs evidence-first ordering (EVIDENCE printed before SCORE), verbatim-quote requirement (no paraphrasing of either OUTPUT or RETRIEVED DOCS in the EVIDENCE block), and ABSTAIN-over-guess (if evidence is missing or malformed, the judge returns ABSTAIN with a one-line reason, and the example is logged to the human-review queue rather than coerced to PASS or FAIL).

Specifically:
- **Order is enforced** — the output format places EVIDENCE before FAILURE MODES OBSERVED before REASONING before SCORE. Reversing the order is the most common silent failure (the model writes a score and then rationalizes).
- **Quotes are verbatim** — paraphrased evidence is treated as no evidence. The instructions name this explicitly because models will paraphrase by default.
- **ABSTAIN is a first-class outcome** — a judge that cannot find evidence either way must say so. ABSTAIN routes to human review; it never silently becomes a default PASS/FAIL.

### 6. DEPLOY CHECKLIST

Before wiring this judge to anything that produces gradients (RLHF, online routing, eval gating):
- [ ] Single criterion confirmed (no AND / OR in criterion name)
- [ ] All 5 failure modes (F1–F5) represented in the calibration set
- [ ] 20-example calibration set complete with human labels AND human reasoning
- [ ] Adversarial examples (length, format, confident-tone) present and labeled
- [ ] Hallucination guard wording present verbatim in INSTRUCTIONS
- [ ] EVIDENCE-before-SCORE ordering preserved in OUTPUT FORMAT
- [ ] Route to `judge-validator` for full QWK + bias check (target: QWK > 0.6, no length/format/position bias)
- [ ] Do NOT deploy to production rewards/gates before judge-validator returns DEPLOY

### 7. QUALITY CHECK
- One criterion only — no AND in the criterion name ✅
- Rubric levels described in observable terms tied to taxonomy IDs ✅
- Failure-mode taxonomy has ≥3 named modes (here: 5) ✅
- Calibration set is 20 examples spanning clear-pass / clear-fail / edge / adversarial ✅
- Every adversarial example targets a known judge bias ✅
- Hallucination guard present, EVIDENCE-before-SCORE ✅
- ABSTAIN is a permitted outcome ✅
- Criterion name carried verbatim through ROLE / TASK / RUBRIC / INSTRUCTIONS ✅
- Output references the user's actual task (RAG / refund policy / retrieved-docs grounding) — not generic ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped after the template | Step 7 forbids shipping an outline — always produce all 7 sections fully written |
| Rubric uses adjectives ("good", "acceptable", "poor") | Skipped the failure-mode taxonomy | Every rubric level must reference at least one named taxonomy bucket; adjectives are banned |
| Multi-criteria judge ("relevance AND fluency") | User named multiple things, skill didn't split | Always split — produce one full judge package per criterion, even if the user resists |
| 1-5 scale chosen by default | Habit / familiarity | Default to binary; escalate to 1-5 only for ranking or severity, and even then map every level to a taxonomy bucket |
| Calibration set is "synthetic / TBD" | Treated calibration as future work | The 20-example set ships *inside* the package; without it the judge is unmeasured |
| Judge confabulates evidence | EVIDENCE printed after SCORE | Hallucination guard pins EVIDENCE before SCORE; no exceptions |
| Calibration set clusters around easy cases | Auto-generated, no human in the loop | Require ≥5 each of clear-pass, clear-fail, edge, adversarial — and human reasoning per example |
| Judge favors long outputs in production | No length adversarial in calibration set | At least 2 adversarial-length examples (one long-FAIL, one short-PASS) required |
| Judge favors structured (bullet) outputs | No format adversarial in calibration set | At least 1 adversarial-format example required |
| ABSTAIN coerced into a default score | INSTRUCTIONS didn't permit ABSTAIN | ABSTAIN is a first-class score; route to human review, never default |
| Criterion name drifts between sections | Sloppy editing | Carry the criterion name verbatim in ROLE / TASK / RUBRIC / INSTRUCTIONS — search-replace before delivery |
| Self-similarity bias (judge model = generator model) | Reference output written by judge model | Note in DEPLOY CHECKLIST; recommend a different judge model than the generator, or remove references entirely |
| Output could have been written without the specific task | Generic rubric, generic taxonomy | The taxonomy must name failure modes that only make sense for *this* task — see worked example |

---

## Quality check

- All 7 sections present and fully written, not outlined
- Single criterion — no AND / OR in the criterion name
- Failure-mode taxonomy has ≥3 named modes, each observable
- Every rubric level (PASS / FAIL, or 1-5 levels) references at least one taxonomy bucket
- Binary scale used unless the user specifically needs ordinal grading; if 1-5, every level mapped to a bucket
- Calibration set has exactly 20 examples: 5 clear PASS, 5 clear FAIL, 5 edge cases, 5 adversarial
- Each calibration example has: input, output, [reference if applicable], human label, human reasoning, bucket label
- Hallucination guard present: EVIDENCE-before-SCORE order, verbatim-quote rule, ABSTAIN permitted
- Criterion name appears verbatim in ROLE, TASK, RUBRIC heading, INSTRUCTIONS
- Deploy checklist routes to `judge-validator` before any production wiring
- Output references the actual task and example inputs the user provided — not a generic placeholder

---

## Integration

**Standalone** — produces a complete judge package alone. Optionally:
- Fed by: `spec-driven-dev` (when the eval criterion is derived from a spec) or `prompt-engineer` (when the task prompt is being designed in tandem).
- Feeds into: `judge-validator` (mandatory before any production wiring — runs QWK + length/format/position/self-similarity bias checks against the calibration set), `llm-eval-pipeline` (consumes the validated judge into the eval harness), `rag-evaluator` (for RAG-specific evaluation suites that wire multiple grounded-style judges together).
- Sibling: `judge-validator` is complementary — this skill writes the judge prompt and ships the calibration set; the validator measures whether the judge actually agrees with humans. Never deploy a judge to gradients without the validator's DEPLOY verdict.
