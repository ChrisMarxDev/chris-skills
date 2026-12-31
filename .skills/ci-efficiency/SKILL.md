---
name: ci-efficiency
disable-model-invocation: true
description: Analyze slow or expensive continuous integration pipelines, optimize required checks and estimate runner savings.
---

# CI Efficiency

Choose comparable runs for the same trigger, platform matrix and workload. Separate queue delay, setup, execution, artifact transfer and retries. Trace required dependencies to the last blocking job. Report elapsed time to merge readiness and total billed runner time separately.

1. Find the longest dependency chain. Estimate the next longest after each proposed change. Cutting a six-minute job to three minutes saves only one minute if an independent five-minute check still blocks merging.
2. Check repeated installs, cache misses, duplicate builds and shard imbalance. Split by measured duration, accounting for setup repeated per shard and available concurrency. Compare runner alternatives on the same workload when relevant.
3. Preserve required check names, platform coverage, permissions and artifact provenance. Exercise cache hits and misses, relevant path filters and a known failing case. Confirm a failed shard still blocks merging.
4. Compare matched runs before and after. Track queue and retry changes. A faster successful run can conceal more frequent failures.

Report elapsed delta and percentage, monthly runner minutes by class, and expected spend using observed run counts, rounding and applicable rates. Distinguish saved minutes from cash savings under included quotas. Rank options by gain and risk and include how to revert each change.
