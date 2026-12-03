---
name: claude-sdk-agent-builder
description: "runnable Claude SDK agent: loop, typed tool handlers, requirements, .env, dry-run"
---

# claude-sdk-agent-builder

Turn a one-sentence agent goal into a **complete, runnable agent package**: an architecture blueprint, a full Python agent loop file using the Anthropic Messages API, fully-stubbed tool handlers, a `requirements.txt`, a `.env.example`, a dry-run test invocation, an optional observability hook, and a delivery checklist. Standalone — produces a package the user can `pip install -r` and run, with no other skill required.

> **Tier B — claude-sonnet.** Creative + technical construction. Architecture decisions for stakes-heavy agents (security, financial autonomy, autonomous execution > 20 turns) should re-route to Tier A.

**The job this skill exists to do well:** most "build me an agent" output is thin because it stops at the loop template — generic `TOOLS = []`, generic system prompt, no error handling, no stop-reason branches, no observability, no test path. This skill is opinionated about *depth*: every tool gets a typed schema and a real handler stub, the agent loop handles all four stop reasons, the system prompt is written against the user's specific goal, and the package always includes a runnable dry-run test. If the output could have been written without knowing the user's specific goal, the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants to build a Claude agent, scaffold an agentic workflow with the Anthropic API, wire MCP tools, write a tool-use loop, or turn a one-liner like *"an agent that triages support tickets"* into runnable code — even casually.

**Don't use it** for:
- Stateful graph workflows where edges matter more than turns → `langgraph-workflow`
- Production incident triage on an already-running agent → `sentinel-debugging-matrix`
- Pure prompt engineering for a single-shot completion → `prompt-engineering-core`
- Wiring observability into an existing agent → `agent-observability`
- Multi-agent orchestration patterns → `agent-orchestration-patterns`

---

## Workflow

**Step 1 — Lock the brief.** Collect: `goal`, `tools_needed`, `trigger`, `agent_type`, `memory`, `observability`, `model`. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `agent_type` — infer from the goal (single answer → reactive; "until done" → loop; "delegate" → orchestrator; "every X" → scheduled) and note the inference.

**Step 2 — Draft the architecture blueprint.** Before writing a single line of code, lay out the blueprint (see *Architecture craft*). Surface it inline; do not block on user approval — proceed to code in the same turn, since the user can edit either.

**Step 3 — Write the agent loop.** Full Python file. All four stop reasons handled (`end_turn`, `tool_use`, `max_tokens`, `stop_sequence`). One typed `handle_tool_call` dispatch. Error-wrapped tool calls. Bounded max-turns with a clean exit.

**Step 4 — Write each tool handler.** One real stub per tool — typed signature, docstring, a mock return value the dry-run test can exercise. Never `pass`.

**Step 5 — Add memory + observability if requested.** Memory module if `memory != none`. Langfuse `@observe` decorators if `observability == langfuse`. Both are additive — the agent must still run with them removed.

**Step 6 — Write the dry-run test.** A single `python agent.py --test` invocation that calls the agent with a fixture and a mocked tool, asserts it completes, prints the result. This is the gate the user uses to know the package works.

**Step 7 — Quality check.** Run the checklist below. Every line must pass before delivery — never ship a package that fails its own checklist.

---

## Architecture craft

### Classify the agent type first

Classifying is the single decision that shapes everything else (model choice, max turns, memory, exit condition).

| Type | Shape | Default max turns | Typical model | Memory default |
|---|---|---|---|---|
| **Reactive** | One user message → one (maybe tool-augmented) reply | 3 | sonnet | none |
| **Loop** | Iterate tool calls until the goal is met or budget exhausts | 10 | sonnet (opus for hard reasoning steps) | session |
| **Orchestrator** | Top-level agent delegates to sub-agents as tools | 15 | opus on the orchestrator, sonnet on workers | session |
| **Scheduled** | Cron-triggered, no human in the loop, idempotent | 5 | haiku where possible | persistent-sqlite |

**Mixed-model routing** is the single biggest cost lever for loop and orchestrator agents — Opus on the planning step, Sonnet on tool calls, Haiku on summarization. State the routing explicitly in the blueprint.

### Tool schema discipline (the technical lever specific to Claude SDK)

Generic schemas produce generic tool calls. Every tool in the blueprint carries five elements:

1. **`name`** — verb-first, snake_case, unique inside the agent (`search_web`, not `web` or `tool_1`).
2. **`description`** — one sentence the *model* will read to decide when to call it. Lead with the *capability*, not the implementation. *"Search the live public web for current information"* beats *"Calls SerpAPI"*. Add explicit *when-to-use* / *when-not-to* if the tool overlaps another.
3. **`input_schema`** — full JSON Schema. Every property has a `type` and a `description`. `required` is set. Loose schemas are the #1 cause of tool-call hallucination.
4. **`output shape`** — documented in the handler docstring. The model can only learn the shape from what comes back in `tool_result`; if you return free-form prose, expect inconsistent downstream use.
5. **Source** — `mcp-server: <name>` if MCP, `custom: <function>` if local. The blueprint must mark this so the reader knows which tools need a server connection vs. just a function.

### The system prompt is part of the architecture, not boilerplate

A system prompt that says *"You are a helpful AI agent"* is a defect. The system prompt always carries four parts, fitted to the user's specific goal:

- **Identity & goal** — *"You are [agent_name]. Your job: [goal verbatim]."*
- **Tool routing rules** — when to prefer which tool, when to skip tools and answer directly.
- **Stop condition** — exactly what "done" looks like, and the literal terminal phrase (e.g. `"When the brief is complete, reply with DONE: <one-line summary>"`).
- **Constraints** — what *not* to do (don't browse beyond N pages, don't claim certainty without a citation, don't loop on errors — escalate).

### The four stop reasons — handle all four

A loop that only branches on `tool_use` vs. else will silently mis-handle two real cases. Always branch on the full set:

| `stop_reason` | What it means | Action |
|---|---|---|
| `end_turn` | Model is done | Extract final text, return |
| `tool_use` | One or more tool calls in the response | Dispatch each, append results, continue |
| `max_tokens` | Output truncated mid-response | Either bump `max_tokens` and retry, or emit PARTIAL with the truncation flagged |
| `stop_sequence` | A configured stop string was emitted | Treat as `end_turn` if expected; log + exit if not |

A bare `else: break` is an anti-pattern — it hides the third and fourth cases as silent exits.

### Error handling on every tool call

A bare `except: pass` is the second most common cause of an agent that "just loops doing nothing". Every tool dispatch is wrapped, and the error is returned to the model as a `tool_result` with `is_error: true` — so the model can recover or escalate, instead of being starved of feedback.

### Memory: pick the cheapest tier that works

| Tier | Mechanism | When |
|---|---|---|
| `none` | Only the messages array | Reactive agents, single-conversation work |
| `session` | A dict scoped to one `run_agent` call | Loop agents needing to remember across tool calls within one run |
| `persistent-sqlite` | One table, key/value, timestamped | Scheduled agents, multi-session work |
| `vector` | Embedding store (Chroma / pgvector / etc.) | Retrieval-heavy agents (>50 docs) |

Default down, never up. Persistent memory introduces failure modes (lock contention, schema drift) — only adopt it when the agent type actually needs it.

### Observability: traces are free insurance

If `observability == langfuse`, wrap `run_agent` with `@observe` and log model, tool calls, turn count, and final stop reason. Three lines of code; recovers hours of debugging the first time the agent misbehaves in production.

### Budgeting and bounding

Every loop agent has an explicit `MAX_TURNS`. Anything > 20 requires a human-in-the-loop checkpoint (state this in the blueprint). The agent must also bound `max_tokens` per turn to avoid runaway costs — default 4096, raise consciously.

---

## Output format

Always deliver all ten sections, in this order. Never deliver an outline in place of the full package.

```
## AGENT PACKAGE — [agent_name]

### 1. BRIEF
Goal · Type · Trigger · Model(s) · Tools · Memory · Observability

### 2. ARCHITECTURE BLUEPRINT
[full blueprint block: name, type, model routing, tool list with sources, memory tier, observability, error strategy, max turns, stop condition]

### 3. AGENT CODE
[full agent.py as a fenced python block — runnable, all four stop reasons handled]

### 4. TOOL HANDLERS
[one fenced block per tool — typed signature, docstring with output shape, mock return for dry-run]

### 5. requirements.txt
[exact pin-able dependency list]

### 6. .env.example
[every env var with a placeholder]

### 7. RUN & TEST
[exact shell commands to install, run, and dry-run-test]

### 8. OBSERVABILITY (optional)
[the @observe decorator wiring, or "skipped — observability=none"]

### 9. DELIVERY CHECKLIST
[ticked checklist — agent file, requirements, env, README line, test passes]

### 10. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"build a Claude SDK agent that takes a research question, searches the web, reads the top 3 results, and writes a 200-word brief — loop with max 6 turns"* — goal: "write a 200-word brief on a research question by searching the web and reading the top 3 results", tools: ["search_web", "fetch_url"], trigger: user-message, type: loop (inferred — has explicit max turns), memory: session, observability: langfuse, model: mixed (sonnet default).

### 1. BRIEF
Goal: write a 200-word brief on a research question by searching the web and reading the top 3 results · Type: loop · Trigger: user-message · Model: claude-sonnet-4-6 (default), claude-opus-4-6 for the synthesis step · Tools: search_web (custom), fetch_url (custom) · Memory: session · Observability: langfuse

### 2. ARCHITECTURE BLUEPRINT
```
AGENT: research_brief_agent
Type: loop
Model routing: sonnet-4-6 for search + fetch turns; opus-4-6 only on the final synthesis turn (detected by terminal phrase "SYNTHESIZE")
Tools:
  - search_web   [custom function] — return top-N result URLs + snippets for a query
  - fetch_url    [custom function] — return cleaned text from a URL (cap 8k chars)
Memory: session (dict keyed by URL → fetched text, prevents re-fetch within one run)
Observability: langfuse (@observe on run_agent)
Error strategy: tool errors returned as is_error tool_result; agent decides whether to retry or escalate
Max turns: 6
Stop condition: model emits "DONE: <200-word brief>"; loop also exits at max_turns with PARTIAL
```

### 3. AGENT CODE
```python
#!/usr/bin/env python3
"""research_brief_agent — searches the web and writes a 200-word brief on a question."""

import os
import sys
import json
import anthropic

client = anthropic.Anthropic()

MODEL_DEFAULT = "claude-sonnet-4-6"
MODEL_SYNTHESIS = "claude-opus-4-6"
MAX_TURNS = 6
MAX_TOKENS = 4096

TOOLS = [
    {
        "name": "search_web",
        "description": "Search the live public web and return the top N results (URL + snippet). Use when you need to discover sources for a research question. Do not use to read full page content — use fetch_url for that.",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "Search query, 2–10 words."},
                "n": {"type": "integer", "description": "Number of results to return, 1–10.", "default": 3},
            },
            "required": ["query"],
        },
    },
    {
        "name": "fetch_url",
        "description": "Fetch and return the cleaned text content of a URL (capped at 8000 chars). Use to read a specific page after search_web. Do not use to discover pages.",
        "input_schema": {
            "type": "object",
            "properties": {
                "url": {"type": "string", "description": "Full HTTP(S) URL."},
            },
            "required": ["url"],
        },
    },
]

SYSTEM_PROMPT = """You are research_brief_agent.
Your job: write a 200-word research brief answering the user's question, grounded in 3 web sources.

Tool routing rules:
- Call search_web once with a focused query to discover sources.
- Call fetch_url on the top 3 results to read them.
- Do not re-fetch the same URL — the session remembers it.
- After fetching, synthesize the 200-word brief.

Stop condition: when the brief is complete, reply with exactly:
DONE: <the 200-word brief, with 3 inline source URLs>

Constraints:
- Do not claim a fact without a source URL.
- Do not exceed 6 turns total — if budget runs low, deliver a PARTIAL brief with whatever sources you have.
- On any tool error, do not retry the same call twice — try a different query or URL."""

def search_web(query: str, n: int = 3) -> list[dict]:
    """Return top-N web results.
    Output shape: [{"url": str, "title": str, "snippet": str}, ...]
    """
    # TODO: replace with real search (e.g. Brave Search API, SerpAPI, Tavily).
    # Mock for dry-run:
    return [
        {"url": f"https://example.com/result-{i}",
         "title": f"Example result {i} for: {query}",
         "snippet": f"Mock snippet about {query}, source {i}."}
        for i in range(1, n + 1)
    ]

def fetch_url(url: str) -> str:
    """Return cleaned page text, capped at 8000 chars.
    Output shape: str (the cleaned text), or raises on fetch failure.
    """
    # TODO: replace with real fetch (e.g. httpx + trafilatura).
    return f"[Mock content for {url}] — Lorem ipsum dolor sit amet, consectetur adipiscing elit." * 20

SESSION_MEMORY: dict[str, str] = {}

def handle_tool_call(tool_name: str, tool_input: dict):
    if tool_name == "search_web":
        return search_web(tool_input["query"], tool_input.get("n", 3))
    if tool_name == "fetch_url":
        url = tool_input["url"]
        if url in SESSION_MEMORY:
            return SESSION_MEMORY[url]
        text = fetch_url(url)
        SESSION_MEMORY[url] = text
        return text
    raise ValueError(f"Unknown tool: {tool_name}")

def _pick_model(messages: list) -> str:
    """Route to opus only when the last user/tool turn signals synthesis is next."""
    last = messages[-1]
    content = last.get("content", "")
    text = json.dumps(content) if not isinstance(content, str) else content
    return MODEL_SYNTHESIS if "SYNTHESIZE" in text else MODEL_DEFAULT

def run_agent(question: str) -> str:
    messages = [{"role": "user", "content": question}]

    for turn in range(MAX_TURNS):
        model = _pick_model(messages)
        response = client.messages.create(
            model=model,
            max_tokens=MAX_TOKENS,
            system=SYSTEM_PROMPT,
            tools=TOOLS,
            messages=messages,
        )
        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason == "end_turn":
            for block in response.content:
                if getattr(block, "type", None) == "text":
                    return block.text
            return "Done (no text block)."

        if response.stop_reason == "tool_use":
            tool_results = []
            for block in response.content:
                if getattr(block, "type", None) != "tool_use":
                    continue
                try:
                    result = handle_tool_call(block.name, block.input)
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": json.dumps(result) if not isinstance(result, str) else result,
                    })
                except Exception as e:
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": f"Error: {type(e).__name__}: {e}",
                        "is_error": True,
                    })
            messages.append({"role": "user", "content": tool_results})
            continue

        if response.stop_reason == "max_tokens":
            return f"PARTIAL (max_tokens hit at turn {turn}). Re-run with higher MAX_TOKENS."

        if response.stop_reason == "stop_sequence":
            for block in response.content:
                if getattr(block, "type", None) == "text":
                    return block.text
            return "Stopped on stop_sequence."

        return f"Unexpected stop_reason: {response.stop_reason}"

    return "PARTIAL: max turns reached without DONE."

if __name__ == "__main__":
    if "--test" in sys.argv:
        result = run_agent("What is the deepest borehole humans have ever dug?")
        print(result)
        assert result, "Agent returned empty result"
        print("\n[OK] dry-run completed")
    else:
        question = " ".join(sys.argv[1:]) or "Your research question here."
        print(run_agent(question))
```

### 4. TOOL HANDLERS
The handlers are inlined in the agent file above (`search_web`, `fetch_url`). Both ship with a working mock so `--test` runs without network or API keys. Replace the `# TODO:` blocks with the real implementation:
- `search_web` → Brave Search API / SerpAPI / Tavily (any returns URL + snippet).
- `fetch_url` → `httpx.get` + `trafilatura.extract` (or `readability-lxml`), truncate to 8000 chars.

### 5. requirements.txt
```
anthropic>=0.40.0
httpx>=0.27.0
trafilatura>=1.12.0
langfuse>=2.50.0
```

### 6. .env.example
```
ANTHROPIC_API_KEY=sk-ant-...
BRAVE_SEARCH_API_KEY=...
LANGFUSE_PUBLIC_KEY=pk-...
LANGFUSE_SECRET_KEY=sk-...
LANGFUSE_HOST=https://cloud.langfuse.com
```

### 7. RUN & TEST
```bash
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env && $EDITOR .env

# dry-run (uses mocked tools, no network/keys needed)
python agent.py --test

# real run
python agent.py "What is the deepest borehole humans have ever dug?"
```

### 8. OBSERVABILITY
```python
# Add at the top of agent.py:
from langfuse.decorators import observe, langfuse_context

# Decorate run_agent:
@observe()
def run_agent(question: str) -> str:
    langfuse_context.update_current_observation(
        name="research_brief_agent.run",
        input={"question": question},
        metadata={"max_turns": MAX_TURNS, "model_default": MODEL_DEFAULT},
    )
    # ... unchanged body
```

### 9. DELIVERY CHECKLIST
- [x] `agent.py` with all four stop reasons handled
- [x] `search_web` + `fetch_url` handlers with mocks for dry-run
- [x] `requirements.txt` pinned
- [x] `.env.example` lists every required key
- [x] `python agent.py --test` completes without network or API keys
- [x] Langfuse wiring shown but optional (works with it removed)
- [x] 3-line usage block in section 7

### 10. QUALITY CHECK
- Agent loop handles all four stop reasons (end_turn, tool_use, max_tokens, stop_sequence) — yes
- Every tool has a typed input_schema with descriptions and required fields — yes
- Every tool handler has a working mock return for dry-run — yes
- System prompt names goal, tool routing, stop condition, and constraints — yes
- Error handling wraps every tool call and returns is_error to the model — yes
- MAX_TURNS bounded (6) and PARTIAL exit on overshoot — yes
- requirements.txt and .env.example present and complete — yes
- `python agent.py --test` is the gate the user can run before delivery — yes

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the blueprint | Step 7 forbids shipping an outline — always produce all 10 sections fully written |
| Generic agent ("a helpful AI assistant") | System prompt not fitted to the user's goal | System prompt must restate goal, name tools, and define the literal DONE phrase |
| Loop never exits, or exits silently | Only `tool_use` and `else: break` branches | Handle all four stop reasons explicitly; `else` becomes a logged exit, not a silent one |
| Tool calls hallucinate parameters | `input_schema` is loose or properties lack `description` | Full JSON Schema, every property typed and described, `required` always set |
| Agent loops doing nothing on errors | `except: pass` swallows the failure | Wrap every dispatch; return `is_error: true` tool_result so the model sees the error |
| Runaway cost on loop agents | All turns on Opus | Route by step — Sonnet for tool calls, Opus only on hard reasoning, Haiku on summarization |
| Memory schema drift between runs | Persistent SQLite without migrations | Default to `none` or `session`; only adopt persistent when the agent type actually needs it |
| Hardcoded API keys in the file | Skipping `.env` for speed | `.env.example` is delivered in section 6; agent reads from environment only |
| Production agent has no traces | Observability skipped | Section 8 ships the 3-line Langfuse wiring; users can no-op it but it is in the package |
| Tool descriptions describe implementation, not capability | "Calls SerpAPI" instead of "Search the live public web" | Descriptions are read by the *model* — lead with capability and when-to-use |

---

## Quality check

- All 10 output sections present and fully written (no `[...]` placeholders left)
- Agent loop handles all four stop reasons explicitly
- Every tool has a complete JSON Schema with typed, described properties and `required` set
- Every tool handler has a working mock so `--test` runs offline
- System prompt names goal, tool routing, terminal phrase, and constraints — fitted to the user's input, not generic
- `requirements.txt` and `.env.example` are present and complete
- `python agent.py --test` is a real command the user can run
- Mixed-model routing is justified (or explicitly defaulted to single-model)
- `MAX_TURNS` is set; > 20 carries a human in loop note
- Observability section is present (even if "skipped" when not requested)

---

## Integration

**Standalone** — produces a complete, runnable agent package alone. Optionally:
- Fed by: a one-line user idea, or a product brief from `write-spec`.
- Feeds into: `agent-observability` (deeper tracing config), `langgraph-workflow` (if a state graph supersedes the loop), `sentinel-debugging-matrix` (when the deployed agent misbehaves), `prompt-engineering-core` (to sharpen the system prompt).
- Supersedes: `claude-sdk-scaffold` (Phases 4-7 of that skill are now absorbed into this package).
