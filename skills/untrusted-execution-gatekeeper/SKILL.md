---
name: untrusted-execution-gatekeeper
description: "Gate any untrusted or semi-trusted execution: verify-before-run + hermetic isolation, pinned+attested supply chain, speculative fast paths that are always verified, deterministic replay for forensics, and per-item gating so one bad input never kills the batch"
---

# untrusted-execution-gatekeeper

> **Tier B.** The two halves of safe untrusted execution cover each other's blind spots: the verifier blocks
> malicious code paths the sandbox didn't know to fence; hermetic isolation blocks ambient-state leakage the
> verifier can't see. Either alone is a hole shaped exactly like the other. This skill designs both, plus the
> supply chain in front, the replay behind, and the per-item gate around the batch.

**Single job:** given anything that executes code or artifacts it didn't author — plugins, user scripts, agent
tool calls, third-party deps, generated code — assign each execution class a verifier + isolation pair, pin and
attest the supply chain, mark every speculative fast path's verification point, require deterministic replay for
forensics, and gate batch items independently — emit `execution_gate_verdict{...}` fail-closed.

## Activation Triggers
Any request to run, ingest, or depend on code/artifacts of lower trust than the host: plugin systems, codegen
execution, agent tool-use gating, dependency ingestion, batch processing of untrusted inputs, sandbox design
reviews.

## Protocol

1. **CLASSIFY** — enumerate execution classes by trust level (first-party / vetted third-party / user-supplied /
   generated). The class you didn't classify executes at ambient trust.
2. **VERIFY + ISOLATE** — every class below first-party gets **verify then execute**: prove safety
   properties at load (bounds, types, termination, capability set — the WASM/eBPF shape) AND run hermetically
   with declared inputs only. Verifier without isolation leaks ambient state; isolation without verifier runs
   unsafe code safely-fenced — require BOTH (fail-closed).
3. **SUPPLY CHAIN** — everything ingested travels **pinned attested supply chain**: pin + hash every
   dependency, verify provenance attestation before use. "It arrived from the registry" is not provenance.
4. **FAST PATHS** — speculation is allowed, skipping verification is not: every cached/predicted/optimistic
   path follows **speculate then verify** — act on the cheap guess provisionally, verify at the
   boundary, correct on mismatch. Name each path's verification point
   explicitly; the unnamed one ships on the hot path.
5. **REPLAY** — gated runtimes must support **`deterministic-replay-with-injection`**: seeded RNG,
   captured inputs, snapshot points, and fault injection in test — so any breach or crash reproduces exactly
   and the gate itself is testable.
6. **BATCH GATING** — multi-item runs use **gate each and isolate the refusal**: each item gated
   independently fail-closed; a failing item halts ONLY itself; the run returns PARTIAL with every passing
   item completed. One poison input must never abort the batch — nor pass inside it.
7. **VERDICT** — every class has verifier + isolation + pinned provenance, every fast path a verification
   NOT-ACCEPTABLE}.

## When NOT to use
- Threat enumeration for a whole system → threat-modeler first; this skill gates the EXECUTION classes it names.
- Static code review of first-party diffs → code-review; nothing untrusted is executing.
- Secrets hygiene → vault-* / secret-remediator; this skill assumes the secret layer exists.
