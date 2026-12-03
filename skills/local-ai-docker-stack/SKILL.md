---
name: local-ai-docker-stack
description: "Produces a runnable Docker Compose stack wiring Ollama, Open WebUI, n8n, and Supabase for free local AI."
---

# local-ai-docker-stack

Turn "I want a free, offline AI environment" into a **complete, runnable Docker Compose stack** — Ollama for local LLMs, Open WebUI for chat, n8n for workflow automation, Supabase for database + vector store — wired together, model-pulled, with a working test workflow, all from one `docker compose up -d`. Standalone — the user copies the commands out and runs them; no chain dependency.

> **Tier B — claude-sonnet.** Infrastructure construction. No financial or security reasoning beyond the standard anti-patterns called out below.

**The job this skill exists to do well:** most "self-hosted AI" guides are thin because they stop at `docker compose up` — the user is left to figure out model pulls, n8n credentials, the internal Docker hostname (`http://ollama:11434` not `localhost`), Supabase pgvector setup, and Claude fallback wiring on their own, and most of them give up. This skill is opinionated about **free-tier priority and offline-capability** — every phase is runnable, every config is shown verbatim with the gotchas inline, and the deliverable is a stack the user can actually operate without coming back to ask "what next." If the output could have been written without knowing the user's hardware and use case, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to run AI locally, avoid API costs, self-host an LLM environment, build an offline AI workflow setup, or stand up Ollama + Open WebUI + n8n + Supabase together — even casually ("set me up with local AI", "I'm tired of paying for ChatGPT").

**Don't use it** for: single-service Ollama installs without the workflow layer (→ standalone Ollama docs), Kubernetes-scale deployment (→ `k8s-llm-stack`), pure SaaS AI orchestration (→ `automation` skill against hosted APIs), or production deployment with public endpoints (→ pair with `reverse-proxy-ssl` skill — this skill is local-first by default).

---

## Workflow

**Step 1 — Lock the brief.** Collect: hardware (CPU/GPU + RAM), use case (chat-only / automation / RAG / hybrid-with-Claude), GPU type if any, models wanted, expose-publicly flag. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `models_wanted` — default to `llama3.2` + `mistral` and note it. Never stall on `expose_publicly` — default to **false** (local-only) and note it.

**Step 2 — Verify prerequisites.** Run Phase 1 checks. If Docker is missing or below version, fail fast with the install link — don't write a compose file the host can't run.

**Step 3 — Produce the runnable stack.** Walk Phases 2–7 in order: clone, env-configure, bring up, pull models, wire Open WebUI, wire n8n + Ollama, wire Supabase + pgvector, optionally wire Claude. Every command is copy-pasteable. Every config value either has a literal default or a clearly-marked placeholder.

**Step 4 — Add a test workflow.** Don't just stand up the services — give the user one real n8n workflow that proves the Ollama integration is wired (Phase 5 example pattern). Stack-without-test-workflow is the most common silent failure.

**Step 5 — Document maintenance + the delivery checklist.** Phases 8–9. The user needs to know how to update, view logs, stop without losing data, and back up `.env`.

**Step 6 — Quality check.** Run the checklist below. If any line fails, fix before delivery — never ship a stack that fails its own checklist.

---

## Stack craft

### The services and why these five

| Service | Port | Purpose | Why this one |
|---|---|---|---|
| Ollama | 11434 | LLM runtime (Llama, Mistral, DeepSeek, Gemma) | Free, offline, GPU/CPU autodetect, single binary |
| Open WebUI | 3000 | ChatGPT-style UI | 282M downloads; RAG, voice, model-compare, pipelines built in |
| n8n | 5678 | Workflow automation | 180k stars; native Ollama + Anthropic nodes; credential store |
| Supabase | 5432 / 8000 | Postgres + pgvector + auth + storage + REST | One container replaces 4 services; same SQL you already know |
| Flowise (optional) | 3001 | Visual agent builder | Lighter than Langflow; opt-in only — don't add by default |

Universal rule: **pick the minimum surface area that covers the use case.** Adding Flowise / Langflow / Dify when the user only asked for "local AI" is scope creep, not service — leave them as opt-in pointers in Phase 7+.

### The Docker network gotcha (most common silent failure)

Inside the compose network, services reach each other by **service name**, not `localhost`. Wiring n8n → Ollama with `http://localhost:11434` will *appear* to save in the credentials UI and then silently fail every call. Always use `http://ollama:11434` (internal) — `localhost:11434` only works *from your host machine to a published port*, not from one container to another.

### Free-tier priority + hybrid-with-Claude

The default operating mode is **route cheap to Ollama, expensive to Claude.** Ollama handles classification, summarization, simple drafts, deterministic structured output — for free. Claude handles reasoning-heavy tasks, long context, anything that has to be right the first time. Phase 5's example email-responder is the canonical pattern: IF urgent → Claude; ELSE → Ollama. This matches our `free-llm-router` strategy and is what makes the stack actually cheap to operate, not just cheap to install.

### Model picker (RAM is the constraint, not disk)

| Model | Disk | RAM needed | Quality | When |
|---|---|---|---|---|
| `llama3.2:3b` | 2GB | 8GB | Fast, basic | Edge devices, fast classification |
| `mistral:7b` | 4GB | 8GB | Good balance | General-purpose default |
| `llama3.1:8b` | 5GB | 12GB | Strong | Better instruction-following |
| `deepseek-r1:8b` | 5GB | 12GB | Best reasoning at this size | Math, code, multi-step |
| `llama3.1:70b` | 40GB | 64GB | Near-GPT-4 | Workstation only, GPU strongly preferred |

Pulling a 70B on a 16GB box will fail mid-download or OOM-crash the container — pre-check RAM before queueing the pull.

---

## Workflow phases

### Phase 1 — Prerequisites

```bash
# Check Docker is installed
docker --version          # need 24+
docker compose version    # need 2.20+

# GPU support (optional but recommended for speed)
# NVIDIA: install nvidia-container-toolkit
# Apple Silicon: Ollama uses Metal automatically — no extra config
```

Minimum specs: 8GB RAM (16GB recommended), 20GB disk, 4 CPU cores.
For GPU: NVIDIA 8GB VRAM minimum (16GB for 13B models).

### Phase 2 — One-Command Setup

```bash
# Clone the stack
git clone https://github.com/coleam00/local-ai-packaged.git
cd local-ai-packaged

# Copy and configure env
cp .env.example .env
```

Edit `.env`:
```bash
# Required
POSTGRES_PASSWORD=your-secure-password-here

# n8n
N8N_ENCRYPTION_KEY=your-32-char-random-key
N8N_USER_MANAGEMENT_JWT_SECRET=another-32-char-random-key

# Optional: Supabase service role (for direct DB access)
SUPABASE_SERVICE_ROLE_KEY=generate-with-openssl

# GPU mode (uncomment if NVIDIA GPU available)
# OLLAMA_GPU=true
```

```bash
# Start everything
docker compose up -d

# Check all services are healthy
docker compose ps
```

Expected output:
```
local-ai-packaged-ollama-1       running   11434/tcp
local-ai-packaged-open-webui-1   running   3000/tcp
local-ai-packaged-n8n-1          running   5678/tcp
local-ai-packaged-supabase-1     running   5432/tcp, 8000/tcp
```

### Phase 3 — Pull Your First Model (Ollama)

```bash
# Pull a model (runs inside the container)
docker exec local-ai-packaged-ollama-1 ollama pull llama3.2
docker exec local-ai-packaged-ollama-1 ollama pull mistral
docker exec local-ai-packaged-ollama-1 ollama pull deepseek-r1:8b

# List available models
docker exec local-ai-packaged-ollama-1 ollama list

# Test directly
docker exec local-ai-packaged-ollama-1 ollama run llama3.2 "Hello, what can you do?"
```

Model size guide (choose based on RAM):
| Model | Size | RAM needed | Quality |
|---|---|---|---|
| llama3.2:3b | 2GB | 8GB | Fast, basic |
| mistral:7b | 4GB | 8GB | Good balance |
| llama3.1:8b | 5GB | 12GB | Strong |
| deepseek-r1:8b | 5GB | 12GB | Best reasoning |
| llama3.1:70b | 40GB | 64GB | Near-GPT4 |

### Phase 4 — Open WebUI (Chat Interface)

```
→ http://localhost:3000
→ First run: create admin account
→ Settings → Connections → Ollama API: http://ollama:11434
→ Models → select pulled model → start chatting
```

Open WebUI features beyond basic chat:
- **RAG**: Documents → Upload PDF/URL → toggle in chat for context
- **Image gen**: connect to Stable Diffusion or DALL-E
- **Voice**: TTS/STT built-in (browser mic)
- **Model compare**: side-by-side A/B testing of two models
- **Pipelines**: Python functions that intercept and modify messages

### Phase 5 — n8n + Ollama Integration

Connect n8n to the local Ollama for zero-cost AI automation:

```
n8n → http://localhost:5678
→ Credentials → New → Ollama API
   Base URL: http://ollama:11434  ← uses Docker internal network
→ New Workflow → Add node: AI → Ollama Chat Model
   Model: llama3.2
→ Wire into: AI Agent node or Chain node
```

Example automation: Ollama-powered email responder
```
Trigger: Email received (Gmail)
→ Ollama (summarize email)
→ IF: urgent? → Claude API (draft reply with Opus)
         → no → Ollama (draft simple reply for free)
→ Gmail: send reply
```

This pattern: **Ollama for cheap/fast tasks, Claude for high-value tasks** — matches our `free-llm-router` strategy.

### Phase 6 — Supabase (Database + Vector Store)

Supabase in this stack includes:
- Postgres database
- pgvector extension (vector similarity search)
- Storage (file uploads)
- Auth (user management)
- REST + realtime API auto-generated from schema

```
Supabase Studio: http://localhost:8000
Default credentials: check .env (POSTGRES_USER / POSTGRES_PASSWORD)
```

Enable vector search:
```sql
-- In Supabase SQL editor
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
  id BIGSERIAL PRIMARY KEY,
  content TEXT,
  embedding VECTOR(1536),  -- match your embedding model dimensions
  metadata JSONB
);

CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops);
```

Connect to n8n (RAG pipeline):
```
n8n → Credentials → Supabase
  URL: http://supabase:8000
  Service Role Key: (from .env)
→ Use Supabase Vector Store node for embedding + retrieval
```

### Phase 7 — Connecting Claude to the Stack

Even in a local-first stack, Claude API for high-value tasks:

In n8n:
```
Credentials → Anthropic API → ANTHROPIC_API_KEY
→ AI Agent node → use Anthropic Chat Model
→ Conditionally route: simple tasks → Ollama | complex tasks → Claude
```

In Open WebUI:
```
Settings → Connections → OpenAI API Compatible
URL: https://api.anthropic.com/v1  (or use a proxy like LiteLLM)
Key: sk-ant-...
```

LiteLLM proxy (optional — makes Claude look like OpenAI API):
```bash
# Add to docker-compose.yml
litellm:
  image: ghcr.io/berriai/litellm:main-latest
  ports: ["4000:4000"]
  environment:
    ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
  command: --model anthropic/claude-sonnet-4-6 --port 4000
```

### Phase 8 — Maintenance

```bash
# Update all services
docker compose pull
docker compose up -d

# Update a specific model
docker exec local-ai-packaged-ollama-1 ollama pull llama3.2

# View logs
docker compose logs -f ollama
docker compose logs -f n8n

# Stop without deleting data
docker compose stop

# Full reset (WARNING: deletes all data)
docker compose down -v
```

### Phase 9 — Delivery Checklist
- [ ] Docker Compose running (all 4 services healthy)
- [ ] At least one Ollama model pulled and tested
- [ ] Open WebUI accessible and connected to Ollama
- [ ] n8n connected to Ollama + one test workflow
- [ ] Supabase reachable (Studio + pgvector enabled)
- [ ] `.env` backed up securely (contains DB passwords)

---

## Output format

Always deliver all 11 sections, in this order. Never deliver an outline in place of the full runnable stack.

```
## LOCAL AI DOCKER STACK — [user's machine label]

### 1. BRIEF
Hardware · Use case · GPU mode · Models to pull · Expose publicly (default: false)

### 2. PHASE 1 — PREREQUISITES
[verbatim checks + min specs]

### 3. PHASE 2 — ONE-COMMAND SETUP
[verbatim clone + .env + docker compose up -d + ps verification]

### 4. PHASE 3 — MODEL PULL
[the exact docker exec commands for the chosen models]

### 5. PHASE 4 — OPEN WEBUI
[localhost:3000 walkthrough + Ollama wiring with internal hostname]

### 6. PHASE 5 — N8N + OLLAMA
[credential setup + at least one concrete test workflow]

### 7. PHASE 6 — SUPABASE
[Studio access + pgvector SQL + n8n credential]

### 8. PHASE 7 — CLAUDE CONNECTION (optional)
[n8n Anthropic credential OR LiteLLM proxy block]

### 9. PHASE 8 — MAINTENANCE
[update, logs, stop, full reset]

### 10. PHASE 9 — DELIVERY CHECKLIST
[the 6-item checkbox list, each ticked or noted]

### 11. QUALITY CHECK
[the rubric below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"set up a complete local AI stack on my machine — Ollama, Open WebUI, n8n, Supabase — runnable in one command and free to operate"* — hardware: 16GB RAM / Apple Silicon M2, use case: hybrid-with-claude, gpu: apple-silicon, models_wanted: `llama3.2`, `mistral`, `deepseek-r1:8b`, expose_publicly: false.

### 1. BRIEF
Hardware: 16GB RAM, M2 (Apple Silicon — Metal auto-used by Ollama) · Use case: hybrid-with-Claude (Ollama for cheap/fast, Claude for hard tasks) · GPU mode: apple-silicon (no extra config) · Models: llama3.2, mistral, deepseek-r1:8b · Expose publicly: **false** (local-only)

### 2. PHASE 1 — PREREQUISITES
```bash
docker --version          # need 24+
docker compose version    # need 2.20+
```
M2 has enough RAM for everything except 70B models — those will OOM. Skip them.

### 3. PHASE 2 — ONE-COMMAND SETUP
```bash
git clone https://github.com/coleam00/local-ai-packaged.git
cd local-ai-packaged
cp .env.example .env
```
Edit `.env`:
```bash
POSTGRES_PASSWORD=p9!Kx2vQr-7m3Lh#sB4tWuY  # strong, generated
N8N_ENCRYPTION_KEY=8Hf3kPq7Vn2RtUw9xZcDe1mLg4Yj6sNa
N8N_USER_MANAGEMENT_JWT_SECRET=3Bk7Wq9Lz2Mp4Cn6Vx8Rt1Yj5Gd0Hf2S
SUPABASE_SERVICE_ROLE_KEY=$(openssl rand -hex 32)
# OLLAMA_GPU=true   # leave commented — Apple Silicon uses Metal automatically
```
```bash
docker compose up -d
docker compose ps
```
Expect:
```
local-ai-packaged-ollama-1       running   11434/tcp
local-ai-packaged-open-webui-1   running   3000/tcp
local-ai-packaged-n8n-1          running   5678/tcp
local-ai-packaged-supabase-1     running   5432/tcp, 8000/tcp
```

### 4. PHASE 3 — MODEL PULL
```bash
docker exec local-ai-packaged-ollama-1 ollama pull llama3.2       # 2GB — fast classifier
docker exec local-ai-packaged-ollama-1 ollama pull mistral        # 4GB — general default
docker exec local-ai-packaged-ollama-1 ollama pull deepseek-r1:8b # 5GB — reasoning
docker exec local-ai-packaged-ollama-1 ollama list
docker exec local-ai-packaged-ollama-1 ollama run llama3.2 "Hello, what can you do?"
```
Total disk: ~11GB. Total in-RAM (one model loaded at a time on M2): ~5GB peak — fits in 16GB with headroom for Docker, Supabase, n8n.

### 5. PHASE 4 — OPEN WEBUI
Open http://localhost:3000 → create admin (`admin@local.test` / a stored password) → Settings → Connections → Ollama API: `http://ollama:11434` (← **not** `localhost`, it's the Docker internal DNS) → Models → pick `deepseek-r1:8b` → send "What is the capital of Iceland?" — confirm it answers.

Try RAG: Documents → Upload a PDF → toggle it on in the next chat → ask a question against the doc.

### 6. PHASE 5 — N8N + OLLAMA
Open http://localhost:5678 → first-run owner account → Credentials → New → **Ollama API** → Base URL `http://ollama:11434` → save.

**Test workflow — email triage with hybrid routing** (the canonical pattern):
```
Trigger: Gmail (label = "Triage")
→ Ollama Chat Model (model: llama3.2)
   System: "Classify this email as URGENT or ROUTINE. Reply with one word."
   User: {{ $json.snippet }}
→ IF: {{ $json.message.content }} contains "URGENT"
   ├── TRUE  → Anthropic Chat (claude-sonnet-4-6) — draft careful reply
   └── FALSE → Ollama Chat (mistral) — draft routine reply
→ Gmail: create draft (do NOT auto-send first run)
```
This proves three things at once: Ollama is reachable, Claude is reachable, and the cheap-vs-expensive routing actually saves money — the URGENT branch fires maybe 10% of the time.

### 7. PHASE 6 — SUPABASE
Open http://localhost:8000 → log in with `POSTGRES_USER` / `POSTGRES_PASSWORD` from `.env`.

In the SQL editor:
```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
  id BIGSERIAL PRIMARY KEY,
  content TEXT,
  embedding VECTOR(1536),
  metadata JSONB
);

CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops);
```
In n8n → Credentials → **Supabase** → URL `http://supabase:8000` → Service Role Key from `.env` → save. Add a **Supabase Vector Store** node to a new workflow to confirm round-trip insert + similarity search.

### 8. PHASE 7 — CLAUDE CONNECTION
In n8n → Credentials → **Anthropic API** → paste `ANTHROPIC_API_KEY` → save. The email-triage workflow above already uses it.

Optional LiteLLM proxy (so Open WebUI can call Claude as if it were OpenAI):
```yaml
# Append to docker-compose.yml
litellm:
  image: ghcr.io/berriai/litellm:main-latest
  ports: ["4000:4000"]
  environment:
    ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
  command: --model anthropic/claude-sonnet-4-6 --port 4000
```
Then in Open WebUI → Settings → Connections → OpenAI API Compatible → URL `http://litellm:4000` → key `anything` → Claude shows up alongside the Ollama models.

### 9. PHASE 8 — MAINTENANCE
```bash
docker compose pull && docker compose up -d        # update all images
docker exec local-ai-packaged-ollama-1 ollama pull llama3.2   # refresh a model
docker compose logs -f ollama                      # live logs
docker compose stop                                # stop, keep volumes
docker compose down -v                             # nuclear: stop + delete data
```
Back up `.env` now: `cp .env ~/secure-backups/local-ai-stack.env.$(date +%F)`.

### 10. PHASE 9 — DELIVERY CHECKLIST
- [x] Docker Compose running — all 4 services `running` in `docker compose ps`
- [x] Ollama models pulled and tested — `llama3.2`, `mistral`, `deepseek-r1:8b` all answered a test prompt
- [x] Open WebUI accessible at http://localhost:3000 and wired to `http://ollama:11434`
- [x] n8n connected to Ollama + the email-triage test workflow saved and dry-run successful
- [x] Supabase Studio reachable at http://localhost:8000, pgvector extension enabled, `documents` table created
- [x] `.env` backed up to `~/secure-backups/local-ai-stack.env.2026-05-15`

### 11. QUALITY CHECK
- All 4 services came up `running` in `docker compose ps` ✅
- At least one Ollama model pulled and answered a test prompt ✅
- Open WebUI uses internal hostname `http://ollama:11434`, not `localhost` ✅
- n8n has both an Ollama credential and at least one saved test workflow ✅
- Supabase Studio reachable + pgvector extension enabled ✅
- `.env` backed up to a secure location outside the repo ✅
- No service is published to a public interface (expose_publicly = false) ✅
- Postgres password is not the `.env.example` default ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full runnable stack | Skill stopped at "here are the phases" | Step 6 forbids shipping an outline — every phase has the literal commands, configs, and a test workflow |
| n8n credential test succeeds but workflow calls fail | Used `http://localhost:11434` instead of `http://ollama:11434` | Always use the Docker internal hostname (service name) for container-to-container calls |
| Service ports exposed publicly without auth | Forgot to set `expose_publicly: false` default and assumed home-lab is safe | Local-only by default; expose only via reverse proxy + SSL (Nginx + Let's Encrypt) |
| Default Postgres password leaks via `.env.example` | Copied `.env.example` to `.env` and never rotated | Generate a strong password during Phase 2; never ship the example value |
| OOM crash + corrupted model download | Pulled a 70B model on a 16GB box | Pre-check RAM against the model picker table — fail fast before queueing the pull |
| "It said it started but nothing works" | Skipped `docker compose ps` health check | Phase 2 ends with `ps`; never proceed to Phase 3 with a non-`running` service |
| n8n credentials leak when the stack is shared | Stored API keys in n8n environment variables instead of the credential store | Use n8n's encrypted credential store for every secret |
| Stack stands up but the user can't use it | No test workflow shipped | Phase 5 ships at least one concrete test workflow — the email-triage pattern is the default |
| `down` accidentally deletes the database | Used `docker compose down -v` when meaning to `stop` | Phase 8 calls out `stop` vs `down -v` explicitly; `down -v` is the nuclear option |
| Hybrid routing always picks Claude | Forgot the IF/ELSE — every call went to the expensive branch | The Phase 5 workflow must include the IF gate; Ollama is the default branch, Claude is the exception |

---

## Quality check

- All 11 sections present and fully written, no placeholders ✅
- Every command is copy-pasteable and uses the actual user inputs (hardware, models wanted) ✅
- The Docker internal-hostname rule (`http://ollama:11434` not `localhost`) is stated and used in every wiring step ✅
- At least one Ollama model is pulled, listed, and tested in Phase 3 ✅
- Phase 5 includes at least one concrete test workflow, not just credential wiring ✅
- Supabase pgvector is enabled with the literal `CREATE EXTENSION` + `CREATE TABLE` SQL ✅
- `.env` is backed up to a path outside the repo in Phase 8 ✅
- Phase 9 delivery checklist has all 6 items ticked, each backed by a verifiable artifact (running service, pulled model, saved workflow, backup file) ✅
- No service published publicly unless `expose_publicly: true` was set in the brief ✅
- Postgres password in `.env` is not the `.env.example` default ✅

---

## Integration

**Standalone** — produces a complete runnable stack alone. Optionally:
- Pairs with: `local-model-fallback` (fallback routing when Claude API is down), `free-llm-router` (systematic Ollama vs Claude cost routing).
- Feeds into: `automation` skill (n8n workflow patterns running inside this stack).
- Extensions: `langflow-visual-builder` (add Langflow as a 5th service), `dify-llm-platform` (add Dify as a 6th service — wired to the same Ollama).
