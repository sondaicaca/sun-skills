---
name: vault-injector
description: "inject one registered, in-scope, unexpired secret into the calling skill's in-memory process environment, then clear it on completion"
---

# vault-injector

**Single job:** inject one registered, in-scope, unexpired secret into the calling skill's in-memory process environment, then clear it on completion.

System skill. Output is consumed by the calling skill's external-call layer — never copied out by a human. Owned by `secret-vault`; called by any skill that declares a non-none `api:` field before making an external call. Default fail-closed: an unauthorized, expired, unregistered, or tampered secret yields a `DENY` envelope, never a half-injected state.

## Local floor (runtime-adapter)
A secrets manager needs a backend, but the honest floor is a **local secrets store** — `api: none` already: injection reads from a **local fallback** (`services/remote-config` local mode, OS keyring, or local env) entirely **offline**, never a hosted KMS/Vault dependency. Routed by `capability_router.py` (probe → best reachable → degrade to the local store when no network); a hosted secrets backend is a swappable CEILING, not a chain. Pattern `runtime-adapter-mandate` + `local-model-fallback`; cite `_tools/LOCAL-FLOOR.md`. This skill is local-first by design.

## Input

```yaml
injection_request:
  secret_name: <string>                  # required — must exist in registry.json
  requesting_skill: <string>             # required — must appear in registry scope[]
  bounded_time_seconds: <int>            # default 5 — total budget for fetch+decrypt+verify+inject
  dry_run: <boolean>                     # default false — when true, preview verdict + scope/expiry without env mutation
  caller_pid: <int|optional>             # process scope for env injection; defaults to current
```

## Policy

Authoritative source of truth: `runtime/vault/registry.json` (owned by `vault-registry`). Default enforcement matrix:

| Check | Source | Failure verdict | Action on failure |
|---|---|---|---|
| Registration exists | `registry.json[secret_name]` | `UNREGISTERED` | DENY · log · halt |
| Scope authorization | `registry[secret_name].scope[]` contains `requesting_skill` | `ACCESS_DENIED` | DENY · log · halt |
| Expiry | `registry[secret_name].expires_at < now` | `EXPIRED` | DENY · log · trigger `vault-rotator` |
| HMAC integrity | `runtime/vault/{secret_name}.enc` HMAC matches | `TAMPER_DETECTED` | DENY · log · escalate to Sentinel-Maintainer |

Policy is registry-driven; this skill does not embed thresholds and never overrides registry decisions.

## Protocol

```
1. VALIDATE INPUT
   if secret_name missing OR requesting_skill missing:
     return injection_result{status: denied, deny_reason: MALFORMED_REQUEST}
   start timer T0

2. LOOKUP REGISTRY
   r = vault-registry.lookup(secret_name)
   if r is None:
     log "UNREGISTERED | {secret_name} | {requesting_skill} | {ts}"
     return injection_result{status: denied, deny_reason: UNREGISTERED}

3. SCOPE CHECK
   if requesting_skill NOT IN r.scope:
     log "ACCESS_DENIED | {secret_name} | {requesting_skill} | {ts}"
     return injection_result{status: denied, deny_reason: ACCESS_DENIED}

4. EXPIRY CHECK
   if r.expires_at < now:
     log "EXPIRED | {secret_name} | {ts}"
     enqueue vault-rotator({secret_name})        # informational; not awaited
     return injection_result{status: denied, deny_reason: EXPIRED, expires_at_iso: r.expires_at}

5. READ + DECRYPT + VERIFY
   blob = read("runtime/vault/{secret_name}.enc")
   plain = decrypt(blob, master_key)
   if NOT hmac_verify(plain, r.hmac):
     log "TAMPER_DETECTED | {secret_name} | {ts}"
     escalate Sentinel-Maintainer (P1)
     return injection_result{status: denied, deny_reason: TAMPER_DETECTED}

6. BUDGET CHECK
   if elapsed(T0) > request.bounded_time_seconds:
     zero(plain); discard
     return injection_result{status: partial, deny_reason: BUDGET_EXCEEDED}

7. DRY-RUN BRANCH
   if request.dry_run:
     zero(plain); discard
     return injection_result{status: injected, dry_run: true, token_ref: null}
     # NOTE: dry-run NEVER mutates process env, NEVER returns the plaintext

8. INJECT (in-memory only)
   set os.environ[r.env_var_name] = plain in caller_pid scope
   register cleanup hook: on caller completion → vault.clear(secret_name)
   log "INJECTED | {secret_name} | {requesting_skill} | {ts}"

9. RETURN injection_result{status: injected, token_ref: r.env_var_name, expires_at_iso: r.expires_at}

10. POST-CALL (cleanup hook fires when caller completes or aborts)
    os.environ.pop(r.env_var_name, None)        # reversible — env never persists
    zero(plain)
```

**Sanitization rule (cross-cut):** all log writers across the system must call `vault.sanitize(payload)` to strip any substring matching a vault registry secret name before any log write. This skill never logs plaintext, never emits secrets in `injection_result`, and never accepts a `verbose` flag that would expose plaintext.

## Output

```yaml
injection_result:
  status: injected | denied | partial    # fixed enum — never freeform
  secret_name: <string>
  requesting_skill: <string>
  deny_reason: ACCESS_DENIED | EXPIRED | TAMPER_DETECTED | UNREGISTERED | MALFORMED_REQUEST | BUDGET_EXCEEDED | null
  injection_scope: "in-memory only"      # invariant — never disk, never URL param, never log
  token_ref: <env-var-name or null>      # the env var name the caller reads; plaintext is NEVER returned
  expires_at_iso: <ISO-8601 or null>
  duration_ms: <int>
  dry_run: <boolean>
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Any skill making outbound API call | skill declares non-none `api:` and is about to call | per outbound call |
| `secret-vault` orchestrator | parent skill routes inject step | per call |
| `vault-rotator` (post-rotation re-inject) | rotation completes; re-inject for in-flight callers | per rotation event |
| Manual user | `/route inject-secret {name}` (rare, debugging only — dry_run forced true) | on demand |

## Safety contract

- **Idempotent** — repeated calls with the same `(secret_name, requesting_skill)` produce the same verdict; a second `injected` call on an already-injected env var is a no-op rewrite of the same value, and a second `denied` call is a no-op log. State is derived from the registry, not from internal counters.
- **Bounded** — default 5-second total budget per invocation (fetch + decrypt + verify + inject). On budget exceed: zero plaintext, emit `status: partial, deny_reason: BUDGET_EXCEEDED`, never hang.
- **Dry-run** — `dry_run: true` runs every check (registration, scope, expiry, HMAC) and returns the verdict envelope WITHOUT mutating `os.environ` and WITHOUT returning plaintext. Always safe to preview before applying.
- **Fail-closed** — any check failure (UNREGISTERED, ACCESS_DENIED, EXPIRED, TAMPER_DETECTED, MALFORMED_REQUEST, BUDGET_EXCEEDED) returns DENY with a typed reason. No partial injection, no "best effort" plaintext fallback, no guessing. Tamper detection additionally escalates to Sentinel-Maintainer.
- **Reversible** — every successful injection registers a cleanup hook (`vault.clear(secret_name)`) that fires on caller completion or abort, removing the env var from process scope. Plaintext is zeroed after use. Plaintext is never persisted to disk, never written to a log, never embedded in a URL parameter — so there is nothing to roll back beyond clearing the process env.

## Anti-patterns this skill protects against

- `unauthorized-secret-access` — scope check fails closed; only declared-scope skills receive injection
- `expired-credential-use` — expiry check fails closed and triggers rotation
- `tampered-secret-use` — HMAC verify fails closed and escalates
- `secret-in-log` — sanitization rule + skill never emits plaintext in `injection_result`
- `secret-on-disk-or-url` — injection_scope invariant: in-memory env only
- `unregistered-shadow-secret` — unregistered secrets are denied at step 2; no implicit registration
- `dry-run-leak` — dry_run branch explicitly skips env mutation AND plaintext return
- `unbounded-injection-hang` — bounded_time_seconds + BUDGET_EXCEEDED verdict

## Why this skill exists

Direct evidence motivating the split: `secret-vault` originally bundled registration, injection, and rotation in one skill, which meant a single bug in injection could leak plaintext into logs, persist secrets to disk, or hang on a slow decrypt with no budget. The injection step has the strongest safety requirements of the three (it is the only step that materializes plaintext in process memory), so it is broken out as a dedicated System skill with an explicit five-property contract. Every outbound-API skill in the library is a potential caller; the contract is what makes those callers safe by default.

## Cross-references

- **Composes with:** `vault-registry` (lookup), `vault-rotator` (expiry escalation), `secret-vault` (parent orchestrator)
- **Called by:** any skill with non-none `api:` field
