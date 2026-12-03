---
name: splice-surgeon
description: "The mandatory 5-step discipline for editing existing (esp. 100KB+ single-file) apps: unique anchor, derived scope, strict sim, cache bump, live probe — plus the dual-export real-browser-smoke law."
---

# splice-surgeon

Safely change an app that already works. The five steps are ALL mandatory — each exists because
skipping it shipped a real regression (dates in the SSOT doc). `apps/_kit/SPLICE-SURGEON.md` is
the canonical text; this skill makes it fire at plan time.

## The five steps

1. **UNIQUE ANCHOR** — every edit is `s.replace(old,new)` with `assert s.count(old)==1`.
   Never regex over a big file, never offsets. Anchor not unique → widen it.
2. **SCOPE IS LOCAL — derive, never assume.** Helpers (`vi`,`t`,`esc`) may be function-local.
   Spliced code derives its needs or takes arguments. Grep the definition before referencing
   ANY ambient name. (The 2026-08-07 `vi` regression: prod threw while the stubbed sim was green.)
3. **STRICT SIM before ship** (sim-core `strictSim`/`extractRegion`): only bindings the page
   truly provides — NEVER stub a name the code should define (the stub certifies itself).
   300+ calls with a domain-invariant `check()`.
4. **CACHE DISCIPLINE** — bump the sw cache every ship (`pwa_gen.py` re-run does this by
   content-hash; hand-managed sw = bump the name manually).
5. **LIVE PROBE after deploy** — fetch production files with cache-busters, assert THIS
   change's markers. "Deployed" is a claim; the probe is the fact. Deploys stall silently
   (memory: reference-vercel-deploy-traps).

## The environment-is-a-binding law (step-3 generalized)

Dual-export modules (`module.exports` + `window.X`): node require can mask a WRONG window global
name — node sims stay green, the browser throws on first use (so-sach read `window.LedgerCore`
before ship.** A node strict-sim cannot certify script-tag wiring.

## NOT-DO

- Don't re-mold or rewrite a working app to add one feature — splice.
- Don't edit vendored core copies — edit the canonical in `_kit/`, re-copy, bump `?v=` (vendor law).
- Don't touch posted/derived state manually — event-sourced apps change via new events.
- Don't declare done at engine-green — screenshot the changed surface (visual-floor law).

## When NOT to use

- New app from scratch → `app-mold-assembly`.
- New reusable core → `new-core-birth`.
