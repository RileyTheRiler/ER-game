## 2024-05-23 - [ShiftManager Interval Optimization]
**Learning:** `useEffect` dependencies that change on every tick (like `shiftProgress` or `activeCases` count) cause the interval to be cleared and recreated every second. This adds React lifecycle overhead and potential timing drift.
**Action:** Use `useRef` to hold mutable values accessed inside `setInterval`, keeping the effect dependency array static.

## 2024-05-24 - [Canvas Animation Loop Stability]
**Learning:** When using `requestAnimationFrame` in `useEffect`, avoid dependencies that change frequently (like data generators based on state). Changing dependencies causes the effect to cleanup and restart, which kills the animation loop and can reset internal state (like waveform history).
**Action:** Use `useRef` to store mutable callback functions (like `generatePoint`) so the animation loop's effect dependency array remains static, ensuring smooth, uninterrupted rendering.
