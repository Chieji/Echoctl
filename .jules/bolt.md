## 2026-04-23 - State Isolation for High-Frequency Updates
**Learning:** High-frequency state updates (e.g., 100ms interval in a CLI simulation) in a large parent component trigger full-page re-renders, impacting FPS and performance. Isolating this state into a dedicated sub-component reduces re-renders of the parent from 50+ to 0 during the interaction.
**Action:** Always check for high-frequency state updates in large page components and extract them into isolated sub-components.

## 2026-06-15 - State Isolation for Global UI Elements
**Learning:** Global UI elements (like a sticky Header) that manage their own state (mobile menu, theme toggle) can trigger unnecessary re-renders of the entire page if kept in the same component. Isolating these into dedicated components prevents this "leakage" of state updates.
**Action:** Extract global UI elements with internal state into isolated components to protect the main page from redundant re-renders.
