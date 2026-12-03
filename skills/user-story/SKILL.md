---
name: user-story
description: "independently-deliverable stories w/ BDD acceptance criteria + DoD"
---

# user-story

Break a feature — from a PRD, a description, or the conversation — into a set of
**independently-deliverable user stories**, each with BDD acceptance criteria a
developer and a tester can both work from without a meeting.

> **Tier B — claude-sonnet.** Decomposition and product writing.

**The job this skill exists to do well:** most story breakdowns fail in one of two
ways — they slice *horizontally* (a "build the database table" ticket that delivers
nothing a user can see), or they write happy-path-only acceptance criteria that leave
every failure case undefined. This skill is opinionated about *shippable slices* and
*testable criteria*: every story delivers user-visible value on its own, and every story
carries at least one negative scenario. The output is always the full set of cards with
complete criteria — never a bare list of titles.

---

## When to use / when not to

**Use it** when a feature needs to become sprint-ready work — "break this PRD into
stories", "turn the spec into tickets", "write acceptance criteria for this", even when
the user just describes a feature and wants it decomposed.

**Don't use it** for: writing the PRD itself (→ `prd`), sizing a sprint's capacity
(→ `sprint-planning`), or filing the stories as issues (→ `to-issues` — this skill
produces the stories, that one files them).

---

## Workflow

**Step 1 — Read the source.** From a PRD, pull: user segments, the User Stories section,
Implementation Decisions, and Out of Scope. From a plain description or conversation,
identify the same things yourself. Out of Scope matters — it tells you where *not* to
generate stories.

**Step 2 — Slice into vertical, independent stories.** Apply INVEST (below). The test
that catches the most mistakes: *can this story ship on its own and have a user notice?*
If not, it's a horizontal slice — reshape it.

**Step 3 — Write the story cards.** `As a {actor}, I want {capability}, so that
{outcome}.` The outcome must be a real benefit, not a restatement of the capability.

**Step 4 — Write BDD acceptance criteria.** 3–5 Given/When/Then scenarios per story,
including **at least one negative or error scenario**. These are the contract between
dev and test.

**Step 5 — Add metadata.** Priority (MoSCoW), effort (S/M/L/XL), dependencies,
definition of done. Split any XL before delivery.

**Step 6 — Quality check.** Run the checklist. Fix any failing line before delivery.

---

## Story craft

### INVEST — and why each letter is load-bearing

A good story is **I**ndependent, **N**egotiable, **V**aluable, **E**stimable,
**S**mall, **T**estable. The two that get violated most:

- **Independent** — it can ship without waiting on another story. Hidden coupling is
  the silent killer of sprint plans: a story that "just needs the API story first" isn't
  independent, it's a phase. If two stories must ship together, they're one story, or
  the boundary is in the wrong place.
- **Valuable** — a user (or a clearly-named internal actor) is better off the moment it
  ships. This is what forces vertical slices. "Add the `saved_views` table" is not
  valuable to anyone until three more tickets land. "An agent can save and reopen one
  view" cuts through every layer — schema, API, UI — and a user notices immediately.

**Negotiable / Estimable / Small / Testable** keep it sprint-shaped: scope can flex
under pressure, the team can size it, it fits one sprint, and "done" is objectively
checkable.

### Vertical vs horizontal — the slice test

A horizontal slice is organized by *technical layer* (database / API / UI). A vertical
slice is organized by *user-visible capability* and cuts through every layer it needs.
Always slice vertically. If a feature is too big for one vertical story, split it into
*thinner vertical* stories — by sub-capability, by actor, by happy-path-then-edge-cases
— never into horizontal layers.

A useful split axis: ship the **walking skeleton** first (the thinnest end-to-end path
that works), then layer richness onto it as separate stories.

### Writing acceptance criteria that hold

Given/When/Then is a contract, so it has to be concrete:

- **Given** — a specific, reachable precondition ("an agent with two saved views"), not
  a vague state ("the system is ready").
- **When** — exactly one action.
- **Then** — an observable, checkable outcome — what the actor sees or what the system
  guarantees, not an implementation detail.

Every story gets **at least one negative scenario** — the permission denial, the empty
state, the stale reference, the conflicting edit. Happy-path-only criteria are why
"done" stories come back broken: the failure behavior was never specified, so it was
never built.

### Metadata that earns its place

- **Priority (MoSCoW)** — Must / Should / Could / Won't-this-time. Be honest; if
  everything is Must, nothing is.
- **Effort (S/M/L/XL)** — relative sizing. **Any XL must be split before delivery** —
  XL is not an estimate, it's an admission the story is still a phase.
- **Dependencies** — name them explicitly. If a story has hard dependencies on two
  others, re-examine the slice.
- **Definition of done** — concrete and shared: e.g. *tests pass · code reviewed ·
  acceptance criteria demoed · deployed to staging.*

---

## Output format

Deliver the full set. Every story complete — never a list of titles.

```
# User Stories: {feature name}

## Story {N} — {short title}
**Card:** As a {actor}, I want {capability}, so that {outcome}.

**Acceptance criteria:**
- Scenario: {happy path name}
  Given {precondition} / When {action} / Then {outcome}
- Scenario: {another path}
  Given ... / When ... / Then ...
- Scenario: {negative/error — required}
  Given ... / When ... / Then ...

**Priority:** {MoSCoW}  ·  **Effort:** {S/M/L/XL}  ·  **Depends on:** {stories or none}
**Definition of done:** {concrete, shared checklist}
```

---

## Worked example

**Input:** *"break the saved-views feature into independently-deliverable user stories
with acceptance criteria"* — source: the Saved Views PRD (agents save inbox filter
combinations as named views; team leads publish shared views; personal CRUD; graceful
handling of stale references).

# User Stories: Saved Views for the Support Inbox

## Story 1 — Save and reopen a personal view (walking skeleton)
**Card:** As an agent, I want to save my current filter and sort combination as a named view and reopen it, so that I don't rebuild my work queue from scratch.

**Acceptance criteria:**
- Scenario: Save a view
  Given an agent has applied a filter and sort to the inbox / When they save it with the name "My Open — Billing" / Then the view appears in their sidebar view list.
- Scenario: Reopen a view
  Given an agent has a saved view / When they select it / Then the inbox immediately shows exactly that view's filters and sort order.
- Scenario: Duplicate name (negative)
  Given an agent already has a view named "My Open — Billing" / When they try to save another with the same name / Then the save is rejected with a clear message and the existing view is unchanged.

**Priority:** Must · **Effort:** M · **Depends on:** none (this is the skeleton)
**Definition of done:** tests pass · code reviewed · acceptance criteria demoed · deployed to staging

## Story 2 — Manage personal views (rename, reorder, delete)
**Card:** As an agent, I want to rename, reorder, and delete my saved views, so that my view list stays meaningful and uncluttered.

**Acceptance criteria:**
- Scenario: Rename
  Given an agent has a saved view / When they rename it / Then the new name shows everywhere the view appears.
- Scenario: Reorder
  Given an agent has three saved views / When they move the third to the top / Then the new order persists across sessions for that agent only.
- Scenario: Delete
  Given an agent has a saved view / When they delete it / Then it is removed from their sidebar and does not reappear on reload.
- Scenario: Delete the currently-active view (negative)
  Given the agent is currently viewing a saved view / When they delete it / Then the inbox falls back to the default unfiltered view rather than showing an error or an empty screen.

**Priority:** Must · **Effort:** M · **Depends on:** Story 1
**Definition of done:** tests pass · code reviewed · acceptance criteria demoed · deployed to staging

## Story 3 — Update a view to current filters
**Card:** As an agent, I want to update an existing view to my current filters, so that I can refine a queue without recreating it — and so ad hoc tweaks don't silently change it.

**Acceptance criteria:**
- Scenario: Explicit update
  Given an agent has selected a saved view and then changed the filters / When they choose "Update this view" / Then the saved view now stores the new filters and sort.
- Scenario: Ad hoc change is not saved (negative)
  Given an agent has selected a saved view and changed the filters / When they switch to another view without choosing "Update" / Then the original view is unchanged when they return to it.

**Priority:** Should · **Effort:** S · **Depends on:** Story 1
**Definition of done:** tests pass · code reviewed · acceptance criteria demoed · deployed to staging

## Story 4 — Empty state for a new agent
**Card:** As an agent with no saved views, I want a clear prompt explaining how to create one, so that I'm not faced with a blank panel.

**Acceptance criteria:**
- Scenario: First use
  Given an agent has no personal views and no shared views apply to them / When they open the inbox sidebar / Then they see a short explanation and a visible way to create their first view.
- Scenario: Empty state clears
  Given the empty-state prompt is showing / When the agent saves their first view / Then the prompt is replaced by the view list.

**Priority:** Should · **Effort:** S · **Depends on:** Story 1
**Definition of done:** tests pass · code reviewed · acceptance criteria demoed · deployed to staging

## Story 5 — Team lead publishes a shared view
**Card:** As a team lead, I want to publish a shared view to my team, so that everyone works from consistent, known-good queues.

**Acceptance criteria:**
- Scenario: Publish
  Given a team lead has a view / When they publish it to their team / Then every member of that team sees it in their sidebar, visually marked as shared.
- Scenario: Edit and unpublish
  Given a team lead has a published shared view / When they edit or unpublish it / Then the change propagates to all team members on next load.
- Scenario: Non-lead cannot publish (negative)
  Given an agent who is not a team lead / When they attempt to publish or edit a shared view / Then the action is unavailable and any direct attempt is rejected.

**Priority:** Must · **Effort:** L · **Depends on:** Story 1
**Definition of done:** tests pass · code reviewed · acceptance criteria demoed · deployed to staging

## Story 6 — Shared views present on first login
**Card:** As a new agent, I want my team's shared views already present when I first log in, so that I can start working without setup.

**Acceptance criteria:**
- Scenario: First login
  Given a team has published shared views / When a newly-added agent opens the inbox for the first time / Then those shared views are already in their sidebar, marked as shared, with no setup step.
- Scenario: No shared views (negative)
  Given a team has published no shared views / When a new agent logs in / Then they see the empty state from Story 4 rather than a broken or blank panel.

**Priority:** Should · **Effort:** S · **Depends on:** Story 5
**Definition of done:** tests pass · code reviewed · acceptance criteria demoed · deployed to staging

## Story 7 — Stale references degrade gracefully
**Card:** As an agent, I want a saved view that references a deleted tag or removed teammate to still work, so that a stale view never breaks my inbox.

**Acceptance criteria:**
- Scenario: Stale clause dropped
  Given an agent has a view filtering on a tag that was later deleted / When they select the view / Then the inbox applies the remaining valid filters and shows a non-blocking notice that one filter was dropped.
- Scenario: All clauses stale (negative)
  Given every filter clause in a saved view now references a deleted entity / When the agent selects it / Then the inbox shows the default unfiltered view with a clear notice, never an error screen.

**Priority:** Should · **Effort:** M · **Depends on:** Story 1
**Definition of done:** tests pass · code reviewed · acceptance criteria demoed · deployed to staging

*Sequencing note:* Story 1 is the walking skeleton — ship it first. Stories 2–4 and 7
layer richness onto personal views and can ship in any order. Stories 5–6 are the
shared-views increment and can run in parallel once Story 1 lands. No XL stories;
Story 5 (L) was checked and holds as one vertical slice because publish/edit/unpublish
share one permission boundary.

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is a list of titles, not full cards | Skill stopped at decomposition | Step 6 forbids it — every story ships with full acceptance criteria and metadata, like the worked example |
| Horizontal-layer stories ("add the table", "build the API") | Technical decomposition instead of user-value decomposition | Every story is a vertical slice that delivers user-visible value — apply the slice test |
| Happy-path-only acceptance criteria | Happy-path bias | Every story carries ≥1 negative scenario — permission denial, empty state, stale data, conflict |
| Stories that can't ship alone | Hidden coupling | Apply the Independent test: ship without any other story? If not, reshape the slice or merge |
| Vague Given/When/Then | Abstract preconditions and outcomes | Given is specific and reachable; When is one action; Then is observable |
| XL story left whole | Estimation failure | Any XL is split before delivery — XL means it's still a phase |
| No definition of done | Vague completion | Concrete, shared DoD on every story |

---

## Quality check

- Every story is a full card — acceptance criteria + metadata, not just a title
- Every story is a vertical slice that delivers user-visible value on its own
- Every story passes the Independent test, or its dependency is named and minimal
- Every story has ≥1 negative/error scenario
- Given/When/Then are concrete: specific precondition, one action, observable outcome
- No XL stories remain — all split
- Every story has priority, effort, dependencies, and a definition of done
- Out-of-scope items from the source were NOT turned into stories

---

## Integration

**Standalone** — works from a PRD, a feature description, or conversation context.
Optionally:
- Fed by: `prd` (the PRD's User Stories and Implementation Decisions seed the breakdown).
- Feeds into: `to-issues` (stories → GitHub issues), `tdd` / `testing-strategy`
  (acceptance criteria → test specs), `sprint-planning` (sized stories → sprint scope).
