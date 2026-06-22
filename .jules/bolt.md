## 2026-04-23 - State Isolation for High-Frequency Updates
**Learning:** High-frequency state updates (e.g., 100ms interval in a CLI simulation) in a large parent component trigger full-page re-renders, impacting FPS and performance. Isolating this state into a dedicated sub-component reduces re-renders of the parent from 50+ to 0 during the interaction.
**Action:** Always check for high-frequency state updates in large page components and extract them into isolated sub-components.

## 2026-04-23 - State Isolation and Page Memoization
**Learning:** Isolating the Header component and its associated state (mobile menu, theme toggle) from the main Home page prevents unnecessary full-page re-renders during common interactions. Toggling the mobile menu now results in 0 Home re-renders, and the high-frequency CLI simulation (isolated in a previous step) remains efficient.
**Action:** Always extract sticky or global UI elements with internal state into sub-components and wrap major page components in React.memo to minimize the impact of context updates or sibling state changes.
