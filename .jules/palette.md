## 2026-02-03 - Missing Base Accessibility in Shared UI
**Learning:** Core UI components like `Modal` were missing standard ARIA attributes (`role`, `aria-label`, etc.), creating "black boxes" for screen readers. This indicates a need to systematically review the `src/components/ui` directory.
**Action:** When touching any component in `src/components/ui`, perform a mandatory ARIA audit. Prioritize `Modal` and form inputs.
