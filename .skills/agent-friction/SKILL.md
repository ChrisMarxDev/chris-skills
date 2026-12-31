---
name: agent-friction
disable-model-invocation: true
description: Audit slow agent sessions, tool latency, local resource contention or gaps in history coverage. Use for developer workflow performance and retention reviews.
---

# Agent Friction

Start with a repeated task and the time until a usable result. Inventory available session dates, projects, machines and missing telemetry. For a retention review, compare each requested window with effective age and size limits, inherited settings and the oldest retrievable record. A new install gives only a lower bound. Report unknowns and proposed settings separately. Keep raw histories private and change retention only on request.

1. Reconstruct the timeline from timestamps. Group similar calls by operation and workload, stripping arguments that identify people or data. Separate queueing, execution, retries and time waiting for a human. Mark gaps without timing evidence as unknown.
2. Count overlapping waits once. Two parallel 30-second searches can cost 60 compute seconds but block progress for only 30. Check which result actually delayed the next step.
3. Correlate slow periods with CPU saturation, peak resident memory, swapping, disk traffic and competing jobs where available. Replay a representative task alone and under bounded concurrency. Compare throughput as well as latency.
4. Match the fix to the cause. Try narrower reads for oversized tool responses, reuse for repeated setup, or fewer workers when memory pressure dominates. Verify the same result and freshness after each change.

Rank by recoverable blocked time per week and regression risk. Show frequency, typical and tail durations where supported, measurement gaps and a repeatable comparison. Distinguish potential savings from observed gains.
