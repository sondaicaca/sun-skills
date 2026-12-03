---
name: crewai-multi-agent
description: "complete runnable CrewAI project (agents+tasks+Crew assembly+requirements)"
---

# crewai-multi-agent

Turn a one-line crew goal into a **complete, runnable CrewAI project**: a blueprint, fully-written `Agent` and `Task` Python definitions with role/goal/backstory and context chaining, the `Crew` assembly with the right `Process`, the `requirements.txt`, the `.env.example`, and a checked retention-style run trace. Standalone — does not require any sibling skill to run.

> **Tier B — claude-sonnet.** Code construction + role design. No financial or security reasoning.

**The job this skill exists to do well:** most "multi-agent" output is thin because the roles are interchangeable, the `backstory` strings are filler, and the `context=[...]` chain is missing — so the second agent never actually sees the first agent's work. This skill is opinionated about *depth*: every agent carries a differentiated role + a concrete backstory + an explicit `allow_delegation` choice, every downstream task wires `context=` to its real upstream, and the package ships with the assembly, requirements, env, and a run trace describing what each agent should produce. If the output could have been written without knowing the specific goal, it failed.

---

## When to use / when not to

**Use it** whenever the user wants multiple AI agents to collaborate — even casually ("have a few agents do this", "researcher + writer", "crew that handles this end-to-end", "scaffold a CrewAI project"). Also use when the user names CrewAI explicitly or describes a pipeline/review-loop/parallel-merge pattern in agent terms.

**Don't use it** for: single-agent tasks (→ `claude-sdk-agent-builder`), graph-shaped stateful workflows with branching/cycles (→ `langgraph-workflow`), pure tool-calling LLM chains with no role differentiation (→ a plain script), or evaluating an existing crew's output quality (→ `llm-eval-suite`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: `goal`, `roles` (or "infer"), `process`, `inputs`, `tools`, `manager_model`. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `roles` — default to inferring from the goal (research-shaped goals → researcher + writer + reviewer; analysis-shaped goals → analyst + synthesizer + reviewer; build-shaped goals → planner + builder + tester).

**Step 2 — Draft the crew blueprint.** Before writing a single line of code, lay out the crew on paper: name, one-line goal, process, agents (role + backstory summary + tools + delegation policy), tasks (description verb + assigned role + context chain + expected output), manager LLM if any. The blueprint is the spine.

**Step 3 — Write agent definitions.** One `Agent(...)` block per role. Apply the *Role design* and *Backstory craft* rules. Set `allow_delegation` deliberately per agent (see *Delegation policy*). Wire `tools=` to real, free-tier-compatible tools.

**Step 4 — Write task definitions.** One `Task(...)` block per task. Every task has: a concrete `description` (an instruction, not a vibe), an `expected_output` that is shape-specific (not "good content"), the right `agent=`, and — for every non-first task — a `context=[upstream_task, ...]` list. A downstream task with no `context=` is a bug.

**Step 5 — Assemble the crew.** Wire the `Crew(...)` with `agents=`, `tasks=`, `process=`, `verbose=True`, `memory=`, `max_rpm=`. If `process=hierarchical`, add the `manager_agent=` (and give the manager a stronger LLM than the workers).

**Step 6 — Ship the supporting files.** Write `requirements.txt` (pinned where it matters), `.env.example` with every key the agents/tools touch, and a *run trace expectation* — what each agent should output on the test inputs, so the user can sanity-check the first real run.

**Step 7 — Quality check.** Run the checklist. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Crew architecture craft

### Pick the right process

The `Process` choice is the single biggest determinant of crew behavior. Pick deliberately — don't default.

| Pattern | Process | When to pick it | Why |
|---|---|---|---|
| **Pipeline** (A → B → C) | `Process.sequential` | Output of each agent strictly feeds the next; no branching | Cheapest, most predictable, fewest tokens |
| **Review loop** (A drafts, B reviews, A revises) | `Process.sequential` with `allow_delegation=True` on reviewer | Need a single correction pass | Built-in delegation handles the loop |
| **Research + synthesis** | `Process.sequential` (3 tasks, each with `context=` to all prior) | One topic, multi-stage refinement | Each later agent sees the full upstream context |
| **Parallel + merge** | `Process.sequential` with a coordinator task that takes `context=[worker_a_task, worker_b_task, ...]` (workers run independently inside one task is **not** supported — model as N tasks → 1 merge task) | Independent sub-questions feeding one synthesis | Sequential with a merge step is more reliable than `hierarchical` here |
| **Dynamic delegation** | `Process.hierarchical` with `manager_agent=` | Task graph isn't known up front; manager decides who does what | Manager LLM costs more — only when needed |

Universal rule: **never use `Process.hierarchical` without a designated `manager_agent`.** It will run, but the crew has no driver.

### Role design — differentiation drives quality

Three agents named "Agent 1, Agent 2, Agent 3" with the same backstory will produce identical output thrice and call it a crew. The whole value of CrewAI is *role differentiation forcing distinct perspectives*. Rules:

- **One verb-noun role per agent** — "Senior Research Analyst", "Content Writer", "Quality Reviewer". Not "Helper" or "Assistant".
- **A real goal sentence templated with `{input}` variables** — "Find accurate, up-to-date information on `{topic}`". This is what the agent optimizes for; vague goals produce vague output.
- **Each role must have a job nobody else has.** If you can swap two agents' roles and the crew still works, you have one role pretending to be two.

### Backstory craft

The `backstory` is not flavor text. CrewAI passes it into the system prompt — it shapes tone, depth, and what the agent considers "good". Rules:

- **3-5 sentences, concrete.** Years of experience, what they're known for, *how* they work. "10 years of experience", "always cites sources", "transforms research into engaging prose".
- **One signature behavior per agent.** Researcher → "always cites sources". Writer → "adapts tone to audience". Reviewer → "provides specific, actionable feedback". This is the lever that differentiates output.
- **No generic flattery.** "You are an amazing AI assistant" is filler — drop it.

### Delegation policy

`allow_delegation` is per-agent and silently controls whether the crew can loop. Defaults:

| Role shape | `allow_delegation` | Why |
|---|---|---|
| Leaf worker (researcher, writer, builder) | `False` | Prevents infinite delegation loops — the most common runaway-token failure |
| Reviewer / corrector | `True` | The whole point is to bounce work back |
| Manager agent (hierarchical only) | `True` | Required for hierarchical to function |

Universal rule: **never set `allow_delegation=True` on leaf agents.** Two agents that can both delegate to each other will ping-pong until `max_iter` saves them.

### Task definitions — `context=` is not optional

A `Task` without `context=[prev]` means the downstream agent re-reads the original inputs and *not* the upstream agent's actual output. This is the #1 cause of "the writer ignored the research" complaints.

- Every non-first task gets `context=[...]` listing every upstream task whose output matters.
- `expected_output` is shape-specific: "A research brief with 5–10 key findings and cited sources" — not "good research".
- `description` templates `{input}` variables that the user will pass to `kickoff(inputs={...})`.

### Tools — free-tier first

Wire only what the role actually needs. A researcher with no search tool is a researcher in name only; a writer with a search tool is a writer that procrastinates.

| Tool | Free tier | Wire to |
|---|---|---|
| `SerperDevTool` | 2500 searches/month | researcher / analyst roles |
| `WebsiteSearchTool` | unlimited | researchers scraping specific URLs |
| `FileReadTool` | unlimited | any role reading local context |
| `DirectoryReadTool` | unlimited | code-aware roles |
| `CodeInterpreterTool` | unlimited | analyst / builder roles needing Python |

### Cost + rate-limit guardrails

The crew runs against a real API. Bake the guardrails into the assembly:

- `max_rpm=10` on the Crew — friendly to free tiers, prevents bursts.
- `max_iter=5` on each Agent — caps thinking loops; raise only if a specific agent needs it, and only with a cost gate above.
- `verbose=True` during development; the user can flip it off later.
- `memory=False` by default — turn on only when cross-run continuity is actually needed (it adds embedding costs).

---

## Output format

Always deliver all eight sections, in this order. Never deliver an outline in place of the full package.

```
## CREW PACKAGE — [crew name]

### 1. BRIEF
Goal · Roles · Process · Inputs · Tools · Manager model

### 2. CREW BLUEPRINT
CREW · Goal · Process · Agents (role | backstory summary | tools | delegation) · Tasks (name → role → context → output) · Manager LLM

### 3. AGENT DEFINITIONS
One full `Agent(...)` code block per role.

### 4. TASK DEFINITIONS
One full `Task(...)` code block per task. Every non-first task wires `context=`.

### 5. CREW ASSEMBLY
The `Crew(...)` + `kickoff(inputs={...})` block, end-to-end.

### 6. REQUIREMENTS + ENV
`requirements.txt` and `.env.example` as fenced blocks.

### 7. RUN TRACE EXPECTATION
For each agent, one paragraph: "On the test inputs, this agent should produce X." Lets the user sanity-check the first real run.

### 8. QUALITY CHECK
The checklist, each line ticked or fixed.
```

---

## Worked example

**Input:** *"build a CrewAI crew that researches and writes a technical blog post about LangGraph vs CrewAI in 2026 for developers"* — goal: blog post comparing LangGraph vs CrewAI · roles: infer · process: sequential · inputs: `{topic, format, audience, length, tone}` · tools: infer · manager_model: none.

### 1. BRIEF
Goal: produce a publication-ready technical blog post comparing LangGraph vs CrewAI in 2026 · Roles: Senior Research Analyst, Content Writer, Quality Reviewer · Process: sequential · Inputs: `topic`, `format`, `audience`, `length`, `tone` · Tools: `SerperDevTool` on researcher · Manager: none (sequential, no manager needed)

### 2. CREW BLUEPRINT
```
CREW: framework-comparison-crew
Goal: Produce a publication-ready technical blog post comparing two AI frameworks
Process: sequential
Agents:
  - Senior Research Analyst | 10y experience, always cites sources, synthesizes evidence | Tools: SerperDevTool | allow_delegation: False
  - Content Writer | transforms research into engaging prose, adapts tone | Tools: [] | allow_delegation: False
  - Quality Reviewer | meticulous, catches errors, gives specific actionable feedback | Tools: [] | allow_delegation: True
Tasks:
  - research_task: Researcher → outputs structured research brief → END (feeds writer)
  - writing_task: Writer (context=[research_task]) → outputs full blog draft → END (feeds reviewer)
  - review_task: Reviewer (context=[research_task, writing_task]) → outputs final approved post or revision
Manager LLM: none
```

### 3. AGENT DEFINITIONS
```python
from crewai import Agent
from crewai_tools import SerperDevTool

# Tools
search_tool = SerperDevTool()  # free tier: 2500 searches/month

researcher = Agent(
    role="Senior Research Analyst",
    goal="Find accurate, up-to-date information on {topic} with credible citations",
    backstory=(
        "You are a senior research analyst with 10 years of experience covering "
        "AI engineering frameworks. You excel at finding credible primary sources, "
        "synthesizing technical claims, and identifying which framework features "
        "are real vs. marketing. You always cite your sources with URLs."
    ),
    tools=[search_tool],
    llm="claude-sonnet-4-6",
    verbose=True,
    allow_delegation=False,
    max_iter=5,
)

writer = Agent(
    role="Content Writer",
    goal="Write a clear, engaging {format} that lands the comparison for {audience}",
    backstory=(
        "You are a technical content writer who turns dense research into prose "
        "developers actually finish reading. You adapt tone to audience, lead with "
        "the concrete differences, and always produce publication-ready drafts with "
        "headings, code-aware examples, and a real conclusion — not a summary."
    ),
    tools=[],
    llm="claude-sonnet-4-6",
    verbose=True,
    allow_delegation=False,
    max_iter=5,
)

reviewer = Agent(
    role="Quality Reviewer",
    goal="Ensure the final {format} is accurate, clear, and ready to publish",
    backstory=(
        "You are a meticulous reviewer who cross-checks every factual claim against "
        "the research brief, flags weak transitions and hedging language, and gives "
        "specific, actionable feedback. You either approve the draft as-is or return "
        "a revised version with a short change log."
    ),
    tools=[],
    llm="claude-sonnet-4-6",
    verbose=True,
    allow_delegation=True,   # may delegate corrections back to writer
    max_iter=5,
)
```

### 4. TASK DEFINITIONS
```python
from crewai import Task

research_task = Task(
    description=(
        "Research {topic} thoroughly. Find: key technical differences, recent "
        "(2025-2026) developments, expert opinions from primary sources, real "
        "production case studies, and quantitative benchmarks where available. "
        "Flag any claim you cannot verify."
    ),
    expected_output=(
        "A structured research brief with 8-12 key findings, each tagged "
        "[FEATURE | TRADEOFF | ECOSYSTEM | BENCHMARK | OPINION], every claim "
        "with a source URL, and a final list of any unverified claims."
    ),
    agent=researcher,
    output_file="research_brief.md",
)

writing_task = Task(
    description=(
        "Using ONLY the research brief from the previous task, write a {format} "
        "comparing LangGraph and CrewAI in 2026. Target audience: {audience}. "
        "Length: {length}. Tone: {tone}. Structure: hook → when-to-pick-which "
        "table → 3 deep-dive sections → honest verdict. Do not invent claims "
        "beyond what the research brief supports."
    ),
    expected_output=(
        "A complete, publication-ready {format} with a hook paragraph, a "
        "decision table, three deep-dive sections with concrete examples, "
        "and a conclusion that names a verdict — not a both-sides summary."
    ),
    agent=writer,
    context=[research_task],
)

review_task = Task(
    description=(
        "Review the draft. Verify every factual claim against the research "
        "brief (mark UNVERIFIED if the brief doesn't support it). Improve "
        "clarity, tighten transitions, fix grammar. If the draft is publishable, "
        "approve it; otherwise return a revised version with a short change log."
    ),
    expected_output=(
        "Either: 'APPROVED' + the final {format} verbatim, OR 'REVISED' + the "
        "rewritten {format} + a 3-10 line change log describing what changed and why."
    ),
    agent=reviewer,
    context=[research_task, writing_task],
)
```

### 5. CREW ASSEMBLY
```python
from crewai import Crew, Process

crew = Crew(
    agents=[researcher, writer, reviewer],
    tasks=[research_task, writing_task, review_task],
    process=Process.sequential,
    verbose=True,
    memory=False,        # flip to True only if you need cross-run memory
    max_rpm=10,          # free-tier-friendly
)

if __name__ == "__main__":
    result = crew.kickoff(inputs={
        "topic": "LangGraph vs CrewAI in 2026",
        "format": "blog post",
        "audience": "developers building production agent systems",
        "length": "800 words",
        "tone": "technical but accessible",
    })
    print(result.raw)
```

### 6. REQUIREMENTS + ENV
`requirements.txt`
```
crewai>=0.80.0
crewai-tools>=0.20.0
langchain-anthropic>=0.3.0
python-dotenv>=1.0.0
```

`.env.example`
```
# Anthropic — required for all three agents (claude-sonnet-4-6)
ANTHROPIC_API_KEY=sk-ant-...

# Serper — required for SerperDevTool on the researcher
SERPER_API_KEY=...
```

### 7. RUN TRACE EXPECTATION
- **Researcher** — on the test inputs, should emit a markdown brief with 8–12 bulleted findings tagged `[FEATURE]` / `[TRADEOFF]` / `[ECOSYSTEM]` / `[BENCHMARK]` / `[OPINION]`, each with a working URL, plus an "unverified claims" section. Roughly 600–900 words. Saved to `research_brief.md`.
- **Writer** — should emit an ~800-word blog post: a 2–3 sentence hook, a when-to-pick-which decision table, three deep-dive sections (likely state model · ecosystem · production fit), and a verdict paragraph. No claims absent from the brief.
- **Reviewer** — should emit either `APPROVED` + the final post verbatim, or `REVISED` + the rewritten post + a short change log naming the specific fixes (e.g. "tightened intro, removed unverified benchmark claim, fixed transition before section 3").

### 8. QUALITY CHECK
- All eight sections present and fully written ✅
- Every agent has a differentiated role, goal, and concrete backstory ✅
- Every agent has an explicit `allow_delegation` value, with leaf agents = False ✅
- Every non-first task wires `context=[upstream_task, ...]` ✅
- Every task has a shape-specific `expected_output`, not a vibe ✅
- `Process` choice matches the pattern (sequential here — no manager_agent needed) ✅
- Crew has `max_rpm` and every agent has `max_iter` ✅
- `requirements.txt` and `.env.example` cover every key the code references ✅
- Run trace describes a verifiable expected output per agent ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the blueprint | Step 7 forbids shipping an outline — always produce all 8 sections fully written, including `Agent(...)` and `Task(...)` code |
| Output could have been written without the specific goal | Generic backstories, generic task descriptions | Templated `{input}` variables in every `goal` and `description`; backstories name a signature behavior |
| All agents produce similar output | Roles not differentiated; same backstory shape | Each role must do a job no other role does; one-line "if you can swap them, you have one role pretending to be two" check |
| Writer ignored the researcher's output | Missing `context=[research_task]` on the writing task | Every non-first task wires `context=` to every upstream task whose output matters |
| Infinite delegation loop / runaway tokens | `allow_delegation=True` on leaf agents | Leaf agents (researcher, writer, builder) = `False`; only reviewers/managers = `True` |
| `Process.hierarchical` runs but nothing happens | No `manager_agent` set | Hierarchical always requires a `manager_agent=`; give it a stronger LLM than the workers |
| Free tier exhausted in one run | No `max_rpm` on Crew, no `max_iter` on Agents | `max_rpm=10` on Crew, `max_iter=5` on each Agent by default |
| Reviewer "approves" garbage | `expected_output` was a vibe like "good content" | Shape-specific expected_output: word count, structural requirements, named sections |
| Crew runs but result is empty | `kickoff` called with missing `inputs` keys that the task descriptions template | `.env.example` and `kickoff(inputs={...})` block must list every templated variable used in any task |

---

## Quality check

- All eight output sections present and fully written (no "[code would go here]") ✅
- Every agent has a differentiated role + concrete backstory + explicit `allow_delegation` ✅
- Every non-first task wires `context=[...]` to every relevant upstream task ✅
- Every task has a shape-specific `expected_output` ✅
- `Process` choice deliberately matches the pattern; `manager_agent` set iff `hierarchical` ✅
- `max_rpm` on Crew and `max_iter` on every Agent ✅
- `requirements.txt` and `.env.example` cover every key the code touches ✅
- Run trace describes a verifiable expected output per agent on the test inputs ✅

---

## Integration

**Standalone** — produces a complete runnable package alone (absorbs the agent + task definition work formerly in `crewai-definitions`). Optionally:
- Pairs with `langgraph-workflow` — embed the resulting `Crew` as a node inside a LangGraph graph for branching/cycle control.
- Pairs with `agent-observability` — wire Langfuse to trace each agent turn.
- Pairs with `claude-sdk-agent-builder` — drop in custom tool handlers inside any agent.
- Pairs with `llm-eval-suite` — evaluate the crew's output quality on a held-out test set.

## Sovereignty / local fallback (runtime-adapter-mandate)

CrewAI is **open-source and runs locally**; this skill is **runtime-agnostic** on the model layer. The
default sovereign path runs the same crew/agent graph against a **local model (Ollama / llama.cpp /
self-hosted)** with **$0** and no API key — a paid cloud LLM is a **swappable adapter** behind the agent
contract, selected only when quality demands it. If the cloud endpoint is unavailable the crew **falls
back** to the local model (degraded quality, same topology), so orchestration stays **offline-capable**.
