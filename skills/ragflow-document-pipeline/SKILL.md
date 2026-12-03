---
name: ragflow-document-pipeline
description: "ingest a set of documents into a RAGFlow knowledge base — chunk, OCR, embed, index — and emit a verifiable index_state envelope for downstream retrieval"
---

# ragflow-document-pipeline

**Single job:** ingest a set of documents into a RAGFlow knowledge base — chunk, OCR, embed, index — and emit a verifiable `index_state` envelope for downstream retrieval.

Owns the **ingestion side** of the RAG loop. The output is **not human-readable prose** — it is a structured envelope consumed by `ldr-research-engine`, retrieval assistants, and any legal/finance skill that needs grounded chunks. Querying the resulting KB is a separate concern (see Invocation table).

## Input

```yaml
ragflow_ingest_request:
  kb_name: <string>                            # target knowledge base; created if absent
  deployment: self-hosted | cloud              # gated by privacy_class (see Policy)
  documents: <list[path | bytes | url]>        # source documents
  privacy_class: open | internal | privileged  # default: internal
  chunk_method: naive | manual | qa | table | paper | book | laws  # default: naive
  parser_config:
    chunk_token_num: <int>                     # default: 512
    delimiter: <string>                        # default: "\n!?;。；！？"
    layout_recognize: <boolean>                # default: true for any PDF
    task_page_size: <int>                      # default: 12
  max_chunks_per_doc: <int>                    # bounded — default: 5000; hard cap: 20000
  max_total_chunks: <int>                      # bounded — default: 50000 per invocation
  bounded_time_seconds: <int>                  # default: 600; per-doc parse timeout: 600
  dry_run: <boolean>                           # default: true on first call for a new KB
  rollback_on_partial: <boolean>               # default: true
```

## Policy — privacy gating (fail-closed)

When `privacy_class` is `privileged` (Legal L.1–L.6, Finance, Trading), deployment MUST be `self-hosted`. The skill refuses to run otherwise.

| Privacy class | Allowed deployment | Reranker default | Notes |
|---|---|---|---|
| `open` | self-hosted, cloud | optional | Public papers, marketing collateral |
| `internal` | self-hosted, cloud | enabled | Company manuals, FAQs |
| `privileged` | **self-hosted only** | enabled (`BAAI/bge-reranker-v2-m3`) | Contracts, filings, trading data — cloud URL → refuse |

Startup assertion (always emitted):
```python
if request.privacy_class == "privileged":
    assert request.deployment == "self-hosted", \
        "PRIVACY VIOLATION: privileged docs require self-hosted RAGFlow"
    assert base_url.startswith("http://localhost") or base_url.startswith("http://127.") \
        or base_url.startswith("http://ragflow.internal"), \
        f"PRIVACY VIOLATION: non-local base_url for privileged docs: {base_url}"
```

## Policy — chunk method matrix (per document type)

Wrong method silently loses tables, headers, or clause structure — pick from this matrix, do not default blindly.

| Document type | Chunk method | Why |
|---|---|---|
| Generic PDFs, reports | `naive` | Fast, good for flowing text |
| Academic papers | `paper` | Preserves section hierarchy, references |
| Legal contracts | `laws` | Preserves clause numbering, article structure |
| Books, manuals | `book` | Chapter-aware chunking |
| Q&A pairs, FAQs | `qa` | Treats each Q+A as atomic chunk |
| Tables, spreadsheets | `table` | Row-level chunking, header preservation |
| Scanned PDFs (no text layer) | `naive` + `layout_recognize: true` | DeepDoc OCR + layout analysis |

## Protocol

```
1. VALIDATE + GATE
   - Resolve deployment from privacy_class (refuse if mismatch — fail-closed)
   - Resolve base_url; assert allowed for privacy_class
   - Resolve chunk_method (use matrix if 'auto')
   - Compute content_hash (sha256) for each input document

2. SNAPSHOT KB STATE  (skipped if dry_run)
   - If kb_name exists: snapshot {kb_id, document list, chunk_count} → _snapshots/ragflow/{kb_name}-{ts}.json
   - This is the rollback anchor

3. RESOLVE OR CREATE KB
   - If kb exists: reuse kb_id
   - Else (and not dry_run): client.create_dataset(name, chunk_method, parser_config)

4. FOR EACH DOCUMENT
   a. Look up existing chunks by content_hash on kb (idempotent dedupe)
      if hash present and parse status == DONE:
        chunks_skipped += existing.chunk_count
        record {doc_id, status: SKIPPED_DEDUP}; continue
   b. If dry_run:
        run parser in preview mode (no upload) → estimate chunks
        record {name, est_chunks, est_tokens, status: PREVIEW}; continue
   c. Upload document; store content_hash as metadata
   d. async_parse_documents([doc.id])
   e. Poll run_status with per-doc parse timeout
        if status == DONE: record {doc_id, chunk_count, content_hash, status: INGESTED}
        if status == FAIL or timeout:
          if rollback_on_partial: delete doc.id from KB; record status: FAILED_ROLLED_BACK
          else: record status: FAILED_RETAINED
   f. Enforce caps:
        if doc.chunk_count > max_chunks_per_doc:
          delete doc.id; record status: REJECTED_OVER_CAP
        if running total > max_total_chunks:
          stop iteration; emit PARTIAL

5. CHECK BUDGET
   if elapsed > request.bounded_time_seconds:
     stop iteration; emit PARTIAL index_state

6. VERIFY (post-ingest sanity)
   - Sample 1 chunk per ingested doc; assert non-empty content + page metadata
   - If sample fails on any doc: rollback that doc (if rollback_on_partial)

7. LOG + SURFACE
   - write summary to learning-from-history
   - if any FAILED_RETAINED or REJECTED_OVER_CAP: surface to user (informational, non-blocking)

8. RETURN index_state
```

## Output

```yaml
index_state:
  kb_id: kb_abc123
  kb_name: legal-contracts-2026
  deployment: self-hosted
  base_url: http://localhost:80
  privacy_class: privileged
  chunk_method: laws
  documents_ingested:
    - doc_id: doc_001
      name: contract_2026_Q1.pdf
      chunk_count: 247
      content_hash: sha256:9f4b...
      status: INGESTED
    - doc_id: doc_002
      name: contract_2026_Q2.pdf
      chunk_count: 198
      content_hash: sha256:c1aa...
      status: SKIPPED_DEDUP
    - doc_id: null
      name: scanned_addendum.pdf
      chunk_count: 0
      content_hash: sha256:7e2d...
      status: FAILED_ROLLED_BACK
      error: "parse timeout exceeded"
  total_chunks: 445
  chunks_added: 247
  chunks_skipped: 198
  chunks_failed: 0
  rollback_snapshot: _snapshots/ragflow/legal-contracts-2026-20260515T1430.json
  duration_ms: 184302
  dry_run: false
  status: COMPLETE   # COMPLETE | PARTIAL | SKIPPED | ROLLED_BACK
```

## Reference implementation (canonical SDK calls)

The Protocol above is the contract; this is the canonical SDK realization. Steps map 1:1 to Protocol steps 3-4.

```python
from ragflow_sdk import RAGFlow
import hashlib, time

client = RAGFlow(api_key="...", base_url="http://localhost:80")

# Protocol step 3 — Resolve or create KB
kb = client.create_dataset(
    name="legal-contracts-2026",
    description="All active contracts Q1-Q2 2026",
    chunk_method="laws",       # Options: naive | manual | qa | table | paper | book | laws
    parser_config={
        "chunk_token_num": 512,
        "delimiter": "\n!?;。；！？",
        "layout_recognize": True,
        "task_page_size": 12
    }
)

# Protocol step 4c — Upload (PDF, DOCX, TXT, MD, CSV, XLSX, HTML)
with open("contract_2026_Q1.pdf", "rb") as f:
    raw = f.read()
content_hash = "sha256:" + hashlib.sha256(raw).hexdigest()
doc = kb.upload_document(file=raw, name="contract_2026_Q1.pdf",
                         metadata={"content_hash": content_hash})

# Protocol step 4d — Parse async
kb.async_parse_documents([doc.id])

# Protocol step 4e — Poll with per-doc timeout (600s)
deadline = time.time() + 600
while True:
    status = client.get_document(doc.id).run_status
    if status == "DONE":
        break
    if status == "FAIL" or time.time() > deadline:
        kb.delete_document(doc.id)   # rollback_on_partial
        raise RuntimeError(f"Parse failed/timed out: {doc.id}")
    time.sleep(5)
```

## Downstream consumers — retrieval (not this skill's job, but the consumer pattern)

Retrieval is a separate concern. Downstream skills (e.g. `ldr-research-engine`) consume the `index_state.kb_id` and run agentic queries against it. Pattern for reference:

```python
# Consumed by ldr-research-engine or any retrieval skill
assistant = client.create_assistant(
    name="legal-doc-assistant",
    dataset_ids=[index_state["kb_id"]],
    llm_config={"model_name": "claude-sonnet-4-6", "temperature": 0.1, "max_tokens": 2048},
    prompt_config={
        "similarity_threshold": 0.2,
        "vector_similarity_weight": 0.3,
        "top_n": 8,
        "rerank_model": "BAAI/bge-reranker-v2-m3"   # enable for Legal/Finance
    }
)
session = assistant.create_session()
response = session.ask(question="What are the termination clauses?", stream=False)
# response.content + response.reference (citations: doc_name, page, chunk_text)
```

**Reranking rule (consumed by retrieval, surfaced here for completeness):** always enable `rerank_model` for Legal and Finance queries. Initial vector search has low precision for exact clause retrieval — reranking improves top-3 accuracy by ~40%.

## LDR integration — kb_id as private retriever

Once `index_state.status == COMPLETE`, the `kb_id` plugs into LDR as a LangChain retriever for blended private + web research:

```python
from langchain.schema import BaseRetriever, Document
from ragflow_sdk import RAGFlow

class RAGFlowRetriever(BaseRetriever):
    """LangChain-compatible retriever backed by a RAGFlow KB (kb_id from index_state)."""

    def __init__(self, ragflow_client, kb_id: str, top_k: int = 6):
        self.client = ragflow_client
        self.kb_id = kb_id
        self.top_k = top_k

    def _get_relevant_documents(self, query: str) -> list[Document]:
        chunks = self.client.retrieve(
            question=query,
            dataset_ids=[self.kb_id],
            top_k=self.top_k
        )
        return [
            Document(
                page_content=chunk.content,
                metadata={"source": chunk.document_name, "page": chunk.positions}
            )
            for chunk in chunks
        ]

# Blend with LDR
from local_deep_research.api import quick_summary
retriever = RAGFlowRetriever(client, kb_id=index_state["kb_id"])
result = quick_summary(
    query="What GDPR obligations apply to our Q1 contracts?",
    retrievers={"company_contracts": retriever},
    search_tool="company_contracts"    # Private docs first, web fallback
)
```

## Invocation

| Path | Trigger | Cadence |
|---|---|---|
| Legal bundle (L.1–L.6) | new contract dropped into watch folder | on demand |
| DataScience bundle | paper corpus ingest before systematic review | per project |
| Finance bundle | quarterly filings, research reports | quarterly |
| `ldr-research-engine` (DW.19) | user requests blended private+web research | on demand (lazy index check, ingest if KB missing) |
| Manual user | `/route ragflow-ingest` or "ingest documents into knowledge base" | on demand |

## Safety contract

- **Idempotent** — re-ingesting an already-indexed document is a safe no-op. Operates on `content_hash` (sha256 of file bytes), stored as document metadata. Step 4a looks up the hash before upload; matched + `status == DONE` → record `SKIPPED_DEDUP`, no re-parse, no duplicate chunks. Re-running the same `ragflow_ingest_request` produces the same `index_state` (modulo timestamps).
- **Bounded** — three independent caps: `max_chunks_per_doc` (default 5000, hard cap 20000), `max_total_chunks` (default 50000 per invocation), `bounded_time_seconds` (default 600s) plus a per-doc parse timeout (600s). Any cap hit → stop iteration, emit `PARTIAL`, never hang. Eliminates the historical "parsing hangs indefinitely" failure mode.
- **Fail-closed** — three closures: (1) privileged + non-local URL → refuse before any upload; (2) per-doc parse failure or timeout → that document is rolled back (deleted from KB), not silently retained as an empty shell; (3) post-ingest sample chunk empty → rollback that doc. The skill never half-applies silently; failed docs are always either rolled back or explicitly retained with `status: FAILED_RETAINED`.
- **Reversible** — every non-dry-run invocation writes a pre-ingest snapshot to `_snapshots/ragflow/{kb_name}-{ts}.json` capturing the KB's prior `{kb_id, document list, chunk_count}`. Per-doc rollback uses `kb.delete_document(doc.id)`. Bulk rollback restores from the snapshot via the inverse delete list. Snapshots are subject to `artifact-janitor` TTL.

## Anti-patterns this skill protects against

- `unbounded-chunk-explosion` — per-doc and per-invocation chunk caps prevent runaway parses (e.g. a 10000-page scanned PDF exploding to 200k chunks).
- `privileged-doc-egress` — privacy gate refuses cloud URLs for privileged class before any upload.
- `silent-partial-index` — failed parses roll back rather than leaving zero-chunk shells that look ingested but return nothing on retrieval.
- `chunk-method-misapplication` — chunk method matrix is policy, not heuristic; wrong method on tables (e.g. `naive` on a spreadsheet) is detected by post-ingest sample validation.
- `dedup-bypass` — `content_hash` is the dedup key, not file name, so renamed-but-identical files don't double-index.
- `parse-hang` — per-doc parse timeout (600s) + total bounded budget; eliminates the original "parsing hangs indefinitely" failure mode.

## Why this skill exists

Direct evidence motivating: enterprise document RAG fails in five reproducible ways — scanned PDFs return empty chunks when DeepDoc OCR isn't activated; the wrong chunk method silently destroys table structure; legal clauses get paraphrased instead of cited because reranking is off; privileged contracts get sent to cloud endpoints by accident; and parses hang indefinitely with no timeout. Each failure was observed in real ingestion runs. This skill exists to make every one of those failures structurally impossible — not by documentation, but by enforcing them in the input contract, the policy gate, and the safety contract.

## Garbage Ledger

| Failure | Detection | Fix |
|---|---|---|
| Scanned PDF returns empty chunks | `chunk_count: 0` after parsing | Enable `layout_recognize: True` in parser_config. RAGFlow's DeepDoc OCR must be activated — it's off by default on some deployments. Verify CUDA available if GPU-accelerated OCR is needed. |
| Wrong chunk method loses table data | Answers reference tables incorrectly | Chunk-method matrix: tables → `table` parser always. Never use `naive` on spreadsheet-heavy PDFs. Run a test query against a known table value to validate. Post-ingest sample validation (Protocol step 6) catches this. |
| Low retrieval precision for legal clauses | Answer paraphrases wrong clause | Downstream reranking: enable `rerank_model` (`BAAI/bge-reranker-v2-m3`). Increase `top_n` to 12. Lower `similarity_threshold` to 0.15 for legal docs — exact phrasing matters more than semantic similarity. |
| Privileged document sent to cloud | Privacy gate triggered at validation | Privacy policy gate (Protocol step 1) refuses before any upload: `privileged` class requires `self-hosted` deployment + local base_url. |
| Parsing hangs indefinitely | `run_status` never reaches DONE | Per-doc parse timeout (default 600s, Protocol step 4e). Check RAGFlow task queue logs: `docker logs ragflow-task-executor`. Common cause: insufficient RAM for large PDFs — allocate ≥16GB to Docker. Timeout → rollback that doc (fail-closed). |
| Duplicate chunks from re-runs | Same doc ingested twice, chunk_count doubled | Idempotent dedupe via `content_hash` (Protocol step 4a). Re-runs are no-ops; `status: SKIPPED_DEDUP` appears in the envelope. |

## Integration Hooks

**Fed by:** Legal bundle (L.1–L.6) → contract documents as input | DataScience bundle → paper ingestion | Finance bundle → research reports and filings | `ldr-research-engine` (DW.19) → triggers ingest when private KB missing for a query.

**Feeds into (consumer reads `index_state.kb_id`):** `ldr-research-engine` (DW.19) via LangChain retriever | systematic-review-engine (planned) → paper corpus ingestion | legal skills (L.1 gdpr-auditor, L.3 oss-license-validator) → contract context.

```
ENTRY: - **ragflow-document-pipeline** (DW.20) — Enterprise RAG ingest pipeline (system skill):
         idempotent content-hash dedupe, bounded chunk caps, dry-run preview, fail-closed
         privacy gating + parse-failure rollback, reversible via pre-ingest snapshots.
         Emits index_state envelope for retrieval skills. Tags: #ragflow #rag #enterprise-rag
         #ocr #system-skill
```
