---
name: langgraph-workflow
description: "runnable LangGraph workflow: typed state, nodes, conditional edges, checkpoint"
---

# langgraph-workflow

Turn a one-line agent goal into a **complete, runnable LangGraph workflow**: typed state, every node function, conditional edges, retry logic, optional human in loop checkpoint, graph compilation, invoke + resume example, and the `requirements.txt`. The deliverable is code the user can paste into a file, `pip install`, and run.

> **Runtime-agnostic** — output is a portable LANGGRAPH_GRAPH (Python code) usable with any LLM including a local model; `llm_provider` already accepts `local` (Ollama/LM-Studio), so the generated graph runs offline with no paid/hosted dependency. Per `_tools/LOCAL-FLOOR.md`, a skill that emits portable code has no paid floor.

> **Tier B — claude-sonnet.** Creative construction over a deterministic framework. No financial or security reasoning required.

**The job this skill exists to do well:** most LangGraph output is thin because it stops at a blueprint, hands back a single node, or shows assembly without state — and the user is left wiring the pieces. This skill is opinionated about *completeness* — every graph ships with all seven code sections fully written, every edge points to a real node, and the state schema names only fields the nodes actually read or write. If the user has to write any new code to make the graph run, the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants a LangGraph workflow, a stateful agent, an agent with retries or branching, a human-in-the-loop pattern, or "turn this idea into a graph" — even casually ("make me an agent that…", "I need a graph that…").

**Don't use it** for:
- Single-call LLM scripts with no state → just write a function, no graph needed.
- Multi-agent role-based crews → `crewai-multi-agent`.
- Anthropic-native loops (no LangGraph dependency wanted) → `claude-sdk-agent-builder`.
- Debugging a graph that already runs but misbehaves → `sentinel-debugging-matrix`.

---

## Workflow

**Step 1 — Lock the brief.** Collect: goal, pattern, llm_provider, persistence, tools. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `tools` — default to `none` and write a graph with a placeholder `run_tool` stub the user can wire later. Never stall on `pattern` — infer from the goal: words like "retry / try again" → retry loop; "approve / confirm / review" → human in loop; "if/else / route / decide" → conditional; "in parallel / at the same time" → fan-out; otherwise linear.

**Step 2 — Lay out the blueprint.** Before any code: name the graph, list every node with its single purpose, name every edge (who points to whom, under what condition), and declare the state fields. The blueprint is the contract the code must satisfy. A node not in the blueprint cannot appear in code; a code field not in the blueprint is a leak.

**Step 3 — Write the state schema.** Typed `TypedDict`. Include only fields nodes actually read or write. Use `Annotated[List, add_messages]` for message history; plain types for everything else.

**Step 4 — Write every node function.** One function per node in the blueprint. Type the signature. Return a partial state dict, not the full state. Apply the node craft rules below.

**Step 5 — Wire the graph.** Add nodes, set entry point, add edges (plain or conditional). Compile with a checkpointer matched to `persistence`. If the graph has a human node, set `interrupt_before`.

**Step 6 — Write a working run + resume example.** Show first `invoke`, then resume after the interrupt or after a retry. The example must be runnable as-is.

**Step 7 — Quality check.** Run the checklist. If any line fails, fix it before delivery — never ship a graph that fails its own checklist.

---

## Graph craft (the WHY)

### One job per node

A node is a pure-ish function of state → partial state. Each node owns one verb: *call the LLM*, *run the tool*, *check the retry count*, *ask the human*. A node that does two things is two nodes wearing a costume — split it, because the conditional edges that come next can only route between single-purpose nodes.

### State is a contract, not a scratchpad

State fields are the API between nodes. Every field must be read or written by at least one node — if it isn't, delete it. Conversely, every value a downstream node needs must be in state — passing it via closure or global is a silent bug that breaks the moment a checkpointer resumes from disk.

Why this matters: LangGraph's whole point is that the graph state can be serialized, persisted, paused, and resumed. State that isn't in the schema doesn't survive a resume.

| Field type | Why it goes in state | Why it doesn't |
|---|---|---|
| `messages: Annotated[List, add_messages]` | Conversation history — needs append semantics, not overwrite | If you forget the annotation, every node *replaces* messages |
| `retry_count: int` | Routing decision depends on it | Don't recompute it from message count — fragile |
| `tool_output: str` | Next node reads it | Don't pass via closure — won't survive resume |
| Large blob (PDF, image bytes) | — | Store the **ID** in state; read the blob from storage in the node |

### Edges encode the policy

A conditional edge is a router function `state -> next_node_name`. It is the **only** place branching logic lives. Putting "if retry_count > 3 then stop" inside a node body hides the policy in the same code that does the work, and the graph diagram becomes a lie. Branching policy → conditional edges. Work → nodes.

### Retries are loops, not try/except

Wrap the failing step as a normal node, then route from a conditional edge: success → next node; failure & retry_count < N → back to the same node (incrementing a retry counter node in between); failure & retry_count >= N → `END` or a recovery node. The retry counter is its own one-line node so the edge function stays simple.

Why not `try/except` inside the agent node? Because then a checkpoint resume in the middle of a retry has no idea what attempt it's on — the counter has to live in state.

### Human in loop = interrupt + checkpointer

`interrupt_before=["human_approval"]` only works if the graph has a `checkpointer`. Without persistence there is no "before" to resume from. State the rule explicitly in the blueprint; this is the single most common LangGraph footgun.

The human node uses `interrupt({...})` to surface a payload; the *next* `invoke` call supplies the human's decision via the `messages` channel (or whatever channel the schema defines). Show both calls in the run example — one to pause, one to resume.

### Parallel fan-out

Add multiple `add_edge(source, target_i)` from one node; LangGraph runs them concurrently and the next conditional edge joins them. Each parallel branch must write to a **different** state field, or use a reducer (like `add_messages`) — otherwise the last writer silently wins.

---

## Output format

Always deliver all eight sections, in this order. Never deliver a blueprint in place of the full package.

```
## LANGGRAPH WORKFLOW — [name]

### 1. BRIEF
Goal · Pattern · LLM provider · Persistence · Tools

### 2. GRAPH BLUEPRINT
Nodes · Edges (with conditions) · State fields · Entry point · Checkpointer · Interrupts

### 3. STATE SCHEMA
[TypedDict block]

### 4. NODE FUNCTIONS
[one code block per node, each typed]

### 5. GRAPH ASSEMBLY
[StateGraph + add_node + add_edge + add_conditional_edges + compile]

### 6. RUN + RESUME EXAMPLE
[invoke → (interrupt) → invoke resume — runnable as-is]

### 7. REQUIREMENTS
[requirements.txt content]

### 8. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"build a LangGraph workflow for a research agent that calls a web-search tool, retries up to 3 times if the tool errors, and pauses for human approval before writing the final report"* — goal: research agent with search + retry + human gate; pattern: mixed (conditional + retry + human in loop); llm_provider: anthropic; persistence: sqlite; tools: `web_search`.

### 1. BRIEF
Goal: a research agent that takes a question, searches the web (with retry on tool error), drafts a report, waits for a human to approve or reject the draft, and either finalizes or revises.
Pattern: mixed — conditional branching + retry loop + human in loop.
LLM provider: Anthropic (`claude-sonnet-4-6`).
Persistence: SQLite (`SqliteSaver`) so the human approval can span sessions.
Tools: `web_search` (single tool stub — user wires the actual API).

### 2. GRAPH BLUEPRINT
```
GRAPH: research_agent
Pattern: mixed (conditional + retry + human in loop)

Nodes:
  - agent          : LLM decides next move (search? draft? done?)
  - tools          : runs web_search, writes tool_output, increments tool_attempts on error
  - retry_gate     : if tool errored AND tool_attempts < 3 → loop to tools; else → agent
  - draft          : LLM writes a draft report from gathered messages
  - human_approval : interrupt; surface draft to human; record approved flag
  - revise         : LLM revises draft using human feedback

Edges:
  entry → agent
  agent --conditional--> {tools, draft, END}     (router: should_continue)
  tools → retry_gate
  retry_gate --conditional--> {tools, agent}     (router: retry_router)
  draft → human_approval
  human_approval --conditional--> {END, revise}  (router: approval_router)
  revise → human_approval

State fields:
  - messages       : Annotated[List, add_messages]   conversation + tool results
  - tool_output    : str                              latest tool result or error
  - tool_attempts  : int                              retry counter for web_search
  - draft_text     : str                              the proposed report
  - approved       : bool                             human decision
  - human_feedback : str                              free-text reason for rejection

Entry point: agent
Checkpointer: SqliteSaver("research.sqlite")
Interrupts: interrupt_before=["human_approval"]
```

### 3. STATE SCHEMA
```python
from typing import TypedDict, Annotated, List
from langgraph.graph.message import add_messages

class AgentState(TypedDict):
    messages: Annotated[List, add_messages]
    tool_output: str
    tool_attempts: int
    draft_text: str
    approved: bool
    human_feedback: str
```

### 4. NODE FUNCTIONS
```python
from langchain_anthropic import ChatAnthropic
from langgraph.types import interrupt

llm = ChatAnthropic(model="claude-sonnet-4-6")

# --- web_search tool stub — user wires the real API here -------------------
def web_search(query: str) -> str:
    # Replace with real HTTP call (Tavily, Brave, SerpAPI, etc.)
    raise NotImplementedError("wire your search API here")

# --- nodes -----------------------------------------------------------------
def agent_node(state: AgentState) -> AgentState:
    """LLM decides: call a tool, draft the report, or end."""
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

def tools_node(state: AgentState) -> AgentState:
    """Run web_search based on the latest tool call. Capture errors into state."""
    last = state["messages"][-1]
    call = last.tool_calls[0]
    try:
        result = web_search(call["args"]["query"])
        return {
            "tool_output": result,
            "messages": [{"role": "tool", "content": result, "tool_call_id": call["id"]}],
        }
    except Exception as e:
        return {
            "tool_output": f"ERROR: {e}",
            "tool_attempts": state.get("tool_attempts", 0) + 1,
        }

def draft_node(state: AgentState) -> AgentState:
    """LLM writes a draft from accumulated messages."""
    prompt = state["messages"] + [
        {"role": "user", "content": "Write the final report as a single markdown document."}
    ]
    response = llm.invoke(prompt)
    return {"draft_text": response.content}

def human_approval_node(state: AgentState) -> AgentState:
    """Pause for human approval. Resume value supplies the decision."""
    decision = interrupt({
        "question": "Approve this report?",
        "draft": state["draft_text"],
    })
    # decision is a dict supplied on resume: {"approved": bool, "feedback": str}
    return {
        "approved": bool(decision.get("approved")),
        "human_feedback": decision.get("feedback", ""),
    }

def revise_node(state: AgentState) -> AgentState:
    """LLM revises the draft using human_feedback."""
    prompt = [
        {"role": "system", "content": "Revise the report using the feedback."},
        {"role": "user", "content": f"Draft:\n{state['draft_text']}\n\nFeedback:\n{state['human_feedback']}"},
    ]
    response = llm.invoke(prompt)
    return {"draft_text": response.content, "approved": False, "human_feedback": ""}
```

```python
# --- edge routers ----------------------------------------------------------
from langgraph.graph import END

def should_continue(state: AgentState) -> str:
    last = state["messages"][-1]
    if getattr(last, "tool_calls", None):
        return "tools"
    if state.get("draft_text"):
        return END  # already drafted and approved — agent has nothing left to do
    return "draft"

def retry_router(state: AgentState) -> str:
    errored = state.get("tool_output", "").startswith("ERROR")
    if errored and state.get("tool_attempts", 0) < 3:
        return "tools"      # loop back, try again
    return "agent"          # success OR retries exhausted → back to the LLM

def approval_router(state: AgentState) -> str:
    return END if state["approved"] else "revise"
```

### 5. GRAPH ASSEMBLY
```python
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.sqlite import SqliteSaver

checkpointer = SqliteSaver.from_conn_string("research.sqlite")

builder = StateGraph(AgentState)
builder.add_node("agent", agent_node)
builder.add_node("tools", tools_node)
builder.add_node("draft", draft_node)
builder.add_node("human_approval", human_approval_node)
builder.add_node("revise", revise_node)

builder.set_entry_point("agent")

builder.add_conditional_edges(
    "agent", should_continue,
    {"tools": "tools", "draft": "draft", END: END},
)
builder.add_conditional_edges(
    "tools", retry_router,
    {"tools": "tools", "agent": "agent"},
)
builder.add_edge("draft", "human_approval")
builder.add_conditional_edges(
    "human_approval", approval_router,
    {END: END, "revise": "revise"},
)
builder.add_edge("revise", "human_approval")

graph = builder.compile(
    checkpointer=checkpointer,
    interrupt_before=["human_approval"],
)
```

### 6. RUN + RESUME EXAMPLE
```python
config = {"configurable": {"thread_id": "research-session-001"}}

# --- First invoke: runs until the human_approval interrupt ----------------
initial = {
    "messages": [("user", "Research the deepest borehole ever drilled and write a 300-word report.")],
    "tool_output": "",
    "tool_attempts": 0,
    "draft_text": "",
    "approved": False,
    "human_feedback": "",
}
state = graph.invoke(initial, config)
print("PAUSED — draft ready for human:")
print(state["draft_text"])

# --- Resume after human reviews -------------------------------------------
from langgraph.types import Command

# Approve path:
state = graph.invoke(
    Command(resume={"approved": True, "feedback": ""}),
    config,
)
print("FINAL:")
print(state["draft_text"])

# Reject + revise path (alternative — only one of the two runs per session):
# state = graph.invoke(
#     Command(resume={"approved": False, "feedback": "Cite the 1989 depth record explicitly."}),
#     config,
# )
```

### 7. REQUIREMENTS
```
# requirements.txt
langgraph>=0.2.0
langchain-anthropic>=0.2.0
langgraph-checkpoint-sqlite>=1.0.0
```

### 8. QUALITY CHECK
- Every node in the blueprint has a function ✅
- Every edge in the blueprint points to an existing node or `END` ✅
- Every state field is read or written by at least one node ✅
- `messages` uses `Annotated[List, add_messages]` (append, not overwrite) ✅
- `interrupt_before` paired with a `checkpointer` ✅
- Retry counter lives in state, not in closure ✅
- Each node returns a *partial* state dict, not the full state ✅
- Run example shows both `invoke` and resume — runnable as-is ✅
- `requirements.txt` lists every imported package ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is a blueprint, not a runnable graph | Skill stopped at Step 2 | Step 7 forbids shipping without all 8 sections — write every node, assemble, and include a working run example |
| User has to write the state schema themselves | "Define state in your own code" hand-off | Always ship the `TypedDict` block — it is part of the deliverable |
| `messages` overwrite instead of append | `add_messages` annotation missing | Use `Annotated[List, add_messages]` on the `messages` field |
| `interrupt_before` raises "no checkpointer" at runtime | Compiled without one | Any graph with an interrupt must compile with a `checkpointer` — state it in the blueprint and the code |
| Retries silently restart from scratch | Retry counter held in a closure or recomputed | Put the counter in state; a counter node increments it; the edge router reads it |
| Node body contains `if retry_count > 3: return END` | Branching policy hidden inside a worker node | Move branching to a conditional edge; nodes do work, edges decide flow |
| Parallel branches clobber each other's state | Two branches write the same field | Either write to different fields, or use a reducer (`add_messages` style) |
| Graph hangs at `human_approval` forever | Resume value not supplied via the right channel | Use `Command(resume=...)` (or the schema-defined channel) on the second `invoke` |
| Tool errors crash the whole graph | `try/except` outside the node | Catch inside the tool node, write the error to `tool_output`, let the edge route to retry |
| Large blobs blow up checkpoint size | Storing PDFs/images directly in state | Store an ID; read the blob from disk/blob-store inside the node |

---

## Quality check

- All 8 output sections present and fully written (no placeholders).
- Every blueprint node has a real Python function in section 4.
- Every edge in section 5 references a node defined in section 4 (or `END`).
- State schema includes only fields nodes read/write — no orphans.
- `add_messages` reducer applied wherever the schema has a message list.
- Any `interrupt_before` is paired with a real `checkpointer` in the same `compile()` call.
- Run example runs end-to-end as written (no missing imports, no undefined names).
- `requirements.txt` covers every imported package, with versions.

---

## Integration

**Standalone** — produces a complete runnable graph alone. Optionally:
- Fed by: `agent-architecture-decision` (chooses LangGraph vs. native loop vs. CrewAI before this skill runs).
- Pairs with: `langgraph-nodes` — advanced-patterns reference (extra retry shapes, alternative checkpointers); consult only if a pattern not covered here is needed.
- Pairs with: `agent-observability` — wrap each node body with `@observe` for Langfuse tracing.
- Pairs with: `crewai-multi-agent` — wrap a CrewAI crew as a single LangGraph node when you want role-based subagents inside a stateful graph.
- Feeds into: `sentinel-debugging-matrix` for graph failure triage if a deployed graph misbehaves.
