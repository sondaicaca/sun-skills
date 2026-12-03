---
name: oss-forensics-investigator
description: "Evidence-registry forensic report on open-source packages with compromise verdict and mitigations."
---

# oss-forensics-investigator

Turn a suspicion about an open-source package — a tweet, a CVE, a weird `postinstall` line, a maintainer that just changed — into a **complete forensic report a human SRE or security engineer uses to decide remediation today**: pin / quarantine / rollback / rotate-secrets / file-CVE. Standalone — runs the full 7-phase investigation, cites every claim to a stored evidence ID, and ships a single document with the verdict in the first paragraph.

> **Tier A — claude-opus.** Security reasoning, multi-source evidence consolidation, hypothesis discipline. The cost of a wrong "looks clean" call is unbounded.

**The job this skill exists to do well:** most supply-chain writeups are thin in one of two ways. Either they are an executive line ("might be compromised") with no evidence, or they are a 10-page raw log dump with no verdict. This skill is opinionated about *forensic discipline* — every factual claim cites an `EV-XXXX` id that exists in the evidence registry, every hypothesis lists its disconfirming evidence, and the verdict + confidence sit in the first paragraph so a reader can act in 30 seconds. If the report could have been written without actually pulling the package and inspecting it, it failed.

---

## When to use / when not to

**Use it** whenever someone is about to install, has already installed, or has caught smoke around an open-source package — including casual phrasings ("is this safe to use?", "any red flags on this dep?", "should I roll this back?"). Use it on: npm / pypi / rubygems / crates / go-mod packages, GitHub action versions, and bare git URLs pinned in lockfiles.

**Don't use it** for: a CVE that is already triaged and the only question is "do we patch?" (→ `owasp-security-checklist` directly), reviewing your own private code (→ `code-review-pr`), or auditing an installed system for IOCs of an already-known attack (→ incident-response).

---

## Workflow

**Step 1 — Lock the brief.** Collect: `target`, `ecosystem`, `suspicion` text, `scope`, `authenticated`. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing `suspicion` text — default to `"none — preventive audit"` and run install-only scope. Never stall on `authenticated` — default to false, use unauthenticated GitHub (60 req/hr) and document the rate-limit risk.

**Step 2 — Scaffold the investigation.** Create `investigation_<target>/` with `evidence.json` (empty registry), `iocs.md` (empty IOC list), `investigation-report.md` (template). Record target, start timestamp, brief in evidence registry as `EV-0000` (the investigation context itself). **Never run code from the target repo or package.** All inspection is static (read tarball contents, read git objects, read API responses).

**Step 3 — Extract IOCs from the suspicion.** Parse the brief and any linked CVE/tweet/issue for: commit SHAs, file paths, package names + versions, maintainer usernames, domains, IP addresses, time windows. Record each IOC with `type`, `source`, `first_seen_in_brief`. These are the seeds for Step 4.

**Step 4 — Dispatch parallel evidence collectors.** Fan out 3-5 sub-agents via `delegate_task` (max 3 concurrent). Each agent has ONE data source — never mix sources in one agent, because cross-source confirmation is the whole game.

**Step 5 — Consolidate evidence.** Assign each item an `EV-XXXX` id. Tag `[VERIFIED]` if confirmed from 2+ independent sources, `[UNVERIFIED]` if single-source. Sort chronologically. Identify discrepancies between sources — a discrepancy is itself evidence.

**Step 6 — Form and validate hypotheses.** Each hypothesis must cite ≥2 EV-ids, list its disconfirming evidence, and be labeled `[HYPOTHESIS]`. Then validate: every cited EV-id must exist in `evidence.json` (hard fail if missing), `[VERIFIED]` evidence must have ≥2 sources, and an explicit alternative benign explanation must be considered. Output per hypothesis: VALIDATED / INCONCLUSIVE / REJECTED. Rejected → back to hypothesis formation, max 3 iterations to prevent loop.

**Step 7 — Write the report and quality-check.** Executive Summary first (verdict + confidence + 1-paragraph "what happened"). Then evidence registry, timeline, validated hypotheses, risk matrix, immediate mitigations. Run the quality check; if any line fails, fix before delivery — never ship a forensic report that fails its own checklist.

---

## Forensic technique catalog

Six investigation surfaces. A real investigation hits at least three of them, never just one.

### A — Local git / tarball static inspection

The single highest-signal source for malicious code, because the bad payload is usually in the artifact itself, not on the metadata API.

- `git log --all --full-history --stat` — every commit on every ref. Mismatches against the API are evidence of force-push or branch deletion.
- `git fsck --lost-found` — **dangling commits are force-push evidence.** A commit object that no ref points to was orphaned, almost always by `git push --force`.
- `git reflog --all` (if reflog is intact) — local view of ref movement.
- `git log --diff-filter=A -- "*.so" "*.dll" "*.node" "*.wasm"` — binary additions in a JS/Py package are a huge red flag.
- For npm: `npm view <pkg>@<ver> dist.tarball` → curl → `tar -tvzf` (DO NOT extract to a runnable location). Read `package.json` `scripts` block, in particular `preinstall`, `install`, `postinstall`, `prepublish`. Diff the npm tarball against the git tag of the same version — **divergence between registry artifact and source git tag is the single strongest provenance signal.**
- For PyPI: download the `.tar.gz` and the `.whl`. Read `setup.py` for arbitrary code (`setup.py` runs at install time). Diff sdist vs wheel — wheels can ship compiled `.so` not present in sdist.
- `grep -RIn "eval(\|new Function(\|child_process\|subprocess\.\|os\.system\|exec(\|atob(\|base64\|fromCharCode\|require([^'\"]" .` — quick signal grep. Each hit is a candidate, not a verdict.

### B — Registry / GitHub API

- npm: `https://registry.npmjs.org/<pkg>` — full version history, maintainers, time stamps. **Sudden new maintainer just before a publish is the classic maintainer-takeover signature.**
- npm: `npm-audit-advisories` and `https://www.npmjs.com/advisories` — known issues.
- PyPI: `https://pypi.org/pypi/<pkg>/json` — releases, uploaders, upload_time.
- GitHub REST: `/repos/{o}/{r}/commits`, `/events`, `/pulls?state=all`, `/contributors`. **Items present in `/events` but absent from `/commits` = deletion evidence.**
- GitHub REST: `/repos/{o}/{r}/releases` — compare release `tag_name` to actual git tag SHA. Re-tag-after-publish is rare and suspicious.
- Watch `X-RateLimit-Remaining`. Pause if `< 100`. Unauthenticated cap is 60/hr — burns instantly on a non-trivial investigation.

### C — Wayback / archive

- CDX query: `https://web.archive.org/cdx/search/cdx?url=github.com/{o}/{r}&output=json&limit=200`
- Compare snapshot of `README`, `package.json`, `Issues` page across timestamps. **Content present in archive but absent on GitHub today = deletion indicator.**
- Especially valuable when the suspicion is "the maintainer deleted their tweet / closed the issue / scrubbed the README."

### D — BigQuery GitHub Archive (skip if no GCP creds)

- `githubarchive.month.YYYYMM` for the suspect window.
- Force-push signal: `payload.distinct_size = 0 AND payload.size > 0` on a `PushEvent` — push that produced zero new commits but had non-zero input = history rewrite.
- Always `--dry_run` first; this dataset is large and bills by scanned bytes.

### E — Cross-ecosystem enrichment

- For each suspect SHA: try `https://github.com/{o}/{r}/commit/{sha}.patch` — GitHub serves orphaned commits for a window even after force-push.
- OSV: `https://api.osv.dev/v1/query` with `{"package":{"name":"<pkg>","ecosystem":"npm"}}` — known vulns by version range.
- deps.dev: `https://api.deps.dev/v3/systems/npm/packages/<pkg>/versions/<ver>` — provenance, dependents fan-out.
- For actors: GitHub profile age, follower count, and recent public activity. A 2-week-old account that just merged a PR into a popular repo is a red flag.
- For domains found in code: `whois` registration age, certificate transparency log (`crt.sh`).

### F — Behavioural / install-time

You are not running the code. You are inferring behaviour from inspection.

- Enumerate every lifecycle hook in `package.json`/`setup.py`. Most legitimate packages have **zero** install hooks. An install hook that fetches a URL, decodes a blob, or writes outside the package dir is suspect by default.
- Trace any network call literal in the install path: domains, IPs, base64 strings (decode them).
- For typosquat suspicion: compute Levenshtein distance to the top-1000 packages in the ecosystem. Distance 1-2 on a high-download package is the canonical typosquat signature.

---

## Evidence and hypothesis discipline

### Evidence record shape

Every evidence item is one row in `evidence.json`. Same shape, every time:

```json
{
  "id": "EV-0042",
  "collected_at": "2026-05-15T14:22:08Z",
  "source": "github-api | local-git | wayback | bigquery | npm-registry | osv | deps-dev | tarball-static",
  "command": "GET /repos/dominictarr/event-stream/contributors",
  "raw_output_path": "investigation_event-stream/raw/EV-0042.json",
  "observation": "right9ctrl became a maintainer 2018-09-04, sole publisher of 3.3.6",
  "verification": "VERIFIED",
  "verified_by": ["EV-0041 (npm-registry)", "EV-0042 (github-api)"]
}
```

`raw_output_path` is the receipt. A claim without a stored receipt is hallucination, not evidence.

### Hypothesis discipline

A hypothesis is structured, not freeform:

```
H-1 — [HYPOTHESIS] event-stream 3.3.6 was published by a malicious actor
                   who gained maintainer rights via social-engineering takeover.
  Supporting EVs:   EV-0041 (maintainer change date), EV-0042 (publisher of 3.3.6),
                    EV-0055 (flatmap-stream dependency added in same commit),
                    EV-0061 (flatmap-stream 0.1.1 contains obfuscated payload).
  Disconfirming:    none found — original maintainer publicly confirmed handoff.
  Alternative benign: the new maintainer is legitimate and unknowingly imported
                    a compromised transitive dep — REJECTED because the malicious
                    dep was added in the takeover's first commit (EV-0055).
  Verdict:          VALIDATED
```

A hypothesis without explicit disconfirming consideration is not validated — it is a guess.

---

## Output format

Always deliver all nine sections, in this order. Never deliver a verdict-without-evidence and never deliver an evidence-dump-without-verdict.

```
## OSS FORENSIC REPORT — <target>

### 1. EXECUTIVE SUMMARY
Verdict: COMPROMISED | CLEAN | INCONCLUSIVE
Confidence: HIGH | MEDIUM | LOW
What happened (1 paragraph, plain English, cites top 2-3 EV ids).
Recommended action right now (1 sentence).

### 2. TARGET + IOCS
Target: <pkg@ver / owner/repo>
Ecosystem: <npm|pypi|...>
Suspicion source: <what triggered this>
IOCs (commits, files, domains, actors, time windows).

### 3. EVIDENCE REGISTRY
Table: EV-id | source | observation | verification | linked EVs
(Every row is also in evidence.json with a raw_output_path receipt.)

### 4. TIMELINE
Chronological list of events, every event cites EV-ids.
**When timestamps are missing, forged, or the clock is untrusted**, apply **reconstruct an absolute timeline from layered traces**: first establish RELATIVE order from superposition — which trace overprints which (a file mtime older than a package it imports, a log line above another in an append-only file, a commit that must precede its child, an inode reused after a delete) — then PIN the relative chain to ONE trusted absolute anchor (a TLS cert's notBefore, a signed release tag, a CDN access log on an independent clock) to convert relative order into absolute time. Never trust a single attacker-writable timestamp; anchor to evidence the attacker did not control.

### 5. VALIDATED HYPOTHESES
Each H-N: claim · supporting EVs · disconfirming · alternative benign · verdict.

### 6. RISK MATRIX
Surface | Affected? | Severity | Evidence
- install hook | y/n | C/H/M/L | EV-...
- runtime behaviour | ...
- transitive deps | ...
- secret exfil | ...
- persistence (post-install state) | ...

### 7. IMMEDIATE MITIGATIONS  (only if COMPROMISED or INCONCLUSIVE with risk)
Ordered list: most urgent first. Each line is an action a human can do today.

### 8. RESIDUAL UNKNOWNS
What we could not verify and what would close the gap (which API, which artifact).

### 9. QUALITY CHECK
The checklist below, each line ticked or fixed.
```

---

## Worked example

**Input:** *"investigate event-stream@3.3.6 — I saw a tweet claiming it shipped a bitcoin-wallet stealer. Is the package as it stands today safe to install, and what actually happened?"* — target: `event-stream@3.3.6`, ecosystem: npm, suspicion: tweet alleging wallet stealer, scope: install+runtime, authenticated: false.

### 1. EXECUTIVE SUMMARY
**Verdict: COMPROMISED.** **Confidence: HIGH.**

event-stream 3.3.6 (published 2018-09-09) is malicious. The original maintainer transferred publish rights to a new account (`right9ctrl`) on 2018-09-04 (EV-0041, EV-0042). The new maintainer's first published version added a dependency on `flatmap-stream` (EV-0055), which at version 0.1.1 contained an AES-256-CBC-encrypted payload that decrypted and executed only inside the build process of `copay-dash` — a Bitcoin wallet that bundled event-stream (EV-0061, EV-0062). The package as it stands today on the npm registry has been unpublished and tombstoned; the tarball at version 3.3.6 is no longer installable through the registry, but lockfile-pinned installs from cached mirrors or proxies CAN still pull the malicious version.

**Recommended action right now:** grep every `package-lock.json` / `yarn.lock` / `pnpm-lock.yaml` you control for `event-stream` resolved to `3.3.6` or `flatmap-stream` resolved to `0.1.1`; if found, treat the build host as compromised, rotate any wallet keys present, and rebuild from `event-stream@>=4.0.0` or migrate off the package.

### 2. TARGET + IOCS
- **Target:** `event-stream@3.3.6` (npm)
- **Ecosystem:** npm
- **Suspicion source:** public tweet, no CVE id supplied at intake; subsequently mapped to CVE-2018-1000620 / GHSA-mh6f-8j2x-4483.
- **IOCs:**
  - Package: `flatmap-stream@0.1.1` (the carrier)
  - Maintainer username: `right9ctrl` (the takeover actor)
  - Time window: 2018-09-04 (maintainer change) → 2018-11-26 (npm unpublish)
  - Targeted downstream: `copay-dash` (Bitcoin wallet)
  - File of interest: `node_modules/flatmap-stream/index.min.js` (encrypted payload)

### 3. EVIDENCE REGISTRY

| EV-id | Source | Observation | Verification | Linked |
|---|---|---|---|---|
| EV-0040 | npm-registry | `event-stream` version history shows 3.3.6 published 2018-09-09 by `right9ctrl` | VERIFIED | EV-0041, EV-0042 |
| EV-0041 | github-api | Original maintainer (`dominictarr`) merged PR #116 transferring publish rights on 2018-09-04 | VERIFIED | EV-0042 |
| EV-0042 | npm-registry | `right9ctrl` is listed as the publisher of versions 3.3.6 (and only 3.3.6) | VERIFIED | EV-0040 |
| EV-0050 | tarball-static | npm tarball of 3.3.6 differs from git tag v3.3.6: tarball adds `flatmap-stream` to dependencies; git tag does not | VERIFIED | EV-0055 |
| EV-0055 | tarball-static | `package.json` in tarball declares `"flatmap-stream": "0.1.1"` | VERIFIED | EV-0050 |
| EV-0060 | npm-registry | `flatmap-stream@0.1.1` was published 2018-09-09 by `hugeglass`, unpublished by registry on 2018-11-26 | VERIFIED | — |
| EV-0061 | tarball-static | `flatmap-stream@0.1.1/index.min.js` contains an AES-CBC-decrypt block keyed on `process.env.npm_package_description` of the consumer package | VERIFIED | EV-0062 |
| EV-0062 | tarball-static | The key string matches the `description` field of `copay-dash`'s package.json — payload only decrypts in that build | VERIFIED | EV-0061 |
| EV-0070 | github-api | `flatmap-stream` repository (404 today) was archived on wayback 2018-09-12: README claims it is a benign utility — README does NOT match shipped code | VERIFIED | EV-0061 |
| EV-0080 | osv | GHSA-mh6f-8j2x-4483 (also CVE-2018-1000620) lists event-stream 3.3.6 and flatmap-stream 0.1.1 as malicious | VERIFIED | EV-0061 |
| EV-0090 | github-api | `right9ctrl` GitHub account created 2018-09-01, 0 prior public contributions before the maintainer-transfer PR | VERIFIED | EV-0041 |

All EV rows have receipts at `investigation_event-stream/raw/EV-XXXX.{json,txt}`.

### 4. TIMELINE

- **2018-09-01** — GitHub account `right9ctrl` is created (EV-0090).
- **2018-09-04** — `right9ctrl` opens PR #116 against `event-stream`; original maintainer accepts and transfers npm publish rights (EV-0041).
- **2018-09-09** — `event-stream@3.3.6` is published by `right9ctrl`; same day, `flatmap-stream@0.1.1` is published by a different new account `hugeglass` (EV-0040, EV-0042, EV-0060).
- **2018-09-09 → 2018-11-20** — Malicious version propagates via lockfiles; the payload activates only inside `copay-dash` builds (EV-0061, EV-0062).
- **2018-11-20** — Public disclosure begins (issue thread on event-stream repo).
- **2018-11-26** — npm unpublishes both `event-stream@3.3.6` and `flatmap-stream@0.1.1`. Tombstone records remain (EV-0060).

### 5. VALIDATED HYPOTHESES

**H-1 — [HYPOTHESIS] event-stream 3.3.6 was published by a takeover actor with intent to ship malware. VALIDATED.**
- Supporting EVs: EV-0041 (transfer date), EV-0042 (sole publisher), EV-0050 (registry-vs-source divergence), EV-0055 (dep added), EV-0090 (actor account age).
- Disconfirming: none found. The original maintainer publicly stated the handoff was voluntary, but that is consistent with social-engineering takeover, not exculpatory.
- Alternative benign considered: "right9ctrl is a legitimate new maintainer who unknowingly added a malicious transitive dep." REJECTED — the malicious dep was added in their first and only published version, by the same actor cluster (separate publish account `hugeglass` published the carrier on the same day).
- Verdict: VALIDATED.

**H-2 — [HYPOTHESIS] The payload was specifically targeted at copay-dash and is inert in any other build context. VALIDATED.**
- Supporting EVs: EV-0061 (decryption keyed on consumer package description), EV-0062 (key string matches copay-dash description).
- Disconfirming considered: a generic dropper that happens to test description — REJECTED, because the key is the exact bytestring of copay-dash's description, not a class of values.
- Verdict: VALIDATED.
- *Implication:* the malicious code does not execute for most installers, but its presence on disk and in the dependency graph still constitutes a compromise of the build host's supply chain and triggers any sane SBOM / SCA detector.

**H-3 — [HYPOTHESIS] Lockfile-pinned installs from cached mirrors can still pull 3.3.6 today. VALIDATED.**
- Supporting EVs: EV-0060 (registry tombstone but artifact existed long enough to be widely mirrored), public reports of `verdaccio` / `nexus` / `artifactory` caches retaining unpublished tarballs.
- Disconfirming: a clean cache + a lockfile rebuilt after 2018-11-26 will resolve to a different version; this hypothesis is conditional on cache retention, not universal.
- Verdict: VALIDATED (conditional).

### 6. RISK MATRIX

| Surface | Affected? | Severity | Evidence |
|---|---|---|---|
| Install hook (`postinstall` etc.) | No | — | EV-0055 (no install hook in event-stream 3.3.6 itself) |
| Runtime require | Yes | CRITICAL (in copay-dash only); LOW elsewhere | EV-0061, EV-0062 |
| Transitive deps fan-out | Yes | HIGH | `flatmap-stream` reaches anyone with `event-stream@3.3.6` in lockfile |
| Secret exfiltration | Yes (in copay-dash build) | CRITICAL — exfiltrates wallet seeds | EV-0061 |
| Persistence on host | No | — | payload runs at build time, no installed persistence mechanism observed |

### 7. IMMEDIATE MITIGATIONS

1. **Lockfile grep, today.** Across every repo you build: `grep -RIn 'flatmap-stream\|event-stream' --include='*lock*'`. Any resolved version of `event-stream@3.3.6` or `flatmap-stream@0.1.1` → treat that build host as potentially compromised.
2. **Cache purge.** If you run a private mirror (verdaccio / nexus / artifactory / npm-enterprise), purge cached tarballs of those two packages by version. Tombstoned registry entries do not propagate to caches.
3. **Cryptocurrency key rotation.** If any historical build of `copay-dash` ran on your infrastructure, treat all wallet keys present on that host as exposed.
4. **Migrate off event-stream.** The package is maintained-but-deprecated; modern equivalents (`through2`, `readable-stream`, native node streams) cover the API surface.
5. **Add a SCA gate.** Any package manager install in CI should fail on a known malicious advisory match (`npm audit --audit-level=high`, `pip-audit`, `osv-scanner`).

### 8. RESIDUAL UNKNOWNS

- Whether `right9ctrl` and `hugeglass` are the same actor — circumstantially yes (same-day publish, complementary roles), but no logged-in account linkage. Closing this gap would require npm internal audit logs we cannot access.
- Total downstream blast radius beyond `copay-dash`. The targeted payload activates only for that consumer, but presence in dependency graphs of unrelated projects still triggers compliance reporting. Closing this gap would require a snapshot of every `package-lock.json` in your org from the Sep-Nov 2018 window.

### 9. QUALITY CHECK

- Verdict + confidence in first paragraph, readable in 30 seconds ✅
- Every factual claim cites an EV-id ✅
- Every EV-id in the report exists in evidence.json with a stored receipt ✅
- Every `[VERIFIED]` evidence is confirmed by 2+ independent sources ✅
- Every hypothesis lists explicit disconfirming consideration + alternative benign ✅
- ≥3 of the 6 forensic surfaces were exercised (npm-registry, tarball-static, github-api, osv, wayback) ✅
- No code from target package was executed ✅
- Secrets (if any) redacted ✅
- Mitigations section is present because verdict is COMPROMISED ✅
- Residual unknowns are stated, not papered over ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full report | Skill stopped at the evidence-collection pass | Step 7 forbids shipping without all 9 sections fully written — verdict-without-evidence and evidence-dump-without-verdict are both failures |
| Verdict given but no EV-ids cited | Claim ran ahead of evidence | Hard rule: every factual sentence in Executive Summary cites at least one EV-id |
| Hypothesis cites evidence generated by the hypothesis itself (circular logic) | Hypothesis written before evidence collection | Step 6 validator: every cited EV-id must already exist in evidence.json BEFORE the hypothesis was formed |
| Hallucinated commit SHA, package version, or maintainer name | Reasoning was substituted for an API call | Every factual claim requires a source command + stored raw output as the receipt; no receipt → claim is rejected |
| 10-page report, reader cannot find the verdict | Detail-before-summary order | Executive Summary is always section 1 — verdict + confidence before any detail |
| Single-source evidence treated as VERIFIED | Cross-confirmation skipped | `[VERIFIED]` requires 2+ independent sources; otherwise `[UNVERIFIED]` |
| Compromised verdict but no mitigation handoff | Skill ended at report delivery | Section 7 is mandatory when verdict is COMPROMISED or INCONCLUSIVE-with-risk; route to `owasp-security-checklist` for affected codebase |
| Investigator ran code from the target | Confused dynamic analysis with static forensics | Hard constraint: never execute target code; all inspection is static |
| Investigation feels comprehensive but only used one data source | Single collector instead of fan-out | At least 3 of the 6 forensic surfaces must be exercised; quality check enforces this |
| Skill not activated for "safe to use?" questions | Trigger intents too formal | Trigger intents include casual phrasings ("safe to use", "any red flags", "check this dependency") |
| Secrets pasted into the report verbatim | No redaction step | Step 7 redacts every found secret with `[REDACTED — type]`; raw value goes only to evidence.json under encryption-at-rest |

---

## Quality check

- Executive Summary delivers verdict + confidence in the first paragraph (reader can act in 30s)
- Every factual sentence in the report cites at least one EV-id
- Every cited EV-id exists in `evidence.json` with a `raw_output_path` receipt
- Every `[VERIFIED]` item has ≥2 independent sources; otherwise tagged `[UNVERIFIED]`
- Every hypothesis lists disconfirming evidence AND an alternative benign explanation
- At least 3 of the 6 forensic surfaces (A-F) were exercised
- No code from the target was executed
- All discovered secrets are redacted in the report
- If verdict is COMPROMISED or INCONCLUSIVE-with-risk, section 7 (Immediate Mitigations) is present and actionable today
- Section 8 (Residual Unknowns) is honest — gaps are named, not hidden

---

## Integration

**Standalone** — produces a complete forensic report alone. Optionally:
- **Fed by:** `debugger-5whys-trace` (when tamper is suspected during debugging), `owasp-security-checklist` (when a dep flagged in audit needs deep investigation), external CVE / GHSA / tweet / customer report.
- **Feeds into:** `owasp-security-checklist` (if COMPROMISED verdict, run on affected codebase to map blast radius), incident-response (rotation of secrets, host quarantine), ecosystem health log (append finding summary on completion).
- **On COMPROMISED verdict:** auto-handoff to `owasp-security-checklist` is the default — close the loop, don't leave the verdict orphaned.
