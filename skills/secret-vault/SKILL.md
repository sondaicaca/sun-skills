---
name: secret-vault
description: "route every secret operation (register / fetch / inject / rotate / audit / revoke) through the central vault, never letting raw credentials reach skill files, log"
---

# secret-vault

**Single job:** route every secret operation (register / fetch / inject / rotate / audit / revoke) through the central vault, never letting raw credentials reach skill files, logs, or halt payloads.

Router that owns the five vault atoms. Atoms (`vault-registry`, `vault-injector`, `vault-rotator`, `vault-auditor`, `vault-revoker`) are private — direct invocation is a registered anti-pattern. This skill is in the **Nuclear Core** (always loaded) because every external API call in the ecosystem traverses it.

## Local floor (runtime-adapter)
A secrets manager needs a backend, but the honest floor is a **local secrets store** — `api: none` already: every operation it routes resolves against a **local fallback** (`services/remote-config` local mode, OS keyring, or local `.enc` store) entirely **offline**, never a hosted KMS/Vault dependency. Routed by `capability_router.py` (probe → best reachable → degrade to the local store when no network); a hosted secrets backend is a swappable CEILING, not a chain. Pattern `runtime-adapter-mandate` + `local-model-fallback`; cite `_tools/LOCAL-FLOOR.md`. This skill is local-first by design.

## Input

```yaml
vault_request:
  operation: REGISTER | FETCH | INJECT | ROTATE | AUDIT | REVOKE
  secret_id: <string — required for FETCH/INJECT/ROTATE/REVOKE; assigned on REGISTER>
  secret_value: <string — only on REGISTER; redacted from logs immediately>
  caller_skill: <string — the skill requesting the secret; gates injection scope>
  scope: <optional — vault path/subdirectory; default: runtime/vault/>
  bounded_time_seconds: <int — default 30>
  dry_run: <boolean — default false>
  reason: <string — required for REVOKE; written to audit trail>
```

Envelope shape for the typed `secret_request` consumed by callers:

```yaml
secret_request:
  caller_skill: <string>
  secret_id: <string>          # logical name, not the raw value
  injection_mode: ENV | HEADER | ARG  # where the injector places it at call time
```

## Routing Table (operation → atom)

| Operation | Atom | Tier | Notes |
|---|---|---|---|
| REGISTER | **vault-registry** | A | New secret enters vault; HMAC-SHA256 stamped |
| FETCH | **vault-registry** (read-side) | A | Read-only lookup; never returns raw value to logs |
| INJECT | **vault-injector** | A | Pre-call injection into skill runtime; auto-invoked |
| ROTATE | **vault-rotator** | A | On schedule fire or expiry detect |
| AUDIT | **vault-auditor** | A | Dream-cycle scan; detects token-shaped strings outside vault |
| REVOKE | **vault-revoker** | A (Opus ONLY) | Emergency breach protocol — never delegated to Tier B |

```
secret-vault (router)
  ├─ vault-registry  ──► vault-injector
  ├─ vault-injector  ──► vault-rotator (on expiry)
  ├─ vault-rotator   ──► vault-auditor
  ├─ vault-auditor   ──► zero-trust-vibesec-auditor (CRITICAL flags)
  └─ vault-revoker   ──► zero-trust-vibesec-auditor
```

## Protocol

```
1. VALIDATE REQUEST
   if operation not in {REGISTER, FETCH, INJECT, ROTATE, AUDIT, REVOKE}:
     fail-closed; return {status: HALTED, reason: "unknown_operation"}
   if operation in {FETCH, INJECT, ROTATE, REVOKE} and secret_id missing:
     fail-closed; return {status: HALTED, reason: "missing_secret_id"}
   if operation == REGISTER and secret_value missing:
     fail-closed; return {status: HALTED, reason: "missing_value"}
   if operation == REVOKE and reason missing:
     fail-closed; return {status: HALTED, reason: "revocation_requires_reason"}

2. REDACT-ON-ENTRY
   if secret_value present: immediately substitute with <REDACTED-{hash8}> in any
   log line emitted by this skill from this point forward (never log raw value)

3. ROUTE TO ATOM
   match operation:
     REGISTER → call vault-registry.write(secret_id, secret_value, scope)
     FETCH    → call vault-registry.read(secret_id, caller_skill)
     INJECT   → call vault-injector(caller_skill, secret_id, injection_mode)
     ROTATE   → call vault-rotator(secret_id, dry_run=request.dry_run)
     AUDIT    → call vault-auditor(scope, bounded_time_seconds=remaining_budget)
     REVOKE   → require Tier A (Opus); if not Opus: fail-closed HALTED
                call vault-revoker(secret_id, reason)

4. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     stop; emit PARTIAL vault_result with whatever scopes/atoms completed

5. LEAK-DETECT POSTCONDITION (always run on AUDIT; sampled on others)
   if vault.sanitize() detects an unsanitized token in any captured output
      OR vault-auditor finds a token-shaped string outside vault
      OR external service returned 401 after a known rotation:
     ANDON-PULL at P0 severity (see Andon-Cord block below)
     set vault_result.andon_pull = true; status = HALTED

6. LOG (SANITIZED)
   write summary to learning-from-history (token values stripped)
   if operation == ROTATE: record next-rotation-due timestamp

7. RETURN vault_result
```

## Output

```yaml
vault_result:
  operation: REGISTER | FETCH | INJECT | ROTATE | AUDIT | REVOKE
  secret_id: <string>            # logical id only; raw value never appears
  status: COMPLETE | PARTIAL | SKIPPED | HALTED
  leaks_found: <int>             # 0 on healthy path; >0 triggers andon at P0
  rotations_performed: <int>
  audit_findings:
    - location: <file-path or log-stream>
      token_pattern: <shape descriptor — NEVER the raw token>
      severity: HIGH | MEDIUM
  duration_ms: <int>
  dry_run: <boolean>
  andon_pull: <boolean>
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Skill makes external call | `api:` field non-none → vault-injector auto-invoked pre-call | per call |
| New skill forged | non-none `api:` field detected by linter → vault-registry | on skill add |
| Rotation schedule | expiry timer fires | per-secret schedule |
| Dream cycle Phase 7 | dream cycle runs → vault-auditor scan | per dream cycle |
| Emergency revoke | breach suspected → vault-revoker (Tier A only) | on demand |
| Manual user | `/route secret-vault {operation}` or "rotate credentials" | on demand |

## Safety contract

- **Idempotent** — operations are keyed on `secret_id`; re-registering the same id with the same value is a no-op (HMAC matches), re-rotating a freshly-rotated secret is skipped (rotation-window guard), re-revoking a revoked secret is a no-op with `status: SKIPPED`. Operates on declared-state vault entries, not deltas.
- **Bounded** — default 30s budget per invocation; AUDIT operations may use sub-budgets per scope. Exceeding budget emits `PARTIAL`, never hangs. Atom calls inherit remaining budget.
- **Dry-run** — `dry_run: true` previews REGISTER (would-write entry shape), ROTATE (next-secret derivation without commit), and REVOKE (would-revoke set). FETCH/INJECT are always read-only and ignore dry_run. AUDIT is always read-only.
- **Fail-closed** — on any ambiguity, missing field, atom failure, or Tier-A-required-but-not-Opus condition, the skill returns `status: HALTED` with a structured reason. **Never** injects a guessed value, **never** half-rotates, **never** emits a raw credential into any output (including halt payloads). On leak detection, the andon-cord is pulled at P0 before further routing.
- **Reversible (partial)** — REGISTER and ROTATE write to the vault with a versioned snapshot; rollback restores the prior version. REVOKE is **one-way by design** — it is the breach-protocol exit and reversal would defeat its purpose; the dry_run preview is the only safety net for REVOKE.

## Andon-Cord Pull Condition (P0 — wired to system-andon-cord)

This router pulls the andon cord at **P0 severity (user-ack required)** whenever a credential leak is detected in any skill output, log line, or commit. P0 because a leaked credential is an architectural compromise — auto-release is forbidden.

**Pull condition (P0 severity):**
- `vault.sanitize()` detects an unsanitized secret token in a payload that was already written, OR
- `vault-auditor` finds a token-shaped string outside the vault during dream-cycle audit, OR
- An external service rejects a request with `401: invalid key` after a known rotation (likely revoked-but-still-used)

**Pull payload:**
```yaml
halt_request:
  pulled_by: secret-vault
  severity: P0   # always P0 — leaked credentials are never auto-released
  evidence:
    leak_location: <file-path or log-stream>
    token_pattern: <shape, NOT the raw token — never include the raw value in the halt_request>
    confidence: HIGH | MEDIUM
  affected_chains: [<chains that touched the leaked credential>]
  requires_user_ack: true
```

**Critical:** the halt_request itself must NOT contain the raw credential. The `token_pattern` field describes the shape only. Putting the raw secret in a halt payload would propagate the leak via the halt mechanism — exactly what we're trying to prevent.

After release: route to `vault-revoker` (Tier A) for emergency rotation, then `vault-auditor` for trail audit.

## Architecture Note (CodeDeploy Pattern)

Secrets stored in `runtime/vault/` — never in skill files or logs. HMAC-SHA256 per entry (tamper-evident). All log writers call `vault.sanitize(payload)` — strips secret values before write. The vault directory is excluded from every assembly script and from `learning-from-history` exports.

## Anti-patterns this router protects against

- `secret-in-output` — raw credential leaks into a written log, file, or response payload
- `secret-in-halt-payload` — halt mechanism propagates the very leak it should contain
- Direct atom bypass
- `silent-rotation-failure` — rotation appears to succeed but external service still rejects (401 after rotation)
- `breach-protocol-delegated-to-tier-B` — REVOKE delegated below Opus; never permitted
- `unbounded-credential-staleness` — secrets older than rotation policy go undetected (dream-cycle audit guards)

## Nuclear Promotion Note

This skill is in the **Nuclear Core** (always loaded). Decomposed 2026-05-10 using Chain Superiority Principle: 5 atoms (registry/injector/rotator/auditor/revoker) > 1 monolith (199L, priority score 25, GOD_NODE 7 in-links). **vault-revoker is Tier A (Opus) ONLY — never delegate breach protocol to Tier B.**

## Why this skill exists

Every external API call the ecosystem makes traverses a credential — and every prior incident report on credential leakage traced to the same shape: a raw token landed in a log, a commit, or a debug payload because the skill writing the call also held the secret. The fix is structural: centralize the secret, make the path to it the only path, and make the path itself fail-closed and audit-emitting. The five atoms behind this router are that path; this router is the gate that enforces no caller bypasses it.

## Cross-references

- **Composed atoms (internal):** `vault-registry`, `vault-injector`, `vault-rotator`, `vault-auditor`, `vault-revoker`
- **Lab module:** `_lab/bonds/lease_with_renewal.py` (proves the rotate-before-expiry invariant)
- **Feeds:** `system-andon-cord` (P0 pull on leak), `zero-trust-vibesec-auditor` (CRITICAL hand-off), `health-monitor` (rotation-due signal)
- **Operating mode:** Nuclear Core — always loaded; every external call traverses
