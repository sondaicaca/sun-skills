---
name: lsm-tree-storage-engine
description: "10th end-to-end system-composer absorption (LSM-tree (Log-Structured Merge-Tree) — RocksDB, LevelDB, Cassandra SSTables, HBase, ScyllaDB, BadgerDB, ClickHouse MergeTree → nati"
---

# lsm-tree-storage-engine

## The self-analog

## When to use which flow

| scenario | recommendation |
|---|---|
| Write-heavy workload with sorted-range reads | LSM-tree (RocksDB/LevelDB) — append-only writes + sorted SSTables; B-tree would amplify random IO |
| Embedded key-value store needed inside a single process | LSM (RocksDB / BadgerDB / LevelDB) — embedded, no daemon |
| Wide-column distributed store with eventual consistency | Cassandra / ScyllaDB — LSM per node + replication + gossip |
| Mostly-read OLTP workload | B-tree storage (PostgreSQL/MySQL) — LSM has read-amplification cost |
| Analytics with column-oriented merge | ClickHouse MergeTree — LSM idea applied to columnar |

## Anti-patterns the skill explicitly refuses to emit

- Writer that mutates an SSTable in place — refuses; breaks reader immutability invariant
- Compaction that drops tombstones before grace elapses — refuses; resurrects deleted keys on replica
- WAL truncation before derived SSTable fsync — refuses; data-loss on crash window
- MemTable flush without sealing IMMUTABLE first — refuses; torn-write hazard
- Bloom filter sized < 4 bits/key on a load-bearing CF — warns (false-positive rate >5%)
- Reads that bypass Bloom filter — warns; reintroduces read-amplification
- Single-level production deployment — warns; degenerates to write-then-scan
- Compaction backpressure disabled (level0_stop_writes_trigger=0 or unset) — refuses; unbounded L0 = OOM
- No block-level checksum on reads — refuses; admits #113 trust bits without integrity check
- Sharing a WAL across column families without sequence-isolation — warns; cross-CF blast radius

## Output

Emits one of:
- **engine_config**: engine-level config: memtable_size, wal_sync_mode, max_open_files, total_threads, compression
- **column_family_spec**: per-CF config: bloom_bits_per_key, block_size, compression, compaction_style, target_file_size
- **compaction_strategy**: leveled vs universal_tiered vs fifo; trigger thresholds; priority; compaction filter (TTL)
- **wal_policy**: WAL sync mode, segment size, truncation policy, recovery mode (point-in-time / latest)
- **all**: engine + column families + compaction + wal

## Fail-closed contract

- dry_run: true by default — emits spec, does not open a real database
- wal_sync_mode=async on a load-bearing CF → REJECT (silent data-loss on crash)
- tombstone_grace < replication_lag_max → REJECT (zombie-row hazard)
- Missing block-level checksum → REJECT (admits #113)
- level0_stop_writes_trigger unset on a write-heavy CF → REJECT (unbounded L0)
- Bloom filter disabled on a read-heavy CF → WARN with explicit override required

## Why this skill exists (system-composer attribution)

This is the **10th end-to-end external-system absorption** through the system-composer pattern. The LSM-tree (Log-Structured Merge-Tree) — RocksDB, LevelDB, Cassandra SSTables, HBase, ScyllaDB, BadgerDB, ClickHouse MergeTree mechanism decomposes to 12 atoms + 5 bonds + 3 topologies + 7 leverages + 2 paradoxes; common failure modes decompose to 6 existing anti-patterns. **No new entries minted.** The skill is the composition recipe + the fail-closed gates binding it.
- **lsm compaction** — kway_merge_with_tombstone_drop + leveled/tiered compaction with tombstone-grace IS merge-sorted-runs ⊕ append tombstone to invalidate.
- **external sort** — MemTable-bounded sorted runs flushed then k-way merged = the external sort mechanism run continuously.
