# Deferred SOP Improvements

This file collects improvement suggestions that were deferred during project execution. Deferred items are surfaced automatically at the start of each new project via the `sop-deferred-review.md` steering file.

## Lifecycle

1. **Added**: A lesson is assessed as Low impact during project execution → added here with full context
2. **Surfaced**: At new project start, the steering file reads this file and presents relevant items to the user
3. **Applied**: User approves → Kiro applies the change to the SOP, updates CHANGELOG.md, moves the entry to the "Applied Items Archive" section below with the date and target project
4. **Still Deferred**: User defers again → entry stays here with an updated "Last reviewed" date and the project that reviewed it
5. **Discarded**: User decides the item is not worth pursuing → entry moves to "Discarded Items Archive" with rationale

## Format

Each deferred entry:

```markdown
### D-{number}: {short title}
- **Source project**: {which project generated the suggestion}
- **Date deferred**: {YYYY-MM-DD}
- **Last reviewed**: {YYYY-MM-DD, project name} (updated each time it's surfaced and re-deferred)
- **Category**: {process-gap | better-pattern | missing-template | thoroughness-adjustment | new-edge-case}
- **Suggestion**: {what to change in the SOP}
- **Rationale**: {why it was suggested}
- **Why deferred**: {why it wasn't applied immediately}
- **Affected SOP files**: {list of files that would change}
```

## Deferred Items

### D-1: Quality — Mutation Testing as Optional Quality Gate
- **Source project**: SOP Overhaul v2.0.0
- **Date deferred**: 2026-03-04
- **Last reviewed**: 2026-03-04, SOP Overhaul
- **Category**: better-pattern
- **Suggestion**: Add an optional `[MUTATION-TESTING]` section to `process-templates/thoroughness-bar.md` recommending mutation testing tools (Stryker for JS/TS, PIT/Pitest for Java, mutmut for Python) as a post-implementation quality gate. Mutation score threshold: ≥60% for critical modules. Add a corresponding optional step in `process-templates/incremental-task-review.md` after the self-review section.
- **Rationale**: Standard test coverage metrics (line/branch) don't measure test effectiveness. Mutation testing injects faults and checks if tests catch them, providing a stronger quality signal. Research shows mutation testing catches 20-30% more defects than coverage-only approaches.
- **Why deferred**: Adds significant execution time to the review cycle. Best introduced per-project when the codebase has mature test suites. Not all projects will benefit equally.
- **Affected SOP files**: `process-templates/thoroughness-bar.md`, `process-templates/incremental-task-review.md`

### D-2: Quality — Complexity Thresholds and Static Analysis Gates
- **Source project**: SOP Overhaul v2.0.0
- **Date deferred**: 2026-03-04
- **Last reviewed**: 2026-03-04, SOP Overhaul
- **Category**: thoroughness-adjustment
- **Suggestion**: Add complexity thresholds to `process-templates/thoroughness-bar.md`: Cyclomatic complexity ≤20 per function (ESLint default), Cognitive complexity ≤15 per function (SonarQube recommended). Add a `[MANDATORY]` static analysis pre-review gate requiring linting and type-checking to pass before any review gate (G1/G2/G3). Update `process-templates/review-gate-protocol.md` to include "static analysis clean" as a gate prerequisite.
- **Rationale**: Complexity thresholds prevent unmaintainable code from passing review. Static analysis catches entire classes of bugs (type errors, unused variables, unreachable code) that manual review misses. These are industry-standard practices with well-established tooling.
- **Why deferred**: Requires project-specific tooling configuration (ESLint, TSConfig, etc.). The SOP should recommend but can't enforce specific tool versions. Best applied when creating the project steering file with project-specific thresholds.
- **Affected SOP files**: `process-templates/thoroughness-bar.md`, `process-templates/review-gate-protocol.md`, `sop-integration-template.md`

### D-3: Speed — Parallel Task Execution and Incremental Builds
- **Source project**: SOP Overhaul v2.0.0
- **Date deferred**: 2026-03-04
- **Last reviewed**: 2026-03-04, SOP Overhaul
- **Category**: process-gap
- **Suggestion**: Add a `Parallelization Guidance` section to `process-templates/requirements-design-tasks-cycle.md` that instructs the agent to: (1) analyze task dependency graphs before execution, (2) identify independent task clusters that can be executed in parallel, (3) use incremental build/test strategies (only re-run tests affected by changes). Add guidance to `tasks.md` template for marking task dependencies explicitly so parallelization is safe.
- **Rationale**: Sequential task execution is the default but wastes time when tasks are independent. Kiro's task execution model currently runs tasks one-by-one. Explicit dependency marking enables future parallel execution and helps the agent skip unnecessary re-testing.
- **Why deferred**: Kiro doesn't currently support parallel task execution natively. The dependency analysis adds overhead to task planning. Best revisited when Kiro's execution model evolves to support parallelism.
- **Affected SOP files**: `process-templates/requirements-design-tasks-cycle.md`, task template format

### D-4: Security — OWASP-Aligned Security Checklist in Review Prompts
- **Source project**: SOP Overhaul v2.0.0
- **Date deferred**: 2026-03-04
- **Last reviewed**: 2026-03-04, SOP Overhaul
- **Category**: missing-template
- **Suggestion**: Create `process-templates/security-review-checklist.md` based on OWASP Secure Coding Practices covering: input validation, output encoding, authentication/session management, access control, cryptographic practices, error handling/logging, data protection, communication security. Add a `#[[file:...]]` reference from `sop-integration-template.md`. Add a security-focused check to the Devil's Advocate role in `prompts/multi-role-review-prompt-generic.md` that references this checklist during design review.
- **Rationale**: Current review prompts don't systematically check for security concerns. OWASP provides a well-established, comprehensive framework. Security issues found in review are 10-100x cheaper to fix than in production.
- **Why deferred**: Not all projects have security-sensitive surfaces (e.g., static site generators, CLI tools). Adding a full security checklist to every review would increase review fatigue for low-risk projects. Best applied selectively via project steering file for projects with auth, data handling, or network exposure.
- **Affected SOP files**: New file `process-templates/security-review-checklist.md`, `sop-integration-template.md`, `prompts/multi-role-review-prompt-generic.md`

### D-5: Observability/DX — Session Logging, Audit Trails, and Review Fatigue Mitigation
- **Source project**: SOP Overhaul v2.0.0
- **Date deferred**: 2026-03-04
- **Last reviewed**: 2026-03-04, SOP Overhaul
- **Category**: process-gap
- **Suggestion**: (1) Add structured session logging to `process-templates/context-checkpoint.md` — include review decisions, gate pass/fail, and lesson captures in a machine-parseable format (YAML or JSON block in session-context.md). (2) Add a `Review Audit Trail` section to `sop-integration-template.md` requiring the agent to log each review's outcome (pass/fail, changes made, roles that flagged issues). (3) Add review fatigue mitigation guidance: if a session exceeds 3 review cycles on the same artifact, prompt the user to take a break or accept current state with noted caveats.
- **Rationale**: Current session-context.md is human-readable but not machine-parseable, making it hard to analyze patterns across sessions. Review audit trails enable retrospective analysis of which roles catch the most issues. Review fatigue is a real risk — diminishing returns after multiple review cycles on the same artifact.
- **Why deferred**: Structured logging adds complexity to the checkpoint format. Audit trail analysis tooling doesn't exist yet. Review fatigue thresholds are subjective and may vary by user. Best revisited after several projects generate enough data to calibrate thresholds.
- **Affected SOP files**: `process-templates/context-checkpoint.md`, `sop-integration-template.md`

---

## Applied Items Archive

_Items that were deferred and later applied. Kept for audit trail._

---

## Discarded Items Archive

_Items that were reviewed and intentionally not applied. Kept for audit trail with rationale._
