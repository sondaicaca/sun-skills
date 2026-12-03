---
name: raft-consensus-implementer
description: "6th end-to-end system-composer absorption (Raft Consensus (Ongaro & Ousterhout 2014) / etcd / Consul / TiKV / CockroachDB → native skill, ZERO new internal entries needed)"
---

# raft-consensus-implementer

> **Runtime-agnostic** — `api: none`: output is a portable raft_implementation spec; runs fully offline with any LLM including a local model (Ollama/LM-Studio). No paid dependency.

## The self-analog

## When to use which flow

| system | trigger | why |
|---|---|---|
| etcd / Consul / Nomad | metadata store needing strong consistency | small, hot, high-read; Raft's serial commit is fine |
| TiKV / CockroachDB | per-shard Raft groups | Multi-Raft over Range partitions |
| Kafka KRaft | controller metadata quorum | Replaced ZK with Raft for the cluster controller |
| App-layer leader-elected job | single-writer per partition | Cheaper than full RSM; election + lease is enough |

## Anti-patterns the skill explicitly refuses to emit

- Even cluster size (2, 4, 6) — refuses; demands odd N for clean quorum
- Logging without fsync before reply — refuses
- Two leaders concurrently 'because we use leases without lease boundary checks' — refuses
- Membership change by direct config swap (no joint consensus / single-server step) — refuses
- Read from any follower as 'linearizable' — refuses; demands ReadIndex or lease-read
- Election without randomized timeout — warns; split-vote probability spikes
- No Pre-Vote / CheckQuorum on a WAN deployment — warns
- Snapshot without state-machine-determinism guarantee — refuses (replay must be deterministic)
- Treating Raft as Byzantine-fault-tolerant — refuses; Raft assumes crash-fault, not malicious nodes
- Quorum size other than majority (⌊N/2⌋+1) — refuses

## Output

Emits one of:
- **state_machine**: follower/candidate/leader state machine with transition table (term-bump, election, heartbeat, log append, commit)
- **rpc_spec**: RequestVote, AppendEntries, InstallSnapshot, TransferLeadership RPC specs with fields + error semantics
- **safety_invariants**: Election Safety, Log Matching, Leader Completeness, State Machine Safety — proof obligations + runtime asserts
- **all**: state_machine + rpc_spec + safety_invariants

## Fail-closed contract

- dry_run: true by default — emits spec + invariants, does not deploy a cluster
- Missing fsync on log append → REJECT
- Even cluster size → REJECT
- Direct config swap (no joint / single-server) → REJECT
- Follower stale read claimed as linearizable → REJECT
- Clock-dependent safety invariant → REJECT (clocks ok for liveness/lease, NOT safety)

## Why this skill exists (system-composer attribution)
