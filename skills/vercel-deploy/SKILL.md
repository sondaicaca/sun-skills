---
name: vercel-deploy
description: "Auto-detects framework, builds, secret-gates, uploads to Vercel, returns live preview URL with manifest."
---

# vercel-deploy

Turn a web project directory into a **live, shareable deployment package**: framework auto-detected, dependencies installed and built, tarball packaged with secrets excluded, uploaded to Vercel's claimable-deploy endpoint, and a delivery block containing the live preview URL, the 24-hour claim URL, build stats, and recommended next steps. Standalone — runs end-to-end from a project path without requiring any other skill.

> **Tier B — claude-sonnet.** Procedural execution with framework reasoning and one security-sensitive gate (secret exclusion). No financial reasoning.

**The job this skill exists to do well:** most "deploy" answers are thin because they hand back a URL with no provenance — the developer doesn't know which framework was detected, what was packaged, whether secrets leaked in, or what to do next. This skill is opinionated about *evidence*: every deployment ships with a manifest the user can audit (framework, build command, output dir, exclusion list, size, hash), the claim window is surfaced prominently with an expiry timestamp, and the next-step suggestions are concrete (custom domain, env vars, observability hook) — not "you might want to consider…". If the output could have been written without inspecting the actual project, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to ship a web project, get a preview/share link, publish a site, or "make this live" — including casual phrasings ("ship it", "put this online", "deploy and give me the link"). Also use it as the natural next step after a `react-best-practices` or `web-design-guidelines` audit.

**Don't use it** for: deploying backend-only services with no static or serverless frontend (→ a host-specific skill), redeploying an existing claimed Vercel project where the user already has a configured Vercel CLI session (→ `vercel-cli-redeploy`, if present, or run `vercel --prod` directly), or non-Vercel targets like Netlify, Cloudflare Pages, GitHub Pages (→ their respective deploy skills).

---

## TOOL SNAPSHOT (Vercel plan, Spend Management and the Cloudflare Pages status verified 2026-10-25; the rest verified 2026-10-28; perishable — re-verify quarterly)

**The 2026 three-box pattern:** frontend on serverless/static (Vercel · Cloudflare **Workers Static Assets**, not Pages) · backend on container platforms (Railway, Fly.io — Dockerized, roughly interchangeable: moving between them is DNS + env vars) · database on managed services. Vercel stays unmatched for Next.js DX; the recurring indie failure is **surprise serverless bills** → Railway's hard spend caps or Fly's fixed-size machines are the budget-bounded backends. Cloudflare Workers: free egress, ~global 182 ms RTT, but Durable Objects/KV are platform-specific primitives. **Vercel's Spend Management — CORRECTED 2026-09-13, the July reading is now backwards.** It is **enabled by DEFAULT on Pro**, with a default on-demand budget of **$200** per team (customisable) and notifications at 50% / 75% / 100% (SMS available at 100%). What stays OPT-IN is the *consequence*: auto-pausing deployments — and optionally ALL projects — when the hard limit is hit. So the correct warning is no longer 'there is no guardrail unless you turn it on' but **'there is a budget by default and it only ALERTS unless you also configure the pause'** — an alert at 3am does not stop the meter. The limit covers metered usage beyond plan credits; it excludes seats, Marketplace integrations and add-ons, which bill monthly regardless. Pro is a $20/month platform fee that includes 1 deploying seat and $20 of usage credit - the credit is per plan, not per seat; extra deploying seats are $20/month each, with no extra credit mentioned (vercel.com/docs/plans/pro-plan). **Still Pro-only: on Hobby/free none of this applies** — there the binding constraint is the free plan's own ceiling (see the 100-deploys/day cap), not a spend limit, so a free-plan project cannot be protected this way at all. **Cloudflare Pages is soft-superseded (2026-07-26):** Cloudflare says use Workers for new projects; Pages still works but receives no new features. Not deprecated, no EOL.

**Lock-in boundary:** containers and standard Postgres move freely; **lock-in lives in the proprietary primitives** — Durable Objects and Workers KV are the hard cases; Vercel ISR is softer (self-hostable via OpenNext, so the lock-in is economic, not architectural). Adopt those deliberately (priced as a reversibility decision), never by default scaffold.

## Workflow

**Step 1 — Lock the brief.** Collect: project_root, project_name, framework_override, environment. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing `project_name` — default to the slugified directory name and note it in the BRIEF. Never stall on `environment` — default to `preview` (claimable) and note the claim step in NEXT STEPS.

**Step 2 — Scan the project.** Read `package.json` and inspect the directory. Match against the framework map. If multiple frameworks plausibly match (e.g., Vite inside a Next.js monorepo) → ask which to deploy; **never auto-guess on ambiguity**. If no `package.json` and no `index.html` → halt with a clear ask.

**Step 3 — Plan the build.** Resolve build command, output directory, and node version from detection + any overrides. Decide whether to skip build (recent output dir present and user said "already built"). Write the plan into BUILD PLAN before running anything.

**Step 4 — Install and build.** Run the install command (npm/pnpm/bun per lockfile), then the build. After build, verify the output directory exists and contains at least one `.html` or `.js` file — empty output dir means a silent failure and must abort, not deploy.

**Step 5 — Package with secret-exclusion gate.** Build the tarball excluding `node_modules`, `.git`, all dotenv files (`.env*`), logs, and any path matching a secret pattern. Then `tar --list` the result and grep for `\.env`, `secret`, `credential`, `key.pem`, `id_rsa` — if any match, abort and report. Record SHA256 of the final tarball.

**Step 6 — Upload and capture.** POST to the Vercel claimable-deploy endpoint with the detected framework name and project name. Capture preview URL, claim URL, claim expiry timestamp, and any warnings the API returned. On HTTP error → surface the response body verbatim; do not synthesize a URL.

**Step 7 — Deliver and quality-check.** Render all six output sections fully. Run the quality check; if any line fails (missing manifest, claim URL buried, build verified but output empty, secret slipped through), fix before handing back. Never ship a deploy result that fails its own checklist.

---

## RUNTIME ADAPTERS (per `runtime-adapter-mandate` — added 2026-06-17)

Two adapters behind the one contract above; the brief picks the runtime, the workflow is unchanged.

- **Rung-4 — connected Vercel MCP (preferred when present):** if a Vercel connector is in-session, Step 6 calls
  `deploy_to_vercel` (account-authenticated → **no 24h claim window**, the deploy is owned immediately) and the skill
  gains `list_deployments`, `get_deployment_build_logs`, `get_runtime_logs`, `get_project` for the DEPLOY RESULT /
  NEXT STEPS evidence (real build + runtime logs, not just a URL). Refer to the tools by name, not a server-id prefix
  (e.g. `apps/sekai-study`), `git push` auto-deploys — do NOT also run `vercel --prod` from the app folder (doubles the path).
- **Rung-3 — public claimable endpoint (the fallback / `selfhost_exit`):** the existing no-auth POST to the
  claimable-deploy endpoint. Used when no Vercel connector is present. Degraded (24h claim window) but ships with zero
  account — this is the local-capable tier that keeps the skill EXEMPT-grade sovereign.

Same brief, same six output sections; only the upload adapter swaps. Improve the contract, not one adapter.

## Local floor (runtime-adapter)
Vercel's hosted deploy is the CEILING, not a dependency — the build (install + framework build + secret-gated tarball)
is already **fully local**. When no Vercel connector and no network are present, FLOOR: serve the verified build
output offline via a **local static server** (`python -m http.server <output_dir>`, or `npx serve`) so the developer
gets a live local URL, plus the same PACKAGE MANIFEST for a later self-hosted / `selfhost_exit` upload. Routed by
`capability_router.py` (probe → connected MCP → public claimable endpoint → degrade to local serve when offline).
Pattern: `runtime-adapter-mandate` + `local fallback`; cite `_tools/LOCAL-FLOOR.md`. Degraded output is honest (a
local-only preview, not a public URL), never a hard fail or a synthesized URL.

## Deploy craft

### Framework detection — read, don't guess

A wrong framework guess wastes the user's first deploy. The rule is: **dependencies in `package.json` decide**, not file names. A directory containing `next.config.js` but no `next` in deps is a misconfigured project, not a Next app — flag it.

| Detected dependency | Framework | Build command | Output dir | Node default |
|---|---|---|---|---|
| `next` | Next.js | `next build` | `.next` | 20 |
| `vite` (no `next`) | Vite | `vite build` | `dist` | 20 |
| `astro` | Astro | `astro build` | `dist` | 20 |
| `@remix-run/dev` | Remix | `remix build` | `build` | 20 |
| `nuxt` | Nuxt | `nuxt build` | `.output` | 20 |
| `@sveltejs/kit` | SvelteKit | `svelte-kit build` | `build` | 20 |
| `gatsby` | Gatsby | `gatsby build` | `public` | 18 |
| `react-scripts` | CRA | `react-scripts build` | `build` | 18 |
| (none, `index.html` at root) | Static | — | `.` | n/a |

When two of these match — e.g. `next` AND `vite` in the same `package.json` (common in monorepos) — **do not pick one**. Ask which to deploy, list both with their entry paths, and re-run Step 2 against the chosen subdir.

### The secret-exclusion gate — defense in depth

A single leaked `.env` in a public Vercel preview is a security incident. One layer is not enough; this skill uses three:

1. **Exclude by pattern in tar:** `--exclude='.env'`, `--exclude='.env.*'`, `--exclude='*.pem'`, `--exclude='id_rsa*'`, `--exclude='*.log'`.
2. **List-and-grep after pack:** `tar -tzf <tarball> | grep -E '\.env|secret|credential|\.pem|id_rsa'` — non-empty result is an abort, not a warning.
3. **Size sanity:** if the tarball is unexpectedly large (>50MB after exclusion), list files >5MB and report before upload — large unexpected files are often accidentally-included build caches or media that may also carry secrets.

The user's deploy is not blocked by paranoia; it is gated by *evidence*. Show the user what was excluded.

### Build verification — silent failure is the failure mode

`npm run build` can exit 0 with an empty output directory if a tsconfig path is wrong, a postbuild step deletes everything, or the build is misconfigured to write elsewhere. After build:

- Resolve the absolute output path.
- `find <output> -type f \( -name '*.html' -o -name '*.js' \)` must return ≥1 file.
- If 0 files: abort with the build log's last 40 lines and a hint to re-run with `--verbose` or check the build output path.

Never upload an empty tarball — it succeeds silently and produces a blank deployment.

### The claim window — surface it loudly

Claimable deployments are live immediately but expire in **24 hours** unless claimed to a Vercel account. The most common deploy-skill failure is burying this fact. Rules:

- The claim URL is in its own block in DEPLOY RESULT, not appended after the preview URL.
- Show an explicit expiry timestamp (`expires: 2026-05-16 14:32 UTC`) — not just "within 24 hours".
- NEXT STEPS leads with the claim action, before custom domain or env-var setup.

### Next steps — concrete, ordered, not a buffet

After a successful deploy, three things actually matter, in this order: claim the deployment, attach a custom domain (if user wants a non-vercel.app URL), wire env vars and observability. NEXT STEPS lists exactly these three with the command or click-path for each — not "you may want to consider…" filler.

---

## Output format

Always deliver all six sections, in this order. Never deliver an outline in place of the full package.

```
## DEPLOYMENT PACKAGE — [project name]

### 1. BRIEF
Project · Path · Framework (detected) · Environment · Project name (slug) · Build skipped? (y/n + why)

### 2. BUILD PLAN
Install command · Build command · Output dir · Node version · Any overrides applied (list)

### 3. PACKAGE MANIFEST
Tarball path · Size · SHA256 · Top-level entries packaged · Exclusion list applied · Secret-scan result (CLEAN | FOUND <list>)

### 4. DEPLOY RESULT
Preview URL (clearly labeled, live now)
Claim URL (separate block, expires <timestamp UTC>)
Build time · Bundle size · API warnings (if any) · Deployment ID

### 5. NEXT STEPS
1. Claim the deployment — <claim URL> — before <expiry timestamp>
2. Attach custom domain — exact path in Vercel dashboard or CLI command
3. Wire env vars + observability — list of env vars detected as missing/needed; pointer to langfuse-agent-observability hook

### 6. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"deploy my Next.js app and give me a shareable link"* — project_root: `~/projects/launchpad-site`, project_name: (default → `launchpad-site`), framework_override: auto, environment: preview.

## DEPLOYMENT PACKAGE — launchpad-site

### 1. BRIEF
Project: launchpad-site · Path: `~/projects/launchpad-site` · Framework (detected): **Next.js 14** (`next` 14.2.3 in dependencies, `next.config.mjs` present) · Environment: preview (claimable) · Project name (slug): `launchpad-site` (defaulted from directory name) · Build skipped: no (no recent `.next/` output found).

### 2. BUILD PLAN
- Install command: `pnpm install` (resolved from `pnpm-lock.yaml`)
- Build command: `pnpm next build` (default for Next.js detection)
- Output dir: `.next`
- Node version: 20
- Overrides applied: none

### 3. PACKAGE MANIFEST
- Tarball path: `/tmp/deploy-1747339920.tar.gz`
- Size: 14.7 MB
- SHA256: `7a3f1c89e2d54bb6a09f4711e3c5a8b2c1d97f0e6a4d8c7b3f2e1d09c8b7a564`
- Top-level entries packaged: `app/`, `components/`, `lib/`, `public/`, `.next/`, `package.json`, `pnpm-lock.yaml`, `next.config.mjs`, `tsconfig.json`, `README.md`
- Exclusion list applied: `node_modules/`, `.git/`, `.env`, `.env.local`, `.env.development`, `.env.production`, `*.pem`, `id_rsa*`, `*.log`, `.DS_Store`, `.vercel/`
- Secret-scan result: **CLEAN** — `tar -tzf` grep against `\.env|secret|credential|\.pem|id_rsa` returned 0 matches.
- Large-file sanity: 1 file >5MB (`public/hero.mp4` — 8.1 MB, expected media asset, kept).

### 4. DEPLOY RESULT

```
Preview URL:  https://launchpad-site-7q8z2k.vercel.app
              Live now. Share this link.

Claim URL:    https://vercel.com/claim-deployment?code=cdpl_8H4tQ2xRn7VbM3jF
              Expires: 2026-05-16 14:32 UTC (24h from now)
              Claim within this window or the deployment is permanently deleted.

Deployment ID: dpl_8H4tQ2xRn7VbM3jF
Build time:    47s
Bundle size:   2.3 MB gzipped (Next.js static + serverless)
API warnings:  none
```

### 5. NEXT STEPS

1. **Claim the deployment** — open `https://vercel.com/claim-deployment?code=cdpl_8H4tQ2xRn7VbM3jF` and sign in to (or create) your Vercel account **before 2026-05-16 14:32 UTC**. After claim, the URL stays live indefinitely and you can redeploy from CLI.
2. **Attach a custom domain** — once claimed, in the Vercel dashboard → Project → Settings → Domains → "Add Domain" → enter your domain → follow the DNS instructions Vercel returns (one A record or one CNAME). Or via CLI: `vercel domains add launchpad.example.com launchpad-site`.
3. **Wire env vars + observability** — your project references `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` (detected in `lib/supabase.ts`) but neither was set during build. Add both in Vercel → Settings → Environment Variables, then redeploy. To track deployment frequency and runtime errors, hand the deployment ID to `langfuse-agent-observability` — it will register this deploy as a trace boundary.

### 6. QUALITY CHECK
- Framework detected from `package.json` dependencies, not from filenames alone ✅
- Build plan written before any command executed ✅
- Install + build ran cleanly; output dir (`.next`) contains 47 files including `BUILD_ID` and JS chunks ✅
- Tarball excluded all dotenv files and ran a post-pack grep ✅
- Secret-scan result CLEAN before upload ✅
- Tarball SHA256 recorded ✅
- Preview URL and Claim URL in separate blocks ✅
- Claim expiry shown as an absolute UTC timestamp, not "within 24 hours" ✅
- NEXT STEPS leads with the claim action ✅
- All six sections fully written ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the build plan or after upload | Step 7 forbids shipping without all six sections fully written — the quality check is the gate |
| `.env` or secrets packaged into the tarball | Single-layer exclusion missed a file (e.g. `.env.production.local`) | Three-layer gate: exclude by pattern, list-and-grep after pack, abort on any match — never warn-and-continue |
| Wrong framework detected | Inferred from filename instead of `package.json` deps | Detection map keys on dependency names only; ambiguous matches halt and ask |
| Build "succeeds" but deployment is blank | `npm run build` exited 0 with empty output dir | Post-build verification: `find <output> -name '*.html' -o -name '*.js'` must return ≥1 file or abort with last 40 lines of build log |
| User loses the deployment to claim expiry | Claim URL buried after preview URL, expiry written as "24 hours" not a timestamp | Claim URL in its own block, absolute UTC expiry timestamp, NEXT STEPS leads with the claim action |
| Tarball over 50MB | `node_modules` accidentally included, or unexpected large assets | Exclusion list always lists `node_modules`; post-pack `find . -size +5M -not -path './node_modules/*'` reports large files before upload |
| Deploy URL returned but provenance is opaque | Manifest section skipped — no framework, no size, no SHA | PACKAGE MANIFEST is mandatory; user must be able to audit what shipped |
| API error swallowed, fake URL returned | Skill synthesized a URL after a failed POST | On HTTP error, surface the response body verbatim — never invent a URL |
| Generic NEXT STEPS ("you might want to consider a custom domain") | Filler instead of project-specific guidance | NEXT STEPS names env vars detected as missing, the user's actual project name in the CLI command, and exact dashboard paths |

---

## Quality check

- All six sections present and fully written (BRIEF, BUILD PLAN, PACKAGE MANIFEST, DEPLOY RESULT, NEXT STEPS, QUALITY CHECK)
- Framework detected from `package.json` dependencies, with the matching dep name cited in BRIEF
- Build plan written **before** install or build commands ran
- Output directory verified non-empty post-build (≥1 `.html` or `.js` file)
- Secret-scan result is `CLEAN` (or deploy was aborted)
- Tarball size and SHA256 both recorded in PACKAGE MANIFEST
- Preview URL and Claim URL appear in **separate** blocks within DEPLOY RESULT
- Claim expiry is an **absolute UTC timestamp**, not "within 24 hours"
- NEXT STEPS leads with the claim action and names the user's actual project specifics (env vars detected, project slug, etc.) — no generic filler
- No HTTP errors silently swallowed — any API warning is in DEPLOY RESULT verbatim

---

## Integration

**Standalone** — produces a complete deploy package alone. Optionally:
- Fed by: `react-best-practices` and `web-design-guidelines` audits (deploy is the natural next step once quality gates pass); `spec-driven-dev` (deploy a feature spec's reference implementation).
- Feeds into: `langfuse-agent-observability` (register the deployment ID as a trace boundary), custom-domain setup (manual via Vercel dashboard or `vercel domains add`), `cost-tracker` (record deploy event as a Vercel-tier cost line).
