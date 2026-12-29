# Pi Roam plugins inside a project

Tested with Pi Roam 1.12.0 on macOS on 2026-12-29, using a scaffolded plugin.
Recheck these behaviors on later versions.

## Default: a self-contained folder

```text
my-project/
  README.md          includes the Pi Roam install steps
  src/ ...           the project, unchanged
  pi-roam/           one plugin, made by `pi-roam plugin new`
    package.json  plugin.json  plugin.ts
    contract.ts  server.ts  web.tsx  worker.ts  messages.ts
    test/
```

`worker.ts` is not in the scaffold; add it for agent tools. For several plugins,
use layout C in Pi Roam's `plugins.md`, with `chord.plugins` in
`pi-roam/package.json`. Keep widget sources in `pi-roam-widgets/`, outside the
plugin.

People who cloned the project install it with:

```sh
cd pi-roam && npm install --ignore-scripts
pi-roam plugin install .
```

Pi Roam asks for confirmation, then watches the folder. Later edits take effect on
Apply. After pulling a changed `package.json`, run `npm install` before Apply.
If `pi-roam` is not on the PATH, use **Add plugin** on the Plugins page and enter
the folder's full path.

## Sharing code with the project

A plugin cannot import files outside its source folder. `../src/core.ts` fails to
build. Choose one:

| Situation | Approach |
|---|---|
| Project has a CLI, or isn't JavaScript (Python, Flutter, FFmpeg) | Call it from the plugin's server code. Pass arguments as an array and validate paths. |
| Small, stable JavaScript core | `file:` dependency, installed as a copy |
| JavaScript core under active development | npm workspace, below |

For a copied dependency, always pass the flag. The default differs between npm
versions, and a symlink installs without error but fails to build:

```sh
npm install --ignore-scripts --install-links=true "@my/core@file:../packages/core"
```

The copy does not follow edits. Reinstall it after changing the core.

## Workspace layout

Point the root `package.json` at the plugin and install the project root as the
source. Edits to the shared package are picked up on Apply.

```json
{
  "private": true,
  "workspaces": ["pi-roam", "packages/*"],
  "chord": { "plugins": ["pi-roam"] }
}
```

Pi Roam refuses the source if the root lists React or another package it provides
in `dependencies`. Dependencies of a sibling workspace such as `apps/web` are
fine. If the root must keep React, use the default layout.

## Sharing without a clone

- **Git:** a Git source is always the whole repository; it cannot name a subfolder.
  It needs the workspace layout, or a separate plugin repository. Its install
  folders must not contain `.npmrc`. Installing from a remote was not tested here.
- **npm:** publish the `pi-roam/` folder as its own package. A `file:` dependency
  will not work for other people, so publish or bundle the core first.

## Development Pi

Use a throwaway Pi to avoid touching the person's own. `--dir` keeps its data in
one folder, and `--port 0` picks a free port. Pass `--dir` to every command,
including `plugin new`. It still loads plugins from `~/.config/pi/plugins/`.

```sh
pi-roam plugin new pi-roam --name acme.dither --description "..." --dir /tmp/roam-dev
pi-roam start --dir /tmp/roam-dev --port 0
pi-roam plugin install ./pi-roam --yes --dir /tmp/roam-dev
pi-roam apply --dir /tmp/roam-dev
pi-roam plugin list --dir /tmp/roam-dev
pi-roam stop --dir /tmp/roam-dev
```

Read the output of Apply. It can end with `applied` even when a plugin failed to
build.

## Version traps

- The scaffold pins the exact version of the Pi that made it. Desktop app 1.10.0
  predates the first usable npm release, 1.11.0, so its scaffold cannot install.
  Update the app, or scaffold with a published version.
- The 1.12.0 scaffold declares Node 26.15.1 or later. The desktop app includes a
  suitable Node.
