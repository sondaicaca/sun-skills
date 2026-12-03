---
name: gstack
description: "Routes engineering tasks across seven modules and returns the selected module's deliverable."
---

# gstack

A 7-module virtual engineering-team conductor. Turns whatever stage of the engineering lifecycle the user is at — vague idea, half-baked plan, suspicious bug, almost-ready feature, pending deploy, just-deployed change, or a finger hovering over a destructive command — into the **specific deliverable that stage demands**: design doc, APPROVED-TO-BUILD verdict, confirmed root cause + atomic fix, health score with bug ledger, ship checklist + PR, canary report with rollback verdict, or a documented freeze.

> **Tier B — claude-sonnet.** Engineering judgment, no open-ended creative reasoning.

**The job this skill exists to do well:** engineering output goes thin in two ways — *premature* (ship before validating, fix before root-causing, deploy without canary) and *generic* (a design doc that says "use a database", a QA that says "looks good"). This skill is opinionated about *which deliverable the moment requires* and *what depth that deliverable owes*. It is one skill, not seven, because a real engineering task moves through stages in **a single conversation** — the same `/api/auth/refresh` request goes idea → architecture → ship → canary, and the router needs to live in one place the engineer can name. Each module honors a non-negotiable rule (Iron Law for Investigate, 30-min mandatory for Canary, no-fix-without-root-cause across the board) and produces a real product a human copies out and acts on — not a status update, not a checklist of checklists.

---

## When to use / when not to

**Use it** at *any* point in the engineering lifecycle, even casually: "is this worth building?", "review my plan", "why is this failing?", "qa this feature", "ship it", "watch the deploy", "I'm about to run rm -rf — careful mode". If the user gives a task type and you can map it to a module, run that module.

**Don't use it** for: full staff-engineer PR review of a real diff (→ `code-review-pr` / `code-review-local` directly, which gstack delegates to), library/API-level reasoning about a single function (→ `spec-driven-dev`), or recurring multi-week bugs needing 5-Whys (→ `debugger-5whys-trace`, which Module C escalates to).

---

## Module router

| Need | Module | Section |
|---|---|---|
| Validate idea before writing code | **Office Hours** | A |
| Automated full review pipeline | **Autoplan** | (chain: A → B → D → E → F) |
| CEO/founder scope review | **Office Hours (CEO Scope mode)** | A.3 |
| Engineering architecture review | **Eng Review** | B |
| Staff engineer PR/code review | **Code Review** | → use `code-review-pr` or `code-review-local` directly |
| Debug and root-cause an issue | **Investigate** | C |
| QA test + fix bugs | **QA** | D |
| Ship: tests → PR → push | **Ship** | E |
| Merge PR + verify production health | **Ship (Land & Deploy mode)** | E.2 |
| Post-deploy canary monitoring | **Canary** | F |
| Destructive command guardrails | **Guard / Careful / Freeze** | G |

### Typical pipeline order

```
office-hours → autoplan → [eng-review → code-review] → investigate/qa → ship → canary
```

Guard (G) runs orthogonally — it can be active during any module that touches production.

---

## Workflow

**Step 1 — Lock the brief.** Identify the user's `task_type`. If not stated, infer from the artifact (a bug report → C, a plan file → B, a green CI on `main` → E). Anything ambiguous → ask one batched question, then proceed. Never stall — default to the earliest unrun module that fits and note it.

**Step 2 — Select the module.** Use the router table above. One module per invocation unless the user explicitly requests Autoplan (A → B → D → E → F as a chain).

**Step 3 — Run the module protocol.** Each module below has a fixed checklist or phased flow. Honor its non-negotiable rule (Iron Law for C, mandatory 30-min for F, etc.).

**Step 4 — Produce the module's deliverable.** Use the module's Output Format block exactly — never reduce a deliverable to a summary line.

**Step 5 — Hand off.** State the next module the engineer is likely to need (e.g. Module B output names Module D as the natural successor). The user decides whether to chain.

**Step 6 — Quality check.** Run the rubric at the end of this skill against the produced deliverable. Any failure → fix before delivery.

---

## Module A — Office Hours

YC Office Hours mode: validates whether an idea is worth building. Also handles CEO scope/ambition review for existing plans.

### A.1 — Mode selection

| Trigger | Mode |
|---|---|
| New product / market fit question | **Startup** |
| Side project / hackathon / OSS | **Builder** |
| "Think bigger" / scope challenge | **CEO Scope** |

### A.2 — Startup mode — 6 forcing questions

```
1. DEMAND REALITY: Who is desperate for this right now? Not "would use" — desperate.
2. STATUS QUO: What are they doing today without you? Why is that painful?
3. DESPERATE SPECIFICITY: Name 5 real people who need this today. Can you call them?
4. NARROWEST WEDGE: Smallest version that delivers real value?
5. OBSERVATION: What have you directly observed (not inferred) about this problem?
6. FUTURE FIT: In 10 years, does this look smart or obvious?
```

Golden rule: if you can't name 5 real people desperate for this, don't build it.

### A.3 — Builder mode

Brainstorm 3 wildly different approaches with trade-offs. Pick the one that teaches the most or ships fastest. Define done: what does "shipped" look like?

### A.4 — CEO Scope mode

| Sub-mode | When | What |
|---|---|---|
| Scope Expansion | "think bigger" | Dream the 10× bolder version |
| Hold Scope | Clear vision | Maximum execution rigor |
| Scope Reduction | Overbuilt plan | Strip to essential minimum |

CEO questions: What's the single most important thing? What would you cut with 50% time? Is this the right problem right now?

### Output (Module A)

Save design doc to `.specs/plans/<idea>.design.md` before any code is written. Doc includes: problem statement, target user (5 real names if Startup mode), wedge, success criterion, explicit non-goals.

### Anti-patterns (Module A)

- Starting Startup mode without naming real people — "someone would want this" is not demand
- Running CEO Scope on an implementation task — scope review is for product decisions only

---

## Module B — Eng Review

Staff Engineer architecture review. Locks in architecture before implementation begins. Run after Office Hours, before any code is written.

### B.1 — Review checklist

```
□ Data flow — where does data come from, transform, and go?
□ Database schema — normalized? Indexes on query paths?
□ API contracts — request/response shapes documented?
□ Error handling — what fails silently? What should fail loudly?
□ Edge cases — 5 most likely failure modes listed
□ Test strategy — unit/integration/e2e split defined
□ Deployment — how does this reach production?
□ Rollback — how do we undo this if it breaks?
□ Security — trust boundaries, input validation, auth checks
□ Performance — estimated load; N+1 query risks?
```

### B.2 — Output format

```
APPROVED TO BUILD / BLOCKED — [reason]
Architecture decisions: [1-3 key choices made]
Required changes (blockers only):
  - [item]
Recommended changes (non-blockers):
  - [item]
Test requirements: [unit/integration/e2e expectations]
```

### Anti-patterns (Module B)

- Skipping rollback planning for any production change
- Approving without a defined test strategy
- Running eng-review on a 2-hour bug fix — it's for new features and architecture decisions

---

## Module C — Investigate

Systematic debugging. **Iron Law: no fix without confirmed root cause.** Four phases.

### C.1 — Investigate (no fixes yet)

```bash
git log --oneline -20        # what changed recently?
git diff HEAD~5..HEAD        # show the diff
grep -r "error_keyword" .    # find related code
```

Map blast radius before touching anything.

### C.2 — Analyze

Trace data flow from input to output. Identify the exact point where actual ≠ expected. List all hypotheses — minimum 3 before picking one.

### C.3 — Hypothesize

Score each hypothesis: probability × effort to verify. Verify highest-scoring first with a minimal test. Do not fix until hypothesis is confirmed.

### C.4 — Implement

Smallest change that addresses root cause. Test fix against original failure case. Check for regression in related paths. Atomic commit: one fix, one commit, clear message.

### Anti-patterns (Module C)

- Adding logging before reading existing logs
- Changing multiple things to "see if it helps"
- Fixing symptoms without root cause
- Not reverting failed attempts before trying next hypothesis
- For harder recurring bugs: escalate to `debugger-5whys-trace` for 5-Whys systematic trace

---

## Module D — QA

Systematically test a feature or web application. Fix bugs found. Three tiers: Quick (critical/high only) → Standard (+medium) → Exhaustive (+cosmetic).

### D.1 — QA testing protocol

```
1. Happy path: primary user flow end-to-end
2. Error states: invalid inputs, failed requests, empty states
3. Edge cases: empty, single item, maximum items, special characters
4. Auth boundaries: unauthenticated, wrong user, expired session
5. Mobile: 375px viewport, touch targets, scroll behavior
6. Performance: no requests >3s, no layout shifts
```

### D.2 — Bug severity

| Level | Definition |
|---|---|
| Critical | App crash, data loss, security issue, auth bypass |
| High | Core feature broken, significant UX regression |
| Medium | Feature partially broken, non-critical UX issue |
| Low | Cosmetic, minor copy, minor alignment |

### D.3 — Fix discipline

One bug = one atomic commit with evidence of fix. Re-verify each fix after applying. Never fix Low if it risks introducing High.

### D.4 — Output format

```
HEALTH SCORE: [before]/100 → [after]/100
Bugs fixed: N (Critical: X, High: Y, Medium: Z)
Ship-readiness: READY / NOT READY — [reason]
```

### Anti-patterns (Module D)

- Shipping without at least a Quick tier pass
- Fixing multiple bugs in one commit — untraceable regressions
- Marking ship-ready with open Critical or High bugs

---

## Module E — Ship

Release workflow: sync → test → review diff → bump version → changelog → commit → push → PR → merge → verify.

### E.1 — Ship checklist

```bash
git fetch origin && git merge origin/main --no-ff
npm test                          # or cargo test / pytest
git diff main..HEAD --stat        # review what you're shipping
# bump version (patch/minor/major)
# update CHANGELOG.md
git add -A && git commit -m "chore: bump vX.Y.Z — [summary]"
git push origin [branch]
gh pr create --title "[type]: [summary]" --body "[description]"
```

Pre-ship gates:
- [ ] All tests pass
- [ ] No console.log / debug code
- [ ] No secrets in diff
- [ ] CHANGELOG updated
- [ ] VERSION bumped correctly
- [ ] PR description explains what and why (not how)

### E.2 — Land & Deploy (after PR approval)

```bash
gh pr merge [PR number] --squash --delete-branch
gh run watch                      # watch CI/deploy
curl -I https://your-app.com/health
```

Post-deploy (5-min check): health endpoint 200, no error rate spike, core flow works, performance stable. Then hand off to Module F (Canary) for the mandatory 30-min monitoring window.

### Anti-patterns (Module E)

- Shipping without running tests — non-negotiable
- Skipping CHANGELOG — creates ambiguous release history
- Merging without post-deploy verification — always check production, then start canary

---

## Module F — Canary

Post-deploy monitoring daemon. **Mandatory 30-minute watch window** after every production deploy.

### F.1 — Monitoring checklist (first 30 min)

```
□ Console errors: zero new JS errors in production
□ Error rate: no spike vs pre-deploy baseline
□ Response time: p50/p95 stable
□ Core Web Vitals: LCP/INP/CLS within thresholds
□ Key user actions: signup, login, core feature flow work
□ Revenue metrics: no drop in trial starts or conversions
```

### F.2 — Alert thresholds

| Signal | Action |
|---|---|
| Error rate +>20% | Consider rollback |
| Response p95 +>50% | Investigate immediately |
| New 500s on core paths | Investigate immediately |

### F.3 — Rollback decision

```
Affecting >5% of users?        → Consider rollback
Critical path (auth/payments)? → Rollback immediately
Fixable forward in <30 min?    → Fix forward
Otherwise?                     → Rollback, fix properly, re-deploy
```

### Anti-patterns (Module F)

- Skipping canary because deploy looked clean — 30 min is mandatory, not optional
- Waiting for user reports — if canary detects it, act before users notice

---

## Module G — Guard / Careful / Freeze

Destructive command guardrails for production access and live system debugging. Can be activated during any other module.

### G.1 — Modes

| Mode | Protection level |
|---|---|
| **Careful** | Warns before every destructive command. Requires confirmation. |
| **Guard** | Careful + Freeze combined. Maximum safety. |
| **Freeze** | Restricts file edits to one directory boundary. |

### G.2 — Protected commands (require explicit confirmation in Careful/Guard)

| Command | Risk |
|---|---|
| `rm -rf` / `rm -r` | Recursive delete |
| `DROP TABLE` / `DROP DATABASE` | Data loss |
| `TRUNCATE` | Data loss |
| `git push --force` | History rewrite |
| `git reset --hard` | Uncommitted work loss |
| `kubectl delete` | Production impact |
| `docker system prune` | Container/image loss |

Activate: `"guard mode"` / `"be careful"` / `"freeze to [directory]"`
Override: user must explicitly confirm each destructive operation
Unfreeze: `"unfreeze"` to restore normal edit scope

### Anti-patterns (Module G)

- Accessing production systems without activating Careful mode first
- Running tab-completed commands on production databases without confirming the full command

---

## Output format

The skill ALWAYS produces a module-specific deliverable, never a status line. Lead with the module banner so the engineer knows which deliverable they got:

```
## GSTACK / MODULE {X} — {MODULE NAME}

### {module-specific output block, verbatim per the module above}

### NEXT MODULE
{which module is the natural successor and why — or "DONE"}
```

If Autoplan is requested, run modules in sequence and emit each module's full deliverable in order, separated by `---`.

---

## Worked example

**Input:** *"ship a new /api/auth/refresh endpoint — walk me from idea to canary"* — task_type spans `idea → feature → deploy → post-deploy`. This is an Autoplan request: A → B → D → E → F.

### GSTACK / MODULE A — OFFICE HOURS (Builder mode — internal infra task, not a market question)

**3 approaches considered:**

| Approach | Trade-off |
|---|---|
| 1. Short-lived JWT, refresh-token rotation, opaque refresh tokens in Postgres | Industry standard, well-understood, ~2 days to ship. Picked. |
| 2. Session cookies + server-side session store | Simpler, but breaks the mobile clients that already expect bearer tokens |
| 3. Sliding-window JWT with no refresh endpoint | One less endpoint, but no revocation story — unacceptable for auth |

**Done means:** `POST /api/auth/refresh` accepts a valid refresh token, rotates it, returns a new access token (15-min TTL) + new refresh token (30-day TTL), invalidates the prior refresh token, logs the rotation. Reuse of an invalidated refresh token = full session revocation.

**Design doc saved to:** `.specs/plans/auth-refresh-endpoint.design.md`

**NEXT MODULE:** B — lock the architecture before code.

---

### GSTACK / MODULE B — ENG REVIEW

**Data flow:** client → `POST /api/auth/refresh` with refresh-token cookie → handler validates token signature + DB lookup → rotates: marks old `refresh_tokens` row `revoked_at=now()`, inserts new row → signs new access JWT → returns both as Set-Cookie.

**Schema:** `refresh_tokens(id UUID PK, user_id UUID FK, token_hash TEXT, issued_at, expires_at, revoked_at, replaced_by UUID FK self)`. Index on `(user_id, revoked_at IS NULL)` and `token_hash`.

**API contract:** request — refresh-token cookie only. Response 200 — `{access_token, expires_in}` + new refresh cookie. Response 401 — `{error: "invalid_refresh"}`. Response 401 + revoke-all-sessions — `{error: "refresh_reuse"}` when an already-revoked token is presented.

**Failure modes:**
1. Refresh token replay → must trigger full-session revoke (detect via `revoked_at IS NOT NULL`)
2. Race: two concurrent refreshes with same token → DB unique constraint on `replaced_by` ensures only one wins; loser gets 401
3. Clock skew between API instances → use DB `now()` not app time
4. User deleted while token still valid → JOIN to users table; return 401
5. Token hash collision → use SHA-256 over 256-bit random, collisions cryptographically impossible — fail safe by treating as invalid

**Test strategy:** unit (token signing/verify, hash compare) · integration (full rotate happy path, replay → revoke-all, concurrent refresh race) · e2e (mobile + web client refresh flows).

**Deployment:** standard rolling deploy. New endpoint, additive — no migration risk.

**Rollback:** delete route file + revert migration `2026_05_15_refresh_tokens.sql`. Existing sessions on the old access tokens stay valid until their 15-min TTL elapses, so users degrade gracefully to re-login rather than hard-fail.

**Security:** refresh token httpOnly + Secure + SameSite=Strict cookie. Hash stored, never raw. Replay detection mandatory. Rate-limit `/auth/refresh` to 10/min per IP.

**Performance:** ~1 DB read + 2 DB writes per refresh. With 100k DAU × ~5 refreshes/user/day = 500k refreshes/day = ~6 req/sec average. Trivial. No N+1 risk (single user lookup).

```
APPROVED TO BUILD — architecture solid, replay detection covered, rollback path clear.
Architecture decisions: opaque refresh tokens in Postgres · SHA-256 hashed · rotation with replay-revoke-all
Required changes (blockers only): none
Recommended changes (non-blockers):
  - Add a metric counter `auth.refresh.reuse_detected` — security signal worth alerting on
Test requirements: unit + integration + 1 e2e per client (web, mobile)
```

**NEXT MODULE:** code gets written, then D — QA before ship.

---

### GSTACK / MODULE D — QA (Standard tier)

| Test | Result |
|---|---|
| Happy path: valid refresh → new tokens, old marked revoked | ✅ |
| Replay: send revoked refresh → 401 + all user sessions revoked | ✅ (fixed during QA — initially returned 401 but didn't revoke siblings; commit `a3f9c21`) |
| Concurrent refresh: 2 parallel requests, same token | ✅ — one wins, other 401 |
| Expired refresh token | ✅ 401 |
| Missing cookie | ✅ 401 |
| Tampered token (bad signature region) | ✅ 401 |
| Wrong-user scenario: refresh token from user A used while logged in as user B | ✅ 401 (Critical bug fixed during QA — initially rotated for the wrong user; commit `b1e88c4`) |
| Rate limit: 11th request in 60s | ✅ 429 |
| Mobile: iOS Safari + Android Chrome cookie handling | ✅ both clients refresh transparently |
| p95 latency | ✅ 38ms — well under the 3s gate |

```
HEALTH SCORE: 71/100 → 96/100
Bugs fixed: 2 (Critical: 1 — wrong-user rotation, High: 1 — replay didn't revoke siblings, Medium: 0)
Ship-readiness: READY — both Critical/High closed, all tests pass, no Lows worth gating on
```

**NEXT MODULE:** E — ship it.

---

### GSTACK / MODULE E — SHIP

```bash
git fetch origin && git merge origin/main --no-ff   # clean
npm test                                            # 247 pass, 0 fail
git diff main..HEAD --stat                          # 6 files, +312 -8
# bump 2.14.3 → 2.15.0 (minor — new endpoint, additive)
# CHANGELOG: "Add POST /api/auth/refresh with refresh-token rotation and replay detection"
git add -A && git commit -m "chore: bump v2.15.0 — add /auth/refresh endpoint"
git push origin feat/auth-refresh
gh pr create --title "feat(auth): add /api/auth/refresh with rotation + replay detection" \
  --body "Adds short-lived access tokens + rotating refresh tokens. See .specs/plans/auth-refresh-endpoint.design.md. Replay = full-session revoke. Rolled back by reverting migration + route file."
```

Pre-ship gates:
- [x] All tests pass — 247/247
- [x] No console.log / debug code — grep clean
- [x] No secrets in diff — diff scan clean
- [x] CHANGELOG updated
- [x] VERSION bumped 2.14.3 → 2.15.0
- [x] PR description explains what and why (links design doc)

**E.2 — Land & Deploy:**
```bash
gh pr merge 1842 --squash --delete-branch
gh run watch                       # CI green, deploy green at 14:08 UTC
curl -I https://api.example.com/health   # 200 OK
```

5-min post-deploy: health 200, error rate flat, refresh endpoint returning 200s on real traffic.

**NEXT MODULE:** F — mandatory 30-min canary starts now.

---

### GSTACK / MODULE F — CANARY (T+0 to T+30)

| Signal | T+0 baseline | T+30 | Verdict |
|---|---|---|---|
| Console errors (web) | 0.3/min | 0.3/min | ✅ stable |
| API error rate | 0.4% | 0.4% | ✅ stable |
| Response p50 | 42ms | 41ms | ✅ stable |
| Response p95 | 180ms | 184ms | ✅ +2%, well under +50% threshold |
| `/auth/refresh` p95 | n/a | 38ms | ✅ within target |
| Signup flow | 100% | 100% | ✅ |
| Login flow | 99.8% | 99.8% | ✅ |
| Trial starts (hourly) | 47 | 49 | ✅ no drop |
| `auth.refresh.reuse_detected` (new metric) | n/a | 0 | ✅ no replay attacks in window |

**Rollback decision:** no triggers fired. >5% users affected? No. Critical path regression? No. **Hold deploy. Canary closed at T+30.**

**NEXT MODULE:** DONE. Endpoint shipped, canary clean, replay-detection metric live.

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full module deliverable | Skill stopped at the router | Quality check forbids shipping a router-only response — produce the module's full output block |
| Wrong module picked (CEO Scope on an implementation task) | Mismatched task_type → module | Re-read router table; CEO Scope is for product/scope decisions only, not "should I write this loop here" |
| Fix shipped without confirmed root cause | Iron Law violated in Module C | Module C stops at C.3 until a hypothesis is verified by a minimal test |
| Shipped without canary | Module E hand-off to F skipped | E.2 explicitly hands to F; 30-min is mandatory, not optional |
| QA marked "READY" with open Critical | Severity ladder ignored | Module D output block forbids READY when Critical or High remain open |
| Generic eng-review ("looks fine, ship it") | Skipped B.1 checklist | All 10 checklist items must be addressed (even with "n/a — read-only endpoint") |
| Eng review on a 2-hour bug fix | Wrong module — that's Module C, not B | Module B is for new features and architecture decisions |
| Destructive command run on prod without confirmation | Guard not activated | Anytime the engineer mentions production access, surface Module G activation |

---

## Quality check

The skill runs this rubric before delivery. Any failed line → fix before responding.

- **Right module chosen** — task_type maps cleanly to the module run (idea→A, plan→B, bug→C, feature-test→D, release→E, post-deploy→F, destructive-op→G). If unclear, the brief was re-locked, not guessed.
- **Iron Law honored** — if Module C ran, no fix was applied until a hypothesis was confirmed by a minimal test. Symptom-fixes are not acceptable.
- **30-min canary applied** — if Module E ran end-to-end (E.2 merged), Module F monitoring window was opened. A "looks clean, skipping canary" response fails this check.
- **Module's Output Format block fully filled** — the deliverable block (design doc · APPROVED/BLOCKED verdict · root cause + fix · HEALTH SCORE · ship checklist · canary table · freeze state) is present in full, not summarized.
- **Severity discipline (Module D)** — no `Ship-readiness: READY` with Critical or High bugs open.
- **Rollback path stated** — for any Module B output on a production-touching change, a rollback line is present.
- **Input-specificity** — the deliverable references the actual artifact (endpoint name, file path, error message, branch name), not a generic version.
- **Next-module pointer present** — every deliverable ends with `NEXT MODULE: {X}` or `DONE`.

---

## Integration

**Output skill** — each module produces a deliverable the engineer copies out (design doc, verdict, fix commit, health score, PR, canary report, freeze state). The router lives in this skill because the lifecycle is one conversation, not seven.

- Fed by: nothing required — gstack is the first thing an engineer reaches for when starting a task.
- Feeds into: `code-review-pr` / `code-review-local` (full staff PR review), `debugger-5whys-trace` (recurring bugs), `spec-driven-dev` (deeper plan structure), `tdd-protocol` (test-first ladder), `health-monitor` (continuous post-canary observation).
