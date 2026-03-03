# Phased Workflow

## Purpose

This template describes the phased approach to complex projects. Work is broken into phases with clear boundaries, prerequisites, and checkpoints. Each phase produces verifiable artifacts before the next begins. Phasing prevents scope creep, enables incremental validation, and ensures that foundational work is solid before building on top of it.

## When to Use

- The project has more than two weeks of estimated work
- There are natural dependency chains (Phase B needs artifacts from Phase A)
- You need incremental delivery with review gates between phases
- The project involves multiple technology layers or tooling that must be validated sequentially
- You want to defer non-critical work without losing track of it

## How to Apply

### 1. Define Phases

Break the project into phases based on dependency order and deliverable boundaries. Common patterns:

**MVP → Enhancement → Polish**
- Phase A (MVP): Core functionality, minimum viable pipeline, critical-path features
- Phase B (Enhancement): Secondary features, additional integrations, extended coverage
- Phase C (Polish): Documentation distillation, self-improvement mechanisms, optimization

**Sequential Dependency**
- Phase A: Foundation (hard dependency for everything else)
- Phase B: Features that depend on Phase A artifacts
- Phase C: Features that can run in parallel with Phase B

### 2. Phase Scoping Rules

For each phase, define:

| Element | Description |
|---|---|
| **Scope** | Exactly what is included — list every deliverable |
| **Not in Scope** | Explicitly deferred items (prevents scope creep) |
| **Prerequisites** | What must exist before this phase starts |
| **Entry Criteria** | Conditions that must be true to begin |
| **Exit Criteria** | Conditions that must be true to consider the phase complete |
| **Artifacts Produced** | Concrete, verifiable outputs |
| **Blocking?** | Whether subsequent phases depend on this phase's completion |

### 3. Checkpoint Protocol

At the end of each phase:

1. Verify all exit criteria are met
2. Run any automated validation (tests, benchmarks, linting)
3. Review produced artifacts against the thoroughness bar (see `thoroughness-bar.md`)
4. Document any deviations from the original plan and their rationale
5. Identify lessons learned (see SOP self-improvement mechanism)
6. Confirm with the user before proceeding to the next phase

### 4. Deferral Discipline

When something comes up mid-phase that belongs in a later phase:

- Log it immediately in the current phase's session log with a `[DEFERRED]` tag
- Add it to the later phase's scope if not already there
- Do NOT start working on it — phase boundaries are hard boundaries
- If the deferred item turns out to be a blocker, escalate to the user for a phase re-scoping decision

### 5. Phase Resumption

When resuming a phase after a break:

- Read the phase's context file ("Where was I?")
- Verify prerequisites still hold (e.g., no upstream changes that invalidate prior work)
- Check for any deferred items that may have become urgent
- Continue from the last checkpoint

## Template

```markdown
## Phase Plan for [INSERT OBJECTIVES]

### Phase A — [Name]
- **Scope**: [list deliverables]
- **Prerequisites**: None (first phase)
- **Entry Criteria**: [conditions]
- **Exit Criteria**: [conditions]
- **Artifacts**: [list]
- **Blocking**: Yes / No

### Phase B — [Name]
- **Scope**: [list deliverables]
- **Prerequisites**: Phase A complete
- **Entry Criteria**: [conditions]
- **Exit Criteria**: [conditions]
- **Artifacts**: [list]
- **Blocking**: Yes / No

### Phase C — [Name]
- **Scope**: [list deliverables]
- **Prerequisites**: [which phases]
- **Entry Criteria**: [conditions]
- **Exit Criteria**: [conditions]
- **Artifacts**: [list]
- **Blocking**: Yes / No
```

## Placeholders

- `[INSERT PATH]` — Path to the project or artifact being phased
- `[INSERT OBJECTIVES]` — The strategic objectives this phased plan serves

## Cross-References

- `thoroughness-bar.md` — Defines what "done" means for each artifact type
- `review-gate-protocol.md` — Review gates are placed between phases
- `requirements-design-tasks-cycle.md` — Each phase follows the requirements → design → tasks cycle
