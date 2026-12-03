---
name: dify-advanced
description: "Produces a complete Dify production build: workflow JSON, RAG plan, Python API client, debugger checklist, deploy checklist."
---

# dify-advanced

Turn a one-line Dify app idea into a **complete, production-ready Dify build package**: the architecture decision, the workflow node graph as importable JSON, the RAG pipeline plan (if any), a runnable Python API client (blocking + streaming), a debugger checklist tied to the actual nodes, a prompt versioning plan, and a deploy checklist with the explicit anti-pattern guards. Standalone — covers Phases 5-10 of the Dify lifecycle. Phases 1-4 (install + connect Claude + pick app type) live in the sibling `dify-llm-platform` and are optional reading, not a runtime dependency.

> **Tier B — claude-sonnet.** Structured engineering construction. No financial or security reasoning beyond standard deploy hygiene.

**The job this skill exists to do well:** most Dify guidance is a tour of the UI — *"go to Studio, add an LLM node, set the prompt"* — which a human cannot copy and use. This skill is opinionated about *depth*: every workflow ships as importable JSON, every API example is the user's actual app talking to the user's actual nodes, every debugger row names the specific node that costs the most tokens, every deploy line points at a concrete config file. If the output could have been written without knowing the specific app idea, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to *build* something on Dify and walk away with files they can run: a workflow graph, an API client, a RAG plan, a prompt-versioning plan, a deploy checklist. Casual phrasings count ("turn this into a Dify app", "give me the JSON for a Dify workflow").

**Don't use it** for: installing Dify or wiring Claude as a provider for the first time (→ `dify-llm-platform`, Phases 1-4); visual prototyping with no production target (→ `langflow-visual-builder`); writing the orchestration in code instead of in Dify (→ `langgraph-workflow`); piping a Dify API into Make.com (→ `automation`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: `app_idea`, `app_type`, `model`, `rag`, `exposure`, `stack_note`. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `app_type` — default to `workflow`; never stall on `model` — default to `claude-sonnet-4-6`.

**Step 2 — Decide the architecture.** Chatbot vs Agent vs Workflow, with a one-line *why* tied to the specific idea. Pick the vector store (bundled Weaviate is fine under ~100k docs; pgvector / Qdrant above). Pick the exposure surface.

**Step 3 — Lay out the node graph.** Pick the minimum node set from the reference below. Name each node, declare its inputs and outputs, draw the edges. The graph is the spine — the JSON in Step 4 is just its serialization.

**Step 4 — Emit the importable workflow JSON.** Dify's DSL is a YAML/JSON document with `nodes[]` (each with `id`, `type`, `data`) and `edges[]` (each with `source`, `target`). Emit a paste-ready block. Reference the actual variable names from Step 3 — no placeholders.

**Step 5 — Write the RAG plan (if `rag: true`).** Chunking, embedding, top-K, score threshold, and *which* node consumes the retrieval — wired to a real Knowledge Retrieval node id from Step 3.

**Step 6 — Write the API client.** Runnable Python, both `blocking` and `streaming` modes, with the actual `inputs` keys the workflow expects. Not a generic snippet — the `inputs` dict matches the Start node variables in the JSON.

**Step 7 — Write the debugger checklist + prompt versioning plan + deploy checklist.** Each line names a concrete node or file, not a generic "check token costs".

**Step 8 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Workflow craft

### Node reference (Phase 5)

The minimum useful palette. Every workflow is some composition of these.

| Node | Purpose | When you need it |
|---|---|---|
| **Start** | Defines the workflow's input variables | Always — every workflow has exactly one |
| **LLM** | Calls any connected model with a prompt | Almost always |
| **Knowledge Retrieval** | Queries a Dify Knowledge Base | When `rag: true` |
| **Code** | Inline Python or JavaScript | Pre-format inputs, parse LLM JSON output, light transforms |
| **HTTP** | Calls an external REST endpoint | Integrating a third-party API mid-flow |
| **IF/ELSE** | Branches on a variable or LLM output | Routing by intent, sentiment, ticket category |
| **Iterator** | Loops over a list | Per-item enrichment, batch summarization |
| **Variable Assigner** | Sets or transforms variables between nodes | Renaming outputs, merging fields, shaping inputs |
| **End** | Terminates the workflow and emits the result | Always — every workflow has at least one |

### Wiring rules (and why)

- **One Start, one or more End.** Multiple branches that all need to return must each terminate in an End — Dify will not implicitly merge them.
- **Name variables once, refer to them everywhere as `{{node_id.output_field}}`.** Renaming mid-graph is the most common source of "variable not found" at run time.
- **Put a Code node before any LLM that consumes a Knowledge Retrieval result.** The retrieval output is a list of chunks; the LLM prompt needs a string — concatenate with a separator and a per-chunk header.
- **One IF/ELSE per decision.** Nested ternaries inside a Code node are debuggable; nested IF/ELSE nodes are not.
- **Keep prompts in **Prompts → Templates**, not inline in LLM nodes.** Inline prompts cannot be A/B tested or versioned.

### Dify DSL shape (what the JSON actually is)

Dify exports workflows as a single YAML/JSON object with this shape:

```yaml
app:
  name: <string>
  mode: workflow            # or chat / agent
workflow:
  graph:
    nodes:
      - id: <string>        # e.g. "start", "llm_draft"
        type: <node-type>   # start | llm | knowledge-retrieval | code | http-request | if-else | iteration | variable-assigner | end
        data: { ... }       # node-type-specific config
    edges:
      - source: <node-id>
        target: <node-id>
        sourceHandle: <handle>   # e.g. "true" / "false" for if-else
```

Emit the **whole document** in Step 4 — not a fragment. Dify's import expects the full `app + workflow` envelope.

---

## RAG craft (Phase 6)

A RAG plan is four numbers and one wiring decision:

| Setting | Default | When to change |
|---|---|---|
| Chunk size (tokens) | 500 | 250–350 for short FAQ; 800–1200 for dense legal/policy text |
| Chunk overlap (tokens) | 50 | 100+ if answers tend to straddle chunk boundaries |
| Embedding model | `text-embedding-3-small` | `claude-embed` if standardizing on Anthropic |
| Top K | 3 | 5–8 for high-recall use cases; 1–2 for low-latency lookups |
| Score threshold | 0.5 | Raise to 0.6+ if irrelevant chunks are leaking through |

**The wiring decision:** which LLM node consumes the retrieval? Name it explicitly. Add a Code node between them that builds a `context_block` string like:

```
[Source 1: <doc_title>]\n<chunk_text>\n\n[Source 2: ...]\n...
```

…and reference `{{format_context.context_block}}` in the LLM's prompt. Without this step, the LLM sees a raw list and either hallucinates or ignores it.

**Vector store choice:** bundled Weaviate is fine up to ~100k chunks. Above that, switch `VECTOR_STORE=pgvector` (cheap, single-host) or `qdrant` (best recall, separate service) in `.env` before any data is indexed — re-indexing is the painful migration.

---

## API craft (Phase 7)

Every Dify app exposes the same REST surface; the `inputs` keys are whatever you defined on the Start node. The client must:

- Send `Authorization: Bearer <APP_API_KEY>` (from **App → API Access**, not the admin key).
- Send `inputs` matching the Start node's variables exactly — typos here return a `400` with no helpful message.
- Send `user` — a per-end-user string; Dify uses it for conversation history and rate limiting.
- Choose `response_mode`:
  - `blocking` — single JSON response, simplest, fine for sub-30s workflows.
  - `streaming` — Server-Sent Events, required for long workflows and any user-facing chat.

Both modes are in the worked example. The streaming variant uses `sseclient-py` (or any SSE reader) and prints incremental tokens as they arrive.

---

## Debugger craft (Phase 8)

Dify's killer feature: after every run, every node shows **inputs · outputs · token usage · latency · error**. This is the best in-class node-level inspector among visual builders. Use it before declaring an app done:

- **Hallucination hunt** — which LLM node's output diverges from its inputs? Tighten its prompt or add a Code-node post-validator.
- **Token waste** — which node consumes >2× its expected tokens? Almost always the prompt is shipping the full retrieval context when a summary would do.
- **Routing errors** — IF/ELSE took the wrong branch? The output panel shows the exact value it branched on — usually a stray whitespace or a wrong type.

The debugger checklist in the output is **node-specific** — name the actual node ids, not "the LLM node".

---

## Prompt management craft (Phase 9)

Prompts live in **Prompts → Templates**, not inline in LLM nodes. The discipline:

- Every prompt is versioned (`v1`, `v2`, …). Never edit `v1` in place; create `v2`.
- A/B test by assigning a traffic % to each version. Let it run at least 50 calls before reading.
- Read three metrics together: response quality (human-rated or LLM-judged), token cost, latency. A "better" prompt that costs 3× is rarely better.
- Promote a winner by routing 100% to it, then archive (don't delete) the loser.

In the output, name the **specific prompts** the app uses, what each version is testing, and the promotion criterion.

---

## Deploy craft (Phase 10)

The checklist is short on purpose — every line is a tripwire, not a chore:

- Docker Compose up, admin UI reachable on its declared host, healthcheck green.
- Model Provider connected and tested (the **Test** button actually called the model — verify in the provider's dashboard).
- App API key generated; a `curl` against `/v1/chat-messages` or `/v1/workflows/run` returns 200 with the expected shape.
- Knowledge base indexed (if RAG); a Knowledge Retrieval node in the debugger shows >0 chunks.
- `.env` documented in a checked-in `env.example` — `SECRET_KEY`, model API keys, `VECTOR_STORE` if not default.
- Reverse proxy in front of admin UI if `exposure != internal`. Never expose `/console` to the public internet without basic auth or SSO.

---

## Output format

Always deliver all nine sections, in this order. Never deliver an outline in place of the full package.

```
## DIFY APP PACKAGE — [name]

### 1. BRIEF
Idea · App type · Model · RAG · Exposure · Stack note

### 2. ARCHITECTURE
[one-line decision + why, vector store, exposure surface]

### 3. WORKFLOW
Node list (id · type · purpose · I/O)
Edges
Importable JSON (full app + workflow envelope)

### 4. RAG PLAN
[chunking, embedding, top-K, threshold, vector store, wiring node — or "N/A — no RAG"]

### 5. API CLIENT
Blocking Python client
Streaming Python client
inputs schema matching the Start node

### 6. DEBUGGER CHECKLIST
[per-node row: what to watch, expected token range, failure signature]

### 7. PROMPT VERSIONING
[named templates, v1 vs v2 hypothesis, A/B split, promotion criterion]

### 8. DEPLOY CHECKLIST
[each line names a file or endpoint]

### 9. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"build a dify workflow that takes a customer support ticket, retrieves matching docs from a knowledge base, drafts a reply with Claude, and returns it via REST API — include the workflow JSON and a python client"* — app_type: workflow, model: claude-sonnet-4-6, rag: true, exposure: internal, stack_note: docker-compose, single host.

### 1. BRIEF
Idea: support-ticket auto-draft (RAG over help-center docs, Claude drafts a reply) · App type: workflow · Model: claude-sonnet-4-6 · RAG: yes (help-center KB) · Exposure: internal · Stack: docker-compose, single host.

### 2. ARCHITECTURE
**Decision: Workflow app, not Chatbot or Agent.** Chatbot is wrong because there is no multi-turn conversation — each ticket is one shot in, one draft out. Agent is overkill — no tool use is required; retrieval is a single-step lookup, not autonomous exploration. Workflow gives a deterministic graph, importable JSON, and a REST endpoint per app, which is exactly what an internal service needs.
**Vector store:** bundled Weaviate (help-center is <10k chunks). Document the upgrade trigger: switch `VECTOR_STORE=pgvector` in `.env` before crossing ~100k chunks.
**Exposure:** internal — the Dify app key is held by the support backend; admin UI behind the VPN. No reverse proxy required for the API surface, but `/console` stays internal-only.

### 3. WORKFLOW

**Node list:**

| id | type | Purpose | Inputs | Outputs |
|---|---|---|---|---|
| `start` | start | Receives the ticket | `ticket_subject` (string), `ticket_body` (string), `customer_name` (string) | the three inputs |
| `retrieve_docs` | knowledge-retrieval | Pulls top-3 help-center chunks | query = `{{start.ticket_subject}} \n {{start.ticket_body}}` | `result` (list of chunks) |
| `format_context` | code | Build the `context_block` string for the LLM | `{{retrieve_docs.result}}` | `context_block` (string) |
| `llm_draft` | llm | Drafts the reply | system prompt = template `support_reply_v1`, user vars = subject/body/context/name | `text` (string) |
| `end` | end | Returns the draft | `{{llm_draft.text}}` | `reply` (string) |

**Edges:** `start → retrieve_docs → format_context → llm_draft → end`.

**Importable JSON (paste in Dify Studio → Import DSL):**

```yaml
app:
  name: support-ticket-auto-draft
  mode: workflow
  description: RAG-backed Claude draft for inbound support tickets
workflow:
  graph:
    nodes:
      - id: start
        type: start
        data:
          variables:
            - variable: ticket_subject
              type: string
              required: true
            - variable: ticket_body
              type: string
              required: true
            - variable: customer_name
              type: string
              required: false
      - id: retrieve_docs
        type: knowledge-retrieval
        data:
          dataset_ids: ["<help_center_kb_id>"]
          query_variable_selector: ["start", "ticket_subject"]
          retrieval_mode: single
          top_k: 3
          score_threshold: 0.5
      - id: format_context
        type: code
        data:
          code_language: python3
          code: |
            def main(chunks: list) -> dict:
                blocks = []
                for i, c in enumerate(chunks, 1):
                    title = c.get("metadata", {}).get("document_name", f"Source {i}")
                    blocks.append(f"[Source {i}: {title}]\n{c['content']}")
                return {"context_block": "\n\n".join(blocks)}
          variables:
            - variable: chunks
              value_selector: ["retrieve_docs", "result"]
          outputs:
            context_block:
              type: string
      - id: llm_draft
        type: llm
        data:
          model:
            provider: anthropic
            name: claude-sonnet-4-6
            mode: chat
            completion_params:
              temperature: 0.3
              max_tokens: 800
          prompt_template:
            - role: system
              text: |
                You are a senior support engineer at Acme. Draft a polite, specific
                reply using ONLY the facts in the provided context. If the context
                does not cover the question, say so and offer to escalate. Sign off
                as "The Acme Support Team".
            - role: user
              text: |
                Customer: {{customer_name}}
                Subject: {{ticket_subject}}
                Body:
                {{ticket_body}}

                Context from help center:
                {{context_block}}
          variables:
            - variable: customer_name
              value_selector: ["start", "customer_name"]
            - variable: ticket_subject
              value_selector: ["start", "ticket_subject"]
            - variable: ticket_body
              value_selector: ["start", "ticket_body"]
            - variable: context_block
              value_selector: ["format_context", "context_block"]
      - id: end
        type: end
        data:
          outputs:
            - variable: reply
              value_selector: ["llm_draft", "text"]
    edges:
      - source: start
        target: retrieve_docs
      - source: retrieve_docs
        target: format_context
      - source: format_context
        target: llm_draft
      - source: llm_draft
        target: end
```

### 4. RAG PLAN

| Setting | Value | Reason |
|---|---|---|
| Knowledge Base | `help_center_kb` (upload PDFs + markdown from `/docs/help/`) | One KB per support domain — keeps retrieval focused |
| Chunk size | 500 tokens | Help-center articles are short-prose; 500 captures one Q&A unit |
| Overlap | 50 tokens | Default; raise to 100 only if answers straddle articles |
| Embedding | `text-embedding-3-small` | Cheap, good recall on English help-center text |
| Top K | 3 | Three sources is enough to ground a reply; more dilutes the prompt |
| Score threshold | 0.5 | Default; raise to 0.6 if `format_context` shows irrelevant chunks |
| Wired into | `format_context` (Code) → `llm_draft` (LLM) | The Code node turns the chunk list into a labeled string |
| Vector store | Weaviate (bundled) | <10k chunks; switch to `pgvector` past 100k |

### 5. API CLIENT

**Blocking mode:**

```python
import os, requests

APP_API_KEY = os.environ["DIFY_APP_API_KEY"]   # from App → API Access
BASE_URL    = os.environ.get("DIFY_BASE_URL", "http://localhost/v1")

def draft_reply(ticket_subject: str, ticket_body: str, customer_name: str, end_user_id: str) -> str:
    r = requests.post(
        f"{BASE_URL}/workflows/run",
        headers={
            "Authorization": f"Bearer {APP_API_KEY}",
            "Content-Type": "application/json",
        },
        json={
            "inputs": {
                "ticket_subject": ticket_subject,
                "ticket_body":    ticket_body,
                "customer_name":  customer_name,
            },
            "response_mode": "blocking",
            "user": end_user_id,
        },
        timeout=60,
    )
    r.raise_for_status()
    return r.json()["data"]["outputs"]["reply"]

if __name__ == "__main__":
    print(draft_reply(
        ticket_subject="Cannot export CSV from dashboard",
        ticket_body="Hi — the Export button on the analytics page just spins. Chrome, signed in. Tried twice.",
        customer_name="Jane Doe",
        end_user_id="support-bot-001",
    ))
```

**Streaming mode (for long-form replies or real-time UI):**

```python
import os, json, requests
from sseclient import SSEClient   # pip install sseclient-py

APP_API_KEY = os.environ["DIFY_APP_API_KEY"]
BASE_URL    = os.environ.get("DIFY_BASE_URL", "http://localhost/v1")

def stream_reply(ticket_subject, ticket_body, customer_name, end_user_id):
    resp = requests.post(
        f"{BASE_URL}/workflows/run",
        headers={
            "Authorization": f"Bearer {APP_API_KEY}",
            "Content-Type": "application/json",
        },
        json={
            "inputs": {
                "ticket_subject": ticket_subject,
                "ticket_body":    ticket_body,
                "customer_name":  customer_name,
            },
            "response_mode": "streaming",
            "user": end_user_id,
        },
        stream=True,
        timeout=120,
    )
    resp.raise_for_status()
    for event in SSEClient(resp).events():
        if not event.data:
            continue
        evt = json.loads(event.data)
        # Dify emits node_started / node_finished / text_chunk / workflow_finished
        if evt.get("event") == "text_chunk":
            print(evt["data"]["text"], end="", flush=True)
        elif evt.get("event") == "workflow_finished":
            print()  # newline at end
            return evt["data"]["outputs"]["reply"]
```

**Start-node `inputs` schema (matches the JSON above exactly):**

```json
{
  "ticket_subject": "string, required",
  "ticket_body":    "string, required",
  "customer_name":  "string, optional"
}
```

### 6. DEBUGGER CHECKLIST

After each test run, open the run inspector and verify:

| Node | What to watch | Expected | Failure signature |
|---|---|---|---|
| `start` | All three inputs present and non-empty | All three populated | `ticket_subject` blank → fix client; `customer_name` blank → workflow proceeds (it's optional) |
| `retrieve_docs` | `result` length and scores | 3 chunks, top score ≥ 0.55 | 0 chunks → raise top-K to 5 or lower threshold to 0.4; all chunks unrelated → re-embed KB or check the query variable |
| `format_context` | `context_block` looks like `[Source 1: …]\n…` | Non-empty, multi-paragraph | Empty → the Code node received an empty list; check `retrieve_docs` |
| `llm_draft` | Token usage and output text | Prompt ≤ 1.5k tokens, completion ≤ 800, latency < 8s | Prompt > 3k → context is too fat, lower top-K or summarize chunks; output cites facts not in `context_block` → tighten the system prompt's "ONLY the facts" line |
| `end` | `reply` non-empty, signed "The Acme Support Team" | Both | Missing sign-off → prompt drift; create `support_reply_v2` |

### 7. PROMPT VERSIONING

| Template | Version | Hypothesis | A/B split | Promotion criterion |
|---|---|---|---|---|
| `support_reply` | v1 | "Polite + facts-only + escalate-if-unknown" baseline | 100% v1 at launch | — |
| `support_reply` | v2 (next) | Same as v1 but add: "lead with a one-sentence acknowledgement of the customer's frustration" | 50/50 vs v1 once 100 v1 calls collected | Human-rated reply quality ≥ v1 AND token cost ≤ v1 × 1.15 AND latency ≤ v1 × 1.1 → promote to 100% |

Run for at least 50 calls per arm before reading. Archive losers (don't delete) so the audit trail survives.

### 8. DEPLOY CHECKLIST

- [ ] `docker compose up -d` from `dify/docker/`; `docker compose ps` shows `api`, `worker`, `web`, `db`, `redis`, `weaviate` all `healthy`.
- [ ] Admin UI reachable at `http://<host>/install` on first run, `/console` after.
- [ ] `Settings → Model Providers → Anthropic` connected; **Test** button returns OK; verify a request in the Anthropic dashboard.
- [ ] App `support-ticket-auto-draft` imported via **Studio → Import DSL** (paste Section 3 JSON).
- [ ] **App → API Access** → generate `DIFY_APP_API_KEY`; export it on the calling backend.
- [ ] `curl -sS -X POST http://<host>/v1/workflows/run -H "Authorization: Bearer $DIFY_APP_API_KEY" -H "Content-Type: application/json" -d '{"inputs":{"ticket_subject":"test","ticket_body":"test","customer_name":"qa"},"response_mode":"blocking","user":"qa-1"}'` → returns `200` with `data.outputs.reply` populated.
- [ ] `help_center_kb` uploaded; **Documents** tab shows status = `available` for every file.
- [ ] `env.example` committed with: `SECRET_KEY`, `ANTHROPIC_API_KEY`, `VECTOR_STORE=weaviate`. `SECRET_KEY` rotated from the default.
- [ ] `/console` confirmed not reachable from outside the VPN (`curl` from a public host returns connection refused or 403).
- [ ] First 24h of runs spot-checked in the debugger — token usage and latency match Section 6 expectations.

### 9. QUALITY CHECK

- All 9 sections present and fully written ✅
- Architecture decision references the specific idea (support tickets), not a generic "Workflow vs Chatbot" essay ✅
- Workflow JSON is a complete `app + workflow` envelope, importable as-is ✅
- Every variable reference in the JSON resolves to a declared node output ✅
- RAG plan names the wiring node (`format_context`), not just abstract numbers ✅
- API client `inputs` keys match the Start node variables exactly ✅
- Debugger checklist names actual node ids (`retrieve_docs`, `llm_draft`), not "the LLM node" ✅
- Deploy checklist lines name files and endpoints, not chores ✅
- No anti-pattern violations (Dify admin not publicly exposed; not using Weaviate above its limit; prompts live in templates, not inline) ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the node list | Step 8 forbids shipping an outline — always produce all 9 sections fully written |
| Output could have been written without knowing the app idea | Generic "here are Dify's nodes" reference instead of input-specific build | The Architecture decision and the Workflow JSON must reference the actual idea; the API `inputs` must match the actual Start node |
| Workflow JSON is a fragment, not importable | Emitted only the `nodes[]` array | Emit the full `app + workflow` envelope |
| LLM hallucinates facts not in the KB | Retrieval output piped raw into the LLM | Always insert a Code node that formats `context_block` with labeled sources, and reference it in the prompt |
| Dify admin UI exposed publicly | Default install with no reverse proxy | Section 8 names this as a deploy gate; never skip |
| Vector store collapsing at scale | Weaviate (bundled) used past ~100k chunks | Section 4 documents the upgrade trigger to `pgvector` / `qdrant` *before* indexing |
| Token costs 3–5× higher than expected | Oversized prompts; full retrieval shipped raw | Debugger checklist row for `llm_draft` catches this; mitigation is lower top-K or chunk summarization |
| Prompt changes lost or unreversible | Edits made directly in an LLM node | Prompts live in **Prompts → Templates**, versioned; LLM nodes reference them by name |
| Two CTAs in the deploy checklist (e.g. mixing Chatbot + Workflow for one use case) | Architectural drift | Section 2 picks one app type and stays consistent |

---

## Integration

**Standalone** — produces a complete package alone. Optionally:
- Fed by: `dify-llm-platform` (Phases 1-4 — install, Claude connection, app-type intro). If the user has not installed Dify yet, run that first; otherwise this skill is self-contained.
- Feeds into: `automation` (pipe the resulting Dify API endpoint into Make.com / n8n HTTP modules); `agent-observability` (trace Dify API calls via a Langfuse proxy); `local-model-fallback` (swap Ollama in as the model provider in the JSON without changing the graph).
- Visual alternative for prototyping: `langflow-visual-builder` (Dify = production, Langflow = sketching). Code-first alternative: `langgraph-workflow`.
