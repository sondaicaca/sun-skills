---
name: spanner-globally-consistent-store
description: "8th end-to-end system-composer absorption (Google Spanner / CockroachDB / FoundationDB / YugabyteDB (TrueTime-style bounded-clock + Paxos + 2PC) → native skill, ZERO new basem"
---

# spanner-globally-consistent-store

## The self-analog

## When to use which flow

| system | trigger | why |
|---|---|---|
| Spanner (Google internal + GCP) | global SQL with serializable transactions | TrueTime atomic-clock+GPS hardware backs the ε bound |
| CockroachDB | open-source Spanner-class without GPS | HLC + bounded skew via NTP, slightly weaker external consistency |
| FoundationDB | key-value with transactions at scale | deterministic simulation testing; serializable via two-phase commit + version-vector |
| YugabyteDB | PostgreSQL-compatible distributed SQL | Raft per tablet + HLC + 2PC |
| App-layer | you need strict serializability across regions | Otherwise pick CRDT or eventual consistency |

## Anti-patterns the skill explicitly refuses to emit

- Wall-clock for distributed ordering — refuses; demands TrueTime / HLC / hybrid logical clock
- Commit-wait disabled / set to zero — refuses (external consistency lost)
- Read your writes claimed from a follower without safe-time check — refuses
- 2PC without an HA coordinator (single-node coord) — warns; coord failure blocks indefinitely
- ε unbounded (no monitoring of clock-source health) — refuses
- Tablet count 1 (no sharding) — warns; no benefit over single-region Raft
- Snapshot read claimed at ts=NOW without safe-time wait — refuses
- Cross-region txn without commit-wait — refuses
- Schema change without long-lived 2PC + future timestamp — refuses

## Output

Emits one of:
- **tablet_spec**: Paxos group config per tablet, leader election + lease, replica placement
- **commit_protocol**: 2PC over Paxos: prepare/commit messages, coordinator role, recovery, commit-wait formula
- **time_assumption**: TrueTime envelope: ε bound, monitoring, fallback when ε widens, hardware requirements
- **schema_change**: future-timestamped DDL protocol, safe-time advance, atomic visibility
- **all**: tablet_spec + commit_protocol + time_assumption + schema_change

## Fail-closed contract

- dry_run: true by default — emits spec, does not deploy
- Missing TrueTime ε source → REJECT (or fall back to single-region)
- Missing fsync-before-ack guarantee → REJECT
- Commit-wait formula missing or zero → REJECT
- Cross-region deployment without bounded ε → REJECT
- Snapshot read at ts without safe-time gate → REJECT

## Why this skill exists (system-composer attribution)

This is the **8th end-to-end external-system absorption** through the system-composer pattern. The Google Spanner / CockroachDB / FoundationDB / YugabyteDB (TrueTime-style bounded-clock + Paxos + 2PC) mechanism decomposes to 12 atoms + 4 bonds + 4 topologies + 8 leverages + 2 paradoxes; common failure modes decompose to 7 existing anti-patterns. **No new entries minted.** The skill is the composition recipe + the fail-closed gates binding it.
