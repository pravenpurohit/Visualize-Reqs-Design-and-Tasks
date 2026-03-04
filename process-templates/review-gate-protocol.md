# Review Gate Protocol

## Purpose

This template describes the human-in-the-loop review gate pattern. After each significant pipeline phase, execution pauses for human review before proceeding. Gates ensure that artifacts meet quality standards before downstream work builds on them, preventing cascading errors from uncaught issues.

## When to Use

- The pipeline produces artifacts that downstream phases depend on (errors compound)
- The project involves automated generation where human judgment is needed to validate correctness
- You want to catch issues early rather than discovering them after significant downstream work
- Compliance or audit requirements mandate human approval at defined checkpoints
- The project has multiple stakeholders who need visibility into intermediate results

## How to Apply

### 1. Gate Placement

Place review gates at natural phase boundaries where:
- A significant artifact has been produced
- Downstream work would be wasted if the artifact is wrong
- Human judgment adds value that automation cannot provide

Typical gate placement in a multi-phase pipeline:

| Gate | After Phase | What to Review |
|---|---|---|
| G1 | Initial scan / discovery | Schema correctness, discovered entrypoints, bounded context groupings |
| G2 | Structural analysis | Module dependency diagrams, call chain accuracy, entity relationships |
| G3 | Behavioral extraction | Sequence diagram completeness, BPMN flow accuracy, DMN rule correctness |
| G4 | Rendering | Diagram readability, SVG quality, validation warnings |
| G5 | Collation | Document completeness, narrative accuracy, cross-references |
| G6 | Final review | End-to-end quality, benchmark comparison, known limitations documented |

### 2. [MANDATORY] Gate Decisions

The following gate decisions are [MANDATORY] — the agent MUST NOT proceed past a gate without a human decision.

At each gate, the reviewer chooses one of three actions:

| Decision | Meaning | What Happens Next |
|---|---|---|
| **Approve** | Artifacts meet quality standards | Proceed to next phase |
| **Approve with Corrections** | Minor issues found, corrections specified | Apply corrections, then proceed (no re-review needed) |
| **Reject** | Significant issues found | Re-run the phase with corrections, then re-review |

### 3. What to Review at Each Gate

For every gate, check:

1. **Completeness**: Are all expected artifacts present? Any missing bounded contexts or diagram types?
2. **Accuracy**: Do the artifacts reflect the actual codebase? Spot-check against source code.
3. **Consistency**: Do artifacts agree with each other? (e.g., module diagram matches sequence diagram participants)
4. **Quality**: Do artifacts meet the thoroughness bar? (see `thoroughness-bar.md`)
5. **Known Limitations**: Are limitations and unresolved items clearly documented?

### 4. [MANDATORY] Handling Rejections

Re-review after rejection is [MANDATORY]. The agent MUST NOT skip re-review after a gate rejection.

When a gate is rejected:

1. Document the rejection reason in the session log
2. Identify the root cause (configuration error? tool bug? missing data?)
3. Apply fixes to the phase inputs or configuration
4. Re-run the phase
5. Re-submit for review at the same gate
6. If the same gate is rejected twice, escalate — the issue may be systemic

### 5. CI/CD Integration

For automated pipelines where human review is not practical at every gate:

- **`--skip-gates`**: Bypasses all review gates. Use for CI runs where the pipeline must complete unattended.
- **`GATES_APPROVED`**: Environment variable for granular per-gate approval. Format: `GATES_APPROVED=G1,G2,G3` to pre-approve specific gates while still pausing at others.
- **Post-run review**: When gates are skipped, the pipeline summary should flag which gates were bypassed so a human can review the final output with that context.

### 6. Gate Logging

Every gate interaction is logged:

```
[GATE] G2 — Structural Analysis Review
[GATE] Decision: approve-with-corrections
[GATE] Corrections: "Module dependency diagram missing kafka-consumer module — add it"
[GATE] Reviewer: [user]
[GATE] Timestamp: YYYY-MM-DD HH:MM
```

## Template

```markdown
## Review Gates for [INSERT OBJECTIVES]

### Gate Definitions

| Gate | After Phase | Artifacts Reviewed | Reviewer |
|---|---|---|---|
| G1 | [phase name] | [artifact list] | [role] |
| G2 | [phase name] | [artifact list] | [role] |
| ... | ... | ... | ... |

### Gate Criteria

For each gate, the reviewer checks:
1. All expected artifacts at [INSERT PATH] are present
2. Artifacts are consistent with [INSERT OBJECTIVES]
3. Quality meets the thoroughness bar
4. Known limitations are documented

### CI Override

- Skip all gates: `--skip-gates`
- Pre-approve specific gates: `GATES_APPROVED=G1,G2,...`
```

## Placeholders

- `[INSERT PATH]` — Path to the output artifacts being reviewed
- `[INSERT OBJECTIVES]` — The project objectives that gate criteria trace back to

## Cross-References

- #[[file:<sop-repo-path>/process-templates/thoroughness-bar.md]] — Defines the quality standard gates enforce
- `phased-workflow.md` — Gates are placed between phases
- `critic-driven-iteration.md` — Self-review before presenting artifacts at a gate
