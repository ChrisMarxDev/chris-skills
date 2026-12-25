<img src="assets/icon.svg" width="64" height="64" alt="">

# chris-skills

Christopher's agent skills, portable between machines and cloud environments.
The collection is public so others can use the workflows too.

Skills live in [`.skills/`](.skills/). See [the publishing review](SKILLS_REVIEW.md)
for the global inventory, suggested first batch, and portability work.

Browse the [skill index](.skills/README.md) for individual workflows.
To find improvements across projects, start with [agent friction](.skills/agent-friction/SKILL.md)
for time lost to tools or [history to evals](.skills/history-to-evals/SKILL.md)
for repeated mistakes.

[External skills](external-skills.md) lists skills by others that Christopher has
vetted and recommends. [External tools](external-tools.md) records Christopher’s
recommendations for computer use drivers and automation browsers.
[Resources](resources.md) collects useful tools, libraries,
and inspiration for design and development. [AGENTS.md](AGENTS.md) provides Codex
project instructions.

The first four skills are imported: `bottleneck`, `cli-first`, `core-principles`,
and `taskfile`. `git-sync` is an inactive global placeholder with an opt-in repository template
for current-branch commit, rebase, and push. `skill-finder` discovers skills
on skills.sh with operator consultation; `chris-skills` installs selected skills
from this collection and publishes reusable skill improvements when authenticated
as `ChrisMarxDev`. `dependency-comparison` ranks software dependencies using
project fit, current evidence, and explicit weighted criteria. Further skills are
under discussion. `jev` connects to Jev through executor.sh for typed judgments
and batch workflows without local API keys. `bruno` maintains API collections,
assertions, and request chains using OpenCollection YAML or existing Bru files. The public source is
[ChrisMarxDev/chris-skills](https://github.com/ChrisMarxDev/chris-skills).
The `.skills/` directory is our source layout;
installation into the chosen cloud agent runtime will be handled separately.

Created in [T3 Code](https://t3.codes).
