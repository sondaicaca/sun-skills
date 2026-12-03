---
name: mem0-voice-lifecycle
description: "voice-agent memory: pipeline-boundary injector, capture path, TTL lifecycle"
---

# mem0-voice-lifecycle

Turn a voice agent stack (Pipecat, Bolna, LiveKit Agents, Vapi, or custom) into a **production-ready memory-enabled voice agent**: a context-injection processor wired at the right pipeline boundary, a capture path that only writes confirmed turns, a lifecycle policy with TTL and pruning, and an operations runbook for keeping memory clean as call volume scales. Standalone — pairs with `mem0-agent-memory` (which sets up the core Mem0 client) but produces a complete voice-specific package on its own.

> **Tier B — claude-sonnet.** Integration code + policy reasoning. No financial or security decision-making.

**The job this skill exists to do well:** most "add memory to a voice agent" tutorials produce a thin demo that searches Mem0 on every utterance and writes back every transcript line. That stack falls over in production for three reasons: it injects memory at the wrong pipeline boundary (so the LLM either gets it too late, or gets it before STT has finalised), it captures *every* turn including ASR errors and aborted utterances (so memory fills with garbage within a week), and it has no lifecycle policy (so a phone number that called once two years ago still pulls 40 memories on its next call). This skill is opinionated about *where* memory is read, *when* it is written, and *how long* it lives. If the output could have been written without knowing the user's specific voice stack and call purpose, it failed.

---

## When to use / when not to

**Use it** whenever the user is wiring Mem0 into a real-time voice agent (Pipecat, Bolna, LiveKit Agents, Vapi, custom WebRTC), asking about memory expiry / TTL / pruning, debugging a voice agent that "forgets between calls" or "remembers too much junk", or needs a lifecycle policy for an existing voice-Mem0 integration.

**Don't use it** for: initial Mem0 client setup or text-only chatbots (→ `mem0-agent-memory`), choosing between memory vendors (→ `vector-db-selection`), building the voice pipeline itself from scratch (→ `pipecat-pipeline-setup` / `bolna-agent-build`), or non-Mem0 RAG (→ `rag-pipeline`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: `voice_stack`, `agent_purpose`, `user_id_source`, `memory_scopes`, `retention_policy`. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `user_id_source` — default to `phone_e164` (the most stable cross-call key) and note it; never stall on `retention_policy` — default to `mixed` and split it explicitly in the policy section.

**Step 2 — Place the boundary.** Before writing code, decide *where* in the pipeline memory is injected and captured. The two boundaries are non-negotiable: inject **after STT finalises**, **before context aggregation reaches the LLM**; capture **only on turn-close after a clean assistant response** (no error frames, no interruptions, no half-utterances). See *Pipeline placement* below.

**Step 3 — Write the injector.** Produce the actual processor / middleware code for the user's stack. Inject filtered, scoped memories — never the raw dump.

**Step 4 — Write the capture path.** Produce the post-turn capture code with the confirmation gate. Use metadata to scope by `domain` and `retention_class`.

**Step 5 — Define the lifecycle policy.** Spell out TTLs per scope, pruning cadence, dedupe / correction handling, and export. This is what keeps memory healthy at month 6, not week 1.

**Step 6 — Write the operations runbook.** How to audit, debug, recover. Specific commands the on-call engineer will actually run.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix before delivery — never ship a package that fails its own checklist.

---

## Voice-memory craft

### Pipeline placement (the boundary rule)

Memory in a voice pipeline lives at exactly two boundaries. Mixing them up is the single most common cause of "the agent feels random":

| Boundary | What happens | Why here |
|---|---|---|
| **Inject** | After STT emits `is_final`, before context aggregator merges user turn | Earlier and the transcript is partial / wrong; later and the LLM has already been called. The final transcript is the cleanest possible query string |
| **Capture** | After the full assistant response finishes streaming AND the turn closes without an error frame or interruption | Capturing mid-turn writes partial utterances. Capturing on every transcript line writes ASR errors. The turn-close is the only moment the conversation has a confirmed exchange |

A common wrong placement is injecting at `transport.input()` — that runs on raw audio frames and the search query becomes empty. Another is capturing inside the LLM service callback — that fires before the user has even heard the response, so an interrupted answer gets stored as if it landed.

### What to inject (and what not to)

The naive pattern is `mem0.search(text, limit=10)` and stuff every hit into the system prompt. This dilutes the LLM into hedging. Rules:

- **Cap at 4–6 results.** Beyond 6, relevance flattens and the LLM starts averaging instead of acting.
- **Filter by scope, not just user.** Pass `metadata` filters that match the *current* conversational mode (`{"scope": "preferences"}` for chitchat, `{"scope": "account"}` for billing). Mixing scopes makes the agent volunteer irrelevant facts.
- **Prepend, don't replace.** Memories go *into the existing system prompt*, not *as a separate frame the LLM may ignore*. The system message is the only frame guaranteed to be in context.
- **Format as bullets, not prose.** Bullets parse cleanly; prose introduces ambiguity about what is instruction vs. memory.

### What to capture (the confirmation gate)

Most voice agents store too much. The capture gate has four conditions — **all must pass**:

1. **Turn closed cleanly.** No `ErrorFrame`, no `InterruptionFrame`, no STT re-segmentation in the last 500ms.
2. **Assistant produced output.** Empty response → nothing happened → nothing to remember.
3. **Not a clarification ping-pong.** If the last 3 user turns were all `["what?", "sorry?", "say again?"]`, the user is fighting the audio, not making memories.
4. **Above a length floor.** Skip turns under ~20 characters on the user side — "yes", "ok", "right" are not memories.

If all four pass, call `add()` with the *pair* (user + assistant), not just the user side. Mem0's auto-dedupe handles repeated facts; you do not need to manually check before writing.

### Retention classes (mixed is almost always right)

A single TTL on the whole memory store is a trap. Either chitchat lives forever (drowning the account facts) or account facts expire (the agent forgets the customer's plan). The fix is a `retention_class` tag on every write:

| Class | TTL | Use for |
|---|---|---|
| `session` | 24h | small talk, mood, current-call context, weather chat |
| `rolling_30d` | 30 days | recent issues, last call summary, recent intent |
| `permanent` | none | account facts, stable preferences, named entities (employer, account ID, plan) |

Decide the class at *write* time — not at read time. Trying to retroactively classify is what produces a memory store nobody trusts.

### User-ID stability

A voice agent's `user_id` must survive a hung-up redial. Pick the most stable identifier the caller is likely to keep:

- **phone_e164** — best default; survives device changes
- **account_id** — best if the caller authenticates (IVR PIN, voiceprint) — link `phone_e164 → account_id` on first auth
- **session_uuid** — wrong default; loses memory between calls

If the user authenticates mid-call, *migrate* the in-call memories from `phone_e164` to `account_id` with a single update pass — don't fork the identity.

### Pruning cadence

Even with TTLs, run a monthly pruning pass:

- delete `session` memories older than TTL (Mem0 should do this; verify)
- collapse contradictory `permanent` memories (keep the most recent)
- export anything you're about to delete in case of regret
- log counts: `before / after / deleted by class` — drift > 20% month-over-month signals a capture-gate bug

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full package.

```
## VOICE-MEMORY PACKAGE — [agent name / purpose]

### 1. BRIEF
voice_stack · agent_purpose · user_id_source · memory_scopes · retention_policy

### 2. ARCHITECTURE
ASCII pipeline showing exact inject and capture boundaries

### 3. INJECTOR CODE
Stack-specific processor/middleware that retrieves filtered memories at the inject boundary

### 4. CAPTURE CODE
Stack-specific post-turn hook that applies the 4-condition confirmation gate

### 5. LIFECYCLE POLICY
Retention classes, TTLs, dedupe rules, user-ID stability, ID migration on auth

### 6. OPERATIONS RUNBOOK
Audit, debug, prune, export — exact commands

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"wire mem0 into my pipecat voice agent for inbound sales triage — phone-keyed memory, auto-expire small talk after 24h, keep account facts forever"* — voice_stack: pipecat, agent_purpose: inbound sales triage, user_id_source: phone_e164, memory_scopes: [preferences, prior_calls, account_context], retention_policy: mixed.

### 1. BRIEF
voice_stack: **pipecat** · agent_purpose: **inbound sales triage** · user_id_source: **phone_e164** (migrate to `account_id` once caller is identified) · memory_scopes: **preferences, prior_calls, account_context** · retention_policy: **mixed — session (24h) for small talk, rolling_30d for prior_calls summaries, permanent for account facts**

### 2. ARCHITECTURE

```
caller ──► transport.input() ──► STT ──► [INJECT HERE: Mem0ContextInjector]
                                                │
                                                ▼
                                        context_aggregator.user()
                                                │
                                                ▼
                                              LLM ──► TTS ──► transport.output()
                                                                       │
                                                                       ▼
                                                    context_aggregator.assistant()
                                                                       │
                                                                       ▼
                                                    [CAPTURE HERE: Mem0TurnCapture]
```

INJECT runs after `is_final=True` from STT and before the user turn is aggregated.
CAPTURE runs on `EndOfTurn` and only fires if the four confirmation conditions pass.

### 3. INJECTOR CODE

```python
# Mem0ContextInjector — runs once per finalised user turn.
# Injects up to 5 scoped memories as a SystemFrame BEFORE context aggregation.

from pipecat.processors.frame_processor import FrameProcessor, FrameDirection
from pipecat.frames.frames import TranscriptionFrame, SystemFrame
from mem0 import MemoryClient

class Mem0ContextInjector(FrameProcessor):
    SCOPES = ["preferences", "prior_calls", "account_context"]

    def __init__(self, user_id: str, mem0_client: MemoryClient, scope: str = "all"):
        super().__init__()
        self.user_id = user_id          # e.g. phone_e164 "+14155551234"
        self.mem0 = mem0_client
        self.scope = scope              # routed by IVR state machine; "all" early in call

    async def process_frame(self, frame, direction: FrameDirection):
        await super().process_frame(frame, direction)

        # Only act on a FINALISED user transcript heading downstream
        if (direction == FrameDirection.DOWNSTREAM
                and isinstance(frame, TranscriptionFrame)
                and frame.is_final
                and len(frame.text.strip()) >= 4):

            filters = {"user_id": self.user_id}
            if self.scope in self.SCOPES:
                filters["scope"] = self.scope

            try:
                hits = self.mem0.search(query=frame.text, filters=filters, limit=5)
            except Exception:
                hits = []  # never block a turn on a memory backend hiccup

            if hits:
                bullets = "\n".join(f"- {h['memory']}" for h in hits)
                await self.push_frame(
                    SystemFrame(f"Known about this caller:\n{bullets}"),
                    FrameDirection.DOWNSTREAM,
                )

        # Forward the original frame unchanged
        await self.push_frame(frame, direction)
```

Pipeline wiring:

```python
mem0 = MemoryClient(api_key=os.environ["MEM0_API_KEY"])
caller_phone = call_context.from_number   # E.164

pipeline = Pipeline([
    transport.input(),
    stt,
    Mem0ContextInjector(user_id=caller_phone, mem0_client=mem0, scope="all"),
    context_aggregator.user(),
    llm,
    tts,
    transport.output(),
    context_aggregator.assistant(),
    Mem0TurnCapture(user_id=caller_phone, mem0_client=mem0),
])
```

### 4. CAPTURE CODE

```python
# Mem0TurnCapture — runs at end of turn. Applies the 4-condition confirmation gate.

from pipecat.processors.frame_processor import FrameProcessor, FrameDirection
from pipecat.frames.frames import (
    EndOfTurnFrame, ErrorFrame, InterruptionFrame,
    LLMFullResponseEndFrame, TranscriptionFrame,
)
from collections import deque
import time

class Mem0TurnCapture(FrameProcessor):
    MIN_USER_LEN = 20
    CLARIFICATIONS = {"what?", "sorry?", "say again?", "huh?", "what was that?"}

    def __init__(self, user_id: str, mem0_client: MemoryClient):
        super().__init__()
        self.user_id = user_id
        self.mem0 = mem0_client
        self.last_user_text = ""
        self.last_assistant_text = ""
        self.recent_user_turns = deque(maxlen=3)
        self.error_in_turn = False
        self.last_event_ts = 0.0

    async def process_frame(self, frame, direction: FrameDirection):
        await super().process_frame(frame, direction)

        if isinstance(frame, TranscriptionFrame) and frame.is_final:
            self.last_user_text = frame.text.strip()
            self.recent_user_turns.append(self.last_user_text.lower())
        elif isinstance(frame, LLMFullResponseEndFrame):
            self.last_assistant_text = getattr(frame, "text", "").strip()
        elif isinstance(frame, (ErrorFrame, InterruptionFrame)):
            self.error_in_turn = True
            self.last_event_ts = time.time()
        elif isinstance(frame, EndOfTurnFrame):
            await self._maybe_capture()
            self.error_in_turn = False

        await self.push_frame(frame, direction)

    async def _maybe_capture(self):
        # Gate 1 — turn closed cleanly (no error/interruption in last 500ms)
        if self.error_in_turn and (time.time() - self.last_event_ts) < 0.5:
            return
        # Gate 2 — assistant actually produced output
        if not self.last_assistant_text:
            return
        # Gate 3 — not a clarification ping-pong
        if all(t in self.CLARIFICATIONS for t in self.recent_user_turns) \
                and len(self.recent_user_turns) == 3:
            return
        # Gate 4 — user side above length floor
        if len(self.last_user_text) < self.MIN_USER_LEN:
            return

        retention_class, scope = classify_turn(self.last_user_text, self.last_assistant_text)

        try:
            self.mem0.add(
                messages=[
                    {"role": "user", "content": self.last_user_text},
                    {"role": "assistant", "content": self.last_assistant_text},
                ],
                user_id=self.user_id,
                metadata={
                    "scope": scope,                       # preferences | prior_calls | account_context
                    "retention_class": retention_class,   # session | rolling_30d | permanent
                    "ttl_hours": {"session": 24, "rolling_30d": 720, "permanent": None}[retention_class],
                    "captured_at": int(time.time()),
                },
            )
        except Exception:
            pass  # never break the call on a memory write failure

def classify_turn(user_text: str, assistant_text: str) -> tuple[str, str]:
    """Cheap classifier: account fact > recent issue > small talk. Replace with LLM
    classifier once volume justifies the cost."""
    t = (user_text + " " + assistant_text).lower()
    if any(k in t for k in ("account", "plan", "subscription", "billing id", "employer", "company")):
        return "permanent", "account_context"
    if any(k in t for k in ("last time", "earlier", "yesterday", "previous call", "issue", "ticket")):
        return "rolling_30d", "prior_calls"
    return "session", "preferences"
```

ID migration on caller auth (run once when IVR PIN or voiceprint confirms identity):

```python
def migrate_caller_to_account(phone_e164: str, account_id: str, mem0: MemoryClient):
    """When caller authenticates, fold phone-keyed memories into account-keyed memories."""
    phone_mems = mem0.get_all(filters={"user_id": phone_e164})
    for m in phone_mems:
        mem0.add(
            messages=[{"role": "system", "content": m["memory"]}],
            user_id=account_id,
            metadata={**m.get("metadata", {}), "migrated_from": phone_e164},
        )
    # Keep the phone-keyed copies for 24h in case of mis-auth, then prune in nightly job.
```

### 5. LIFECYCLE POLICY

| Retention class | TTL | Used for | Source signal |
|---|---|---|---|
| `session` | 24h | small talk, mood, current-call context | classify_turn fallback |
| `rolling_30d` | 30 days (720h) | last-call summary, recent issues, intent | keywords: last time, previous, issue, ticket |
| `permanent` | none | account facts, plan, employer, stable preferences | keywords: account, plan, billing, company |

Dedupe — rely on Mem0's `add()` auto-dedupe; do **not** pre-search before write. For an explicit user correction ("actually I prefer dark mode, not light mode"), the assistant tool-calls `correct_memory(old_id)` which does `delete(old_id) → add(new_pair)` atomically.

User-ID stability — keyed on `phone_e164` by default. On authenticated turn, migrate to `account_id` with `migrate_caller_to_account`. Keep phone copies 24h then prune.

Pruning — nightly cron at 04:00 UTC:
1. delete `session` memories older than 24h (verify Mem0 TTL fired)
2. delete `migrated_from` memories older than 24h
3. for any `permanent` memory pair where a newer permanent contradicts an older one (same `scope`, same subject), keep the newer; export the older to S3 first
4. log `before / after / deleted_by_class` to your metrics sink

### 6. OPERATIONS RUNBOOK

```python
# Audit what a specific caller has stored
mem = MemoryClient(api_key=os.environ["MEM0_API_KEY"])
caller = "+14155551234"
all_mems = mem.get_all(filters={"user_id": caller})
for m in all_mems:
    print(m["id"], m["metadata"].get("retention_class"), m["memory"][:100])

# Debug "agent volunteered something irrelevant"
# 1. find the last call's transcript timestamp
# 2. list memories captured around that time
recent = mem.get_all(filters={"user_id": caller, "captured_at": {"$gt": call_start_ts}})

# Manual prune for a single user (e.g. data-subject deletion request)
for m in all_mems:
    mem.delete(memory_id=m["id"])

# Export before delete (always)
backup = mem.export(filters={"user_id": caller})
with open(f"mem0_backup_{caller}.json", "w") as f:
    json.dump(backup, f)

# Drift check (monthly): are we capturing more than we're expiring?
counts_by_class = {}
for m in mem.get_all(filters={}):
    rc = m["metadata"].get("retention_class", "unknown")
    counts_by_class[rc] = counts_by_class.get(rc, 0) + 1
# session count should stay roughly flat call-volume-adjusted
# permanent count should grow slowly; > 20% month-over-month signals capture-gate bug
```

Alert thresholds: `session count > 5x daily call volume` → capture gate is leaky · `search latency p95 > 400ms` → over-broad filters or too-large user history · `add() error rate > 1%` → Mem0 outage, fall back to in-memory dict for the call.

### 7. QUALITY CHECK
- Memory injected after STT `is_final`, before context aggregator ✅
- Inject capped at 5 results and scope-filtered ✅
- Capture runs only on EndOfTurn after all 4 gate conditions pass ✅
- Both user and assistant turns stored as a pair, not user-only ✅
- Retention class assigned at write time, not read time ✅
- TTLs: session 24h, rolling 30d, permanent none — written into metadata ✅
- `user_id` defaults to `phone_e164`; migration path to `account_id` defined ✅
- Mem0 / network failures never break the call (try/except + forward frame) ✅
- Operations runbook has audit, debug, prune, export, and drift check ✅
- No raw `mem0.search(text, limit=10)` dump pattern anywhere ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the architecture diagram | Step 7 forbids shipping an outline — produce all seven sections fully written, including runnable code |
| Output could have been written without the specific voice stack | Generic "add Mem0 to your agent" prose | Code must name the actual `voice_stack` classes — `FrameProcessor` for Pipecat, the equivalent middleware for Bolna, etc. |
| Agent forgets between calls | `user_id` keyed on `session_uuid` instead of `phone_e164` | Default to `phone_e164`; migrate to `account_id` only after auth |
| Memory store fills with junk in a week | Capturing every transcript line, including ASR errors and "yes"/"ok" | The 4-condition confirmation gate at end-of-turn — no exceptions |
| Agent volunteers irrelevant facts mid-call | Inject pulls all scopes, no `metadata` filter | Filter by `scope` matching current IVR state; cap at 4–6 results |
| Memory injected but LLM ignores it | Injected as a separate frame instead of into the system prompt | Push as `SystemFrame` so it lands in the system message, not as a side note |
| Account facts age out, small talk lives forever | Single TTL applied to everything | Three retention classes assigned at write time — session / rolling_30d / permanent |
| Call hangs when Mem0 has a hiccup | `search()` / `add()` not wrapped in try/except | Wrap every Mem0 call; on failure, forward the frame and continue the call |
| User corrects something but agent keeps using old fact | No correction path | Tool-call `correct_memory(old_id)` that does `delete → add` atomically |
| Caller authenticates but memories stay phone-keyed | No migration step on auth | Run `migrate_caller_to_account` on the auth-success event |
| Search latency spikes after 6 months | User history grew unbounded | Monthly prune + drift check; `permanent` growing > 20%/month is a capture-gate bug |

---

## Quality check

- All seven sections present and fully written (no "code would go here") ✅
- Inject boundary is after STT `is_final` and before context aggregator ✅
- Capture boundary is on `EndOfTurn` with the four-condition gate explicit in code ✅
- Code is specific to the named `voice_stack` (not pseudocode, not generic) ✅
- Retention policy splits into the three named classes with TTLs in metadata ✅
- `user_id` strategy + ID migration on auth are both shown ✅
- Mem0 backend failures are non-fatal to the call (try/except on every call) ✅
- Operations runbook has audit, debug, prune, export, and drift commands ✅
- Anti-patterns table reflects voice-specific failure modes, not generic memory advice ✅

---

## Integration

**Standalone** — produces a complete package alone. Optionally:
- Paired with `mem0-agent-memory` for initial Mem0 client/project setup (text-only chatbot memory); this skill is the voice-specific layer on top.
- Feeds into `pipecat-pipeline-setup` / `bolna-agent-build` — drop the injector + capture processors into their pipeline definitions.
- Operations runbook feeds `health-monitor` (drift alerts) and `cost-tracker` (Mem0 read/write spend).
- Correction path feeds `tool-router` — `correct_memory` is exposed as an assistant tool.

## Sovereignty / local fallback (runtime-adapter-mandate)

**Self-hostable end-to-end**: mem0 has an **open-source local mode** (local vector store + SQLite) and
the voice layer can **run locally** with offline STT (whisper.cpp) + local TTS — no paid cloud or API
key required for the sovereign path. Cloud memory/voice services are **swappable adapters** behind the
lifecycle contract; when unavailable the skill **falls back** to the local self-hosted stack (degraded
latency/quality, same contract), so the memory + voice lifecycle works **fully offline**. Runtime-agnostic.
