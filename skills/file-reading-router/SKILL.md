---
name: file-reading-router
description: "per_file_size_cap_bytes: <int> # default 524288000 (500MB); files exceeding this → REFUSED"
---

# file-reading-router

**Single job:** classify each incoming file by magic bytes and emit a `file_route` envelope naming the downstream specialist skill.

Owns the upload-triage contract for the Docs-and-Workflow bundle. Runs BEFORE specialist reader skills, not as a replacement. Fills the gap between "user uploaded something" and "the right specialist skill processes it."

## Input

```yaml
file_route_request:
  files: <list of paths — required>             # files or folders to classify
  intent: <string>                              # user's stated goal; drives extraction depth downstream
  bounded_time_seconds: <int>                   # default 30 — total budget across all files
  per_file_size_cap_bytes: <int>                # default 524288000 (500MB); files exceeding this → REFUSED
  peek_bytes: <int>                             # default 1024 — magic-byte sniff window; never read past this in dry_run
  archive_extract_cap_bytes: <int>              # default 524288000 (500MB) — archive bomb guard
  mode: IDENTIFY_AND_ROUTE | IDENTIFY_ONLY      # default IDENTIFY_AND_ROUTE
  dry_run: <boolean>                            # default false; true ⇒ identify-only-no-read (no body reads, no archive extract)
```

## Route table (policy)

Routes are a pure function of detected type. Editable; defaults below.

| Detected type | Target | Action |
|---|---|---|
| PDF | `documents-word-pdf` or `pdf-reading` | route (reading) |
| DOCX | `documents-word-pdf` | route |
| XLSX / CSV / TSV | `spreadsheets-excel-csv` | route |
| PPTX | `presentations-pptx` | route |
| Image (png/jpg/webp/heic) | inline vision description | describe inline (no route) |
| Archive (zip / tar / gz) | self (recurse) | extract to scratch (≤ cap), re-run inventory |
| Code / plain text | inline read | no specialist needed |
| Encrypted / corrupt / unknown | — | REFUSED with reason |

## Protocol

```
1. INVENTORY
   FOR EACH path in request.files
     a. stat → size, name, extension
     b. if size > per_file_size_cap_bytes: mark REFUSED(too_large); continue
     c. peek first request.peek_bytes bytes → magic_signature (hex)
     d. detect type:
        - run `file <path>` for ground-truth content type
        - if `which magika` succeeds, optionally run `magika <path>` for higher accuracy
        - NEVER trust extension alone
     e. ext_match = (extension agrees with detected type); else flag mismatch

2. CLASSIFY + ROUTE
   FOR EACH inventoried file
     a. look up detected_type in route table
     b. if Archive AND NOT request.dry_run AND mode == IDENTIFY_AND_ROUTE:
          extract to scratch dir, gated by archive_extract_cap_bytes
          if extracted size > cap: REFUSED(archive_bomb); abort extract
          recurse into Step 1 on extracted contents
     c. if Encrypted / corrupt / Unknown:
          REFUSED(reason); DO NOT fabricate content
     d. else: emit {name, target_skill, action, extraction_intent: derived from request.intent}

3. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     stop iteration; emit PARTIAL file_route with files processed so far

4. SCOPE EXTRACTION TO INTENT (downstream hint, not done here)
   record extraction_intent per file so the downstream specialist does not over-extract:
     - "summarize" → text only
     - "fix formulas" → headers + first N rows + cell formulas
     - "search content" → full text + structure
   (this skill never reads bodies in dry_run; even in normal mode it only hands off — the
    specialist reader does the actual extraction)

5. LOG + RETURN
   if any REFUSED or flag: surface to user (informational); never block silently
   emit file_route envelope
```

## Output

```yaml
file_route:
  inventory:
    - name: report.pdf
      size: 1843201
      ext: .pdf
      magic_signature: "25504446"          # %PDF
      detected_type: PDF
      ext_match: true
    - name: invoice.pdf
      size: 412330
      ext: .pdf
      magic_signature: "504b0304"          # PK\x03\x04 (zip)
      detected_type: ZIP (likely DOCX)
      ext_match: false
  routes:
    - name: report.pdf
      target_skill: documents-word-pdf
      action: route
      extraction_intent: summarize
    - name: invoice.pdf
      target_skill: documents-word-pdf
      action: route
      extraction_intent: extract_text
  flags:
    - name: invoice.pdf
      reason: "extension says PDF, magic bytes are ZIP — likely a renamed DOCX"
  clarifications: []
  duration_ms: 184
  dry_run: false
  status: COMPLETE
```

### Human-readable rendering (optional, for direct user display)

When invoked manually by a user (not chained), the same envelope may also be rendered:

```
━━━ FILE-READING ROUTER ━━━
Inventory: [N files total]

File-by-file:
  <name>  <size>  <detected-type>  <extension-match: Y/N>  → <target-skill or action>
  ...

Flags (if any):
  ⚠ <filename>: extension says X, content is Y

Needs clarification:
  [questions for user if intent is ambiguous]
━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Specialist reader skill | encounters an unknown / unparseable format → hands off for triage | on demand |
| Master-Overseer | detects files in `/uploads/` that haven't been classified | per session |
| Manual user | upload + "what is this" / "read this upload" / `/route file-reading-router` | on demand |
| Multi-file batch | user uploads ≥2 files together | on upload event |

## Safety contract

- **Idempotent** — the route is a pure function of `(magic_signature, size, intent)`. Re-running on the same file bytes returns the same envelope; second run is a safe no-op (no side effects to undo).
- **Bounded** — peek window capped at `peek_bytes` (default 1KB); per-file size cap (default 500MB); archive extract cap (default 500MB, prevents archive bombs); total time budget (default 30s). Exceeds budget → emits `PARTIAL`, never hangs.
- **Dry-run** — `dry_run: true` (and `mode: IDENTIFY_ONLY`) classifies and emits routes without reading bodies and without extracting archives. The user can preview what would be routed where before any specialist touches the bytes.
- **Fail-closed** — extension/magic mismatch is flagged but classification follows magic; encrypted, corrupt, or genuinely-unknown files return `REFUSED` with a `reason`, never a guess. The skill never fabricates content for files it cannot read. `which magika` is a conditional check, never assumed.
- **Reversible** — classification is read-only by definition. In `dry_run` no archive is extracted; in normal mode archive extraction goes to an isolated scratch dir which downstream consumers (or `artifact-janitor`) reclaim. No GL state, no writes, no mutations to the upload.

## Anti-patterns this skill protects against

- `trust-the-extension` — extension is metadata, not ground truth; magic bytes decide
- `fabricate-on-unreadable` — encrypted/corrupt/unknown files MUST return `REFUSED`, never a guessed summary
- `over-extraction` — extraction_intent is recorded so specialists don't dump a 500-page PDF when the user asked for the conclusion
- `archive-bomb` — `archive_extract_cap_bytes` aborts extraction before the environment blows up
- `assume-magika-installed` — `which magika` check is a conditional, not an assumption
- `silent-mismatch` — extension/magic disagreement always surfaces as a flag

## Why this skill exists

Direct evidence: agents repeatedly opened `.pdf` files that were actually renamed `.zip` / `.docx` / `.exe`, then either crashed the PDF parser or processed garbage. Specialist reader skills (`documents-word-pdf`, `spreadsheets-excel-csv`, `presentations-pptx`) had no shared upstream that classified by magic bytes — each one trusted the extension. This skill is the single triage point that makes the wrong-extension case impossible to silently miss, and the unknown-format case impossible to silently fabricate around.

## Garbage Ledger (historical failures fixed)

**Failure Mode 1 — Trusting the extension.** `.pdf` is actually a renamed `.exe` or `.zip`. PDF parser fails or processes garbage. **Fix:** Step 1d `file` command + magic bytes; `ext_match` flag.

**Failure Mode 2 — Fabricating content for unreadable files.** Encrypted PDF, corrupt archive, unsupported format → agent guesses. **Fix:** Step 2c `REFUSED(reason)` is the only legal response; fail-closed contract.

**Failure Mode 3 — Over-extraction wastes tokens.** 500-page PDF dumped entirely when user only wanted the conclusion. **Fix:** Step 4 records `extraction_intent`; downstream specialist scopes to it.

**Failure Mode 4 — Silent archive bomb.** Uploaded zip contains 10GB of files. **Fix:** Step 2b `archive_extract_cap_bytes` aborts before the environment blows up.

**Failure Mode 5 — Assuming `magika` is installed.** Skill invokes `magika <path>` without checking; command not found; skill fails. **Fix:** Step 1d `which magika` conditional, never assumed.

## Cross-references

- **Hands off to:** `documents-word-pdf`, `spreadsheets-excel-csv`, `presentations-pptx`, `pdf-reading`, `paperless-knowledge-indexer`
- **Composes with:** `artifact-janitor` (scratch dir cleanup post-extract)
- **Receives from:** any skill that encounters an unknown format
