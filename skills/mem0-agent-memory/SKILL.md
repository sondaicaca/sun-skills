---
name: mem0-agent-memory
description: "drop-in Mem0 package: agent loop (search+add), namespacing, retention, rollout"
---

# mem0-agent-memory

Turn an "agent that forgets" into a **complete, drop-in mem0 integration package**: install commands, the exact two-call agent loop (`search` before LLM, `add` after), a namespacing contract, retrieval policy, write policy, observability hooks, and a rollout checklist. Standalone — produces a working integration without depending on `pipecat-voice-agent` or `ldr-research-engine`, though it lists how to wire into each.

> **Tier B — claude-sonnet.** Integration engineering. Opinionated but non-financial.

**The job this skill exists to do well:** most mem0 write-ups are thin because they show a `client.add()` snippet and stop. The real failure modes are *namespacing* (cross-user contamination), *retrieval* (noise instead of signal), and *write hygiene* (memorizing every turn until the store rots). This skill is opinionated about depth — every package names the scope, the filter, the relevance floor, the write gate, and the retention policy. If the output could have been written without knowing the agent type and deployment, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to add persistent memory to an LLM agent — chat, voice, research, support, CRM — including casual phrasings ("my bot forgets me", "make it remember preferences", "reduce token costs from long history"). Also use it as the memory layer behind any conversational skill.

**Don't use it** for: vector RAG over documents (→ `ragflow-document-pipeline`), prompt-only stateless agents that genuinely don't need memory, or pure session-scratchpad needs that fit in a single context window. For voice-specific lifecycle hooks (STT/TTS boundaries, barge-in memory), see the sibling `mem0-voice-lifecycle` skill — this skill is the general agent integration; that one specializes the voice case.

---

## Workflow

**Step 1 — Lock the brief.** Collect: agent_type, scope, deployment, llm_provider, retention_policy. Anything missing → ask one batched question, then proceed. Never stall on `retention_policy` — default to indefinite for facts and 30-day TTL for transient/contextual items, and note it.

**Step 2 — Decide the architecture.** Pick scope (user / session / agent / mixed), pick cloud vs self-hosted, pick embedder. Write these as explicit decisions with the reason — the package fails if any of these is ambiguous later.

**Step 3 — Produce the install + init block.** Both cloud and self-hosted clients, with env vars named and a working config dict.

**Step 4 — Produce the agent loop.** Exactly two mem0 calls per turn: `search()` before the LLM call, `add()` after. Inject retrieved memories into the *system prompt*, not the conversation history (that's where the token win comes from).

**Step 5 — Set the memory policy.** Namespacing rules, retrieval policy (limit + relevance floor + metadata filter), write policy (what gets stored, what doesn't), retention rules.

**Step 6 — Add observability + a rollout checklist.** Session-start and session-end log blocks; staged rollout with explicit rollback.

**Step 7 — Quality check.** Run the checklist. Fix any failure before delivery — never ship a package that fails its own checklist.

---

## Craft — why each decision matters

### Namespacing (the single biggest source of bugs)

`user_id`, `session_id`, and `agent_id` are **distinct namespaces**. Mixing them is how Agent A's memories leak into Agent B's context. Rules, with reasons:

- **Always pass an explicit filter to `search()`.** An unscoped search returns memories across *every* user — at best embarrassing, at worst a privacy incident. The right call is `client.search(query=..., filters={"user_id": user_id}, limit=N)`. Never the bare two-arg form.
- **Choose one scope per call site.** A single retrieval should pull from one of `user_id` / `session_id` / `agent_id`. If you genuinely need two (e.g. user prefs + agent-level operational patterns), do two searches and merge — never one search with both ids in the filter.
- **Construct ids deterministically.** `user_id = hash(verified_phone_or_email)` for voice/support; never the display name. A typo in a display name silently splits memory across two namespaces.
- **Never reuse a `session_id` across days** unless the agent type is explicitly long-running. Sessions are short by nature — re-using them turns a session-scope store into a corrupted user store.

| Scope | When | Lifetime |
|---|---|---|
| `user_memory` | Support bots, assistants, voice agents, CRM | Indefinite (with TTL on transient facts) |
| `session_memory` | Research pipelines, multi-turn task agents | Hours to one day |
| `agent_memory` | Self-improvement, operational pattern accumulation | Indefinite, reviewed quarterly |

### Retrieval policy (limit + floor + filter)

A noisy retrieval is worse than no retrieval — irrelevant facts in the system prompt drag the model off-task.

- **Top-K is `limit=5` by default, `limit=3` for short-context use** (voice, mobile). Above 5 the marginal memory adds noise faster than signal.
- **Apply a relevance floor.** Only inject memories with similarity `score > 0.7`. Mem0 returns scores — use them. The floor is what turns "top 5" into "top 5 that are actually relevant".
- **Filter by metadata when the agent has domains.** A trading agent should never retrieve a cooking preference. Tag writes with `metadata={"domain": "..."}` and filter reads by it.
- **Inject memories in the system prompt, not the messages array.** This is *the* token-cost lever. Conversation-history injection grows linearly; memory injection is bounded by K. If both are present, you've lost the win.

### Write policy (what to store, what not to)

The default failure mode is "store every turn". After a week the store is full of noise and retrieval gets worse, not better.

- **Write after confirmed-good turns only.** If the user immediately corrected the assistant, *don't* add that turn — you'll memorize a wrong fact. A simple gate: only `add()` if the next user turn isn't a correction (heuristic: not starting with "no", "actually", "wrong", "I meant").
- **Let mem0 extract — don't pass raw transcripts.** Mem0's value is structured fact extraction. Pass the message pair and let it decide what to store. Hand-rolling "memories" defeats the deduplication layer.
- **Add `ttl_hours` for time-bound facts.** "Currently on vacation" should expire; "vegetarian" should not. Two metadata fields cover most cases: `{"ttl_hours": 72}` or `{"permanent": true}`.
- **Reject volatile data at the write site.** Never let `add()` receive OTPs, payment details, or one-time tokens — strip them first. Memory is forever; secrets are not.

### Token economics (the reason this skill earns its place)

Replacing full conversation history with a top-K memory string is where the 80–90% token-cost reduction comes from. The math:

- 50-turn conversation, ~80 tokens/turn → ~4,000 tokens of history per call.
- Top-5 memories at ~25 tokens each → ~125 tokens of context per call.
- That's a ~30× reduction in input tokens **and** the relevance goes up because the memory layer surfaces the *important* facts, not the most recent ones.

If a deployment's bill *didn't* drop after wiring mem0, the most likely cause is that conversation history is still being injected alongside — see the anti-pattern table.

### Self-hosted vs cloud

| | Cloud (mem0.ai) | Self-hosted (OpenMemory) |
|---|---|---|
| Setup | `pip install mem0ai` + API key | Qdrant + embedder + LLM config |
| Data | Egresses to mem0 | Stays on your infra |
| Embedder | Managed | FastEmbed (default) or your choice |
| First-call latency | ~150ms | ~30ms after warmup, slow on cold start (~500MB FastEmbed model download) |
| Best for | Prototypes, low-volume prod | Privacy-sensitive, high-volume, regulated |

For self-hosted, **pre-warm the embedder at container build time** — never let the first user request pay the model-download tax.

---

## Output format

Always deliver all eight sections, in this order. Never deliver an outline in place of the full package.

```
## MEM0 INTEGRATION — [agent name]

### 1. BRIEF
Agent type · Scope · Deployment · LLM provider · Retention policy

### 2. ARCHITECTURE DECISIONS
Scope chosen + why · Cloud/self-hosted + why · Embedder + why · Namespacing rule

### 3. INSTALL
pip command(s) · env vars · config dict (if self-hosted)

### 4. AGENT INTEGRATION CODE
Full working agent-turn function with search() before, add() after, system-prompt injection

### 5. MEMORY POLICY
Namespacing · Retrieval (limit, floor, metadata filters) · Write gate · Retention/TTL · Volatile-data rejection

### 6. OBSERVABILITY
Session-start log block · Session-end log block · Metrics to track

### 7. ROLLOUT CHECKLIST
Staged rollout steps · Rollback plan · Wire-in instructions for sibling skills

### 8. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"add mem0 memory to my Pipecat voice support agent — self-hosted, anthropic LLM, per-caller scope"* — agent_type: voice, scope: user_memory, deployment: self-hosted, llm_provider: anthropic, retention_policy: indefinite-with-ttl.

### 1. BRIEF
Agent type: Pipecat voice support agent · Scope: user_memory (per caller) · Deployment: self-hosted (OpenMemory + Qdrant) · LLM provider: Anthropic (claude-haiku-4-5 for extraction, caller's chosen model for response) · Retention: indefinite for facts, 30-day TTL for transient context.

### 2. ARCHITECTURE DECISIONS
- **Scope: `user_memory` keyed by `user_id = sha256(verified_caller_phone)`.** Voice support means the caller's identity is verified at session start; phone is the most reliable stable id. Display name would silently split memory across formatting variants.
- **Self-hosted (OpenMemory + Qdrant).** Support calls often touch PII — no data egress is a hard requirement. Qdrant runs in the same VPC as the voice stack.
- **Embedder: FastEmbed `BAAI/bge-small-en-v1.5`.** Free, fast on CPU, good enough for short conversational facts. Pre-downloaded at Docker build.
- **Extractor LLM: claude-haiku-4-5.** Cheap and fast for the fact-extraction step that mem0 does internally.
- **Namespacing rule:** every `search()` and `add()` call passes `user_id` from the verified call session. Unscoped calls fail closed at a wrapper level.

### 3. INSTALL

```bash
# Container image — install + pre-warm embedder so cold-start is fast
pip install "mem0ai[local]" qdrant-client
python -c "from fastembed import TextEmbedding; TextEmbedding('BAAI/bge-small-en-v1.5')"
```

```bash
# Env vars
MEM0_QDRANT_HOST=qdrant.internal
MEM0_QDRANT_PORT=6333
ANTHROPIC_API_KEY=sk-ant-...
```

```python
# memory_client.py
import os
from mem0 import Memory

MEM0_CONFIG = {
    "vector_store": {
        "provider": "qdrant",
        "config": {
            "host": os.environ["MEM0_QDRANT_HOST"],
            "port": int(os.environ["MEM0_QDRANT_PORT"]),
            "collection_name": "voice_support_memories",
        },
    },
    "llm": {
        "provider": "anthropic",
        "config": {
            "model": "claude-haiku-4-5",
            "api_key": os.environ["ANTHROPIC_API_KEY"],
        },
    },
    "embedder": {
        "provider": "fastembed",
        "config": {"model": "BAAI/bge-small-en-v1.5"},
    },
}

memory = Memory.from_config(MEM0_CONFIG)
```

### 4. AGENT INTEGRATION CODE

```python
# agent_turn.py
import hashlib
import re
from memory_client import memory

CORRECTION_PREFIX = re.compile(r"^\s*(no|actually|wrong|i meant|that's wrong)", re.I)
RELEVANCE_FLOOR = 0.7
TOP_K = 5

def caller_user_id(verified_phone: str) -> str:
    """Deterministic id — never the display name."""
    return "caller_" + hashlib.sha256(verified_phone.encode()).hexdigest()[:16]

def retrieve_memories(user_id: str, query: str) -> str:
    """search() before LLM call. Returns a system-prompt fragment."""
    results = memory.search(
        query=query,
        filters={"user_id": user_id, "domain": "support"},
        limit=TOP_K,
    )
    facts = [
        r["memory"] for r in results
        if r.get("score", 0) >= RELEVANCE_FLOOR
    ]
    if not facts:
        return ""
    return "WHAT I KNOW ABOUT THIS CALLER:\n" + "\n".join(f"- {f}" for f in facts)

def store_memories(user_id: str, user_message: str, assistant_response: str,
                   next_user_message: str | None) -> None:
    """add() after LLM call — gated on confirmed-good turn."""
    if next_user_message and CORRECTION_PREFIX.match(next_user_message):
        return  # caller corrected us — don't memorize the wrong fact
    if contains_volatile_data(user_message):
        return  # OTPs, card numbers, etc. never enter memory
    memory.add(
        messages=[
            {"role": "user", "content": user_message},
            {"role": "assistant", "content": assistant_response},
        ],
        user_id=user_id,
        metadata={"domain": "support"},
    )

def agent_turn(verified_phone: str, user_message: str, llm,
               next_user_message: str | None = None) -> str:
    user_id = caller_user_id(verified_phone)

    # 1. Retrieve before LLM call
    memory_context = retrieve_memories(user_id, user_message)

    # 2. Inject into system prompt (NOT messages history — that's where token cost lives)
    system_prompt = (
        "You are a calm, concise voice support agent.\n"
        f"{memory_context}\n"
        "Use this context to personalize. Do not read it back verbatim."
    )

    response = llm.complete(system_prompt=system_prompt, user_message=user_message)

    # 3. Store after LLM call, gated
    store_memories(user_id, user_message, response, next_user_message)

    return response

VOLATILE_PATTERNS = [
    re.compile(r"\b\d{4}[ -]?\d{4}[ -]?\d{4}[ -]?\d{4}\b"),  # card-like
    re.compile(r"\b\d{6}\b"),                                 # OTP-like
    re.compile(r"\b(cvv|cvc)\b", re.I),
]

def contains_volatile_data(text: str) -> bool:
    return any(p.search(text) for p in VOLATILE_PATTERNS)
```

### 5. MEMORY POLICY

- **Namespacing:** every `search()` and `add()` passes `user_id = caller_user_id(verified_phone)`. A wrapper rejects calls without it (`KeyError` at boot, not at runtime).
- **Retrieval:** `limit=5`, relevance floor `0.7`, metadata filter `{"domain": "support"}`. Voice context length is tight — `limit=3` if response latency budget falls below 800ms.
- **Write gate:** only on turns where the *next* user turn doesn't match the correction regex. Volatile-data regex blocks card/OTP/CVV patterns at the write site.
- **Retention:**
  - Default: indefinite for facts mem0 extracts as preferences / stable attributes.
  - TTL 30 days on contextual writes — pass `metadata={"ttl_days": 30}` for "currently on vacation"-style facts.
  - Quarterly review: dump top-100 most-retrieved memories per high-volume caller; flag stale.
- **Volatile data:** card numbers, OTPs, CVV mentions never enter memory — regex-rejected before `add()`. PII like address is allowed under the support domain.

### 6. OBSERVABILITY

Emit two log blocks per call:

```
[MEM0] Session start — user: caller_3f9a8b2c1d4e5f6a
  Retrieved: 4/5 memories (1 below 0.7 floor) | Tokens injected: 142
  Top memory (score 0.91): "Prefers SMS confirmations over email"

[MEM0] Session end — stored 2 new memories | Total for user: 17
  Skipped writes: 1 (volatile data regex match)
```

Metrics to track in Prometheus / Datadog:

- `mem0_search_latency_ms` (p50/p95/p99)
- `mem0_retrieval_hits_total` and `mem0_retrieval_below_floor_total` — ratio reveals if floor needs tuning
- `mem0_writes_total` and `mem0_writes_skipped_total{reason=...}` — should not be zero (zero means the gate is bypassed)
- `mem0_memories_per_user_p95` — runaway growth signal; if >500/user, review write gate

### 7. ROLLOUT CHECKLIST

- [ ] Stage 1: shadow mode — call `search()`/`add()` but don't inject; log what *would* have been retrieved.
- [ ] Stage 2: 10% of callers — inject memory, full logging, compare CSAT vs control.
- [ ] Stage 3: 100% rollout — keep shadow log for one week.
- [ ] Rollback: feature-flag `MEM0_INJECT_ENABLED`; flipping it off reverts to history-only behavior in one deploy.
- [ ] Wire-in: pass `memory_context` into `pipecat-voice-agent` UC.25 right after STT output — replace any existing "full conversation history" injection. Voice-specific STT/TTS boundary handling lives in `mem0-voice-lifecycle`.
- [ ] Wire-in for sibling skills: `ldr-research-engine` uses `scope=session_memory` keyed by `research_session_id`; `tech-lead-orchestrator` uses `scope=agent_memory` for operational patterns. Each gets its own collection name to keep stores cleanly separated.

### 8. QUALITY CHECK
- Scope chosen and named explicitly ✅
- Every `search()` and `add()` passes a filter — no bare unscoped calls ✅
- Relevance floor present (`score > 0.7`) ✅
- Memories injected into system prompt, NOT messages history ✅
- Write gate present (correction regex + volatile-data regex) ✅
- Retention policy stated (indefinite vs TTL) ✅
- Self-hosted: embedder pre-warmed at build time ✅
- Observability: session-start and session-end log blocks shown ✅
- Rollout: shadow → 10% → 100% with a feature-flag rollback ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at architecture decisions | Step 7 forbids shipping an outline — produce all 8 sections fully written, including runnable code |
| Cross-user memory contamination | `search()` called without a filter | Wrapper-level: refuse to call `search()` without `user_id`/`session_id`/`agent_id`. Fail closed. |
| Token cost went *up* after wiring mem0 | Conversation history still injected alongside memory context | Replace history injection with memory context — mem0 substitutes for history, doesn't augment it |
| Retrieval returns noise | `limit` too high, no relevance floor, no metadata filter | `limit=5` (or 3 for voice), `score > 0.7` floor, `{"domain": "..."}` filter |
| Store fills with wrong facts | `add()` runs on every turn including corrections | Write gate: skip `add()` when next user turn matches correction regex |
| OTPs / card numbers end up in memory | No volatile-data filter at write site | Regex-reject card-like, OTP-like, and CVV-mention patterns before `add()` |
| Self-hosted first request takes 30s | FastEmbed downloading the embedding model on first call | Pre-warm at Docker build: `python -c "from fastembed import TextEmbedding; TextEmbedding('BAAI/bge-small-en-v1.5')"` |
| "Currently on vacation" sticks for a year | All writes treated as permanent | Use `metadata={"ttl_days": N}` for transient facts; quarterly review for everything else |
| Display-name-keyed memory splits per typo | `user_id = display_name` | Deterministic id from a verified stable attribute: `sha256(verified_phone)` or `sha256(verified_email)` |
| Mixing two ids in one filter "to be safe" | Misunderstanding scopes as additive | Do two searches and merge — never one search with both `user_id` and `agent_id` in the filter |

---

## Quality check

- All 8 sections delivered, every section fully written (not an outline)
- Scope, deployment, embedder, and namespacing rule named explicitly in *ARCHITECTURE DECISIONS*
- Agent loop code shows `search()` before LLM call and `add()` after — never the other way around
- Memory context is injected into the **system prompt**, not the messages history
- Every `search()` and `add()` example carries an explicit filter / id — no unscoped calls in the package
- Retrieval policy states `limit`, relevance floor, and metadata filter
- Write policy includes a correction gate and a volatile-data gate
- Retention policy distinguishes indefinite facts from TTL'd transient facts
- Rollout plan has a feature-flag rollback path

---

## Integration

**Standalone** — produces a complete mem0 integration package alone. Optionally:
- Fed by: agent-design skills that produce the loop this layer plugs into.
- Feeds into: `pipecat-voice-agent` (UC.25) — replace any history injection with this skill's `memory_context` string at STT output. For voice STT/TTS/barge-in boundary specifics, hand off to sibling `mem0-voice-lifecycle`. Also feeds `ldr-research-engine` (DW.19) with `session_memory` scope, and `tech-lead-orchestrator` (EE.17) with `agent_memory` scope.
- Sibling: `mem0-voice-lifecycle` — voice-specific lifecycle hooks. This skill is the general integration; that one is the voice specialization. Both legitimately stand.
