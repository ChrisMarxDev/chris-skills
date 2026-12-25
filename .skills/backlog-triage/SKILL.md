---
name: backlog-triage
description: Review a backlog of open issues and pull requests, identify duplicates and resolved items, and prepare or execute an authorized cleanup.
---

# Backlog Triage

Capture the repository, filters, cutoff and total. Page through the inventory, deduplicate by repository and item number, and reconcile counts. Cache list results and fetch details within rate limits. Record unread items separately.

Read each discussion and relevant diff. Check the current default branch, recent commits, releases, linked work and closed predecessors. Distinguish a fix on main from a fix available to the reporter. For a duplicate, point to the surviving item and preserve unique reproduction steps. For a PR, check for unmerged contributions even if the linked issue is resolved.

Apply the project's maintenance rules and recent-activity window. Age alone says little about validity. Group into keep, investigate and proposed closure with a reason and evidence per item. Surface recent maintainer work, ambiguous cases and high-impact unresolved problems first.

Present totals, representative decisions including borderline cases, and sample comments before a bulk cleanup. Keep execution within the authorized selection. Immediately before each closure, recheck status, latest activity and PR head. Skip changed items for review. Explain the automated review, evidence and reopening path in any authorized comment.

Reconcile actual outcomes against the snapshot, including skipped and failed actions. Leave a short prioritized queue for maintainers.
