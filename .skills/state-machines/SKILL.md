---
name: state-machines
disable-model-invocation: true
description: Find implicit state machines in existing apps and model behavior when designing or building new apps and stateful features. Use for workflow audits, explicit transitions, conflicting flags, stale async results, retries, and recovery across UI and backend code. Skip purely visual, copy, and stateless changes.
---

# State machines

Start with a user action and follow it to an observable outcome. Ask what can happen next, who decides, and what must remain true if work is interrupted. Keep the model as small as the behavior allows.

## Find existing machines

For an audit, inspect without editing. For an implementation, trace the affected flows before changing them. For an app-wide request, inventory entry points by feature, including routes, sheets, forms, background work, API handlers, jobs and persisted records. State which areas you inspected and where evidence ends.

- Trace **writers and readers** together. Follow clicks, back navigation, timers, callbacks, webhooks and restarts through guards, writes, effects and rendering. Check framework or library state already in use.
- Look for flags set together, nullable data acting as status, repeated predicates, scattered cleanup, mirrored server state and transitions enforced only by a disabled button.
- Reconstruct reachable paths from initialization and restoration. A combination allowed by a type is a candidate. Show the event sequence that reaches it before calling it a bug. Distinguish observed behavior, inferred intent and proposed changes.
- Group findings by workflow and owner. Give code locations, existing states and events, the shortest failing trace, user impact and the smallest useful change. Rank data loss, duplicate effects and blocked recovery ahead of cosmetic cleanup. Include sound machines worth leaving alone.

## Design new apps and changes

Before choosing components or storage, walk each important journey through success, interruption and recovery. Identify the source of truth for each fact, its lifetime and what survives navigation or a process restart. Separate the UI's knowledge of a request from the server's actual outcome.

For nontrivial decisions, sketch a transition table in the plan, code or tests. Use the project's own vocabulary. Include initial and terminal states. Specify which unexpected events are ignored, rejected or deferred.

| Current state | Event and guard | Next state | Effect or visible result |
|---|---|---|---|
| Editing | Submit valid draft | Saving(request, revision) | Send snapshot once |
| Saving | Edit | Saving same snapshot | Advance local revision, preserve edits |
| Saving | Matching success | Editing | Mark only the submitted revision saved |
| Saving | Matching failure | Failed | Keep draft and offer retry |
| Failed | Retry valid draft | Saving(new request, current revision) | Send current snapshot |
| Any | Obsolete response | Unchanged | Leave the current draft and request alone |

This example assumes one active save per document. Derive dirty status from the current and acknowledged revisions. Saving and dirty can coexist. If writes can overlap, define server ordering or conflict handling too. Ignoring stale UI responses alone cannot prevent an old write overwriting a new one.

## Make the model executable

- Keep a boolean for a simple toggle. Derive facts from authoritative data. Group mutually exclusive phases with their required payloads in an enum or tagged union. Keep independent dimensions separate.
- A list of states leaves transitions unspecified. Put decisions in a named handler, reducer or domain operation near the owner. Prefer existing framework primitives. Consider a statechart when nested or parallel flows make the simpler representation hard to follow.
- Name events by what happened. Make guards, effects and recovery easy to locate together. Avoid a second machine mirroring a router, query cache or database. Keep diagrams only when they clarify behavior the code obscures.
- Define what users see and can do while waiting, after failure and on exit. For sheets, check dismiss, reopen, focus return and late completions. For durable effects, check duplicate delivery, ambiguous timeouts and crashes between writes. Enforce business rules at the authoritative boundary.
- Preserve existing contracts and stored values during refactors. Capture current behavior first, change one workflow at a time and isolate intentional behavior changes. Avoid unrelated migrations or dependencies.

## Check the result

Write an invariant in plain language and try to break it with an event sequence. For example, edit revision 7, save, edit revision 8, then acknowledge 7. The editor must still show unsaved changes for 8.

Exercise allowed and forbidden transitions, repeated events and relevant orderings. Control timers and completion order where possible. Assert visible outcomes, durable writes and effect counts alongside internal state. Run relevant project checks. Report what changed, how to find the transition logic, which paths were exercised and what remains uncertain. Tests alone do not establish formal verification.
