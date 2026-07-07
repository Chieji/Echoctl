## 2026-04-23 - State Isolation for High-Frequency Updates
**Learning:** High-frequency state updates (e.g., 100ms interval in a CLI simulation) in a large parent component trigger full-page re-renders, impacting FPS and performance. Isolating this state into a dedicated sub-component reduces re-renders of the parent from 50+ to 0 during the interaction.
**Action:** Always check for high-frequency state updates in large page components and extract them into isolated sub-components.

## 2026-07-07 - Formatting Bloat and Build Artifacts
**Learning:** Global formatting commands (e.g., `pnpm format`) can expand minified build artifacts (e.g., files in `assets/`, `dist/`, or `index.html`) into thousands of lines of unminified code, causing massive performance regressions and PR rejection.
**Action:** Only run formatting on modified source files or carefully verify `git status` and revert changes to build artifacts before submission.
