---
name: luma-motion
description: Implement or refine responsive UI motion in the Luma style for native desktop apps and web interfaces. Use for spring-like drag and settling, Genie-style minimize or restore, direction-aware navigation, modal and staggered entrances, hover and press feedback, or when the user explicitly asks to reuse Luma animations. Preserve the app's existing design and behavior; not for character animation, video editing, or decorative redesigns unrelated to UI motion.
---

# Luma Motion

Recreate the *interaction feel*, not the rest of Luma. Motion should communicate continuity, respond immediately, then settle naturally. Keep the target app's visual language, architecture, functionality, accessibility and chosen stack.

## Decide what to implement

- Start by inspecting existing animation, input, layout and lifecycle code. Reuse appropriate primitives instead of rewriting screens or adding a UI framework.
- Select only relevant motion: modest directional page transitions, staggered content entrance, tactile controls, modal sheets, or elastic draggable surfaces. For ordinary interfaces, use compositor-friendly opacity/transform animations. Only use full mesh deformation when the user requests that distinctive interaction.
- For native Windows desktop motion read [WPF and native window effects](references/wpf-native.md).
- For browser or web app motion read [Web transitions and interaction](references/web-motion.md). Do not emulate Windows window APIs or tray behavior on a normal webpage.
- If the user supplies a video/reference, inspect the actual available material first. Measure distances, durations, easing, stagger and reversals when possible; distinguish measurements from assumptions.

## Signature motion

These are starting values from the Luma approach, not rigid requirements for every interface.

| Interaction | Starting envelope | Intent |
| --- | --- | --- |
| Navigation | 18 logical px horizontal, ~300 ms; opacity ~235 ms | Direction mirrors navigation, content lands in place |
| Content entrance | 8–12 logical px vertical, ~235–300 ms; ~32 ms stagger for first few items | Grouped, restrained, no endless cascading |
| Selected marker / modal entrance | ~330–380 ms damped settle, small travel | Natural deceleration, modest overshoot if appropriate |
| Hover / state change | ~120–180 ms ease-out | Acknowledge, do not distract |
| Press / release | ~80 ms compression (at most ~5%); ~260 ms spring release | Immediate click feedback, no layout shift |
| Exit | ~115–180 ms, shorter than entrance | Promptly restore interaction |

Use an S-shaped acceleration/deceleration curve for travel, cubic ease-out for simple settling, and a bounded damped response for spring-like feedback. Do not animate opacity beyond valid bounds or use dramatic bounce on text. Compose independent transforms rather than replacing an element's existing transform. Preserve focus, hit testing and meaningful density.

## Reversal and interruption

- Commit a correct final state even if animation is skipped, canceled, rapid inputs arrive, or the view is disposed. Start the new transition at the currently presented value, not a stale initial or final value. Guard completion callbacks by generation so an obsolete completion cannot revert new state.
- Keep semantics independent of effects: navigation and primary actions work immediately; dialogs own focus and restore it on close; animation-only layers are noninteractive.
- For desktop window motion, native window positioning is authoritative. An elastic visual mesh can lag **around** the exact grip point, but the pointer and true window must never lag or drift. Native minimize and close/hide remain distinct from exit.
- For Genie minimize/restore, a reversible warp uses shared geometry and current progress, not an unrelated reverse fade. Never change shell settings or interfere with other apps.
- Respect the system/browser reduced-motion preference and any app toggle. When reduced motion is enabled mid-flight, settle immediately to correct state and clean up temporary visuals/timers/listeners. Do not merely slow animations.

## Performance and evidence

Choose a native rendering path with no added dependencies by default. Use elapsed time and bounded fixed substeps for physics, not one integration step per event or per nominal frame. Cap allocation and texture sizes. Reuse buffers. Separate fast pointer/owner positioning from deformation rendering; coalesce bursts and favor the newest frame instead of queueing every sample.

Test the actual target interaction, not only a static image. Include rapid reversal, cancel/release, repeated opened/closed states, resize, interruption, reduced motion, keyboard/focus and cleanup. For mesh effects verify grab error, area/orientation, neutral alignment, alpha edges and region restoration. Record frame/submit median and p95, dropped or coalesced frames, input-to-visual alignment, CPU/GPU or memory when meaningful, device/scale/refresh and test method. Frame budgets are 16.67 ms at 60 Hz, 8.33 ms at 120 Hz, 6.06 ms at 165 Hz. An offscreen raster benchmark, animation callback cadence or successful frame submission does **not** establish smooth visible FPS or end-to-end latency. Label untested conditions plainly.

Deliver usable changes in the existing project, with what actually changed and which tests passed. If platform limits prevent a safe effect, keep the honest native/no-motion fallback. Do not add unrelated app features, alter system-wide settings, or spend time on animation effects the request did not ask for.
