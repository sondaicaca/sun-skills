---
name: triage-issue
description: "Traces a bug to root cause, designs a minimal fix, produces an ordered TDD fix plan."
---

# triage-issue

> **Runtime-agnostic** — output is a portable triage report + TDD fix plan (the `gh` CLI is optional; the report is produced regardless), usable with any LLM including a local model (Ollama/LM-Studio); no hosted dependency.

Turn a one-line bug report into a **complete, production-ready triage report on a single issue**: the reproduction, the traced code path, the actual root cause (not a symptom), a minimal-change fix approach, and an ordered TDD fix plan of RED-GREEN cycles a developer can execute end-to-end. Standalone — does not require `github-triage` (which works at the queue level) or `tdd` (which executes the plan this skill produces). If a repo is detected, the report is filed via `gh issue create` and the URL is returned.

> **Tier B — claude-sonnet.** Investigative reasoning over a real codebase. No financial or security-critical reasoning.

**The job this skill exists to do well:** most bug write-ups are thin because they describe the symptom and stop. They name a file, they paste a stack trace, they propose "add a null check" — and the bug comes back six weeks later because the actual cause was never named. This skill is opinionated about *depth on a single issue*: it traces the full path from manifestation to failure point, names the root cause in behavioral terms (not file paths), and produces a TDD plan where every cycle is a vertical slice that asserts on observable behavior through a public interface. If the report could have been written without reading the actual code, it failed.

---

## When to use / when not to

**Use it** whenever a single bug needs a deep root-cause investigation and a write-up a developer keeps — even casually phrased ("dig into this", "why is this happening", "open a ticket for this"). Use it before TDD execution; the plan this skill produces is the input to that work.

**Don't use it** for:
- Triaging a *queue* of issues, applying labels, or moving tickets through a state machine → `github-triage`.
- Executing a fix plan that already exists → `tdd` (this skill produces that plan; `tdd` runs it).
- Live incident response with users actively affected → `incident-response` (faster, communication-first; come back to this skill for the postmortem-grade root cause).
- A pure code review on a diff → `code-review-pr` / `code-review-local`.
- Pure performance investigation with profiling → `performance-analyzer`.

---

## Workflow

**Step 1 — Lock the brief.** Collect: problem, reproduction, scope hint, file_issue. Anything missing that can't be safely inferred → ask **one** batched question, then proceed. Never stall on missing reproduction — infer the most likely reproduction from the symptom and mark it `[INFERRED]` for the developer to confirm. The over-interviewing anti-pattern (multiple questions before investigating) is the single biggest failure mode here.

**Step 2 — Reproduce on paper.** Before reading any code, write the actual-behavior / expected-behavior / reproduction triple. This is the contract the investigation must satisfy. If the symptom is ambiguous, the bug is ambiguous — say so explicitly.

**Step 3 — Trace the code path.** Deep codebase exploration. Find: where the bug manifests (entry point — UI handler, API route, CLI command), the full call chain from entry to failure point, why it fails (the actual mechanism — race, off-by-one, wrong invariant, missing guard, wrong default), and *adjacent* code that handles the same shape correctly (this is what reveals "regression vs. missing feature vs. design flaw"). Always check `git log` / `git blame` on the suspected files — a recent change is the cheapest lead.

**Step 4 — Name the root cause.** One paragraph in behavioral terms — what invariant is being violated, in what state, under what condition. **No file paths, no line numbers, no function names in this paragraph.** Those are coupling to today's layout; behavior survives refactors. (Save the path detail for the Investigation section — that is where it belongs.)

**Step 5 — Design the fix approach.** State: the minimal change that addresses the root cause, the modules affected (by responsibility, not path), which observable behaviors need test coverage, and the classification — regression / missing feature / design flaw / external dependency. If the minimal fix masks the root cause, say so and propose the deeper fix as an alternative.

**Step 6 — Build the TDD fix plan.** Ordered RED-GREEN cycles, each a vertical slice. RED states a specific test of broken/missing behavior through a public interface. GREEN is the *minimal* code change that makes it pass. Tests assert on observable outcomes, not internal calls. Add a final REFACTOR step for cleanup once all cycles are green.

**Step 7 — File and quality-check.** If `file_issue: true` and a repo is detected, run `gh issue create` with the report — do **not** ask the user to review first; share the URL after. Then run the quality check below. If any check fails, fix before delivery.

---

## Investigation craft

### One question, then read code

The fastest way to ruin a triage is to interview the user for ten minutes before opening a single file. The user already gave you the symptom — start tracing. Ask *one* batched question only when the symptom is genuinely under-determined ("which environment?", "does it happen for all users or some?"). Two questions is one too many.

### Trace from the entry point, not from the suspected line

When a user says "I think the bug is in `payment_service.py`", the temptation is to open that file first. Don't. Open the *entry point* — the route handler, the button click, the CLI command — and follow the call chain. Half the time the suspected file is correct but the actual cause is two layers upstream, in an invariant established before the suspected code runs. The other half, the suspected file is a red herring.

### The "works correctly nearby" pass

For any non-trivial bug, find code that handles the *same shape* of input correctly somewhere else in the codebase. This is the single most efficient way to spot the missing guard, the wrong default, or the divergent invariant. "This pattern works in X but not here" is a stronger root cause than "this code is wrong."

### Symptom vs. root cause

A symptom is what the user sees. A root cause is the behavioral rule being violated. Test:

| Statement | Symptom or root cause? |
|---|---|
| "The total is wrong on the cart page." | Symptom |
| "The total uses the unrounded price, then the line items round individually — sum-of-rounded ≠ rounded-of-sum." | Root cause |
| "It crashes on Safari." | Symptom |
| "The code assumes `Intl.Segmenter` is defined; Safari < 16.4 doesn't ship it." | Root cause |
| "The webhook fires twice sometimes." | Symptom |
| "The retry policy treats 2xx-with-empty-body as a failure, so the worker re-enqueues a successful call." | Root cause |

A root cause is a sentence that, once said, makes the fix obvious. If the fix isn't obvious from your "root cause," keep going.

### Recent change is the cheapest lead

`git log -p -- <suspected files>` filtered to the last 30 days will tell you in under a minute whether this is a regression. If it is, you have a small set of commits to bisect against; the rest of the investigation collapses. Always look here before deep-tracing.

---

## Root-cause language: behavioral, not structural

The Root Cause Analysis paragraph is for *future-you reading this issue in six months*. By then, the file may be renamed, the function refactored, the path moved. The behavior is what survives.

**Bad (structural):** *"The bug is in `src/services/payment.ts` line 142 — `processCharge()` is called twice when `handleClick` fires."*

**Good (behavioral):** *"The submit handler is not idempotent: a click that is in-flight (network call pending) does not disable subsequent clicks, so a double-click submits two charge requests to a backend that has no idempotency key on the create-charge call. The race is between the user's second click and the first request's UI-disable callback."*

The good version is something an engineer can reason about without opening the codebase. It also tells you exactly what test to write: *given a pending charge request, a second click does not produce a second backend call.*

Path detail belongs in the **Investigation** section, where it's anchored to today's layout and dated. Keeping it out of Root Cause Analysis is what lets the issue stay useful after a refactor.

---

## TDD plan craft

### Every cycle is a vertical slice

A vertical slice means: a test exercised through a public interface, asserting on an outcome a user could observe (HTTP response, returned value, emitted event, side-effect on a public resource). It does *not* mean: "test that `internalHelper()` got called". That kind of test fossilizes implementation and will be deleted on the next refactor.

### Order cycles by risk, not by file

Lead with the cycle that closes the *root cause* — the assertion that, once green, the user-visible bug is fixed. Follow with cycles that cover the regressions you want to prevent (related-but-not-broken behaviors that the fix could plausibly break). End with cleanup as REFACTOR.

### RED before GREEN, every time

Each cycle is written as a pair: the failing test first, then the minimal code change that turns it green. If a cycle's GREEN is more than ~20 lines of new code, the slice is too thick — split it.

### Minimal change, not aspirational refactor

GREEN is "make the test pass." It is not "rewrite the module." The REFACTOR step at the end is where cleanup lives — and only cleanup that all green tests prove safe.

---

## Output format

Always deliver all eight sections, in this order. Never deliver an outline in place of the full package. The report is a single document — the GitHub issue body is a *subset* (Problem + Root Cause Analysis + TDD Fix Plan + Acceptance Criteria) extracted from it.

```
## TRIAGE REPORT — [one-line title]

### 1. PROBLEM
Actual behavior: [...]
Expected behavior: [...]
Reproduction: [steps; mark [INFERRED] if not user-supplied]

### 2. INVESTIGATION
Entry point: [where the bug manifests — UI/API/CLI]
Code path: [traced flow, with file paths and key functions — this is the only place paths appear]
Adjacent correct pattern: [where the same shape is handled correctly, if found]
Recent change: [git log / blame finding — regression yes/no + suspect commit]

### 3. ROOT CAUSE ANALYSIS
[One paragraph in behavioral terms. The invariant violated, the state, the condition.
NO file paths, NO line numbers, NO function names. Behavior, not structure.]

### 4. FIX APPROACH
Classification: regression | missing feature | design flaw | external dependency
Minimal change: [what changes, by responsibility — not by file]
Modules affected: [by responsibility]
Behaviors needing test coverage: [list]
Deeper fix (if minimal masks root cause): [optional]

### 5. TDD FIX PLAN
1. RED: [specific test of broken/missing behavior through a public interface]
   GREEN: [minimal code change to pass]
2. RED: [...]
   GREEN: [...]
...
REFACTOR: [cleanup, only what all green tests prove safe]

### 6. ACCEPTANCE CRITERIA
- [ ] [criterion in user-observable terms]
- [ ] All new tests pass
- [ ] Existing tests still pass
- [ ] [regression criterion]

### 7. FILING
[gh issue create output: URL + title, or "skipped — file_issue: false / no repo detected"]

### 8. QUALITY CHECK
[checklist below, each line ticked or fixed]
```

The GitHub issue body filed via `gh issue create` contains only sections 1, 3, 5, and 6 — the developer-facing subset. The full report stays in chat as the working document.

---

## Worked example

**Input:** *"triage this bug: our checkout flow occasionally double-charges customers when they click 'Pay' twice within a second"* — problem supplied; reproduction inferred; scope hint: checkout flow; file_issue: true (repo detected).

## TRIAGE REPORT — Double-charge on double-click of Pay button

### 1. PROBLEM
**Actual behavior:** A small percentage of customers (support reports ~1–2 per day) see two identical charges on their card after clicking the Pay button on checkout. The order shows one line item; the payment processor shows two completed charges seconds apart with different IDs.
**Expected behavior:** A Pay button click produces exactly one charge per order, regardless of how many times the button is clicked before the response returns.
**Reproduction `[INFERRED]`:** (1) Add an item to the cart and proceed to checkout. (2) On the payment page, throttle the browser network to "Slow 3G" so the submit takes >1s. (3) Click Pay; before the page transitions, click Pay again. (4) Check Stripe dashboard for the test customer — two completed charges. Please confirm this repro on your environment.

### 2. INVESTIGATION
**Entry point:** `<PayButton>` in `src/checkout/PayButton.tsx` → `onSubmit` in `src/checkout/CheckoutForm.tsx` → `POST /api/checkout/charge` → `chargeService.createCharge()` in `src/server/services/charge.ts` → Stripe SDK `charges.create()`.
**Code path:** The React `onSubmit` handler is async; it `await`s a fetch to `/api/checkout/charge`. The button is disabled only inside a `.then()` that runs *after* the response. While the fetch is in flight, the button remains enabled. A second click fires a second `onSubmit`, which fires a second fetch, which the server treats as a separate request and forwards to Stripe with a fresh idempotency key per request. Each Stripe call succeeds.
**Adjacent correct pattern:** `src/checkout/RefundButton.tsx` handles the same shape correctly — it sets local state `isSubmitting = true` synchronously *before* the await, gating the handler with an early return. The Pay button is the only submit-style button in the codebase that does not follow this pattern.
**Recent change:** `git log -p -- src/checkout/PayButton.tsx src/checkout/CheckoutForm.tsx` shows the form was refactored 23 days ago (commit `a1f7d92`, "extract CheckoutForm component"). The refactor moved the `setIsSubmitting(true)` call from synchronous-before-await to inside the `.then()` block. This is a **regression** introduced by `a1f7d92`.

### 3. ROOT CAUSE ANALYSIS
The Pay submit handler is not idempotent against rapid double-clicks: the UI state that gates further submissions is set *after* the network call resolves, not before it starts, so a click that occurs while a charge request is in flight is not blocked. Compounding this, the backend create-charge call uses a per-request idempotency key rather than a per-order one, so the second request is treated as a distinct charge attempt and succeeds independently. Either condition alone would not produce a double-charge — the bug requires the in-flight UI gap *and* the absence of order-scoped idempotency. The race window is the duration of the fetch (typically 200–1500ms in production).

### 4. FIX APPROACH
**Classification:** Regression (UI gap from commit `a1f7d92`) compounded by a pre-existing design flaw (no order-scoped idempotency on the backend).
**Minimal change:** Two changes, each closing one of the two conditions.
- UI: gate the submit handler with a synchronously-set `isSubmitting` flag *before* the await; early-return when already submitting.
- Server: derive the Stripe idempotency key from the `orderId` (plus a stable salt), so two charge requests for the same order collapse to one Stripe charge.
**Modules affected (by responsibility):** Checkout submit handler (client) · Charge service (server).
**Behaviors needing test coverage:** (a) Double-click of Pay during a pending submit produces only one backend call. (b) Two concurrent backend charge requests for the same order produce only one Stripe charge. (c) Sequential charges for *different* orders are unaffected. (d) The submit button visibly disables on click (no perceptual regression).
**Deeper fix:** The order-scoped idempotency is the harder protection — it works even when the UI fails. The UI fix alone would close the reported symptom but leaves the system fragile to any other client (mobile app, retry middleware, third-party integration) hitting the same endpoint. Both fixes are recommended; if only one ships, ship the server fix.

### 5. TDD FIX PLAN
1. **RED:** Write a component test for the Pay button: simulate a click, then a second click within 50ms while the mocked fetch is still pending; assert exactly one `fetch('/api/checkout/charge')` call.
   **GREEN:** In `CheckoutForm.tsx`, set `isSubmitting` synchronously at the top of `onSubmit`; early-return if it is already true. Reset it in `finally`, not in `.then`.

2. **RED:** Write an integration test against the charge service: fire two concurrent `POST /api/checkout/charge` requests with the same `orderId` and identical bodies; assert exactly one Stripe charge is created and both responses return the same `chargeId`.
   **GREEN:** In `chargeService.createCharge()`, build the Stripe `idempotencyKey` as `sha256(orderId + APP_IDEMPOTENCY_SALT)` and pass it to `stripe.charges.create()`. Stripe's own idempotency will collapse the second request.

3. **RED:** Write an integration test for sequential charges across *different* orders: fire two charge requests with different `orderId`s; assert two distinct Stripe charges are created.
   **GREEN:** No code change — this should already pass once cycle 2's key is order-scoped. If it fails, the idempotency-key derivation is too coarse — fix it.

4. **RED:** Write a visual-regression / a11y assertion: on click, the Pay button has `aria-disabled="true"` and `data-state="submitting"` within one render tick.
   **GREEN:** Add the `aria-disabled` and `data-state` attributes bound to `isSubmitting` in `<PayButton>`.

**REFACTOR:** Extract the synchronous-gate pattern into a `useSingleFlightSubmit()` hook in `src/checkout/hooks/` and migrate `RefundButton` and `PayButton` to use it. Only after all four cycles above are green — this is the cleanup the green tests now make safe.

### 6. ACCEPTANCE CRITERIA
- [ ] A customer who double-clicks Pay during a slow network produces exactly one charge on their card.
- [ ] Two concurrent charge requests for the same `orderId` produce exactly one Stripe charge.
- [ ] Sequential charges for *different* orders continue to work normally.
- [ ] The Pay button is visibly disabled within one render tick of being clicked.
- [ ] All four new tests pass.
- [ ] Existing checkout and refund tests still pass.
- [ ] No regression in single-click success rate (monitor for 24h post-deploy).

### 7. FILING
`gh issue create --title "Double-charge on double-click of Pay button" --body "<sections 1, 3, 5, 6>" --label bug,checkout,regression`
Filed: https://github.com/example/example/issues/4827
One-line root cause: *Pay submit handler sets its in-flight gate after the await, not before — and the backend has no order-scoped idempotency, so a double-click produces two real Stripe charges.*

### 8. QUALITY CHECK
- One question maximum before investigating (reproduction inferred, marked) ✅
- Root Cause Analysis names a behavioral invariant, contains no file paths or line numbers ✅
- Code path traced from entry point to failure point with files cited in INVESTIGATION ✅
- `git log` checked — regression identified with suspect commit ✅
- Adjacent correct pattern found and cited (`RefundButton`) ✅
- TDD plan cycles are vertical slices through public interfaces ✅
- Every RED has a paired GREEN; minimal change, not refactor ✅
- REFACTOR step appears once at the end, after all cycles green ✅
- Issue filed immediately, URL shared after — no review-first ask ✅
- Acceptance Criteria phrased in user-observable terms ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full report | Skill stopped at the structural pass | Step 7 forbids shipping an outline — all eight sections fully written |
| Report could have been written without reading the code | Generic filler instead of investigation | INVESTIGATION must cite real entry point + traced path; ROOT CAUSE must name the specific invariant violated |
| Multiple questions before investigating | Over-interviewing | One batched question maximum; then investigate immediately. Infer reproduction from symptom and mark `[INFERRED]` |
| File paths and line numbers in Root Cause Analysis | Coupling to today's layout | Behavior only in section 3 — paths and line numbers live in INVESTIGATION (section 2) where they belong |
| "Root cause" is actually a symptom | Stopped at the surface | Apply the symptom-vs-root-cause test: if the fix isn't obvious from your root cause sentence, keep tracing |
| TDD tests assert on internal calls (`expect(internalHelper).toHaveBeenCalled`) | Wrong test design — fossilizes implementation | Tests assert on observable outcomes through public interfaces only — they survive refactor |
| GREEN step is a full rewrite | RED-GREEN scope creep | GREEN is the minimal change to pass the test; refactor moves to the final REFACTOR step |
| Asking user to review before filing | Over-caution | File immediately via `gh issue create`, share URL after — the report is the review |
| Regression not flagged because `git log` was skipped | Investigation skipped the cheapest lead | Always run `git log` / `git blame` on suspected files before deep-tracing |
| Acceptance Criteria phrased in implementation terms ("`isSubmitting` is true after click") | Criteria coupled to the fix, not the behavior | Phrase every criterion as something a user or external observer could verify |
| One fix proposed when two conditions compound the bug | Stopped at the first cause found | When two conditions must both hold for the bug, name both and propose both fixes — recommend which ships if only one does |

---

## Quality check

- All eight sections present and fully written (no outline placeholders).
- Section 1 has actual + expected + reproduction; inferred reproduction is marked.
- Section 2 cites a real entry point and a traced code path with file references.
- Section 2 includes a `git log` / `git blame` result — regression flagged yes/no.
- Section 3 (Root Cause Analysis) names a behavioral invariant; contains NO file paths, NO line numbers, NO function names.
- Section 4 classifies the bug (regression / missing feature / design flaw / external dependency) and proposes the minimal change in responsibility terms.
- Section 5 (TDD plan) — every cycle is RED + GREEN; tests assert on public-interface observable outcomes; REFACTOR appears once at the end.
- Section 6 — every Acceptance Criterion is user-observable, not implementation-coupled.
- Section 7 — if `file_issue: true` and repo detected, `gh issue create` was run and the URL is in the report. No "please review before filing" ask.
- Only one batched question was asked of the user before investigation began, at most.

---

## Integration

**Standalone** — produces a complete single-issue triage report alone. Optionally:
- Fed by: `github-triage` (queue-level triage may escalate a single issue here for root-cause depth) · QA-session bug reports · incident-response postmortem prep.
- Feeds into: `tdd` (the TDD Fix Plan section is the direct input to a TDD execution session) · `to-issues` (the cycles can be broken into individual implementation tickets) · `code-review-pr` (the Acceptance Criteria become the review checklist when the fix PR lands).
- The filed GitHub issue body is a strict subset of this report (sections 1, 3, 5, 6) — the full report stays in chat as the working document for the engineer picking up the work.
