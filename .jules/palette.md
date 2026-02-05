## 2025-02-05 - Shared UI Component Accessibility
**Learning:** Shared UI components like `ProgressBar` and `Button` often lack default accessibility attributes, requiring a mix of internal default props and flexible overrides (like `aria-label`) to support diverse usage contexts (e.g., standard labeling vs. headless UI).
**Action:** When creating or modifying shared components, implement `aria-*` attribute support immediately and use `useId` for robust label association.
