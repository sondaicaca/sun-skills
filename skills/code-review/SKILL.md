---
name: code-review
description: "Runs six parallel specialist passes on a diff and emits scored, evidence-backed inline or terminal review findings."
---

# code-review

Turn a raw diff (PR URL or uncommitted local changes) into a **prioritized, actionable review** a human uses to decide merge or commit: severity-ranked issues with file paths, line numbers, evidence quotes, and concrete fix suggestions. PR mode posts inline GitHub comments; local mode emits a terminal report. Same 6-specialist pipeline either way.

> **Tier B — claude-sonnet.** Six parallel specialist passes, then a scorer filter. No financial or security secrets involved beyond reading code.

**The job this skill exists to do well:** most code review output is *noise* — pedantic nits the author already knew about, false positives a linter would catch anyway, drive-by "LGTM" comments that miss the real bug. This skill is opinionated about *signal*. Six specialist passes fire in parallel (bug-hunter, security-auditor, code-quality, test-coverage, contracts, historical-context); their findings are routed through `code-review-scorer` so only issues that pass a confidence-and-impact threshold make it to the human. If zero issues pass, the skill posts nothing — silence is a valid review. Every surviving issue carries a file:line reference, an evidence quote, and a concrete suggestion. If the reviewer could have written the same comment without reading the diff, it failed.

---

## When to use / when not to

**Use it** whenever the user wants a code review — before opening a PR, before merging, before committing locally, or as a sanity-check on a diff. Triggers include "review this PR", "is this safe to merge", "check my uncommitted changes", "review before commit". Both modes share the same pipeline; `mode` is auto-detected from the trigger.

**Don't use it** for:
- Architecture-level design review (→ `engineering:architecture` / ADR skill)
- Pre-deployment readiness checks beyond the diff (→ `engineering:deploy-checklist`)
- Full security audits independent of a diff (→ `owasp-security-checklist`)
- Generating tests from scratch (→ `tdd-protocol`)

---

## Mode Selection

| Trigger | Mode | Input | Output |
|---|---|---|---|
| Open GitHub PR URL or branch named in request | **PR** | PR diff via `gh pr diff` | Inline comments via `mcp__github_inline_comment__create_inline_comment` or `gh api` |
| Staged/unstaged local changes, no PR mentioned | **Local** | `git diff HEAD` + `git diff --cached` | Terminal report (markdown, optional `--json`) |

If both are plausible (e.g., user is on a branch with an open PR), prefer **PR mode** — inline comments are the higher-value surface.

---

## Workflow

**Step 1 — Lock the brief.** Identify mode (PR vs. local), collect the diff source, and confirm something exists to review. In local mode, if `git diff HEAD` + `git diff --cached` are both empty → stop and ask the user to stage files or specify a path. In PR mode, if `gh pr diff` returns empty → confirm the PR URL.

**Step 2 — Prepare context (Phase 1).** Pull the diff, find `CLAUDE.md` / `AGENTS.md` / `README` in changed directories, summarize changed files via 1–5 parallel Haiku agents split by line count. In PR mode, if the PR description is missing, generate one and post it as part of preparation.

**Step 3 — Run 6 specialists in parallel (Phase 2).** Fire all 6 specialist agents concurrently against the diff + context. Each agent returns its raw issue list plus the reason each issue was flagged (CLAUDE.md rule, known bug pattern, git history finding, contract drift, etc.).

**Step 4 — Score and filter (Phase 3).** Route the merged issue list through `code-review-scorer`. Only issues passing the confidence-and-impact threshold proceed to output. Apply false-positive rules (changed-lines-only, not-a-linter-job, not-a-pedantic-nit, not-CLAUDE-silenced, not-intentional-scope).

**Step 5 — Emit mode-specific output.** PR mode → post inline comments only (no overall body, no "LGTM" if zero issues). Local mode → terminal report with quality-gate verdict and severity-grouped issues, with optional `--json` for CI/hook consumption.

**Step 6 — Quality check.** Run the checklist below. If any line fails, fix before shipping the review — a bad review is worse than no review.

---

## Specialist craft (Phase 2 — when each agent fires and what it owns)

### The 6 specialists

| Agent | Fires when | What it owns |
|---|---|---|
| **bug-hunter** | Any code/config changes (not purely cosmetic) | Logic bugs, off-by-one, race conditions, null/undefined paths, resource leaks |
| **security-auditor** | Any code/config changes (not purely cosmetic) | Injection, authn/authz gaps, secret leaks, unsafe deserialization, CSRF, SSRF |
| **code-quality-reviewer** | Any code changes incl. formatting/logic | Readability, naming, complexity, dead code, duplication — surfaces as non-blocking *Improvements* |
| **test-coverage-reviewer** | Code or test files changed | Untested branches, missing edge cases, mocking the thing under test |
| **contracts-reviewer** | Types, API shapes, data models changed | Breaking changes, schema drift, missing migrations, undocumented contract changes |
| **historical-context-reviewer** | High complexity changes or historical context needed | Re-introduction of previously-fixed bugs (via git log/blame), repeated patterns from past incidents |

**Why six and not one mega-agent:** different specialists hold different priors. A bug-hunter primed for off-by-ones will miss a CSRF gap that a security-auditor catches instantly. Parallel fan-out + scorer filter is cheaper and finds more real issues than a single sequential pass.

### What each agent returns

A raw issue object:
```yaml
- severity: critical | high | medium | low
  agent: bug-hunter | security-auditor | ...
  file: path/to/file.py
  lines: 42-47
  description: one-line problem statement
  evidence: exact code quote or pattern reference
  suggestion: concrete fix (code or change to make)
  reason_flagged: CLAUDE.md rule | bug pattern | git history | contract drift | ...
```

### Subtle prod-failure checklist (the bugs that pass tests and fail in production)

These are the high-value classes that a single-threaded, small-data test will not catch — every specialist (esp.

| Look for | Failure class | The tell | Fix |
|---|---|---|---|
| **check then act race** | a condition is checked then acted on as two steps | "if exists → create", balance-check then debit, lock-free read-modify-write | make it atomic — compare and swap / transaction / lock held across both / OCC |
| **silent approval on timeout** | a check/auth/dependency that defaults to ALLOW on timeout/error | `catch → return authorized`, flag defaults on when config service down | fail CLOSED on the security/correctness path; pair a dead-mans-switch |
| **exit zero on failure** | success reported when the op failed or no-op'd | empty `catch{}`, `|| true`, 200 on partial write, hard-coded ok | propagate real status, assert the op happened (read-after-write), exit non-zero |
| **unbatched chatty calls** | one round-trip per item across a high-latency boundary | a loop with a DB/HTTP/disk call inside it | batch / coalesce / dataloader; measure round-trip COUNT |
| **identity by mutable name** | referencing a resource by a name/tag that can change | `:latest`, unpinned dep ranges, mutable URL/tag | pin to an immutable digest/hash/version |
| **validation as warning only** | a check that only warns and is then ignored | a validator whose errors are logged-and-continued, allow-failure CI | make it a fail-closed GATE, or delete it (don't let it rot) |
| **parse-don't-validate** | input validated then passed onward as raw bytes | every consumer re-checks; one forgets (shotgun parsing) | parse to a typed value at the boundary so the type carries the proof |
| **resource-leak-on-error-path** | resource acquired, released only on the happy path | no `finally`/`defer`/`with`; release skipped on early-return/throw | release in `finally`/RAII/`defer`; the error path must free too |
| **shared-mutable-aliasing** | a datum is read by many AND mutated concurrently — aliased *and* mutated at once | a shared field/global/buffer mutated with no writer-lock; a `&mut` smuggled alongside live `&` borrows; a collection mutated mid-iteration | enforce share-immutably-XOR-mutate-exclusively — a writer-lock/RwLock, an exclusive borrow, an MVCC snapshot, or copy-on-write; never alias-and-mutate |

---

## Filter craft (Phase 3 — what the scorer rejects)

### False positive rules (apply before scoring)

**Never flag:**
- Pre-existing issues in **unchanged** lines (the diff defines the review surface)
- Bugs a linter / typechecker / compiler would catch in CI (those are CI's job, not the human reviewer's)
- Pedantic nitpicks a senior engineer wouldn't raise in a real review (variable name preference, trailing whitespace, "I would have done this differently")
- Items explicitly silenced in `CLAUDE.md` or via lint-ignore comments
- Intentional functional changes consistent with the PR's stated scope (a refactor PR removing a feature is not "missing a feature")

### Scorer threshold

`code-review-scorer` gates on **(confidence × impact)**. An issue with high confidence but trivial impact (cosmetic) drops to *Improvements*. An issue with high impact but low confidence (speculative race condition with no evidence) is suppressed unless the agent provides a reproducing trace.

**Silence is a valid output.** If zero issues clear the threshold, PR mode posts nothing and local mode reports `Quality Gate: PASS — no blocking issues`.

---

## Output format

### PR Mode — Inline Comments Only

One comment per surviving issue, posted at the exact `file:line` via `mcp__github_inline_comment__create_inline_comment` or `gh api`. **No overall review body. No "LGTM" if zero issues.**

```
🔴 Critical: [one-line description]
Evidence: [exact code quote or specific reference]
Suggestion: [concrete fix — code snippet if short, instruction if long]
```

Severity icons: 🔴 Critical · 🟠 High · 🟡 Medium · 🟢 Low. Same body format at every severity.

### Local Mode — Terminal Report

```markdown
# Local Changes Review Report
Quality Gate: PASS | FAIL
Issues: X critical, X high, X medium, X low
---
🔴 Critical: [desc] — File: path:lines
  Evidence: [specific code reference]
  Suggestion: [concrete fix]

🟠 High: [desc] — File: path:lines
  Evidence: ...
  Suggestion: ...

🟡 Medium / 🟢 Low (same shape)

## Improvements (from code-quality-reviewer)
[non-blocking suggestions — naming, readability, small refactors]
```

`Quality Gate: FAIL` whenever any **critical** or **high** survives the scorer. `--json` flag emits the same data as a structured JSON object for CI integration and pre-commit hooks.

---

## Worked example

**Input:** *"review my uncommitted changes"* — local mode, `git diff HEAD` shows changes to `api/auth.py` (added JWT refresh endpoint) and `api/auth.test.py` (one new test).

**Step 1 — Diff captured (excerpt):**

```python
# api/auth.py (added)
@app.route('/auth/refresh', methods=['POST'])
def refresh_token():
    old_token = request.json.get('token')
    payload = jwt.decode(old_token, verify=False)   # ← line 47
    user_id = payload['user_id']
    new_token = jwt.encode({'user_id': user_id}, SECRET, algorithm='HS256')
    return {'token': new_token}

# api/auth.test.py (added)
def test_refresh_returns_token():
    resp = client.post('/auth/refresh', json={'token': valid_token})
    assert resp.status_code == 200
    assert 'token' in resp.json
```

**Step 2 — Context found:** `api/CLAUDE.md` rule: *"All JWT decode calls must verify signature; `verify=False` is forbidden outside test fixtures."*

**Step 3 — Specialists fire (parallel):**

- `security-auditor` → **CRITICAL** at `auth.py:47` — `jwt.decode(..., verify=False)` accepts unsigned tokens; any attacker can forge a `user_id` and mint a valid refresh token. (Reason: CLAUDE.md rule + classic JWT bypass pattern.)
- `bug-hunter` → **HIGH** at `auth.py:47-52` — no expiry check on `old_token`; expired tokens refresh forever.
- `test-coverage-reviewer` → **MEDIUM** at `auth.test.py` — only happy path tested; missing: expired token, tampered token, missing token.
- `contracts-reviewer` → no findings (endpoint is additive, no breaking change).
- `code-quality-reviewer` → *Improvement* — extract `_mint_token(user_id)` helper; `auth.py` already has `jwt.encode` in two places.
- `historical-context-reviewer` → **HIGH** at `auth.py:47` — `git log -S 'verify=False'` shows this exact pattern was reverted in commit `a3f21c8` (2025-09) after a security incident. Re-introduction.

**Step 4 — Scorer filter:** all 4 blocking issues pass (high confidence, high impact, all in changed lines, not linter-territory). Improvement passes to non-blocking section.

**Step 5 — Local mode terminal report:**

```markdown
# Local Changes Review Report
Quality Gate: FAIL
Issues: 1 critical, 2 high, 1 medium, 0 low
---
🔴 Critical: JWT signature verification disabled — accepts forged tokens — File: api/auth.py:47
  Evidence: `jwt.decode(old_token, verify=False)` — CLAUDE.md forbids verify=False outside test fixtures
  Suggestion: `jwt.decode(old_token, SECRET, algorithms=['HS256'])` — verify signature; reject on InvalidTokenError

🟠 High: Re-introduces previously-reverted security pattern — File: api/auth.py:47
  Evidence: identical `verify=False` line was removed in commit a3f21c8 (Sep 2025 incident response)
  Suggestion: see Critical above; also add a regression test that asserts a tampered token is rejected

🟠 High: No expiry check on old_token — expired tokens refresh forever — File: api/auth.py:47-52
  Evidence: payload is decoded but `exp` claim is never inspected
  Suggestion: after decode, check `payload['exp'] > time.time()`; reject with 401 if expired

🟡 Medium: Refresh endpoint test covers happy path only — File: api/auth.test.py
  Evidence: single test `test_refresh_returns_token`; no expired/tampered/missing-token cases
  Suggestion: add `test_refresh_rejects_expired`, `test_refresh_rejects_tampered`, `test_refresh_rejects_missing_token`

## Improvements (from code-quality-reviewer)
- `auth.py` has `jwt.encode` in 2 places — extract `_mint_token(user_id)` helper to keep token shape consistent
```

(If this were PR mode, the same four blocking issues would be posted as four inline comments at their exact line refs, no overall body, no "LGTM".)

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is a generic checklist, not a real review | Specialists didn't read the diff | Every issue must quote actual code from the diff in `Evidence` — no quote = drop the issue |
| Flood of false positives | Skipped `code-review-scorer` | Always pipe Phase 2 output through the scorer before emit |
| Critical bug missed | Only ran `code-quality-reviewer` | Always run `bug-hunter` + `security-auditor` on any code/config change |
| Comments on pre-existing code | Phase 3 gap on changed-lines rule | Cross-check each issue's line range against the diff hunks — drop anything outside |
| Review lacks domain context | Skipped `CLAUDE.md` lookup | Phase 1 must search `CLAUDE.md`, `AGENTS.md`, `README` in every changed directory |
| Local: nothing to review | No diff found | Check `git diff HEAD` + `git diff --cached`; if both empty, stop and ask |
| Local: reviewer blocked on large diff | Too many files in one pass | Split by directory; review per module; surface as multiple reports |
| PR: posts "LGTM" with no findings | Reviewer assumed silence is wrong | If zero issues pass the scorer, **post nothing** — silence is a valid PR review |
| Suggestion is vague ("consider refactoring") | Specialist didn't propose the fix | Every issue carries a concrete fix — code snippet, line to change, or specific instruction |
| Same finding from 3 specialists posted 3 times | No de-dupe between specialists | Scorer de-dupes on `(file, lines, root_cause)` before emit |

---

## Quality check

Run before emit. Any line failing → fix it.

- All 6 specialists fired in parallel (or explicitly skipped per *Fires when* table) — none silently dropped
- `code-review-scorer` ran on the merged Phase 2 output — nothing posted unfiltered
- Every surviving issue references a file path and line range that exists in the diff (changed-lines-only)
- Every surviving issue carries an `Evidence` quote pulled from the actual code, not paraphrased
- Every surviving issue carries a concrete `Suggestion` — a code fix or specific instruction, not "consider..."
- No findings on pre-existing, unchanged lines
- No findings that a linter / typechecker / CI would catch
- No pedantic nits (preference-level naming, whitespace, "I'd do it differently")
- Zero blocking issues → PR mode posts nothing; local mode reports `Quality Gate: PASS` cleanly
- `CLAUDE.md` / `AGENTS.md` in changed directories were read before specialists fired
- De-duped: no issue posted twice from different specialists on the same `(file, lines, root_cause)`

---

## Integration

**Composes with two skills, otherwise standalone for the human reading the review:**
- **Required:** `code-review-scorer` (Phase 3 filter) and `tdd-protocol` (informs `test-coverage-reviewer`)
- Feeds: `code-review-scorer` (which then feeds back into this skill's output)
- Pairs with: `engineering:deploy-checklist` (run review before deploy checklist), `owasp-security-checklist` (deeper security pass if `security-auditor` flags critical), `engineering:incident-response` (if `historical-context-reviewer` finds re-introduction of a previously-fixed bug)
