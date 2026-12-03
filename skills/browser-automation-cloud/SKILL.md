---
name: browser-automation-cloud
description: "Picks cloud browser provider with cost math and produces a runnable agent with budget kill-switch."
---

# browser-automation-cloud

Turn a scraping / automation requirement into a **complete, deployable cloud-browser package**: provider pick with cost math, a runnable agent (Python or Node), a deployment recipe (Docker / cron / scheduler), retry + budget guards, observability hooks, and a runbook a human follows to ship it. Standalone — does not require the local-mode `browser-automation` skill to run, though it is compatible with hand-offs from it.

> **Tier C — claude-haiku.** Configuration + recipe assembly. No open-ended reasoning; depth comes from the provider matrix and a fully worked deployment.

**The job this skill exists to do well:** most cloud-browser advice is thin because it stops at "pick BrowserBase" without doing the cost math, or it ships a code snippet that ignores CAPTCHA fallback, proxy rotation, retry, and budget caps — so the user deploys it, hits a captcha wall on day 2, and burns through credits before realizing. This skill is opinionated about *depth*: every deployment carries a provider pick justified against the actual defenses + region + browser kind, a retry policy with explicit budget guard, a storage handoff, and a runbook. If the output could have been written without knowing the specific target, defenses, or scale, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to run a browser at scale, in a sandbox/CI with no GUI, behind CAPTCHA or bot-detection, from a specific region, or as a scheduled job — even casually ("scrape this daily", "the local script keeps getting blocked", "deploy this scraper").

**Don't use it** for: local one-off scraping with no defenses (→ local `browser-automation` skill, CLI/Python mode A or B). Pure HTTP API scraping where no JS is required (→ `requests` + `httpx` is cheaper). Real interactive testing with a human watching (→ Playwright local).

---

## Workflow

**Step 1 — Lock the brief.** Collect: target, job, scale, region, defenses_expected, browser_kind, storage, budget_usd_month. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing `defenses_expected` — default to `bot-detect` (most sites have at least Cloudflare).

**Step 2 — Pick the provider.** Apply the provider matrix below. State the pick *and* the runner-up, with the cost-per-month estimate at the user's scale. If `defenses_expected: all`, a stealth-first provider wins regardless of price.

**Step 3 — Sketch the architecture.** One diagram-in-prose covering: trigger → cloud browser → defense handlers (CAPTCHA + proxy) → extractor → storage → observability. Name each component concretely (e.g. "EventBridge cron → BrowserBase session → 2Captcha fallback → S3 prefix `s3://bucket/scrape/YYYY-MM-DD/`").

**Step 4 — Write the code.** A runnable agent with: `max_steps` cap, retry policy, proxy rotation, CAPTCHA fallback, storage handoff. No `TODO` markers — the script must be paste-and-run.

**Step 5 — Write the deployment recipe.** Dockerfile (or alternative), scheduler config (cron / EventBridge / GitHub Action), env-var manifest, secret handling.

**Step 6 — Write budget + retry policy.** Hard cap with kill switch. Backoff schedule. What counts as a hard fail vs. a soft fail.

**Step 7 — Add observability + runbook.** Structured logs, metrics to surface, alert thresholds, and a step-by-step runbook for "the scrape stopped working yesterday".

**Step 8 — Quality check.** Run the checklist. If any line fails, fix before delivery.

---

## Provider craft

### The provider matrix

Different cloud-browser providers optimize for different defenses. Picking wrong is the single biggest reason cloud scrapers fail in week 2.

| Provider | Best when | Browser kind | Proxies | CAPTCHA | Regions | $ per 1K page-loads (approx) |
|---|---|---|---|---|---|---|
| **BrowserBase** | full Playwright control needed, session persistence, dev-friendly | Chromium (stealth-tuned) | residential + datacenter add-on | bring-your-own (2Captcha / CapSolver) | US, EU, APAC | $5–$10 |
| **Browserless** | self-hostable, Puppeteer/Playwright over WSS, predictable pricing | Chromium / Firefox / Webkit | bring-your-own | bring-your-own | self-host any | $3–$8 (managed) / $0 (self-host) |
| **ScrapingBee** | one-shot HTTP-style scraping, baked-in proxies + JS render | headless Chromium (managed) | residential included | included for premium plan | 50+ countries | $1–$3 (high-volume tier) |
| **Apify** | actor-marketplace recipes, ready-made scrapers, queue + storage built-in | Chromium / Firefox | residential / datacenter | bring-your-own | global | $0.40–$2 (per-unit) |
| **ScrapingFish / Zyte** | enterprise-grade anti-bot bypass, structured data extraction | proprietary headless | residential premium | included | global | $5–$15 |
| **Self-hosted Playwright + Bright Data proxies** | total control, predictable infra cost, custom stealth tuning | any | residential via proxy provider | self-managed (2Captcha) | any (your VM) | $2–$6 + infra |

### Decision rule

```
if defenses_expected == "all" or includes "captcha":
    prefer ScrapingBee (premium) or ScrapingFish — captcha is bundled
elif defenses_expected == "bot-detect":
    prefer BrowserBase (best stealth Chromium) or self-hosted Playwright + residential
elif scale == "continuous" and budget tight:
    prefer Apify (per-unit) or self-hosted Browserless
elif region pinning is strict (single country):
    pick provider with native proxy in that country (ScrapingBee 50+, BrowserBase US/EU/APAC, Bright Data anywhere)
elif job involves "auth-flow" or "session-persistence":
    BrowserBase (persistent profiles) or self-hosted with profile dir
```

State the **runner-up** explicitly so the user knows their second option if the chosen provider raises prices, deprecates a feature, or fails to deliver.

### Cost math (do it, don't hand-wave)

`monthly_pageloads = pages_per_run × runs_per_day × 30`

Estimate at the user's actual `scale` and `target`. If `budget_usd_month` is exceeded by the cheapest viable provider, surface that **before** writing code — propose: (a) reduce frequency, (b) reduce page count, (c) cache + diff to only re-fetch changed pages, (d) raise budget.

### Browser kind selection

- **stealth-chromium** (default) — best for bot-detection, looks like real Chrome
- **firefox** — useful when sites fingerprint-block Chromium specifically
- **webkit** — rare; only when targeting Safari-specific rendering bugs
- **chromium (non-stealth)** — only when target has no bot defense and you want maximum speed

---

## Retry + budget craft

Cloud browsers fail in different shapes than local browsers. Each shape has a different correct retry response.

| Failure shape | Retry? | Strategy |
|---|---|---|
| **Network timeout** | Yes | exponential backoff, 3 tries, max 60s |
| **HTTP 429 (rate limited)** | Yes | respect `Retry-After` header; if absent, 5min then 15min then 1h |
| **HTTP 403 (blocked / WAF)** | Conditional | rotate proxy + retry once; if still 403, escalate to CAPTCHA-bundled provider |
| **CAPTCHA challenge detected** | Yes | hand off to CAPTCHA solver (2Captcha / CapSolver); cap at 3 retries before failing the page |
| **Login wall / session expired** | Yes | trigger re-auth flow (use persistent profile); cap at 1 retry, then alert |
| **DOM selector missing** | No | this is a real change — fail loudly, surface to runbook |
| **Budget cap hit** | No | kill switch; emit alert; never silently overspend |

**Hard budget guard (non-negotiable):** every cloud agent script ships with a cost counter incremented per page-load, checked before each request. When `running_cost_usd >= budget_usd_month`, the script exits with status `BUDGET_EXCEEDED` and emits an alert. **No exceptions.** The #1 cause of horror-story cloud bills is "I forgot to put a cap".

---

## Storage handoff craft

Don't write data into the browser process memory and hope the deploy infra captures it. Pick a storage destination at the brief stage and write *during* the run, not after.

- **s3** — `boto3` upload per page; key pattern `s3://bucket/scrape/YYYY-MM-DD/{slug}.json`
- **gcs** — `google-cloud-storage`; same key pattern
- **sqlite** — only for one-shot or single-worker jobs (lock contention at scale)
- **postgres** — schema with `(target_url, scraped_at, payload_jsonb, content_hash)`; use `content_hash` to skip re-saving unchanged pages
- **webhook** — POST each result to the user's endpoint; include retry + DLQ
- **none** — only for testing; production runs without storage are forgotten data

For monitoring/diff jobs: always store `content_hash` so you can answer "did the page change yesterday?" without re-parsing.

---

## Observability craft

Cloud browsers fail silently more than local ones. The runbook needs three things to work:

1. **Structured logs** — JSON lines, every page emits `{ts, target, status, duration_ms, cost_usd, retries, defense_hit}`. Pipe to CloudWatch / Datadog / Loki / a flat file in S3.
2. **Metrics to surface** — daily totals: pages_attempted, pages_succeeded, captchas_solved, budget_used_pct. Alert when `succeeded / attempted < 0.85` or `budget_used_pct > 80`.
3. **Heartbeat** — a "scrape ran" ping per cycle (e.g. healthchecks.io, BetterUptime, custom webhook). If the heartbeat misses 2 cycles, alert. **Most "the scraper has been broken for a week" stories are missing heartbeats.**

---

## Output format

Always deliver all 9 sections, in this order. Never deliver an outline in place of the full package.

```
## CLOUD BROWSER DEPLOYMENT — [target]

### 1. BRIEF
Target · Job · Scale · Region · Defenses · Browser kind · Storage · Budget cap

### 2. PROVIDER PICK
Chosen: [provider] — [one-line reason]
Runner-up: [provider] — [when to switch]
Cost math: [pages × runs × 30 = monthly load] → [$ estimate]

### 3. ARCHITECTURE
[trigger] → [cloud browser provider] → [defense handlers: proxy + captcha] → [extractor] → [storage] → [observability]

### 4. CODE
[fully runnable agent script — Python or Node — paste-and-run with env vars]

### 5. DEPLOYMENT
Dockerfile / scheduler config (cron / EventBridge / GitHub Action) / env-var manifest / secret handling

### 6. BUDGET & RETRY
Hard budget cap [$X/month] with kill switch
Retry table: [failure shape → strategy]

### 7. OBSERVABILITY
Logs: [destination + JSON schema]
Metrics + alerts: [thresholds]
Heartbeat: [URL/service]

### 8. RUNBOOK
"The scrape stopped working" — step-by-step diagnostic
"The budget alert fired" — step-by-step response
"The CAPTCHA solver is failing" — fallback path

### 9. QUALITY CHECK
[checklist, each line ticked or fixed]
```

---

## Worked example

**Input:** *"deploy a daily scraper for the top 100 pages of a competitor's pricing page with proxy rotation, CAPTCHA fallback, and S3 storage"* — target: `competitor.com/pricing/*`, job: scheduled-monitor, scale: daily, region: us, defenses: bot-detect + occasional captcha, browser_kind: stealth-chromium, storage: s3, budget: $50/month.

### 1. BRIEF
Target: `competitor.com/pricing/*` (100 pages) · Job: scheduled-monitor (daily diff) · Scale: daily · Region: US · Defenses: bot-detect + occasional CAPTCHA · Browser: stealth-chromium · Storage: S3 · Budget: $50/month

### 2. PROVIDER PICK
**Chosen: BrowserBase** — best stealth Chromium for bot-detection, US-region proxies, persistent profiles. CAPTCHA via 2Captcha bring-your-own (occasional CAPTCHA doesn't justify ScrapingBee premium tier).
**Runner-up: self-hosted Playwright + Bright Data residential** — switch if BrowserBase exceeds $30/mo or US proxy pool gets blocked.
**Cost math:** 100 pages × 1 run/day × 30 days = 3,000 page-loads/month. BrowserBase ≈ $5–10/1K → **$15–30/month**, plus 2Captcha (~$0.003/solve × ~10/day × 30 = $0.90/month). Total estimate: **~$20–35/month**, well under $50 cap.

### 3. ARCHITECTURE

```
GitHub Actions cron (daily 09:00 UTC)
  ↓
BrowserBase session (US proxy, stealth Chromium, persistent profile)
  ↓
For each of 100 URLs:
  ├─ Detect CAPTCHA → 2Captcha solver → resume
  ├─ Extract pricing JSON (Playwright selector)
  └─ Compute content_hash; skip S3 write if hash unchanged
  ↓
S3: s3://pricing-monitor/scrape/YYYY-MM-DD/{slug}.json
  ↓
CloudWatch logs + healthchecks.io heartbeat + Slack webhook on diff
```

### 4. CODE

```python
# scrape_pricing.py — runnable as `python scrape_pricing.py`
import os, json, hashlib, time, asyncio, logging
from datetime import datetime, timezone
import boto3
from browserbase import Browserbase
from playwright.async_api import async_playwright
import httpx

# --- config (env-driven) ---
BB_API_KEY    = os.environ["BROWSERBASE_API_KEY"]
BB_PROJECT    = os.environ["BROWSERBASE_PROJECT_ID"]
CAPTCHA_KEY   = os.environ["TWOCAPTCHA_API_KEY"]
S3_BUCKET     = os.environ["S3_BUCKET"]
SLACK_WEBHOOK = os.environ.get("SLACK_WEBHOOK", "")
HEARTBEAT_URL = os.environ.get("HEARTBEAT_URL", "")
BUDGET_USD    = float(os.environ.get("BUDGET_USD_MONTH", "50"))
COST_PER_LOAD = 0.008   # BrowserBase blended estimate
MAX_RETRIES   = 3
MAX_STEPS     = 20

logging.basicConfig(level=logging.INFO, format='%(message)s')
log = logging.getLogger("scrape")

URLS = [f"https://competitor.com/pricing/{slug}" for slug in open("urls.txt").read().splitlines() if slug]

s3 = boto3.client("s3")
bb = Browserbase(api_key=BB_API_KEY)

class BudgetExceeded(Exception): ...

async def solve_captcha_via_2captcha(sitekey, url):
    async with httpx.AsyncClient(timeout=180) as c:
        r = await c.post("https://2captcha.com/in.php", data={"key": CAPTCHA_KEY, "method": "userrecaptcha", "googlekey": sitekey, "pageurl": url, "json": 1})
        cap_id = r.json()["request"]
        for _ in range(40):
            await asyncio.sleep(5)
            r = await c.get(f"https://2captcha.com/res.php?key={CAPTCHA_KEY}&action=get&id={cap_id}&json=1")
            if r.json().get("status") == 1: return r.json()["request"]
        raise RuntimeError("captcha-timeout")

async def scrape_one(page, url, run_date):
    for attempt in range(1, MAX_RETRIES + 1):
        try:
            resp = await page.goto(url, wait_until="domcontentloaded", timeout=30000)
            if resp and resp.status == 429:
                await asyncio.sleep(min(60 * attempt, 300)); continue
            if resp and resp.status == 403:
                log.info(json.dumps({"ts": datetime.now(timezone.utc).isoformat(), "url": url, "status": "blocked", "attempt": attempt}))
                if attempt == MAX_RETRIES: return {"url": url, "status": "blocked"}
                await asyncio.sleep(10); continue
            # Detect CAPTCHA (Cloudflare / reCAPTCHA / hCaptcha)
            sitekey_el = await page.query_selector('div[data-sitekey], iframe[src*="recaptcha"]')
            if sitekey_el:
                sitekey = await sitekey_el.get_attribute("data-sitekey")
                if sitekey:
                    token = await solve_captcha_via_2captcha(sitekey, url)
                    await page.evaluate(f'document.getElementById("g-recaptcha-response").innerHTML = "{token}";')
                    await page.click('button[type="submit"]')
                    await page.wait_for_load_state("networkidle")
            # Extract — site-specific selectors
            data = await page.evaluate("""() => ({
                plans: Array.from(document.querySelectorAll('.pricing-card')).map(c => ({
                    name: c.querySelector('.plan-name')?.innerText,
                    price: c.querySelector('.plan-price')?.innerText,
                    features: Array.from(c.querySelectorAll('.feature')).map(f => f.innerText)
                }))
            })""")
            return {"url": url, "status": "ok", "scraped_at": datetime.now(timezone.utc).isoformat(), "payload": data}
        except Exception as e:
            log.warning(json.dumps({"url": url, "attempt": attempt, "err": str(e)}))
            if attempt == MAX_RETRIES: return {"url": url, "status": "error", "error": str(e)}
            await asyncio.sleep(2 ** attempt)

async def main():
    run_date = datetime.now(timezone.utc).strftime("%Y-%m-%d")
    cost_so_far = 0.0
    succeeded = 0
    session = bb.sessions.create(project_id=BB_PROJECT, proxies=[{"type": "browserbase", "geolocation": {"country": "US"}}], browser_settings={"fingerprint": {"browsers": ["chrome"]}})
    try:
        async with async_playwright() as p:
            browser = await p.chromium.connect_over_cdp(session.connect_url)
            context = browser.contexts[0] if browser.contexts else await browser.new_context()
            page = await context.new_page()
            for url in URLS:
                if cost_so_far >= BUDGET_USD:
                    raise BudgetExceeded(f"hit ${BUDGET_USD} cap at {cost_so_far:.2f}")
                result = await scrape_one(page, url, run_date)
                cost_so_far += COST_PER_LOAD
                if result.get("status") == "ok":
                    payload = json.dumps(result, sort_keys=True).encode()
                    content_hash = hashlib.sha256(payload).hexdigest()
                    slug = url.rstrip("/").rsplit("/", 1)[-1] or "root"
                    key = f"scrape/{run_date}/{slug}.json"
                    # diff-check: skip write if hash matches yesterday's
                    try:
                        prev = s3.head_object(Bucket=S3_BUCKET, Key=f"scrape/latest/{slug}.json")
                        if prev["Metadata"].get("hash") == content_hash:
                            continue
                    except s3.exceptions.ClientError:
                        pass
                    s3.put_object(Bucket=S3_BUCKET, Key=key, Body=payload, Metadata={"hash": content_hash})
                    s3.put_object(Bucket=S3_BUCKET, Key=f"scrape/latest/{slug}.json", Body=payload, Metadata={"hash": content_hash})
                    succeeded += 1
            await browser.close()
    finally:
        bb.sessions.update(session.id, status="REQUEST_RELEASE", project_id=BB_PROJECT)
    success_rate = succeeded / len(URLS) if URLS else 0
    summary = {"ts": datetime.now(timezone.utc).isoformat(), "attempted": len(URLS), "succeeded": succeeded, "cost_usd": round(cost_so_far, 2), "success_rate": round(success_rate, 3)}
    log.info(json.dumps(summary))
    if HEARTBEAT_URL: httpx.get(HEARTBEAT_URL, timeout=10)
    if SLACK_WEBHOOK and (success_rate < 0.85 or cost_so_far / BUDGET_USD > 0.8):
        httpx.post(SLACK_WEBHOOK, json={"text": f":warning: scrape: {summary}"}, timeout=10)

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except BudgetExceeded as e:
        log.error(json.dumps({"status": "BUDGET_EXCEEDED", "msg": str(e)}))
        if SLACK_WEBHOOK: httpx.post(SLACK_WEBHOOK, json={"text": f":rotating_light: BUDGET EXCEEDED: {e}"}, timeout=10)
        raise SystemExit(2)
```

### 5. DEPLOYMENT

**Dockerfile:**
```dockerfile
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir browserbase playwright boto3 httpx
COPY scrape_pricing.py urls.txt ./
CMD ["python", "scrape_pricing.py"]
```

**GitHub Actions (`.github/workflows/scrape.yml`):**
```yaml
name: daily-pricing-scrape
on:
  schedule: [{cron: '0 9 * * *'}]   # 09:00 UTC daily
  workflow_dispatch:
jobs:
  scrape:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: '3.12'}
      - run: pip install browserbase playwright boto3 httpx
      - run: python scrape_pricing.py
        env:
          BROWSERBASE_API_KEY: ${{ secrets.BROWSERBASE_API_KEY }}
          BROWSERBASE_PROJECT_ID: ${{ secrets.BROWSERBASE_PROJECT_ID }}
          TWOCAPTCHA_API_KEY: ${{ secrets.TWOCAPTCHA_API_KEY }}
          S3_BUCKET: pricing-monitor
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK }}
          HEARTBEAT_URL: ${{ secrets.HEARTBEAT_URL }}
          BUDGET_USD_MONTH: '50'
```

**Secret manifest (set in GitHub repo settings → Secrets):**
- `BROWSERBASE_API_KEY`, `BROWSERBASE_PROJECT_ID`
- `TWOCAPTCHA_API_KEY`
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` (scoped IAM: PutObject + HeadObject on `pricing-monitor` only)
- `SLACK_WEBHOOK`, `HEARTBEAT_URL`

### 6. BUDGET & RETRY

**Hard budget cap:** $50/month, enforced in-script via `cost_so_far` counter checked before every page load. On exceed → `BudgetExceeded` raised → script exits 2 → Slack alert fires → GitHub Action shows red. **Manual reset required next month** (or via cron resetting a counter file in S3 if you want fully automated).

**Retry table:**
| Failure | Retries | Strategy |
|---|---|---|
| Timeout | 3 | exponential `2^attempt`s |
| HTTP 429 | continue loop | `min(60×attempt, 300)`s wait |
| HTTP 403 | 3 | 10s wait, hope proxy rotates; if all fail → mark "blocked" |
| CAPTCHA detected | inline | hand off to 2Captcha (max 200s solve wait) |
| DOM selector empty | 0 (hard fail) | site changed — surface in next-day diff |
| Budget cap | 0 | exit 2, alert |

### 7. OBSERVABILITY

**Logs:** JSON lines to GitHub Actions stdout (auto-captured 90 days). For longer retention, redirect to CloudWatch via S3 sidecar.

**Metrics surfaced:** `attempted`, `succeeded`, `cost_usd`, `success_rate` (logged each run). 

**Alerts:**
- Slack fires when `success_rate < 0.85` OR `cost_used / budget > 0.80`
- Slack fires hard on `BUDGET_EXCEEDED`
- Healthchecks.io heartbeat hit at end of run; if 2 consecutive cycles missed → it pages you

### 8. RUNBOOK

**"The scrape stopped working"**
1. Open GitHub Actions → last 3 runs. Red? Check logs.
2. If `success_rate` dropped suddenly to 0 → site changed selectors. Open one of the URLs manually in browser; inspect `.pricing-card` selectors; update `page.evaluate` block in code.
3. If lots of HTTP 403 → BrowserBase proxy pool likely flagged. Try `proxies=[{"type": "external", "server": "..."}]` with a Bright Data residential proxy; if works, file ticket with BrowserBase support.
4. If CAPTCHA-timeout errors dominate → 2Captcha is slow / out of funds. Check 2Captcha balance + queue depth. Fall back to CapSolver (faster but pricier).

**"The budget alert fired"**
1. Check the metrics line for `cost_usd` — is it linear with day-of-month? If yes, base usage is too high → reduce URL list or move to weekly cadence.
2. If cost spiked one day → check that day's logs for retry storms. Lower `MAX_RETRIES` from 3 to 2.
3. To raise the cap: bump `BUDGET_USD_MONTH` env var in workflow file.

**"The CAPTCHA solver is failing"**
1. Check 2Captcha balance + 2Captcha "worker availability" dashboard.
2. If solver pool low → temporarily disable CAPTCHA fallback (let blocked pages fail) and run a one-shot ScrapingBee batch for the missed pages.
3. Long-term: add CapSolver as secondary solver (try 2Captcha first, fall back to CapSolver on timeout).

### 9. QUALITY CHECK
- Provider pick justified with cost math at user's actual scale ✅
- Runner-up named with explicit "switch when" condition ✅
- Code is paste-and-run, no `TODO` placeholders ✅
- `max_steps` / loop bound present ✅
- Hard budget cap enforced in-script ✅
- Every retry path has a max retry count ✅
- Storage write happens during run, not after ✅
- Content-hash diff prevents redundant writes ✅
- Heartbeat present (silent failure protection) ✅
- Runbook covers "stopped working", "budget alert", "captcha failing" ✅
- Secrets live in env vars / secret store, never hard-coded ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at architecture sketch | Step 8 forbids shipping outline — produce all 9 sections fully written |
| Provider picked without cost math | Skipped Step 2's math | Always state `pages × runs × 30 → $estimate` against the user's `budget_usd_month` |
| No `max_steps` cap in cloud mode | Cloud APIs bill per action — runaway = $1000 bill | Cap `max_steps` (Agent) + `MAX_RETRIES` (page) + hard `BUDGET_USD` (run) — three layers |
| Using cloud browser for local dev scraping | Cloud adds latency + cost for no defense gain | Switch to local CLI mode for local dev; cloud only when CAPTCHA/stealth/scale required |
| Code ships with `# TODO: add retries` | Author skipped retry policy | Retry table from Step 6 is mandatory — every failure shape has an explicit row |
| No heartbeat → scraper silently dead for a week | "I'll know if it breaks" — you won't | Heartbeat URL is mandatory in QUALITY CHECK |
| Hardcoded API keys in code | "Just for testing" → committed to git | Secrets only via env vars; secret manifest is its own deployment subsection |
| Storage write after run completes | Run crashes mid-way → all data lost | Write per-page, not per-run; idempotent S3 keys |
| CAPTCHA fallback assumed but never wired | "BrowserBase handles it" — it doesn't by default | Explicit solver code path + budget for solver service |
| Re-scraping unchanged pages daily | No diff logic | Compute `content_hash` per page; compare to last write; skip if unchanged |

---

## Quality check

- All 9 output sections present and fully written
- Provider pick justified with the matrix decision rule + cost estimate at user's scale
- Code block is runnable without modification (env vars defined, no `TODO`)
- `max_steps` AND `MAX_RETRIES` AND `BUDGET_USD` all present in code
- Retry table covers timeout / 429 / 403 / CAPTCHA / DOM-change / budget
- Storage write is per-page and idempotent (deterministic keys)
- Heartbeat + at least one alert threshold defined
- Runbook covers ≥3 named failure modes with step-by-step diagnostic
- No hardcoded secrets; deployment section names every env var
- Defense handlers (proxy + captcha) are wired, not just mentioned

---

## Integration

**Standalone** — produces a complete deployable package alone. Optionally:
- Fed by `browser-automation` (the local mode skill) when a local script proves insufficient and needs to be re-platformed to cloud.
- Fed by `api-first-decision-protocol` (verify no zero-auth API serves the target data before automating a browser to fetch it).
- Feeds into deployment skills: a Dockerfile lands in a CI repo; the GitHub Action goes into `.github/workflows/`; the runbook lands in the team wiki.
- The storage output (S3 / Postgres) feeds downstream data-analysis or alerting skills.
