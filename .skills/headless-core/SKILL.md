---
name: headless-core
description: Design or extract shared application operations for multiple clients such as a GUI, CLI, API or background worker.
---

# Headless Core

Trace one real action from user intent through validation, authorization, persistence and side effects. Compare it across two intended entry points. Identify which decisions must agree and which belong to presentation, process lifetime or transport.

Define the smallest shared operation with typed input, trusted caller context, result and meaningful errors. Keep business rules and transaction boundaries together. Supply storage, time or external services at the boundary where substitution is needed. Leave flags, dialogs, display strings and exit codes in adapters.

Choose placement by trust and deployment. An in-process library can serve a desktop app and local CLI. If clients cannot hold credentials or enforce policy, put the operation behind a trusted service. Avoid adding a network dependency solely to share code.

For example, a rename operation accepts an object ID, new name and expected version. It checks access and uniqueness and updates atomically. A stale version yields a conflict. The UI can offer reload while a CLI returns a stable error and nonzero exit.

Move one operation at a time. Exercise it without a display, then run equivalent success and failure cases through each adapter. Compare stored effects and error meaning. Flag any client still writing around the shared operation.
