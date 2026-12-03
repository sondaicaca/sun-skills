---
name: make-builder
description: "Designs a complete Make.com scenario blueprint with error routes on every external-app module."
---

# make-builder

Design a **complete Make.com scenario** as a structured blueprint — the trigger → module
chain → destination, the connections it needs, and the steps to roll it out. A spec the
user can build in the Make UI or import as a JSON blueprint.

> **Runtime-agnostic** — output is a portable MAKE_SCENARIO_BLUEPRINT (JSON spec) usable with any LLM including a local model (Ollama/LM-Studio); no paid/hosted dependency. (Make.com is the named build target, not a runtime requirement; per `_tools/LOCAL-FLOOR.md` a skill that emits a portable spec has no paid floor.)

> **Tier B — claude-sonnet.** Scenario construction.

**The job this skill exists to do well:** most Make.com answers describe a chain of
modules in prose, skip the error route, and ignore the free-tier scenario cap until the
user hits it. This skill is opinionated about *the error route and the slot budget*:
every module that calls an external app gets an error handler, and the design always
respects the 2-scenario free-tier limit. The output is always the full blueprint plus
its rollout steps — never a loose description of "which apps to connect."

---

## When to use / when not to

**Use it** for any request to build, design, or fix a Make.com (Integromat) scenario —
"build a Make scenario for X", "automate this in Make", "connect these apps with Make".

**Don't use it** for: n8n workflows (→ `n8n-builder`), Zapier (→ `automation` router),
or the decision of *whether/where* to automate (→ `automation`). This skill builds the
Make artifact once Make is the chosen tool.

---

## RUNTIME ADAPTERS (per `runtime-adapter-mandate` — added 2026-06-17)

The blueprint is the owned spec (portable JSON — also maps onto n8n, the `selfhost_exit`). How it EXECUTES is a swappable adapter:

- **Rung-4 — connected Make MCP (preferred when present):** don't stop at "import this JSON." `validate_blueprint_schema`
  the design, then `scenarios_create` → `scenarios_activate` to stand up the LIVE scenario; `data-stores_create` for any
  store the chain needs; `executions_list`/`executions_get-detail` to confirm the error routes actually fire. Refer to
  tools by name (server-id prefix is session-specific). This closes the gap the audit flagged: the skill could DESIGN but
  not RUN a scenario.
- **Rung-2 — hand-off blueprint (the fallback / sovereign tier):** the existing structured MAKE_SCENARIO_BLUEPRINT +
  rollout steps the user imports manually. Used when no Make connector is present, or when the chain exceeds the
  free-tier 2-scenario / 1000-ops cap and must be staged. The blueprint is identical either way — only the build step swaps.

Same goal/trigger brief, same blueprint; the contract is engine-agnostic across Make and n8n. Improve the blueprint craft, not the Make modules.

## Workflow

**Step 1 — Lock the goal and trigger.** What should the scenario do, and what starts it?
If the trigger isn't stated, infer it: an external event → Webhook; a recurring job →
Schedule; new data in an app → Watch Records; inbound mail → Email.

**Step 2 — Check the slot budget.** The free tier allows 2 active scenarios. Before
designing a new one, confirm whether a slot is free; if both are used, the design should
either replace/extend an existing scenario or be flagged as needing a slot.

**Step 3 — Map the module chain.** Trigger → each module → destination. For every module,
state what it receives, transforms, and passes on.

**Step 4 — Add the error route.** Every module that calls an external app gets an error
handler — Make stops the scenario silently on an unhandled API failure.

**Step 5 — Write the blueprint.** A structured, blueprint-first spec (portable as JSON),
with connections referenced by name.

**Step 6 — Quality check.** Run the checklist. Fix any failing line before delivery.

---

## Make build craft

### Core concepts

- **Trigger** — the first module: Webhook · Schedule · Watch Records · Email · RSS.
- **Modules** — the chain: HTTP · JSON · Iterator · Router · Filter · Gmail · Google
  Sheets · Airtable · Notion · Slack · Claude. Each receives a bundle, acts, passes on.
- **Connections** — credentials pre-stored in Make, referenced by name — never inline.
- **Blueprint** — Make scenarios export as JSON. Design blueprint-first so the scenario
  is portable and survives a rebuild.

### Why design within the slot budget

The free tier caps you at **2 active scenarios**. A design that needs a third scenario
isn't free — and discovering that after building it wastes the build. So the slot budget
is a design constraint, not an afterthought: prefer one scenario with a Router over two
separate scenarios, and if the chain genuinely needs more, say so up front and name what
gets replaced. Check slot usage before building, not after.

### Why the error route is non-negotiable

When a module's external API call fails and there's no error handler, Make **stops the
scenario silently** — the run just ends, and unless someone is watching the execution
log, nobody knows. Every module that calls an external app gets an error route: a
notification, a retry with a break, or a path to a fallback. The rule, same as any
automation: a failure must produce a signal a human will see.

### Blueprint-first, connections by name

Design the blueprint before clicking around the Make UI — the blueprint is the portable
artifact; the UI state is not. And connections are referenced by name (the user wires
the actual credential in Make once); a blueprint with an inline secret is both unsafe and
non-portable.

---

## Output format

Deliver the full blueprint plus rollout steps.

```
## Make.com Scenario: {name}

### Slot budget
{free / needs a slot — and what to do about it}

### Scenario blueprint
Trigger: {module} — {config}
  ↓
Module 2: {module} — {receives → does → emits}
  ↓ (error route: {handler})
Module 3: ...

### Module list
{each module, numbered, with its role}

### Connections required
{each connection by name + app}

### Rollout steps
{ordered steps to build and activate it in Make}
```

---

## Worked example

**Input:** *"build a Make.com scenario that checks an RSS feed each hour and posts new
items to Slack"* — trigger inferred: Schedule (a recurring job).

## Make.com Scenario: Hourly RSS → Slack digest

### Slot budget
Assumes 1 free scenario slot. This is a single scenario — no Router needed — so it fits
the free tier as long as one of the 2 slots is open. If both slots are in use, the
cheapest move is to fold this into an existing Schedule-triggered scenario via a Router
rather than upgrading the plan.

### Scenario blueprint
```
Trigger: Schedule — every 1 hour
  ↓
Module 1: RSS · Watch RSS feed items
  config: feed URL; "max number of returned items" set so a backlog doesn't flood
  receives: nothing (trigger) → emits: each new feed item as a bundle
  ↓
Module 2: Filter — "only new since last run"
  Make's RSS module tracks last-seen; this filter is a guard for items missing a date
  ↓
Module 3: Slack · Create a message
  channel: #feed-watch
  text: "{{title}} — {{link}}"
  receives: a feed-item bundle → posts one Slack message per item
  ↓ (error route: Module 4)
Module 4: Slack · Create a message  [ERROR HANDLER on Module 3]
  channel: #automation-alerts
  text: "⚠️ RSS→Slack scenario failed posting an item — check the Slack connection."
```

### Module list
1. **Schedule trigger** — fires the scenario every hour.
2. **RSS · Watch feed items** — pulls new items since the last run; one bundle per item.
3. **Filter** — drops anything without a valid publish date (guards against re-posting).
4. **Slack · Create a message** — posts each new item to `#feed-watch`.
5. **Slack · Create a message (error handler)** — on a failure of module 4, posts to
   `#automation-alerts` so a broken run is seen, not silently dropped.

### Connections required
- `Slack connection` — Slack app with `chat:write` to `#feed-watch` and `#automation-alerts`.
- (RSS needs no connection — it's a public feed URL.)

### Rollout steps
1. Confirm a free scenario slot (or pick the existing scenario to extend with a Router).
2. Create the scenario; add the Schedule trigger set to every 1 hour.
3. Add the RSS "Watch feed items" module; paste the feed URL; cap returned items so the
   first run doesn't post the whole backlog.
4. Add the Filter, then the Slack module; map `title` and `link` into the message text.
5. Right-click the Slack module → add an error handler → second Slack module to
   `#automation-alerts`.
6. Run once manually to verify, then activate. Export the blueprint JSON and save it.

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is a loose "connect these apps" description | Skill stopped at the idea | Step 6 forbids it — deliver the full blueprint, module list, connections, and rollout steps |
| No error route on an external-app module | Happy-path-only design | Every external-app module gets an error route — Make stops silently on an unhandled failure |
| Design needs a 3rd scenario, discovered late | Skipped the slot-budget check | Check the 2-scenario free-tier cap at Step 2; prefer one scenario with a Router |
| Connections inlined as secrets | Convenience over safety/portability | Connections referenced by name; the blueprint stays portable and safe |
| No blueprint export step | Treated the UI state as the artifact | Design blueprint-first and include "export the blueprint" in rollout — the UI state is not portable |
| Trigger doesn't match the goal | Didn't infer the trigger type | Recurring → Schedule; external event → Webhook; new data → Watch Records; mail → Email |

---

## Quality check

- The full blueprint is delivered — trigger → module chain → destination, plus module list, connections, rollout steps
- Exactly one trigger, and it matches the goal (Schedule / Webhook / Watch / Email / RSS)
- Every external-app module has an error route that surfaces failures to a human
- The design fits the 2-scenario free-tier cap, or explicitly flags the slot need
- Connections are referenced by name — no inline secrets
- Rollout steps include exporting the blueprint JSON
- Each module states what it receives, transforms, and emits

---

## Integration

**Standalone** — produces the complete scenario blueprint from a goal. Optionally:
- Fed by: `automation` (router that picks Make.com as the tool).
- Feeds into: the user's Make.com account (build from the blueprint, or import the JSON).
