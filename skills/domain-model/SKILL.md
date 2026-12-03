---
name: domain-model
description: "Turns a domain description into a full DDD package: ubiquitous language, bounded context, aggregates, invariants, and ADR candidates."
---

# domain-model

Turn a domain description into a **complete, written domain model package**: a ubiquitous language glossary, named bounded context, aggregate boundaries with invariants, entities and value objects with their fields and methods, domain events, and a small set of ADR candidates for the genuinely hard trade-offs. Standalone — does not require a grilling interview to produce a full package.

> **Tier B — claude-sonnet.** Design construction. No financial reasoning, no security audit.

**The job this skill exists to do well:** most domain models are thin because they stop at "entities and relationships" — they list nouns and never write down the invariants that make those nouns *mean something*. A domain model without invariants is a class diagram. This skill is opinionated about depth: every aggregate carries its invariants, every entity carries its identity rule and lifecycle, every value object carries its equality rule, every rule references the ubiquitous-language term it constrains. If the output could have been written without knowing the specific domain, it failed.

---

## When to use / when not to

**Use it** whenever a developer is about to design a feature, service, or module and needs to pin down the *language* and *rules* of the domain before writing code — including casual phrasings ("what are the entities", "model this", "build a CONTEXT.md", "stress-test my plan against the domain"). Also use it when a CONTEXT.md exists but feels fuzzy: a fresh model exposes the gaps.

**Don't use it** for: choosing between technologies or frameworks (→ `architecture` ADR skill), splitting an existing monolith into services (→ `system-design`), writing application-layer code or API contracts (→ `spec-driven-dev`), or pure database schema work (→ a schema-design skill). The domain model is upstream of all of those.

---

## Workflow

**Step 1 — Lock the brief.** Collect: domain, any existing CONTEXT.md, prior ADRs, concrete user scenarios, style. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on missing scenarios — invent 3–5 representative scenarios from the domain description and note them as assumptions.

**Step 2 — Name the bounded context.** Before listing entities, pick the *one* business capability this model owns. State what is inside and what is outside. The bounded context is the spine — everything else hangs off it.

**Step 3 — Pin the ubiquitous language.** Glossary first, model second. Write 8–20 terms the domain expert would actually use, each with a one-line definition and a note where the term is fuzzy in common usage (e.g. "Customer ≠ User"). Resolve all conflicts here, not later.

**Step 4 — Draw aggregates with invariants.** Group entities and value objects into aggregates around the *invariants that must hold inside a single transaction*. Each aggregate gets a root, a boundary statement, and an explicit invariant list. This is where most models fail — list the rules.

**Step 5 — Fill in entities and value objects.** Each entity: identity rule, fields, lifecycle states. Each value object: fields, equality rule, validity rule. No anaemic "just data" objects — give every type at least one behavior method.

**Step 6 — List domain events.** Every state transition worth telling another part of the system about gets a past-tense event name with its payload.

**Step 7 — Surface ADR candidates.** Only call out trade-offs that meet the three-test (hard to reverse · surprising without context · real trade-off). Skip the obvious.

**Step 8 — Quality check.** Run the checklist below. If any line fails, fix before delivery — never ship a model that fails its own checklist.

---

## Domain-model craft

### Bounded context — the most important line in the document

A bounded context is *the scope within which a single term means exactly one thing*. The biggest source of pain in a codebase is a `Customer` in one module being subtly different from `Customer` in another — same word, different rules, silent collisions.

State the context as: **"Inside this context, X means exactly Y, and the model is responsible for Z."** Then a one-sentence "outside" — what neighbouring contexts exist and what they own — even if you don't model them in detail. This protects future readers from importing the wrong meaning.

A model with no named bounded context is a class diagram, not a domain model.

### Ubiquitous language — glossary discipline

A glossary is not a list of class names. The test for inclusion is: *would the domain expert (not the engineer) use this word and care about its definition?*

- **Include**: business nouns and verbs the expert uses daily — `Subscription`, `Roast`, `Skip`, `Pause`, `Bag`, `BillingCycle`.
- **Exclude**: implementation words — `Repository`, `Controller`, `DTO`, `EventBus`, `Mapper`. They have no domain meaning.
- **Flag fuzzy words explicitly**. If "account" might mean Customer or Billing-Account, write both, then pick one and retire the ambiguous word in code.
- **One definition per term.** If you find yourself writing "depending on context" inside the glossary, you have two terms wearing one name — split them now (`SubscriberCustomer` vs `BillingAccount`), not in a refactor in six months.

### Aggregates — the unit of consistency

An aggregate is *the boundary inside which invariants must hold transactionally*. This is the single most under-used idea in domain modelling, and the single biggest reason real systems become inconsistent.

Three rules:
1. **One aggregate root per aggregate.** External code only touches the root; the root is the gatekeeper for invariants.
2. **Cross-aggregate references are by ID only**, never by object reference. This forces consistency *boundaries* to match transaction boundaries.
3. **An invariant that spans two aggregates is either wrong or eventually-consistent** — it cannot be enforced atomically. Mark it explicitly and write the reconciliation rule.

For each aggregate, write out the invariants in plain English using glossary terms. Examples for a coffee-subscription domain:
- *"A Subscription cannot be Paused and Skipped for the same BillingCycle."*
- *"A Subscription's next BillingCycle date is exactly 7 days after the last shipped Bag, never earlier."*
- *"A Skip can only be requested at least 48 hours before the BillingCycle starts."*

Invariants written like this are testable, reviewable, and translate directly into guard clauses in code. Invariants written as "the system should be consistent" are folklore.

### Entities vs value objects — the equality rule

The distinguishing test is **equality**:
- An **entity** has an identity that persists across state changes. Two Subscriptions with the same fields are still different subscriptions if they have different IDs.
- A **value object** is equal-by-value. Two `Money(5.00, USD)` are interchangeable. Value objects are immutable; mutation means replacement.

For each entity write: identity rule (what generates the ID, is it natural or surrogate), the field list, and the lifecycle states with allowed transitions. The lifecycle is a small state machine — draw it as a list of `state -> state` arrows.

For each value object write: fields, equality rule (usually structural, sometimes normalised — `Email.lowercase` for equality), and validity rule (what makes the value legal at construction time).

Every type — entity or value object — gets **at least one behavior method**. An entity that is only fields is anaemic and pushes its rules into application services where they get duplicated and drift. If you cannot name a behavior, the type might not deserve to exist.

### Domain events — naming and granularity

Domain events describe state transitions in the past tense, named in the language of the domain: `SubscriptionPaused`, `BagShipped`, `RoastSwapped`. Each event carries the minimum payload needed for downstream consumers — IDs and the changed fields, not the entire aggregate state.

Events live on the aggregate root. The root emits them when invariants pass and state changes. Events are not commands — `PauseSubscription` is a command (intent), `SubscriptionPaused` is an event (fact). The naming difference matters: events are immutable history.

### When (rarely) to escalate to an ADR

An ADR is a *justified* decision, not a documented one. Offer one only when all three are true:
1. **Hard to reverse** — once code ships on this assumption, undoing it costs weeks, not hours.
2. **Surprising** — a thoughtful engineer joining the team next year would expect a different answer.
3. **Real trade-off** — the chosen option lost something the rejected option offered.

In a domain model, the typical ADR candidates are: aggregate boundary disputes ("why is `Bag` not part of `Subscription`?"), eventual-consistency choices ("billing and shipping are separate aggregates because we accept brief inconsistency in exchange for independent failure"), and unusual identity rules ("why are roasts identified by `slug` not `UUID`?"). Resist offering an ADR for anything self-evident.

---

## Output format

Always deliver all 11 sections, in this order. Never deliver an outline in place of the full package.

```
## DOMAIN MODEL — [bounded context name]

### 1. BRIEF
Domain · Bounded context · Style · Assumptions

### 2. UBIQUITOUS LANGUAGE
[term — definition — fuzzy-usage note if any]
(8–20 entries)

### 3. BOUNDED CONTEXT
Inside: [scope statement]
Outside: [neighbouring contexts and what they own]

### 4. AGGREGATES
For each aggregate:
  Root · Boundary · Invariants (numbered, plain English) · Cross-aggregate references (by ID)

### 5. ENTITIES
For each entity:
  Aggregate · Identity rule · Fields · Lifecycle states + transitions · Behaviors

### 6. VALUE OBJECTS
For each VO:
  Fields · Equality rule · Validity rule · Behaviors

### 7. DOMAIN EVENTS
[EventName — emitted by — when — payload]

### 8. INVARIANTS & RULES
Consolidated list, each labelled (transactional / eventually-consistent / cross-context)

### 9. OPEN QUESTIONS
Unresolved language conflicts or modelling gaps the domain expert needs to answer

### 10. ADR CANDIDATES
Only decisions passing the 3-test (hard-to-reverse · surprising · real trade-off)

### 11. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"build a domain model for a coffee subscription service where customers choose a roast, get weekly bags, can pause, swap roasts, or skip a week"* — style: ddd-light, no existing CONTEXT.md, no prior ADRs.

### 1. BRIEF
Domain: weekly coffee subscriptions with pause/skip/swap mechanics · Bounded context: **Subscription Management** · Style: ddd-light · Assumptions: billing is a separate context referenced by ID; shipping logistics are external; customers have already signed up (no acquisition flow in this model).

### 2. UBIQUITOUS LANGUAGE
- **Subscriber** — a customer who holds an active subscription. (Fuzzy note: "customer" is also used loosely in marketing; in this context, only `Subscriber` is used.)
- **Subscription** — the ongoing agreement to receive bags on a weekly cadence; has exactly one Subscriber, one current Roast, and a sequence of BillingCycles.
- **Roast** — a coffee variety the service offers (e.g. "Ethiopia Yirgacheffe — light"). Identified by a stable `slug`. Roasts can be retired but are never deleted.
- **Bag** — one physical unit of coffee shipped against one BillingCycle. 250g default; size is a property of the Subscription.
- **BillingCycle** — a week-long period for which one Bag is owed unless skipped. Has a start date, a charge date (48h before start), and a status.
- **Pause** — Subscriber-initiated suspension of future BillingCycles. Indefinite duration until resumed. No charges, no bags during a Pause.
- **Skip** — Subscriber-initiated cancellation of *one specific upcoming* BillingCycle. The cycle is removed; the cadence continues uninterrupted afterward.
- **Swap** — change the current Roast of an active Subscription, effective from the next not-yet-charged BillingCycle.
- **Resume** — end an active Pause; the next BillingCycle begins 7 days from the Resume date.
- **Cancellation** — Subscriber-initiated end of the Subscription itself. Distinct from Pause (terminal vs reversible).
- **CutoffWindow** — the 48-hour period before a BillingCycle's charge date during which Skip and Swap are no longer permitted for that cycle.

(Excluded from glossary: `Repository`, `Controller`, `Mapper`, `DTO`, `EventBus`. These have no domain meaning.)

### 3. BOUNDED CONTEXT
**Inside:** the lifecycle of a Subscription — creating it, pausing/resuming, skipping individual cycles, swapping the active Roast, generating the schedule of BillingCycles, and emitting events that other contexts react to.

**Outside:**
- *Billing context* — owns charge attempts, payment methods, refunds. Receives `SubscriptionCycleChargeDue` events; sends back `CycleChargeSucceeded` / `CycleChargeFailed`.
- *Catalog context* — owns the master list of Roasts and their availability. Subscription holds a Roast slug, not a Roast object.
- *Shipping context* — owns logistics. Receives `BagDispatchRequested` events.
- *Identity context* — owns Subscriber accounts. Subscription holds a SubscriberId, nothing else about the person.

### 4. AGGREGATES

**Aggregate: Subscription** (root: `Subscription`)
- **Boundary:** the Subscription entity plus its sequence of BillingCycles plus the current ShippingPreferences value object. A pending Swap is also inside the boundary until it takes effect.
- **Invariants:**
  1. *A Subscription has at most one active state: one of `Active`, `Paused`, `Cancelled`.*
  2. *Cancelled is terminal — no transition leaves it.*
  3. *A Skip can only be requested for a BillingCycle whose charge date is more than 48 hours away (outside the CutoffWindow).*
  4. *A Swap takes effect on the first BillingCycle whose charge date is more than 48 hours away.*
  5. *Consecutive BillingCycle start dates are exactly 7 days apart, unless a Pause intervenes; after Resume, the next cycle starts 7 days from the Resume date.*
  6. *A Paused Subscription generates no BillingCycles. Existing un-charged cycles are removed on Pause.*
  7. *Bag size and Roast are constant within a single BillingCycle — once a cycle is charged, neither can change for that cycle.*
- **Cross-aggregate references (by ID only):** `SubscriberId` (Identity context), `RoastSlug` (Catalog context), `PaymentMethodId` (Billing context).

### 5. ENTITIES

**Subscription**
- Aggregate: Subscription (root)
- Identity rule: surrogate `SubscriptionId` (UUID), generated on creation.
- Fields: `id`, `subscriberId`, `currentRoastSlug`, `pendingRoastSlug?`, `bagSize` (value object), `shippingPreferences` (VO), `status` (`Active` | `Paused` | `Cancelled`), `cycles` (ordered list of BillingCycle).
- Lifecycle: `Active -> Paused -> Active`, `Active -> Cancelled`, `Paused -> Cancelled`. (No transition out of `Cancelled`.)
- Behaviors: `pause()`, `resume()`, `skip(cycleId)`, `swap(newRoastSlug)`, `cancel()`, `appendNextCycle()`. Each method enforces the invariants above and emits the matching domain event.

**BillingCycle**
- Aggregate: Subscription (non-root entity).
- Identity rule: surrogate `CycleId` (UUID), unique within a Subscription.
- Fields: `id`, `startsOn` (Date), `chargeOn` (Date — always startsOn − 2 days), `status` (`Scheduled` | `Charged` | `Skipped` | `Shipped` | `Failed`), `roastSlugAtCharge?`, `bagSizeAtCharge?`.
- Lifecycle: `Scheduled -> Charged -> Shipped`, `Scheduled -> Skipped`, `Charged -> Failed`. Once `Charged`, `roastSlugAtCharge` and `bagSizeAtCharge` are frozen.
- Behaviors: `isWithinCutoff(now)` returns whether the cycle is inside its CutoffWindow; `markCharged(roastSlug, bagSize)`, `markSkipped()`, `markShipped()`, `markFailed()`.

### 6. VALUE OBJECTS

**BagSize**
- Fields: `grams` (int).
- Equality: structural — two BagSize with the same `grams` are equal.
- Validity: `grams` ∈ {250, 500, 1000}. Construction with any other value throws.
- Behaviors: `toLabel()` returns "250g" / "500g" / "1kg".

**ShippingPreferences**
- Fields: `addressId` (UUID), `deliveryWindow` (`AM` | `PM` | `Anytime`), `signatureRequired` (bool).
- Equality: structural.
- Validity: addressId must be non-null. deliveryWindow defaults to `Anytime`.
- Behaviors: `withDeliveryWindow(newWindow)` returns a new ShippingPreferences (immutable replacement).

**CutoffWindow**
- Fields: `hoursBeforeCharge` (int, fixed at 48 in this context).
- Equality: structural; effectively a singleton policy value.
- Validity: positive integer.
- Behaviors: `coversNow(chargeDate, now)` returns true when `now` is within `hoursBeforeCharge` of `chargeDate`.

### 7. DOMAIN EVENTS

- **SubscriptionCreated** — emitted by Subscription — when a new Subscription is established — payload: `subscriptionId`, `subscriberId`, `currentRoastSlug`, `bagSize`, `firstCycleStartsOn`.
- **SubscriptionPaused** — emitted by Subscription — when `pause()` succeeds — payload: `subscriptionId`, `pausedAt`, `removedCycleIds`.
- **SubscriptionResumed** — emitted by Subscription — when `resume()` succeeds — payload: `subscriptionId`, `resumedAt`, `nextCycleStartsOn`.
- **CycleSkipped** — emitted by Subscription — when `skip(cycleId)` succeeds outside CutoffWindow — payload: `subscriptionId`, `cycleId`.
- **RoastSwapRequested** — emitted by Subscription — when `swap(newRoastSlug)` is recorded but not yet effective — payload: `subscriptionId`, `pendingRoastSlug`, `effectiveCycleId`.
- **RoastSwapped** — emitted by Subscription — when the pending swap actually applies to a cycle — payload: `subscriptionId`, `fromRoastSlug`, `toRoastSlug`, `effectiveOn`.
- **SubscriptionCycleChargeDue** — emitted by Subscription — at the chargeOn of a Scheduled cycle — payload: `subscriptionId`, `cycleId`, `chargeOn`, `roastSlug`, `bagSize`, `paymentMethodId`. (Consumed by Billing context.)
- **BagDispatchRequested** — emitted by Subscription — when a cycle transitions to `Charged` — payload: `subscriptionId`, `cycleId`, `roastSlug`, `bagSize`, `shippingPreferences`. (Consumed by Shipping context.)
- **SubscriptionCancelled** — emitted by Subscription — when `cancel()` succeeds — payload: `subscriptionId`, `cancelledAt`, `reason?`.

### 8. INVARIANTS & RULES

| # | Rule | Class |
|---|---|---|
| 1 | At most one active state per Subscription | transactional (within aggregate) |
| 2 | Cancelled is terminal | transactional |
| 3 | Skip allowed only outside CutoffWindow (>48h to chargeOn) | transactional |
| 4 | Swap applies to first cycle outside CutoffWindow | transactional |
| 5 | Cycle starts are exactly 7 days apart, modulo Pause/Resume | transactional |
| 6 | Paused Subscription has zero un-charged cycles | transactional |
| 7 | Charged cycle's roast and bag size are immutable | transactional |
| 8 | A `CycleChargeSucceeded` from Billing must arrive within 24h of `SubscriptionCycleChargeDue`, else mark `Failed` | **eventually-consistent** (cross-context with Billing — reconcile by timeout job) |
| 9 | A `BagDispatchRequested` whose Shipping ack does not arrive in 48h is retried once, then surfaces as an operational alert | **eventually-consistent** (cross-context with Shipping) |
| 10 | RoastSlug on a Subscription must exist in Catalog at swap time; stale slugs at later cycles do not block shipping | **cross-context** with Catalog — validated at swap, not at charge |

### 9. OPEN QUESTIONS

- *Multi-Subscriber gifting*: can one Subscriber pay for a Subscription shipped to a different Identity? Current model says no — gifting is out of scope. Confirm with domain expert.
- *Retired Roasts*: what happens to an active Subscription whose `currentRoastSlug` is retired by Catalog? Current model lets the cycles continue (slug is a free string); business may want forced swap notification.
- *Partial-week Pause*: the Subscriber asks to pause "just for Tuesday" — is that a Skip or a Pause? Current model says Pause is indefinite, so this is a Skip. Confirm the language with the support team — if customers say "pause for one week," the UI copy should still call that a Skip.
- *Cycle numbering*: should BillingCycles carry a human-visible sequence number ("week 14")? Not modelled yet.

### 10. ADR CANDIDATES

- **ADR — Subscription owns its BillingCycles as a non-root entity rather than a separate aggregate.**
  - Hard to reverse: yes, the consistency boundary is wired into transactions everywhere.
  - Surprising: yes — a naive read says "cycles look like their own aggregate, one per week."
  - Real trade-off: keeping them inside Subscription lets invariants 5 and 6 hold transactionally. The cost is that mutating a single cycle re-loads the whole Subscription. Accepted because cycle counts per Subscription are small (<200 in any realistic horizon).

- **ADR — Billing is a separate context and we accept up to 24 hours of eventual consistency on charge outcomes.**
  - Hard to reverse: yes, the integration pattern between contexts depends on it.
  - Surprising: yes — a finance stakeholder may expect charges to be atomic with subscription state.
  - Real trade-off: separating the contexts lets Billing fail independently without blocking pause/skip/swap operations. The cost is invariant 8 is eventually-consistent and requires the 24h reconciliation job.

(Not offered as ADRs: choice of UUIDs over auto-increment IDs — self-evident; week length of 7 days — domain fact, not a trade-off; CutoffWindow of 48h — a tunable parameter, not architectural.)

### 11. QUALITY CHECK
- Bounded context named, with explicit inside/outside ✅
- Glossary has 8–20 terms, all in domain language ✅
- No implementation words (Repository, Controller, DTO) in glossary ✅
- Every aggregate has an explicit invariants list ✅
- Every cross-aggregate reference is by ID only ✅
- Every entity has identity rule + lifecycle + at least one behavior ✅
- Every value object has equality rule + validity rule ✅
- Every domain event is past-tense and lists a payload ✅
- Cross-context invariants are explicitly labelled eventually-consistent ✅
- ADR candidates pass the 3-test (hard-to-reverse + surprising + real trade-off) ✅
- Open questions are listed, not hidden as assumptions ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the glossary or the aggregate list | Step 8 forbids shipping an outline — produce all 11 sections fully written |
| Could have been written without the specific domain | Generic filler instead of domain-specific terms and rules | Every aggregate's invariants must use glossary terms; if the rules read as boilerplate, rewrite using the domain's actual verbs |
| Glossary full of implementation words | Mixing layers | Strip `Repository`, `Service`, `DTO`, `Mapper` — keep only words a domain expert would say |
| Aggregates with no invariants | Treated aggregates as class clusters, not consistency boundaries | Every aggregate must list at least 2 invariants in plain English using glossary terms |
| Anaemic entities (fields only, no behaviors) | Pushed rules into application services | Every entity gets at least one behavior method that enforces an invariant |
| Cross-aggregate references by object | Importing whole aggregates into each other | References by ID only; if the rule spans aggregates, mark it eventually-consistent and write the reconciliation |
| ADR inflation | Documenting every decision as an ADR | Apply the 3-test (hard-to-reverse + surprising + real trade-off) before offering each one |
| Fuzzy terms left unresolved | Skipping the glossary discipline | If "depending on context" appears in a definition, split it into two terms now |
| One-question-at-a-time interview replaces the package | Old grilling-session habit from v1 | This is an output skill: deliver the full model first, then list Open Questions for the expert to answer |
| Bounded context not named | Skipped Step 2 | A model without a named context is a class diagram — go back and name it |

---

## Quality check

- All 11 sections present and fully written
- Bounded context named with explicit inside/outside scope
- Glossary has 8–20 terms, every term is domain-language (no implementation words)
- Every aggregate carries a root, a boundary statement, and at least 2 invariants in plain English using glossary terms
- Every cross-aggregate reference is by ID only; any rule spanning aggregates is explicitly labelled eventually-consistent
- Every entity has identity rule + lifecycle states + at least one behavior method
- Every value object has equality rule + validity rule
- Every domain event is past-tense and lists its emitter and payload
- ADR candidates each pass the 3-test (hard-to-reverse + surprising + real trade-off); self-evident choices are not promoted
- Open questions list anything the domain expert still needs to confirm — assumptions are surfaced, not hidden

---

## Integration

**Standalone** — produces a complete domain model package alone. Optionally:
- Fed by: `spec-driven-dev` (a feature spec describing the desired behavior) or an existing `CONTEXT.md` / `CONTEXT-MAP.md` if the repo already has multiple contexts.
- Feeds into: `system-design` (aggregate boundaries inform service boundaries), `architecture` ADR skill (promote ADR Candidates section into committed ADRs), `code-review-pr` (review code against the invariants list), `ubiquitous-language` formalization workflows (the Glossary section becomes the seed of `UBIQUITOUS-LANGUAGE.md`).
- Writes (when run in a real repo): a fresh `CONTEXT.md` from sections 2–3, an `INVARIANTS.md` from section 8, and optional ADR stubs from section 10 — only on user confirmation.
