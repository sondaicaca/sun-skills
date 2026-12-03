---
name: task-decomposer
description: "Breaks a feature or goal into ordered independently executable tasks each with acceptance criteria."
---

# task-decomposer

Break a goal or feature into **atomic, independently executable tasks** — an ordered
list where each task is small enough to finish in one sitting, testable on its own, and
has a clear acceptance criterion. The deliverable an engineer (or an agent) can execute
straight down.

> **Tier B — claude-sonnet.** Planning and decomposition.

**The job this skill exists to do well:** a vague task list is where projects quietly go
wrong — "build authentication" looks like one line on a plan and is actually a week of
undefined decisions. This skill is opinionated about *atomicity*: every task is one verb
on one noun, finishable in a session, testable in isolation, with its dependencies named.
The output is always the full ordered list with acceptance criteria — never a rough
"here's roughly what's involved."

---

## When to use / when not to

**Use it** whenever a piece of work needs to become an executable plan — "break this
into tasks", "what are the steps", "split this work", "give me a granular plan", before
any code is written.

**Don't use it** for: writing the spec or PRD that *describes* what to build
(→ `prd`, `spec-driven-dev`), product-level story slicing for a sprint (→ `user-story`),
or estimating team capacity (→ `sprint-planning`). This skill turns a known goal into
build steps.

---

## Workflow

**Step 1 — Read the goal.** Pull the feature/goal and any tech stack, constraints, or
existing-code context. Don't interview — infer and proceed.

**Step 2 — Find the seams.** Identify the natural boundaries in the work — the distinct
pieces of behavior, the layers, the integration points. Each seam is roughly a task or a
small cluster of tasks.

**Step 3 — Decompose to atoms.** Apply the atomicity rule to every task. Anything that
fails it gets split again.

**Step 4 — Order by dependency.** Name what each task depends on; sequence so nothing is
blocked when it's reached. Surface a "walking skeleton" path where possible.

**Step 5 — Estimate complexity.** 1–3 per task. Anything above 3 isn't an atom — split it.

**Step 6 — Quality check.** Run the checklist. Fix any failing line before delivery.

---

## Decomposition craft

### The atomicity rule — and why each part matters

Every task must satisfy three tests:

- **Completable in one session.** A task that spans days hides sub-tasks inside it, and
  hidden sub-tasks are the ones that get skipped or done inconsistently. One sitting =
  one unit of accountable progress.
- **Testable in isolation.** If you can't state how you'd verify the task is done
  without also building three other things, the boundary is wrong. Isolated testability
  is what lets the list be executed in any valid order and checked as it goes.
- **One verb + one noun.** "Build authentication" is a project. "Write password-hashing
  function", "Create login endpoint", "Add JWT generation" are tasks. The grammar test
  is a fast proxy for the other two — if you need "and", it's two tasks.

The reason this matters: an atomic list can be executed, parallelized, checked, and
handed off. A coarse list ("build the backend", "build the frontend") can only be
*re-planned*, which means the planning never actually happened.

### Vertical seams beat horizontal layers

Where you can, cut tasks so that a small group of them delivers something observable
end-to-end — a **walking skeleton** — rather than building a whole layer (all the
database work, then all the API work) before anything runs. Horizontal layering pushes
all the integration risk to the end; a thin vertical slice surfaces it on day one. Not
every task can be vertical, but the *first* cluster should be.

### Dependencies — name them, don't imply them

Every task names what it depends on, or "none". An unstated dependency is a task that
will block mid-execution. If a task depends on three others, look again — it may be too
coarse, or the seam is in the wrong place. The dependency graph should be mostly shallow.

### Complexity — a 1–3 scale, and what a 4 means

Rate each atom 1 (trivial), 2 (normal), 3 (substantial but still one session). There is
no 4 — a task that feels like a 4 is not an atom, it's a small project still wearing a
task's clothes. Split it before delivery.

---

## Output format

Deliver the full ordered list. Never a rough sketch.

```
# Task Breakdown: {goal}

## Build sequence
{1-2 lines: the recommended order and where the walking skeleton is}

## Tasks
Task 1: {verb} {noun}
  AC: {one testable acceptance criterion}
  Depends on: {Task N | none}
  Complexity: {1-3}

Task 2: {verb} {noun}
  ...
```

---

## Worked example

**Input:** *"break the 'add CSV export to the reports page' feature into atomic tasks"*
— context: a web app with an existing reports page that shows a filtered table; users
want to download the current view as CSV.

# Task Breakdown: CSV export on the reports page

## Build sequence
Tasks 1–3 are the walking skeleton — a hardcoded export that produces a downloadable
file end-to-end, proving the whole path works. Tasks 4–7 layer on the real data,
filters, edge cases, and polish. Task 8 is verification.

## Tasks
Task 1: Add export endpoint
  AC: a GET request to the new export route returns a CSV-typed response with a
  hardcoded two-row body and a `Content-Disposition: attachment` header.
  Depends on: none
  Complexity: 1

Task 2: Add export button
  AC: the reports page shows an "Export CSV" button that calls the endpoint and the
  browser downloads a file.
  Depends on: Task 1
  Complexity: 1

Task 3: Serialize report rows to CSV
  AC: given a list of report row objects, the serializer returns correct CSV text —
  header row, one row per object, values properly quoted and escaped.
  Depends on: none
  Complexity: 2

Task 4: Wire real report data into the endpoint
  AC: the export endpoint returns the actual report rows (via the serializer from
  Task 3) instead of the hardcoded body.
  Depends on: Task 1, Task 3
  Complexity: 2

Task 5: Apply the page's active filters to the export
  AC: exporting while filters are applied produces a CSV containing exactly the rows
  the filtered table is showing — same filter logic, not a re-implementation.
  Depends on: Task 4
  Complexity: 2

Task 6: Handle the empty result case
  AC: exporting a filtered view with zero rows produces a valid CSV with the header row
  only, not an error or an empty file.
  Depends on: Task 5
  Complexity: 1

Task 7: Name the file meaningfully
  AC: the downloaded file is named with the report name and the export date
  (e.g. `sales-report-2026-05-15.csv`), not a generic default.
  Depends on: Task 2, Task 4
  Complexity: 1

Task 8: Verify the export end-to-end
  AC: with a known filtered dataset, the downloaded CSV opens cleanly in a spreadsheet
  app, row count and values match the on-screen table, and special characters
  (commas, quotes, newlines in a cell) survive the round trip.
  Depends on: Task 5, Task 6, Task 7
  Complexity: 2

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is a rough sketch, not an executable list | Skill stopped at the seams | Step 6 forbids it — deliver the full atomic list with ACs, like the worked example |
| A task is a project ("build authentication") | Skipped the atomicity rule | One verb + one noun, one session, testable alone — split anything bigger |
| Tasks have no acceptance criterion | Treated AC as optional | Every task states one testable AC — without it, "done" is undefined |
| Horizontal-layer tasks ("build the backend") | Layered instead of sliced | The first cluster should be a vertical walking skeleton that runs end-to-end |
| Dependencies implied, not named | Loose ordering | Every task names its dependencies or "none"; a task depending on 3+ may be too coarse |
| Complexity-4 task left whole | Estimation dodge | There is no 4 — a 4 is a project; split it before delivery |

---

## Quality check

- The full ordered task list is delivered, every task with an AC — not a sketch
- Every task is one verb + one noun, completable in one session
- Every task has one testable acceptance criterion
- The first task cluster forms a walking skeleton that runs end-to-end
- Every task names its dependencies (or "none")
- Every task is complexity 1–3 — nothing left at 4+
- A build sequence is stated

---

## Integration

**Standalone** — decomposes from a feature description, a spec, or conversation context.
Optionally:
- Fed by: `prd` / `spec-driven-dev` (the spec → the goal to decompose), `user-story`
  (a story → its build tasks).
- Feeds into: `task-validator` (atomicity check before execution), `writing-plans`,
  `subagent-spec-compliance-chain` (the task list → execution).
