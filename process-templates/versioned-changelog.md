# Versioned Change Log with Surgical Rollback

## Purpose

This template defines how SOP improvements from the lessons-learned feedback loop are recorded in `CHANGELOG.md` with git commit traceability, enabling surgical rollback of any individual change — even from the middle of the history — without affecting other improvements.

## Scope

This protocol applies ONLY to SOP improvements originating from the feedback loop (lessons learned from client projects). It does NOT apply to initial SOP development or bulk refactoring work.

## Core Principles

1. **One improvement = one commit**: Every SOP change applied via the feedback loop gets its own atomic git commit
2. **Every entry has a commit SHA**: The change log entry records the exact commit hash
3. **Reversible by default**: Any entry can be surgically reverted via `git revert <sha>` without affecting other changes
4. **Audit trail preserved**: Reverted entries move to a "Reverted" section (not deleted) with the revert commit SHA

## Change Log Entry Format

When applying an SOP improvement from the feedback loop, add an entry to `CHANGELOG.md` using this format:

```markdown
### CL-{number}: {short title}
- **Date**: {YYYY-MM-DD}
- **Commit**: `{short-sha}` ({full-sha})
- **Source**: {project name} — {lesson reference or D-number}
- **Impact**: High / Medium
- **Files changed**: {comma-separated list of changed files}
- **Description**: {one-paragraph description of what changed and why}
- **Rollback**: `git revert {full-sha}` — safe to revert independently
```

## How to Apply an SOP Improvement (Step-by-Step)

When the user approves "Apply" on a lessons-learned SOP_Diff:

### Step 1: Make the SOP file changes
Apply the exact diff specified in the SOP_Diff proposal.

### Step 2: Bump the version
- Patch bump (`x.y.Z+1`) for fixes and small adjustments
- Minor bump (`x.Y+1.0`) for new templates, significant process changes, or new roles

Update `sop-manifest.yaml` version field.

### Step 3: Add the change log entry
Add a new `CL-{number}` entry to the "Applied Improvements" section of `CHANGELOG.md`.
Use the next sequential CL number. Leave the `Commit` field as `pending` temporarily.

### Step 4: Atomic commit
Commit ALL changes (SOP files + manifest + changelog) in a single commit:
```bash
git add -A
git commit -m "sop(CL-{number}): {short title} (Source: {project})"
```

### Step 5: Record the commit SHA
Get the commit SHA and update the change log entry:
```bash
git log -1 --format="%H %h"
```
Update the `Commit` field in the CL entry with the actual SHA, then amend:
```bash
git add CHANGELOG.md
git commit --amend --no-edit
```

### Step 6: Verify rollback safety
Confirm the commit is atomic (only contains this one improvement's changes):
```bash
git show --stat HEAD
```
The listed files should match the "Files changed" field in the CL entry.

## How to Roll Back a Specific Change

When the user wants to undo a specific SOP improvement (even from the middle of the history):

### Step 1: Identify the entry
Find the `CL-{number}` entry in `CHANGELOG.md`. Note the full commit SHA.

### Step 2: Verify the revert is safe
```bash
git log --oneline {sha}..HEAD
```
This shows all commits after the target. If the target commit's files were modified by later commits, the revert may have conflicts. If so, warn the user.

### Step 3: Revert the commit
```bash
git revert {full-sha} --no-edit
```
This creates a NEW commit that undoes the original, preserving full history.

### Step 4: Update the change log
Move the CL entry from "Applied Improvements" to "Reverted Improvements" section.
Add revert metadata:
```markdown
- **Reverted**: {YYYY-MM-DD}
- **Revert commit**: `{revert-short-sha}` ({revert-full-sha})
- **Reason**: {user-provided reason for rollback}
```

### Step 5: Bump version
Patch bump the version in `sop-manifest.yaml`.

### Step 6: Amend the revert commit
```bash
git add CHANGELOG.md sop-manifest.yaml
git commit --amend --no-edit
```

## How to Roll Back Multiple Non-Adjacent Changes

If the user wants to undo changes CL-3 and CL-7 but keep CL-4, CL-5, CL-6:

1. Revert in reverse chronological order (CL-7 first, then CL-3) to minimize conflicts
2. Each revert is its own commit
3. Update the change log for each reverted entry

## Conflict Resolution During Revert

If `git revert` produces conflicts (because a later change modified the same files):

1. **Inform the user**: "CL-{number} conflicts with later changes. The affected files are: {list}"
2. **Show the conflict**: Present the conflicting sections
3. **Offer options**:
   - Resolve manually (agent proposes resolution, user approves)
   - Revert the conflicting later change first, then revert the target
   - Abort the revert

## CHANGELOG.md Structure

The change log should have these sections (in order):

```markdown
# Changelog

## Development History
{Manual entries from initial SOP development — v1.0.0, v2.0.0, etc.}
{These are NOT individually reversible — they represent bulk development work.}

## Applied Improvements
{CL-numbered entries from the feedback loop — each individually reversible.}

## Reverted Improvements
{CL entries that were rolled back, with revert metadata. Kept for audit trail.}
```

## Integration with Lessons Learned Feedback Loop

This protocol extends Step 5 of `process-templates/lessons-learned-feedback.md` ("How Applied Changes Update the SOP"). When the user approves "Apply":

1. Follow the existing Step 5 instructions (edit files, update changelog, bump version)
2. ADDITIONALLY follow this template's Steps 3-6 (CL entry, atomic commit, record SHA, verify)

The key addition is: **atomic commits** and **SHA recording** — which the original feedback loop didn't enforce.

## Cross-References

- `process-templates/lessons-learned-feedback.md` — The feedback loop that generates SOP improvements
- `CHANGELOG.md` — Where entries are recorded
- `sop-manifest.yaml` — Version tracking
- `deferred-improvements.md` — Source of deferred items that may become applied improvements
