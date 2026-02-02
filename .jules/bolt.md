## 2024-05-23 - [ShiftManager Interval Optimization]
**Learning:** `useEffect` dependencies that change on every tick (like `shiftProgress` or `activeCases` count) cause the interval to be cleared and recreated every second. This adds React lifecycle overhead and potential timing drift.
**Action:** Use `useRef` to hold mutable values accessed inside `setInterval`, keeping the effect dependency array static.

## 2025-05-21 - [Canvas Animation Loop Stability]
**Learning:** In `VitalSignsMonitor`, the `WaveformCanvas` animation loop was dependent on `generatePoint`, which is recreated on every vital sign change. This caused the canvas to clear and the animation loop to restart frequently, creating visual glitches and overhead.
**Action:** Use `useRef` to hold the latest generator function (`latestGeneratePoint.current`) so the `useEffect` running the `requestAnimationFrame` loop remains stable and doesn't reset on prop changes.
