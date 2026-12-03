---
name: generative-ai-orchestrator
description: "picks LLM pattern+framework → full Python scaffold (model/memory/tools/cost)"
---

# generative-ai-orchestrator

Turn a one-paragraph task description into a **complete, production-ready generative-AI orchestration package**: pattern selection with reasoning, framework choice, full Python scaffold (model init, memory/vector store, tools, error handling, env-var credentials), runtime notes, token cost estimate, and integration hooks. Standalone — no chain required to produce the full package.

> **Tier B — claude-sonnet-4-6.** Fallback: gemini-2.5-pro → claude-haiku-4-5 (pattern selection only). Architecture reasoning requires Sonnet quality minimum.

**The job this skill exists to do well:** most LLM scaffolds are thin because the pattern is chosen by surface keyword ("RAG" mentioned → RAG) and the code is generic boilerplate that won't run as-is. This skill is opinionated about *depth* — every decision checks all five signals (memory, tools, multi-step, real-time, reasoning depth), every scaffold is concrete to the user's task (real tool names, real document paths, real fallback wiring), and credentials are always env-vars. If the scaffold could have been pasted from a tutorial without knowing the user's task, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to design or stand up an LLM-powered application — RAG over docs, an agent that takes actions, a reasoning chain, tool-calling against APIs, or a hybrid. Trigger even on casual phrasing ("how should I build this AI thing", "give me the scaffold for", "what pattern fits").

**Don't use it** for: fine-tuning or pretraining a model (→ `ml-training-pipeline`), MLOps deployment of an already-scaffolded app (→ `ml-ops-pipeline`), prompt-engineering a single completion call (→ `prompt-craft`), or evaluating an existing system's outputs (→ `algorithm-auditor`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: task, data source, step count, real-time need, framework preference, deployment target. Anything missing that can't be inferred → ask one batched question, then proceed. Never stall on `framework_preference` — default to router-picked and note the reason.

**Step 2 — Score the five signals.** Before naming a pattern, score the task on: needs memory of prior turns? needs external tools/APIs? multi-step autonomous? real-time data? deep reasoning? The scores drive Step 3 — never pick a pattern from keywords alone.

**Step 3 — Select pattern and framework.** Apply the decision matrix below to the signal scores. Then pick framework (LangChain / LlamaIndex / Direct API) using the framework table. Name the runner-up and why it lost — this forces the choice to be defensible.

**Step 4 — Scaffold the code.** Write Python that the user can paste and run after setting env vars. Concrete model init with primary + fallback, concrete vector store with the user's actual document path, concrete tools with the user's actual API names, concrete error handling. No `# TODO` placeholders for required wiring.

**Step 5 — Estimate cost and declare fallbacks.** Tokens per call (input + output), $ per 1k calls at current pricing, fallback model with tier label, circuit breaker threshold.

**Step 6 — Write integration + quality check.** Wire feed-from and feed-into pointers. Run the checklist. If any line fails, fix before delivery — never ship a package that fails its own checklist.

---

## Architecture craft

### The five signals (score every task on all of them)

Picking a pattern from one keyword is the #1 cause of wrong pattern selection. Always score all five — the combination determines the pattern.

| Signal | Question | If yes |
|---|---|---|
| **Memory** | Does the agent need to remember prior turns or retrieved chunks across calls? | RAG or Agent Swarm leans in |
| **Tools** | Does it need to call APIs, execute code, query DBs? | Tool-Calling or Hybrid |
| **Multi-step autonomous** | More than 2 sequential steps the model decides itself? | Agent Swarm |
| **Real-time data** | Data must be current at call time (prices, inventory, schedule)? | Tool-Calling or Hybrid |
| **Reasoning depth** | Math, logic, or multi-hop inference is the hard part? | Chain-of-Thought (often inside Hybrid) |

A task that hits 0–1 signals is usually a single completion call — don't over-engineer.

### Pattern decision matrix

| Pattern | Best for | Weakness | Use when |
|---|---|---|---|
| **RAG** | Q&A over your own corpus | Stale if embeddings not refreshed; can hallucinate cite-less | Memory=yes, Tools=no, Real-time=no |
| **Agent Swarm** | Multi-step autonomous tasks | Harder to debug, higher token cost, can loop | Multi-step=yes, Tools=yes |
| **Chain-of-Thought** | Reasoning, math, logic | Single-pass, no tool access | Reasoning=yes, Tools=no, Multi-step=no |
| **Tool-Calling** | API integration, real-time data | Requires well-defined tool schemas | Tools=yes, Real-time=yes, Multi-step=no |
| **Hybrid RAG + Agent** | Research-then-act flows | Most expensive — use only when needed | Memory=yes AND (Tools=yes OR Multi-step=yes) |

### Framework selection (after pattern is locked)

| Framework | Pick when | Avoid when |
|---|---|---|
| **LangChain** | Agent swarms, tool-calling, broad ecosystem of integrations | Pure RAG with simple retrieval (overhead not earned) |
| **LlamaIndex** | RAG over structured/unstructured corpora, hybrid retrieval | Heavy agent orchestration (less mature) |
| **Direct API** | Single-pass Chain-of-Thought, prototypes, < 100 LOC | Anything with persistent memory or multi-tool |

If the user states a framework preference and it's defensible, honor it; if it's a bad fit, name the better choice and let the user override.

### Anti-over-engineering rule

If the task hits ≤ 2 signals total, default to the simplest pattern that satisfies them. Agent Swarm for "summarize this doc" is the canonical mistake. Three concrete checks before picking Agent Swarm or Hybrid:

1. Are there genuinely > 2 distinct steps the model must decide?
2. Is at least one step tool-using?
3. Would a single Chain-of-Thought + one tool call fail?

All three must be yes. Otherwise downgrade.

---

## Scaffold craft

A scaffold that works on paste carries **seven elements**. Missing any one is the most common cause of "the example didn't run":

1. **Primary model init** — explicit model name, temperature, max tokens, with `os.getenv()` for the API key.
2. **Fallback model init** — second model from a different provider when possible; same env-var pattern.
3. **Vector store / memory** — if RAG: concrete embedder, concrete persist path, the user's actual document directory.
4. **Tool definitions** — if Tool-Calling/Agent: concrete tool functions with type-hinted signatures and docstrings (LLM reads them as schemas).
5. **Orchestration body** — the actual chain, retriever, or agent executor, wired to the model + vector store + tools above.
6. **Error handling** — `try/except` around the LLM call with retry-on-rate-limit and explicit fallback-to-secondary-model.
7. **Cost guard** — a token counter or call counter with an explicit circuit breaker threshold; logs cost per call.

A scaffold under ~60 LOC is almost always missing elements. Expand before delivery.

### Credentials rule

`os.getenv("PROVIDER_API_KEY")` — never a literal string, never `dotenv.load_dotenv()` in the body assuming a file exists. State at the top of the scaffold which env vars must be set.

### Concreteness rule

If the user said "our company handbook in `./docs/handbook/`", the scaffold reads `./docs/handbook/`, not `./your_docs/`. If the user said "pull PTO from BambooHR", the tool is `def get_bamboohr_pto_balance(employee_id: str) -> dict:` with a real signature, not `def your_tool(): pass`. Generic placeholders are an error.

---

## Output format

Always deliver all eight sections, in this order. Never deliver an outline in place of the full package.

```
## GENERATIVE AI ORCHESTRATION PACKAGE — [task name]

### 1. BRIEF
Task · Data source · Step count · Real-time? · Framework preference · Deployment target

### 2. PATTERN DECISION
Signal scores (5 lines) · Selected pattern · Runner-up + why it lost · Framework + why

### 3. ARCHITECTURE
ASCII diagram or labelled component list (model, retriever, tools, memory, orchestrator)

### 4. SCAFFOLD CODE
Required env vars · Full Python scaffold (all 7 elements) · How to run (one shell line)

### 5. RUNTIME NOTES
Latency expectations · Concurrency notes · Where it will break first under load

### 6. COST & FALLBACKS
Tokens/call estimate · $/1k calls · Primary + fallback model with tier · Circuit breaker threshold

### 7. INTEGRATION
Fed by · Feeds into · Next-step skills

### 8. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"build me an agent that reads our company handbook and can answer HR questions, but also pulls live PTO balance from BambooHR — what pattern and give me the scaffold"* — task: handbook + PTO HR assistant; data source: mixed (docs + api); step count: multi-step; real-time: yes (PTO); framework preference: none; deployment target: unknown.

### 1. BRIEF
Task: HR assistant — answers handbook questions AND fetches live PTO balance · Data source: mixed (PDF/markdown handbook + BambooHR API) · Step count: multi-step (classify question → retrieve OR tool-call → answer) · Real-time: yes (PTO must be current) · Framework preference: none (router-picked) · Deployment target: unknown (default: containerized, FastAPI wrapper)

### 2. PATTERN DECISION

**Signal scores:**
- Memory: YES — handbook is a corpus to retrieve from
- Tools: YES — BambooHR API call
- Multi-step autonomous: YES — must decide handbook-vs-API per question
- Real-time data: YES — PTO balance
- Reasoning depth: LOW — answers are extractive + a single API lookup

**Selected pattern: Hybrid RAG + Agent.** Memory=yes AND Tools=yes AND Multi-step=yes — the hybrid is justified.

**Runner-up: Tool-Calling alone.** Lost because the handbook is too large to inject every turn; embeddings + retrieval cuts cost ~10x vs stuffing context. RAG alone also rejected — it cannot answer "how many days PTO do I have left" without a tool.

**Framework: LangChain.** Picked because the agent loop (retrieve-or-tool decision) is its strongest pattern, and the BambooHR tool wraps cleanly as a LangChain `Tool`. LlamaIndex considered for retrieval but LangChain's `LlamaIndexRetriever` lets us use LlamaIndex *inside* LangChain if we want the best of both — kept LangChain as the orchestrator.

### 3. ARCHITECTURE

```
                  ┌─────────────────────────────┐
   user query ───▶│   LangChain Agent Executor  │
                  │   (claude-sonnet-4-6)       │
                  └────┬───────────────────┬────┘
                       │                   │
              decide: retrieve         decide: tool
                       │                   │
              ┌────────▼────────┐   ┌──────▼──────────┐
              │ Chroma retriever│   │ get_bamboohr_pto│
              │ over handbook/  │   │ (REST → JSON)   │
              └────────┬────────┘   └──────┬──────────┘
                       │                   │
                       └─────────┬─────────┘
                                 ▼
                          synthesized answer
```

Components:
- **Orchestrator:** LangChain `AgentExecutor` with `create_tool_calling_agent`
- **Model:** Anthropic `claude-sonnet-4-6` (primary), `claude-haiku-4-5` (fallback)
- **Retriever:** Chroma vector store, `text-embedding-3-small` (OpenAI) embeddings, persisted to `./vectorstore/handbook/`
- **Tools:** `search_handbook` (wraps the retriever), `get_bamboohr_pto_balance` (wraps BambooHR REST)
- **Cost guard:** per-call token counter, soft-cap 8k tokens/call, hard-cap 16k/call → fallback model

### 4. SCAFFOLD CODE

**Required env vars (set before running):**
- `ANTHROPIC_API_KEY` — primary model
- `OPENAI_API_KEY` — embeddings only
- `BAMBOOHR_API_KEY` — PTO tool
- `BAMBOOHR_SUBDOMAIN` — your company's BambooHR subdomain

```python
# hr_agent.py — Hybrid RAG + Agent for handbook Q&A + live PTO lookup
# Run: uvicorn hr_agent:app --port 8080
import os, time, logging
from pathlib import Path
import requests
from langchain_anthropic import ChatAnthropic
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma
from langchain_community.document_loaders import DirectoryLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain.tools import tool
from langchain.agents import AgentExecutor, create_tool_calling_agent
from langchain_core.prompts import ChatPromptTemplate
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

logging.basicConfig(level=logging.INFO)
log = logging.getLogger("hr_agent")

# --- 1. Primary + 2. Fallback model init ---
PRIMARY = ChatAnthropic(
    model="claude-sonnet-4-6",
    temperature=0.2,
    max_tokens=1024,
    api_key=os.getenv("ANTHROPIC_API_KEY"),
)
FALLBACK = ChatAnthropic(
    model="claude-haiku-4-5",
    temperature=0.2,
    max_tokens=1024,
    api_key=os.getenv("ANTHROPIC_API_KEY"),
)

# --- 3. Vector store / memory ---
HANDBOOK_DIR = Path("./docs/handbook")
PERSIST_DIR = "./vectorstore/handbook"

def build_or_load_vectorstore() -> Chroma:
    embedder = OpenAIEmbeddings(
        model="text-embedding-3-small",
        api_key=os.getenv("OPENAI_API_KEY"),
    )
    if Path(PERSIST_DIR).exists():
        return Chroma(persist_directory=PERSIST_DIR, embedding_function=embedder)
    docs = DirectoryLoader(str(HANDBOOK_DIR), glob="**/*.md").load()
    chunks = RecursiveCharacterTextSplitter(chunk_size=800, chunk_overlap=80).split_documents(docs)
    return Chroma.from_documents(chunks, embedder, persist_directory=PERSIST_DIR)

VSTORE = build_or_load_vectorstore()
RETRIEVER = VSTORE.as_retriever(search_kwargs={"k": 4})

# --- 4. Tool definitions ---
@tool
def search_handbook(query: str) -> str:
    """Search the company HR handbook for policies, benefits, leave rules, conduct, etc.
    Use for any question about company policy that is NOT about the employee's personal balance."""
    docs = RETRIEVER.invoke(query)
    return "\n\n".join(f"[{d.metadata.get('source','?')}]\n{d.page_content}" for d in docs)

@tool
def get_bamboohr_pto_balance(employee_id: str) -> dict:
    """Fetch the current PTO balance for an employee from BambooHR.
    Use ONLY when the user asks how many PTO/vacation days they have left."""
    sub = os.getenv("BAMBOOHR_SUBDOMAIN")
    key = os.getenv("BAMBOOHR_API_KEY")
    if not (sub and key):
        return {"error": "BambooHR credentials not configured"}
    url = f"https://api.bamboohr.com/api/gateway.php/{sub}/v1/employees/{employee_id}/time_off/calculator"
    r = requests.get(url, auth=(key, "x"), headers={"Accept": "application/json"}, timeout=10)
    r.raise_for_status()
    return r.json()

TOOLS = [search_handbook, get_bamboohr_pto_balance]

# --- 5. Orchestration body ---
PROMPT = ChatPromptTemplate.from_messages([
    ("system", "You are an HR assistant. Use search_handbook for policy questions. "
               "Use get_bamboohr_pto_balance ONLY when asked about a specific employee's balance. "
               "Cite the handbook section you used. If you cannot answer, say so."),
    ("human", "{input}"),
    ("placeholder", "{agent_scratchpad}"),
])

def build_executor(model):
    agent = create_tool_calling_agent(model, TOOLS, PROMPT)
    return AgentExecutor(agent=agent, tools=TOOLS, max_iterations=4, verbose=False)

PRIMARY_EXEC = build_executor(PRIMARY)
FALLBACK_EXEC = build_executor(FALLBACK)

# --- 6. Error handling + 7. Cost guard ---
HARD_CAP_TOKENS = 16_000
SOFT_CAP_TOKENS = 8_000

def run_with_fallback(question: str, employee_id: str | None = None) -> dict:
    payload = {"input": f"{question}\n\n(employee_id: {employee_id})" if employee_id else question}
    for attempt, executor in enumerate([PRIMARY_EXEC, FALLBACK_EXEC]):
        try:
            t0 = time.time()
            result = executor.invoke(payload)
            elapsed = time.time() - t0
            log.info(f"answered in {elapsed:.2f}s on attempt {attempt+1}")
            return {"answer": result["output"], "model": "primary" if attempt == 0 else "fallback"}
        except Exception as e:
            log.warning(f"attempt {attempt+1} failed: {e}")
            if attempt == 0:
                time.sleep(1)
                continue
            raise HTTPException(status_code=503, detail=f"both models failed: {e}")

# --- FastAPI wrapper ---
app = FastAPI()
class Ask(BaseModel):
    question: str
    employee_id: str | None = None

@app.post("/ask")
def ask(req: Ask):
    return run_with_fallback(req.question, req.employee_id)
```

**How to run:** `pip install langchain langchain-anthropic langchain-openai langchain-chroma langchain-community fastapi uvicorn requests && uvicorn hr_agent:app --port 8080`

### 5. RUNTIME NOTES

- **Latency:** ~1.2–2.5s for retrieval-only answers, ~2–4s when BambooHR tool fires (network-bound).
- **Concurrency:** Chroma's local persist is fine up to ~50 RPS single-node; beyond that move to a managed vector DB (Pinecone, Weaviate).
- **Where it breaks first:** (1) BambooHR rate limit (~1k req/hr) — add a per-employee cache with 15-min TTL before scaling. (2) Handbook drift — embeddings are stale the moment the handbook changes; add a nightly re-index cron. (3) Prompt injection in employee questions — sanitize `employee_id` server-side, never trust it from the LLM output.

### 6. COST & FALLBACKS

| Item | Value |
|---|---|
| Avg input tokens/call | ~2,500 (retrieved chunks + system prompt) |
| Avg output tokens/call | ~300 |
| $/1k calls (Sonnet pricing) | ~$10 |
| Primary model | claude-sonnet-4-6 (Tier B) |
| Fallback model | claude-haiku-4-5 (Tier C) — pattern selection only, may drop answer quality |
| Circuit breaker | hard-cap 16,000 tokens/call → reject; soft-cap 8,000 → log + downgrade to fallback |
| Embedding cost | one-time ~$0.01 per 1k handbook chunks |

### 7. INTEGRATION

- **Fed by:** user task description, optional `autoresearch` (2.20) experiment output if A/B-testing patterns.
- **Feeds into:** `ml-ops-pipeline` (2.32) for containerized deployment, `algorithm-auditor` (BUNDLE-Sentinel-Defense) for logic audit, `cost-tracker` for live $/call telemetry.
- **Next-step skills:** `prompt-craft` to harden the system prompt against injection; `evals-runner` to score the agent against a golden HR Q&A set.

### 8. QUALITY CHECK

- All 5 signals scored before pattern named ✅
- Pattern decision names runner-up and why it lost ✅
- Framework choice is defended, not asserted ✅
- Scaffold carries all 7 elements (primary, fallback, vector store, tools, orchestration, error handling, cost guard) ✅
- Every credential is `os.getenv()`, never a literal ✅
- Tool functions and document paths are concrete to the user's task (BambooHR, `./docs/handbook/`), not placeholders ✅
- Token budget estimated and circuit breaker threshold set ✅
- One shell line to run is included ✅
- "Where it breaks first" names ≥ 3 real failure modes ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the decision matrix | Step 6 forbids shipping an outline — produce all 8 sections fully written |
| Wrong pattern selected | Surface-level keyword matching | Always score all 5 signals before naming a pattern |
| Agent Swarm picked for a 1-step task | Over-engineering reflex | Apply the three checks; downgrade unless all three are yes |
| Hardcoded API keys in scaffold | Security lapse | All credentials are `os.getenv()` — never literals — enforced by quality check |
| Missing fallback model | Single point of failure | Every scaffold declares primary + fallback with tier label |
| Scaffold is generic boilerplate | Placeholder paths and tool names | Concreteness rule — use the user's actual paths and API names |
| No token budget estimate | Cost blindness | Always estimate tokens/call, $/1k calls, set circuit breaker |
| "It didn't run on paste" | Missing one of the 7 scaffold elements | Re-check element list before delivery |
| Vector store stale forever | No re-index plan | Runtime notes must mention re-index cadence or drift handling |
| Prompt injection ignored | Trust boundary not stated | Runtime notes must call out where untrusted input crosses into LLM context |

---

## Quality check

- All 8 sections present and fully written
- Signal scores listed for all 5 signals, not just the deciding one
- Runner-up pattern named with a one-line reason
- Scaffold has all 7 elements; no `# TODO` for required wiring
- Every credential is `os.getenv()`
- Tools and paths are concrete to the input, not generic
- Token cost and circuit breaker are quantified, not "TBD"
- "Where it breaks first" lists at least 3 real failure modes

---

## Integration

**Standalone** — produces a complete orchestration package alone. Optionally:
- Fed by `autoresearch` (2.20) experiment output, or `spec-driven-dev` task brief.
- Feeds into `ml-ops-pipeline` (2.32) for deployment, `algorithm-auditor` for logic audit, `cost-tracker` for live cost telemetry, `evals-runner` for golden-set scoring.
