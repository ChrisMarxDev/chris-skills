# Skill collection

| Skill | Purpose |
|---|---|
| [knowledge-capture](knowledge-capture/SKILL.md) | Preserve meaningful project knowledge with provenance, contradiction handling and clear communication markers. |
| [bruno](bruno/SKILL.md) | Create and run API collections, assertions, and request chains in Bruno. |
| [bottleneck](bottleneck/SKILL.md) | Interview to identify the most important constraint on progress. |
| [cli-first](cli-first/SKILL.md) | Prefer purpose-built command-line tools. |
| [core-principles](core-principles/SKILL.md) | Check decisions against project principles. |
| [minimalism](minimalism/SKILL.md) | Keep features and UI within agreed scope; discuss implied additions before implementation. |
| [challenge-the-premise](challenge-the-premise/SKILL.md) | Find simpler solutions by questioning implementation assumptions while preserving requirements. |
| [design-system](design-system/SKILL.md) | Build agent-readable design systems and review screens against them. |
| [git-sync](git-sync/SKILL.md) | Inactive global placeholder; install the real workflow only into an explicitly chosen repository. |
| [state-machines](state-machines/SKILL.md) | Audit implicit state machines and design explicit workflows for new apps and features. |
| [rive-rigging](rive-rigging/SKILL.md) | Build and verify dynamic Rive animations, reusable rigs, and runtime-controlled components. |
| [flow-testing](flow-testing/SKILL.md) | Test complete application journeys with realistic data and real dependencies, and prune redundant tests safely. |
| [skill-finder](skill-finder/SKILL.md) | Find skills on skills.sh and install after operator consultation. |
| [chris-skills](chris-skills/SKILL.md) | Fetch selected skills and publish task-scoped improvements as ChrisMarxDev. |
| [jev](jev/SKILL.md) | Run typed judgments and batch workflows through Executor managed connections. |
| [taskfile](taskfile/SKILL.md) | Create and debug Taskfile automation. |
| [vercel-board-coordination](vercel-board-coordination/SKILL.md) | Coordinate cross-agent tasks and decisions in project channels and feature threads while keeping coding orchestration local. |

## Experimental workflows

These workflows passed structural checks and still need testing on real tasks.
Ratings are Christopher’s personal scores out of five. `Unrated` means no score
has been given yet.

| Skill | Purpose | Rating |
|---|---|---|
| [agent-friction](agent-friction/SKILL.md) | Measure agent wait time and compute bottlenecks. | Unrated |
| [history-to-evals](history-to-evals/SKILL.md) | Turn recurring agent mistakes into replayable evaluations. | Unrated |
| [performance-hunt](performance-hunt/SKILL.md) | Measure runtime bottlenecks and operating costs. | Unrated |
| [code-pruning](code-pruning/SKILL.md) | Audit redundant code and verify hidden dependencies. | Unrated |
| [backlog-triage](backlog-triage/SKILL.md) | Review open issues and pull requests against current code. | Unrated |
| [ci-efficiency](ci-efficiency/SKILL.md) | Reduce CI critical path time and runner spend. | Unrated |
| [local-preview](local-preview/SKILL.md) | Start the right checkout and verify a usable local demo. | Unrated |
| [headless-core](headless-core/SKILL.md) | Share application behavior across UI, CLI and workers. | Unrated |
| [pi-roam](pi-roam/SKILL.md) | Build project tools that people and agents share in Pi Roam. | Unrated |
| [approval-gates](approval-gates/SKILL.md) | Enforce human approval for asynchronous actions. | Unrated |
| [flow-testing](flow-testing/SKILL.md) | Only the new suite cleanup and timing guidance is experimental. | Unrated |

## Collection notes

The initial four skills were imported unchanged from Christopher's local `~/.codex/skills/` installation on
2026-10-08, including each skill's `agents/openai.yaml` metadata. On 2026-12-29,
`bottleneck`, `core-principles` and `taskfile` were edited locally for Claude Code
compatibility and Taskfile accuracy.

`git-sync` was adapted from the local `github-rebase-sync` skill as an opt-in repository template. Its global entry is inactive; the real
workflow lives in `git-sync/references/repository-skill.md`.

Selection is tracked in [SKILLS_REVIEW.md](../SKILLS_REVIEW.md). Further skills
remain under review. Runtime discovery and installation are not configured yet.

`skill-finder` and `chris-skills` are newly authored workflows. The canonical
source is [ChrisMarxDev/chris-skills](https://github.com/ChrisMarxDev/chris-skills).
