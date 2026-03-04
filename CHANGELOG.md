# Changelog

All notable changes to this project's SOP integration will be documented in this file.

---

## Applied Improvements

_SOP improvements applied via the lessons-learned feedback loop. Each entry maps to an atomic git commit and can be surgically reverted. See `process-templates/versioned-changelog.md` for the rollback protocol._

_No applied improvements yet. Entries will appear here as client projects feed improvements back to the SOP._

---

## Reverted Improvements

_Improvements that were rolled back after being applied. Kept for audit trail._

_No reverted improvements yet._

---

## Development History

_Bulk development entries from initial SOP creation and overhauls. These are NOT individually reversible._

## [2.0.0] — 2026-03-04

### Added — Review Enforcement (Workstream 1)
- `sop-integration-template.md` — Single integration steering file that pulls in all review prompts, process templates, and enforcement rules via `#[[file:...]]` reference chains. Replaces the previous multi-file steering approach.
- `hooks/review-requirements.json` — Hook that triggers Multi-Role Review on `requirements.md` creation
- `hooks/review-design.json` — Hook that triggers Multi-Role Review on `design.md` creation
- `hooks/review-tasks.json` — Hook that triggers Multi-Role Review on `tasks.md` creation
- `hooks/incremental-review-checkpoint.json` — Hook that runs incremental review, lessons learned check, and context checkpoint after each task execution
- `hooks/context-checkpoint-stop.json` — Hook that saves final context checkpoint on agent stop
- `prompts/multi-role-review-prompt-generic.md` — Project-agnostic multi-role review prompt with placeholder markers for customization

### Added — Self-Improvement Mechanism (Workstream 2)
- `hooks/lessons-learned-manual.json` — User-triggered hook for on-demand lessons learned review

### Added — SOP Protection (Workstream 3)
- `SOP-INTEGRATION-GUIDE.md` — Step-by-step guide for integrating the SOP into any project using the reference-only model

### Added — Crash Resilience (Workstream 5)
- `process-templates/context-checkpoint.md` — Context checkpoint protocol defining `session-context.md` format, incremental save protocol, and session resumption protocol

### Changed — MANDATORY Markers (Workstream 1)
- `process-templates/review-gate-protocol.md` — Added `[MANDATORY]` markers on gate decision steps and re-review after rejection; added `#[[file:...]]` cross-reference to thoroughness-bar.md
- `process-templates/requirements-design-tasks-cycle.md` — Added `[MANDATORY]` prefix to Dual-Perspective Review steps in all three phases; added `#[[file:...]]` cross-reference to review-gate-protocol.md
- `process-templates/thoroughness-bar.md` — Added `[MANDATORY]` notes to all thoroughness bar sections; changed "Ready for review gate" to "[MANDATORY] Ready for review gate"
- `process-templates/incremental-task-review.md` — Added `[MANDATORY]` prefix to self-review section; added `#[[file:...]]` cross-reference to context-checkpoint.md

### Changed — Hook-Based Architecture (Workstream 2)
- `.kiro/steering/sop-deferred-review.md` — Updated to document hook-based supplement; added `#[[file:...]]` reference to lessons-learned-feedback.md; added comparison table of hook vs. steering file mechanisms

### Changed — Manifest
- `sop-manifest.yaml` — Bumped to version 2.0.0; added hookTemplates section; added context-checkpoint.md and multi-role-review-prompt-generic.md; replaced old steering file entries with sop-integration-template.md

### Migration Notes
- Projects upgrading from v1.x should follow `SOP-INTEGRATION-GUIDE.md` Step 3 to remove old steering files (`dual-perspective-review.md`, `sop-deferred-review.md`) and replace them with the new single-reference approach
- The existing IPCE-specific `prompts/multi-role-review-prompt.md` is unchanged

## [1.0.0] - 2026-03-04

### Added
- Incorporated SOP v1.2.0 from `purohit-kiro-sop` repository
- `.kiro/steering/dual-perspective-review.md` — Auto-activating critic/cheerleader/reconciliation review protocol
- `.kiro/steering/sop-deferred-review.md` — Auto-activating deferred improvements review at session start
- 8 process templates in `process-templates/`:
  - `phased-workflow.md`, `bifurcated-extraction.md`, `review-gate-protocol.md`
  - `critic-driven-iteration.md`, `requirements-design-tasks-cycle.md`, `thoroughness-bar.md`
  - `incremental-task-review.md`, `lessons-learned-feedback.md`
- `deferred-improvements.md` — Deferred SOP improvements tracker
- `sop-manifest.yaml` — SOP version tracking and required files list

### Changed
- `prompts/review-requirements.md` — Replaced with SOP version (8 roles including Devil's Advocate, auto-implement default mode)
- `prompts/review-design.md` — Replaced with SOP version (8 roles including Devil's Advocate, auto-implement default mode)
- `prompts/review-tasks.md` — Replaced with SOP version (7 roles including Devil's Advocate, auto-implement default mode)
