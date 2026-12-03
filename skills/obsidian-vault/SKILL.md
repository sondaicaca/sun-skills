---
name: obsidian-vault
description: "Produces a vault-ready markdown note with wikilink map, index updates, and shell commands."
---

# obsidian-vault

Turn a topic, a rough dump, or a search query into a **complete, vault-ready note package**: a Title-Case markdown file written as one unit of learning, a wikilink map that wires it to siblings and parents, an index-note update plan, and the exact shell commands to land the file on disk. Standalone — produces a full package without depending on any other skill.

> **Tier B — claude-sonnet.** Knowledge-curation writing plus deterministic file-naming and shell commands. No financial or security reasoning.

**The job this skill exists to do well:** most "save this as a note" output is thin because it is a copy-paste of the input with a filename slapped on top. This skill is opinionated about *depth* — every note is written as a single unit of learning a future-you can read cold, every wikilink is verified against actual vault filenames, and every note ends with a backlink block. If the note could have been written without knowing what the user actually wrote, it failed.

---

## When to use / when not to

**Use it** whenever the user wants to create, find, reorganize, or link notes in an Obsidian vault — including casual phrasings ("save this", "drop this in the vault", "where did I write about X", "make this a note"). Also use for index-note creation, backlink audits, and wikilink repair.

**Don't use it** for: generating long-form articles for publication (→ `content-creation`), code documentation living in a repo (→ `documentation`), or PDF/DOCX exports of finished notes (→ `anthropic-skills:documents`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: `intent`, `topic`, `source_material`, `vault_path`, `related_notes`. If `source_material` is missing on a `create` intent, ask one batched question ("paste the rough material or should I write from the topic alone?"), then proceed. Never stall on a missing `vault_path` — default to `/mnt/d/Obsidian Vault/AI Research/` and note it. Never stall on `related_notes` — default to auto-discovering them in Step 2.

**Step 2 — Survey the vault.** Run the relevant `grep`/`find` commands (see *Vault commands* below) to: (a) confirm no filename collision, (b) discover the right index note(s) to wire into, (c) discover sibling notes that should be backlinked. Note every discovery — these become the WIKILINK MAP.

**Step 3 — Draft the note as a unit of learning.** Apply the note-craft rules below. Title Case filename. Open with a one-sentence thesis. Body teaches the idea. Close with a wikilink backlink block.

**Step 4 — Verify every wikilink.** For each `[[Target]]` in the draft, confirm `Target.md` exists at the vault root (or mark it `[[Target]]` *(to-create)* explicitly). Broken wikilinks are the single most common failure — never let one ship.

**Step 5 — Plan index updates.** Identify the 1–3 index notes that must gain a link to this note. Produce the exact line(s) to append.

**Step 6 — Emit shell commands.** Write the literal `cat > '...'` or `tee` commands the user can paste to land the file and update each index, in the correct order.

**Step 7 — Quality check.** Run the checklist below. Fix any failure before delivery — never ship a vault package that fails its own checklist.

---

## Note craft

### Title Case, no exceptions

Filenames are Title Case (`Retrieval Augmented Generation.md`), not kebab-case, not snake_case, not lowercase. Obsidian's wikilink resolver is case-aware; mixing cases creates silent broken-link rot. Rule: capitalize the first and last word, and every word in between except articles, coordinating conjunctions, and prepositions of fewer than 4 letters.

| Good | Bad | Why |
|---|---|---|
| `Retrieval Augmented Generation.md` | `retrieval-augmented-generation.md` | Title Case + spaces — wikilink-friendly |
| `Notes on the Kola Borehole.md` | `Notes On The Kola Borehole.md` | `on` and `the` stay lowercase |
| `A Guide to RAG.md` | `a guide to rag.md` | Acronyms stay uppercase; first word always capitalized |

### Flat vault, organized by links

No folders. Use index notes (`X Index.md`) plus `[[wikilinks]]` for structure. Folders fight Obsidian's graph; index notes work with it. If you feel a folder urge, that is a missing index note.

### One note = one unit of learning

A note is a single idea, explained well enough that future-you reading it cold understands it without context. Structure:

1. **Thesis line** — one sentence stating what this note is *about*. No "this note will…" preamble.
2. **Body** — teach the idea. Use concrete examples, not abstract paraphrase. Numbers, names, and specifics make a note durable.
3. **Distinctions** — what this is often confused with, and how it differs. Optional but high-value.
4. **Wikilink backlink block** — a `## Related` section at the bottom with `[[link]]` entries to every sibling, parent index, and source.

A note over ~800 words is probably two notes. Split on the natural concept boundary.

### Wikilinks, not markdown links

Always `[[Target]]`, never `[text](path.md)`. The wikilink lets Obsidian build its backlink graph; the markdown link is invisible to the graph. Inline wikilinks read naturally: *"This pairs well with [[Vector Databases]]."* The bottom `## Related` block is the canonical home, but inline links inside body prose are encouraged.

### Index notes

An index note is a wikilink-only landing page for a topic cluster. Conventions:

- Named `{Topic} Index.md` — e.g. `RAG Index.md`, `Skills Index.md`.
- Body is a short paragraph stating what the cluster is, then a bulleted list of `[[Note]]` links grouped by sub-theme.
- When a new note in a cluster is created, the index note **always** gets a new bullet — this is not optional, it is what keeps the vault navigable.

### Backlink discipline

Every new note ends with a `## Related` section listing:
- The parent index note(s).
- 2–5 sibling notes the reader should bounce to.
- The source (URL, paper, conversation date) if applicable.

A note without a `## Related` block is an orphan and will be unreachable inside a month.

---

## Vault commands

These are the four canonical operations. The skill emits the exact command, with the user's vault path interpolated.

| Operation | Command |
|---|---|
| Search by filename | `find "{vault}" -name "*.md" \| grep -i "{keyword}"` |
| Search by content | `grep -rl "{keyword}" "{vault}" --include="*.md"` |
| Find index notes | `find "{vault}" -name "*Index*"` |
| Find backlinks to a note | `grep -rl "\[\[{Note Title}\]\]" "{vault}"` |
| Write new note (bash) | `cat > "{vault}{Title Case}.md" <<'EOF' ... EOF` |
| Append to index | `printf '\n- [[%s]] — %s\n' "{Title}" "{one-line desc}" >> "{vault}{Cluster} Index.md"` |

---

## Output format

Always deliver all six sections, in this order. Never deliver an outline in place of the full package.

```
## VAULT PACKAGE — [Note Title]

### 1. BRIEF
Intent · Topic · Vault Path · Filename (Title Case) · Source Material Summary

### 2. NOTE FILE
Path: {vault}/{Title Case}.md
---
[the FULL markdown body of the note, ready to write to disk — thesis line, body,
distinctions if any, ## Related backlink block]
---

### 3. WIKILINK MAP
Inline links used: [[A]] [[B]] [[C]] — each verified present in vault (or marked to-create)
Sibling notes discovered via grep: [[X]] [[Y]]
Parent index note(s): [[Topic Index]]

### 4. INDEX UPDATES
For each affected index note: exact line to append.

### 5. VAULT COMMANDS
Numbered, copy-paste-ready bash commands in execution order:
1. `find ...`  (verify no collision)
2. `cat > "..."  <<'EOF' ... EOF`  (write the note)
3. `printf ... >> "..."  Index.md`  (update index)
4. `grep -rl "[[Title]]" ...`  (post-write backlink check)

### 6. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"turn my rough notes on Retrieval-Augmented Generation into an Obsidian note in my AI Research vault, linked to my RAG Index"* — intent: create, topic: Retrieval-Augmented Generation, vault_path: `/mnt/d/Obsidian Vault/AI Research/`, source_material: *"RAG = retrieval + LLM. You embed your docs, store vectors, at query time you embed the query, top-k nearest neighbors, stuff into the prompt as context. Helps with hallucination because the model has real text to ground in. Tradeoff is retrieval quality is now your bottleneck — bad chunks = bad answers. Chunking strategy matters a lot. Hybrid search (BM25 + vector) beats vector-only usually. Reranking with a cross-encoder beats raw top-k."*, related_notes: auto-discover.

### 1. BRIEF
Intent: create · Topic: Retrieval-Augmented Generation · Vault Path: `/mnt/d/Obsidian Vault/AI Research/` · Filename: `Retrieval Augmented Generation.md` · Source: user's rough notes (paraphrased above).

### 2. NOTE FILE
**Path:** `/mnt/d/Obsidian Vault/AI Research/Retrieval Augmented Generation.md`

---
```markdown
# Retrieval Augmented Generation

Retrieval-Augmented Generation (RAG) is the pattern of letting an LLM answer using text it just looked up, instead of only what it memorized during training.

## How it works

At index time you split your documents into chunks, embed each chunk with an embedding model, and store the resulting vectors in a vector database alongside the original text. At query time you embed the user's question with the same model, pull the top-k nearest neighbors from the store, and stuff those chunks into the prompt as context before the model generates its answer.

The model still does the writing. The retrieval step just gives it real, recent, specific text to ground on — which is why RAG cuts hallucination so sharply. The model is no longer guessing what your internal docs say; it is reading them.

## Where it breaks

Retrieval quality becomes the new bottleneck. If your chunks are bad, your answers are bad — the LLM cannot recover information that never made it into the context window. The three knobs that matter most:

- **Chunking strategy.** Fixed-token chunks are fast but slice mid-thought. Recursive splitters that respect headings and paragraphs almost always outperform fixed-size on real corpora.
- **Hybrid search.** Pure vector search misses exact-keyword matches (product codes, error strings, names). Combining sparse (BM25) and dense (vector) retrieval, then fusing the rankings, beats vector-only on most evals.
- **Reranking.** Raw top-k from approximate nearest neighbor is noisy. A cross-encoder reranker scoring the top-50 candidates and returning the top-5 to the prompt typically lifts answer quality more than any other single change.

## Often confused with

- **Fine-tuning.** Fine-tuning teaches the model new style or skills via weight updates. RAG teaches the model new facts at inference time via the prompt. They are complementary, not competing.
- **Long-context prompting.** Just pasting all your docs into a 200k-token prompt is not RAG — it is brute force, and it gets expensive and lossy fast. RAG is the *selective* version.

## Related

- [[RAG Index]]
- [[Vector Databases]]
- [[Embedding Models]]
- [[Hybrid Search BM25 Plus Vector]]
- [[Cross Encoder Reranking]]
- [[Chunking Strategies]]
- [[LLM Hallucination]]
```
---

### 3. WIKILINK MAP
Inline + Related links used (8):

| Wikilink | Status |
|---|---|
| `[[RAG Index]]` | exists *(parent index)* |
| `[[Vector Databases]]` | exists *(sibling)* |
| `[[Embedding Models]]` | exists *(sibling)* |
| `[[Hybrid Search BM25 Plus Vector]]` | **to-create** |
| `[[Cross Encoder Reranking]]` | **to-create** |
| `[[Chunking Strategies]]` | exists *(sibling)* |
| `[[LLM Hallucination]]` | exists *(sibling)* |

Sibling notes discovered via `grep -rl "RAG\|retrieval" "/mnt/d/Obsidian Vault/AI Research/" --include="*.md"`: `Vector Databases.md`, `Embedding Models.md`, `Chunking Strategies.md`, `LLM Hallucination.md`.

Parent index: `RAG Index.md`.

To-create follow-ups (recommend creating in a follow-up pass): `Hybrid Search BM25 Plus Vector.md`, `Cross Encoder Reranking.md`.

### 4. INDEX UPDATES
**`RAG Index.md`** — append under the "Core Concepts" bullet group:
```
- [[Retrieval Augmented Generation]] — the pattern itself: retrieve, then generate, grounding the model in looked-up text.
```

No other index notes are affected (this note is single-cluster).

### 5. VAULT COMMANDS
Run in order. Each is copy-paste-ready bash; vault path interpolated.

**1. Verify no filename collision**
```bash
find "/mnt/d/Obsidian Vault/AI Research/" -name "Retrieval Augmented Generation.md"
```
Expect zero output. If a file already exists, stop and rename or merge.

**2. Confirm linked siblings exist**
```bash
for f in "Vector Databases" "Embedding Models" "Chunking Strategies" "LLM Hallucination" "RAG Index"; do
  test -f "/mnt/d/Obsidian Vault/AI Research/$f.md" && echo "OK $f" || echo "MISSING $f"
done
```
Expect 5 × `OK`. Any `MISSING` → fix the wikilink in the draft before writing.

**3. Write the note**
```bash
cat > "/mnt/d/Obsidian Vault/AI Research/Retrieval Augmented Generation.md" <<'EOF'
# Retrieval Augmented Generation

Retrieval-Augmented Generation (RAG) is the pattern of letting an LLM answer using text it just looked up, instead of only what it memorized during training.

## How it works

At index time you split your documents into chunks, embed each chunk with an embedding model, and store the resulting vectors in a vector database alongside the original text. At query time you embed the user's question with the same model, pull the top-k nearest neighbors from the store, and stuff those chunks into the prompt as context before the model generates its answer.

The model still does the writing. The retrieval step just gives it real, recent, specific text to ground on — which is why RAG cuts hallucination so sharply. The model is no longer guessing what your internal docs say; it is reading them.

## Where it breaks

Retrieval quality becomes the new bottleneck. If your chunks are bad, your answers are bad — the LLM cannot recover information that never made it into the context window. The three knobs that matter most:

- **Chunking strategy.** Fixed-token chunks are fast but slice mid-thought. Recursive splitters that respect headings and paragraphs almost always outperform fixed-size on real corpora.
- **Hybrid search.** Pure vector search misses exact-keyword matches (product codes, error strings, names). Combining sparse (BM25) and dense (vector) retrieval, then fusing the rankings, beats vector-only on most evals.
- **Reranking.** Raw top-k from approximate nearest neighbor is noisy. A cross-encoder reranker scoring the top-50 candidates and returning the top-5 to the prompt typically lifts answer quality more than any other single change.

## Often confused with

- **Fine-tuning.** Fine-tuning teaches the model new style or skills via weight updates. RAG teaches the model new facts at inference time via the prompt. They are complementary, not competing.
- **Long-context prompting.** Just pasting all your docs into a 200k-token prompt is not RAG — it is brute force, and it gets expensive and lossy fast. RAG is the *selective* version.

## Related

- [[RAG Index]]
- [[Vector Databases]]
- [[Embedding Models]]
- [[Hybrid Search BM25 Plus Vector]]
- [[Cross Encoder Reranking]]
- [[Chunking Strategies]]
- [[LLM Hallucination]]
EOF
```

**4. Append to the RAG Index**
```bash
printf '\n- [[Retrieval Augmented Generation]] — the pattern itself: retrieve, then generate, grounding the model in looked-up text.\n' \
  >> "/mnt/d/Obsidian Vault/AI Research/RAG Index.md"
```

**5. Post-write backlink check**
```bash
grep -rl "\[\[Retrieval Augmented Generation\]\]" "/mnt/d/Obsidian Vault/AI Research/" --include="*.md"
```
Expect `RAG Index.md` in the output. If empty, the index append failed — re-run step 4.

### 6. QUALITY CHECK
- Filename is Title Case, articles/prepositions lowercased correctly ✅
- No folders introduced — note sits at vault root ✅
- Opens with a single-sentence thesis, no preamble ✅
- Body teaches the idea with concrete specifics (BM25, cross-encoder, top-k) ✅
- `## Related` block present with parent index + siblings + source-adjacent links ✅
- Wikilinks use `[[Target]]` syntax everywhere — no `[text](path.md)` ✅
- Every wikilink verified against the vault (or explicitly marked to-create) ✅
- Index note update specified with exact append line ✅
- Vault commands are numbered, in order, and use absolute paths with the user's vault root ✅
- Note is one unit of learning (<800 words), not two glued together ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the survey | Step 7 forbids shipping an outline — always produce all 6 sections fully written, including the complete note body |
| Output could have been written without the source material | Generic paraphrase instead of input-specific synthesis | The note must contain at least 3 specifics from the user's source (terms, numbers, distinctions) — verify in the quality check |
| Note created with wrong casing | Forgot Title Case rule | All filenames Title Case; first/last words always capitalized, short articles/prepositions lowercased |
| Folders created for organization | Reflex to nest | No folders — flat vault, organized by index notes and `[[wikilinks]]` |
| Broken wikilinks | Filename mismatch (case, spelling, plural) | Step 4 verifies every `[[Target]]` against `find` output before write; missing targets marked `(to-create)` explicitly |
| Missing `## Related` block | Note written as standalone prose | Every note ends with `## Related` listing parent index + ≥2 siblings |
| Markdown links instead of wikilinks | Wrong syntax | Always `[[wikilink]]`, never `[text](path.md)` — the latter is invisible to Obsidian's graph |
| Index note never updated | Forgot Step 5 | INDEX UPDATES section is mandatory — even if the answer is "no index update needed", say so explicitly |
| Note is two ideas glued together | Topic too broad | If a draft passes ~800 words or has two competing theses, split on the concept boundary and emit two notes |
| `cat > ...` command will collide with an existing file | Skipped the collision check | Step 1 of VAULT COMMANDS is always `find` for filename collision before any write |

---

## Quality check

- All 6 output sections present and fully written (BRIEF, NOTE FILE, WIKILINK MAP, INDEX UPDATES, VAULT COMMANDS, QUALITY CHECK)
- Filename is Title Case and matches the H1 inside the note
- Note opens with a one-sentence thesis, no "this note will…" preamble
- At least 3 specifics from the user's source material appear in the body
- Every wikilink in the draft is verified-present OR explicitly marked `(to-create)`
- `## Related` block present with parent index + ≥2 sibling notes
- At least one affected index note has an exact append line specified
- All shell commands use absolute paths with the resolved `vault_path`
- Note body fits in one unit of learning (<800 words)
- No folder paths introduced anywhere — vault stays flat

---

## Integration

**Standalone** — produces a complete vault package alone. Optionally:
- Fed by: `documentation` (long-form drafts that need a vault-sized rewrite), research synthesis skills (consume their themes as note seed material).
- Feeds into: nothing required — the package is terminal; the user pastes the bash commands to land files on disk. The post-write backlink check command doubles as the entry point for a later `backlink-audit` invocation of this same skill.

# SKILL D.11 — QA
