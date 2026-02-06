## 2024-05-23 - Accessible Modal Patterns
**Learning:** Modals often lack proper screen reader context. Using `useId` to link the modal container (`aria-labelledby`) to its title element ensures the context is announced immediately upon opening, which `title` props on the container alone don't achieve reliably.
**Action:** Always implement `useId` for dynamic ID generation in reusable components to support ARIA relationships without ID collisions.
