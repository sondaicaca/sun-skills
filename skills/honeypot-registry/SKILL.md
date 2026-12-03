---
name: honeypot-registry
description: "— DEFENSIVE (shared signal source)"
---

# honeypot-registry

> **Tier B — DEFENSIVE (shared signal source).** A honeypot is an artifact a *legitimate* user or agent would **never**
> touch — an unlinked path, a CSS/aria-hidden link, a `robots.txt`-disallowed trap, a hidden form field, a fake API key.
> Touching one is therefore a near-zero-false-positive hostile tell. This skill is the **single source of truth** for
> that set: it mints the artifacts, proves each is unreachable by honest navigation, rotates them so they can't be
> fingerprinted, and answers one question — *did this request hit a honeypot?* Both `concentric-ring-gauntlet` (a ring)
> and `labyrinth-tarpit` (entry-gate condition b) read THIS, instead of each inventing its own ungoverned trigger.

**Single job:** own the honeypot artifact set and expose `hit_check(request) → {hit, artifact_id, kind}` so every
defense skill corroborates against the SAME triggers. Mint only artifacts proven unreachable by legitimate use (fail-safe).

> **Runtime-agnostic** — output is a portable HONEYPOT_REGISTRY (artifact set + hit_check policy) usable with any LLM including a local model (Ollama/LM-Studio); no hosted dependency (`api: none`, runs offline).

## Activation Triggers

- A defense skill needs the "honeypot trigger" signal (gauntlet ring, tarpit entry gate, auditor contradiction input).
- Minting/rotating/retiring decoy paths or links; auditing that no real nav path reaches a registered honeypot.
- Answering "did this actor hit a trap a human never would?"

## Step-by-Step Instructions

**Step 0 — One registry, not many (canonicalize).** There is exactly ONE honeypot set. The gauntlet and the tarpit MUST
read it; they must never hard-code their own. Two ad-hoc sets drift, and a trigger one skill trusts but the other doesn't
is exactly the "owned by neither" gap this closes.

**Step 1 — Mint an artifact + classify its kind.** Choose: `unlinked-path` (a URL referenced nowhere in real nav),
`invisible-link` (in the DOM but CSS/aria-hidden so only a non-rendering scraper follows it), `robots-disallowed`
(explicitly `Disallow`-ed — an honest crawler obeys, a hostile one ignores), `hidden-form-field` (a field humans never
see; only a form-stuffer fills it), or `fake-api-key`/`fake-credential` (a planted secret that should never be used).

**Step 2 — Prove no legitimate path reaches it (fail-closed reachability check).** Before registering, verify a real
user/agent has no honest route to the artifact (not linked from real nav, hidden from rendering, robots-disallowed). If
you can't prove it's unreachable, **do not register it** — a honeypot a human could trip is a false-positive factory and
violates `prioritize-by-cost-of-being-wrong`.

**Step 3 — Make the decoy look real to a crawler.** The artifact must be plausible as a real link/field to the
scraper that finds it (consistent templating/markup) while being invisible/forbidden to a human — otherwise it neither
attracts the bot nor stays hidden from people. The signal tells one story: "ordinary to a machine, untouchable to a human."

**Step 4 — Seed + rotate (repeat-with-variation).** Tag each artifact with a seed and a `rotated_at`; rotate the locators
periodically so the honeypot set can't be fingerprinted, cached, or diffed across sessions. Rotation never changes the
rule (unreachable-by-humans), only the specific locators.

**Step 5 — Expose `hit_check` (pure lookup).** Given a request, return `{hit, artifact_id, kind, why_no_human_would_hit}`.
This is read-only and idempotent. It does NOT decide the response — the gauntlet/tarpit combine it with the auditor's
verdict for corroboration. A hit alone is strong but is still corroborated before any capture (fail-safe everywhere).

## Output Format

```
HONEYPOT REGISTRY — [date]   (DEFENSIVE · single source of truth)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ARTIFACTS:
 H2 invisible-link    <a aria-hidden>             seed=… rotated=…  human-reachable: NO ✅
 H3 robots-disallowed /trap/*  (Disallow)         seed=… rotated=…  human-reachable: NO ✅
HIT_CHECK(req):  hit=[y/n] · artifact=[id] · kind=[…] · why-no-human: "[unlinked/hidden/disallowed]"
CONSUMERS:       concentric-ring-gauntlet (ring) · labyrinth-tarpit (entry-gate cond b)
REACHABILITY:    every artifact proven unreachable by honest nav BEFORE registering ✅ (else not registered)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Integration Hooks

**Pipeline (defense, detect→gate→divert):** `signal-coherence-auditor` (verdict + independent_contradiction_count) +
**`honeypot-registry`** `hit_check` (the corroborating trap signal) → `concentric-ring-gauntlet` (a ring + capture
condition) → `labyrinth-tarpit` (entry-gate condition b). **Pairs with:** `threat-modeler` (what a trap should bait).

**distinct_from:** `signal-coherence-auditor` (cross-checks many signals for contradiction; this owns ONE signal source —
the trap set — and answers hit/no-hit); `labyrinth-tarpit` (the trap a confirmed hostile is diverted INTO; this is the
small unreachable bait whose being-touched is a *trigger*, not the maze itself); `firewall-configurator` (allow/deny
rules; this mints decoys nobody honest reaches).

## Garbage Ledger

**SD-H1 — Two ad-hoc honeypot sets.** Symptom: the gauntlet and the tarpit each invent their own trap paths → drift, and
a trigger one trusts the other doesn't. Fix: Step 0 — ONE registry, both consume it (`canonicalize`).

**SD-H2 — A honeypot a human can hit.** Symptom: a "trap" path is actually linked from real nav → real users tripped,
false positives. Fix: Step 2 fail-closed reachability check; if unreachability isn't proven, don't register.

**SD-H3 — Static, fingerprintable traps.** Symptom: the same trap locators forever → attackers learn + avoid them. Fix:
Step 4 seed + rotate (`repeat-with-variation`); rotate locators, keep the rule.

**SD-H4 — Hit treated as a verdict by itself.** Symptom: capture on a lone honeypot hit with no other corroboration. Fix:
Step 5 — `hit_check` only REPORTS; the gauntlet/tarpit corroborate it with the auditor before any capture (fail-safe).
