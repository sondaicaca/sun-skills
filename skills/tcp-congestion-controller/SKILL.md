---
name: tcp-congestion-controller
description: "5th end-to-end system-composer absorption (TCP Congestion Control (Reno / NewReno / CUBIC / BBR) → native skill, ZERO new internal entries needed)"
---

# tcp-congestion-controller

## The self-analog

## When to use which flow

| variant | signal | growth | why |
|---|---|---|---|
| Reno / NewReno | packet loss | AIMD (+1 MSS / RTT, ×0.5 on loss) | classical baseline; loss-based; understandable |
| CUBIC | packet loss | cubic function of time since last loss | Linux default; better high-BDP throughput than Reno |
| BBR / BBR2 | bottleneck bandwidth × min RTT | model-driven pacing to BDP | loss-tolerant; avoids bufferbloat; fairness contested |
| QUIC | ACKs + ECN | pluggable (Reno/CUBIC/BBR in userspace) | userspace iteration speed; per-stream control |

## Anti-patterns the skill explicitly refuses to emit

- Open-loop UDP firehose claiming 'congestion control' — refuses; demands ACK-clocked or rate-clocked feedback.
- No retreat on loss (multiplicative or otherwise) — refuses.
- Probing growth without a ceiling (ssthresh) — refuses.
- Drop-tail queue at a high-BDP bottleneck without AQM — warns; emits fq_codel / CoDel default.
- Pacing absent on a cwnd > 10 MSS path — warns.
- Loss-only signal on a wireless / radio path — warns; recommends BBR-class model.
- No RTO / no minimum-RTT bound — refuses; integral windup risk.
- Per-connection global fairness assumed (no fq scheduling) — warns.

## Output

Emits one of:
- **control_loop**: pseudo-code for cwnd update, ssthresh management, slow-start↔congestion-avoidance transitions, RTO handling
- **aqm_policy**: queue-manager spec (CoDel / RED / fq_codel) — target, interval, marking/drop rule
- **tracing_hooks**: metrics to export (cwnd, RTT, in-flight, loss-rate, retransmits, ECN marks, RTO events)
- **all**: control loop + AQM + tracing

## Fail-closed contract

- dry_run: true by default — emits spec + pseudo-code, does not ship to kernel.
- Missing min-RTT estimator → REJECT.
- Missing loss / ECN signal source → REJECT.
- AQM disabled at high-BDP bottleneck → WARN.
- Variant=BBR without pacing → REJECT (BBR depends on pacing).

## Why this skill exists (system-composer attribution)

This is the **5th end-to-end external-system absorption** through the system-composer pattern. The TCP Congestion Control (Reno / NewReno / CUBIC / BBR) mechanism decomposes to 6 atoms + 1 bonds + 2 topologies + 6 leverages + 3 paradoxes; common failure modes decompose to 7 existing anti-patterns. **No new entries minted.**
