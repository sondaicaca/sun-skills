---
name: dify-llm-platform
description: "Turns an LLM app idea into a deployable Dify package with Docker setup, model wiring, API contract, and hardening checklist."
---

# dify-llm-platform

Turn a one-line LLM app idea (a chatbot, an agent, a workflow) into a **complete, deployable Dify package**: an architecture decision, copy-paste Docker setup, model wiring, app config, working REST API contract with code, RAG pipeline if needed, and a hardening + delivery checklist. The user copies the output, runs it, and has a production-grade LLM app exposed over HTTPS.

> **Tier B — claude-sonnet.** Platform construction. Deterministic config + opinionated defaults; no security-critical reasoning that needs Tier A.

**The job this skill exists to do well:** most "build me an LLM app" output is thin because it stops at `docker compose up` or hands back a generic chatbot prompt. This skill is opinionated about *depth* — every package carries the architecture rationale, the exact `.env`, the model wiring path, the system prompt with real variables, a tested API call with both blocking *and* streaming, the RAG params if RAG is on, and the reverse-proxy + auth hardening. If the output could have been written without knowing the user's specific use case, it failed.

The sibling `dify-advanced.md` is a **reference card** for power-user features (node taxonomy, prompt versioning, debugger). This skill *uses* that reference but does not require it — every package this skill ships is complete on its own.

---

## When to use / when not to

**Use it** whenever the user wants to ship a real LLM-powered application with an API, an admin UI, conversation memory, or RAG — including casual phrasings ("give me a chatbot backend", "I need a Claude API with a UI", "host an AI workflow with logs"). Use it when they name Dify directly, and also when they describe Dify's job without naming it.

**Don't use it** for:
- Pure visual prototyping with no production target → `langflow-visual-builder`.
- Code-first stateful agent graphs (LangGraph DAGs) → `langgraph-workflow`.
- Multi-agent crews with role delegation → `crewai-multi-agent`.
- Observability/tracing of an existing app → `agent-observability` (pairs with Dify, doesn't replace it).
- Pure local-model inference with no app layer → `local-model-fallback` / `ollama-runner`.

---

## Workflow

**Step 1 — Lock the brief.** Collect: use_case, app_type, model, rag, deploy_target, auth_mode. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `app_type` — default to `auto` and pick using the Architecture Decision rules below; mark the choice "(inferred)" so the user can override.

**Step 2 — Decide architecture.** Pick chatbot vs agent vs workflow against the rules below. Pick the model. Decide RAG yes/no. Decide the deployment target and auth posture. Write the decision before writing any config — the rest of the package follows from it.

**Step 3 — Produce the setup block.** Full Docker Compose path, full `.env` with every key the chosen architecture needs, minimum hardware, first-boot URL. Copy-paste must work.

**Step 4 — Wire the model + (if RAG) the knowledge base.** Exact UI path, exact config values (top-k, threshold, chunking, embedding model), and the trade-off explained in one line.

**Step 5 — Configure the app.** Write the actual system prompt with real `{{variables}}` mapped to the use case, not a placeholder. For agents: pick tools. For workflows: name the nodes and what each does.

**Step 6 — Write the API contract.** A working Python (or curl) example in **both** blocking and streaming modes, with the exact endpoint, headers, payload, and one-line of what the response looks like. The user should be able to copy this and curl it.

**Step 7 — Harden + ship.** Reverse proxy, auth, vector-store sizing rule, debugger checkpoint, prompt versioning note. Then the delivery checklist.

**Step 8 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Platform craft

### App-type selection (the most common mistake)

Three Dify app types, and people pick the wrong one constantly. The rule:

| Signal in the use case | Pick |
|---|---|
| One persona, free-form Q&A, optional RAG, memory across turns | **Chatbot** |
| Needs to call tools (web search, calculator, custom HTTP API) and decide which to use | **Agent** |
| Deterministic pipeline — same input shape, same node sequence, branching on data | **Workflow** |

If the use case mentions a *pipeline* of steps with branching ("first classify, then if X do Y else Z, then summarize"), it is a Workflow even if it feels conversational. If it mentions *deciding what to do*, it is an Agent. If it's "answer questions about X", it is a Chatbot. Mixing Chatbot + Workflow for the same use case is a registered anti-pattern — pick one.

### Model selection

| Use case shape | Model |
|---|---|
| Customer-facing, cost-sensitive, mostly Q&A | claude-sonnet-4-6 (default) |
| Reasoning-heavy, legal/medical/financial, complex agents | claude-opus-4-6 |
| Air-gapped, local-only, regulated environment | Ollama (llama3.2 / mistral / deepseek) via host.docker.internal |
| Cheap classification / routing inside a workflow node | claude-haiku-4-5 or local |

Mixed-model workflows are encouraged: put haiku on the classifier node, sonnet on the answer node. Dify's per-node model selector is exactly for this.

### RAG params (where most chatbots fail)

When `rag: true`, the defaults that work for ~80% of cases:

- **Chunking:** 500 tokens, 50 overlap. Drop to 300/30 for short snippets (FAQ); go to 800/80 for long technical PDFs.
- **Embedding:** `text-embedding-3-small` for English; `multilingual-e5-large` if the corpus is multilingual.
- **Retrieval Top-K:** 3 for chatbots, 5 for agents (more context, more tool selection).
- **Score threshold:** 0.5. Raise to 0.7 if the bot is hallucinating from irrelevant chunks; lower to 0.3 if it's saying "I don't know" too often.
- **Vector store:** Weaviate bundled is fine ≤100k chunks. Above that, switch to `pgvector` or `Qdrant` — bundled Weaviate is a registered anti-pattern at scale.

### API mode (blocking vs streaming)

Always show both. Rule: **blocking** for back-office, batch, and integrations where the consumer doesn't render token-by-token. **Streaming** (SSE) for any user-facing UI — perceived latency drops by ~70% even when total time is the same. Don't ship a chat product without streaming.

### Hardening (non-negotiable for prod)

- **Never** expose `http://localhost/install` to the public internet. Reverse proxy (Nginx or Caddy) + auth (basic-auth minimum, SSO if available).
- Set `SECRET_KEY` to a real 32-char random string, never the example value.
- Keep `ANTHROPIC_API_KEY` in `.env`, never in the compose file, never committed.
- Turn on Dify's workflow debugger on first run — token costs are routinely 3–5× higher than expected; the debugger shows it per-node.
- Prompt changes: use Dify's built-in versioning (v1/v2/v3 + A/B traffic split). Never edit prompts via CLI — version control is the whole point.

---

## Output format

Always deliver all nine sections, in this order. Never deliver an outline in place of the full package.

```
## DIFY LLM APP — [name]

### 1. BRIEF
Use case · App type · Model · RAG · Deploy target · Auth mode

### 2. ARCHITECTURE DECISION
[one paragraph: why this app type, why this model, why this RAG choice, why this deploy posture]

### 3. SETUP
[full docker compose path + full .env block + minimum hardware + first-boot URL]

### 4. MODEL CONNECTION
[exact admin UI path + config values + (if RAG) knowledge base config]

### 5. APP CONFIG
[system prompt with real {{variables}}, tools/nodes filled out for the use case]

### 6. API CONTRACT
[blocking example + streaming example, both runnable]

### 7. OPERATIONS
[reverse proxy + auth + vector store sizing + debugger checkpoint + prompt versioning]

### 8. DELIVERY CHECKLIST
[the boxes the user must tick before declaring done]

### 9. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"build me a production support chatbot with Claude that answers from our PDF docs, exposed as a REST API"* — use_case: customer support Q&A grounded in product PDFs; app_type: auto; model: claude-sonnet-4-6 (default); rag: true (inferred from "answers from our PDF docs"); deploy_target: vps (inferred from "production"); auth_mode: basic-auth.

### 1. BRIEF
Use case: customer support chatbot that answers from product PDFs · App type: **Chatbot** (inferred — free-form Q&A, one persona, RAG-grounded) · Model: **claude-sonnet-4-6** · RAG: **on** (Weaviate bundled, will warn at 100k chunks) · Deploy target: **VPS** (single-host Docker Compose, Caddy in front) · Auth mode: **basic-auth on admin UI; bearer API key for app**.
Name: **support-bot-v1**.

### 2. ARCHITECTURE DECISION
A Chatbot — not an Agent or Workflow — because the job is "answer support questions from a documented corpus" with no tool use and no branching pipeline. Sonnet over Opus because support Q&A is high-volume and cost-sensitive; Opus is reserved for escalated reasoning, which can be a separate `claude-opus-4-6` model selection on a future `escalate` agent. RAG is on because the answers must be grounded in PDFs, not the model's prior — without RAG, the bot will confidently hallucinate product details. Deploy on a single VPS with Caddy as reverse proxy + basic-auth on `/install` and `/console`; the app's `/v1/chat-messages` endpoint stays open behind a per-app bearer key, which is the integration surface. Weaviate bundled is fine until the corpus exceeds 100k chunks (about 5k pages of PDF) — at that point migrate to Qdrant.

### 3. SETUP

```bash
# Single-host VPS (Ubuntu 22.04+, 4 CPU / 8 GB RAM / 40 GB disk recommended for prod RAG)
ssh user@your-vps
sudo apt update && sudo apt install -y docker.io docker-compose-plugin

git clone https://github.com/langgenius/dify.git
cd dify/docker
cp .env.example .env
```

Edit `.env` — fill these exact keys:

```bash
# .env — support-bot-v1
SECRET_KEY=REPLACE_WITH_openssl_rand_-hex_16    # run: openssl rand -hex 16
CONSOLE_WEB_URL=https://bot.example.com
CONSOLE_API_URL=https://bot.example.com
SERVICE_API_URL=https://bot.example.com
APP_WEB_URL=https://bot.example.com

# Model providers
ANTHROPIC_API_KEY=sk-ant-REPLACE
# OPENAI_API_KEY=sk-REPLACE    # only if you also want GPT models

# Vector store — bundled Weaviate is fine for now
VECTOR_STORE=weaviate

# Storage (default local; swap to S3 for multi-host)
STORAGE_TYPE=local

# Postgres + Redis — defaults are fine for single-host
DB_USERNAME=postgres
DB_PASSWORD=REPLACE_WITH_strong_password
REDIS_PASSWORD=REPLACE_WITH_strong_password
```

Bring it up:

```bash
docker compose up -d
docker compose ps          # all services should be 'running'
docker compose logs -f api # watch the API boot for ~30s
```

First boot: open `http://localhost/install` (over SSH tunnel, not public) and create the admin account. Then point Caddy at it (see section 7).

### 4. MODEL CONNECTION

In Dify Admin UI (logged in as the admin you just created):

```
Settings (gear icon, top right)
  → Model Providers
  → Anthropic
  → "Setup"
  → API Key: sk-ant-...  (the one in .env)
  → Save
  → Test: should return "Connection successful"
  → System Reasoning Model: claude-sonnet-4-6
  → Embedding Model: leave OpenAI text-embedding-3-small (or switch to Anthropic if available)
```

**Knowledge Base setup (RAG):**

```
Top nav → Knowledge → "Create Knowledge Base"
  → Name: support-pdfs
  → Upload: drag every product PDF (or import from URL / Notion)
  → Chunking:
       Mode: Automatic
       Max chunk: 500 tokens
       Overlap: 50 tokens
  → Embedding model: text-embedding-3-small
  → Indexing mode: High Quality (vector + keyword hybrid)
  → Save → wait 1–10 min per doc → status should turn green
```

In the chatbot app, set retrieval:
```
Context → Add Knowledge Base → support-pdfs
  → Top K: 3
  → Score threshold: 0.5
  → Rerank: enabled (uses the embedding model again to reorder)
```

### 5. APP CONFIG

```
Studio → Create App → Chatbot (Basic)
  → Name: support-bot-v1
  → Description: Answers product questions from our PDF documentation.
  → Model: claude-sonnet-4-6
  → Temperature: 0.2   (factual — low temp keeps it close to the docs)
  → Max tokens: 1024
```

**System prompt** (paste verbatim into the System Prompt field — every variable maps to a real input):

```
You are the support assistant for {{product_name}}.

Your job: answer the user's question using ONLY the context retrieved from our
product documentation. If the documentation does not cover the question, say
exactly: "I don't have that in our docs — I'll route this to a human." and stop.

Rules:
- Cite the source title in brackets at the end of each fact, like [Setup Guide].
- Never invent product features, prices, or version numbers.
- If the user asks about pricing or contracts, do not guess — route to a human.
- Use the user's name when greeting: hello, {{user_name}}.
- Keep answers under 6 sentences unless the user asks for detail.

Context (retrieved from knowledge base):
{{#context#}}

User question:
{{#sys.query#}}
```

Variables to declare in the Variables panel:
- `product_name` — text, default `"Acme Cloud"`, shown in opener.
- `user_name` — text, default `"there"`, populated by the calling app.

**Pre-launch conversation opener** (optional but recommended):
```
Hi {{user_name}}! I'm the {{product_name}} support assistant.
Ask me anything from our docs — setup, features, troubleshooting, integrations.
```

Click **Publish** → top-right → "Publish app". Then **API Access** tab → generate API key → copy as `app-xxxx`.

### 6. API CONTRACT

**Endpoint:** `POST {BASE_URL}/v1/chat-messages`
**Auth:** `Authorization: Bearer app-xxxx`
**Returns:** JSON with `answer`, `conversation_id`, `message_id`, `metadata.usage` (tokens + cost).

**Blocking mode** (back-office, integrations, Slack bots, Make.com nodes):

```python
import requests

APP_API_KEY = "app-xxxx"           # from Studio → App → API Access
BASE_URL = "https://bot.example.com/v1"

def ask(question: str, user_id: str, conversation_id: str = "") -> dict:
    r = requests.post(
        f"{BASE_URL}/chat-messages",
        headers={
            "Authorization": f"Bearer {APP_API_KEY}",
            "Content-Type": "application/json",
        },
        json={
            "inputs": {
                "product_name": "Acme Cloud",
                "user_name": "Son",
            },
            "query": question,
            "response_mode": "blocking",
            "conversation_id": conversation_id,    # "" = start new thread
            "user": user_id,                       # your stable end-user id
        },
        timeout=60,
    )
    r.raise_for_status()
    return r.json()

result = ask("How do I rotate my API key?", user_id="user-001")
print(result["answer"])
print("tokens:", result["metadata"]["usage"]["total_tokens"])
```

**Streaming mode** (SSE — for the actual chat UI):

```python
import requests, json

def ask_stream(question: str, user_id: str, conversation_id: str = ""):
    with requests.post(
        f"{BASE_URL}/chat-messages",
        headers={
            "Authorization": f"Bearer {APP_API_KEY}",
            "Content-Type": "application/json",
            "Accept": "text/event-stream",
        },
        json={
            "inputs": {"product_name": "Acme Cloud", "user_name": "Son"},
            "query": question,
            "response_mode": "streaming",
            "conversation_id": conversation_id,
            "user": user_id,
        },
        stream=True,
        timeout=120,
    ) as r:
        r.raise_for_status()
        for line in r.iter_lines():
            if not line or not line.startswith(b"data: "):
                continue
            chunk = json.loads(line[6:])
            if chunk.get("event") == "message":
                print(chunk["answer"], end="", flush=True)
            elif chunk.get("event") == "message_end":
                print()  # newline
                return chunk.get("metadata", {})

ask_stream("Walk me through setting up SSO.", user_id="user-001")
```

**curl smoke test** (run this on first deploy, before wiring any client):

```bash
curl -X POST "https://bot.example.com/v1/chat-messages" \
  -H "Authorization: Bearer app-xxxx" \
  -H "Content-Type: application/json" \
  -d '{
    "inputs": {"product_name":"Acme Cloud","user_name":"smoke"},
    "query": "What is your name?",
    "response_mode": "blocking",
    "conversation_id": "",
    "user": "smoke-test"
  }'
```

Expected: a JSON body with an `answer` field. If you get HTML, the reverse proxy is mis-routing.

### 7. OPERATIONS

**Reverse proxy (Caddy) — recommended over Nginx for auto-HTTPS:**

```caddyfile
# /etc/caddy/Caddyfile
bot.example.com {
    # Auto-HTTPS via Let's Encrypt

    # Lock down the admin UI behind basic-auth
    @console path /install* /console* /api/console*
    basic_auth @console {
        admin $2a$14$REPLACE_WITH_caddy_hash_password_output
    }

    reverse_proxy localhost:80
}
```

Generate the basic-auth hash: `caddy hash-password` (interactive). Reload: `sudo systemctl reload caddy`.

The public bearer-key API at `/v1/*` stays open — auth is the per-app API key. The admin UI at `/install` and `/console` is behind basic-auth, which is the actual attack surface.

**Vector store sizing:**
- ≤ 100k chunks (≈5k PDF pages): bundled Weaviate is fine.
- 100k–1M chunks: migrate to **pgvector** (reuses your Postgres) or **Qdrant** (better recall at scale).
- > 1M chunks: Qdrant, sharded; revisit chunking strategy (likely chunks are too small).

**Debugger checkpoint (first run, mandatory):** run 5 representative questions through the chatbot, open Studio → Logs → click any conversation → expand each node. Check token usage. If the answer node uses > 4k tokens consistently, your Top-K is too high or chunks are too large — tune before launch.

**Prompt versioning:** any prompt change goes through Studio → Prompts → "New Version" (v1, v2, v3 …). Assign % traffic per version under A/B Test. Never SSH in and edit raw config — Dify's built-in versioning is the audit trail.

**Logs + cost:** Studio → Monitoring shows per-app cost, latency p50/p95, and answer-quality thumbs. Wire `agent-observability` if you need full Langfuse tracing.

### 8. DELIVERY CHECKLIST
- [ ] Docker Compose up; `docker compose ps` shows all green
- [ ] `.env` has real (not example) `SECRET_KEY`, `DB_PASSWORD`, `REDIS_PASSWORD`, `ANTHROPIC_API_KEY`
- [ ] Anthropic provider connected; test connection succeeded
- [ ] Knowledge Base `support-pdfs` indexed; status green; spot-check retrieval on 3 known questions
- [ ] Chatbot app published; API key `app-xxxx` generated and stored in your secrets manager (not in git)
- [ ] curl smoke test returns a real JSON `answer`
- [ ] Caddy/Nginx in front; HTTPS valid; `/install` and `/console` require basic-auth from a fresh incognito session
- [ ] First 5 conversations reviewed in Studio → Logs; token usage within expectation
- [ ] Prompt is in v1; A/B test slot reserved for v2

### 9. QUALITY CHECK
- All 9 sections present and fully written ✅
- Architecture decision names *why* this app type, not just *which* ✅
- `.env` lists every key the chosen architecture needs, with replace-me values flagged ✅
- System prompt uses the user's real `{{variables}}`, not placeholder names ✅
- API contract shows both blocking AND streaming, both runnable ✅
- Reverse proxy + auth block specified — admin UI is not exposed raw ✅
- Vector store sizing rule stated for the chosen store ✅
- Debugger checkpoint included before "done" ✅
- Output references the actual input (support, PDFs, Claude) — not a generic chatbot ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the architecture decision | Step 8 forbids shipping an outline — produce all 9 sections fully written |
| Output could have been written for any chatbot | Generic system prompt, generic API code | System prompt must use the user's variables; API code must use their real BASE_URL and key shape |
| Admin UI exposed on public IP | Skipped Caddy/Nginx + basic-auth step | Section 7 is non-negotiable — `/install` and `/console` always behind auth |
| Bundled Weaviate at 500k chunks → recall collapse | Ignored the sizing rule | State the chunk-count rule explicitly; ≥100k chunks → pgvector or Qdrant |
| Token bill 3–5× expected | Skipped first-run debugger sweep | Section 7 debugger checkpoint is part of the delivery checklist |
| Chat product feels slow | Shipped blocking mode for a user-facing UI | Streaming SSE is mandatory for any UI; blocking is for back-office only |
| Bot hallucinates product features | RAG threshold too low or RAG missing | Set threshold 0.5+, mandate "I don't have that in our docs" fallback in the system prompt |
| Prompt drift; nobody knows which version is live | Edited prompts via CLI/raw DB | Always Studio → Prompts → New Version; the versioning is the audit trail |
| Picked Chatbot for a branching pipeline | App-type misclassification | Re-run the app-type table; "first classify, then if X..." is a Workflow, not a Chatbot |
| `SECRET_KEY` left as the example value | Copy-pasted `.env.example` blind | `openssl rand -hex 16` and replace; the checklist asks for it |

---

## Quality check

- Brief restates every input field, with "(inferred)" marked on any field the user didn't specify
- Architecture decision is one paragraph explaining *why this app type*, *why this model*, *why this RAG choice*, *why this deploy posture* — not just *what*
- Setup block has the **full** `.env`, not a "and the usual keys" gesture
- Model connection block names the exact admin UI path (Settings → Model Providers → Anthropic → …) — a user can follow it without guessing
- System prompt uses real `{{variables}}` that map to the use case, not `{{variable_1}}`
- API contract shows blocking AND streaming, both runnable, with the user's real BASE_URL
- Operations block always includes: reverse proxy + auth, vector-store sizing rule, debugger checkpoint, prompt versioning
- Delivery checklist has at least one item per section so the user can self-verify
- Nothing in the output could have been written without knowing the input — every section names the use case concretely

---

## Integration

**Standalone** — produces a complete deployable Dify package alone. Optionally:
- Fed by: `scope-arbiter-protocol` (sanity-check scope before building), `api-first-decision-protocol` (when deciding API vs build).
- Feeds into: `agent-observability` (wire Langfuse to trace Dify API calls), `automation` (pipe Dify's REST API into Make.com / n8n / Zapier), `local-model-fallback` (Ollama as an additional Model Provider in Dify).
- Reference sibling: `dify-advanced.md` — deeper card on workflow nodes, prompt versioning UI, and the debugger. This skill ships a full package without it; read the sibling when the user wants to push beyond the chatbot/agent/workflow basics covered here.
- Decision boundary: visual prototyping with no production target → `langflow-visual-builder`. Code-first stateful agent graphs → `langgraph-workflow`. Multi-agent role delegation → `crewai-multi-agent`. Dify is the production-with-UI-and-API choice.
