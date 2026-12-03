---
name: pm-eol-message
description: "end-of-life announcement: subject, 6-block body, timeline, channel variants"
---

# pm-eol-message

Turn a rough "we're killing X" instruction into a **complete, ready-to-send end-of-life announcement**: a subject line, a six-block message that leads with user impact, a dated timeline table, and short variants for the channels it has to go out on (email, in-app, changelog). The input is a feature name plus a date and a reason; the output is something a PM can paste into a customer email with no further editing.

> **Tier B — claude-sonnet.** Customer-facing writing under trust and (sometimes) legal constraints. No financial modeling or security reasoning, but tone and timeline correctness matter.

**The job this skill exists to do well:** most deprecation notices fail in one of two opposite ways — they are either cold ("Service X will be discontinued effective immediately") or mushy ("we've made some exciting changes to our roadmap"). Both leave the user not knowing what breaks, when, or what to do. This skill is opinionated about *certainty*: every announcement names the thing precisely, puts the date in the first sentence, gives one concrete action with its own deadline, and offers a real migration path even when nothing directly replaces the feature. If the announcement could have been sent without knowing which specific feature is dying and who relies on it, it failed.

---

## When to use / when not to

**Use it** whenever a feature, API, plan, integration, or whole product is being retired and customers need to be told — including casual framings ("we're sunsetting the old dashboard, draft the note", "how do I tell people the v1 API is going away"). Use it for both the formal email and the in-app/changelog versions.

**Don't use it** for: a price change or plan repackaging where the feature still works (→ `pm-pricing-change-notice` if present, otherwise a general announcement) · a temporary outage or incident (→ `incident-response`) · an internal-only tool removal that no customer sees (a one-line Slack post, not this) · writing the PRD for the *replacement* feature (→ `prd`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: feature name (exact), end date, audience (paid/free/internal/mixed), replacement, the honest reason, migration effort. Two things you must never invent — the **reason** and the **end date**. If either is missing, ask one batched question. If the user still can't give a date, default to *today + 90 days*, state it, and flag it as a placeholder. Everything else can be safely inferred and noted.

**Step 2 — Check the notice window.** Compare the end date to today against the minimum-notice table below. If the window is too short, say so explicitly in your delivery — a notice that violates the minimum is a trust (and sometimes legal) problem, and the PM needs to know before they send it.

**Step 3 — Build the timeline.** Lay out the dated milestones between now and full removal: announcement, any read-only/grace period, the hard end date, data-export deadline. The timeline is what converts "soon" anxiety into "I know what to do and by when."

**Step 4 — Write the six blocks.** Fill the announcement structure in order — what, when, why, what replaces it, what to do, support. Apply the craft rules below. The date appears in the subject line *and* the first sentence.

**Step 5 — Derive channel variants.** The full email is the master. From it, cut a ~2-sentence in-app banner and a ~3-line changelog entry — same facts, same date, shorter.

**Step 6 — Quality check.** Run the checklist below. If any line fails — date buried, no action, no migration path, notice too short and unflagged — fix it before delivery. Never ship a notice that fails its own checklist.

---

## Announcement craft

This is the part that separates a deep notice from a thin one. Each of the six blocks has a specific job and a specific failure mode.

### Block 1 — What is being retired

Name it precisely, with no euphemism. "We are retiring **Legacy CSV Importer**" — not "we're evolving our import experience." Euphemism reads as evasion; the customer's first question is "does this affect the thing I use?" and a vague name forces them to guess. If the feature has a formal SKU or API version, use it verbatim so there is zero ambiguity about scope.

### Block 2 — When it ends (put the date in the first sentence)

The date is the single most important fact in the whole message. It belongs in the **subject line** and in the **first sentence of the body** — not in paragraph three. "On **September 30, 2026**" — never "soon", "in the coming months", or "later this year." Vague timing is the #1 cause of support tickets and churn anxiety; a specific date lets the customer plan and then stop worrying.

Minimum notice windows — if you can't meet these, flag it:

| Audience | Minimum notice | Why |
|---|---|---|
| Paid product / API others build on | **90 days** | Trust and often a contractual/legal obligation; customers have integrations to rework |
| Paid feature (no external dependencies) | **60 days** | Enough time for a workflow change without a code change |
| Free feature | **30 days** | Lower stakes, but still a courtesy that protects the brand |
| Internal tool | none required (still give a heads-up) | No customer impact |

### Block 3 — Why it's ending

Give the honest, customer-centric reason — never "business reasons", never internal politics, never invent one. The test: would this reason make sense *to the person losing the feature*? Good: *"The Legacy Importer can't reliably handle files over 50MB, and the architecture can't be patched further without rebuilding it."* Bad: *"to streamline our product portfolio."*

Then **acknowledge the disruption plainly, once.** "We know switching importers is a change to your workflow." One honest sentence. Do not over-apologize — excessive apology reads as guilt and makes the customer more anxious, not less. Direct, not defensive.

### Block 4 — What replaces it

A migration path with specifics: the exact replacement name, where to find it, and how it compares to what the customer is losing — including any capability gap, stated honestly. If a gap exists, name it; customers find gaps anyway, and finding one you hid destroys the trust the rest of the message was building.

If **nothing** directly replaces it: say so plainly, then explain the closest alternative or workaround that covers the use case. "There is no direct replacement. Most teams using this for X are now doing Y." Stranding the user with no path is the worst failure this skill can produce.

### Block 5 — What customers need to do

**One** clear action, with its **own** deadline and a link. "Re-import your saved templates into Data Sync by **September 23** — [guide link]." Not a list of six things; pick the single action that matters and lead with it. If the migration is **automatic**, say so explicitly and early — "you don't need to do anything; your data moves automatically on Sept 30" — because the customer's default assumption is that they're on the hook.

### Block 6 — Support available

Concrete help, not "contact us." A link to a migration guide, a support email, office hours, or a chat link. The harder the migration (`assisted` or `hard` effort), the more support you offer here — and for a hard migration affecting paid customers, name a human or a dedicated channel, not a generic inbox.

### Tone, across all blocks

- **Direct, not defensive.** "We're retiring X" — active voice. "We've decided to discontinue X" puts a committee between you and the customer.
- **Lead with the user's reality, not your reasons.** Block order is deliberate: what/when (their reality) comes before why (your reason).
- **One acknowledgment of disruption, no grovelling.** Plain sympathy beats a paragraph of apology.
- **No vague timing anywhere.** Every date is a real date.

### A note on the special case: the low-usage justification

If the reason is "few people use this," remember the people who *do* use it rely on it heavily — they are your highest-friction segment, not your lowest. Pair a low-usage reason with *extra* migration help for that segment, not less. A notice that says "almost nobody uses this so we're removing it" and then offers a self-serve doc is telling your most loyal users they don't matter.

---

## Output format

Always deliver all five sections, in this order. Never deliver an outline or a bare template in place of the filled package.

```
## EOL ANNOUNCEMENT — [Feature Name]

### 1. BRIEF
Feature · End date · Audience · Replacement · Reason · Migration effort · Notice window (days, and whether it meets the minimum)

### 2. ANNOUNCEMENT
Subject: [Feature Name] is retiring on [DATE]

[Full six-block message, every block written out — what, when, why, what replaces it,
what to do, support — signed off. Ready to paste into an email.]

### 3. TIMELINE
| Date | Milestone |
| ... | ... |   (announcement → grace/read-only → hard end → export deadline)

### 4. CHANNEL VARIANTS
In-app banner (~2 sentences): [...]
Changelog entry (~3 lines): [...]

### 5. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"write an EOL message — we're retiring our Legacy CSV Importer on Sept 30, paid customers, the replacement is the new Data Sync; reason is the old importer breaks on large files and we can't keep patching it"* — feature: Legacy CSV Importer · end_date: 2026-09-30 · audience: paid · replacement: Data Sync · reason: can't reliably handle large files, architecture not patchable · migration_effort: self-serve (inferred — templates must be re-imported).

### 1. BRIEF
Feature: **Legacy CSV Importer** · End date: **September 30, 2026** · Audience: **Paid customers** · Replacement: **Data Sync** (covers the same use case; supports files >50MB; saved import templates must be re-created) · Reason: Legacy CSV Importer fails on large files and its architecture can't be patched further · Migration effort: **Self-serve** — customers re-import their saved templates · Notice window: **138 days** from today (2026-05-15) — meets the 90-day paid-product minimum ✅

### 2. ANNOUNCEMENT

**Subject:** Legacy CSV Importer is retiring on September 30, 2026

We're retiring the **Legacy CSV Importer** on **September 30, 2026**. After that date it will no longer be available, and saved imports that rely on it will stop running.

**Why we're making this change:** The Legacy CSV Importer was built for small files, and it fails or times out on imports over roughly 50MB. We've patched it repeatedly, but the underlying architecture can't be made reliable without rebuilding it — so we've put that effort into **Data Sync** instead. We know switching importers is a real change to your workflow, and we want to make the move as smooth as possible.

**What replaces it:** **Data Sync** covers everything the Legacy CSV Importer did and handles large files reliably — we've tested it well past 1GB. It also adds scheduled and incremental syncs. One honest difference: your **saved import templates do not carry over automatically**. You'll need to re-create them in Data Sync once, and after that they're reusable like before. Data Sync is already available under **Settings → Data → Data Sync**.

**What you need to do:** Re-create your saved import templates in Data Sync by **September 23, 2026** — that gives you a week of overlap to confirm everything works before the Legacy Importer is switched off. We've written a step-by-step guide that maps each Legacy setting to its Data Sync equivalent.
→ **[Migration guide: Legacy CSV Importer → Data Sync](#)**

**If you need help:** Reply to this email to reach our support team directly, or join one of our **migration office hours** every Tuesday and Thursday through September — [book a slot](#). If you run a large or complex import setup, ask for a guided migration and we'll walk through it with you.

We know changes like this are disruptive, and we don't take that lightly. Thank you for being a long-time user of the CSV Importer — if anything about Data Sync doesn't fit your workflow, tell us at [feedback@…](#) and we'll dig in.

— The Data Platform team

### 3. TIMELINE

| Date | Milestone |
|---|---|
| May 15, 2026 | Announcement sent to all paid customers; migration guide published |
| Jun 1, 2026 | In-app banner goes live in the Legacy CSV Importer screen |
| Sep 1, 2026 | Legacy CSV Importer enters read-only mode — existing imports run, no new templates can be created |
| Sep 23, 2026 | Recommended deadline to finish re-creating templates in Data Sync (1-week overlap buffer) |
| Sep 30, 2026 | Legacy CSV Importer is fully retired and removed |

### 4. CHANNEL VARIANTS

**In-app banner (~2 sentences):**
The Legacy CSV Importer retires on September 30, 2026 — Data Sync replaces it and handles large files reliably. Re-create your saved templates by September 23 → [Migration guide](#).

**Changelog entry (~3 lines):**
**Deprecation: Legacy CSV Importer** — retiring September 30, 2026.
Use **Data Sync** (Settings → Data → Data Sync) instead — it supports files over 50MB and adds scheduled syncs.
Action required: re-create saved import templates in Data Sync by September 23. [Migration guide](#).

### 5. QUALITY CHECK
- Feature named precisely, no euphemism ("Legacy CSV Importer") ✅
- End date in the subject line and the first sentence ✅
- Reason is honest and customer-centric, not "business reasons" ✅
- Disruption acknowledged once, plainly, without grovelling ✅
- Migration path is specific — exact replacement name, location, and the honest template-gap ✅
- Exactly one required action, with its own deadline and a link ✅
- Concrete support, with extra help offered for complex setups ✅
- Notice window checked: 138 days ≥ 90-day paid minimum ✅
- Timeline gives dated milestones, including a grace period and export/overlap buffer ✅
- Channel variants carry the same date and action as the master ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full deliverable | Skill stopped at the structure/template and didn't write the message | Step 6 forbids shipping an outline — every block is written out as send-ready prose |
| Announcement could have been sent for any feature | Generic filler instead of the specific feature, audience, and capability gap | Reference the actual feature name, the real reason, and the honest comparison to the replacement |
| The date is buried in paragraph three | Led with the "why" instead of the user's reality | Date goes in the subject line and the first sentence |
| No migration path — user is stranded | Treated "nothing replaces it" as "nothing to say" | Even with no direct replacement, name the closest alternative or workaround |
| Notice is too short and nobody flagged it | Skipped the notice-window check | Step 2 compares end date to the minimum table and flags a violation in delivery |
| "We've decided to discontinue…" | Passive, committee voice creating distance | Active and direct: "We're retiring X" |
| Vague timing ("soon", "in the coming months") | Real date wasn't pinned in the brief | Lock the date in Step 1; if truly unknown, default to +90 days and flag it as a placeholder |
| Low-usage reason with no extra help | Forgot that low-usage users who rely on it are high-friction | Pair a low-usage reason with *more* migration support for that segment |
| Five actions in a list | Tried to cover every edge case in the main message | One required action; edge cases go in the migration guide, not the announcement |
| Hidden capability gap | Wanted the replacement to sound seamless | State the gap honestly — customers find it anyway, and a hidden gap destroys trust |

---

## Quality check

- All five sections present and fully written — the ANNOUNCEMENT is send-ready prose, not a template.
- Feature named precisely; no euphemism.
- End date appears in both the subject line and the first sentence.
- Reason is honest and customer-centric — not "business reasons", not invented.
- Disruption acknowledged exactly once, plainly.
- Migration path is specific: exact replacement name, where to find it, and any capability gap stated honestly. If nothing replaces it, the closest alternative is named.
- Exactly one required customer action, with its own deadline and a link (or "automatic" stated explicitly).
- Support is concrete, with more offered for harder migrations.
- Notice window checked against the minimum table; any shortfall is flagged in the BRIEF.
- Timeline has dated milestones including a grace period and an export/overlap buffer.
- Channel variants carry the same date and action as the master announcement.

---

## Integration

**Standalone** — produces a complete, send-ready announcement package alone. Optionally:
- Fed by: `pm-discovery` (user research on who is affected and how heavily) — use it to sharpen the audience segment and the support offer.
- Feeds into: `prd` (if the replacement feature still needs a PRD) · `marketing:email-sequence` (if the EOL needs a multi-touch reminder campaign rather than a single send).
