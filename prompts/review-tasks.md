# Multi-Role Tasks Review Protocol

Use this protocol to run a comprehensive multi-role review of a **tasks / implementation plan**.

> **Role skipping**: Roles marked *(optional)* may be skipped if not relevant to the project.
> **Subset selection**: You may run a subset of roles by specifying which roles to include (e.g., "run only Project Manager, Technical Lead, and Devil's Advocate").

---

## Execution Mode

**Default: Auto-implement** — For each role, present recommendations, implement them immediately, then proceed to the next role. Changes are additive — each role reviews the document as improved by previous roles.

**Alternative: Approval-gated** — If the user says "wait for approval" or "ask me first," switch to presenting recommendations and waiting for explicit approval before implementing.

---

## Prompt

In the role of an expert **Project Manager**, AND an expert **Technical Lead**, AND an expert **Test & Automation Engineer**, AND an expert **Risk & Dependency Analyst**, AND an expert **Developer Experience Specialist**, AND an expert **Human-in-the-Loop Governance Auditor**, AND a **Devil's Advocate (Critical Challenger)**, do the below tasks.

Each role should do the task. Execute in the order listed below.

**Target document**: `[INSERT PATH TO tasks.md]`

**Supporting documents**:
- `[INSERT PATH TO requirements.md]` (for coverage checks)
- `[INSERT PATH TO design.md]` (for technical alignment checks)

**Tasks for each role:**

- Read the tasks document thoroughly
- Validate that every requirement and design element has at least one corresponding task
- Check task ordering (dependencies before dependents), scoping, and grouping
- Verify that "done" conditions are clear for each task
- Identify missing, redundant, or out-of-scope tasks
- Validate alignment with strategic objectives (`[INSERT OBJECTIVES]`) where applicable
- Apply the critical thinking mindset: challenge whether the task sequence front-loads risk, question whether all tasks are truly necessary, look for implicit tasks that aren't listed
- If something is already well-structured, say so briefly and move on. Spend time on gaps and sequencing issues.

**Anchor every recommendation to at least one of these criteria:**
1. **Coverage** — Does every requirement and design element have a corresponding task?
2. **Sequencing** — Are dependencies satisfied before dependents?
3. **Scope** — Is each task appropriately sized?
4. **Clarity** — Could a developer pick up any task and know exactly what to do?
5. **Testability** — Does the plan include verification steps?
6. **Risk mitigation** — Are high-risk tasks sequenced early?
7. **Completeness** — Are there gaps between the last task and a fully working feature?

If a recommendation doesn't serve at least one of these criteria, drop it.

---

## Role Order

### 1. Project Manager

Validates task plan structure, sequencing, critical path, effort distribution, and milestone placement. Flags vague or oversized tasks.

### 2. Technical Lead

Validates that tasks reflect actual technical work. Checks alignment with design document. Identifies tasks needing technical spikes. Validates that infrastructure setup and technical debt are accounted for.

### 3. Test & Automation Engineer

Validates that testing is woven into the plan, not bolted on at the end. Checks that each functional task has corresponding test coverage. Flags tasks that produce untestable output.

### 4. Risk & Dependency Analyst

Validates that high-risk tasks are sequenced early. Checks external dependencies. Identifies blocking tasks and single points of failure. Validates fallback/contingency tasks for known risks.

### 5. Developer Experience Specialist

Validates that task descriptions are actionable. Checks that a developer reading top to bottom understands the progression. Identifies tasks that assume unstated context.

### 6. Human-in-the-Loop Governance Auditor

Validates human review gates at appropriate points in the plan. Checks that critical outputs have explicit review steps. Ensures governance checkpoints are enforceable and that rejection handling is specified.

### 7. Devil's Advocate (Critical Challenger) — *always runs last*

Challenges the collective output of all previous roles. This role exists to catch what everyone else missed.

- **Challenge assumptions**: What does this plan assume about effort, dependencies, or tool readiness?
- **Challenge value**: Are there tasks that add process overhead without proportional value? Could fewer tasks achieve the same outcome?
- **Challenge completeness**: What did ALL previous roles miss? What happens if a critical task fails?
- **Challenge the plan itself**: Could tasks be reordered to deliver value earlier? Are we front-loading easy tasks and deferring the hard ones?
- **Flag cheerleader patterns**: If any role's review was mostly "this looks good," call it out.

Produce 3–5 high-impact challenges that survived all previous roles' scrutiny. Present each as: (a) concern, (b) worst-case consequence, (c) concrete mitigation.

If no genuine challenges remain, explicitly state: "No additional challenges — previous roles covered the space well."

---

## Notes

- After each role, implement approved changes before moving to the next role. Changes are additive.
- Pay special attention to the "last mile" — the gap between the last task and a fully working, tested feature.
- The tasks review should validate traceability in both directions: requirements → tasks (nothing missing) and tasks → requirements (nothing out of scope).
- This protocol is stored in the SOP repo at `review-protocols/review-tasks.md` for reuse across projects.
