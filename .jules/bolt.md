## 2026-04-23 - State Isolation for High-Frequency Updates
**Learning:** High-frequency state updates (e.g., 100ms interval in a CLI simulation) in a large parent component trigger full-page re-renders, impacting FPS and performance. Isolating this state into a dedicated sub-component reduces re-renders of the parent from 50+ to 0 during the interaction.
**Action:** Always check for high-frequency state updates in large page components and extract them into isolated sub-components.

## 2026-04-24 - Global UI State Isolation & Lockfile Hygiene
**Learning:** Extracting global UI elements like the Header into dedicated components isolates their internal state (e.g., mobile menu toggles) and context consumption (e.g., `useTheme`) from the main page. This, combined with `React.memo`, prevents expensive full-page re-renders during common interactions. Also, environment-specific `pnpm install` can bloat `pnpm-lock.yaml` with unused dependencies; these must be reverted before PR submission.
**Action:** Isolate global UI state to sub-components and always verify lockfile changes against `package.json` updates.
