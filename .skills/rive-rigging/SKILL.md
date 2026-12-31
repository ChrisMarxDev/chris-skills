---
name: rive-rigging
disable-model-invocation: true
description: Design, build, adapt, and verify dynamic Rive animations, rigged characters, interactive graphics, and runtime-controlled components. Use for Rive authoring, data binding, interchangeable artwork, independent animation layers, or integrating a rig into an app.
---

# Rive Rigging

Start with what the user needs to change during playback and what must keep
running when it changes. Derive the rig from those requirements. Leave the art
style, hierarchy, motion vocabulary, attachment points, and host framework to
the project.

## Establish the contract

- Inspect the editable source, existing build commands, and consuming runtime.
  Preserve public names, types, defaults, and existing animation behavior.
  Locate the source of truth before editing generated files.
- Distinguish shared definitions from per-instance values. Give each independently
  controlled instance its own state. Keep persistent choices separate from
  temporary actions so returning from an action restores the current choices.
- Start with one representative change during real motion. Prove it at the
  intended display size before multiplying variants. Build only the controls
  required for the requested behavior.

## Compose the rig

Choose the simplest representation that preserves the desired motion.

| Need | Rive mechanism |
|---|---|
| Rigid motion around a pivot | Parent transform with artwork offset into local coordinates |
| Mutually exclusive drawings | Solo with held selection keys |
| Replaceable, independently authored content | Nested artboard bound to an artboard property |
| Continuous adjustment | Bound property or keyed interpolation over a tested range |
| Coordinated deformation | Bones, constraints, or weighted geometry where the silhouette requires it |
| Concurrent behaviors | Independent state machine layers with explicit ownership of each property |

For interchangeable art, define the local origin, units, bounds, stacking order,
and any required bindings once. Put the attachment under the transform it should
inherit. Keep reusable art in its own coordinate system and put fit adjustments
on the receiving rig. Define what an absent or unsupported selection does. Test
extreme transforms for clipping and unintended overlap.

When two behaviors affect the same visual, separate their responsibilities.
One can select a variant while another drives its parent transform. For discrete
combinations, a timed selector can choose a phase and a nested selector can
choose the drawing for the current state. Reuse the base drawing when a state
needs no override. This avoids a separate timeline per combination. If two
layers must write the same property, define and test the blend or priority.

## Author and connect

Use the project's Rive Editor, MCP, or CLI workflow. For source-driven work,
keep meaningful group names through import, check pivots and draw order after
conversion, and make regeneration repeatable. When combining RML fragments,
remap identifiers and their references together. Keep unrelated scenes and test
fixtures outside the compiled project or explicitly exclude them.

Expose the smallest useful typed view model. Bind it to the intended artboard,
set a default instance, and verify the intended state machine is running.
Update the live instance in place. Check whether replacing nested content
resets any local state that should survive. Keep application-specific decisions
in the existing owner of that state.

## Verify the behavior

Use [CLI checks](references/cli.md) when working from source. With other tools,
exercise the same cases in the editor or target runtime.

- Capture a baseline, change one value mid-playback, observe it, and restore it.
  Check both the resolved value and the visible result. Compare equivalent
  animation phases and allow for small rendering differences.
- Combine changes most likely to conflict. Check transitions, loop boundaries,
  and continued progress of unrelated motion. For shared rigs, change one
  instance and confirm another stays independent.
- When app integration is requested, load the exported asset in the target
  runtime and drive the public contract there. Report exactly what ran and what
  remains unverified. Distinguish editable source, runtime binaries, rendered
  previews, and simulations. A reimplementation in another renderer cannot
  establish Rive runtime behavior.
