---
name: flow-testing
disable-model-invocation: true
description: Design, write, or audit application tests with an emphasis on complete user journeys, realistic data, and real dependencies. Use when planning end-to-end or integration coverage, reproducing workflow bugs, replacing internal mocks, or pruning low-value unit tests. Skip unrelated edits.
---

# Flow testing

Start with the failure that would matter to a user. Prefer a runnable journey through the real application. Keep focused tests when they protect a distinct risk more effectively. Avoid quotas for test counts, layers or coverage.

## Choose the journey

1. Inspect existing test commands, fixtures, CI services and isolation boundaries. Identify the critical outcomes from requirements, incidents and actual usage. For an audit, report findings without changing the suite.
2. Write the expected result independently of the implementation. Use a short example with starting records, actions, expected visible result and durable effects. Use existing workflow states and transitions where available. Include what must **never** happen.
3. Pick the entry point that exercises the risk. Drive critical customer journeys through the real UI, including routing, permissions and submission. For CLI products use the CLI. For retries, races and data permutations, drive the public API or worker through real persistence and downstream processing. Label the exact boundary exercised.
4. Cover the main successful journey and the highest-cost interruption or recovery. Add variants for distinct risks. Avoid repeating a long UI setup for each case. Seed prerequisites outside the UI unless creating them is the behavior under test.

## Run real code with realistic data

- Use the application's actual handlers, validation, authentication, database engine, migrations, queues and workers wherever the journey depends on them. A mocked repository cannot establish that a transaction rolled back.
- Create deterministic, production-shaped synthetic records with real constraints, relationships, permissions and relevant historical states. Give each parallel run its own isolated resources. Verify the target is disposable before seeding or cleaning. Avoid production accounts, raw customer data and live charges or messages.
- Prefer provider sandboxes and local capture services. If a third party is unavailable or a fault is impractical to trigger, isolate the narrow external boundary, check its contract against an independent source and disclose the gap. Never silently substitute a mock for a missing service and claim end-to-end coverage.
- Use accessible controls and observable completion signals. Wait within a bounded deadline for a specific outcome. Avoid sleeps, shared mutable fixtures, test ordering and reruns that hide failures. Record the seed, trace and relevant service logs without secrets.
- Verify outcomes across the boundary at risk. Reload or use a fresh session to prove persistence. Inspect delivered messages or recipient state to prove delivery. An HTTP success or a recorded publish call alone cannot establish either.

## Example — checkout after a timeout

Seed one customer with a cart and one remaining item. Submit through checkout. Lose the response after commit, then retry the same purchase. Assert that the customer can find one order after reload, inventory decreased once, and the payment sandbox shows one charge. Check the downstream receipt if delivery is in scope. Use the same logical purchase ID across retries.

If the UI cannot reliably trigger the fault, keep a browser purchase test and exercise the retry through the real API with controlled response loss. State which path ran. For duplicate delivery, deliberately replay the event and inspect the resulting business effect.

## Keep the tests that earn their cost

For a suite-wide cleanup, record local duration, time to required CI completion
and failure rates over a stated window. Inspect past failures and fixes for
tests that caught real regressions. Repeat comparable runs on the same revision
to investigate flakes. Separate infrastructure failures from inconsistent
assertions. A test with no recent failures may still protect a rare event.

Classify candidates as keep, trim or remove. After each batch, compare the
same workload and check whether CI's slowest dependency chain actually changed.
If setup dominates, report that constraint before cutting more coverage.

- Keep focused tests for dense business rules, parsers, rounding, authorization matrices, algorithms and invariants with many combinations. Use tables or property tests when appropriate. Keep integration coverage for wiring and enforcement.
- Flag tests that merely mirror private methods, assert mock call order without a contractual reason, duplicate the same outcome, or break on harmless refactors.
- When pruning is requested, map each candidate to the behavior and failure it detects. Demonstrate that the replacement fails on the original bug or a safe, reversible local fault and passes on correct code. Preserve unique cases and unproven candidates. Remove redundant tests in reviewable batches and run the affected suite. Never weaken expected results to make generated code pass.
- For new regressions, reproduce the failure first when feasible. Independent exploration can find missing cases. Turn consequential discoveries into deterministic checks.

Report the journeys exercised, real and substituted dependencies, commands and results, remaining risks and any tests retained or removed. Distinguish blocked or skipped checks from passes. Track duration, flakes and escaped bugs when deciding where the next test belongs.
