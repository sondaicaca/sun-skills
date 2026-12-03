---
name: performance-analyzer
description: "scan a PR_DIFF for performance regressions across three deterministic passes (code-level hot paths · architectural fan-out · runtime/infra pressure) and emit one"
---

# performance-analyzer

> **Runtime-agnostic** — output is a portable PERF_VERDICT over a diff (read-only, `api: none`), usable with any LLM including a local model (Ollama/LM-Studio); no hosted dependency.

**Single job:** scan a PR_DIFF for performance regressions across three deterministic passes (code-level hot paths · architectural fan-out · runtime/infra pressure) and emit one structured PERF_VERDICT consumable by `multi-agent-review-chain` ESCALATOR.

System skill in the Quality Gate category. Specialist replacement for generic `code-review` in Lane 2 of `multi-agent-review-chain`. Catches systematic patterns a general reviewer misses: N+1, retry storms, fan-out, GC pressure, connection pool starvation. Never mutates the PR — emits typed verdicts only. Model_tier B per pre-declared lane contract.

## Input

```yaml
performance_analyzer_request:
  pr_diff: <PR_DIFF>                       # required; scoped to changed files only
  passes: [code, architecture, runtime]    # default all three; user can subset
  bounded_time_seconds: <int>              # default 45 (matches Lane 2 budget)
  dry_run: <boolean>                       # default false; true = enumerate findings without analysis
  block_severity_threshold: <str>          # default "CRITICAL"; below threshold = REVISE not BLOCK
  benchmark_threshold: <str>               # default "HIGH"; findings at-or-above suggest a benchmark
```

## Pass Catalog

Three deterministic passes. Each is independent; user can subset via `passes:`. Findings accumulate; severity rolls up to verdict at the end.

| Pass | Scope | What it catches |
|---|---|---|
| **code** | Per-changed-file line scan | Algorithmic complexity (nested loops over inputs), N+1 query shapes, allocation in hot loops, blocking I/O on async path, unnecessary clones/copies, missing indexes on new query patterns, regex catastrophic backtracking |
| **architecture** | Diff + cross-file refs | Fan-out (one entrypoint → N downstream calls), retry storms (sync retry with no backoff), missing caching layer where call signature implies repeat reads, missing circuit breaker on external call, service-boundary chattiness (4+ round-trips per user action) |
| **runtime** | Configuration + runtime contracts | GC pressure (unbounded caches, growing collections without TTL), connection pool sizing vs concurrency (Little's Law), container memory cap vs heap headroom, thread / event-loop saturation, DB connection limit vs worker count, utilization headroom (ρ→1 latency cliff), coordinated omission in benchmarks |

## Anti-Pattern Registry (deterministic match table)

The analyzer recognizes these patterns mechanically. The list IS the technical lever — a generic reviewer "uses judgment"; this skill enumerates.

| ID | Pass | Pattern | Severity floor |
|---|---|---|---|
| P-CODE-01 | code | `for x in collection: db.query(...)` (N+1 ORM lazy-load shape) | HIGH |
| P-CODE-02 | code | `for x in a: for y in b: ...` where `a`, `b` are unbounded inputs (function params, DB/API results — NOT module-level constants or literals) | MEDIUM |
| P-CODE-03 | code | Synchronous I/O on an async function signature | HIGH |
| P-CODE-04 | code | New regex with nested quantifiers (`(a+)+`, `(a*)*` shape) | HIGH |
| P-CODE-05 | code | Allocation in a hot loop (object creation per iteration on a known-hot path) | MEDIUM |
| P-CODE-06 | code | Defensive copy of a large structure on every call | LOW |
| P-ARCH-01 | architecture | Loop calling an external service per item (fan-out N=collection.length) | CRITICAL |
| P-ARCH-02 | architecture | Synchronous retry with no exponential backoff or jitter | HIGH |
| P-ARCH-03 | architecture | New cache layer missing TTL or eviction policy | HIGH |
| P-ARCH-04 | architecture | External call inside a critical-path transaction (extends lock window). "External" = HTTP / RPC / queue / cache to a service outside the current process — NOT local-DB writes, in-process method calls, or audit-log writes | HIGH |
| P-ARCH-05 | architecture | Missing circuit breaker / timeout on a new external dependency | MEDIUM |
| P-ARCH-06 | architecture | 4+ sequential round-trips to render one user-facing response | MEDIUM |
| P-RUN-01 | runtime | Unbounded in-memory collection (Set/Map/List that only grows) | CRITICAL |
| P-RUN-02 | runtime | Connection pool size < `worker_count × queries_per_request` floor. Size from Little's Law: max in-flight = throughput λ × latency target W; an under-floored pool serializes and inflates W | HIGH |
| P-RUN-03 | runtime | Container memory limit < (heap_max + non_heap + native_buffers) | HIGH |
| P-RUN-04 | runtime | Event loop blocking call (CPU-bound work invoked *directly* from an async/Promise handler — NOT through a worker-pool offload primitive like `runOnWorkerThread`, `worker_threads.spawn`, `asyncio.to_thread`) | HIGH |
| P-RUN-05 | runtime | Thread-pool exhaustion shape (await inside fixed-size pool with downstream awaits) | MEDIUM |

Findings outside this table are surfaced as `pattern: UNCATEGORIZED` with severity MEDIUM and a recommendation to register the pattern if recurring.

## Protocol

```
0. COST + DRY-RUN GATE
   if dry_run:
     emit dispatch plan listing each pass and which files will be scanned
     RETURN status=SKIPPED
   call cost-tracker pre-flight (model_tier=B, est=1 call)
   if cost-tracker = DEFERRED|BLOCKED: RETURN status=SKIPPED with reason

1. FOR EACH pass in request.passes (default [code, architecture, runtime])
   a. start pass timer
   b. scan pr_diff against pass's anti-pattern subset (see Pass Catalog + Registry)
   c. FOR EACH match:
      - extract location (file:line), evidence (the matching snippet),
        pattern ID from registry, recommendation (per-ID template), severity (floor)
      - append to findings[]
   d. if elapsed > (bounded_time_seconds / pass_count):
      mark pass PARTIAL; break; continue to next pass

2. IDENTIFY HOT PATHS
   from findings with severity >= HIGH, extract symbols (file:function)
   emit hot_paths[] — distinct symbols sorted by finding count

3. BENCHMARK SUGGESTIONS
   FOR EACH finding with severity >= request.benchmark_threshold:
     if pattern.benchmark_needed (P-CODE-01, P-CODE-05, P-ARCH-01, P-RUN-01, P-RUN-04):
       append `"<file:line> <pattern_id> — measure before/after"` to benchmark_needed[]

4. ROLL UP VERDICT
   max_severity = max(f.severity for f in findings) else NONE
   if max_severity >= request.block_severity_threshold: verdict = BLOCK
   elif max_severity >= MEDIUM: verdict = REVISE
   else: verdict = PASS
   NOTE: per multi-agent-review-chain Step 2, BLOCK never propagates — ESCALATOR
         converts it to REVISE. This skill emits the unfiltered verdict; the chain
         applies its own override hierarchy.

5. SUMMARY LINE
   "<verdict> · <N findings> · top: <highest-severity-pattern> at <location>"

6. LOG
   if any finding has severity >= HIGH:
     log to learning-from-history with {pr_id, pattern_ids, verdict}
     # feeds the dream cycle Phase 3.5 classifier — repeat patterns become
     # candidates for new pre_commit checks

7. RETURN PERF_VERDICT
```

## Output

```yaml
perf_verdict:
  verdict: PASS | REVISE | BLOCK
  severity: NONE | LOW | MEDIUM | HIGH | CRITICAL
  findings:
    - pass: code | architecture | runtime
      pattern: <P-XXX-NN | UNCATEGORIZED>
      location: <file:line>
      severity: LOW | MEDIUM | HIGH | CRITICAL
      evidence: <one-line snippet>
      recommendation: <one-line fix or measurement step>
      blocking: <bool>          # true iff pattern severity >= block_severity_threshold
  hot_paths:
    - symbol: <file:function>
      justification: <count and worst pattern at that symbol>
  benchmark_needed:
    - "<file:line> <pattern_id> — measure before/after"
  summary: <one-line summary>
  duration_ms: <int>
  dry_run: <bool>
  status: COMPLETE | PARTIAL | SKIPPED
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| `multi-agent-review-chain` Lane 2 | Auto-dispatch when chain runs (replaces `code-review` for Lane 2) | Per PR review |
| `pre-commit-verify-chain` (advisory) | Optional gate before commit | Per commit |
| Manual user | `/route perf-review` or "analyze performance of this PR" | On demand |
| Scheduled audit | Nightly perf-regression sweep over recent merges | Nightly |

## Safety contract

- **Idempotent** — same `pr_diff` + same `passes` produces the same `findings[]`. Pattern matching is deterministic against the registry. Re-running over the same diff is a safe no-op.
- **Bounded** — default 45s total (matches Lane 2 timeout in `multi-agent-review-chain`). Per-pass budget = `bounded_time_seconds / pass_count`. Exceeds budget → that pass emits PARTIAL; remaining passes continue.
- **Dry-run** — `dry_run: true` returns the dispatch plan (passes to run, files to scan, registry patterns active) without scanning. Always SKIPPED, never PASS.
- **Fail-closed** — parse-error on diff, missing required pass module, or budget exhaustion → emit PARTIAL with `status=PARTIAL` and the partial findings collected so far. Never silently emits PASS on incomplete analysis. The ESCALATOR upstream treats PARTIAL as "lane did not vote" — equivalent to a non-blocking timeout per chain contract.
- **Reversible** — read-only over the diff and source files; emits structured verdict only. Zero mutations to PR, files, or system state. Trivially reversible (discard the verdict).

## Anti-patterns this skill protects against

- `generic-code-review-for-perf` — Lane 2 currently runs `code-review (mode: local)`, which scores style + obvious bugs but does not systematically enumerate perf patterns. This skill replaces it with a registered pattern matcher.
