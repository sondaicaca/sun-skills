---
name: browser-agent
description: "Turns a plain-English browser task into a cost-bounded, self-contained Python browser-agent script with safety controls."
---

# browser-agent

Turn a plain-English browser task into a **complete, runnable, cost-bounded browser-agent package**: classification decision, install commands, a single self-contained Python script with the task encoded inline, a run harness with timeout and audit logging, and an observed-output sample. Standalone — the user pastes the script and runs it.

> **Tier B — claude-sonnet.** Code construction + cost reasoning. No financial or security autonomous action — those require human confirmation by contract.

**The job this skill exists to do well:** most "browser agent" answers are thin because they drop a generic `Agent(task=...)` snippet without classifying the job, capping cost, or showing the actual run shape. This skill is opinionated about *depth* — every package carries the cost gate, the full install, a complete script with the specific URL and extraction target baked in, the safety harness, and an observed-output stub. If the script could have been written without knowing the user's specific site and target, the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants to control a real browser with AI vision — scraping a site that has no API, monitoring a competitor page for changes, automating a multi-step form workflow, pulling SERP data, or auditing a web surface. Including casual phrasings ("just get me the data off this page", "watch this page and tell me when it changes").

**Don't use it** for:
- Static HTML scraping where CSS selectors are stable → use `requests` + `BeautifulSoup` directly.
- Sites with a public API → call the API.
- A question that `web_search` already answers → use `web_search`.
- Solving CAPTCHAs or bypassing anti-bot walls — out of scope by safety contract.
- Submitting financial transactions or irreversible actions without a human in the loop.

---

## Workflow

**Step 1 — Lock the brief.** Collect: `task` (what to do), `target_url`, and infer `mode` from the task verb (extract / monitor / automate). Anything missing that can't be inferred → ask one batched question, then proceed. Never stall on missing `llm` — default to `claude-sonnet-4-6`.

**Step 2 — Run the cost gate.** Apply the decision tree below. If a cheaper alternative exists (API, web_search, static scrape) — state it and stop. Browser-agent is not free; each step is an LLM vision call.

**Step 3 — Estimate steps and cost.** State expected step count and dollar estimate (steps × $0.02) *before* writing the script. If the estimate exceeds $1, default to extraction mode with hard-capped `max_steps` and warn the user.

**Step 4 — Write the script.** A single self-contained Python file with: imports, LLM init, the `Agent(task=...)` with the user's specific task string baked in (no placeholders), `max_steps` set, `headless` chosen by mode, audit log path, and an `asyncio.wait_for` timeout. The task string is the brain — see *Task-string craft*.

**Step 5 — Add the safety controls.** Credentials via `os.getenv`, never in the task string. `max_steps` always set. Timeout always set. `headless=False` for any automation that touches auth or forms. Read-only audits get an explicit "do not submit any form" in the task string.

**Step 6 — Show an observed-output stub.** Sketch what the printed result will look like for this specific task — schema, sample values, action log shape. The user needs to see the contract their script will return.

**Step 7 — Quality check.** Run the checklist. If any line fails, fix before delivery — no shipping a package that fails its own checklist.

---

## Cost gate (Step 2, blocking)

Browser agents are expensive. Each page action is one LLM vision call (~$0.01–$0.05). A 20-step workflow is $0.20–$1.00. Always classify first.

```
DECISION TREE:
  Does the site have a public API?           → Call API. NOT browser-agent.
  Does web_search return the data?           → Use web_search. NOT browser-agent.
  Are the CSS selectors stable + documented? → Use Playwright + selectors directly. NOT browser-agent.
  One-time structured extraction?            → browser-agent / extraction mode.
  Recurring change detection?                → browser-agent / monitor mode + scheduler.
  Multi-step form / login / workflow?        → browser-agent / automation mode + headless=False.
```

Always state estimated steps and cost in the BRIEF section before delivering the script.

---

## Task-string craft

The task string passed to `Agent(task=...)` is the brain of the run. Generic task strings produce generic loops. Rules:

### Pin the start
Open the task with `Go to {exact_url}.` — not "find the pricing page", not "search for the company". Every navigation hop is an LLM call; pre-resolve URLs whenever possible.

### Name the extraction target as a schema
"Extract pricing" is vague and the agent will scroll forever. "Extract: plan name, monthly price (USD), annual price (USD), feature list (string array), and any badge text like 'popular' or 'new'. Return as a JSON array of objects with those exact keys." is a contract the agent can finish.

### One verb per step the agent can verify
"Click the pricing link, then the enterprise tab, then expand FAQ" works. "Research the pricing strategy" does not — there is no verifiable success state. If you cannot describe a finish condition, the agent will burn `max_steps`.

### Bound the wandering
Append a stopping clause: *"Do not click anything unrelated to the extraction target. Stop after extraction is complete."* For monitor mode: *"Read only. Do not interact with any element."*

### Encode the fail-safe
For any form/automation: *"Before submitting any form, output the filled-in field values and wait for confirmation."* For unknown UIs: *"If you are stuck on the same page after 3 attempts, stop and report what you see."* These are not optional — they convert a runaway agent into a tractable failure.

### Specify return shape
End the task string with *"Return as a JSON object with keys [list]"* or *"Return as CSV with columns [list]"*. Otherwise the agent returns prose and downstream code breaks.

---

## Mode tuning

| Mode | `max_steps` | `headless` | Use when | Returns |
|---|---|---|---|---|
| **extraction** | 15 | `True` | one-time structured pull | JSON object/array |
| **monitor** | 8 | `True` | recurring change detection (compare hash) | `{value, hash, url}` |
| **automation** | 30 | `False` | multi-step workflow with forms/auth | confirmation + audit log |

Universal rule: **`max_steps` is never unlimited.** Default is unlimited and *will* drain tokens.

---

## Safety contract (Step 5)

Hard rules. Bake every one of these into every script:

- **Credentials never in the task string.** Inject via `os.getenv` and Playwright `page.fill()` hooks, never via the agent prompt. The task string ends up in `save_conversation_path` logs.
- **`max_steps` is always set.** Default `unlimited` is a cost bomb.
- **`asyncio.wait_for(..., timeout=300)` is always set.** Otherwise a stuck agent runs until the API rate-limits you.
- **`headless=False` on first run** of any new automation that touches auth, forms, or sensitive UI — a human watches and aborts on drift.
- **Read-only audits get explicit "do not submit any form".**
- **CAPTCHAs → abort, report to user.** Never attempt to solve programmatically.
- **No financial transactions, no irreversible action, without an explicit human-confirm step inside the workflow.**

---

## Output format

Always deliver all 8 sections, in this order. Never deliver an outline in place of the full package.

```
## BROWSER AGENT PACKAGE — [short title]

### 1. BRIEF
Task · Target URL · Mode · LLM · Estimated steps · Estimated cost · Reason browser-agent (not API/web_search/Playwright)

### 2. COST GATE
[the decision-tree answers for this specific task, ending in: PROCEED / USE-{cheaper-tool}]

### 3. INSTALL
[exact pip + playwright install commands]

### 4. RUNNABLE SCRIPT
[complete self-contained .py — imports, LLM init, Agent(task=...) with the real task string, max_steps, headless, save_conversation_path, asyncio.wait_for timeout, __main__ block]

### 5. RUN HARNESS
[shell command(s) to run it; env vars to set; where the audit log lands]

### 6. SAFETY CONTROLS
[the bullet list of every safety rule applied in this specific script — credentials, max_steps, timeout, headless choice, fail-safe clauses in task string]

### 7. OBSERVED OUTPUT
[sample of what the script will print — the structured result + the action log shape]

### 8. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"scrape the top 10 G2 reviews for the product 'notion' — star rating, reviewer role, and review text — as a JSON list"* — target URL inferred to `https://www.g2.com/products/notion/reviews`, mode: extraction, llm: claude-sonnet-4-6.

### 1. BRIEF
Task: extract top 10 G2 reviews for Notion (star rating, reviewer role, review text)
Target URL: `https://www.g2.com/products/notion/reviews`
Mode: extraction · LLM: claude-sonnet-4-6 · Estimated steps: ~6–10 · Estimated cost: ~$0.12–$0.20
Reason browser-agent: G2 has no public review-list API at the per-product granularity, `web_search` returns linked snippets but not structured review fields, and G2's review pagination uses dynamic JS — Playwright selectors would break on layout changes. Vision-driven extraction is the right tool.

### 2. COST GATE
- Public API for this exact data? **No.** G2's APIs are partner-gated and don't expose per-review text. → continue.
- `web_search` returns the structured fields? **No** — it returns marketing pages, not the review array. → continue.
- Stable CSS selectors? **Partial** — G2's review-card class names rotate; brittle. → continue.
- One-time extraction? **Yes.** → **PROCEED, extraction mode, `max_steps=15`.**

### 3. INSTALL
```bash
pip install browser-use playwright langchain-anthropic
playwright install chromium   # ~130MB Chromium binary, one time
export ANTHROPIC_API_KEY="sk-ant-..."
```

### 4. RUNNABLE SCRIPT
```python
# g2_notion_reviews.py
import os
import json
import asyncio
from datetime import datetime
from browser_use import Agent
from langchain_anthropic import ChatAnthropic

TASK = """Go to https://www.g2.com/products/notion/reviews.

Extract the top 10 most recent reviews visible on the page. For each review, capture:
- star_rating: float between 1.0 and 5.0
- reviewer_role: the job-title / role text shown under the reviewer's name (string, or null if not shown)
- review_text: the full review body text (string)

Do not click into individual review detail pages — extract everything from the review list view. Scroll down at most twice if fewer than 10 reviews are initially visible.

Do not click any unrelated link, ad, or modal. Dismiss cookie banners only if they block the review content. If a CAPTCHA or 'verify you are human' page appears, stop and return the string "BLOCKED: captcha".

If you are stuck on the same page after 3 attempts, stop and report what you see.

Return the result as a JSON array of exactly 10 objects (or fewer if the page has fewer than 10), with keys: star_rating, reviewer_role, review_text. Nothing else — no preamble, no commentary, just the JSON array."""

async def main() -> None:
    llm = ChatAnthropic(
        model="claude-sonnet-4-6",
        api_key=os.environ["ANTHROPIC_API_KEY"],
    )
    timestamp = datetime.utcnow().strftime("%Y%m%d_%H%M%S")
    audit_path = f"./audit/g2_notion_reviews_{timestamp}.json"
    os.makedirs("./audit", exist_ok=True)

    agent = Agent(
        task=TASK,
        llm=llm,
        max_steps=15,                          # hard cap — see safety contract
        headless=True,                         # extraction, no auth — safe headless
        save_conversation_path=audit_path,     # full action log for audit
    )

    try:
        result = await asyncio.wait_for(agent.run(), timeout=300)   # 5-min ceiling
    except asyncio.TimeoutError:
        print(json.dumps({"status": "TIMEOUT", "audit_log": audit_path}))
        return

    raw = result.final_result()
    print(json.dumps({
        "status": "OK",
        "url": "https://www.g2.com/products/notion/reviews",
        "result": raw,
        "audit_log": audit_path,
    }, indent=2, default=str))

if __name__ == "__main__":
    asyncio.run(main())
```

### 5. RUN HARNESS
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
python g2_notion_reviews.py | tee g2_notion_reviews.out.json
# Audit log: ./audit/g2_notion_reviews_YYYYMMDD_HHMMSS.json
```

### 6. SAFETY CONTROLS
- No credentials anywhere — G2 review list is public, no login. `ANTHROPIC_API_KEY` is read from env, not embedded.
- `max_steps=15` — caps cost at ~$0.30 worst case.
- `asyncio.wait_for(..., timeout=300)` — 5-minute hard ceiling on the whole run.
- `headless=True` — safe here (extraction-only, no auth, no form submission).
- CAPTCHA fail-safe: task string instructs the agent to return `"BLOCKED: captcha"` and stop rather than retry.
- Loop fail-safe: "stuck on same page after 3 attempts → stop and report" prevents step-burn on infinite scroll.
- Return shape pinned: JSON array of objects with named keys, no prose, downstream-parseable.
- Audit log written to `./audit/g2_notion_reviews_<ts>.json` for every run.

### 7. OBSERVED OUTPUT
```json
{
  "status": "OK",
  "url": "https://www.g2.com/products/notion/reviews",
  "result": [
    {
      "star_rating": 5.0,
      "reviewer_role": "Product Manager, Mid-Market",
      "review_text": "Notion has completely replaced our wiki, project tracker, and meeting-notes app. The database views are the killer feature — we use a single source for OKRs and just filter it five different ways for five different audiences..."
    },
    {
      "star_rating": 4.0,
      "reviewer_role": "Founder, Small Business",
      "review_text": "Love the flexibility, but the mobile app is noticeably slower than the desktop. Onboarding new hires takes a session because the blank-canvas freedom is overwhelming at first..."
    },
    {
      "star_rating": 3.5,
      "reviewer_role": null,
      "review_text": "Great for personal notes, less great for very large team wikis — once you cross a few hundred pages the search and load times degrade..."
    }
    // ... 7 more entries
  ],
  "audit_log": "./audit/g2_notion_reviews_20260515_143022.json"
}
```

Action-log shape (in the audit file): a list of `{step, screenshot, action, reasoning}` entries — `navigate → wait_for_content → scroll → extract → return`.

### 8. QUALITY CHECK
- Cost gate ran and answered PROCEED with reason ✅
- Estimated step count + dollar cost stated before the script ✅
- Script is fully self-contained (imports, LLM init, task, harness, `__main__`) — no placeholders ✅
- Task string is specific to *this* URL and *this* extraction schema, not generic ✅
- `max_steps` set, `asyncio.wait_for` timeout set, audit log path set ✅
- CAPTCHA + loop fail-safes baked into task string ✅
- Return shape pinned to JSON with named keys ✅
- No credentials in the task string; env vars only ✅
- Observed-output stub shows the actual schema the script returns ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline ("here's how you'd build it") | Skill stopped at classification | Step 7 forbids shipping without a complete runnable script — produce all 8 sections fully written |
| Script has `{url}` / `{TICKER}` placeholders | Generic snippet pasted instead of input-specific code | Bake the user's actual URL and extraction schema directly into the `TASK` string |
| Agent loops on same page until `max_steps` exhausts | Task string lacks a finish condition or wandering bound | Append the "stuck on same page after 3 attempts → stop and report" clause; pin a JSON return schema |
| Cost blowout on JS-heavy site | No cost estimate, `max_steps` unlimited, or wrong tool entirely | Run the cost gate first; if 30+ navigation steps expected, use Playwright + selectors, not browser-agent |
| Credentials in audit log | Password embedded in task string | Never. Inject via `os.getenv` + Playwright `page.fill()` hook, never the agent prompt |
| Agent submits a form unexpectedly | Automation mode + headless=True + no confirm clause | Set `headless=False` and add "before submitting any form, output the filled values and wait for confirmation" |
| Agent stalls on CAPTCHA | No fail-safe in task string | Always include "if CAPTCHA appears, stop and return BLOCKED: captcha" |
| Return value is prose, not parseable | Task string didn't pin the schema | End every task string with "Return as a JSON object/array with keys [...]" |
| User got an `Agent(task=...)` boilerplate without a cost gate | Skill skipped Step 2 | The COST GATE section is mandatory — state the answer for *this* task, not generic |

---

## Quality check

- BRIEF, COST GATE, INSTALL, RUNNABLE SCRIPT, RUN HARNESS, SAFETY CONTROLS, OBSERVED OUTPUT, QUALITY CHECK — all present and fully written
- Cost-gate answer is specific to the user's URL and explains why no cheaper tool works
- Script is copy-paste runnable: no placeholders, no `{ }` left unfilled, env vars named, audit dir created
- `max_steps`, `asyncio.wait_for` timeout, and `save_conversation_path` are all set explicitly
- Task string contains: pinned start URL · named extraction schema · stopping clause · CAPTCHA fail-safe · loop fail-safe · return-shape pin
- `headless` choice matches the mode (automation → `False`, extraction/monitor → `True`)
- Observed-output stub matches the schema the task string asked for
- No credentials in the task string; env-var injection only

---

## Integration

**Standalone** — produces a complete runnable browser-agent package alone. Optionally:

- **Companion library:** `browser-agent-modes.md` (sibling skill) exposes reusable async functions for Modes A/B/C — `extract_competitor_data()`, `monitor_page()`, `automate_form_workflow()`. Useful when the user wants a library to call repeatedly instead of a one-off script. Not a dependency: this skill emits a self-contained script either way; the modes file is reference code for users who want to factor a runtime out of it.
- **Fed by:** `aeo-visibility-analyzer` (which surfaces target competitor URLs) · `topic-trend-research` (which surfaces SERPs worth monitoring) · `social-sentiment-monitor` (which surfaces brand-mention pages worth watching).
- **Feeds into:** `ldr-research-engine` (consumes scraped data as research input) · `content-research-brief` (consumes competitor feature/pricing data) · trading skills (consume price/options data from non-API financial sites) · `sentinel-defense` web-surface audits (consumes the read-only audit JSON).
