# Copilot Instructions For fSpy

## Project Snapshot
- Stack: Electron + React + Redux + TypeScript (strict mode), built with Webpack.
- Entry points:
  - Main process: `src/main/index.ts`
  - Renderer process: `src/gui/index.tsx`
  - CLI path: `src/cli/cli.ts`
- Persisted project format: custom binary file via `src/gui/io/project-file.ts`.

## Build, Run, and Test Commands
- Install dependencies: `yarn`
- Build dev bundles: `yarn build-dev`
- Start GUI dev server: `yarn dev-server`
- Start Electron using built main process: `yarn electron-dev`
- Build tests bundle: `yarn build-test`
- Run tests: `yarn test`
- Build production bundles: `yarn build-dist`

## Architecture Guardrails
- Keep main/renderer concerns separate.
  - Main process owns menus, dialogs, window lifecycle, file-open events, and IPC wiring.
  - Renderer owns React UI, Redux state, image loading, and calibration interactions.
- Any new cross-process behavior should be introduced through typed IPC message classes in:
  - `src/main/ipc-messages.ts`
  - `src/gui/ipc-messages.ts`
- Maintain reducer/type/default symmetry.
  - When adding state fields, update matching files in `src/gui/types`, `src/gui/defaults`, and `src/gui/reducers`.
- Keep solver work deterministic and side-effect free where possible.
  - Solver logic is in `src/gui/solver/solver.ts` and utilities under `src/gui/solver/*`.

## High-Risk Areas (Treat With Extra Care)
- Project file serialization/deserialization (`src/gui/io/project-file.ts`).
  - Header format and offsets must remain compatible unless versioned intentionally.
- Recalculation + save-flag middleware (`src/gui/store/app-middleware.ts`).
  - Changes can easily create dispatch loops or stale state behavior.
- Action trigger lists in `src/gui/actions/index.ts`:
  - `actionTypesTriggeringRecalculation`
  - `actionTypesSettingNeedsSaveFlag`
  - If new user-edit actions are introduced, evaluate both lists.

## Coding Style and Compatibility
- Prefer existing style:
  - No semicolons.
  - `==` appears intentionally in several files; avoid broad style rewrites.
  - Preserve current module patterns (`import` plus occasional `require`) unless necessary.
- Avoid broad refactors in a single task.
- Keep changes scoped to the requested behavior.

## Expected Copilot Workflow For Code Changes
1. Read all touched interfaces/types/reducers before editing.
2. Implement minimal change in the correct process boundary.
3. Validate build/test impact with the smallest relevant command set.
4. If behavior is state-related, verify both:
   - Solver recalculation triggers.
   - Unsaved-changes signaling.
5. Add or update focused tests where practical.

## Test and Quality Notes
- Current test suite is minimal and includes placeholder tests.
- For non-trivial bug fixes or features, prefer adding targeted tests in `tests/gui` or `tests/main` over leaving coverage unchanged.
- Do not assume existing tests catch solver regressions.

## PR/Change Checklist
- [ ] Build succeeds for affected targets.
- [ ] IPC message contracts are mirrored on both sides when changed.
- [ ] New state fields have type/default/reducer wiring.
- [ ] Action trigger lists evaluated for recalculation/save semantics.
- [ ] Backward compatibility considered for `.fspy` project files.
