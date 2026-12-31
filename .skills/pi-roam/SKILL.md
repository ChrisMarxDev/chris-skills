---
name: pi-roam
disable-model-invocation: true
description: Build project-specific tools for Pi Roam, Earendil's graphical workspace where people and agents use the same app. Use when creating or changing a Pi Roam plugin or widget, or when turning an app with a built-in chat into a tool beside Pi Roam's chat. Not for extensions to the terminal-based Pi CLI.
---

# Pi Roam

Pi Roam already has the chat, sessions, models and permissions. Build only the
tool: a view people use, and agent tools that act on the same data. Keep each
tool in the repository of the project it serves.

## Use the right Pi

| | Pi Roam (this skill) | Pi CLI (not this skill) |
|---|---|---|
| Interface | Browser and desktop app | Terminal |
| Package | `@earendil-works/pi-roam` | `@earendil-works/pi-coding-agent` |
| Extended by | Plugin: `plugin.json`, `plugin.ts` and facets | `ExtensionAPI`, `pi.extensions` |
| Docs | `apps/roam/docs/` in the Pi repository | `pi.dev/docs/latest/extensions` |

The two systems are incompatible. If a page or example mentions `ExtensionAPI`
or a TUI, it is the wrong one. The commands are `pi-roam` and `pi`.

## Read the current docs first

Assume the newest Pi Roam release. Do not add support or workarounds for older
versions; if the person's Pi Roam is behind, ask them to update it.

Pi Roam changes quickly, so take API details from its docs instead of memory.
Inside Pi Roam, use `pi__docs__tools__list({})`, then `pi__docs__tools__read`.
Elsewhere, use the links below. They follow `main`, which can be ahead of the
release; if something is missing from the installed package, check its `docs/` folder.

| Need | Doc |
|---|---|
| Concepts: places, things, roles, sessions | [Overview](https://docs.earendil.com/pi/latest/roam) |
| Make, check, test and share a plugin | [writing-plugins.md](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/writing-plugins.md) |
| Working code by task; search its headings | [recipes.md](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/recipes.md) |
| Manifest, repository layouts, imports | [plugins.md](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/plugins.md) |
| Agent tools | [harness.md](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/harness.md) |
| Views, phone and desktop | [page.md](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/page.md) |
| Full-page apps | [apps.md](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/apps.md) |
| Tests | [testing.md](https://github.com/earendil-works/pi/blob/main/apps/roam/docs/testing.md) |
| Single-file tools | [HTML widgets](https://github.com/earendil-works/pi/tree/main/apps/roam/plugins/html-widgets) |
| A rich shared editor to study | [Canvas](https://github.com/earendil-works/pi/tree/main/apps/roam/plugins/canvas) |

Start with `writing-plugins.md` and the one recipe that fits. The docs are large;
read `target-api.md` by section only.

## Pick the smallest form

- **Agent needs instructions or an existing CLI, no interface:** use a project
  skill in `.pi/skills/`. No plugin.
- **One screen with modest state:** an HTML widget. It is a single HTML file with
  live state shared by people and agents, and `pi.send` to message the agent.
  Keep the source in the project. It runs sandboxed: no access to project files or
  Pi data, and file pickers are blocked. Check its size limits.
- **Project files, large media, rendering, several objects or its own agent
  tools:** a plugin.

For example, a dither pattern generator can start as a widget. Dithering images
from the project, or editing video, needs a plugin.

## Design one tool for both users

Write down the operations before the interface: what is being edited, what can
change it, and what the result looks like. Then map them:

- **Kind** (`contract.ts`, `server.ts`): the shared object and its methods, such
  as a dither with its source, settings and output. Validation and state live here.
- **View** (`web.tsx`): controls that call those methods.
- **Agent tools** (`worker.ts`): the same methods, following the recipe "I want an
  agent tool for my kind". Give the agent a way to read the current state and
  check its result, such as a rendered preview.

A change from either side must appear for the other without a refresh. Never let
the agent drive the interface, and never keep state only the page knows about.
Leave out a chat box, model picker and API key settings; Pi Roam provides them.

Provide agent tools as a switchable set, as the recipe does. Plugins are installed
for the whole Pi, so a project-specific set can be disabled at Global and
enabled in that project's settings.

## Put it in the project

Read [project layout](references/project-layout.md) before creating files. It
covers the folder structure, sharing code with the project, and traps confirmed by
testing. The default is a self-contained `pi-roam/` folder at the project root.

1. Confirm Pi Roam is current: compare the running version with
   `npm view @earendil-works/pi-roam version`.
2. Agree on the plugin name, `<owner>.<tool>`. Reuse the owner's existing prefix.
   Prefer single words; names under `pi.` and `earendil.` are reserved.
3. Scaffold with `pi-roam plugin new`. It also adds the plugin to a running Pi, so
   use a separate development Pi unless the person wants it in theirs.
4. Replace the starter counter with one operation that works from both the view and
   an agent tool. Try it, then add the rest.
5. Add the install steps to the project's README.

Plugin server code is trusted and runs with the owner's access. Ask before
installing into someone's own Pi, and before publishing. Validate paths and
arguments passed to project commands.

## Check it

Run the scaffold's `npm run check`, `npm test` and `npm run test:page`. Then
confirm in a running Pi:

- A person's change is visible to the agent, and an agent's change appears live
  in the open view.
- The view works at phone width.
- State survives a restart of Pi.
- A fresh clone installs using only the README.

`plugin check` reads files without building them, so also apply the plugin and
check `pi-roam plugin list` for failures. Follow the environment's permission rules
for browser automation. Report which checks ran and the Pi Roam version used.
