---
name: browser-automation
description: "Picks Playwright/Puppeteer/Selenium and produces a complete runnable local script with rate-limit."
---

# browser-automation

Turn a one-line browser-automation goal into a **complete, runnable local script**: platform picked with reasons, full code (not a snippet), selector strategy, rate-limit + terms-of-service note, and run instructions. Output is a file a human saves and executes locally — never a sketch.

> **Tier B — claude-sonnet.** Code construction with library-specific tuning. No financial or security reasoning, but always emits the capability-vs-permission warning (terms of service, rate limits, PII).

**The job this skill exists to do well:** most browser-automation output is thin because the platform pick is hand-waved ("use Playwright"), the selectors are brittle (`div > div > span:nth-child(3)`), and the rate-limit / ToS layer is missing entirely. This skill is opinionated about *depth* — every script names its platform pick with a reason, uses resilient selectors with a fallback chain, honors per-domain rate limits, and ships with a kill-switch + ToS note. If the output could have been pasted from a generic tutorial, it failed.

---

## RUNTIME ADAPTERS (per `runtime-adapter-mandate` — added 2026-06-17)

The selector strategy + rate-limit + ethics craft is the owned spec; the browser RUNTIME is a swappable adapter, picked by `scale`:

- **Rung-4 — connected Claude-in-Chrome MCP (preferred for in-session, one-shot interactive):** when the goal is a live
  action this session (read a JS-rendered page, fill/submit a form, drive a UI with no dedicated MCP — Suno, a dashboard),
  use `navigate` → `get_page_text`/`read_page` → `find` → `form_input`/`computer` directly. DOM-aware and immediate;
  no script for the user to run. Tools by name (server-id prefix is session-specific). NB: per platform rules, web pages
  must be driven through Chrome MCP, not computer-use (browsers are read-tier there).
- **Rung-2 — runnable local Playwright/Puppeteer script (the fallback / sovereign tier, and the RIGHT pick for `scale` =
  recurring | parallel | headless):** the existing BROWSER_SCRIPT_PACKAGE. Portable, re-runnable, schedulable, and the
  only option for unattended/parallel jobs — keep it as the default whenever the task outlives the session.

Decision rule: in-session + one-shot + interactive → Chrome MCP; durable/recurring/parallel/portable → local script. Same goal/selector contract either way.

## When to use / when not to

**Use it** whenever the user wants to drive a real browser from code — scraping, form-fill, login, screenshot, end-to-end test, or LLM-agent navigation — even casually ("get the data off this page", "log into X and download Y", "test this checkout flow").

**Don't use it** for:
- Pure HTTP scraping where no JS rendering is needed → use `requests` / `httpx` directly (faster, no browser).
- Public-API equivalents → check `api-first-decision-protocol` first; if an API exists, use it.
- Cloud-scale stealth scraping (CAPTCHA, IP rotation, geo) → `browser-automation-cloud.md`.
- Visual regression / pixel-diff testing → dedicated tools (Percy, Chromatic).

---

## Workflow

**Step 1 — Lock the brief.** Collect: goal, target_url, platform_preference, mode, auth, scale. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `platform_preference` — default to `auto` and run the platform pick decision below.

**Step 2 — Capability vs. permission check.** Before writing a line of code, name (a) the target's terms of service / robots.txt status, (b) whether the data is public or behind auth, (c) the rate-limit envelope you will respect. If any of these are red, surface the warning to the user and stop until acknowledged.

**Step 3 — Pick the platform.** Apply the decision table below. State the pick + the one-line reason in the BRIEF.

**Step 4 — Design the selector strategy.** Pick resilient selectors before writing the script — text content > role/aria > stable test-id > CSS class > positional. Write a 2-deep fallback chain for each critical interaction.

**Step 5 — Write the full script.** Complete, runnable, with imports, setup, the core loop, teardown in a `try/finally`, and a kill-switch (max-pages or max-time). No `# rest is similar` stubs.

**Step 6 — Add run instructions + quality check.** Install command, run command, expected output. Then run the checklist; fix any failure before delivery.

---

## Platform pick (the depth principle)

Five real options. Pick by *job shape*, not by familiarity. State the pick + reason in the BRIEF.

| Platform | Best for | Avoid for | Install | Language |
|---|---|---|---|---|
| **Playwright** | Modern E2E, multi-browser (Chromium/Firefox/WebKit), auto-wait, network interception | Tiny one-off scrape (overkill) | `npm i -D @playwright/test` or `pip install playwright && playwright install` | TS/JS, Python, .NET, Java |
| **Puppeteer** | Chrome/Chromium-only scripting, PDF generation, headless screenshots | Cross-browser testing (Chrome only) | `npm i puppeteer` | TS/JS only |
| **Selenium** | Legacy stacks, Java/C#/Ruby shops, Grid for distributed runs | Greenfield Node/Python work (Playwright is faster and has auto-wait) | `pip install selenium` + matching driver | Java, Python, C#, Ruby, JS |
| **browser-use (Python)** | LLM-agent navigation — the agent decides what to click | Deterministic scripts (overkill; LLM cost) | `uv pip install browser-use && uvx browser-use install` | Python |
| **browser-use (CLI)** | One-shot ad-hoc — open, state, click, scrape in 3 commands | Repeatable production scripts | `npx @browser-use/cli` | shell |

**Decision rule:**
- `platform_preference: auto` + goal is **deterministic, repeatable** → **Playwright** (modern default).
- Existing codebase already uses one → match it (don't fragment the stack).
- Goal is **LLM decides what to do** → browser-use Python.
- Goal is **one-shot ad-hoc** the user will run once and discard → browser-use CLI.
- Goal is **PDF / screenshot only, Chrome OK** → Puppeteer (smaller deps than Playwright).
- Goal is **legacy stack, must match team** → Selenium.

### Headless vs headed

- **Headless** (default): faster, runs in CI, no GUI. Use for production and recurring jobs.
- **Headed**: visible browser. Use for (a) debugging, (b) sites with strict anti-bot that flag headless via `navigator.webdriver`, (c) auth flows that require interactive 2FA the first time.

Headless detection workaround: Playwright/Puppeteer both expose `--disable-blink-features=AutomationControlled` and a stealth plugin (`playwright-extra` + `puppeteer-extra-plugin-stealth`). Mention this only when the brief implies an anti-bot site.

---

## Selector strategy (the second depth principle)

The most common failure mode of generated browser scripts is **brittle selectors** that work today and break tomorrow. Order of preference:

1. **Role + accessible name** — `page.getByRole('button', { name: 'Submit' })`. Survives CSS refactors. Playwright/Puppeteer first-class.
2. **Visible text** — `page.getByText('Sign in')`. Survives DOM restructuring.
3. **Test id** — `[data-testid="login-form"]`. Only if the site already exposes them.
4. **Stable CSS class** — `.product-card__title`. Only if classes are BEM/semantic, not `.css-1a2b3c`.
5. **Positional / nth-child** — last resort. Always pair with a fallback.

**Fallback chain pattern:** for any critical interaction, write a 2-deep chain.

```ts
const submit = page.getByRole('button', { name: 'Submit' })
                 .or(page.getByText('Submit'))
                 .or(page.locator('button[type="submit"]'));
await submit.first().click();
```

**Wait strategy:**
- Prefer auto-wait (Playwright does this on every action; Puppeteer needs `waitForSelector`).
- Never `sleep(N)` for "the page to load" — wait on a specific element or network-idle.
- For SPA navigation, wait on a URL change *and* a stable element.

---

## Rate-limit + capability-vs-permission

A browser script that can do a thing is not the same as one that should. State three things in every script:

1. **Per-domain delay.** Default: 1–3s jitter between requests; slower if `robots.txt` declares a crawl-delay. Implement as `await page.waitForTimeout(1000 + Math.random()*2000)`.
2. **Hard cap.** Max pages or max minutes — a kill-switch so a loop bug doesn't run for hours.
3. **ToS note in the script header.** A one-line comment naming the target site's posture toward automation. If it's against ToS, the user is making the call, not the script.

**PII / credentials:** never paste real passwords into the script. Use env vars (`process.env.SITE_PASS` / `os.environ['SITE_PASS']`) and add a `.env.example` in the run instructions.

**Robots.txt:** for scraping, check `https://{domain}/robots.txt`. If the path you're hitting is `Disallow:`, surface that in the BRIEF before delivering the script.

---

## Auth patterns

| Mode | Pattern |
|---|---|
| **none** | No auth — straight navigation. |
| **cookie** | Load saved cookies: Playwright `browser.newContext({ storageState: 'auth.json' })`. Capture once via headed login + `context.storageState({ path: 'auth.json' })`. |
| **login-form** | Headed first run: navigate to login, fill credentials from env vars, save storageState. Subsequent runs reuse the state. |
| **profile** | Reuse a real Chrome profile already logged in: `browser-use --profile "Default" open <url>` or Playwright `chromium.launchPersistentContext('/path/to/profile')`. |

Never embed credentials in the script body. Always env vars + a `.env.example`.

---

## Parallel + sandboxed runs

**Parallel:** spawn N contexts inside ONE browser, not N browsers (memory). Playwright `browser.newContext()` per worker; wrap each in `try/finally` with `await context.close()`.

**Sandboxed / CI / no GUI:** headless + `--no-sandbox` (Docker), plus `xvfb-run` for headed-only sites. Or escalate to cloud (`browser-automation-cloud.md`).

```ts
const browser = await chromium.launch({ headless: true });
try {
  await Promise.all(urls.map(async (url) => {
    const context = await browser.newContext();
    try {
      const page = await context.newPage();
      await page.goto(url);
      // ... work
    } finally {
      await context.close();
    }
  }));
} finally {
  await browser.close();
}
```

---

## browser-use (LLM-agent + CLI) reference

When the brief picks `browser-use`, here is the canonical setup.

### CLI mode — fastest path, ~50ms per command, daemon persists across calls

```bash
browser-use doctor                                # setup check
browser-use open https://example.com
browser-use state                                 # → clickable elements with indices
browser-use click 5
browser-use input 3 "user@example.com"
browser-use keys "Enter"
browser-use screenshot result.png

# Chain when no intermediate parsing needed
browser-use input 5 "user@email.com" && browser-use input 6 "password" && browser-use click 7

# Extraction
browser-use get text 12
browser-use eval "document.title"
browser-use get html --selector "main"

# Auth via real Chrome profile
browser-use profile list
browser-use --profile "Default" open https://github.com

# Cleanup
browser-use close
```

Rules: always `state` before `click` (indices change after navigation); `browser-use close` then retry on any failure; `--headed` flag to debug.

### Python library — LLM-driven agents

```python
from browser_use import Agent, ChatBrowserUse, Browser
import asyncio

async def main():
    agent = Agent(
        task="Go to Hacker News and return the top 3 post titles",
        llm=ChatBrowserUse(),
    )
    history = await agent.run(max_steps=20)
    print(history.final_result())

asyncio.run(main())
```

Key `Agent` params: `flash_mode=True` (skip LLM thinking), `sensitive_data={"x_user": "..."}` (LLM sees placeholder), `use_vision=False` (no screenshots, cheaper), `fallback_llm=ChatAnthropic(...)`, `generate_gif=True`.

Persistent session for follow-ups:
```python
browser = Browser(keep_alive=True)
await browser.start()
agent = Agent(task="Login to GitHub", llm=ChatBrowserUse(), browser=browser)
await agent.run()
agent.add_new_task("Star the browser-use repository")
await agent.run()
await browser.close()
```

Sensitive credentials (never paste raw to LLM):
```python
agent = Agent(
    task="Login to mysite.com with my credentials",
    llm=ChatBrowserUse(),
    sensitive_data={"x_user": "alice@example.com", "x_pass": "s3cret"},
    browser=Browser(allowed_domains=["*.mysite.com"]),
)
```

---

## Output format

Always deliver all seven sections, in this order. Never deliver an outline in place of the full package.

```
## BROWSER AUTOMATION PACKAGE — [title]

### 1. BRIEF
Goal · Target URL · Platform pick (+ one-line reason) · Mode (headless/headed) · Auth · Scale

### 2. PLATFORM PICK
[Platform name + the decision-rule line that justifies it]
[Capability-vs-permission note: robots.txt status, ToS posture, PII flag]

### 3. SCRIPT
[Full runnable script — imports, setup, core loop, teardown in try/finally, kill-switch.
 No stubs, no "rest similar" elision.]

### 4. SELECTOR STRATEGY
[For each critical interaction: chosen selector + 1-2 fallback selectors + wait strategy.]

### 5. RATE-LIMIT + ETHICS
Per-domain delay · Hard cap (max-pages or max-minutes) · ToS one-liner · PII handling note

### 6. RUN INSTRUCTIONS
[Install command(s), env-var setup (.env.example contents), run command, expected output, kill switch (Ctrl+C / SIGTERM behavior)]

### 7. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"write a playwright script to scrape the top 10 Hacker News titles + scores and save to a CSV"* — goal: scrape top 10 HN posts, target_url: https://news.ycombinator.com, platform_preference: playwright (explicit), mode: headless, auth: none, scale: one-shot.

### 1. BRIEF
Goal: scrape top 10 Hacker News post titles + scores → CSV · Target URL: https://news.ycombinator.com · Platform pick: **Playwright (Python)** — modern default, auto-wait removes flake on the score elements · Mode: headless · Auth: none · Scale: one-shot

### 2. PLATFORM PICK
**Playwright (Python).** Deterministic repeatable scrape with auto-wait on dynamic score elements. Puppeteer would also work but Python is the user's likely env for the CSV step. browser-use (CLI) would be overkill for a one-shot pipe-to-file but acceptable; Playwright wins for explicit selector control here.

Capability vs. permission:
- `robots.txt` (https://news.ycombinator.com/robots.txt): allows `/` for all user-agents, disallows `/x?fnid=`. Our target path `/` is permitted.
- ToS posture: HN tolerates polite scraping; the unofficial Firebase API at https://hacker-news.firebaseio.com is the API-first alternative — surface to user as a faster option.
- PII: none — public titles + public scores.

### 3. SCRIPT

```python
"""
hn_scrape.py — scrape top 10 Hacker News titles + scores to CSV.

Capability-vs-permission note:
  HN robots.txt allows the homepage. An official-ish API exists at
  https://hacker-news.firebaseio.com — prefer that for production use.
  This script is a one-shot Playwright demo.

Run:
  uv pip install playwright pandas
  playwright install chromium
  python hn_scrape.py
"""

import asyncio
import csv
import sys
from pathlib import Path
from playwright.async_api import async_playwright, TimeoutError as PWTimeout

OUTPUT = Path("hn_top10.csv")
MAX_RUN_SECONDS = 60          # kill-switch
PER_REQUEST_DELAY_MS = 1500   # politeness

async def scrape() -> list[dict]:
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        try:
            context = await browser.new_context(
                user_agent=(
                    "Mozilla/5.0 (compatible; hn-demo-scraper/1.0; "
                    "+https://example.com/contact)"
                ),
            )
            page = await context.new_page()
            await page.goto("https://news.ycombinator.com", wait_until="domcontentloaded")

            # Wait on the structural anchor, not a sleep.
            await page.locator("tr.athing").first.wait_for(timeout=10_000)

            # Selector strategy: primary = stable HN class .athing rows;
            # fallback = role-based; second fallback = positional.
            rows = page.locator("tr.athing")
            count = min(await rows.count(), 10)

            results: list[dict] = []
            for i in range(count):
                row = rows.nth(i)

                # Title — primary: .titleline > a ; fallback: getByRole link inside row.
                title_loc = row.locator(".titleline > a").first
                try:
                    title = (await title_loc.inner_text(timeout=3_000)).strip()
                    url = await title_loc.get_attribute("href")
                except PWTimeout:
                    link = row.get_by_role("link").first
                    title = (await link.inner_text()).strip()
                    url = await link.get_attribute("href")

                # Score lives in the NEXT sibling row's .score element.
                # Some posts (jobs) have no score — handle gracefully.
                score_row = page.locator(f"tr.athing#{await row.get_attribute('id')} + tr")
                score_loc = score_row.locator(".score").first
                try:
                    score_text = await score_loc.inner_text(timeout=1_500)
                    score = int(score_text.split()[0])
                except (PWTimeout, ValueError):
                    score = None  # job post or hidden score

                results.append({"rank": i + 1, "title": title, "url": url, "score": score})

                # Per-request politeness (even within one page render this is light).
                await page.wait_for_timeout(PER_REQUEST_DELAY_MS // 10)

            return results
        finally:
            await browser.close()

def write_csv(rows: list[dict]) -> None:
    with OUTPUT.open("w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["rank", "title", "url", "score"])
        writer.writeheader()
        writer.writerows(rows)

async def main() -> int:
    try:
        rows = await asyncio.wait_for(scrape(), timeout=MAX_RUN_SECONDS)
    except asyncio.TimeoutError:
        print(f"Killed: exceeded {MAX_RUN_SECONDS}s budget", file=sys.stderr)
        return 2
    write_csv(rows)
    print(f"Wrote {len(rows)} rows to {OUTPUT.resolve()}")
    return 0

if __name__ == "__main__":
    raise SystemExit(asyncio.run(main()))
```

### 4. SELECTOR STRATEGY

| Element | Primary | Fallback | Wait |
|---|---|---|---|
| Post row | `tr.athing` | role=row inside main table | `.first.wait_for(timeout=10_000)` |
| Title link | `.titleline > a` | `row.get_by_role("link").first` | inner_text timeout 3s |
| Score | `tr.athing#{id} + tr .score` | (none — score is genuinely absent on job posts) | inner_text timeout 1.5s → None on miss |

No `sleep()` calls. Page load waits on `domcontentloaded` + first-row presence. Per-action waits are bounded by `timeout=` in the locator action itself.

### 5. RATE-LIMIT + ETHICS
- Per-domain delay: 150ms between row reads (all within one page render — negligible load on HN).
- Hard cap: `MAX_RUN_SECONDS = 60` — `asyncio.wait_for` enforces; exits with code 2 if exceeded.
- ToS one-liner: HN robots.txt allows `/`; for repeat / production use, switch to the Firebase HN API.
- PII handling: none collected (public titles + scores only). No credentials, no cookies, no auth.
- User-Agent identifies the script + contact path — never spoof a real browser silently.

### 6. RUN INSTRUCTIONS

```bash
# Install
uv pip install playwright pandas    # pandas optional — only csv stdlib used
playwright install chromium         # ~120MB download, one-time

# Run
python hn_scrape.py

# Expected output
# Wrote 10 rows to /abs/path/hn_top10.csv
```

`.env.example`: none required (no auth).

Kill switch: Ctrl+C sends SIGINT → `asyncio` cancels → `finally: browser.close()` runs → no orphan Chromium. Hard timeout at 60s also terminates cleanly.

### 7. QUALITY CHECK
- Platform pick stated with one-line reason ✅
- robots.txt / ToS checked and surfaced ✅
- Full runnable script — no stubs, no elision ✅
- Try/finally around browser; context closes on every path ✅
- Kill-switch present (`MAX_RUN_SECONDS`) ✅
- Selectors have fallback chain on the load-bearing element ✅
- No `sleep()` for page-load — waits on element or network ✅
- No raw credentials in script body (none needed here) ✅
- Per-domain delay present ✅
- Run instructions include install + run + expected output ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full runnable script | Skill stopped at platform pick | Step 6 forbids shipping an outline — every script ships complete with imports, teardown, kill-switch |
| Platform pick is hand-waved ("use Playwright") | Decision rule skipped | State the pick + the matching row from the decision table in the BRIEF |
| Brittle selectors (`div > div > span:nth-child(3)`) | Reached for CSS descent first | Order: role+name → text → test-id → stable class → positional; always a fallback on critical interactions |
| `state` skipped before `click` (browser-use) | Stale or guessed index | Indices reset on every navigation — always `state` after page load or URL change |
| Raw credentials in `task=` string or script body | LLM logs it, conversation history stores it, it leaks | `sensitive_data={"x_key": value}` for LLM; env vars + `.env.example` for scripts |
| No `browser.close()` in parallel runs | Forgot `try/finally` | Every `Browser()` and `Context` wrapped in try/finally — Chromium processes accumulate fast |
| Cloud sessions left running | Manual `sessions.create()` with no `sessions.stop()` | Use auto-created sessions (`client.run()`) for fire-and-forget; pair every manual create with a stop |
| Wrong mode for the task | Python lib for a 3-command scrape, or CLI for a 12-step LLM-reasoning flow | Consult the platform-pick decision rule before writing code |
| `sleep(5)` instead of `waitForSelector` | "Wait for page to load" instinct | Wait on a specific element or `wait_until="networkidle"` — never time-based |
| No rate-limit, no kill-switch | Loop bug runs for hours on someone else's server | Per-domain delay + max-pages or max-minutes cap, always |
| ToS not mentioned | Capability-vs-permission step skipped | BRIEF must name the target's robots.txt + ToS posture before delivering the script |
| Headless detected on anti-bot site | Default headless flags leak `navigator.webdriver` | Switch to headed for first capture or use `playwright-extra` + stealth plugin |

---

## Quality check

- BRIEF names goal, target, platform pick + reason, mode, auth, scale ✅
- robots.txt / ToS posture stated before script ✅
- Full script delivered — imports, setup, core loop, try/finally teardown, kill-switch — no stubs ✅
- Every critical interaction has a primary + fallback selector ✅
- No `sleep()` for page load — explicit element or network wait ✅
- Per-domain delay present and tunable ✅
- Hard cap (max-pages or max-time) present ✅
- No raw credentials in script body — env vars + `.env.example` if auth needed ✅
- Run instructions include install, run, expected output, kill-switch behavior ✅

---

## Integration

**Standalone** — produces a complete, runnable script alone. Optionally:
- Fed by: `api-first-decision-protocol` (call this first — if an API exists, this skill should not be invoked).
- Feeds into: `browser-automation-cloud.md` (escalation path for stealth, geo, CAPTCHA, scale); `pytest` / `playwright/test` runners if the script is an E2E test; `parallel-subagent-dispatcher` for fan-out across many URLs.
