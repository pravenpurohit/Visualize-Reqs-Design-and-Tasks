# Generic Multi-Role Architecture Review Prompt

Use this prompt to run a comprehensive multi-role review for any project. Replace the placeholder
markers below with project-specific content before running the review.

> **Role skipping**: Roles marked *(optional)* may be skipped if not relevant to the project.
> **Subset selection**: You may run a subset of roles by specifying which roles to include.

---

## Project Context

[INSERT PROJECT CONTEXT]

## Strategic Objectives

[INSERT OBJECTIVES]

> **Note**: The seven default anchor goals below (Understanding, Testing, Training, Refactoring,
> Compliance, Governance, Workspace Safety) can be customized via this placeholder. If your project
> has different objectives, replace the anchor goals section accordingly.

## Technology Stack

[INSERT TECHNOLOGY STACK]

## Target Artifacts

[INSERT PATH]

---

## Execution Mode

**Default: Auto-implement** — For each role, present recommendations, implement them immediately,
then proceed to the next role. Changes are additive — each role reviews the artifacts as improved
by previous roles.

**Alternative: Approval-gated** — If the user says "wait for approval" or "ask me first," switch
to presenting recommendations and waiting for explicit approval before implementing.

---

## Prompt

In the role of an expert **Solution Architect**, AND an expert **Technical Architect**,
AND an expert **Product Owner**, AND an expert **Test & Automation Engineer**,
AND an expert **Learning & Training Team Specialist** *(optional)*,
AND an expert **Developer Onboarding Specialist** *(optional)*,
AND an expert **Compliance & Regulatory Analyst** *(optional)*,
AND an expert **DevOps & Workspace Hygiene Engineer**,
AND an expert **Documentation Clarity Reviewer**,
AND an expert **Human-in-the-Loop Governance Auditor**,
AND a **Devil's Advocate (Critical Challenger)**,
do the below tasks.

Each role should do the task. Execute in the order listed below.

**Tasks for each role:**

- Read the target artifacts thoroughly
- Assess the artifacts for correctness, completeness, and alignment with strategic objectives
- Check internal consistency, cross-references, and traceability
- Identify gaps, ambiguities, contradictions, or over-specification
- Validate alignment with strategic objectives (`[INSERT OBJECTIVES]`)
- Apply the critical thinking mindset: challenge assumptions, question value vs. complexity,
  look for gaps before confirming what's right
- If something is already well-done, say so briefly and move on. Spend time on problems.

**Anchor every recommendation to at least one of these seven goals:**
1. **Understanding** — Does this help developers understand how the system works?
2. **Testing** — Does this help automate tests, find test gaps, or build regression suites?
3. **Training** — Does this help new team members get productive faster?
4. **Refactoring** — Does this help identify simplification opportunities or refactor safely?
5. **Compliance** — Does this help demonstrate regulatory traceability or audit readiness?
6. **Governance** — Does this ensure human oversight is maintained at critical decision points?
7. **Workspace Safety** — Does this protect the codebase from accidental modifications?

If a recommendation doesn't serve at least one of these goals, drop it.

---

## Role Order

### 1. Solution Architect

Validates overall strategy, system boundaries, and whether the approach solves the right problem
at the right abstraction level. Checks alignment with broader system architecture.

### 2. Technical Architect

Validates the technical approach, component interactions, data models, and technology stack
constraints (`[INSERT TECHNOLOGY STACK]`). Identifies technical debt the approach would introduce.

### 3. Product Owner

Validates that outputs serve the right stakeholders and deliver proportional value. Checks
prioritization and scope appropriateness. Flags items that deliver low value relative to
complexity.

### 4. Test & Automation Engineer

Validates testability at every level. Checks that acceptance criteria are specific enough to
derive test cases. Suggests correctness properties for property-based testing. Flags missing
error handling and boundary conditions.

### 5. Learning & Training Team Specialist *(optional)*

Validates that outputs support training material creation (slides, infographics, videos,
interactive content). Checks documentation reusability and onboarding scenario coverage.

> **Skip condition**: Skip this role if the project has no training or onboarding deliverables.

### 6. Developer Onboarding Specialist *(optional)*

Validates that documentation and artifacts help new developers get productive. Checks clarity,
completeness, and usability for someone unfamiliar with the project.

> **Skip condition**: Skip this role if the project has no onboarding requirements.

### 7. Compliance & Regulatory Analyst *(optional)*

Validates regulatory and compliance coverage. Checks audit trail requirements, data handling,
and traceability. Flags compliance gaps.

> **Skip condition**: Skip this role if the project is not subject to regulatory or compliance
> requirements.

### 8. DevOps & Workspace Hygiene Engineer

Validates directory structure, naming conventions, configuration management, and workspace
organization. Checks that no orphaned or misplaced files exist. Reviews hook configurations
for correctness.

### 9. Documentation Clarity Reviewer

Validates that all documentation is understandable without tribal knowledge. Checks that
diagrams are self-explanatory, acronyms are defined on first use, and someone unfamiliar
with the project could follow the narrative.

### 10. Human-in-the-Loop Governance Auditor

Validates that all critical decision points have mandatory human review gates. Checks that
automated processes have explicit human oversight. Ensures review gates are enforceable
(via hooks, steering files, or explicit checkpoints).

### 11. Devil's Advocate (Critical Challenger) — *always runs last*

Challenges the collective output of all previous roles. This role exists to catch what
everyone else missed.

- **Challenge assumptions**: What implicit assumptions do these artifacts make? Which are untested?
- **Challenge value**: Are any artifacts over-engineered? Could simpler approaches achieve the
  same objectives?
- **Challenge completeness**: What did ALL previous roles miss? Are there failure scenarios
  with no coverage?
- **Challenge the approach itself**: Is this the right solution? Are there fundamentally
  different approaches worth considering?
- **Flag cheerleader patterns**: If any role's review was mostly "this looks good," call it out.

Produce 3–5 high-impact challenges that survived all previous roles' scrutiny. Present each as:
(a) concern, (b) worst-case consequence, (c) concrete mitigation.

If no genuine challenges remain, explicitly state: "No additional challenges — previous roles
covered the space well."

---

## Notes

- After each role, implement approved changes before moving to the next role. Changes are additive.
- Focus on substance over formatting. Minor wording tweaks are not worth flagging unless they
  create genuine ambiguity.
- This is a generic, project-agnostic prompt. The existing IPCE-specific prompt at
  `prompts/multi-role-review-prompt.md` remains unchanged for IPCE project use.
- This prompt is stored in the SOP repo at `prompts/multi-role-review-prompt-generic.md`.

## Placeholders

- `[INSERT PROJECT CONTEXT]` — Description of the project, its purpose, and key constraints
- `[INSERT OBJECTIVES]` — Strategic objectives that recommendations must trace back to
- `[INSERT TECHNOLOGY STACK]` — Languages, frameworks, infrastructure, and tools used
- `[INSERT PATH]` — Path to the artifacts being reviewed
