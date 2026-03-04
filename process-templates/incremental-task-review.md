# Incremental Task Review

## Purpose

This template captures the pattern of reviewing each task's output immediately after completion, before moving to the next task. It applies the Dual-Perspective Review protocol against real implementation output, catches design-implementation mismatches early, and creates a natural feedback loop that adjusts downstream tasks based on learnings.

This is "continuous integration of quality" applied to task execution. Instead of discovering drift at the end of a phase (when it's expensive to fix), you catch it after every task (when it's cheap to fix).

## When to Use

- During the task execution phase of any Kiro project
- When implementing a task plan with dependencies between tasks (drift in early tasks compounds downstream)
- When the implementation is complex enough that the design may not perfectly predict reality
- When working on a project where requirements, design, and tasks were written before implementation began (the spec-driven cycle)
- As a standard practice for all Kiro projects — this is a reusable SOP pattern

## When to Skip

- Trivial tasks (creating a directory, adding a `.gitkeep`, copying a file as-is)
- Tasks where the output is mechanically determined (no judgment involved)
- When explicitly told to batch tasks without intermediate review

## How to Apply

### 1. Implement the Task

Complete the task as specified in the task plan. Focus on the task's scope — do not implement functionality for other tasks.

### 2. [MANDATORY] Self-Review Using Dual-Perspective Protocol

After the task is complete, run a focused review on the task's output:

**Critic Pass** — Ask:
- Does this output match what the design specified?
- Does it satisfy the linked requirements and acceptance criteria?
- Are there edge cases the design didn't anticipate that the implementation reveals?
- Is the output consistent with artifacts produced by prior tasks?
- Would this pass the thoroughness bar for its artifact type?

**Cheerleader Pass** — Ask:
- What did this implementation get right that wasn't obvious from the design?
- Are there patterns here that should be reused in downstream tasks?
- Did the implementation reveal a simpler approach than the design anticipated?

**Reconciliation** — Produce:
- A list of changes made to the task output based on critic findings
- A list of observations that affect downstream tasks

### 3. Incorporate Feedback

Apply any fixes identified during the review. This is immediate — do not defer fixes to a later task.

### 4. Adjust Downstream Tasks

Check whether the implementation revealed anything that affects upcoming tasks:

| Discovery | Action |
|---|---|
| Design assumption was wrong | Note the correction; update downstream task descriptions if they rely on the same assumption |
| Implementation was simpler than expected | Downstream tasks may be simpler too — note this |
| Implementation was harder than expected | Downstream tasks may need more detail or should be split |
| New edge case discovered | Add handling to downstream tasks if they face the same edge case |
| A better pattern emerged | Note it for downstream tasks that could use the same pattern |
| A requirement gap was found | Log it; discuss with user before changing requirements |

If downstream task adjustments are needed, document them in the session log with a `[TASK-ADJUSTMENT]` tag.

### 5. Proceed to Next Task

Only after the review is complete and any adjustments are noted, move to the next task.

### The Feedback Loop

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│  Implement Task N                                   │
│       │                                             │
│       ▼                                             │
│  Self-Review (Dual-Perspective, focused)            │
│       │                                             │
│       ├── Fix issues in Task N output               │
│       │                                             │
│       ├── Note learnings for downstream tasks       │
│       │                                             │
│       ├── Adjust Task N+1, N+2, ... if needed       │
│       │                                             │
│       ▼                                             │
│  Log review outcome in session log                  │
│       │                                             │
│       ▼                                             │
│  Proceed to Task N+1                                │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Review Depth by Task Complexity

Not every task needs the same review depth:

| Task Complexity | Review Depth |
|---|---|
| **High** (new component, complex logic, cross-cutting) | Full Dual-Perspective Review with all questions |
| **Medium** (standard implementation, follows established pattern) | Abbreviated review — critic pass only, focus on design alignment |
| **Low** (config file, boilerplate, mechanical) | Quick sanity check — does it exist, is it valid, does it match the spec |

### Session Log Format

After each task review, log:

```
[TASK-REVIEW] Task 5.2 — Write parameterized Cypher query templates
[TASK-REVIEW] Status: Complete
[TASK-REVIEW] Critic findings: 2 issues found, both fixed
[TASK-REVIEW] Downstream impact: Task 5.3 needs updated parameter list (added ${EXCLUDE_PATTERNS})
[TASK-REVIEW] Timestamp: YYYY-MM-DD HH:MM
```

## Template

```markdown
## Incremental Task Review for [INSERT OBJECTIVES]

### Task: [task number and name]
### Linked Requirements: [requirement IDs]
### Output Location: [INSERT PATH]

### Critic Findings
1. [finding] → [fix applied]

### Cheerleader Observations
1. [positive observation]

### Downstream Impact
- [ ] No downstream tasks affected
- [ ] Task [N+x] adjusted: [description]

### Learnings
- [anything worth noting for future tasks]
```

## Placeholders

- `[INSERT PATH]` — Path to the task's output artifacts
- `[INSERT OBJECTIVES]` — The project objectives for traceability checking

## Cross-References

- `dual-perspective-review.md` (steering file) — The full protocol this template applies in focused form
- `critic-driven-iteration.md` — The single-perspective version for even lighter review
- `requirements-design-tasks-cycle.md` — The cycle that produces the task plan being executed
- `thoroughness-bar.md` — Quality standards used during the critic pass
- `review-gate-protocol.md` — Gates between phases; incremental review operates within a phase
- #[[file:<sop-repo-path>/process-templates/context-checkpoint.md]] — Context checkpoint saved after each incremental review
