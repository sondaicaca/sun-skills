---
name: terraform-iac-architect
description: "closes the infrastructure-as-code gap (we shipped code, never PROVISIONED infra)"
---

# terraform-iac-architect

**Single job:** turn an infrastructure intent into reviewed, modular Terraform (HCL) plus a SAFE change plan — declare the desired state, render the `plan` diff against current state, gate the `apply` (fail-closed on destroy/irreversible), and detect drift. It PLANS + AUTHORS + GATES; the executor (CI / database-ops / the human running `terraform apply`) performs the actual apply.

## Input

```yaml
iac_request:
  target: <string>              # e.g. "AWS VPC + RDS for staging", "Cloudflare DNS + R2"
  desired_state: <string>       # what infra should exist (resources + config)
  current_state: <path|null>    # existing tf state / live infra (for drift + diff); null = greenfield
  provider: <string|null>       # aws|gcp|azure|cloudflare|... (inferred if null)
  change_kind: <create|modify|destroy|drift-check>
  dry_run: <boolean>            # default TRUE — PLAN_ONLY, never emits an apply
  bounded_time_seconds: <int>   # default 300
```

## Protocol

```
1. MODEL DESIRED STATE (declarative-reconciler)
   express target as declarative resources (not imperative steps); pick provider; choose module boundaries
   (reusable module per logical unit — route by predicate on resource class). Greenfield → author from scratch.

2. STATE SNAPSHOT + DIFF
   read current_state (tf state / live); render the PLAN as a stable diff vs that frozen snapshot
   = what will be ADDED / CHANGED / DESTROYED. (This IS `terraform plan`.) Drift = live ≠ state, surfaced explicitly.

3. SAFETY GATE (fail-closed)  — apply_verdict:
     PLAN_ONLY        : dry_run (default) — emit HCL + plan diff, never apply.
     BLOCK            : plan touches a hardcoded secret / no rollback path / unbounded blast radius.
     NEEDS_HUMAN_ACK  : any DESTROY or irreversible change (#127 human in loop) — require explicit ack.
     SAFE_TO_APPLY    : additive/reversible change with a tested rollback path, ack'd.
   For a high-risk schema/infra change, route the sequencing through zero-downtime-migration-planner (T59 expand→contract:
   add-new → migrate → remove-old, never a lockstep flip).

4. ROLLBACK PATH (checkpoint-rollback)
   require a declared, tested rollback (prior state snapshot / tainted-resource plan). No rollback → BLOCK.

5. VALIDATE (quality-gate-universal + validate at boundary)
   HCL parses + `validate`; no plaintext secrets (route to secret-vault refs); least-privilege IAM; tags/naming policy.

6. HAND OFF
   emit iac_plan {hcl_modules, plan_diff, drift, apply_verdict, rollback_path}; the executor applies. extract lesson.

7. CHECK BUDGET (PARTIAL on overrun); RETURN iac_plan.
```

## Output

```yaml
iac_plan:
  target: "AWS VPC + RDS (staging)"
  resources: [aws_vpc, aws_subnet x2, aws_db_instance, aws_security_group]
  hcl_modules: [modules/network/main.tf, modules/rds/main.tf, staging/main.tf]
  plan_diff: "+ 4 to add, ~1 to change, - 0 to destroy"
  drift: []
  apply_verdict: SAFE_TO_APPLY      # PLAN_ONLY | SAFE_TO_APPLY | NEEDS_HUMAN_ACK | BLOCK
  rollback_path: "terraform apply -target prior snapshot tfstate.backup"
  status: COMPLETE
```

## Safety contract

- **Plan-before-apply (fail-closed)** — `dry_run: true` default → `PLAN_ONLY`; the skill NEVER runs `terraform apply` itself. It authors + plans + gates; a human/CI applies.
- **Destroy needs human ack** — any DESTROY/irreversible change → `NEEDS_HUMAN_ACK` (#127), never auto-approved.
- **Tested rollback required** — no declared+tested rollback path → `BLOCK` (`untested-rollback` guard).
- **No secrets in HCL** — plaintext credentials in code → `BLOCK`; route to vault refs.
- **Drift is surfaced, not silently reconciled** — `drift-check` reports live≠state for human decision.
- **Bounded** — 300s; overrun → `PARTIAL`. **Reversible** — output is reviewable HCL + a plan; nothing mutates infra here.

## Anti-patterns this skill protects against

- `apply-without-plan` — every change is a rendered plan diff first; apply is gated downstream.
- `untested-rollback` / `drift-ignored` — rollback is required; drift is surfaced explicitly.
- `hardcoded-secret-in-hcl` — plaintext secrets block the plan.

## Why this exists

Discovered 2026-06-02 (capability-map of VoltAgent/awesome-agent-skills, HashiCorp's terraform skills): we had deploy/CI
(ship code) but ZERO infra PROVISIONING. The chain decomposition showed IaC is the `declarative-reconciler` topology over
diff against a snapshot (= plan) + `checkpoint-rollback` (= rollback) — 0 new atoms, pure recombination. This is the
constructive proof that the spine was already complete enough to grow the gap.
