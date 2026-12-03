---
name: improve-codebase-architecture
description: "Produces a code-area map, friction survey, ranked deepening candidates, and anti-pattern audit for targeted refactoring."
---

# improve-codebase-architecture

Turn a code area into a **complete architecture report**: a one-screen map of what's there, a friction survey grounded in the deletion test, a ranked list of *deepening* candidates each with files / problem / proposed seam / leverage estimate / risk, a recommended sequence, an explicit "do not touch" list, and an anti-pattern audit. Standalone — produces the full package even without a domain glossary or call-graph tool.

> **Tier B — claude-sonnet.** Structural reasoning. No financial or security claims.

**The job this skill exists to do well:** most architecture advice is thin because it lists names of patterns ("extract a service", "add a facade") without doing the deletion test, without locating the actual seams, and without estimating leverage. This skill is opinionated about *real architectural levers*: **deep modules** (much behaviour behind a small interface), **dependency direction** (which way the arrows point), **abstraction boundary** (what the caller is forced to know), and **complexity budget** (where complexity is allowed to live). If the report could have been written without knowing the specific code area, it failed.

---

## When to use / when not to

**Use it** whenever someone wants architectural improvement, refactor priorities, a map of an unfamiliar area, testability gains, "zoom out", or a higher-level read on code that has gotten hard to change — even casually ("audit this", "where should I refactor first", "I don't know this area").

**Don't use it** for: a line-by-line code review (→ `code-review-pr` / `code-review-local`), bug hunting (→ `sentinel-debugging-matrix`), a full refactor *implementation* (→ `request-refactor-plan` then TDD), or a new-feature spec (→ `spec-driven-dev`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: area, goal, familiarity, constraints. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing `goal` — default to "infer from friction" and state the inferred goal in the BRIEF line of the report.

**Step 2 — Map (only if unfamiliar).** If familiarity is `passing` or `unfamiliar`, run the *Zoom Out* pass below before anything else. Deliver the map as section 1 of the report. If `fluent`, still deliver the map — it forces shared vocabulary — but it can be short.

**Step 3 — Friction survey.** Walk the area asking the four friction questions (see *Craft*). Apply the deletion test to every suspect module. Record findings as raw observations, not yet as candidates.

**Step 4 — Form candidates.** Group friction observations into 3–7 *deepening candidates*. Each candidate names files, problem (one sentence, plain English), proposed seam (where the interface lives, not the interface itself), leverage estimate (how much behaviour goes behind how small an interface), and risk. Do *not* propose interface signatures yet — that's a follow-on grilling loop, not part of this report.

**Step 5 — Order and bound.** Rank candidates by leverage ÷ risk. Then write an explicit "what not to touch" list — frozen APIs, in-flight migrations, hot paths with no test coverage. A report without this list is incomplete; refactor blast-radius is the most common failure mode.

**Step 6 — Anti-pattern audit + quality check.** Walk the anti-pattern table below against your own draft. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Architecture craft (the real levers)

These four are the levers — not "patterns", not "best practices". Every candidate must move at least one of them in the right direction, or it isn't worth proposing.

### 1. Deep modules — leverage at the interface

**The rule.** A module is *deep* when a small interface hides a lot of behaviour. It is *shallow* when the interface is about as complex as the implementation (a one-line wrapper, a class with one method that mirrors a function call, a "service" that just forwards three arguments).

**Why it matters.** Every line of interface is a line every caller must learn. Deep modules trade learning cost for one-time implementation cost — the right trade, because callers outnumber implementations.

**How to detect shallow.** Read the interface in isolation. Could a competent caller use the module *without* reading the implementation? If no, the interface is leaking — that leak is the depth deficit.

**Good vs. generic.** Good: `Cache.get(key)` hides eviction, serialization, locking, metrics. Generic: `CacheServiceFacadeFactory.create().getInstance().retrieve(key, options, callback)` — same job, five times the surface.

### 2. Dependency direction — which way the arrows point

**The rule.** Volatile things depend on stable things, not the reverse. Policy depends on mechanism. Domain depends on nothing.

**Why it matters.** The thing being depended *on* gets harder to change. If your stable domain depends on a volatile HTTP client, every HTTP-client change is now a domain change.

**How to detect wrong-way arrows.** Pick the most stable concept in the area (the *domain noun*). Trace its imports. If it imports anything that changes more often than it does, the arrow is backwards. Common offenders: domain types importing ORM types, business rules importing framework primitives, pure logic importing logging or metrics.

**Fix.** Invert with an interface owned by the stable side. The volatile side implements it. (Dependency inversion is the *only* "pattern" worth naming, because it is the lever, not a recipe.)

### 3. Abstraction boundary — what the caller is forced to know

**The rule.** A boundary is well-placed when callers do not need to know what's behind it to use it correctly. A boundary is mis-placed when correct use requires knowing implementation details — "remember to call `.commit()` after", "don't call this twice", "this returns null if the cache is cold".

**Why it matters.** Misplaced boundaries are how knowledge leaks across modules. Every leaked detail is a future bug when the implementation changes.

**How to detect.** Read the interface and list the *implicit preconditions* — things the caller must know but that aren't in the signature. Each one is a leak. Push them inside the module (default it, validate it, fail loudly) or up into the type (make the wrong call un-typeable).

### 4. Complexity budget — where complexity is allowed to live

**The rule.** Complexity is conserved. You cannot delete it, only move it. The question is *where you want it to live* — and the answer is: in one deep module owned by the team that understands it, not smeared across every caller.

**Why it matters.** Code reviewers, AI agents, and new hires read code in N-line windows. Complexity smeared across 12 small files is invisible per-file and overwhelming in aggregate. The same complexity concentrated in one 400-line module is *legible*.

**How to spend the budget.** Pick the place where the complexity is most coupled to itself, not to other things. That's the natural home. The deletion test confirms it: imagine deleting that module — if the complexity vanishes cleanly, it was earning its keep there.

### The deletion test (the one gate every candidate passes)

For any module you're suspicious of: imagine deleting it. Then:

- If the complexity it held **vanishes**, it was pass-through. Inline it — the module was overhead.
- If the complexity **reappears across N callers**, it was earning its keep. Leave it; possibly *deepen* it (more behaviour, same interface).
- If you **cannot tell**, the module is too shallow to reason about — that itself is the friction.

Every candidate in the report must cite the deletion test outcome.

### Vocabulary (use these terms exactly)

| Term | Meaning |
|---|---|
| **Module** | Anything with interface + implementation (function, class, package, slice) |
| **Interface** | Everything a caller must know — types, invariants, error modes, ordering, config |
| **Depth** | Behaviour behind interface size. Deep = good. |
| **Seam** | Where an interface lives; behaviour can be altered without editing in place |
| **Adapter** | Concrete thing satisfying an interface at a seam |
| **Leverage** | Behaviour gained per unit of interface — the unit of architectural improvement |
| **Locality** | How much of a change lives in one place vs. spread across the codebase |
| **Deletion test** | Imagine deleting the module; does complexity vanish or reappear? |

If you find yourself reaching for "service", "component", "boundary layer", "facade", or "manager" — stop. Those words don't survive translation between people. The seven above do.

---

## The four friction questions (Step 3 checklist)

Walk the area asking each one. Take notes; don't filter yet.

1. **Where does understanding one concept require bouncing between many small modules?** — that's smeared complexity. There's a deep module hiding inside it.
2. **Where are modules shallow** — interface ≈ complexity of implementation? — those are deletion-test candidates.
3. **Where do pure functions exist only for testability**, but real bugs hide in how they're called? — testability was bolted onto the wrong seam.
4. **Which parts are untested or hard to test through the current interface?** — the interface is at the wrong level; the seam wants to move.
5. **Where is a SUPPORT concern (logging, auth, retry, telemetry, caching, config, a vendor SDK) smeared INSIDE the served business logic** instead of being consumed through an interface? — that's a isolate the support zone behind its own interface candidate: propose a seam that segregates the support concern into its own deep module (its own zone — a sidecar, an adapter, an injected port) and has the served code consume it *through that interface only*. The dependency arrow then points from the volatile served code to the stable support interface (lever 2), the support implementation becomes swappable/testable in isolation, and the served logic stops re-learning the support concern at every call site. The seam is well-placed only when the served code can be read and tested without knowing how the support zone is implemented.

---

## Zoom Out — the prerequisite map

Run when familiarity is `passing` or `unfamiliar`. Deliver as section 1.

1. **Entry point** — the public interface or entry function of the area.
2. **Callers (one level up)** — who depends on this? List: name, file path, relationship (CALLS / IMPORTS / SUBSCRIBES).
3. **Callees (one level down)** — what does this call? Services, utilities, external APIs.
4. **Functional cluster** — what larger responsibility area does this belong to ("auth pipeline", "data ingestion", "payment flow").
5. **Key gotchas** — anything load-bearing that isn't obvious from the names.

**With GitNexus (faster):**
```
gitnexus_query({query: "<area>"})            → execution flows
gitnexus_context({name: "<entry function>"}) → callers + callees + processes
READ gitnexus://repo/{name}/clusters         → cluster membership
```
Without GitNexus: read the entry file, grep for callers, trace imports manually. Five files of trace is usually enough.

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full package.

```
## ARCHITECTURE REPORT — [area]

### 1. MAP
Entry point · Callers · Callees · Cluster · Gotchas
(short and sharp — this is shared vocabulary, not a tour)

### 2. FRICTION SURVEY
Raw observations from the four friction questions, with file pointers.
Each observation tagged: [SMEARED] [SHALLOW] [BOLT-ON TEST] [UNTESTABLE INTERFACE]

### 3. CANDIDATES (deepening opportunities, 3–7)
For each candidate:
- Files
- Problem (one sentence, plain English)
- Proposed seam (where, not how)
- Lever moved (deep modules / dependency direction / boundary / budget)
- Deletion test outcome
- Leverage estimate (Low / Medium / High — and why)
- Risk (blast radius, frozen dependents, test coverage)

### 4. RECOMMENDED ORDER
Numbered sequence. Each step states what unblocks the next.

### 5. WHAT NOT TO TOUCH
Frozen APIs, in-flight migrations, hot paths without tests, ADR-locked decisions.

### 6. ANTI-PATTERN AUDIT
Each row of the table below ticked or fixed against this report.

### 7. QUALITY CHECK
The checklist, each line ticked or fixed.
```

---

## Worked example

**Input:** *"improve codebase architecture — audit src/auth/, goal is testability, I'm unfamiliar with this area"* — area: `src/auth/`, goal: testability, familiarity: unfamiliar, constraints: none.

### 1. MAP
- **Entry point:** `src/auth/index.ts` exports `authenticate(req) → Promise<Session | AuthError>` and `authorize(session, action, resource) → boolean`.
- **Callers (up):** `src/api/middleware/withAuth.ts` (every HTTP route), `src/jobs/runner.ts` (worker bootstrap), `src/cli/admin.ts` (one-off ops scripts).
- **Callees (down):** `src/db/users.ts` (Postgres), `src/cache/redis.ts` (session store), `crypto` (bcrypt), `jsonwebtoken` (JWT), `src/audit/log.ts`, `src/config.ts`.
- **Cluster:** identity & access — the gate between the outside world and every domain operation.
- **Gotchas:** `authenticate` mutates `req.user` as a side-effect *and* returns a session — two callers rely on the mutation, the rest on the return. JWT secret is read from `process.env` at module load, not at call time (test setup must set it before import).

### 2. FRICTION SURVEY
- **[SMEARED]** Understanding "what makes a request authenticated" requires reading `withAuth.ts`, `index.ts`, `tokens.ts`, `sessions.ts`, and `userLoader.ts`. Five files, five mental models, one concept.
- **[SHALLOW]** `tokens.ts` exports `signToken(payload)` and `verifyToken(str)` — each is a 4-line wrapper around `jsonwebtoken`. Interface is roughly the same shape as the implementation.
- **[SHALLOW]** `sessions.ts` exports `getSession(id)`, `setSession(id, s)`, `deleteSession(id)` — direct passthrough to Redis with no policy (no TTL logic, no key namespacing visible at the seam).
- **[BOLT-ON TEST]** `validatePassword(plain, hash)` is a standalone pure function exported only for testability. Real bugs ride in `authenticate` where it is called *after* a failed user-lookup branch that silently returns success on Redis miss.
- **[UNTESTABLE INTERFACE]** `authenticate` reads `process.env.JWT_SECRET` at module-load time. Tests must `jest.resetModules()` between cases. There is no seam for the secret.
- **[SMEARED]** Audit logging is sprinkled: 3 calls in `authenticate`, 1 in `withAuth.ts`, 2 in `authorize`. No single place answers "what does an auth event look like".

### 3. CANDIDATES

**Candidate A — Collapse `tokens.ts` + `sessions.ts` into a single `SessionStore` module.**
- Files: `src/auth/tokens.ts`, `src/auth/sessions.ts`, callers in `src/auth/index.ts`.
- Problem: two shallow modules together implement one concept ("a session"); callers must know that a token *encodes* and a session *stores*, which is a leak.
- Proposed seam: `SessionStore` with `issue(userId) → Token`, `resolve(token) → Session | null`, `revoke(token)`. Stores keying, TTL, JWT signing, and Redis access — all behind three verbs.
- Lever: **deep modules** + **abstraction boundary** (TTL and key-namespacing stop being caller concerns).
- Deletion test: deleting `tokens.ts` makes JWT calls reappear inline at every caller — it was earning its keep, but at the wrong depth. Folding it into `SessionStore` keeps the behaviour, deepens the seam.
- Leverage: **High** — collapses 2 modules + ~5 implicit preconditions into 3 verbs.
- Risk: Low — `withAuth.ts` is the only structural caller; `cli/admin.ts` uses session lookup, which `SessionStore.resolve` covers.

**Candidate B — Inject auth configuration; remove module-load reads of `process.env`.**
- Files: `src/auth/index.ts`, `src/auth/tokens.ts`, `src/config.ts`.
- Problem: secrets and TTLs read at import time; tests need module-cache resets; production rotation requires a redeploy.
- Proposed seam: `createAuth(config) → { authenticate, authorize }` factory. `config` carries secret, TTL, clock, audit sink.
- Lever: **dependency direction** (auth depends on a config *contract* it owns, not on the global env) + **abstraction boundary** (clock and audit become injectable).
- Deletion test: deleting the factory makes globals reappear everywhere — the factory is the seam, not overhead.
- Leverage: **High** — unlocks parallel test cases, removes the module-reset hack, enables hot-rotation.
- Risk: Medium — every caller-site changes from `authenticate(req)` to `auth.authenticate(req)`. Single mechanical pass with a codemod; covered by middleware tests.

**Candidate C — Fold `validatePassword` into `authenticate`; delete the testability bolt-on.**
- Files: `src/auth/password.ts`, `src/auth/index.ts`, the tests for both.
- Problem: `validatePassword` is exported only for testing; the real bug surface is the *branching around it* inside `authenticate` (Redis miss returns truthy).
- Proposed seam: `authenticate` becomes the test target. Test the behaviour, not the helper.
- Lever: **complexity budget** (move the test target to where the bugs actually live).
- Deletion test: deleting `password.ts` reabsorbs ~6 lines into `authenticate`. Complexity does not reappear at callers — it never reached them.
- Leverage: **Medium** — fewer false-positive green tests, more real coverage of the dangerous branch.
- Risk: Low — purely internal; password-validation tests rewrite as `authenticate` tests against fixture users.

**Candidate D — Single audit-event seam.**
- Files: every caller of `audit/log.ts` inside `src/auth/`.
- Problem: audit calls are scattered, with three different event shapes. Compliance reads the codebase one file at a time and asks the same question across them.
- Proposed seam: `AuthEvents.emit({kind, subject, outcome, reason})` — single struct, single sink, called at three known points in `authenticate` and `authorize`.
- Lever: **complexity budget** (concentrate compliance-relevant code in one place).
- Deletion test: deleting `AuthEvents` re-smears 6 call sites with 3 shapes — it earns its keep as a seam.
- Leverage: **Medium** — large readability/compliance gain, small behaviour change.
- Risk: Low — log-shape change; downstream log consumers need a one-time migration note.

**Candidate E — Stop mutating `req.user` as a side-effect.**
- Files: `src/auth/index.ts`, `src/api/middleware/withAuth.ts`, `src/jobs/runner.ts`.
- Problem: `authenticate` both returns a session and mutates `req.user`. Two contracts in one function — callers disagree on which is canonical.
- Proposed seam: `authenticate` returns only. `withAuth` middleware attaches to `req` at its own layer; the worker uses the return value.
- Lever: **abstraction boundary** (one contract per function).
- Deletion test: removing the mutation moves 1 line into `withAuth.ts`. No complexity reappears.
- Leverage: **Medium** — removes a class of "why is `req.user` undefined here" bugs.
- Risk: Medium — find/replace across HTTP routes; depends on Candidate B being done so the middleware can hold the session locally.

### 4. RECOMMENDED ORDER
1. **B (config injection)** first — it unblocks clean testing for everything else, and every other candidate gets easier once `createAuth(config)` exists.
2. **A (SessionStore)** next — independent of the others once B lands; biggest single readability win.
3. **C (fold password helper)** — small, fast, lifts test coverage onto the real failure surface.
4. **E (kill req.user mutation)** — safe once B + A are in; needs the middleware to hold the session locally.
5. **D (audit seam)** last — touches the most files; do it when the area is otherwise quiet to keep the diff readable.

### 5. WHAT NOT TO TOUCH
- `authorize(session, action, resource)` — frozen interface; called by the policy DSL in `src/policies/` which is generated from `policies.yaml`. Changing the signature breaks generation.
- `src/auth/legacy/` — kept for the in-flight SSO migration (ADR-014). Migration ETA Q3.
- The JWT payload shape — embedded in customer-issued API tokens; rotating the shape is a separate, customer-facing project.
- Bcrypt cost factor and algorithm choice — under security review (ADR-021).

### 6. ANTI-PATTERN AUDIT
- Vocabulary stayed inside the 8-term glossary ✅
- No interface signatures proposed in candidates (only seams + verbs) ✅
- Deletion test cited for every candidate ✅
- No "service / facade / manager / boundary layer" appears ✅
- "What not to touch" populated ✅
- Map delivered before friction (familiarity was unfamiliar) ✅
- No premature ADR proposed (none of the candidates is hard-to-reverse *and* surprising *and* a real trade-off — close call on B, but it's a clean win once tested) ✅

### 7. QUALITY CHECK
- All 7 sections present and fully written ✅
- Every candidate names files, problem, seam, lever, deletion test, leverage, risk ✅
- Recommended order states what unblocks what ✅
- Report references the actual area (`src/auth/`), not a generic version ✅
- Glossary terms used; no banned vocabulary ✅
- "What not to touch" is non-empty ✅
- Anti-pattern audit run against this draft ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at section headers or stopped after the map | Step 6 forbids shipping an outline — produce all 7 sections fully written, with every candidate fully filled in |
| Skill asks "which candidate would you like to explore?" and stops | Confused the report with an interactive grilling loop | Always deliver the full report first; the grilling loop is a follow-on, not part of this skill |
| Uses banned vocabulary (service / component / facade / boundary layer / manager) | Drift from the 8-term glossary | Use only: module, interface, depth, seam, adapter, leverage, locality, deletion test |
| Proposes interface signatures inside candidates | Premature concreteness — interfaces emerge during grilling, not assessment | Candidates name the *seam* (where) and the *verbs* (what), never the typed signature |
| Flags every ADR opportunity | ADR inflation | Only when all three: hard-to-reverse + surprising-without-context + real trade-off |
| Misses the deletion test on a shallow-looking module | Surface-level reading | Every "this looks shallow" observation must cite a deletion test outcome before becoming a candidate |
| Generic candidates that don't reference real files | Wrote architecture advice instead of an audit | Every candidate names file paths from the input area; if it could apply to any codebase, cut it |
| "What not to touch" is missing or empty | Didn't consider blast radius | Always populate — frozen APIs, in-flight migrations, untested hot paths, ADR-locked decisions. A report without this list ships a foot-gun. |
| Report has 1–2 candidates ("the obvious refactor") | Stopped at first friction | Aim for 3–7 candidates — under 3 means the friction survey was shallow |
| Report has 10+ candidates | Friction observations were not grouped | Group related friction into single candidates; 3–7 is the readable range |
| Recommends a giant rewrite as Step 1 | Lost sequencing discipline | Recommended order starts with the candidate that *unblocks* others — usually a small seam, not a big restructure |
| Confuses "deep module" with "big module" | Misread the lever | Depth = behaviour-per-unit-interface, not lines of code. A 50-line module with one verb can be deeper than a 500-line module with twenty. |

---

## Quality check

- All 7 sections present and fully written (no placeholders, no "would go here")
- Map delivered when familiarity is `passing` or `unfamiliar`
- 3–7 candidates, each with: files · problem · seam · lever moved · deletion test outcome · leverage · risk
- Vocabulary stays inside the 8-term glossary
- Every candidate references at least one real file from the input area
- Recommended order explains what unblocks what
- "What not to touch" is non-empty
- Anti-pattern audit run against the draft before delivery

---

## Integration

**Standalone** — produces a complete architecture report alone. Optionally:
- Fed by `domain-model` (CONTEXT.md vocabulary improves seam naming) and `ubiquitous-language` (formalized glossary informs candidate descriptions).
- Fed by GitNexus for the MAP section when available — faster, not required.
- Feeds into `request-refactor-plan` (candidates become refactor plan inputs) and `tdd-protocol` (deepened modules verified through behaviour tests).
- The grilling loop — where a user picks a candidate and the design tree is walked — is a separate follow-on conversation, not part of this report.
