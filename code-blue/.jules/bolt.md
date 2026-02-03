## 2024-05-23 - Monolithic Store Hooks causing Performance Bottlenecks
**Learning:** The `useGameState` hook subscribed to the entire store state (via `useGameStore()`), causing every component using it (like `GameContainer`) to re-render on *any* state change (e.g., timer ticks), even if they only needed static data like `phase`.
**Action:** Split monolithic hooks into granular ones (e.g., `useGamePhase`) or use `useShallow` with specific selectors to ensure components only re-render when relevant data changes.
