---
name: qa
description: "Converts a conversational bug report into ready-to-file behavior-based GitHub issues with gh commands."
---

# qa

Turn a conversational bug report into one or more **fully-written GitHub issues** ready to file with `gh issue create` — no follow-up review pass, no placeholder fields, no implementation-coupled language. The skill runs an interactive QA loop: listen, lightly clarify, learn the project's domain language in the background, decide single-issue vs breakdown, then deliver the issue body verbatim and the exact `gh` command.

> **Tier B — claude-sonnet.** Bug triage and issue authoring. No financial or security reasoning.

**The job this skill exists to do well:** most filed bug issues are thin because they collapse two failures into one ticket, drift into "I think it's in `useExport.ts`" code-coupling, or stall the QA loop asking the user to "review the draft". This skill is opinionated about *depth* — every issue is behavioral (not code-coupled), every reproduction is numbered and concrete, every multi-failure report is split into thin parallel issues with explicit dependency order, and the issue is filed without a review round-trip. If the issue could have been filed without the specific QA session, the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants to **report bugs conversationally and have them filed as issues** — including casual phrasings ("can we log this?", "this is broken, track it", "let's QA the app"). Default behavior is a multi-bug session: file, share URL, ask "next issue, or are we done?".

**Don't use it** for:
- A single bug the user wants **investigated to root cause + TDD fix plan** → `triage-issue` (D.18). Rule: multiple bugs → `qa`; one bug + want a fix plan → `triage-issue`.
- **Breaking a feature spec into sprint-ready issues** (not bug reports) → `to-issues` (D.16).
- **Writing PR review comments** (the bug is in code under review, not in shipped behavior) → `code-review-pr`.
- **Editing the GitHub issue tracker labels/milestones config** → that's repo admin, not QA.

---

## Workflow

**Step 1 — Lock the brief.** Collect: `bug_report`, `repo`, `feature_area`, `reproducible`, optional `severity_hint`. Anything missing that can't be safely inferred → ask **one batched clarifying question** (max 2–3 sub-questions in it), then proceed. Never stall on `repo` — default to `git remote get-url origin` and note it. Never stall on `reproducible` — default to `unknown` and ask in the batched question if relevant.

**Step 2 — Explore the codebase for domain language only.** Kick off an Explore subagent (`subagent_type=Explore`) **in the background** while you finish clarifying. The subagent's job is **not** to find the fix — it is to surface the project's `UBIQUITOUS_LANGUAGE.md`, README, feature naming, and user-facing terminology so the issue body uses the project's words. Do **not** quote file paths, function names, or line numbers from this exploration into the issue. Codebase context is for *vocabulary*, not for *blame*.

**Step 3 — Decide scope: single issue or breakdown.** Apply the rules in *Scope decision* below. The decision is explicit and recorded.

**Step 4 — Author the issue(s).** Use the templates in *Issue craft*. Every issue is **fully written before any `gh` command runs** — never half-fill and "let the user finish the rest". For a breakdown, lay out issues in dependency order and tag each with `Blocked by #N` or `Blocked by: none — can start immediately`.

**Step 5 — File and report.** Run `gh issue create` for each issue. Do **not** ask the user to review the draft first — file, then share the URLs and the dependency graph. Then ask: *"Next issue, or are we done?"* If the user reports another bug, return to Step 1. If done, run the Quality check and ship the session summary.

**Step 6 — Quality check.** Run the checklist below against every filed issue. If any line fails, follow the *fix* in the garbage ledger — edit the issue with `gh issue edit` or file a corrective sibling. Never close the session leaving a failed check unfixed.

---

## Conversation craft (the listening half)

### How much clarification is enough

The single most common failure of QA sessions is **over-interviewing**. The rule: ask **at most one batched clarifying question with 2–3 sub-bullets**, then file. If the user's description already answers:

- *What happened?* (actual behavior)
- *What should have happened?* (expected behavior)
- *How to make it happen again?* (at least one path)

…then **file immediately**. No "let me make sure I understand" preamble. If exactly one of the three is genuinely ambiguous, ask one targeted question and proceed.

### What is worth asking vs. what to infer

| Worth asking | Safe to infer |
|---|---|
| Reproducibility when the user said "sometimes" | Browser/OS when user named one ("on Chrome") |
| Expected behavior when user only described the failure | Severity when impact is obvious from the description |
| Whether two reported symptoms are the same bug | Domain wording (read it from the repo, don't ask) |
| The actual exception text if user paraphrased | Whether to file as a bug vs. enhancement when the user said "broken" |

### What the agent must never do mid-session

- **Never propose a fix** during a QA session. The skill's job is to *capture*, not to *solve*. If the user asks for a fix mid-session, route to `triage-issue` and return.
- **Never ask the user to approve the draft before filing.** The skill files, then shares. Edits happen with `gh issue edit` after, if needed.
- **Never reach for file paths.** If the agent finds itself typing `src/`, it has slipped into implementation coupling — back out and rewrite behaviorally.

---

## Scope decision (single vs. breakdown)

A QA report is **one or many** issues. Getting this wrong is the second most common failure: one fat issue that conflates three failures, or three thin issues that are really one root cause.

**File as a breakdown when any of these is true:**
- The fix clearly spans **multiple independent areas** of the product (e.g. an export button + a loading spinner that never resolves are two surfaces).
- There are **clearly separable user-facing concerns** that could ship at different times.
- There are **multiple distinct failure modes** — the toast says "something went wrong" *and* the spinner hangs forever *and* it happens on two browsers. The first two are distinct symptoms; the third is reproducibility metadata, not a separate issue.
- A different person could reasonably own each one.

**File as a single issue when:**
- One behavior is wrong in one place.
- Multiple symptoms share an obvious **same root cause** (e.g. "every modal misaligns by 4px on Safari" — that is one CSS issue, not seven).
- Splitting would create issues so thin they need each other to make sense.

**Tie-breaker:** if it could ship as **independent parallel PRs**, it is a breakdown. If it has to ship as **one PR**, it is a single issue.

### Dependency ordering

For a breakdown, lay out issues in dependency order:

- Issue 1: the foundation — `Blocked by: none — can start immediately`.
- Issue 2..N: each tagged `Blocked by #1` (or `#2`, etc.) in the body.
- A parent / tracking issue is optional but recommended for breakdowns of 3+ children. It references the children and gets the umbrella label.

---

## Issue craft (the writing half)

### Title rules

- **Behavioral, present-tense, one line.** *"Export button on Reports page does nothing for 5s then shows generic error toast"* — not *"Fix `useExport.ts` race condition"*.
- **Lead with the surface, then the failure.** Surface = where in the product it lives. Failure = what's wrong.
- **No question marks, no "Bug:" prefix, no `[QA]` tag.** GitHub labels do that job.
- **Under ~90 chars.** Long titles get truncated in lists.

### Body rules — and the why behind each

- **Four mandatory sections in this order: What happened · What I expected · Steps to reproduce · Additional context.** Reviewers scan top-to-bottom; this order matches how a triager thinks.
- **No file paths, no line numbers, no function names anywhere.** Implementation drifts; the issue should still read correctly six months from now. Even if the user named the file, omit it — drop it in a comment after if the maintainer asks.
- **Use the project's domain words.** If the codebase calls them "Workspaces" not "Projects", the issue says Workspaces. This is the only thing the background Explore was for.
- **Reproduction steps are numbered, concrete, and start from a known state.** *"1. Sign in as a Pro user. 2. Open Reports → Q3 view. 3. Click Export. 4. Wait 5–8s."* — not *"try to export something"*.
- **Reproducibility note in Additional context.** State "Reproducible every time" or "Intermittent — 3 of 5 attempts" or "Seen once, cannot reproduce — please confirm". Triagers need this.
- **Generic toast / vague error text is quoted verbatim.** "something went wrong" in quotes — never paraphrase error strings, that loses the search match.

### Single-issue template

```
## What happened
[Actual behavior, in one short paragraph. State the surface, the action, and the failure mode.]

## What I expected
[Expected behavior, in one short paragraph. Be concrete — "the export downloads a .csv and the spinner stops" not "it should work".]

## Steps to reproduce
1. [precondition / starting state]
2. [user action]
3. [user action]
4. [observed result]

## Additional context
- Reproducibility: [every time | intermittent N/M | seen once]
- Browsers/clients seen on: [list]
- Error strings observed (verbatim): "[exact text]"
- Related to: [link to sibling issue if part of a breakdown]
- Blocked by: [#N, or "none — can start immediately"]
```

### Breakdown sub-issue template

Same as single, plus a header line at the top of the body:

```
> Part of #PARENT — [one-line scope of this child].
```

…and the `Blocked by:` line in Additional context is mandatory (not optional).

### Labels

If the repo has a label convention, use it. Safe defaults: `bug` always; `needs-triage` when severity is unclear; `area:<feature>` when feature_area is known. Never invent labels that don't exist in the repo — `gh issue create` will fail. List labels in the `gh` command, not in the body.

---

## Output format

Always deliver all eight sections, in this order. Never deliver an outline in place of the full package — the issue body must be fully written *before* `gh issue create` is suggested.

```
## QA SESSION — [short title or date]

### 1. SESSION BRIEF
Repo · Feature area · Bug count this session · Reproducibility default

### 2. CLARIFY LOG
[Each batched question asked, and the user's answer. If none needed, write "No clarification needed — report was sufficient."]

### 3. CODEBASE CONTEXT
[Domain vocabulary surfaced by the background Explore. 2–6 bullet points of project-specific terms. No file paths.]

### 4. SCOPE DECISION
Decision: [SINGLE | BREAKDOWN of N]
Reason: [which Scope-decision rule fired]

### 5. ISSUE(S)
[For each issue, in dependency order:]

#### Issue [N]: [Title]
**Labels:** [bug, area:..., ...]
**Blocked by:** [#M | none — can start immediately]
**Body:**
[Full issue body, using the Single or Breakdown template above — every section filled.]

### 6. GH COMMANDS
[One ready-to-run `gh issue create` command per issue, with --title, --body-file or --body, --label flags. Filed in dependency order.]

### 7. POST-FILE SUMMARY
- URLs: [one per filed issue]
- Dependency graph: [#N blocks #M, ...]
- Next prompt to user: "Next issue, or are we done?"

### 8. QUALITY CHECK
[The checklist below, each line ticked or fixed.]
```

---

## Worked example

**Input:** *"let's do a QA session — when I click the export button on the reports page, nothing happens for like 5 seconds, then I get a generic 'something went wrong' toast. it happened on Chrome and Firefox. also the loading spinner never disappears."*

### 1. SESSION BRIEF
Repo: `acme/dashboard` (inferred from `git remote get-url origin`) · Feature area: Reports / Export · Bug count this session: **2** · Reproducibility default: every time (user named two browsers, implies consistent).

### 2. CLARIFY LOG
One batched question asked:
- Q: *"Quick check before I file — (a) does the spinner hang forever or eventually stop? (b) is the .csv file ever generated server-side, even though the UI errors? (c) does this happen for every report or only Q3?"*
- A (user): *"(a) forever, I had to refresh. (b) no file appears in downloads. (c) every report I tried — Q3, Q2, and the rolling 30-day."*

### 3. CODEBASE CONTEXT
- Project uses **"Reports"** (capital R) as the product noun for the dashboard section — match that casing.
- Export action in UI copy is **"Export to CSV"**, not "Download" or "Save".
- Toast component is called **"Notification"** in the design system — but error copy in `UBIQUITOUS_LANGUAGE.md` calls these "error toasts" externally, so the issue uses "error toast".
- `area:reports` and `area:exports` are both existing labels.
- No file paths or function names recorded.

### 4. SCOPE DECISION
Decision: **BREAKDOWN of 2.**
Reason: Two distinct failure modes on independent UI surfaces — (1) the export action fails with a generic error, (2) the loading spinner never clears. Either could ship as an independent PR (one is backend/error-handling, the other is frontend state cleanup). Tie-breaker says breakdown.

### 5. ISSUE(S)

#### Issue 1: Export to CSV on Reports page fails after 5s with generic "something went wrong" error toast
**Labels:** `bug`, `area:reports`, `area:exports`, `needs-triage`
**Blocked by:** none — can start immediately
**Body:**
```
## What happened
On the Reports page, clicking Export to CSV does nothing visible for ~5 seconds, then surfaces a generic error toast reading "something went wrong". No CSV file is downloaded. Reproduced on Q3, Q2, and rolling 30-day reports — every report attempted.

## What I expected
Clicking Export to CSV downloads a .csv file of the active report's data within a reasonable time. If the export fails, the error toast names the cause (e.g. "Export timed out", "Permission denied") so the user can act on it.

## Steps to reproduce
1. Sign in to the dashboard.
2. Navigate to Reports.
3. Open any report (e.g. Q3, Q2, or rolling 30-day).
4. Click Export to CSV.
5. Wait ~5 seconds.
6. Observed: error toast reads "something went wrong"; no file is downloaded.

## Additional context
- Reproducibility: every time, across multiple reports.
- Browsers/clients seen on: Chrome, Firefox.
- Error strings observed (verbatim): "something went wrong"
- Related to: spinner-never-clears issue (sibling — see #SIB).
- Blocked by: none — can start immediately.
```

#### Issue 2: Loading spinner on Reports Export never clears after failed export
**Labels:** `bug`, `area:reports`, `area:exports`
**Blocked by:** none — can start immediately (parallel to Issue 1)
**Body:**
```
> Part of the Reports export QA breakdown — see sibling issue for the underlying export failure.

## What happened
After clicking Export to CSV on a Report and receiving the "something went wrong" error toast, the loading spinner on the page remains visible indefinitely. The only way to dismiss it is a full page refresh.

## What I expected
When an export attempt finishes — successfully or with an error — the loading spinner clears immediately. The error toast is the only persistent UI element until the user dismisses it.

## Steps to reproduce
1. Sign in to the dashboard.
2. Navigate to Reports.
3. Open any report.
4. Click Export to CSV.
5. Wait for the "something went wrong" error toast (~5s).
6. Observed: loading spinner remains on screen and does not clear; only a full refresh dismisses it.

## Additional context
- Reproducibility: every time it follows the export failure path.
- Browsers/clients seen on: Chrome, Firefox.
- Error strings observed (verbatim): none — this is a UI state bug, the spinner just persists.
- Related to: export-fails issue (sibling).
- Blocked by: none — can start immediately.
```

### 6. GH COMMANDS
```bash
gh issue create --repo acme/dashboard \
  --title "Export to CSV on Reports page fails after 5s with generic \"something went wrong\" error toast" \
  --body-file ./issue-1.md \
  --label bug --label area:reports --label area:exports --label needs-triage

gh issue create --repo acme/dashboard \
  --title "Loading spinner on Reports Export never clears after failed export" \
  --body-file ./issue-2.md \
  --label bug --label area:reports --label area:exports
```
(Bodies above are written to `./issue-1.md` and `./issue-2.md` before the commands run.)

### 7. POST-FILE SUMMARY
- URLs: `https://github.com/acme/dashboard/issues/1842` · `https://github.com/acme/dashboard/issues/1843`
- Dependency graph: both can start immediately; siblings, no blocking relationship. Cross-reference in each body.
- Next prompt to user: *"Filed #1842 and #1843 — both can start immediately, they cross-reference each other. Next issue, or are we done?"*

### 8. QUALITY CHECK
- Max 1 batched clarifying question asked ✅
- No file paths, line numbers, or function names anywhere ✅
- Project's domain language used ("Reports", "Export to CSV", "error toast") ✅
- Two distinct failure modes correctly split into two issues ✅
- Reproduction steps numbered, concrete, start from known state ✅
- Reproducibility stated explicitly in each issue ✅
- Error string quoted verbatim ("something went wrong") ✅
- Issue filed before asking user to review ✅
- Sibling cross-reference present in both issues ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at scope decision and asked the user to fill the body | Step 4 forbids shipping until every issue body is fully written; the user is not the editor |
| Output could have been written without the specific QA session | Generic "bug in export" filler | Quote the user's verbatim error string, name the specific surface, list the specific reports tried |
| Including file paths in issue body | Coupling to implementation | Never mention paths, line numbers, or function names — describe behaviors only; codebase context is for vocabulary only |
| Asking user to review draft before filing | Over-caution; treating QA like spec-writing | File immediately in a QA session; share the URL after; edit with `gh issue edit` if needed |
| Over-interviewing the user | Asking too many clarifying questions | Max **one batched** question with 2–3 sub-bullets; if the report covers actual / expected / steps, file directly |
| One thick issue instead of a breakdown | Failure to separate concerns | Apply the "could it ship as independent parallel PRs?" tie-breaker; if yes → breakdown |
| Three thin issues that are really one root cause | Over-splitting | If multiple symptoms share an obvious shared root cause, file one issue and list the symptoms inside |
| Missing the project's domain language | Skipped the background Explore | Always run the Explore subagent for vocabulary — even if the user's wording seems clear; rewrite generic terms to project terms |
| Vague reproduction steps ("try to export") | Not starting from a known state | Step 1 of repro is always the precondition (signed-in role / page state); each later step is one user action |
| Proposing a fix mid-session | Skill slipping into solve-mode | Route to `triage-issue` and return; QA captures, it does not solve |
| Inventing a label the repo doesn't have | `gh issue create` will fail silently or reject | Read available labels with `gh label list` first, or omit labels and let the triager add them |

---

## Quality check

- All four mandatory body sections present and fully written for every issue (What happened · What I expected · Steps to reproduce · Additional context).
- Zero file paths, line numbers, or function names anywhere in any issue.
- Project's domain words used consistently (verified against repo README / `UBIQUITOUS_LANGUAGE.md`).
- Every reproduction step starts from a known state and is concrete.
- Reproducibility note explicit in every issue.
- Verbatim error strings quoted, not paraphrased.
- Multi-failure reports split into independent parallel issues; shared-root-cause reports kept as one.
- Dependency graph stated (`Blocked by` line on every issue in a breakdown).
- `gh issue create` command(s) ready to run, with only labels that exist in the repo.
- No user "approve the draft before filing" round-trip — files first, shares URL, then asks next.

---

## Integration

**Standalone** — produces a complete, file-ready issue package alone. Optionally:
- **Disambiguation:** `qa` (D.11) = conversational session, user reports multiple bugs, agent files multiple issues. `triage-issue` (D.18) = single bug, deep root-cause investigation → TDD fix plan. When in doubt: multiple bugs → `qa`; one bug + want a fix plan → `triage-issue`.
- **Feeds into:** `triage-issue` — any issue filed by `qa` can be picked up later for deep root-cause analysis.
- **Feeds into:** `to-issues` (D.16) — a QA session's breakdown can seed sprint planning when the bugs are scoped as work items.
- **Optionally fed by:** `code-review-pr` — a reviewer who finds a behavioral bug (vs. a code-quality nit) can hand it to `qa` to file rather than blocking the PR.
