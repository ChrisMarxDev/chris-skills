# Global skills publishing review

Reviewed locally on 2026-10-08. Target: a public `.skills/` source collection.

## Recommendation

Christopher selected `bottleneck`, `cli-first`, `core-principles`, and `taskfile`
for inclusion. These four have been imported unchanged from `~/.codex/skills/`,
including their `agents/openai.yaml` files. The Codex copy of `taskfile` is the
selected version. No license has been added yet.

`git-sync` is also included, reworked to commit on the current branch
and synchronize at checkpoints and task completion. Its standing rule is recorded
in this repository’s `AGENTS.md`.

Discuss `code-plan-handoff`, `flame-architecture`, and `persona` before importing them. Other inventory recommendations remain provisional.

Keep third-party skills as upstream dependencies where practical. Record local
customizations before replacing them; installed copies may differ from upstream.
No upstream repository or license terms were verified online during this pass.

## Review scope and limits

Inspected global folder inventories, skill entrypoints, source lock metadata,
license-file presence, and selected supporting text. This is an initial selection
and portability review, not a complete script, media-rights, or secret audit.
Mentions of API keys are dependencies, not evidence of exposed credentials.

Sources: `~/.codex/skills`, `~/.agents/skills`, `~/.claude/skills`,
`~/.cursor/skills`, `~/.gemini/skills`, and the Codex plugin cache.
Cache presence does not establish that a plugin is enabled.
System skills and plugin bundles should generally be supplied by their runtime.

## Codex standalone skills

| Skill | Recommendation | Reason / next step |
|---|---|---|
| `bottleneck` | Imported | Focused strategic interview; portable Markdown workflow. |
| `cli-first` | Removed 2026-12-31 | Agents already prefer CLIs without it. |
| `code-plan-handoff` | Discuss | Concrete implementation handoff; include the HTML template. |
| `computer-use-permission` | Adapt | Useful personal policy; decide whether public wording keeps Christopher’s name. |
| `concept-planning` | Adapt | Remove or isolate AgentShelf-specific defaults; compare overlap with code-plan-handoff. |
| `core-principles` | Imported | Reusable project decision rules without a desktop dependency. |
| `design-taste-frontend` | Source review | Large external-looking taste-skill; establish origin and terms; choose one default design skill. |
| `design-taste-frontend-v1` | Defer | Legacy alternative; retain only if a project requires exact v1 behavior. |
| `expo-shaders` | Later batch | Specialist mobile graphics workflow; confirm authorship and include references. |
| `figma-implement-design` | Upstream | Bundled license exists; depends on Figma tooling. Prefer upstream installation. |
| `flame-architecture` | Discuss | Reusable scene and state ownership guidance; specialist but portable. |
| `flue` | Later batch | Relevant to cloud agents; review references and origin before importing. |
| `flutter` | Adapt | Useful personal conventions; label absolute LayoutBuilder/post-frame bans as opinionated preferences. |
| `flutter-permission-handler` | Later batch | Useful package-specific workflow; include references and document platform build requirements. |
| `frontend-design` | Hold | SKILL.md names LICENSE.txt, but that file is absent. Resolve provenance and missing terms. |
| `github-issue-flow` | Later batch | Includes installer, workflow assets, and tests; review the whole bundle before public import. |
| `github-rebase-sync` → `git-sync` | Adapted | Current-branch commit/rebase/push workflow with remote verification and bounded race retries; standing rule in AGENTS.md. |
| `i-have-adhd` | Opt-in | Reusable communication preference; choose deliberately whether to publish under this personal label. |
| `jev` | Adapted | Rewritten from Christopher’s local companion to use executor.sh tool discovery and managed connections; saved-key helpers are not imported. |
| `persona` | Discuss | Interview/evaluation workflow with bundled reference; prefer this Codex variant over Claude copy. |
| `remotion-best-practices` | Upstream | Reference bundle with many linked files; establish origin/version and preserve any local changes. |
| `retro` | Hold | Requires writing-for-agents, not found in inspected standalone global roots; resolve dependency and origin. |
| `sentry` | Upstream | Licensed integration bundle; requires runtime Sentry credentials. |
| `simdeck` | Desktop only | Requires simulator/emulator tooling; exclude from the initial general cloud collection. |
| `sora` | Upstream | Licensed API/CLI bundle; provision credentials separately if needed. |
| `swirl-illustration` | Project only | Symlink into the Swirl repository; brand-specific guidance/assets belong there. |
| `swirl-release` | Project only | Symlink; repository-relative release contracts and macOS signing/notarization dependencies. |
| `taskfile` | Imported | Portable task-runner guidance; Codex copy selected. |
| `tldraw-offline` | Desktop only | Local desktop service, absolute user paths, per-launch token, and external helper dependency. |
| `twitter-reader` | Later batch | Useful web-reading workflow; assess external reader dependencies and fallback behavior. |
| `typesafe-ai` | Upstream | Local MIT declaration and LICENSE exist; retain attribution and establish install source. |
| `video-shotcraft` | Upstream | External bundle with code/media assets and local modifications possible; avoid copying wholesale. |
| `web-design-guidelines` | Source review | Small remote-guideline wrapper; establish origin and avoid duplicate design rules. |
| `yeet` | Upstream | Licensed GitHub PR workflow; prefer maintained upstream installation. |

## Shared agent skills

Sources below come from the local skills lockfile; they have not been checked remotely.

| Skill | Recorded source | Recommendation |
|---|---|---|
| `agents-sdk` | `cloudflare/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `cloudflare` | `cloudflare/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `cloudflare-email-service` | `cloudflare/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `cloudflare-one` | `cloudflare/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `cloudflare-one-migrations` | `cloudflare/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `durable-objects` | `cloudflare/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `find-skills` | `vercel-labs/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `google-ads-manager` | `claude-office-skills/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `grill-me` | `mattpocock/skills` | Upstream; consolidate interview variants with grilling. |
| `grill-with-docs` | `mattpocock/skills` | Upstream; consolidate interview variants with grilling. |
| `grilling` | `Not recorded` | No lockfile source entry; compare with grill-me and grill-with-docs before choosing one. |
| `improve-codebase-architecture` | `mattpocock/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `prototype` | `mattpocock/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `research` | `mattpocock/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `sandbox-sdk` | `cloudflare/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `seo-audit` | `coreyhaines31/marketingskills` | Upstream dependency; preserve local modifications before reinstalling. |
| `triage` | `mattpocock/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `turnstile-spin` | `cloudflare/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `wayfinder` | `mattpocock/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `web-perf` | `cloudflare/skills` | Upstream; requires browser/DevTools capability and UI permission. |
| `workers-best-practices` | `cloudflare/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `wrangler` | `cloudflare/skills` | Upstream dependency; preserve local modifications before reinstalling. |
| `writing-great-skills` | `mattpocock/skills` | Upstream dependency; preserve local modifications before reinstalling. |

## Claude skills and alternate copies

| Skill / entry | Recommendation |
|---|---|
| `autoplan` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `benchmark` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `browse` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `bug-finder` | Later candidate; establish source/ownership and assess overlap before import. |
| `canary` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `careful` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `codex` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `connect-chrome` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `cso` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `design-consultation` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `design-html` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `design-review` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `design-shotgun` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `document-release` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `flutter-it` | Later candidate; establish source/ownership and assess overlap before import. |
| `freeze` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `gstack` | Upstream suite; keep as a dependency and assess Claude/runtime assumptions. |
| `gstack-upgrade` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `guard` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `investigate` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `land-and-deploy` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `landing-page-creator` | Overlaps design skills; source/ownership review before selecting. |
| `learn` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `norma-design-system` | Project-specific design system; keep with its owning project. |
| `office-hours` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `persona` | Overlapping Codex version; compare and choose one canonical skill. |
| `plan-ceo-review` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `plan-design-review` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `plan-eng-review` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `qa` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `qa-design-review` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `qa-only` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `retro` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `review` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `sentry-fix` | Nested package, not a top-level SKILL.md; review nested workflow separately. |
| `setup-browser-cookies` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `setup-deploy` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `shadcn-ui` | Later candidate; establish source/ownership and assess overlap before import. |
| `ship` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |
| `skill-creator` | Runtime/upstream skill; avoid maintaining a duplicate. |
| `taskfile` | Overlapping Codex version; compare and choose one canonical skill. |
| `tldraw-offline` | Desktop-only duplicate; exclude from first cloud batch. |
| `unfreeze` | gstack alias; install the upstream suite if needed, rather than vendoring this link. |

Cursor and Gemini each also contain `tldraw-offline`; these are alternate
installations, not additional initial publishing candidates.

## System skills

Runtime-managed: `imagegen`, `openai-docs`, `review-agent`, `skill-creator`, `skill-installer`.

## Cached plugin skill bundles

Treat these as runtime/plugin dependencies rather than copied public skill bodies.
Names below enumerate skill files present in each cached version; they do not
prove activation, ownership, or runtime compatibility.

### claude-plugins-official / superpowers (6.4.1)

15 skill files: `brainstorming`, `diagnosing-superpowers`, `dispatching-parallel-agents`, `executing-plans`, `finishing-a-development-branch`, `receiving-code-review`, `requesting-code-review`, `subagent-driven-development`, `systematic-debugging`, `test-driven-development`, `using-git-worktrees`, `using-superpowers`, `verification-before-completion`, `writing-plans`, `writing-skills`.

### openai-bundled / visualize (1.0.46)

1 skill files: `visualize`.

### openai-curated-remote / openai-templates (0.1.1)

20 skill files: `artifact-template-analytics-dashboard`, `artifact-template-business-review`, `artifact-template-design-report`, `artifact-template-experiment-analysis`, `artifact-template-financial-budget`, `artifact-template-investment-committee-memo`, `artifact-template-legal-memorandum`, `artifact-template-market-trends-report`, `artifact-template-minimal-letterhead`, `artifact-template-operating-calendar`, `artifact-template-operating-review`, `artifact-template-project-kickoff`, `artifact-template-project-tracker`, `artifact-template-sales-pipeline`, `artifact-template-simple-dark-mode`, `artifact-template-simple-light-mode`, `artifact-template-strategy-memorandum`, `artifact-template-system-design`, `artifact-template-team-alignment`, `artifact-template-three-statement-forecast`.

### openai-curated-remote / pages (0.1.21)

4 skill files: `maintain-space`, `manage-schedules`, `organize-space`, `write-page`.

### openai-curated-remote / plugin-management (0.1.0)

1 skill files: `plugin-management`.

### openai-curated-remote / product-design (0.1.56)

10 skill files: `audit`, `design-qa`, `get-context`, `ideate`, `image-to-code`, `index`, `research`, `share`, `url-to-code`, `user-context`.

### openai-curated-remote / sites (1.0.0-c)

1 skill files: `sites`.

### openai-curated-remote / work-pets (0.1.6)

3 skill files: `create-pet`, `pets`, `update-pet`.

### openai-primary-runtime / documents (26.1005.12141)

1 skill files: `documents`.

### openai-primary-runtime / pdf (26.1005.12141)

1 skill files: `pdf`.

### openai-primary-runtime / presentations (26.1005.12141)

1 skill files: `presentations`.

### openai-primary-runtime / spreadsheets (26.1005.12141)

2 skill files: `excel-live-control`, `spreadsheets`.

### openai-primary-runtime / template-creator (26.1005.12141)

1 skill files: `template-creator`.

### paddle-agent-skills / paddle (0.1.0)

10 skill files: `billing-history`, `catalog-setup`, `checkout-web`, `customer-portal`, `pricing-pages`, `sandbox-testing`, `subscription-cancel`, `subscription-sync`, `subscription-update`, `webhooks`.

### posthog / posthog (1.0.64)

162 skill files: `source-command-llma-cc-status`, `adding-warehouse-person-properties`, `analyzing-expensive-users`, `analyzing-experiment-session-replays`, `analyzing-task-runs`, `assessing-heatmaps`, `auditing-endpoints`, `auditing-experiments-flags`, `auditing-warehouse-source-health`, `auditing-warehouse-view-health`, `authoring-data-quality-checks`, `authoring-error-tracking-alerts`, `authoring-log-alerts`, `authoring-scouts`, `building-a-dashboard`, `building-canvases`, `building-html-canvases`, `building-loops`, `building-react-quill-canvases`, `building-workflows`, `checking-deploy-timing`, `checking-member-access`, `choosing-trend-or-slope-view`, `cleaning-up-stale-feature-flags`, `composing-grid-canvases`, `configuring-experiment-analytics`, `configuring-experiment-rollout`, `consuming-endpoints-from-client-code`, `context-layer-consolidation`, `context-layer-dreaming`, `context-layer-health-check`, `copying-endpoints-across-projects`, `copying-flags-across-projects`, `creating-ai-subscription`, `creating-an-endpoint`, `creating-box-plot-insights`, `creating-experiments`, `creating-online-evaluations`, `creating-replay-vision-scanners`, `creating-surveys`, `debugging-experiments`, `debugging-surveys`, `designing-email-templates`, `diagnosing-ci-and-merge-bottlenecks`, `diagnosing-endpoint-performance`, `diagnosing-experiment-results`, `diagnosing-failed-warehouse-syncs`, `diagnosing-missing-recordings`, `diagnosing-sdk-health`, `diagnosing-stacktrace-symbolication`, `downloading-batch-export-files`, `exploring-ai-failures`, `exploring-apm-traces`, `exploring-autocapture-events`, `exploring-endpoint-execution-logs`, `exploring-live-traffic`, `exploring-llm-clusters`, `exploring-llm-costs`, `exploring-llm-evaluations`, `exploring-llm-traces`, `exploring-mcp-intent-clusters`, `exploring-mcp-sessions`, `exploring-mcp-tool-original-user-motive`, `exploring-mcp-tool-quality`, `exploring-mcp-tool-usage`, `exploring-replay-vision-observations`, `exploring-scouts`, `feature-usage-feed`, `filtering-bot-traffic`, `finding-deleted-feature-flags`, `finding-experiments`, `finding-replay-for-issue`, `finding-sessions-to-watch`, `formatting-insight-axes`, `grouping-noisy-errors`, `inbox-exploration`, `instrument-error-tracking`, `instrument-feature-flags`, `instrument-integration`, `instrument-llm-analytics`, `instrument-logs`, `instrument-metrics`, `instrument-product-analytics`, `investigate-metric`, `investigating-ci-failures`, `investigating-error-issue`, `investigating-logs`, `investigating-metric-anomalies`, `investigating-replay`, `managing-endpoint-versions`, `managing-experiment-lifecycle`, `managing-path-cleaning-rules`, `managing-reminders`, `managing-streamlit-apps`, `managing-subscriptions`, `modeling-activation-metrics`, `modeling-conversion-metrics`, `modeling-dimension-tables`, `modeling-product-usage-metrics`, `modeling-revenue-metrics`, `modeling-warehouse-foundations`, `querying-canvas-data`, `querying-posthog-data`, `resolving-ingestion-warnings`, `review-hog-authoring`, `review-hog-blind-spots-general`, `review-hog-perspective-contracts-security`, `review-hog-perspective-logic-correctness`, `review-hog-perspective-performance-reliability`, `review-hog-resolution-criteria`, `review-hog-validation-criteria`, `scanning-experiments-with-replay-vision`, `setting-up-a-custom-rest-source`, `setting-up-a-data-warehouse-source`, `setting-up-data-catalog`, `setting-up-warehouse-properties`, `signals`, `signals-scout-ai-observability`, `signals-scout-anomaly-detection`, `signals-scout-apm`, `signals-scout-conversations`, `signals-scout-csp-violations`, `signals-scout-customer-analytics`, `signals-scout-customer-analytics-billing-and-usage`, `signals-scout-data-pipelines`, `signals-scout-data-warehouse`, `signals-scout-error-tracking`, `signals-scout-experiments`, `signals-scout-feature-flags`, `signals-scout-general`, `signals-scout-health-checks`, `signals-scout-inbox-validation`, `signals-scout-insight-alerts`, `signals-scout-logs`, `signals-scout-mcp-tool-calls`, `signals-scout-observability-gaps`, `signals-scout-pr-follow-up`, `signals-scout-product-analytics`, `signals-scout-replay-vision`, `signals-scout-revenue-analytics`, `signals-scout-session-replay`, `signals-scout-skills-store`, `signals-scout-surveys`, `signals-scout-tasks`, `signals-scout-web-analytics`, `signals-scout-web-vitals`, `signals-scout-workflows`, `skills-store`, `suggesting-data-imports`, `suggesting-path-cleaning-rules`, `suppressing-noisy-errors`, `triaging-error-issues`, `triaging-visual-review-runs`, `tuning-incremental-sync-config`, `turning-engineering-analytics-into-insights`, `understanding-billing-usage`, `validating-and-publishing-canvases`, `working-with-scouts`, `working-with-skills`, `working-with-task-comments`, `writing-simplified-technical-english`, `writing-streamlit-apps`.

## Import checklist

For each selected skill:

1. Establish authorship/source and include applicable license/attribution.
2. Read all bundled scripts and referenced assets before copying.
3. Replace personal paths and document runtime tools and secret variable names.
4. Check bundled links and include required references/templates.
5. Preserve intentional custom changes and record their source.
6. Confirm the cloud runtime can discover/install the collection.

Four selected skill bundles have been imported unchanged from the local Codex
installation. A fifth, `git-sync`, was adapted for distributed work.
No credentials, plugin caches, or external symlinks were imported.
Public repository: [ChrisMarxDev/chris-skills](https://github.com/ChrisMarxDev/chris-skills).

## Newly authored skills

- `vercel-board-coordination` records Christopher's workflow for shared tasks,
  project channels and feature discussions while keeping coding orchestration
  local. The [Vercel reference](.skills/vercel-board-coordination/references/vercel.md)
  uses the local CLI and links to the upstream Board skill. Both files are
  original guidance. The bundle contains no third-party skill text, team IDs,
  account details or machine configuration.
- `dependency-comparison`: compare software dependencies using project constraints,
  sourced health metrics, weighted ranking, and explicit uncertainty. Newly authored
  here; methodology sources are linked in its skill entrypoint.
- `skill-finder`: discover skills on skills.sh, consult the operator, then install
  the approved subset and scope. Separate from the installed upstream `find-skills`.
- `chris-skills`: resolve this collection, install selected skills for an agent,
  and publish task-scoped reusable skill improvements after verifying the effective
  GitHub account is `ChrisMarxDev`. The global Codex copy mirrors this source.
  Canonical source: `https://github.com/ChrisMarxDev/chris-skills`.

## Jev Executor adaptation (2026-10-21)

`.skills/jev/` adapts Christopher's local Codex `jev` companion into a portable,
Executor-based workflow. Connection instructions and the request envelope were
checked against the connected Executor Jev tool schemas. Conceptual references
link to TypeSafe's official live documentation; no upstream skill body is copied.
The local `scripts/jev.py` and `scripts/batch.py` implement direct saved-key access
and are deliberately replaced by Executor calls, not included as dependencies.
Batch guidance requires actual durable checkpoints rather than promising the old
local runner's behavior. The existing global installation is unchanged.

## Git Sync opt-in template (2026-10-21)

Christopher requested that Git Sync not run by default globally. The global
entrypoint is now an inactive placeholder with implicit invocation disabled.
The original workflow and metadata are preserved in
`.skills/git-sync/references/repository-skill.md` and
`repository-openai.yaml` for explicitly requested repository installations.
The collection's own existing AGENTS.md policy remains an explicit local opt-in.

## Bruno adaptation (2026-10-22)

`.skills/bruno/` is adapted with Christopher's approval from his AgentBoard
`.claude/skills/bruno/SKILL.md` (source project: `ChrisMarxDev/agentboard`). The
source bundle contained only that entrypoint; no scripts, assets, or license files
were present in the skill directory. No new license is asserted here.

The adaptation removes AgentBoard-specific names and naming mandates, preserves
existing Bru collections, moves YAML examples into a linked reference, corrects
JSON reporting to `--reporter-json`, and makes recursion explicit with `-r`.
It replaces mandatory GUI defaults with minimal examples and adds execution-scope,
secret handling, prerequisite, and reporting guidance. Formats were checked against
Bruno's official OpenCollection fixtures; flags against the installed CLI 3.2.2
help and official CLI README. No live API requests were made for this import.
The original project skill and global installations are unchanged.

## Design system (2026-11-09)

`.skills/design-system/` is newly authored from Christopher's supplied text of
“Build the design system and skills your agent can follow” by @_heyrico. The
original URL returned HTTP 403; the embedded video was not inspected. Attribution
and adaptation boundaries are recorded in the bundle's `references/provenance.md`.
No article body, upstream skill, or example code is redistributed. The workflow
retains the five layers, makes example choices product-specific, and adds evidence
tracking and verification guidance. Runtime installations are unchanged.

## Stageshow reference — 2026-11-13

Christopher requested Benji Taylor’s Stageshow as a resource. Added its article,
upstream skill and scoped installation example to external-skills.md after
reviewing upstream SKILL.md 1.1.1 and the framing/craft references. No upstream
kit, skill body or project-specific assets are copied or installed.


## Knowledge Capture — 2026-12-02

Christopher explicitly requested publishing the knowledge-capture workflow and its
emoji communication markers as a reusable skill in this collection. Newly authored
`.skills/knowledge-capture/` generalizes the workflow: update authoritative concepts,
retain meaningful information with provenance and decision status, handle unresolved
versus superseded contradictions, and verify persistence before reporting a save.
It preserves `📝 Saved:`, `⚠️ Contradiction:` and `❓` message conventions.

No private project knowledge, conversation transcript, credentials or machine paths
are included. The skill follows each consuming project's existing formats and
permissions, does not impose a knowledge schema or standing write policy, and does
not grant implementation/publication authority. It is not installed into the
concurrently active project or any global runtime by this publication.
Validation covers skill frontmatter/scaffold checks, UI metadata and local links;
reviewed scenarios include no-op acknowledgements, unanswered proposals, explicit
direction changes, failed writes and secret-bearing inputs. No separate agent
behavioral evaluation was run.


## Minimalism — 2026-12-03

Christopher explicitly requested and approved creating and publishing `minimalism`.
The newly authored `.skills/minimalism/SKILL.md` generalizes the access-broker
project's small-step scope discipline and his clarification: include only agreed
features and UI, and discuss even necessary consequences before implementation.
His event-list example distinguishes displaying events from creating or filtering
them. Existing agreements remain valid without repeated approval.

No project-specific visual rules, private knowledge, scripts or third-party skill
bodies are copied. The bundle is a standalone entrypoint with no dependencies.
Publication does not install it into a project or global runtime. Validation covers
frontmatter parsing with Ruby YAML, local link checks and diff review. The standard
skill validator could not run because its Python YAML dependency is unavailable.
No separate agent behavioral evaluation was performed.

## Challenge the premise — 2026-12-21

Added `challenge-the-premise` from Christopher's supplied concept and draft.
The revision leads with finding the simplest viable approach, retains evidence
and total-system-cost checks, and adds a stopping condition. It is a standalone
`SKILL.md` with no supporting resources or third-party skill content.

Two independent agent sessions answered the same five hypothetical engineering
requests, one with the draft revision and one without it: indexed counts,
a count projection at high load, email retry ambiguity, importer refactoring,
and scheduled CSV exports. Both chose appropriate simplifications and preserved
necessary complexity; this small qualitative test did not demonstrate an
advantage over the baseline. Final edits only trimmed wording. Structural
validation, local links, and whitespace were checked. A matching copy is
installed in Christopher's local Codex skills directory for invocation.

## State machines — 2026-12-22

Newly authored from Christopher's request to find implicit state machines and
model future applications. The workflow pairs evidence-based audits with design
and implementation guidance. The editor example illustrates concurrent edits
and saves. Includes Codex display metadata and no third-party skill content,
project data, scripts or runtime dependencies.

## Rive Rigging — 2026-12-22

Newly authored at Christopher’s request from practical Rive authoring and
runtime experiments. The portable workflow covers composition, independent
state, interchangeable artwork, and live verification. It leaves rig structure
and motion choices to each project. Includes Codex metadata and a CLI reference.
No project assets, character definitions, private paths, or third-party skill
content are included.

## Flow testing — 2026-12-22

Newly authored for Christopher’s preference for real application journeys,
realistic fixtures and selective unit coverage. Adds explicit checks for
independent expectations, durable outcomes and safe removal of redundant tests.
The readings below informed the tradeoffs. No third-party skill content or
project fixtures are bundled. The skill is standalone with Codex UI metadata.

| Reading | Rating |
|---|---|
| [Kent C. Dodds on integration testing](https://kentcdodds.com/blog/write-tests) | Unrated |
| [Simon Willison on agent exploration](https://simonwillison.net/guides/agentic-engineering-patterns/agentic-manual-testing/) | Unrated |
| [Matteo Vaccari on tests as data](https://martinfowler.com/articles/tests-as-data.html) | Unrated |
| [Mike Wacker on end-to-end test costs](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) | Unrated |
| [Google on avoiding mocks](https://testing.googleblog.com/2024/02/increase-test-fidelity-by-avoiding-mocks.html) | Unrated |

## Cross-project workflows — 2026-12-25

Reviewed the 12-post thread and sampled prior conversations across nine projects.
The new skills are independently written. Only general procedures are included.
No session records, machine settings or third-party skill files are bundled.

| Source | Rating |
|---|---|
| [Theo’s codebase improvement prompts](https://x.com/theo/status/2136193752117252340) · [Thread reader](https://twitter-thread.com/t/2136193752117252340) | Unrated |

| Thread topic | Collection entry |
|---|---|
| History coverage, compute limits and tool waits | [agent-friction](.skills/agent-friction/SKILL.md) |
| Runtime profiling and provider costs | [performance-hunt](.skills/performance-hunt/SKILL.md) |
| Recurring agent mistakes | [history-to-evals](.skills/history-to-evals/SKILL.md) |
| Unnecessary code and hidden dependencies | [code-pruning](.skills/code-pruning/SKILL.md) |
| Issue and pull request cleanup | `backlog-triage` (removed 2026-12-31) |
| Test value, flakes and timing | Expanded [flow-testing](.skills/flow-testing/SKILL.md) |
| Pipeline speed and monthly spend | [ci-efficiency](.skills/ci-efficiency/SKILL.md) |

The adaptations leave provider choice, concurrency, publishing and merge authority
to the project. Retention review covers evidence gaps without configuring machines.
Speedup targets remain hypotheses. Prior work comparing skill variants also
informed the baseline and counterexample guidance in history-to-evals.

Three additional workflows come from prior project requests. Repeated launch
and demo handoffs informed `local-preview` (removed 2026-12-31).
Requests to share behavior across interfaces informed
`headless-core` (removed 2026-12-31). Delayed decisions and control
over external actions informed [approval-gates](.skills/approval-gates/SKILL.md).

## Pi Roam project tools — 2026-12-29

[pi-roam](.skills/pi-roam/SKILL.md) is newly authored at Christopher's request to
keep project-specific tools in each project and use them from Pi Roam. It links to
the upstream documentation instead of copying it. Layout, code sharing and install
behavior were tested with a scaffolded plugin on an isolated Pi Roam 1.12.0.
Building a real project tool with the skill is still pending.

| Source | Rating |
|---|---|
| [Pi Roam documentation](https://github.com/earendil-works/pi/tree/main/apps/roam/docs) | Unrated |

## Called by name, fewer skills — 2026-12-31

Christopher wants skills as specialized input he calls deliberately, kept separate
rather than merged. All skills in the collection are now manual-only. `cli-first`,
`local-preview`, `headless-core` and `backlog-triage` were removed because agents
already work that way without them. They remain in Git history.
