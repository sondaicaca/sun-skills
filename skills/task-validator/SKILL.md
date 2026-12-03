---
name: task-validator
description: "verdict whether each task in a list passes the four atomicity checks (single verb · testable AC · session-sized · no hidden deps)"
---

# task-validator

**Single job:** verdict whether each task in a list passes the four atomicity checks (single verb · testable AC · session-sized · no hidden deps).

This skill is the gate between `task-decomposer` (which produces the list) and `tdd-protocol` (which executes it). It does not rewrite tasks — it returns a structured verdict plus split suggestions for any task that fails. The decomposer or the user applies the rewrite.

## Input

```yaml
validator_request:
  task_list:                            # required
    - task_id: <string>
      verb: <string>                    # the action verb(s) of the task
      acceptance_criteria: <string>     # how "done" is decided
      estimated_complexity: <1-5>       # decomposer's estimate
      depends_on: <list>                # explicit deps, may be []
      raw: <string>                     # original task text
  session_time_budget_minutes: <int>    # optional — default 90; complexity>3 fails session-sized
  bounded_time_seconds: <int>           # default 30 — total budget across all tasks
  dry_run: <boolean>                    # default false; no side effect either way (skill is pure)
```

## Checks (policy — fixed)

Each task is run through all four checks. Any single fail flags the task. All checks pass → `status: ok`.

| Check | Fail condition | Suggested fix surfaced in `split_suggestion` |
|---|---|---|
| Single verb | `verb` contains " and " / " then " / 2+ imperative verbs | split into one task per verb, preserve order |
| Testable AC | `acceptance_criteria` empty / contains "works" / "is good" / "looks right" with no measurable signal | rewrite AC as observable pass/fail (output equals X · test Y returns green · file Z exists) |
| Session-sized | `estimated_complexity > 3` OR task references >1 module/file/system | split along the seam (per module / per file / per system) |
| No hidden deps | task text mentions prerequisite work not present in `depends_on` (regex: "after ", "once ", "assuming ", "requires ") | add the missing dependency explicitly, or split off the prereq as its own task |

Policy is hard-coded — no per-call overrides. If thresholds need to change, edit this skill and bump version.

## Protocol

```
1. PARSE
   validate request shape; on schema error return status: SKIPPED with reason

2. FOR EACH task IN task_list:
   a. run CHECK 1 (single verb)
   b. run CHECK 2 (testable AC)
   c. run CHECK 3 (session-sized)
   d. run CHECK 4 (no hidden deps)
   e. if all pass:
        append {task_id, status: ok} to validated_tasks
      else:
        for each failed check:
          append {task_id, reason: <check-name>, split_suggestion: <per table>} to flagged_tasks
        append {task_id, status: flagged} to validated_tasks

3. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     stop iteration; emit PARTIAL validator_result with what was scored

4. TALLY
   pass_count = count(status == ok)
   fail_count = count(status == flagged)
   verdict =
     PASS    if fail_count == 0
     FAIL    if fail_count > 0 and status == COMPLETE
     PARTIAL if status == PARTIAL

5. LOG
   write summary to learning-from-history (counts only; no task content)

6. RETURN validator_result
```

## Output

```yaml
validator_result:
  validated_tasks:
    - { task_id: T1, status: ok }
    - { task_id: T2, status: flagged }
  flagged_tasks:
    - task_id: T2
      reason: single-verb
      split_suggestion: "split into T2a 'parse config' and T2b 'apply config'"
    - task_id: T2
      reason: session-sized
      split_suggestion: "complexity 4 — split along module seam (parser / applier)"
  pass_count: 1
  fail_count: 1
  verdict: FAIL
  duration_ms: 41
  dry_run: false
  status: COMPLETE
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| `task-decomposer` (downstream) | auto-invoke once a task list is produced | every decomposition |
| `tdd-protocol` (gate) | refuse to execute a list whose `verdict != PASS` | every execution start |
| `scope-arbiter-protocol` | when scope sanity-check escalates to atomicity review | on demand |
| Manual user | `/route validate-tasks` or "validate this task list" | on demand |

## Safety contract

- **Idempotent** — same `task_list` → same `validator_result`. The skill reads input and emits a verdict; it does not mutate the list. Re-running is a free no-op.
- **Bounded** — default 30s total budget per invocation. Budget exceeded → emits `status: PARTIAL` with what was scored so far, never hangs.
- **Dry-run** — `dry_run: true` is identical to `dry_run: false` because the skill has no side effects beyond logging counts. Provided for contract uniformity.
- **Fail-closed** — on schema error or unknown verb-set the skill returns `status: SKIPPED` with `verdict: FAIL` and the offending `task_id`. Downstream (`tdd-protocol`) refuses to execute on SKIPPED, by contract.
- **Reversible** — no mutating effects. Verdict is advisory to upstream callers; only `tdd-protocol`'s gate is enforcement.

## Anti-patterns this skill protects against

- `compound-task-execution` — multi-verb tasks that look small but hide N units of work
- `untestable-acceptance` — tasks marked "done" with no observable signal (the source of "works on my machine" regressions)
- `oversized-session-task` — complexity-4+ items dropped into a single TDD cycle, blowing the session budget
- `hidden-prerequisite` — tasks that silently assume earlier unstated work, producing mid-execution stalls
- `verdict-bypass` — `tdd-protocol` executing a non-PASS list (enforced by `tdd-protocol`'s gate, surfaced by this skill's structured verdict)

## Why this skill exists

Direct evidence: `task-decomposer` (now an Output skill) produces task lists, but its output was being handed straight to `tdd-protocol` with no atomicity verdict. Two failure shapes recurred — compound tasks ("parse and apply config") that exploded mid-cycle, and tasks with "works correctly" as their acceptance criteria, which had no objective close condition. A gate that returns a *structured* PASS/FAIL plus per-task split suggestions is what the downstream skills need. A skill that rewrites the list silently would couple decomposition to validation; keeping the rewrite with the decomposer and the verdict here keeps the boundary clean.

## Cross-references

- **Composes with:** `task-decomposer` (upstream producer), `tdd-protocol` (downstream consumer that enforces the verdict), `scope-arbiter-protocol` (escalates to this skill on scope ambiguity)
