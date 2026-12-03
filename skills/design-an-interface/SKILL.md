---
name: design-an-interface
description: "Generates three candidate interface designs with contracts, comparison, recommendation, and a stress-test interview."
---

# design-an-interface

> **Runtime-agnostic** — output is a portable interface-design package (a spec, `api: none required`), usable with any LLM including a local model (Ollama/LM-Studio); no hosted dependency.

Turn a fuzzy "we need a module for X" into a **complete interface design package**: three radically different candidate designs (full signatures, usage examples, contracts, error modes, naming rationale), a prose comparison, a recommendation, and a stress-test interview. Based on "Design It Twice" from *A Philosophy of Software Design* — extended with explicit contracts, error modes, and naming, because those are where interfaces actually rot.

> **Tier B — claude-sonnet.** Design construction with trade-off reasoning. Not Tier A — no financial or security correctness on the line; if the module *is* security-critical, pair with `owasp-security-checklist` after the recommendation.

**The job this skill exists to do well:** most interface design output is thin because it shows one shape, names the methods, and stops — leaving contracts implicit, error modes invented at call sites, and naming chosen by whoever typed first. This skill is opinionated about *depth*: every candidate design carries its full type signatures, a real usage example, an explicit pre/post-condition contract, a named set of error modes, and a one-line naming rationale per identifier. If the output could have been written without knowing the specific module intent, the skill failed.

---

## When to use / when not to

**Use it** whenever the user is about to write a new module, library, service, or public function and the *shape* is not yet committed — including casual phrasings ("how should this look", "what's the API", "give me a few ways to design this", "grill me on this"). Always use it before writing more than ~50 lines against an un-shaped surface.

**Don't use it** for:
- Implementing a chosen design → `spec-driven-dev`, `tdd-protocol`
- Reviewing an existing interface → `code-review-pr`
- Distributed system topology and service boundaries → `system-design` (engineering skill)
- Architecture-decision records (Kafka vs SQS class choices) → `architecture` ADR skill
- UI/UX surfaces (buttons, screens) → `design-system`, `ux-copy`

---

## Workflow

**Step 1 — Lock the brief.** Collect: module intent, callers, language, constraints, primary use case. If the *primary use case* is missing it must be asked — designing without knowing the common call path produces uniformly mediocre shapes. Everything else can be inferred and noted; never stall on `language` — default to typed pseudocode and say so.

**Step 2 — Set the three constraint axes.** Before spawning the designs, pick three *different* constraints so the candidates cannot collapse into the same shape. The default trio:
- **A — Minimize surface.** 1–3 methods max. Force a deep interface.
- **B — Maximize flexibility.** Support adjacent use cases without breakage. Force a configuration-driven shape.
- **C — Optimize for the primary use case.** Make the common call a one-liner. Force a specialized shape.

Swap C for "Take inspiration from `<named paradigm>`" (actor model, functional pipeline, builder, type-state, etc.) when the user names a precedent.

**Step 3 — Produce each design in full.** For each constraint, produce the full design block defined in *Craft* below — signatures, usage, hidden/exposed, contract, error modes, naming, trade-offs. No outlines. No "// implementation here".

**Step 4 — Compare in prose.** Discuss the three on interface simplicity, depth, generality, common-case ergonomics, and contract/error surface area. Prose only — no comparison tables (tables flatten the trade-offs that matter).

**Step 5 — Recommend, then stress-test.** State a recommendation with reasoning, then run the *Stress test* interview: one question at a time, each with a recommended answer, walking every branch of the decision tree until the surface is committed.

**Step 6 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a design package that fails its own checklist.

---

## Design craft (the WHY)

### Depth over breadth

A *deep* interface hides a lot behind a small surface — a shallow interface exposes its mechanism. `read(buffer)` is deeper than `openHandle / lockMutex / fillBuffer / releaseMutex / closeHandle`. The deepest design that still serves the use cases wins. Measure depth as: (lines of complexity hidden) ÷ (methods × parameters exposed). Don't compute it; *feel* it after you write the usage example — if the caller code looks like it's doing the work the module should do, the interface is too shallow.

### Contracts are part of the interface

A method signature without a contract is a half-design. For every exposed operation, state:

- **Pre-conditions** — what the caller guarantees on entry (e.g. *"`token` is non-empty; caller holds no lock on the same `bucket_id`"*).
- **Post-conditions** — what the module guarantees on return (e.g. *"on `OK`, exactly one unit was deducted; on `LIMITED`, no state changed"*).
- **Invariants** — properties that hold across calls (e.g. *"the bucket never goes negative"*, *"order of `commit()` calls is the order of effects"*).

Write contracts in the same English the team speaks. Implicit contracts are the #1 cause of "wait, I thought it did X" bugs six months later.

### Error modes are designed, not discovered

Every interface has an error vocabulary. Either you name it now, or every call site invents its own. Name **all** error modes up front, and for each one say:

| For each error | What to state |
|---|---|
| **Name** | A single identifier (`RateLimited`, `BucketNotFound`, `TransientUpstreamError`) — not a string |
| **When it fires** | The exact condition (one sentence) |
| **What the caller can do** | Retry / back off / abort / fall through — must be one of these, not "handle appropriately" |
| **Is it part of the contract or a bug?** | Contract errors are expected and tested; bugs are exceptions that escape |

Two anti-shapes to avoid: a single generic `Error` (caller cannot branch), and an unbounded set ("any error from below propagates") — the surface includes those errors whether you say so or not.

### Naming carries the model

Names are how callers learn what the module is. Three rules:

- **Match the caller's verb.** If callers say "take" a token, the method is `take`, not `acquire` or `decrement`. The right name is the one already in the team's hallway vocabulary.
- **Symmetry where there is symmetry.** `open`/`close`, `acquire`/`release`, `subscribe`/`unsubscribe`. Asymmetric pairs (`start` / `terminate`) signal an actual asymmetry — use them deliberately, not by accident.
- **One-line rationale per identifier.** When presenting the design, every name (method, type, key error) gets a single line on *why this name*. The skill that skips naming rationale is the skill whose interface ships with `doStuff()`.

### One shape per constraint, no drift

The three designs must not converge. If two come out structurally similar, the constraints are wrong — re-pick. A common drift: A and C both end up with a single `do(request)` method because both pursued simplicity. Fix: force A to be *operations on the module* (verbs) and C to be *operations on the use case object* (a returned handle/builder).

### Don't implement

This skill ends at the *shape*. No bodies, no algorithms, no SQL. The moment you write `if cache.get(...)` you have foreclosed designs that don't use a cache. Implementation is `spec-driven-dev` / `tdd-protocol`.

---

## Output format

Always deliver all six sections, in this order. Never deliver an outline in place of the full package.

```
## INTERFACE DESIGN — [module name]

### 1. BRIEF
Intent · Callers · Language · Constraints · Primary use case · Three constraint axes chosen

### 2. THREE DESIGNS
For each of A, B, C:
  Design [letter] — [one-line shape summary]
  Constraint applied: [...]
  Signatures: [full typed signatures or pseudocode]
  Usage example: [a real caller, ~5-15 lines, against the primary use case]
  Hidden vs exposed: [what the caller sees / never sees]
  Contract: [pre / post / invariants per operation]
  Error modes: [named — when — caller action — contract vs bug]
  Naming rationale: [one line per non-obvious identifier]
  Trade-offs: [what this shape buys, what it gives up]

### 3. COMPARISON
Prose only. Interface simplicity · depth · generality · common-case ergonomics · contract/error surface area · failure modes. No tables.

### 4. RECOMMENDATION
Pick one (or a stated hybrid). Reasoning grounded in the primary use case and constraints.

### 5. STRESS TEST
One question at a time, each with a recommended answer, walking the decision tree until the surface is committed. Mark each branch [RESOLVED] when the user agrees or the codebase answers it.

### 6. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"design an interface for a rate limiter that protects an outbound API client"* — callers: a small Go service that fans out to a third-party API capped at 50 req/s per API key; language: Go; constraints: must work across goroutines, must not allocate per-call on the hot path; primary use case: *before each outbound call, decide whether to send now, wait, or drop*.

### 1. BRIEF
- **Intent:** protect outbound calls to a third-party API capped at 50 req/s per API key.
- **Callers:** Go service, many goroutines, all funneling through one outbound client per key.
- **Language:** Go (idiomatic, no generics required).
- **Constraints:** goroutine-safe; zero allocation on the hot path; cap is per-key, not global.
- **Primary use case:** at each outbound call, decide: send now / wait until allowed / drop.
- **Constraint axes:** A — minimize surface (1–3 methods). B — maximize flexibility (pluggable policy). C — optimize the common case (one-liner before send).

### 2. THREE DESIGNS

---

**Design A — minimize surface.** One method, two outcomes.

*Constraint:* the smallest surface that still serves all three caller intents (send / wait / drop).

*Signatures (Go):*
```go
type Limiter interface {
    // Take blocks up to maxWait for permission to perform one unit of work
    // against key. Returns nil on permission granted, ErrLimited if no
    // permission could be granted within maxWait, ctx.Err() on cancellation.
    Take(ctx context.Context, key string, maxWait time.Duration) error
}
```

*Usage example:*
```go
if err := limiter.Take(ctx, apiKey, 200*time.Millisecond); err != nil {
    if errors.Is(err, ratelimit.ErrLimited) {
        metrics.Drop(apiKey); return
    }
    return err // ctx canceled
}
resp, err := httpClient.Do(req)
```

*Hidden vs exposed:* exposed — one verb and one error. Hidden — bucket algorithm, refill cadence, per-key bucket allocation, the wait/poll mechanism, clock source.

*Contract:*
- **Pre:** `key` is non-empty; `maxWait >= 0`; `ctx` is non-nil.
- **Post (nil):** exactly one unit has been deducted from `key`'s bucket; the caller may perform one unit of outbound work and *must* do so or the unit is lost.
- **Post (ErrLimited):** no state changed for `key`; caller may retry after at least the bucket's refill interval.
- **Invariant:** across any window of length `w >= 1s`, the count of successful `Take(key, …)` returns ≤ configured cap × `w`.

*Error modes:*
- `ErrLimited` — fired when no permission can be granted within `maxWait`. Caller action: drop or back off. Contract error.
- `ctx.Err()` — fired on cancellation/deadline. Caller action: abort. Contract error.
- *(any other error)* — bug; escapes as `error` and must be reported.

*Naming rationale:* `Take` because callers say *"take a token"* in standby; `ErrLimited` because the failure is *the limiter saying no*, not the network. The `maxWait` parameter is explicit so the call site states its own latency budget rather than the limiter guessing.

*Trade-offs:* deepest shape — caller doesn't see buckets or refill. Costs: the same call has to express *"try now without waiting"* (pass `0`) and *"wait up to X"* (pass `X`); two intents share one knob. If the caller wants to *peek* without consuming, this interface can't.

---

**Design B — maximize flexibility.** Pluggable policy, configuration-driven.

*Constraint:* support adjacent use cases (global limits, weighted units, burst control) without changing the call signature.

*Signatures (Go):*
```go
type Reservation struct {
    OK       bool
    Delay    time.Duration   // suggested wait if !OK
    Commit   func()          // call once the work was actually performed
    Cancel   func()          // call if the work was abandoned (refunds the unit)
}

type Policy interface {
    Reserve(key string, cost int, now time.Time) Reservation
}

type Limiter struct { /* unexported */ }

func New(p Policy) *Limiter
func (l *Limiter) Reserve(key string, cost int) Reservation
```

*Usage example:*
```go
r := limiter.Reserve(apiKey, 1)
if !r.OK {
    time.Sleep(r.Delay) // or: return ErrLimited, depending on policy
    r = limiter.Reserve(apiKey, 1)
    if !r.OK { return ratelimit.ErrLimited }
}
resp, err := httpClient.Do(req)
if err != nil { r.Cancel() } else { r.Commit() }
```

*Hidden vs exposed:* exposed — `Policy` (swappable: token-bucket, leaky-bucket, sliding-window), `cost` for weighted operations, `Commit`/`Cancel` for two-phase reservations. Hidden — the storage layer for per-key state, the clock.

*Contract:*
- **Pre:** `cost >= 1`; `key` non-empty; for every `Reservation{OK:true}` the caller calls exactly one of `Commit` or `Cancel` within `Policy.MaxHoldTime` (policy-defined, default 5s).
- **Post (OK:true, before Commit/Cancel):** `cost` units are *held*. Other reservations see them as consumed.
- **Post (OK:true, Commit):** the hold becomes a deduction; permanent.
- **Post (OK:true, Cancel):** the hold is released; the state is as if the reservation never happened.
- **Post (OK:false):** `Delay` is a non-binding hint; no state changed.
- **Invariant:** at no time does *held + committed* exceed the policy's window cap.

*Error modes:*
- `Reservation{OK:false}` — not an error type; a normal control-flow outcome. Caller action: wait `Delay` and retry, or treat as `ErrLimited`.
- `ErrPolicyUnconfigured` — fired by `New` if the policy is nil. Caller action: fix construction. Contract error (programmer bug surfaced early).
- *Leaked reservation (never committed/cancelled)* — automatically cancelled after `Policy.MaxHoldTime`. The limiter logs a warning. Contract: tolerated but discouraged.

*Naming rationale:* `Reserve` because the operation is two-phase by design (matches a database verb the team already knows). `Commit`/`Cancel` mirror transaction semantics so the lifecycle is obvious. `cost` (not `weight`) because callers will say *"this call costs N"*.

*Trade-offs:* widest applicability; weighted units and policy swap come free. Costs: every call site now has three things to remember (Reserve, then Commit *or* Cancel); leaked reservations are a new failure mode; the hot path allocates a struct with two function fields. Not viable under the no-allocation constraint as written — would need a pooled `Reservation`.

---

**Design C — optimize the common case.** A one-liner before send.

*Constraint:* the *send / wait / drop* decision becomes one line at the call site.

*Signatures (Go):*
```go
type Limiter struct { /* unexported */ }

func New(perSec int) *Limiter

// Allow returns true immediately if a unit is available; false otherwise.
// Does not block, does not allocate. Safe for many goroutines per key.
func (l *Limiter) Allow(key string) bool

// Wait blocks until a unit is available or ctx is done. Returns ctx.Err()
// on cancel/deadline; nil on success.
func (l *Limiter) Wait(ctx context.Context, key string) error
```

*Usage example:*
```go
if !limiter.Allow(apiKey) {
    metrics.Drop(apiKey); return
}
resp, err := httpClient.Do(req)
```

…and for the patient path:
```go
if err := limiter.Wait(ctx, apiKey); err != nil { return err }
resp, err := httpClient.Do(req)
```

*Hidden vs exposed:* exposed — two verbs that match the two caller intents 1:1. Hidden — the bucket, the refill loop, the per-key map and its locking.

*Contract:*
- **Pre:** `key` non-empty.
- **Post (`Allow` true):** one unit deducted; caller may perform one unit of work or the unit is wasted.
- **Post (`Allow` false):** no state changed.
- **Post (`Wait` nil):** one unit deducted; caller may perform one unit of work.
- **Post (`Wait` err):** no state changed; `err` is `ctx.Err()`.
- **Invariant:** identical to Design A.

*Error modes:*
- `Allow` does not return errors — `false` is the contract-level outcome.
- `Wait` returns `ctx.Err()` on cancel/deadline. Caller action: abort. Contract error.
- *No other error modes.* If construction fails, `New` panics on negative/zero `perSec` — programmer bug, fail fast.

*Naming rationale:* `Allow` is the name the Go community already uses (`x/time/rate.Limiter.Allow`) — matching prior art lowers learning cost. `Wait` is the symmetric pair: the patient version. No `Take` because the dual `Allow`/`Wait` covers send-now vs wait, and `Take` would overlap.

*Trade-offs:* shallowest call sites — one line, no allocation, no two-phase lifecycle. Costs: two methods instead of one (slightly larger surface than A); no weighted units; no policy swap (token bucket is baked in). Cannot peek-without-consume; cannot refund.

---

### 3. COMPARISON

The three designs differ on a single axis that matters more than method count: **what the caller has to know at the call site**.

Design A asks the caller to combine *send now* and *wait up to X* into one parameter. That is elegant on paper, but in practice it means every call site decides what `maxWait` means — and those decisions drift. The deepest design isn't always the easiest to use correctly; A is deep but slightly *ambiguous* at the call site, which is the bug pattern Hyrum's law warns about.

Design B is the most general. The `Policy` seam lets the team change the algorithm without touching call sites, and `cost` opens the door to weighted operations the spec doesn't ask for yet. But the price is real: every call now has a two-phase lifecycle the caller must remember, and the `Reservation` struct allocates — which violates a stated constraint. B is a better answer to a *different* problem (when policy swap matters more than hot-path cost). It would be the right design for a multi-tenant gateway; it is over-built for one outbound client.

Design C is what most Go services actually write. `Allow` and `Wait` are the names the team will reach for without being trained; there's no allocation, no two-phase commit, and the two methods cleanly split the two caller intents. The downside is loss of generality — if the team later needs weighted units, C has to grow. But growing C into B is straightforward; growing B *down* into C is not.

On error surface area: A and C are clean (one or two clearly-named error modes). B has the most surface and the most ways to misuse — leaked reservations are a brand-new bug class. On contract complexity, B's invariants are noticeably harder to reason about than A's or C's.

### 4. RECOMMENDATION

**Take Design C, with one element borrowed from A: a `TakeWithin(ctx, key, maxWait) error` method added later if (and only if) a caller actually needs *"send within X ms or drop"* semantics.**

Reasoning: the stated primary use case is exactly the shape C optimizes — one-line decision at the call site, no allocation, goroutine-safe. The community-standard names (`Allow`, `Wait`) lower the cost of every future contributor learning the module. Design B's flexibility is real but unbought — the constraints rule out its allocation profile, and there is no second policy on the roadmap. Design A's `Take(maxWait)` is genuinely useful for *bounded patience*, but adding it as a third method to C is cheap; designing the whole module around it is not.

### 5. STRESS TEST

*One question at a time, each with a recommended answer. The user answers; I mark `[RESOLVED]` and move down the tree.*

**Q1.** Will any caller need to wait *bounded* — i.e. "send within 200ms or drop"? *Recommended answer: not yet — drop-or-wait-indefinitely covers both current code paths.* If yes → add `TakeWithin` now. If no → defer.

**Q2.** Is the per-key cap ever going to differ between keys, or is `perSec` global to the limiter? *Recommended: per-key in the future; build `New(defaultPerSec int)` and add `SetKeyLimit(key, perSec)` only when the second tier ships.* Codebase check: search for any existing per-key configuration — if it exists, mirror that shape.

**Q3.** What happens on process restart — does the bucket persist or reset? *Recommended: reset. Persistence implies a store, which would change the whole design.* If the cap must survive restart, this becomes a different module (a shared limiter), and we redesign.

**Q4.** Should `Wait` honor `context.WithDeadline` for the *outbound call* or only for *waiting for a slot*? *Recommended: only for waiting for a slot — the outbound call's deadline is the caller's separate concern.* Document this in the `Wait` contract.

**Q5.** Is `Allow` allowed to spin under contention, or must it be lock-free? *Recommended: a single sync.Mutex per key is fine at 50 req/s; lock-free is unjustified complexity.* Codebase check: look at how the existing outbound client handles concurrency and match.

**Q6.** Naming: `Allow`/`Wait` or `TryTake`/`Take`? *Recommended: `Allow`/`Wait` — matches `x/time/rate`, which most Go engineers have already seen.* If the team's house style prefers `Try*`, switch both for symmetry.

**Q7.** Where does the metric for *dropped* calls live — inside the limiter or in the caller? *Recommended: caller. The limiter is a decision module; metrics belong to the policy layer.* Counter-argument: built-in metrics make every caller correct by default. Decide once.

### 6. QUALITY CHECK
- All three designs delivered fully, no outlines — A, B, C each have signatures, usage, hidden/exposed, contract, error modes, naming rationale, trade-offs. ✅
- The three designs are structurally different — A is one verb with a wait knob, B is a two-phase policy-driven reservation, C is a `Allow`/`Wait` pair. ✅
- Every exposed operation has explicit pre/post/invariants. ✅
- Every error mode is named, with caller action and contract-vs-bug classification. ✅
- Every non-obvious identifier has a one-line naming rationale. ✅
- The recommendation cites the stated primary use case and the stated constraints. ✅
- Comparison is prose, not a table. ✅
- The stress test asks one question at a time, each with a recommended answer, with codebase-check branches where relevant. ✅
- No implementation code (no bodies, no algorithms, no SQL). ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Stopped after method names | Step 6 forbids shipping an outline — every design block must carry signatures, usage, contract, error modes, naming rationale, trade-offs |
| All three designs converge on the same shape | Constraint axes too similar | Pick three *axes that pull in different directions* (surface count vs. policy seam vs. hot-path ergonomics); if two converge, re-pick |
| Generic output ("a manager class with init/run/stop") | No reference to the actual module intent or callers | Every signature, contract, and naming line must reference the specific intent fields locked in Step 1 |
| Contracts left implicit | Designer assumed they were "obvious" | Every operation states pre, post, and invariants — implicit contracts are how interfaces rot |
| One generic `Error` for all failures | Error vocabulary skipped | Name every error mode with `when` / `caller action` / `contract or bug` |
| Skipping comparison | Eager to implement | Comparison step is mandatory and prose-only — surface trade-offs before recommending |
| Comparison rendered as a table | Tables flatten the trade-offs that actually matter | Discuss in prose; the differences that matter are not orthogonal columns |
| Implementing during design | Premature concreteness | This skill ends at interface *shape*; no bodies, no algorithms — `spec-driven-dev` / `tdd-protocol` pick up from here |
| Evaluating designs by "how hard to build" | Wrong metric | Evaluate on interface depth, caller experience, and contract clarity — not implementation effort |
| Stress test batches questions | Trying to be efficient | One question at a time, each with a recommended answer; batching defeats the depth-of-thought the interview exists to force |
| Naming chosen by typing speed | Naming rationale skipped | Every non-obvious identifier gets one line on *why this name* — match the caller's verb, preserve symmetric pairs |
| Designs propose hybrid before contrast is surfaced | Premature synthesis | Show all three in full first; only the Recommendation step is allowed to hybridize |

---

## Quality check

- All three designs are fully written — signatures, usage example, hidden vs exposed, contract, error modes, naming rationale, trade-offs.
- Each design solves the *stated* primary use case end-to-end; the usage example uses real values from the brief.
- The three designs are structurally different — not the same shape with renamed methods.
- Every exposed operation carries explicit pre / post / invariants in the same English the team speaks.
- Every error mode is named, with `when` / `caller action` / `contract or bug` stated.
- Every non-obvious identifier has a one-line naming rationale.
- Comparison is in prose and discusses interface simplicity, depth, generality, common-case ergonomics, and contract/error surface area.
- Recommendation references the locked primary use case and constraints; hybrids are explicit, not snuck in.
- Stress test runs one question at a time, each with a recommended answer; codebase-checkable questions are marked as such.
- No implementation appears anywhere — no method bodies, no algorithm sketches, no SQL.

---

## Integration

**Standalone** — produces a complete design package alone. Optionally:
- Fed by `system-design` (when the module sits inside a larger architecture) or `architecture` ADR work (when the module is the *result* of a tech-choice decision).
- Feeds into `spec-driven-dev` (turns the chosen shape into a spec) and `tdd-protocol` (writes the first tests against the chosen contracts).
- For security-critical modules, the recommendation feeds `owasp-security-checklist` before implementation.
- Recommendation + error modes feed `documentation` directly — the contract block becomes the doc block.
