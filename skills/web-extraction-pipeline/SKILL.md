---
name: web-extraction-pipeline
description: "closes the web-extraction gap (bulk crawl → typed records)"
---

# web-extraction-pipeline

**Single job:** turn arbitrary web pages into clean, typed records at scale — per-site extractor adapters feeding one canonical schema, validated at the boundary — the yt-dlp architecture applied to data extraction.

## Input
```yaml
extraction_request:
  sources: <string>              # urls / domains / a sitemap / a search
  target_schema: <string>        # the typed record you want (fields + types)
  scale: <single|bulk>
  dry_run: <boolean>             # default TRUE
```

## Protocol
```
1. SCHEMA FIRST (canonicalize): define the target typed record ONCE; every site maps INTO it.
2. ADAPTERS: one extractor per site/template; GenericExtractor fallback when none matches
   (the yt-dlp pattern — adapters isolate brittleness; brittle-selector-coupling stays inside one adapter).
3. CRAWL: respect robots.txt + rate limits (ignore-robots-and-rate-limits guard); polite concurrency.
4. NORMALIZE + VALIDATE (normalize-then-operate + parse and verify): adapter output → canonical schema → validate at the
   boundary; drop/flag records that fail (unvalidated-scrape guard). Clean via data-cleaner.
5. GATE (quality-gate-universal): schema conformance %, dedup, provenance per record; RETURN extraction_plan.
```

## Output
```yaml
extraction_plan:
  sources: ["docs.example.com/*"]
  schema: "Article{title:str, author:str, published:date, body:md, url:str}"
  adapters: [example-com -> structured-extractor, "* -> generic-extractor"]
  records_shape: "validated Article[]"
  validation: PASS
  status: COMPLETE
```

## Safety contract
- **Schema-first + validated (fail-closed)** — every record validated against the typed schema; failures dropped/flagged, never silently kept (`unvalidated-scrape`).
- **Adapters isolate brittleness** — a selector change breaks ONE adapter, not the pipeline (hexagonal).
- **Polite** — robots.txt + rate limits respected; no aggressive crawling.
- **Bounded** — 300s → PARTIAL. **Reversible** — a plan + dataset, no mutation of the source.

## Anti-patterns this skill protects against
- `brittle-selector-coupling` — confined to one adapter behind the schema. `unvalidated-scrape` — boundary validation. `ignore-robots-and-rate-limits` — polite crawl gate.

## Why this exists
