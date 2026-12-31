---
name: performance-hunt
disable-model-invocation: true
description: Profile application runtime or infrastructure spend and verify targeted optimizations for latency, throughput or cost.
---

# Performance Hunt

Choose a unit the user cares about, such as time to first useful screen or cost per completed import. Fix the build mode, dataset, device and network profile. Record repeated baseline runs, spread and cold versus warm behavior.

Trace one operation across startup, rendering, network, storage and background work as applicable. Count calls, rows read versus used, bytes, allocations and idle jobs. For cost, reconcile usage with provider billing units, tiers, minimums and actual bills where available. Report usage alone when prices are unknown.

Challenge the strongest candidate before building it. Removing a 200 ms query that overlaps a 2 s download may save money without changing response time. Check whether batching shifts work to memory, caching risks stale or cross-account data, or fewer logs would obscure failures.

When implementing, isolate one change and repeat the same workload. Include the relevant adverse condition, such as a large account, cold cache, lost connection or slow device. Compare output correctness and failure recovery along with timings.

Rank independent changes by measured impact, exposure and rollback difficulty. Give absolute and relative deltas, projected monthly volume and assumptions. Avoid summing overlapping savings. Stop when remaining gains fall within noise or lack evidence. Treat a speedup target as a hypothesis.
