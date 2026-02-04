## 2024-05-23 - [ShiftManager Interval Optimization]
**Learning:** `useEffect` dependencies that change on every tick (like `shiftProgress` or `activeCases` count) cause the interval to be cleared and recreated every second. This adds React lifecycle overhead and potential timing drift.
**Action:** Use `useRef` to hold mutable values accessed inside `setInterval`, keeping the effect dependency array static.

## 2024-05-24 - [Canvas Animation Refs]
**Learning:** Separating data sources (generators) from render loops via `useRef` prevents expensive visual resets (like buffer clearing) when parameters change.
**Action:** Always wrap mutable props (like callbacks or config) in refs for `requestAnimationFrame` loops.
