---
name: death-loop-breaker
description: "decide whether a repeating failure should HALT, COOLDOWN, ESCALATE, or PROCEED, and emit a loop_break_decision envelope its callers can act on"
---

# death-loop-breaker

**Single job:** decide whether a repeating failure should HALT, COOLDOWN, ESCALATE, or PROCEED, and emit a `loop_break_decision` envelope its callers can act on.

Owns the circuit breaker decision for the Sentinel resilience layer. Sibling of `debugger-anti-thrash`. Consumed by `sentinel-debugging-matrix` (which routes failures to it on repeat) and `system-restart-intensity-counter` (which feeds counter state into it). Not consumed by humans — the envelope is acted on by other skills.

## Input

```yaml
loop_break_request:
  failure_signature: <string>          # canonicalized fingerprint of the failure (stack-top + error-class + file:line)
  attempt_history: <list[str]>         # ordered list of prior fix-attempt descriptors in this session, oldest first
  counter_state:                       # from system-restart-intensity-counter
    repeat_count: <int>                # how many times this exact failure_signature has recurred
    window_seconds: <int>              # rolling window the count is measured over
  current_state_evidence:              # facts gathered by pre-flight verification (file reads, env, version checks)
    files_read: <list[str]>            # paths actually re-read this turn (not from memory)
    env_facts: <map>                   # node version, env vars, branch sha, etc.
  user_override: <ENUM: none | force_halt | force_proceed>  # default: none
  bounded_time_seconds: <int>          # default 30 — total budget for this decision
  dry_run: <boolean>                   # default false — when true, decision returned but no side effects
```

## Decision policy

When `user_override == none`, decision is determined by the table below. User customization may override via `_dream/loop_break_policy.yaml`.

| repeat_count | window | semantically-identical attempt detected | decision | cooldown_seconds |
|---|---|---|---|---|
| < 2 | any | — | PROCEED | 0 |
| 2 | < 60s | yes (same fix shape) | HALT | 0 (force first-principles) |
| 2-3 | < 300s | no | COOLDOWN | 30 |
| 4+ | < 300s | any | HALT | 0 (force first-principles) |
| 5+ | any | any | ESCALATE | 0 (raise to Master-Overseer) |
| any | any | `current_state_evidence.files_read` empty | HALT | 0 (fail-closed: no facts → break) |

`user_override = force_halt` → always HALT. `force_proceed` → PROCEED but log a `policy-override-event`. Both are recorded.

## Protocol

```
1. CHECK BUDGET START
   t0 = now()

2. NORMALIZE
   sig = failure_signature   # already canonicalized by caller (sentinel-debugging-matrix)
   history = attempt_history (ordered)
   counter = counter_state

3. IF user_override != none:
     decision = (force_halt → HALT) | (force_proceed → PROCEED)
     log policy-override-event
     GOTO 7

4. SEMANTIC-DUPLICATE CHECK
   for each attempt in history:
     if shape_of(attempt) == shape_of(last_attempt):
       duplicate = true; break
     else: duplicate = false

5. PRE-FLIGHT EVIDENCE GATE  # fail-closed
   if current_state_evidence.files_read is empty:
     decision = HALT
     reason = "no fact-only verification performed; refuse to act on memory"
     GOTO 7

6. APPLY DECISION TABLE
   look up (counter.repeat_count, counter.window_seconds, duplicate) in policy table
   set decision, cooldown_seconds

7. IF decision == HALT:
     produce exactly 3 fundamentally-different hypotheses
     each hypothesis must differ in: layer (env|legacy|cache|new-code|external|config)
   ELSE:
     hypotheses = null

8. CHECK BUDGET
   if now() - t0 > bounded_time_seconds:
     stop; emit PARTIAL loop_break_decision with whatever is computed

9. LOG
   write {sig, decision, repeat_count, duplicate, override?} to learning-from-history

10. RETURN loop_break_decision
```

## Output

```yaml
loop_break_decision:
  decision: HALT                     # one of HALT | COOLDOWN | ESCALATE | PROCEED
  failure_signature: "TypeError@auth.py:142::handle_login"
  repeat_count: 3
  window_seconds: 240
  duplicate_attempt_detected: true
  cooldown_seconds: 0
  hypotheses:                        # populated only when decision == HALT
    - "legacy: an older route handler in /legacy/auth_v1.py is shadowing the new one (layer: legacy)"
    - "cache: gunicorn workers are serving the pre-deploy bytecode; cache not invalidated (layer: cache)"
    - "config: AUTH_PROVIDER env var still points at the deprecated backend in this shell (layer: env)"
  evidence_used:
    files_read: ["auth.py", "/legacy/auth_v1.py", ".env"]
    env_facts: {node: "20.11.0", branch_sha: "a3f9..."}
  policy_override: none
  dry_run: false
  duration_ms: 87
  status: COMPLETE                   # COMPLETE | PARTIAL | SKIPPED
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| `sentinel-debugging-matrix` | 5-Whys root cause identified but same fix failed twice → route here | per failure recurrence |
| `system-restart-intensity-counter` | counter crosses threshold (default repeat_count >= 2 in window) → invokes for decision | per counter-cross |
| `gitnexus-debugging` GN.4 | graph call-chain traced but failure reason unclear → escalate here | on demand |
| Manual user | `/route break-death-loop` or "stop and think differently" | on demand |

## Safety contract

- **Idempotent** — operates on the supplied `failure_signature` + `counter_state` snapshot. Same inputs → same `loop_break_decision`. Re-invoking with identical inputs produces an identical envelope and re-logs (with the same content) as a safe no-op.
- **Bounded** — default 30s budget; tunable via `bounded_time_seconds`. Exceeds budget → emits `PARTIAL loop_break_decision` with whatever fields are computed; never hangs.
- **Fail-closed** — on ambiguity (empty `current_state_evidence.files_read`, malformed counter_state, unparseable signature) the skill returns `decision: HALT` with reason recorded. It never returns `PROCEED` by guess. Errors during hypothesis generation downgrade to HALT, never to PROCEED.
- **Reversible** — the skill itself applies no side effect to user code or system state. The only persistent effect is an append-only entry in `learning-from-history`, which is auditable and removable. No file mutation, no process kill, no scenario state change. Cooldowns are advisory — the caller enforces them.

## Style constraints (when HALT is the decision)

When the envelope reaches the caller and HALT is selected, the caller's downstream skill should:

- Communicate in `pax-caveman-communication` (fragments separated by pipes) — no pleasantries.
- Refuse to apply a minor patch to the currently failing logic; propose a fundamentally different architectural path drawn from the three hypotheses.
- Trust only direct file reads, hard logs, and current system state already gathered as `current_state_evidence`.
- If the root cause is still unknown after the three hypotheses are inspected, surface `status: blocked | reason: insufficient logs` rather than guess.

(These rules govern the *caller's* behavior on HALT; this skill produces the decision, not the patch.)

## Anti-patterns this skill protects against

- `one-more-tweak-trap` — repeatedly patching a deeply broken function instead of stepping back. HALT decision forbids minor patching downstream.
- `repetition-bias` — submitting a semantically-identical fix that was rejected two turns ago because the agent forgot. The semantic-duplicate check in Step 4 catches this.
- `blind-execution` — proposing sweeping changes without verifying the environment. The pre-flight evidence gate in Step 5 forces facts-from-disk before any non-HALT decision.
- `silent-loop-continuation` — agent loops without anyone noticing because no skill owns the decision. This skill IS that owner.
- `circuit-breaker-bypass` — caller routes around the breaker. The decision envelope is the only contract; callers must check it.

## Why this skill exists

Direct evidence motivating: the recurring observed pattern of an agent applying the same fix two or three times to the same failure, each time more confident, each time wrong — because no skill owned the circuit breaker decision and no one was checking the counter against a policy. `system-restart-intensity-counter` measures the rate; `sentinel-debugging-matrix` routes the failure; this skill is the missing decision layer between them. Without it, the counter and the matrix can both fire and still the agent retries.

## Cross-references

- **Composes with:** `debugger-5whys-trace` (root-cause input), `system-restart-intensity-counter` (counter input), `sentinel-debugging-matrix` (caller), `system-andon-cord` (parallel resilience layer for declared system pulls)
- **Sibling of:** `debugger-anti-thrash` (atom that emits restart events; this skill consumes the resulting counter state)
