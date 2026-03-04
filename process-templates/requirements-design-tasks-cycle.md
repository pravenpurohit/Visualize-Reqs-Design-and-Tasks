# Requirements → Design → Tasks Cycle

## Purpose

This template describes the spec-driven development cycle. Every significant piece of work follows the same three-phase cycle: Requirements define WHAT, Design defines HOW, Tasks define the implementation plan. Each phase produces a reviewable artifact. The cycle supports iteration — design may reveal missing requirements, task planning may reveal design gaps.

## When to Use

- Starting any new feature, module, or significant change
- The work involves more than a single file change or trivial fix
- Multiple stakeholders need visibility into what will be built and how
- You need traceability from business need through implementation
- The work will be reviewed at gates or checkpoints

## How to Apply

### 1. Requirements Phase (WHAT)

**Goal**: Define what needs to be built, from the user's perspective.

**Artifact**: `requirements.md`

**Process**:
1. Gather user stories or problem statements
2. Write requirements using the EARS pattern (Event-Action-Response-State):
   - "WHEN [event], THE [system] SHALL [action]"
   - "IF [condition], THEN THE [system] SHALL [action]"
3. Define acceptance criteria for each requirement
4. Identify stakeholder stories (who benefits and how)
5. Review against the thoroughness bar (see `thoroughness-bar.md`)
6. [MANDATORY] Apply the Dual-Perspective Review before presenting

**Key Questions**:
- Is every requirement testable?
- Are there implicit requirements that need to be made explicit?
- Are there conflicting requirements?
- What is explicitly out of scope?

### 2. Design Phase (HOW)

**Goal**: Define how the requirements will be implemented.

**Artifact**: `design.md`

**Process**:
1. Define the architecture (components, interfaces, data flow)
2. Map each requirement to design components (traceability)
3. Define data models and schemas
4. Identify correctness properties (invariants that must always hold)
5. Define error handling strategy
6. Define testing strategy (unit, integration, property-based)
7. Document key design decisions with rationale
8. Review against the thoroughness bar
9. [MANDATORY] Apply the Dual-Perspective Review before presenting

**Key Questions**:
- Does the design cover all requirements?
- Are there requirements that are impossible or impractical to implement as designed?
- Are there missing requirements that the design reveals?
- What are the key trade-offs and their rationale?

### 3. Tasks Phase (IMPLEMENTATION PLAN)

**Goal**: Define the ordered implementation plan with checkpoints.

**Artifact**: `tasks.md`

**Process**:
1. Break the design into implementable tasks
2. Order tasks by dependency (what must be built first?)
3. Trace each task back to requirements (every task serves a requirement)
4. Insert checkpoints at integration points
5. Identify property-based tests for correctness properties
6. Estimate complexity (optional but useful for phasing)
7. Review against the thoroughness bar
8. [MANDATORY] Apply the Dual-Perspective Review before presenting

**Key Questions**:
- Can each task be completed independently?
- Are there hidden dependencies between tasks?
- Is the task granularity right? (Too big = hard to track; too small = overhead)
- Are there tasks that should be deferred to a later phase?

### 4. Iteration Between Phases

The cycle is not strictly linear. Iteration is expected and healthy:

| Discovery | Action |
|---|---|
| Design reveals a missing requirement | Go back to requirements, add it, re-review |
| Task planning reveals a design gap | Go back to design, address it, re-review |
| Implementation reveals a requirement ambiguity | Go back to requirements, clarify, propagate changes |
| A requirement turns out to be infeasible | Discuss with user, adjust requirement, update design and tasks |

**Rule**: When iterating back, always update the upstream artifact AND propagate changes downstream. Never leave artifacts out of sync.

### 5. Traceability

Maintain traceability across all three artifacts:

```
Requirement 1.1 → Design Component 3 → Task 5.2
Requirement 1.2 → Design Component 3 → Task 5.3
Requirement 2.1 → Design Component 7 → Task 8.1, 8.2
```

Every requirement should trace to at least one design component. Every design component should trace to at least one task. Orphaned items (requirements with no design, design with no tasks) are red flags.

## Template

```markdown
## Spec-Driven Development for [INSERT OBJECTIVES]

### Requirements ([INSERT PATH]/requirements.md)
- User stories and EARS-pattern requirements
- Acceptance criteria per requirement
- Scope and out-of-scope declarations

### Design ([INSERT PATH]/design.md)
- Architecture and components
- Requirement-to-component traceability
- Data models, interfaces, correctness properties
- Key design decisions with rationale

### Tasks ([INSERT PATH]/tasks.md)
- Ordered implementation plan
- Task-to-requirement traceability
- Checkpoints at integration points
- Property-based test tasks for correctness properties
```

## Placeholders

- `[INSERT PATH]` — Path to the spec directory containing requirements, design, and tasks
- `[INSERT OBJECTIVES]` — The strategic objectives this development cycle serves

## Cross-References

- #[[file:<sop-repo-path>/process-templates/thoroughness-bar.md]] — Quality standards for each artifact type
- #[[file:<sop-repo-path>/process-templates/review-gate-protocol.md]] — Gates between phases of the cycle
- `critic-driven-iteration.md` — Quick self-review during artifact creation
- `incremental-task-review.md` — Review protocol during task execution
