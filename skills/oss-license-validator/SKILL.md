---
name: oss-license-validator
description: "Validates OSS license compatibility, classifies copyleft obligations, and blocks incompatible pairings."
---

# oss-license-validator

Validates OSS license compatibility, classifies copyleft obligations, and blocks known incompatible license pairings before they create IP liability.

## Activation Triggers

- User wants to use an open-source library and needs to know their obligations
- User is selecting a license for their own project
- User asks if two licenses are compatible
- User needs to audit a codebase for license conflicts
- User asks about AI training data licensing obligations

## Router

| Task | Go to |
|---|---|
| Choose a license for new project | **→ A: License Selection** |
| Check compatibility of two licenses | **→ B: Compatibility Check** |
| Audit existing codebase | **→ C: Codebase Audit** |

---

## A - License Selection

| Goal | Recommended License | Why |
|---|---|---|
| Maximum freedom, permissive | MIT (Expat) | Simple, permissive, GPL-compatible |
| Permissive + patent protection | Apache 2.0 | Adds explicit patent grant - prefer over MIT for substantial programs |
| Weak copyleft (library) | LGPL v2.1 or v3 | Users can link without copyleft obligation |
| Strong copyleft | GPL v3 | All derivatives must be GPL. Network use: AGPL v3 |
| Data / content | CC BY 4.0 (attribution) or CC0 (public domain) | |

**Never recommend** original 4-clause BSD (obnoxious advertising clause, GPL-incompatible). Always use 3-clause BSD or preferably MIT.

---

## B - Compatibility Check

**GPL v3 compatibility matrix (most restrictive common case):**

| License | GPL v3 Compatible? | Notes |
|---|---|---|
| MIT (Expat) | YES | Fully compatible |
| Apache 2.0 | YES (GPLv3 only) | Not compatible with GPLv2 alone |
| LGPL v2.1 | YES | With "or later" clause |
| MPL 2.0 | YES | With secondary license compatibility |
| CDDL 1.0 | NO | Incompatible with GPL - never link |
| 4-clause BSD | NO | Advertising clause breaks compatibility |
| AGPL v3 | YES | Strongest copyleft, network use triggers |

**Hard blocks - never link these with GPL code:**
- CDDL (Common Development and Distribution License)
- Original 4-clause BSD
- JSON License ("Good, not Evil" clause = nonfree)
- Hippocratic License (ethical restrictions = nonfree, violates freedom 0)
- Python v1.6b1 through v2.1 (Virginia law clause = GPL-incompatible)

---

## C - Codebase Audit

1. Run `licensee` or `FOSSA` to scan all dependencies.
2. Flag any CDDL, 4-clause BSD, or nonfree license dependencies.
3. For each GPL dependency: confirm all combined works are also GPL-licensed.
4. For Apache 2.0 dependencies combined with GPL: confirm using GPLv3 (not GPLv2-only).
5. Check for RPSL (RealNetworks Public Source License) - requires litigation in Seattle, WA specifically.
6. Document findings in a license manifest: `{package, license, version, compatible: bool, notes}`.
7. Escalate incompatibilities to legal counsel before release.

---

## Garbage Ledger

**Failure Mode 1 - Recommending 4-clause BSD**
Suggesting the original 4-clause BSD license which contains the "obnoxious BSD advertising clause" making it GPL-incompatible. Always use 3-clause BSD or MIT instead. Detection: any recommendation of "BSD license" without specifying 2-clause or 3-clause is a red flag.

**Failure Mode 2 - Linking CDDL with GPL**
Combining CDDL-licensed code (e.g., OpenSolaris components) with GPL code in the same binary. These licenses are fundamentally incompatible. Detection: any project mixing CDDL and GPL dependencies is a hard block.

**Failure Mode 3 - MIT vs Expat confusion**
Using "MIT License" as an unambiguous term when it is dangerously ambiguous - multiple different licenses use this name. Always specify "Expat License" or "MIT (Expat)" and link to the SPDX identifier. Detection: any license identified only as "MIT" without disambiguation.

**Failure Mode 4 - Approving nonfree ethical licenses**
Recommending licenses like the JSON License ("Good, not Evil") or Hippocratic License as "open source." These violate freedom 0 (freedom to use for any purpose) and are not OSI-approved. Detection: any license with use-case restrictions is nonfree by definition.

**Failure Mode 5 - Weak permissive over Apache 2.0 for substantial programs**
Recommending MIT over Apache 2.0 for large programs without noting that Apache 2.0 includes explicit patent grants that protect users from patent treachery. For substantial programs, Apache 2.0 is the stronger choice. Detection: MIT recommendation for any non-trivial program without patent grant discussion.
