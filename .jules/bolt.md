## 2024-05-23 - [ShiftManager Interval Optimization]
**Learning:** `useEffect` dependencies that change on every tick (like `shiftProgress` or `activeCases` count) cause the interval to be cleared and recreated every second. This adds React lifecycle overhead and potential timing drift.
**Action:** Use `useRef` to hold mutable values accessed inside `setInterval`, keeping the effect dependency array static.

## 2026-02-06 - [Canvas Animation & Mutable Callbacks]
**Learning:** Animation loops driven by `requestAnimationFrame` inside `useEffect` are sensitive to dependency changes. If the loop relies on a prop (like a waveform generator function) that changes frequently, the standard `useEffect` dependency pattern causes the loop to tear down and restart, resetting internal state (like waveform history).
**Action:** Isolate mutable callbacks in a `useRef`. Update the ref when the prop changes, and access the ref inside the animation loop. This allows the animation effect to have a stable dependency array and persist state across prop updates.
