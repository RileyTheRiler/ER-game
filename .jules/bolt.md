## 2024-05-23 - [ShiftManager Interval Optimization]
**Learning:** `useEffect` dependencies that change on every tick (like `shiftProgress` or `activeCases` count) cause the interval to be cleared and recreated every second. This adds React lifecycle overhead and potential timing drift.
**Action:** Use `useRef` to hold mutable values accessed inside `setInterval`, keeping the effect dependency array static.

## 2026-02-01 - [Game Loop Render Optimization]
**Learning:** Components driven by a high-frequency game loop (e.g., `ShiftManager` ticking every second) cause expensive cascading re-renders. `React.memo` is critical for heavy UI children (like `CaseQueue` or `DiagnosticBoard`) even if their props are seemingly static, because functional props are recreated on every render.
**Action:** Always wrap game-loop-adjacent handlers in `useCallback` and heavy child components in `React.memo` to isolate the tick updates to only the necessary components (like HUDs).
