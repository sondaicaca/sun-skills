---
name: headless-cms-integrator
description: "closes the CMS / content-platform gap"
---

# headless-cms-integrator

**Single job:** model structured content for a headless CMS (Sanity/WordPress/etc.) — define a typed content schema (the single source of truth), a validation boundary, and a publish pipeline — so content is editable by non-engineers AND consumable by any front-end.

## Input
```yaml
cms_request:
  platform: <sanity|wordpress|contentful|strapi|...>
  content_types: <string>        # blog post, product, author, landing — the things to model
  consumers: <string>            # web, app, email — who renders the content
  dry_run: <boolean>             # default TRUE
```

## Protocol
```
1. MODEL (single-source-of-truth): define each content TYPE as a typed schema (fields, refs, required, validation);
   content is decoupled from any one renderer (render-coupled-content guard).
2. NORMALIZE (normalize-then-operate): map messy/legacy content into the schema; one canonical shape.
3. VALIDATE BOUNDARY: required fields, ref integrity, no broken links, no render markup in data.
4. PUBLISH PIPELINE: draft → review → publish API → CDN/consumers; preview before publish.
5. GATE (quality-gate-universal): schema lints, migration is reversible (route structural changes to database-ops); RETURN cms_plan.
```

## Output
```yaml
cms_plan:
  platform: "Sanity"
  content_model: [post{title,slug,body,author->,seo}, author{name,bio,avatar}]
  publish_pipeline: [draft, editorial-review, publish-api, CDN-invalidate]
  validation: PASS
  status: COMPLETE
```

## Safety contract
- **Schema is the SSOT** — content modeled once, render-agnostic; no renderer-coupled fields.
- **Validated at the boundary (fail-closed)** — broken refs / missing required / markup-in-data → FAIL, no publish.
- **Reversible** — structural changes routed to database-ops for a reversible migration; preview before publish.
- **Bounded** — 300s; overrun → PARTIAL.

## Anti-patterns this skill protects against
- `unstructured-content-blob` — a typed model, not a freeform field. `schema-drift` — validation + reversible migration. `render-coupled-content` — content decoupled from any one front-end.

## Why this exists
