---
name: code-pruning
disable-model-invocation: true
description: Audit unnecessary code, generated clutter, redundant abstractions and obsolete compatibility paths before removal.
---

# Code Pruning

Define the review boundary from tracked files and build inputs. For an exhaustive audit, keep a ledger of reviewed files, generated outputs, vendored code and exclusions. Mark partial coverage explicitly. Inspect generators before suggesting edits to generated output.

Look for pass-through layers, duplicate decisions, impossible branches, comments repeating syntax, obsolete fallbacks and tests that cannot fail. For each candidate, describe the behavior that would disappear and make the strongest case for keeping it.

- Trace imports, exported APIs, configuration, framework conventions, reflection, registration, build targets and external consumers. Search history for the incident or migration that introduced it.
- A wrapper may enforce transaction scope or preserve a public signature. Similar branches may encode policies that change independently. A fallback can still serve persisted data from older clients.
- Where safe, probe removal in isolation and exercise the relevant build, consumer or historical fixture. A passing internal suite cannot rule out external callers.

Report one row per independent change with location, evidence for and against removal, confidence, risk and verification step. Count overlapping line ranges once. Separate defects from cleanup and retain uncertain cases. For an audit, leave files intact. When removal is requested, keep each batch reversible and verify the affected contracts.
