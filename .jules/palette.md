## 2024-05-22 - Modal Accessibility Basics
**Learning:** Generic "close" icons in modals (like X) are often implemented without accessible names, making them invisible to screen readers. Modals also frequently lack `role="dialog"` and `aria-modal="true"`, failing to inform AT users they are in a dialog context.
**Action:** Always add `aria-label` to icon-only buttons and ensure modals have proper roles and labelledby attributes linked to their titles.
