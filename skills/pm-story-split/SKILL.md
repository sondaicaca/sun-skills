---
name: pm-story-split
description: "INVEST diagnosis + split-pattern → right-sized vertical-slice stories"
---

# pm-story-split

Turn one oversized epic or unestimatable user story into a **complete, ready-to-refine split package**: an INVEST diagnosis that names exactly why the story is too big, the split pattern chosen and why, a set of independently shippable vertical-slice stories each with a full user-story sentence and Given/When/Then acceptance criteria, and a slice map showing build order. The input is a vague backlog item; the output is something a team can pull straight into sprint planning.

> **Tier B — claude-sonnet.** Structured decomposition and craft. No financial or security reasoning.

**The job this skill exists to do well:** most story splits are thin because they stop at a list of sub-story *titles* — "Story A: view profile, Story B: edit profile" — which is an outline, not a deliverable. A team can't estimate a title or test it. This skill is opinionated about depth: every resulting story carries a full role-action-outcome sentence, concrete Given/When/Then acceptance criteria, a size, and an explicit independence note proving it can ship alone. The split also has to be *honest* — it names which INVEST criterion actually failed and picks the pattern that fixes that specific failure, rather than reaching for CRUD by reflex. If the output could have been written without reading the actual epic, the split failed.

---

## When to use / when not to

**Use it** whenever a story or epic is too big to estimate, won't fit in a sprint, fails INVEST, or someone says "this is too vague to size" — even casually ("break this down", "vertical slice this"). Also use it proactively during backlog refinement when an item smells like an epic wearing a story's clothes.

**Don't use it** for: writing a single story from scratch (→ `pm-story` / `user-story`), arranging already-split stories into a release sequence across a product (→ `pm-story-map`), or writing the full PRD around a feature (→ `pm-prd`). This skill assumes one oversized item in, several right-sized items out.

---

## Workflow

**Step 1 — Lock the brief.** Collect: the story text, product context, sprint length, the team's sizing scale. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on missing context — infer the product area from the story itself, default sprint length to 10 days and sizing to S/M/L, and note the assumption in the BRIEF.

**Step 2 — Diagnose against INVEST.** Run all six criteria explicitly. Name every one that fails and *why* — this is what determines the right pattern. A story usually fails 2–3 criteria; the dominant failure drives pattern choice.

**Step 3 — Select the split pattern.** Match the dominant failure to one of the 8 patterns (see *Pattern craft*). State why this pattern and not the others. If two patterns both apply, you may split on one axis then sub-split on the other — say so.

**Step 4 — Write the resulting stories in full.** Each gets a complete user-story sentence, Given/When/Then acceptance criteria, a size, and a one-line independence note. Order them so the simplest valuable slice is Story A.

**Step 5 — Build the slice map.** Show build order, dependencies (there should be few — flag any that exist), and which slice is the thin walking skeleton MVP.

**Step 6 — Quality check.** Run the checklist below. If any line fails — a story has no standalone value, a split is by technical layer, a spike is open-ended — fix it before delivery. Never ship a split that fails its own checklist.

---

## INVEST diagnosis craft

The diagnosis is not a formality — it is the load-bearing reasoning. A split made without naming the failure tends to be arbitrary.

| Criterion | What it means | How it typically fails | Smell to look for |
|---|---|---|---|
| **I**ndependent | Can be built and shipped without waiting on another story | Story bundles several features that have build-order coupling | "and", "then", "also" in the title |
| **N**egotiable | The *how* is flexible, not pre-baked | Story prescribes a solution | UI specifics, named tech baked into the story |
| **V**aluable | Delivers user-facing value on its own | Story is a technical task with no user outcome | "Set up the database", "build the API" |
| **E**stimable | Team can size it with reasonable confidence | Significant unknowns inside the story | "integrate with X" where X is unfamiliar |
| **S**mall | Fits in one sprint | Spans multiple workflows, rules, or data types | More than ~3 distinct behaviors |
| **T**estable | Clear acceptance criteria can be written | Outcome is fuzzy or subjective | "improve", "make better", "handle" |

State the diagnosis as: *which criteria fail, and the single dominant one.* The dominant failure is the one the split must fix first. A story that fails **S** because it spans five workflow steps gets Pattern 1; a story that fails **E** because of an unknown integration gets Pattern 3 or 8 — even if it also looks splittable other ways.

---

## Pattern craft — the 8 split patterns

These are Richard Lawrence's proven patterns (Humanizing Work). Each one turns a horizontal mess into vertical slices. The art is matching the pattern to the failure, and always starting with the *simplest valuable slice*.

### 1. Workflow Steps
Split by step in the process; give users a part of the workflow that is still valuable on its own. *Use when* the story spans a multi-step user journey (fails **S**). Start with the step that delivers value soonest.
```
Before: "User can manage their profile"
After:  A — User can view their profile
        B — User can edit their name and email
        C — User can upload a profile photo
```

### 2. Business Rule Variations
One story per business-rule variant; start with the simplest rule. *Use when* the story hides several rules behind one verb (fails **S** or **E**).
```
Before: "Calculate shipping cost"
After:  A — Calculate standard shipping (flat rate)
        B — Calculate expedited shipping (weight-based)
        C — Calculate international shipping (zone-based)
```

### 3. Major Effort / Spike
Separate research from implementation. *Use when* one chunk of the story is far heavier or more uncertain than the rest (fails **E**). The spike must be time-boxed.
```
Before: "Integrate payment provider"
After:  A — Spike: investigate Stripe vs Paddle, produce recommendation (time-boxed 2 days)
        B — Implement basic Stripe checkout (after spike)
```

### 4. Simple / Complex
Deliver the basic case first, edge cases later. *Use when* the story is one behavior but with a long tail of complexity (fails **S**).
```
Before: "User can search for products"
After:  A — User can search by product name (exact match)
        B — User can search with typo tolerance (fuzzy match)
        C — User can filter by category + price range
```

### 5. Variations in Data
One story per data type or source. *Use when* the story says "import/export/handle X" across multiple formats or systems (fails **S**).
```
Before: "Import customer data"
After:  A — Import customers from CSV
        B — Import customers from Salesforce
        C — Import customers from HubSpot
```

### 6. CRUD Operations
Create, Read, Update, Delete as separate stories. *Use when* the story is "manage X" (fails **S**). Caution: don't reach for this by reflex — it only works when each operation has standalone value. Usually Read ships first.
```
Before: "Manage team members"
After:  A — View team member list (Read)
        B — Invite a new team member (Create)
        C — Update team member role (Update)
        D — Remove team member (Delete)
```

### 7. Deferred System Qualities
Core behavior now; performance, security, and scale later. *Use when* a non-functional requirement is welded onto a functional one (fails **S** or **N**).
```
Before: "Search returns results in < 200ms for 10M records"
After:  A — Search returns results (correctness, no latency SLA yet)
        B — Search returns results in < 200ms (performance optimization)
```

### 8. Break Out a Spike
When there is significant unknown, isolate the investigation as its own time-boxed story. *Use when* the team simply cannot estimate (fails **E**) and the uncertainty is the whole problem. Differs from Pattern 3 in that here the *entire* story is unknowable until the spike resolves.
```
If team cannot estimate → A: Time-boxed spike (2 days max)
                          B: Implementation (after spike findings)
```

### Choosing — quick map
```
Large workflow            → Pattern 1 (Workflow Steps)
Multiple business rules   → Pattern 2 (Business Rule Variations)
One heavy/uncertain chunk → Pattern 3 (Major Effort / Spike)
Complexity levels         → Pattern 4 (Simple / Complex)
Multiple data sources     → Pattern 5 (Data Variations)
"Manage X"                → Pattern 6 (CRUD) — only if each op has value
Non-functional req mixed  → Pattern 7 (Defer System Qualities)
Whole story unestimatable → Pattern 8 (Break Out a Spike)
```
A real epic often needs **one primary pattern, then a sub-split**. Pick the primary on the dominant INVEST failure, then sub-split any resulting story that is still too big.

---

## Story-writing craft

Each resulting story has to stand on its own — that means it is fully written, not a title.

- **Full role-action-outcome sentence.** "As a [specific user], I want [one action], so that [the value]." The *so that* is non-negotiable — it is what proves the **V** in INVEST. A story without a believable outcome clause is a technical task, not a story.
- **Given/When/Then acceptance criteria, concrete.** At least one happy path; add an edge or error case where it changes scope. "Given a logged-in user with a saved profile, when they change their email and save, then the new email shows on the profile and a confirmation is sent." Vague criteria ("it works correctly") make the story untestable — that fails **T**.
- **Size, on the team's scale.** S/M/L or points. If a resulting story is still L, it isn't done splitting — sub-split it and say so.
- **Independence note.** One line stating what the story does *not* depend on. This is the proof the split actually achieved **I**. If you can't write an honest independence note, the slice is horizontal, not vertical.
- **Order by value-first.** Story A is the simplest slice that still delivers user value — the walking skeleton. This lets the team ship something real after one sprint even if the rest slips.

---

## Output format

Always deliver all six sections, in this order. Never deliver a list of story titles in place of the full package.

```
## STORY SPLIT — [original story title]

### 1. BRIEF
Original story · Product context · Sprint length · Sizing scale · Assumptions noted

### 2. INVEST DIAGNOSIS
Per-criterion verdict (pass/fail + why) · Dominant failure

### 3. PATTERN SELECTION
Pattern chosen · Why this pattern · Why not the alternatives · Any sub-split plan

### 4. RESULTING STORIES
For each story (A, B, C...):
  - Full "As a... I want... so that..." sentence
  - Acceptance criteria (Given/When/Then)
  - Size
  - Independence note

### 5. SLICE MAP
Build order · Dependencies (flagged) · Which story is the walking skeleton MVP

### 6. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"split this epic: 'As a user I want to manage my account so I can keep my information current' — covers profile, password, notifications, billing, and account deletion"* — context: SaaS web app; sprint length: 10 days; sizing: S/M/L.

### 1. BRIEF
Original story: *"As a user I want to manage my account so I can keep my information current"* — declared to cover profile editing, password change, notification preferences, billing details, and account deletion.
Product context: SaaS web application, end users self-serving their own account settings.
Sprint length: 10 days. Sizing scale: S/M/L.
Assumptions noted: billing changes touch a payment provider that the team has not integrated before; treated as a known unknown.

### 2. INVEST DIAGNOSIS
- **Independent** — FAIL. The epic bundles five unrelated capabilities into one item; they have no shared build order but are glued together by the word "manage".
- **Negotiable** — PASS. The *how* is open; no solution is prescribed.
- **Valuable** — PASS (in aggregate) but misleading — "keep my information current" is a real outcome, yet it spans five different value props (security, communication preferences, payment, off-boarding) that users care about independently.
- **Estimable** — FAIL. Billing involves an un-integrated payment provider; the team cannot size that portion with confidence.
- **Small** — FAIL. Five distinct behavior areas; this is months of work, not one sprint.
- **Testable** — FAIL. "Keep my information current" has no single set of acceptance criteria — each area needs its own.

**Dominant failure: S (Small).** The epic spans five separable capability areas. Secondary failure: **E**, localized to billing.

### 3. PATTERN SELECTION
**Primary pattern: 1 — Workflow / Capability Steps.** The epic decomposes cleanly along the user's account-management surface; each area (profile, security, notifications, billing, deletion) is a vertical slice that delivers user value alone. CRUD (Pattern 6) was rejected — these aren't four operations on one entity, they are five different entities. Pattern 7 (defer qualities) doesn't apply because nothing here is a non-functional requirement bolted on.

**Sub-split: Pattern 3 — Major Effort / Spike** applied to billing only, because that one slice fails **E** on its own (un-integrated payment provider). Billing therefore becomes a spike story plus an implementation story.

### 4. RESULTING STORIES

**Story A — Edit profile information**
As a logged-in user, I want to edit my name and email, so that my profile reflects my current information.
Acceptance:
- Given a logged-in user on the profile page, when they change their name and save, then the new name is persisted and shown immediately.
- Given a user who changes their email, when they save, then a confirmation email is sent to the new address and the change is pending until confirmed.
- Given an invalid email format, when the user tries to save, then an inline validation error is shown and nothing is persisted.
Size: S.
Independence: ships alone — depends on no other story; the account settings page can launch with only this slice.

**Story B — Change password**
As a logged-in user, I want to change my password, so that I can keep my account secure.
Acceptance:
- Given a logged-in user, when they enter their current password plus a valid new password twice, then the password is updated and all other sessions are invalidated.
- Given an incorrect current password, when they submit, then an error is shown and the password is unchanged.
- Given a new password that fails the strength rules, when they submit, then the specific rule violated is shown inline.
Size: S.
Independence: ships alone — no dependency on profile, billing, or notifications.

**Story C — Manage notification preferences**
As a logged-in user, I want to choose which emails I receive, so that my inbox matches what I actually care about.
Acceptance:
- Given a logged-in user on the notifications page, when they toggle a preference off and save, then no emails of that type are sent thereafter.
- Given a user who has opted out of a category, when an event in that category occurs, then no email is generated for them.
- Given the page loads, when the user has never set preferences, then sensible defaults (all transactional on, all marketing off) are shown.
Size: S.
Independence: ships alone — purely additive; touches no other account area.

**Story D — Spike: payment provider integration**
As the team, we want to investigate integrating our payment provider for self-serve billing updates, so that we can estimate Story E with confidence.
Acceptance:
- Time-boxed to 2 days.
- Output: a written recommendation covering the provider's API for updating payment methods, PCI scope implications, sandbox availability, and a sized estimate for Story E.
- Definition of done: the team can assign a confident S/M/L to Story E.
Size: S (time-boxed spike).
Independence: ships alone — produces a document, not user-facing change; blocks only Story E.

**Story E — Update billing details**
As a logged-in user, I want to update my saved payment method, so that my billing keeps working when my card changes.
Acceptance:
- Given a logged-in user on the billing page, when they enter a new valid card and save, then the new card becomes the default and the old one is removed.
- Given a declined or invalid card, when they save, then an error from the provider is surfaced and the existing card is unchanged.
- Given a successful update, when the next invoice runs, then it charges the new card.
Size: M (estimate to be confirmed by Story D — may revise).
Independence: ships alone for the user, but build-order depends on Story D's findings.

**Story F — Delete account**
As a logged-in user, I want to delete my account, so that I can leave the product and remove my data.
Acceptance:
- Given a logged-in user, when they request deletion and confirm via a second explicit step, then their account is scheduled for deletion and they are signed out.
- Given a scheduled deletion, when the grace period (e.g. 14 days) elapses, then the account and associated personal data are permanently removed.
- Given a user within the grace period, when they log back in, then they are offered a one-click cancel-deletion.
Size: M.
Independence: ships alone — touches no other slice; can be the last thing built.

### 5. SLICE MAP
Build order (value-first): **A → B → C → D → E → F.**
- A, B, C are independent S stories with no dependencies — they can be parallelized across the team and any one can ship first.
- **D blocks E** — the only dependency in the split, and it is deliberate (it converts an unestimatable story into an estimatable one).
- F is independent and can move anywhere in the order; placed last because account deletion is the lowest-frequency action.
- **Walking skeleton MVP: Story A** — shipping just "edit profile" gives users a real, working account settings page after one sprint, with the rest layered in behind it.

### 6. QUALITY CHECK
- INVEST diagnosis names every failing criterion and the dominant one ✅
- Pattern selection explains why this pattern *and* why not the alternatives ✅
- Every resulting story has a full "As a... I want... so that..." sentence ✅
- Every story has concrete Given/When/Then acceptance criteria, not "it works" ✅
- Every story has a size; no resulting story is left at L ✅ (E is M, pending spike)
- Every story has an honest independence note ✅
- No story is split by technical layer — all six are user-facing end-to-end ✅
- The one spike (Story D) is time-boxed to 2 days ✅
- Story A is the simplest valuable slice and is sequenced first ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full deliverable | Skill stopped at story titles ("A: view, B: edit") | Step 4 forbids titles-only — every story gets a full sentence, Given/When/Then, size, and independence note |
| Split could have been written without reading the epic | Generic CRUD or generic "workflow steps" applied by reflex | The INVEST diagnosis must name the *actual* dominant failure first; the pattern follows from it |
| Stories split by technical layer (frontend story, backend story) | Decomposed by architecture, not user value | Each slice must be user-facing end-to-end; rewrite as vertical slices with a "so that" outcome |
| A resulting story has no standalone value | Split too far — INVEST **V** violated | Merge it back, or re-slice on an axis where each piece delivers value alone |
| Spike is open-ended ("research payments") | No time-box, no defined output | Spike must be time-boxed (1–2 days) with a concrete deliverable and a done definition |
| Resulting stories still can't be estimated | Split reduced size but not uncertainty | Add a Pattern 3/8 spike to isolate the unknown before implementation |
| Acceptance criteria are vague ("works correctly") | Skipped concrete Given/When/Then | Write at least one happy-path G/W/T plus an edge case that changes scope |
| Hidden dependency chain between slices | Split looked vertical but build-order is coupled | Surface every dependency in the slice map; if a story can't ship alone, the split isn't done |

---

## Quality check

- All six sections present and fully written — no section reduced to a list of titles.
- INVEST diagnosis covers all six criteria with a verdict and reason, and names the dominant failure.
- Pattern selection justifies the choice *and* dismisses the plausible alternatives.
- Every resulting story has: a full role-action-outcome sentence, concrete Given/When/Then criteria, a size, and an independence note.
- No story is split by technical layer; every slice is user-facing end-to-end.
- Any spike is time-boxed (1–2 days) with a concrete output and a done definition.
- The slice map shows build order, flags every dependency, and identifies the walking skeleton MVP.
- The output references the actual epic's specifics — not a generic profile/search example.

---

## Integration

**Standalone** — produces a complete split package alone. Optionally:
- Fed by: `pm-prd` or `pm-epic` intake (an epic that came out of a PRD), or raw backlog refinement notes.
- Feeds into: `pm-story` / `user-story` (to flesh out any resulting story further), `pm-story-map` (to arrange the resulting slices into a release sequence across the product), and sprint-planning skills (the RESULTING STORIES section drops straight into a backlog).
</invoke>
