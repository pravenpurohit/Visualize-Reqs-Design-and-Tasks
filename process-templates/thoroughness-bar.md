# Thoroughness Bar

## Purpose

This template defines the quality standard for artifacts — what "done" means for each artifact type. It provides a concrete checklist so that both the producer and reviewer share the same expectations. Artifacts that do not meet the thoroughness bar should not pass a review gate.

## When to Use

- Before presenting any artifact at a review gate
- As a self-check during the critic-driven iteration pass
- When reviewing someone else's artifact
- When defining "exit criteria" for a phase
- When onboarding a new contributor who needs to understand quality expectations

## How to Apply

### 1. Requirements Thoroughness Bar

[MANDATORY] Artifacts MUST meet this thoroughness bar before passing a review gate.

A requirements document is "done" when:

| Criterion | Check |
|---|---|
| **EARS Pattern** | Every requirement uses WHEN/IF/SHALL structure |
| **Acceptance Criteria** | Every requirement has testable acceptance criteria |
| **User Stories** | Each requirement group has a user story explaining the "why" |
| **Scope Declaration** | Explicit "in scope" and "out of scope" sections |
| **Glossary** | All domain terms defined; no ambiguous jargon |
| **Traceability** | Requirements trace to strategic objectives via a traceability table |
| **Phasing** | Each requirement tagged with its implementation phase |
| **Completeness** | No TBD, TODO, or "to be decided" markers remain |
| **Consistency** | No contradictions between requirements |
| **Testability** | Every acceptance criterion can be verified (manually or automatically) |
| **Stakeholder Coverage** | All affected stakeholders represented in user stories |

### 2. Design Thoroughness Bar

[MANDATORY] Artifacts MUST meet this thoroughness bar before passing a review gate.

A design document is "done" when:

| Criterion | Check |
|---|---|
| **Components** | All major components identified with purpose and interfaces |
| **Interfaces** | Every component-to-component interface defined (inputs, outputs, protocols) |
| **Data Models** | All data structures, schemas, and configuration formats specified |
| **Correctness Properties** | Invariants that must always hold, expressed as testable properties |
| **Error Handling** | Every failure mode identified with fallback/degraded behavior |
| **Testing Strategy** | Unit, integration, and property-based testing approach defined |
| **Key Decisions** | Every significant design decision documented with rationale and alternatives considered |
| **Traceability** | Every requirement maps to at least one design component |
| **Diagrams** | Architecture diagrams (component, sequence, data flow as appropriate) |
| **Migration/Compatibility** | Impact on existing systems or data documented |
| **Security** | Trust boundaries, data flow, and access control considered |
| **Performance** | Expected load, resource requirements, and bottleneck analysis |

### 3. Task Plan Thoroughness Bar

[MANDATORY] Artifacts MUST meet this thoroughness bar before passing a review gate.

A task plan is "done" when:

| Criterion | Check |
|---|---|
| **Traceability** | Every task traces to at least one requirement |
| **Dependency Order** | Tasks ordered by dependency; no task references an unbuilt dependency |
| **Granularity** | Each task is completable in a single focused session (1–4 hours) |
| **Checkpoints** | Checkpoint tasks inserted at integration points |
| **Testing Woven In** | Test tasks appear alongside implementation tasks, not deferred to the end |
| **Property Tests** | Correctness properties from design have corresponding property test tasks |
| **Actionability** | Each task has enough detail to start without re-reading the entire design |
| **Phase Alignment** | Tasks grouped by phase; no Phase B tasks mixed into Phase A |
| **Risk Sequencing** | High-risk or uncertain tasks scheduled early (fail fast) |
| **Blocking Identification** | Blocking dependencies explicitly marked |

### 4. Code Artifact Thoroughness Bar

[MANDATORY] Artifacts MUST meet this thoroughness bar before passing a review gate.

Code artifacts (scripts, processors, configs) are "done" when:

| Criterion | Check |
|---|---|
| **Functional** | Produces correct output for valid input |
| **Error Handling** | Fails gracefully with descriptive error messages |
| **Parameterized** | No hardcoded project-specific values; uses configuration |
| **Documented** | Usage instructions, parameters, and examples in comments or companion docs |
| **Tested** | Unit tests for core logic; property tests for invariants |
| **Validated** | Output passes format validation (linting, schema checks) |
| **Idempotent** | Re-running produces the same result (excluding timestamps) |

### 5. Generated Artifact Thoroughness Bar

[MANDATORY] Artifacts MUST meet this thoroughness bar before passing a review gate.

Generated artifacts (diagrams, documents, reports) are "done" when:

| Criterion | Check |
|---|---|
| **Complete** | All expected items present (all bounded contexts, all diagram types) |
| **Accurate** | Spot-check against source material confirms correctness |
| **Consistent** | No contradictions between related artifacts |
| **Freshness** | Freshness indicator (timestamp + commit hash) embedded |
| **Validated** | Passes format-specific validation (PlantUML syntax, XML schema, etc.) |
| **Readable** | A human can understand the artifact without external context |
| **Limitations Documented** | Known gaps, unresolved items, and degraded-mode impacts noted |

## Template

```markdown
## Thoroughness Checklist for [INSERT OBJECTIVES]

### Artifact: [name]
### Type: [requirements / design / tasks / code / generated]

- [ ] Meets all criteria for this artifact type (see thoroughness-bar.md)
- [ ] Reviewed via critic-driven iteration or Dual-Perspective Review
- [ ] Traces to [INSERT OBJECTIVES]
- [ ] Located at [INSERT PATH]
- [ ] [MANDATORY] Ready for review gate
```

## Placeholders

- `[INSERT PATH]` — Path to the artifact being evaluated
- `[INSERT OBJECTIVES]` — The objectives this artifact serves (for traceability checking)

## Cross-References

- `requirements-design-tasks-cycle.md` — Each cycle phase has its own thoroughness bar
- `review-gate-protocol.md` — Gates enforce the thoroughness bar
- `critic-driven-iteration.md` — Self-review uses the thoroughness bar as its checklist
