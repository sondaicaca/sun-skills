---
name: cli-over-mcp-optimizer
description: "before any MCP tool call, return a structured decision picking native-CLI, MCP, or REST — and the exact piped command if CLI wins"
---

# cli-over-mcp-optimizer

**Single job:** before any MCP tool call, return a structured decision picking native-CLI, MCP, or REST — and the exact piped command if CLI wins.

This skill is the pre-flight gate other skills/agents consult before opening an MCP connection. Its output is consumed by the caller to route execution and minimize JSON/schema token bloat. No deliverable is copied out by a human. For the full engineering workflow suite, see `gstack`.

## Input

```yaml
cli_decision_request:
  action: <string>                     # what the agent is about to do via MCP (required)
  vendor: <string>                     # optional — github | aws | vercel | gcp | ... (inferred from action if omitted)
  prefer: <CLI|MCP|REST|AUTO>          # default AUTO
  bounded_time_seconds: <int>          # default 5 — total budget for the gate
  dry_run: <boolean>                   # default false — preview decision without verifying tool install
```

## Vendor CLI registry

When `vendor` is omitted, infer from `action` keywords. Default registry (extend per project):

| Vendor | Native CLI | Example | Anti-example |
|---|---|---|---|
| GitHub | `gh` | `gh issue list --json number,title --limit 10 \| jq '.[0:5]'` | `github-mcp fetchIssues` |
| AWS | `aws` | `aws s3 ls --output json \| jq '.[]'` | `aws-mcp listBuckets` |
| Vercel | `vercel` (`npx vercel`) | `npx vercel build` | `vercel-mcp` |
| GCP | `gcloud` | `gcloud projects list --format=json \| jq '.[] | .projectId'` | `gcloud-mcp listProjects` |
| Stripe | `stripe` | `stripe customers list --limit 5` | `stripe-mcp` |
| Cloudflare | `wrangler` | `wrangler kv:namespace list` | `cloudflare-mcp` |
| Supabase | `supabase` | `supabase functions list` | `supabase-mcp` |

Registry is editable; unknown vendor → fall to step 5 (`USE_REST` or `USE_MCP` as accepted fallback).

## Protocol

```
1. INTERCEPT
   freeze the impending MCP action
   parse action → infer vendor if not supplied

2. CHECK REGISTRY
   if vendor present in CLI registry:
     candidate_cli = registry[vendor].cli
   else:
     candidate_cli = null

3. VERIFY AVAILABILITY  (skipped when dry_run=true)
   if candidate_cli != null:
     run `command -v <cli>` to confirm install
     run vendor-specific auth probe (e.g. `gh auth status`)
     if either fails: candidate_cli = null; reason = "not_installed_or_unauth"

4. BUILD PIPED COMMAND
   if candidate_cli != null:
     cli_command = registry[vendor].example for the action
     pipe_filter = "| jq '...'" or "| grep ..."   # always pipe; never raw dump
     decision = USE_CLI
   else if prefer == REST OR vendor unknown:
     decision = USE_REST
     cli_command = null; pipe_filter = null
   else:
     decision = USE_MCP                            # accepted fallback
     cli_command = null; pipe_filter = null

5. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     emit PARTIAL with whatever decision is resolved so far
     never hang

6. LOG
   write {action, vendor, decision, reason} to learning-from-history
   if decision == USE_MCP for a vendor that DOES have a CLI → surface (informational) so registry can be updated

7. RETURN cli_decision
```

## Output

```yaml
cli_decision:
  decision: USE_CLI | USE_MCP | USE_REST
  cli_command: <string|null>     # full piped command if USE_CLI, else null
  pipe_filter: <string|null>     # "| jq ..." or "| grep ..." if USE_CLI, else null
  vendor: <string>               # inferred or supplied
  reason: <string>               # short tag — e.g. "cli_available", "not_installed_or_unauth", "no_official_cli"
  duration_ms: <int>
  dry_run: <boolean>
  status: COMPLETE | PARTIAL | SKIPPED
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Any agent about to open an MCP connection | pre-flight gate | every MCP call |
| `gstack` chain | before any vendor API step | per chain run |
| Manual user | `/route cli-over-mcp` or "should I use CLI or MCP" | on demand |
| `debugger-5whys-trace` | when token-bloat or round-trip cost flagged in postmortem | on demand |

## Safety contract

- **Idempotent** — same `action` + same registry state → same `cli_decision`. Re-running the gate before the actual call has no side effect; only logs are appended (de-duplicated by action hash).
- **Bounded** — default 5s total budget per invocation (registry lookup + `command -v` + auth probe). Exceeds budget → emits `PARTIAL` with whatever decision is resolved, never hangs.
- **Dry-run** — `dry_run: true` returns the decision based on the registry alone, without running `command -v` or auth probes; no shell command is executed.
- **Fail-closed** — on ambiguity (unknown vendor, registry missing, auth probe error) the gate returns `USE_MCP` or `USE_REST` with a reason tag — it never invents a CLI command and never proceeds silently.
- **Reversible** — the gate only emits a decision and a log line; it does not execute the chosen command. The caller decides whether to act. Reverting = ignore the returned decision.

## Anti-patterns this skill protects against

- `assuming-cli-installed` — emitting a `gh ...` command without verifying `command -v gh` and auth status.
- `unpiped-json-dump` — `gh api /repos/org/repo/issues` returning a raw blob, which is more token-bloat than the MCP it was meant to replace.
- `unofficial-cli-wrapper` — recommending random npm wrappers; only official vendor CLIs ship in the registry.
- `silent-mcp-fallback` — falling back to MCP without surfacing the reason, so the registry never improves.
- Direct atom bypass

## Why this skill exists

MCP connections inject schema and JSON envelopes into every round-trip, inflating token cost vs. a native CLI piped through `jq` or `grep`. Observed pattern: agents reach for the MCP version of a tool (`github-mcp fetchIssues`) when an official CLI (`gh issue list --json ... | jq ...`) returns the same data for a fraction of the tokens. This gate forces the decision once, deterministically, and logs the cases where MCP was chosen despite a CLI existing — so the registry improves over time instead of the same overhead repeating silently.
