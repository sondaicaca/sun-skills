---
name: zero-downtime-migration-planner
description: "given a breaking change + its consumers, emit a migration_plan with EXPAND → MIGRATE → CONTRACT"
---

# zero-downtime-migration-planner

> **Tier B.** The runnable home for **expand then contract** (parallel-change). It turns a breaking change (rename a
> column, change an API shape, restructure a data model) into a phased plan with **no moment where readers and writers
> must flip in lockstep** — old and new coexist until the old is provably unused. Plans only; execution is gated.

**Single job:** given a breaking change + its consumers, emit a `migration_plan` with EXPAND → MIGRATE → CONTRACT
phases, each independently deployable and reversible, readers cut over before writers, the old shape removed only after
zero-usage is proven. Never a lockstep flip; never remove what you can't prove is unused.

## Activation Triggers
- Any schema / API / contract / data-model change on a live system with rolling deploys or multiple consumers.
- A "rename / restructure / remove a field" that a naive one-step change would break.
- Planning a breaking change that needs rollback safety at every step.

## Step-by-Step Instructions

**Step 0 — Enumerate consumers + the change (fail-closed).** List every reader and writer of the thing changing, and
classify the change (schema/api/contract/data-model). If you cannot enumerate consumers or measure live usage, the plan
fails closed — it will EXPAND/MIGRATE but refuse to schedule CONTRACT (you cannot safely remove an unknown dependency).

**Step 1 — EXPAND (additive only).** Add the new shape ALONGSIDE the old — new column/field/endpoint/version — both
valid simultaneously. Nothing reads or writes the new shape yet. This phase is pure-additive, trivially reversible
(drop the addition), and independently deployable (check schema compatibility: the addition must be backward-compatible).

**Step 2 — MIGRATE (bridge, then cut over readers BEFORE writers).** Bridge the data so both shapes carry it —
**dual-write** (write both old and new) or **backfill** (copy historical) or both. Then cut over in order: **readers
first** (point consumers at the new shape while writers still populate both — `be-liberal-in-what-you-accept`: readers
tolerate either shape during the bridge), **then writers** (stop writing the old shape). Each cutover is a separate
deploy with its own rollback (repoint readers back / resume old writes). Never flip readers and writers in one step.

**Step 3 — CONTRACT (remove old, last, gated).** Only after proving the old shape has **zero reads and zero writes**
(usage telemetry over a soak window, not assumption), remove it. This is the one IRREVERSIBLE step → require a
**human in loop** approval (the `human_approval_points`) and a final rollback window. If zero-usage isn't proven, STOP —
stay at MIGRATE indefinitely; coexistence is cheap, a broken removal is not.

**Step 4 — Attach rollback + ordering to every phase.** Emit, per phase: what deploys, how to roll it back, and the
strict reader-before-writer order. The plan is only valid if EVERY phase is independently deployable and reversible.

## Output Format

```
MIGRATION PLAN — [target]  ·  change: [schema|api|contract|data-model]  ·  [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CONSUMERS:  readers=[…]  writers=[…]   (if unknown → fail-closed: no CONTRACT)
EXPAND:     + add [new] additively (old still valid)         rollback: drop [new]
MIGRATE:    bridge=[dual-write|backfill] → cut over READERS → then WRITERS
            rollback per cutover: repoint readers / resume old writes
CONTRACT:   remove [old]  ONLY after zero-usage proven (soak [window])   ⚠ human approval
            rollback window: [t]   |  if usage>0 → STAY at MIGRATE
ORDER:      readers-before-writers ✅   every phase independently deployable + reversible ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline:** `zero-downtime-migration-planner` (PLAN) → `code-review` (review the diffs per phase, esp.
contracts-reviewer + the subtle prod-failure checklist) → `database-ops` (execute the schema steps, gated) →
`engineering:deploy-checklist`. **Pairs with:** `database-ops` (the executor for schema/data steps), `api-gateway`

**distinct_from:** `database-ops` (EXECUTES a single MIGRATE action at the SQL/store level; this PLANS the multi-phase,
store/language-agnostic expand-contract sequence across schema/API/contract/data and never executes); `vercel-deploy` /
`mlops-deployer` (whole-deployment cutover; this is FIELD/CONTRACT-level coexistence); `code-review` (reviews a diff;
this sequences the diffs).

## Garbage Ledger

**ZM-1 — Lockstep flip.** Symptom: rename in one step; old code reads old name, new reads new → a cohort breaks during
rolling deploy. Fix: EXPAND first (both valid), never a single atomic rename.

**ZM-2 — Writers cut over before readers.** Symptom: writers stop populating the old shape while readers still read it →
readers see stale/empty. Fix: Step 2 — readers BEFORE writers, always.

**ZM-3 — Contract too early.** Symptom: old shape removed on assumption it's unused → a forgotten consumer breaks. Fix:
Step 3 — prove zero-usage with telemetry over a soak window; fail-closed if unprovable; human approval on the irreversible cut.

**ZM-4 — No rollback per phase.** Symptom: a phase deploys with no way back → an issue forces a risky hotfix. Fix: Step 4
— every phase carries its own rollback; coexistence stays until CONTRACT.

**ZM-5 — Planner executed the migration.** Symptom: this skill ran the DDL itself. Fix: it PLANS only (dry_run); execution
is `database-ops`/CI, separately gated.
