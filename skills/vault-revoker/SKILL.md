---
name: vault-revoker
description: "mark one named secret as REVOKED — write tombstone, remove ciphertext, update registry, notify scope"
---

# vault-revoker

**Single job:** mark one named secret as REVOKED — write tombstone, remove ciphertext, update registry, notify scope.

This skill owns the *revocation transition* for the vault. It is a separate skill because revocation must be reasoned about (Tier A) and must be safe to re-invoke during an active breach (idempotent + fail-closed). Re-registering a replacement is explicitly NOT in scope — that is a human action.

## Local floor (runtime-adapter)
A secrets manager needs a backend, but the honest floor is a **local secrets store** — `api: none` already: the tombstone + ciphertext removal + registry update all operate on a **local fallback** (`services/remote-config` local mode, OS keyring, or local `.enc` store) entirely **offline**, never a hosted KMS/Vault dependency. Routed by `capability_router.py` (probe → best reachable → degrade to the local store when no network); a hosted secrets backend is a swappable CEILING, not a chain. Pattern `runtime-adapter-mandate` + `local-model-fallback`; cite `_tools/LOCAL-FLOOR.md`. This skill is local-first by design.

> **Tier A — claude-opus-4-6 ONLY.** Breach context requires full reasoning. Never delegate to sonnet — the cost of a misclassified revocation (skipping it, or revoking the wrong key under panic) is unbounded.

## Input

```yaml
revocation_request:
  secret_name: <string>                # REQUIRED — must match a registry entry
  reason: <breach|compromised|expired|scheduled|other>   # REQUIRED — free text allowed with "other"
  bounded_time_seconds: <int>          # default 10
  dry_run: <boolean>                   # default false
  alert_channel: <telegram|none>       # default telegram if T.9 active, else none
```

## Protocol

```
1. VALIDATE INPUT
   if secret_name is empty or missing: emit FAILED with reason=invalid_input; RETURN
   read registry.json
   locate entry where name == secret_name

2. IDEMPOTENCY CHECK
   if registry entry has status == REVOKED:
     emit ALREADY_REVOKED with existing revoked_at, existing tombstone_path
     status_envelope = COMPLETE
     RETURN   # safe no-op — second revoke must not re-write tombstone or re-alert
   if no registry entry exists AND tombstone file matching pattern exists:
     treat as ALREADY_REVOKED; RETURN

3. DRY-RUN BRANCH
   if request.dry_run == true:
     compute planned tombstone path: runtime/vault/REVOKED-{secret_name}-{ISO_timestamp}
     compute planned affected_skills from registry entry scope[]
     emit revocation_result with status=REVOKED, tombstone_written=false, dry_run=true
     do NOT write tombstone, do NOT remove ciphertext, do NOT update registry, do NOT alert
     status_envelope = COMPLETE; RETURN

4. WRITE TOMBSTONE (fail-closed ordering — tombstone FIRST, ciphertext removal SECOND)
   write runtime/vault/REVOKED-{secret_name}-{ISO_timestamp}
     content: {secret_name, reason, revoked_at, revoker_agent, prior_scope[]}
   if write fails: emit FAILED; status_envelope = PARTIAL; RETURN
     # fail-closed: NO further action — secret remains in registry but NOT yet REVOKED;
     # next invocation will retry; ciphertext still exists but is marked SUSPECT in log

5. REMOVE CIPHERTEXT
   delete runtime/vault/{secret_name}.enc
   if delete fails (file missing): treat as already-deleted, continue
   if delete fails (permission/io): log; continue to step 6 (tombstone is the truth)

6. UPDATE REGISTRY
   set registry entry:
     status: REVOKED
     revoked_at: <ISO timestamp>
     reason: <reason>
     tombstone_path: <path written in step 4>
   atomic write registry.json (write-temp + rename)

7. NOTIFY SCOPE
   FOR EACH skill in prior_scope[]:
       "secret {secret_name} REVOKED — API calls using it will fail until re-registration"

8. ALERT
   if alert_channel == telegram AND T.9 active:
     push CRITICAL alert via T.9
     alert_sent = true
   else:
     alert_sent = false

9. LOG
   write to learning-from-history (CRITICAL level):
     REVOKED | {secret_name} | {reason} | {timestamp} | scope_count={N}

10. CHECK BUDGET
    if elapsed > request.bounded_time_seconds:
      status_envelope = PARTIAL   # tombstone is written, so revocation is real;
                                  # only ancillary steps (alert, scope notify) may be incomplete
    else:
      status_envelope = COMPLETE

11. RETURN revocation_result

12. DO NOT auto-register a replacement — replacement_required: true is always set;
    a human must invoke vault-register explicitly with a NEW credential
```

## Output

```yaml
revocation_result:
  status: REVOKED | ALREADY_REVOKED | FAILED
  secret_name: <string>
  revoked_at: <ISO timestamp>
  reason: <string>
  tombstone_written: <boolean>
  tombstone_path: runtime/vault/REVOKED-<name>-<timestamp>
  affected_skills: [<skill_name>, ...]
  replacement_required: true
  alert_sent: <boolean>
  duration_ms: <int>
  dry_run: <boolean>
  status_envelope: COMPLETE | PARTIAL | SKIPPED
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| `secret-vault` chain | leak detected, expiry hit, or rotation policy fires | on event |
| `sentinel-debugging-matrix` | API 401/403 cluster suggests leaked key | on detection |
| `system-andon-cord` | P1 vault incident pulled — andon-cord routes here | on pull |
| Manual user | `/route emergency-revoke {secret_name}` or "credential compromised" | on demand |
| Dream cycle Phase 0 | sanity-check finds expired credential past grace period | per dream cycle |

## Safety contract

- **Idempotent** — re-invoking on an already-REVOKED secret is a no-op. The tombstone file is the source of truth; registry status is derived. Two simultaneous revocation calls on the same secret produce one tombstone (idempotency check at Step 2 + tombstone path includes timestamp; second caller sees existing REVOKED state and returns ALREADY_REVOKED).
- **Bounded** — default 10s total budget per invocation; tunable via `bounded_time_seconds`. Exceeds budget → `status_envelope: PARTIAL`, never hangs. Tombstone is written first (Step 4) so partial completion is still a real revocation.
- **Dry-run** — `dry_run: true` (Step 3) computes the full plan and returns the planned envelope without writing the tombstone, removing ciphertext, updating registry, or alerting. Required before any scheduled / automated revocation.
- **Fail-closed** — on any ambiguity, write failure, or partial completion: the secret remains REVOKED (deny-by-default). The skill NEVER auto-restores an active state. NEVER auto-generates a replacement key. Step 4 ordering (tombstone-before-ciphertext-removal) guarantees the secret cannot end in a state where ciphertext is removed but tombstone is missing.
- **Reversible: NO — by design.** Tombstone files persist indefinitely and are never deleted. "Reversing" a revocation means a human invokes `vault-register` with a NEW credential and a NEW name — the revoked credential is permanently dead. This is intentional: a revoked key has been compromised in someone's threat model, and re-activation would silently undo that decision.

## Anti-patterns this skill protects against

- `auto-credential-regeneration` — never auto-creates a replacement; requires explicit human re-registration
- `partial-revocation` — fail-closed ordering ensures tombstone-before-ciphertext-removal; a half-revoke leaves the system in REVOKED state, not active
- `silent-revocation` — every revocation logs CRITICAL and notifies scope[]; alert channel optional but logging is mandatory
- `tier-downgrade-under-panic` — declared Tier A; sonnet is blocked from invocation
- `tombstone-deletion` — tombstones are append-only; janitor scopes explicitly exclude `runtime/vault/REVOKED-*`
- `re-revoke-thrash` — idempotency check at Step 2 means re-invocation costs ~0 and produces no duplicate side effects

## Why this skill exists

Direct evidence motivating: vault leak scenarios require an immediate, bounded, no-question-asked revocation path. Without a single owner of the revocation transition, the system risked two failure modes observed during early sentinel testing — (1) duplicate revocation calls re-firing alerts and re-writing tombstones (alert fatigue), and (2) partial revocations where the ciphertext was removed but the registry still showed the secret as active (callers would retry forever against a missing file). This skill is the single transition owner. Idempotent at Step 2 fixes mode 1; fail-closed ordering at Step 4 fixes mode 2.

## Cross-references

- **Reinforces:** `secret-vault` (revocation is the breach-mode transition the vault owns)
