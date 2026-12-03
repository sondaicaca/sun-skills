---
name: scaffold-exercises
description: "Generates a lint-clean course section folder tree with filled stub files and shell creation commands."
---

# scaffold-exercises

Turn a plain-English lesson plan into a **complete, lint-clean exercise directory**: the full folder tree, every `readme.md` and `main.ts` filled with non-empty starter content, the exact shell commands to create it, the lint validation report, and a quality check. Standalone — emits the entire package in one pass, ready to paste into the repo and commit.

> **Tier B — claude-sonnet.** Mechanical structure with light authoring (titles, descriptions, TODO comments). No reasoning beyond curriculum naming.

**The job this skill exists to do well:** most scaffolds are thin because they emit empty folders and `.gitkeep` placeholders, then the user spends an hour writing titles and stub copy. This skill is opinionated about *completeness* — every variant folder ships with a real `readme.md` title + 1–3 line description, every `problem/main.ts` carries a real `TODO` aimed at the exercise's learning objective, and every move uses `git mv`. If the output is just `mkdir` commands without filled file bodies, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to lay out a new course section, stub a single exercise variant, or restructure an existing exercises tree — even casually ("add three more exercises under section 04", "turn this outline into folders").

**Don't use it** for: writing the *actual* lesson copy past a stub (→ author manually or `→ write-spec`), recording video walkthroughs (→ `video-script-engine`), or scaffolding non-`ai-hero-cli` repos (the lint contract is specific — adapt the rules but expect drift).

---

## Workflow

**Step 1 — Lock the brief.** Collect: section name, exercise list with variant types, section number, exercises root, package manager, code-or-explainer. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `section_number` — default to `XX` (placeholder) and note that the author should pick before committing.

**Step 2 — Lay out the tree.** Before writing any file body, render the full directory as a tree block. Verify naming format (dash-case, `XX-section`, `XX.YY-exercise`) against the rules. A wrong path here cascades into every later step.

**Step 3 — Author file contents.** For each `readme.md`, write a real title from the exercise name plus a 1–3 line description that previews the learning objective. For each `main.ts`, write `// TODO:` aimed at the actual exercise, not generic boilerplate.

**Step 4 — Emit commands.** Produce the exact `mkdir -p` + `cat > … <<EOF` block the user can paste, in order. Group by section so the script is re-runnable.

**Step 5 — Predict the lint report.** Walk every file against the lint contract (no empty `readme.md`, no `.gitkeep`, `main.ts` >1 line if present, dash-case, etc.) and emit the expected `pnpm ai-hero-cli internal lint` output. Mark anything ambiguous so the author runs lint locally before commit.

**Step 6 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Scaffold craft

### Naming format (and why)

The lint rule is mechanical, but the *reason* is human: students grep by section number and tab-complete by exercise prefix. Drift breaks both.

| Element | Format | Example |
|---|---|---|
| Section folder | `XX-dash-case-name/` | `04-async-error-handling/` |
| Exercise folder | `XX.YY-dash-case-name/` | `04.02-error-boundaries/` |
| Variant folder | `{problem,solution,explainer}/` | `problem/` |
| All names | lowercase, hyphens only — no spaces, no underscores, no caps | `try-catch-basics` not `tryCatchBasics` |

**Rule:** `XX` is the section's two-digit number, padded. `YY` is the exercise's two-digit number within the section, padded. Padding matters — `01` sorts before `10` lexically; `1` does not.

### Variant choice (and why)

Pick the lightest variant that does the job. Mixing variants in one exercise is fine when they serve different audiences.

| Variant | What's in it | Use when |
|---|---|---|
| `problem/` | student workspace — code with `// TODO:` markers, failing tests welcome | the exercise teaches by *doing* — student writes the missing code |
| `solution/` | reference implementation — what `problem/` becomes when solved | always paired with `problem/`; never ship a problem without a solution |
| `explainer/` | concept walkthrough — prose-first, no TODOs, no missing code | the exercise teaches by *reading* — concept, pattern, or "why" content |

**Default to `explainer/`** when stubbing without detail — it has the lightest content contract and the lowest chance of shipping broken code.

### Stub content that actually passes lint

The lint rule says "non-empty `readme.md`" — but a one-line title passes the linter and fails the *student*. Treat the lint contract as the floor, not the ceiling:

- **Title line** — derived from the exercise folder name, title-cased and de-dashed. `04.02-error-boundaries/explainer/readme.md` → `# Error Boundaries`.
- **One-line orientation** — what the student will learn or do here, written in second person. *"You'll wrap a risky async call in a boundary that recovers gracefully."*
- **Optional 1–2 line preview** — only if it adds signal; cut if it's filler.

For `problem/main.ts`, the `// TODO:` must reference the *actual* exercise objective, not "// TODO: implement". A generic TODO is a tell that the scaffold was thoughtless.

### Code vs. no-code rule

The lint contract says: if a subfolder has code, `main.ts` must be >1 line. Translation: never emit a 1-line `main.ts` "to be safe" — either include real starter code (imports, a function signature, the TODO) or omit `main.ts` entirely and ship only the `readme.md`.

For an `explainer/`, **omit** `main.ts` unless the explainer literally shows code. For a `problem/`, **include** `main.ts` with at minimum: an import line, a function signature or `const x = ...`, and a `// TODO:` line — three real lines.

### Moves and renames

Once a folder is in git, plain `mv` orphans its history. Always:

```
git mv exercises/04-old-name exercises/04-new-name
git mv exercises/04-section/04.01-old exercises/04-section/04.01-new
```

Re-run lint after every move — the rename may have broken a reference in a sibling `readme.md`. Lint catches dangling references; the user should not.

---

## Output format

Always deliver all seven sections, in this order. Never deliver a tree without file contents — that is half a scaffold.

```
## EXERCISE SCAFFOLD — [section title]

### 1. BRIEF
Section · Number · Exercise count · Variant mix · Root · Package manager

### 2. TREE
[full directory tree, every leaf shown]

### 3. FILE CONTENTS
[every readme.md and main.ts emitted in full, fenced by path]

### 4. COMMANDS
[paste-and-run shell block: mkdir -p, cat > … <<EOF blocks, in order]

### 5. LINT REPORT
[predicted output of `<pm> ai-hero-cli internal lint`, with PASS/FAIL per file]

### 6. MOVES/RENAMES
[git mv commands if the brief implied any restructure, else "none"]

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"scaffold a section called 'async error handling' with three exercises: try/catch basics (problem+solution), error boundaries (explainer), retry with backoff (problem+solution)"* — section_number: 04, default_variant: explainer (overridden per-exercise), exercises_root: `exercises/`, package_manager: pnpm, has_code: mixed.

### 1. BRIEF
Section: **Async Error Handling** · Number: **04** · Exercise count: **3** · Variant mix: 2× problem+solution, 1× explainer · Root: `exercises/` · Package manager: `pnpm`

### 2. TREE

```
exercises/
└── 04-async-error-handling/
    ├── 04.01-try-catch-basics/
    │   ├── problem/
    │   │   ├── readme.md
    │   │   └── main.ts
    │   └── solution/
    │       ├── readme.md
    │       └── main.ts
    ├── 04.02-error-boundaries/
    │   └── explainer/
    │       └── readme.md
    └── 04.03-retry-with-backoff/
        ├── problem/
        │   ├── readme.md
        │   └── main.ts
        └── solution/
            ├── readme.md
            └── main.ts
```

### 3. FILE CONTENTS

**`exercises/04-async-error-handling/04.01-try-catch-basics/problem/readme.md`**
```md
# Try/Catch Basics
You'll wrap an async `fetch` call in a `try/catch` block so that a network failure returns a structured error instead of crashing the caller.
```

**`exercises/04-async-error-handling/04.01-try-catch-basics/problem/main.ts`**
```ts
type Result<T> = { ok: true; value: T } | { ok: false; error: string };

export async function fetchUser(id: string): Promise<Result<{ id: string; name: string }>> {
  // TODO: wrap the fetch in try/catch and return a structured Result instead of throwing
  const res = await fetch(`/api/users/${id}`);
  return { ok: true, value: await res.json() };
}
```

**`exercises/04-async-error-handling/04.01-try-catch-basics/solution/readme.md`**
```md
# Try/Catch Basics — Solution
Reference implementation: `fetchUser` returns `{ ok: false, error }` on network failure, never throws.
```

**`exercises/04-async-error-handling/04.01-try-catch-basics/solution/main.ts`**
```ts
type Result<T> = { ok: true; value: T } | { ok: false; error: string };

export async function fetchUser(id: string): Promise<Result<{ id: string; name: string }>> {
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) return { ok: false, error: `HTTP ${res.status}` };
    return { ok: true, value: await res.json() };
  } catch (err) {
    return { ok: false, error: err instanceof Error ? err.message : "unknown" };
  }
}
```

**`exercises/04-async-error-handling/04.02-error-boundaries/explainer/readme.md`**
```md
# Error Boundaries
A short walkthrough of what an error boundary actually is at the async-function level — a region of code where failures are converted to values instead of propagated as exceptions.
You'll see why "throw at the leaves, catch at the boundary" is the rule, and where the boundary belongs in a typical service.
```

**`exercises/04-async-error-handling/04.03-retry-with-backoff/problem/readme.md`**
```md
# Retry with Backoff
You'll implement a retry wrapper that re-attempts a flaky async call up to N times with exponential backoff, and gives up gracefully on a non-retryable error.
```

**`exercises/04-async-error-handling/04.03-retry-with-backoff/problem/main.ts`**
```ts
export async function retry<T>(
  fn: () => Promise<T>,
  opts: { attempts: number; baseMs: number }
): Promise<T> {
  // TODO: try fn() up to opts.attempts times, waiting baseMs * 2^(n-1) between attempts
  // TODO: if the error has { retryable: false }, give up immediately
  return fn();
}
```

**`exercises/04-async-error-handling/04.03-retry-with-backoff/solution/readme.md`**
```md
# Retry with Backoff — Solution
Reference implementation: exponential backoff with `attempts` and `baseMs`, short-circuits on `retryable: false`.
```

**`exercises/04-async-error-handling/04.03-retry-with-backoff/solution/main.ts`**
```ts
const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

export async function retry<T>(
  fn: () => Promise<T>,
  opts: { attempts: number; baseMs: number }
): Promise<T> {
  let lastErr: unknown;
  for (let i = 1; i <= opts.attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      lastErr = err;
      if (err && typeof err === "object" && (err as { retryable?: boolean }).retryable === false) break;
      if (i < opts.attempts) await sleep(opts.baseMs * 2 ** (i - 1));
    }
  }
  throw lastErr;
}
```

### 4. COMMANDS

```sh
# Section + exercises
mkdir -p exercises/04-async-error-handling/04.01-try-catch-basics/problem
mkdir -p exercises/04-async-error-handling/04.01-try-catch-basics/solution
mkdir -p exercises/04-async-error-handling/04.02-error-boundaries/explainer
mkdir -p exercises/04-async-error-handling/04.03-retry-with-backoff/problem
mkdir -p exercises/04-async-error-handling/04.03-retry-with-backoff/solution

# 04.01 — try/catch basics
cat > exercises/04-async-error-handling/04.01-try-catch-basics/problem/readme.md <<'EOF'
# Try/Catch Basics
You'll wrap an async `fetch` call in a `try/catch` block so that a network failure returns a structured error instead of crashing the caller.
EOF

cat > exercises/04-async-error-handling/04.01-try-catch-basics/problem/main.ts <<'EOF'
type Result<T> = { ok: true; value: T } | { ok: false; error: string };

export async function fetchUser(id: string): Promise<Result<{ id: string; name: string }>> {
  // TODO: wrap the fetch in try/catch and return a structured Result instead of throwing
  const res = await fetch(`/api/users/${id}`);
  return { ok: true, value: await res.json() };
}
EOF

cat > exercises/04-async-error-handling/04.01-try-catch-basics/solution/readme.md <<'EOF'
# Try/Catch Basics — Solution
Reference implementation: `fetchUser` returns `{ ok: false, error }` on network failure, never throws.
EOF

cat > exercises/04-async-error-handling/04.01-try-catch-basics/solution/main.ts <<'EOF'
type Result<T> = { ok: true; value: T } | { ok: false; error: string };

export async function fetchUser(id: string): Promise<Result<{ id: string; name: string }>> {
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) return { ok: false, error: `HTTP ${res.status}` };
    return { ok: true, value: await res.json() };
  } catch (err) {
    return { ok: false, error: err instanceof Error ? err.message : "unknown" };
  }
}
EOF

# 04.02 — error boundaries (explainer only, no main.ts)
cat > exercises/04-async-error-handling/04.02-error-boundaries/explainer/readme.md <<'EOF'
# Error Boundaries
A short walkthrough of what an error boundary actually is at the async-function level — a region of code where failures are converted to values instead of propagated as exceptions.
You'll see why "throw at the leaves, catch at the boundary" is the rule, and where the boundary belongs in a typical service.
EOF

# 04.03 — retry with backoff
cat > exercises/04-async-error-handling/04.03-retry-with-backoff/problem/readme.md <<'EOF'
# Retry with Backoff
You'll implement a retry wrapper that re-attempts a flaky async call up to N times with exponential backoff, and gives up gracefully on a non-retryable error.
EOF

cat > exercises/04-async-error-handling/04.03-retry-with-backoff/problem/main.ts <<'EOF'
export async function retry<T>(
  fn: () => Promise<T>,
  opts: { attempts: number; baseMs: number }
): Promise<T> {
  // TODO: try fn() up to opts.attempts times, waiting baseMs * 2^(n-1) between attempts
  // TODO: if the error has { retryable: false }, give up immediately
  return fn();
}
EOF

cat > exercises/04-async-error-handling/04.03-retry-with-backoff/solution/readme.md <<'EOF'
# Retry with Backoff — Solution
Reference implementation: exponential backoff with `attempts` and `baseMs`, short-circuits on `retryable: false`.
EOF

cat > exercises/04-async-error-handling/04.03-retry-with-backoff/solution/main.ts <<'EOF'
const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

export async function retry<T>(
  fn: () => Promise<T>,
  opts: { attempts: number; baseMs: number }
): Promise<T> {
  let lastErr: unknown;
  for (let i = 1; i <= opts.attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      lastErr = err;
      if (err && typeof err === "object" && (err as { retryable?: boolean }).retryable === false) break;
      if (i < opts.attempts) await sleep(opts.baseMs * 2 ** (i - 1));
    }
  }
  throw lastErr;
}
EOF

# Validate
pnpm ai-hero-cli internal lint
```

### 5. LINT REPORT

Predicted output of `pnpm ai-hero-cli internal lint`:

```
checking exercises/04-async-error-handling
  04.01-try-catch-basics/
    problem/readme.md           PASS (non-empty, title present)
    problem/main.ts             PASS (4 lines, has TODO + signature)
    solution/readme.md          PASS (non-empty, title present)
    solution/main.ts            PASS (11 lines, executable)
  04.02-error-boundaries/
    explainer/readme.md         PASS (non-empty, no code expected)
  04.03-retry-with-backoff/
    problem/readme.md           PASS
    problem/main.ts             PASS (8 lines, has TODOs + signature)
    solution/readme.md          PASS
    solution/main.ts            PASS (16 lines, executable)
naming: all paths dash-case, XX / XX.YY format respected — PASS
gitkeep check: none found — PASS
result: 0 errors, 0 warnings
```

If lint fails locally, the most likely cause is a copy-paste artifact (curly quotes, BOM, accidental whitespace-only line in `main.ts`). Re-emit the offending file from the FILE CONTENTS section above.

### 6. MOVES/RENAMES

None — this is a fresh section, no existing folders are touched.

### 7. QUALITY CHECK
- Every variant folder ships with a non-empty `readme.md` — title + orientation line ✅
- Every `problem/main.ts` carries a real TODO aimed at the exercise objective, not "// TODO: implement" ✅
- Every `problem/` is paired with a `solution/` ✅
- `explainer/` has no `main.ts` (no code, no lint risk) ✅
- All names are dash-case, lowercase, `XX-` / `XX.YY-` padded ✅
- No `.gitkeep` files anywhere ✅
- Commands are paste-runnable in order, no missing parent directory ✅
- Lint report predicts PASS for every file ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is `mkdir` commands without file bodies | Skill stopped at the tree | Step 6 forbids shipping a tree without FILE CONTENTS — every readme and main.ts emitted in full |
| Output could have been written without the specific input | Generic exercise titles + placeholder TODOs | Every title de-dashed from the actual exercise name; every TODO references the actual objective |
| Lint failure: empty readme | Title-only stub the linter accepts but the student can't use | One title line + one orientation line, minimum |
| Lint failure: `.gitkeep` files | Old habit from generic scaffolders | Lint blocks `.gitkeep` — use stub readme instead |
| Lint failure: 1-line `main.ts` | Emitting a placeholder to be safe | Either real starter code (≥3 lines) or omit `main.ts` entirely |
| `git` history lost on rename | `mv` instead of `git mv` | Always `git mv` for moves/renames; re-run lint after |
| `1` sorts before `10` chaos | Forgetting to pad section/exercise numbers | Always two-digit: `04` not `4`, `04.01` not `04.1` |
| Curly quotes break `main.ts` | Editor auto-replaced `"` in a code block | Re-emit the file from the FILE CONTENTS section; use straight quotes only |
| Problem without solution | Authored a TODO, never wrote the answer | Every `problem/` ships paired with a `solution/` — non-negotiable |
| Generic `// TODO: implement` | Lazy TODO not tied to the exercise | TODO must restate the specific learning objective in plain English |

---

## Quality check

- Completeness — TREE, FILE CONTENTS, COMMANDS, LINT REPORT all present and fully written
- Depth — every variant folder has real readme content; every `problem/main.ts` has a real, exercise-specific TODO
- Input-specificity — section name and every exercise title are drawn from the user's brief, not generic
- Lint-cleanliness — predicted lint output shows PASS for every file; no `.gitkeep`, no empty readmes, no 1-line main.ts
- Naming — all paths dash-case lowercase, sections `XX-`, exercises `XX.YY-`, zero-padded
- Pairing — every `problem/` has a `solution/` sibling; explainers stand alone
- Reversibility — moves/renames use `git mv`, never `mv`

---

## Integration

**Standalone** — emits the full scaffold in one pass. Optionally:
- Fed by: `write-spec` (lesson plan → exercise list), `course-outline` (curriculum → section breakdown).
- Feeds into: `setup-pre-commit` (commit hooks once the section is in place), `code-review-local` (review the solutions before publishing).
