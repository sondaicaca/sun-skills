---
name: ai-agent-node
description: "Produces a complete importable AI-agent node with system prompt, tool schemas, and cost guards."
---

# ai-agent-node

Turn a one-line "I need a Claude/LLM step in my workflow" into a **complete, importable AI-agent node package**: a hardened system prompt, a typed tool schema, memory/context-window wiring, cost and rate-limit guards, fallback + retry policy, and a ready-to-paste node JSON (n8n) or module config (Make.com) wired to real upstream/downstream nodes. Standalone — it does not require `n8n-builder` or `model-routing-matrix` to run, though it composes cleanly with both.

> **Tier B — claude-sonnet.** Workflow craft + prompt engineering. Tier A required only if the agent makes financial / security / irreversible decisions — in which case this skill forces a human-gate node into the output.

> **Runtime-agnostic** — output is a portable, provider-agnostic AI_AGENT_NODE_PACKAGE (the node it BUILDS can be pointed at any provider, including a local model via Ollama/LM-Studio's OpenAI-compatible endpoint); authoring this package has no paid dependency.

**The job this skill exists to do well:** most AI-agent nodes are thin because (1) the system prompt is a one-liner, (2) the tool schema is missing or untyped, (3) there is no fallback when the LLM returns prose instead of JSON, and (4) there is no cost ceiling — so the first runaway loop bills you for the privilege. This skill is opinionated about **node craft**: every agent node ships a 5-block system prompt (role · task · I/O contract · guardrails · examples), every tool carries a full JSON Schema with a one-line "what this returns to the model", memory is named and bounded, and the node has a `max_tokens` ceiling + retry-on-429 + JSON-parse fallback wired in. If the output could have been written without knowing the specific use case, it failed.

---

## When to use / when not to

**Use it** whenever the user wants an AI / Claude / LLM / agent step inside an automation — n8n, Make.com, Zapier (port the Make config), or a custom Node/Python workflow that needs the same shape. Trigger on casual phrasings too ("add Claude to this", "I need an AI step here", "wire in an agent").

**Don't use it** for: a standalone Claude chat UI (→ build a frontend, not a node), pure model-selection decisions without a workflow (→ `model-routing-matrix`), or non-AI nodes (→ `n8n-builder` / `make-builder`). For multi-agent orchestration (>1 LLM node coordinating), wire several of these together and use a router skill on top.

---

## Workflow

**Step 1 — Lock the brief.** Collect: use_case, platform, provider, model_tier, tools, memory, upstream_shape, downstream_needs. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `upstream_shape` — default to a minimal `{ input: string }` shape and flag it for the user to confirm.

**Step 2 — Tier the model.** Apply the routing rule below. Reject Tier A in any unattended loop unless the brief explicitly accepts cost and adds a human gate.

**Step 3 — Write the system prompt.** Use the 5-block structure (role · task · I/O contract · guardrails · examples). Lock the JSON output contract here — every other section depends on it.

**Step 4 — Define the tools.** One JSON Schema per tool, each with `description`, `input_schema`, and a one-line "what this returns to the model" so the model knows when to call it. Cap at 3 tool calls per node — deeper goes in a sub-workflow.

**Step 5 — Wire memory + context.** Pick the memory mode (window / vector / data-store / none), bound it, and write the exact node config to populate it.

**Step 6 — Wire the guards.** `max_tokens` ceiling, retry-on-429 with exponential backoff, JSON-parse fallback, and a `human-gate` branch if Tier A.

**Step 7 — Emit the node JSON / module config.** Provider-specific. Include credential placeholder (`{{ANTHROPIC_API_KEY}}` etc.), upstream binding (`{{ $json.field }}` for n8n, `{{1.field}}` for Make), and downstream parse step.

**Step 8 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a node that fails its own checklist.

---

## Prompt craft

### The 5-block system prompt (and why)

A one-line system prompt is the most common cause of an AI node that "kinda works." The model has to invent its own contract on every call, so output drifts and downstream parses break. Five named blocks, in this order:

1. **ROLE** — one sentence. *"You are a support-triage agent for a B2B SaaS company's inbound email queue."* Specific role narrows behavior more than any guardrail does.
2. **TASK** — what to do per input. *"For each customer email, classify severity, tag topic, decide reply vs. escalate."* Single sentence, single decision.
3. **I/O CONTRACT** — exact JSON shape the model returns. This is the most important block. Include field types, allowed enums, and the rule "return ONLY this JSON, no prose, no preamble."
4. **GUARDRAILS** — explicit do-nots and edge-case handling: ambiguity → fallback class; PII → redact; if you can't decide → set `confidence: low` (never guess).
5. **EXAMPLES** — 1–3 input→output pairs that bracket the hard cases. Examples teach the contract better than instructions do; one well-chosen example is worth ten "you must" rules.

### JSON output discipline

Downstream nodes parse strings. Two rules:

- The system prompt's I/O CONTRACT block ends with: *"Return ONLY valid JSON matching the schema above. Do not include markdown fences, commentary, or explanation."*
- The node has a JSON-parse-fallback branch (see *Guards* below). When the model returns prose anyway — and it will, occasionally — the workflow does not silently die.

### Tone and refusal

Tell the agent how to handle out-of-scope input rather than letting it refuse mid-pipeline. *"If the input is not a customer email, return `{ classification: 'out_of_scope', reason: '...' }` — do not refuse, do not ask for clarification."* A workflow agent that asks for clarification halts your pipeline.

---

## Tool craft

A tool definition that the model actually calls correctly carries **four elements**. Missing any one is the most common cause of an agent that "has tools but doesn't use them":

1. **`name`** — snake_case verb. *"lookup_customer_tier"*. Not "tool_1", not "helper".
2. **`description`** — one sentence including *when* to call it. *"Look up a customer's plan tier from their email address. Call this when the email mentions billing, upgrades, or plan-specific features."* The "when" half is what makes the model trigger correctly.
3. **`input_schema`** — full JSON Schema with `type`, `properties`, `required`, and `description` for every property. The model uses the descriptions to construct the call.
4. **Return contract** — a one-line comment in the node config: *"Returns: `{ tier: 'free'|'pro'|'enterprise', mrr: number }` — model uses `tier` to choose escalation path."* So the next prompt iteration knows what shape it gets back.

### Tool-call ceiling

Cap the agent at **3 tool calls per node invocation**. The math: each call is round-trip latency + LLM context growth. Beyond 3, latency stacks and the context window starts to bloat with stale tool results. Need more? Split into a sub-workflow where each LLM node handles a defined sub-task.

```
max_tool_calls: 3
on_exceeded: return current state + tag `escalation: tool_loop`
```

### Tool selection rule

Give the agent **only the tools it needs for this one node's job**. A node that does triage doesn't need a `send_email` tool — the *next* node sends the email based on the triage output. Mixing decision and action in one node makes both harder to debug and makes the LLM expensive (every tool definition is permanent tokens in the context).

---

## Memory & context-window craft

| Mode | When to use | How to wire |
|---|---|---|
| **none** | Single-turn classification, summarization, extraction | No memory node. Each call is independent. Default for any agent that doesn't reference prior turns. |
| **window** | Short multi-turn conversation, ≤10 turns | n8n: prepend last N messages from a `Set` node holding history. Bound at N=10 — older turns drop. Cheap, fast. |
| **vector** | Long-running agent referencing a knowledge base | External vector store (Pinecone, Weaviate, Qdrant); retrieve top-K=3 chunks per call, inject into system prompt under a `KNOWLEDGE` block. |
| **data-store** | Stateful agent across workflow runs (e.g., per-customer state) | n8n Data Store / Make Data Store — keyed by an external ID (customer_id, thread_id). Read in, decide, write out. |

**Context-window discipline.** Every memory mode is also a context-budget risk. State the budget explicitly: *"system_prompt: ~600 tokens, tools: ~400 tokens, memory window cap: 4000 tokens, user_input cap: 8000 tokens — total ceiling 13000 tokens, well under any provider's 200K limit but bounded enough to keep latency and cost predictable."*

---

## Cost & safety guards (non-optional)

Every agent node ships with all four:

1. **`max_tokens` output ceiling.** Set per use case — classification: 200, extraction: 800, freeform reply draft: 1500. Never leave unset; unset = whatever-the-default-is = surprise bills.
2. **Retry-on-429 with exponential backoff.** 3 retries, 1s → 2s → 4s. After 3 fails: route to a `degraded` branch (fallback to a cheaper model, or queue and surface to human).
3. **JSON-parse fallback.** The downstream parse node has a `Try` branch. On parse fail: log the raw output to a `runtime/parse_failures.csv`, return a `{ status: 'parse_error', raw: ... }` to the next node, and continue. Never let one bad LLM response halt the pipeline.
4. **Human gate for Tier A / irreversible actions.** Any node that triggers a payment, deletion, public post, or external email — wire a manual approval step (n8n: `Manual Trigger` after the LLM node; Make: a `Router` to a Slack approval module). Tier A in an unattended loop is the highest-severity anti-pattern in this skill.

### Model routing in workflows

| Task class | Tier | Model (Anthropic) | Notes |
|---|---|---|---|
| Batch classification, tagging, summarization, extraction-by-template | C | claude-haiku | ~10x cheaper than Sonnet, fast, fine for structured I/O contracts |
| Reasoning, multi-step extraction, agentic tool-use, content drafting | B | claude-sonnet | The default tier for agent nodes |
| Financial / security / architecture / irreversible | A | claude-opus | Never in an unattended loop without a human gate |

---

## Output format

Always deliver all eight sections, in this order. Never deliver an outline in place of the full package.

```
## AI AGENT NODE — [name]

### 1. BRIEF
Use case · Platform · Provider · Model + Tier · Tools · Memory · Upstream shape · Downstream needs

### 2. SYSTEM PROMPT
[full 5-block prompt: ROLE · TASK · I/O CONTRACT · GUARDRAILS · EXAMPLES]

### 3. TOOL DEFINITIONS
[one JSON Schema per tool, each with description, input_schema, return contract]

### 4. MEMORY & CONTEXT
Memory mode · Wiring · Context budget table

### 5. COST & SAFETY GUARDS
max_tokens · retry policy · JSON-parse fallback · human gate (if Tier A)

### 6. NODE JSON / MODULE CONFIG
[platform-specific, importable, credential placeholders, upstream/downstream bindings]

### 7. WIRING NOTES
Upstream binding · Downstream parse step · Where to drop in the existing workflow

### 8. QUALITY CHECK
[the checklist, each line ticked or fixed]
```

---

## Worked example

**Input:** *"add a Claude support-triage agent node to my n8n workflow — it reads a customer email from a Gmail trigger, classifies severity (P1/P2/P3), tags the topic, and decides whether to auto-reply or escalate to a human in Slack"* — platform: n8n, provider: anthropic, model_tier: B, tools: `lookup_customer_tier`, memory: none (single-turn classification), upstream: Gmail trigger node, downstream: a Switch node routing to either an auto-reply node or a Slack escalation node.

### 1. BRIEF
Use case: triage inbound support emails · Platform: n8n · Provider: Anthropic · Model: claude-sonnet-4 (Tier B) · Tools: `lookup_customer_tier` · Memory: none · Upstream: Gmail trigger (`$json.from`, `$json.subject`, `$json.body`) · Downstream: Switch node on `$json.decision`

### 2. SYSTEM PROMPT
```
ROLE
You are a support-triage agent for Acme Corp, a B2B SaaS company's inbound customer email queue.

TASK
For each incoming customer email, do three things in one pass:
1. Classify severity as P1, P2, or P3.
2. Tag the primary topic.
3. Decide: auto_reply (low-risk informational) or escalate (anything billing, security, outage, or unclear).

I/O CONTRACT
Return ONLY this JSON, no prose, no markdown fences, no preamble:
{
  "severity": "P1" | "P2" | "P3",
  "topic": "billing" | "outage" | "feature_request" | "bug" | "how_to" | "security" | "other",
  "decision": "auto_reply" | "escalate",
  "confidence": "high" | "medium" | "low",
  "reason": "<one sentence — why this decision>",
  "suggested_reply": "<string, only if decision == auto_reply, else empty string>"
}

Severity rules:
- P1: production down, security incident, data loss, paying customer cannot use the product
- P2: significant degradation, billing dispute, paid feature broken
- P3: how-to questions, feature requests, cosmetic issues, free-tier general questions

GUARDRAILS
- Always escalate when: severity is P1, topic is security, topic is billing, or confidence is low.
- If you cannot confidently classify, set confidence: "low" and decision: "escalate". Never guess on a high-stakes email.
- Redact any credit card number, SSN, or password from the suggested_reply field.
- If the email is not a customer email (spam, marketing, internal), return topic: "other", decision: "escalate", reason: "non-customer email".

EXAMPLES
Input: "Our entire team is locked out, login keeps 500ing, this is urgent — we have a board demo in 30 min"
Output: {"severity":"P1","topic":"outage","decision":"escalate","confidence":"high","reason":"Production login failure affecting paying customer with time pressure","suggested_reply":""}

Input: "Hey, how do I export my data as CSV?"
Output: {"severity":"P3","topic":"how_to","decision":"auto_reply","confidence":"high","reason":"Standard how-to with documented answer","suggested_reply":"You can export your data as CSV from Settings → Data → Export. Let me know if you hit any issues!"}

Input: "I think I was double charged this month"
Output: {"severity":"P2","topic":"billing","decision":"escalate","confidence":"high","reason":"Billing dispute always escalates per guardrail","suggested_reply":""}
```

### 3. TOOL DEFINITIONS
```json
{
  "name": "lookup_customer_tier",
  "description": "Look up a customer's plan tier and monthly recurring revenue from their email address. Call this when the email mentions billing, upgrades, plan-specific features, or when severity classification depends on whether the sender is a paying customer.",
  "input_schema": {
    "type": "object",
    "properties": {
      "email": {
        "type": "string",
        "description": "The customer's email address, e.g. from $json.from"
      }
    },
    "required": ["email"]
  }
}
```
**Return contract:** `{ tier: "free" | "pro" | "enterprise", mrr: number, signup_date: string }` — the model uses `tier` to weight severity (enterprise outage = always P1; free-tier outage may still be P2).

**Tool-call ceiling:** `max_tool_calls: 3`. On exceeded → return current state with `escalation: "tool_loop"`.

### 4. MEMORY & CONTEXT
**Memory mode:** none — each email is classified independently, no cross-email state needed for this node.

**Context budget:**
| Block | Token cap |
|---|---|
| System prompt | ~700 |
| Tool definitions | ~200 |
| User input (the email body) | 6000 (truncate longer) |
| Model output | 500 (max_tokens setting) |
| **Total ceiling** | **~7400 tokens / call** |

Well under Sonnet's 200K context — bounded for predictable latency (~2–4s) and cost (~$0.02 per triage at current Sonnet pricing).

### 5. COST & SAFETY GUARDS
- `max_tokens: 500` — classification output is short JSON; never need more.
- **Retry-on-429:** 3 retries, backoff 1s → 2s → 4s. After 3 fails: route to `escalate` branch with `reason: "rate_limit_fallback"`.
- **JSON-parse fallback:** the downstream Code node has a `try { JSON.parse(output) } catch` branch. On parse fail: append the raw output to `runtime/parse_failures.csv`, set `decision: "escalate"`, `reason: "parse_error"`, and continue.
- **Human gate:** not required for this node (Tier B, no irreversible action — escalation routes to Slack for human review, auto-reply only sends low-risk informational replies). If you later add an `issue_refund` tool, gate it.

### 6. NODE JSON (n8n)
```json
{
  "parameters": {
    "resource": "message",
    "operation": "create",
    "modelId": "claude-sonnet-4-20250514",
    "messages": {
      "values": [
        {
          "role": "user",
          "content": "From: {{ $json.from }}\nSubject: {{ $json.subject }}\nBody:\n{{ $json.body }}"
        }
      ]
    },
    "options": {
      "systemMessage": "ROLE\nYou are a support-triage agent for Acme Corp... [full 5-block system prompt from Section 2 above, pasted verbatim]",
      "maxTokensToSample": 500,
      "temperature": 0.2
    },
    "tools": [
      {
        "name": "lookup_customer_tier",
        "description": "Look up a customer's plan tier and monthly recurring revenue from their email address. Call this when the email mentions billing, upgrades, plan-specific features, or when severity classification depends on whether the sender is a paying customer.",
        "input_schema": {
          "type": "object",
          "properties": {
            "email": { "type": "string", "description": "The customer's email address, e.g. from $json.from" }
          },
          "required": ["email"]
        }
      }
    ]
  },
  "credentials": {
    "anthropicApi": {
      "id": "{{ANTHROPIC_CREDENTIAL_ID}}",
      "name": "Anthropic account"
    }
  },
  "name": "Claude — Support Triage",
  "type": "n8n-nodes-base.anthropic",
  "typeVersion": 1,
  "position": [600, 300],
  "retryOnFail": true,
  "maxTries": 3,
  "waitBetweenTries": 1000
}
```

### 7. WIRING NOTES
- **Upstream binding:** drops in immediately after the existing `Gmail Trigger` node. The trigger emits `$json.from`, `$json.subject`, `$json.body` — already referenced in the `content` field above.
- **Downstream parse step:** add a `Code` node directly after this node:
  ```js
  // Code node: parse + JSON-fallback
  try {
    return { json: JSON.parse($input.first().json.content) };
  } catch (e) {
    return { json: {
      decision: "escalate",
      severity: "P2",
      topic: "other",
      confidence: "low",
      reason: "parse_error",
      raw: $input.first().json.content,
      suggested_reply: ""
    }};
  }
  ```
- **Switch node after the Code node:** route on `$json.decision` — `auto_reply` → Gmail send node; `escalate` → Slack post to `#support-escalations` channel.
- **Drop-in position:** Gmail Trigger → **Claude — Support Triage** → Parse (Code) → Switch → [Gmail Send | Slack Post].

### 8. QUALITY CHECK
- System prompt has all 5 blocks (ROLE · TASK · I/O CONTRACT · GUARDRAILS · EXAMPLES) ✅
- I/O CONTRACT specifies exact JSON shape with enums and a "return ONLY JSON" rule ✅
- 1–3 in-prompt examples bracketing the hard cases (P1 outage, P3 how-to, billing escalation) ✅
- Every tool has `name` + `description` (incl. *when* to call) + `input_schema` + return contract ✅
- Tool-call ceiling is set (`max_tool_calls: 3`) ✅
- Memory mode named (none — single-turn) and context budget tabled ✅
- `max_tokens` set (500), `temperature` set (0.2 for classification) ✅
- Retry-on-429 wired (3 retries, exponential backoff) ✅
- JSON-parse fallback wired (Code node with try/catch, escalation default) ✅
- Credential placeholder used, not a hard-coded key ✅
- Upstream and downstream bindings concrete, not generic ✅
- Tier B in unattended loop — no payment, deletion, or public-broadcast action — human gate not required ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped after the system prompt | Step 8 forbids shipping an outline — always produce all 8 sections fully written |
| Generic node config that doesn't reference the user's workflow | Skipped Step 1 brief lock or made up the upstream shape | Bind to actual upstream fields (`$json.from`, etc.); ask once if shape unknown |
| Downstream node breaks on prose | No JSON-output instruction in system prompt + no parse fallback | Add the "return ONLY valid JSON" line to I/O CONTRACT *and* wire the try/catch Code node |
| One-line system prompt | Skipped the 5-block structure | Every system prompt has ROLE · TASK · I/O CONTRACT · GUARDRAILS · EXAMPLES — non-negotiable |
| Cost runaway in production | No `max_tokens`, Opus in a loop, no retry ceiling | Set `max_tokens` per use case; reject Tier A in unattended loops; cap retries at 3 |
| Tool "exists" but model never calls it | `description` is what-not-when | Every tool description includes a "Call this when…" clause |
| Model loops calling the same tool | No tool-call ceiling | `max_tool_calls: 3`; on exceeded, escalate with `tool_loop` tag |
| Agent halts the pipeline by asking for clarification | Out-of-scope handling not specified | Add to GUARDRAILS: "If out of scope, return `{ classification: 'out_of_scope' }`, do not refuse" |
| Memory unbounded → latency creeps up over time | No turn cap or token budget | State memory bound explicitly (N turns or M tokens) in the wiring |
| Hard-coded API key in the node JSON | Skipped credential placeholder | Use `{{CREDENTIAL_ID}}` / `{{ANTHROPIC_API_KEY}}` — credentials live in the platform's vault |
| Tier A node runs an irreversible action without review | Skipped human gate | Any payment / delete / external post → manual approval node between LLM and action |

---

## Quality check

- All 8 output sections present and fully written
- System prompt carries all 5 blocks with at least one example
- I/O CONTRACT specifies exact JSON shape and the "return ONLY JSON" rule
- Every tool definition carries `name`, `description` (incl. "when"), `input_schema`, return contract
- Memory mode named and bounded with an explicit context-budget table
- `max_tokens` set, retry-on-429 wired, JSON-parse fallback wired
- Tier A → human gate present; Tier B/C in unattended loop is acceptable
- Node JSON / module config is importable and uses credential placeholders, not raw keys
- Upstream and downstream bindings reference real fields from the user's workflow, not generic `input`

---

## Integration

**Standalone** — produces a complete, importable AI-agent node package alone. Optionally:
- Fed by: `n8n-builder` (drops this node into a larger n8n workflow scaffold) or `make-builder` (drops into a Make scenario).
- Pairs with: `model-routing-matrix` (Tier-A/B/C guidance for the model-tier step) — this skill embeds the routing rule but defers to the matrix when tier choice is contentious.
- Feeds into: any downstream workflow node — the output's Section 7 wiring notes name the exact upstream + downstream binding.
- Composes with: `claude-sdk-scaffold` if the user later wants to lift the same agent out of n8n/Make and run it as a standalone script.
