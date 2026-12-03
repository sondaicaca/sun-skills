---
name: secret-scanner
description: "run secret-detection scanners over a declared target tree and emit a normalized secret_findings envelope that gates secret-remediator"
---

# secret-scanner

**Single job:** run secret-detection scanners over a declared target tree and emit a normalized `secret_findings` envelope that gates `secret-remediator`.

The skill is the verdict layer between raw scanner output (gitleaks / trufflehog / detect-secrets) and the remediation chain. It owns scanner orchestration, severity normalization, and the structured envelope that downstream skills consume. The human-readable findings list is preserved as an output section, but the load-bearing value is the deterministic envelope.

## Input

```yaml
secret_scanner_request:
  scan_target: <string>                     # path to repo or directory (required)
  scan_mode: STAGED | HISTORY | DIR         # default: HISTORY for git repos, DIR for non-git
  branch: <string>                          # default: current branch (HISTORY mode only)
  scanners: <list>                          # default: [gitleaks]; opt-in: trufflehog, detect-secrets
  bounded_time_seconds: <int>               # default: 300 (5 min total budget across all scanners)
  dry_run: <boolean>                        # default: false — when true, list what would be scanned, no execution
```

## Scanner modes

| Mode | Command (gitleaks) | When |
|---|---|---|
| STAGED | `gitleaks protect --staged` | Pre-commit hook — staged-only check |
| HISTORY | `gitleaks detect --source .` | Full repo audit — walks git history |
| DIR | `gitleaks detect --source <path> --no-git` | Non-git directories |

Trufflehog and detect-secrets map to equivalent modes; HISTORY is the audit-grade choice for any git-tracked target.

## Severity normalization

Each scanner emits its own severity vocabulary. The skill normalizes to a fixed 4-level enum so downstream consumers can branch deterministically.

| Normalized | Maps from |
|---|---|
| `critical` | gitleaks `Critical`, trufflehog `Verified`, detect-secrets `HighEntropyString` + verified provider |
| `high` | gitleaks `High`, trufflehog `Unverified` + known provider, generic AWS/GCP/Azure keys |
| `medium` | gitleaks `Medium`, internal service tokens, base64 blobs with provider hints |
| `low` | gitleaks `Low`, detect-secrets `KeywordDetector` heuristic-only matches |

## Protocol

```
1. VALIDATE TARGET
   resolve scan_target to absolute path
   if not exists: return FAIL_CLOSED with reason="target_not_found"
   detect git vs non-git
   if scan_mode unset: default HISTORY for git, DIR for non-git

2. DRY-RUN CHECK
   if request.dry_run == true:
     enumerate files that would be scanned (respect .gitignore if scan_mode != HISTORY)
     return secret_findings with status=SKIPPED, findings=[], dry_run=true

3. FOR EACH scanner in request.scanners
   a. allocate per-scanner budget = bounded_time_seconds / len(scanners)
   b. invoke scanner subprocess with per-scanner budget timeout
   c. on timeout: record status=PARTIAL for that scanner; continue
   d. on non-zero exit (other than findings-present): record status=FAIL; continue
   e. parse JSON output; normalize each finding:
        - map severity per normalization table
        - redact match value (keep first 4 + last 4 chars, mask middle)
        - extract commit_ref where available
   f. dedupe across scanners by (file, line, secret_type) — keep highest severity

4. CHECK BUDGET
   if total elapsed > request.bounded_time_seconds:
     stop iteration; emit PARTIAL secret_findings

5. COUNT + LOG
   compute counts_by_severity
   write summary to learning-from-history

6. RETURN secret_findings envelope
```

## Output

```yaml
secret_findings:
  findings:
    - secret_type: aws_access_key
      file: config/staging.env
      line: 14
      severity: critical
      commit_ref: a3f9c21
      scanner: gitleaks
      redacted_match: "AKIA****************WXYZ"
    - secret_type: stripe_test_key
      file: tests/fixtures.py
      line: 42
      severity: medium
      commit_ref: 88be104
      scanner: trufflehog
      redacted_match: "sk_t****************_abc"
  counts_by_severity:
    critical: 1
    high: 0
    medium: 1
    low: 0
  scanners_run:
    - name: gitleaks
      status: COMPLETE
      duration_ms: 1840
    - name: trufflehog
      status: COMPLETE
      duration_ms: 3210
  scan_target: /repo/path
  scan_mode: HISTORY
  duration_ms: 5071
  dry_run: false
  status: COMPLETE
```

Human-readable summary (rendered alongside the envelope for the review queue):

```
SECRET SCAN SUMMARY — /repo/path (HISTORY mode)
  Critical: 1 | High: 0 | Medium: 1 | Low: 0
  config/staging.env:14  [critical]  aws_access_key   (gitleaks, commit a3f9c21)
  tests/fixtures.py:42   [medium]    stripe_test_key  (trufflehog, commit 88be104)
  Next: pass to secret-remediator (findings > 0).
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Pre-commit hook | git commit (STAGED mode) | per commit |
| Sentinel chain | `owasp-security-checklist` invokes during audit | per audit |
| Dream cycle Phase 4 | security sweep | per dream cycle |
| Manual user | `/security` or "scan for secrets" | on demand |

## Safety contract

- **Idempotent** — same target + same git HEAD + same scanner set → byte-identical `secret_findings` envelope. Scanners read files; they never mutate the target tree. Repeat runs are safe.
- **Bounded** — default 300s total budget across all scanners; each scanner gets `budget / N`. Timeout emits `PARTIAL` per scanner and `PARTIAL` at envelope level. Skill never hangs on a runaway scanner.
- **Dry-run** — `dry_run: true` enumerates files that would be scanned and returns `status: SKIPPED` with `findings: []`. No scanner subprocess is launched.
- **Fail-closed** — on missing target, on every scanner failing, on parse error of scanner output: return `status: FAIL_CLOSED` with `findings: []` and explicit `reason`. Downstream consumers (especially `secret-remediator`) treat FAIL_CLOSED as "do not proceed" — never as "no secrets found".
- **Reversible** — scan is read-only; there is nothing to revert. Findings envelope is written to a timestamped audit file; superseded envelopes are archived, not overwritten in place.

## Anti-patterns this skill protects against

- `working-directory-only-scan` — `gitleaks detect --no-git` misses secrets committed in git history; HISTORY mode is the default for git repos.
- `gitignore-blind-spot` — secrets in `.gitignored` files may still live in git history from before they were ignored; HISTORY mode walks history regardless of current `.gitignore`.
- `severity-cherry-pick` — treating medium severity as non-urgent. Internal service tokens often land medium; all findings pass to `secret-remediator` regardless of severity.
- `detection-without-remediation` — a scan envelope with no remediation handoff is worse than no scan; envelope explicitly names the next-hop consumer.
- `silent-fail-as-clean` — a scanner crash that yields empty output must NOT be reported as "no secrets". `FAIL_CLOSED` is the registered fail mode.
- `unredacted-secret-in-output` — raw secret values in findings would themselves leak; envelope always carries `redacted_match`, never the live string.

## Why this skill exists

Direct evidence motivating: hardcoded credentials are the single most common pre-deploy security failure, and the remediation step (`secret-remediator`) needs a deterministic, severity-classified envelope to decide whether to rotate, redact, or block the commit. A free-form findings list cannot gate an automated remediation chain — the gate needs a typed verdict with explicit fail-closed semantics so a crashed scanner never reads as "clean".

## Cross-references

- **Feeds into:** `secret-remediator` (consumes envelope when `findings > 0` or `status == FAIL_CLOSED`).
- **Invoked by:** `owasp-security-checklist`, pre-commit hooks, dream cycle Phase 4.
- **Composes with:** `debugger-5whys-trace` (root-cause on unexpected scanner failures), `learning-from-history` (audit log of every scan run).
