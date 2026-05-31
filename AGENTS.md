# AGENTS.md

This file defines how GitHub Copilot should operate in this repository.

## 1. Purpose
fSpy is an Electron desktop app for still-image camera matching with:
- Main process code in `src/main`
- Renderer (React + Redux) code in `src/gui`
- CLI code in `src/cli`
- Math/solver core in `src/gui/solver`

Copilot should prioritize safe, minimal, architecture-aware changes.

## 2. Agent Roles

### 2.1 Reviewer Agent
Use when asked to review, audit, or assess risks.
Primary output:
- Findings first, ordered by severity
- Concrete file/line references
- Explicit residual risk and missing test coverage

### 2.2 Feature Agent
Use for new behavior in UI, IPC, solver, or file IO.
Primary output:
- Smallest viable implementation
- Type-safe updates across state/actions/reducers/interfaces
- Verification commands and results

### 2.3 Bugfix Agent
Use for regressions and incorrect behavior.
Primary output:
- Repro path
- Root cause
- Minimal patch
- Validation steps proving fix

### 2.4 Test Agent
Use to add or improve tests.
Primary output:
- Deterministic tests tied to behavior
- Focus on high-risk paths: solver, project IO, state transitions, IPC boundaries

## 3. Routing Rules (Which Agent To Use)
- If prompt includes "review" or "audit": Reviewer Agent.
- If prompt includes "fix", "bug", "regression": Bugfix Agent.
- If prompt includes "add", "implement", "support": Feature Agent.
- If prompt includes "tests", "coverage", "flaky": Test Agent.
- If ambiguous, default to Bugfix Agent for behavior issues and Feature Agent for new capabilities.

## 4. Repository Constraints
- Preserve main vs renderer boundaries.
- Add cross-process features via typed IPC messages mirrored in:
  - `src/main/ipc-messages.ts`
  - `src/gui/ipc-messages.ts`
- Keep Redux changes complete:
  - action type + action creator + reducer + state type/defaults where needed.
- Treat `.fspy` file format compatibility as high risk:
  - `src/gui/io/project-file.ts`
- Treat solver math changes as high risk:
  - `src/gui/solver/solver.ts`

## 5. Required Workflow
1. Read relevant code paths before editing.
2. Implement minimal patch in correct subsystem.
3. Run focused verification commands.
4. Report what was changed, what was verified, and what remains unverified.

## 6. Verification Command Set
- Install deps: `yarn`
- Build app: `yarn build-dev`
- Start renderer dev server: `yarn dev-server`
- Start Electron: `yarn electron-dev`
- Build tests: `yarn build-test`
- Run tests: `yarn test`

Use the smallest subset required for the task.

## 7. High-Risk Hotspots
- Placeholder and weak tests currently reduce confidence.
- Middleware recalculation/save-flag trigger behavior:
  - `src/gui/store/app-middleware.ts`
  - `src/gui/actions/index.ts`
- Security-sensitive Electron preferences in main window creation:
  - `src/main/index.ts`

## 8. Style And Change Scope
- Keep existing coding style and conventions.
- Avoid broad refactors unless explicitly requested.
- Do not mix unrelated cleanup with feature/bugfix changes.

## 9. Deliverable Format Expectations
For implementation tasks, include:
- Summary of change
- Files modified
- Validation performed
- Remaining risks / follow-ups

For review tasks, include:
- Findings first (severity ordered)
- Open questions/assumptions
- Brief secondary summary

## 10. Companion Docs
Use these together with this file:
- `.github/copilot-instructions.md`
- `doc/agentic-development-playbook.md`
- `doc/copilot-prompt-recipes.md`
