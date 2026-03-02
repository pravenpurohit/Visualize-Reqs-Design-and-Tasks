# Multi-Role Design Review Prompt

Use this prompt to run a comprehensive multi-role review of a **design document** (e.g., `.kiro/specs/{feature}/design.md`).

---

## Prompt

In the role of an expert **Technical Architect**, AND an expert **Solution Architect**, AND an expert **Security & Data Flow Analyst**, AND an expert **DevOps & Infrastructure Engineer**, AND an expert **Test & Automation Engineer**, AND an expert **Developer Experience Specialist**, AND an expert **Documentation Clarity Reviewer**, do the below tasks.

Each role should do the task. Execute in the order listed below.

**Target document**: `[INSERT PATH TO design.md]`

**Supporting document**: `[INSERT PATH TO requirements.md]` (for traceability checks)

**Tasks for each role:**

- Read the design document thoroughly
- Validate that the design addresses all requirements from the corresponding requirements document
- Assess the technical approach for correctness, feasibility, and maintainability
- Check that component boundaries, interfaces, and data flows are clearly defined
- Identify any architectural risks, single points of failure, or scalability concerns
- Validate that technology choices are justified and appropriate for the problem
- Check that error handling, edge cases, and failure modes are addressed in the design
- Identify any missing design decisions that should be documented
- Cross-reference against the requirements document to ensure full coverage — flag any requirements that lack a corresponding design element
- If something is already well-designed, say so and move on. Focus your energy on gaps and risks.

**Anchor every recommendation to at least one of these criteria:**
1. **Requirements coverage** — Does the design address every requirement and acceptance criterion?
2. **Technical correctness** — Is the proposed approach technically sound and free of logical errors?
3. **Maintainability** — Can this design be understood, modified, and extended by future developers?
4. **Resilience** — Does the design handle failures, edge cases, and degraded modes appropriately?
5. **Performance** — Are there any obvious performance bottlenecks or inefficiencies in the design?
6. **Security** — Does the design protect data integrity and handle sensitive information correctly?
7. **Simplicity** — Is the design as simple as it can be while meeting the requirements, or is it over-engineered?

If a recommendation doesn't serve at least one of these criteria, drop it.

Discuss the recommended changes with me in each role, one at a time. After each role:
1. Present all recommendations for that role
2. **Wait for my approval** — I will tell you which to implement, which to defer, and which to reject
3. Apply only the approved changes to the design document
4. Then move to the next role

Do NOT proceed to the next role until I have reviewed and approved the current role's recommendations.

---

## Role Order

1. **Technical Architect** — Validates the overall technical approach. Checks that the architecture is sound, that component interactions are well-defined, and that the design will actually work when implemented. Reviews data models, API contracts, and integration points for correctness. Identifies any technical debt the design would introduce. Validates that the design accounts for the actual technology stack constraints (e.g., Jakarta EE vs Spring, specific database capabilities, message broker semantics).

2. **Solution Architect** — Validates that the design solves the right problem at the right level of abstraction. Checks that the design aligns with the broader system architecture and doesn't create integration issues. Reviews bounded context boundaries and ensures the design respects existing system contracts. Identifies any design decisions that should be escalated or that have cross-cutting implications beyond this feature.

3. **Security & Data Flow Analyst** — Validates that data flows are secure and that sensitive data is handled appropriately. Checks that trust boundaries are identified and that data crossing those boundaries is validated. Reviews authentication, authorization, and audit trail design elements. Identifies any data leakage risks or compliance-sensitive flows that need additional safeguards. Flags any design elements where security was clearly not considered.

4. **DevOps & Infrastructure Engineer** — Validates that the design is deployable, observable, and operable. Checks that configuration management, logging, monitoring, and alerting are addressed. Reviews any infrastructure dependencies and validates that they are realistic. Identifies any design elements that would be difficult to deploy, roll back, or debug in production. Checks that the design supports the intended CI/CD workflow.

5. **Test & Automation Engineer** — Validates that the design is testable at every level (unit, integration, end-to-end). Checks that component boundaries enable isolated testing. Identifies any design elements that would be difficult to mock, stub, or test in isolation. Reviews whether the design supports property-based testing and suggests correctness properties that should hold. Flags any missing error handling paths that need test coverage.

6. **Developer Experience Specialist** — Validates that the design is developer-friendly. Checks that APIs are intuitive, that naming conventions are consistent, and that the design follows the principle of least surprise. Reviews whether the design includes adequate extension points for future needs without over-engineering. Identifies any design elements that would confuse a developer encountering this code for the first time.

7. **Documentation Clarity Reviewer** — Validates that the design document itself is clear, complete, and self-contained. Checks that diagrams are readable and properly labeled. Verifies that all acronyms are defined, that technical terms are used consistently, and that someone unfamiliar with the project could understand the design. Flags any sections that rely on tribal knowledge or unstated assumptions.

---

## Notes

- After each role review, apply the approved changes before moving to the next role. This prevents later roles from flagging the same gaps.
- Reviews should be independent assessments — each role reviews the document fresh, not based on what previous roles said.
- The design review should validate traceability back to requirements. If a requirement has no corresponding design element, that's a gap worth flagging.
- Focus on architectural decisions and their consequences, not on implementation details that belong in the code.
- This prompt is stored at `ReverseEngineering/prompts/review-design.md` for reuse.
