---
name: llm-eval-suite
description: "conductor routing an eval task to eval-runner/eval-scorer → structured findings"
---

# llm-eval-suite

Conductor for the full LLM evaluation lifecycle. Six tasks across two atomic skills.

## Router

| Task | Route to |
|---|---|
| Something wrong with eval setup | `eval-runner` → A: Eval Audit |
| Systematically finding failures | `eval-runner` → B: Error Analysis |
| Need more test cases | `eval-runner` → C: Synthetic Data |
| Writing a judge for subjective criteria | `eval-scorer` → D: Write Judge Prompt |
| Judge scores don't match human ratings | `eval-scorer` → E: Validate Evaluator |
| RAG retrieval or generation quality | `eval-runner` → F: Evaluate RAG |

## Integration

- **autoresearch** `:reason` subcommand runs multi-judge convergence — eval-scorer provides the judge infrastructure
- **spec-driven-dev** Phase 6 (Verifications) uses LLM-as-Judge — eval-scorer D is the template
- **quality-gate-universal** uses eval-scorer's judge prompt pattern for pipeline step validation

## Anti-Patterns

- ❌ Jumping to judge writing without auditing the eval pipeline first
- ❌ Deploying a judge without running eval-scorer E (validation) — systematic bias goes live
