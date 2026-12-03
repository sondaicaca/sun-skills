---
name: n8n-builder
description: "Produces importable n8n workflow JSON with node walkthrough, credentials, and error branches."
---

# n8n-builder

Design and export a **complete, importable n8n workflow** — the workflow JSON plus a
node-by-node walkthrough, the credentials it needs, and how to test it. The deliverable
a user pastes straight into n8n's import.

> **Tier B — claude-sonnet.** Workflow construction.

**The job this skill exists to do well:** most "here's an n8n workflow" answers are a
prose description of nodes that the user still has to assemble by hand — and they almost
always skip error handling, so the workflow fails silently in production. This skill is
opinionated about *importable output and the error branch*: it produces real JSON, and
every workflow that touches an external service has an error path, because silence is
the enemy. The output is always the full workflow plus its walkthrough — never a
description of what you'd build.

---

## When to use / when not to

**Use it** for any request to build, design, or fix an n8n workflow — "automate this
with n8n", "n8n workflow for X", "import this into n8n".

**Don't use it** for: Make.com scenarios (→ `make-builder`), Zapier (→ `automation`
router), or deciding *whether* to automate something (→ `automation`). This skill builds
the n8n artifact once n8n is the chosen tool.

---

## Workflow

**Step 1 — Lock the goal and trigger.** What should the workflow do, and what starts it?
If the trigger isn't stated, infer it: an external event → Webhook; a recurring job →
Schedule; a test/one-off → Manual.

**Step 2 — Map the data flow.** For each step between trigger and destination, write down
what it *receives*, what it *transforms*, and what it *passes on*. This map is the node
list before it's JSON.

**Step 3 — Add the error branch.** Every node that calls an external service gets an
error path — a notification, a log, a retry — because a workflow that fails silently is
worse than no workflow.

**Step 4 — Write the workflow JSON.** Real, importable n8n JSON: `nodes`, `connections`,
`settings`. Credentials referenced by name, never hardcoded.

**Step 5 — Write the walkthrough.** Node-by-node explanation, the credentials required,
and concrete test instructions.

**Step 6 — Quality check.** Run the checklist. Fix any failing line before delivery.

---

## n8n build craft

### Core concepts

- **Trigger** — the first node: Webhook · Schedule · Manual · Event. Exactly one.
- **Nodes** — the common building blocks: HTTP Request · Code · IF · Set · Merge ·
  Claude/AI · Gmail · Slack · Google Sheets. Each receives items, does one thing, passes
  items on.
- **Expressions** — reference upstream data: `{{ $json.field }}`,
  `{{ $now.toISO() }}`, `{{ $items().length }}`, `{{ $node["Node Name"].json.x }}`.
- **Credentials** — stored in n8n, referenced by name. Never paste a key into a node —
  rotate once and a hardcoded key breaks everywhere it was copied.

### Why the error branch is non-negotiable

n8n nodes that hit an external API can fail — rate limits, downtime, a bad payload. With
no error handling, the workflow either stops dead (and nobody knows) or, worse, continues
with missing data. Every external-service node should either have its "continue on fail"
behavior deliberately chosen *and* an IF/notify branch on the failure, or feed an Error
Trigger workflow. The rule: a failure must produce a signal a human will see. Silence is
the enemy.

### Why split the Code node

One giant Code node that does everything is the n8n equivalent of a 500-line function:
it can't be tested in isolation and a small change risks the whole thing. Prefer several
small nodes (Set, IF, a focused Code node) over one monolith — each becomes individually
inspectable in the n8n execution view, which is most of how you debug n8n.

### Data-flow discipline

Before writing JSON, be able to say, for every node, the three things: what it receives,
what it changes, what it emits. If you can't, the node's job isn't defined yet. This map
is also the node walkthrough you'll deliver.

---

## Output format

Deliver the importable artifact plus its walkthrough.

```
## n8n Workflow: {name}

### Workflow JSON
```json
{ "name": "...", "nodes": [...], "connections": {...}, "settings": {...} }
```

### Node walkthrough
{node by node: what it receives → does → emits}

### Credentials required
{each credential by name + type}

### Test instructions
{how to trigger it and what a successful run looks like}
```

---

## Worked example

**Input:** *"build an n8n workflow that enriches a new contact-form lead and adds it to
a Google Sheet, then posts to Slack"* — trigger inferred: Webhook (an external form
submission).

## n8n Workflow: Contact-form lead → enrich → Sheet → Slack

### Workflow JSON
```json
{
  "name": "Contact-form lead intake",
  "nodes": [
    {
      "parameters": { "httpMethod": "POST", "path": "contact-form-lead" },
      "name": "Webhook - Form Submitted",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [240, 300]
    },
    {
      "parameters": {
        "url": "=https://api.enrichment-provider.com/v1/person?email={{ $json.body.email }}",
        "options": {}
      },
      "name": "HTTP - Enrich Lead",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4,
      "position": [460, 300],
      "credentials": { "httpHeaderAuth": { "name": "Enrichment API key" } },
      "continueOnFail": true
    },
    {
      "parameters": {
        "conditions": { "boolean": [ { "value1": "={{ $json.error !== undefined }}", "value2": true } ] }
      },
      "name": "IF - Enrichment Failed",
      "type": "n8n-nodes-base.if",
      "typeVersion": 1,
      "position": [680, 300]
    },
    {
      "parameters": {
        "operation": "append",
        "sheetId": "={{ $env.LEADS_SHEET_ID }}",
        "range": "Leads!A:E"
      },
      "name": "Google Sheets - Append Lead",
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 2,
      "position": [900, 220],
      "credentials": { "googleSheetsOAuth2Api": { "name": "Google Sheets account" } }
    },
    {
      "parameters": {
        "channel": "#leads",
        "text": "=New lead: {{ $node[\"Webhook - Form Submitted\"].json.body.email }} — added to the sheet."
      },
      "name": "Slack - Notify Leads Channel",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 2,
      "position": [1120, 220],
      "credentials": { "slackApi": { "name": "Slack account" } }
    },
    {
      "parameters": {
        "channel": "#automation-alerts",
        "text": "=⚠️ Lead enrichment FAILED for {{ $node[\"Webhook - Form Submitted\"].json.body.email }} — lead NOT added. Check the enrichment API."
      },
      "name": "Slack - Error Alert",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 2,
      "position": [900, 420],
      "credentials": { "slackApi": { "name": "Slack account" } }
    }
  ],
  "connections": {
    "Webhook - Form Submitted": { "main": [[{ "node": "HTTP - Enrich Lead", "type": "main", "index": 0 }]] },
    "HTTP - Enrich Lead": { "main": [[{ "node": "IF - Enrichment Failed", "type": "main", "index": 0 }]] },
    "IF - Enrichment Failed": {
      "main": [
        [{ "node": "Slack - Error Alert", "type": "main", "index": 0 }],
        [{ "node": "Google Sheets - Append Lead", "type": "main", "index": 0 }]
      ]
    },
    "Google Sheets - Append Lead": { "main": [[{ "node": "Slack - Notify Leads Channel", "type": "main", "index": 0 }]] }
  },
  "settings": { "executionOrder": "v1" }
}
```

### Node walkthrough
- **Webhook - Form Submitted** — receives the form POST; emits the submission body
  (`email`, `name`, etc.). The workflow's single trigger.
- **HTTP - Enrich Lead** — receives the email; calls the enrichment API; emits the
  enriched person record. `continueOnFail: true` so a provider outage routes to the
  error branch instead of killing the run.
- **IF - Enrichment Failed** — receives the HTTP result; checks for an `error` field.
  *True* branch → error alert; *false* branch → continue to the sheet.
- **Google Sheets - Append Lead** — receives the enriched record; appends a row to the
  Leads sheet; emits the appended row.
- **Slack - Notify Leads Channel** — receives the appended row; posts a success message
  to `#leads`.
- **Slack - Error Alert** — the error branch; posts to `#automation-alerts` so a failed
  enrichment is seen, not swallowed.

### Credentials required
- `Enrichment API key` — HTTP Header Auth, for the enrichment provider.
- `Google Sheets account` — Google Sheets OAuth2.
- `Slack account` — Slack API token with `chat:write` to `#leads` and `#automation-alerts`.

### Test instructions
Activate the workflow, copy the production webhook URL, and POST a sample body
(`{"body": {"email": "test@example.com", "name": "Test Lead"}}`). A successful run: a new
row in the Leads sheet and a message in `#leads`. To exercise the error branch, point the
enrichment credential at a bad key — the run should route to `#automation-alerts` and
*not* append a row.

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is a prose description, not importable JSON | Skill stopped at the plan | Step 6 forbids it — deliver real `nodes`/`connections`/`settings` JSON, like the worked example |
| No error branch | Happy-path-only design | Every external-service node has an error path — a failure must produce a signal a human sees |
| Hardcoded credentials in a node | Convenience over safety | Credentials are referenced by name; a hardcoded key breaks everywhere it was copied |
| One monolithic Code node | Didn't decompose the logic | Split into small Set/IF/Code nodes — each is individually inspectable in the execution view |
| Nodes without a defined data contract | Skipped Step 2 | For every node, state what it receives, transforms, and emits — that's also the walkthrough |
| No test instructions | Treated the JSON as the whole job | Always include how to trigger it and what a successful (and failing) run looks like |

---

## Quality check

- The workflow JSON is complete and importable — `nodes`, `connections`, `settings`
- Exactly one trigger node, and it matches the goal
- Every external-service node has an error path that surfaces failures to a human
- No credential is hardcoded — all referenced by name
- Logic is split across small nodes, not buried in one Code node
- A node-by-node walkthrough, credential list, and test instructions are all included
- Expressions are valid n8n syntax (`{{ $json.x }}`, `{{ $node["Name"].json.x }}`)

---

## Integration

**Standalone** — produces the complete importable workflow from a goal. Optionally:
- Fed by: `automation` (router that picks n8n as the tool).
- Feeds into: the user's n8n instance (import the JSON directly).
