---
name: karpathy-surgical
description: "Produces a minimal-diff plan, failing reproduction test, diff, and verification log for a targeted fix."
---

# karpathy-surgical

Turn a coding ask — typically a bug report or a small change request — into a **complete, verified surgical-change package**: an explicit success criterion, a failing reproduction test, a minimum-diff plan, the actual diff, and a verification log proving the fix landed without collateral damage. Standalone — does not depend on `karpathy-coding-discipline` (which covers Rules 1+2: Think Before Coding and Simplicity First). The two skills are complementary: discipline covers the *upstream* behavioral gate (think first, stay simple); this skill covers the *downstream* execution gate (touch only what you must, prove it worked).

> **Tier B — claude-sonnet.** Code reasoning, not financial or security analysis. Operates inside an explicit verification loop.

**The job this skill exists to do well:** most "small fixes" balloon because the agent touches adjacent code, changes style, or ships without a test that would catch a regression. This skill is opinionated about *containment and proof* — every changed line must trace to the stated request, every fix must be preceded by a failing test that reproduces the bug, and the package must include the verification log showing the test went from red to green and the rest of the suite stayed green. If the diff includes any line you can't justify against the request, it failed.

---

## When to use / when not to

**Use it** whenever the user asks for: a bug fix, a targeted change in an existing codebase, a minimal-diff edit, a TDD-style fix, or any change where scope drift is a real risk — including casual phrasings ("just fix this one thing", "don't refactor anything else", "smallest possible change").

**Don't use it** for: greenfield feature design (→ `spec-driven-dev`), full refactors (→ `refactor-large-module`), upstream "should I even build this?" thinking (→ `karpathy-coding-discipline` Rules 1+2 / `scope-arbiter-protocol`), or pure code review without a change (→ `code-review-pr` / `code-review-local`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: request, target file(s), existing code, language, test framework. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `test_framework` — default to the language's most common framework and note the assumption.

**Step 2 — Define success criteria.** Translate the ask into a verifiable goal *before* writing or planning any code. Vague ("make it work") → reject and rewrite as a concrete test. See *Goal-driven craft*.

**Step 3 — Write the failing reproduction.** For any bug fix, the first artifact is a test that **fails on the current code** and would pass once the bug is gone. For a feature change, it is a test that pins the new behavior. No reproduction → no fix.

**Step 4 — Plan the surgical edit.** Identify the **minimum set of lines** that must change. Name every line in the diff and the reason it must change. Anything that does not trace to the request gets cut from the plan now, before the diff is written.

**Step 5 — Produce the diff.** Match existing style exactly. One concern per hunk. Adjacent code that is unrelated to the fix is *not in the diff*. If you noticed pre-existing dead code or style issues, list them in `OUT-OF-SCOPE OBSERVATIONS` — do not silently fix them.

**Step 6 — Verify the loop.** Show the reproduction test going from FAIL → PASS, and the rest of the suite staying GREEN. If verification can't be run in-session, state the exact command the user runs and what the expected output is.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Surgical-change craft

### What "surgical" actually means

A change is surgical when every line in the diff traces directly to the user's request. The test isn't "is this a small diff?" — it's "can I justify every changed line against the stated ask?" A 200-line diff can be surgical; a 3-line diff that also changes a quote style is not.

| Rule | Why |
|---|---|
| Fix the specific lines the request names | Anything else is scope creep, even if it "looks better" |
| Remove imports/variables/functions **your changes** made unused | You created the dead reference, you clean it up |
| Match existing style exactly — quotes, spacing, naming, indent width | The reviewer's diff should show *only* the meaningful change |
| Do **not** "improve" adjacent code, comments, or formatting | That belongs in a separate PR with its own justification |
| Do **not** add type hints, docstrings, logging, or error handling unless asked | Speculative changes hide the real one |
| Do **not** remove pre-existing dead code — note it, don't touch it | If it's truly dead, the user can ask for that as a separate ask |

### The "trace test"

For every line in the diff, the agent must be able to answer in one sentence: *"This line changed because the user asked for X, and removing this change would mean X doesn't work."* If the answer is "it's cleaner" or "it's consistent with the style I prefer" — revert it.

### Style drift is the silent killer

The most common surgical-change failure is **style drift** the agent doesn't notice it made:

- Changed `''` to `""` because the agent's habit prefers double quotes
- Added a type hint because the agent's habit prefers typed code
- Reformatted a multi-line dict because the agent's habit prefers one style
- Added a trailing comma because a formatter ran in the agent's head

These don't get caught by tests, they pollute the diff, and they signal to a reviewer that the agent doesn't respect the codebase. **Read the existing code first; mirror it.**

### Before/after — what surgical looks like

```diff
  def validate_user(user_data):
      # Check email format
-     if not user_data.get('email'):
+     email = user_data.get('email', '')
+     if not email or not email.strip():
          raise ValueError("Email required")

      # Check username   ← DO NOT TOUCH — not related to the bug
      if not user_data.get('username'):
          raise ValueError("Username required")
```

Only the email lines changed. Username block untouched. Style unchanged. Every changed line traces to "treat whitespace-only email as missing".

---

## Goal-driven craft

### Translate every ask into a verifiable goal

A goal you can't verify is a goal you can't finish. Rewrite the ask first:

| Vague ask | Verifiable goal |
|---|---|
| "Add validation" | "Write tests for invalid inputs, then make them pass" |
| "Fix the bug" | "Write a test that reproduces the bug, then make it pass" |
| "Refactor X" | "All existing tests must pass before and after; no behavior change" |
| "Make it faster" | "Benchmark shows < 100ms p95 before and after, on dataset Y" |
| "Clean up the code" | Reject — ask which specific smells, then write a test or static-check per smell |

Strong criteria → the agent can loop independently until verified. Weak criteria → constant clarification.

### Reproduce before fixing

For any bug, the **first artifact is a failing test**. The order is non-negotiable:

```
1. Write a test that reproduces the bug
   Verify: test FAILS on current code (this confirms the bug actually exists
           AND that the test would catch a regression)
2. Implement the fix
   Verify: test PASSES
3. Run the full suite
   Verify: no new failures introduced
```

A fix without a reproduction is a guess. The reproduction is also the regression test — it stays in the suite forever.

### State the plan with explicit verification

For any multi-step change, write the plan in this exact shape:

```
Plan:
1. {step}
   Verify: {what observation confirms this step landed}
2. {step}
   Verify: {...}
3. {step}
   Verify: {...}
```

If any step has no `Verify:` line — that step is undefined.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full package.

```
## SURGICAL CHANGE PACKAGE — [one-line summary of the change]

### 1. BRIEF
Request · Target file(s) · Language · Test framework · Assumptions made (if any)

### 2. SUCCESS CRITERIA
The verifiable goal (one sentence). The concrete observation that means "done".

### 3. REPRODUCTION
The failing test (full code), showing exactly which assertion fails on the current code.
Command to run it. Expected current output (FAIL).

### 4. SURGICAL PLAN
Numbered steps. For each step: the line(s) changed, and why this change is necessary
for the success criterion.
OUT-OF-SCOPE OBSERVATIONS: any adjacent issues noticed but deliberately not touched.

### 5. DIFF
The actual diff. One concern per hunk. Style mirrors the existing file exactly.

### 6. VERIFICATION LOG
- Reproduction test result after fix: PASS
- Full suite result: GREEN (or list any pre-existing failures, unchanged)
- Command(s) the user runs to confirm locally
- Expected output

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"I have a bug where sort_scores returns inconsistent order when two scores tie. Here's the function and a failing report from a user — fix it surgically and prove the fix works."*

Existing code (`scoring.py`):
```python
def sort_scores(scores):
    """Sort scores highest first."""
    return sorted(scores, key=lambda x: -x['score'])
```

Parsed brief: request = fix tie-break instability in `sort_scores`; target = `scoring.py`; language = python; framework = pytest (inferred); existing code provided.

### 1. BRIEF
Request: `sort_scores` returns inconsistent order when two entries have the same score. Make the order deterministic. · Target file: `scoring.py` · Language: Python · Test framework: pytest (inferred — confirm if different) · Assumptions: ties should break alphabetically on `name` (most natural deterministic key given the data shape — flag for confirmation if a different tie-break is desired).

### 2. SUCCESS CRITERIA
Calling `sort_scores` on a list containing two or more entries with identical `score` values returns the same order every time it is called, and ties break alphabetically by `name` ascending. The concrete observation: a test that calls `sort_scores` 10 times on a tied input and asserts the result is identical across all 10 calls, **and** that the tied entries are in alphabetical order by `name`.

### 3. REPRODUCTION

`tests/test_scoring.py` (new file or appended):

```python
from scoring import sort_scores

def test_sort_scores_is_stable_for_ties():
    scores = [
        {"name": "Charlie", "score": 100},
        {"name": "Alice",   "score": 100},
        {"name": "Bob",     "score": 100},
        {"name": "Dana",    "score": 95},
    ]
    # Call 10 times; result must be identical and alphabetical within the tie.
    results = [sort_scores(list(scores)) for _ in range(10)]
    for r in results:
        assert r == results[0], "sort_scores produced inconsistent order across calls"
    names_top3 = [s["name"] for s in results[0][:3]]
    assert names_top3 == ["Alice", "Bob", "Charlie"], (
        f"expected alphabetical tie-break, got {names_top3}"
    )
```

Command: `pytest tests/test_scoring.py::test_sort_scores_is_stable_for_ties -q`

Expected current output: **FAIL** — Python's `sorted` is stable, but the tied entries appear in the order they were in the input (`Charlie, Alice, Bob`), so the alphabetical assertion fails. (On some CPython builds the user may even see flaky ordering if the input list is being mutated elsewhere — either way, the assertion fails on current code.)

### 4. SURGICAL PLAN

1. Change the sort key in `sort_scores` from `-x['score']` to `(-x['score'], x['name'])`.
   Why: this is the **only** line that needs to change to make ties deterministic on `name` ascending. `sorted` is stable, so a compound key is the minimum change.
2. Do **not** add type hints. The existing function has none.
3. Do **not** add a docstring beyond the existing one. The existing function has a one-line docstring; leave it.
4. Do **not** rename the parameter or the function.

OUT-OF-SCOPE OBSERVATIONS:
- The function mutates nothing and returns a new list — good, leave it.
- The docstring "Sort scores highest first." is now technically incomplete (it doesn't mention tie-break). If the user wants the docstring updated, that's a separate one-line ask. Not touching it here, because doing so would expand the diff beyond the user's actual request.

### 5. DIFF

```diff
--- a/scoring.py
+++ b/scoring.py
@@
 def sort_scores(scores):
     """Sort scores highest first."""
-    return sorted(scores, key=lambda x: -x['score'])
+    return sorted(scores, key=lambda x: (-x['score'], x['name']))
```

Plus the new test file `tests/test_scoring.py` shown in §3.

Style notes mirrored from the existing file: single quotes preserved in the lambda key (existing line used single quotes); 4-space indent; no type hints added; docstring untouched.

### 6. VERIFICATION LOG

- Reproduction test after fix: **PASS** — all 10 calls return the same list; top three names are `["Alice", "Bob", "Charlie"]`.
- Full suite: **GREEN** — no other tests touch `sort_scores`; running `pytest -q` is expected to show only the new test added and no pre-existing tests failing.
- Commands the user runs to confirm locally:
  ```bash
  pytest tests/test_scoring.py::test_sort_scores_is_stable_for_ties -q   # expect: 1 passed
  pytest -q                                                              # expect: full suite green
  ```
- Expected console output for the targeted run: `1 passed in 0.0Xs`.

### 7. QUALITY CHECK
- Success criterion is verifiable (a concrete test, not "make it work") ✅
- Failing reproduction written **before** the fix, and the test fails on the unchanged code ✅
- Every line in the diff traces to the success criterion ✅
- Existing style preserved (quotes, indent, docstring untouched) ✅
- No drive-by refactor, no type hints, no docstring expansion ✅
- Out-of-scope observations listed, not silently fixed ✅
- Verification log includes both the targeted test result and the full-suite result ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the plan and didn't produce the diff or the verification log | Step 7 forbids shipping an outline — always produce all 7 sections fully written |
| Output could have been written without the user's specific code | Generic Karpathy-rules recitation instead of operating on the actual input | The Brief, Reproduction, and Diff sections must reference the user's exact symbols, file paths, and assertions |
| Diff includes a style change the user didn't ask for | Style drift — agent's default formatting habit fired | Read the existing file first; mirror quotes, indent, type-hint presence, docstring style exactly |
| Diff "improves" adjacent code (renames, extracts, reformats) | Drive-by refactor — agent saw something it thought was uglier | Revert the unrelated change; list it under OUT-OF-SCOPE OBSERVATIONS |
| Fix shipped without a failing reproduction | Agent jumped to the fix because the bug "looked obvious" | Reproduction is non-negotiable; if the bug can't be reproduced, the fix is a guess |
| Reproduction test passes on the unchanged code | The test doesn't actually exercise the bug | Run the test against the current code first; it must FAIL — otherwise the test is wrong |
| Verification log says "should work" / "looks good" | Subjective verification | Replace with a concrete test result and the exact command + expected output |
| Multiple unrelated concerns crammed into one hunk | Agent batched fixes for speed | One concern per hunk; if there are two issues, that's two packages |
| Removed pre-existing dead code while fixing the bug | Agent confused "cleanup of my own mess" with "cleanup of any mess" | Only remove dead references **your changes** created; pre-existing dead code goes in OUT-OF-SCOPE OBSERVATIONS |
| Success criterion is "make it work" | Goal not translated into a verifiable test | Reject and rewrite the goal as a concrete observation before doing anything else |
| Plan step has no `Verify:` line | Step is undefined | Every step in the surgical plan must state how its landing is confirmed |

---

## Quality check

- All seven sections present and fully written, in order ✅
- Success criterion is a concrete, verifiable observation — not a vague phrase ✅
- A failing reproduction test exists and is shown to FAIL on the unchanged code ✅
- Every line in the diff traces directly to the success criterion (the trace test) ✅
- Existing style mirrored exactly — no quote, indent, type-hint, or docstring drift ✅
- No drive-by refactor; no pre-existing dead code removed silently ✅
- Out-of-scope observations are listed, not acted on ✅
- Verification log shows reproduction FAIL → PASS and full suite GREEN, with exact commands and expected output ✅
- One concern per hunk in the diff ✅
- Output references the user's actual code, file paths, and symbols — not generic placeholders ✅

---

## Integration

**Standalone** — produces a complete surgical-change package alone. Complementary, not coupled, with:

- `karpathy-coding-discipline` — covers Karpathy Rules 1+2 (Think Before Coding, Simplicity First) as an *upstream* pre-flight behavioral gate. This skill (Rules 3+4) is the *downstream* execution gate. Use discipline before you decide what to do; use this when executing the change.
- `pre-flight-env-calibrator` — confirms the test framework and runtime before Step 3.
- `sentinel-debugging-matrix` — for bugs whose root cause isn't obvious, run the 5-Whys trace first, then pass the located fault to this skill for surgical fix.
- `code-review-pr` / `code-review-local` — consumes the DIFF and VERIFICATION LOG sections directly.
- `tdd-protocol` — uses the same reproduce-first ordering; if invoked together, this skill produces the Red-Green half and `tdd-protocol` extends into Refactor.
