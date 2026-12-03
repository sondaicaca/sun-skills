---
name: setup-pre-commit
description: "Installs Husky + lint-staged + Prettier and writes full hook config files for a JS/TS repo."
---

# setup-pre-commit

Turn a fresh or messy JavaScript/TypeScript repo into one that **cannot accept a broken commit**: detect the package manager, install Husky + lint-staged + Prettier, write a `.husky/pre-commit` hook that formats staged files and runs typecheck/test where they exist, write a `.lintstagedrc`, write a `.prettierrc` *only if no Prettier config exists*, and ship the user a fully-written set of files plus a verification report. Standalone.

> **Tier B — claude-sonnet.** Procedural setup with branching on existing repo state. No financial or security reasoning.

**The job this skill exists to do well:** most "add pre-commit" instructions are thin because they assume npm, assume the scripts exist, and overwrite whatever the user already had. This skill is opinionated about *fitting the repo it lands in* — every command uses the detected package manager, every hook line is gated on the corresponding script existing, every config file is checked for before being written, and the user gets the actual file contents (not a vague "create a husky config") plus a smoke-test commit at the end. If the output could have been written without inspecting the repo, it failed.

---

## When to use / when not to

**Use it** whenever the user wants commit-time formatting, linting, type checking, or test gating on a JS/TS repo — including casual phrasings ("stop me from committing junk", "add prettier on save commit", "wire husky into this project").

**Don't use it** for:
- Server-side Git hooks or CI gates → `setup-github-actions` / a CI-side skill.
- Python repos wanting `pre-commit` (the Python tool) → `setup-precommit-python`.
- Editor-time formatting setup (format-on-save) → `setup-editor-config`.
- Commit-message lint (commitlint, conventional commits) → `setup-commitlint`.

---

## Workflow

**Step 1 — Lock the brief.** Collect: `repo_root`, `package_manager` (or detect), and whether `typecheck`/`test` should run on commit. Read `package.json`, list lockfiles, list existing Prettier configs (`.prettierrc`, `.prettierrc.json`, `.prettierrc.js`, `prettier` key in `package.json`), and check whether `.husky/pre-commit` already exists. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `package_manager` — default to the detected one, and if detection is ambiguous, default to `npm` and note it.

**Step 2 — Plan the changes.** Lay out, before writing any file, exactly which files will be created, which already exist (and must be merged not replaced), and which hook lines will be included. The plan is part of the delivered package — the user sees it before the file contents.

**Step 3 — Compose the files.** Produce the full, final contents of each file: `.husky/pre-commit`, `.lintstagedrc`, `.prettierrc` (only if absent), and the `package.json` diff (just the `scripts.prepare` addition and the new devDependencies). Use the detected package manager in every command.

**Step 4 — Compose the commands.** List the exact commands the user runs, in order, using the detected package manager — install, `husky init`, `chmod +x` (if needed on the platform), the smoke-test commit.

**Step 5 — Compose the verification.** Six explicit checks the user can run, each with the command and the expected result. The last one is a deliberate `git commit` to fire the hook as a smoke test.

**Step 6 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Setup craft

### Detect the package manager from the lockfile, not the README

Lockfiles are the ground truth. README badges and `engines` fields lie often enough to matter. Detection order:

| Lockfile present | Manager |
|---|---|
| `pnpm-lock.yaml` | pnpm |
| `yarn.lock` | yarn |
| `bun.lockb` or `bun.lock` | bun |
| `package-lock.json` | npm |
| none | npm (note the assumption explicitly in NOTES) |

If two lockfiles exist, that itself is a bug — surface it in NOTES and pick the newest by mtime. Do not assume npm just because nothing else matched without saying so.

### Only add a hook line if the script behind it exists

A `.husky/pre-commit` that calls `npm run typecheck` when there is no `typecheck` script aborts the commit with an opaque "missing script" error. Read `package.json.scripts` and gate each line:

| Hook line | Gate |
|---|---|
| `<pm> exec lint-staged` (or `npx lint-staged`) | always include — this is the point |
| `<pm> run typecheck` | only if `scripts.typecheck` exists AND `include_typecheck` is true |
| `<pm> run test` | only if `scripts.test` exists AND it is not the default placeholder `"echo \"Error: no test specified\" && exit 1"` AND `include_test` is true |

When you omit a line, say so in NOTES with the exact reason — the user should not have to guess why their typecheck isn't running on commit.

### Never overwrite an existing Prettier config

Prettier configs accumulate strong opinions (project-wide tab width, semi rules, plugins). Silently replacing one breaks every file in the repo on the next format. Before writing `.prettierrc`, look for, in this order:

- `.prettierrc`, `.prettierrc.json`, `.prettierrc.yaml`, `.prettierrc.yml`, `.prettierrc.js`, `.prettierrc.cjs`, `.prettierrc.mjs`, `.prettierrc.toml`, `prettier.config.js`, `prettier.config.cjs`, `prettier.config.mjs`
- `"prettier"` key inside `package.json`

If any are present, **do not write** `.prettierrc`. State in NOTES: "Existing Prettier config detected at `<path>` — left untouched." If `prettier_overrides` was passed in this case, surface that the overrides were *not* applied and tell the user how to merge them manually.

### Defaults to ship when writing a fresh `.prettierrc`

```json
{
  "useTabs": false,
  "tabWidth": 2,
  "printWidth": 80,
  "singleQuote": false,
  "trailingComma": "es5",
  "semi": true,
  "arrowParens": "always"
}
```

Merge `prettier_overrides` on top before writing.

### Hook permissions

Husky v9+ writes hook files without a shebang. They still need to be executable on POSIX. On Windows, Git for Windows handles the executable bit through the index — `git update-index --chmod=+x .husky/pre-commit` is the portable form. State the platform-correct command in COMMANDS.

### The smoke-test commit is part of the delivery

The setup isn't done until the hooks have fired once. The final command is always a `git commit -m "Add pre-commit hooks (husky + lint-staged + prettier)"` that stages the new and changed files. If it fails, the user knows immediately — and the failure is visible in the same session, not three commits later.

---

## Output format

Always deliver all 7 sections, in this order. Never deliver an outline in place of the full package.

```
## PRE-COMMIT SETUP — [repo name or path]

### 1. BRIEF
Repo · Package manager (detected | declared) · typecheck included (yes/no, why) · test included (yes/no, why) · Existing Prettier config (yes → path | no)

### 2. PLAN
- Files to create: [...]
- Files to modify: [...]
- Files left untouched (and why): [...]

### 3. FILES
Each file shown in full, fenced, with its path as a header. No placeholders.

### 4. COMMANDS
Numbered list of exact shell commands to run, in order, using the detected package manager.

### 5. VERIFICATION
Six checks. Each one: the command, the expected result.

### 6. NOTES
Anything assumed, omitted, or worth surfacing — package-manager ambiguity, missing scripts, existing configs left alone.

### 7. QUALITY CHECK
The checklist below, each line ticked or fixed.
```

---

## Worked example

**Input:** *"set up pre-commit hooks for this Next.js repo — use pnpm, include typecheck, skip tests on commit"* — `repo_root: /workspace/next-app`, `package_manager: pnpm`, `include_typecheck: true`, `include_test: false`, `prettier_overrides: {}`. Inspection finds: `pnpm-lock.yaml` present, `package.json` has `scripts.typecheck = "tsc --noEmit"` and `scripts.test = "vitest"`, no Prettier config anywhere, no existing `.husky/` directory.

### 1. BRIEF
Repo: `/workspace/next-app` (Next.js) · Package manager: **pnpm** (lockfile detected, matches declared) · typecheck included: **yes** (`scripts.typecheck = "tsc --noEmit"` exists) · test included: **no** (user opted out; `scripts.test = "vitest"` exists but `include_test=false`) · Existing Prettier config: **no**.

### 2. PLAN
- **Create:** `.husky/pre-commit`, `.lintstagedrc`, `.prettierrc`
- **Modify:** `package.json` — add `scripts.prepare = "husky"` and `devDependencies` (`husky`, `lint-staged`, `prettier`)
- **Untouched:** none (no existing Prettier config, no existing husky directory)
- **Hook lines included:** `pnpm exec lint-staged`, `pnpm run typecheck`
- **Hook lines omitted:** `pnpm run test` — user opted out (vitest script exists; can be added later)

### 3. FILES

**`.husky/pre-commit`**
```sh
pnpm exec lint-staged
pnpm run typecheck
```

**`.lintstagedrc`**
```json
{
  "*": "prettier --ignore-unknown --write"
}
```

**`.prettierrc`**
```json
{
  "useTabs": false,
  "tabWidth": 2,
  "printWidth": 80,
  "singleQuote": false,
  "trailingComma": "es5",
  "semi": true,
  "arrowParens": "always"
}
```

**`package.json` (additions only — merge these in, do not replace the file)**
```json
{
  "scripts": {
    "prepare": "husky"
  },
  "devDependencies": {
    "husky": "^9.1.0",
    "lint-staged": "^15.2.0",
    "prettier": "^3.3.0"
  }
}
```

### 4. COMMANDS
Run in order, from `/workspace/next-app`:

```sh
# 1. Install dev dependencies
pnpm add -D husky lint-staged prettier

# 2. Initialize Husky (creates .husky/ and adds the prepare script)
pnpm exec husky init

# 3. Overwrite the default .husky/pre-commit with the version above
# (husky init writes a placeholder; replace it with the FILES section content)

# 4. Make the hook executable (portable form — works on POSIX and Git-for-Windows)
git update-index --add --chmod=+x .husky/pre-commit

# 5. Stage everything
git add .husky/pre-commit .lintstagedrc .prettierrc package.json pnpm-lock.yaml

# 6. Smoke-test commit — this fires the new hooks
git commit -m "Add pre-commit hooks (husky + lint-staged + prettier)"
```

### 5. VERIFICATION

| # | Command | Expected |
|---|---|---|
| 1 | `cat .husky/pre-commit` | exactly two lines: `pnpm exec lint-staged` and `pnpm run typecheck` |
| 2 | `cat .lintstagedrc` | one-line JSON with the `prettier --ignore-unknown --write` rule |
| 3 | `node -e "console.log(require('./package.json').scripts.prepare)"` | prints `husky` |
| 4 | `git ls-files --stage .husky/pre-commit` | mode begins with `100755` (executable bit set) |
| 5 | `pnpm exec lint-staged` (on a staged file) | runs Prettier, exits 0 |
| 6 | `git commit -m "Add pre-commit hooks…"` (from step 6 above) | hook runs, formats staged files, runs `tsc --noEmit`, commit succeeds |

### 6. NOTES
- Package manager was declared (`pnpm`) and matched the detected lockfile (`pnpm-lock.yaml`). No ambiguity.
- `test` (vitest) is wired into `package.json` but **not** included in the hook per `include_test=false`. To add it later, append `pnpm run test` to `.husky/pre-commit`.
- No Prettier config existed, so `.prettierrc` was written with defaults. `prettier_overrides` was empty — nothing to merge.
- Husky v9+ hooks do not require a shebang. The executable bit is what matters; step 4 in COMMANDS sets it portably.

### 7. QUALITY CHECK
- Package manager detected from lockfile, not assumed ✅ (pnpm-lock.yaml present)
- Every hook line is gated on its script existing ✅ (typecheck included because script exists; test omitted by user choice)
- No existing Prettier config was overwritten ✅ (none existed; defaults written)
- All file contents shown in full, no placeholders ✅
- Commands use the detected package manager throughout ✅ (no stray `npm`)
- Hook permission step included and portable across POSIX + Git-for-Windows ✅
- Smoke-test commit included as final command ✅
- Every assumption surfaced in NOTES ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the plan | Step 6 forbids shipping an outline — every section must be fully written, including file contents |
| Hook calls `npm run X` in a pnpm repo | Skipped lockfile detection | Detection is Step 1; the manager is named in BRIEF and used in every command |
| Hook aborts every commit with "Missing script: typecheck" | Hook line added without verifying the script exists | Each hook line is gated on `package.json.scripts` containing the script |
| User's existing `.prettierrc` silently replaced | Wrote `.prettierrc` without checking | Check all known Prettier config locations + `package.json["prettier"]`; if any exist, write nothing and surface in NOTES |
| `.husky/pre-commit` written but not executable | Forgot the permission step | COMMANDS always includes the portable `git update-index --chmod=+x` step |
| `package.json` clobbered (existing scripts lost) | Wrote the file instead of merging | FILES shows the *additions only*, and the COMMANDS step adds them via `husky init` + manual merge — never a wholesale write |
| Two lockfiles present, one picked silently | Detection didn't surface the conflict | Multiple-lockfile case is surfaced in NOTES with the newest-by-mtime rule stated |
| Generic output that didn't read the actual repo | Skipped Step 1 inspection | The BRIEF must name concrete fields read from this repo (script names, existing config paths) — if it could have been written without inspection, fail the quality check |
| Smoke-test commit skipped | Steps stopped at "files written" | Final COMMANDS step is always the real `git commit` that fires the hooks |

---

## Quality check

- All 7 output sections present and fully written, no placeholders
- BRIEF names concrete values read from the actual repo (manager, script names, existing config paths)
- Package manager came from the lockfile; if ambiguous, NOTES says so
- Every hook line corresponds to a script that exists in `package.json` (and matches `include_typecheck` / `include_test`)
- No existing Prettier config was overwritten; if one existed it is named in NOTES
- File contents shown in full — every fence has a real body, no `[...]`
- COMMANDS use the detected package manager consistently (no stray `npm` in a pnpm setup)
- Permission step included and portable
- Final command is the smoke-test commit

---

## Integration

**Standalone** — produces a complete package alone. Optionally:
- Feeds into: `setup-commitlint` (commit-message lint, runs in `.husky/commit-msg`), `setup-github-actions` (mirror the same checks server-side as a CI gate), `setup-editor-config` (format-on-save in the editor so Prettier rarely has anything to do at commit time).
- Pairs with: `setup-tdd` — if the user wants `test` on the hook, this skill's `include_test=true` path is the integration point.
