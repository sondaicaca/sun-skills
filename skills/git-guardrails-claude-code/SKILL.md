---
name: git-guardrails-claude-code
description: "install a Claude Code PreToolUse Bash-matcher hook that blocks a fixed list of destructive git commands before they execute"
---

# git-guardrails-claude-code

**Single job:** install a Claude Code `PreToolUse` Bash-matcher hook that blocks a fixed list of destructive git commands before they execute.

This is a system skill because the artifact it lays down (hook script + `settings.json` merge) is consumed by **Claude Code's runtime**, not by a human reader. The user does not edit the output; the system reads it on every Bash tool invocation to gate dangerous operations. It owns one job — wiring the guardrail — and is deterministic, idempotent, and fail-closed.

## Input

```yaml
guardrails_install_request:
  scope: <enum: project | global>           # required — no default, ask if missing
  blocked_patterns: <list[str]>             # optional — default policy below
  source_script_path: <string>              # default: scripts/block-dangerous-git.sh in skill dir
  bounded_time_seconds: <int>               # default: 30
  dry_run: <boolean>                        # default: false — when true, print effects, write nothing
```

## Default policy

When `blocked_patterns` is omitted, the hook script ships with this default block list. Editing this list is a supported customization (Step 5).

| Pattern | Why blocked | Severity |
|---|---|---|
| `git push` (any args, incl. `--force`, `-f`, `--force-with-lease`) | Publishes to remote — irreversible from agent's side | HARD BLOCK |
| `git reset --hard` | Discards uncommitted work | HARD BLOCK |
| `git clean -f` / `git clean -fd` / `git clean -fx` | Deletes untracked files irreversibly | HARD BLOCK |
| `git branch -D` | Force-deletes a branch (loses unmerged commits) | HARD BLOCK |
| `git checkout .` / `git restore .` (no path arg) | Discards all working-tree changes | HARD BLOCK |

Hook exits with status `2` and writes a `BLOCKED: <reason>` line to stderr — Claude Code interprets this as a denial of the tool call.

## Protocol

```
1. RESOLVE SCOPE
   if request.scope absent:
     ask user: "project or global?" (single batched question, then proceed)
   set hook_path, settings_path from scope:
     project: hook_path = ".claude/hooks/block-dangerous-git.sh"
              settings_path = ".claude/settings.json"
     global:  hook_path = "~/.claude/hooks/block-dangerous-git.sh"
              settings_path = "~/.claude/settings.json"

2. PRE-FLIGHT
   if dry_run: announce planned writes; skip mutation steps.
   verify source_script_path exists; else FAIL-CLOSED → status: SKIPPED, error reported.

3. COPY HOOK SCRIPT
   mkdir -p (dirname hook_path)
   if file at hook_path already exists:
     diff vs source; if identical → SKIP copy; if different → backup to hook_path + ".bak.<ts>"
                                                              then copy.
   else: copy source → hook_path.
   chmod +x hook_path.

4. APPLY CUSTOM PATTERNS (if request.blocked_patterns provided)
   edit hook_path's pattern list in-place (idempotent — replaces full block, no append-on-rerun).

5. MERGE SETTINGS
   if settings_path does not exist:
     write minimal settings:
       { "hooks": { "PreToolUse": [ { "matcher": "Bash",
                                      "hooks": [ { "type": "command",
                                                   "command": "<resolved hook_path>" } ] } ] } }
   else:
     parse settings_path as JSON; if parse fails → FAIL-CLOSED, do not write.
     locate hooks.PreToolUse array (create if absent).
     locate entry with matcher == "Bash" (create if absent).
     locate command entry referencing block-dangerous-git.sh (create if absent — never duplicate).
     write back, preserving all unrelated keys and formatting where possible.

6. VERIFY
   run: echo '{"tool_input":{"command":"git push origin main"}}' | <hook_path>
   capture exit code (expect 2) and stderr (expect contains "BLOCKED").
   on mismatch → status: PARTIAL, surface verification_exit_code in result.

7. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     stop; emit PARTIAL result.

8. LOG
   write summary to learning-from-history

9. RETURN guardrails_install_result
```

## Output

```yaml
guardrails_install_result:
  scope: project
  hook_path: .claude/hooks/block-dangerous-git.sh
  settings_path: .claude/settings.json
  blocked_patterns:
    - "git push"
    - "git reset --hard"
    - "git clean -f"
    - "git branch -D"
    - "git checkout ."
  hook_executable: true
  settings_merged: true                # true = merged into existing; false = created fresh
  verification_exit_code: 2            # 2 == BLOCKED (expected)
  dry_run: false
  status: COMPLETE                     # COMPLETE | PARTIAL | SKIPPED
  duration_ms: 412
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Manual user | `/route set-up-git-guardrails` or any trigger intent above | on demand (typically once per repo / once per machine) |
| Onboarding chain | new-machine-setup includes this in default guardrail stack | per new machine |
| `coding-behavior-guardrails` v-future | invoked when guardrail health-check finds the hook missing | per session bootstrap |

## Safety contract

- **Idempotent** — re-running on a configured environment is a safe no-op: identical hook script is skipped, duplicate `settings.json` entries are not appended, and the verification step re-confirms `exit 2`. Operates on declared-state (the hook is present and wired), not on deltas.
- **Bounded** — default 30s budget per invocation. Exceeds budget → emits `PARTIAL`, never hangs (no network calls; only local file ops).
- **Dry-run** — `dry_run: true` prints every planned write (file paths, settings diff, chmod target) without mutating disk.
- **Fail-closed** — on settings JSON parse failure, missing source script, or write permission error, the skill **stops** and emits `SKIPPED` with the error. It never partial-applies (e.g. copies the script but skips settings merge), because a half-installed guardrail is worse than no guardrail — it implies protection that isn't there.
- **Reversible** — pre-existing `settings.json` is parsed and merged (never overwritten); pre-existing hook script is backed up to `*.bak.<timestamp>` before replacement. Uninstall is: remove the matcher entry from `settings.json` and delete the hook file.
- **Verification gate** — the install is not considered `COMPLETE` until the post-install `echo … | hook` test returns exit 2 with a BLOCKED stderr line. A green install without the verification step shipping is treated as `PARTIAL`.

## Anti-patterns this skill protects against

- `unguarded-destructive-git` — agent runs `git push --force` or `git reset --hard` autonomously and irreversibly damages the user's repo state.
- `settings-overwrite` — naive write replaces user's `settings.json`, destroying unrelated hook/permission/MCP config. Prevented by the merge protocol in Step 5.
- `silent-half-install` — hook copied but `settings.json` not wired (or vice versa), giving false confidence. Prevented by fail-closed + verification gate.
- `duplicate-hook-entry` — re-running appends a second matcher block, inflating `settings.json` and causing duplicate denials. Prevented by Step 5's locate-or-create logic.
- `non-executable-hook` — hook script copied without `chmod +x`, so Claude Code silently skips it. Prevented by Step 3's mandatory chmod.

## Why this skill exists
