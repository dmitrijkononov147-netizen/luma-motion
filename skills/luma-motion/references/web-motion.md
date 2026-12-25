# Web transitions and interaction

Adapt the Luma motion grammar to the application's browser stack without bringing native window-specific effects into ordinary navigation. Use native CSS transitions/keyframes or Web Animations API; add a library only if it is already chosen or materially required.

## Motion primitives

Use one small lifecycle-aware motion module and shared CSS tokens. Prefer opacity, translate and scale to per-frame width, height, layout or filter changes. Do not animate the whole body or force smooth scroll on every event. Keep navigation direction meaningful; preserve anchors, layout, browser history and focus. On initial paint, content is visible without JavaScript. If no animation support or reduced motion, update content immediately.

```css
:root {
  --motion-travel: 300ms;
  --motion-fade: 235ms;
  --motion-press: 80ms;
  --motion-release: 260ms;
  --motion-out: cubic-bezier(.16, 1, .3, 1);
  --motion-directional: cubic-bezier(.66, 0, .34, 1);
  --motion-spring: cubic-bezier(.22, 1.25, .36, 1);
}
.motion-press {
  transition: transform var(--motion-release) var(--motion-spring);
}
.motion-press:active {
  transform: scale(.97);
  transition-duration: var(--motion-press);
  transition-timing-function: var(--motion-out);
}
@media (prefers-reduced-motion: reduce) {
  .motion-press, .motion-press:active { transition: none; transform: none; }
}
```

Choose a wrapper or individual translate/scale properties to avoid overwriting another component's transform; respect browser support. Keep focus rings, semantic state, accessible names and keyboard navigation unaffected. Cursor/hover feedback is optional on touch.

For navigation, insert the new content and animate one local pane from appropriate direction (e.g. ±18 logical px, fade). Avoid focusing the outgoing page, cloning live interactive DOM, losing scroll or trapping a user behind an exit animation. A modal uses native `<dialog>` or existing accessible modal with background inert/focus trap, safe scroll sizing, Escape and restored opener focus; if it has exit motion, make stale callbacks harmless and finalize the same instance, no timeout lockout.

### Website-specific Luma envelope

A web implementation uses restrained compositor-only entrance keyframes, slightly longer than compact desktop motion: hero ~420 ms, sections ~340–370 ms, no more than ~120 ms total stagger (30–45 ms per item). Use an optional subtle scale (.985–.993) with 9–16 px translation and a tiny settle overshoot (−1.5 px / scale 1.0015 at ~72% progress). Final visual state is opacity 1 / neutral transform. Use cubic-bezier(.2,.76,.3,1) for settling, cubic-bezier(.2,.86,.2,1.16) for spring-like transform feedback, cubic-bezier(.2,.78,.25,1) for fast color/opacity transitions. If other target content needs less motion, shorten it.

On scroll, *observe once*: use IntersectionObserver with a small root-margin below the viewport, then unobserve each element when it enters. Never hide all content pending an observer; layout/opacity remain in the final state without JS; WAAPI fill backwards may apply its starting visual only during a real stagger. Cancel old route observers and outstanding animations before replacing content. For search, animate the switch between default and results only (~180 ms / 5 px), not each typed character. The search input should never lose focus.

Treat a selected navigation underline as a separate decorative element, measured from the active link and rendered as translateX + scaleX from its left origin (about 450 ms spring). Recalculate on resize without animating a stale layout; no indicator may obscure navigation when collapsed. Make popup menus inert/no hit-testing while exiting (~160 ms), release inert on the current generation only, and use normal open/closed semantic state regardless of motion. In a native browser dialog, keep close button focus and let showModal supply modal semantics; backdrop fade ~250 ms and dialog entrance ~350 ms, exit ~165 ms. Escape/backdrop and rapid close/open must clean up correctly.

## WAAPI reversal example

The following pattern is for an app-owned opacity/translate wrapper. Adapt to the project's own state manager. When reversing, sample presented values before canceling. Generation protects newer animations; on reduction-in-motion or unmount, cancel, commit correct state and remove listeners.

```js
const running = new WeakMap();
const reduce = matchMedia("(prefers-reduced-motion: reduce)");
function animatePane(el, nextX = "0px", nextOpacity = "1", duration = 300) {
  const style = getComputedStyle(el);
  const from = { translate: style.translate, opacity: style.opacity };
  running.get(el)?.cancel();
  el.style.translate = nextX;
  el.style.opacity = nextOpacity;
  if (reduce.matches || !el.animate) { running.delete(el); return; }
  const a = el.animate([from, { translate: nextX, opacity: nextOpacity }], {
    duration, easing: "cubic-bezier(.66,0,.34,1)"
  });
  running.set(el, a);
  const done = () => { if (running.get(el) === a) running.delete(el); };
  a.onfinish = a.oncancel = done;
}
```

Register a reduced-motion listener alongside any per-app setting if available; manage the small set of active animations for immediate cancellation on change. This example animates one element; do not introduce a global animation loop for static pages.

## Optional elastic visual surfaces

Only for requested draggable panels or app-shell effects. Native DOM positioning remains synchronized with pointer. Pointerdown captures only an intended drag handle, pointermove updates the authoritative origin, pointerup/cancel/lostpointercapture releases. Do not hijack scrolling; use appropriate touch behavior only on handles. Deform a visual-only mesh/texture while pinning the grabbed local point, not the actual interactive hitbox. Use the spring-sheet model in [WPF and native window effects](wpf-native.md) as platform-neutral physics guidance. In browser implementations use canvas/WebGL or a bounded transform approach if mesh deformation is appropriate; snapshot app-owned content only if legitimately accessible, avoid cross-origin content capture and unnecessary DOM rasterization. Reuse resources and release on cancel/reduced-motion. In normal website UI, prioritize composited transforms rather than visual snapshots. Do not fake a native minimize to a taskbar in a browser; use a genuinely collapsible panel only where the app needs it.

### Interactive spring-mesh preview (only when asked)

The browser variant of the elastic effect uses a user-owned screenshot or local illustrative asset inside a clearly labeled in-page stage, not a desktop-control simulation. Keep a semantic keyboard-focusable drag handle, with pointer capture and release on cancel, blur, resize or lost capture. For a stage where the whole preview is intentionally draggable, offer arrow-key moves, a button/Space/Enter to test the spring, and Escape or reset to center. With reduced motion, skip deformation and allow direct movement. Keep normal scrolling available outside the actual drag handle.

Precompute 4×4 Bernstein weights for each vertex on the 24×16 grid. Use typed arrays for 16 independent offset/velocity pairs, static indices/UVs and dynamic vertex position data. A browser-only variant can project the weighted residual out of **all** nodes (no nearest-node pin needed), keeping the exact evaluated grip fixed. The reference demo uses orthogonal neighbor force 1030, damping 14, rest pull 65 while held/105 after release, frame dt ≤0.05 s with substeps ≤1/120 s, and excursion scaled to viewport/preview size. Validate triangle orientation and reduce excursion if needed; these coefficients are illustrative and depend on units/time step. Stop at the neutral/rest threshold or bounded settle deadline, not perpetual rAF.

A WebGL renderer can upload the same texture once, use premultiplied alpha, static UV/index buffers and update only positions per frame. Cap rendering resolution (reference preview: DPR ≤1.65, about 1.75M stage pixels). On a low-power or unsupported GPU, use a lower-density Canvas2D mesh (e.g. 8×6 cells) with shared triangle geometry and clipped affine texture sampling, or direct/static rendering if that is too expensive. Draw neutral frames as a single image. If WebGL context is lost, rebuild a safe fallback renderer, avoid rendering into an already bound incompatible context (replace only your canvas when needed), release GPU resources and listeners when leaving the route. Stop on tab hidden/blur, reset and resize; mount once per stage and return a disposer. No external texture downloads or CPU/GPU loops in idle state.

## Verification

Test the actual target route, keyboard and touch flows, modal cancellation, focus return, scroll and browser history, repeated/canceled/reversed animation, layout at mobile/desktop widths, zoom, reduced-motion mode and no animation API. Test with the page hidden/unmounted; no animation work or timers should continue without demand. Record rAF intervals and long frames in a realistic interaction and use browser performance traces when measuring paint/layout/compositor. Report hardware, renderer and refresh with median/p95/max and missed frame counts. rAF callbacks alone aren't actual visible FPS. Prefer a clean immediate fallback to a fragile decorative effect.
