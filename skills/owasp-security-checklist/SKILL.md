---
name: owasp-security-checklist
description: "OWASP Top 10 and ASVS audit with per-category verdicts, exploit chains, and deploy verdict."
---

# owasp-security-checklist

> **Runtime-agnostic** — output is a portable OWASP_AUDIT_REPORT usable with any LLM including a local model (Ollama/LM-Studio); no hosted dependency (reasons over the submitted code, runs offline).

Turn any submitted code, API design, or agentic AI system into a **complete, line-cited OWASP Top 10:2025 + ASVS 5.0 audit report** with per-category verdicts (SAFE / RISK / VULNERABLE), severity-ranked findings with exact remediations, an explicit deploy verdict (BLOCK / CONDITIONAL / PASS), and — when the scope is an MCP server or tool-use agent — a full Agentic AI Security addendum.

> **Tier A — claude-opus.** Security reasoning is high-stakes: false negatives ship vulnerabilities, false positives waste engineer time. Opus-class judgment required for ambiguous exploit chains.

**The job this skill exists to do well:** most security review output is thin because it lists categories abstractly ("watch out for SQL injection") instead of pointing at the exact line, naming the exact failure mode, and writing the exact remediated code. This skill is opinionated about *evidence and remediation* — every finding cites a file/line (or marks NOT-APPLICABLE with reason), names the OWASP/ASVS category, rates severity, and ships a concrete fix. If the report could have been written without reading the specific input, the audit failed.

---

## When to use / when not to

**Use it** whenever code touches authentication, authorization, session management, an external API, a database, a deserialization boundary, a file system, a network fetch from user input, or a tool-use AI agent — even casually ("is this safe to deploy?", "review this endpoint", "I built an MCP server, audit it").

**Don't use it** for:
- Pure runtime debugging of a non-security bug → `sentinel-debugging-matrix`.
- Secrets-in-repo scanning at scale → `gitleaks-secret-scanner` (this skill flags A02 secret leakage at the design level; the scanner handles repo-wide enumeration).
- Performance / scalability review → not a security concern.
- Algorithmic correctness (off-by-one, sort order) → `code-review-pr`.

---

## Workflow

**Step 1 — Lock the brief.** Collect: the code or artifact, scope_type, environment, prior_findings. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `scope_type` — infer from the artifact (presence of HTTP routes → api/web-app; presence of MCP tool definitions → mcp-server; presence of tool-use loop → agentic-ai) and note the inference.

**Step 2 — Map the layers.** Before scanning, write the request path: client → edge → API → service → DB → external. For each OWASP category, mark which layer it applies to. *(Garbage-ledger item 1: auditing the wrong layer is the #1 failure mode — frontend JS cannot have SQL injection.)*

**Step 3 — Run dependency audit first.** State the exact command for the stack (`npm audit --audit-level=high`, `pip-audit`, `trivy image`, `cargo audit`). Treat HIGH/CRITICAL as blockers regardless of whether they're "dev dependencies" if they touch the build pipeline (webpack/babel/esbuild/vite can inject at build time).

**Step 4 — Execute A01–A10 line by line.** For every category checklist item: read the relevant code, mark SAFE / RISK / VULNERABLE, and for any non-SAFE mark cite the exact file:line and write the remediated code. Categories that don't apply at the audited layer get `NOT-APPLICABLE — <reason>`, not silently skipped.

**Step 5 — Agentic AI addendum (conditional).** If `scope_type` is `mcp-server`, `agentic-ai`, or the system has any tool-use loop reading external context → run the addendum as a separate pass. *(Garbage-ledger item 3: skipping the addendum because "it's just an API" is a recurring miss.)*

**Step 6 — Triage and verdict.** Apply the severity rules below to produce a single deploy verdict: BLOCK (any VULNERABLE), CONDITIONAL (only RISK), or PASS (all SAFE or NOT-APPLICABLE).

**Step 7 — Quality check.** Run the checklist at the end. If any line fails — most commonly "every finding cites a file:line" or "every fix is concrete code, not a TODO" — fix before delivery.

---

## Audit craft

### The evidence rule

Every finding must point at *evidence*. The shape is:

```
[VERDICT] [Category] [Title] — at [file:line] (or [layer/endpoint])
Why this is a finding: [the exploit chain in 1–2 sentences]
Severity: [Critical | High | Medium | Low]
Fix: [the actual remediated code or config — not "use parameterized queries", but the parameterized query]
```

A finding without evidence is an opinion. An opinion does not block a deploy. Reviewers ignore unevidenced findings, which means real risks get ignored alongside them.

### Severity rules (deterministic)

| Severity | Criteria | Verdict impact |
|---|---|---|
| **Critical** | Unauthenticated RCE · SQL/NoSQL/OS/template injection on a reachable path · auth bypass · secrets in code/logs/responses · SSRF reaching cloud metadata (169.254.169.254) | BLOCK |
| **High** | Authenticated RCE · IDOR with data leak · stored XSS · CSRF on state-changing endpoint · missing TLS · weak crypto (MD5/SHA1 for passwords, RC4/DES/3DES anywhere) · deserialization of untrusted data | BLOCK |
| **Medium** | Reflected XSS without sensitive context · missing rate limit on sensitive endpoint · missing security headers · verbose error in production · session not invalidated on logout · account enumeration | CONDITIONAL (fix before next release) |
| **Low** | Outdated dependency without known exploit · missing defense-in-depth (e.g. CSP when other XSS controls are sound) · missing alerting on auth failures | CONDITIONAL (fix in normal cadence) |

Critical and High are non-negotiable BLOCKs in `production-bound`. In `dev`, downgrade one tier but keep the finding. Never silently drop.

### The "TODO is not a fix" rule

A finding is resolved only when working code exists and has been re-tested. Comments, tickets, JIRA links, and TODOs do not close findings. *(Garbage-ledger item 2.)* On re-audit of `prior_findings`, the skill must read the patched code, not the ticket status.

### Layer-aware scanning

| OWASP item | Where it lives |
|---|---|
| A01 Broken Access Control | Server-side route/middleware. Client checks are UI hints, not enforcement. |
| A02 Cryptographic Failures | Storage (DB/files), transport (TLS), logs, API responses, error messages. |
| A03 Injection | Wherever user input meets an interpreter (SQL, shell, template, LDAP, NoSQL, ORM raw mode). |
| A04 Insecure Design | Design docs, threat model, rate-limit policy. Architectural, not line-level. |
| A05 Security Misconfiguration | Server config, framework defaults, headers, debug flags, default creds. |
| A06 Vulnerable Components | `package.json` / `requirements.txt` / `Cargo.toml` / `go.mod` + lockfiles + container images. |
| A07 Auth Failures | Login, registration, password reset, MFA, session management, account lockout. |
| A08 Software/Data Integrity | CI/CD config, signing, lockfile integrity, deserialization sites. |
| A09 Logging/Monitoring | Logger config, alert rules, log storage and tamper-evidence. |
| A10 SSRF | Anywhere server-side code fetches a URL derived from user input. |

---

## OWASP Top 10:2025 — Audit Checklist

For each item, mark: SAFE | RISK | VULNERABLE | NOT-APPLICABLE (with reason).

### A01 — Broken Access Control
- Are all routes/endpoints protected by authentication middleware?
- Are authorization checks performed server-side (not just client-side)?
- Can a user access another user's data by changing an ID in the URL? (IDOR test)
- Are directory listings disabled? Are sensitive files outside the web root?
- Are admin / debug routes gated behind separate auth?

### A02 — Cryptographic Failures
- Are passwords hashed with bcrypt/argon2/scrypt (not MD5/SHA1)?
- Is sensitive data encrypted at rest and in transit (TLS 1.2+)?
- Are secrets ever logged, printed, or returned in API responses?
- Are old/weak cipher suites (RC4, DES, 3DES) present anywhere?
- Are JWT signing keys strong (RS256/ES256 or HS256 with ≥256-bit secret)?

### A03 — Injection (SQL, NoSQL, OS, LDAP, Template)
- Are all database queries parameterized or use ORM (no string concatenation)?
- Is user input validated and sanitized before use in queries?
- Are OS commands constructed from user input anywhere?
- Template injection: is user input ever rendered directly in a template engine?
- ORM raw-mode usage flagged and reviewed?

### A04 — Insecure Design
- Is threat modeling documented for this feature?
- Are rate limits applied to all sensitive endpoints (login, password reset, OTP)?
- Does the system fail securely (deny by default on error)?
- Are abuse cases enumerated alongside use cases?

### A05 — Security Misconfiguration
- Are debug mode / verbose errors disabled in production?
- Are default credentials changed? Are unused features/services disabled?
- Are HTTP security headers present? (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy)
- Are third-party components up to date?
- Are cloud storage buckets, S3 ACLs, and DB ports correctly scoped?

### A06 — Vulnerable and Outdated Components
- Run dependency audit: `npm audit --audit-level=high` / `pip-audit` / `trivy image` / `cargo audit`.
- Are any dependencies EOL or known-CVE flagged?
- Is there a dependency update process (Dependabot or equivalent)?
- Are devDependencies that touch the build pipeline audited at the same severity as production deps?

### A07 — Identification and Authentication Failures
- Is MFA available for privileged accounts?
- Are session tokens sufficiently random (≥128 bits entropy)?
- Are sessions invalidated on logout and after password change?
- Is account enumeration prevented (same response for unknown user vs. wrong password)?
- Is brute-force protection active on login (lockout or CAPTCHA after N failures)?
- Are password reset tokens single-use, short-lived (<1h), and bound to the requesting user?

### A08 — Software and Data Integrity Failures
- Are CI/CD pipelines protected from unauthorized changes?
- Is deserialization of untrusted data avoided (or done through safe formats: JSON, protobuf — not pickle, Java native, PHP unserialize)?
- Are dependencies verified via lockfiles or hash pinning?
- Are critical artifacts signed?

### A09 — Security Logging and Monitoring Failures
- Are authentication events (success + failure) logged?
- Are logs stored off the production system and tamper-evident?
- Is there alerting on repeated failures or anomalous access patterns?
- Are secrets excluded from all log output?
- Are log retention windows defined?

### A10 — Server-Side Request Forgery (SSRF)
- Does any endpoint fetch a URL provided by the user?
- Is the target URL validated against an allowlist of approved domains?
- Are internal network addresses (169.254.x.x, 10.x.x.x, 127.x.x.x, ::1, link-local) blocked?
- Is cloud metadata endpoint (`169.254.169.254`) specifically blocked?
- Are redirects followed only within allowlist?

---

## Agentic AI Security Addendum (2026)

Apply this section when auditing MCP servers, Claude tool-use integrations, or any AI agent with external tool access:

- **Prompt injection (direct + indirect):** Can user-supplied content — or content from any tool result the agent reads — manipulate the agent's behavior? Treat all tool output as untrusted input. Sanitize/sandbox; consider system-prompt reinforcement and output-validating wrappers.
- **Tool scope creep:** Does each tool have the minimum permission required? Audit every tool's capability against its stated purpose. A "read user profile" tool that can also write is over-scoped.
- **Exfiltration via tool output:** Can a malicious tool result cause the agent to write sensitive data to an external endpoint (e.g., HTTP POST, email send, write-to-cloud-bucket)? Validate all outbound tool calls; egress-allowlist for any HTTP-out tool.
- **Unconfirmed destructive actions:** Does the agent execute write/delete/send operations without user confirmation? Add a confirmation gate for any irreversible action (delete, send_email, transfer_funds, modify_permissions).
- **Session isolation:** Are agent sessions isolated so one user's tool results cannot affect another user's session? Shared context, shared memory, or shared tool caches across users are an exfil channel.
- **Model-output as code execution:** Does any tool execute or eval the model's text output (e.g., a "run this Python" tool)? Treat the model as untrusted; sandbox the executor (subprocess with no network, no filesystem outside `/tmp`, CPU/memory caps).
- **Credential handling in tool calls:** Are API keys passed to tools rotated, scoped, and not echoed back into the model's context?

---

## Output format

Always deliver all sections, in this order. Never deliver a category list in place of evidenced findings.

```
## OWASP AUDIT REPORT — [artifact name]

### 1. SCOPE
Artifact: [file / endpoint / system]
Scope type: [web-app | api | cli | mcp-server | agentic-ai | mixed]
Environment: [dev | staging | production-bound]
Layer map: client → [edge] → API → [service] → DB → [external]
Date: [YYYY-MM-DD]
Auditor: Sentinel-Maintainer

### 2. DEPENDENCY AUDIT
Command run: [`npm audit --audit-level=high` etc.]
Result: [N HIGH, N CRITICAL — or CLEAN]
Blockers: [list of CVEs that must be resolved before deploy]

### 3. A01–A10 FINDINGS
[For each category, the verdict plus any findings in the evidence-rule shape.]

A01 — Broken Access Control: [SAFE | RISK | VULNERABLE | NOT-APPLICABLE]
  [If non-SAFE: finding(s) in evidence-rule format]

A02 — Cryptographic Failures: ...
...
A10 — SSRF: ...

### 4. AGENTIC AI ADDENDUM
[N/A — scope is not agentic — OR — full addendum findings in same format]

### 5. TRIAGE
Critical: [count]
High: [count]
Medium: [count]
Low: [count]

### 6. VERDICT
[BLOCK | CONDITIONAL | PASS]
Rationale: [one sentence]

### 7. REQUIRED FIXES BEFORE DEPLOY
1. [exact change, ordered by severity]
2. ...

### 8. QUALITY CHECK
[the checklist, each line ticked or fixed]
```

---

## Worked example

**Input:** *"security audit this code: /api/search builds SQL via string concat from req.query.q, returns rows as JSON, no rate limit, no auth header check"* — scope: api, environment: production-bound.

### 1. SCOPE
Artifact: `/api/search` endpoint (Node/Express inferred from `req.query.q`)
Scope type: api
Environment: production-bound
Layer map: client → CDN → API (Express) → DB (SQL — Postgres/MySQL inferred from concat pattern) → none external
Date: 2026-05-15
Auditor: Sentinel-Maintainer

### 2. DEPENDENCY AUDIT
Command run: `npm audit --audit-level=high`
Result: NOT RUN — package manifest not supplied. Adding as REQUIRED FIX #5 below.
Blockers: unknown until run.

### 3. A01–A10 FINDINGS

**A01 — Broken Access Control: VULNERABLE**

```
[VULNERABLE] A01 Missing authentication on /api/search — at /api/search route handler
Why: No auth middleware in the request path. Any unauthenticated caller can query the database via this endpoint, and (combined with A03 below) read arbitrary tables.
Severity: Critical (chains with A03 to unauthenticated DB read)
Fix:
  app.get('/api/search',
    requireAuth,                       // verifies session/JWT
    requireScope('search:read'),       // RBAC check
    rateLimitSearch,                   // see A04 fix
    searchHandler
  );
```

**A02 — Cryptographic Failures: NOT-APPLICABLE — this endpoint reads, does not handle secrets or password material. Verify TLS at the edge (CDN → API hop) separately.**

**A03 — Injection: VULNERABLE**

```
[VULNERABLE] A03 SQL injection via string concatenation — at /api/search handler
Why: `req.query.q` is concatenated into the SQL string. A request with `?q='; DROP TABLE users; --` executes arbitrary SQL. Exploit is trivial and unauthenticated (compounded by A01).
Severity: Critical
Fix (parameterized — node-postgres example):
  const { rows } = await pool.query(
    'SELECT id, title, snippet FROM documents WHERE search_tsv @@ plainto_tsquery($1) LIMIT 50',
    [req.query.q]
  );
  res.json(rows);
Additional: validate q is a non-empty string ≤ 256 chars before the query; reject otherwise with 400.
```

**A04 — Insecure Design: VULNERABLE**

```
[VULNERABLE] A04 No rate limit on a query endpoint — at /api/search
Why: An unauthenticated, unlimited-cost search endpoint is an obvious DoS vector and an oracle for data enumeration. No threat model documented.
Severity: High
Fix (express-rate-limit):
  const rateLimitSearch = rateLimit({
    windowMs: 60_000,
    max: 30,                       // 30 req/min per IP, post-auth: per user
    standardHeaders: true,
    legacyHeaders: false,
  });
Document the threat model entry: "search endpoint is an enumeration oracle if uncapped".
```

**A05 — Security Misconfiguration: RISK** (cannot fully verify from the snippet — flag for follow-up)

```
[RISK] A05 Security headers not verified — at app-level Express config (not shown)
Why: Snippet does not show helmet() or equivalent. Without HSTS/CSP/X-Content-Type-Options, downstream defense-in-depth is missing.
Severity: Medium
Fix:
  import helmet from 'helmet';
  app.use(helmet());
  app.use(helmet.contentSecurityPolicy({ directives: { defaultSrc: ["'self'"] } }));
```

**A06 — Vulnerable Components: RISK — manifest not supplied; cannot evaluate. Required fix #5.**

**A07 — Auth Failures: NOT-APPLICABLE — this endpoint does not perform authentication itself. Inherits the project's auth posture, which must be audited separately.**

**A08 — Software/Data Integrity: NOT-APPLICABLE at this endpoint level.**

**A09 — Logging/Monitoring: RISK**

```
[RISK] A09 No auth-failure or rate-limit-trip logging visible — at /api/search
Why: After fixing A01 and A04, denied requests must be logged and alerted on (repeated failures = attack signal). Snippet shows no logger.
Severity: Medium
Fix: log on (a) auth fail, (b) rate-limit trip, (c) input-validation reject. Ship to off-host log store. Alert on >100 auth-fails/5min from a single IP.
```

**A10 — SSRF: NOT-APPLICABLE — endpoint does not fetch user-supplied URLs.**

### 4. AGENTIC AI ADDENDUM
N/A — scope is a conventional API, no model or tool-use loop in the request path.

### 5. TRIAGE
Critical: 2 (A01, A03)
High: 1 (A04)
Medium: 2 (A05, A09)
Low: 0
Unknown-pending-data: 1 (A06 — manifest required)

### 6. VERDICT
**BLOCK.** Rationale: Two Critical findings (unauthenticated SQL injection) on a production-bound endpoint. Trivially exploitable as written.

### 7. REQUIRED FIXES BEFORE DEPLOY
1. Parameterize the SQL query (A03 fix above) — **Critical**.
2. Add `requireAuth` + `requireScope('search:read')` middleware to the route (A01 fix) — **Critical**.
3. Add `rateLimitSearch` middleware: 30 req/min per principal (A04 fix) — **High**.
4. Add `helmet()` middleware at app level (A05 fix) — **Medium**.
5. Run `npm audit --audit-level=high` against the project manifest; resolve any HIGH/CRITICAL (A06) — **High once results known**.
6. Add structured logging for auth-fail / rate-limit-trip / input-reject events; configure alerting (A09 fix) — **Medium**.
7. Re-run this audit against the patched code before marking findings resolved.

### 8. QUALITY CHECK
- Every non-SAFE finding cites file/line or layer/endpoint and an exploit chain ✅
- Every fix is concrete code or config, not a TODO ✅
- Severity assigned per the deterministic rules table ✅
- Verdict matches the severity tally (any Critical/High in production-bound → BLOCK) ✅
- Agentic AI addendum considered (N/A here, marked explicitly) ✅
- NOT-APPLICABLE categories carry a reason, not silent skip ✅
- Layer map present; no category audited at a layer where it can't exist ✅
- Re-audit step included in required fixes ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is a checklist, not an evidenced report | Skill stopped at "category list" | Step 7 forbids shipping an unevidenced list — every non-SAFE mark requires file:line and remediated code |
| Report could have been written without the input | Generic OWASP boilerplate instead of input-specific findings | Findings must quote / cite the actual artifact; if not possible, the artifact wasn't read |
| Auditing the wrong layer (e.g. SQL injection on frontend JS) | Skipped Step 2 layer map | Always build the layer map first; mark NOT-APPLICABLE with reason where the category can't exist |
| ⚠️ RISK marked resolved on a TODO comment | "Fix" was a comment, ticket, or JIRA link | "TODO is not a fix" rule — only working, tested code closes a finding; re-read on re-audit |
| MCP server / agent passes A01–A10 cleanly, addendum skipped | Treated agentic system as "just an API" | Step 5 is mandatory when scope_type is mcp-server / agentic-ai / system has tool-use loop |
| Dependency audit dismissed as "dev only" | Build-time deps treated as not-production | devDependencies in the build pipeline (webpack, babel, esbuild, vite) ship code — audit at same severity |
| Audit run once on green-field code, never repeated | No re-audit cadence | Add re-audit to release checklist; mandatory when auth/DB/external-API code changes |
| Verdict softer than findings warrant | Reluctance to block a deploy | Severity → verdict mapping is deterministic; Critical in production-bound = BLOCK, no override |
| Findings without severity | Skipped triage step | Every finding carries Critical/High/Medium/Low per the rules table |

---

## Quality check

- All 10 OWASP categories covered with verdict + evidence (or explicit NOT-APPLICABLE with reason).
- Every non-SAFE finding cites file:line or layer/endpoint and includes a 1–2 sentence exploit chain.
- Every fix is concrete code or config — no "use parameterized queries" without showing the parameterized query.
- Severity rated per the deterministic rules table; verdict matches the severity tally.
- Dependency audit command stated and run (or explicitly flagged as a required follow-up).
- Agentic AI addendum either fully run (mcp-server / agentic-ai / tool-use loop) or marked N/A with reason.
- Layer map present; no category audited at a layer where it cannot exist.
- Re-audit step included in REQUIRED FIXES — `prior_findings` re-verified against patched code, not ticket status.

---

## Integration

**Standalone** — produces a complete, evidenced audit alone. Optionally:
- **Fed by:** `gitleaks-secret-scanner` (repo-wide secret enumeration feeds A02 scope), `algorithm-auditor` (architecture context for A04).
- **Feeds into:** `sentinel-debugging-matrix` (vulnerabilities found → 5-Whys root-cause), `varlock-secrets-shield` (A02/secrets remediation), `web-vuln-scanner` (OWASP categories map to scanner modules).
- **Fires before:** any deployment step, `video-publish-automation` if the system handles user data, any MCP server going live.
- **Pairs with:** `debugger-5whys-trace` (depends_on) for root-cause on found vulnerabilities.
