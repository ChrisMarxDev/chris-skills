# Resources

A small, curated link collection of useful tools, libraries, and inspiration for
design and development. For agent skills, see [external skills](external-skills.md)
and [the skill collection](.skills/).

## Design

- [AI for UI](https://aiforui.dev/) — Emil Kowalski’s course and resources for
  designers and engineers building interfaces with AI, including UI skills and
  workflows for directing, reviewing, and polishing the output.
- [fontzz](https://fontzz.vercel.app/) — Original type families with weights from
  100 to 900, available under the SIL Open Font License.
- [ASCII Magic](https://www.ascii-magic.com/) — Browser-based tool for turning
  images and videos into ASCII art and applying effects such as dithering,
  halftones, and pixel art.
- [Paper Shaders](https://shaders.paper.design/) — A collection of customizable
  shader effects, image filters, and logo animations for web designs, with a React
  package for integration.
- [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) — VoltAgent’s
  collection of design-system analyses in DESIGN.md files for coding agents.
- The Uncommon Web — Source by Tektonik from Hermes, identified by Christopher;
  URL pending.
- Vercel dashboard project — Dashboard design reference selected by Christopher;
  URL pending.

### Ratings

Add a row whenever adding a design source. New sources start `Unrated` unless
Christopher supplies a score. Ratings are Christopher’s personal scores out of 5;
`Unrated` does not mean a low score.

| Source | Rating |
|---|---|
| AI for UI | Unrated |
| fontzz | Unrated |
| ASCII Magic | Unrated |
| Paper Shaders | Unrated |
| Awesome DESIGN.md | Unrated |
| The Uncommon Web | 5/5 |
| Vercel dashboard project | 5/5 |

## AI and agent tools

- [Vercel Board](.skills/vercel-board-coordination/references/vercel.md) — Local CLI
  guide for the shared project channels, feature discussions and tasks used by
  the [cross-agent coordination skill](.skills/vercel-board-coordination/SKILL.md).
- [Executor](https://executor.sh/) — Connects agents to apps and tools through
  managed account connections, with support for custom tools and automations.
- [Fireworks AI](https://fireworks.ai/) — A platform for running and fine-tuning
  open AI models, with inference APIs for applications.
- [Jev by TypeSafe](https://docs.typesafe.ai/introduction) — A model for typed
  decisions: evaluate state with structured questions for classification, scoring,
  and routing, and receive results that code can use directly.
- [Pi](https://pi.dev/) — A minimal coding agent harness that can be customized
  with extensions, skills, prompt templates, and themes.

### Ratings

| Source | Rating |
|---|---|
| Vercel Board | Unrated |
| Executor | Unrated |
| Fireworks AI | Unrated |
| Jev by TypeSafe | Unrated |
| Pi | Unrated |

## Testing and verification

- [Verification checklist for agent-written code](https://x.com/bholmesdev/status/2138414486814089223)
  — Ben Holmes (Warp) on what to improve before relying less on line-by-line
  review: a lean test suite, fast checks, a QA agent, and tools that search for
  cases nobody thought of. For the first two, start with
  [flow-testing](.skills/flow-testing/SKILL.md) and
  [ci-efficiency](.skills/ci-efficiency/SKILL.md). Tools and skills it names:
  - [`tdd`](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd)
    — Matt Pocock’s skill on what makes a test worth keeping.
  - [fast-check](https://fast-check.dev/) and
    [Go fuzzing](https://go.dev/doc/security/fuzz/) — Generate many inputs to find
    ones that break a stated rule. Suits parsers, calculations and permissions.
  - [TLA+](https://lamport.azurewebsites.net/tla/tla.html) — Checks a model of a
    concurrent system for race conditions. It checks the model, not the code, so
    reserve it for critical backends.

### Ratings

| Source | Rating |
|---|---|
| Verification checklist for agent-written code | Unrated |
