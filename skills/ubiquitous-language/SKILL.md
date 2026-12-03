---
name: ubiquitous-language
description: "Builds a bounded-context UBIQUITOUS_LANGUAGE.md with canonical terms, resolved conflicts, and relationships."
---

# ubiquitous-language

Turn a messy real conversation, PRD, or term-dump into a **complete, opinionated, bounded-context glossary** the team can adopt today: canonical terms with one-sentence "what it IS" definitions, aliases to avoid, the relationships between terms (with cardinality), a flagged-ambiguities list resolving each conflict, an out-of-language list of words the team should stop using inside this context, and a short dialogue showing the terms used precisely. Always written to `UBIQUITOUS_LANGUAGE.md` in the working directory, with an inline summary. Standalone — no chain required to produce a full glossary.

> **Tier B — claude-sonnet.** Domain reasoning over natural language. No financial or security stakes.

> **Runtime-agnostic** — output is a portable DOMAIN_GLOSSARY_FILE (`UBIQUITOUS_LANGUAGE.md`) usable with any LLM including a local model (Ollama/LM-Studio); no paid dependency.

**The job this skill exists to do well:** most "glossaries" are thin because they (a) list terms without picking one, (b) define what a term *does* instead of what it *is*, (c) include implementation names like `OrderService` that mean nothing to a domain expert, and (d) ignore that the *same word means different things in different bounded contexts*. This skill is opinionated about depth — every term carries five concrete elements (canonical name · IS-definition · aliases-to-avoid · examples · counter-examples), every overloaded word is explicitly resolved, and the glossary is always scoped to a single bounded context. If the output could have been written without reading the user's specific source, the skill failed.

---

## When to use / when not to

**Use it** whenever a team is arguing about what to call things, before a non-trivial codebase grows past ~5 entities, when a PRD uses three words for the same concept, when onboarding docs need a "what we mean by X" section, or when the user explicitly asks for DDD ubiquitous language / a domain glossary / `UBIQUITOUS_LANGUAGE.md` — even casually ("we keep mixing terms", "what do we mean by 'account' here").

**Don't use it** for: resolving the underlying domain *model* itself (→ `domain-model` — run that first; this skill formalizes the resolved terms it produces), API-surface naming once code exists (→ `improve-codebase-architecture`), or general writing style guides (→ `style-guide`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: source material, domain, bounded context, audience, existing-file path. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on `bounded_context` — if the source clearly lives in one context, default to that name and note it; if it spans two, name both and produce one glossary per context (split, don't merge).

**Step 2 — Scope to one bounded context.** State the context's boundary in one sentence ("what's inside, what's outside"). The same word (e.g. `Customer`) can validly mean different things in `Billing` vs. `Support` — refusing to scope is the #1 cause of glossary failure.

**Step 3 — Harvest candidate terms.** Pull every domain-relevant noun, verb, and concept from the source. Drop implementation names (class/file/module IDs) unless they carry domain meaning to a non-engineer. Cluster into natural groups (2–6 groups typical).

**Step 4 — Detect conflicts.** For each candidate, ask three questions: (a) is the same word used for different concepts here? (ambiguity) (b) are different words used for the same concept? (synonyms) (c) is it vague or overloaded? Mark each conflict; every conflict gets resolved in Step 5.

**Step 5 — Pick canonical terms (opinionated).** For each concept, pick ONE term and demote the rest to aliases-to-avoid. Write the definition as **"X is …"** (what it IS), not "X handles …" (what it does). One sentence, declarative. Add 1–2 concrete examples and, where useful, 1 counter-example ("not to be confused with …").

**Step 6 — Map relationships with cardinality.** State the obvious connections between terms using exact cardinality: `1 Customer → 0..n Subscriptions`. Vague phrasing ("a customer has subscriptions") hides the most important business rule.

**Step 7 — Write example dialogue.** 3–5 exchanges between a developer and a domain expert that use the canonical terms naturally. This is the adoption test: if the dialogue reads stilted, the terms are wrong.

**Step 8 — Quality check + write file.** Run the checklist below. If `existing_file` is set, MERGE: read existing → add new terms → update evolved definitions → re-flag new ambiguities → rewrite dialogue. Never replace silently. Write to `UBIQUITOUS_LANGUAGE.md` and return the inline summary.

---

## Glossary craft

### The bounded-context rule (why every glossary needs a boundary)

A ubiquitous language is *not* universal — it is unambiguous **inside one context** and is *allowed* to disagree with neighbours. In `Billing`, a `Customer` is "the entity we charge"; in `Support`, a `Customer` is "the human we help"; in `Identity`, the same human is a `User`. Refusing to name a boundary forces the glossary to pretend all three mean the same thing, which is exactly the confusion the glossary was meant to fix.

Rule: every glossary file declares its context at the top (`## Bounded Context: Billing`). Cross-context translations live in a separate **context map**, not in the glossary itself.

### Term-not-implementation (the abstraction-level rule)

Include `Invoice`, `Subscription`, `Refund`. Exclude `InvoiceService`, `invoices_repo.py`, `IInvoiceRepository`. The test: would a domain expert who has never seen the code recognize this word as part of their job? If no → drop it. Implementation names corrupt the glossary because the team starts arguing about code instead of about the business.

A subtle case: some implementation words *have* leaked into business usage ("our SKUs", "the ledger"). If domain experts use them daily, keep them — they're part of the language now. The test is usage, not origin.

### Definition shape: "X is …", not "X does …"

| Bad | Good |
|---|---|
| "An Invoice handles billing for a customer." | "An Invoice is the itemized record of one billing period's charges for one Customer." |
| "Subscription manages recurring access." | "A Subscription is an active agreement granting one Customer recurring access to one Plan." |
| "A Refund processes returned money." | "A Refund is a credit issued against one prior Charge, partial or full." |

Why: "does" definitions describe behaviour, which changes when the code changes. "Is" definitions describe *identity*, which is stable. The glossary's job is to make identity unambiguous; behaviour belongs in the model.

One sentence. If you need two, the term probably hides two concepts — split it.

### Aliases-to-avoid (the opinionated column)

Every canonical term lists the words the team should **stop using**. This is the column that actually changes behaviour — without it, the old words keep leaking back in. Examples for `Customer` in Billing: `account`, `user`, `subscriber`, `client`. Each alias is one word or phrase, no explanation needed in the table — the explanation lives in *Flagged Ambiguities* when the alias was genuinely ambiguous.

### Flagged ambiguities (the conflict resolution)

Every overloaded or synonymous word gets its own bullet here, with the resolution. Pattern:

> `"account"` was used for both **Customer** (the billed entity) and **User** (the human who logs in). These are distinct: a Customer can have many Users (e.g. a company with three logins); a User can belong to many Customers (e.g. an accountant who logs into several clients). Use **Customer** and **User** — never `account`.

If a flagged ambiguity has no resolution yet, mark it `[OPEN — needs domain expert]` rather than picking blindly.

### Relationships and cardinality

State only the relationships that carry a business rule. `1 Customer → 0..n Subscriptions` matters; `Customer has-a name` does not. Use exact cardinality: `1`, `0..1`, `1..n`, `0..n`. Where the cardinality itself is the rule (e.g. "exactly one active Subscription per Customer"), write it as a sentence below the cardinality.

### Out-of-language

A short list of words the team uses today that **do not belong in this context's language at all** (not synonyms — they refer to nothing inside the boundary). Without this section, those words keep showing up in tickets and PRs. Example for `Billing`: `lead`, `prospect`, `signup` — those live in `Marketing`, not `Billing`.

### Example dialogue (the adoption test)

3–5 exchanges, developer ↔ domain expert, using the canonical terms naturally in context. The dialogue is read aloud at standup; if anyone stumbles, the term is wrong. Bold every canonical term so the eye catches them.

---

## Output format

Always deliver all eight sections, in this order, and always write the file. Never deliver an outline in place of the full glossary.

```
## UBIQUITOUS LANGUAGE — [Bounded Context name]

### 1. BRIEF
Domain · Bounded Context · Source · Audience · Existing file (merged | none)

### 2. BOUNDED CONTEXT
One sentence: what is inside the boundary, what is outside.

### 3. GLOSSARY
#### [Group 1 name]
| Term | Definition (X is …) | Aliases to avoid | Example | Counter-example |
|---|---|---|---|---|
| **Term** | one sentence | alias, alias | concrete example | not to be confused with … |

#### [Group 2 name]
| ... |

### 4. RELATIONSHIPS
- 1 **Term** → 0..n **Term** — one-line business rule if the cardinality is the rule
- ...

### 5. EXAMPLE DIALOGUE
> **Dev:** "..."
> **Domain expert:** "..."
> **Dev:** "..."
> **Domain expert:** "..."
> **Dev:** "..."

### 6. FLAGGED AMBIGUITIES
- **`word`** was used for both **A** and **B**. Resolution: ...
- **`word`** — [OPEN — needs domain expert]

### 7. OUT-OF-LANGUAGE
Words that do not belong in this context: `word` (belongs in [other context]) · `word` · `word`

### 8. QUALITY CHECK
[the checklist below, each line ticked or fixed]

— Written to: UBIQUITOUS_LANGUAGE.md
```

---

## Worked example

**Input:** *"we keep mixing 'account', 'customer', 'user', and 'subscriber' on the billing team — build us a ubiquitous language for the subscription billing context"* — domain: subscription billing · bounded_context: Billing · audience: engineers+domain-experts · existing_file: none.

## UBIQUITOUS LANGUAGE — Billing

### 1. BRIEF
Domain: subscription billing · Bounded Context: **Billing** · Source: team conversation about overloaded terms · Audience: engineers + domain experts · Existing file: none (fresh write).

### 2. BOUNDED CONTEXT
**Inside:** the entities and rules involved in charging money for recurring access — who we charge, what they pay for, when we charge, what they owe, and what they have paid. **Outside:** acquisition (Marketing), login and identity (Identity), and customer help (Support). The same human may appear in all four contexts under different terms; translation across boundaries is the job of the context map, not this glossary.

### 3. GLOSSARY

#### Parties

| Term | Definition (X is …) | Aliases to avoid | Example | Counter-example |
|---|---|---|---|---|
| **Customer** | A Customer is the legal entity we send invoices to and collect money from. | account, client, subscriber | "Acme Corp" — one Customer, three Users on it. | Not a **User** — a User is the human who logs in; one Customer can have many Users. |
| **User** | A User is a human identity authorized to act on behalf of one or more Customers. | account, login, member | "j.smith@acme.com" can be a User on both Acme Corp and BetaCo. | Not a **Customer** — Users do not get billed; Customers do. |
| **Payer** | A Payer is the entity whose payment method covers a Charge — usually the Customer, sometimes a third party. | payee (means the opposite), card-holder | A parent company paying for a subsidiary's Subscription. | Not always the **Customer**; mostly is, occasionally is not. |

#### Agreements

| Term | Definition (X is …) | Aliases to avoid | Example | Counter-example |
|---|---|---|---|---|
| **Plan** | A Plan is a named, versioned price + entitlement template that Subscriptions reference. | tier, package, SKU | "Pro Monthly v3 — $49/mo, 10 seats". | Not a **Subscription** — a Plan is a template; a Subscription is one Customer's instance of it. |
| **Subscription** | A Subscription is one Customer's active agreement to a Plan, with a start date and a billing cycle. | recurring order, membership | "Acme Corp's Pro Monthly Subscription, started 2026-01-12, billed on the 12th." | Not a **Charge** — a Subscription generates Charges over time. |
| **Entitlement** | An Entitlement is the right to a specific feature or quota that an active Subscription grants. | access, permission, feature flag | "10 seats", "unlimited exports". | Not a **Feature flag** — flags toggle code paths; Entitlements are sold and revoked with the Subscription. |

#### Money

| Term | Definition (X is …) | Aliases to avoid | Example | Counter-example |
|---|---|---|---|---|
| **Charge** | A Charge is a single attempted debit of money against a Payer's payment method. | transaction, payment, billing | "$49.00 attempted on 2026-03-12 against card ****4242". | Not an **Invoice** — an Invoice may be settled by one or more Charges. |
| **Invoice** | An Invoice is the itemized record of one billing period's amount owed by one Customer. | bill, statement, receipt | "Acme Corp invoice #2026-03-Acme, $147.00 for March." | Not a **Receipt** — an Invoice is what is owed; a Receipt confirms what was paid. |
| **Refund** | A Refund is a credit issued against one prior Charge, partial or full. | reversal, chargeback, return | "$25 refund against the 2026-02-12 Charge." | Not a **Chargeback** — a Chargeback is initiated by the card network; a Refund is initiated by us. |
| **Dunning** | Dunning is the sequence of actions taken when a Charge against an unpaid Invoice fails. | retry, collections, follow-up | "Retry on day 1, day 3, day 7; then suspend Entitlements." | Not **Support contact** — Dunning is automated; Support is human. |

### 4. RELATIONSHIPS
- 1 **Customer** → 0..n **Users** (a Customer may have many human logins).
- 1 **User** → 1..n **Customers** (a User may act on behalf of more than one Customer — e.g. an accountant).
- 1 **Customer** → 0..n **Subscriptions**, but **at most one active Subscription per Plan** at any time.
- 1 **Plan** → 0..n **Subscriptions** (the Plan is a template).
- 1 **Subscription** → 1..n **Entitlements** (every Subscription grants at least one).
- 1 **Subscription** → 0..n **Invoices** (one Invoice per billing period).
- 1 **Invoice** → 1..n **Charges** (one Invoice may take several Charge attempts to settle).
- 1 **Charge** → 0..n **Refunds** (a Charge may be partially refunded multiple times, capped at the Charge amount).
- 1 **Customer** → 1 **Payer** by default; a Subscription MAY override with a different **Payer**.

### 5. EXAMPLE DIALOGUE

> **Dev:** "Acme Corp wants to add a fourth login — does that change their bill?"
> **Domain expert:** "Adding a **User** doesn't change the bill. Adding a *seat* to their **Subscription** does, because seats are an **Entitlement** priced into the **Plan**."
> **Dev:** "Got it. And if their March **Charge** fails, what's the right behaviour?"
> **Domain expert:** "Don't suspend immediately. Enter **Dunning** — retry on day 1, 3, 7. The **Invoice** stays open; the **Entitlements** stay live until day 7. After that, suspend."
> **Dev:** "Last one — if Acme's parent company wants to pay for them, what changes?"
> **Domain expert:** "The **Customer** is still Acme. We just set a different **Payer** on the **Subscription**. **Invoices** still go to Acme; **Charges** hit the parent's card."

### 6. FLAGGED AMBIGUITIES

- **`account`** was used for **Customer** (the billed entity), **User** (the human login), and sometimes **Subscription** ("activate my account"). Resolution: drop the word `account` from Billing entirely. Use **Customer**, **User**, or **Subscription** depending on which is meant. The login screen may still say "account" because that string belongs to Identity, not Billing.
- **`subscriber`** was used as a synonym for **Customer** and occasionally **User**. Resolution: drop. The thing that recurs is the **Subscription**; the party that owes money is the **Customer**.
- **`payment`** was used for both **Charge** (an attempt) and a successful settlement. Resolution: use **Charge** for the attempt and "settled Charge" / `Charge.status = succeeded` for the success state. The word `payment` is not a noun in Billing.
- **`bill`** was used for both **Invoice** and **Charge**. Resolution: drop `bill`. Invoices are itemized records; Charges are debit attempts. They are not the same thing.
- **`receipt`** — [OPEN — needs domain expert] currently used both for "the PDF emailed after a successful Charge" and "the line in the Customer's portal". Pick one, or introduce a new term for the second meaning.

### 7. OUT-OF-LANGUAGE
Words that do not belong in this context: `lead` (belongs in Marketing) · `prospect` (Marketing) · `signup` (Identity) · `ticket` (Support) · `seat assignment` (Identity — Billing knows seat *count*, not who occupies them) · `feature flag` (Platform — Entitlements are sold, flags are toggled).

### 8. QUALITY CHECK
- Bounded context named and scoped in one sentence ✅
- Every term defined as "X is …", one sentence ✅
- Every term has aliases-to-avoid (the opinionated column) ✅
- No implementation names (no `*Service`, no file paths, no class IDs) ✅
- Every overloaded source word resolved in Flagged Ambiguities ✅
- Relationships use exact cardinality (1, 0..1, 1..n, 0..n) ✅
- Dialogue uses canonical terms naturally — reads aloud cleanly ✅
- Out-of-language list names where rejected words actually live ✅
- File written to `UBIQUITOUS_LANGUAGE.md` ✅

— Written to: `UBIQUITOUS_LANGUAGE.md`

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline of section headers, not a full glossary | Skill stopped at the structural pass | Step 8 forbids shipping an outline — produce all 8 sections, with every table fully populated |
| Output could have been written without the user's source | Generic filler instead of input-specific terms | Every canonical term must trace to a word actually present in the source; if it doesn't, drop it or mark `[ASSUMED]` |
| Glossary mixes two bounded contexts in one file | Skipped Step 2 — refused to scope | Split into two glossaries, one per context. The same word legitimately has two meanings across contexts. |
| Definitions describe behaviour ("X handles Y") | Wrong shape | Rewrite as "X is …" — what it IS, not what it does. Behaviour belongs in the model. |
| Includes `OrderService`, `users_repo`, file paths | Wrong abstraction level | Drop. Test: would a domain expert recognize this word? If no → out. |
| Synonyms left as separate rows | Did not pick a canonical term | Pick one, demote the rest to "aliases to avoid". The opinionated column is what changes team behaviour. |
| No flagged-ambiguities section | Skipped conflict detection | Every overloaded or synonymous source word gets a bullet, with the resolution |
| Cardinality stated vaguely ("a customer has subscriptions") | Soft phrasing hides the rule | Use `1`, `0..1`, `1..n`, `0..n` — and write the rule as a sentence when the cardinality itself is the rule |
| Re-run replaces the file silently | Treated as one-shot | If `existing_file` is set, READ FIRST then MERGE — preserve agreed terms, evolve definitions, re-flag new ambiguities |
| Dialogue reads stilted | Terms are wrong, not the dialogue | If the dialogue is awkward, fix the term — the dialogue is the adoption test |
| No `out-of-language` section | Skill only included words; never excluded any | List the words the team uses that do NOT belong in this context, with where they DO belong |

---

## Quality check

- All eight sections present and fully written (no `[...]` placeholders) ✅
- Bounded context named and scoped in one sentence ✅
- Every term carries all five elements: canonical name · IS-definition · aliases-to-avoid · example · counter-example (where useful) ✅
- No implementation names — every term passes the "would a domain expert recognize this?" test ✅
- Every overloaded or synonymous word from the source is resolved in Flagged Ambiguities (or explicitly marked `[OPEN]`) ✅
- Relationships use exact cardinality, not soft prose ✅
- Example dialogue uses every canonical group at least once and reads aloud cleanly ✅
- Out-of-language list names where rejected words actually live (cross-context honesty) ✅
- File written to `UBIQUITOUS_LANGUAGE.md`; if `existing_file` was set, merged not replaced ✅

---

## Integration

**Standalone** — produces a complete glossary alone. Optionally:
- Fed by: `domain-model` (resolves the underlying model; this skill formalizes its terms) · raw PRDs, interview transcripts, support ticket dumps, codebase notes.
- Feeds into: `improve-codebase-architecture` (glossary informs seam and module naming) · `github-triage` (issue bodies adopt the canonical terms) · `qa` (QA reports written in the domain language) · `write-spec` (specs reference the glossary instead of inventing words).
