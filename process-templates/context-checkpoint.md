# Context Checkpoint Protocol

## Purpose

This template defines incremental context saving so agent sessions can resume after crashes, interruptions, or context window exhaustion. Without checkpointing, a crash means the user must re-explain the entire session state from memory. With checkpointing, the agent reads a structured file and picks up where it left off.

## When to Use

- During any multi-task implementation session (the primary use case)
- After completing each task in a task plan
- When the agent session is about to end (via `agentStop` hook)
- When the user explicitly requests a context save
- Before any operation that might exhaust the context window

## When NOT to Save

- After trivial operations (reading a file, answering a question)
- When no meaningful state change has occurred since the last checkpoint
- During the middle of a task (save after completion, not during)

## Checkpoint File Location

```
.kiro/specs/{feature-name}/session-context.md
```

The checkpoint file is co-located with the spec artifacts (`requirements.md`, `design.md`, `tasks.md`) in the feature's spec directory. This ensures the checkpoint is discoverable when the agent checks for active specs at session start.

## Checkpoint Format

The checkpoint file uses labeled markdown sections for parseability. The agent MUST be able to read this file and reconstruct the full session state without any additional context.

```markdown
# Session Context Checkpoint

## Metadata
- **Feature**: {feature-name}
- **Timestamp**: {ISO 8601 timestamp, e.g., 2026-03-04T14:30:00Z}
- **Session ID**: {unique session identifier if available, otherwise "N/A"}

## Current State
- **Current Task**: {task identifier and name, e.g., "5.2 Update requirements-design-tasks-cycle.md"}
- **Phase**: {requirements | design | tasks | implementation}
- **Status**: {in-progress | blocked | completed}

## Completed Work
- {Task 1.1}: {brief outcome, e.g., "Created hooks/ directory with 6 JSON files"}
- {Task 1.2}: {brief outcome}
- ...

## Pending Tasks
1. {Next task identifier and name}
2. {Following task}
3. ...

## Key Decisions
1. {Decision}: {rationale}
2. {Decision}: {rationale}
3. ...

## Open Questions
- {Question or unresolved issue needing user input}
- ...

## Review Feedback
- {Accumulated review feedback not yet fully addressed}
- ...

## Downstream Adjustments
- {Any task plan adjustments identified during incremental reviews, tagged with [TASK-ADJUSTMENT]}
- ...
```

### Section Guidelines

| Section | Required? | Content |
|---|---|---|
| **Metadata** | Always | Feature name, timestamp, session ID |
| **Current State** | Always | What task is active, what phase, what status |
| **Completed Work** | Always | Every completed task with a one-line outcome summary |
| **Pending Tasks** | Always | Ordered list of remaining tasks |
| **Key Decisions** | If any | Significant decisions with rationale — these are critical for resumption |
| **Open Questions** | If any | Unresolved issues that need user input before proceeding |
| **Review Feedback** | If any | Feedback from reviews that hasn't been fully incorporated yet |
| **Downstream Adjustments** | If any | Task plan changes identified during incremental reviews |

## Save Protocol

1. **When to save**: After EACH task completion (not just at session end). The `postTaskExecution` hook triggers this automatically.
2. **How to save**: OVERWRITE the file on each save. The checkpoint always contains the FULL current state — it is not an append log.
3. **Final save**: The `agentStop` hook triggers a final checkpoint save when the session ends. This captures any work done since the last task-level checkpoint.
4. **Atomicity**: Write the complete file content in a single operation. Do not write partial checkpoints.

## Resume Protocol

At the start of every new session:

1. **Detect**: Check for `session-context.md` files in active spec directories (`.kiro/specs/*/session-context.md`).
2. **Present**: If found, read the checkpoint and present a concise summary to the user:
   - What feature was being worked on
   - How many tasks are complete vs. remaining
   - What the current/next task is
   - Any open questions or blockers
3. **Offer**: Ask the user: "Want to resume from this checkpoint?"
4. **Resume**: If user accepts, load the checkpoint context. Start at the next pending task. Honor all key decisions and downstream adjustments recorded in the checkpoint.
5. **Fresh start**: If user declines, offer to delete or archive the stale checkpoint. Proceed with a fresh session.
6. **No checkpoint**: If no `session-context.md` exists, proceed normally without mentioning checkpoints.

## Integration with Hooks

| Hook | Trigger | Checkpoint Action |
|---|---|---|
| `incremental-review-checkpoint.json` | `postTaskExecution` | Save checkpoint after incremental review and lessons learned check |
| `context-checkpoint-stop.json` | `agentStop` | Save final checkpoint before session ends |

## Cross-References

- `incremental-task-review.md` — Incremental review runs before checkpoint save
- `lessons-learned-feedback.md` — Lessons learned check runs before checkpoint save
- `sop-integration-template.md` — Session Resumption Protocol section references this template
