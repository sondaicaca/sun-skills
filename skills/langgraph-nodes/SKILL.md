---
name: langgraph-nodes
description: "runnable LangGraph node code: state schema, node fns, edge routers, assembly"
---

# langgraph-nodes

Turn a short LangGraph intent (or a `langgraph-workflow` blueprint) into a **complete, runnable Python package**: typed state, every node function fully implemented, edge routers, a compiled graph with a checkpointer, an invoke+resume example, and a requirements file. The output is code a human pastes into a project and runs.

> **Runtime-agnostic** — output is a portable LANGGRAPH_NODE_PACKAGE (Python code) usable with any LLM including a local model (Ollama/LM-Studio — swap `ChatAnthropic` for a local `ChatOllama`/`langchain` provider); no paid/hosted dependency for the skill itself. Per `_tools/LOCAL-FLOOR.md`, a skill that emits portable code has no paid floor.

> **Tier B — claude-sonnet.** Code construction with stateful-agent reasoning. No financial or security stakes.

**The job this skill exists to do well:** most LangGraph snippets fail at the seams — a node is defined but never wired, an edge router returns a string the graph doesn't know, a checkpointer is added without a `thread_id`, `interrupt_before` is set without a checkpointer, `add_messages` is forgotten so messages clobber instead of append. This skill is opinionated about *wiring*. Every node, edge, state field, and config key referenced anywhere in the output must be present somewhere else in the same output. If the package could have been written without the specific intent, it failed.

---

## When to use / when not to

**Use it** whenever the user wants LangGraph node code, a runnable graph, a retry loop, a human-in-the-loop agent, checkpoint+resume code, or "the rest of the code" after a blueprint — even casually ("wire this up", "scaffold the nodes", "give me the LangGraph version of this").

**Don't use it** for:
- High-level pattern selection or blueprint design before any code → `langgraph-workflow` (Phases 1-3).
- Non-LangGraph Anthropic-native agent loops → `claude-sdk-agent-builder`.
- Role-based multi-agent crews → `crewai-multi-agent`.
- Tracing/observability wiring → `agent-observability`.
- Debugging a graph that already exists and is misbehaving → `sentinel-debugging-matrix`.

---

## Workflow

**Step 1 — Lock the brief.** Collect: intent, pattern, persistence, termination, model. If a `langgraph-workflow` blueprint was passed in, use it verbatim and skip pattern inference. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `pattern` — infer from keywords ("retry" → retry, "approve/review" → human in loop, "if/else/route" → conditional, "at the same time/concurrently" → parallel, default → linear) and note the inference in the BRIEF.

**Step 2 — Draft the blueprint.** Before writing any function body, lay out the graph: node list, each node's purpose, each edge (static or conditional), state fields each node reads/writes, entry point, termination edge(s), checkpointer choice. This is the spine — every later section refers back to it. A node named here that has no function later is a wiring bug; the quality check catches it.

**Step 3 — Define the state schema.** A `TypedDict` with only the fields nodes actually touch. `messages` always gets `Annotated[List, add_messages]` — without it, message updates clobber history. Note next to each field which node writes it.

**Step 4 — Write every node function fully.** No stubs, no `# TODO`, no `pass`. Each node has type hints in and out, returns the exact dict of state fields it mutates (LangGraph merges partial updates — never return the whole state). Tool nodes execute the tool; agent nodes invoke the LLM; human nodes use `interrupt()`.

**Step 5 — Write every edge function fully.** Conditional edge routers return one of a fixed set of literal strings; those strings must appear as keys in the `add_conditional_edges` mapping. Static edges go straight in `add_edge`. The terminal edge always routes to `END`.

**Step 6 — Assemble and compile.** Build the `StateGraph`, add nodes, add edges, set entry point, compile with the chosen checkpointer. If any node is in the human in loop set, `interrupt_before` must list it AND a checkpointer must be present — these two are paired or both absent.

**Step 7 — Write the run+resume example.** A concrete invoke with a `thread_id`, then a resume call that demonstrates the pause point. Use the user's intent as the first user message, not a placeholder like "Do the task".

**Step 8 — Quality check.** Run the checklist below. Any line that fails is fixed before delivery — never ship a graph whose pieces don't refer to each other.

---

## Graph craft

### The wiring rule (the one rule that prevents 80% of LangGraph bugs)

Every name in the graph appears in exactly the places it should — and nowhere else. Concretely:

| If you see... | It must also appear as... |
|---|---|
| `builder.add_node("X", X_fn)` | a function `def X_fn(state) -> ...:` |
| A return value `"label"` from a conditional router | a key in that router's `add_conditional_edges` mapping |
| A key in `add_conditional_edges` mapping pointing to `"Y"` | a node added via `add_node("Y", ...)` or `END` |
| `interrupt_before=["H"]` in `compile()` | a `checkpointer=` arg in the same `compile()` |
| `state["field"]` read anywhere | the field declared in the `TypedDict` |
| `state["messages"]` in a node that appends | `Annotated[List, add_messages]` on the messages field |

Before delivery, walk this table top-to-bottom against the output. Every "must also appear" that doesn't appear is a bug.

### State minimalism

Keep `AgentState` small. Only fields a node actually reads or writes belong. Large objects (documents, embeddings, files) live outside state and are referenced by id — passing a 50KB string through every node on every step bloats checkpoint size and slows resume. If a field is "for later use only", it does not belong yet.

### Returning partial state

LangGraph nodes return *patches*, not full state. `return {"tool_output": result}` merges that one key. Returning the entire state by accident is harmless for primitives but destroys `add_messages`-annotated lists by overwriting them with what the node thought was the current value. Default to the smallest dict the node needs to mutate.

### Conditional edges vs. static edges

| Use a static edge `add_edge(A, B)` when... | Use a conditional edge `add_conditional_edges(A, router, {...})` when... |
|---|---|
| A always feeds B | A's next node depends on state — tool call present? retries exhausted? approval given? |

A router that returns a constant should be a static edge — collapse it.

### Retries (the right shape)

Retries are not a separate "retry node" pattern by default. They are a `retry_count` field in state plus a conditional router that loops back to the failing node while `retry_count < limit` AND the failure condition holds. An explicit `increment_retry` node is fine if increment logic is non-trivial; otherwise increment inline in the failing node. Always cap retries — a router that can return `"retry"` without a counter is an infinite loop disguised as resilience.

### Human-in-the-loop (the paired requirement)

`interrupt_before=["human_node"]` and `checkpointer=...` are paired in `compile()`. Without the checkpointer, the interrupt has nothing to persist against and the next invoke starts fresh instead of resuming. Inside the human node, use `interrupt({...})` — the value passed becomes available on resume. The resume `invoke()` call passes the human's decision as the next state update, with the same `thread_id` in `config`.

### Checkpointer choice

- `MemorySaver` — fast, in-process, lost on restart. Use for tests and demos.
- `SqliteSaver.from_conn_string("file.db")` — persistent across restarts. Use for any agent a human will return to later.
- For production multi-process, swap for `PostgresSaver` (mention in BRIEF if user needs it; don't scaffold unless asked).

### Imports and model

Always lead with the imports actually used. `from langgraph.graph import StateGraph, END` · `from langgraph.checkpoint.memory import MemorySaver` (or sqlite) · `from langgraph.types import interrupt` (only if HITL) · `from langchain_anthropic import ChatAnthropic` · `from typing import TypedDict, Annotated, List` · `from langgraph.graph.message import add_messages`. Unused imports get cut.

---

## Output format

Always deliver all nine sections, in this order. Never deliver an outline in place of the full package.

```
## LANGGRAPH PACKAGE — [agent name]

### 1. BRIEF
Intent · Pattern (inferred or stated) · Persistence · Termination · Model

### 2. GRAPH BLUEPRINT
Nodes · Edges (static + conditional) · State fields · Entry · Checkpointer

### 3. STATE SCHEMA
[complete TypedDict]

### 4. NODE FUNCTIONS
[every node fully implemented — no stubs]

### 5. EDGE FUNCTIONS
[every conditional router fully implemented]

### 6. GRAPH ASSEMBLY
[builder.add_node, add_edge, add_conditional_edges, set_entry_point, compile()]

### 7. RUN + RESUME
[invoke with thread_id; resume call if HITL or interrupt present]

### 8. REQUIREMENTS
[requirements.txt content]

### 9. DELIVERY CHECKLIST
[checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"scaffold a langgraph agent that calls a tool, retries up to 3 times on failure, then pauses for human approval before returning"* — pattern: mixed (retry + human in loop), persistence: false (MemorySaver), termination: "approved == true returns to user; approved == false re-runs agent", model: claude-sonnet-4-6.

### 1. BRIEF
Intent: agent that calls a tool, retries up to 3 times on tool failure, then pauses for human approval before returning · Pattern: mixed (conditional retry loop + human-in-the-loop) · Persistence: in-memory (MemorySaver) · Termination: human approval (`approved=true` → END; `approved=false` → loop back to agent) · Model: claude-sonnet-4-6

### 2. GRAPH BLUEPRINT
Nodes: `agent`, `tools`, `human_approval`
Edges:
- entry → `agent`
- conditional from `agent`: tool_calls present → `tools` · no tool_calls → `human_approval`
- conditional from `tools`: tool_output empty AND retry_count < 3 → `agent` (retry) · tool_output empty AND retry_count >= 3 → `human_approval` (escalate) · tool_output present → `human_approval`
- conditional from `human_approval`: `approved == true` → END · `approved == false` → `agent`
State fields: `messages` (with `add_messages`), `tool_output`, `retry_count`, `approved`
Entry: `agent`
Checkpointer: `MemorySaver` (required because `interrupt_before=["human_approval"]`)

### 3. STATE SCHEMA
```python
from typing import TypedDict, Annotated, List
from langgraph.graph.message import add_messages

class AgentState(TypedDict):
    messages: Annotated[List, add_messages]   # conversation history; written by agent + human nodes
    tool_output: str                           # last tool result; written by tools node
    retry_count: int                           # written by tools node on failure
    approved: bool                             # written by human_approval node
```

### 4. NODE FUNCTIONS
```python
from langchain_anthropic import ChatAnthropic
from langgraph.types import interrupt

llm = ChatAnthropic(model="claude-sonnet-4-6")

def agent_node(state: AgentState) -> dict:
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

def tool_node(state: AgentState) -> dict:
    last_msg = state["messages"][-1]
    if not getattr(last_msg, "tool_calls", None):
        return {"tool_output": ""}
    call = last_msg.tool_calls[0]
    try:
        result = run_tool(call)   # user supplies run_tool(); empty string == failure
        if not result:
            return {"tool_output": "", "retry_count": state.get("retry_count", 0) + 1}
        return {"tool_output": result}
    except Exception:
        return {"tool_output": "", "retry_count": state.get("retry_count", 0) + 1}

def human_approval_node(state: AgentState) -> dict:
    decision = interrupt({
        "question": "Approve this action?",
        "tool_output": state.get("tool_output", ""),
        "retries": state.get("retry_count", 0),
    })
    return {"approved": decision == "yes"}
```

### 5. EDGE FUNCTIONS
```python
from langgraph.graph import END

def from_agent(state: AgentState) -> str:
    last_msg = state["messages"][-1]
    if getattr(last_msg, "tool_calls", None):
        return "tools"
    return "human_approval"

def from_tools(state: AgentState) -> str:
    if state.get("tool_output"):
        return "human_approval"
    if state.get("retry_count", 0) < 3:
        return "retry"
    return "escalate"

def from_human(state: AgentState) -> str:
    return "done" if state.get("approved") else "redo"
```

### 6. GRAPH ASSEMBLY
```python
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.memory import MemorySaver

checkpointer = MemorySaver()

builder = StateGraph(AgentState)
builder.add_node("agent", agent_node)
builder.add_node("tools", tool_node)
builder.add_node("human_approval", human_approval_node)

builder.set_entry_point("agent")

builder.add_conditional_edges(
    "agent",
    from_agent,
    {"tools": "tools", "human_approval": "human_approval"},
)
builder.add_conditional_edges(
    "tools",
    from_tools,
    {"retry": "agent", "human_approval": "human_approval", "escalate": "human_approval"},
)
builder.add_conditional_edges(
    "human_approval",
    from_human,
    {"done": END, "redo": "agent"},
)

graph = builder.compile(
    checkpointer=checkpointer,
    interrupt_before=["human_approval"],
)
```

### 7. RUN + RESUME
```python
config = {"configurable": {"thread_id": "session-001"}}

# First run — will pause at human_approval (interrupt_before)
state = graph.invoke(
    {"messages": [("user", "Call the lookup tool and prepare an answer.")],
     "tool_output": "",
     "retry_count": 0,
     "approved": False},
    config,
)

# Inspect what the human needs to approve
print(state)   # contains the interrupt payload at this point

# Resume after human input — pass the decision as the next update
final = graph.invoke({"messages": [("human", "yes")]}, config)
print(final["messages"][-1].content)
```

### 8. REQUIREMENTS
```
langgraph>=0.2.0
langchain-anthropic>=0.2.0
```

### 9. DELIVERY CHECKLIST
- State schema is a TypedDict; `messages` carries `Annotated[List, add_messages]` ✅
- Every `add_node("X", X_fn)` has a matching `def X_fn` above ✅
- Every conditional router return value appears as a key in its mapping ✅
- Every mapping value is an added node or `END` ✅
- `interrupt_before` is set AND a `checkpointer` is supplied to `compile()` ✅
- Retry loop is capped (`retry_count < 3`) — no unbounded path ✅
- Nodes return partial dicts, not full state ✅
- Run example uses the user's actual intent as the first user message ✅
- `requirements.txt` lists every imported third-party package ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the blueprint | Step 8 forbids shipping an outline — produce all 9 sections fully written |
| `KeyError` from `add_conditional_edges` | Router returns a label that isn't in the mapping | The wiring rule: every router return string must appear as a mapping key |
| Node added but never reached | Mapping points to a node that exists but no edge leads in, or entry not set | Walk the wiring table — every node must be reachable from the entry |
| Messages overwrite instead of append | `messages` field missing `Annotated[List, add_messages]` | Always annotate the messages field in the TypedDict |
| Interrupt never pauses, agent runs to completion | `interrupt_before` set without a checkpointer | Pair them in `compile()` — both or neither |
| Resume starts a fresh graph instead of continuing | Different `thread_id` between invoke and resume | Reuse the same `config` dict (or at least the same `thread_id`) |
| Infinite retry loop | Router returns `"retry"` with no upper bound on `retry_count` | Always cap retries with a `< N` guard in the router |
| Node returns the whole state and clobbers `messages` | Returning `state` instead of a partial dict | Return only the keys this node mutates |
| `requirements.txt` missing langgraph or langchain-anthropic | Imports never traced back to install list | Section 8 lists every third-party import |
| Graph could have been written without the user's intent | Generic "Do the task" example, generic node names | Run example must use the user's actual intent as the first message |

---

## Quality check

- All 9 sections present and fully written; no `# TODO`, no `pass` bodies ✅
- Wiring rule passes — every node, label, and field referenced anywhere appears where it must ✅
- `messages` field is `Annotated[List, add_messages]` if any node appends messages ✅
- `interrupt_before` and `checkpointer` are paired (both present or both absent) ✅
- Every conditional router has a finite, capped exit path — no infinite loops ✅
- Run example uses the user's actual intent, not a placeholder ✅
- `requirements.txt` includes every third-party import in the code ✅

---

## Integration

**Standalone** — produces a complete, runnable package alone. Optionally:
- **Fed by:** `langgraph-workflow` (use its Phase 2 blueprint verbatim as Section 2 instead of inferring one).
- **Pairs with:** `claude-sdk-agent-builder` (alternative if not using LangGraph), `crewai-multi-agent` (role-based crew inside a LangGraph node), `agent-observability` (add `@observe` decorators to nodes for Langfuse tracing).
- **Feeds into:** `sentinel-debugging-matrix` if the graph misbehaves after deployment.
