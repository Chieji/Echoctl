## 2026-04-23 - State Isolation for High-Frequency Updates
**Learning:** High-frequency state updates (e.g., 100ms interval in a CLI simulation) in a large parent component trigger full-page re-renders, impacting FPS and performance. Isolating this state into a dedicated sub-component reduces re-renders of the parent from 50+ to 0 during the interaction.
**Action:** Always check for high-frequency state updates in large page components and extract them into isolated sub-components.

## 2026-06-25 - [Lockfile Bloat from Environment Setup]
**Learning:** Running `pnpm install` to fix missing binary links or dependencies in the sandbox can significantly bloat `pnpm-lock.yaml` with unrelated packages, leading to PR rejection.
**Action:** Always use `git restore --staged pnpm-lock.yaml && git restore pnpm-lock.yaml` to revert unintentional lockfile changes before finalizing a PR.
