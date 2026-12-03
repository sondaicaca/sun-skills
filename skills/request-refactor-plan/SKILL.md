---
name: request-refactor-plan
description: "Produces a Fowler-discipline commit plan, decision document, and vertical-slice GitHub issue breakdown."
---

# request-refactor-plan

> **Runtime-agnostic** — output is a portable refactor plan + issue bodies (the `gh` CLI is optional; the plan is produced regardless), usable with any LLM including a local model (Ollama/LM-Studio); no hosted dependency.

Turn a vague refactor wish into a **complete, ready-to-execute refactor package**: a problem/solution statement in the developer's own voice, an explicit scope boundary, a Fowler-discipline commit plan (each commit leaves the program working), a decision document describing modules and interfaces without coupling to current paths, a testing plan, and a vertical-slice GitHub-issue breakdown — parent issue plus child issues in correct dependency order. Standalone — it produces the full package alone and only calls `gh` if the user opts in.

> **Tier B — claude-sonnet.** Engineering planning and structured authoring. No financial or security-sensitive reasoning beyond noting risks.

**The job this skill exists to do well:** most refactor plans are thin in two predictable ways — the commits are too big (a "rename helpers" commit that actually rewrites three modules), and the issues are horizontal layer-slices (an "API change" issue, a "UI change" issue) that block on each other and break trunk. This skill is opinionated about *depth*: every commit names the exact behavior preserved and the verification step, every issue is a vertical slice that ships end-to-end value alone, and the decision document is interface-level only — no file paths, no line numbers, so the plan survives the refactor it describes. If the plan could have been written without knowing the actual codebase, it failed.

---

## When to use / when not to

**Use it** whenever a developer wants to break a refactor into safe steps, write a refactoring RFC, file a refactor as a tracked plan, or convert a planned change into GitHub issues — even when phrased casually ("this module is a mess, help me plan cleaning it up", "I keep breaking checkout, I need a plan").

**Don't use it** for:
- A net-new feature with no existing code to preserve → `write-spec` / `spec-driven-dev`.
- A single small change that fits in one commit → just open a PR, no plan needed.
- Active incident response or a hotfix → `incident-response` / `sentinel-debugging-matrix`.
- Architecture decision between two technologies → `architecture` (ADR skill).
- Pure tech-debt prioritization across the whole repo → `tech-debt`.

---

## Workflow

**Step 1 — Lock the brief.** Collect: the problem in the developer's words, the affected area of the repo, current test coverage in that area, and whether they want issues filed. Anything missing that can't be safely inferred → ask **one batched question**, then proceed. Never stall on `github_repo` — default `file_as_issues: dry-run` and emit the issue bodies as text the developer can paste.

**Step 2 — Verify assertions against the code.** Read the affected files. The developer's mental model is the starting point, not the ground truth. Note any place the code already does (or already doesn't do) what they think it does. This is the single biggest source of bad refactor plans.

**Step 3 — Surface alternatives, then narrow scope.** Present 2–3 alternative shapes the refactor could take (e.g. "extract a port + adapter" vs. "introduce a state machine" vs. "split into two services") with one-line trade-offs. Force the explicit scope: what changes, what stays, what is deliberately deferred.

**Step 4 — Author the commit plan (Fowler discipline).** Each commit is the smallest atomic change that leaves the program working and verifiable. Apply the commit craft rules below.

**Step 5 — Derive vertical-slice issues.** Each issue is a thin slice through *all* layers (schema → API → service → UI → tests) that delivers a demoable, verifiable end-to-end behavior alone. Layer slices ("API change", "UI change") are forbidden — they block on each other and rot.

**Step 6 — Assemble the full package + run quality check.** Produce every section. Run the checklist. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Plan craft (the WHY behind every rule)

### Speak in the developer's voice, not yours

The Problem Statement is written from *their* perspective — their words, their pain, their priorities. If the plan re-writes their problem in generic terms ("the module suffers from coupling concerns"), they will not recognize it as theirs and will not defend it in review. Their voice is the plan's spine.

### Verify before you plan

Refactor plans built on the developer's mental model alone are almost always wrong in one specific way: the code already does (or doesn't do) something they assume. Read the files. State explicitly what you found that confirms or contradicts the brief. *"Looked at `payments/charge.py` — the retry loop you described is there, but it's actually wrapped by `orders/state.py` not the other way around — this changes the extraction order."*

### Always surface alternatives

Eager implementation is the enemy of a good refactor. Present at least two alternative shapes with one-line trade-offs before narrowing — even if the developer's first instinct is right, the exercise pressure-tests it. Skipping this step is the single most common cause of refactor plans that get implemented and then immediately re-done.

### Scope is a fence, not a wish

The scope section names **three** things explicitly: what changes, what stays, what is deferred-to-later. Anything not on one of those three lists will get touched during implementation and the plan will silently slip. Write the fence first; write the commits inside it.

---

## Commit craft (Fowler discipline)

> *"Make each refactoring step as small as possible, so that you can always see the program working."* — Martin Fowler

The single hardest thing in a refactor plan is **commit size**. Apply these rules:

### One commit = one preserved behavior + one verification

Every commit names:
- **What it does** in one verb (extract / inline / rename / introduce / move / split / merge / delete).
- **What stays green** — the specific tests or behaviors that must still pass after this commit.
- **How you verify** — the exact command or check (`pytest tests/payments/`, `npm run e2e:checkout`, manual click-through).

If a commit has two verbs, it's two commits. *"Extract `ChargeAdapter` and remove the legacy retry helper"* → split into `extract ChargeAdapter` (legacy helper still alive, dead code) and then `delete legacy retry helper` (now unused).

### Every intermediate commit must compile, pass tests, and ship

Trunk-based discipline. A commit that breaks `main` for "the next two commits" is not a refactor commit — it's a long-lived branch in disguise. If you cannot land commit N to trunk without breaking anything, restructure commits N-1 and N (parallel-change pattern: introduce new path, migrate callers, delete old path — three commits, never two).

### Use parallel-change for any interface rename

The classic safe-refactor pattern is three commits, not one:

| # | Commit | What it does | What stays alive |
|---|---|---|---|
| 1 | Introduce new interface | Add the new function/class/route alongside the old | Both old and new work |
| 2 | Migrate callers | Move call sites one batch at a time | Both still work; old is now unused |
| 3 | Delete old interface | Remove the dead code | Only new remains |

Never collapse this into one commit. The whole point is that step 2 can be paused, reviewed, even reverted, with the program still working.

**Gate every `delete` commit on a severability proof.** Before planning a removal (the legacy helper, the old interface in commit 3, any dead module), confirm the part is NOT a cut vertex of the dependency graph — i.e. no live module's reachability runs through it (`grep`/call-graph/`vulture` shows zero remaining callers). Only when the remainder provably stays connected without it does the delete commit get planned; if anything still depends on it, the removal is blocked behind a migrate commit, never bundled. A delete with no independence proof is how a "cleanup" decapitates trunk.

### Test-coverage check is part of step 0, not an afterthought

Before the commit plan, state explicitly: *"current coverage in this area is X% / I read these tests / the missing coverage is Y."* If coverage is insufficient, the **first commits in the plan are characterization tests** — pin the existing behavior before you change anything. A refactor without coverage is a rewrite.

---

## Decision-document craft

The Decision Document survives the refactor; it is read months later when someone asks "why is it like this?" Two rules:

### Interface-level only — no file paths, no line numbers

File paths and line numbers are exactly the thing the refactor is about to change. A decision doc full of `src/payments/charge.py:142` is obsolete the moment the refactor lands. Write at the level of **modules**, **interfaces**, **architectural decisions**, **schema changes**, **invariants**. The reader should be able to navigate the post-refactor code from your description.

### Name the decisions, not the alternatives that didn't win

Brief is better. *"Charge processing is split from order state via a `PaymentPort` interface; the adapter owns retries; orders observe a single `payment_status` event."* — three sentences, three decisions, zero ambiguity. Save the alternatives that lost for the PR description, not the decision document.

---

## Issue craft (vertical slices, not horizontal layers)

The most common way an issue breakdown fails: layer slices. "API change" / "UI change" / "DB migration" each as separate issues. They block on each other; partial completion is unshippable; and you cannot demo any one of them alone.

### Each issue = one thin vertical slice through every layer

A slice covers schema → API → service → UI → tests for *one* narrow behavior. *"Customer can see their failed-payment reason on the order page"* is a vertical slice (schema field added, API exposes it, UI renders it, e2e test covers it). *"Add `failure_reason` column to orders"* is a horizontal layer — forbidden.

| Test | Vertical slice | Horizontal layer (forbidden) |
|---|---|---|
| Can it be demoed alone? | Yes — user sees the new behavior | No — you'd have to demo three issues together |
| Can it be reverted alone? | Yes — pull the slice | No — you'd unwind one layer of three |
| Does completion deliver value? | Yes — full thin path | No — half-built path |

### HITL vs AFK — label every issue

- **AFK** (away-from-keyboard): an agent or single developer can complete it without human judgment calls. Prefer AFK whenever possible.
- **HITL** (human-in-the-loop): genuinely needs human design or product judgment mid-implementation.

Default to AFK; mark HITL only when you'd be uncomfortable with an autonomous agent making the call.

### File issues in dependency order

Blockers first — so the real issue numbers are available to reference in the "Blocked by" field of downstream issues. Never modify or close the parent issue; only add child issues that reference it.

---

## Output format

Always deliver all 10 sections, in this order. Never deliver an outline in place of the full package.

```
## REFACTOR PACKAGE — [title]

### 1. BRIEF
Problem · Affected area · Test coverage state · File-as-issues mode · GitHub repo (if any)

### 2. PROBLEM / SOLUTION (developer's voice)
**Problem Statement:** [in the developer's words]
**Solution:** [the chosen shape, in the developer's words]
**Alternatives considered:** [2–3 with one-line trade-offs, and why they lost]
**Verified against code:** [what reading the repo confirmed or contradicted]

### 3. SCOPE
**In scope:** [...]
**Out of scope (deferred):** [...]
**Explicitly not changing:** [...]

### 4. COMMIT PLAN (Fowler discipline)
Commit 01 — [verb + object]
  Does: [one sentence]
  Stays green: [tests/behaviors]
  Verify: [exact command]
...

### 5. DECISION DOCUMENT
[modules · interfaces · architectural decisions · schema changes — NO paths, NO line numbers]

### 6. TESTING DECISIONS
[current coverage · what makes a good test here · which modules tested · prior art in codebase · any pre-commits that add characterization tests]

### 7. OUT OF SCOPE
[explicit list of what this refactor will not touch]

### 8. ISSUE BREAKDOWN (vertical slices)
Slice 01 — [title] · [HITL/AFK] · Blocked by: [...] · User stories: [...]
...

### 9. GITHUB ISSUES (ready to file)
PARENT ISSUE (the refactor RFC):
[body, exact markdown]

CHILD ISSUES (in dependency order):
Issue 01 [Blocked by: none]:
[body, exact markdown]
...
[Filing mode: dry-run | filed via gh]

### 10. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"I want to refactor our payments module — the Stripe integration is tangled with our order state machine and I keep breaking checkout when I touch either side. Plan the refactor."* — affected area: `payments/` and `orders/state.py`, test coverage: "unknown, probably bad on the payments side", file_as_issues: dry-run, github_repo: not provided.

### 1. BRIEF
Problem: Stripe integration tangled with order state machine; touching either side breaks checkout · Affected area: `payments/`, `orders/state.py`, `checkout/` · Test coverage: unknown — skill verified during Step 2: ~70% on `orders/state.py`, ~25% on `payments/` (only happy path) · File-as-issues mode: dry-run · GitHub repo: not provided (developer to paste).

### 2. PROBLEM / SOLUTION (developer's voice)
**Problem Statement:** "Every time I touch the Stripe code I break checkout, and every time I touch the order state machine I break Stripe webhooks. They were supposed to be separate but somewhere along the way they grew into each other. I can't refactor either side safely without a test net under both."

**Solution:** "Pull a clean `PaymentPort` interface out of `payments/`, make the Stripe-specific code an *adapter* behind that port, and have the order state machine observe a single `payment_status` event from the port instead of reaching into Stripe internals. Once that's done, Stripe and orders can be changed independently."

**Alternatives considered:**
- *Just write more tests* — lost: the coupling is structural, more tests pin the bad shape in place.
- *Rewrite payments from scratch* — lost: known anti-pattern for a working system; loses years of edge-case learnings; carries no incremental value.
- *Introduce a state machine library* — lost: defers the real problem (entanglement), adds a dependency, doesn't separate the two concerns.

**Verified against code:**
- Confirmed: `payments/stripe_client.py` directly imports `orders.state` and mutates order rows on webhook receipt.
- Confirmed: `orders/state.py` reads `payments/stripe_client.py` internals to know whether a charge has settled.
- Contradicts brief: there is already a thin `payments/events.py` module with one unused function — likely an earlier attempt at this same refactor. We can build on it.
- Risk found: `checkout/views.py` calls Stripe synchronously inside the request — the refactor must not change this timing, only the call shape.

### 3. SCOPE
**In scope:**
- Introduce `PaymentPort` interface in `payments/`.
- Move Stripe code behind a `StripeAdapter` implementing `PaymentPort`.
- Replace direct cross-imports between `payments/` and `orders/state.py` with a single `payment_status` event.
- Add characterization tests for the current behavior on the Stripe path before changing it.

**Out of scope (deferred):**
- Switching from synchronous to asynchronous Stripe calls in checkout.
- Supporting a second payment provider (the port makes this possible but we don't ship it).
- Touching the refund flow — it has its own state issues; separate refactor.

**Explicitly not changing:**
- The `orders.status` enum values.
- The webhook URL or signature verification.
- Any user-visible UI in checkout.

### 4. COMMIT PLAN (Fowler discipline)

**Commit 01 — Add characterization tests for current checkout happy path**
  Does: Capture the existing successful-charge flow end-to-end as a pinned test.
  Stays green: Existing unit tests; new e2e test is the verification.
  Verify: `pytest tests/e2e/test_checkout_happy.py` (new file passes against current main).

**Commit 02 — Add characterization tests for current webhook + state-update flow**
  Does: Capture how a Stripe webhook currently mutates `orders.status`.
  Stays green: All existing tests + the new commit 01 test.
  Verify: `pytest tests/e2e/test_webhook_updates_order.py`.

**Commit 03 — Introduce empty `PaymentPort` Protocol and `payment_status` event class**
  Does: Add `payments/port.py` defining the interface and event dataclass. No callers yet. Resurrect the dormant `payments/events.py` as the event publisher (currently unused).
  Stays green: Everything; this is pure addition.
  Verify: `pytest` (full suite); `mypy payments/`.

**Commit 04 — Implement `StripeAdapter` against `PaymentPort` (parallel to existing code)**
  Does: New `payments/stripe_adapter.py` implementing `PaymentPort` by wrapping current `stripe_client` calls. Old `stripe_client.py` untouched.
  Stays green: Full suite; new adapter has its own unit tests covering charge/refund/webhook parsing.
  Verify: `pytest tests/payments/test_stripe_adapter.py` + full suite.

**Commit 05 — Migrate `checkout/views.py` from `stripe_client` to `PaymentPort` (one caller only)**
  Does: Change `checkout/views.py` to depend on `PaymentPort`; wire `StripeAdapter` in DI. Old `stripe_client` still imported elsewhere.
  Stays green: Full suite, including commit 01 characterization test.
  Verify: `pytest tests/e2e/test_checkout_happy.py` + full suite; manual smoke test of checkout in dev.

**Commit 06 — Migrate webhook handler to publish `payment_status` event via the port**
  Does: Webhook now calls `port.handle_webhook()` which publishes `payment_status`. `orders/state.py` still reads `stripe_client` for now.
  Stays green: Full suite, including commit 02 characterization test.
  Verify: `pytest tests/e2e/test_webhook_updates_order.py`.

**Commit 07 — Migrate `orders/state.py` from reading Stripe internals to subscribing to `payment_status`**
  Does: `orders/state.py` no longer imports `payments/stripe_client`; subscribes to the event.
  Stays green: Full suite. The two characterization tests are the critical gates.
  Verify: `pytest` (full); `grep -r "stripe_client" orders/` → must return nothing.

**Commit 08 — Delete now-unused direct paths in `payments/stripe_client.py`**
  Does: Remove the methods made dead by commits 05–07. Keep only what the adapter delegates to.
  Stays green: Full suite.
  Verify: `pytest`; `vulture payments/` (dead-code linter).

**Commit 09 — Add ADR documenting `PaymentPort` decision**
  Does: Write the ADR in `docs/adr/` (not a code change, but lands with the work).
  Stays green: N/A.
  Verify: link checked in PR review.

### 5. DECISION DOCUMENT

**Modules:**
- `PaymentPort` — abstract interface describing how the rest of the app talks to any payment provider: `charge`, `refund`, `handle_webhook`, `subscribe(status_callback)`.
- `StripeAdapter` — concrete implementation of `PaymentPort` for Stripe. Owns retry, signature verification, and webhook parsing. Is the only module that knows Stripe exists.
- `payments/events.py` — publishes `payment_status` events. Single channel between payments and the rest of the system.
- `orders/state` — consumer-only of `payment_status`. Never imports any provider module.
- `checkout` — depends on `PaymentPort`, never on `StripeAdapter` directly.

**Interfaces:**
- `PaymentPort.charge(amount, currency, customer_ref) -> ChargeResult`.
- `PaymentPort.handle_webhook(raw_request) -> None` (side effect: publishes `payment_status`).
- `payment_status` event: `{order_ref, status, provider_ref, occurred_at}`.

**Architectural decisions:**
- Ports and adapters (hexagonal) is the chosen shape because the existing entanglement is the textbook problem this pattern solves.
- One event channel between payments and orders — not many — because the entanglement was made worse by many small touchpoints. One channel makes the boundary auditable.
- Synchronous-vs-async is *not* changed by this refactor (explicitly out of scope) — the port interface is sync-shaped today and can be widened to async later without changing callers.

**Schema changes:** none. The refactor is structural.

### 6. TESTING DECISIONS

Current coverage (verified): `orders/state.py` ~70% (state transitions covered, edges thin); `payments/` ~25% (happy-path charge only; webhook untested; refund untested).

What makes a good test here:
- **E2E characterization tests** are the load-bearing safety net for commits 03–08. They must exercise the real flow end-to-end against a Stripe sandbox or recorded fixture.
- **Adapter unit tests** pin Stripe-specific behavior (signature verification, retry on rate-limit) so the adapter can be modified without ambiguity.
- **Port-level contract tests** verify any future adapter (sandbox-fake, second provider) satisfies the same interface — written once, run against every adapter.

Modules tested: `checkout/views.py`, `payments/stripe_adapter.py`, `orders/state.py`, `payments/events.py`.

Prior art: `notifications/` already uses a port-and-adapter shape with `EmailPort` + `SendgridAdapter`. Copy that file layout and test structure for symmetry.

### 7. OUT OF SCOPE
- Async Stripe calls in checkout (timing change, separate work).
- Second payment provider (port enables it; we don't ship one here).
- Refund flow restructure (separate refactor).
- Any UI change in checkout.
- Stripe webhook URL or signature-verification mechanism.

### 8. ISSUE BREAKDOWN (vertical slices)

| # | Title | Type | Blocked by | User stories covered |
|---|---|---|---|---|
| 01 | Pin current checkout + webhook behavior with characterization tests | AFK | none | Dev can refactor payments without silently breaking checkout |
| 02 | Land `PaymentPort` + `StripeAdapter` alongside existing code (no callers migrated) | AFK | #01 | Foundation in place; nothing changes for users yet |
| 03 | Migrate `checkout` to `PaymentPort` (Stripe still under the hood) | AFK | #02 | Customer can still complete checkout; codebase no longer has checkout reaching into Stripe |
| 04 | Migrate webhook + order-state to `payment_status` event | AFK | #03 | Order status still updates on Stripe webhook; `orders/` no longer imports Stripe |
| 05 | Delete now-dead direct Stripe paths; add ADR | AFK | #04 | Code reflects the new boundary; future contributors land in the right shape |

Each is a thin vertical slice: every issue produces an end-to-end behavior that ships and can be demoed (or, for #01, a green test suite that pins the existing behavior). No layer-only issues.

### 9. GITHUB ISSUES (ready to file)

**PARENT ISSUE — Refactor: extract `PaymentPort` to disentangle Stripe from order state**

```
## Problem Statement
Every time I touch the Stripe code I break checkout, and every time I touch the order state machine I break Stripe webhooks. They were supposed to be separate but somewhere along the way they grew into each other. I can't refactor either side safely without a test net under both.

## Solution
Pull a clean `PaymentPort` interface out of `payments/`, make the Stripe-specific code an adapter behind that port, and have the order state machine observe a single `payment_status` event from the port instead of reaching into Stripe internals.

## Commits
[the 9-commit plan from section 4, copied verbatim]

## Decision Document
- `PaymentPort` is the only way the rest of the app talks to a payment provider.
- `StripeAdapter` is the only module that knows Stripe exists.
- Payments → rest-of-app communication is exactly one channel: a `payment_status` event.
- Hexagonal shape chosen because the existing entanglement is the textbook case for it.
- Synchronous call shape preserved (sync→async deferred).
- No schema changes.

## Testing Decisions
- E2E characterization tests pin current checkout + webhook behavior before any code moves (commits 1–2).
- Adapter unit tests cover Stripe-specific concerns (signature verification, retry).
- Port-level contract tests will run against every adapter (current + future).
- Prior art: `notifications/EmailPort` + `SendgridAdapter` — copy that layout.

## Out of Scope
- Async Stripe calls in checkout.
- Second payment provider.
- Refund flow restructure.
- Any UI change in checkout.
- Webhook URL or signature-verification mechanism.

## Child issues
- [ ] #N+1 — Pin current checkout + webhook behavior with characterization tests
- [ ] #N+2 — Land `PaymentPort` + `StripeAdapter` alongside existing code
- [ ] #N+3 — Migrate `checkout` to `PaymentPort`
- [ ] #N+4 — Migrate webhook + order-state to `payment_status` event
- [ ] #N+5 — Delete dead Stripe paths; add ADR
```

**CHILD ISSUE 01 (file first — blocks nothing on it being numbered yet):**

```
## Parent
#<parent>

## What to build
Pin the current successful-checkout flow and the current Stripe-webhook → order-status-update flow as end-to-end characterization tests, so the upcoming refactor cannot silently change behavior.

## Acceptance criteria
- [ ] `tests/e2e/test_checkout_happy.py` exercises a real successful charge end-to-end and passes against `main`.
- [ ] `tests/e2e/test_webhook_updates_order.py` exercises a Stripe webhook updating `orders.status` and passes against `main`.
- [ ] Both tests run in CI on every PR.
- [ ] If either test is later removed, the PR must reference this issue and the parent.

## Blocked by
None — can start immediately.
```

**CHILD ISSUE 02:**

```
## Parent
#<parent>

## What to build
Introduce `PaymentPort` (interface), `StripeAdapter` (Stripe-specific implementation), and the `payment_status` event channel — alongside the existing code, with no callers migrated yet. Foundation only.

## Acceptance criteria
- [ ] `payments/port.py` defines `PaymentPort` Protocol.
- [ ] `payments/stripe_adapter.py` implements `PaymentPort` by delegating to the current `stripe_client`.
- [ ] `payments/events.py` publishes `payment_status` events (currently unused outside payments).
- [ ] Adapter unit tests cover charge, refund, webhook parsing, and signature verification.
- [ ] Full test suite green; existing behavior unchanged.

## Blocked by
- Blocked by #N+1
```

**CHILD ISSUE 03:**

```
## Parent
#<parent>

## What to build
Migrate `checkout/views.py` so it depends on `PaymentPort` (with `StripeAdapter` injected) instead of importing Stripe directly. End-to-end checkout still works for the customer.

## Acceptance criteria
- [ ] `checkout/views.py` no longer imports anything from `payments/stripe_client.py`.
- [ ] DI wires `StripeAdapter` as the `PaymentPort` implementation.
- [ ] Characterization test from #N+1 still passes.
- [ ] Manual smoke test of a sandbox charge in dev passes.

## Blocked by
- Blocked by #N+2
```

**CHILD ISSUE 04:**

```
## Parent
#<parent>

## What to build
Move the Stripe webhook handler to publish a `payment_status` event via `PaymentPort`. Migrate `orders/state.py` from reading Stripe internals to subscribing to that event.

## Acceptance criteria
- [ ] Webhook handler calls `port.handle_webhook()`; on settlement, a `payment_status` event is published.
- [ ] `orders/state.py` subscribes to `payment_status` and updates `orders.status` from the event payload.
- [ ] `grep -r "stripe_client" orders/` returns nothing.
- [ ] Characterization test from #N+1 (webhook → order-status) still passes.

## Blocked by
- Blocked by #N+3
```

**CHILD ISSUE 05:**

```
## Parent
#<parent>

## What to build
Delete the now-dead direct Stripe paths in `payments/stripe_client.py` (only adapter-delegated methods remain) and add an ADR documenting the `PaymentPort` decision.

## Acceptance criteria
- [ ] `vulture payments/` reports no new dead code introduced by this PR (and previously-dead methods are removed).
- [ ] `docs/adr/NNNN-payment-port.md` exists and is linked from the ADR index.
- [ ] Full suite green.

## Blocked by
- Blocked by #N+4
```

**Filing mode:** dry-run — `github_repo` was not provided. Paste the parent issue body first, then file the child issues in numeric order (01 → 05). The "Blocked by" lines reference issue numbers that will be available because the parent and #N+1 are filed before #N+2, and so on. Do not modify or close the parent issue at any point.

### 10. QUALITY CHECK
- Problem Statement is in the developer's own words, recognizable to them ✅
- At least 2 alternatives surfaced with one-line trade-offs ✅
- Code was actually read; "Verified against code" cites specific files and findings ✅
- Scope explicitly names in-scope, out-of-scope, and not-changing ✅
- Every commit names one verb, what stays green, and how to verify ✅
- Parallel-change pattern used for any interface migration (commits 03 → 05/06/07 → 08) ✅
- Characterization tests are commits 1–2, before any structural change ✅
- Decision Document references modules and interfaces only — no file paths, no line numbers ✅ *(file paths in commit verifications are intentional and operational, not part of the decision doc itself)*
- Issues are vertical slices, each demoable end-to-end alone ✅
- Issues labeled HITL/AFK; default to AFK unless judgment genuinely required ✅
- Issues are listed in dependency order so real numbers are available downstream ✅
- Parent issue body present in full; child issue bodies present in full ✅
- Filing mode stated; no `gh` call made because user did not opt in ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the structural pass | Step 6 forbids shipping an outline — every one of the 10 sections must be fully written, including the full parent + child issue bodies |
| Plan could have been written without reading the code | Step 2 (verify) was skipped or skimmed | "Verified against code" must cite specific files, behaviors, and contradictions; if it is empty or generic, redo Step 2 |
| Commits are too large ("rename helpers and split module") | Multiple verbs in one commit | One verb per commit; split until each commit leaves the program working and is verifiable by one command |
| Renames done in a single commit | Skipped parallel-change pattern | Use three commits: introduce new path → migrate callers → delete old path |
| File paths or line numbers in Decision Document | Coupling the decision to the layout the refactor is about to change | Describe modules, interfaces, invariants — never paths or line numbers |
| Horizontal layer slices ("API change issue", "UI change issue") | Layer-thinking instead of slice-thinking | Each issue must touch all relevant layers end-to-end; if it can't be demoed alone, it's wrong |
| Issues created before user approval of breakdown | Skipped the quiz / acted on `file_as_issues` too eagerly | Default to `dry-run`; only call `gh` when user explicitly opts in *and* approves the slice list |
| Wrong issue order (blocked filed before blockers) | Did not respect dependency order | File in dependency order so real issue numbers exist for "Blocked by" references |
| Parent issue closed or modified by the skill | Scope creep into parent | Never modify or close the parent — only add child issues that reference it |
| HITL applied to issues that could be AFK | Over-caution | Default AFK; mark HITL only when a human judgment call is genuinely required during the work |
| Plan lands but immediately needs a re-plan | Skipped Step 3 (alternatives) — first instinct went straight to commits | Always surface 2–3 alternatives with trade-offs before narrowing scope |
| Refactor breaks behavior nobody noticed | No characterization tests before structural change | Characterization tests are the first commits in the plan whenever existing coverage is thin |
| Testing Decisions section is one line ("write more tests") | Treated tests as afterthought | Name current coverage, the specific tests being added, what makes a good test in this area, and prior art in the codebase |

---

## Quality check

- All 10 output sections are present and fully written (no `[would go here]` placeholders).
- Problem Statement and Solution are in the developer's voice — they would recognize and defend them in review.
- "Verified against code" cites at least one specific file, behavior, or contradiction found by reading the repo.
- Scope explicitly names in-scope, out-of-scope, and not-changing — three lists.
- Every commit names: one verb · what stays green · how to verify (an exact command or check).
- Every interface rename / migration uses the parallel-change pattern (introduce → migrate → delete), not one big commit.
- Characterization tests precede any structural change whenever current coverage in the affected area is thin.
- Decision Document contains zero file paths and zero line numbers.
- Every issue is a vertical slice that ships end-to-end value alone (no layer-only slices).
- Every issue is labeled HITL or AFK; defaults to AFK.
- Issues are listed in dependency order; "Blocked by" references reflect filing order.
- Parent and child issue bodies are present in full markdown, paste-ready.
- Filing mode is stated; `gh` is only invoked when the user explicitly opted in.

---

## Integration

**Standalone** — produces a complete refactor package alone. Optionally:
- Fed by: `tech-debt` (when a debt audit surfaces a target for a planned refactor) · `architecture` (when an ADR has decided the new shape but not the migration path) · `code-review-local` (when a review surfaces a structural smell big enough to warrant its own plan).
- Feeds into: `spec-driven-dev` (Phase 0 reference — the commit plan is the implementation order) · `deploy-checklist` (when a commit lands a feature flag or migration step) · `gh issue create` (downstream filing of the child issues when the user opts in).

---
