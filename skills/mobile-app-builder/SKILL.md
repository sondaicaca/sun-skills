---
name: mobile-app-builder
description: "closes the mobile-app-dev gap (zero mobile coverage before)"
---

# mobile-app-builder

**Single job:** scaffold + ship a cross-platform mobile app (React Native / Expo) — screens + navigation, native modules behind a contract, and an EAS/OTA deploy path — from one UI spec that targets a portable IR, not a single platform.

## Input
```yaml
mobile_request:
  app: <string>                  # what the app does
  platforms: [ios, android]
  framework: <expo|react-native> # default expo (managed)
  native_needs: <string|null>    # camera, push, biometrics — anything needing a native module
  dry_run: <boolean>             # default TRUE
```

## Protocol
```
1. SPEC: screens + navigation + state from the brief; reuse web-design-guidelines tokens.
2. PORTABLE UI: one component spec → both platforms; no platform-locked UI unless a native need demands it.
3. NATIVE MODULES: each native need behind a typed contract + a DEGRADED fallback
   (runtime-adapter-mandate — the native module is swappable, not load-bearing).
4. DEPLOY PATH: EAS build + store submission + OTA update channel; route the ship gate to deploy-readiness-gate.
5. GATE (quality-gate-universal): store-policy check (permissions, privacy), tested native bridge; RETURN mobile_plan.
```

## Output
```yaml
mobile_plan:
  framework: "Expo (managed)"
  screens: [Onboarding, Home, Detail, Settings]
  native_modules: [push-notifications{contract, fallback: in-app-banner}]
  deploy: "EAS build → TestFlight/Play → OTA channel"
  fallback: "web-fallback for unsupported devices"
  status: COMPLETE
```

## Safety contract
- **Portable-first** — one UI spec → both platforms; platform-locked UI only where a native need forces it.
- **Native modules have a fallback** — each behind a contract with a degraded path (no hard native dependency).
- **Store-policy gated (fail-closed)** — permission/privacy violations block; ship routes through deploy-readiness-gate.
- **Bounded** — 300s; overrun → PARTIAL. **Reversible** — output is a scaffold + plan; OTA channel allows rollback.

## Anti-patterns this skill protects against
- `platform-locked-ui` — portable IR first. `untested-native-bridge` — native modules tested + fallback'd. `store-policy-violation` — gated before submit.

## Why this exists
