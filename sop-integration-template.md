---
inclusion: auto
description: >
  SOP Integration — the single entry point for the full SOP methodology. Pulls in all
  review prompts, process templates, and enforcement rules from the SOP repository via
  #[[file:...]] references. Projects reference this file from their .kiro/steering/
  directory; updating this file automatically updates all referencing projects.
globs:
  - "**/*"
---

# SOP Integration

## File References — Review Prompts

#[[file:<sop-repo-path>/prompts/review-requirements.md]]
#[[file:<sop-repo-path>/prompts/review-design.md]]
#[[file:<sop-repo-path>/prompts/review-tasks.md]]
#[[file:<sop-repo-path>/prompts/multi-role-review-prompt-generic.md]]

## File References — Process Templates

#[[file:<sop-repo-path>/process-templates/requirements-design-tasks-cycle.md]]
#[[file:<sop-repo-path>/process-templates/thoroughness-bar.md]]
#[[file:<sop-repo-path>/process-templates/review-gate-protocol.md]]
#[[file:<sop-repo-path>/process-templates/incremental-task-review.md]]
#[[file:<sop-repo-path>/process-templates/lessons-learned-feedback.md]]
#[[file:<sop-repo-path>/process-templates/context-checkpoint.md]]
#[[file:<sop-repo-path>/process-templates/versioned-changelog.md]]

---

## [MANDATORY] Review Enforcement Rules

The following rules are NON-NEGOTIABLE. The agent MUST follow them for every spec-driven
development cycle. Skipping any step is a process violation.

### [MANDATORY] Dual-Perspective Review

Before presenting ANY `requirements.md`, `design.md`, or `tasks.md` to the user:

1. **Critic pass**: Adopt the mindset of a skeptical reviewer. Evaluate scope, specificity,
   feasibility, completeness, consistency, risk, and user context. Produce numbered findings.
2. **Cheerleader pass**: Adopt the mindset of an enthusiastic advocate. Evaluate strengths,
   novel approaches, user alignment, future-proofing, and simplicity. Produce numbered findings.
3. **Reconciliation**: Compare findings. For each critic item — is it real or overcautious?
   For each cheerleader item — does it survive scrutiny? Produce a "changes I'm making" list.
4. Apply reconciliation changes to the artifact.
5. Log reconciliation changes with `[DUAL-REVIEW]` tag and timestamp.

You MUST NOT present a spec artifact to the user without completing this review.

### [MANDATORY] Multi-Role Review

After EACH spec phase completes (requirements, design, or tasks):

1. Run the full Multi-Role Review using the appropriate review prompt:
   - Requirements phase → `prompts/review-requirements.md`
   - Design phase → `prompts/review-design.md`
   - Tasks phase → `prompts/review-tasks.md`
2. Execute ALL non-optional roles in the specified order.
3. For each role: present recommendations, implement them immediately (auto-implement mode
   unless user requests approval-gated mode), then proceed to the next role.
4. Incorporate review feedback iteratively — each role reviews the artifact as improved by
   previous roles.
5. After all roles complete, present the improved artifact to the user for approval.

You MUST NOT transition to the next spec phase without completing Multi-Role Review.

### [MANDATORY] Review Gates

Phase transitions are gated. The agent MUST NOT proceed past a gate without completing
BOTH Dual-Perspective Review AND Multi-Role Review on the current phase artifact.

| Gate | Transition | Blocked Until |
|---|---|---|
| G1 | Requirements → Design | Dual-Perspective + Multi-Role reviews complete on requirements.md |
| G2 | Design → Tasks | Dual-Perspective + Multi-Role reviews complete on design.md |
| G3 | Tasks → Implementation | Dual-Perspective + Multi-Role reviews complete on tasks.md |

If you are uncertain whether a review was completed, re-run it. False positives (re-running
a completed review) are acceptable; false negatives (skipping a review) are not.

---

## [MANDATORY] Session Resumption Protocol

At the start of every new session:

1. Check for `session-context.md` files in active spec directories
   (`.kiro/specs/*/session-context.md`).
2. IF found: Read the checkpoint. Present a concise summary to the user including: current task,
   completed work count, pending work count, and any open questions. Offer to resume.
3. IF user accepts: Load the checkpoint context and continue from the last saved state.
   Pick up at the next pending task.
4. IF user declines: Start a fresh session. Offer to delete or archive the stale checkpoint file.
5. IF not found: Proceed normally without mentioning checkpoints.

---

## Lessons Learned Protocol

At any point during a session, if you observe a process improvement opportunity:

1. **Capture immediately**: Log with a `[LESSON]` tag in the session context:
   ```
   [LESSON] {timestamp}
   Category: {process-gap | better-pattern | missing-template | thoroughness-adjustment | new-edge-case}
   Context: {what you were doing}
   Observation: {what you learned}
   Suggested SOP change: {concrete change, or "needs investigation"}
   ```

2. **Assess impact** at the next natural pause (task completion, checkpoint):
   - **High**: Affects multiple projects, prevents a class of errors → propose SOP_Diff immediately
   - **Medium**: Improves efficiency/clarity → propose SOP_Diff at next checkpoint
   - **Low**: Nice-to-have → add to `deferred-improvements.md` with D-number

3. **Propose concrete SOP_Diff** for High/Medium items:
   - Specify exact file path, current content (if modifying), proposed content, and rationale
   - Present to user with three options: **Apply** / **Defer** / **Discard**

4. **Apply workflow**:
   - **Apply**: Modify SOP files, update CHANGELOG.md, bump sop-manifest.yaml version, commit
   - **Defer**: Add to deferred-improvements.md with D-number, full context, affected files
   - **Discard**: Log discard decision and rationale in session log

5. **NEVER** apply SOP changes without explicit user approval.

---

## Deferred Improvements Review

At the start of every new session, check `deferred-improvements.md` in the SOP repo:

- If deferred items exist in the "Deferred Items" section: present relevant items to the user
  and offer to review (apply/defer/discard each).
- If no items or file doesn't exist: proceed silently.
- This check runs ONCE per session at the start. Do not re-trigger mid-session.

See `process-templates/lessons-learned-feedback.md` for the full feedback loop protocol.
