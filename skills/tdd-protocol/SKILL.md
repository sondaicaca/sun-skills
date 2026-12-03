---
name: tdd-protocol
description: "Produces a complete committable code-with-tests package walking every TDD cycle with real failing tests."
---

# tdd-protocol

Turn a feature description into a **complete, committable code-with-tests package** that walks through every red-green-refactor cycle in order, with real failing tests, real minimal production code, and a real refactor pass — never an outline. The deliverable a developer copies out and commits.

> **Tier B — claude-sonnet-4-6.** Code construction with discipline. Promote to Opus only for security-sensitive or architecturally novel features.

**The job this skill exists to do well — the Iron Law of TDD:** *never write a line of production code without a failing test demanding it.* Most TDD output is thin because the model writes the tests and the code in the same breath and calls it "test-first." That is test-with, not test-driven. This skill is opinionated about *sequence* — every cycle ships three labelled phases (RED, GREEN, REFACTOR), the red phase produces tests that demonstrably fail with a named error, the green phase writes only the code those specific tests demand, and the refactor phase changes shape without changing behavior. If the production code in GREEN does anything a RED test didn't ask for, the cycle is wrong and the skill failed.

The Iron Law has a corollary: **the failing test is a design instrument, not a chore.** Writing the test first forces the API to be shaped by its caller, not by its implementer. That is the technical lever — and it is invisible if the model writes both files at once.

---

## When to Activate

**Use it** whenever a feature, function, or fix needs to be built with correctness as a first-class goal — including casual phrasings like "build this with tests", "tdd this", "write me a function for X that's tested", or any implementation where the user named TDD explicitly. Also use it when called by `spec-driven-dev` (Step C: Implement) or `code-review-suite` as a quality gate.

**Don't use it** for: pure refactoring of existing code with existing tests (→ `code-refactor-suite`), exploratory spikes where the API isn't decided (→ `spec-driven-dev` first), or one-line config changes where a test would be theater.

---

## Workflow

**Step 1 — Lock the brief.** Collect: feature, language, test framework, acceptance criteria. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing test framework — default to the canonical framework for the language (pytest for Python, jest for TS/JS, the stdlib `testing` for Go) and note the choice.

**Step 2 — Extract acceptance criteria.** Decompose the feature into 3–7 observable behaviors. Each becomes one test case. A criterion is observable if a black-box test can verify it without reading the implementation. If a criterion can only be checked by inspecting internal state, rewrite it as the external behavior it implies.

**Step 3 — Cycle 1 RED.** Pick the smallest criterion that exercises the *core* of the feature (not an edge case). Write one failing test for it. Run it (or simulate running it) and show the exact failure — `NameError`, `AssertionError`, missing import, whatever it is. **No production code yet.**

**Step 4 — Cycle 1 GREEN.** Write the *minimum* production code that makes that test pass. "Minimum" means: if hardcoding a return value would pass the test, hardcode it. Generalization comes from the *next* failing test, not from anticipation. This is what forces the design to emerge.

**Step 5 — Cycle 1 REFACTOR.** With the test green, clean up: rename, extract, deduplicate. Run the test again — still green. **No new behavior.** If you can't think of a refactor, say so explicitly and move on.

**Step 6 — Iterate.** Repeat RED → GREEN → REFACTOR for the next criterion. Each new test forces a new generalization in the production code. Stop when all acceptance criteria are green.

**Step 7 — Coverage assessment + quality check.** Name the untested paths honestly (error cases not covered, integration points stubbed, performance not exercised). Run the quality checklist below. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Craft: the Iron Law in practice

### RED phase craft — make the failure load-bearing

A failing test is only useful if its failure tells you something. Rules:

- **Name the test after the behavior, not the function.** `test_signup_lowercases_email` beats `test_signup_1`. The name is documentation that survives the test framework.
- **One behavior per test.** A test that asserts three things hides which one broke. Split it.
- **Assert on the observable output, not the internals.** `assert user.email == "a@b.com"` beats `assert user._normalized_email_was_called`. Internal-state assertions couple the test to the implementation and defeat the refactor phase.
- **Show the failure.** Don't just write the test — say what error it produces when run. `pytest output: NameError: name 'signup' is not defined`. This is what proves the RED actually happened.
- **The first test should fail because the function doesn't exist yet** — not because of a subtle assertion mismatch. Start from nothing.

### GREEN phase craft — minimum means minimum

The biggest TDD failure mode is writing too much in GREEN. The rule: **if the test would pass with a hardcoded return value, return the hardcoded value.** This feels stupid. It is not — it is what forces the next test to do real work.

- **Generalization is paid for by tests, not anticipation.** Don't add a regex for email validation in cycle 1 because "we'll need it." Wait for the test that demands it.
- **Stub external dependencies.** Database, HTTP, filesystem — replace with fakes or in-memory stand-ins. The test exercises *your* code, not the world.
- **No error handling without a test for the error.** If no RED test asserts a specific exception, don't raise one.

### REFACTOR phase craft — change shape, not behavior

Refactor is where TDD pays for itself: you can clean up because the tests will catch regressions. Rules:

- **Run the tests after every refactor.** Even renames. Test-runner-as-safety-net is the whole point.
- **Refactor candidates:** duplicate code (extract function), long parameter lists (introduce object), nested conditionals (early return / guard clause), magic numbers (named constant).
- **Don't refactor *tests* in the same cycle as production code.** Either refactor production code or refactor tests, never both — otherwise a regression in one hides behind a change in the other.
- **"Nothing to refactor" is a valid outcome.** Say it explicitly and move on. Refactoring for the sake of it is a different anti-pattern.

### Test pyramid awareness

TDD lives mostly at the unit level. But the acceptance criteria may imply integration or end-to-end tests too. Note them — even if you don't write them in this cycle, the coverage assessment must call them out.

| Layer | What it tests | Cost | TDD applicability |
|---|---|---|---|
| Unit | One function/class in isolation | Cheap, fast | Primary — every cycle |
| Integration | Two or more units together | Medium | Selective — one per integration seam |
| End-to-end | The whole system through a user-facing surface | Expensive, slow | Sparse — one or two key flows |

---

## Output format

Always deliver all 7 sections, in this order. Never deliver an outline in place of the full package. Use fenced code blocks for all test and production code, with the correct language tag.

```
## TDD CYCLE: <feature>

### 1. BRIEF
Feature: <one sentence>
Language / framework: <python / pytest>
Acceptance criteria:
  - <criterion 1>
  - <criterion 2>
  - ...

### 2. ACCEPTANCE CRITERIA → TEST PLAN
| # | Criterion | Test name | Cycle |
|---|---|---|---|
| 1 | <criterion> | <test name> | 1 |
| 2 | <criterion> | <test name> | 2 |
| ... |

### 3. CYCLE 1 — RED → GREEN → REFACTOR

**RED**
```<lang>
<test code>
```
Failure: `<exact error message>`

**GREEN**
```<lang>
<minimum production code>
```
Result: test passes.

**REFACTOR**
<what was cleaned up, or "nothing to refactor — code is minimal and clear">

### 4. CYCLE 2 — RED → GREEN → REFACTOR
<same shape as Cycle 1>

### 5. CYCLE 3 — RED → GREEN → REFACTOR
<same shape>

### 6. COVERAGE ASSESSMENT
Tested: <list of paths covered>
Untested but acknowledged: <list of paths NOT covered, with rationale>
Integration / e2e gaps: <named seams not exercised by these unit tests>

### 7. QUALITY CHECK
<checklist, each line ticked or fixed>
```

---

## Worked example

**Input:** *"build user signup with email validation using TDD — emails must be unique, lowercased, and reject obvious garbage"* — Python, pytest, in-memory user store.

## TDD CYCLE: user signup with email validation

### 1. BRIEF
Feature: A `signup(email, password)` function that registers a new user, normalizing the email and rejecting invalid or duplicate ones.
Language / framework: Python 3.11, pytest.
Acceptance criteria:
  - Successful signup returns a `User` with the email lowercased.
  - Signup with an email that contains no `@` raises `InvalidEmailError`.
  - Signup with an email that is already registered (case-insensitive) raises `DuplicateEmailError`.

### 2. ACCEPTANCE CRITERIA → TEST PLAN

| # | Criterion | Test name | Cycle |
|---|---|---|---|
| 1 | Successful signup lowercases email | `test_signup_lowercases_email` | 1 |
| 2 | Missing `@` is rejected | `test_signup_rejects_email_without_at_sign` | 2 |
| 3 | Duplicate (case-insensitive) is rejected | `test_signup_rejects_duplicate_email_case_insensitive` | 3 |

### 3. CYCLE 1 — RED → GREEN → REFACTOR

**RED**
```python
# test_signup.py
import pytest
from signup import signup, UserStore

def test_signup_lowercases_email():
    store = UserStore()
    user = signup("Alice@Example.COM", "pw123!", store=store)
    assert user.email == "alice@example.com"
```

Failure: `ModuleNotFoundError: No module named 'signup'` — the module doesn't exist yet. Good — RED is genuine.

**GREEN**
```python
# signup.py
from dataclasses import dataclass

@dataclass
class User:
    email: str

class UserStore:
    def __init__(self):
        self._users = {}

def signup(email, password, store):
    return User(email=email.lower())
```

Result: `test_signup_lowercases_email` passes. Note: `password` and `store` are unused — that is correct. No test demands they do anything yet. The Iron Law forbids anticipating.

**REFACTOR**
Nothing to refactor — the implementation is three lines and clear. Move on.

### 4. CYCLE 2 — RED → GREEN → REFACTOR

**RED**
```python
def test_signup_rejects_email_without_at_sign():
    store = UserStore()
    with pytest.raises(InvalidEmailError):
        signup("not-an-email", "pw123!", store=store)
```

Failure: `NameError: name 'InvalidEmailError' is not defined`. Genuine RED.

**GREEN**
```python
# signup.py
from dataclasses import dataclass

class InvalidEmailError(ValueError):
    pass

@dataclass
class User:
    email: str

class UserStore:
    def __init__(self):
        self._users = {}

def signup(email, password, store):
    if "@" not in email:
        raise InvalidEmailError(email)
    return User(email=email.lower())
```

Result: both tests pass. Note: still no regex. The test only asserts that `@`-less emails are rejected. A more sophisticated validator waits for a more sophisticated test.

**REFACTOR**
Nothing to refactor — the validation is one line. Move on.

### 5. CYCLE 3 — RED → GREEN → REFACTOR

**RED**
```python
def test_signup_rejects_duplicate_email_case_insensitive():
    store = UserStore()
    signup("alice@example.com", "pw123!", store=store)
    with pytest.raises(DuplicateEmailError):
        signup("ALICE@example.com", "pw123!", store=store)
```

Failure: `NameError: name 'DuplicateEmailError' is not defined`. Genuine RED.

**GREEN**
```python
# signup.py
from dataclasses import dataclass

class InvalidEmailError(ValueError):
    pass

class DuplicateEmailError(ValueError):
    pass

@dataclass
class User:
    email: str

class UserStore:
    def __init__(self):
        self._users = {}

    def has(self, email):
        return email in self._users

    def add(self, user):
        self._users[user.email] = user

def signup(email, password, store):
    if "@" not in email:
        raise InvalidEmailError(email)
    normalized = email.lower()
    if store.has(normalized):
        raise DuplicateEmailError(normalized)
    user = User(email=normalized)
    store.add(user)
    return user
```

Result: all three tests pass.

**REFACTOR**
Two real changes worth making, with tests still green after each:
1. Extract `_normalize(email)` — used in two places (the `has` check and the `User(...)` construction). Removes a duplication that would compound when more validation arrives.
2. Move the `@`-check into `_normalize`, so the function has one consistent shape: "normalize-or-raise, then check, then add."

```python
def _normalize(email):
    if "@" not in email:
        raise InvalidEmailError(email)
    return email.lower()

def signup(email, password, store):
    normalized = _normalize(email)
    if store.has(normalized):
        raise DuplicateEmailError(normalized)
    user = User(email=normalized)
    store.add(user)
    return user
```

Re-run tests: all green. Refactor done.

### 6. COVERAGE ASSESSMENT
Tested:
  - Happy path lowercase normalization.
  - `@`-missing rejection.
  - Duplicate detection across case.
Untested but acknowledged:
  - Empty string email — current code accepts it as long as it contains `@` (so still rejected, but for the wrong reason). Worth a test if requirements tighten.
  - Whitespace handling — `"  alice@example.com  "` is not stripped. No test demands it; no code does it.
  - Password is unused — by design, this skill scoped to email. A password-hashing cycle is a separate feature.
  - Concurrency — `UserStore` is not thread-safe. Out of scope for this cycle.
Integration / e2e gaps:
  - No persistence layer — `UserStore` is in-memory. Real DB integration is a separate seam.
  - No HTTP handler — wiring `signup` to a route is a separate cycle.

### 7. QUALITY CHECK
- [x] Every cycle has a labelled RED → GREEN → REFACTOR sequence.
- [x] Each RED phase shows the actual failure message — not "would fail."
- [x] Each GREEN phase contains only code that some RED test demands.
- [x] No regex / extra validation appeared without a test asking for it (Iron Law upheld).
- [x] Refactor phase changed shape, not behavior — all tests still green after.
- [x] Test names describe behavior, not function names or test numbers.
- [x] Coverage gaps named explicitly (whitespace, persistence, concurrency).

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the structural pass | The quality step forbids shipping an outline — always produce every cycle's code fully written, RED + GREEN + REFACTOR |
| Output could have been written without the specific input | Generic filler instead of input-specific detail | Every test must reference the actual feature, the actual error types, the actual data — not `<feature>` or `foo()` |
| Writing implementation before tests | "I already know what the code looks like" | Iron Law violation. Write the test, run it, see it fail, *then* write code. The discipline is the point |
| Writing tests after code | Tests mirror implementation, not requirements | Same fix — RED phase must precede GREEN even if the model "knows" the answer |
| GREEN phase adds untested behavior | Anticipating future tests / gold-plating | Hardcode if hardcoding passes. Generalization is paid for by the next failing test |
| Test asserts on internal state | Coupled to implementation; defeats refactor | Assert on observable output — return values, raised exceptions, persisted records |
| "Test passes" claimed without showing failure first | Skipped the RED verification | Always show the exact error from the RED run — that is what proves the test is load-bearing |
| Skipping refactor | "Nothing to clean up" used as escape hatch | Acceptable when true, but say so explicitly. Don't silently omit the phase |
| Refactor changes behavior | Renamed + rewrote in one step | Split: rename first (tests green), then change logic in a new cycle with a new test |
| Coverage assessment claims "100%" | Conflates line coverage with behavior coverage | Coverage assessment must name *behavioral* gaps (error paths, concurrency, integration), not just line numbers |
| One test asserting three things | "It's all the same feature" | Split. Each behavior is a separate test, named after the behavior |

---

## Quality check

- All N acceptance criteria mapped to at least one named test in the plan.
- Every cycle ships RED, GREEN, and REFACTOR — in that order — with code in all three.
- Every RED phase shows the actual failure mode (error type and message), not a hypothetical one.
- Every GREEN phase contains only code that a RED test in this skill's output demands — no anticipatory generalization.
- Refactor phase keeps tests green and changes shape only — not behavior. "Nothing to refactor" is acknowledged explicitly when true.
- Test names describe behavior (`test_signup_lowercases_email`), not function-with-counter (`test_signup_1`).
- Coverage assessment names *behavioral* gaps explicitly (error paths, integration seams, concurrency, performance), not just claims a percentage.
- No test asserts on internal state of the unit under test — only on observable outputs.
- Production code in GREEN compiles / parses in the named language and uses the named test framework's idioms.

---

## Integration

**Standalone** — produces a complete code-with-tests package alone. Optionally:
- Fed by: `spec-driven-dev` (Step C: Implement — receives acceptance criteria from the spec).
- Feeds into: `code-review-pr` / `code-review-local` (the produced tests + code become the review artifact), `code-review-suite` (TDD-pass is a quality gate).
