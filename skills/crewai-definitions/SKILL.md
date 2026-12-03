---
name: crewai-definitions
description: "CrewAI agents.py+tasks.py with backstories + explicit context chaining"
---

# crewai-definitions

Turn a crew goal into a **complete, runnable CrewAI agents + tasks package** — every `Agent(...)` with a role, goal, and a fully-written backstory; every `Task(...)` with a concrete description, `expected_output`, and the right `context=[...]` chain wired in. The deliverable is code blocks a developer pastes into `agents.py` and `tasks.py` and runs.

> **Tier B — claude-sonnet.** Code construction with craft latitude. Not a reasoning-over-tradeoffs task.

**The job this skill exists to do well:** most CrewAI scaffolding is thin because the agents have generic backstories ("you are a helpful assistant"), the tasks have vague descriptions ("write something good"), and the `context=` chain between tasks is missing — so downstream agents work blind. This skill is opinionated about *agent and task depth*: every backstory carries five concrete elements, every task has a measurable `expected_output`, and every dependency in the flow is wired with an explicit `context=[...]`. If the agents and tasks could have been written without knowing the specific crew goal, the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants CrewAI agent or task definitions — "define my agents", "draft my tasks", "agents.py for a research crew", or even casually ("give me three CrewAI agents for X"). It also runs as the agents+tasks portion of a fuller crew build.

**Don't use it** for: crew *assembly* and process selection (sequential vs hierarchical, `manager_agent`, `max_rpm`) → `crewai-multi-agent`. LangGraph state machines → `langgraph-workflow`. Single-agent SDK tool calling → `claude-sdk-agent-builder`. Pure prompt engineering with no orchestration → `prompt-craft`.

---

## Workflow

**Step 1 — Lock the brief.** Collect: goal, roles, flow, tools, LLM per role. If `roles` is missing, infer 2–4 distinct roles from the goal and proceed. Never stall on `tools_per_role` — default to `[]` for non-researcher roles and `[SerperDevTool()]` for any researcher, then note the default in the BRIEF section so the user can override.

**Step 2 — Map the wiring.** Before writing any code, sketch the task graph (who produces what, who consumes what). This becomes the `context=[...]` chain in Step 4. A flow with `>4` roles or a cycle goes hierarchical; a flow with `≤4` roles and no cycles goes sequential.

**Step 3 — Write the agents.** For each role, write a full `Agent(...)` block applying the *backstory five* and the *role/goal rules* below.

**Step 4 — Write the tasks.** For each role, write a `Task(...)` whose `description` names the inputs by variable, whose `expected_output` is a single measurable sentence, and whose `context=[...]` lists exactly the upstream tasks this task needs to see.

**Step 5 — Emit requirements + env.** A real package always ships `requirements.txt` and an `.env.example`. Skipping these is the most common reason a copied snippet doesn't run.

**Step 6 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Agent craft

### Role and goal

The `role` is a **specific job title**, not a vibe. "Senior Research Analyst" — not "researcher". "Technical Editor" — not "writer". Specificity is what makes the LLM commit to a persona instead of averaging across one.

The `goal` is a **measurable outcome**, templated on the inputs the crew receives. *"Find 5–10 credible, recent facts about `{topic}` with sources"* — not *"do good research"*. A goal the LLM cannot evaluate itself against will be ignored.

### The backstory five

A backstory that produces non-generic output carries five elements. Missing any one is the most common cause of bland CrewAI agents:

1. **Experience anchor** — years, domain, or scale: *"10 years auditing financial reporting at Big Four firms"*.
2. **Specific competence** — what they're *unusually* good at: *"spotting when a number doesn't reconcile to its source within seconds"*.
3. **Working style** — how they operate, not what they know: *"writes in bullet points first, then expands"*, *"never trusts a single source"*.
4. **Bias / opinion** — a stance that breaks ties: *"prefers primary sources to summaries"*, *"cuts every adjective on the second pass"*.
5. **Voice / register** — first-person framing in the prompt itself: *"You are…"* with one sentence of how they talk.

A backstory under ~40 words is almost always missing elements. Expand before delivery.

### Tools, delegation, and limits

- **Tools** — give tools only to the agents who need them. The Writer should not have search tools — that's the Researcher's job. A leaf agent with delegation enabled is a delegation loop waiting to happen.
- **`allow_delegation`** — `True` only on roles whose job is to *route work to others* (Manager, Reviewer that can bounce back to Writer). `False` everywhere else. Default to `False` when in doubt.
- **`max_iter`** — default `5`. Above `10` you need an explicit cost gate; runaway agents burn tokens fast.
- **`llm`** — the manager (if any) gets `claude-opus-4-6`. Everyone else gets `claude-sonnet-4-6` unless the role is pure formatting/classification (`claude-haiku-4-5`).
- **`verbose=True`** during development, `False` in production — verbose output is a debugging tool, not a runtime feature.

---

## Task craft

### Description

The `description` is a **prompt the agent will execute**, not a summary of the task. Three rules:

- **Name inputs by variable.** *"Research `{topic}` thoroughly"* — Crew kickoff injects `{topic}` at run time. Hard-coding a topic in the description couples the task to one input.
- **List concrete sub-asks.** *"Find: key facts, recent developments, expert opinions, statistics."* — bullet-style sub-asks raise output completeness more than any other lever.
- **State the medium of the output.** Markdown, JSON, bullet list, prose. The agent will pick one if you don't, and it's rarely the one you wanted.

### expected_output

One sentence, **measurable**. *"A research brief with 5–10 key findings and cited sources"* — countable, checkable. *"Good research"* — unfalsifiable, will be ignored. CrewAI uses `expected_output` to decide when a task is done; a vague one means the agent stops whenever it feels like it.

### Context chaining (the dependency wire)

`context=[prev_task]` is how a downstream agent sees upstream output. **Skipping it is the single most common CrewAI bug** — the Writer is given the goal but never sees the research, and confabulates. Rules:

- Every task except the first declares `context=[...]`.
- A task lists *every* upstream task whose output it needs — not just the immediate predecessor. The Reviewer often needs both the research and the draft.
- A cycle in `context=` is an error; if you need a loop, use `Process.hierarchical` with a manager (→ `crewai-multi-agent`).

### output_file (optional but useful)

`output_file="research_brief.md"` saves the task's output to disk. Use it on tasks whose output you want to inspect or feed to a non-CrewAI step. Skip it on intermediate tasks whose output is only ever consumed via `context=`.

---

## Flow patterns

Pick the flow before writing tasks — it determines the wiring.

| Flow | When | `context=` shape |
|---|---|---|
| **Sequential** | linear pipeline, ≤4 roles, no cycles | each task lists the chain of upstream tasks it needs |
| **Review loop** | draft → review → revise | reviewer's `context=[research, draft]`; uses `allow_delegation=True` on reviewer to bounce back |
| **Parallel + merge** | independent research / fan-out | parallel tasks have empty `context=[]`; merge task lists all of them |
| **Hierarchical** | >4 roles or dynamic routing | manager agent has `allow_delegation=True`; tasks delegate themselves (→ `crewai-multi-agent` owns the assembly) |

---

## Output format

Always deliver all six sections, in this order. Never deliver an outline in place of the full package.

```
## CREWAI DEFINITIONS — [crew name]

### 1. BRIEF
Goal · Flow · Roles · Tools per role · LLM per role · Inputs the crew expects

### 2. AGENTS
[one full Agent(...) code block per role — every field populated, backstory carries the 5 elements]

### 3. TASKS
[one full Task(...) code block per role — description, expected_output, context=[...] wired]

### 4. WIRING DIAGRAM
[ascii or arrow diagram showing which tasks feed which, what variables are injected at kickoff]

### 5. REQUIREMENTS
requirements.txt · .env.example · import block

### 6. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"draft crewai agents and tasks for a 3-agent crew that researches, writes, and reviews a blog post on LangGraph vs CrewAI"* — goal: blog post comparing LangGraph and CrewAI; roles: Researcher, Writer, Reviewer; flow: sequential with review loop; tools: SerperDev for Researcher.

### 1. BRIEF
- **Goal:** Produce a publication-ready blog post comparing LangGraph and CrewAI in 2026.
- **Flow:** Sequential with a single review loop (Reviewer can delegate revisions back to Writer).
- **Roles:** Senior Research Analyst · Technical Content Writer · Technical Editor.
- **Tools per role:** Researcher → `SerperDevTool`. Writer → none. Reviewer → none.
- **LLM per role:** all three → `claude-sonnet-4-6`.
- **Inputs at kickoff:** `{topic}`, `{audience}`, `{length}`, `{tone}`.

### 2. AGENTS

```python
from crewai import Agent
from crewai_tools import SerperDevTool

search_tool = SerperDevTool()  # free tier: 2500 searches / month

researcher = Agent(
    role="Senior Research Analyst",
    goal="Find 5-10 credible, recent (2025-2026) facts about {topic} with primary sources",
    backstory=(
        "You are a senior research analyst with 10 years of experience covering "
        "developer tools and AI infrastructure. You are unusually good at spotting "
        "when a benchmark or claim does not reconcile against its primary source. "
        "You work in bullet points first and never trust a single source — every "
        "finding must be backed by at least two independent references. You prefer "
        "primary documentation, GitHub issues, and changelogs over summaries."
    ),
    tools=[search_tool],
    llm="claude-sonnet-4-6",
    verbose=True,
    allow_delegation=False,
    max_iter=5,
)

writer = Agent(
    role="Technical Content Writer",
    goal="Turn a research brief into a clear, opinionated blog post for {audience}",
    backstory=(
        "You are a technical writer who has shipped 200+ posts for developer "
        "audiences. You are unusually good at making framework comparisons concrete "
        "with code snippets instead of marketing prose. You draft in markdown, "
        "outline before writing, and cut every adjective on the second pass. You "
        "have a stance: a comparison post should help the reader decide, not "
        "diplomatically refuse to."
    ),
    tools=[],
    llm="claude-sonnet-4-6",
    verbose=True,
    allow_delegation=False,
    max_iter=5,
)

reviewer = Agent(
    role="Technical Editor",
    goal="Verify every claim against the research brief and tighten the prose",
    backstory=(
        "You are a meticulous technical editor with 8 years editing engineering "
        "publications. You are unusually good at catching when a paragraph says "
        "something the cited source does not actually say. You read the draft "
        "twice — once for facts against the brief, once for clarity. You give "
        "specific, actionable line-edits, not vibes-feedback, and you will send "
        "a draft back to the writer if any factual claim is unsupported."
    ),
    tools=[],
    llm="claude-sonnet-4-6",
    verbose=True,
    allow_delegation=True,  # can bounce work back to writer
    max_iter=5,
)
```

### 3. TASKS

```python
from crewai import Task

research_task = Task(
    description=(
        "Research {topic} thoroughly for a blog post aimed at {audience}.\n"
        "Find: (a) the core mental model of each framework, (b) 3-5 concrete "
        "feature differences with citations, (c) 2-3 recent (2025-2026) "
        "production case studies for each, (d) known limitations of each.\n"
        "Output as markdown bullets with inline source links."
    ),
    expected_output=(
        "A markdown research brief with 5-10 key findings per framework and "
        "at least two cited primary sources per finding"
    ),
    agent=researcher,
    output_file="research_brief.md",
)

writing_task = Task(
    description=(
        "Using the research brief, write a blog post comparing the two frameworks.\n"
        "Topic: {topic}.\n"
        "Audience: {audience}.\n"
        "Length: {length}.\n"
        "Tone: {tone}.\n"
        "Structure: opinionated hook, mental-model section per framework, "
        "feature comparison table, when-to-use guidance, conclusion with a "
        "decision rule. Include at least one code snippet for each framework."
    ),
    expected_output="A publication-ready markdown blog post of the requested length",
    agent=writer,
    context=[research_task],
)

review_task = Task(
    description=(
        "Review the draft against the research brief.\n"
        "Check: (1) every factual claim in the draft is supported by the brief, "
        "(2) clarity and flow, (3) grammar and style.\n"
        "If any factual claim is unsupported, send the draft back to the writer "
        "with the specific lines flagged. Otherwise produce the final approved "
        "version with a short change log."
    ),
    expected_output=(
        "Final approved blog post in markdown, plus a change log listing every "
        "edit made"
    ),
    agent=reviewer,
    context=[research_task, writing_task],
    output_file="final_post.md",
)
```

### 4. WIRING DIAGRAM

```
kickoff inputs: {topic} {audience} {length} {tone}
       │
       ▼
[research_task] ──► research_brief.md
       │
       ▼
[writing_task]   ──► draft (in-memory)
       │
       ▼
[review_task]    ──► final_post.md
   ▲       │
   │       ▼ (if unsupported claim)
   └── delegates back to writer
```

### 5. REQUIREMENTS

`requirements.txt`:
```
crewai>=0.80.0
crewai-tools>=0.20.0
langchain-anthropic>=0.3.0
python-dotenv>=1.0.0
```

`.env.example`:
```
ANTHROPIC_API_KEY=sk-ant-...
SERPER_API_KEY=...                  # free tier at serper.dev (2500 searches/month)
```

Import block at the top of `agents.py` / `tasks.py`:
```python
import os
from dotenv import load_dotenv
load_dotenv()
```

### 6. QUALITY CHECK
- Every Agent has role + goal + backstory + tools + llm + max_iter ✅
- Every backstory carries all 5 elements (experience · competence · style · bias · voice) ✅
- Every Task has description + expected_output + agent ✅
- Every non-first Task declares `context=[...]` with every upstream task it needs ✅
- `allow_delegation=True` only on the Reviewer (intentional review loop) ✅
- No leaf agent has `allow_delegation=True` ✅
- Inputs are templated as `{topic}`, `{audience}`, etc. — not hard-coded ✅
- `requirements.txt` and `.env.example` shipped ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the wiring map | Step 6 forbids shipping an outline — always emit all 6 sections fully written |
| Generic backstory ("you are a helpful researcher") | Missing the 5 elements | Expand backstory; under ~40 words is incomplete |
| Downstream agent ignores upstream output | `context=[...]` missing on the downstream task | Every non-first task lists every upstream task it needs |
| Vague `expected_output` ("good content") | Unmeasurable — agent stops when it feels like it | One sentence, countable or checkable |
| Hard-coded topic in `description` | Couples the task to one input | Use `{variable}` placeholders injected at `crew.kickoff(inputs={...})` |
| Infinite delegation loop | Leaf agent has `allow_delegation=True` | `True` only on roles whose job is routing work to others |
| Runaway token spend | `max_iter` unset or >10 with no cost gate | Default `max_iter=5`; above 10 requires explicit cost gate |
| Researcher returns nothing useful | No tools wired | At least one search tool on any role whose job is to find facts |
| Identical role names across agents | "researcher", "writer", "reviewer" with no differentiation in role string | Use specific job titles: "Senior Research Analyst", "Technical Editor" |
| Two agents with the same tools and goal | Roles weren't actually differentiated | Either merge them or sharpen the goals so they own different sub-problems |

---

## Quality check

- All sections (BRIEF, AGENTS, TASKS, WIRING, REQUIREMENTS, QUALITY CHECK) present and fully written
- Every Agent's backstory carries all 5 elements
- Every Task has a measurable `expected_output`
- Every dependency in the flow is wired via `context=[...]`
- Inputs are templated as `{variable}`, not hard-coded
- Delegation flags are correct (leaf → False, router → True)
- `requirements.txt` and `.env.example` included

---

## Integration

**Standalone** — produces a complete agents + tasks package alone. Optionally:
- Feeds into `crewai-multi-agent` (which owns crew assembly: `Crew(...)`, `Process.sequential | hierarchical`, `manager_agent`, `max_rpm`, `crew.kickoff(...)`). Paste this skill's AGENTS and TASKS sections directly into the sibling's Crew Assembly step.
- Pairs with `langgraph-workflow` to embed the crew as a LangGraph node.
- Pairs with `agent-observability` (Langfuse) to trace each agent turn.
- Pairs with `llm-eval-suite` to grade the crew's output offline.
