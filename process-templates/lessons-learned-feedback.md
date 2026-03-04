# Lessons Learned Feedback Loop

## Purpose

This template describes the mechanism for capturing lessons learned during project execution and feeding them back into the SOP. Without an explicit feedback loop, the SOP becomes a static document that never improves. This template makes SOP improvement a natural part of project work rather than a separate activity.

## How the Feedback Loop Works (End-to-End)

```
Project execution
    │
    ├── Lesson discovered during task/review/checkpoint
    │       │
    │       ▼
    │   [LESSON] tag logged in session log (immediate capture)
    │       │
    │       ▼
    │   Impact assessment at next pause point
    │       │
    │       ├── High/Medium impact
    │       │       │
    │       │       ▼
    │       │   Concrete SOP diff proposed to user
    │       │       │
    │       │       ├── Apply → Change SOP files, update CHANGELOG.md,
    │       │       │          commit and push to SOP repo
    │       │       │
    │       │       ├── Defer → Add to deferred-improvements.md
    │       │       │          with full context and D-number
    │       │       │
    │       │       └── Discard → Log rationale in session log
    │       │
    │       └── Low impact
    │               │
    │               ▼
    │           Add to deferred-improvements.md directly
    │
    ▼
Next project starts (or new session in SOP-referencing project)
    │
    ▼
sop-deferred-review.md steering file triggers
    │
    ▼
Deferred items surfaced to user
    │
    ├── Apply → Change SOP, move to "Applied Items Archive"
    ├── Defer again → Update "Last reviewed" date
    └── Discard → Move to "Discarded Items Archive"
```

## When to Capture Lessons

Lessons emerge at predictable moments during project execution:

| Trigger | What to Look For |
|---|---|
| **During task execution** | Design assumption was wrong, implementation was harder/easier than expected, a better pattern emerged, an edge case the design missed |
| **During incremental task review** | Critic found a recurring issue type, cheerleader identified a reusable pattern, downstream task adjustment was needed |
| **At phase checkpoints** | A process step was skipped because it wasn't useful, a missing process step would have caught an issue earlier, the thoroughness bar was too strict or too lenient for this artifact type |
| **At review gates** | A gate rejection revealed a systemic process gap, a gate approval felt premature (quality bar too low), a reviewer role was missing or unnecessary |
| **After a failure or rework** | Root cause was a process gap (not just a technical mistake), the same type of error has occurred before |
| **When onboarding to a new project** | SOP instructions were unclear or ambiguous, a process step assumed context that wasn't available, deferred improvements from prior projects are relevant |

## How to Capture

### Step 1: Tag the Lesson

When you encounter a lesson during any project activity, immediately log it in the active session log (or commit message if no session log exists) using the `[LESSON]` tag:

```
[LESSON] {timestamp}
Category: {process-gap | better-pattern | missing-template | thoroughness-adjustment | new-edge-case}
Context: {what you were doing when you discovered this}
Observation: {what you learned}
Suggested SOP change: {concrete change, or "needs investigation"}
```

Do NOT defer the capture — lessons fade quickly. Capture the raw observation immediately, even if the suggested change needs refinement later.

### Step 2: Assess Impact

At the next natural pause point (task completion, checkpoint, or end of session), review accumulated `[LESSON]` entries and assess each:

| Impact Level | Criteria | Action |
|---|---|---|
| **High** | Affects multiple projects, prevents a class of errors, or fixes a process that actively causes harm | Propose SOP diff immediately |
| **Medium** | Improves efficiency or clarity for future projects but doesn't prevent errors | Propose SOP diff at next checkpoint |
| **Low** | Nice-to-have improvement, cosmetic, or project-specific | Add to `deferred-improvements.md` with a D-number |

### Step 3: Propose a Concrete SOP Diff

For High and Medium impact lessons, produce a concrete diff — not a vague suggestion. The diff must specify:

```markdown
## SOP Change Proposal

**Source project**: {project name}
**Date**: {date}
**Lesson**: {the [LESSON] entry that triggered this}
**Impact**: High / Medium

### Files to Change

**File**: `{path-to-sop-file}`
**Change type**: Add / Modify / Delete
**Current content** (if modifying):
```
{exact current text}
```
**Proposed content**:
```
{exact replacement text}
```
**Rationale**: {why this change improves the SOP}
```

For new files (e.g., a new process template), provide the complete file content.

### Step 4: Apply / Defer / Discard

Present the proposed diff to the user with three options:

| Decision | When to Choose | What Happens |
|---|---|---|
| **Apply** | The change is clearly beneficial and well-tested by the current project's experience | Apply the diff to the SOP repo immediately. Update `CHANGELOG.md` with the improvement, source project, date, and rationale. Commit and push. |
| **Defer** | The change seems good but needs more evidence from additional projects, or the current project isn't the right time to validate it | Add to `deferred-improvements.md` with full context and a D-number. The entry will be surfaced automatically at the start of the next project via the `sop-deferred-review.md` steering file. |
| **Discard** | On reflection, the lesson is project-specific and doesn't generalize, or the current SOP is actually correct | Log the discard decision and rationale in the session log. Do not add to deferred-improvements.md. |

**Rule**: The user always decides. Kiro proposes, the user disposes. Never apply SOP changes without explicit user approval.

### Step 5: How Applied Changes Update the SOP

When the user approves "Apply":

1. **Edit the SOP file(s)**: Make the exact changes specified in the diff
2. **Update CHANGELOG.md**: Add a `CL-{number}` entry to the "Applied Improvements" section with commit SHA, source project, files changed, and description. Follow the format in `process-templates/versioned-changelog.md`.
3. **Bump sop-manifest.yaml version**: Patch bump for fixes, minor bump for new templates or significant changes
4. **Atomic commit**: ALL changes (SOP files + manifest + changelog) in a single commit with message format: `sop(CL-{number}): {short title} (Source: {project})`
5. **Record commit SHA**: Get the SHA via `git log -1 --format="%H %h"`, update the CL entry's `Commit` field, then `git commit --amend --no-edit`
6. **Update referencing projects**: If the change affects hook files that have been copied into other workspaces, note that those copies need refreshing (steering file references update automatically)

> **Rollback**: Every applied improvement can be surgically reverted later — even from the middle of the history — using `git revert <sha>`. See `process-templates/versioned-changelog.md` for the full rollback protocol.

### Step 6: How Deferred Items Get Surfaced and Resolved

Deferred items follow a lifecycle managed by `deferred-improvements.md` and the `sop-deferred-review.md` steering file:

1. **Created**: Lesson assessed as Low impact (or user chose "Defer" for Medium) → entry added to `deferred-improvements.md` with a D-number, full context, and affected SOP files
2. **Surfaced**: At the start of every new session in a project referencing the SOP, the `sop-deferred-review.md` steering file reads the file and presents relevant items
3. **Applied**: User approves → SOP files updated, CHANGELOG updated, entry moved from "Deferred Items" to "Applied Items Archive" section (not deleted — kept for audit trail)
4. **Re-deferred**: User defers again → "Last reviewed" date updated with current project name, entry stays in "Deferred Items"
5. **Discarded**: User decides it's not worth pursuing → entry moved to "Discarded Items Archive" with rationale

Items are **never deleted** — they move between sections for traceability. The "Deferred Items" section only contains active items awaiting review.

### Step 7: Staleness Check

If a deferred item has been re-deferred across 3 or more projects (visible from the "Last reviewed" history), flag it to the user:

> "D-{number} has been deferred across {N} projects. Should we apply it, discard it, or keep deferring?"

This prevents items from lingering indefinitely without a conscious decision.

## Integration with Other SOP Templates

| Template | How Lessons Feed In |
|---|---|
| `incremental-task-review.md` | The "Learnings" section of each task review is a natural source of `[LESSON]` entries |
| `thoroughness-bar.md` | Lessons about quality standards being too strict/lenient feed into thoroughness bar adjustments |
| `review-gate-protocol.md` | Gate rejections and near-misses feed into gate criteria refinements |
| `critic-driven-iteration.md` | Recurring critic findings suggest missing checklist items |
| `dual-perspective-review.md` | Reconciliation patterns that repeat across projects suggest protocol refinements |
| `phased-workflow.md` | Phase boundary issues feed into phase scoping guidance |

## Automation

| Mechanism | What It Does |
|---|---|
| `[LESSON]` tags in session logs | Capture point — raw observations logged immediately |
| `sop-deferred-review.md` steering file | Trigger point — surfaces deferred items at session start |
| `deferred-improvements.md` | Storage — active deferred items, applied archive, discarded archive |
| `CHANGELOG.md` | Audit trail — every applied change with source and rationale |
| `sop-manifest.yaml` version | Versioning — tracks SOP evolution |

## CHANGELOG Format

When applying an SOP improvement:

```markdown
## [version] — YYYY-MM-DD

### Changed
- `{file}`: {description of change} (Source: {project name}, Lesson: {brief lesson description})

### Added
- `{file}`: {description of new file} (Source: {project name})

### Removed
- `{file}`: {description and rationale} (Source: {project name})
```

## Template

```markdown
## Lessons Learned Review for [INSERT OBJECTIVES]

### Accumulated Lessons
| # | Category | Observation | Suggested Change | Impact |
|---|---|---|---|---|
| 1 | {category} | {observation} | {change} | High/Medium/Low |

### Proposed SOP Diffs
{one diff block per High/Medium item}

### Deferred Items
{Low impact items for deferred-improvements.md}

### Discarded
{Items reviewed and intentionally not applied, with rationale}
```

## Placeholders

- `[INSERT OBJECTIVES]` — The project objectives, for context on which lessons are project-specific vs. generalizable

## Cross-References

- `sop-deferred-review.md` (steering file) — Triggers deferred item review at session start
- `incremental-task-review.md` — Primary source of lessons during task execution
- `thoroughness-bar.md` — Target for quality standard adjustments
- `review-gate-protocol.md` — Target for gate criteria refinements
- `phased-workflow.md` — Target for phase scoping improvements
- `deferred-improvements.md` — Storage for deferred items with lifecycle management
- `CHANGELOG.md` — Record of applied improvements with git commit traceability
- `versioned-changelog.md` — Atomic commit protocol and surgical rollback instructions
