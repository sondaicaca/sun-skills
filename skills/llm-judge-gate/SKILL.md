---
name: llm-judge-gate
description: "TESTED_CODE → [llm-judge-gate] → GATE_VERDICT → pre-commit-verify-chain → VERIFIED_COMMIT"
---

# llm-judge-gate

**Single job:** score an OUTPUT_DRAFT on 3 fixed axes (Correctness, Completeness, Simplicity) and emit a deterministic PASS / REVISE / BLOCK verdict.

Self-scoring gate that sits between TESTED_CODE and VERIFIED_COMMIT in the engineering pipeline. Closes the gap between `subagent-spec-compliance-chain` and `pre-commit-verify-chain`. Output is structured GATE_VERDICT consumed by downstream skills — never copied out by a human. Fail-closed: ambiguity resolves to REVISE, never PASS.

```
TESTED_CODE → [llm-judge-gate] → GATE_VERDICT → pre-commit-verify-chain → VERIFIED_COMMIT
```

## Input

```yaml
judge_request:
  draft: <string | structured-output>      # OUTPUT_DRAFT to score — required
  draft_kind: code | doc | plan | design   # default: code
  spec_context: <string>                   # original brief / requirements — required
  bounded_time_seconds: <int>              # default 30s
  dry_run: <boolean>                       # default false (scoring is always non-destructive read)
  skip_threshold_lines: <int>              # default 10 — drafts <N lines AND unambiguous may SKIP
```

## When to Activate

| Path | Trigger | Cadence |
|---|---|---|
| `pre-commit-verify-chain` | after `subagent-spec-compliance-chain` emits TESTED_CODE | per commit |
| `multi-agent-review-chain` (Lane 4) | parallel-lane self-judge before merge | per review |
| Plan / doc / design output | `quality_gate: true` flag set in caller request | per artifact |
| Manual user | `/route judge` or "judge this before I ship it" | on demand |
| SKIP path | draft <10 lines AND unambiguous requirements | use judgment |

## Scoring Rubric — 3 Axes, 5 points each (15 total)

### Axis 1 — CORRECTNESS (0–5)
Does the output do what was asked?

| Score | Meaning |
|---|---|
| 5 | All requirements met, no logic errors, no edge case misses |
| 4 | All requirements met, minor edge cases noted but acceptable |
| 3 | Most requirements met, 1–2 gaps that need fixing |
| 2 | Core requirement met, significant gaps |
| 1 | Partial implementation, major requirements missing |
| 0 | Does not meet the core requirement |

### Axis 2 — COMPLETENESS (0–5)
Is anything missing that was explicitly requested?

| Score | Meaning |
|---|---|
| 5 | Nothing missing — every requested item present |
| 4 | One minor omission, non-blocking |
| 3 | 1–2 omissions that need addressing |
| 2 | Multiple omissions — noticeable gaps |
| 1 | Only partial implementation delivered |
| 0 | Fundamentally incomplete |

### Axis 3 — SIMPLICITY (0–5)
Does the output avoid speculative complexity? (inherits coding-behavior-guardrails Gate 2)

| Score | Meaning |
|---|---|
| 5 | Minimum code/content — no unnecessary abstractions, features, or handlers |
| 4 | Slightly verbose but nothing harmful |
| 3 | 1–2 speculative additions — flag but acceptable |
| 2 | Noticeable over-engineering — needs trimming |
| 1 | Significant scope creep or complexity beyond spec |
| 0 | Wildly over-built — rewrite required |

## Protocol

```
1. PARSE INPUT
   if draft is missing or empty: return status=SKIPPED, verdict=BLOCK, reason="no draft"
   if spec_context is missing: fail-closed → verdict=REVISE, reason="cannot score without spec"

2. SKIP-GATE CHECK
   if line_count(draft) < request.skip_threshold_lines AND spec is unambiguous:
     return status=SKIPPED, verdict=PASS, axes=null, note="below skip threshold"
   else: continue

3. SCORE EACH AXIS (deterministic, in fixed order)
   a. score CORRECTNESS against spec_context → assign 0-5 + one-line reason
   b. score COMPLETENESS against spec_context → assign 0-5 + one-line reason
   c. score SIMPLICITY against draft itself → assign 0-5 + one-line reason
   for each axis: if cannot score → assign 0 (fail-closed floor)

4. APPLY GATE DECISION (deterministic table)
   total = correctness + completeness + simplicity
   PASS   ← total >= 12 AND no axis == 0
   REVISE ← total in [8..11] OR any axis in [1..2]
   BLOCK  ← total < 8     OR any axis == 0
   OVERRIDE: if CORRECTNESS == 0 → BLOCK regardless of total
   OVERRIDE: if total == 15 → re-run with instruction "find at least one issue"; if still 15 emit verdict=PASS with hallucination_signal=true

5. ENUMERATE ISSUES
   for each axis scored <5: append {axis, score, issue} to issues[]

6. BUILD REVISION BRIEF (only if verdict != PASS)
   for each issue: append explicit "Fix: ..." instruction to revision_brief[]

7. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     emit status=PARTIAL with whatever axes were scored; un-scored axes default to 0 (fail-closed)

8. RETURN GATE_VERDICT
```

**Fail-closed rules (inherited from quality-gate-universal):**
- Ambiguous output → REVISE, never PASS
- Cannot score an axis → score 0 for that axis (BLOCK that axis)
- CORRECTNESS = 0 → auto-BLOCK regardless of other scores
- Perfect 15/15 → re-run with instruction to find at least one issue (hallucination signal)
- Missing spec_context → REVISE with reason="cannot score without spec"

## Output: GATE_VERDICT

```yaml
gate_verdict:
  draft_summary: <one-line description>
  axes:
    correctness:
      score: <0-5>
      reason: <one line>
    completeness:
      score: <0-5>
      reason: <one line>
    simplicity:
      score: <0-5>
      reason: <one line>
  total: <0-15>
  verdict: PASS | REVISE | BLOCK
  hallucination_signal: <boolean>      # true only when re-run on 15/15 still scored 15
  issues:
    - axis: correctness | completeness | simplicity
      score: <0-5>
      detail: <specific issue>
  revision_brief:                       # present only when verdict != PASS
    - "Fix: <specific instruction>"
    - "Fix: <specific instruction>"
  duration_ms: <int>
  dry_run: <boolean>
  status: COMPLETE | PARTIAL | SKIPPED
```

Rendered form (for consumers that prefer markdown):

```
## LLM JUDGE GATE
Draft: [brief description]
Axes:
  Correctness: N/5 — [one-line reason]
  Completeness: N/5 — [one-line reason]
  Simplicity: N/5 — [one-line reason]
Total: N/15
Verdict: PASS | REVISE | BLOCK

Issues:
  - [specific issue 1 — axis: X]
  - [specific issue 2 — axis: X]

[If REVISE or BLOCK:]
Revision brief:
  - Fix: [specific instruction]
  - Fix: [specific instruction]
```

## Pipeline Position

```
UNKNOWN_IDEA
  → coding-behavior-guardrails     → SCOPED_CODING_BRIEF
  → subagent-spec-compliance-chain → TESTED_CODE
  → llm-judge-gate                 → GATE_VERDICT   ← this skill
  → pre-commit-verify-chain        → VERIFIED_COMMIT
```

On REVISE/BLOCK → route back to `subagent-spec-compliance-chain` with `revision_brief` as context. Do not route back to `coding-behavior-guardrails` (scope is already set). After 2 REVISE loops on the same draft → escalate to `scope-arbiter-protocol` to re-scope the task.

## Safety contract

- **Idempotent** — same `(draft, spec_context)` → same axes / total / verdict every time. Scoring is computed from declared inputs, not deltas. Re-running on identical input is a safe no-op that returns the same GATE_VERDICT.
- **Bounded** — exactly 3 axes, exactly 5 points each, max total 15. Time budget default 30s per invocation; tunable via `bounded_time_seconds`. Exceeds budget → emits `status=PARTIAL` with un-scored axes defaulted to 0 (fail-closed). Cannot run forever.
- **Dry-run** — scoring is non-destructive read by construction; no file writes, no state mutation, no side effects. `dry_run: true` is the natural mode; `dry_run: false` exists only for API symmetry. Emitting GATE_VERDICT does not commit anything downstream.
- **Fail-closed** — ambiguity always resolves to REVISE, never PASS. Un-scorable axis → 0 (BLOCK on that axis). Missing spec_context → REVISE with explicit reason. CORRECTNESS=0 → BLOCK regardless of total. 15/15 → forced re-run before PASS.
- **Reversible** — no state mutation, nothing to roll back. The revision_brief carries every issue forward, so the caller can re-enter the gate after fixes with full context — re-entry is the natural reversal path. The gate itself produces no artifact requiring cleanup.

## Anti-patterns this skill protects against

- `judge-scores-own-output-PASS-on-trivial-basis` — without a rubric, scores are meaningless; this skill forces all 3 axes scored explicitly before verdict
- `perfectionism-deadlock` — Axis 3 score of 4/5 = PASS; simplicity is not perfection
- `correctness-zero-slips-through` — auto-BLOCK on any axis = 0 regardless of total
- `confirmation-bias-skip` — skip path requires <10 lines AND unambiguous; when in doubt, run the gate
- `revision-loop-runaway` — after 2 REVISE loops escalate to scope-arbiter-protocol

## Garbage Ledger

| Failure | Cause | Fix |
|---|---|---|
| Judge scores own output PASS on trivial basis | No rubric → scores are meaningless | Always score all 3 axes explicitly before verdict |
| Perfectionism deadlock | Keeps scoring REVISE on minor issues | Axis 3 score 4/5 = PASS; simplicity is not perfection |
| CORRECTNESS 0 slips through | Verdict computed from total without axis floor check | Auto-BLOCK on any axis = 0 regardless of total |
| Skipped on "obviously good" output | Confirmation bias | Skip only if <10 lines AND unambiguous — when in doubt, run |
| Revision loop exceeds 2 rounds | Poorly scoped original task | After 2 REVISE loops → escalate to scope-arbiter-protocol to re-scope the task |
| 15/15 with hallucinated quality | Sycophantic scoring | Re-run with instruction to find at least one issue; if still 15 → flag hallucination_signal |

## Why this skill exists

Direct evidence: the engineering pipeline had a gap between `subagent-spec-compliance-chain` (which produces TESTED_CODE) and `pre-commit-verify-chain` (which produces VERIFIED_COMMIT). Untested drafts with subtle correctness gaps, missing requirements, or speculative over-engineering would slip into commits because no deterministic gate sat between them. This skill is that gate. Its value is not the score format — it is the fail-closed contract: ambiguous → REVISE, un-scorable axis → 0, perfect 15/15 → re-verify. Without this gate, "looks good to me" was the only check.

## Cross-references

- **Inherits fail-closed contract from:** `quality-gate-universal`
- **Inherits SIMPLICITY axis from:** `coding-behavior-guardrails` Gate 2
- **Consumed by:** `pre-commit-verify-chain`, `multi-agent-review-chain` (Lane 4)
- **Reinforces:** `subagent-spec-compliance-chain` (revision feedback loop), `pre-commit-verify-chain` (upstream gate)
- **Escalation path:** 2 REVISE loops → `scope-arbiter-protocol`
