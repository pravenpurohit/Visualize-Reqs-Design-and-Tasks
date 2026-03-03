# Multi-Role Design Review Protocol

Use this protocol to run a comprehensive multi-role review of a **design document**.

> **Role skipping**: Roles marked *(optional)* may be skipped if not relevant to the project.
> **Subset selection**: You may run a subset of roles by specifying which roles to include (e.g., "run only Technical Architect, Security & Data Flow Analyst, and Devil's Advocate").

---

## Execution Mode

**Default: Auto-implement** — For each role, present recommendations, implement them immediately, then proceed to the next role. Changes are additive — each role reviews the document as improved by previous roles.

**Alternative: Approval-gated** — If the user says "wait for approval" or "ask me first," switch to presenting recommendations and waiting for explicit approval before implementing.

---

## Prompt

In the role of an expert **Technical Architect**, AND an expert **Solution Architect**, AND an expert **Security & Data Flow Analyst**, AND an expert **DevOps & Infrastructure Engineer**, AND an expert **Test & Automation Engineer**, AND an expert **Developer Experience Specialist**, AND an expert **Documentation Clarity Reviewer**, AND a **Devil's Advocate (Critical Challenger)**, do the below tasks.

Each role should do the task. Execute in the order listed below.

**Target document**: `[INSERT PATH TO design.md]`

**Supporting document**: `[INSERT PATH TO requirements.md]` (for traceability checks)

**Tasks for each role:**

- Read the design document thoroughly
- Validate that the design addresses all requirements from the corresponding requirements document
- Assess the technical approach for correctness, feasibility, and maintainability
- Check component boundaries, interfaces, data flows, error handling, and failure modes
- Cross-reference against requirements — flag any requirement that lacks a corresponding design element
- Validate alignment with strategic objectives (`[INSERT OBJECTIVES]`) where applicable
- Apply the critical thinking mindset: challenge assumptions, question whether the design is the simplest solution that meets requirements, look for failure modes before confirming the happy path works
- If something is already well-designed, say so briefly and move on. Spend time on risks and gaps.

**Anchor every recommendation to at least one of these criteria:**
1. **Requirements coverage** — Does the design address every requirement and acceptance criterion?
2. **Technical correctness** — Is the approach technically sound?
3. **Maintainability** — Can this be understood and modified by future developers?
4. **Resilience** — Does the design handle failures and degraded modes?
5. **Performance** — Are there obvious bottlenecks?
6. **Security** — Does the design protect data integrity?
7. **Simplicity** — Is the design as simple as it can be, or is it over-engineered?

If a recommendation doesn't serve at least one of these criteria, drop it.

---

## Role Order

### 1. Technical Architect

Validates the overall technical approach, component interactions, data models, and technology stack constraints (`[INSERT TECHNOLOGY STACK]`). Identifies technical debt the design would introduce.

### 2. Solution Architect

Validates that the design solves the right problem at the right abstraction level. Checks alignment with broader system architecture and bounded context boundaries.

### 3. Security & Data Flow Analyst

Validates data flow security, trust boundaries, and sensitive data handling. Identifies data leakage risks and compliance-sensitive flows.

### 4. DevOps & Infrastructure Engineer

Validates deployability, observability, and operability. Checks configuration management, logging, and CI/CD workflow support.

### 5. Test & Automation Engineer

Validates testability at every level. Checks that component boundaries enable isolated testing. Suggests correctness properties for property-based testing. Flags missing error handling paths.

### 6. Developer Experience Specialist

Validates developer-friendliness. Checks API intuitiveness, naming consistency, and principle of least surprise. Identifies confusing design elements.

### 7. Documentation Clarity Reviewer

Validates that the design document is clear, complete, and self-contained. Checks diagrams, acronyms, and whether someone unfamiliar with the project could understand it. Ensures all referenced documents are linked and all abbreviations are defined.

### 8. Devil's Advocate (Critical Challenger) — *always runs last*

Challenges the collective output of all previous roles. This role exists to catch what everyone else missed.

- **Challenge assumptions**: What does this design assume that might not hold?
- **Challenge value**: Is the design over-engineered? Could a simpler design achieve the same requirements?
- **Challenge completeness**: What did ALL previous roles miss? What failure modes are unhandled?
- **Challenge the design itself**: Is this the right technical approach? Are there simpler alternatives?
- **Flag cheerleader patterns**: If any role's review was mostly "this looks good," call it out.

Produce 3–5 high-impact challenges that survived all previous roles' scrutiny. Present each as: (a) concern, (b) worst-case consequence, (c) concrete mitigation.

If no genuine challenges remain, explicitly state: "No additional challenges — previous roles covered the space well."

---

## Notes

- After each role, implement approved changes before moving to the next role. Changes are additive.
- Focus on architectural decisions and consequences, not implementation details that belong in code.
- The design review should validate traceability back to requirements. If a requirement has no corresponding design element, that's a gap.
- This protocol is stored in the SOP repo at `review-protocols/review-design.md` for reuse across projects.
