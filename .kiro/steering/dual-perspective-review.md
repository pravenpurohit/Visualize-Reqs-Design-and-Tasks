---
inclusion: auto
description: >
  Dual-Perspective Review Protocol — automatically applies critic/cheerleader/reconciliation
  review to every significant artifact before presenting it to the user. Produces improved
  artifacts transparently; logs reconciliation changes for audit purposes.
globs:
  - "**/*"
---

# Dual-Perspective Review Protocol

## Purpose

This protocol ensures every significant artifact (requirements, designs, task plans, prompts,
documentation) undergoes a structured self-review before being presented to the user. It catches
blind spots, scope creep, vagueness, and missing considerations without requiring the user to
explicitly ask for a review each time.

This is a reusable protocol for any Kiro project that references the SOP repository. It is
project-agnostic — no project-specific assumptions are embedded here.

## When to Apply

Apply this protocol **automatically** before presenting any of the following to the user:

- A completed requirements document or significant update
- A completed design document or significant update
- A completed task list or significant update
- A refined or rewritten prompt
- Any document that will drive implementation decisions
- Any artifact that the user will approve or reject as a gate

**Do NOT apply to:**

- Minor edits (typo fixes, formatting)
- Status updates or progress reports
- Direct answers to factual questions
- Context snapshots or state files
- Code-only changes with no accompanying documentation artifact

## The Protocol (3 Steps)

### Step 1: Critic Review

Adopt the mindset of a skeptical, experienced reviewer who has seen projects fail. For each
artifact, evaluate:

1. **Scope**: Is this trying to do too much? Are there items that should be deferred or phased?
2. **Specificity**: Are there vague phrases like "research and decide" or "as appropriate"? Each
   one is a potential implementation blocker.
3. **Feasibility**: Can each item actually be implemented? Are there hidden dependencies or
   prerequisites?
4. **Completeness**: What's missing? What questions would a new person ask?
5. **Consistency**: Do sections contradict each other? Are terms used consistently?
6. **Risk**: What could go wrong? What's the worst-case scenario for each major decision?
7. **User context**: Does this match the user's actual situation and constraints (working style,
   technical level, tooling preferences, team size)?

Produce a numbered list of findings (aim for 5–15 items).

### Step 2: Cheerleader Review

Adopt the mindset of an enthusiastic advocate who sees the potential. For each artifact, evaluate:

1. **Strengths**: What's well-designed? What decisions are particularly good?
2. **Novel approaches**: What's creative or non-obvious?
3. **User alignment**: Where does this particularly well serve the user's needs?
4. **Future-proofing**: What decisions will pay dividends later?
5. **Simplicity**: Where has complexity been appropriately avoided?

Produce a numbered list of findings (aim for 5–10 items).

### Step 3: Reconciliation

Compare critic and cheerleader findings:

1. For each critic finding: Is it a real problem or overcautious? If real, what's the fix?
2. For each cheerleader finding: Is it genuinely strong or just optimistic? Does it survive the
   critic's scrutiny?
3. Produce a short **"changes I'm making"** list — only items where the critic identified a real
   issue with a clear fix.
4. Apply the changes to the artifact.

## Output Behavior

### Default Mode (Transparent)

The user does **NOT** see the raw critic/cheerleader reviews. They see only the improved artifact.
The protocol is invisible — it just makes the output better.

The reconciliation **"changes I'm making"** list SHALL be logged for audit purposes:

- **When running in a toolkit instance context** (i.e., an active instance with a `session-log.md`):
  Append the reconciliation changes to the active instance's `session-log.md` with a
  `[DUAL-REVIEW]` tag and timestamp.

- **When running in other project contexts** (no toolkit instance):
  Include the reconciliation changes in the next commit message or the project's session log if
  one exists. If neither is available, retain the changes internally for the current session.

### Explicit Review Mode

If the user explicitly asks for a review (e.g., "review this as a critic", "show me the
dual-perspective review", "run the review protocol and show me"), then show the **full**
critic/cheerleader/reconciliation output as part of the response. This includes:

1. The complete numbered critic findings
2. The complete numbered cheerleader findings
3. The reconciliation analysis (which critic items are real, which cheerleader items survive)
4. The "changes I'm making" list
5. The improved artifact

## Logging Format

When logging reconciliation changes, use this format:

```
## [DUAL-REVIEW] {timestamp}
**Artifact:** {artifact name or path}
**Changes made:**
- {change 1}: {brief rationale}
- {change 2}: {brief rationale}
- ...
```

## Integration Notes

- This protocol is encoded as an auto-activating Kiro steering file. Any project that includes
  this file in its `.kiro/steering/` directory (or references the SOP repo) gets automatic
  dual-perspective review on all significant artifacts.
- The protocol complements but does not replace the Multi-Role Review protocol, which is
  triggered on-demand for deeper, role-specific analysis.
- When both protocols are requested on the same artifact, run the Dual-Perspective Review first,
  then pass the improved artifact to the Multi-Role Review.
