---
name: varlock-secrets-shield
description: "Typed env schema, config loader, CI patch, and phased rollout plan for varlock secret governance."
---

# varlock-secrets-shield

Turn a naked-dotenv project into a **typed, validated, fail-fast varlock setup** with zero deploy breakage: a complete `.env.schema`, a runtime config loader that fails closed on missing or malformed env, a CI patch that injects secrets without leaking them to logs, runtime redaction guards, and a phased rollout plan that can be reverted at any step.

> **Runtime-agnostic** — output is a portable VARLOCK_MIGRATION_PACKAGE usable with any LLM including a local model (Ollama/LM-Studio); no hosted dependency (varlock is a **local CLI/library** and the package is authored **offline** over the project's own `.env*` files).

> **Tier B — claude-sonnet.** Configuration craft + migration safety. Tier A is reserved for active-trading or live-incident security; this is preventive hardening.

**The job this skill exists to do well:** most "secret hygiene" advice is generic ("don't commit .env, use a vault") and most migrations break deploys because the new validator rejects a variable the old code silently tolerated. This skill is opinionated about *depth* — every variable in the project's actual `.env*` files is classified (secret · config · feature-flag · derived), typed (string · int · url · enum · base64 · pem), and wired with an explicit `required` / `default` / `sensitive` decision; the CI patch and rollout plan exist specifically so the migration ships in a green build. If the output could have been written without reading the project's actual env files, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to: introduce varlock to a project, replace ad-hoc `process.env.X` access with a typed config object, stop secrets leaking into CI logs, validate env at container start, write an `.env.schema` (or `.env.example` upgrade), or audit-then-fix an existing varlock config that drifted. Trigger on casual phrasings too: *"my env is a mess"*, *"validate env at boot"*, *"type my dotenv"*.

**Don't use it** for: live secret rotation (→ `secret-vault` rotation flow), scanning a codebase for already-committed secrets (→ `gitleaks-scan` / `trufflehog-scan`), or designing a vault topology from scratch (→ `secret-store-architecture`). This skill assumes secrets *already live somewhere* and the job is to safely consume them.

---

## Workflow

**Step 1 — Lock the brief.** Collect: `project_path`, `language`, `runtime`, `ci_provider`, `current_env_files`, `secret_store`. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `secret_store` — default to `gh-secrets` and note it; never stall on `current_env_files` — instruct the user to run `ls -la .env*` and paste, or proceed with `.env` + `.env.example` as the assumed pair.

**Step 2 — Inventory and classify.** For every variable found across all `.env*` files, classify it on four axes (kind, type, scope, sensitivity) before designing any schema. Variables the project *uses* but does not currently declare (found by grepping `process.env.` / `os.environ` / `os.Getenv` / `ENV[` / `env::var`) are listed as **undeclared-but-used** — these are the silent landmines a migration usually trips on.

**Step 3 — Draft `.env.schema`.** Apply the schema craft rules below. Every variable gets `@type`, `@required`, `@sensitive`, `@docs`; every secret gets `@sensitive=true`; every URL/port gets a real type, not `string`.

**Step 4 — Write the config loader.** Language-specific. The loader is the *only* code path that touches env. Boot fails closed on validation failure — never log the value, only the variable name and the violated rule.

**Step 5 — Patch CI/CD.** Inject secrets via the CI provider's masking primitive (never `echo`). Add a `varlock load --check` step that runs before build, so a missing secret fails the *config* stage, not the *deploy* stage. Add the redaction filter for build logs.

**Step 6 — Add runtime guards.** Stdout/stderr redaction wrapper for the runtime (`varlock exec` or equivalent), plus a health endpoint that reports schema version and validation status without revealing values.

**Step 7 — Write the rollout plan.** Strictly phased: shadow → soft-enforce → hard-enforce → cleanup. Each phase is independently revertible. Phase 1 ships with `VARLOCK_MODE=warn` so the new validator only logs violations; only after a clean canary do we flip to `enforce`.

**Step 8 — Quality check.** Run the checklist. If any line fails, fix it before delivery — never ship a migration package whose own checklist fails.

---

## Schema craft (.env.schema)

### Classify every variable on four axes

A schema entry that does not answer all four is incomplete. Generic "string" schemas are why migrations break.

| Axis | Values | Why it matters |
|---|---|---|
| **Kind** | `secret` · `config` · `feature-flag` · `derived` | Secrets get masked + sensitive treatment; derived values are computed from others and never set directly |
| **Type** | `string` · `int` · `float` · `bool` · `url` · `email` · `port` · `enum(a\|b\|c)` · `base64` · `pem` · `json` · `duration(ms\|s\|m)` | A `port` typed as `string` lets `"abc"` through; a `url` typed as `string` lets `"localhost"` (no scheme) through |
| **Scope** | `build-time` · `runtime` · `both` | Build-time leaks into the image and is hard to rotate; runtime is safer for secrets |
| **Sensitivity** | `sensitive=true` (masked in logs) · `sensitive=false` | A non-sensitive flag wrongly marked sensitive becomes un-debuggable; a sensitive value wrongly marked non-sensitive ends up in stdout |

### The `.env.schema` format (varlock decorator syntax)

```bash
# --- API keys (secrets, runtime only) ---
# @type=string @required @sensitive=true @docs="Stripe live secret; rotate quarterly"
STRIPE_SECRET_KEY=

# --- service config (runtime, non-sensitive) ---
# @type=url @required @docs="Primary Postgres URL; must include sslmode=require in prod"
DATABASE_URL=

# @type=enum(development|staging|production) @required @default=development
NODE_ENV=development

# @type=port @required @default=3000
PORT=3000

# --- feature flags (runtime, non-sensitive, may be empty) ---
# @type=bool @default=false @docs="Enables the new checkout flow"
FEATURE_NEW_CHECKOUT=false

# --- derived (do NOT set directly) ---
# @type=url @derived="https://${PUBLIC_HOST}/api"
API_BASE_URL=
```

Every comment block above a variable IS its schema. No separate JSON. The file is the source of truth and it is committed to the repo (values stay empty/example).

### Required vs default — the rule

- `@required` with **no default** = boot fails if missing. Use for true secrets and for environment-specific URLs.
- `@required` **with default** = use only when the default is genuinely safe in every environment (e.g. `PORT=3000` for a dev container).
- **No `@required`** = optional; loader exposes `undefined` / `None`. Document why a variable is allowed to be absent.

Never use a `@default` that is a production credential. Defaults are for local dev or for benign config.

### The naming discipline

Group by prefix (`STRIPE_*`, `AWS_*`, `DB_*`). Prefix tells the loader which redaction list a value belongs to and lets the schema scan find "things named `*_SECRET` / `*_KEY` / `*_TOKEN` / `*_PASSWORD`" that someone forgot to mark `@sensitive=true`.

---

## Config loader craft

### One choke point — that is the entire point

After this migration, **no other code path** reads `process.env.X` / `os.environ["X"]` directly. Greppable enforcement (`rg "process\.env\." -g "!src/config.ts"` returns nothing) is the test. The loader is imported once at the entrypoint, validates against `.env.schema`, and exposes a typed object.

### Fail-closed boot

If validation fails:
1. Log **variable name + violated rule**, never the value.
2. Exit non-zero immediately. No partial boot, no "warnings only" in production.
3. In `VARLOCK_MODE=warn` (rollout Phase 1), log but continue — and a metric must be emitted so the warnings are visible.

### Never log the value

The logger receives a `LoadResult` that already redacts. The application's standard logger is wrapped with a filter that replaces any value matching a sensitive variable's content with `[REDACTED:VAR_NAME]`. The filter list comes from the schema, not from a hard-coded denylist — schema is the source of truth.

### Language-specific patterns

| Language | Loader | Idiomatic shape |
|---|---|---|
| **Node** | `varlock` npm package, ESM import | `export const config = await loadEnv({ schema: '.env.schema' })` — typed via generated `.d.ts` |
| **Python** | `varlock-py` (or `pydantic-settings` with the schema as ground truth) | `class Settings(BaseSettings): ...` generated from `.env.schema` |
| **Go** | `varlock` CLI emits a Go struct; import the struct | `cfg := config.MustLoad()` — panics on validation failure |
| **Rust** | `figment` / `envy` + a build-script that reads `.env.schema` | `Config::from_env()?` — `?` bubbles validation error |
| **Ruby** | `dry-system` + ENV schema YAML generated from `.env.schema` | `App.config.fetch(:stripe_secret_key)` |

The schema file is universal; only the loader is language-specific.

---

## CI/CD craft

### The three things that always go wrong in CI

1. **`echo $SECRET` in a debug step** — the value lands in build logs. Fix: replace `echo` with `varlock mask $SECRET` or use the provider's mask primitive (`::add-mask::` in GitHub Actions).
2. **Missing secret discovered at deploy, not at config** — fix: run `varlock load --check` as the *first* job. A red config job is cheap; a red deploy job after 12 minutes is expensive.
3. **Secret needed at build-time bakes into the image** — fix: split `build-time` vs `runtime` scope in the schema, and pass only `runtime` secrets through the deployment env, not the image layer.

### GitHub Actions pattern

```yaml
jobs:
  config-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dmno-dev/setup-varlock@v1
      - name: Mask secrets in logs
        run: |
          echo "::add-mask::${{ secrets.STRIPE_SECRET_KEY }}"
          echo "::add-mask::${{ secrets.DATABASE_URL }}"
      - name: Validate env against schema
        env:
          STRIPE_SECRET_KEY: ${{ secrets.STRIPE_SECRET_KEY }}
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          NODE_ENV: production
        run: varlock load --check --schema .env.schema

  build:
    needs: config-check     # never build if config is broken
    runs-on: ubuntu-latest
    ...
```

### Other providers — same shape

| Provider | Mask primitive | Validate step |
|---|---|---|
| GitLab CI | masked variables in project settings + `protected: true` | `varlock load --check` job before `build` stage |
| CircleCI | `context` with masked env vars | `varlock load --check` in a config job that gates the build job |
| Jenkins | `withCredentials([...])` block | `sh 'varlock load --check'` inside the credentials block |

---

## Runtime craft

### `varlock exec` (or equivalent) wraps the process

`varlock exec -- node ./dist/server.js` runs the server with stdout/stderr filtered through the schema's sensitivity list. Anything matching a `@sensitive=true` value is replaced with `[REDACTED:VAR_NAME]` *before* it leaves the process. This is the safety net for the inevitable third-party library that prints a config blob.

### Health endpoint that reveals nothing

```
GET /healthz/config
→ {
  schema_version: "2026-05-15",
  validated_at: "2026-05-15T12:00:00Z",
  status: "ok",
  variables_loaded: 17,
  sensitive_count: 6
}
```

Never return values. Never return the schema file's contents. The endpoint exists so an SRE can confirm "this pod did successfully validate" without granting access to the values themselves.

---

## Output format

Always deliver all eight sections, in this order. Never deliver an outline in place of the full package.

```
## VARLOCK MIGRATION PACKAGE — [project name]

### 1. BRIEF
project_path · language · runtime · ci_provider · secret_store · current_env_files

### 2. INVENTORY
| Variable | Kind | Type | Scope | Sensitive | Source today | Notes |
(every variable from .env* AND every undeclared-but-used var found by grep)

### 3. .ENV.SCHEMA
(complete file, every variable with @type @required @sensitive @docs)

### 4. CONFIG LOADER
(complete loader file in the project's language, single choke point, fail-closed)

### 5. CI/CD PATCH
(complete .github/workflows/ snippet or equivalent, with mask + config-check)

### 6. RUNTIME GUARDS
(varlock exec wrapper · health endpoint · log redaction filter)

### 7. ROLLOUT PLAN
Phase 0: shadow (no enforcement, schema committed, CI runs in warn)
Phase 1: soft-enforce (VARLOCK_MODE=warn in prod, metric emitted)
Phase 2: hard-enforce (VARLOCK_MODE=enforce, boot fails closed)
Phase 3: cleanup (delete legacy .env.example, remove direct env reads)
(each phase: trigger to advance, rollback path, success metric)

### 8. QUALITY CHECK
(the checklist below, each line ticked or fixed)
```

---

## Worked example

**Input:** *"set up varlock for a node + docker project deployed on github-actions, current files are .env and .env.production, secrets live in github-actions secrets"* — language: node, runtime: docker, ci_provider: github-actions, current_env_files: [`.env`, `.env.production`], secret_store: gh-secrets.

### 1. BRIEF
project_path: `./` · language: node (TypeScript, ESM) · runtime: docker (multi-stage) · ci_provider: github-actions · secret_store: gh-secrets · current_env_files: `.env`, `.env.production`

### 2. INVENTORY

| Variable | Kind | Type | Scope | Sensitive | Source today | Notes |
|---|---|---|---|---|---|---|
| `NODE_ENV` | config | enum(development\|staging\|production) | both | no | both files | safe default `development` |
| `PORT` | config | port | runtime | no | `.env` only | default 3000 |
| `DATABASE_URL` | secret | url | runtime | yes | `.env.production` only | local uses sqlite path — fix below |
| `STRIPE_SECRET_KEY` | secret | string | runtime | yes | `.env.production` only | live key; rotate quarterly |
| `STRIPE_WEBHOOK_SECRET` | secret | string | runtime | yes | `.env.production` only | per-environment value |
| `SENTRY_DSN` | secret | url | runtime | yes | both | OK to share across envs |
| `FEATURE_NEW_CHECKOUT` | feature-flag | bool | runtime | no | undeclared | found in `src/checkout/router.ts` via grep — silent landmine, must declare |
| `LOG_LEVEL` | config | enum(debug\|info\|warn\|error) | runtime | no | undeclared | found in `src/logger.ts` — defaults to `info` today |
| `PUBLIC_HOST` | config | string | runtime | no | `.env.production` only | needed for API_BASE_URL derivation |
| `API_BASE_URL` | derived | url | runtime | no | currently set directly in `.env.production` | move to derived from `PUBLIC_HOST` |

Two undeclared-but-used variables found (`FEATURE_NEW_CHECKOUT`, `LOG_LEVEL`) — these would have crashed the migration in Phase 2 if not caught here.

### 3. .ENV.SCHEMA

```bash
# .env.schema — source of truth for environment configuration
# Committed to the repo. Values are empty/example only.

# --- runtime mode ---
# @type=enum(development|staging|production) @required @default=development
NODE_ENV=development

# @type=port @required @default=3000
PORT=3000

# @type=enum(debug|info|warn|error) @default=info
LOG_LEVEL=info

# --- database (secret, runtime) ---
# @type=url @required @sensitive=true @docs="Postgres URL; prod must include sslmode=require"
DATABASE_URL=

# --- Stripe (secrets, runtime) ---
# @type=string @required @sensitive=true @docs="Stripe live secret key; rotate quarterly"
STRIPE_SECRET_KEY=

# @type=string @required @sensitive=true @docs="Per-env Stripe webhook signing secret"
STRIPE_WEBHOOK_SECRET=

# --- observability (secret, runtime) ---
# @type=url @required @sensitive=true @docs="Sentry DSN; safe to share across envs"
SENTRY_DSN=

# --- public host + derived URL ---
# @type=string @required @docs="Public hostname, no scheme (e.g. api.example.com)"
PUBLIC_HOST=

# @type=url @derived="https://${PUBLIC_HOST}/api" @docs="DO NOT SET DIRECTLY"
API_BASE_URL=

# --- feature flags ---
# @type=bool @default=false @docs="Enables the new checkout flow (Q2 rollout)"
FEATURE_NEW_CHECKOUT=false
```

### 4. CONFIG LOADER

```typescript
// src/config.ts — the ONLY file that reads process.env
// Enforced by lint: rg "process\.env\." -g "!src/config.ts" must be empty.

import { loadEnv } from 'varlock';

export const config = await loadEnv({
  schema: '.env.schema',
  mode: process.env.VARLOCK_MODE ?? 'enforce',   // 'warn' during Phase 1
  onError: (err) => {
    // Log variable name + rule; NEVER the value.
    console.error(`[config] ${err.variable}: ${err.rule}`);
    if ((process.env.VARLOCK_MODE ?? 'enforce') === 'enforce') {
      process.exit(78);   // EX_CONFIG — fail closed at boot
    }
  },
});

export type Config = typeof config;
```

```typescript
// src/server.ts — entrypoint
import { config } from './config.js';
import { app } from './app.js';

app.listen(config.PORT, () => {
  // Note: config.STRIPE_SECRET_KEY is typed as string; the logger filter
  // will redact it if it ever appears in stdout/stderr.
  console.log(`server up on :${config.PORT} (${config.NODE_ENV})`);
});
```

### 5. CI/CD PATCH

```yaml
# .github/workflows/deploy.yml
name: deploy

on:
  push:
    branches: [main]

jobs:
  config-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - run: npm ci

      - name: Mask secrets in logs
        run: |
          echo "::add-mask::${{ secrets.DATABASE_URL }}"
          echo "::add-mask::${{ secrets.STRIPE_SECRET_KEY }}"
          echo "::add-mask::${{ secrets.STRIPE_WEBHOOK_SECRET }}"
          echo "::add-mask::${{ secrets.SENTRY_DSN }}"

      - name: Validate env against .env.schema
        env:
          NODE_ENV: production
          PORT: 3000
          LOG_LEVEL: info
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          STRIPE_SECRET_KEY: ${{ secrets.STRIPE_SECRET_KEY }}
          STRIPE_WEBHOOK_SECRET: ${{ secrets.STRIPE_WEBHOOK_SECRET }}
          SENTRY_DSN: ${{ secrets.SENTRY_DSN }}
          PUBLIC_HOST: api.example.com
          FEATURE_NEW_CHECKOUT: 'false'
        run: npx varlock load --check --schema .env.schema

  build:
    needs: config-check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build image (runtime-only secrets, NOT baked in)
        run: |
          docker build \
            --build-arg NODE_ENV=production \
            -t app:${{ github.sha }} .
          # Note: no --build-arg for any @sensitive variable.

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Push secrets as runtime env (not build args)
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          STRIPE_SECRET_KEY: ${{ secrets.STRIPE_SECRET_KEY }}
          STRIPE_WEBHOOK_SECRET: ${{ secrets.STRIPE_WEBHOOK_SECRET }}
          SENTRY_DSN: ${{ secrets.SENTRY_DSN }}
        run: ./scripts/deploy.sh   # injects via docker-compose env_file or k8s secret
```

### 6. RUNTIME GUARDS

**Dockerfile entrypoint wrapper:**
```dockerfile
# Dockerfile — final stage
FROM node:20-alpine
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY .env.schema ./
RUN npm install -g varlock
# varlock exec masks @sensitive values in stdout/stderr before they leave the process
ENTRYPOINT ["varlock", "exec", "--schema", ".env.schema", "--"]
CMD ["node", "./dist/server.js"]
```

**Health endpoint (`src/routes/healthz.ts`):**
```typescript
import type { Request, Response } from 'express';
import { config } from '../config.js';
import schemaMeta from '../../.env.schema.meta.json';   // generated by varlock build

export function configHealth(_req: Request, res: Response) {
  res.json({
    schema_version: schemaMeta.version,
    validated_at: schemaMeta.validated_at,
    status: 'ok',
    variables_loaded: schemaMeta.variable_count,
    sensitive_count: schemaMeta.sensitive_count,
    // intentionally NO values
  });
}
```

**Logger filter (`src/logger.ts`):**
```typescript
import pino from 'pino';
import { config } from './config.js';
import { sensitiveValues } from 'varlock/redact';

// sensitiveValues() returns the runtime values of every @sensitive=true var.
// The filter replaces any occurrence with [REDACTED:VAR_NAME] before write.
export const log = pino({
  level: config.LOG_LEVEL,
  redact: {
    paths: [],
    censor: (value) => sensitiveValues().reduce(
      (s, { name, val }) => typeof s === 'string' ? s.replaceAll(val, `[REDACTED:${name}]`) : s,
      value,
    ),
  },
});
```

### 7. ROLLOUT PLAN

| Phase | Trigger to enter | What changes | Rollback | Success metric |
|---|---|---|---|---|
| **0 — shadow** | merge `.env.schema` + loader behind `VARLOCK_MODE=warn` | Schema lives in repo; loader runs but only logs violations. CI `varlock load --check` runs in `continue-on-error: true` mode. | Revert PR | CI config-check job completes; warnings visible in dashboard |
| **1 — soft-enforce** | 7 days of zero warnings in staging | Flip staging to `VARLOCK_MODE=enforce`. Prod stays in `warn`. CI config-check becomes blocking for staging deploys only. | Set staging `VARLOCK_MODE=warn` (env var, no redeploy) | 72h clean staging deploys; no boot failures |
| **2 — hard-enforce** | 72h clean staging | Flip prod to `VARLOCK_MODE=enforce`. CI config-check blocks prod deploys. Direct `process.env.X` access added to lint rule (`eslint-plugin-no-direct-env`). | Set prod `VARLOCK_MODE=warn` (env var). Lint rule downgrade to warn. | Prod boot validated for 7 days; zero `process.env.X` lint violations on new PRs |
| **3 — cleanup** | 7 days of green prod | Delete `.env.example` (schema replaces it). Remove any remaining direct env reads. Document the loader as the single choke point in `CONTRIBUTING.md`. | N/A (cleanup is non-load-bearing) | `rg "process\.env\." -g "!src/config.ts"` returns empty |

### 8. QUALITY CHECK

- Every variable from `.env*` is in `.env.schema` ✅
- Every `process.env.X` found by grep is in `.env.schema` (no undeclared-but-used) ✅
- Every `@sensitive=true` secret is also in CI `::add-mask::` list ✅
- No secret variable is passed as a Docker `--build-arg` ✅
- Loader exits non-zero on validation failure in enforce mode ✅
- Loader never logs a value, only the variable name + rule ✅
- Health endpoint returns metadata only, never values ✅
- CI has `varlock load --check` as the first job and `needs:` it from `build` ✅
- Rollout has at least one revertible step between `warn` and `enforce` ✅
- `.env.schema` is committed; no `.env*` with real values is committed ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the inventory | Step 8 forbids shipping an outline — always produce all 8 sections fully written |
| Migration breaks deploy on day one | Flipped straight to `enforce` mode | Rollout plan has a mandatory `warn` phase before `enforce` |
| Undeclared env vars crash prod | Schema only covered `.env*` files, not actual code reads | Inventory step REQUIRES grepping `process.env.` / `os.environ` / `os.Getenv` etc. |
| Secrets leak in CI logs | `echo $SECRET` somewhere in the pipeline | Replace every secret echo with the provider's mask primitive; add CI job that fails on unmasked secret patterns |
| Secrets bake into Docker image | Passed via `--build-arg` instead of runtime env | Schema's `@scope=runtime` enforces injection at run, not build |
| Loader is bypassed by a new file | No greppable enforcement | Add a lint rule: `process.env.X` outside `src/config.ts` fails CI |
| Boot validation passes, runtime still crashes on env | Loader validates types but app code coerces wrongly | Loader returns a typed object; app code uses the typed object, not strings |
| Health endpoint leaks values | Returned `process.env` blob | Health endpoint returns counts + schema version only |
| Schema and code drift | Schema edited without regenerating types | Add a `varlock build` step in the pre-commit hook; CI fails on stale generated `.d.ts` |
| Production credential used as `@default` | Misunderstood `@default` semantics | Defaults are for safe values only; never put a prod secret as a default |

---

## Quality check

- All 8 output sections present and fully written, with a complete `.env.schema` and a working loader for the requested language ✅
- Inventory lists every variable from the project's actual `.env*` files AND every variable found by grepping the codebase ✅
- Every variable has all four classification axes filled in ✅
- CI patch uses the provider's mask primitive and `varlock load --check` runs before build ✅
- Rollout plan has at least three phases (shadow → enforce → cleanup) with explicit rollback per phase ✅
- No secret value appears anywhere in the output (only variable names) ✅

---

## Integration

**Standalone** — produces a complete migration package alone. Optionally:
- Fed by: `secret-vault` (which vault is the source of truth) · `gitleaks-scan` (proves no secrets are currently committed before migration starts)
- Feeds into: deploy automation (the CI patch is paste-ready) · `health-monitor` (the `/healthz/config` endpoint is a monitor target) · `secret-vault` rotation flow (the schema tells the rotator which variables to rotate)
