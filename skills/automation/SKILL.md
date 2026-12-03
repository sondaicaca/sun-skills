---
name: automation
description: "Picks n8n/Make/Zapier across four axes and produces a node-by-node workflow spec."
---

# automation

Turn a one-line automation goal into a **complete, builder-ready workflow package**: an explicit platform recommendation (n8n vs Make.com vs Zapier) with a worked rationale across cost / vendor lock-in / runtime / scale, the workflow spec node-by-node, the handoff payload for the chosen builder skill, and a risks-and-safeguards review. Standalone — produces the full package alone, then dispatches to the chosen builder for assembly.

> **Tier B — claude-sonnet.** Construction + comparison reasoning. No financial or security policy reasoning.

**The job this skill exists to do well:** most automation guidance is thin because it either (a) defaults to whatever tool the asker named first, or (b) lists pros/cons in the abstract without ever picking. This skill is opinionated about the *choice*: every recommendation is grounded in four axes (cost at the user's volume, vendor lock-in / portability, runtime model and reliability, scale and complexity ceiling), then committed to with a one-line verdict the user can act on. If the output could have been written without knowing the specific goal, trigger, apps, volume, and budget, the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants an automation/workflow built and the platform is undecided, or the user has named a tool but the choice deserves a sanity check, or they want to connect apps with a trigger and a chain of actions — even casually ("automate this", "every time X happens do Y", "build me a workflow").

**Don't use it** for: standalone n8n node-building when the platform is already locked in and the user just wants the workflow JSON (→ `n8n-builder` direct) · standalone Make.com scenario JSON (→ `make-builder` direct) · inserting a Claude/LLM call inside an existing workflow (→ `ai-agent-node`) · building an MCP server (→ `mcp-builder`) · browser automation as the primary mechanism (→ `browser-automation` or `playwright-scripted`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: goal, trigger, apps, volume, budget, hosting, ai_in_loop. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on missing `volume` — default to *low* (<100/day) and note the assumption. Never stall on `hosting` — default to *either* and let the platform-choice axis decide.

**Step 2 — Score the four axes.** Before recommending, write a short line for each axis (cost, vendor lock-in, runtime, scale) at the user's specific volume and budget. The axes are the spine of the recommendation — see *Platform-choice craft*.

**Step 3 — Commit to one platform.** A two-way tie is allowed only when the axes genuinely split; otherwise pick one and say why the runner-up lost. Hedging is failure.

**Step 4 — Spec the workflow node-by-node.** Trigger → enrichment / branching / loops → terminal actions. Every node names its app, the operation, the key input fields, and what it emits. Mark error paths explicitly.

**Step 5 — Emit the builder handoff.** A YAML block the chosen builder skill (`n8n-builder`, `make-builder`, or a Zapier inline spec) can consume directly to assemble the actual workflow JSON / scenario / Zap.

**Step 6 — Risks & safeguards + quality check.** Authentication scope, rate limits, retry/backoff, idempotency on the trigger, secret handling. Run the checklist. If any line fails, fix before delivery — never ship a package that fails its own checklist.

---

## Platform-choice craft

This is what separates a deep recommendation from a thin one. Score every recommendation against four axes, at the user's specific volume and budget — generic comparisons fail because the right answer flips at different volumes.

### Axis 1 — Cost at the user's volume

The pricing model differs by orders of magnitude depending on shape:

| Platform | Pricing unit | Free tier | Pain point |
|---|---|---|---|
| **n8n (self-hosted)** | server cost only | unlimited executions | you operate the server |
| **n8n Cloud** | per execution, with workflow caps | 5k executions/mo (Starter ~$20) | execution count, not steps |
| **Make.com** | per "operation" (≈ one module run) | 1,000 ops/mo free, then ~$9/10k ops | branches and loops multiply ops fast |
| **Zapier** | per "task" (≈ one action) | 100 tasks/mo free, then ~$20+ for 750 | filters consume tasks; multi-step Zaps eat budget |

**Rule of thumb:** at ≥10k runs/mo where each run has ≥5 steps, Zapier becomes expensive fast; Make becomes mid; n8n self-hosted is nearly free in marginal cost. At ≤500 runs/mo simple Zaps, Zapier's free/starter tier is the cheapest by time-to-build.

### Axis 2 — Vendor lock-in / portability

- **n8n** — JSON workflow is yours, runs on your server, open source core (fair-code license). Highest portability.
- **Make.com** — proprietary scenario format, runs only on Make. You can export blueprints but they don't run elsewhere.
- **Zapier** — most locked-in. No meaningful export. Migration off Zapier is a rebuild.

If the workflow encodes critical business logic the org needs to own → n8n. If it's marketing-team plumbing that may be retired in 6 months → lock-in matters less.

### Axis 3 — Runtime / reliability

- **n8n** — long-running workflows fine (minutes+), good for batch loops, real branching, sub-workflows. Self-hosted means you own uptime.
- **Make.com** — strong on branching, routers, iterators, error handlers. Visual debugger is best-in-class. 40-min execution cap per scenario run on most plans.
- **Zapier** — designed for short linear chains. Hard caps on payload size, step count, and runtime. Excellent uptime, weakest at complex branching.

If the workflow has loops, branches, aggregations, or >10 steps → n8n or Make, not Zapier.

### Axis 4 — Scale / complexity ceiling

- **n8n** — highest ceiling. Custom code nodes, queue mode, multiple workers. Genuine programming environment.
- **Make.com** — strong middle. Visual logic handles ~80% of complex flows without code; custom apps via SDK for the rest.
- **Zapier** — lowest ceiling by design. "Code by Zapier" exists but is an escape hatch, not the architecture.

If the workflow may grow into a service the team depends on for years → n8n. If it's a fixed-scope integration that won't evolve → Make or Zapier are fine.

### The decision matrix (apply in order)

1. **Is there an LLM step in the loop?** → All three support it, but n8n has the richest LangChain / agent nodes, then Make with the Claude/OpenAI modules, then Zapier with its AI actions. Tilt toward n8n for agent-style flows.
2. **Is self-hosting acceptable AND volume ≥5k runs/mo AND complexity ≥5 steps?** → n8n self-hosted wins on cost + control.
3. **Is the team non-technical AND the workflow is ≤5 linear steps AND volume <500/mo?** → Zapier wins on time-to-build.
4. **Everything else (the broad middle)** → Make.com is the default. Visual debugger + branching + reasonable pricing covers most real-world automations.

### One verdict, one runner-up

The recommendation section always names exactly **one** chosen platform and **one** runner-up, with one line on why the runner-up lost. Three-way listings are a hedge — pick.

---

## Workflow-spec craft

Spec each node with five fields, in this order:

1. **Node label** — `[01-trigger]`, `[02-enrich]`, `[03-branch]`, etc.
2. **App + operation** — `HubSpot → On New Form Submission` or `Slack → Send Message to Channel`
3. **Inputs** — the exact fields read (with where they came from: `{{trigger.email}}`, `{{02-enrich.company_name}}`)
4. **Outputs** — what fields downstream nodes can reference
5. **Error path** — what happens on failure (retry N times, route to error channel, halt + alert)

A node missing the error path is the most common production-failure cause. Add one to every node — even if it's "retry 3x then alert".

### Branching, looping, idempotency

- **Branches** — name the condition explicitly (`if {{lead.score}} >= 80`). Don't rely on the visual diagram to carry the logic; the spec must read alone.
- **Loops** — state the iteration source and the per-item action. State the max iteration count — unbounded loops are the #1 way Make/Zapier operation budgets get burned overnight.
- **Idempotency** — for any trigger that could fire twice on the same event (webhooks especially), name the dedup key (`hubspot.contact.id`, `stripe.event.id`) and where dedup happens.

---

## Output format

Always deliver all six sections, in this order. Never deliver an outline in place of the full package.

```
## AUTOMATION PACKAGE — [name]

### 1. BRIEF
Goal · Trigger · Apps · Volume · Budget · Hosting · AI-in-loop

### 2. PLATFORM RECOMMENDATION
Verdict: **[n8n | Make.com | Zapier]** — one-line because.
- Cost at volume: [line]
- Vendor lock-in: [line]
- Runtime / reliability: [line]
- Scale / complexity ceiling: [line]
Runner-up: **[platform]** — why it lost: [line]

### 3. WORKFLOW SPEC
[01-trigger] App → Op | Inputs | Outputs | Error path
[02-...]    ...
...
[N-terminal] App → Op | Inputs | Outputs | Error path

### 4. BUILDER HANDOFF
Dispatch → `[builder-skill]` with this payload:
```yaml
workflow_spec:
  platform: ...
  trigger: { ... }
  nodes: [ ... ]
  error_strategy: ...
```

### 5. RISKS & SAFEGUARDS
Auth scopes · Rate limits · Retry/backoff · Idempotency key · Secret handling

### 6. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"every time a customer fills our HubSpot demo form, enrich their company with Clearbit, post to a Slack channel, and add a row to our Google Sheet — pick the right tool and build it"* — apps: HubSpot, Clearbit, Slack, Google Sheets; volume: ~80 form fills/day (~2,400/mo); budget: low (<$30/mo); hosting: either; ai_in_loop: false.

### 1. BRIEF
Goal: enrich every HubSpot demo-form submission with Clearbit company data, notify a Slack channel, log the row to a Google Sheet · Trigger: HubSpot form submission webhook · Apps: HubSpot, Clearbit, Slack, Google Sheets · Volume: ~2,400 runs/mo · Budget: <$30/mo · Hosting: either · AI-in-loop: no

### 2. PLATFORM RECOMMENDATION
**Verdict: Make.com** — at ~2,400 runs/mo with 4 ops per run (~9,600 ops/mo) on a 4-step linear flow with one enrichment branch, Make's Core plan (~$10.59/mo for 10,000 ops) lands inside the budget with headroom, has native HubSpot + Clearbit + Slack + Sheets modules, and ships the visual debugger that makes form-submission edge cases (empty fields, duplicate submits) tractable.

- **Cost at volume:** ~9,600 ops/mo on Make Core = ~$10.59/mo. Same flow on Zapier = ~9,600 tasks/mo → Pro plan ~$49/mo (over budget). n8n Cloud Starter $20 covers 5k executions, but executions ≈ runs (2,400), so it fits too at ~$20/mo. Make wins on price among the hosted options.
- **Vendor lock-in:** Make blueprints are proprietary, but the workflow is straightforward enough that a rebuild on n8n later is ~2 hours if priorities change. Lock-in cost is low for this scope.
- **Runtime / reliability:** Linear 4-step flow with one enrichment lookup — well under Make's 40-minute execution cap and within their reliability SLA. No long-running concerns.
- **Scale / complexity ceiling:** If this grows into multi-branch lead-routing or sub-workflows for SDR assignment in 6 months, Make handles it; if it grows to >20k ops/mo it gets expensive — at that point migrate to n8n self-hosted.

**Runner-up: n8n Cloud Starter ($20/mo)** — lost because (a) Make is cheaper at this volume, (b) the visual debugger is decisively better for form-edge-case triage, and (c) there's no self-hosting team appetite signaled in the brief. n8n becomes the right answer the moment ops exceed ~20k/mo OR the team wants to own the runtime.

### 3. WORKFLOW SPEC

```
[01-trigger]  HubSpot → Watch Form Submissions
              Inputs:   form_id = "demo-request-v2"
              Outputs:  contact.email, contact.first_name, contact.last_name,
                        contact.company, contact.id, submitted_at
              Error:    Make-native retry 3x w/ 30s backoff; on final failure
                        → Slack #ops-alerts "HubSpot trigger down"

[02-dedup]    Make → Data Store → Check & Insert (key: contact.id)
              Inputs:   key = {{01.contact.id}}
              Outputs:  is_new (boolean)
              Error:    if data store unreachable → bypass dedup, continue
                        (better to double-notify than to drop a lead)

[03-branch]   Make → Router
              Condition: {{02.is_new}} == true → continue
                         {{02.is_new}} == false → halt (already processed)
              Error:    n/a

[04-enrich]   Clearbit → Company → Find Company by Domain
              Inputs:   domain = derived from {{01.contact.email}} split("@")[1]
              Outputs:  company.name, company.industry, company.employees,
                        company.estimated_arr, company.tech_stack
              Error:    retry 2x w/ 10s backoff; on final failure → set
                        enrichment.status = "not_found", continue
                        (do not block notification on enrichment miss)

[05-notify]   Slack → Send Message → channel: #new-demos
              Inputs:   text = formatted block with:
                        - {{01.contact.first_name}} {{01.contact.last_name}}
                        - {{01.contact.email}}
                        - {{04.company.name}} | {{04.company.industry}} |
                          {{04.company.employees}} employees
                        - HubSpot deeplink: hubspot.com/contacts/{{01.contact.id}}
              Outputs:  slack.message_ts
              Error:    retry 3x w/ 30s backoff; on final failure → write
                        local error log row to Sheet column "notify_failed"

[06-log]      Google Sheets → Add Row → spreadsheet: "Demo Pipeline 2026"
              Inputs:   submitted_at, email, name, company, industry,
                        employees, slack.message_ts, enrichment.status
              Outputs:  sheets.row_id
              Error:    retry 3x w/ 30s backoff; on final failure → Slack
                        #ops-alerts "Sheets log down for {{01.contact.id}}"
```

### 4. BUILDER HANDOFF

Dispatch → **`make-builder`** with this payload:

```yaml
workflow_spec:
  platform: make.com
  scenario_name: "HubSpot Demo → Clearbit → Slack + Sheet"
  trigger:
    module: hubspot.watch_form_submissions
    config:
      form_id: demo-request-v2
      schedule: instant   # webhook-style
  nodes:
    - id: 02-dedup
      module: data_store.check_and_insert
      key_template: "{{01.contact.id}}"
      fail_open: true
    - id: 03-branch
      module: router
      routes:
        - filter: "{{02.is_new}} = true"
          continue_to: 04-enrich
        - filter: "{{02.is_new}} = false"
          continue_to: HALT
    - id: 04-enrich
      module: clearbit.company_find_by_domain
      input:
        domain: "{{split(01.contact.email; '@')[2]}}"
      error: { retries: 2, backoff_s: 10, on_fail: continue, set: { enrichment.status: "not_found" } }
    - id: 05-notify
      module: slack.post_message
      channel: "#new-demos"
      blocks_template: "<see node spec above>"
      error: { retries: 3, backoff_s: 30, on_fail: log_to_sheet_column, column: notify_failed }
    - id: 06-log
      module: gsheets.add_row
      spreadsheet: "Demo Pipeline 2026"
      worksheet: "2026 Inbound"
      column_mapping: { submitted_at: A, email: B, name: C, company: D, industry: E, employees: F, slack_ts: G, enrichment_status: H }
      error: { retries: 3, backoff_s: 30, on_fail: slack_alert, channel: "#ops-alerts" }
  error_strategy:
    default_retries: 3
    default_backoff_s: 30
    dead_letter: slack:#ops-alerts
  estimated_ops_per_run: 4
  estimated_runs_per_month: 2400
```

### 5. RISKS & SAFEGUARDS

- **Auth scopes** — HubSpot: contacts.read + forms.read (not write); Clearbit: company-API only; Slack: chat:write to #new-demos and #ops-alerts; Sheets: edit on the single named spreadsheet. Minimum scopes; no broad admin tokens.
- **Rate limits** — Clearbit free tier is rate-limited (~600 req/min); at 80 runs/day this is irrelevant. HubSpot webhook is push-based, no polling cost.
- **Retry/backoff** — every external call has 2–3 retries with backoff. Enrichment fails open (continue without enrichment); notify and log fail to dead-letter.
- **Idempotency key** — `contact.id` deduped in node [02] via Make Data Store. A double-fired webhook will not double-notify.
- **Secret handling** — Clearbit + HubSpot + Slack + Sheets credentials all stored in Make connections (encrypted at rest by Make); no secrets in scenario JSON; rotate every 90 days.
- **Cost guardrail** — ops cap monitoring: alert at 7,500 ops/mo (75% of plan) to catch a runaway loop or webhook storm before the bill spikes.

### 6. QUALITY CHECK
- Brief captures all 7 input-contract fields ✅
- Recommendation names exactly ONE platform + ONE runner-up ✅
- All 4 axes scored with user-specific numbers (not generic) ✅
- Every node has app + operation + inputs + outputs + error path ✅
- Idempotency key named and placed in the spec ✅
- Builder handoff payload is the actual YAML the builder consumes ✅
- Risks section names auth scopes, rate limits, retry, secrets ✅
- One CTA = one dispatch (no "you could also try…" hedging) ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the brief or the recommendation | Step 6 forbids shipping an outline — always produce all 6 sections fully written |
| Recommendation lists pros/cons without picking | Hedging instead of choosing | Step 3 commits to one platform; runner-up gets one line on why it lost |
| Recommendation could have been written without knowing volume/budget | Generic comparison instead of input-specific | Every axis line must reference the user's actual volume, budget, and apps |
| Defaults to whatever tool the user named first | Anchor bias overriding the four axes | Score the four axes BEFORE looking at what the user named |
| Workflow nodes missing error paths | Spec captured the happy path only | Every node specs an error path — even if it's "retry 3x then alert" |
| Builder handoff is prose, not YAML | Skill stopped at description | Section 4 must be the actual payload the builder consumes |
| Loops are unbounded | Iteration source named without max | Always state max iteration count — runaway loops burn ops/tasks overnight |
| Webhook flow is not idempotent | Dedup step missing | For any push trigger, name the dedup key and where it's checked |
| Recommends Zapier for a 12-step branching flow | Time-to-build optimized over runtime fit | Decision matrix step 3 only fires when steps ≤5 AND volume <500/mo |
| Recommends self-hosted n8n with no team appetite signal | Engineering bias over operational reality | Self-hosting requires explicit signal in brief OR ≥5k runs/mo cost argument |

---

## Quality check

- All 6 sections present and fully written
- Brief captures all 7 input-contract fields (goal, trigger, apps, volume, budget, hosting, ai_in_loop)
- Recommendation names exactly ONE platform + ONE runner-up with a why-it-lost line
- All 4 axes (cost, vendor lock-in, runtime, scale) scored with user-specific numbers
- Every workflow node has app + operation + inputs + outputs + error path
- Idempotency key named for any push/webhook trigger
- Builder handoff is actual YAML the chosen builder skill can consume
- Risks section names auth scopes, rate limits, retry strategy, idempotency, secrets
- No hedging — one platform chosen, one builder dispatched

---

## Integration

**Standalone** — produces a complete package alone. Then:

- Feeds into `n8n-builder` when the recommendation is n8n — handoff YAML drives workflow JSON assembly.
- Feeds into `make-builder` when the recommendation is Make.com — handoff YAML drives scenario blueprint.
- Feeds into `ai-agent-node` when the workflow has an LLM-in-loop step that needs Claude wired up inside the chosen platform.
- Optionally consumed by `mcp-builder` upstream when the automation will be exposed as MCP tools.
