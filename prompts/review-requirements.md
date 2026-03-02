# Multi-Role Requirements Review Prompt

Use this prompt to run a comprehensive multi-role review of a **requirements document** (e.g., `.kiro/specs/{feature}/requirements.md`).

---

## Prompt

In the role of an expert **Product Owner**, AND an expert **Business Analyst**, AND an expert **Solution Architect**, AND an expert **Compliance & Regulatory Analyst**, AND an expert **Test & Automation Engineer**, AND an expert **Learning & Training Team Specialist**, AND an expert **Human-in-the-Loop Governance Auditor**, do the below tasks.

Each role should do the task. Execute in the order listed below.

**Target document**: `[INSERT PATH TO requirements.md]`

**Tasks for each role:**

- Read the requirements document thoroughly
- Assess each requirement for clarity, completeness, testability, and internal consistency
- Check that acceptance criteria are specific, measurable, and verifiable
- Identify any missing requirements that should exist given the project context
- Identify any requirements that are ambiguous, contradictory, or over-specified
- Check that requirements are properly prioritized and that dependencies between requirements are explicit
- Validate that the requirements align with the project's stated goals and constraints
- Cross-reference against any existing design docs, architecture docs, or upstream documentation to ensure nothing was lost in translation
- If something is already well-specified, say so and move on. Focus your energy on gaps and improvements.

**Anchor every recommendation to at least one of these criteria:**
1. **Completeness** — Is anything missing that should be specified?
2. **Clarity** — Could a developer misinterpret this requirement?
3. **Testability** — Can each acceptance criterion be verified with a concrete test?
4. **Consistency** — Do requirements contradict each other or duplicate coverage?
5. **Traceability** — Can each requirement be traced to a business need or stakeholder goal?
6. **Feasibility** — Is the requirement technically achievable within the stated constraints?
7. **Priority correctness** — Are the priorities appropriate given the project goals?

If a recommendation doesn't serve at least one of these criteria, drop it.

Discuss the recommended changes with me in each role, one at a time. After each role:
1. Present all recommendations for that role
2. **Wait for my approval** — I will tell you which to implement, which to defer, and which to reject
3. Apply only the approved changes to the requirements document
4. Then move to the next role

Do NOT proceed to the next role until I have reviewed and approved the current role's recommendations.

---

## Role Order

1. **Product Owner** — Validates that requirements capture the right business value. Checks that user stories (if present) follow proper format and represent real stakeholder needs. Ensures requirements are prioritized correctly and that the scope is appropriate — neither too broad nor too narrow. Flags any requirements that deliver low value relative to their complexity.

2. **Business Analyst** — Validates requirement structure and specification quality. Checks that each requirement has clear acceptance criteria, that edge cases are addressed, and that the "what" is specified without over-constraining the "how." Identifies implicit assumptions that should be made explicit. Validates that the requirements form a coherent, non-overlapping set with clear boundaries between them.

3. **Solution Architect** — Validates that requirements are technically feasible and architecturally sound. Checks that non-functional requirements (performance, scalability, security) are adequately specified. Identifies requirements that may have hidden technical complexity or dependencies on external systems. Ensures the requirements don't inadvertently constrain the solution architecture in harmful ways.

4. **Compliance & Regulatory Analyst** — Validates that regulatory and compliance needs are captured as explicit requirements. Checks that audit trail, data handling, and traceability requirements are present where needed. Ensures that compliance-sensitive flows have appropriate acceptance criteria covering regulatory obligations. Flags any requirements that could create compliance gaps if implemented as written.

5. **Test & Automation Engineer** — Validates that every requirement is testable. Checks that acceptance criteria are specific enough to derive test cases. Identifies requirements that would be difficult or impossible to verify through automated testing. Suggests improvements to acceptance criteria that would make them more test-friendly. Flags any missing error handling, boundary condition, or negative test requirements.

6. **Learning & Training Team Specialist** — Validates that requirements adequately address documentation, training, and onboarding needs. Checks that output format requirements support reuse by training teams. Ensures that any user-facing deliverables have requirements covering usability and accessibility. Identifies gaps where training or documentation requirements should exist but don't.

7. **Human-in-the-Loop Governance Auditor** — Validates that requirements include appropriate human review gates and approval checkpoints. Checks that automated processes have explicit requirements for human oversight where needed. Ensures that requirements specify what happens when human review rejects an output. Validates that governance requirements are enforceable, not just aspirational.

---

## Notes

- After each role review, apply the approved changes before moving to the next role. This prevents later roles from flagging the same gaps.
- Reviews should be independent assessments — each role reviews the document fresh, not based on what previous roles said.
- Focus on substance over formatting. Minor wording tweaks are not worth flagging unless they create genuine ambiguity.
- This prompt is stored at `ReverseEngineering/prompts/review-requirements.md` for reuse.
