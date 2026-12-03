---
name: langfuse-agent-observability
description: "Turns a black-box LLM agent into a fully instrumented system with traces, cost dashboard, and eval harness."
---

# langfuse-agent-observability

Turn a black-box LLM agent into a **fully instrumented production system**: deployment-ready Langfuse setup, copy-paste instrumentation code (3 patterns covering any framework), a working cost dashboard query, prompt-version A/B test wiring, and an LLM-as-judge eval harness — every piece concrete to the specific agent named in the brief.

> **Tier B — claude-sonnet.** Engineering construction with concrete code. No financial or security reasoning required.

**The job this skill exists to do well:** observability is the **deployment gate** — an agent without traces cannot be debugged, costed, or evaluated, and trace data is the input for every downstream decision (`sentinel-debugging-matrix` 5-Whys, `model-routing-matrix` tier choice, `cost-tracker` budget alerts). Most "observability" guides ship a `pip install` and a hello-world `@observe()` decorator and call it done. That output is generic because it has no opinion about *what* to trace, *which* fields are load-bearing for downstream skills, or *how* to fail safely (the `flush()` problem, the `$0 cost` problem, the PII problem). This skill is opinionated about depth: every instrumented call carries `model`, `user_id`, `tags`, an explicit `flush()`, and a score hook — because each of those is a real failure mode the garbage ledger catalogues. If the instrumentation code could have been pasted from the Langfuse README, the skill failed.

---

## When to use / when not to

**Use it** whenever an agent is being shipped, being debugged blind, or has unexplained cost growth — including casual phrasings ("why is my agent slow", "I have no idea what this thing is doing in prod", "I need to A/B test this prompt"). Also use it any time `sentinel-debugging-matrix` flags a skill as having hidden failure modes.

**Don't use it** for: pure LLM cost-budget enforcement at call time (→ `cost-gate` / `cost-tracker`), 5-Whys root-cause analysis on a specific failure once traces exist (→ `sentinel-debugging-matrix` / `debugger-5whys-trace`), model selection logic (→ `model-routing-matrix`), or non-LLM application monitoring (→ standard APM tools, not this skill).

---

## Workflow

**Step 1 — Lock the brief.** Collect: `agent_name`, `deployment` (cloud/self-hosted), `framework` (litellm/openai/anthropic/direct), where `user_id` flows in, and whether traffic is PII-sensitive. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `deployment` — default to `self-hosted` for production and `cloud` for prototyping, note the choice.

**Step 2 — Choose the deployment path** (Step 1 of the package). State explicitly whether the agent gets cloud or self-hosted and why, then emit the install + env-var block.

**Step 3 — Pick the instrumentation pattern and write the code** (Step 2). Match `framework` to one of the three patterns (A: direct SDK + `@observe`, B: manual spans for pipelines, C: auto-instrument via LiteLLM/OpenAI SDK). Carry the actual `agent_name`, `user_id` source, and `tags` into the code — never ship a snippet with `"my-agent"` as the name.

**Step 4 — Wire the cost dashboard query** (Step 3). Emit the API-pull snippet filtered to the tags this agent emits. State which Langfuse dashboard panels will populate.

**Step 5 — Wire prompt versioning + A/B test** (Step 4). If the agent has a system prompt, register it in the Langfuse prompt registry and emit the `get_prompt(...) + compile(...)` snippet. Add the A/B split snippet only when there's a real second version to compare; otherwise note the registry call alone.

**Step 6 — Wire the eval harness** (Step 5). Emit the `langfuse.score(...)` snippet, named for the specific quality dimension that matters for *this* agent (factual-accuracy for research, task-success for browser, intent-match for voice).

**Step 7 — Quality check.** Run the checklist. If any line fails, fix it before delivery — never ship instrumentation that fails its own checklist. The five hard checks are: explicit `model` field, `user_id` captured, `langfuse.flush()` called, PII masking applied when `privacy: pii-sensitive`, eval `score` attached.

---

## Instrumentation craft

### Why `model` must be explicit on every generation

Langfuse computes cost by looking up the model string in its pricing table. **Omit the `model` field → cost shows `$0` forever.** This is the #1 failure in the garbage ledger. Set `model="claude-sonnet-4-6"` (or the exact provider string) on every `trace.generation(...)` and `gen.update(...)`. If the model is custom or self-hosted, add it to Langfuse's custom pricing config — don't leave it unmapped.

### Why `user_id` is not optional

`user_id` is what makes per-user cost reports, per-user error rates, and per-user A/B test attribution possible. An agent that traces without `user_id` produces a dashboard that can't answer "which user is costing us $40/day" — which is exactly the question observability exists to answer. If your agent has no concept of user, pass the session ID, the request ID, or `"anonymous"` — but pass *something* identifiable per request.

### Why `flush()` is a hard requirement, not advice

Langfuse buffers traces in async workers. A function that exits before the buffer is sent **loses the trace silently** — no error, no warning, just missing data in the dashboard. Always call `langfuse.flush()` before returning from the top-level traced function. This is the #2 garbage-ledger failure ("traces not appearing").

### The three patterns and when each one fits

| Pattern | Best when | Decorator/calls | Trade-off |
|---|---|---|---|
| **A — Direct SDK** | Single-function agents, simple skills | `@observe()` + `langfuse_context.update_current_trace(...)` | Cheapest to add; less granularity inside multi-stage pipelines |
| **B — Manual spans** | Multi-stage pipelines (research → synthesize → cite) | `trace.span(...)`, `trace.generation(...)` per stage | Most granular; more code per call site |
| **C — Auto-instrument** | All calls go through LiteLLM or OpenAI SDK | `from langfuse.openai import openai` or `litellm.callbacks` | Zero per-call code; covers only what flows through the wrapped client |

Real agents mix patterns: outer pipeline uses B for stage timing, inner LLM calls auto-instrument via C, one-off helper functions use A. That mix is normal, not a smell.

### PII masking — the privacy contract

For `privacy: pii-sensitive` (medical, legal, compliance-bound), **mask before `langfuse.trace(input=...)`** — not after. Replace emails, phone numbers, names with `[REDACTED]` in the input dict before the trace call. Once raw PII lands in Langfuse, you cannot un-land it without a destructive delete. This is the #5 garbage-ledger failure.

### Eval score names matter

A trace with no `score` is just a log line. The eval-harness `langfuse.score(name=..., value=...)` is what turns traces into the input for prompt A/B tests and model routing decisions. Name the score for the *quality dimension that matters for this agent*: `factual-accuracy` for research, `task-success` for browser/voice, `intent-match` for routing, `harm-avoidance` for safety-critical. Generic `"quality"` is a yellow flag — be specific.

---

## Output format

Always deliver all six sections, in this order. Never deliver an outline in place of the full package — every code block must be the actual code for *this* agent, not a placeholder.

```
## LANGFUSE INSTRUMENTATION — {agent_name}

### 1. DEPLOYMENT
{cloud or self-hosted decision, with reason | install + env-var block}

### 2. INSTRUMENTATION CODE
{pattern A, B, or C chosen for this agent's framework — full code, agent_name + user_id + tags wired in}

### 3. COST DASHBOARD
{API pull snippet filtered to this agent's tags | list of dashboard panels that will populate}

### 4. PROMPT VERSIONING
{get_prompt + compile snippet for this agent's system prompt | A/B split snippet if there's a v_next}

### 5. EVAL HARNESS
{langfuse.score snippet | score name specific to this agent's quality dimension}

### 6. QUALITY CHECK
{five hard checks, each ticked or fixed}
```

---

## Step 1 — Deployment Selection

```
cloud (cloud.langfuse.com):
  Free: 50,000 traces/month. Paid for higher volume.
  Setup: create account → get LANGFUSE_PUBLIC_KEY + LANGFUSE_SECRET_KEY
  Best for: getting started, teams without infra to manage.

self-hosted (Docker):
  Fully free, unlimited traces, data stays local.
  Best for: production systems, privacy-sensitive agents (Trading, Sentinel).
  docker compose up -d   # uses langfuse/langfuse image
  Access: http://localhost:3000
```

```bash
pip install langfuse

# Set environment variables
export LANGFUSE_PUBLIC_KEY="pk-lf-..."
export LANGFUSE_SECRET_KEY="sk-lf-..."
export LANGFUSE_HOST="https://cloud.langfuse.com"  # or http://localhost:3000
```

## Step 2 — Instrument Any LLM Call (3 patterns)

### Pattern A — Direct SDK (any agent, any framework)

```python
from langfuse import Langfuse
from langfuse.decorators import observe, langfuse_context

langfuse = Langfuse()

@observe()  # Single decorator — traces entire function automatically
def run_skill(skill_name: str, user_input: str, user_id: str) -> str:
    langfuse_context.update_current_trace(
        name=skill_name,
        user_id=user_id,
        tags=["production", skill_name]
    )

    # All LLM calls inside this function are auto-traced
    response = llm.complete(user_input)

    # Score the response (attach eval signal)
    langfuse_context.score_current_trace(
        name="quality",
        value=1.0,     # 0.0–1.0 human or LLM-as-judge score
        comment="Auto-evaluated by llm-judge-suite"
    )
    return response
```

### Pattern B — Manual spans (fine-grained pipeline tracing)

```python
from langfuse import Langfuse

langfuse = Langfuse()

def run_research_pipeline(query: str, user_id: str):
    # Create root trace for the full pipeline
    trace = langfuse.trace(
        name="ldr-research-pipeline",
        user_id=user_id,
        input={"query": query},
        tags=["research", "ldr"]
    )

    # Span 1: LDR search
    with trace.span(name="ldr-search") as search_span:
        results = ldr_client.research(query)
        search_span.update(
            output={"sources": len(results.sources)},
            metadata={"strategy": "focused-iteration", "engines": ["arxiv", "web"]}
        )

    # Span 2: Synthesis LLM call
    with trace.generation(
        name="synthesis",
        model="claude-sonnet-4-6",
        input=[{"role": "user", "content": query}]
    ) as gen:
        response = llm.complete(results.raw_content)
        gen.update(
            output=response,
            usage={"input": gen.input_tokens, "output": gen.output_tokens},
            model="claude-sonnet-4-6"
        )

    trace.update(output={"summary": response[:200]})
    langfuse.flush()  # Ensure trace is sent before function returns
    return response
```

### Pattern C — Auto-instrument (Claude / OpenAI SDK)

```python
# Claude via LiteLLM (zero-code instrumentation)
from langfuse.openai import openai  # Drop-in OpenAI SDK replacement
from anthropic import Anthropic

# Option 1: LiteLLM callback (works with any provider)
import litellm
from langfuse.litellm import LangfuseLiteLLMObserver
litellm.callbacks = [LangfuseLiteLLMObserver()]

# All litellm.completion() calls now auto-traced
response = litellm.completion(
    model="claude-sonnet-4-6",
    messages=[{"role": "user", "content": "Hello"}]
)
```

## Step 3 — Cost and Latency Dashboard

Langfuse auto-computes token costs from trace data. Access via UI or API.

```python
# Pull cost data via API for custom reporting
from langfuse import Langfuse

langfuse = Langfuse()

# Get traces filtered by skill tag
traces = langfuse.get_traces(
    tags=["ldr-research-engine"],
    from_timestamp="2026-05-01",
    limit=100
)

# Aggregate costs per skill
for trace in traces.data:
    total_cost = sum(gen.calculated_total_cost for gen in trace.observations
                     if gen.type == "GENERATION")
    print(f"{trace.name}: ${total_cost:.4f} | {trace.latency}ms")
```

**Dashboard metrics available by default:**
- Cost per trace, per model, per user, per tag
- Latency percentiles (p50/p95/p99) per span
- Token usage: input vs output breakdown
- Error rate by skill/model/user
- Volume over time

## Step 4 — Prompt Versioning and A/B Testing

Track which system prompt version is live and compare performance.

```python
# Fetch prompt from Langfuse prompt registry (versioned)
prompt = langfuse.get_prompt("ldr-research-system-prompt", version=3)
system_prompt = prompt.compile(
    research_depth="detailed",
    citation_style="academic"
)

# The prompt.compile() call auto-links this generation to the prompt version
# All traces using this prompt are now tracked under version 3
```

```python
# A/B test: split traffic between prompt v3 and v4
import random

version = 4 if random.random() > 0.5 else 3
prompt = langfuse.get_prompt("ldr-research-system-prompt", version=version)

# Langfuse dashboard shows accuracy and cost per version automatically
```

## Step 5 — Eval Harness Integration

Attach LLM-as-judge scoring to close the eval loop for any skill.

```python
from langfuse import Langfuse

langfuse = Langfuse()

def eval_skill_output(trace_id: str, output: str, expected: str):
    """LLM-as-judge evaluation attached to trace."""

    judge_prompt = f"""
    Expected: {expected}
    Actual: {output}
    Score 0.0–1.0 for factual accuracy. Return only the number.
    """
    score = float(llm.complete(judge_prompt).strip())

    langfuse.score(
        trace_id=trace_id,
        name="factual-accuracy",
        value=score,
        comment=f"LLM judge eval | Expected: {expected[:50]}"
    )
    return score
```

---

## Worked example

**Input:** *"add observability to my LDR research agent — it's running in production and I have no visibility into cost or failures"* — parsed brief: `agent_name=ldr-research-engine`, `deployment=self-hosted` (production), `framework=direct-sdk` with internal `litellm` calls (so mix B+C), `user_id_source=user_id` arg on the entry function, `privacy=standard`.

## LANGFUSE INSTRUMENTATION — ldr-research-engine

### 1. DEPLOYMENT

**Self-hosted Docker** — production agent + unbounded trace volume (LDR runs are hundreds of sub-searches per session, would burn the 50k/month cloud free tier in days) + data stays local. Trade-off: requires `≥4GB` Docker memory and Clickhouse storage backend at scale (default SQLite caps near 100k traces).

```bash
# 1. Deploy Langfuse locally
docker compose up -d   # uses langfuse/langfuse image, exposes :3000

# 2. Create org + project in UI at http://localhost:3000, grab keys

# 3. Install SDK + set env
pip install langfuse
export LANGFUSE_PUBLIC_KEY="pk-lf-7c9a..."
export LANGFUSE_SECRET_KEY="sk-lf-3f8e..."
export LANGFUSE_HOST="http://localhost:3000"
export LANGFUSE_WORKER_CONCURRENCY=2   # prevent OOM under LDR's burst load
```

### 2. INSTRUMENTATION CODE

LDR is a multi-stage pipeline (search → iterate → synthesize → cite) with LiteLLM-routed model calls inside. **Use Pattern B for stage timing + Pattern C for auto-instrumented LLM calls.**

```python
# ldr_research_engine.py
import litellm
from langfuse import Langfuse
from langfuse.litellm import LangfuseLiteLLMObserver

langfuse = Langfuse()
litellm.callbacks = [LangfuseLiteLLMObserver()]   # Pattern C: every litellm.completion is auto-traced

def run_ldr_research(query: str, user_id: str, depth: str = "focused-iteration"):
    """LDR research engine — instrumented end-to-end."""
    trace = langfuse.trace(
        name="ldr-research-engine",
        user_id=user_id,
        input={"query": query, "depth": depth},
        tags=["production", "ldr-research-engine", f"depth:{depth}"]
    )

    # Span 1 — multi-engine search
    with trace.span(name="ldr-search") as search_span:
        sources = ldr_client.research(query, strategy=depth)
        search_span.update(
            output={"source_count": len(sources)},
            metadata={"engines": ["arxiv", "web", "wiki"], "strategy": depth}
        )

    # Span 2 — iterative refinement loop (n calls auto-traced by callback)
    with trace.span(name="iterative-refinement") as refine_span:
        refined = ldr_client.iterate(sources, max_loops=3)
        refine_span.update(output={"loops_run": refined.loop_count})

    # Span 3 — synthesis generation (model field IS REQUIRED for cost)
    with trace.generation(
        name="synthesis",
        model="claude-sonnet-4-6",
        input=[{"role": "user", "content": refined.context}]
    ) as gen:
        report = litellm.completion(
            model="claude-sonnet-4-6",
            messages=[{"role": "user", "content": refined.context}]
        )
        gen.update(
            output=report.choices[0].message.content,
            usage={
                "input": report.usage.prompt_tokens,
                "output": report.usage.completion_tokens
            },
            model="claude-sonnet-4-6"
        )

    trace.update(output={"report_preview": report.choices[0].message.content[:200]})
    langfuse.flush()   # CRITICAL — without this, async buffer loses traces on exit
    return report.choices[0].message.content
```

### 3. COST DASHBOARD

```python
# weekly_ldr_cost_report.py — run as scheduled job
from langfuse import Langfuse
from datetime import datetime, timedelta

langfuse = Langfuse()

since = (datetime.utcnow() - timedelta(days=7)).isoformat()
traces = langfuse.get_traces(
    tags=["ldr-research-engine"],
    from_timestamp=since,
    limit=1000
)

per_user, total = {}, 0.0
for trace in traces.data:
    cost = sum(o.calculated_total_cost for o in trace.observations if o.type == "GENERATION")
    per_user[trace.user_id] = per_user.get(trace.user_id, 0.0) + cost
    total += cost

print(f"LDR-RESEARCH-ENGINE WEEKLY COST — {since[:10]} → today")
print(f"  Total: ${total:.2f} | Traces: {len(traces.data)} | Avg: ${total/max(len(traces.data),1):.4f}")
for u, c in sorted(per_user.items(), key=lambda x: -x[1])[:5]:
    print(f"  user={u}: ${c:.2f}")
```

**Dashboard panels that populate automatically once the code above runs:**
- *Cost by tag* → filter `ldr-research-engine` → daily $ trend
- *Latency p95* per span (`ldr-search`, `iterative-refinement`, `synthesis`)
- *Top users by cost* → identifies the user driving the bill
- *Error rate by model* → catches Claude vs fallback regressions
- *Token-input vs token-output* → reveals context-bloat in refinement loop

### 4. PROMPT VERSIONING

LDR's synthesis prompt is the highest-leverage knob. Register it, then split-test depth-strategy variants.

```python
# Register v3 in Langfuse UI under name "ldr-synthesis-prompt", then:
prompt = langfuse.get_prompt("ldr-synthesis-prompt", version=3)
system_prompt = prompt.compile(
    research_depth="focused-iteration",
    citation_style="academic",
    max_sections=6
)

# Every generation that consumes `system_prompt` is now linked to v3 in the dashboard.

# A/B test v3 vs v4 (v4 changes citation_style to "inline-numeric")
import random
version = 4 if random.random() > 0.5 else 3
prompt = langfuse.get_prompt("ldr-synthesis-prompt", version=version)
system_prompt = prompt.compile(
    research_depth="focused-iteration",
    citation_style="inline-numeric" if version == 4 else "academic",
    max_sections=6
)
# Dashboard: filter by prompt-version → compare factual-accuracy mean for v3 vs v4
```

### 5. EVAL HARNESS

Score name: `factual-accuracy` (this is a research agent — task-success is "did the cited claim match the source").

```python
def eval_ldr_output(trace_id: str, report: str, gold_claims: list[str]):
    """LLM-as-judge: how many gold claims are present and correctly cited?"""
    judge = f"""
    Gold claims: {gold_claims}
    Report: {report[:4000]}
    Return a single float 0.0–1.0 = fraction of gold claims present with correct citation.
    """
    score = float(litellm.completion(
        model="claude-sonnet-4-6",
        messages=[{"role": "user", "content": judge}]
    ).choices[0].message.content.strip())

    langfuse.score(
        trace_id=trace_id,
        name="factual-accuracy",
        value=score,
        comment=f"LLM-judge over {len(gold_claims)} gold claims"
    )
    return score

# Wire after every production run by passing trace.id from run_ldr_research back.
```

### 6. QUALITY CHECK

- [x] **Explicit `model` field** — set on `trace.generation(...)` AND on `gen.update(...)` for the synthesis call. Without this, cost stays $0.
- [x] **`user_id` captured** — passed into `langfuse.trace(user_id=user_id, ...)` from the entry function arg.
- [x] **`langfuse.flush()` called** — before `return`, on every exit path. Async buffer would otherwise drop traces.
- [x] **PII masking** — N/A (`privacy=standard`); if LDR queries ever carry user PII, wrap `query` in a `redact_pii()` call before passing into `trace(input=...)`.
- [x] **Eval score attached** — `langfuse.score(name="factual-accuracy", ...)` wired via `eval_ldr_output(trace_id, ...)`.

---

## Integration Hooks

**Wire into:** ALL production skills — observability is infrastructure, not optional. Priority order: ldr-research-engine (DW.19), pipecat-voice-agent (UC.25), browser-agent (ED.24), mem0-agent-memory (AI.5).

**Feeds into:** sentinel-debugging-matrix — trace data is the input for 5-Whys analysis when failures occur | model-routing-matrix — latency/cost data informs tier A/B/C routing decisions | cost-tracker (existing) — Langfuse is the data source for agent cost entries.

```
ENTRY: - **langfuse-agent-observability** (EC.16) — Full production observability for any
         LLM agent: auto-traces LLM calls, token costs, latency per span, prompt versioning,
         A/B testing, LLM-as-judge eval harness. Self-hosted (free/unlimited) or cloud.
         Tags: #langfuse #observability #tracing #cost-tracking #prompt-versioning #eval
```

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at structural pass — wrote "here's where the instrumentation goes" instead of the code | Quality step forbids shipping outlines — emit complete code blocks with the specific `agent_name`, `user_id` source, and `tags` wired in |
| Output could have been pasted from Langfuse README | Generic `@observe()` snippet with `"my-agent"` placeholders, no agent-specific tags, no user_id wiring | Carry the actual `agent_name` into every snippet; tag with the skill ID; bind `user_id` to the agent's real arg name |
| Traces not appearing in dashboard | `langfuse.flush()` omitted; async buffer drops traces on function exit | Always call `langfuse.flush()` before top-level return. Check `LANGFUSE_HOST` env var points to correct instance |
| Token costs showing $0 for all generations | `model` field missing on `trace.generation(...)` or `gen.update(...)`; Langfuse can't price an unknown model string | Set `model="<exact-provider-string>"` explicitly on every generation; add custom models to Langfuse pricing config if not in default table |
| A/B test shows no difference | Both versions performing identically — `prompt.compile()` producing same output because the version param never reached the LLM | Log the compiled prompt text; if identical, the version routing is broken upstream of the LLM call |
| Self-hosted Langfuse OOM on high volume | Default SQLite + single worker hits limits at ~100k traces | Set `LANGFUSE_WORKER_CONCURRENCY=2`, enable Clickhouse backend, allocate ≥4GB Docker memory |
| Sensitive user data in traces | Raw PII passed into `trace(input=...)` for compliance-sensitive agent | Mask emails/phones/names with `[REDACTED]` in input dict *before* the trace call — destructive delete is the only remedy once it lands |
| Eval scores named `"quality"` for everything | Generic score name hides what's actually being measured; can't compare across agents | Name scores for the specific quality dimension: `factual-accuracy`, `task-success`, `intent-match`, `harm-avoidance` |

---

## Quality check

- **Completeness** — all six output sections present and fully written (DEPLOYMENT, INSTRUMENTATION CODE, COST DASHBOARD, PROMPT VERSIONING, EVAL HARNESS, QUALITY CHECK).
- **Input-specificity** — every code block names the actual `agent_name` from the brief, not `"my-agent"` or `"skill-name"`; tags include the agent identifier; `user_id` is bound to the agent's real argument name.
- **Explicit `model` field** — every `trace.generation(...)` and `gen.update(...)` sets `model="<provider-string>"`. Cost is $0 without it.
- **`user_id` captured** — `langfuse.trace(user_id=...)` is wired to a real source in the agent (arg, session, request ID — not omitted).
- **`langfuse.flush()` called** — present before every top-level return path in Pattern B/C examples.
- **PII masking applied when required** — for `privacy: pii-sensitive`, inputs are masked before the trace call. For `standard`, the package notes where masking would attach if privacy escalates.
- **Eval score attached with a specific name** — `langfuse.score(name=...)` is wired and named for the agent's actual quality dimension, not generic `"quality"`.

---

## Integration

**Standalone** — produces a complete instrumentation package alone. Optionally:
- Fed by: `model-routing-matrix` (tier choice influences which model strings appear in traces), `secret-vault` (provides `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY`).
- Feeds into: `sentinel-debugging-matrix` and `debugger-5whys-trace` (trace data is the 5-Whys input on failures), `cost-tracker` / `cost-gate` (Langfuse cost API is the data source for agent budget entries), `model-routing-matrix` (latency p95 and cost per model feed tier A/B/C decisions).
