---
name: browser-agent-modes
description: "Produces a cost-capped, audit-logged Python browser-automation script for extraction, monitoring, or form automation."
---

# browser-agent-modes

Turn a one-line browser task into a **complete, runnable browser-automation package**: the exact Python script for the right mode (extraction / monitoring / automation), cost-capped, audit-logged, headless-policy correct, plus run instructions and a quality check. The user pastes the script and runs it.

> **Tier B — claude-sonnet.** Code construction with safety reasoning. No financial transactions or credentials inside scripts.

## Local floor (runtime-adapter)
The generated script drives a vision agent that defaults to a hosted LLM (claude-sonnet / GPT-4o) — that is the
CEILING, not a dependency. FLOOR: the script targets a **local model (Ollama / LM-Studio)** via a swappable
`generator` (browser-use + Playwright run fully local; only the LLM endpoint changes — point `base_url` at the local
server). Routed by `capability_router.py` (probe → best reachable → degrade to the local model when no key/network).
Pattern: `runtime-adapter-mandate` + `local-model-fallback`; cite `_tools/LOCAL-FLOOR.md` (Text/LLM rung). Degraded
output is honest (a local vision model is lower-fidelity on complex DOMs), never a hard fail.

**The job this skill exists to do well:** most browser-agent code shipped to users is unsafe (no `max_steps`, credentials in the task string, no timeout, no audit log) or generic (no JSON schema in the prompt, no early-stop hint, no headless policy). This skill is opinionated about *depth* — every script carries `max_steps`, an `asyncio.wait_for` timeout, an audit-log path, a return-shape hint in the task prose, and an early-stop instruction. If the script could have been written without knowing the specific URL and goal, the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants a browser-driven scrape, monitor, or workflow script — especially when they name a target site and a goal, even casually ("scrape this", "watch the price here", "fill this form for me").

**Don't use it** for: tasks where a public API exists (→ call the API directly); tasks where `web_search` returns the same data (→ use search); CAPTCHA-bypass or login-flow brute-forcing (refuse); financial transactions or credential entry (→ human-in-the-loop tooling, not this).

**Relation to `browser-agent`:** `browser-agent` is the classification gate (API? search? then which mode?) and safety policy. This skill takes the *classified* request and produces the runnable script. If `mode` is missing, infer it from the goal — never bounce back without a script.

---

## Workflow

**Step 1 — Lock the brief.** Collect: `target_url`, `mode`, `goal`, `generator`, `headless`. If `mode` is missing, infer from `goal` (one-time data pull → extraction; "watch / monitor / detect change" → monitoring; "click / fill / submit / login / multi-step" → automation). Never stall — pick the most likely mode and note the inference.

**Step 2 — Estimate cost.** State the step budget (extraction 15, monitoring 8, automation 30 by default) and the dollar estimate (`steps * $0.02`). If the goal looks like it needs >30 steps, name that risk in the BRIEF and recommend a Playwright-with-selectors fallback — but still produce the script.

**Step 3 — Write the task string.** This is where most scripts fail. Apply the *Task-string craft* rules below. The task string must name the URL, the exact extraction target, the return shape, the read-only / write boundary, and an early-stop hint.

**Step 4 — Assemble the script.** Use the right mode template, fill in the task string, set `max_steps` and `headless` per mode, wrap in `asyncio.wait_for`, attach `save_conversation_path` for the audit log.

**Step 5 — Add run instructions.** Install commands, env-var setup, where the audit log lands, how to read the result.

**Step 6 — Quality check.** Verify every required guardrail is in place. If any check fails, fix before delivery.

---

## Task-string craft

The task string is the prompt the vision agent reads on every step. A vague task string is the single biggest cause of cost blowout and wrong output. Five rules:

### Name the destination, not the path
*"Go to https://www.g2.com/products/competitor-name/reviews"* — not *"navigate to G2 and find competitor-name's review page"*. Saves 2–4 steps and removes a class of "couldn't find the link" failures.

### Name the return shape inline
End with the exact shape: *"Return as a JSON object with keys: rating (int), role (string), text (string)."* The agent uses this to know when it has enough data and can stop. Without it, agents over-explore.

### State the read/write boundary explicitly
For extraction and monitoring: *"Do not click anything unnecessary. Do not submit any forms. Read only."* For automation: *"Show me the filled form before submitting. Confirm each navigation step."* Boundary phrasing is what prevents unexpected POSTs.

### Add an early-stop hint
*"Stop after extraction is complete."* / *"If you cannot find the element after 3 attempts, stop and report what you see."* Bounds runaway loops the `max_steps` cap doesn't catch elegantly.

### Never put credentials in the task string
Credentials go into `os.environ` and into the page via Playwright `page.fill()` hooks — never into the LLM's prompt context, which is logged to the audit file.

---

## Mode templates

### Mode A — Extraction (one-time structured pull)

- **When**: single page, single visit, structured data out.
- **Budget**: `max_steps=15`, `timeout=180s`, `headless=True`.
- **Return**: a JSON object or list.

```python
import asyncio, os, json
from datetime import datetime
from browser_use import Agent
from langchain_anthropic import ChatAnthropic

llm = ChatAnthropic(model="claude-sonnet-4-6", api_key=os.environ["ANTHROPIC_API_KEY"])

async def extract(url: str, target: str, schema: str) -> dict:
    task = f"""Go to {url}.
Extract: {target}
Return as JSON matching this shape: {schema}
Do not click anything unnecessary. Do not submit any forms. Read only.
Stop after extraction is complete. If you cannot find the data after 3 attempts,
stop and report what you see."""
    run_id = datetime.utcnow().strftime("%Y%m%dT%H%M%SZ")
    agent = Agent(
        task=task, llm=llm,
        max_steps=15, headless=True,
        save_conversation_path=f"./audit/extract_{run_id}.json",
    )
    result = await asyncio.wait_for(agent.run(), timeout=180)
    return result.final_result()
```

### Mode B — Monitoring (recurring change detection)

- **When**: same URL polled repeatedly; only the *change* matters.
- **Budget**: `max_steps=8`, `timeout=90s`, `headless=True`.
- **Return**: `{value, hash, url, observed_at}` — caller compares hash to detect change.

```python
import asyncio, os, hashlib, json
from datetime import datetime
from pathlib import Path
from browser_use import Agent
from langchain_anthropic import ChatAnthropic

llm = ChatAnthropic(model="claude-sonnet-4-6", api_key=os.environ["ANTHROPIC_API_KEY"])
STATE = Path("./monitor_state.json")

async def monitor(url: str, watch: str) -> dict:
    task = f"""Go to {url}.
Find: {watch}
Extract the current value and return it as plain text only — no markdown, no commentary.
Read only. Do not interact with anything. Stop as soon as the value is captured."""
    agent = Agent(task=task, llm=llm, max_steps=8, headless=True,
                  save_conversation_path=f"./audit/monitor_{datetime.utcnow():%Y%m%dT%H%M%SZ}.json")
    result = await asyncio.wait_for(agent.run(), timeout=90)
    value = result.final_result()
    h = hashlib.md5(str(value).encode()).hexdigest()
    prev = json.loads(STATE.read_text())[url] if STATE.exists() and url in json.loads(STATE.read_text()) else None
    state = json.loads(STATE.read_text()) if STATE.exists() else {}
    state[url] = h
    STATE.write_text(json.dumps(state, indent=2))
    return {"value": value, "hash": h, "url": url,
            "observed_at": datetime.utcnow().isoformat(),
            "changed": prev is not None and prev != h}
```

### Mode C — Automation (multi-step workflow)

- **When**: clicking, filling, navigating — anything that mutates state.
- **Budget**: `max_steps=30`, `timeout=600s`, `headless=False` (visible browser for first run).
- **Return**: a string confirmation or a JSON summary.

```python
import asyncio, os
from datetime import datetime
from browser_use import Agent
from langchain_anthropic import ChatAnthropic

llm = ChatAnthropic(model="claude-sonnet-4-6", api_key=os.environ["ANTHROPIC_API_KEY"])

async def automate(task_description: str) -> str:
    safety_preamble = (
        "Show me the filled form before submitting any data. "
        "Do not submit financial transactions. "
        "If a CAPTCHA appears, stop and report it — do not attempt to solve. "
        "If you are stuck on the same page after 3 attempts, stop and report what you see.\n\n"
    )
    run_id = datetime.utcnow().strftime("%Y%m%dT%H%M%SZ")
    agent = Agent(
        task=safety_preamble + task_description,
        llm=llm,
        max_steps=30, headless=False,
        save_conversation_path=f"./audit/automate_{run_id}.json",
    )
    result = await asyncio.wait_for(agent.run(), timeout=600)
    return result.final_result()
```

---

## Output format

Always deliver all six sections, in this order. Never deliver a stub in place of a runnable script.

```
## BROWSER-AGENT PACKAGE — [short label]

### 1. BRIEF
URL · Mode (and why) · Goal · Generator · Headless policy · Estimated steps · Estimated cost

### 2. MODE
[Extraction | Monitoring | Automation] — one sentence on why this mode fits

### 3. RUNNABLE SCRIPT
[the complete Python script, copy-paste ready, with the task string filled in
for THIS user's url + goal + return shape]

### 4. COST + SAFETY
- max_steps · timeout · headless · audit-log path
- Hard rules that apply (no credentials in task, no CAPTCHA solving, etc.)

### 5. RUN INSTRUCTIONS
- pip install commands
- env vars to set
- how to invoke
- where the audit log lands
- how to interpret the result

### 6. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"scrape G2 top 10 reviews for competitor-x — star rating, reviewer role, review text"* — target_url: https://www.g2.com/products/competitor-x/reviews, mode: extraction (inferred — one-time pull), goal: top 10 reviews with rating/role/text, generator: claude-sonnet-4-6, headless: true.

### 1. BRIEF
URL: https://www.g2.com/products/competitor-x/reviews · Mode: **Extraction** (one-time structured pull, no state mutation) · Goal: top 10 reviews — `rating`, `reviewer_role`, `text` · Generator: claude-sonnet-4-6 · Headless: true · Estimated steps: 8–12 of 15 · Estimated cost: ~$0.16–$0.30.

### 2. MODE
Extraction — the user wants a one-time structured pull from a single review page, no clicks beyond pagination, no form submission, no recurring poll.

### 3. RUNNABLE SCRIPT

```python
import asyncio, os, json
from datetime import datetime
from browser_use import Agent
from langchain_anthropic import ChatAnthropic

llm = ChatAnthropic(model="claude-sonnet-4-6", api_key=os.environ["ANTHROPIC_API_KEY"])

async def main():
    task = """Go to https://www.g2.com/products/competitor-x/reviews.
Extract: the top 10 reviews visible on the page.
For each review capture:
  - rating (integer 1-5, from the star rating)
  - reviewer_role (the job title or role line shown under the reviewer name)
  - text (the full review body text, no truncation)
Return as a JSON array of 10 objects with exactly these three keys:
[{"rating": int, "reviewer_role": str, "text": str}, ...]
Do not click anything unnecessary. Do not submit any forms. Read only.
Stop after the 10th review is captured. If fewer than 10 reviews are visible
after 3 attempts at scrolling or paginating, stop and return what you have."""

    run_id = datetime.utcnow().strftime("%Y%m%dT%H%M%SZ")
    agent = Agent(
        task=task, llm=llm,
        max_steps=15, headless=True,
        save_conversation_path=f"./audit/extract_g2_{run_id}.json",
    )
    result = await asyncio.wait_for(agent.run(), timeout=180)
    reviews = result.final_result()
    print(json.dumps(reviews, indent=2))
    return reviews

if __name__ == "__main__":
    asyncio.run(main())
```

### 4. COST + SAFETY
- `max_steps=15` (extraction default) · `timeout=180s` · `headless=True` · audit log: `./audit/extract_g2_<run_id>.json`.
- Read-only boundary stated in task string ("Do not submit any forms. Read only.").
- Return shape stated inline (JSON array of 3-key objects) so the agent knows when to stop.
- No credentials anywhere. Anthropic key read from `ANTHROPIC_API_KEY` env var.
- If G2 shows a CAPTCHA the agent will report it and stop; do not attempt to bypass.

### 5. RUN INSTRUCTIONS

```bash
pip install browser-use playwright langchain-anthropic
playwright install chromium      # ~130MB one-time download
export ANTHROPIC_API_KEY=sk-...   # PowerShell: $env:ANTHROPIC_API_KEY="sk-..."
mkdir -p audit
python g2_extract.py
```

Result prints as a JSON array to stdout. Full step-by-step trace lands in `./audit/extract_g2_<run_id>.json` for review. Re-running is safe — it does not mutate G2 state.

### 6. QUALITY CHECK
- `max_steps` set (15) ✅
- `asyncio.wait_for` timeout set (180s) ✅
- `headless` set explicitly (True, per Extraction mode) ✅
- `save_conversation_path` set, audit dir noted in run instructions ✅
- Task string names the exact URL, target, and return-shape JSON schema ✅
- Task string has a read-only boundary ("Read only. Do not submit any forms.") ✅
- Task string has an early-stop hint ("Stop after the 10th review is captured.") ✅
- No credentials in the task string; API key from env var ✅
- Cost estimate stated in BRIEF (~$0.16–$0.30) ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is a stub or "Step 3" code snippet only | Skill stopped at the template, never filled it for the user's URL | Step 6 forbids shipping anything but the complete 6-section package |
| Script has no `max_steps` | Copied a minimal example | Always set: 15 extraction / 8 monitoring / 30 automation |
| Script has no timeout wrapper | Forgot `asyncio.wait_for` | Wrap every `agent.run()` — extraction 180s, monitoring 90s, automation 600s |
| Credentials in the task string | Username/password embedded for the agent to type | Credentials go to env vars and Playwright `page.fill()` hooks — never into the LLM context |
| Agent loops on the same page until `max_steps` hits | Task string lacks return shape + early-stop hint | Name the JSON shape inline, add "Stop after X is captured" / "If stuck after 3 attempts, stop and report" |
| Generic task string ("scrape this site") | Skipped Task-string craft | All five rules must fire: destination, return shape, read/write boundary, early-stop, no creds |
| Automation script runs headless on first run | Default copied from extraction | Automation mode is `headless=False` by default — visible for human review |
| Cost blowout on a JS-heavy site | Wrong tool — vision agent on a 50+ step flow | Step 2 cost estimate must flag this; recommend Playwright-with-selectors fallback for known DOMs |
| Mode set to "extraction" for a recurring poll | Misclassification | "watch / monitor / detect change" goals → Monitoring mode with hash compare |
| Result printed but no audit log | Forgot `save_conversation_path` | Always attach; the audit log is what makes the run debuggable |

---

## Quality check

- All six output sections present and fully written (no stubs)
- Script is runnable as written — no `<placeholder>` left in the task string
- `max_steps`, `timeout`, `headless`, and `save_conversation_path` all set explicitly
- Task string names URL, target, return shape, read/write boundary, and an early-stop hint
- No credentials embedded in the task string or script literal
- Cost estimate and mode rationale both stated in the BRIEF
- Run instructions include install commands and env-var setup for THIS user's OS hint when given

---

## Integration

**Standalone** — produces a complete runnable package alone. Optionally:
- Fed by `browser-agent` (classification gate): once API/search are ruled out and the mode is named, `browser-agent` hands off to this skill for the script.
- Feeds into `ldr-research-engine` and `content-research-brief` (scraped data as research input), and into any scheduler that re-invokes Mode B on a cadence to detect changes.
