---
name: tdd
description: "Produces a complete test-first cycle: behavior list, tracer bullet, RED→GREEN cycles, refactor, final files."
---

# tdd

> **Runtime-agnostic** — output is a portable TDD package (tests + code run on the project's own test runner; `api: none required`), usable with any LLM including a local model (Ollama/LM-Studio); no hosted dependency.

Turn a feature description into a **complete, ready-to-commit TDD package**: a planning brief, a prioritized behavior list, a tracer-bullet first cycle, then one RED→GREEN cycle per remaining behavior with the full test and the full implementation written out at every step, a refactor pass, the final consolidated files, and a self-check. Standalone — no other skill needs to run first; the developer copies the result into their editor and the tests pass.

> **Tier B — claude-sonnet.** Code construction with disciplined structure. No security or financial reasoning.

**The job this skill exists to do well:** most TDD output is thin because the model writes the test list, then jumps straight to a finished implementation — losing the whole point of red-green-refactor. This skill is opinionated about *depth*: every behavior gets its own full RED→GREEN cycle, written out in order, with the *minimal* implementation that turns each test green shown explicitly. The refactor pass happens only after all tests are green, never while red, and the diff is shown. If the output could have been produced without writing the tests first, it failed.

---

## When to use / when not to

**Use it** whenever the user wants a feature built with TDD, a failing test written first, a red-green-refactor walkthrough, or a tracer-bullet / vertical slice for a new behavior — including casual phrasings ("do this test-first", "let's TDD it", "write the test before the code").

**Don't use it** for: pure code review of existing code (→ `code-review-local` / `/review`), debugging an existing failing test (→ `/debug` / `sentinel-debugging-matrix`), architecture choice without a concrete behavior to implement (→ `/spec` or `engineering:architecture`), or test strategy across a whole service (→ `engineering:testing-strategy`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: feature, language, test_framework, existing_code, interface_hint. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing `test_framework` — default to the language's canonical runner (pytest / vitest / go test / rspec) and note the assumption.

**Step 2 — List behaviors (not steps).** Produce 3–7 *behavior* statements phrased from the caller's point of view — "given X, returns Y", "rejects Z with error E". No implementation verbs ("loop", "parse", "regex"). Prioritize: the first behavior must be the simplest end-to-end case — that becomes the tracer bullet. Confirm the list with the user if it diverges materially from their description; otherwise proceed.

**Step 3 — Fire the tracer bullet.** Write ONE test for the first behavior. Show it failing (RED) by stating the failure mode explicitly. Then write the *minimal* code that turns it green — hardcoded return values are allowed at this stage. Show the test passing (GREEN). This proves the wiring is real.

**Step 4 — Run incremental cycles.** For each remaining behavior: write the next test (RED — state the new failure), then add only the code needed to pass that test plus all prior tests (GREEN). Show the full updated implementation each cycle — not a diff fragment. One test at a time. Never anticipate future behaviors.

**Step 5 — Refactor (only with all tests green).** With every behavior covered and every test green, look for duplication, primitive obsession, awkward names, deep nesting. Apply changes; show the final code; assert the tests still pass. Never refactor while any test is red.

**Step 6 — Quality check.** Run the checklist below on every cycle and on the final state. If any line fails, fix it before delivery — never ship a TDD package that fails its own discipline.

---

## TDD craft

### Behaviors, not steps

A behavior is something a caller can observe through the public interface. A step is something internal. The list "*regex-match the digits, then multiply by 3600*" is steps — useless for TDD because the tests would couple to the implementation. The list "*'PT1H' returns 3600*, *'PT30M' returns 1800*, *'PT1H30M' returns 5400*, *'garbage' raises ParseError*" is behaviors — each one is independently testable and survives any refactor.

Rule of thumb: if you can rewrite the implementation completely and your test still passes (because it only looks at inputs and return value / raised error), it is a behavior test. If a rename or extraction breaks the test, the test is testing implementation — rewrite it.

### Tracer bullet first

The first cycle is special. It is not necessarily the most important behavior — it is the simplest **end-to-end** case that proves the path is real: the file exists, the test runner finds it, the import works, the function is callable. A hardcoded return is fine here (*"the test asserts `parse('PT1H') == 3600`; the implementation is literally `return 3600`"*). This is not cheating — it is the bullet. Real generality arrives in cycle 2, forced by the second test.

Why: most TDD attempts collapse on the *first* test because the runner isn't wired up, the import path is wrong, or the framework isn't configured. The tracer bullet surfaces all of that before any logic is written.

### Red is sacred

While *any* test is failing, do not refactor, do not rename, do not extract, do not "clean up while I'm here". RED is a state with one allowed exit: write the minimal code that turns it GREEN. Refactor lives only in Step 5, and only when every test is green.

Why: the green bar is the only signal that the new code preserves the old behavior. Touching structure while red destroys that signal — you no longer know whether your refactor broke a test or whether the test was already failing.

### Minimal code per cycle

"Minimal" means: the simplest code that turns the *current* red test green without breaking any previously-green test. Common minimal moves:

| Stage | Typical move |
|---|---|
| Cycle 1 (tracer) | Hardcode the expected return value |
| Cycle 2 | Add a branch / case to handle the new input |
| Cycle 3–4 | Replace branches with a small parameterized expression |
| Cycle 5+ | Introduce a helper *only if* duplication is already three-fold |

Anti-rule: do not write "the proper general solution" in cycle 2 because you can already see it. Let the tests force the generality. This is the discipline that produces well-tested code; skipping it produces code with thin tests around a fully-formed implementation.

### Speculative code is forbidden

If a line of implementation is not required by a currently-failing or just-passed test, delete it. No "I'll need this later" branches, no unused parameters, no early-return guards for cases the test list doesn't include. If you discover a needed case that's not in the list, add a behavior to the list and start a new RED.

### Public interface only

Tests touch the same surface the eventual caller will touch — the exported function, the HTTP endpoint, the CLI command. They do not touch private helpers, internal state, or mocked collaborators inside the unit under test. The test for `parse('PT1H30M')` calls `parse` — not the regex helper, not `_parse_hours`, not a mocked clock. If you can't test the behavior through the public interface, the public interface is wrong; fix that first.

### Refactor under green

In Step 5 the rules invert: you may change *any* internal structure, but you may not change a single test. After each refactor step, re-run the suite. If anything goes red, undo immediately — the refactor was wrong, not the test. Good refactor moves at this stage: extract a clearly-named helper for triplicated logic, replace a chain of `if/elif` with a small lookup, split a function whose two halves no longer share variables, inline a name that only obscures.

---

## Output format

Always deliver all seven sections, in this order. Never deliver a behavior list and skip straight to a finished implementation — that is not TDD, it is documentation.

```
## TDD PACKAGE — [feature name]

### 1. BRIEF
Feature · Language · Test framework · Public interface (signature) · Files touched

### 2. BEHAVIOR LIST
1. [behavior 1 — simplest end-to-end case → tracer bullet]
2. [behavior 2]
...
N. [behavior N — including error / edge case behaviors]

### 3. TRACER BULLET — Cycle 1
RED  — test file (full content) · expected failure mode
GREEN — implementation file (full content, minimal — hardcoding allowed) · test output

### 4. INCREMENTAL CYCLES — Cycle 2..N
For each cycle:
RED  — added test (full new test) · expected failure mode
GREEN — full updated implementation file · test output (all green)

### 5. REFACTOR PASS
Diff narrative + final file(s) · test output (still all green)

### 6. FINAL FILES
The complete final test file and the complete final implementation file.

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"TDD a function that parses an ISO-8601 duration string like 'PT1H30M' into total seconds, in python with pytest"* — feature: ISO-8601 duration parser, language: python, framework: pytest, no existing code, no interface hint.

### 1. BRIEF
Feature: parse an ISO-8601 duration string (subset: hours and minutes) into an integer number of seconds. Invalid strings raise `ParseError`.
Language: Python 3.11+ · Framework: pytest
Public interface: `parse(s: str) -> int`; `class ParseError(ValueError): ...`
Files touched: `duration.py` (new) · `test_duration.py` (new)

### 2. BEHAVIOR LIST
1. `parse('PT1H')` returns `3600` *(tracer — simplest end-to-end)*
2. `parse('PT30M')` returns `1800` *(minutes-only path)*
3. `parse('PT1H30M')` returns `5400` *(hours and minutes combined)*
4. `parse('PT0H0M')` returns `0` *(zero edge case)*
5. `parse('')` raises `ParseError` *(empty input)*
6. `parse('1H30M')` raises `ParseError` *(missing `PT` prefix)*
7. `parse('PT1H30')` raises `ParseError` *(trailing number with no unit)*

### 3. TRACER BULLET — Cycle 1

**RED — `test_duration.py`**

```python
from duration import parse

def test_parses_one_hour():
    assert parse('PT1H') == 3600
```

Expected failure: `ModuleNotFoundError: No module named 'duration'` — file does not exist yet. This is the wiring test; failure proves the runner is finding tests.

**GREEN — `duration.py`** (minimal — hardcoded return is allowed here):

```python
class ParseError(ValueError):
    pass

def parse(s: str) -> int:
    return 3600
```

Test output:
```
test_duration.py::test_parses_one_hour PASSED
1 passed in 0.01s
```

Tracer bullet hit. Module imports, function is callable, runner is wired. Generality will be forced by cycle 2.

### 4. INCREMENTAL CYCLES

#### Cycle 2 — `parse('PT30M')` returns `1800`

**RED** — add to `test_duration.py`:

```python
def test_parses_thirty_minutes():
    assert parse('PT30M') == 1800
```

Expected failure: `assert 3600 == 1800` — the hardcoded return is no longer enough.

**GREEN — `duration.py`:**

```python
import re

class ParseError(ValueError):
    pass

_PATTERN = re.compile(r'^PT(?:(\d+)H)?(?:(\d+)M)?$')

def parse(s: str) -> int:
    m = _PATTERN.match(s)
    hours = int(m.group(1)) if m.group(1) else 0
    minutes = int(m.group(2)) if m.group(2) else 0
    return hours * 3600 + minutes * 60
```

Test output:
```
test_duration.py::test_parses_one_hour PASSED
test_duration.py::test_parses_thirty_minutes PASSED
2 passed in 0.01s
```

Note: the second test forced real parsing. We did *not* anticipate the combined case yet — but the regex happens to support it. We will not add a test we are not about to write; we will let cycle 3's test verify it.

#### Cycle 3 — `parse('PT1H30M')` returns `5400`

**RED** — add:

```python
def test_parses_hours_and_minutes():
    assert parse('PT1H30M') == 5400
```

Expected failure: prediction — passes immediately because the regex already covers it. That is a legitimate pass-on-RED; record it and move on. (If it had failed, we would have generalized the implementation here.)

Test output:
```
3 passed in 0.01s
```

#### Cycle 4 — `parse('PT0H0M')` returns `0`

**RED** — add:

```python
def test_parses_zero():
    assert parse('PT0H0M') == 0
```

Expected: passes immediately for the same reason (regex matches, both groups are `'0'`).

Test output:
```
4 passed in 0.01s
```

#### Cycle 5 — `parse('')` raises `ParseError`

**RED** — add:

```python
import pytest

def test_empty_raises():
    with pytest.raises(ParseError):
        parse('')
```

Expected failure: empty string fails the regex match, then `m.group(1)` raises `AttributeError` — wrong exception type. Test fails because it expected `ParseError`.

**GREEN — `duration.py`:**

```python
import re

class ParseError(ValueError):
    pass

_PATTERN = re.compile(r'^PT(?:(\d+)H)?(?:(\d+)M)?$')

def parse(s: str) -> int:
    m = _PATTERN.match(s)
    if m is None:
        raise ParseError(f'not an ISO-8601 duration: {s!r}')
    hours = int(m.group(1)) if m.group(1) else 0
    minutes = int(m.group(2)) if m.group(2) else 0
    return hours * 3600 + minutes * 60
```

Test output:
```
5 passed in 0.01s
```

#### Cycle 6 — `parse('1H30M')` raises `ParseError`

**RED** — add:

```python
def test_missing_prefix_raises():
    with pytest.raises(ParseError):
        parse('1H30M')
```

Expected: passes immediately — the anchored `^PT` already rejects this. Test confirms the behavior is real.

Test output:
```
6 passed in 0.01s
```

#### Cycle 7 — `parse('PT1H30')` raises `ParseError`

**RED** — add:

```python
def test_trailing_number_raises():
    with pytest.raises(ParseError):
        parse('PT1H30')
```

Expected failure: the regex's `^PT(?:(\d+)H)?(?:(\d+)M)?$` — but with `PT(?:1H)?(?:30M)?$` the trailing `30` with no unit fails the `$` anchor. Prediction: passes immediately. Confirmed.

Test output:
```
7 passed in 0.01s
```

All behaviors covered. Every cycle: test added first, observed failure (or predicted-pass with reason), then code if needed.

### 5. REFACTOR PASS

All 7 tests green. Looking for improvement:

- `_PATTERN` is fine — clear, anchored, one place.
- The two `if m.group(N) else 0` lines have parallel structure — small enough to leave; extracting a helper would obscure more than it clarifies. **No change.**
- The `ParseError` message is good. **No change.**
- Test file: 7 tests with literal strings is the right shape — not enough variation to justify `pytest.mark.parametrize`. **No change.**

Verdict: nothing earns a refactor right now. The discipline includes *deciding not to refactor* — premature extraction is itself an anti-pattern.

Test output after no-op refactor pass:
```
7 passed in 0.01s
```

### 6. FINAL FILES

**`duration.py`:**

```python
import re

class ParseError(ValueError):
    pass

_PATTERN = re.compile(r'^PT(?:(\d+)H)?(?:(\d+)M)?$')

def parse(s: str) -> int:
    """Parse an ISO-8601 duration (H/M subset) into total seconds.

    >>> parse('PT1H30M')
    5400
    """
    m = _PATTERN.match(s)
    if m is None:
        raise ParseError(f'not an ISO-8601 duration: {s!r}')
    hours = int(m.group(1)) if m.group(1) else 0
    minutes = int(m.group(2)) if m.group(2) else 0
    return hours * 3600 + minutes * 60
```

**`test_duration.py`:**

```python
import pytest
from duration import parse, ParseError

def test_parses_one_hour():
    assert parse('PT1H') == 3600

def test_parses_thirty_minutes():
    assert parse('PT30M') == 1800

def test_parses_hours_and_minutes():
    assert parse('PT1H30M') == 5400

def test_parses_zero():
    assert parse('PT0H0M') == 0

def test_empty_raises():
    with pytest.raises(ParseError):
        parse('')

def test_missing_prefix_raises():
    with pytest.raises(ParseError):
        parse('1H30M')

def test_trailing_number_raises():
    with pytest.raises(ParseError):
        parse('PT1H30')
```

### 7. QUALITY CHECK
- Behavior list precedes any code, and every behavior is observable through the public interface ✅
- Tracer bullet was the simplest end-to-end case, with a hardcoded return ✅
- Every cycle wrote the test before the code (or recorded an explicit pass-on-RED with reason) ✅
- Implementation grew only enough to satisfy each new test — no speculative branches ✅
- All tests use the public interface (`parse`, `ParseError`) — no internals touched ✅
- Refactor pass ran only with all tests green; no-refactor was an explicit decision ✅
- Final test count = behavior list count (7 = 7) ✅
- Final file would survive an internal rewrite of `_PATTERN` ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline — behavior list followed by a finished implementation | Skill skipped the cycles | Step 6 forbids it — every behavior gets its own written RED→GREEN cycle |
| Horizontal slicing (all tests written, then all code) | Old habit / fear of RED | One test → one impl update → repeat. Never batch. |
| Tests assert on internal helpers or mocked collaborators | Testing implementation, not behavior | Only the public surface gets asserted on; if a rename breaks a test, the test is wrong |
| Code anticipates future tests ("I'll need this branch later") | Eager generality | Delete the branch. Let the next test force it. |
| Refactor done while a test is red | Impatience | Hard rule: RED is sacred. Refactor lives in Step 5 only. |
| "Pass-on-RED" silently accepted | Test wasn't actually new behavior | Record explicitly *why* it passed; if it duplicates an earlier test, replace it with a real new behavior |
| Tracer bullet skipped — first cycle implements the "real" solution | Treating the bullet as wasted effort | Always start with the simplest end-to-end case; hardcoded return is correct here |
| Final code has dead branches | Speculative code accumulated mid-build | Final-files pass deletes anything not exercised by a test |
| Test names describe code structure (`test_regex_matches`) | Named after implementation | Name after behavior (`test_parses_hours_and_minutes`) |
| No error-case behaviors in the list | Happy-path bias | The list must include at least one rejection / edge-case behavior |

---

## Quality check

Run on every cycle and on the final state. Each is a yes/no.

- Every behavior in the list is observable through the public interface.
- The first cycle is a tracer bullet (simplest end-to-end), and the implementation in cycle 1 is the minimum that turns it green — hardcoded values are allowed.
- For every later cycle, the test was added *before* the implementation change, and the failure mode (or predicted pass with reason) is stated.
- No cycle's implementation added a branch or line that the current test does not exercise.
- Every test asserts on inputs and outputs / raised errors only — no mocks of internal collaborators, no private-attribute checks.
- The refactor pass ran with all tests green from start to end; if no refactor was warranted, that decision is stated.
- The final implementation file, deleted line by line, would cause a specific named test to fail — no dead code.
- The final test file is the union of all cycle-RED tests, unchanged in shape.

---

## Integration

**Standalone** — produces a complete package alone. Optionally:
- Fed by `engineering:testing-strategy` (broader test strategy → this skill executes one feature inside it) or `/spec` (spec → behavior list).
- Feeds into `engineering:code-review` / `/review` (review the resulting PR), `engineering:deploy-checklist` (the green suite is a prerequisite), `D.18 TRIAGE-ISSUE` (TDD plan for a triaged bug), and `D.16 TO-ISSUES` (each TDD cycle maps to a vertical-slice ticket).
- Pairs with `engineering:debug` when an existing red test is failing and the fix is the next behavior — debug isolates, this skill writes the regression test first.
