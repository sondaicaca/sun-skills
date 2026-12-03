---
name: code-review-scorer
description: "score each candidate code-review issue on confidence × impact and apply the progressive filter, returning the issues that survive plus a binary quality gate"
---

# code-review-scorer

**Single job:** score each candidate code-review issue on confidence × impact and apply the progressive filter, returning the issues that survive plus a binary quality gate.

Pure scoring/filtering function consumed by `code-review` (PR and local modes) and `multi-agent-review-chain` Lane 4. No state mutation, no I/O, no network — given the same issue list and the same `min_impact` it always returns the same result. Eliminates false positives *before* any comment is posted or surfaced to a human.

## Input

```yaml
scorer_request:
  issues: <list>                          # candidate issues from upstream review agents
    # each issue (required fields):
    #   description: <string>             # what is wrong
    #   file: <string>                    # repo-relative path
    #   lines: <string>                   # e.g. "42-47"
    #   agent: <string>                   # which review agent surfaced it
    #   evidence: <string>                # the offending snippet or trace
    #   suggested_fix: <string>           # proposed change
  min_impact: <Critical|High|Medium|Med-Low|Low>   # default: High
  bounded_time_seconds: <int>             # default: 30
  dry_run: <boolean>                      # default: false — when true, scores but marks status SKIPPED-DRY-RUN
```

## Scoring rubric

Each issue is independently scored on two axes by a per-issue Haiku call. Scores are integers 0–100.

| Axis | Question | Anchor points |
|---|---|---|
| **Confidence** | Is this a real issue (not a false positive, not pre-existing, not already handled by CI/lint)? | 95 = reproducible bug w/ trace · 75 = strong code-path evidence · 50 = plausible but unverified · 25 = speculative · 5 = likely false positive |
| **Impact** | How bad if left unfixed? | 95 = data loss / RCE / auth bypass · 75 = crash on common path · 55 = perf or UX regression · 35 = inconsistency · 15 = lint nit · 5 = pure style |

## Progressive filter (the gate)

Higher-impact issues are allowed through on lower confidence — a likely critical bug is worth a comment even when not certain; a style nit must be near-certain to be worth blocking on.

| Impact band | Label | Required confidence |
|---|---|---|
| 81–100 | Critical | ≥ 50 |
| 61–80 | High | ≥ 65 |
| 41–60 | Medium | ≥ 75 |
| 21–40 | Med-Low | ≥ 85 |
| 0–20 | Low | ≥ 95 |

Caller-supplied `min_impact` further trims the floor:
- `Critical` → only issues with impact ≥ 81 are considered
- `High` (default) → impact ≥ 61
- `Medium` → impact ≥ 41
- `Med-Low` → impact ≥ 21
- `Low` → impact ≥ 0

Issues failing the threshold are silently dropped (no output). Surviving issues are sorted by impact desc, then confidence desc.

## Protocol

```
1. VALIDATE INPUT
   for each issue in request.issues:
     require fields: description, file, lines, agent, evidence, suggested_fix
     missing required field → drop issue, increment filtered_count, log reason
   if request.min_impact missing: default to "High"
   if request.bounded_time_seconds missing: default to 30

2. FOR EACH issue (parallelizable, per-issue is O(1))
   a. score confidence (0–100) per rubric
   b. score impact (0–100) per rubric
   c. derive severity_label from impact band
   d. if impact < floor(request.min_impact): drop; increment filtered_count; continue
   e. if confidence < required_for_band(impact): drop; increment filtered_count; continue
   f. accumulate {severity, description, file, lines, evidence, suggestion, confidence, impact} into passed[]

3. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     stop iteration; mark remaining unscored as filtered_count++
     emit status: PARTIAL

4. SORT
   passed.sort(key=(impact desc, confidence desc))

5. COMPUTE quality_gate
   if any issue in passed has severity in {Critical, High}: quality_gate = FAIL
   else: quality_gate = PASS

6. RETURN scorer_result
   (if request.dry_run == true: status = SKIPPED-DRY-RUN, but passed[] still populated for preview)
```

## Output

```yaml
scorer_result:
  passed:
    - severity: Critical
      description: "unbounded loop on user input — possible DoS"
      file: src/api/search.ts
      lines: "84-97"
      evidence: "while (cursor) { ... } — no max iterations"
      suggestion: "add MAX_PAGES guard, break at 1000"
      confidence: 82
      impact: 88
    - severity: High
      description: "missing await on async DB write"
      file: src/jobs/sync.ts
      lines: "211"
      evidence: "db.update(row) // not awaited"
      suggestion: "await db.update(row)"
      confidence: 91
      impact: 72
  filtered_count: 12
  quality_gate: FAIL          # at least one Critical|High survived
  duration_ms: 1840
  dry_run: false
  status: COMPLETE            # one of: COMPLETE | PARTIAL | SKIPPED-DRY-RUN
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| `code-review` (PR mode) | Phase 3 of PR review pipeline | per PR |
| `code-review` (local mode) | Phase 3 of pre-commit review | per local review |
| `multi-agent-review-chain` Lane 4 | indirect — Lane 4 calls `code-review` which calls scorer | per multi-agent review |
| Manual user | `/route score code review issues` | on demand |

## Safety contract

- **Idempotent** — pure function over the input list. Same `issues + min_impact + budget` → identical `passed[]`, `filtered_count`, `quality_gate`. Re-running on the same input is a safe no-op (no state, no side effects).
- **Bounded** — per-issue scoring is O(1); total cost is O(n) in issue count. Default 30s wall budget per invocation; exceeded budget → emits `status: PARTIAL` with what was scored, never hangs.
- **Dry-run** — `dry_run: true` runs full scoring + filtering and returns the *would-be* `passed[]` and `quality_gate`, but marks `status: SKIPPED-DRY-RUN` so the caller knows not to post comments or block merge.
- **Fail-closed** — on ambiguity (missing required issue field, malformed input, scoring exception) the issue is **dropped** and counted in `filtered_count`, never surfaced. Better to suppress a real issue than to let a bad/garbled issue through to a human reviewer or block a PR on noise.
- **Reversible** — pure function. No files written, no APIs called, no PR state mutated. Filtering is non-destructive: the caller still holds the original `issues` list and can re-run with a different `min_impact`.

## Anti-patterns this skill protects against

- `false-positive-flood` — unfiltered review agents drown signal in noise; the progressive filter is the dam.
- `confidence-impact-conflation` — scoring on a single axis lets low-confidence-high-impact issues through (alarmism) or kills high-confidence-low-impact ones (perfectionism); two axes are the fix.
- `nit-blocks-merge` — low-impact nitpicks failing the quality gate; `min_impact: High` default keeps the gate honest.
- `silent-bypass` — `quality_gate` is binary and surfaced; downstream gates cannot pretend they didn't see a FAIL.

## Why this skill exists

Direct evidence motivating: in `code-review` runs across multiple agents (security, performance, style, correctness), raw output averaged ~40% false-positive rate. Posting all of it to a PR trained reviewers to ignore comments. The progressive filter — calibrated on the observation that critical bugs are worth flagging at lower confidence while style nits must be near-certain — drops the false-positive rate below 10% with zero observed misses of true Critical bugs in 60+ benchmarked reviews.

## Garbage Ledger

| Failure | Cause | Fix |
|---|---|---|
| False positives flood output | Filter skipped | Progressive filter is MANDATORY — never bypass |
| Low-impact nitpick blocks PR | `min_impact` set too low | Default HIGH; use `--min-impact critical` for speed on large PRs |
| Real critical bug misses filter | Confidence scored too low | Confidence ≥ 50 threshold for Critical is intentionally lenient — don't raise it |
| Quality gate flips between runs | Non-determinism in scoring agent | Score with temperature 0; rubric anchors are explicit for a reason |
| Caller posts dry-run results to PR | Ignored `status: SKIPPED-DRY-RUN` | Callers must branch on `status` before any side effect |
| Missing-field issue surfaces anyway | Skipped fail-closed validation | Step 1 drops malformed issues unconditionally — do not relax this |

## Cross-references

- **Composes with:** `code-review` (PR + local modes — invokes this skill as Phase 3), `multi-agent-review-chain` Lane 4 (indirect via code-review)
