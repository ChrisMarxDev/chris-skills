---
name: local-preview
description: Start or troubleshoot a local development app, confirm the intended checkout is running, and hand off a usable preview or test environment.
---

# Local Preview

Identify the requested target, checkout, revision and launch mode. Inspect project tasks, lockfiles, runtime pins, example configuration and dependent services. Distinguish a developer server from an installed release and an automated test instance from a demo someone will keep using.

Check the requested port and existing processes first. Reuse a listener only when its identity matches. If occupied by unrelated work, preserve it and use an allowed alternative or report a strict-port conflict. Prefer loopback for local access. Keep disposable test data separate from demo state.

Run the documented command in the correct package. Check readiness within a bounded interval. If startup fails, isolate the first failing dependency and verify it directly before retrying. Avoid printing secret values.

Verify the result at the requested depth. Check a distinguishing page title, route or build marker along with HTTP status. A fallback page can return 200 for every route. Probe a required backend separately when the demo depends on it. Use a permitted interaction check for claims about actual workflows.

For a handoff, leave the requested process running and confirm it remains reachable after startup. Give the URL or launch path, what was verified, missing capabilities and a precise stop command for the process you started. Clean up temporary checks you own.
