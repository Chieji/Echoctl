## 2026-04-23 - State Isolation for High-Frequency Updates
**Learning:** High-frequency state updates (e.g., 100ms interval in a CLI simulation) in a large parent component trigger full-page re-renders, impacting FPS and performance. Isolating this state into a dedicated sub-component reduces re-renders of the parent from 50+ to 0 during the interaction.
**Action:** Always check for high-frequency state updates in large page components and extract them into isolated sub-components.

## 2026-06-20 - Context and UI State Isolation
**Learning:** Consuming a frequently-changed context (e.g., Theme) or managing high-interaction UI state (e.g., mobile menu) in a large page component causes unnecessary re-renders of the entire page content. Extracting these into a dedicated component isolates the state and keeps the main page stable.
**Action:** Move global UI state and context consumption into leaf components or dedicated layout components.
