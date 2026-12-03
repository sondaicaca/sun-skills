---
name: cli-tool-shipper
description: "package + distribute a CLI tool: runtime decision (static binary vs runtime-managed), channels with signed checksums, version/update honesty"
---

# cli-tool-shipper

**Single job:** take a working CLI tool to INSTALLED-ON-USER-MACHINES — packaging decision by selector, channels matched to the audience, integrity artifacts on every channel, and version/update behavior stated honestly per channel.

Sibling of desktop-app-shipper (GUI). Key asymmetry inherited from its TOOL SNAPSHOT (verified 2026-09-14; Homebrew **7.0.0** read at brew.sh on that date — Intel is now **Tier 3** and **macOS Sonoma 14 is too**, so a CLI formula may need **source builds** on both; Homebrew runs on Intel only until **Sept 2027**. The notarization deadline this file leaned on is **unsettled** — 7.0.0 never mentions Gatekeeper; see desktop-app-shipper. CI: `Homebrew/actions/*@master` and the `ubuntu22.04` image are **removed as of 2026-09-13**): **brew FORMULAE (CLI) are exempt from Apple notarization** (the Sept-2026 cask mandate is GUI-only) — CLI distribution is therefore radically cheaper than GUI; exploit that.

## Input
```yaml
cli_request:
  tool: <string>                   # what it does; language/runtime it's written in
  audience: <devs|ops|general>     # decides channel priority
  targets: [macos, windows, linux]
  channels: <list|null>            # default by selector below
  dry_run: <boolean>               # default TRUE
```

## Protocol
```
1. PACKAGING SELECT (classify decision by reversibility — recorded, not fashionable):
   Go/Rust/Zig source → single static binary per target (zero runtime dependency; the default when possible)
   Node source, dev audience → npm (npx-able); Python source, dev audience → pipx/uv-tool (NEVER bare pip into system)
   runtime-language source + GENERAL audience → package the runtime: binary bundlers (pkg/bun-compile/PyInstaller-class) and
   accept the size cost — "install Node first" loses general users at the door.
2. CHANNEL MAP (most-specific rule per audience — resolve to the most specific rule):
   devs → GitHub Releases (canonical) + brew formula + cargo/npm/pipx (whichever is native to the tool's ecosystem)
   ops → above + container image (the CLI as `docker run` fallback) + apt/rpm repo only if fleet-managed
   general → installer script (curl|sh WITH checksum verification inline) + brew + winget
   Every channel entry STATES its update behavior: brew/winget/cargo/npm = user-pulled; installer-script = none.
3. INTEGRITY (pinned attested supply chain — every channel, no exceptions):
   sha256 checksums published beside artifacts + a signed release manifest (minisign/cosign-class);
   brew formula points at the checksummed tarball (brew verifies); curl|sh installers MUST verify the checksum
   before exec — an unverified curl|sh is the CLI's bare-URL-updater hole.
4. VERSION POLICY: semver + `--version` always; breaking CLI-flag changes = major bump (flags are API);
   changelog per release (the release IS the documentation of change).
5. UPDATE BEHAVIOR (honest, never silent): a CLI must NEVER self-modify silently — at most an update NOTICE
   (version check, opt-out flag, failures surfaced per) pointing at the user's
   own install channel ("brew upgrade x" / "npm i -g x"). Self-replacing binaries are GUI-updater territory;
   in a CLI they break the package manager's ownership of the file.
6. GATE: completions (bash/zsh/fish) + man page or --help discipline; route ship through deploy-readiness-gate;
   RETURN cli_ship_plan.
```

## Output
```yaml
cli_ship_plan:
  packaging: "static binary (Go) per target (selector: compiled source, general audience)"
  channels: [github-releases, brew-formula, winget, "curl|sh installer with inline sha256 verify"]
  integrity: ["sha256SUMS beside artifacts", "minisign-signed release manifest", "installer verifies before exec"]
  version_policy: "semver; flags are API; changelog per release"
  update_behavior: "notice-only version check (opt-out), points at the install channel; never self-modifies"
  status: COMPLETE
```

## Safety contract
- **No unverified curl|sh** — installer scripts verify the checksum inline or the channel is cut.
- **No silent self-update** — notice only; the package manager owns the binary.
- **Update behavior stated per channel** — brew/winget/npm are user-pulled; saying otherwise is a lie in the README.
- **Bounded** — 300s; overrun → PARTIAL. **Reversible** — releases can be yanked; managers pin prior versions.

## Anti-patterns this skill protects against
- Silent automation failure

## Why this exists
