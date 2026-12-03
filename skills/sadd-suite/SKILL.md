---
name: sadd-suite
description: "dispatch fresh subagents per task, gate each task on code review, and return verified per-task completion reports"
---

# sadd-suite

**Single job:** dispatch fresh subagents per task, gate each task on code review, and return verified per-task completion reports.

Subagent orchestration framework. Output is consumed by the orchestrator (not a human deliverable): the protocol IS the safety contract. The dispatcher fires one subagent per task, runs a code-reviewer between tasks, and refuses to advance until Critical issues are fixed.

> **Tier B — claude-sonnet-4-6 (orchestrator), B for subagents.** Procedure, not open-ended reasoning.

## Input

```yaml
sadd_request:
  plan_file: <path>                          # implementation plan with N tasks; required
  task_ids: <list[int]|"all">                # default: all
  mode: SEQUENTIAL | PARALLEL | PARALLEL_INVESTIGATION | FORK_JOIN | AUTO
                                             # default: AUTO (run Mode Router)
  batch_size: <int>                          # max parallel agents per batch; default 3, hard cap 3
  bounded_time_seconds: <int>                # total budget across all tasks; default 1800
  dry_run: <boolean>                         # default false; true → preview dispatch plan only
  review_required: <boolean>                 # default true; false is policy-restricted (see contract)
```

## Mode Router (when mode = AUTO)

```
Independent tasks, different files/subsystems → PARALLEL
Strictly non-overlapping modules (DB/UI/tests) → FORK_JOIN
Tightly coupled tasks, must run in order      → SEQUENTIAL
Multiple test failures, different domains     → PARALLEL_INVESTIGATION
< 3 tasks OR shared state                     → REJECT (skip SADD, run inline)
```

## Protocol

```
0. CLASSIFY
   if mode == AUTO: run Mode Router → resolved_mode
   if resolved_mode == REJECT:
     return {status: SKIPPED, reason: "below SADD threshold or shared state"}

1. LOAD PLAN
   parse plan_file; create TodoWrite with all tasks
   if dry_run: emit dispatch preview (mode, tasks, prompts) → RETURN status: DRY_RUN

2. DISPATCH by resolved_mode:

   === SEQUENTIAL (5 steps) ===
   FOR EACH task IN order:
     a. Dispatch implementation subagent:
        Task: "Implement Task N: [name]"
        Prompt: Read task from plan-file. Implement → write tests → verify → commit → report.
     b. Dispatch code-reviewer subagent:
        Returns: Strengths / Issues (Critical/Important/Minor) / Assessment
     c. Apply review feedback:
        if Critical unresolved: HALT (fail-closed); RETURN status: HALTED, halted_at: task.id
        if Important unresolved: fix before next task
     d. record commit_sha into result
   Final: dispatch finishing-a-development-branch skill

   === PARALLEL (batch mode) ===
   FOR EACH batch of min(batch_size, 3) tasks:
     a. assert tasks are independent (different files/subsystems); else HALT
     b. dispatch implementation subagents in parallel
     c. await all → report batch output → await orchestrator feedback
     d. STOP and surface to user if:
          - blocker hit mid-batch
          - plan has critical gaps
          - instruction unclear
     e. run code-review on each completed task before next batch

   === PARALLEL_INVESTIGATION (test failures) ===
   1. Group failures by independent domain (file A, file B, file C)
   2. ONE focused agent per domain:
        - Specific scope: one test file or subsystem
        - Clear goal: make THESE tests pass
        - Constraint: "Do NOT change other code"
        - Output: "Return summary of root cause and changes"
   3. Dispatch all simultaneously
   4. Review summaries → check for conflicts → run full suite → integrate
      if conflicts detected: HALT, surface for orchestrator arbitration

   === FORK_JOIN (Mode 4 — Addendum A) ===
   1. Decompose (Sibling Decomposition): strict non-overlapping boundaries.
      Tasks with temporal dependencies CANNOT be parallelized → reject.
   2. Formulate Sub-Prompts: highly specific, isolated. Never inject parent's full context.
   3. Fork (Dispatch): trigger parallel execution via background tool calls.
   4. Join (Await): wait silently. Report in Caveman Mode:
        `dispatch: [ui, db] | status: running`
   5. Aggregate: merge outputs using `context-compression-protocol` YAML blocks only.
      Never dump raw logs into orchestrator context.

3. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     stop dispatch; emit PARTIAL with completed tasks

4. LOG
   write summary to learning-from-history
   record commit_sha per task (each task = one atomic commit)

5. RETURN sadd_result
```

## Agent Prompt Quality Rules

| Bad | Good |
|---|---|
| "Fix all the tests" (too broad) | "Fix agent-tool-abort.test.ts" (focused scope) |
| "Fix the race condition" (no context) | Include error messages + test names |
| No constraints | "Do NOT change production code" |
| Vague output | "Return summary of root cause and changes" |

## Hard Rules

```
NEVER:
- Skip code review between tasks
- Proceed with unfixed Critical issues
- Dispatch multiple implementation subagents in parallel (conflicts)
- Implement without reading plan task first
- Exceed batch_size of 3

When NOT to use SADD:
- Related failures (fixing one may fix others — investigate together)
- Need full context (understanding requires whole system view)
- Shared state (agents would edit same files)
- Exploratory debugging (don't know what's broken yet)
```

## Output

```yaml
sadd_result:
  mode: SEQUENTIAL | PARALLEL | PARALLEL_INVESTIGATION | FORK_JOIN
  tasks:
    - id: 1
      name: "implement-foo"
      agent_status: COMPLETE | FAILED | SKIPPED
      review_status: PASS | CRITICAL_UNFIXED | IMPORTANT_UNFIXED | NOT_RUN
      commit_sha: "<sha>"
    - id: 2
      ...
  integration:
    tests_passed: <bool>
    conflicts: []
    halted_at: <task.id|null>
  duration_ms: <int>
  dry_run: <bool>
  status: COMPLETE | PARTIAL | HALTED | DRY_RUN | SKIPPED
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Master-Overseer dispatch | implementation plan with >=3 independent tasks | per plan |
| Bulk-conversion wave | conversion plan triggers wave (e.g. 5/15, 5/16 collapses) | per wave |
| Manual user | `/route dispatch subagents` or "run tasks in parallel" | on demand |

## Safety contract

- **Idempotent** — same `plan_file` + same `task_ids` + same `mode` produces the same dispatch shape: same agent prompts, same order, same review gates. Tasks already at completed-commit-sha skip re-dispatch; second run on a fully-completed plan is a no-op.
- **Bounded** — hard cap of 3 parallel subagents per batch (independent of `batch_size` request). Default 1800s total budget; exceeds → emits `PARTIAL` with completed tasks listed. Never runs forever, never recurses (sub-agents spawning sub-agents is structurally forbidden — Vertical Delegation Trap).
- **Dry-run** — `dry_run: true` returns the dispatch preview (resolved mode, per-task agent prompts, review gates) without firing any subagent. Required before any FORK_JOIN to surface boundary errors.
- **Fail-closed** — on Critical-issue-unfixed → HALT next task and surface (never silent skip). On conflict detected in PARALLEL_INVESTIGATION → HALT and route to orchestrator. On shared-state detection in PARALLEL → reject mode. Ambiguous plan → ask, never guess.
- **Reversible** — each task is exactly one atomic commit (enforced by implementation subagent prompt). Revert is per-task: `git revert <commit_sha>` from the `tasks[].commit_sha` field. No cross-task entangled state; no partial-task half-commits.

## Anti-patterns this skill protects against

- `parallel-implementation-conflict` — never dispatch >1 implementation subagent on overlapping files
- `missed-review-gate` — Critical issue unfixed → next task halted, not silently advanced
- `premature-parallelization` — forking tasks with temporal dependencies; Step 1 of FORK_JOIN rejects
- `vertical-delegation-trap` — sub-agents spawning sub-agents; horizontal split only
- `context-bloat-on-merge` — dumping raw sub-agent output into orchestrator; aggregate via compressed YAML
- `agent-off-scope-refactor` — missing "Do NOT change X" constraint; agent prompt rules enforce
- `fix-subagent-makes-new-bug` — agent lacks context; pass full original issue, not just symptom

## Garbage Ledger

| Failure | Cause | Fix |
|---|---|---|
| Agents edit same file, conflicts | Tasks not truly independent | Switch to Sequential mode |
| Subagent goes off-scope, refactors everything | Missing "Do NOT change X" constraint | Always add explicit constraints to agent prompt |
| Critical issue skipped, next task breaks | Missed review gate | Enforce: no next task until Critical fixed |
| Parallel agents interfere via shared state | Wrong mode chosen | Use Sequential; SADD requires genuine independence |
| Fix subagent makes new bug | Agent lacks context | Pass full original issue description, not just symptom |
| Premature parallelization (tests before API done) | Temporal dependencies ignored | Step 1 of FORK_JOIN enforces non-overlapping boundaries |
| Vertical delegation trap | Sub-agents spawning sub-agents | Horizontal split only; recursive spawning structurally forbidden |

## Why this skill exists

Direct evidence: the bulk-subagent pattern proven on 2026-05-15 (Tier 1 collapse wave) and re-validated 2026-05-15 across 4 collapse waves (Docs-and-Workflow audit, 7 Tier 1 collapses, 27 fake chains). Without a codified protocol: orchestrators dispatch overlapping agents (conflicts), skip review gates (Critical bugs leak), or recurse (context blows up). This skill IS the safety contract — fresh subagent per task + code review between tasks + bounded parallel + atomic-commit-per-task.

## ADDENDUM A — Fork/Join Pattern (merged from parallel-subagent-dispatcher.md v2.0, 2026-04-18)

**Mode 4: Fork/Join Parallel Dispatch** — Use when a complex task has strictly non-overlapping modules (e.g., DB schema, frontend component, unit tests). Steps are encoded verbatim in the FORK_JOIN branch of the Protocol above; this addendum preserves the original motivation and ledger.

### Original step text (preserved verbatim)

1. **Decompose (Sibling Decomposition):** Identify strict non-overlapping boundaries. Tasks with temporal dependencies CANNOT be parallelized.
2. **Formulate Sub-Prompts:** Highly specific, isolated instructions per agent. Never inject the parent's full context — pass only what the sub-task needs.
3. **Fork (Dispatch):** Trigger parallel execution via background tool calls.
4. **Join (Await):** Wait silently. Report in Caveman Mode: `dispatch: [ui, db] | status: running`
5. **Aggregate:** Merge outputs using `context-compression-protocol` YAML blocks only. Never dump raw logs into orchestrator context.

### Fork/Join Garbage Ledger

- **Premature Parallelization** — forking tasks with temporal dependencies (e.g., tests before API is finalized). Fix: Step 1 enforces non-overlapping boundaries.
- **Vertical Delegation Trap** — sub-agents spawning more sub-agents recursively. Fix: horizontal split only; recursive spawning is structurally forbidden.
