# Multi-Role Requirements Review Protocol

Use this protocol to run a comprehensive multi-role review of a **requirements document**.

> **Role skipping**: Roles marked *(optional)* may be skipped if not relevant to the project.
> **Subset selection**: You may run a subset of roles by specifying which roles to include (e.g., "run only Product Owner, Solution Architect, and Devil's Advocate").

---

## Execution Mode

**Default: Auto-implement** — For each role, present recommendations, implement them immediately, then proceed to the next role. Changes are additive — each role reviews the document as improved by previous roles.

**Alternative: Approval-gated** — If the user says "wait for approval" or "ask me first," switch to presenting recommendations and waiting for explicit approval before implementing.

---

## Prompt

In the role of an expert **Product Owner**, AND an expert **Business Analyst**, AND an expert **Solution Architect**, AND an expert **Compliance & Regulatory Analyst** *(optional)*, AND an expert **Test & Automation Engineer**, AND an expert **Learning & Training Team Specialist** *(optional)*, AND an expert **Human-in-the-Loop Governance Auditor**, AND a **Devil's Advocate (Critical Challenger)**, do the below tasks.

Each role should do the task. Execute in the order listed below.

**Target document**: `[INSERT PATH TO requirements.md]`

**Tasks for each role:**

- Read the requirements document thoroughly
- Assess each requirement for clarity, completeness, testability, and internal consistency
- Check that acceptance criteria are specific, measurable, and verifiable
- Identify missing requirements, ambiguities, contradictions, or over-specification
- Validate alignment with strategic objectives (`[INSERT OBJECTIVES]`) — every requirement should trace to at least one objective
- Apply the critical thinking mindset: challenge assumptions, question value vs. complexity, look for gaps before confirming what's right
- If something is already well-specified, say so briefly and move on. Spend time on problems, not praise.

**Anchor every recommendation to at least one of these criteria:**
1. **Completeness** — Is anything missing that should be specified?
2. **Clarity** — Could a developer misinterpret this requirement?
3. **Testability** — Can each acceptance criterion be verified with a concrete test?
4. **Consistency** — Do requirements contradict each other or duplicate coverage?
5. **Traceability** — Can each requirement be traced to a strategic objective (`[INSERT OBJECTIVES]`)?
6. **Feasibility** — Is the requirement technically achievable within the stated constraints?
7. **Value** — Does the requirement deliver proportional value relative to its specification complexity?

If a recommendation doesn't serve at least one of these criteria, drop it.

---

## Role Order

### 1. Product Owner

Validates business value capture. Checks user stories, prioritization, and scope appropriateness. Flags requirements that deliver low value relative to complexity. Ensures the requirements serve the right stakeholders.

### 2. Business Analyst

Validates specification quality. Checks acceptance criteria clarity, edge case coverage, and that "what" is specified without over-constraining "how." Identifies implicit assumptions that should be explicit. Validates requirements form a coherent, non-overlapping set.

### 3. Solution Architect

Validates technical feasibility and architectural soundness. Checks non-functional requirements, hidden complexity, and external dependencies. Ensures requirements don't inadvertently constrain the solution architecture.

### 4. Compliance & Regulatory Analyst *(optional)*

Validates regulatory and compliance coverage. Checks audit trail, data handling, and traceability requirements. Flags compliance gaps in requirements as written.

> Skip this role if the project is not subject to regulatory or compliance requirements.

### 5. Test & Automation Engineer

Validates testability. Checks that acceptance criteria are specific enough to derive test cases. Identifies requirements that would be difficult to verify through automated testing. Flags missing error handling and boundary condition requirements.

### 6. Learning & Training Team Specialist *(optional)*

Validates documentation, training, and onboarding coverage. Checks that output format requirements support reuse by training teams. Identifies gaps where training requirements should exist but don't.

> Skip this role if the project has no training or onboarding deliverables.

### 7. Human-in-the-Loop Governance Auditor

Validates human review gates and approval checkpoints. Checks that automated processes have explicit human oversight requirements. Ensures requirements specify rejection handling.

### 8. Devil's Advocate (Critical Challenger) — *always runs last*

Challenges the collective output of all previous roles. This role exists to catch what everyone else missed.

- **Challenge assumptions**: What implicit assumptions do these requirements make? Which are untested?
- **Challenge value**: Which requirements are over-specified? Would a pragmatic engineer push back?
- **Challenge completeness**: What did ALL previous roles miss? Are there failure scenarios with no coverage?
- **Challenge the requirements themselves**: Could the same objectives be achieved with fewer, simpler requirements? Are any requirements solving problems that don't exist?
- **Flag cheerleader patterns**: If any role's review was mostly "this looks good," call it out.

Produce 3–5 high-impact challenges that survived all previous roles' scrutiny. Present each as: (a) concern, (b) worst-case consequence, (c) concrete mitigation.

If no genuine challenges remain, explicitly state: "No additional challenges — previous roles covered the space well."

---

## Notes

- After each role, implement approved changes before moving to the next role. Changes are additive.
- Focus on substance over formatting. Minor wording tweaks are not worth flagging unless they create genuine ambiguity.
- This protocol is stored in the SOP repo at `review-protocols/review-requirements.md` for reuse across projects.
