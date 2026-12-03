---
name: vault-registry
description: "register one declared secret into the vault with a validated scope, an HMAC-protected encrypted store, and an immutable audit trail — OR reject the registration f"
---

# vault-registry

**Single job:** register one declared secret into the vault with a validated scope, an HMAC-protected encrypted store, and an immutable audit trail — OR reject the registration fail-closed.

Called at skill forge time when an Output or System skill declares `api:` that is not `none`. Owns the write-side of the vault. The read-side lives in `vault-injector`. Two skills, two trust boundaries.

## Local floor (runtime-adapter)
A secrets manager needs a backend, but the honest floor is a **local secrets store** — `api: none` already: the HMAC-protected encrypted store is a **local fallback** (`services/remote-config` local mode, OS keyring, or a local `.enc` file) written entirely **offline**, never a hosted KMS/Vault dependency. Routed by `capability_router.py` (probe → best reachable → degrade to the local store when no network); a hosted secrets backend is a swappable CEILING, not a chain. Pattern `runtime-adapter-mandate` + `local-model-fallback`; cite `_tools/LOCAL-FLOOR.md`. This skill is local-first by design.

## Input

```yaml
vault_registry_request:
  secret_name: <string>                  # required — lowercase-hyphenated, max 60 chars, must match [a-z0-9-]+
  secret_value: <string>                 # required — the raw secret; never logged, never returned
  owner_skill: <string>                  # required — skill ID that owns this secret
  scope: <list[string]>                  # required — explicit list of skill IDs permitted to read; ["*"] is REJECTED
  ttl_days: <int>                        # default 90 — rotation interval
  bounded_time_seconds: <int>            # default 5
  dry_run: <boolean>                     # default false
```

## Policy

When `scope` or `ttl_days` is omitted or invalid, defaults apply per the table below. Defaults are conservative — caller may broaden scope explicitly but never via wildcard.

| Rule | Default | Mode | Action on violation |
|---|---|---|---|
| `secret_name` format | `[a-z0-9-]+`, max 60 chars | strict | reject with `INVALID_NAME` |
| `secret_name` value-pattern check | reject names containing `sk-`, `Bearer`, hex > 20 chars | strict | reject with `NAME_LEAKS_VALUE` |
| `scope` | `[owner_skill]` if omitted | strict | reject `["*"]` with `WILDCARD_SCOPE_FORBIDDEN` |
| `ttl_days` | 90 | strict | clamp to [1, 365], log clamp |
| Master key location | OS keychain | strict | reject with `MASTER_KEY_UNAVAILABLE` if not loadable — never fall back to file |

## Protocol

```
1. VALIDATE
   a. check secret_name matches [a-z0-9-]+ and len <= 60
      else → return {status: rejected, rejection_reason: INVALID_NAME}
   b. check secret_name does not embed value patterns (sk-, Bearer, hex>20)
      else → return {status: rejected, rejection_reason: NAME_LEAKS_VALUE}
   c. check scope is a list AND scope != ["*"] AND every element is a string
      else → return {status: rejected, rejection_reason: WILDCARD_SCOPE_FORBIDDEN | INVALID_SCOPE}
   d. clamp ttl_days into [1, 365]

2. IDEMPOTENCY CHECK
   if runtime/vault/{secret_name}.enc exists:
     load existing record
     compute HMAC of incoming secret_value
     if hmac_match AND owner_skill matches AND scope matches:
       return {status: registered, secret_name, expires_at: existing.expires_at, scope_count, op_status: NOOP_IDEMPOTENT}
     else:
       return {status: rejected, rejection_reason: NAME_CONFLICT}

3. LOAD MASTER KEY
   read vault master key from OS keychain
   if not available → return {status: rejected, rejection_reason: MASTER_KEY_UNAVAILABLE}

4. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     abort BEFORE any write → return {status: rejected, rejection_reason: BUDGET_EXCEEDED, op_status: PARTIAL}

5. IF dry_run:
   return {status: registered, secret_name, expires_at: now + ttl_days,
           scope_count: len(scope), op_status: DRY_RUN}
   # no writes occur

6. WRITE (transactional — all-or-nothing)
   a. encrypt secret_value with master key
   b. compute HMAC-SHA256(secret_value, master_key)
   c. write runtime/vault/{secret_name}.enc:
        {encrypted_value, hmac, owner_skill, scope[], registered_at, ttl_days, rotation_count: 0}
   d. append runtime/vault/registry.json:
        {secret_name, owner_skill, scope[], registered_at, expires_at, rotation_count: 0}
      # NEVER write secret_value to registry.json
   e. append runtime/vault/audit.log:
        REGISTERED | {secret_name} | {owner_skill} | {timestamp}
   f. if any step c–e fails: roll back prior steps (delete .enc, revert registry.json),
      return {status: rejected, rejection_reason: WRITE_FAILURE}

7. RETURN
   {status: registered, secret_name, expires_at, scope_count: len(scope),
    op_status: COMPLETE, duration_ms, dry_run: false}
   # NEVER return secret_value
```

## Output

```yaml
registry_result:
  status: registered | rejected           # fixed enum
  secret_name: "<name>"
  expires_at: "<ISO date>"                # registered_at + ttl_days
  scope_count: <int>
  rejection_reason: "<enum, if rejected>" # one of: INVALID_NAME | NAME_LEAKS_VALUE |
                                          #   WILDCARD_SCOPE_FORBIDDEN | INVALID_SCOPE |
                                          #   NAME_CONFLICT | MASTER_KEY_UNAVAILABLE |
                                          #   BUDGET_EXCEEDED | WRITE_FAILURE
  duration_ms: <int>
  dry_run: <boolean>
  op_status: COMPLETE | NOOP_IDEMPOTENT | DRY_RUN | PARTIAL
```

The secret value is **never** present in the output. The output is safe to log.

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Skill forge | new skill declares `api:` != `none` and requires a credential | per forge |
| `secret-vault` router | router delegates registration to this atom | per registration request |
| Manual user | `/route register-secret` or "register new secret" | on demand |

## Safety contract

- **Idempotent** — same `(secret_name, secret_value, owner_skill, scope)` on second call returns `op_status: NOOP_IDEMPOTENT` without re-writing files. Re-registration with a different value or different owner is **rejected** with `NAME_CONFLICT`, not silently overwritten.
- **Bounded** — default 5s per call. Budget is checked **before** any write occurs; an exceeded budget aborts without partial state. No external network call is made — only local file + OS keychain — so 5s is generous.
- **Dry-run** — `dry_run: true` runs all validation, idempotency, and master-key checks, returns the computed `expires_at`, and writes **nothing**. Use before forge to confirm a secret will be accepted.
- **Fail-closed** — any validation failure, missing master key, name conflict, budget exceedance, or write error returns `status: rejected` with a typed `rejection_reason`. The vault, registry, and audit log are never partially updated. There is no "best effort" mode.
- **Reversible** — every registration is paired with a deregister-by-name op (sibling atom) that archives `runtime/vault/{secret_name}.enc` to `_archive/vault/`, removes the registry entry, and appends `DEREGISTERED` to the audit log. The audit log itself is append-only and not reversible — by design.

## Anti-patterns this skill protects against

- `secret-value-in-name` — names embedding `sk-`, `Bearer`, or hex literals are rejected before any write.
- `wildcard-scope` — `scope: ["*"]` is rejected; scope must be an explicit named list.
- `silent-overwrite` — re-registering a name with a different value fails closed instead of clobbering the existing secret.
- `secret-leakage-via-return` — the output schema makes it structurally impossible to return the raw value.
- `master-key-on-disk` — master key is read from OS keychain only; missing keychain is a hard reject, not a file fallback.
- `partial-write` — the WRITE step rolls back on any sub-step failure; the registry, .enc file, and audit log are kept in sync or all reverted.

| Failure | Cause | Recovery |
|---|---|---|
| `MASTER_KEY_UNAVAILABLE` | OS keychain not unlocked / master key never seeded | re-seed via vault-init; ensure keychain unlocked at session start |
| `NAME_CONFLICT` on re-registration | same `secret_name`, different value or owner | deregister the old name first, then register the new value |
| HMAC master key lost permanently | keychain wiped without offsite backup | vault is unreadable; ALL secrets must be re-registered. Mitigate by requiring offsite-backup of master key at vault-init. |
| `WRITE_FAILURE` mid-transaction | disk full / permissions | free space or fix perms; the failed registration has been rolled back, safe to retry |

## Why this skill exists

## Cross-references

- **Composes with:** `vault-injector` (read-side sibling), `secret-vault` (router), `offsite-backup` (master-key backup), `transactional-execute` (write rollback semantics)
- **Feeds:** `vault-injector` (consumes `registry.json` for scope checks at lookup time)
- **Reinforces:** `secret-vault` (router delegates here)
