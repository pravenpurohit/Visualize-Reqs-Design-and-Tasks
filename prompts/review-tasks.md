# Multi-Role Tasks Review Prompt

Use this prompt to run a comprehensive multi-role review of a **tasks / implementation plan** (e.g., `.kiro/specs/{feature}/tasks.md`).

---

## Prompt

In the role of an expert **Project Manager**, AND an expert **Technical Lead**, AND an expert **Test & Automation Engineer**, AND an expert **Risk & Dependency Analyst**, AND an expert **Developer Experience Specialist**, AND an expert **Human-in-the-Loop Governance Auditor**, do the below tasks.

Each role should do the task. Execute in the order listed below.

**Target document**: `[INSERT PATH TO tasks.md]`

**Supporting documents**:
- `[INSERT PATH TO requirements.md]` (for coverage checks)
- `[INSERT PATH TO design.md]` (for technical alignment checks)

**Tasks for each role:**

- Read the tasks document thoroughly
- Validate that every requirement and design element has at least one corresponding task
- Check that tasks are ordered correctly — dependencies must be completed before dependents
- Assess whether each task is appropriately scoped (not too large, not too granular)
- Verify that sub-tasks are logically grouped under their parent tasks
- Check that acceptance criteria or "done" conditions are clear for each task
- Identify any missing tasks that would be needed to fully implement the design
- Identify any tasks that are redundant, overlapping, or out of scope
- Validate that the task plan is executable — a developer should be able to pick up task 1 and start working without ambiguity
- If something is already well-structured, say so and move on. Focus your energy on gaps and sequencing issues.

**Anchor every recommendation to at least one of these criteria:**
1. **Coverage** — Does every requirement and design element have a corresponding task?
2. **Sequencing** — Are tasks ordered so that dependencies are satisfied before dependents?
3. **Scope** — Is each task appropriately sized (achievable in a reasonable unit of work)?
4. **Clarity** — Could a developer pick up any task and know exactly what to do?
5. **Testability** — Does the task plan include verification steps (tests, validation, review gates)?
6. **Risk mitigation** — Are high-risk or uncertain tasks identified and sequenced early?
7. **Completeness** — Are there any gaps between the last task and a fully working, tested feature?

If a recommendation doesn't serve at least one of these criteria, drop it.

Discuss the recommended changes with me in each role, one at a time. After each role:
1. Present all recommendations for that role
2. **Wait for my approval** — I will tell you which to implement, which to defer, and which to reject
3. Apply only the approved changes to the tasks document
4. Then move to the next role

Do NOT proceed to the next role until I have reviewed and approved the current role's recommendations.

---

## Role Order

1. **Project Manager** — Validates the overall task plan structure and executability. Checks that tasks are sequenced correctly, that the critical path is identifiable, and that the plan accounts for realistic effort distribution. Identifies any tasks that are too vague to estimate or too large to track progress on. Validates that milestones or checkpoints exist at appropriate intervals. Flags any tasks that have implicit dependencies not reflected in the ordering.

2. **Technical Lead** — Validates that the task breakdown reflects the actual technical work required. Checks that tasks align with the design document — every component, interface, and integration point in the design should map to one or more tasks. Identifies any tasks that require technical spikes or prototyping that should be called out explicitly. Validates that the task plan accounts for technical debt, refactoring steps, and infrastructure setup that the design implies but doesn't always state.

3. **Test & Automation Engineer** — Validates that testing is woven into the task plan, not bolted on at the end. Checks that each functional task has a corresponding test task or that testing is included in the acceptance criteria. Identifies any tasks where property-based tests or integration tests should be specified. Validates that the task plan includes test infrastructure setup (fixtures, mocks, test data) where needed. Flags any tasks that produce untestable output.

4. **Risk & Dependency Analyst** — Validates that high-risk tasks are identified and sequenced appropriately (ideally early). Checks that external dependencies (tools, libraries, APIs, data sources) are accounted for in the task plan. Identifies any tasks that could block other tasks if they fail or are delayed. Validates that the task plan includes fallback or contingency tasks for known risks. Flags any single points of failure in the task sequence.

5. **Developer Experience Specialist** — Validates that the task plan is developer-friendly. Checks that task descriptions are actionable — a developer should understand what to build, what inputs they need, and what "done" looks like. Identifies any tasks that assume context not present in the task description itself. Validates that the task plan follows a logical narrative — a developer reading top to bottom should understand the progression from foundation to feature to polish.

6. **Human-in-the-Loop Governance Auditor** — Validates that the task plan includes human review gates at appropriate points. Checks that tasks producing critical outputs (architecture decisions, data model changes, security-sensitive code) have explicit review steps. Validates that the task plan doesn't allow automated processes to proceed past governance checkpoints without human sign-off. Identifies any tasks where the output should be reviewed by a specific stakeholder role before the next task begins.

---

## Notes

- After each role review, apply the approved changes before moving to the next role. This prevents later roles from flagging the same gaps.
- Reviews should be independent assessments — each role reviews the document fresh, not based on what previous roles said.
- The tasks review should validate traceability in both directions: requirements → tasks (nothing missing) and tasks → requirements (nothing out of scope).
- Pay special attention to the "last mile" — the gap between the last implementation task and a fully working, tested, documented feature. This is where task plans most commonly fall short.
- This prompt is stored at `ReverseEngineering/prompts/review-tasks.md` for reuse.
