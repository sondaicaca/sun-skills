---
name: spike-feasibility-chain
description: "Decomposes an unknown into a question table, researches approaches, delivers a validated/invalidated verdict."
---

# spike-feasibility-chain

Turn a risky-feeling idea into a **complete feasibility package**: a decomposed question table, per-approach research notes, throwaway prototype directories, and a written VALIDATED / PARTIAL / INVALIDATED verdict with concrete evidence and a recommendation the next phase can act on. The deliverable a developer keeps is the verdict bundle — the prototype code is disposable scaffolding for the verdict, not the product.

> **Tier B — claude-sonnet.** Engineering judgment + structured experiment design. No financial or security reasoning.

**The job this skill exists to do well:** most feasibility output is thin because it confirms a happy path, declares "it works", and skips the constraints that turn into bugs three weeks later. This skill is opinionated about *depth* — every spike states an observable Given/When/Then before any code runs, every verdict carries reproducible evidence + what broke + a constraint list, and comparison spikes ship a head-to-head table the reader can decide from. If the package could have been written without running the spike, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to de-risk an idea before committing build time — including casual phrasings ("can we even do this", "throw something together to see", "compare X vs Y", "before we burn a sprint on this"). Also use it when a plan stalls because a load-bearing assumption is unverified.

**Don't use it** for:
- An idea the answer is knowable from docs or reading code → `api-first-decision-protocol` (research only).
- An idea already validated by previous spike or prod usage → `writing-plans` (skip to building).
- A production build → `spec-driven-dev` + `writing-plans`. Spikes are throwaway; their code never ships.

---

## Workflow

**Step 1 — Lock the brief.** Collect: idea, known unknowns, candidate approaches, time budget, observable acceptance signal. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing `acceptance_signal` — default to the most concrete observable in the idea ("token arrives in browser <100ms") and note it.

**Step 2 — Decompose into 2–5 questions.** Lay out the question table (see *Spike craft*). Order highest-risk first. Show the table; confirm or adjust with one batched message before any prototype work.

**Step 3 — Research each approach.** 15 minutes per spike: surface 2–3 candidate libraries, check maintenance/version/known issues, pick one with rationale. If 2+ candidates are credibly close, fork into a comparison spike (suffix `a` / `b`).

**Step 4 — Build the prototypes.** One directory per spike under `spikes/NNN-slug/`. Hardcode everything. Highest-risk spike runs first; if it fails, abort the rest. Run comparison spikes in parallel. Test the acceptance signal *and* at least two edge cases — one happy-path run is not a verdict.

**Step 5 — Write per-spike verdicts.** Each spike's `README.md` closes with the verdict block: what worked (with reproducible evidence), what didn't (with specifics), surprises, recommendation. For comparison spikes, add the head-to-head table.

**Step 6 — Write the handoff.** State the next move based on the verdicts: VALIDATED → hand to plan; PARTIAL → hand to plan with constraints; INVALIDATED → propose 2–4 alternate spike candidates. Mark all spike code as throwaway.

**Step 7 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a feasibility package that hasn't audited its own loops.

---

## Spike craft

### Decomposition — what makes a spike a spike

A good spike is **one observable answer to one risky question**. The shape that works:

- **One question per spike.** "Can we do A and B?" is two spikes. Two questions in one spike means one of them gets cargo-cult tested and the other goes ambiguous.
- **Observable acceptance signal.** "It works" is not observable. "A token arrives in the browser console within 100ms of the model emitting it" is. The signal is what makes the verdict reproducible.
- **Independent.** If spike 002 can only be tested after 001 succeeds, that is a dependency, not two spikes — make it one spike testing the joint risk, or sequence them explicitly.
- **Highest-risk first.** If the load-bearing unknown fails, every lower-risk spike was waste. Order ruthlessly.

### The question table (Given/When/Then)

The table is the contract between the user and the spike. Show it before building.

| # | Spike | Given / When / Then | Risk |
|---|-------|---------------------|------|
| 001 | `websocket-token-stream` | **Given** a WS connection from browser to FastAPI, **when** an Anthropic stream emits tokens, **then** each token appears in the browser console with timestamp_recv − timestamp_send < 100ms | High |
| 002a | `pdf-parse-pdfjs` | **Given** a 100-page PDF with tables, **when** parsed with pdfjs-dist, **then** structured text + table rows are extractable as JSON | Medium |
| 002b | `pdf-parse-camelot` | **Given** the same 100-page PDF, **when** parsed with camelot-py, **then** structured text + table rows are extractable as JSON | Medium |

Rules:
- Comparison spikes share a number, suffix `a`/`b`/`c`.
- Each row's "Then" clause is the **acceptance signal** for that spike — the verdict will quote it back.
- Risk column drives execution order, not table order.

### Research before building — the 15-minute rule

15 minutes of research prevents 2 hours of rebuild on the wrong library. For each spike, before any code:

1. Surface 2–3 candidate libraries. Don't grab the first hit.
2. Check: last release date, open critical issues, license, install footprint, async support if relevant.
3. Pick one and write the one-line rationale into the spike README. If two are credibly close, fork into a/b.
4. Skip research only for pure logic with no external dependency.

### Build bias — interactive over abstract

Prefer the form the user can poke at:

1. Runnable CLI with observable output (`python spike.py` prints the answer).
2. Minimal HTML page demonstrating the behavior in a browser.
3. Small web server with one endpoint.
4. Unit test with recognizable assertions — last resort, only for pure logic.

**Hardcode everything.** Configs, tokens, paths, sample files. No env files, no Docker, no build tools. Anything that takes more than `pip install` to run is over-built for a spike.

### Depth — what separates a verdict from a guess

One happy-path run is not a verdict. Before declaring VALIDATED, the spike must test:
- The acceptance signal (the "Then" clause).
- At least one **edge case** ("what if the input is 10x bigger / empty / malformed").
- At least one **failure mode** ("what if the network drops mid-stream").

A spike that only tested the happy path is a PARTIAL at best, regardless of how confident the result feels.

### The verdict — three states, no middle freelancing

| Verdict | Means | Output requirement |
|---|---|---|
| **VALIDATED** | The "Then" clause is reproducibly true. | Concrete evidence (numbers, logs, screenshots). Recommend next step. |
| **PARTIAL** | It works under constraints X, Y, Z. | **Enumerate every constraint explicitly.** A vague PARTIAL becomes a bug. |
| **INVALIDATED** | The "Then" clause is reproducibly false, or the cost to achieve it is unacceptable. | This is a successful spike — quantify what was saved. Propose alternate spikes. |

There is no "kind of worked" verdict. If you can't pick, the spike isn't done — keep testing.

### Comparison spikes — the head-to-head table

When 002a and 002b run in parallel, the deliverable is not two verdicts — it's a comparison the user can decide from.

| Dimension | 002a (pdfjs) | 002b (camelot) |
|---|---|---|
| Output quality on test corpus | 9/10 rows correct | 7/10 rows correct |
| Setup | `npm i pdfjs-dist` | `pip install camelot-py` + system ghostscript |
| Perf (100-page PDF) | 3.1s | 18.4s |
| Async / streaming | yes | no |
| **Winner** | ✅ | — |

Dimensions are derived from what the real build will care about, not from feature lists.

---

## Output format

Always deliver all eight sections, in this order. Never deliver an outline in place of the full package.

```
## SPIKE PACKAGE — [idea slug]

### 1. BRIEF
Idea · Unknowns · Time budget · Acceptance signal · Verdict summary (one line)

### 2. SPIKE TABLE
[Given/When/Then table, ordered by risk]

### 3. RESEARCH NOTES
[per spike: candidates considered, pick, one-line rationale]

### 4. PROTOTYPE LAYOUT
[spikes/ directory tree + one-line purpose per file]

### 5. VERDICTS
[per spike: VALIDATED / PARTIAL / INVALIDATED + evidence + constraints + surprises + recommendation]

### 6. COMPARISON  (only if comparison spikes ran)
[head-to-head table + winner rationale]

### 7. HANDOFF
[next move per verdict; throwaway marking]

### 8. QUALITY CHECK
[checklist, each line ticked or fixed]
```

---

## Worked example

**Input:** *"spike out whether we can stream LLM tokens over websockets to the browser at <100ms latency before we commit to building the chat UI"* — unknowns: WS stability across reverse proxy, token chunking behavior of provider SDK; approaches: FastAPI + websockets vs. FastAPI + SSE; time budget: 6h; acceptance: token visible in browser <100ms after model emit.

### 1. BRIEF
**Idea:** stream LLM tokens to browser <100ms.
**Unknowns:** does the provider SDK actually flush per-token; does our nginx config buffer; does WS or SSE perform better behind the proxy.
**Time budget:** 6h total (3h per spike, in parallel).
**Acceptance signal:** in browser devtools, `timestamp_recv − timestamp_model_emit < 100ms` for ≥95% of tokens across 3 runs of a 200-token completion.
**Verdict summary:** 001 VALIDATED (WS, mean 41ms). 002 PARTIAL (SSE works but nginx default buffers — fixable with `proxy_buffering off`). Recommend WS for the build.

### 2. SPIKE TABLE

| # | Spike | Given / When / Then | Risk |
|---|-------|---------------------|------|
| 001 | `ws-token-stream` | **Given** a WS connection from browser to FastAPI behind nginx, **when** an Anthropic stream emits 200 tokens, **then** ≥95% of tokens arrive in browser within 100ms of model emit timestamp | High |
| 002 | `sse-token-stream` | **Given** an EventSource connection from browser to FastAPI behind nginx, **when** an Anthropic stream emits 200 tokens, **then** ≥95% of tokens arrive in browser within 100ms of model emit timestamp | High |

Both run in parallel — they test the same acceptance signal under different transports, so the verdict is a comparison.

### 3. RESEARCH NOTES

**001 — WS:** Candidates: `websockets` (pure Python, async, mature), `python-socketio` (heavier, room/namespace features we don't need), FastAPI native `WebSocket` (built on `websockets`, simplest). **Pick:** FastAPI native `WebSocket`. Rationale: zero extra deps, async, integrates with the existing FastAPI app.

**002 — SSE:** Candidates: `sse-starlette` (purpose-built, handles keep-alive), manual `StreamingResponse` with `text/event-stream` (works but no keep-alive). **Pick:** `sse-starlette`. Rationale: handles keep-alive and disconnects correctly; the manual route has known gaps with proxies.

### 4. PROTOTYPE LAYOUT

```
spikes/
├── 001-ws-token-stream/
│   ├── README.md         ← question, approach, runs, verdict
│   ├── server.py         ← FastAPI WS endpoint, hardcoded ANTHROPIC_API_KEY
│   ├── client.html       ← single-file page, connects to ws://localhost:8000/ws
│   ├── nginx.conf        ← minimal reverse proxy config used for the test
│   └── runs.log          ← raw timing data from 3 runs (200 tokens each)
└── 002-sse-token-stream/
    ├── README.md
    ├── server.py         ← FastAPI sse-starlette endpoint
    ├── client.html       ← EventSource consumer
    ├── nginx.conf        ← same proxy config, with buffering toggle test
    └── runs.log
```

Every file is hardcoded — no `.env`, no Docker, no build step. The whole spike runs with `uvicorn server:app` and opening the HTML in a browser.

### 5. VERDICTS

**Spike 001 — `ws-token-stream`: VALIDATED.**
- *What worked:* 200-token completions streamed end-to-end. Run 1 mean latency 38ms, p95 71ms. Run 2 mean 43ms, p95 84ms. Run 3 mean 41ms, p95 76ms. All three runs ≥97% under 100ms. Raw logs in `runs.log`.
- *What didn't:* nothing broke the acceptance signal. Two cosmetic issues: reconnect after a closed tab takes ~1s (acceptable for chat UX), and FastAPI's `WebSocketDisconnect` exception is raised twice on browser close — needs a try/except in the real build, not a blocker.
- *Surprises:* nginx with default config did **not** buffer WS frames — WebSocket upgrade bypasses HTTP buffering entirely. This is the opposite of SSE, see 002.
- *Recommendation:* use WS for the build. Wrap the per-connection handler in `try/except WebSocketDisconnect` and emit a `keepalive` frame every 20s. Plan for ~1s reconnect on tab restore.

**Spike 002 — `sse-token-stream`: PARTIAL.**
- *What worked:* with `proxy_buffering off;` in nginx, SSE achieves mean 47ms / p95 89ms — meets the signal. `sse-starlette` handles keep-alive and client disconnects cleanly.
- *What didn't:* with default nginx config (buffering on), tokens arrive in batches of 6–12 with 300–800ms gaps — fails the acceptance signal hard. The dependency on a specific proxy config is the constraint.
- *Surprises:* SSE auto-reconnects via EventSource without app code — nicer than WS for that one dimension.
- *Constraints to carry forward:* requires `proxy_buffering off;` on every proxy in the path (nginx, any CDN); one-way only (browser→server uses a separate POST); 6-connection-per-origin browser limit applies (irrelevant for one chat session, relevant if we ever stream multiple panels).
- *Recommendation:* viable fallback if WS is blocked by infra. Not the primary pick — the buffering constraint is a footgun for new deployments.

### 6. COMPARISON

| Dimension | 001 — WS | 002 — SSE |
|---|---|---|
| Mean latency (best run) | **38ms** | 47ms |
| p95 latency (best run) | **71ms** | 89ms |
| Works with default proxy config | **yes** | no (requires `proxy_buffering off`) |
| Bidirectional | **yes** | no (one-way) |
| Auto-reconnect | manual (~1s) | **built in** |
| Browser connection limit | irrelevant (1 socket) | 6 per origin |
| Server complexity | low (native FastAPI) | low (`sse-starlette`) |
| **Winner** | ✅ | — |

WS wins on the acceptance metric *and* on the deployment-safety dimension. SSE's auto-reconnect is the one place it edges out — not enough to flip the call.

### 7. HANDOFF

- **001 VALIDATED → `writing-plans`.** Hand the spike README to the plan as the load-bearing reference for the streaming layer. The plan can assume: FastAPI `WebSocket`, hardcoded `proxy_buffering` value (off or on, both fine), no SSE fallback in v1.
- **002 PARTIAL → archived as fallback note.** If infra forces SSE later, the constraints list is the migration checklist.
- **Frontier:** before building, one more spike worth running — `003-ws-multitab` — verify two browser tabs sharing one auth token don't collide on the WS endpoint. Not load-bearing, but cheap to check.
- **Throwaway:** both spike directories marked `THROWAWAY — DO NOT MERGE TO PRODUCTION` in their READMEs. Code is deleted after the plan is accepted.

### 8. QUALITY CHECK
- Spike table presented and confirmed with user before any build ✅
- Each spike has an observable Given/When/Then ✅
- Highest-risk spike ordered first ✅
- Each spike tested acceptance signal + ≥1 edge case + ≥1 failure mode ✅
- Verdicts are one of VALIDATED / PARTIAL / INVALIDATED — no middle freelancing ✅
- PARTIAL constraints enumerated explicitly ✅
- Comparison table dimensions are real-build concerns, not feature lists ✅
- All spike code marked throwaway ✅
- Handoff names a concrete next skill (writing-plans) ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the spike table | Step 7 forbids shipping an outline — always produce all 8 sections fully written |
| Verdict could have been written without running the spike | Generic "should work" reasoning instead of evidence | Verdicts must quote reproducible evidence (numbers, logs, run counts) from the prototype |
| Promoting spike code to production | Treating the spike as a head start | The spike was built to answer a question, not to ship. Mark THROWAWAY, hand the *verdict* to `writing-plans`, rebuild clean |
| Declaring VALIDATED after one happy-path run | Skipping edge cases | Acceptance signal + ≥1 edge case + ≥1 failure mode are required before VALIDATED |
| Vague PARTIAL | Constraints sensed but not listed | Enumerate every constraint X, Y, Z explicitly — a PARTIAL without a constraint list becomes a future bug |
| Spiking when the answer is in the docs | Treating "I'm not sure" as "we need a spike" | If 15 min of doc reading or code reading can answer it, route to `api-first-decision-protocol` instead |
| Building before researching | Grabbing the first library hit | 15-minute research pass per spike — surface 2–3 candidates, check maintenance, pick with rationale |
| Highest-risk spike runs last | Tackling the easy ones first to build momentum | Order strictly by risk — the load-bearing unknown fails first or the lower-risk work is waste |
| Two questions in one spike | Compound "Then" clause | Split the spike, or restate as a single joint-risk acceptance signal |
| Comparison table is a feature list | Dimensions copied from vendor pages | Pick dimensions the real build will care about — perf, deployment safety, complexity, lock-in |
| User never saw the spike table | Skipping alignment to "save time" | Show the table, confirm, then build — cheap to ask, expensive to spike the wrong question |

---

## Quality check

- All 8 sections present and fully written (no outline placeholders) ✅
- Every spike has an observable Given/When/Then in the table ✅
- Spike table was shown to user for alignment before prototype work began ✅
- Each spike's verdict is one of VALIDATED / PARTIAL / INVALIDATED — no hedged middle state ✅
- Every verdict cites reproducible evidence (numbers, logs, screenshots, or quoted output) ✅
- PARTIAL verdicts enumerate every constraint explicitly ✅
- Each spike tested acceptance signal + at least one edge case + at least one failure mode ✅
- Comparison spikes (if present) ship a head-to-head table with a stated winner and rationale ✅
- All prototype code marked throwaway / not for production ✅
- Handoff names a concrete next skill or proposes alternate spikes ✅

---

## Integration

**Standalone** — produces a complete feasibility package alone. Optionally:
- Fed by: `scope-arbiter-protocol` (when the brief is fuzzy), `api-first-decision-protocol` (when docs almost answer it but not quite).
- Feeds into: `writing-plans` (VALIDATED / PARTIAL verdicts become plan context with constraints attached); `spec-driven-dev` (acceptance signals become spec assertions).
- Reinforces: `api-first-decision-protocol` — every spike's research pass is a mini api-first check; the "is the answer in the docs" gate is the cheapest version of api-first.
