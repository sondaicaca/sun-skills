---
name: desktop-app-shipper
description: "decide Tauri-vs-Electron by selector, then ship: sign → notarize → distribute (releases/brew/winget/direct) → auto-update"
---

# desktop-app-shipper

> **Runtime-agnostic** — `api: none`: output is a portable DESKTOP_SHIP_PLAN; runs fully offline with any LLM including a local model (Ollama/LM-Studio). No paid dependency.

**Single job:** take a working web-stack codebase (or CLI tool) to a SHIPPED desktop product — framework decision by selector (not fashion), per-OS signing/notarization chain, distribution channels, and an update strategy that matches each channel's actual behavior.

## TOOL SNAPSHOT (Tauri and the Homebrew status verified 2026-10-28: Tauri 2.12.5 still the newest stable, 3.0 still alpha.5; no Homebrew release since 7.0.0; the rest verified 2026-10-28; perishable — re-verify before production)
- **Tauri 2.x is the 2026 default for NEW lightweight apps** (current stable: 2.12.5, 2026-10-21; 3.0.0 alphas published since 2026-09-26, alpha.5 on 2026-10-14 - pre-release, so 2.x stays the production default); plugin system on Rust crates; mobile targets via system WebViews. **Size/RAM/start-time figures are THIRD-PARTY community benchmarks, not vendor-published** — Tauri's only official claim is "a minimal Tauri app can be less than 600KB". Commonly cited community numbers (~8 MB vs ~165 MB installer, ~45 MB vs ~180 MB idle RAM, ~1.4 s vs ~3.2 s cold start) are directionally right; do not quote them as fact in a client-facing doc.
- **Electron remains correct when**: the team is Node-deep, you need a specific Electron-only plugin, or you need pixel-identical rendering everywhere (Electron ships its own Chromium). Tauri's hidden cost is **WebView inconsistency** — WebKitGTK on Linux lags on CSS prefixes/fonts; budget a 3-OS visual test matrix.
- **macOS distribution outside the App Store** = 4-step pipeline: sign (Developer ID cert, $99/yr program) → package → notarize (`xcrun notarytool`) → staple the ticket.
- **Homebrew notarization/Gatekeeper deadline — STATUS UNSETTLED, do not treat as in force.**
  checked 2026-09-14 — Homebrew **7.0.0 shipped 2026-09-13** and its post contains **ZERO** occurrences
  of "notariz" or "gatekeeper"; its Casks section covers only link/upgrade behaviour. The claim traces to
  the 5.0.0 notes ("removing macOS Gatekeeper bypass behaviours", pub. 2025-11-12), but that it took
  effect this month is NOT evidenced by the release that would have announced it. Ship signed +
  notarized regardless — that is Apple's requirement, not Homebrew's, and it is unconditional. What is
  unverified is only whether homebrew-cask is disabling casks on these grounds *now*. Read
  Homebrew/homebrew-cask's own deprecation policy before quoting a date to anyone.
- **Homebrew Intel → Tier 3: LANDED 2026-09-13 in 7.0.0** (brew.sh, acc. 2026-09-14). The July
  prediction was right and is now fact: no routine `x86_64` bottle builds, existing bottles remain,
  updated formulae may require **source builds** on Intel. **Two dates, do not collapse them:** Tier 3
  is NOW; Homebrew keeps *running* on Intel until **September 2027**, unsupported, after which migrate
  to MacPorts. Homebrew's own `.pkg` installer is Apple-Silicon-only and needs Sequoia 15+.
- **ALSO Tier 3 as of 7.0.0, and this one was never on our radar: macOS Sonoma 14** — no new bottles;
  Sequoia 15+ is required for bottles and `.pkg` installation. macOS 10.15 and earlier are removed
  outright. Sonoma is a version plenty of working machines still run, so this bites wider than Intel.
- **CI BREAKAGE, effective immediately (7.0.0, "Now"):** `Homebrew/actions/*@master` is **removed** —
  pin a CalVer release or a full SHA; and the `ghcr.io/homebrew/ubuntu22.04` image is **gone** — use
  `ghcr.io/homebrew/brew`. A pipeline pinned to either broke on 2026-09-13 with no change on your side.
  Third-party formula `post_install` and cask `*flight` blocks are deprecated in favour of `*_steps`
  (official taps reject them now; third-party taps warn until 2027-12-11; `brew style --fix` converts
  the common hooks).
- **brew + winget do NOT auto-update your app** — users must run `brew upgrade` / `winget upgrade`. Any security-relevant app distributed direct needs an in-app updater (Tauri updater plugin / electron-updater) with signed update manifests.
- **Three habits worth copying (MechvibesDX, MIT, studied 2026-10-27):** (1) the updater checks the download's SHA-256 against a published `SHA256SUMS.txt` BEFORE install, and "Later" keeps the verified file ready instead of re-downloading; (2) usage telemetry = one anonymous ping per launch (OS, app version, locale, a random session id made fresh each launch and never stored), opt-out in Settings, input data never sent and masked in logs; (3) a permission screen that is honest about state — on macOS, Input Monitoring reads "Granted" yet only works after a relaunch, so the app says so instead of showing a green tick that is not true yet. Refuse a status line that reports a permission or update as working before it is.
- **Thin URL-wrapper shortcut (Pake — tw93/Pake):** when the desktop "app" is just a hosted URL (e.g. wrap a live Vercel app — knowledge-craft, the Studio — as a downloadable native shell), `pake <url> --name X --icon` ships a ~5 MB Tauri shell in one command (system WebView; inject CSS to hide web nav). Use for distribution-only wrappers; for a real app with its own lifecycle use the full sign→notarize→update pipeline above, NOT Pake. (scouted 2026-06-21)

## Input
```yaml
desktop_request:
  app: <string>                    # what it does; existing web codebase or CLI?
  targets: [macos, windows, linux]
  kind: <gui|cli|both>
  team_stack: <string>             # decides the framework selector's tie-breaks
  distribution: <channels|null>    # default: github-releases + brew + winget
  dry_run: <boolean>               # default TRUE
```

## Protocol
```
1. FRAMEWORK SELECT (classify decision by reversibility — this choice is near-irreversible, decide with the selector not the trend):
   new + lightweight + perf/size matters → Tauri 2.x · Node-deep team / Electron-only plugin / must render identically → Electron
   · CLI-only → no framework: single static binary per target (Go/Rust-class), skip to step 3.
   Record WHY in the plan; cite the regime variable (team stack × rendering-consistency need × size budget).
2. PORTABLE UI: one UI spec → all targets; WebKitGTK quirks list opened as a tracked test-matrix item, never discovered by users.
3. SIGN CHAIN (pinned attested supply chain — unsigned binaries are availability-debt):
   macOS: Developer ID → sign → notarytool → staple. Windows: Authenticode (EV or standard) — unsigned = SmartScreen wall.
   Linux: checksums + a signed release manifest minimum. CLI via brew formula: exempt from notarization; GUI cask: MANDATORY by September 2026.
4. CHANNELS: GitHub Releases (canonical artifacts + checksums) → brew (cask/formula) → winget manifest → direct download.
   Each channel entry states its UPDATE behavior honestly (manager-pulled vs in-app).
5. UPDATE STRATEGY: package-manager channels rely on user-pulled upgrades; direct-download builds REQUIRE the in-app updater
   with a signed manifest (prove control by round tripping a secret shape — the updater verifies the publisher, never a bare URL).: update-check failures surface to the user, never swallowed.
6. GATE: route ship through deploy-readiness-gate; release artifacts hash-pinned; RETURN desktop_ship_plan.
   Missing signing identity → status BLOCKED-ON-SIGNING (fail-closed: never ship unsigned GUI builds "temporarily").
```

## Output
```yaml
desktop_ship_plan:
  framework: "Tauri 2.x (selector: new app, 12MB budget, team knows TS+some Rust)"
  sign_chain: [macos: "DevID→notarytool→staple", windows: "Authenticode EV", linux: "sha256 + signed manifest"]
  channels: [github-releases, brew-cask, winget, direct+updater]
  update_strategy: "in-app updater (signed manifest) for direct; brew/winget user-pulled — release notes nudge"
  test_matrix: [macos-webkit, windows-webview2, linux-webkitgtk-css-prefixes]
  status: COMPLETE
```

## Safety contract
- **Fail-closed on signing** — no unsigned GUI distribution, including "temporarily for testing"; BLOCKED-ON-SIGNING is an honest verdict.
- **Update manifests signed** — an updater that trusts a bare URL is a supply-chain hole.
- **Selector recorded** — the framework choice carries its evidence; re-litigation is cheap, silent fashion-following is not.
- **Bounded** — 300s; overrun → PARTIAL. **Reversible** — output is a plan + scaffold; channels roll back by yanking a release.

## Anti-patterns this skill protects against
- `platform-locked-ui` — portable spec first. silent automation failure — update checks surface failures. premature lock in — framework chosen by selector with recorded evidence, not default.

## Why this exists
Recon 2026-06-11: lifecycle coverage strong through deploy, but desktop = ZERO and distribution = the named critical gap. One skill covers both because for desktop they are the same decision surface (the framework choice constrains the signing/update story).
