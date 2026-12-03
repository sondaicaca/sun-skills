---
name: subagent-spec-compliance-chain
description: "execute an implementation plan by dispatching fresh subagents per task through a deterministic two-gate review (spec-compliance → code-quality) and emit a structu"
---

# subagent-spec-compliance-chain

**Single job:** execute an implementation plan by dispatching fresh subagents per task through a deterministic two-gate review (spec-compliance → code-quality) and emit a structured chain result.

This is a router over four named subagent roles (implementer, spec-compliance-reviewer, code-quality-reviewer, integration-reviewer). It owns the ordering invariant — spec compliance ALWAYS precedes quality, never reversed — and enforces fresh-context-per-task to prevent context pollution.

## Core Principle

```
No agent verifies its own work.
Spec compliance FIRST — code quality SECOND. Never reversed.
Fresh subagent per task — clean context, no accumulated state.
```

## Input

```yaml
chain_request:
  plan: <PLAN object>                    # from writing-plans or spec-driven-dev
  tasks: <list of task objects>          # each with title, full spec text, file paths, test command
  project_context:                       # propagated to every implementer subagent
    tech_stack: <string>
    relevant_paths: <list>
    test_command: <string>
  task_granularity_max_minutes: <int>    # default 5; tasks exceeding this MUST be decomposed pre-dispatch
  bounded_time_seconds: <int>            # default 3600 (1h) total budget across all tasks
  max_fix_loops_per_gate: <int>          # default 3 — exceeding triggers fail-closed escalation
  dry_run: <boolean>                     # if true, dispatches NO subagents — emits planned dispatch envelopes only
```

## When to Activate

- You have an implementation plan (from writing-plans or spec-driven-dev)
- Tasks are mostly independent (not deeply interdependent)
- Quality and spec compliance are both required
- Called after spike-feasibility-chain VALIDATED verdict

## Chain (control flow)

```
writing-plans output
  → [for each task]:
      master-overseer-dispatch-protocol → implementer-subagent (TDD, fresh context)
        → spec-compliance-reviewer      (PASS or gap list)
          [if gaps] → implementer fixes → re-review loop
        → code-quality-reviewer         (APPROVED or issue list)
          [if issues] → implementer fixes → re-review loop
      → mark task complete
  → final integration reviewer (all tasks done)
  → pre-commit-verify-chain
```

**PREP->EXECUTE coverage gate (refinement, spec-kit/scroll-world fold 2026-07-12):** before the first
implementer dispatch, cross-check each adjacent pair in spec->plan->tasks and assert downstream COVERS upstream --
every upstream requirement appears downstream; cite the dropped/contradicted line; halt dispatch on any
unresolved finding. The check is ASYMMETRIC (downstream may add concretion a plain diff would false-flag) and
N-way / pre-hoc: it rejects a doomed fan-out before the first execution token, where the reviewers below only
audit correctly-wrong results after the tokens are spent.

## Protocol

```
1. VALIDATE INPUT
   if any task estimated > task_granularity_max_minutes:
     FAIL_CLOSED — emit { status: FAILED, reason: "task N exceeds granularity rule; decompose first" }
   if dry_run:
     emit planned dispatch envelopes for all tasks; RETURN status: COMPLETE, dry_run: true

2. FOR EACH task IN tasks (sequential — fresh context boundary per task)

   a. DISPATCH IMPLEMENTER (Step 1 below)
      provide complete context inline; never reference plan file path
      receive implementer_result { files: [...], test_output, commit_sha }
      if implementer fails task:
        dispatch new fix subagent with explicit failure details (no controller self-fix)

   b. DISPATCH SPEC-COMPLIANCE-REVIEWER (Step 2 below — FIRST gate, always)
      receive spec_result ∈ { PASS, GAPS:[<gap list>], AMBIGUOUS }
      if AMBIGUOUS: treat as FAIL (fail-closed)
      while spec_result != PASS:
        if fix_loops_for_this_gate >= max_fix_loops_per_gate:
          FAIL_CLOSED — emit { status: FAILED, task_id, gate: spec, gaps }
        dispatch implementer-fix-subagent(gaps); re-run spec reviewer
        increment fix_loops_for_this_gate

   c. DISPATCH CODE-QUALITY-REVIEWER (Step 3 below — SECOND gate, ONLY after spec PASS)
      receive quality_result ∈ { APPROVED, REQUEST_CHANGES:[<issues>], AMBIGUOUS }
      if AMBIGUOUS: treat as REQUEST_CHANGES (fail-closed)
      while quality_result has Critical/Important issues:
        if fix_loops_for_this_gate >= max_fix_loops_per_gate:
          FAIL_CLOSED — emit { status: FAILED, task_id, gate: quality, issues }
        dispatch implementer-fix-subagent(issues); re-run quality reviewer
        increment fix_loops_for_this_gate

   d. MARK TASK COMPLETE
      append { task_id, spec_status: PASS, quality_status: APPROVED, files, commit_sha } to chain_result.tasks_completed

   e. CHECK BUDGET
      if elapsed > bounded_time_seconds:
        stop iteration; emit PARTIAL chain_result with remaining_tasks listed

3. FINAL INTEGRATION REVIEW (Step 5 below)
   dispatch integration-reviewer after all tasks complete
   receive integration_result ∈ { PASS, FAIL:[<reasons>] }
   if FAIL: emit { status: FAILED, integration_failures }

4. LOG
   write summary to learning-from-history

5. RETURN chain_result
```

## Per-Task Subagent Dispatch Envelopes

### Step 1 — Dispatch Implementer (fresh subagent, full context)

Provide complete context. Never make implementer read the plan file.

```
DISPATCH: implementer-subagent
GOAL: Implement Task N: [exact task title]
CONTEXT:
  - Task spec: [full task text, not a reference to a file]
  - Project: [tech stack, relevant file paths]
  - TDD required: write failing test first, verify RED, implement, verify GREEN
  - Test command: [exact command]
  - Commit: git add -A && git commit -m "feat: [description]"

TOOLSETS: terminal, file
```

Task granularity rule: **each task = 2-5 minutes of focused work.** If a task exceeds this, decompose before dispatching.

### Step 2 — Spec Compliance Reviewer (FIRST gate, always)

```
DISPATCH: spec-compliance-reviewer
GOAL: Does the implementation match the original spec?
CONTEXT:
  - Original spec: [exact task requirements]
  - Check:
    [ ] All requirements implemented?
    [ ] File paths match spec?
    [ ] Function signatures match spec?
    [ ] Behavior matches expected?
    [ ] No scope creep (nothing extra added)?
  - OUTPUT: PASS — or — list of specific gaps

TOOLSETS: file (read-only)
```

**If gaps found:** fix loop — implementer fixes, re-run spec review. Repeat until PASS.
**Never proceed to Step 3 while spec review has open issues.**

### Step 3 — Code Quality Reviewer (SECOND gate, only after spec PASS)

```
DISPATCH: code-quality-reviewer
GOAL: Is the implementation well-built?
CONTEXT:
  - Files: [list]
  - Check:
    [ ] Follows project conventions?
    [ ] Proper error handling?
    [ ] Clear naming?
    [ ] Adequate test coverage?
    [ ] No obvious bugs or edge case misses?
    [ ] No security issues?
  - OUTPUT FORMAT:
    Critical Issues: [must fix]
    Important Issues: [should fix]
    Minor Issues: [optional]
    Verdict: APPROVED | REQUEST_CHANGES

TOOLSETS: file (read-only)
```

**If critical/important issues found:** fix loop — implementer fixes, re-review. Continue only when APPROVED.

### Step 4 — Mark Complete

After both PASS + APPROVED: mark task done in todo list. Move to next task.

### Step 5 — Final Integration Review (after all tasks)

```
DISPATCH: integration-reviewer
GOAL: Do all completed tasks work together?
CONTEXT:
  - All tasks now complete.
  - Check: consistency across tasks, tests all passing, no conflicts.
  - Run full test suite.

TOOLSETS: terminal, file
```

## Output

```yaml
chain_result:
  tasks_completed:
    - task_id: 1
      task_title: "Add user model"
      spec_status: PASS
      quality_status: APPROVED
      files: [src/models/user.py, tests/test_user.py]
      commit_sha: a1b2c3d
      fix_loops: { spec: 0, quality: 1 }
    - task_id: 2
      task_title: "..."
      ...
  total_tasks: <int>
  tasks_remaining: []                    # populated only on PARTIAL
  integration_status: PASS | FAIL
  integration_failures: []               # populated only on FAIL
  duration_ms: <int>
  dry_run: <boolean>
  status: COMPLETE | PARTIAL | FAILED
  fail_reason: <string>                  # populated only on FAILED
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| writing-plans / spec-driven-dev | plan handoff with `implement: true` | per plan |
| Manual user | `/route implement this plan` or any trigger intent | on demand |
| Upstream chain | spike-feasibility-chain VALIDATED verdict + caller opts into review chain | per plan |

## Safety contract

- **Idempotent** — re-running on a plan with already-completed tasks: each task gate re-runs against the current state. If spec+quality still PASS+APPROVED for a task and no source has changed, the gate is a safe no-op (no new commit). Idempotency is per-task-state, not per-invocation.
- **Bounded** — default 3600s total budget across all tasks; per-gate fix loops capped at `max_fix_loops_per_gate` (default 3). Exceeding total budget emits PARTIAL with `tasks_remaining` populated; exceeding fix-loop cap on either gate triggers FAIL_CLOSED for that task and halts the chain.
- **Dry-run** — `dry_run: true` emits the planned dispatch envelopes for every task (implementer + both reviewers) without dispatching any subagent or writing any file. Lets caller verify granularity, context completeness, and ordering before paying compute.
- **Fail-closed** — ambiguous reviewer output is treated as FAIL (spec) or REQUEST_CHANGES (quality), never PASS. Any subagent unparseable result, exceeded fix-loop cap, or task-granularity-rule violation halts the chain with `status: FAILED`. The controller session never self-fixes — fixes are always a new dispatched subagent.
- **Reversible** — every task commit is a discrete git commit (one per task), so rollback is `git reset --hard <commit_sha>` to any prior task boundary. The chain itself writes no non-git artifacts; reversibility is delegated to git.

## Fail-Closed Rules (inherited from quality-gate-universal)

- Spec reviewer returns ambiguous/unparseable output → treat as FAIL
- Quality reviewer returns ambiguous output → treat as FAIL (REQUEST_CHANGES)
- Implementer subagent fails a task → dispatch new fix subagent with specific failure details
- Never self-fix in the controller session (context pollution)

## Anti-Patterns this chain protects against

- `quality-before-spec` — running code quality review before spec compliance PASS; wrong order always
- `shared-implementer-context` — sharing context between implementer subagents; fresh context per task is non-negotiable
- `plan-file-reference` — making implementer read the plan file instead of receiving full task text inline
- `gate-skipping` — skipping either review gate; "close enough on spec" creates downstream rework
- `controller-self-fix` — controller session fixing issues directly; dispatch a new fix subagent so context stays clean
- `forward-with-open-issues` — moving to next task with open issues in either gate
- `oversized-task` — dispatching tasks > 5 min focused work without decomposition

## Why this skill exists

Direct evidence motivating: implementer agents that also self-review produce false-PASS at high rates because the reviewing pass inherits the implementer's framing and blind spots. Reversing the order (quality before spec) produces a different failure: polished code that doesn't match the spec, requiring rework that the quality pass cannot catch. Fresh context per task closes a third failure: implementers carrying state from prior tasks (filename assumptions, partial mental models) into the next task and silently re-using stale context. This chain is the answer to all three failures as one ordered protocol.
