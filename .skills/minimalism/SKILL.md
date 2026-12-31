---
name: minimalism
disable-model-invocation: true
description: Keep product features and UI within explicitly agreed scope when planning, implementing, or reviewing changes. Discuss implied features and UI consequences with the user before implementing them.
---

# Minimalism

Build only the features and UI explicitly discussed and agreed with the user.
Treat minimalism as a scope rule: a visually simple interface can still contain
unrequested features.

## Keep scope explicit

- Use the current request and existing agreements to establish what is approved.
  Mentioning an option, asking a question, or leaving a proposal unanswered does
  not approve it. Do not repeatedly seek approval for already agreed scope.
- Do not add features, controls, screens, or workflows merely because they are
  conventional, useful, easy to build, or commonly bundled with the requested work.
- Before implementation, identify additional behavior or UI that the agreed
  feature would require. Explain the consequence and agree on it with the user
  before adding it, even when it seems necessary for the feature to work.
- Ask a focused question about the missing decision and its effect on scope.
  Keep dependent work pending until the user answers; independent approved work
  can continue. If the agreed feature cannot work without that decision, explain
  the blocker rather than silently expanding the implementation.
- Ordinary internal implementation choices within agreed behavior do not need
  separate product approval. A choice that adds user-visible behavior or UI does.
- Before handing back work, compare the result with the agreed scope and remove
  unrequested additions introduced by this change. Preserve unrelated existing work.

## Example

A request to display an event list approves the list. It does not automatically
approve event creation or filtering. Discuss whether those belong in this step
before adding a create button, creation form, or filter controls. If events need
a source and none has been agreed, ask where they should come from rather than
assuming a creation workflow.
