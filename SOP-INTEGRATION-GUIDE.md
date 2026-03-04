# SOP Integration Guide

This guide explains how to integrate the SOP methodology into any Kiro project. The integration creates a reference-only link — the SOP repo remains private and its content is never copied into the target project (except for hook files, which Kiro requires locally).

## Prerequisites

- The SOP repository is cloned locally on your machine
- You know the absolute filesystem path to the SOP repo (e.g., `/Users/you/repos/my-kiro-sop`)
- The target project has a `.kiro/` directory (Kiro creates this automatically)

## Step 1: Create the Project Steering File

Create a file at `.kiro/steering/sop-integration.md` in your target project with the following content:

```markdown
---
inclusion: auto
description: >
  References the SOP integration template from the private SOP repository.
  All SOP methodology, review prompts, and process templates are pulled in
  via the referenced file.
globs:
  - "**/*"
---

# SOP Integration

#[[file:/YOUR/ABSOLUTE/PATH/TO/SOP-REPO/sop-integration-template.md]]
```

Replace `/YOUR/ABSOLUTE/PATH/TO/SOP-REPO` with the actual absolute path to your SOP repository.

**Important**: This file contains ONLY the `#[[file:...]]` reference and metadata. No SOP content is duplicated in the project.

## Step 2: Copy Hook Templates

Copy all hook JSON files from the SOP repo's `hooks/` directory into your project's `.kiro/hooks/` directory:

```bash
mkdir -p <project-path>/.kiro/hooks
cp <sop-repo-path>/hooks/*.json <project-path>/.kiro/hooks/
```

This copies the following hooks:
- `review-requirements.json` — triggers Multi-Role Review on requirements.md creation
- `review-design.json` — triggers Multi-Role Review on design.md creation
- `review-tasks.json` — triggers Multi-Role Review on tasks.md creation
- `incremental-review-checkpoint.json` — runs incremental review + lessons learned + checkpoint after each task
- `context-checkpoint-stop.json` — saves final context checkpoint on agent stop
- `lessons-learned-manual.json` — user-triggered on-demand lessons learned review

**Why hooks are copied, not referenced**: Kiro loads hooks from the project's `.kiro/hooks/` directory only. Unlike steering files (which support `#[[file:...]]` references to external files), hooks must be local.

## Step 3: Remove Old Steering Files (if upgrading from v1.x)

If the project has existing SOP steering files from a previous version, remove them — their functionality is now included in the integration template:

```bash
rm <project-path>/.kiro/steering/dual-perspective-review.md
rm <project-path>/.kiro/steering/sop-deferred-review.md
```

These files are no longer needed because:
- Dual-Perspective Review protocol is now in `sop-integration-template.md`
- Deferred improvements review is now in `sop-integration-template.md`

## Step 4: Verify Integration

### Verification Checklist

- [ ] `.kiro/steering/sop-integration.md` exists and contains the correct SOP repo path
- [ ] The `#[[file:...]]` reference in the steering file points to a valid path (the SOP repo exists at that location)
- [ ] `.kiro/hooks/review-requirements.json` exists and is valid JSON
- [ ] `.kiro/hooks/review-design.json` exists and is valid JSON
- [ ] `.kiro/hooks/review-tasks.json` exists and is valid JSON
- [ ] `.kiro/hooks/incremental-review-checkpoint.json` exists and is valid JSON
- [ ] `.kiro/hooks/context-checkpoint-stop.json` exists and is valid JSON
- [ ] `.kiro/hooks/lessons-learned-manual.json` exists and is valid JSON
- [ ] No old SOP steering files remain in `.kiro/steering/` (except `sop-integration.md`)

### Quick Validation Test

Start a new Kiro session in the project. The agent should:
1. Check for `session-context.md` (session resumption protocol)
2. Check for deferred improvements (deferred review protocol)
3. When you create a spec, the review hooks should fire automatically

## Updating When SOP Repo Changes

When the SOP repository is updated:

1. **Steering file references update automatically** — they point to the SOP repo via `#[[file:...]]`, so any changes to the referenced files are picked up immediately.

2. **Re-copy hooks** — hook files are local copies, so they need to be refreshed:
   ```bash
   cp <sop-repo-path>/hooks/*.json <project-path>/.kiro/hooks/
   ```

3. **Verify references still resolve** — if files were renamed or moved in the SOP repo, the steering file references may break. Check that the `sop-integration-template.md` path is still valid.

## Files Referenced (not copied)

These files live in the SOP repo and are pulled in via `#[[file:...]]` chains. They update automatically when the SOP repo changes:

- `sop-integration-template.md` — the main integration template
- `prompts/review-requirements.md` — requirements review protocol
- `prompts/review-design.md` — design review protocol
- `prompts/review-tasks.md` — tasks review protocol
- `prompts/multi-role-review-prompt-generic.md` — generic multi-role review prompt
- `process-templates/requirements-design-tasks-cycle.md` — spec-driven development cycle
- `process-templates/thoroughness-bar.md` — quality standards
- `process-templates/review-gate-protocol.md` — review gate protocol
- `process-templates/incremental-task-review.md` — incremental task review
- `process-templates/lessons-learned-feedback.md` — lessons learned feedback loop
- `process-templates/context-checkpoint.md` — context checkpoint protocol

## Files Copied

These files are copied into the target project because Kiro requires them locally:

- `hooks/review-requirements.json`
- `hooks/review-design.json`
- `hooks/review-tasks.json`
- `hooks/incremental-review-checkpoint.json`
- `hooks/context-checkpoint-stop.json`
- `hooks/lessons-learned-manual.json`
