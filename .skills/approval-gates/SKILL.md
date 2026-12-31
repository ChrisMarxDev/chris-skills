---
name: approval-gates
disable-model-invocation: true
description: Design or audit durable human approvals for agent tools and delayed external actions, including bypass routes, retries and changed payloads.
---

# Approval Gates

Start with the exact effect that requires consent. Trace every route to it, including direct provider access, scripts, alternate clients and background jobs. Keep execution credentials with a trusted executor. If the requesting agent can perform the same action directly, describe the gap.

1. Persist an immutable proposal with requester, account, target, resolved payload, relevant resource versions and expiry policy. Show the reviewer the actual consequences. Bind approval to the reviewed revision, including attachments and recipient lists.
2. Authenticate the reviewer and check authority for that scope. Store the decision durably. A notification or resumed conversation alone cannot establish consent. Support refusal, cancellation and expiration without leaving a worker running.
3. On execution, recheck authority and preconditions. Require a fresh decision for material changes. Atomically claim the approved revision once and use a stable operation ID for retries.
4. Record the provider result. After an ambiguous timeout, reconcile by operation ID before retrying. Where the provider lacks deduplication and lookup, hold for investigation. A local claim alone cannot guarantee exactly one external effect.

Test direct execution without approval, altered content, wrong reviewer, competing workers, delayed approval after restart and response loss after success. Verify actual effects in a sandbox and retain a decision trail without sensitive payloads.
