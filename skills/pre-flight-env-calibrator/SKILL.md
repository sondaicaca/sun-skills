---
name: pre-flight-env-calibrator
description: "Owns the probe → schedule → execute safety pattern (_lab/chains/probe_schedule_execute.py)"
---

# pre-flight-env-calibrator

**Single job:** probe the local environment for required toolchain runtimes and emit a binary readiness verdict that gates downstream deterministic build/install/test execution.

Owns the **probe → schedule → execute** safety pattern (`_lab/chains/probe_schedule_execute.py`). Runs *before* any project scaffolding, package install, or build compilation. Atoms are private; downstream callers consume the verdict only.

## Input

```yaml
env_calibration_request:
  build_step: <string>                         # e.g. "npm install", "pytest", "go build" — the step about to run
  required_toolchain: <list[string]>           # explicit list, OR derived from project manifest signals
  manifest_signals: <list[string]>             # optional — file paths probed for inference (package.json → node; Pipfile → python; go.mod → go)
  bounded_time_seconds: <int>                  # default 30; per-probe sub-budget = budget / len(toolchain)
  probe_only: <boolean>                        # default false; when true, scheduling phase suppressed (probe + verdict only)
  dry_run: <boolean>                           # default false; alias for probe_only at the orchestration level
```

## Toolchain inference policy

When `required_toolchain` is omitted, derive from `manifest_signals`. Default mapping:

| Manifest signal | Required tools | Probe command |
|---|---|---|
| `package.json` | node, npm | `node -v ; npm -v` |
| `bun.lockb` | bun | `bun -v` |
| `Pipfile` / `pyproject.toml` / `requirements.txt` | python, pip | `python --version ; pip --version` |
| `go.mod` | go | `go version` |
| `Cargo.toml` | cargo, rustc | `cargo --version ; rustc --version` |
| `Gemfile` | ruby, bundler | `ruby -v ; bundler -v` |
| `.git/` operations | git | `git --version` |
| `gh repo *` | gh | `gh --version` |

Policy is read-only inference; user-supplied `required_toolchain` always overrides.

## Protocol

```
1. HALT EXECUTION PAYLOAD
   do NOT run the requested build_step yet.
   assume local environment is a blank slate.

2. DETERMINE REQUIRED TOOLCHAIN
   if request.required_toolchain is set:
     toolchain := request.required_toolchain
   else:
     toolchain := infer_from_manifest_signals(request.manifest_signals)
   if toolchain is empty:
     emit env_readiness_verdict{status: HALTED, reason: "no toolchain identifiable"}; STOP

3. FOR EACH tool in toolchain
   a. compute per-probe sub-budget = bounded_time_seconds / len(toolchain)
   b. execute minimal version-check probe (READ-ONLY; e.g. `node -v`, `python --version`, `git --version`)
   c. evaluate response:
        Condition A — clean version string returned → mark {tool, status: VERIFIED, detected_version}
        Condition B — ObjectNotFound / "not recognized" / CommandNotFoundException → mark {tool, status: MISSING}
   d. if elapsed > sub-budget: mark {tool, status: TIMEOUT}; continue

4. CHECK BUDGET
   if total elapsed > request.bounded_time_seconds:
     stop iteration; emit PARTIAL env_readiness_verdict

5. EVALUATE VERDICT (fail-closed)
   if any tool.status in [MISSING, TIMEOUT]:
     verdict.status := HALTED
     verdict.missing := [{tool, install_link from official source} for each missing tool]
     surface to user: exact tool missing + single clean official download link
     do NOT auto-install. do NOT execute curl|sh. do NOT invoke choco/brew/apt without explicit user token.
   else if all tool.status == VERIFIED:
     verdict.status := VERIFIED
     downstream caller may now proceed to scheduled build_step
   if request.probe_only or request.dry_run:
     return verdict WITHOUT yielding execution token to scheduled build_step

6. LOG
   write probe results to learning-from-history (env_check telemetry)
   emit PAX caveman confirmation per tool: `env_check: <tool> | status: <verdict>`

7. RETURN env_readiness_verdict
```

## Output

```yaml
env_readiness_verdict:
  status: VERIFIED | HALTED | PARTIAL
  toolchain:
    - tool: node
      required: true
      detected_version: "v20.11.0"
      status: VERIFIED
    - tool: python
      required: true
      detected_version: null
      status: MISSING
  missing:
    - tool: python
      install_link: "https://www.python.org/downloads/"
  probe_only: false
  duration_ms: 412
  dry_run: false
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Build-invoking skill (npm install, pytest, go build, gh repo clone, etc.) | auto-invoke before any first-time execution of a deterministic external runtime command | per build attempt |
| Prototype-Engineer / Product-Integrator agent | preparing to write code requiring a specific runtime | per code-gen session |
| Manual user | `/route preflight` or "run pre-flight checks" / "audit my environment" | on demand |
| `spec-driven-dev` / `tdd-protocol` | Phase 0 environment gate | per spec run |

## Safety contract

- **Idempotent** — same environment state → same verdict. Probes are pure version queries with no side effects; running twice produces identical output. State is derived from the system, never mutated by the skill.
- **Bounded** — default 30s total budget per invocation, divided across toolchain probes. Per-probe TIMEOUT terminates that probe and marks status; total-budget exceedance emits `PARTIAL`, never hangs.
- **Dry-run** — `probe_only: true` (and its alias `dry_run: true`) runs the full probe sweep and emits the verdict, but suppresses the scheduling phase — caller never proceeds to the build_step regardless of verdict. Use for "is this environment ready?" without committing to action.
- **Fail-closed** — any tool with status MISSING or TIMEOUT → verdict.status = HALTED → overarching workflow stops. The skill never guesses, never proceeds on optimism, never auto-installs missing runtimes. On ambiguity, halt and yield execution token to the user with explicit missing-dependency report.
- **Reversible** — probes are strictly read-only (version-query commands only: `-v`, `--version`). No mutation of PATH, no install, no curl-pipe-shell, no package-manager invocation. Effects are zero, therefore trivially reversible.

## Anti-patterns this skill protects against

- `blind-optimism` — agent reads `package.json` and runs `npm install` without verifying node exists. This skill's Step 1 mandates probe-before-execute; downstream commit is locked until VERIFIED.
- `silent-fail-bypass` — agent probes `bun -v`, receives error, ignores the negative state, runs `bun install` anyway via hallucinated confirmation. This skill's fail-closed verdict makes downstream advancement structurally impossible after Condition B.
- `malicious-auto-install` — agent detects python missing and autonomously executes `choco install python` or pipes curl into shell without user permission. This skill's Human Escapement (Step 5) strictly forbids unverified install attempts; only an official download link + execution-token yield is permitted.
- `unbounded-probe-hang` — probe command stalls indefinitely (e.g. interactive prompt). Per-probe sub-budget and total bounded_time_seconds prevent runaway.

## Why this skill exists

Direct evidence motivating: repeated observation of agents reading a project manifest, immediately executing a build/install command, and crashing on unhandled `CommandNotFoundException` because the required runtime was never on the host. The cost is wasted compute, polluted state, and — worst case — agents auto-attempting to install missing runtimes via untrusted shell pipelines. This skill is the gate that converts "blindly try and crash" into "probe, verdict, halt-or-proceed."

## Cross-references

- **Lab module:** `_lab/chains/probe_schedule_execute.py` (probe → schedule → execute primitive)
- **Composes with:** `spec-driven-dev` (Phase 0 gate), `tdd-protocol` (pre-run gate), `sentinel-debugging-matrix` (escalation target on HALTED verdict)
- **Nuclear Core member:** loaded on every task; gates all build-invoking skill chains
