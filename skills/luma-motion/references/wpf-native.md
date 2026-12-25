# WPF and native window effects

Use this reference for targeted WPF/Windows adaptations. Build the smallest reusable component inside the app. Do not turn the main window into a transparent animation-only window. The values below are proven design starting points from the reference architecture, not performance promises for other apps.

## Clock ownership and easing

For an application-owned WPF visual property:

1. Sample the current effective presented value.
2. Cancel/drop its existing animation clock and invalidate its old completion generation.
3. Set the real base value to the new target; if reduced motion, commit and return immediately.
4. Start a `DoubleAnimation` (or delay + easing keyframes) from the sampled value to the target, with HoldEnd. On the *matching* completion, remove the clock and keep the target base value. Never expose the previous local value for a frame.
5. For a bound property, keep its binding intact and animate a dedicated visual transform or proxy property rather than assigning over its binding.

A local entrance transform can be appended to an existing transform group; reuse it for subsequent entrances. Keep scale and translation separate. WPF `SetCurrentValue` on an app-owned animation target can revert when clocks detach; prefer the explicit base-value approach above for private animation DPs. Use `CubicEase(EaseOut)` for settling and a custom `EasingFunctionBase` for directional travel and spring where needed.

Examples of normalized curve functions (logical (t) clamped to [0,1]):

```csharp
static double Smooth(double t) {
    t = Math.Clamp(t, 0, 1);
    return t*t*(3-2*t);
}
static double Damped(double t) {
    static double R(double x) =>
        1 - Math.Exp(-7*x) * (Math.Cos(6*x) + (7.0/6)*Math.Sin(6*x));
    return R(Math.Clamp(t,0,1)) / R(1);
}
```

Use the spring for transform/position, not opacity. Bind the global effect switch to the user's app-level preference **and** Windows ClientAreaAnimation (or equivalent) and monitor changes. Reduced motion commits active endpoints and cancels native overlays. Dialog entrance ~12 DIP; body stays scrollable, footer reachable, background disabled; trap Tab and restore previous visible/enabled focus; disable outgoing hit testing immediately.

## Elastic drag: independent spring sheet, not a whole-window transform

Keep a real normal HWND. Observe only your own native move messages (WM_ENTERSIZEMOVE, WM_MOVING, WM_WINDOWPOSCHANGED, WM_EXITSIZEMOVE). Never consume/replace the native move loop, inject pointer input, synthesize cursor images, or move the real window as an animation proxy. WM_MOVING is proposed bounds; use it to prepare the surface but use committed GetWindowRect/location changes once for actual displacement. Deduplicate messages; no raster processing in native input callbacks. Handle modal-loop event coalescing, capture/release loss, escape, DPI and monitor transitions; avoid leaving an overlay behind.

For a distinctive bounded spring mesh use:

- Four by four independent 2D control offsets/velocities; evaluate their bicubic Bernstein patch at (u,v) in [0,1]. Tessellate, for example, 24×16 cells; adjust to renderer budget. Do not just shear/rotate a rectangular bitmap.
- Convert committed physical delta to local logical coordinates. At each actual move, subtract displacement from **free** control offsets and add an opposing velocity impulse. A spring pulls to each node's rest; orthogonal neighbor springs propagate pressure, diagonal springs resist shear.
- At the exact normalized grip, compute weights `w[i] = Bx[c]*By[r]`, where `B(t)=[(1-t)^3,3(1-t)^2t,3(1-t)t^2,t^3]`. Pin nearest control; for free offsets and velocities independently, project away the weighted residual: `field[i] -= (sum(field[j]*w[j])) * w[i] / sum(w[j]^2)`, guard near zero. This keeps the rendered grip fixed even between nodes.
- Example dynamics: node pull `-(dragging?55:120)*offset - 11*velocity`, neighbor force `(neighborOffset-offset)*450` and diagonals ×54. Displacement impulse `velocity -= displacement * (0.035 / clamp(eventDt,0.008,0.08))`. Integrate semi-implicitly with substeps ≤1/240 s, frame dt clipped ≤0.12 s. Tune to surface size. Bound peak excursion to min(90 DIP, 15% smaller dimension), scale all offsets/velocities as needed; bound neighboring differences (~14% span), velocity (~1150 DIPs/s), prevent folded/reversed triangles. Upon release, settle to exactly neutral at threshold or watchdog (~0.9 s). These are reference starting parameters, not requirements for other units or sizes.

```text
onCommittedOwnerMove(delta, dt):
  moveOverlayToAuthoritativeOwnerOriginImmediately()  // zero extra pointer lag
  applyImpulseToFreeNodes(deltaInLogicalUnits, dt)
  pinAndBoundOffsetsAndVelocities()
  scheduleLatestFrameWithoutWaiting()

onAnimationTick(elapsed):
  advanceSpringsWithBoundedSubsteps(elapsed)
  if invalid / reduced / settled: restoreOwnerAndDispose()
  if workerIdle: captureGeometryAndQueueSingleLatestRaster()
  if frameReady: followCurrentOwnerOrigin(); presentReadyFrame()
```

Render only the app's own visual into a frozen premultiplied snapshot once per drag, never the desktop or cursor. Use an alpha surface with padding for outward deformation, transparent corners, no opaque rectangular ghost. Keep the temporary surface owned, input-transparent, non-activating and absent from the taskbar. For native layered compositing use one reusable DIB/texture buffer, captured immutable grid, bilinear sampling in premultiplied alpha and a single bounded background raster job; transfer the completed frame on the UI thread at latest committed owner origin. Coalesce, don't queue stale shapes. Worker code must not access HWNDs or WPF dispatcher-owned objects. If outward rendering or masks fail safely, use a contained deformation within the existing window or native motion without an effect. Restore any owner clipping, opacity and region in a finally path; dispose overlay, timers, native handles, event hooks on cancellation, resize, max/min, deactivation, screen change, exit and reduced motion. No globally topmost visibility after the active gesture.

## Genie minimize and restore

Only for desktop apps with a requested window effect. Keep lifecycle correct before animating: minimize => taskbar; close/hide => tray only if the app intentionally supports tray; Exit => release and stop. A hidden window with no tray access is unacceptable. Respect existing app lifetime choices for apps with no tray.

- Capture at most one private snapshot of the app surface in memory; cap pixel count/dimension. Resolve source and destination in the current display's coordinate system; use chosen tray/taskbar region or a reasonable target derived from work area if exact icon bounds are unavailable. Do not claim exact icon targeting or inspect/change other shell windows. Support dock orientation top/bottom/left/right; fall back when geometry/DPI changes or source crosses displays.
- Split the texture into bands along the travel axis, for example ≤96 strips. Warp their shared longitudinal endpoints from full window rectangle (progress 0) into a small target (progress 1). Near end moves first: `front=smoothstep(p)`, `back=smoothstep((p-.13)/.87)`; interpolated near/far positions determine a positive shared length. Cross-axis center/width interpolate with a staggered taper, `pull=smoothstep((p-delay)/(1-delay))`, with delay ~0.35×(1-band midpoint). This bends/stretch-tapers into the target, unlike just scaling.
- Paint the full original texture through each affine band clip or use a continuous mesh with shared edges. Sampling neighboring pixels avoids seams; small clip overlap can avoid raster gaps. Overlay has no focus/hit testing; snapshot and DWM/native effect ownership remain private.
- Conceal the real window in the correct native state, and for reveal expose it exactly when progress returns to 0. Reverse the *same* progress on rapid reopen, duration scaled to remaining distance (reference ~450 ms hide; ~410 ms restore; min 75 ms). Use elapsed time, render callback and bounded watchdog. A stale callback must never conceal a reopened window. Only suppress native transitions for your own window if necessary, restore them reliably.
- Without valid snapshot/geometry, motion disabled, or on shell events that bypass your capture, perform a normal native transition. Don't manipulate global Windows settings or change another app's window.

## Benchmarks and regression

Read the real app interaction, then test its packaged/normal entry point when authorized. Simulate 60/120/165 Hz bursts and rapid reversal, check exact pinned grip (including off-grid coordinates), mesh ordered triangles, positive band extents, neutral-pixel consistency, transparent padding, no duplicated cursor or ghost, actual owner/overlay alignment after each move, no overlay stealing focus/input. Verify native minimum/normal/maximized, tray unavailable, hidden reopen, rapid close/reopen, display/DPI change, reduced-motion toggle and cleanup. Count owner move events vs deduplicated render commits, p50/p95/max of raster and submit timings, resource disposal and watchdogs. A hidden layered-window benchmark exercises CPU/upload cost but not visible monitor presentation; use a real pointer/monitor capture or system frame telemetry for claims about onscreen stutter/FPS. Test at the chosen scale and hardware rather than guaranteeing high refresh.
