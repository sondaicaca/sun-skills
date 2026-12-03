---
name: prd
description: "full PRD (problem, solution, stories, impl+test decisions, out-of-scope)"
---

# prd

Turn the current conversation into a **complete Product Requirements Document** — a
document an engineer could pick up and build from without a meeting. Synthesizes from
context that already exists; optionally files the result as a GitHub issue.

> **Tier B — claude-sonnet.** Synthesis and product writing. No financial or security
> reasoning.

**The job this skill exists to do well:** most PRDs are thin because they restate the
feature name in seven section headers and call it a spec. A thin PRD pushes every real
decision into the build, where it gets made inconsistently by whoever hits it first.
This skill is opinionated about *decisions* — a PRD section that doesn't resolve an
ambiguity an engineer would otherwise have to guess at is not pulling its weight. The
output is always a full document with a worked level of detail, never an outline.

---

## When to use / when not to

**Use it** whenever the conversation has converged on something to build and the user
wants it written up — "turn this into a PRD", "write the spec", "we just decided what
to build, write it up", even when they don't say "PRD".

**Don't use it** for: breaking an existing PRD into tickets (→ `user-story`), pure
discovery before a solution exists (→ `pm-discovery`), or one-line bug reports (a PRD is
overkill — just write the issue).

**Key stance — synthesize, do not interview.** The brief is the conversation. Do not
re-interview the user with a list of questions. Read what has already been said, make
the reasonable call on genuine gaps, and *state the assumption in the PRD* (in Further
Notes) so it's visible and correctable. One batched clarifying question is acceptable
only if a gap is load-bearing and truly unrecoverable from context.

---

## Workflow

**Step 1 — Read the brief from context.** Scan the conversation for: the problem, who
has it, the solution discussed, constraints, and anything explicitly ruled in or out.
If a repo is connected, explore it briefly to ground Implementation Decisions in the
real codebase. Note genuine gaps — you'll surface them as stated assumptions, not
questions.

**Step 2 — Sketch the modules.** Before writing prose, list the major modules to build
or modify. Actively look for **deep module** opportunities — a simple interface hiding
substantial functionality, rather than many shallow modules that leak complexity into
their callers. This sketch becomes the backbone of Implementation Decisions.

**Step 3 — Write the PRD.** Fill the template below, applying the per-section craft
guidance. Every section is fully written — no placeholders, no "TBD".

**Step 4 — File it (if applicable).** If a GitHub repo is connected and the user wants
it filed, submit via `gh issue create`. Otherwise deliver the markdown and tell the user
it's ready to file.

**Step 5 — Quality check.** Run the checklist. Fix any failing line before delivery.

---

## PRD craft — how to write each section so it earns its place

The difference between a thin PRD and a real one is whether each section *resolves
ambiguity*. Below, for each section: what it's for, and the failure mode it must avoid.

### Problem Statement

States the problem **from the user's perspective**, before any solution. Its job is to
make the reader feel the pain and understand who has it. A good problem statement names
the actor, the situation, the friction, and the cost of leaving it unsolved.

The failure mode is writing the solution in disguise — "users can't save their filters"
is just the feature negated. The real problem is upstream: *"Support agents re-apply the
same five or six filters dozens of times a shift; it's slow, it's error-prone, and new
agents don't know which filter combinations matter."* Write the problem so that more
than one solution could plausibly address it.

### Solution

The solution **from the user's perspective** — what changes in their experience, not how
it's built. A reader should finish this section understanding what the feature *is* and
roughly how someone uses it. Keep architecture out of it; that's Implementation
Decisions. Two or three tight paragraphs, or a short walkthrough of the primary flow.

### User Stories

A **long, extensive** numbered list in the form *"As a {actor}, I want {capability}, so
that {benefit}."* This is the section that most often comes out thin, and the most
expensive when it does — every aspect of the feature that isn't a user story is an
aspect nobody scoped.

Cover, deliberately: the primary happy path, secondary actors (admins, viewers), the
empty state (first use, nothing saved yet), editing and deleting, permissions and
sharing, error and edge cases, and how the feature behaves at scale. If a story is
missing, the behavior is undefined — and undefined behavior gets invented during the
build. Aim wide; ten to twenty stories for a real feature is normal, not excessive.
Each story's "so that" must state a genuine benefit — if you can't, the story is
probably an implementation detail wearing a costume.

### Implementation Decisions

The modules to build or modify, interface changes, architectural decisions, schema
changes, and API contracts — **at the level of modules and behaviors, never file paths
or code snippets**. Paths and line numbers couple the PRD to today's layout and rot
immediately; the PRD should survive a refactor.

For each module: name it, state its responsibility in one line, and name its interface
in terms of what goes in and what comes out. Call out where you chose a deep module
over several shallow ones, and why. Name the schema changes explicitly — a new table, a
new column, a migration — because those have blast radius. If a decision is genuinely
open, state the options and your recommendation rather than going silent.

### Testing Decisions

What makes a good test here, and which modules warrant which kind of coverage. Good
tests verify **behavior, not implementation** — they survive a refactor that keeps the
behavior. Point at prior art in the codebase if it exists ("mirror the existing inbox
filter tests"). Name the high-risk behaviors that must be covered: permissions, the
empty state, concurrent edits, anything touching a migration.

### Out of Scope

What this feature explicitly does **not** include — stated positively and specifically.
This section prevents scope creep and, just as importantly, prevents the reader from
assuming a capability that was never promised. "Not in this version: cross-team sharing
of saved views" is worth more than three paragraphs of solution prose.

### Further Notes

Anything else the builder needs: open questions, dependencies, rollout or migration
concerns, and — importantly — **every assumption you made in Step 1**. A stated
assumption is correctable; a silent one becomes a bug.

---

## Output format

Always deliver the full document, every section written. Never deliver an outline.

```
# PRD: {feature name}

## Problem Statement
{the user's problem, from the user's perspective — not the solution negated}

## Solution
{what changes in the user's experience — no architecture}

## User Stories
1. As a {actor}, I want {capability}, so that {benefit}.
2. ...
{extensive — happy path, secondary actors, empty state, edit/delete, permissions,
 errors, scale}

## Implementation Decisions
{modules to build/modify — name · responsibility · interface; schema changes;
 architectural calls; deep-module notes. No file paths, no code snippets.}

## Testing Decisions
{what makes a good test here; which modules get which coverage; prior art;
 high-risk behaviors that must be covered}

## Out of Scope
{explicitly excluded, stated specifically}

## Further Notes
{open questions, dependencies, rollout concerns, and all assumptions made}
```

---

## Worked example

**Input:** *"we've been talking through a saved-views feature for the support inbox —
turn this into a PRD"* — conversation context: a support-tool product; agents filter
the shared inbox by status, assignee, tag, channel, and priority; they rebuild the same
combinations constantly; the team lead wants new agents to start from known-good views.

# PRD: Saved Views for the Support Inbox

## Problem Statement
Support agents work the shared inbox by filtering it down to the slice they own —
typically some combination of status, assignee, tag, channel, and priority. The same
five or six combinations get rebuilt by hand dozens of times a shift: it's slow, it's
easy to get a filter subtly wrong and miss tickets, and there's no way to carry a useful
combination from one session to the next. New agents are hit hardest — they don't yet
know which filter combinations correspond to real work queues, so onboarding leans on a
teammate reciting filters over a call. The cost is measurable in handle time and in
tickets that sit unworked because nobody's filter surfaced them.

## Solution
Agents can save a filter combination as a named **view** and return to it in one click
from a list in the inbox sidebar. A view captures the full filter set and the sort
order. Agents manage their own views — create, rename, reorder, delete. Team leads can
additionally publish **shared views** that appear for everyone on the team, so a new
agent opens the inbox to "Unassigned — Billing" and "My Open — High Priority" already
waiting, instead of a blank filter bar. Selecting a view applies its filters
immediately; the agent can still adjust filters ad hoc without changing the saved view
unless they explicitly choose to update it.

## User Stories
1. As an agent, I want to save my current filter and sort combination as a named view, so that I can return to it without rebuilding it.
2. As an agent, I want my saved views listed in the inbox sidebar, so that I can switch between my work queues in one click.
3. As an agent, I want to rename a saved view, so that its label stays meaningful as my work changes.
4. As an agent, I want to reorder my saved views, so that the ones I use most are at the top.
5. As an agent, I want to delete a saved view I no longer use, so that my list stays uncluttered.
6. As an agent, I want to update an existing view to my current filters, so that I can refine a view without recreating it.
7. As an agent, I want selecting a view to apply its filters immediately, so that switching queues is instant.
8. As an agent, I want to adjust filters after selecting a view without altering the saved view, so that ad hoc exploration doesn't corrupt my saved queues.
9. As a team lead, I want to publish a shared view to my team, so that everyone works from consistent, known-good queues.
10. As a team lead, I want to edit or unpublish a shared view, so that I can keep team queues current as process changes.
11. As an agent, I want shared views visually distinguished from my personal views, so that I know which ones the team depends on.
12. As a new agent, I want shared views present on first login with no setup, so that I can start working immediately.
13. As an agent with no saved views, I want a clear empty state explaining how to create one, so that I'm not faced with a blank panel.
14. As an agent, I want a saved view that references a deleted tag or removed teammate to degrade gracefully, so that a stale view doesn't break my inbox.
15. As an agent, I want my saved views to load quickly even if I have many of them, so that the sidebar never feels slow.

## Implementation Decisions
- **SavedView module** — owns the lifecycle of a view (create, read, update, rename, reorder, delete) and ownership/visibility rules. Deep module: callers pass a filter set and a scope (`personal` or `shared`) and get back a managed view; ordering, permission checks, and visibility resolution are encapsulated, not the caller's problem.
- **ViewResolver module** — given the current user and team, returns the ordered list of views they should see (their personal views plus their team's shared views), with shared views tagged. Single interface: `resolveViews(user) → OrderedView[]`.
- **Filter serialization** — reuse the existing inbox filter representation; a view stores that representation plus sort order. Do not invent a parallel filter format — the view layer should be a thin wrapper over the filter model the inbox already uses.
- **Schema** — new `saved_views` table: id, owner_id, team_id (nullable — set when shared), name, filter_payload (serialized filter + sort), position (int, for ordering), scope, timestamps. One migration; additive only.
- **Stale-reference handling** — the ViewResolver does not validate referenced entities; the inbox applies a saved view's filters defensively and drops filter clauses pointing at deleted tags/users, surfacing a non-blocking notice. This keeps the view layer simple and the failure mode soft.
- **API** — CRUD endpoints under the existing inbox API surface; reorder is a single batched position-update call, not N calls.

## Testing Decisions
Tests verify behavior, not storage detail. Cover, at minimum: a personal view is visible
only to its owner; a shared view is visible to every team member and tagged as shared;
non-leads cannot publish or edit shared views (permission boundary — high risk);
selecting a view applies exactly its filters and sort; ad hoc filter changes after
selection do not mutate the stored view; a view with a stale reference applies the
remaining clauses and emits the notice rather than erroring; reorder persists position
for the owner only. Mirror the structure of the existing inbox filter tests for the
filter-application cases. The migration gets a forward/rollback test.

## Out of Scope
Not in this version: sharing a view with a hand-picked subset of people (only
team-wide shared views are supported); cross-team shared views; per-view notification
or unread-count badges; analytics on view usage; saved views on mobile (web inbox only).

## Further Notes
- **Assumption (from context):** "team" is the existing team entity that already scopes
  the shared inbox — shared views inherit that boundary. If teams are larger or more
  fluid than assumed, the sharing model needs revisiting.
- **Assumption:** agents have a moderate number of views (single digits to low dozens);
  the quick-load story is a guardrail, not a request for pagination.
- **Dependency:** relies on the current inbox filter representation being stable; if a
  filter-model refactor is planned, sequence it before this.
- **Open question:** when a team lead unpublishes a shared view, does it vanish for
  agents or convert to a personal copy? Recommendation: vanish, with a one-time notice —
  simpler, and shared views are the lead's to manage.

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline / sections are one line each | Skill stopped at the structural pass | Step 5 forbids shipping an outline — every section fully written, like the worked example |
| Interviewing the user with a question list | Treating the user as the brief | The conversation is the brief — synthesize; surface genuine gaps as stated assumptions in Further Notes, not as questions |
| Problem Statement is the solution negated | Skipping the real upstream problem | Write the problem so more than one solution could address it |
| User Stories list is short | Under-covering scope | Be extensive — happy path, secondary actors, empty state, edit/delete, permissions, errors, scale. Missing story = undefined behavior |
| File paths or code snippets in Implementation Decisions | Coupling the PRD to today's layout | Modules and behaviors only — the PRD must survive a refactor |
| Many shallow modules instead of a deep one | Skipped the Step 2 module sketch | Always sketch modules first; prefer a simple interface over encapsulated complexity |
| Assumptions made silently | No Further Notes discipline | Every Step 1 assumption is written into Further Notes — a stated assumption is correctable |
| Markdown produced but never filed | Forgot Step 4 | If a repo is connected and the user wants it filed, submit via `gh issue create` |

---

## Quality check

- Every section is present and fully written — no placeholders, no "TBD"
- Problem Statement is the user's problem, not the solution restated
- Solution describes the user's experience, with no architecture
- User Stories are extensive and cover empty state, permissions, edit/delete, errors, and scale
- Implementation Decisions name modules and interfaces — zero file paths, zero code snippets
- Testing Decisions name the high-risk behaviors (permissions, migrations, concurrency)
- Out of Scope is specific, not generic
- Every assumption made during synthesis appears in Further Notes
- Filed as a GitHub issue if a repo is connected and the user wanted it filed

---

## Integration

**Standalone** — produces a complete PRD from conversation context alone. Optionally:
- Fed by: `pm-discovery` (problem statement), `jtbd` (outcome statements seed User Stories).
- Feeds into: `user-story` (PRD → story breakdown), `to-issues` (PRD → GitHub issues), `pm-artifacts-suite`.
