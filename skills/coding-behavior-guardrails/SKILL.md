---
name: coding-behavior-guardrails
description: "convert an unscoped coding idea into a SCOPED_CODING_BRIEF by running four deterministic gates (THINK, SIMPLIFY, SURGICAL, VERIFY) before any code is written"
---

# coding-behavior-guardrails

**Single job:** convert an unscoped coding idea into a `SCOPED_CODING_BRIEF` by running four deterministic gates (THINK, SIMPLIFY, SURGICAL, VERIFY) before any code is written.

Behavioral guardrail layer. Fires **before any coding task begins**. Encodes the four failure patterns Karpathy identified as most common in LLM-driven coding. Zero-overhead: runs in the planning phase, not after code is written. Output is consumed by `scope-arbiter-protocol` and `subagent-spec-compliance-chain` — never copied out by a human.

## Input

```yaml
guardrails_request:
  idea: <string>                       # the raw coding request / unscoped intent
  context_files: <list[str]>           # optional — files the idea references
  bounded_time_seconds: <int>          # default 30; total budget across all gates
  dry_run: <boolean>                   # default false; true = emit preview brief, no caller dispatch
  skip_threshold_lines: <int>          # default 10; below = skip iff unambiguous
```

## Gate Policy

When `bounded_time_seconds` is omitted, default budgets apply per gate. Skip is permitted ONLY when BOTH conditions hold: estimated change <10 lines AND requirements unambiguous (Gate 1 produces zero assumptions).

| Gate | Budget | Mode | Fail-closed action |
|---|---|---|---|
| G1 THINK (assumptions) | 8s | mandatory | If request unclear → HALT with `clarification_needed` |
| G2 SIMPLIFY (reject speculation) | 6s | mandatory | If complexity > 2x minimum → `simplicity_verdict: WARN` |
| G3 SURGICAL (scope boundary) | 8s | mandatory | If adjacent edits implied → HALT for scope confirmation |
| G4 VERIFY (success criteria) | 8s | mandatory | If criteria weak/missing → HALT, request concrete criteria |

## Protocol

```
1. NORMALIZE INPUT
   read request.idea
   if request.idea is empty or under skip_threshold_lines AND no ambiguity flags:
     emit SKIPPED brief with status=SKIPPED; RETURN

2. GATE 1 — THINK (state assumptions before touching code)
   [ ] List every assumption the request requires you to make.
   [ ] If multiple interpretations exist → present them, pick the most likely, state why.
   [ ] If the request is unclear → HALT. Name what is confusing. Ask one targeted question.
   [ ] If a simpler approach exists than what was implied → record it in interpretation_chosen.
   accumulate assumptions[] into brief
   if HALT: emit status=HALTED, reason="clarification_needed"; RETURN

3. GATE 2 — SIMPLIFY (reject speculative complexity)
   [ ] Does the spec require this abstraction? No → remove it.
   [ ] Was configurability requested? No → hardcode the value.
   [ ] Is this error case actually reachable? No → skip the handler.
   [ ] Will this code be reused beyond this task? No → no abstraction layer.
   Litmus test: "Would a senior engineer call this overcomplicated?"
   if estimated_lines > 2 * minimum_to_solve:
     simplicity_verdict = WARN
   else:
     simplicity_verdict = OK

4. GATE 3 — SURGICAL (touch only what was asked)
   [ ] Every changed line traces directly to the user's request.
   [ ] Adjacent "broken" code → record in brief.notes, do NOT include in scope_boundary.
   [ ] Adjacent style inconsistencies → do NOT normalize.
   [ ] Imports/variables/functions made unused by YOUR changes → mark for removal.
   [ ] Pre-existing dead code → leave; note if obvious; never delete unrequested.
   emit scope_boundary = {files: [...], functions: [...]}
   if scope_boundary cannot be bounded explicitly:
     HALT; emit status=HALTED, reason="scope_unbounded"; RETURN

5. GATE 4 — VERIFY (define success before writing)
   Transform each task into a verifiable goal:
     "Fix the bug"    → "Write a test that reproduces it, then make it pass."
     "Add validation" → "Write tests for invalid inputs, then make them pass."
     "Refactor X"     → "Confirm tests pass before and after — zero behavior change."
   FOR EACH step in plan (required when steps >= 3):
     emit {step, check}
   if any check is weak ("make it work", "should be better"):
     HALT; emit status=HALTED, reason="weak_verify_criteria"; RETURN

6. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     emit PARTIAL brief with gates_passed up to last complete gate; RETURN

7. ASSEMBLE BRIEF
   build SCOPED_CODING_BRIEF from accumulated fields
   if request.dry_run: mark dry_run=true; do NOT signal downstream feeders
   else: mark dry_run=false; brief is ready for scope-arbiter-protocol

8. LOG
   write {idea_hash, gates_passed, status, simplicity_verdict} to learning-from-history
   if status==HALTED: surface clarification question to user (blocking)

9. RETURN SCOPED_CODING_BRIEF
```

## Output

```yaml
SCOPED_CODING_BRIEF:
  assumptions: [list every implicit assumption made]
  interpretation_chosen: "chosen interpretation if ambiguous — state why"
  simplicity_verdict: OK | WARN
  scope_boundary:
    files: [exact file paths in scope]
    functions: [exact function names in scope]
  verify_criteria:
    - step: "action 1"
      check: "specific falsifiable check"
    - step: "action 2"
      check: "specific falsifiable check"
  gates_passed: [G1, G2, G3, G4]
  notes: [adjacent issues observed but NOT touched]
  status: COMPLETE | HALTED | PARTIAL | SKIPPED
  reason: <string — set if HALTED>
  dry_run: <boolean>
  duration_ms: <int>
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Pre-dispatch (any coding intent) | adaptive-mode-router classifies task as coding | per coding task |
| scope-arbiter-protocol | direct call before scope arbitration | per scope check |
| subagent-spec-compliance-chain | first stage of the chain | per chain invocation |
| Manual user | "implement this", "write code for", `/route guardrails` | on demand |

## Safety contract

- **Idempotent** — running the same `idea` (hashed) twice produces the same `SCOPED_CODING_BRIEF`. Gates operate on the declared request, not on cumulative state; re-running is a safe no-op once the brief is cached for that idea_hash.
- **Bounded** — default 30s total budget across all four gates (per-gate budgets in Gate Policy table). Exceeds budget → emits `status: PARTIAL` with `gates_passed` populated up to the last complete gate. Never hangs, never runs forever.
- **Dry-run** — `dry_run: true` produces the full brief without signaling downstream feeders (`scope-arbiter-protocol`, `subagent-spec-compliance-chain`, `spec-driven-dev`). Caller can preview the scope decision before commitment.
- **Fail-closed** — ambiguity at any gate → HALT with explicit `reason` (`clarification_needed`, `scope_unbounded`, `weak_verify_criteria`). The skill never silently assumes, never half-applies, never proceeds with implicit interpretation. No code is dispatched on a HALTED brief.
- **Reversible** — the brief itself produces no side effects (no files written, no code generated, no state mutated). Caller can re-request with a refined `idea` or different `skip_threshold_lines` / scope — every re-invocation overwrites the prior brief for that idea. The only persistent effect is an append-only entry to `learning-from-history`, which is auditable.

## Anti-patterns this skill protects against

- `silent-assumption` — proceeded without listing assumptions (Gate 1 mandatory)
- `scope-creep` — fixed adjacent code while in scope (Gate 3 boundary)
- `speculative-abstraction` — added "might be useful" layer (Gate 2 litmus)
- `weak-verify-criteria` — "test it works" is not falsifiable (Gate 4 reject)
- `skipped-guardrails-on-small-task` — "too simple to need guardrails" (skip only if <10 lines AND unambiguous)
- `packaging-only-skill` — this skill encodes a load-bearing fail-closed safety contract; deletion test fails (without it, downstream chain receives unscoped intent and the four failure patterns recur)

## Why this skill exists

## Garbage Ledger

| Failure | Cause | Fix |
|---|---|---|
| Silent assumption | Proceeded without listing assumptions | Gate 1 mandatory even when "obvious" — obvious assumptions are the ones that bite |
| Scope creep | Fixed adjacent code while in scope | Gate 3: every changed line traces to request — revert excess |
| Speculative abstraction | Added "might be useful" layer | Gate 2 litmus: if not in spec, not in code |
| Weak verify criteria | "Test it works" is not a criterion | Gate 4: falsifiable check per step or HALT |
| Skipped on small tasks | "Too simple to need guardrails" | Skip only if <10 lines AND requirements unambiguous |

## Cross-references

- **Feeds:** `scope-arbiter-protocol`, `subagent-spec-compliance-chain`, `spec-driven-dev`
- **Reinforces:** `subagent-spec-compliance-chain`, `quality-gate-universal`, `tdd-protocol`
- **Lab module:** `_lab/bonds/declare_enforce.py` (declare-enforce bond primitive)
- **Nuclear Core:** yes (always loaded; complexity 1-2 coding tasks invoke directly)
