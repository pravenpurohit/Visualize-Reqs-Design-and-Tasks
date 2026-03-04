# SOP Overhaul — Context Transfer Document

## Status: AWAITING USER ANSWERS TO CLARIFYING QUESTIONS

The structured prompt has been drafted. The user needs to answer clarifying questions before execution begins.

## What Happened This Session

1. Created `design.md` for the visualize-reqs-design-tasks spec (delegated to subagent)
2. Created `tasks.md` for the visualize-reqs-design-tasks spec (delegated to subagent)
3. User asked why SOP reviews were not run — diagnosed the root causes
4. User asked to fix the SOP project with multiple workstreams
5. Extensive web research completed on: IP protection, trade secrets, global steering, git submodules, software quality differentiation
6. Structured prompt drafted and presented to user
7. Session got stuck — user asked to save context and restart

## Root Cause Diagnosis (Why SOP Reviews Didn't Run)

### Problem 1: Steering files have no enforcement mechanism
The `dual-perspective-review.md` steering file says "apply automatically" but it's a behavioral instruction. The spec workflow delegates to subagents that don't inherit steering files. Even in the orchestrator context, the instruction was ignored because nothing blocks artifact creation until review completes.

### Problem 2: Multi-role review prompts are passive files
`prompts/review-requirements.md`, `prompts/review-design.md`, `prompts/review-tasks.md` exist but nothing triggers them. No hook, no steering file reference, no automation connects them to the spec workflow.

### Problem 3: Process templates are documentation, not automation
`requirements-design-tasks-cycle.md` says "Apply the Dual-Perspective Review before presenting" at each phase, but it's a reference document. Nothing enforces it.

### Problem 4: No review gates between phases
The spec workflow chains requirements → design → tasks without stopping for review.

### Core Gap
The SOP has excellent process documentation but no process enforcement. Instructions say "do X before Y" but nothing prevents Y from happening without X.

## Structured Prompt (4 Workstreams)

### Workstream 1: Fix Review Enforcement (Core Bug)

1. Create a single "SOP integration" steering file that projects reference (not copy):
   - Explicitly instruct agent to run dual-perspective review on every requirements.md, design.md, tasks.md before presenting
   - Explicitly instruct agent to run multi-role review protocol after each spec phase
   - Enforce review gates between phases
   - Reference SOP repo files by relative path
   - Include thoroughness bar checklist as pre-gate validation

2. Create Kiro hooks:
   - `fileCreated` on `**/requirements.md` → triggers multi-role requirements review
   - `fileCreated` on `**/design.md` → triggers multi-role design review
   - `fileCreated` on `**/tasks.md` → triggers multi-role tasks review
   - `postTaskExecution` → triggers incremental task review

3. Update process templates:
   - Add "MANDATORY" markers to review steps
   - Add `#[[file:...]]` references in steering files pointing to review prompts

### Workstream 2: Self-Improvement Mechanism

1. Hook after each phase checkpoint: "Any lessons learned?"
2. Manual trigger via "checkpoint" or "lessons learned" keywords
3. Apply/defer/discard workflow with concrete SOP diffs
4. Update CHANGELOG.md and sop-manifest.yaml on apply
5. Test deferred review at session start

### Workstream 3: SOP Protection Strategy

**User's concern is valid.** A development methodology qualifies as a trade secret under DTSA if reasonable secrecy measures are maintained.

**Three approaches identified:**

- **Option A: Reference-only** — Project steering file points to SOP repo via relative path. SOP repo is private, never committed to team repos.
- **Option B: Gitignore** — Copy SOP files into `.kiro/steering/` but gitignore them. Risk of accidental commit.
- **Option C: Global Steering (RECOMMENDED)** — Install SOP steering files at `~/.kiro/steering/` (Kiro's global steering directory). They apply to ALL workspaces automatically without being in any project repo. Combined with private git repo for versioning.

**Recommendation:** Option C (Global Steering) + private SOP repo + setup script that symlinks files to `~/.kiro/steering/`.

### Workstream 4: SOP Enhancement Research

Research improvements across:
- Speed: parallel tasks, incremental build/test, template scaffolding
- Creativity: divergent thinking prompts, alternative solution exploration, "what if" analysis
- Quality: mutation testing, complexity thresholds, static analysis gates, dependency audits
- Reliability: chaos engineering, failure mode analysis, circuit breaker patterns
- Scalability: performance budgets, load testing templates, horizontal scaling checklists
- Missing dimensions: security (OWASP), observability, developer experience, maintainability

### Execution Plan
1. Create spec in SOP project (requirements → design → tasks)
2. Implement fixes in SOP project
3. Test by re-running reviews on this project's spec files
4. Commit and merge

## Clarifying Questions (NEED USER ANSWERS)

1. **Global Steering vs Reference-only**: Do you prefer Option C (global steering at `~/.kiro/steering/`) or Option A (reference via relative path in project steering file)? Or a hybrid?

2. **SOP repo location**: Is the SOP repo always at `../Purohit-kiro-sop/` relative to projects, or does it vary? This affects how references work.

3. **Team context**: Do you work solo or on a team? If team, do teammates use Kiro? This affects whether hooks go in the project repo (shared) or global config (personal).

4. **Review depth preference**: The multi-role reviews have 7-8 roles each. For the default auto-implement mode, do you want ALL roles to run every time, or would you prefer a "fast mode" (3-4 key roles) with full mode on-demand?

5. **Self-improvement trigger frequency**: Should the "lessons learned" prompt trigger after every task, every checkpoint, or every phase? (Every task could be noisy.)

6. **Workstream 4 scope**: The enhancement research (speed, creativity, quality, reliability, scalability) is broad. Should I research all dimensions in one pass, or prioritize? Which dimensions matter most to you right now?

7. **Test harness approach**: When testing on this project, should I actually re-run the reviews on the existing requirements.md, design.md, and tasks.md (which would modify them), or just validate the hooks/steering trigger correctly?

8. **The `multi-role-review-prompt.md`**: This file is project-specific (IPCE reverse engineering). Should it stay as-is, or should I create a generic version that any project can use?

## Files Read This Session

### SOP Files (all read in full)
- `.kiro/steering/dual-perspective-review.md`
- `.kiro/steering/sop-deferred-review.md`
- `prompts/review-requirements.md`
- `prompts/review-design.md`
- `prompts/review-tasks.md`
- `prompts/multi-role-review-prompt.md`
- `process-templates/requirements-design-tasks-cycle.md`
- `process-templates/review-gate-protocol.md`
- `process-templates/thoroughness-bar.md`
- `process-templates/incremental-task-review.md`
- `process-templates/phased-workflow.md`
- `process-templates/critic-driven-iteration.md`
- `process-templates/lessons-learned-feedback.md`
- `process-templates/bifurcated-extraction.md`
- `deferred-improvements.md`
- `sop-manifest.yaml`
- `CHANGELOG.md`

### Spec Files (all read in full)
- `.kiro/specs/visualize-reqs-design-tasks/.config.kiro`
- `.kiro/specs/visualize-reqs-design-tasks/requirements.md`
- `.kiro/specs/visualize-reqs-design-tasks/research.md`
- `.kiro/specs/visualize-reqs-design-tasks/design.md`
- `.kiro/specs/visualize-reqs-design-tasks/tasks.md`

## Web Research Completed

1. **IP Protection**: Trade secret law (DTSA), copyright for internal tools, reasonable secrecy measures, encryption/obfuscation strategies
2. **Git Strategies**: Submodules for private repos, `.gitignore` for sensitive files, `git update-index --assume-unchanged`
3. **Kiro Global Steering**: `~/.kiro/steering/` directory, applies to all workspaces, symlink strategy for centralized management, MDM deployment for enterprises
4. **Software Quality Differentiation**: Formal verification, property-based testing, operational excellence, engineering productivity in AI era
5. **Self-Improving Agents**: Autonomous improvement loops, multi-agent collaboration, AgentOps automation pipeline
6. **Development Methodology as Competitive Advantage**: Process as differentiator, structured approaches (5-phase blueprint), quality engineering embedded in SDLC

## Key Kiro Capabilities Discovered

- **Global Steering** (`~/.kiro/steering/`): Files here apply to ALL workspaces. Perfect for SOP that should be universal.
- **Workspace Steering** (`.kiro/steering/`): Project-specific. Takes precedence over global when conflicts exist.
- **Steering file references**: Can use `#[[file:<relative_path>]]` to include content from other files.
- **Hooks**: Can trigger on `fileCreated`, `postTaskExecution`, `userTriggered`, etc.
- **Symlinks**: Global steering can use symlinks to a central repo, so updates propagate automatically.

## Git State
- Branch: `main`
- Last commit: `45f33f0` (SOP incorporation)
- New uncommitted files: `design.md`, `tasks.md` (created this session by subagents)
