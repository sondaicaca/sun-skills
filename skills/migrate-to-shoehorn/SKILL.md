---
name: migrate-to-shoehorn
description: "Inventories and replaces TypeScript as casts in tests with type-safe shoehorn functions and diffs."
---

# migrate-to-shoehorn

Turn a TypeScript project that uses `as` casts in its tests into a **complete migration package**: an inventory of every cast site, the exact diff for each one (before/after), the install command for the chosen package manager, a verification plan (`tsc --noEmit` + test run), a rollback recipe, and — optionally — a generated DESIGN.md → TypeScript token-types module so design values become compile-time constraints. The output is what a developer pastes into a PR; the skill does the cast-by-cast judgement work (which assertion maps to `fromPartial` vs `fromAny` vs `fromExact`).

> **Tier B — claude-sonnet.** Mechanical migration with per-cast type judgement. No security or financial reasoning required.

**The job this skill exists to do well:** most "migrate to library X" output is thin because it lists patterns and stops. This skill is opinionated about *depth* — every cast in the inventory is classified into the correct shoehorn function based on its surrounding type, every diff is shown end-to-end including the new import line, and the package always ships with a verification plan and a rollback recipe. If the output is "use fromPartial for partial data" without showing the actual diffs for the actual files, the skill failed. The non-negotiable rule is **scope-guard: test-only** — shoehorn is a test-only library and the migration refuses to touch `src/` or production paths even when asked.

---

## When to use / when not to

**Use it** whenever a developer wants `as` casts removed from their TypeScript test files, wants to adopt `@total-typescript/shoehorn`, asks to "make my test mocks type-safe", or wants DESIGN.md tokens turned into a TypeScript union-type module — including casual phrasings ("kill the as casts in my tests", "switch my mocks to fromPartial").

**Don't use it** for:
- Migrating production (`src/`) casts → this skill refuses; that's `typescript-strict-mode-migration`.
- Replacing `any` types in production → `typescript-any-eliminator`.
- Schema generation from JSON / OpenAPI → `zod-from-openapi`.
- Generic test refactors unrelated to type assertions → `test-refactor-engine`.

---

## Workflow

**Step 1 — Lock the brief.** Collect: `repo_root`, `test_globs`, `package_manager`, `include_design_tokens` (and `design_md_path` if true), `scope_guard`. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `package_manager` — default to `npm` and note it. Never stall on `test_globs` — default to the four common test globs and note them. **Hard refusal:** if the user asks to migrate `src/` or production paths, refuse and explain the test-only rule — do not proceed even on insistence.

**Step 2 — Inventory the cast sites.** Run a scoped grep across `test_globs` only and produce a table of every `as` cast: file, line, raw expression, target type, and a classification (`fromPartial` / `fromAny` / `fromExact` / `keep`). Classification rules in *Classification craft* below.

**Step 3 — Produce the diffs.** For every cast, render a unified diff with three lines of context, including the new `import { fromX } from "@total-typescript/shoehorn"` at the top of any file that didn't already have it. One diff hunk per cast site — never collapse multiple sites into a vague "and similar elsewhere".

**Step 4 — (Optional) Generate design-token contracts.** If `include_design_tokens=true`, read `DESIGN.md`, derive the token union types, and emit a complete `src/tokens/types.ts` file plus a regeneration script entry and a pre-commit hook snippet.

**Step 5 — Write the verification plan.** Exact commands the developer runs after applying the diffs: install command for the chosen package manager, type-check command, test command. Include expected outputs.

**Step 6 — Write the rollback recipe.** Exact git revert lines or sed commands to undo the migration cleanly if it breaks something the type-check missed.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix before delivery — never ship a package that fails its own checklist.

---

## Classification craft

The cast classification is the part developers get wrong. Three shoehorn functions, three different intents:

### `fromPartial` — "valid type, just incomplete"

Use when the cast says *"this is a real shape of T, I just didn't fill every field because the test doesn't exercise them"*. The cast was load-bearing only because TypeScript wanted the full shape.

- **Signal:** `obj as Type` where every key present in `obj` is a real key of `Type`, with correct subtypes.
- **Example:** `{ body: { id: "123" } } as Request` — `body.id` is a real Request field of the right type; the rest are missing, not wrong.
- **After:** `fromPartial({ body: { id: "123" } })`.

### `fromAny` — "intentionally wrong, testing the unhappy path"

Use when the cast is deliberately producing a value that *violates* the type, usually to test how the code handles bad input.

- **Signal:** `obj as unknown as Type`, or `obj as Type` where a key has the wrong primitive (e.g. `id: 123` when `id: string`).
- **Example:** `{ body: { id: 123 } } as unknown as Request` — `id` is `number` but `Request.id` is `string`; the test is verifying that the handler rejects bad input.
- **After:** `fromAny({ body: { id: 123 } })`.

### `fromExact` — "force-the-full-object, planning to shrink later"

Use when the test currently passes a complete object and you want to migrate without changing behaviour, then come back later and reduce it to `fromPartial`.

- **Signal:** `obj as Type` where `obj` already has every key of `Type`.
- **After:** `fromExact(obj)`. Mark this row `[REVISIT]` in the inventory.

### `keep` — leave the cast alone

- The cast is **inside `src/`** (scope-guard violation — refuse).
- The cast targets a primitive (`x as string` on a known unknown) — shoehorn doesn't help here.
- The cast is `as const` — different feature entirely.

### Decision rule (write this in the inventory, one row per cast)

```
if cast.targets_test_only && all_keys_valid && some_keys_missing → fromPartial
elif cast.targets_test_only && has_intentionally_wrong_value      → fromAny
elif cast.targets_test_only && full_shape_already                 → fromExact [REVISIT]
elif cast.targets_test_only && primitive_or_as_const              → keep
else                                                              → keep + WARN (src/ — refused)
```

---

## Diff craft

Each diff hunk is a unified diff with at least three lines of context, the new import line included when needed, and **one cast per hunk**. Why: a developer reviewing the PR needs to see exactly what changed at each site, and a too-large hunk hides the real edit.

- **Always include the import.** Even if you suspect it's already there, render it explicitly in the first hunk per file with `+import …` — duplicates are easier to spot than silent omissions.
- **Don't collapse hunks across files.** One file per code block.
- **Use real file paths from the inventory**, not `path/to/test.ts`.
- **Show the line numbers** in the hunk header (`@@ -L,C +L,C @@`) when known; if running blind, write `@@ … @@` and note "line numbers approximate, applied via search/replace".

---

## Design-token contracts craft

Only fires when `include_design_tokens=true`. The goal: turn DESIGN.md tokens into a TypeScript union-type module so component props become compile-time constrained.

### What gets generated

A single auto-generated file `src/tokens/types.ts` with one exported union type per token category present in `DESIGN.md`. Every union member is a verbatim token name. The file header marks it as a build artifact ("do not edit manually").

### What ships alongside

- A regeneration script in `package.json`:
  ```json
  "tokens:generate": "<pm> exec @google/design.md export --format dtcg DESIGN.md > tokens.json && <pm> exec ts-node scripts/generate-token-types.ts"
  ```
- A pre-commit hook line (husky or simple `.git/hooks/pre-commit`) that runs `tokens:generate` and fails if `types.ts` is dirty.

### Rules

- Never edit `types.ts` manually — it is regenerated.
- Run `tsc --noEmit` after every regeneration; a token rename is a typed breaking change and should surface as compile errors.
- Token unions are sorted alphabetically for stable diffs.

---

## Output format

Always deliver all eight sections, in this order. Skip section 4 only when `include_design_tokens=false`. Never deliver an outline in place of the full package.

```
## SHOEHORN MIGRATION PACKAGE — [repo name]

### 1. BRIEF
Repo · Test globs · Package manager · Scope guard · Design tokens included? · Total cast sites found

### 2. INSTALL
[exact install command for chosen package manager, + dev flag]

### 3. INVENTORY
| File | Line | Cast | Target type | Class | Note |
|---|---|---|---|---|---|
[one row per cast site found]

### 4. MIGRATION DIFFS
[one unified diff per file, with imports, one hunk per cast]

### 5. DESIGN TOKEN CONTRACTS  (only if include_design_tokens=true)
[complete src/tokens/types.ts, regeneration script, pre-commit hook]

### 6. VERIFICATION
[install → type-check → test run, exact commands + expected output]

### 7. ROLLBACK
[exact git revert / sed-undo commands]

### 8. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"migrate my tests to shoehorn — repo at ./web, pnpm, and also generate token types from ./DESIGN.md"* — repo_root: `./web`, test_globs: default 4, package_manager: `pnpm`, include_design_tokens: `true`, design_md_path: `./web/DESIGN.md`, scope_guard: `test-only`.

### 1. BRIEF
Repo: `./web` · Test globs: `**/*.test.ts`, `**/*.spec.ts`, `**/*.test.tsx`, `**/*.spec.tsx` · Package manager: `pnpm` · Scope guard: **test-only** (src/ refused) · Design tokens included: **yes** (from `./web/DESIGN.md`) · Total cast sites found: **5** (in 3 files)

### 2. INSTALL
```bash
cd ./web
pnpm add -D @total-typescript/shoehorn
```

### 3. INVENTORY

| File | Line | Cast | Target type | Class | Note |
|---|---|---|---|---|---|
| `src/handlers/__tests__/getUser.test.ts` | 14 | `{ body: { id: "u_42" } } as Request` | `Request` | **fromPartial** | body.id valid, other fields omitted |
| `src/handlers/__tests__/getUser.test.ts` | 27 | `{ body: { id: 42 } } as unknown as Request` | `Request` | **fromAny** | id is number, type wants string — unhappy-path test |
| `src/handlers/__tests__/createOrder.test.ts` | 31 | `mockOrder as Order` | `Order` | **fromExact** [REVISIT] | full shape already present; safe migrate then shrink |
| `src/components/__tests__/Button.test.tsx` | 9 | `props as ButtonProps` | `ButtonProps` | **fromPartial** | only `color` set; rest defaults |
| `src/components/__tests__/Button.test.tsx` | 22 | `'midnight-blue' as ColorToken` | `ColorToken` | **keep + WARN** | primitive cast — section 5 will make this a real typed value |

### 4. MIGRATION DIFFS

**File: `src/handlers/__tests__/getUser.test.ts`**
```diff
@@ -1,4 +1,5 @@
 import { describe, it, expect } from "vitest";
+import { fromPartial, fromAny } from "@total-typescript/shoehorn";
 import { getUser } from "../getUser";
 import type { Request } from "../types";

@@ -11,7 +12,7 @@ describe("getUser", () => {
   it("returns the user for a valid id", async () => {
-    const req = { body: { id: "u_42" } } as Request;
+    const req = fromPartial<Request>({ body: { id: "u_42" } });
     const res = await getUser(req);
     expect(res.status).toBe(200);
   });

@@ -24,7 +25,7 @@ describe("getUser", () => {
   it("rejects a non-string id", async () => {
-    const req = { body: { id: 42 } } as unknown as Request;
+    const req = fromAny<Request>({ body: { id: 42 } });
     const res = await getUser(req);
     expect(res.status).toBe(400);
   });
```

**File: `src/handlers/__tests__/createOrder.test.ts`**
```diff
@@ -1,4 +1,5 @@
 import { describe, it, expect } from "vitest";
+import { fromExact } from "@total-typescript/shoehorn";
 import { createOrder } from "../createOrder";
 import type { Order } from "../types";

@@ -28,7 +29,7 @@ describe("createOrder", () => {
   it("persists a full order", async () => {
     const mockOrder = { id: "o_1", userId: "u_42", items: [/* … */], total: 9900, status: "pending" };
-    await createOrder(mockOrder as Order);
+    await createOrder(fromExact<Order>(mockOrder));   // [REVISIT] try fromPartial after green test run
     expect(db.orders).toHaveLength(1);
   });
```

**File: `src/components/__tests__/Button.test.tsx`**
```diff
@@ -1,5 +1,6 @@
 import { render } from "@testing-library/react";
 import { Button } from "../Button";
+import { fromPartial } from "@total-typescript/shoehorn";
 import type { ButtonProps } from "../Button";

@@ -7,6 +8,6 @@
 describe("Button", () => {
   it("renders with a color prop", () => {
     const props = { color: "primary" };
-    render(<Button {...(props as ButtonProps)} />);
+    render(<Button {...fromPartial<ButtonProps>(props)} />);
   });

@@ -20,6 +21,6 @@
   it("rejects an unknown color at compile time", () => {
-    const bad = 'midnight-blue' as ColorToken;   // [WARN — will become a compile error after section 5]
+    const bad = 'midnight-blue' as ColorToken;   // [WARN — will become a compile error after section 5]
     // … assertion deferred to type-check step
   });
 });
```

### 5. DESIGN TOKEN CONTRACTS

**Generate the export:**
```bash
pnpm exec @google/design.md export --format dtcg ./web/DESIGN.md > ./web/tokens.json
```

**File: `./web/src/tokens/types.ts`** (auto-generated — do not edit manually)
```ts
// Auto-generated from DESIGN.md — do not edit manually.
// Regenerate with: pnpm tokens:generate

export type ColorToken =
  | "primary"
  | "secondary"
  | "tertiary"
  | "neutral"
  | "danger"
  | "success";

export type TypographyToken =
  | "display"
  | "h1"
  | "h2"
  | "body-md"
  | "body-sm"
  | "label-caps";

export type RoundedToken = "none" | "sm" | "md" | "lg" | "full";

export type SpacingToken = "xs" | "sm" | "md" | "lg" | "xl" | "2xl";
```

**`package.json` script:**
```json
{
  "scripts": {
    "tokens:generate": "pnpm exec @google/design.md export --format dtcg DESIGN.md > tokens.json && pnpm exec ts-node scripts/generate-token-types.ts"
  }
}
```

**Pre-commit hook (`./web/.husky/pre-commit`):**
```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

pnpm tokens:generate
if ! git diff --quiet -- src/tokens/types.ts; then
  echo "ERROR: src/tokens/types.ts is stale. Run 'pnpm tokens:generate' and commit the result."
  exit 1
fi
```

After this lands, the `bad = 'midnight-blue' as ColorToken` line in Button.test.tsx becomes a **compile-time error** — exactly the intent of the WARN row in the inventory.

### 6. VERIFICATION

```bash
cd ./web

# 1. install
pnpm add -D @total-typescript/shoehorn
# expected: "+ @total-typescript/shoehorn x.y.z"

# 2. regenerate tokens (section 5)
pnpm tokens:generate
# expected: writes tokens.json and src/tokens/types.ts; no errors

# 3. type-check (must pass)
pnpm exec tsc --noEmit
# expected: zero errors. If you see "Argument of type ... is not assignable to parameter of type 'PartialDeep<Request>'",
# the inventory mis-classified that cast — re-run with fromAny instead.

# 4. test run
pnpm test
# expected: all tests pass. Behavior is unchanged; only types are tightened.
```

### 7. ROLLBACK

If type-check or tests fail and the cause isn't obvious:

```bash
# Single-commit rollback (recommended — commit the migration as one PR):
git revert <migration-commit-sha>

# Or, if not yet committed:
git checkout -- src/handlers/__tests__/getUser.test.ts \
                src/handlers/__tests__/createOrder.test.ts \
                src/components/__tests__/Button.test.tsx
git checkout -- src/tokens/types.ts tokens.json package.json .husky/pre-commit
pnpm remove @total-typescript/shoehorn
```

The migration is fully reversible — no runtime behaviour changes, no schema migrations, no data effects.

### 8. QUALITY CHECK
- All 5 inventory rows classified (fromPartial / fromAny / fromExact / keep) — none left as "TBD" ✅
- Every classified cast has a matching diff hunk in section 4 ✅
- Every diff hunk includes the `import { fromX } from "@total-typescript/shoehorn"` line where needed ✅
- Scope guard honored: zero diffs touch `src/` files outside `__tests__/` directories ✅
- Install command matches chosen package manager (pnpm, with `-D`) ✅
- Design-token section 5 present (include_design_tokens=true) and the WARN cast in Button.test.tsx will resolve to a type error after types.ts lands ✅
- Verification commands match the package manager and include `tsc --noEmit` ✅
- Rollback recipe is exact (file paths + remove command), not generic ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline ("use fromPartial for partial data, fromAny for wrong data") | Skill stopped at the pattern table | Step 7 forbids shipping an outline — every cast in the inventory must have a real diff in section 4 |
| Output could have been written without reading the repo | No inventory was actually produced; generic templates only | The INVENTORY table must reference real file paths and real line numbers from the user's repo |
| Migration touches `src/` production code | Scope guard ignored | Hard refusal at Step 1 — shoehorn is test-only; refuse even if the user insists |
| Wrong shoehorn function chosen (`fromAny` where `fromPartial` is correct) | Confused "intentionally wrong" with "incomplete" | Apply the decision rule in *Classification craft* — `fromAny` only when a value is the wrong type, not when fields are merely missing |
| Diffs missing the `import` line | Forgot the import in the hunk | Every file's first hunk must show the new `import { fromX } from "@total-typescript/shoehorn"` explicitly |
| Multiple casts collapsed into one vague hunk ("and similar elsewhere") | Skill summarized instead of producing every diff | One hunk per cast site; no "etc." |
| Type-check passes but tests fail at runtime | Cast was load-bearing on a structural assumption the production code relied on | Section 7 rollback exists for exactly this; rerun with `fromExact` to preserve exact shape, then narrow |
| Design tokens edited manually after generation | Treated `types.ts` as source | The pre-commit hook in section 5 rejects manual edits to `types.ts` |
| Token types stale relative to DESIGN.md | Skipped regeneration | The `tokens:generate` script must be wired into pre-commit (section 5) |

---

## Quality check

- All cast sites discovered in the repo's test files are present in the INVENTORY table — none truncated.
- Every INVENTORY row is classified into exactly one of `fromPartial` / `fromAny` / `fromExact` / `keep`.
- Every classified cast has a corresponding diff hunk in MIGRATION DIFFS, including the import line.
- No diff touches a file outside the user's test globs — `src/` production code is untouched.
- INSTALL command matches the chosen `package_manager`.
- VERIFICATION lists exact commands and expected outputs (not "run your tests").
- ROLLBACK lists exact files and commands, not generic advice.
- If `include_design_tokens=true`: section 5 is fully written (types.ts + script + pre-commit hook), not stubbed.

---

## Integration

**Standalone** — produces a complete migration package alone. Optionally:
- Fed by `typescript-strict-mode-migration` (which surfaces casts as a side effect) — paste its `as`-cast inventory into Step 2 to skip the grep.
- Feeds into `code-review-pr` — the migration is typically shipped as a single PR; the diffs in section 4 are paste-ready.
- The DESIGN.md token contracts (section 5) pair with `design-system-doc` (which authors DESIGN.md) and `pre-commit-hook-installer` (which wires the hook).
