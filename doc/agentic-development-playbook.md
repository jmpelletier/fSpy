# Agentic Development Playbook (fSpy)

This document is a practical guide for using GitHub Copilot in agentic mode on this repository.

## 1) What This Repository Is
fSpy is an Electron desktop application for camera matching from still images.

Core subsystems:
- Electron main process: window/menu lifecycle, native dialogs, file-open handling.
- Renderer app: React + Redux UI and state management.
- Solver engine: vanishing-point and camera-parameter math.
- Project IO: custom `.fspy` binary file format.
- CLI mode: camera solving without GUI image pixels.

## 2) System Map
- Main process:
  - `src/main/index.ts`
  - `src/main/app-menu-manager.ts`
- Renderer app:
  - `src/gui/App.tsx`
  - `src/gui/actions/index.ts`
  - `src/gui/reducers/*`
  - `src/gui/store/*`
- Solver:
  - `src/gui/solver/solver.ts`
  - `src/gui/solver/math-util.ts`
- Project file handling:
  - `src/gui/io/project-file.ts`
- CLI:
  - `src/cli/cli.ts`
- Tests:
  - `tests/gui/*`
  - `tests/main/*`

## 3) Agentic Task Types That Fit This Repo
Best fit:
- Bug fixes in UI-state/reducer/action wiring.
- IPC message additions between main and renderer.
- Solver guardrails, numeric robustness improvements, and result formatting fixes.
- Project format migration/versioning improvements.
- Test hardening and replacement of placeholders.

Moderate fit:
- Build pipeline cleanup (Webpack/test bundle scripts).
- Linting/type strictness modernization (incremental only).

## 4) Operational Workflow For Copilot Agents
1. Scope the change boundary first: main vs renderer vs solver vs IO.
2. Trace state and side effects:
   - Action type
   - Reducer updates
   - Middleware reactions
   - IPC emission/reception if present
3. Implement smallest safe patch.
4. Verify with narrow commands first, then broader if needed.
5. Summarize risks introduced and follow-up tests still needed.

## 5) Repository-Specific Risk Register
1. Binary project file compatibility:
   - `src/gui/io/project-file.ts`
   - Header layout and offsets are hard-coded.
2. Middleware dispatch behavior:
   - `src/gui/store/app-middleware.ts`
   - Dispatches are coupled to global `store` import.
3. Solver edge cases:
   - `src/gui/solver/solver.ts`
   - Several TODOs around principal-point handling and epsilon usage.
4. Thin tests:
   - Existing tests are placeholders; regression risk is high.

## 6) High-Value Backlog For Agentic Iteration
1. Replace placeholder tests with meaningful smoke tests.
2. Add solver regression fixtures from `test_data/*.fspy` to lock camera outputs.
3. Add project-file roundtrip tests for save/load compatibility.
4. Introduce focused integration test for unsaved-changes behavior.
5. Add checks for action trigger list completeness when new actions are added.

## 7) Suggested Definition Of Done For Agentic PRs
- Change is confined to intended subsystem(s).
- Any new action behavior is reflected in middleware trigger arrays if needed.
- User-visible state changes are reproducible via test or clear manual repro steps.
- No unintentional `.fspy` compatibility break.
- Build and tests for affected targets are run or explicitly documented as not run.

## 8) Notes For Future Modernization
- The stack is intentionally stable/legacy (Electron 8 + React 16 era).
- Prefer incremental modernization over broad migrations in a single PR.
- If introducing modern patterns, isolate to one area and keep behavior identical.
