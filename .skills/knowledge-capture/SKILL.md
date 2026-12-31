---
name: knowledge-capture
disable-model-invocation: true
description: Preserve meaningful requirements, decisions and research in a project's existing knowledge base with provenance, contradiction handling and clear communication markers. Use when asked to retain project knowledge, or during work where ongoing capture is already authorized. Not a transcript logger or permission to change project rules.
---

# Knowledge Capture

Keep project understanding durable while the work continues. Capture what a future
session needs to know, with enough provenance to distinguish evidence from intent.

## Find the authoritative home

Read the project's instructions and knowledge entry point before writing. Reuse its
structure, formats and permission boundaries. Prefer updating the existing concept
or rule over creating another summary. Link related concepts and keep indexes
current when adding or moving material.

When a project uses Open Knowledge Format or another schema, preserve its required
frontmatter and version. Do not silently introduce a schema migration or build a
parallel knowledge system. If no destination or capture permission exists, propose
a small home and obtain any required approval before writing.

This skill supplies the capture workflow. It does not grant standing write access,
authorize rule changes, or override the user's instruction to keep something out
of persistent storage. Do not install an always-on policy merely by loading it.

## Decide what is worth retaining

Save new information that changes future work:

- Requirements and consequential clarifications from the user.
- Accepted decisions, their scope and reasons where known.
- Durable concepts, material research and relevant source references.
- Significant implementation/verification limits that prevent misleading claims.

Skip acknowledgements, routine progress, repeated facts, ephemeral troubleshooting
and questions that establish nothing new. A useful capture is usually a few lines
in the existing authoritative document, not a new note for every message.

Never persist secrets, unnecessary personal information or entire conversations.
Use a short description of the source conversation rather than copying its private
contents. Public/shared destinations require their own disclosure authorization.

## Preserve provenance and decision status

Identify the source: user statement, conversation topic/date, repository evidence
or external reference. For research, link the supporting source and state important
limits. For verification, record what was actually checked and against which
revision/version when material; do not imply broader coverage.

Keep these distinctions explicit:

- **User requirement:** desired behavior or constraint, including unresolved details.
- **Proposal:** an agent recommendation awaiting a decision.
- **Accepted decision:** explicitly approved within a stated scope.
- **Observed/verified behavior:** established by inspected code or actual checks.
- **Open question:** information or a decision still needed.

A requirement is not an implemented guarantee. Silence, a question or an unanswered
recommendation is not acceptance. Do not rewrite an agent inference as an owner
decision. Update prior proposals when approval arrives so stale status is not left
as current guidance.

Keep rules in their authoritative rule files. Knowledge concepts should link to
those files rather than duplicate their instructions. Follow the local approval
process before changing a rule; capturing a proposed rule does not enact it.

## Handle contradictions explicitly

Check relevant existing knowledge before saving. When new information conflicts:

1. Describe the conflict and its sources. Distinguish changed direction, unresolved
   disagreement and a technical tradeoff.
2. Record it in the existing contradiction log, or the relevant concept if the
   project has no separate log. Keep the unresolved status visible.
3. Ask the focused question needed to resolve it, unless a later explicit user
   instruction already supersedes the earlier direction.
4. Resolve only on that evidence. Mark the superseded guidance and repair affected
   summaries/links so both directions are not presented as current requirements.

Do not label simple progress, an implementation gap or a narrowed test result as a
contradiction unless it conflicts with an actual recorded claim.

## Verify persistence and report concisely

Read back the changed content and check local references. Report each meaningful
saved piece, grouping closely related edits when clearer. A save is distinct from
a Git commit, push or publication; follow the repository's existing Git policy and
preserve other contributors' unfinished work. Do not create commits for messages
that establish no new knowledge.

Use these communication markers:

- **`📝 Saved:`** followed by the meaningful fact and a link to the verified saved
  file/page. Use only after persistence succeeds. Example:
  `📝 Saved: Prefer open formats and established standards.` followed by the saved record link.
- **`⚠️ Contradiction:`** followed by the conflicting guidance and whether it is
  **unresolved** or **superseded by explicit later direction**; link the record
  when it has been saved. Do not claim resolution based on your preference.
- **`❓`** before an actual question to the user. Ask only when needed; do not
  re-request approval already provided for the current scope.

These are reusable message patterns; use links appropriate to the current client.
If saving fails, say what was not saved and what remains pending. Never emit
`📝 Saved:` for an intended, attempted or unverified write.

Knowledge capture does not authorize implementation, installations, deployments,
messages to others or publishing. Continue the approved task; the markers do not
create new approval gates or require interrupting work after every note.

## Provenance

Newly authored at Christopher's request to generalize an established project
knowledge-capture workflow and its communication markers. Project-specific paths,
private decisions, Git policies and runtime dependencies are deliberately omitted.
