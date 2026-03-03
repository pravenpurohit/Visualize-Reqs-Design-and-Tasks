# Changelog

All notable changes to this project's SOP integration will be documented in this file.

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
