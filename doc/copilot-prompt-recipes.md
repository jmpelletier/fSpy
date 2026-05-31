# Copilot Prompt Recipes For fSpy

Use these as starter prompts for future agentic sessions.

## 1) Bug Fix (State + UI)
"Investigate and fix [bug description].
Trace through action creator, reducer, middleware, and UI container/component paths.
Keep changes minimal.
Run only relevant build/test commands.
Report root cause, changed files, and residual risks."

## 2) IPC Feature Addition
"Add support for [new feature] across Electron main and renderer.
Define typed IPC messages, wire sender and receiver, and update UI behavior.
Do not add unrelated refactors.
List manual test steps for macOS/Linux/Windows behavior where applicable."

## 3) Solver Robustness Improvement
"Improve numerical robustness around [solver scenario].
Preserve current output semantics when inputs are valid.
Add targeted tests or fixture checks that fail before and pass after.
Explain any epsilon/constants introduced."

## 4) Project File Compatibility Change
"Implement a backward-compatible update to `.fspy` file handling for [requirement].
If format changes, version the format and add compatibility handling.
Add tests for old + new version loading and a save/load roundtrip."

## 5) Test Debt Reduction
"Replace placeholder tests under tests/gui and tests/main with meaningful coverage.
Prioritize high-risk paths: project IO, middleware save flags, solver outputs.
Keep tests deterministic and explain fixture choice."

## 6) Refactor Safety Check
"Before refactoring [module], map public interfaces and side effects.
Propose a minimal refactor plan first, then implement only step 1.
Confirm behavior parity with targeted tests/manual checks."

## 7) Triage Pass
"Run a code-health triage over TODO/FIXME hotspots in solver, IO, and middleware.
Rank issues by impact and implementation complexity.
Produce a phased backlog with quick wins first."

## 8) Release Readiness Pass
"Perform a release-readiness review for this repository.
Check build scripts, dist path assumptions, menu behavior, file associations, and test reliability.
Output blocker/non-blocker issues with file/line references and suggested fixes."
