---
name: debugger-silent-failure
description: "decide whether a no-error operation silently failed, and hand the visible symptom off to debugger-5whys-trace"
---

# debugger-silent-failure

**Single job:** decide whether a no-error operation silently failed, and hand the visible symptom off to `debugger-5whys-trace`.

Owns the silent-failure probe used by `sentinel-debugging-matrix`. Output is a verdict envelope consumed by the orchestrator — not a deliverable a human copies out. Probing is bounded, reversible, and fail-closed: when in doubt, the verdict is `SILENT_FAILURE` and the case is handed off, never quietly closed.

## Input

```yaml
silent_failure_request:
  operation: <string>                  # what was run (command, function, pipeline step)
  expected: <string>                   # what should have happened (observable, not vague)
  observed: <string>                   # what was observed (or "nothing")
  artifacts:                           # optional pointers the probe can read
    logs: <path or null>
    exit_code: <int or null>
    output_path: <path or null>
  bounded_time_seconds: <int>          # default 60; total probe budget
  dry_run: <boolean>                   # default false; true = report probe plan, do not write instrumentation
  max_probes: <int>                    # default 3; cap on instrumentation points added
```

## Protocol

```
1. CONFIRM-RAN
   inspect artifacts.logs / artifacts.exit_code / artifacts.output_path mtime
   if no evidence the operation executed:
     emit verdict = NO_FAILURE (operation never ran)
     handoff = {skill: "invocation-fault-handler", L0_symptom: "operation did not execute"}
     RETURN  # the problem is invocation, not the operation

2. PLAN-PROBES
   choose at most request.max_probes instrumentation points, starting at the
   OUTPUT BOUNDARY (closest to where the wrong/missing result manifests).
   probe types allowed: print | logging.debug | assert | boundary file-write
   if dry_run == true:
     emit instrumentation_added = <planned probes>, verdict = INCONCLUSIVE
     RETURN  # no writes performed

3. INSTRUMENT
   FOR EACH planned probe:
     a. record original file + line in instrumentation_added (for Step 5 rollback)
     b. insert probe
   re-run the operation once with probes active

4. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     stop probing; jump to Step 5; emit PARTIAL verdict = SILENT_FAILURE
     handoff L0_symptom = "probe budget exceeded — treat as silent failure"
     # FAIL-CLOSED: inconclusive == suspect

5. CLASSIFY
   read probe output:
     a. probe fires AND value wrong   -> verdict = SILENT_FAILURE
        handoff = {skill: "debugger-5whys-trace", L0_symptom: "wrong value at <probe-site>"}
     b. probe does NOT fire           -> move probe one step upstream
        if max_probes already used    -> verdict = SILENT_FAILURE
        handoff L0_symptom = "control flow does not reach output boundary"
     c. probe fires AND value correct -> verdict = NO_FAILURE
        handoff = null
        (the operation worked — caller's expectation was wrong)
     d. ambiguous / partial           -> verdict = SILENT_FAILURE (fail-closed)
        handoff L0_symptom = "probe inconclusive — treated as silent failure"

6. REVERT
   FOR EACH probe in instrumentation_added:
     restore original file/line
   verify reverted state matches pre-Step-3 hash
   if revert fails for any probe:
     status = PARTIAL; surface revert failure (do NOT leave probes in code)

7. LOG
   write summary to learning-from-history

8. RETURN silent_failure_verdict
```

## Output

```yaml
silent_failure_verdict:
  operation: "etl_run --target=prod"
  ran: true
  expected: "12,400 rows written to staging.events"
  observed: "0 rows; no error; exit 0"
  instrumentation_added:
    - {file: "etl/load.py", line: 142, probe: "logging.debug(f'rows={len(batch)}')", reverted: true}
  verdict: SILENT_FAILURE
  handoff:
    skill: debugger-5whys-trace
    L0_symptom: "wrong value at etl/load.py:142 — len(batch)=0 prior to write"
  duration_ms: 4180
  dry_run: false
  status: COMPLETE
```

`verdict` is one of a fixed enum: `SILENT_FAILURE | NO_FAILURE | INCONCLUSIVE` (INCONCLUSIVE only surfaces when `dry_run: true`).
`status` is one of: `COMPLETE | PARTIAL | SKIPPED`.

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| `sentinel-debugging-matrix` | router classifies symptom as "no visible error" | per debug session |
| `debugger-5whys-trace` | upstream trace hits "operation appeared to run but…" | as escalation step |
| Manual user | `/route silent-failure` or "no error but wrong output" | on demand |

## Safety contract

- **Idempotent** — the probe inspects artifacts and adds bounded, additive instrumentation tracked in `instrumentation_added`. Running twice on the same operation produces the same verdict; Step 6 always reverts to the pre-probe state (hash-verified), so the second run starts from the same baseline as the first.
- **Bounded** — default 60s total budget (`bounded_time_seconds`); `max_probes` default 3. Exceeding either emits `PARTIAL` with `verdict = SILENT_FAILURE` and a handoff — never hangs, never loops.
- **Dry-run** — `dry_run: true` returns the planned `instrumentation_added` and `verdict = INCONCLUSIVE` without writing a single probe. Use to preview where instrumentation would land before touching source.
- **Fail-closed** — when probes are inconclusive, ambiguous, or budget-exhausted, the verdict is `SILENT_FAILURE` and the case is handed off to `debugger-5whys-trace`. The skill never returns `NO_FAILURE` on uncertainty — that would be the exact silent failure it exists to catch.
- **Reversible** — every probe added in Step 3 is recorded with file + line + original content and reverted in Step 6. Revert failure raises `PARTIAL` status and surfaces the residual probe location; the skill will not silently leave instrumentation in production paths.

## Anti-patterns this skill protects against

- `silent-failure-greenlight` — orchestrator marks a suspect operation as healthy because no error fired; this skill's fail-closed default prevents that.
- `probe-pollution` — debug prints shipped to production; Step 6 + reversible contract prevent it.
- `instrument-the-wrong-path` — probes added to code that never executes; Step 1 (CONFIRM-RAN) gates against this before any write.
- `over-instrumentation` — 20 prints, unreadable output; `max_probes` cap (default 3) and output-boundary-first heuristic prevent it.
- `swallowed-exception-blindspot` — try/except that hides errors; assert-type probes at the boundary surface the suppressed failure.

## Why this skill exists

Direct evidence motivating: recurring class of failures where a script exits 0, writes no output, and the orchestrator treats it as success. Silent corruption and half-applied changes are the most expensive failure shape because they propagate downstream before anyone notices. The original `debugger-silent-failure` (v1.0.0) was a free-form procedure; converting it to a system-skill with a verdict envelope lets `sentinel-debugging-matrix` consume it deterministically and lets the fail-closed default protect every caller — not just the ones whose author remembered to handle ambiguity.

## Cross-references

- **Consumed by:** `sentinel-debugging-matrix` (verdict envelope drives matrix routing)
- **Hands off to:** `debugger-5whys-trace` (every SILENT_FAILURE verdict carries an L0 symptom)
- **Sister probes in matrix:** `debugger-5whys-trace` (visible-error path), `debugger-anti-thrash` (loop/restart symptoms)
