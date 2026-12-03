---
name: spec-driven-dev
description: "Turns a rough idea into a validated design spec, phased task plan, and TDD-enforced implementation protocol."
---

# spec-driven-dev

Turn a rough idea or prompt into a **complete, production-ready engineering package**: a validated design spec, a phased task plan with acceptance criteria, and a TDD-enforced implementation protocol. Standalone — produces the full package alone; optionally composes with `tdd-protocol` and `parallel-subagent-dispatcher` when those are available.

> **Tier A — claude-opus.** Architecture reasoning, trade-off analysis, and quality-gate judgment. Multi-phase planning needs depth, not throughput.

**The job this skill exists to do well:** most engineering output is thin because the model writes code before understanding what to build, then writes tests after to confirm the code it already wrote. This skill is opinionated about *discipline* — it enforces the **TDD Iron Law** (no production code without a failing test first), it produces a real design spec before any task list, and it never lets a perfect 5.0/5.0 judge score pass unchallenged (perfection is a hallucination). If the output could have been written without knowing the specific feature, the codebase, or the risk profile — it failed.

---

## When to use / when not to

**Use it** whenever the user wants to plan a feature, design before coding, refine a task spec, brainstorm an approach, or implement with quality gates — even casually ("how should I build X", "spec this out", "what's the right approach for Y", "TDD this feature"). Especially:

- Any feature where requirements are ambiguous, multi-file, or expensive to reverse
- Before dispatching parallel sub-agents — they need a spec to work from
- Any task involving migrations, schema changes, security boundaries, or auth

**Don't use it** for: pure spike/exploration work (→ `hermes-spike-protocol`), reviewing an existing PR (→ `code-review-pr`), debugging an existing error (→ `sentinel-debugging-matrix`), or 5-minute tweaks where TDD overhead exceeds the change cost.

---

## Workflow

**Step 1 — Lock the brief.** Collect: idea, mode, codebase context, risk level, team shape. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on missing `codebase_context` — read recent commits and relevant files yourself, then proceed. Never stall on missing `risk_level` — default to `medium` and note it.

**Step 2 — Route to mode.** `brainstorm` → Track A (idea → design spec). `plan` → Track B (draft spec → implementation-ready task plan). `implement` → Track C (spec → production code via TDD). `full` → run A → B → C in sequence.

**Step 3 — Brainstorm if needed (Track A).** Generate 6 approaches with trade-offs (3 high-probability + 3 diverse), lead with the recommended option, validate in 200–300 word sections, apply YAGNI ruthlessly.

**Step 4 — Plan if needed (Track B).** Run the 6-phase plan workflow with LLM-as-Judge gates. Phase 2 runs in parallel (research + codebase + business). Threshold 3.5/5.0, max 3 iterations per phase, judge score of 5.0 rejected as hallucination.

**Step 5 — Implement if needed (Track C).** Enforce TDD Iron Law on every code change. Verify RED before any GREEN. Orchestrator never reads implementation outputs; sub-agents own implementation and verification.

**Step 6 — Quality check.** Run the checklist below. If any line fails, fix before delivery — never ship a package that fails its own checklist.

---

## Design craft (Track A — Brainstorm)

### Read before you ask

Before asking the user a single question, understand current project state: files, docs, recent commits, related modules. Half the questions a junior asks are answered by reading the repo for 90 seconds. Show the user you've read it — they'll trust your design more, and the design itself will be grounded.

### One question at a time

Never batch questions in the design phase. Each answer reshapes the next question. Multi-question messages cause the user to anchor on the easy one and skip the hard one — losing exactly the signal you need.

### The 6-approach generation rule

When the idea is clear enough to design, generate **six approaches** with explicit trade-offs:

- **First 3 — high-probability (>0.80).** The obvious, defensible choices a senior engineer would reach for. State the standard pattern, then the standard trade-offs.
- **Last 3 — diverse, lower-probability (<0.10).** Explore different regions of the solution space — different language, different topology, different boundary. These exist to surface assumptions baked into the obvious three. Most of the time the user picks one of the first three, but the diverse three are what prevent groupthink.

Always **lead with your recommended option** and explain *why* before listing the others. A 6-option list with no recommendation forces the user to do the work you should have done.

### Validate in 200–300 word sections

Long design docs get rubber-stamped or ignored. Present design sections of 200–300 words, ending each with *"Does this look right so far?"* before moving on. Course-corrections at section 1 are cheap; at section 6 they cascade.

### YAGNI ruthlessly

Strip every feature that isn't needed *now*. "We might want this later" is the most expensive sentence in software. If the user pushes back, ask: *"What concrete signal would tell us we need this?"* — if there isn't one, leave it out and add a `## Future considerations` note instead.

**Output of Track A:** a design document at `.specs/plans/<topic>.design.md`, committed to git, structured as:

```
# DESIGN — <topic>

## Problem
## Goals (must-have, in priority order)
## Non-goals
## Approaches considered (recommended first)
## Chosen approach + why
## Architecture sketch
## Risks + mitigations
## Open questions
## Future considerations (deferred)
```

---

## Plan craft (Track B — Draft Spec → Implementation-Ready)

### The 6-phase plan workflow

Refines a draft task into an implementation-ready plan through multi-phase processing with LLM-as-Judge gates. Run in this order; Phase 2 sub-phases run in parallel:

```
Phase 2 (parallel — dispatch ALL THREE in the same turn, then await):
  2a Research      → research-engine (sonnet) → Judge 2a
  2b Codebase      → code-explorer  (sonnet) → Judge 2b
  2c Business      → business-analyst (opus) → Judge 2c

Phase 3 — Architecture Synthesis → software-architect (opus) → Judge 3
Phase 4 — Decomposition          → tech-lead         (opus) → Judge 4
Phase 5 — Parallelize plan       → team-lead         (opus) → Judge 5
Phase 6 — Verifications design   → qa-engineer       (opus) → Judge 6

Promote: draft/<task>.md → todo/<task>.md
```

### Quality gate rules (and why)

- **Default threshold: 3.5/5.0.** Below this is real failure, not nitpicks. Above this is good enough to proceed — perfection is not the goal, forward motion with a quality floor is.
- **Default max iterations: 3 per phase.** After max iterations: **proceed automatically, log warning.** Never block indefinitely — a stuck planner is worse than an imperfect plan that gets fixed downstream.
- **Reject any judge score of 5.0/5.0.** Nothing is perfect. A 5.0 means the judge stopped looking. Reject and re-run with explicit instruction: *"find at least one concrete improvement"*.
- **Track consecutive max-iter warnings.** Two in a row is a yellow flag. Three in a row is a death-loop signal — trigger `death-loop-breaker` and surface to user, don't grind.

### Key flags

| Flag | Effect | When |
|---|---|---|
| `--fast` | 3 stages instead of 6, threshold 3.0 | Small, well-scoped tasks |
| `--one-shot` | No judges, single pass | Prototype / spike — explicitly accept the risk |
| `--continue [stage]` | Resume from a specific phase | Recovering from interruption |
| `--refine` | Git-diff-aware re-plan | Spec changed mid-build, re-plan only the deltas |

### Parallel dispatch — common failure

Phase 2 sub-phases run **in parallel**. The most common failure is launching them sequentially: 2a finishes, then 2b starts, then 2c starts. That triples wall-clock time. The fix is structural: dispatch all three `Task` calls in the same turn, then await all three results before judging.

**Output of Track B:** a task plan promoted from `draft/<task>.md` to `todo/<task>.md`, structured as:

```
# TASK — <name>

## Acceptance criteria (bullets, each independently verifiable)
## Architecture decisions (one paragraph per decision + chosen + why)
## Decomposition (numbered subtasks, each estimated, with dependencies)
## Parallelization map (which subtasks can run concurrently)
## Verification plan (per subtask: test approach, judge pattern, threshold)
## Out of scope
```

---

## Implementation craft (Track C — Spec → Production Code)

### TDD Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

If an implementer (sub-agent or otherwise) writes code before the test:

- Do **not** keep it as "reference"
- Do **not** adapt it while writing tests
- **Delete** it. Start over from the test.

The reasoning is mechanical, not religious: code-first means the test inevitably encodes whatever the code happened to do, which is not the same as encoding the requirement. Test-first forces you to write the requirement before you can write code that satisfies it.

### Verify RED is mandatory and non-skippable

After writing a test, run it and **confirm it fails with the expected failure message** — not a syntax error, not a passing green. The test must fail because the feature is missing. A test that passes immediately is testing existing behavior, not the new requirement. Fix the test before proceeding.

Paste the failure output into the task log. Reviewers should be able to see the RED state on demand.

### TDD rationalizations (reject all of these)

| Excuse | Why it fails |
|---|---|
| "Skip TDD for this quick fix" | Quick fixes without tests become permanent bugs — and the codebase has more "quick fixes" than features within 6 months. |
| "Write the test after — I know it works" | Untested fixes don't stay fixed. Test-first is the only way to *prove* it works against the requirement, not against itself. |
| "Multiple changes at once to save time" | Can't isolate what worked. When something breaks downstream, you have N suspects. Tests-first changes are 1 change = 1 test = 1 known cause. |
| "The test is too hard to write first" | Hard-to-test code is poorly designed code. Redesign the seam, don't skip the test. |
| "I watched it work manually" | Manual verification doesn't prevent regression. The next person who touches the code has no way to know what "working" means. |

### Orchestrator rules (non-negotiable)

When implementation is dispatched to sub-agents:

- **Read ONLY the task file** — never read implementation outputs or artifact files. The orchestrator must not become a second author.
- **ALL implementations done by sub-agents** via the `Task` tool.
- **ALL verifications done by sub-agents** — never self-verify. An author cannot judge their own work objectively.
- **Mark a step complete ONLY after judge PASS.** A complete step has a recorded judge verdict — not a vibe-check.

### Verification patterns

| Pattern | When to use | Configuration |
|---|---|---|
| **None** | Simple mechanical operations (mkdir, delete, format) | Skip verification |
| **Single Judge** | Non-critical artifacts | 1 judge, threshold 4.0/5.0 |
| **Panel of 2** | Critical artifacts (auth, money, migrations) | 2 judges, median voting, threshold 4.0–4.5/5.0 |
| **Per-Item** | Multiple similar items (CRUD endpoints, model fields) | 1 judge per item, run in parallel |

**Iteration loop:** Implement → Judge → FAIL → Fix → Judge → repeat until PASS or max iterations. After max iterations: proceed with warning, never block.

---

## Output format

Always deliver all six sections, in this order. Never deliver an outline in place of the full package.

```
## ENGINEERING PACKAGE — [feature name]

### 1. BRIEF
Idea · Mode · Risk level · Team shape · Codebase context summary

### 2. DESIGN SPEC (if mode includes brainstorm)
[full design document — Problem, Goals, Non-goals, Approaches, Chosen + why, Architecture, Risks, Open questions]

### 3. TASK PLAN (if mode includes plan)
[full task plan — Acceptance criteria, Architecture decisions, Decomposition, Parallelization, Verification plan, Out of scope]

### 4. IMPLEMENTATION PROTOCOL (if mode includes implement)
[ordered subtasks with: TDD test-first stub, RED verification step, GREEN implementation step, judge pattern, threshold, max-iter]

### 5. ANTI-PATTERN LEDGER
[which failure modes apply to this feature + how this plan prevents each]

### 6. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"plan this feature before coding: add per-user rate limits to the public API, with admin override"* — mode: full, risk_level: medium, team_shape: solo.

### 1. BRIEF
Idea: per-user rate limits on the public API, with admin override · Mode: full · Risk: medium (auth-adjacent, observable side effects, but reversible) · Team: solo · Codebase context: Flask app, JWT auth in `app/auth.py`, Redis already in use for sessions, no existing rate-limit middleware.

### 2. DESIGN SPEC

**Problem.** Public API endpoints are unprotected from abuse. A single misbehaving user (or compromised token) can degrade service for all others. Admins occasionally need to bypass limits (load testing, internal scripts) without disabling protection for everyone.

**Goals (priority order).** (1) Per-user request rate limits enforced at the API gateway boundary. (2) Configurable per-route limits. (3) Admin override via a role flag, not a separate endpoint. (4) Observable — every limit hit is logged and counted.

**Non-goals.** Per-IP limits (different threat model). Burst smoothing (token bucket only). Dynamic limit adjustment based on system load. Geographic rate limits.

**Approaches considered.**

*Recommended — A: Redis-backed sliding window middleware* (high-prob). Wrap each public route in a decorator that reads `user_id` from the JWT, increments a Redis key with TTL = window size, rejects with 429 if count > limit. Admin role short-circuits the check. **Why:** Redis is already in the stack, sliding window is more accurate than fixed-window for bursty traffic, decorator pattern matches existing auth pattern.

*B: API gateway native rate limiting* (high-prob). Move limits to Nginx/Cloudflare/etc. **Why not:** loses per-user granularity (gateway doesn't see JWT user_id without extra work), and admin override becomes infrastructure config instead of code.

*C: In-process token bucket* (high-prob). Per-process dict + lock. **Why not:** doesn't survive process restart, doesn't share across workers, will under-count under load.

*D: Cassandra/CRDT-based distributed counter* (low-prob). **Why not:** vastly more infra than needed; we're not at scale where Redis breaks.

*E: Postgres row-level locks* (low-prob). **Why not:** turns rate limiting into a DB hotspot — exactly backwards.

*F: Client-side rate limiting via signed quota tokens* (low-prob). **Why not:** clients can drop the token; enforcement must be server-side.

**Chosen: A.** Reuses Redis, matches existing decorator patterns, admin override is a 1-line role check.

**Architecture sketch.**
```
@rate_limit(per_minute=60)
def public_endpoint():
    ...
# Inside the decorator:
#   user_id = current_user.id from JWT
#   if current_user.has_role('admin'): return f(*args, **kwargs)
#   key = f"rl:{user_id}:{route}:{minute_bucket}"
#   count = redis.incr(key); redis.expire(key, 60)
#   if count > limit: abort(429, retry_after=...)
```

**Risks + mitigations.**
- Redis outage = open rate limits. **Mitigation:** fail-closed (reject on Redis error) is wrong — would take down API on Redis blip; fail-open with alarm is correct for this risk profile.
- Admin role overprivileged. **Mitigation:** log every admin bypass; alert on > N bypasses/hour by one admin.
- Clock skew across app servers. **Mitigation:** use Redis time, not local time, for the minute bucket key.

**Open questions.** Per-route limit defaults? (Propose: 60/min general, 10/min for write endpoints.) Retry-After header format — seconds or HTTP-date? (Propose: seconds — simpler clients.)

**Future considerations (deferred).** Per-IP layer for unauthenticated routes. Burst smoothing. Limit adjustment by user tier (free / paid).

### 3. TASK PLAN

**Acceptance criteria.**
- An authenticated request to a rate-limited route returns 429 after exceeding the configured limit within the configured window.
- An admin-role user can exceed the limit and the request succeeds.
- Each 429 emits a `rate_limit.exceeded` metric with `{user_id, route}` labels.
- Each admin bypass emits a `rate_limit.admin_bypass` metric.
- Redis being unreachable does not 5xx the API — the limit fails open, an alarm is raised.

**Architecture decisions.**
- *Sliding window vs. fixed-window:* sliding window (more accurate, marginal Redis cost). *Chosen because* bursty real traffic causes fixed-window to be unfair at the boundary.
- *Fail-open vs. fail-closed on Redis error:* fail-open with alarm. *Chosen because* taking down the API to enforce a soft protection is a worse outcome than a brief unlimited window.

**Decomposition (each subtask 1–3h, estimated).**
1. (1h) Add `@rate_limit(per_minute=N)` decorator skeleton with tests for the role-bypass branch.
2. (2h) Implement Redis-backed sliding window counter; unit tests against an in-memory Redis fake.
3. (1h) Wire decorator into 5 highest-traffic public routes; integration test for each.
4. (1h) Emit metrics (`exceeded`, `admin_bypass`); test by asserting metric counter increments.
5. (1h) Failure-mode handling: Redis unreachable → log + alarm + fail open; chaos test.
6. (1h) Documentation + admin runbook entry.

**Parallelization map.** (1) → (2) → (3) is serial. (4), (5), (6) can each run in parallel after (3) lands.

**Verification plan.**
- Subtasks 1, 2: **Per-Item judge** (test correctness per branch).
- Subtask 3: **Panel of 2** (auth-adjacent, critical).
- Subtask 5: **Panel of 2** (failure mode, critical).
- Subtasks 4, 6: **Single Judge** (non-critical).
- Threshold 4.0/5.0 for criticals, 3.5/5.0 for non-criticals.

**Out of scope.** Per-IP limits, burst smoothing, dynamic adjustment.

### 4. IMPLEMENTATION PROTOCOL

For each subtask, in order:

**Subtask 1 — Decorator skeleton with role bypass.**
- *RED step:* write `test_admin_role_bypasses_rate_limit()` — assert that an admin user can make N+1 requests without 429. Run it. Confirm it fails with `AttributeError: rate_limit not defined` (not a syntax error, not a green).
- *GREEN step:* implement `@rate_limit` decorator that checks role and returns `f(*args, **kwargs)` directly for admins.
- *Judge:* Per-Item, threshold 4.0/5.0, max 3 iterations.

**Subtask 2 — Sliding window counter.**
- *RED step:* write `test_counter_rejects_after_limit()` and `test_counter_resets_after_window()`. Confirm both fail because the counter does not yet exist.
- *GREEN step:* implement Redis-backed sliding window.
- *Judge:* Per-Item, threshold 4.0/5.0.

*(Subtasks 3–6 follow the same RED → GREEN → Judge pattern; abbreviated for brevity, but the orchestrator must enforce TDD Iron Law on each.)*

**Orchestrator rules in effect.** Implementation done by sub-agents only. Orchestrator reads only `todo/rate-limits.md`. Each subtask's `step.complete = true` requires a logged judge PASS.

### 5. ANTI-PATTERN LEDGER

Applies to this feature:
- *Code before test* — most likely in Subtask 2 (counter logic is fun to write). Mitigated by TDD Iron Law and Verify RED.
- *Sequential parallel phases* — Subtasks 4/5/6 could be launched sequentially by accident. Plan calls for parallel dispatch.
- *Judge score 5.0/5.0 accepted* — Subtask 1 is small and tempting to call "perfect". Reject and re-judge.
- *Proceeded on max-iter warning* — if Subtask 5 (chaos test) hits max-iter twice, treat as death-loop signal, escalate.

### 6. QUALITY CHECK

- Design spec generated 6 approaches with recommendation first ✅
- Each task has independently verifiable acceptance criteria ✅
- Every subtask has a RED step before its GREEN step ✅
- Verification pattern named per subtask, threshold set ✅
- Parallelization map explicit ✅
- Out-of-scope section non-empty ✅
- Anti-pattern ledger filled with feature-specific risks (not generic) ✅
- No subtask carries multiple changes in one step ✅
- Risks include the Redis-failure mode and its mitigation ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the structural pass | Step 6 forbids shipping an outline — always produce all six sections fully written |
| Generic design spec ("we should design carefully") | Skipped the 6-approach generation | Always generate 6 approaches with explicit trade-offs and lead with recommendation |
| Code before test (TDD Iron Law violation) | Implementer wrote code, then tests | DELETE the code. Start over from the test. No "keep as reference". |
| Verify RED skipped | Test written but not run before implementation | Verify RED is mandatory — run the test, paste failure output, confirm expected failure message |
| Parallel phases launched sequentially | Phase 2 sub-agents dispatched one by one | Dispatch all three Task calls in the same turn before awaiting any |
| Judge score 5.0/5.0 accepted | Hallucinated perfection | Reject and re-run with explicit "find one concrete improvement" instruction |
| Proceeded on max-iter warning repeatedly | Death loop disguised as forward motion | Two consecutive max-iter warnings = yellow flag; three = trigger death-loop-breaker |
| Multiple changes batched into one subtask | "To save time" | One subtask = one acceptance criterion = one test cycle. Split. |
| Orchestrator reads implementation outputs | Lost the independence between author and reviewer | Orchestrator reads ONLY the task file. Verification is a sub-agent job. |
| YAGNI violated — feature stuffed with "might-need-later" | Future-anxiety in design phase | Strip to needed-now. Move "might-need" to Future considerations section. |

---

## Quality check

- All six output sections present and fully written (no `[design would go here]` placeholders)
- Design spec generated 6 approaches (3 high-prob + 3 diverse), lead with recommendation, YAGNI applied
- Each task in the plan has independently verifiable acceptance criteria
- Every implementation subtask has an explicit RED step before its GREEN step
- Verify RED instruction is present and concrete (run command, expected failure message)
- Verification pattern named per subtask, threshold stated, max-iter stated
- Parallelization map present (or "fully serial" stated explicitly)
- Anti-pattern ledger is feature-specific, not generic boilerplate
- Risks include at least one feature-specific failure mode with a concrete mitigation
- No judge score of 5.0/5.0 accepted unchallenged anywhere in the package

---

## Integration

**Standalone** — produces the full design + plan + implementation protocol package alone. Optionally:
- Fed by `hermes-spike-protocol` — a VALIDATED spike output is an excellent input to the brainstorm phase.
- Feeds into `parallel-subagent-dispatcher` — the Task Plan's parallelization map maps 1:1 to dispatcher lanes.
- Feeds into `tdd-protocol` — for deeper TDD craft on individual subtasks (RED → GREEN → REFACTOR detail).
- Feeds into `code-review-pr` — the Acceptance Criteria list becomes the reviewer's checklist.
