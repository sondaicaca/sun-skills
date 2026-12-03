---
name: kafka-streaming-log-platform
description: "9th end-to-end system-composer absorption (Apache Kafka + KRaft + Kafka Streams (and equivalents — Pulsar, Redpanda, NATS JetStream) → native skill, ZERO new internal entries"
---

# kafka-streaming-log-platform

## The self-analog

## When to use which flow

| system | trigger | why |
|---|---|---|
| Apache Kafka + KRaft | high-throughput event streaming + metadata-as-quorum | the canonical implementation, KRaft replaces ZK |
| Redpanda | Kafka API without JVM | single-binary C++ rewrite, lower-latency tail |
| Pulsar | multi-tenant streaming + queueing | separates compute (broker) from storage (bookkeeper); easier rebalance |
| NATS JetStream | lightweight pub/sub + persistence | smaller footprint, integrated request-reply |
| Kafka Streams / Flink | stateful streaming aggregation | per-key state + windowed processing on top of Kafka topics |
| Debezium / CDC | stream DB changes as events | log-tailing + outbox relay pattern (T29) into Kafka |

## Anti-patterns the skill explicitly refuses to emit

- Producer acks=0 on a load-bearing topic — refuses; data loss certain on broker failure
- min.insync.replicas=1 with replication.factor=3 — warns (defeats the purpose)
- Exactly-once claim without transactional producer + read_committed consumer — refuses
- Cross-partition ordering assumed — refuses
- ZooKeeper controller in 2026+ deployment — warns; migrate to KRaft
- Topic created without a retention policy (time / size / compaction) — refuses
- Schema evolution with compatibility=none on a production topic — refuses
- Manual offset commits without group_generation_id check — refuses (rebalance race)
- Single-broker deployment claimed as durable — refuses
- Consumer lag not monitored — warns (lost leading indicator)

## Output

Emits one of:
- **topic_spec**: topic config: partitions, replication.factor, min.insync.replicas, retention policy, compaction policy
- **producer_config**: client config: acks, enable.idempotence, transactional.id, batch.size, linger.ms, compression
- **consumer_config**: client config: group.id, isolation.level, auto.offset.reset, max.poll.records, session.timeout.ms
- **streams_topology**: Kafka Streams or Flink topology: KStream/KTable, window, aggregation, trigger, state store
- **all**: topic + producer + consumer + streams

## Fail-closed contract

- dry_run: true by default — emits spec, does not deploy a cluster
- Missing replication.factor or replication.factor=1 → REJECT for a load-bearing topic
- Missing retention policy → REJECT
- Exactly-once claimed without all required components → REJECT
- Schema compatibility=none on production → REJECT
- Consumer rebalance without offset-generation check → REJECT

## Why this skill exists (system-composer attribution)

This is the **9th end-to-end external-system absorption** through the system-composer pattern. The Apache Kafka + KRaft + Kafka Streams (and equivalents — Pulsar, Redpanda, NATS JetStream) mechanism decomposes to 14 atoms + 7 bonds + 7 topologies + 6 leverages + 3 paradoxes; common failure modes decompose to 7 existing anti-patterns. **No new entries minted.** The skill is the composition recipe + the fail-closed gates binding it.
