# Rive CLI checks

Use the project’s pinned CLI and task runner when present. Check the installed
version before relying on a flag or numeric property key.

```sh
rive --version
rive --help
rive docs --search sourcePathIds
rive schema Node --animatable
rive schema NestedArtboard --bindable
```

For SVG import, run `rive svg --help` and convert into a fresh output path.
Check the converted hierarchy before attaching timelines. Keep intermediate
RML outside the project so it is not compiled twice.

## Check a live change

Set the shell variables to a real project directory, artboard, writable property
path, initial value, and alternate value. Use a scalar or enum supported by the
installed CLI. Run from a writable directory.

```sh
rive "$project" --verify
rive inspect "$project" --artboard="$board"
out=$(mktemp -d)
rive "$project" --artboard="$board" --commands <<EOF_COMMANDS
data $property=$initial
advance 2
screenshot $out/before.png
data $property=$alternate
advance 2
data-dump $out/changed.json
screenshot $out/changed.png
data $property=$initial
advance 2
screenshot $out/restored.png
quit
EOF_COMMANDS
```

Read the command acknowledgements. A rejected command can leave the process
running. The short advances above let bindings settle. Adjust them for the
actual transition duration and use a held pose or matched phases when comparing
frames. Inspect the resolved hierarchy for missing references, the data dump
for the active instance and nested content, and the images for visible changes.
A successful verify alone says nothing about a live transition.

If the command interface cannot assign a complex property, use the target
runtime or a temporary host attached to a copy of the scene. For an artboard
property, resolve a bindable artboard from the file and assign it to the
instance. Check the nested artboard that actually rendered. Keep any host-only
test controls out of the shipped contract.

Check the CLI's actual output files before claiming an export. Local headless
rendering can work without writing a distributable binary. Confirm the intended
destination before using account-backed publishing or remote synchronization.
