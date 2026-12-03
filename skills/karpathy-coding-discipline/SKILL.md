---
name: karpathy-coding-discipline
description: "Surfaces hidden assumptions, forks interpretations, audits simplicity before any code is written."
---

# karpathy-coding-discipline

Turn a vague coding request ("add X", "fix Y", "refactor Z") into a **complete pre-flight discipline package**: every hidden assumption surfaced, every plausible interpretation forked with a cost, the minimum viable shape named, and the exact verification criteria written down — before a single line of code is committed. The output is a markdown block the developer pastes into the conversation (or the PR) as the contract for what comes next.

> **Tier B — claude-sonnet.** Behavioural reasoning over a coding task. No financial or security reasoning; pair with `owasp-security-checklist` for security and `universal-cs-principles-auditor` for algorithmic correctness.

**The job this skill exists to do well:** most LLM coding output is wrong not because the model can't code, but because it silently picked one of three valid interpretations, then over-built it, then declared success against a criterion nobody agreed to. This skill is opinionated about *depth* — every assumption is named, every fork is costed, every simplification is justified, every success criterion is a test that could actually fail. If the output could have been written without reading the specific task, it failed.

---

## When to use / when not to

**Use it** whenever a coding task is about to start — new feature, bug fix, refactor, "improve" anything — and even when the user does not name discipline ("I'm about to add a discount field", "review my plan for this", "before I code"). Also use it mid-edit when scope is creeping, and in review when a diff feels larger than the stated task.

**Don't use it** for:
- algorithmic correctness or Big-O — → `universal-cs-principles-auditor`
- the actual surgical edit + verifiable-loop execution (Rules 3 + 4) — → `karpathy-surgical`
- environment/runtime calibration (Python version, deps, OS) — → `pre-flight-env-calibrator`
- security review — → `owasp-security-checklist`
- 5-Whys root cause on an existing failure — → `sentinel-debugging-matrix`

---

## Workflow

**Step 1 — Lock the brief.** Collect: task, context (language, prod vs. script, team norms), stage, user constraints. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on missing `context` — default to "unknown, treat as production unless told otherwise" and note it.

**Step 2 — Surface the assumptions.** Before any code or recommendation, list every assumption a typical agent would silently make on this task: scope, file location, field names, user count, format, platform, error handling, persistence, idempotency, concurrency. Mark each `OBVIOUS` or `NON-OBVIOUS`. Every `NON-OBVIOUS` line must be asked or pinned.

**Step 3 — Fork the interpretation.** If the task has multiple valid readings, present them as a numbered fork with a rough cost (time / surface area / risk) for each. Do *not* pick silently. If there is only one credible reading, state that and why.

**Step 4 — Audit for simplicity.** Name the minimum viable shape (one function? one file? one column?) and list every speculative addition (abstractions, config, caching, error handling, type hints, docstrings) that the task does *not* yet justify. State the deletion test: "if I delete X, what breaks?" — if nothing breaks today, X is speculative.

**Step 5 — Write verifiable success.** Convert the task into a concrete pass/fail test that could *actually fail*. Vague ("make it work") fails the gate. Strong (a unit test, a benchmark threshold, a curl + expected JSON) passes.

**Step 6 — Go / no-go.** Combine the four passes into one verdict: GO (proceed as scoped), CLARIFY (one batched question), or DESCOPE (the task as stated is over-built — propose the smaller version). State the verdict in one line plus the next action.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a discipline package that fails its own checklist.

---

## Discipline craft — Rule 1: Surface every assumption

### Why agents fail here

The default failure isn't picking wrong; it's *picking silently*. "Add a discount system" has at least eight hidden choices (percent vs. fixed? per-line vs. per-cart? stackable? requires a code? logged? reversible? rounding rule? tax-inclusive?). An agent that picks all eight in 3 seconds and writes code has just built the wrong system fast.

### The detection rule

Every time you write a noun in the implementation plan, ask: *did the user say this exact noun, or did I supply it?* Supplied nouns are assumptions. Tag them and rank them by reversibility — the harder a choice is to undo later (schema, API shape, persistence), the more obvious it must be before code starts.

### How to present an assumption

```
ASSUMPTION (NON-OBVIOUS, hard to reverse):
"discounts are per-line, not per-cart"
— I'm picking this because [reason from the brief]
— if you meant per-cart, the data model is different (one column on `cart`, not `line_item`)
— answer needed before any schema change
```

One line of context, one line of consequence, one line of what changes if wrong. That's the unit.

### What "OBVIOUS" earns you

If an assumption is genuinely obvious (matches an existing column, an existing convention, the only reading a senior on this team would pick) — note it, don't ask. Asking obvious questions is its own anti-pattern: it trains the user to ignore your questions, including the important ones.

---

## Discipline craft — Rule 2: Minimum viable shape

### The deletion test

For every line, class, parameter, or file in the proposed shape, ask: *if I delete this today, what breaks today?* If nothing breaks today, it is speculative. Mark it, then either justify it with a concrete near-term need *named in the brief*, or cut it.

### The premature-abstraction signal

A class hierarchy with one concrete subclass. A factory that builds one product. A strategy interface with one strategy. A config field with one possible value. Each of these is the same anti-pattern — abstraction without a second case to abstract over. The fix is always the same: write the flat function, ship it, refactor when the second case actually arrives.

| Speculative addition | What it costs | When it's justified |
|---|---|---|
| `ABC` / `Protocol` / `Strategy` | 5× LOC, harder to read, more tests | When a second concrete case is already named in the brief |
| Caching | Hidden state, invalidation bugs | When a measured latency or cost target requires it |
| Config flag | Two code paths to maintain | When the user names two real environments today |
| Pre-emptive error handling | Dead branches, false confidence | When the failure mode is documented and reachable |
| Type hints / docstrings | Diff pollution, style drift | When the surrounding file already has them |
| Validation layer | Coupling between caller and validator | When invalid input is shown to actually arrive |

### Style match is part of simplicity

Adding type hints to a file that has none, or switching quote style, or reformatting whitespace, is *not* simplification — it is diff pollution. It makes the reviewer hunt for the real change. Match the file you're editing, exactly. Mention stylistic inconsistencies separately if you want to — never fix them in the same diff.

### The senior-engineer test

After laying out the proposed shape, ask: *would a senior engineer on this team read this and say "why is this so complicated?"* If yes, the shape is wrong, not the explanation. Rewrite, don't rationalise.

---

## Discipline craft — Verifiable success

### The "could this actually fail?" test

A success criterion that cannot fail is not a criterion, it's a hope. "The login will work better" cannot fail (better than what? on which path?). "Login p95 latency under 200ms on the existing locust suite" can fail — that's a criterion.

| Vague | Verifiable |
|---|---|
| Make search faster | `search_users("alice")` returns in <100ms p95 on the seed dataset of 50k rows |
| Fix authentication | The `test_expired_token_returns_401` test, which currently passes incorrectly, now fails — and the fix makes the new `test_expired_token_returns_401_after_clock_skew` pass |
| Improve the checkout | Cart-abandonment metric on the staging A/B is at least flat after 7 days |
| Refactor the user service | All 247 existing tests pass before and after; diff has zero behaviour-changing lines outside `user_service.py` |

### Reproduce-before-fix (the load-bearing rule)

For any bug fix, the first artefact is a failing test that reproduces the report. Not a hypothesis, not a patch — a test. If you can't write the failing test, you don't understand the bug yet, and any patch is a guess. This rule pays for itself every time a "fix" doesn't actually fix anything.

### Strong vs. weak criteria

Strong criteria let the agent loop independently — write code, run test, see result, iterate, ship. Weak criteria force a clarification round-trip on every iteration. Investing 30 seconds in a strong criterion saves 30 minutes of back-and-forth.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full package.

```
## CODING DISCIPLINE REVIEW — [task one-liner]

### 1. BRIEF
Task · Stage · Context (language / prod-vs-script / norms) · User constraints

### 2. ASSUMPTION SURFACE
[Every hidden assumption, tagged OBVIOUS or NON-OBVIOUS, with reversibility note]

### 3. INTERPRETATION FORK
[Numbered interpretations with rough cost, or "single credible reading" with why]

### 4. SIMPLICITY AUDIT
Minimum viable shape: [one line]
Speculative additions to cut: [list with deletion-test result]
Style match: [what to match exactly]

### 5. VERIFIABLE SUCCESS
Pass/fail test: [the test that could actually fail]
Reproduce-first plan if bug: [failing test name + what it asserts]

### 6. GO / NO-GO
Verdict: GO | CLARIFY | DESCOPE — [one-line reason]
Next action: [exactly one]

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"I want to add a discount system to the checkout — can you review my approach before I code?"* — task: add discount system to checkout; stage: pre-code; context: unknown (default: treat as production Python web app); user_constraints: none stated.

### 1. BRIEF
Task: Add a discount system to the checkout · Stage: pre-code · Context: unknown — assuming production Python web app with existing `cart` / `line_item` / `order` models (flag if wrong) · User constraints: none stated; flag both budget and surface area before scoping.

### 2. ASSUMPTION SURFACE

| # | Assumption | Tag | Reversibility |
|---|---|---|---|
| 1 | Discounts apply to a checkout/cart that already exists in your data model | OBVIOUS | n/a — derived from "checkout" |
| 2 | Discount is *percent-off*, not *fixed-amount-off* | NON-OBVIOUS | Medium — different math, both schemas easy |
| 3 | Discounts apply *per-line-item*, not *per-cart* | NON-OBVIOUS | HARD — different table (column on `cart` vs. `line_item`) |
| 4 | Only one discount can apply per cart at a time (not stackable) | NON-OBVIOUS | Medium — stacking changes the calculation order |
| 5 | A discount requires an explicit code the user types (not automatic by rule) | NON-OBVIOUS | HARD — code-based vs. rule-based are different systems |
| 6 | Discount affects the displayed total but is *not* logged for accounting/audit | NON-OBVIOUS | HARD — adding audit later means a migration |
| 7 | Tax is calculated *after* the discount (discount applies to pre-tax) | NON-OBVIOUS | HARD — tax-jurisdiction-dependent; getting this wrong is a refund event |
| 8 | Rounding is per-line, then summed (vs. summed then rounded) | NON-OBVIOUS | Medium — visible to users; lawsuits exist over half-cent rounding |
| 9 | Existing `Order` model is the right place to read the final total from | OBVIOUS | n/a — convention |

Three of the NON-OBVIOUS items are HARD to reverse: per-line-vs-per-cart (3), code-vs-rule (5), and tax order (7). Those three must be answered before any schema or column is added.

### 3. INTERPRETATION FORK

Three plausible readings of "discount system":

1. **Single hardcoded promo code** — one if-statement in the checkout handler, no model change. *Cost:* ~30 min · *Surface:* 1 file · *Risk:* trivial. Right answer if this is a one-time launch promo.
2. **Code-redeemable discount table** — new `discount_code` table (code, percent_off, expires_at, max_uses), join at checkout. *Cost:* ~4 hrs · *Surface:* 1 migration + 1 model + 1 handler + 1 admin form · *Risk:* low. Right answer for a marketing-driven feature.
3. **Full rule engine** — discounts as conditions over cart contents (e.g. "10% off if any item is in category X and cart > $50"), stackable with precedence, audit log. *Cost:* ~3–5 days · *Surface:* 4+ models, rule evaluator, admin UI · *Risk:* medium-high (this is its own product). Right answer only if marketing has already promised conditional/stacked promos.

The brief gave no hint of conditional logic, stacking, or audit. **Default fork: 2.** Confirm before building anything bigger.

### 4. SIMPLICITY AUDIT

**Minimum viable shape (assuming fork 2):**
- one migration adding `discount_code` table (`code`, `percent_off`, `expires_at`, `max_uses`, `times_used`)
- one model class with one method `apply_to(cart) -> Decimal`
- one new field on `cart`: `discount_code_id` (nullable FK)
- two new lines in the existing checkout handler: look up by code, call `apply_to`

**Speculative additions to cut:**

| Likely addition | Deletion test (what breaks today?) | Verdict |
|---|---|---|
| `DiscountStrategy` ABC + `PercentageDiscount` / `FixedDiscount` subclasses | Nothing — there is one type of discount in the brief | CUT. Add the second class only when a second discount type is actually requested. |
| Caching the discount lookup | Nothing — discount table will have hundreds of rows, not millions | CUT. Measure first. |
| A `DiscountService` layer between handler and model | Nothing — one method on one model is enough | CUT. Service layer when there are 3+ orchestration steps. |
| Pre-emptive idempotency token for "apply discount" | Nothing — the cart is already the unit of mutation | CUT. Cart concurrency is a separate problem. |
| `try/except` around the lookup with a custom `DiscountError` hierarchy | Nothing — `DoesNotExist` from the ORM is already a typed exception | CUT. Catch the existing exception at the handler. |
| Audit log of every discount application | **Schema change later is a HARD reverse.** | Flag NON-OBVIOUS #6 to the user first; do not silently skip *or* silently add. |

**Style match:** match `cart.py` / `order.py` exactly — quote style, type-hint presence, docstring presence, naming (`snake_case` method names, `PascalCase` model names). Do not introduce new conventions in this diff.

### 5. VERIFIABLE SUCCESS

Pass/fail tests the implementation must make pass (each could actually fail):

1. `test_apply_valid_discount_reduces_total` — given a cart of $100 and code `SAVE10` (percent_off=10), the cart total returned by the checkout handler is `$90.00` (Decimal, not float).
2. `test_apply_expired_discount_returns_error_and_full_price` — given the same cart and code `EXPIRED`, the handler returns the expired-code error AND the cart total is unchanged at `$100.00`.
3. `test_apply_discount_exhausted_max_uses_returns_error` — given a code with `max_uses=1` already used once, application fails and `times_used` is not incremented again.
4. `test_apply_discount_idempotent_on_same_cart` — applying the same code to the same cart twice produces the same total, not double-discounted.
5. Existing checkout regression suite (all tests in `tests/checkout/`) passes unchanged — no behaviour change for carts without a discount code.

Reproduce-first plan: no bug fix here, this is a feature. The five tests above are the green bar.

### 6. GO / NO-GO

**Verdict: CLARIFY** — three HARD-to-reverse NON-OBVIOUS items must be answered before any schema lands:

- (#3) Per-line or per-cart discount? → governs which table gets the column
- (#5) Code-redeemable or rule-based? → governs whether interpretation 2 or 3 is correct
- (#7) Discount before or after tax? → governs the calculation order in `apply_to()`

Optionally (#6) audit-log requirement — answerable now or deferred behind a TODO with explicit consent.

**Next action:** ask exactly those three (plus #6) in one batched question, then go straight to fork 2 minimum viable shape with the five tests above.

### 7. QUALITY CHECK

- All seven sections present and fully written ✅
- Every NON-OBVIOUS assumption tagged with reversibility ✅
- At least one interpretation fork costed, or "single credible reading" justified ✅
- Minimum viable shape named in one line ✅
- Every speculative addition has a deletion-test result ✅
- Success criteria are tests that could actually fail (not "make it work") ✅
- Verdict line is one of GO / CLARIFY / DESCOPE with exactly one next action ✅
- Output references the actual task (discount/checkout/cart), not a generic version ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the section headers | Step 7 forbids shipping an outline — always produce all 7 sections fully written, with concrete content from the actual task |
| Output could have been written without the specific task | Generic discipline lecture instead of task-specific assumptions | Every assumption row and every speculative-addition row must name a concrete noun from the user's task |
| Assumption section is a vague paragraph | "There are some things to clarify…" with no list | Always a table or numbered list, every row tagged OBVIOUS / NON-OBVIOUS with reversibility |
| Asks five obvious questions | Failure to tag obviousness | Ask only NON-OBVIOUS; OBVIOUS items are noted, not asked — over-asking trains the user to ignore questions |
| Picks an interpretation silently | Skipped Step 3 | If two plausible readings exist, both must appear with cost; never collapse to one without a stated reason |
| "Simplicity audit" approves everything | No deletion test applied | Every speculative item must have a one-line *what breaks today if I delete this?* answer |
| Success criterion is "make it work" / "looks good" | Verifiable Success section was treated as cosmetic | Every criterion must be a test or threshold that could actually fail; rewrite anything that can't |
| Bug fix has no failing test first | Reproduce-first rule skipped | For any task tagged as a bug, the Verifiable Success section must lead with the failing test, before any patch |
| Verdict is "let's see" or absent | Step 6 punted | Verdict line must be exactly GO / CLARIFY / DESCOPE with exactly one next action — never multi-action, never punted |
| Discipline review itself is over-engineered | Recursive irony: 12 sections, 3 sub-skills | Seven sections, no more. If a section is empty for this task, write one line saying why, not three paragraphs of nothing |

---

## Quality check

- All seven sections present and fully written (no `[…]` placeholders)
- Every NON-OBVIOUS assumption is tagged with a reversibility note (Easy / Medium / Hard)
- Interpretation fork lists at least two readings *or* explicitly justifies one credible reading
- Minimum viable shape is stated as a concrete shape (file count, function count, model count) — not "keep it simple"
- Every speculative addition has its deletion-test answer written
- Every success criterion would actually fail under at least one realistic input
- For any bug fix, the first listed criterion is a failing test that reproduces the report
- Verdict is one of GO / CLARIFY / DESCOPE with exactly one next action
- Output references concrete nouns from the user's task (not a generic example)

---

## Integration

**Standalone** — produces a complete discipline package alone. Optionally:
- Fed by: `pre-flight-env-calibrator` (environment facts to use as context), `learning-from-history` (past assumption-failure patterns on this codebase).
- Feeds into: `karpathy-surgical` (Rules 3 + 4 — surgical edit + verifiable loop execution take the GO output and run it), `universal-cs-principles-auditor` (algorithmic correctness review on the resulting code), `sentinel-debugging-matrix` (if Verdict = bug fix, hand off the failing test), `owasp-security-checklist` (if the task touches auth/input/secrets).
- Sibling: `karpathy-surgical` covers Karpathy Rules 3 (surgical changes) and 4 (goal-driven execution loop). This skill covers Rules 1 (think before coding) and 2 (simplicity first). Use both together for a full pre-flight → execute → verify chain; either is valid alone.
