# Requirements Document — Codebase Transformation Toolkit

## Introduction

This document specifies the requirements for extracting a reusable, project-agnostic Java codebase transformation toolkit and a standalone methodology SOP from the current IPCE-specific reverse engineering work. The result is two private GitHub repos under `pravenpurohit`:

- **Repo A** (`purohit-kiro-sop`): A methodology SOP repo containing referenceable markdown files, steering files, review protocols, and process templates that any Kiro project can pull in. Created first — it is a hard dependency for the toolkit.
- **Repo B** (`java-codebase-transformation-toolkit`): The full transformation pipeline covering six objectives (O1→O6), where reverse engineering (O1) is the first implemented module. References the SOP repo for methodology and process templates.

This spec consolidates and supersedes two existing specs:
- `.kiro/specs/static-reverse-engineering-pipeline/` (25 requirements — IPCE-specific pipeline)
- `.kiro/specs/reusable-reverse-engineering-component/` (28 requirements — generic extraction)

All context, design decisions, and domain knowledge from both specs is retained. The IPCE pipeline becomes the quality benchmark (Tier 2 test data) rather than the primary deliverable.

### Implementation Phasing

| Phase | Scope | Blocking? |
|---|---|---|
| **Phase A (MVP)** | SOP repo, toolkit repo with O1 (reverse engineering) fully implemented, instance management, state persistence, context recovery, IPCE benchmark passing | Yes — must complete before B |
| **Phase B** | Dashboard, generic benchmark, remaining phase stubs (O2–O6) with detailed READMEs, GraphRAG AI-assisted analysis, test collection validation | No — can be deferred |
| **Phase C** | SOP self-improvement mechanism, documentation distillation | No — can be deferred |

### Repo Creation Order

SOP repo first (hard dependency), then toolkit repo. Both created via `gh` CLI under `pravenpurohit`.

### Primary Interface

The primary interface is Kiro: the user opens the toolkit repo as a Kiro workspace and interacts via chat. Kiro drives the pipeline using steering files and specs. CLI commands (`run-pipeline.sh`, etc.) are what Kiro executes under the hood, not what the user types directly. However, all CLI scripts SHALL be independently executable without Kiro — Kiro is the preferred interface but the pipeline must not depend on Kiro's availability to function.

### What Changes from the Original Pipeline

| Aspect | Original (IPCE-Specific) | Toolkit |
|---|---|---|
| Target project | Hardcoded `workspace/` pointing to IPCE | Accepts any target via instance config |
| Bounded contexts | IPCE-specific (pacs.008, camt.056, etc.) | User-defined via config or auto-discovered |
| Entrypoint config | Pre-populated with IPCE FQNs | Template configs + auto-discovery mode |
| External systems | Hardcoded IPCE externals (CSMs, IPE, ABAM) | User-defined in project config |
| Package patterns | IPCE-specific (`com.sopra.banking.ipce`) | Configurable root package |
| Output paths | `ReverseEngineering/output/` | Per-instance `output/` or configurable |
| Methodology | Implicit in prompts and hooks | Explicit SOP repo, referenceable |
| Session recovery | Manual `CONTEXT_SNAPSHOT.md` | Automated per-instance state files |
| Multi-project | Single project only | Parallel instances with isolated state |
| Steering files | IPCE-specific rules | Project-agnostic (IPCE rules in benchmark data) |

### What Stays the Same

- Bifurcated architecture (Macro-Structural + Micro-Behavioral engines)
- Tool versions (jQAssistant 2.5.0, Spoon 11.2.x, Camunda model APIs)
- Output formats (PlantUML, Mermaid, Structurizr, BPMN 2.0, DMN 1.3)
- Review gate protocol (G1–G6)
- Freshness indicators on all artifacts
- Degraded mode fallback paths
- Rendering pipeline (PlantUML, mmdc, Structurizr CLI, bpmnlint, xmllint)
- EARS pattern compliance and INCOSE quality rules for all requirements


### Toolkit Directory Structure

```
java-codebase-transformation-toolkit/
├── .kiro/
│   ├── steering/                    # Generic steering files (reference SOP repo)
│   └── specs/                       # Specs for toolkit development itself
├── phases/
│   ├── 01-reverse-engineering/      # O1 — fully implemented (Phase A)
│   │   ├── src/
│   │   ├── config/
│   │   ├── docs/
│   │   └── ...
│   ├── 02-test-generation/          # O2 — stubbed (Phase B)
│   │   └── README.md
│   ├── 03-test-execution/           # O3 — stubbed (Phase B)
│   │   └── README.md
│   ├── 04-codebase-simplification/  # O4 — stubbed (Phase B)
│   │   └── README.md
│   ├── 05-onboarding-acceleration/  # O5 — stubbed (Phase B)
│   │   └── README.md
│   └── 06-defect-resolution/        # O6 — stubbed (Phase B)
│       └── README.md
├── instances/                       # Per-target-project state
│   └── <instance-name>/
│       ├── project.yaml             # Target-specific configuration
│       ├── state.yaml               # Machine-readable progress tracking
│       ├── context.md               # Human-readable "where was I?" narrative
│       ├── session-log.md           # Append-only action log with timestamps
│       └── output/                  # Or points to target repo via config
├── test-data/
│   ├── generic-benchmark/           # Phase B
│   └── ipce-benchmark/              # Phase A
├── setup.sh
├── run-pipeline.sh
├── dashboard.sh                     # Phase B
├── dashboard.html                   # Phase B — generated, gitignored
├── README.md
└── ...
```

## Glossary

- **Toolkit**: The `java-codebase-transformation-toolkit` repository — the complete transformation pipeline covering O1–O6
- **SOP_Repo**: The `purohit-kiro-sop` repository — methodology, process templates, review protocols, and steering files
- **Target_Project**: The Java codebase being analyzed (e.g., IPCE, or any Java 17+ project)
- **Instance**: A per-target-project workspace under `instances/<name>/` with isolated configuration, state, and output
- **Project_Config**: The `project.yaml` file within an instance defining target-specific settings
- **State_File**: The `state.yaml` file within an instance tracking machine-readable progress
- **Context_File**: The `context.md` file within an instance providing human-readable session recovery narrative
- **Session_Log**: The `session-log.md` file within an instance — append-only audit trail of all actions
- **Macro_Engine**: jQAssistant → Neo4j → Cypher query processing stream (structural diagrams)
- **Micro_Engine**: Spoon AST → PlantUML/BPMN/DMN processing stream (behavioral diagrams)
- **Bridge_Script**: Python script connecting Neo4j query results to diagram formats
- **Spoon_Processor**: Custom Java class using Spoon AST framework for behavioral extraction
- **Entrypoint_Config**: JSON configuration defining extraction targets by bounded context
- **Schema_Reference**: Validated document mapping actual Neo4j labels/relationships to query patterns
- **Discovery_Script**: Python script that auto-discovers bounded contexts, entrypoints, and architectural patterns from the Neo4j graph
- **Review_Gate**: Mandatory human approval checkpoint between pipeline phases (G1–G6)
- **Collated_Document**: Final architecture document assembling all diagrams with narrative
- **Freshness_Indicator**: Timestamp + Git commit hash embedded in every generated diagram
- **Bounded_Context**: Domain-driven grouping of related classes (user-defined or auto-discovered)
- **Dual_Perspective_Review**: The critic/cheerleader/reconciliation review protocol applied to every significant artifact
- **Multi_Role_Review**: The multi-role review protocol (8 roles for requirements, 8 for design, 7 for tasks) applied on-demand or as part of the SOP quality bar
- **Dashboard**: Single-page HTML file showing all instance statuses at a glance (Phase B)
- **Benchmark**: Reference output used to validate toolkit quality — Tier 1 (generic) and Tier 2 (IPCE)
- **Phase_Stub**: A directory with a detailed README documenting objective, inputs, outputs, dependencies, and success criteria for a future phase (O2–O6)

## Traceability to Strategic Objectives

| Objective | Requirements |
|---|---|
| **O1** (Architecture & Code Comprehension) | Reqs 10–28, 30, 34 (core pipeline: scan, discover, extract, render, collate) |
| **O2** (Test Framework & Test Case Generation) | Req 36 (Phase B stub) — depends on O1 artifacts (test hints, sequence diagrams) |
| **O3** (Automated Test Execution) | Req 36 (Phase B stub) — depends on O2 test suite |
| **O4** (Codebase Simplification) | Req 36 (Phase B stub) — depends on O3 regression safety net |
| **O5** (Developer Onboarding Acceleration) | Reqs 24, 36, 38 (collated document, phase stubs, user guide) |
| **O6** (AI-Assisted Defect Resolution) | Req 36 (Phase B stub) — depends on O1 + O3 |
| **Cross-cutting** (Methodology & Process) | Reqs 1–9, 29, 31–33, 35, 37, 39–43 (SOP, instances, state, CI, benchmarks, cleanup) |

## Requirements

---

### Requirement 1: SOP Repository Creation and Structure [Phase A]

**User Story:** As a developer, I want a standalone SOP repository that captures the project-independent methodology, so that any future Kiro project can reference it for consistent thoroughness.

#### Acceptance Criteria

1. THE SOP_Repo SHALL be created as a private GitHub repository named `purohit-kiro-sop` under the `pravenpurohit` account using `gh repo create`
2. THE SOP_Repo SHALL be cloned to `/Users/praveenpurohit/Github/KiroExperiments/purohit-kiro-sop`
3. THE SOP_Repo SHALL contain its own `.kiro/` folder with steering files and hooks configured as a standalone Kiro workspace
4. THE SOP_Repo SHALL contain referenceable markdown files structured as Kiro steering files or plain markdown (format decided during design phase based on which produces better Kiro output quality)
5. THE SOP_Repo SHALL capture the following methodology elements: phased workflow, bifurcated extraction philosophy, review gate protocol, critic-driven iteration, requirements → design → tasks cycle, multi-role review protocol, and the thoroughness bar at each stage
6. THE SOP_Repo SHALL contain template files that enforce thoroughness without prescribing technology
7. THE SOP_Repo SHALL include a `CHANGELOG.md` tracking approved improvements with provenance (source project, date, rationale)
8. THE SOP_Repo SHALL include Multi-Role Review protocol templates as referenceable steering files or markdown, covering three artifact types: requirements review, design review, and task plan review. NOTE: Unlike the Dual_Perspective_Review (which runs automatically), the Multi_Role_Review is triggered on-demand when the user explicitly requests it (e.g., "run multi-role review on this document").
9. THE requirements review template SHALL define the following roles executed in order: Product Owner (business value), Business Analyst (spec quality), Solution Architect (technical feasibility), Compliance & Regulatory Analyst (audit/data handling — optional for non-regulated projects), Test & Automation Engineer (testability), Learning & Training Team Specialist (documentation/onboarding — optional), Human-in-the-Loop Governance Auditor (review gates), and Devil's Advocate (meta-challenge of all prior roles — always runs last)
10. THE design review template SHALL define the following roles executed in order: Technical Architect (technical approach), Solution Architect (abstraction level), Security & Data Flow Analyst (trust boundaries/data leakage), DevOps & Infrastructure Engineer (deployability/observability), Test & Automation Engineer (testability at every level), Developer Experience Specialist (API intuitiveness/naming), Documentation Clarity Reviewer (self-contained clarity), and Devil's Advocate
11. THE task plan review template SHALL define the following roles executed in order: Project Manager (sequencing/critical path), Technical Lead (technical alignment), Test & Automation Engineer (testing woven in), Risk & Dependency Analyst (risk sequencing/blocking tasks), Developer Experience Specialist (actionability), Human-in-the-Loop Governance Auditor (review gates in plan), and Devil's Advocate
12. EACH Multi-Role Review template SHALL use `[INSERT PATH]` placeholders for target documents and `[INSERT OBJECTIVES]` placeholders for project-specific traceability targets (e.g., O1-O6 for this project), making the templates project-agnostic
13. EACH Multi-Role Review template SHALL specify the execution mode (auto-implement by default, approval-gated on request), the additive change pattern (each role reviews the document as improved by previous roles), and the anchoring criteria (completeness, clarity, testability, consistency, traceability, feasibility, value). THE user SHALL be able to skip individual roles during execution by saying "skip this role" or specify a subset of roles upfront (e.g., "run only Product Owner, Solution Architect, and Devil's Advocate").
14. THE Multi-Role Review templates SHALL be migrated from `ReverseEngineering/prompts/review-requirements.md`, `review-design.md`, and `review-tasks.md` in this workspace to the SOP_Repo during Phase A, with IPCE-specific references (e.g., "Jakarta EE 10, not Spring", "O1-O6") replaced by generic placeholders. THE originals SHALL be deleted as part of Req 40 (IPCE workspace cleanup).
15. THE SOP_Repo SHALL include a `sop-manifest.yaml` at its root listing all required SOP files (steering files, review protocol templates, process templates), a `version` field (semver), and a `minCompatibleVersion` field so that consuming projects can validate SOP completeness and compatibility at startup (referenced by Req 5 AC2)
16. THE SOP_Repo SHALL include a `README.md` with: purpose, how to reference the SOP from another Kiro project, usage instructions for both review protocols (Dual-Perspective: automatic; Multi-Role: on-demand), and a quick-reference of all methodology elements


### Requirement 2: Dual-Perspective Review Protocol in SOP [Phase A]

**User Story:** As a developer, I want the Dual-Perspective Review Protocol encoded in the SOP repo as a steering file, so that every significant artifact in any project that references the SOP undergoes automatic critic/cheerleader/reconciliation review before being presented to the user.

#### Acceptance Criteria

1. THE SOP_Repo SHALL include the Dual_Perspective_Review protocol as a Kiro steering file that activates automatically in any project referencing the SOP
2. THE Dual_Perspective_Review SHALL apply automatically before presenting any completed requirements document, design document, task list, refined prompt, or artifact that drives implementation decisions
3. THE Dual_Perspective_Review SHALL consist of three steps: (a) Critic review evaluating scope, specificity, feasibility, completeness, consistency, risk, and user context fit; (b) Cheerleader review evaluating strengths, novel approaches, user alignment, future-proofing, and simplicity; (c) Reconciliation producing a "changes I'm making" list where the critic identified real issues with clear fixes
4. THE user SHALL NOT see the raw critic/cheerleader reviews unless explicitly requested — the protocol produces an improved artifact transparently. THE reconciliation "changes I'm making" list SHALL be logged to the active instance's `session-log.md` (when running in a toolkit instance) or to the project's session log / commit message (when running in other contexts) for audit purposes.
5. THE Dual_Perspective_Review protocol SHALL be migrated from `ReverseEngineering/prompts/dual-perspective-review-protocol.md` in this workspace to the SOP_Repo during Phase A
6. IF the user explicitly asks for a review (e.g., "review this as a critic"), THEN THE SOP_Repo steering file SHALL show the full critic/cheerleader/reconciliation output as part of the response

### Requirement 3: SOP Self-Improvement Mechanism [Phase C]

**User Story:** As a developer, I want the SOP to improve itself over time based on lessons learned from each project, so that process improvements are captured systematically rather than forgotten.

#### Acceptance Criteria

1. WHEN any pipeline phase completes, THE SOP_Repo steering file SHALL prompt Kiro to ask "Any lessons learned or process improvements from this phase?"
2. THE user SHALL be able to trigger the self-improvement mechanism manually at any time by saying "checkpoint" or "lessons learned"
3. WHEN the self-improvement mechanism is triggered, THE SOP_Repo SHALL instruct Kiro to review the current project's decisions, deviations from SOP, and new patterns discovered
4. THE self-improvement mechanism SHALL produce a concrete diff (proposed additions/changes to SOP files) with rationale for each change
5. THE self-improvement mechanism SHALL ask the user to "apply", "defer", or "discard" each proposed change — every time, without exception. DEFERRED changes SHALL be stored in a `deferred-improvements.md` in the SOP_Repo and surfaced at the start of the next project for re-evaluation.
6. WHEN a change is applied, THE SOP_Repo `CHANGELOG.md` SHALL be updated with the improvement, source project name, date, and rationale
7. IN Phase A (before the full self-improvement mechanism is implemented), WHEN the user says "checkpoint" or "lessons learned", THE Toolkit SHALL log the user's notes to the active instance's `session-log.md` with a `[LESSON]` tag for later processing when Phase C is implemented

### Requirement 4: Toolkit Repository Creation and Structure [Phase A]

**User Story:** As a developer, I want a standalone toolkit repository with the full transformation pipeline structure, so that I can reverse-engineer any Java codebase using a consistent, repeatable process.

#### Acceptance Criteria

1. THE Toolkit SHALL be created as a private GitHub repository named `java-codebase-transformation-toolkit` under the `pravenpurohit` account using `gh repo create`
2. THE Toolkit SHALL be cloned to `/Users/praveenpurohit/Github/KiroExperiments/java-codebase-transformation-toolkit`
3. THE Toolkit SHALL contain a `.kiro/` folder with generic steering files that reference the SOP_Repo for methodology and process templates
4. THE Toolkit SHALL contain a `phases/` directory with `01-reverse-engineering/` fully implemented and `02-test-generation/` through `06-defect-resolution/` as Phase_Stubs
5. THE Toolkit SHALL contain an `instances/` directory for per-target-project state
6. THE Toolkit SHALL contain a `test-data/` directory with `ipce-benchmark/` (Phase A) and `generic-benchmark/` (Phase B)
7. THE Toolkit SHALL contain `setup.sh`, `run-pipeline.sh`, and `README.md` at the root
8. THE Toolkit steering files SHALL be project-agnostic — IPCE-specific rules (e.g., "never query for Spring annotations", "ISO 20022 message type on each arrow") SHALL reside in the IPCE instance configuration or IPCE benchmark test data, not in the toolkit's steering files

### Requirement 5: SOP Enforcement as Hard Dependency [Phase A]

**User Story:** As a developer, I want the toolkit to treat the SOP repo as a hard dependency, so that it is structurally impossible to skip the methodology.

#### Acceptance Criteria

1. THE `setup.sh` SHALL require the SOP_Repo path during initial configuration and store it in a `toolkit-config.yaml` at the toolkit root
2. THE `run-pipeline.sh` SHALL check at startup that the SOP_Repo exists at the configured path and that required SOP files are present (required files: the dual-perspective review steering file, the process template directory, and the review gate protocol — defined in a `sop-manifest.yaml` at the SOP_Repo root)
3. IF the SOP_Repo is missing or unreachable, THEN THE `run-pipeline.sh` SHALL block execution with a clear error message identifying the missing dependency
4. THE `run-pipeline.sh` SHALL accept a `--reconfigure` flag that allows updating the SOP_Repo path if the repo moves or the user switches machines
5. THE Toolkit steering files SHALL import from the SOP_Repo, making methodology enforcement structural rather than optional


### Requirement 6: Parallel Instance Management [Phase A]

**User Story:** As a developer, I want to run the toolkit against multiple target repos simultaneously with fully isolated state, so that I can work on different projects without interference.

#### Acceptance Criteria

1. THE Toolkit SHALL support multiple concurrent instances under `instances/<name>/`, each with its own `project.yaml`, `state.yaml`, `context.md`, `session-log.md`, and `output/` directory
2. THE instances SHALL be fully independent — no shared mutable state between instances
3. THE `run-pipeline.sh --new <name> --target /path/to/repo` SHALL create a new instance with a skeleton `project.yaml` pre-populated from the target repo path. For detailed configuration, the user SHALL run `generate-project-config.py` (Req 9 AC6) which scans the target project and produces a comprehensive `project.yaml`.
4. THE `run-pipeline.sh --instance <name>` SHALL run or resume the named instance
5. THE `run-pipeline.sh --list` SHALL show all instances with their current phase, step, status, and last activity timestamp
6. THE `run-pipeline.sh --status <name>` SHALL show detailed state for one instance including current phase, pending decisions, and next step
7. THE `run-pipeline.sh --archive <name>` SHALL move a completed or abandoned instance to `instances/.archived/<name>/` and THE `run-pipeline.sh --delete <name>` SHALL permanently remove an instance after confirmation prompt

### Requirement 7: State Persistence per Instance [Phase A]

**User Story:** As a developer who works nights and weekends with days-long gaps, I want rich state persistence for each instance, so that I can resume exactly where I left off without re-reading everything.

#### Acceptance Criteria

1. EACH instance SHALL maintain a `state.yaml` (machine-readable) containing: current phase and step within phase, last completed review gate, timestamps (started, last activity, last checkpoint), pending user decisions, list of completed steps with timestamps, and list of files created/modified in current session
2. EACH instance SHALL maintain a `context.md` (human-readable, auto-generated after every meaningful step) containing: "Where was I?" plain English summary, "What was I doing?" last action and rationale, "What's next?" immediate next step with enough detail to resume cold, "What's pending my review?" artifacts awaiting approval, "Key decisions made so far" to prevent re-litigation, and "Open questions" needing user input
3. EACH instance SHALL maintain a `session-log.md` (append-only audit trail) recording: every action taken with timestamp and outcome, every user decision with rationale, and every file created or modified
4. THE Toolkit SHALL auto-update all three state files after every meaningful step (not just phase transitions)
5. THE `session-log.md` SHALL survive Kiro crashes — writes SHALL be flushed after each entry (not buffered), so the log always reflects the last completed step. Session logs SHALL be retained for the lifetime of the instance (no automatic purging).

### Requirement 8: Kiro Session Recovery [Phase A]

**User Story:** As a developer whose Kiro sessions frequently crash and lose context, I want automated session recovery that picks up exactly where I left off, so that I never have to manually paste context or re-explain what I was doing.

#### Acceptance Criteria

1. THE Toolkit SHALL include a Kiro steering file (`.kiro/steering/session-recovery.md`) that instructs Kiro on startup to check for instance state
2. WHEN multiple instances exist, THE steering file SHALL list all instances with their status and ask the user which one to resume
3. WHEN a single active instance exists, THE steering file SHALL auto-include that instance's `context.md` so Kiro picks up where it left off
4. THE Toolkit SHALL write a checkpoint (context.md + state.yaml + session-log.md updates) after every meaningful step
5. THE Toolkit SHALL include a Kiro hook (`agentStop`) that auto-triggers a checkpoint write, so that even unexpected stops capture state
6. IF Kiro crashes and restarts, THE steering file SHALL auto-include the active instance's `context.md` without the user having to paste anything
7. THE session recovery mechanism SHALL formalize and automate the `CONTEXT_SNAPSHOT.md` pattern proven in the IPCE work, but per-instance and with richer detail
8. WHEN no instances exist (first-run experience), THE steering file SHALL guide the user through creating their first instance by prompting for target repo path and project name, then invoking `run-pipeline.sh --new`

### Requirement 9: Project Configuration and Parameterization [Phase A]

**User Story:** As a developer, I want to point the toolkit at any Java project directory and configure it via a single `project.yaml` file per instance, so that I can reverse-engineer any Java 17+ codebase without modifying toolkit source code.

#### Acceptance Criteria

1. THE `project.yaml` SHALL support the following mandatory keys: `targetRepo` (path to the repo being analyzed), `outputDir` (where to store output), and `sopRepoPath` (path to the SOP_Repo, validated at startup)
2. THE `project.yaml` SHALL support the following optional keys: `projectName`, `rootPackage`, `sourceDirectories`, `mavenModules`, `externalSystems`, `boundedContexts`, `excludePatterns`, `appServerConfigPaths`, `databaseScriptPaths`, `testCollectionPaths`, `buildTool` (values: `maven` or `gradle`, default: `maven`), `framework` (values: `jakarta-ee`, `spring-boot`, `mixed`, or `auto-detect`, default: `auto-detect`), `layers` (ArchUnit layer definitions), and `outputGitOps` (default: `false`)
3. WHEN `outputGitOps` is set to `true`, THE Toolkit SHALL check the output branch, clean working tree, and authentication before committing. IF any check fails, THEN THE Toolkit SHALL block the commit and fall back to local-only with a warning.
4. THE Toolkit SHALL validate all mandatory keys in `project.yaml` before execution and block with a clear error listing missing keys if any are absent
5. THE Toolkit SHALL validate the `project.yaml` against a JSON Schema at `config/project-schema.json` (versioned alongside the toolkit) and report all validation errors before starting extraction
6. THE Toolkit SHALL provide a `generate-project-config.py` script that interactively generates a `project.yaml` by scanning the Target_Project's POM files, package structure, and annotation usage


### Requirement 10: Auto-Discovery of Project Structure [Phase A]

**User Story:** As a developer, I want the toolkit to automatically discover bounded contexts, entrypoints, and architectural patterns from the target project, so that I can get useful results without manually configuring every class and method.

#### Acceptance Criteria

1. WHEN the toolkit runs against a Target_Project for the first time, THE Toolkit SHALL perform automated codebase analysis detecting: build tool (Maven/Gradle), framework (Jakarta EE / Spring / both), messaging (Kafka / JMS / none), persistence (JPA / Spring Data / JDBC), and other stack characteristics
2. THE Toolkit SHALL provide a `discover-entrypoints.py` script that queries the Neo4j graph (after jQAssistant scan) to discover JAX-RS `@Path` endpoints, EJB `@MessageDriven` beans, CDI `@ApplicationScoped` services, JPA `@Entity` classes, Kafka consumer/producer classes, and Spring `@RestController`/`@Service`/`@Repository` classes
3. WHEN the discovery script completes, THE Toolkit SHALL produce draft `config/entrypoints.json`, `config/orchestrators.json`, and `config/rule-classes.json` files populated with discovered classes
4. THE Discovery_Script SHALL group discovered classes into suggested bounded contexts based on package structure and naming conventions
5. THE Discovery_Script SHALL assign default extraction depth (3 for entrypoints, 2 for orchestrators) that the operator can override
6. THE Discovery_Script SHALL produce a `discovery-report.md` summarizing: total classes found, classes per annotation type, suggested bounded contexts, suggested entrypoints, and any ambiguities requiring operator decision
7. THE operator SHALL be able to edit the generated config files before running extraction — auto-discovery produces drafts, not final configs. AFTER operator edits, THE Toolkit SHALL re-validate the config files against the JSON Schema before proceeding.
8. THE Toolkit SHALL use analysis results to dynamically select and populate template files — no IPCE-specific assumptions hardcoded anywhere
9. NOTE: The toolkit-level discovery includes Spring annotations (`@RestController`, `@Service`, `@Repository`) because the toolkit is project-agnostic. The IPCE-specific steering rule "never query for Spring annotations" applies only to IPCE instance configuration, not to the toolkit's generic discovery capability.

### Requirement 11: Parameterized Cypher Query Templates [Phase A]

**User Story:** As a developer, I want the Cypher queries to work with any Java project's package structure and annotation patterns, so that macro-analysis is not limited to any specific project's class names or package paths.

#### Acceptance Criteria

1. THE Toolkit SHALL provide parameterized Cypher query templates that accept the root package from `project.yaml` instead of hardcoding any project-specific package
2. THE `module-dependencies.cypher` template SHALL extract Maven module relationships for any multi-module Maven project
3. THE `service-call-chains.cypher` template SHALL accept configurable exclude patterns (defaulting to `java.*`, `jakarta.*`, `org.apache.*`) and configurable hop depth (defaulting to 5)
4. THE `jpa-entity-relationships.cypher` template SHALL extract entity-table mappings for any JPA-annotated project, with configurable PII field name patterns (defaulting to `account`, `iban`, `bic`, `beneficiary`, `amount`, `creditor`, `debtor` but overridable in `project.yaml`). THE PII classification is a heuristic and SHALL be flagged as "Requires Manual Compliance Review" in the output. PII-flagged fields SHALL be annotated with `[PII]` in diagram output but SHALL NOT be automatically redacted — redaction is a downstream decision.
5. THE `kafka-topology.cypher` template SHALL detect Kafka producers and consumers regardless of whether they use Jakarta EE `@MessageDriven` or Spring `@KafkaListener` annotations
6. WHEN a Cypher query template is executed, THE Macro_Engine SHALL substitute parameters from `project.yaml` and the Schema_Reference before execution
7. THE Toolkit SHALL store all `.cypher` template files in `phases/01-reverse-engineering/src/scripts/queries/` with `${PARAM}` placeholder syntax for substitutable values

### Requirement 12: Standalone Setup and Installation [Phase A]

**User Story:** As a developer, I want to clone the toolkit repository and run a single setup script to install all dependencies, so that I can start reverse-engineering a project within 15 minutes of cloning.

#### Acceptance Criteria

1. THE Toolkit SHALL provide a `setup.sh` script that installs all required tools: Java 17+ (via SDKMAN or Homebrew), Maven, Python 3.11+, PlantUML, Mermaid CLI (`mmdc`), Structurizr CLI (for DSL validation only — generation is handled by `cypher-to-structurizr.py`), bpmnlint, and xmllint
2. WHEN `setup.sh` is executed, THE Toolkit SHALL create a Python virtual environment and install all Python dependencies from `requirements.txt`
3. THE `setup.sh` SHALL download tool JARs (jQAssistant 2.5.0, Spoon 11.2.x, Camunda model APIs, ArchUnit) into the `tools/` directory with version pinning
4. THE `setup.sh` SHALL verify each tool installation by running a version check command and reporting pass/fail for each tool
5. THE `setup.sh` SHALL support macOS ARM (Apple Silicon) and Linux x86_64 as primary platforms, with documented workarounds for other platforms
6. THE `setup.sh` SHALL require the SOP_Repo path during initial configuration and store it in `toolkit-config.yaml`
7. IF a required tool is already installed at a compatible version, THEN THE `setup.sh` SHALL skip that tool and report "already installed"
8. THE `setup.sh` SHALL verify minimum system requirements: 16 GB RAM (recommended; 8 GB minimum with LIGHTWEIGHT_MODE), 10 GB free disk space, and macOS ARM or Linux x86_64. IF requirements are not met, THE script SHALL warn but not block installation.
9. IF any tool installation fails, THE `setup.sh` SHALL continue installing remaining tools and produce a summary at the end listing passed/failed installations with diagnostic messages for each failure

### Requirement 13: jQAssistant Configuration and Scan (Parameterized) [Phase A]

**User Story:** As a developer, I want the jQAssistant scan to work with any Maven-based Java project, so that a Neo4j graph is populated with structural relationships regardless of the target project's specific structure.

#### Acceptance Criteria

1. THE Toolkit SHALL generate a `.jqassistant.yml` configuration file dynamically based on `project.yaml`, declaring plugins appropriate for the Target_Project's technology stack (Java, CDI, EJB, JPA, Maven, and optionally Spring)
2. WHEN the scan is executed against the Target_Project, THE Macro_Engine SHALL populate a Neo4j graph containing Class, Method, Field, Annotation, and Maven Project nodes
3. THE Toolkit SHALL detect whether the Target_Project uses Jakarta EE or Spring (or both) and configure jQAssistant plugins accordingly
4. IF a jQAssistant plugin fails to load, THEN THE Toolkit SHALL log a diagnostic message identifying the failed plugin and provide a fallback Cypher query using raw annotation nodes
5. THE `.jqassistant.yml` SHALL pin specific versions for all declared plugins to ensure reproducible graph schemas across environments
6. THE Toolkit SHALL verify plugin loading immediately after scan by running plugin verification queries and reporting any zero-count results
7. THE Toolkit SHALL support scanning projects that use Gradle instead of Maven by accepting a `buildTool` field in `project.yaml`
8. THE Toolkit SHALL manage the Neo4j embedded instance lifecycle: start Neo4j as part of the jQAssistant scan phase, keep it running for downstream Cypher queries and bridge scripts (Phase 4), and shut it down after the macro-analysis phase completes. Connection details (bolt URL, credentials) SHALL be written to `{instance}/neo4j-connection.yaml` for downstream scripts.


### Requirement 14: Schema Discovery and Validation (Generic) [Phase A]

**User Story:** As a developer, I want schema discovery to work with any scanned project's graph, so that Cypher queries are validated against the actual graph schema regardless of the target project.

#### Acceptance Criteria

1. WHEN the jQAssistant scan completes, THE Toolkit SHALL generate a `schema-reference.md` listing all node labels, relationship types, and their counts
2. THE Schema_Reference SHALL include an Annotation Coverage table showing the count of classes annotated with each detected annotation type (Jakarta EE, Spring, or both — based on what the scan found)
3. THE Schema_Reference SHALL include a Query Template Validation table confirming that each parameterized Cypher query template matches the actual graph schema, with per-query status (✅ or ❌) and suggested corrective action for failures
4. IF any expected node label or relationship type is missing from the graph, THEN THE Toolkit SHALL flag the discrepancy and suggest a corrective action (plugin reload, fallback query, or skip that query)
5. THE Schema_Reference SHALL check for both `jakarta.*` and legacy `javax.*` annotation namespaces. IF any `javax.*` annotations are found, THE Toolkit SHALL flag the affected modules and select the appropriate namespace-specific Cypher query variant (the toolkit SHALL maintain dual-namespace query variants for all annotation-dependent queries).

### Requirement 15: Python Bridge Scripts (Parameterized) [Phase A]

**User Story:** As a developer, I want the Python bridge scripts to transform Cypher query results into diagrams using project-specific naming and paths, so that structural diagrams are generated automatically for any target project.

#### Acceptance Criteria

1. THE Bridge_Script `cypher-to-plantuml.py` SHALL accept `--query`, `--neo4j`, `--output`, and `--config` (pointing to `project.yaml`) parameters
2. THE Bridge_Script `extract-macro-diagrams.py` SHALL accept `--neo4j`, `--output-plantuml`, `--output-mermaid`, and `--config` parameters
3. WHEN a module dependency query is executed, THE Bridge_Script SHALL produce a PlantUML component diagram using the Target_Project's module names (not hardcoded names)
4. THE Bridge_Script SHALL embed a Freshness_Indicator (timestamp and Git commit short hash) in every generated diagram file
5. IF the Neo4j connection fails, THEN THE Bridge_Script SHALL exit with a non-zero exit code and a descriptive error message
6. THE Bridge_Script SHALL apply a configurable naming convention for output files, defaulting to `{bounded-context}-{diagram-type}.puml`
7. THE Bridge_Script SHALL produce a `kafka-topology.csv` alongside the Kafka topology diagram for regression baseline comparison
8. IF any individual query fails, THEN THE Bridge_Script SHALL log the error and continue processing remaining queries
9. THE Bridge_Script SHALL use the official `neo4j` Python driver (not `py2neo`)

### Requirement 16: Spoon Sequence Diagram Extractor (Parameterized) [Phase A]

**User Story:** As a developer, I want the Spoon sequence extractor to work with any Java project's entrypoints, so that behavioral flows are documented for any target project's bounded contexts.

#### Acceptance Criteria

1. THE Spoon_Processor `SpoonSequenceExtractor.java` SHALL accept `--entrypoints` (pointing to `config/entrypoints.json`), `--output` directory, and `--project-dir` parameters
2. WHEN executed, THE Spoon_Processor SHALL parse the Target_Project's source code using Spoon 11.2.x+ and trace method invocations from each configured entrypoint to the configured depth limit
3. THE Spoon_Processor SHALL use exclude patterns from the entrypoint config (not hardcoded patterns), defaulting to `java.*`, `jakarta.*`, `org.apache.*`
4. THE Spoon_Processor SHALL produce one PlantUML sequence diagram `.puml` file per entrypoint, using the `outputFile` name from the configuration
5. THE Spoon_Processor SHALL group participants into PlantUML `box` sections by architectural layer, with layer detection based on annotation patterns (configurable, not hardcoded to any project's layer names)
6. THE Spoon_Processor SHALL use `autonumber` for call sequence numbering
7. THE Spoon_Processor SHALL include a title containing the bounded context name from the entrypoint configuration
8. WHEN the Spoon classpath is provided, THE Spoon_Processor SHALL resolve cross-module method calls using the compiled dependency JARs
9. IF type resolution fails for a method call, THEN THE Spoon_Processor SHALL include the call in the diagram with an `[unresolved]` annotation. IF all type resolution fails (no classpath available), THE Toolkit SHALL operate in degraded mode per Req 28.
10. FOR EACH sequence diagram produced, THE Spoon_Processor SHALL generate a companion `*-test-hints.md` file containing: (a) mock boundaries, (b) input variations from branch conditions, (c) error paths from try-catch blocks, (d) suggested test skeleton with `@Test` method names
11. THE Spoon_Processor SHALL be configured with sufficient JVM heap (recommended minimum: 8 GB via `-Xmx8g`) and SHALL process one bounded context at a time to manage memory consumption

### Requirement 17: Spoon BPMN Business Flow Extractor (Parameterized) [Phase A]

**User Story:** As a developer, I want the BPMN extractor to work with any Java project's orchestrator services, so that business process flows are documented for any target project.

#### Acceptance Criteria

1. THE Spoon_Processor `SpoonBpmnExtractor.java` SHALL accept `--services` (pointing to `config/orchestrators.json`), `--output` directory, and `--project-dir` parameters
2. WHEN executed, THE Spoon_Processor SHALL analyze the control flow of each configured orchestrator class and produce a Camunda BPMN 2.0 XML file
3. THE Spoon_Processor SHALL map method calls to BPMN Service Tasks, conditional branches to Exclusive Gateways, loops to BPMN loop markers, parallel streams to Parallel Gateways, and try-catch blocks to Error Boundary Events
4. THE Spoon_Processor SHALL produce one `.bpmn` file per configured orchestrator, using the `outputFile` name from the configuration
5. THE Spoon_Processor SHALL annotate each BPMN Service Task with the source method name for traceability
6. THE Spoon_Processor SHALL embed a Freshness_Indicator as a BPMN documentation element
7. WHEN the generated `.bpmn` file is validated, THE output SHALL pass `bpmnlint` and `xmllint --schema` against the BPMN 2.0 XSD without errors. NOTE: Initial implementation may produce structurally valid but semantically approximate BPMN — human review at G4 validates business accuracy of the mapping from Java control flow to BPMN semantics.
8. FOR EACH BPMN file produced, THE Spoon_Processor SHALL generate a companion `*-bpmn-test-hints.md` file containing gateway decision test cases and error boundary negative test cases
9. THE Spoon_Processor SHALL support an optional `--emit-json` flag that outputs a structured intermediate JSON representation for debugging

### Requirement 18: Spoon DMN Decision Table Extractor (Parameterized) [Phase A]

**User Story:** As a developer, I want the DMN extractor to work with any Java project's rule classes, so that business rules are documented as auditable decision tables for any target project.

#### Acceptance Criteria

1. THE Spoon_Processor `SpoonDmnExtractor.java` SHALL accept `--classes` (pointing to `config/rule-classes.json`), `--output` directory, and `--project-dir` parameters
2. WHEN executed, THE Spoon_Processor SHALL analyze if-else chains, switch statements, and conditional expressions in each configured rule class and produce a Camunda DMN 1.3 XML file
3. THE Spoon_Processor SHALL map each condition to a DMN input column and each outcome to a DMN output column
4. THE Spoon_Processor SHALL set the DMN hit policy based on the control flow structure (FIRST for if-else chains, UNIQUE for switch statements)
5. THE Spoon_Processor SHALL produce one `.dmn` file per configured rule class, using the `outputFile` name from the configuration
6. THE Spoon_Processor SHALL produce a companion markdown table as a human-readable fallback alongside each `.dmn` file
7. WHEN the generated `.dmn` file is validated, THE output SHALL pass `xmllint` well-formedness check and namespace validation against the DMN 1.3 namespace
8. FOR EACH DMN file produced, THE Spoon_Processor SHALL generate a companion `*-dmn-test-cases.md` file containing one test case per DMN rule row and boundary value test cases
9. THE Spoon_Processor SHALL perform POJO field type resolution via Spoon's type system to assign correct DMN types, with generic type unwrapping for `Optional<T>`, `List<T>`, etc.
10. IF type resolution is unavailable, THEN THE Spoon_Processor SHALL fall back to `string` type with `[unresolved-type]` annotations and flag the table as "Review: Blocked — types unresolved"


### Requirement 19: Entrypoint Configuration Templates and Examples [Phase A]

**User Story:** As a developer, I want example configuration files and templates for different project types, so that I can quickly configure the toolkit for my specific project without starting from scratch.

#### Acceptance Criteria

1. THE Toolkit SHALL provide `config/entrypoints.json.example`, `config/orchestrators.json.example`, and `config/rule-classes.json.example` with documented field descriptions and placeholder values
2. THE Toolkit SHALL provide example configurations in `test-data/ipce-benchmark/config/` containing the original IPCE-specific configs as a reference for complex Jakarta EE projects
3. THE Toolkit SHALL provide example configurations in `examples/spring-boot/` demonstrating how to configure the toolkit for a Spring Boot project with `@RestController`, `@Service`, and `@Repository` patterns
4. THE Toolkit SHALL provide example configurations in `examples/minimal/` demonstrating the minimum viable configuration for a simple single-module Maven project
5. THE Entrypoint_Config files SHALL support adding new bounded contexts and entrypoints without modifying extractor code
6. EACH Entrypoint_Config file SHALL include a metadata header recording `last-modified-by`, `date`, and `validated-against` (schema-reference commit hash)
7. THE Toolkit SHALL provide a documented procedure in the user guide for populating config files from Schema Discovery and auto-discovery outputs

### Requirement 20: Structurizr C4 Architecture Generation (Parameterized) [Phase A]

**User Story:** As a developer, I want to generate C4 architecture views for any target project, so that system context, container, and component views are produced automatically from the Neo4j graph.

#### Acceptance Criteria

1. THE Toolkit SHALL provide a `cypher-to-structurizr.py` script that queries Neo4j and produces a `workspace.dsl` file
2. THE `workspace.dsl` SHALL define a C4 System Context view using the Target_Project name from `project.yaml` and external systems defined in `config/external-systems.json` (not hardcoded)
3. THE `workspace.dsl` SHALL define a C4 Container view showing each deployable module, databases, message brokers, and caches as defined in `project.yaml`
4. THE `workspace.dsl` SHALL define at least one C4 Component view showing annotated components within a container, with technology labels derived from detected annotations
5. WHEN `structurizr-cli validate -workspace workspace.dsl` is executed, THE generated DSL SHALL pass validation without errors
6. THE `cypher-to-structurizr.py` script SHALL accept `--neo4j`, `--output`, and `--config` parameters
7. THE `workspace.dsl` SHALL include a Freshness_Indicator in the workspace description field

### Requirement 21: ArchUnit Architecture Enforcement (Parameterized) [Phase A]

**User Story:** As a developer, I want ArchUnit tests that validate layer dependencies for any Java project, so that architectural rules are enforced and component dependency diagrams are generated automatically.

#### Acceptance Criteria

1. THE Toolkit SHALL provide a parameterized `ArchitectureEnforcementTest.java` that reads layer definitions from `project.yaml` instead of hardcoding project-specific package patterns
2. THE `project.yaml` SHALL support a `layers` section defining layer names and their package patterns (e.g., `rest: ["..jaxrs..", "..controller.."]`, `service: ["..business..", "..service.."]`, `dao: ["..database..", "..dao..", "..repository.."]`)
3. WHEN `mvn test -Dtest=ArchitectureEnforcementTest` is executed against the Target_Project, THE ArchUnit test SHALL produce PlantUML component dependency `.puml` files
4. THE ArchUnit test SHALL include a test gap detection rule that identifies REST endpoints (JAX-RS `@Path` or Spring `@RestController`) with no corresponding test class
5. THE ArchUnit test gap detection rule SHALL produce a test gap report in markdown table format
6. IF no `layers` section is defined in `project.yaml`, THEN THE Toolkit SHALL use sensible defaults for common Jakarta EE and Spring Boot layer patterns

### Requirement 22: Spoon Classpath Assembly (Generic) [Phase A]

**User Story:** As a developer, I want automated classpath assembly that works with any Maven or Gradle project, so that Spoon's cross-module type resolution works regardless of the target project's build structure.

#### Acceptance Criteria

1. WHEN compilation completes, THE Toolkit SHALL collect all compiled module JARs (excluding test and sources JARs) into `tools/spoon-classpath/`, handling both JAR and WAR/EAR module types (including `target/classes/` for non-JAR modules)
2. THE Toolkit SHALL verify that the classpath contains JARs for modules listed in `project.yaml`'s `mavenModules` (or auto-discovered modules)
3. WHEN Spoon extractors are invoked, THE Toolkit SHALL pass the assembled classpath via the `-cp` flag
4. IF full compilation failed, THEN THE Toolkit SHALL assemble a partial classpath from successfully compiled modules and available framework JARs from the local Maven/Gradle repository
5. THE Toolkit SHALL support Gradle projects by detecting the Gradle output directory (via `gradle properties` or `build.gradle` parsing) instead of assuming Maven `target/` directories, when `buildTool: gradle` is set in `project.yaml`

### Requirement 23: Diagram Rendering Pipeline (Standalone) [Phase A]

**User Story:** As a developer, I want all generated diagram source files rendered to SVG with validation, so that diagrams are viewable without specialized tools.

#### Acceptance Criteria

1. WHEN PlantUML `.puml` files exist in the output directory, THE Toolkit SHALL render them to SVG using `plantuml -tsvg`
2. WHEN Mermaid `.mmd` files exist in the output directory, THE Toolkit SHALL render them to SVG using `mmdc`
3. WHEN BPMN `.bpmn` files exist, THE Toolkit SHALL validate them using `bpmnlint` and `xmllint`. IF a BPMN file fails validation, THEN THE Toolkit SHALL report the error and skip rendering that file without aborting.
4. WHEN DMN `.dmn` files exist, THE Toolkit SHALL validate them as well-formed XML using `xmllint`. IF a DMN file fails validation, THEN THE Toolkit SHALL report the error and skip rendering that file without aborting.
5. IF a PlantUML file fails syntax validation (`plantuml -checkonly`), THEN THE Toolkit SHALL report the error and skip rendering that file without aborting
6. IF a Mermaid file fails syntax validation (`mmdc --parseOnly`), THEN THE Toolkit SHALL report the error and skip rendering that file without aborting
7. THE Toolkit SHALL produce draw.io XML exports for key high-level diagrams (configurable list in `project.yaml`, defaulting to C4 System Context, C4 Container, module dependency graph)
8. THE Toolkit SHALL render key diagrams at 1920×1080 resolution (slide-ready) in `output/rendered/slides/`

### Requirement 24: Collated Architecture Document Assembly (Generic) [Phase A]

**User Story:** As a developer, I want all generated diagrams and analysis results assembled into a structured architecture document for any target project, so that the output is a self-contained reference usable by any stakeholder.

#### Acceptance Criteria

1. THE Toolkit SHALL produce a collated document at `{output-dir}/collated/` with main sections `00-overview.md` through `07-cross-cutting-concerns.md`, appendices, and an `assets/` subdirectory
2. THE Collated_Document SHALL use the Target_Project name from `project.yaml` in all headings and references (not hardcoded project names)
3. THE `00-overview.md` SHALL contain: a Training Team Reading Guide (explaining the three-tier abstraction, suggesting reading order by audience — architect, developer, tester, business analyst — and linking to the glossary), a Business Glossary with `<!-- GLOSSARY-START -->` / `<!-- GLOSSARY-END -->` extraction markers, a Bounded Context Map (from `project.yaml` or auto-discovered), a Diagram Consumer Guide, and a Module-to-Section Cross-Reference table
4. THE Collated_Document SHALL follow a three-tier abstraction: Tier 1 (High Level: overview, technical architecture), Tier 2 (Mid Level: functional architecture, data flow, cross-cutting), Tier 3 (Low Level: sequences, business flows, decision tables)
5. EACH section SHALL follow the narrative template: Context → Diagram → Reading Guide → Key Findings → Known Limitations → Cross-References → Review Status
6. THE Toolkit SHALL verify completeness: every defined bounded context represented, every diagram type represented, every section references at least one asset. IF any check fails, THE Toolkit SHALL insert a `<!-- COMPLETENESS WARNING: {missing item} -->` banner and list all warnings in the pipeline-run-summary.
7. WHEN the `--export-pdf` flag is passed (or `exportPdf: true` in `project.yaml`), THE Toolkit SHALL generate a PDF export at `{output-dir}/collated/{project-name}-architecture.pdf` with all SVGs embedded inline. IF PDF generation fails, THE Toolkit SHALL fall back to a self-contained HTML export at `{output-dir}/collated/{project-name}-architecture.html` with SVGs inlined as `<img>` tags, and log the PDF failure reason. PDF/HTML export is optional — the collated markdown documents are the primary output.
8. THE Collated_Document SHALL be entirely self-contained — readable without access to the Target_Project source code
9. THE Toolkit SHALL extract the Business Glossary into a standalone `glossary.md` for independent distribution


### Requirement 25: Infrastructure Reference Extraction (Generic) [Phase A]

**User Story:** As a developer, I want to extract infrastructure configuration from application server config files for any target project, so that runtime wiring is documented alongside code-level analysis.

#### Acceptance Criteria

1. THE Toolkit SHALL scan application server configuration files at paths specified in `project.yaml`'s `appServerConfigPaths` (supporting Open Liberty `server.xml`, WildFly `standalone.xml`, Tomcat `context.xml`, and Spring `application.yml`/`application.properties`)
2. THE Toolkit SHALL produce an `infrastructure-reference.md` at `{output-dir}/infrastructure-reference.md`
3. THE infrastructure reference SHALL include tables for Datasources, Message Queue configurations, and Enabled Features/Starters (adapted to the detected application server type)
4. IF no `appServerConfigPaths` are specified and none are auto-detected, THEN THE Toolkit SHALL skip infrastructure extraction and note the skip in the pipeline summary

### Requirement 26: Freshness Indicators and Diagram Metadata [Phase A]

**User Story:** As a diagram consumer, I want every generated diagram to include a visible timestamp and source commit hash, so that I can immediately assess whether the diagram is current.

#### Acceptance Criteria

1. THE Toolkit SHALL embed a Freshness_Indicator (timestamp `YYYY-MM-DD HH:MM` + Git commit short hash) in every PlantUML file as `center footer`
2. THE Toolkit SHALL embed a Freshness_Indicator in every Mermaid file as a comment line
3. THE Toolkit SHALL embed a Freshness_Indicator in the Structurizr DSL workspace description
4. THE Toolkit SHALL embed a Freshness_Indicator as a BPMN/DMN documentation element
5. WHEN running in CI, THE Toolkit SHALL use the CI-provided commit SHA; locally, THE Toolkit SHALL use `git rev-parse --short HEAD`
6. EVERY `*-test-hints.md` file SHALL include a freshness indicator as the first line
7. IF the Target_Project is not a Git repository, THEN THE Toolkit SHALL use "no-git" as the commit hash placeholder

### Requirement 27: Pipeline Orchestration Script [Phase A]

**User Story:** As a developer, I want a single orchestration script that chains all pipeline phases with prerequisite checks, review gate pauses, and instance awareness, so that the entire extraction workflow is automated.

#### Acceptance Criteria

1. THE Toolkit SHALL provide a `run-pipeline.sh` script orchestrating the pipeline steps: Phase 0 (Compile) → Phase 1 (Smoke Test) → Phase 2 (ArchUnit) → Phase 3 (jQAssistant Scan + Neo4j startup) → Phase 4 (Schema Discovery + Cypher Queries + Structurizr C4) → Phase 5 (Spoon Extraction) → Phase 6 (Render + Collate + Neo4j shutdown)
2. THE script SHALL accept `--new <name> --target /path/to/repo` (create instance), `--instance <name>` (run/resume), `--list` (show all), `--status <name>` (show detail), `--phase <N>`, `--bounded-context <name>`, and `--reconfigure` parameters
3. BEFORE each phase, THE script SHALL verify prerequisites (e.g., compilation before scan, scan before queries) AND check that the Target_Project's Git HEAD matches the commit recorded at the last scan. IF the commit has changed, THE script SHALL warn the user that source may have changed since the last scan and offer to re-run from Phase 0. THE user can bypass this check with `--force`.
4. WHEN a mandatory Review_Gate is reached (G1–G6), THE script SHALL pause and prompt for approval (`approve`, `approve-with-corrections`, or `reject`). ON `reject`, THE script SHALL log the rejection reason to the instance's session-log.md and exit, requiring the user to fix the issue and re-run the phase. ON `approve-with-corrections`, THE script SHALL log the corrections to session-log.md and re-run validation for the current phase before proceeding.
5. IF any phase fails, THE script SHALL log the error, suggest corrective actions, and exit
6. THE script SHALL log phase start/end times and exit codes to `{instance}/output/pipeline-run.log`
7. WHEN the pipeline completes (or is aborted), THE script SHALL produce a `pipeline-run-summary.md` consolidating: phases executed, artifacts produced (count by type), errors encountered, review gate status, and total elapsed time
8. THE Toolkit SHALL be idempotent — re-running any phase SHALL overwrite previous outputs for that phase without requiring manual cleanup
9. THE script SHALL append a timestamped entry to `{instance}/output/pipeline-run-history.log` (cumulative, never overwritten)
10. THE script SHALL support a `--skip-gates` flag for fully automated CI execution that bypasses ALL review gate pauses
11. THE script SHALL check at startup that the SOP_Repo exists at the configured path and that required SOP files are present

### Requirement 28: Degraded Mode and Fallback Paths [Phase A]

**User Story:** As a developer, I want the toolkit to support degraded execution modes when compilation fails or plugins are incompatible, so that partial extraction is still possible for any target project.

#### Acceptance Criteria

1. IF compilation fails, THEN THE Toolkit SHALL support source-only extraction using Spoon `--no-classpath` and JavaParser
2. IF jQAssistant plugins fail to load, THEN THE Toolkit SHALL fall back to raw annotation queries
3. IF Spoon type resolution fails, THEN THE Toolkit SHALL process one module at a time and annotate unresolved calls with `[unresolved]`
4. WHEN operating in degraded mode, THE Toolkit SHALL document reduced capabilities in the collated document overview and in the pipeline run summary

### Requirement 29: Spring Boot Compatibility [Phase A]

**User Story:** As a developer working with Spring Boot projects, I want the toolkit to detect and handle Spring annotations alongside Jakarta EE annotations, so that the toolkit works with the most common Java project types.

#### Acceptance Criteria

1. WHEN the Target_Project uses Spring Boot annotations (`@RestController`, `@Service`, `@Repository`, `@Component`, `@KafkaListener`, `@JmsListener`), THE Toolkit SHALL detect them during jQAssistant scan and auto-discovery
2. THE Discovery_Script SHALL map Spring annotations to equivalent extraction targets: `@RestController` → JAX-RS `@Path` equivalent, `@Service` → CDI service equivalent, `@Repository` → DAO equivalent
3. THE Cypher query templates SHALL include Spring-specific query variants that detect Spring stereotype annotations alongside Jakarta EE annotations
4. THE ArchUnit layer definitions SHALL support Spring Boot package conventions (`..controller..`, `..service..`, `..repository..`) as defaults when Spring Boot is detected
5. THE Toolkit SHALL support mixed projects that use both Jakarta EE and Spring annotations in the same codebase. NOTE: Mixed-project support is best-effort — the discovery report SHALL flag modules with mixed annotation frameworks as requiring manual review of the annotation mapping.

### Requirement 30: Smoke Test for Toolchain Validation [Phase A]

**User Story:** As a developer, I want a self-contained smoke test that validates the entire toolchain end-to-end on a bundled canary project, so that I can verify the toolkit works before pointing it at my real project.

#### Acceptance Criteria

1. THE Toolkit SHALL provide a minimal smoke test project at `phases/01-reverse-engineering/smoke-test/` with a `pom.xml`, at least one JAX-RS resource, one CDI service, one EJB, one JPA entity, and one Kafka consumer class — using generic names (not project-specific)
2. WHEN `run-smoke-test.sh` is executed, THE Toolkit SHALL compile the canary project, run ArchUnit, scan with jQAssistant, execute at least one Cypher query, generate a Structurizr DSL, and run Spoon on one entrypoint
3. WHEN the smoke test completes, THE Toolkit SHALL verify that output files exist in the expected output directories AND that generated PlantUML files contain at least one `participant` and one `->` arrow (minimal structural validation beyond file existence)
4. IF any smoke test step fails, THEN THE Toolkit SHALL report the failure with a diagnostic message identifying the failed step and likely cause
5. WHEN the smoke test Spoon extraction completes, THE Toolkit SHALL verify that at least one `*-test-hints.md` companion file exists
6. THE `run-smoke-test.sh` SHALL execute all steps in sequence and exit with a non-zero code on first failure, printing a summary of passed/failed steps
7. THE smoke test SHALL run independently of any Target_Project — it uses only the bundled canary project


### Requirement 31: IPCE Quality Benchmark (Tier 2) [Phase A]

**User Story:** As a developer, I want the current IPCE pipeline output stored as a quality benchmark, so that the toolkit's output can be validated against a known-good reference.

#### Acceptance Criteria

1. THE Toolkit SHALL store the current IPCE pipeline workflow (requirements.md, design.md, `ReverseEngineering/docs/*`, recipes, prompts) in `test-data/ipce-benchmark/` as reference output
2. THE Toolkit SHALL copy current `ReverseEngineering/docs/` to `test-data/ipce-benchmark/docs/` as-is (reference/test data)
3. WHEN the toolkit is run fresh against the IPCE codebase, THE output SHALL be compared against the benchmark
4. THE benchmark comparison SHALL verify that toolkit output quality is equal to or better than the reference by comparing: (a) diagram types produced per bounded context (count and type match), (b) collated document section coverage (all sections present), (c) bounded context coverage (all configured contexts represented), and (d) structural completeness (no `COMPLETENESS WARNING` banners). IF the comparison fails, THE Toolkit SHALL produce a `benchmark-gap-report.md` listing specific deficiencies for targeted improvement.
5. THE IPCE benchmark SHALL include IPCE-specific steering rules (e.g., "ISO 20022 message type on each arrow", "never query for Spring annotations") as instance-level configuration, not toolkit-level steering
6. THE testing sequence SHALL always run Tier 1 (generic benchmark, when available) first, then Tier 2 (IPCE benchmark). Failures trigger toolkit improvement.
7. THE Toolkit SHALL provide a `run-benchmark.sh` script that automates the benchmark comparison and produces a pass/fail report. THE `run-benchmark.sh --all` SHALL run smoke test + all available benchmarks in sequence and exit with a non-zero code if any benchmark fails.

### Requirement 32: Generic Quality Benchmark (Tier 1) [Phase B]

**User Story:** As a developer, I want a generic benchmark project that validates the toolkit is truly project-agnostic, so that I can be confident it works for both Jakarta EE and Spring projects.

#### Acceptance Criteria

1. THE Toolkit SHALL provide a minimal multi-module Maven project at `test-data/generic-benchmark/` with: one JAX-RS resource, one Spring `@RestController`, one CDI service, one JPA entity, and one Kafka consumer — covering BOTH Jakarta EE and Spring patterns
2. THE generic benchmark SHALL validate that the toolkit produces thorough output without project-specific knowledge
3. EVERY toolkit run SHALL pass the generic benchmark as a baseline quality gate
4. THE generic benchmark SHALL be run before the IPCE benchmark in the testing sequence

### Requirement 33: CI/CD Pipeline (GitHub Actions + GitLab Template) [Phase A]

**User Story:** As a developer, I want CI/CD pipeline definitions for both GitHub Actions and GitLab CI, so that the toolkit can be automated in either platform.

#### Acceptance Criteria

1. THE Toolkit SHALL provide a GitHub Actions workflow at `.github/workflows/ci.yml` with jobs: `smoke-test`, `compile`, `architecture-scan`, `macro-analysis`, `micro-analysis`, `render`, and `collate`
2. THE Toolkit SHALL provide a GitLab CI template at `.gitlab-ci.yml.template` with equivalent stages that users can copy and adapt
3. THE CI pipeline SHALL combine jQAssistant scan and macro-analysis in a single job with a health-check loop (max 60 seconds) for Neo4j readiness including bolt protocol verification
4. THE CI pipeline SHALL run each Spoon extractor in a separate JVM process with `-Xmx8g` heap and explicit JAR paths
5. THE CI pipeline SHALL validate all artifacts before rendering with configurable retry threshold
6. THE CI pipeline SHALL include a regression check job comparing key outputs against saved baselines using `diff` with freshness indicators excluded
7. THE CI pipeline SHALL default to `LIGHTWEIGHT_MODE=true` (skipping Spoon extraction) on runners with less than 16GB RAM. Full mode (including Spoon) SHALL be opt-in via `LIGHTWEIGHT_MODE=false` on runners with sufficient resources.
8. THE CI pipeline SHALL support a `GATES_APPROVED` variable or file for selectively approving specific review gates in CI mode (unlike `--skip-gates` which bypasses all gates, `GATES_APPROVED` allows granular per-gate approval)

### Requirement 34: Database Cross-Reference Analysis (Generic) [Phase A]

**User Story:** As a developer, I want to cross-reference JPA entities against database scripts for any target project, so that unmapped tables and native SQL bypasses are identified regardless of the project.

#### Acceptance Criteria

1. THE Toolkit SHALL cross-reference JPA entities against database SQL scripts at paths specified in `project.yaml`'s `databaseScriptPaths` to identify unmapped tables, stored procedures, triggers, and views not visible through JPA
2. THE Toolkit SHALL detect native SQL queries (`createNativeQuery`, `@NamedNativeQuery`) that bypass JPA abstraction and flag them for manual review
3. IF no `databaseScriptPaths` are specified in `project.yaml`, THEN THE Toolkit SHALL skip database cross-reference analysis and note the skip in the pipeline summary
4. THE database cross-reference report SHALL be generated at `{output-dir}/database-cross-reference.md`

### Requirement 35: GraphRAG AI-Assisted Analysis (Optional) [Phase B]

**User Story:** As a developer, I want optional AI-assisted analysis over the Neo4j graph to accelerate understanding of complex business logic in any target project.

#### Acceptance Criteria

1. THE Toolkit SHOULD support a Phase 3.5 step using jQAssistant GraphRAG for semantic summaries over the Neo4j graph
2. WHEN GraphRAG is available, THE Toolkit SHOULD use it to refine the entrypoint list by generating bounded context insights
3. THE Toolkit SHALL always validate GraphRAG output against manual Cypher query results
4. THE Toolkit SHALL prefer local Ollama over cloud LLM APIs. THE script SHALL require an explicit `--allow-cloud-llm` flag to enable cloud API usage; without this flag, only local Ollama SHALL be attempted.
5. WHEN cloud LLM is used (via `--allow-cloud-llm`), THE Toolkit SHALL NOT send source code content or PII-flagged field values to the cloud API — only structural metadata (class names, method signatures, annotation types, and package structure)
6. IF GraphRAG is unavailable, THE Toolkit SHALL fall back to manual analysis without blocking pipeline execution

### Requirement 36: Phase Stubs for O2–O6 [Phase B]

**User Story:** As a developer, I want detailed README stubs for each future phase (O2–O6), so that future-me has enough context to implement them without re-reading the original planning documents.

#### Acceptance Criteria

1. EACH Phase_Stub directory (`phases/02-test-generation/` through `phases/06-defect-resolution/`) SHALL contain a `README.md` with: objective summary, inputs from prior phases (listing specific artifact file names and formats), outputs produced, dependencies on other phases, success criteria, a "Prerequisites from Prior Phases" section listing consumed artifacts, and enough context for cold-start implementation
2. THE `02-test-generation/README.md` SHALL describe O2 (Automated Test Framework & Test Case Generation) including: dependency on O1 artifacts, AI-assisted test generation approach, ISO 20022 payment flow coverage targets, and integration with the reverse-engineered sequence diagrams and test hints
3. THE `03-test-execution/README.md` SHALL describe O3 (Automated Test Execution) including: CI/CD pipeline integration, regression safety net establishment, and dependency on O2 test suite
4. THE `04-codebase-simplification/README.md` SHALL describe O4 (Eliminate CSM Connector Duplication) including: ~70% duplication target, shared abstraction approach, dependency on O3 test suite for regression safety, and risk of subtle behavioral differences across connectors
5. THE `05-onboarding-acceleration/README.md` SHALL describe O5 (Developer Onboarding Acceleration) including: structured learning plan from O1 artifacts, target ramp-up reduction from 12+ months to under 3 months, and dependency on collated architecture document
6. THE `06-defect-resolution/README.md` SHALL describe O6 (AI-Assisted Defect Resolution) including: Kiro-driven diagnosis, dependency on O1 documentation and O3 test suite for validation


### Requirement 37: Lightweight Visual Dashboard [Phase B]

**User Story:** As a non-technical user who prefers visual interfaces, I want a single-page HTML dashboard showing all instance statuses at a glance, so that I can manage multiple projects visually without reading YAML files.

#### Acceptance Criteria

1. THE Toolkit SHALL provide a `dashboard.sh` script that reads all `instances/*/state.yaml` and `instances/*/context.md` files and produces a `dashboard.html` at the toolkit root
2. THE `dashboard.html` SHALL be auto-regenerated via a Kiro hook after each pipeline step completes
3. FOR EACH instance, THE dashboard SHALL display: name, target repo, current phase/step, status (running / paused / waiting for review / complete), "Where was I?" summary from context.md, "What's next?" from context.md, last activity timestamp
4. THE dashboard SHALL include quick action links per instance: resume instance, view full context, open output folder in Finder
5. THE dashboard SHALL require no server, no framework, and no build step — opening `dashboard.html` in a browser SHALL be sufficient
6. THE `dashboard.html` SHALL be gitignored (generated artifact)
7. THE dashboard SHALL be functional and readable, not aesthetically polished — it serves a single user

### Requirement 38: Repository Documentation and User Guide [Phase A]

**User Story:** As a developer new to the toolkit, I want comprehensive documentation including a quick-start guide, configuration reference, and worked examples, so that I can use the toolkit effectively without reading the source code.

#### Acceptance Criteria

1. THE Toolkit SHALL provide a `README.md` with: project description, quick-start guide (clone → setup → smoke test → first extraction), feature list, supported project types, and links to detailed docs
2. THE Toolkit SHALL provide a `docs/user-guide.md` covering: installation, project configuration, running the pipeline, interpreting outputs, customizing extraction, and troubleshooting common issues
3. THE Toolkit SHALL provide a `docs/configuration-reference.md` documenting every field in `project.yaml` with type, default value, and examples
4. THE Toolkit SHALL provide a `docs/tool-catalog.md` listing all tools used (jQAssistant, Spoon, ArchUnit, PlantUML, Mermaid, Structurizr, Camunda model APIs) with version, purpose, and license
5. THE Toolkit SHALL provide a `docs/output-specification.md` documenting every output artifact type, its format, and where it is generated
6. THE Toolkit SHALL provide a `docs/architecture-and-decisions.md` explaining the bifurcated extraction architecture and key design decisions
7. THE Toolkit SHALL provide a `docs/getting-started-tutorial.md` with a complete worked example: clone → setup → configure for the smoke test project → run pipeline → interpret output — with annotated screenshots or terminal output excerpts at each step

### Requirement 39: Spec Consolidation [Phase A] *(one-time migration task — execute before Req 40)*

**User Story:** As a developer, I want the two existing specs (static-reverse-engineering-pipeline and reusable-reverse-engineering-component) merged into this single spec, so that there is one source of truth for the transformation toolkit.

#### Acceptance Criteria

1. THIS requirements document SHALL retain all context, design decisions, and domain knowledge from both `.kiro/specs/static-reverse-engineering-pipeline/requirements.md` (25 requirements) and `.kiro/specs/reusable-reverse-engineering-component/requirements.md` (28 requirements)
2. THE existing `design.md` from `.kiro/specs/static-reverse-engineering-pipeline/` SHALL be referenced and incorporated into the design phase of this spec
3. WHEN this spec's design and tasks are finalized, THE redundant spec folders SHALL be deleted: `.kiro/specs/static-reverse-engineering-pipeline/` and `.kiro/specs/reusable-reverse-engineering-component/`
4. THE deletion SHALL occur only after verifying that all requirements, design decisions, and domain knowledge have been captured in this spec

### Requirement 40: IPCE Workspace Cleanup [Phase A] *(one-time migration task — execute after Req 39 and Req 41)*

**User Story:** As a developer, I want the IPCE workspace cleaned up after extraction, so that the reverse engineering artifacts live in their proper repos and the IPCE workspace is not cluttered with toolkit code.

#### Acceptance Criteria

1. BEFORE any deletion, THE Toolkit SHALL create an archive branch (`archive/reverse-engineering-extraction`) in the IPCE repo preserving the current state of all files to be removed
2. AFTER both repos are published and benchmarks pass, THE following SHALL be deleted from the IPCE working branch: `.kiro/specs/static-reverse-engineering-pipeline/`, `.kiro/specs/reusable-reverse-engineering-component/`, and the `ReverseEngineering/` folder
3. THE `Testing/` folder SHALL remain in the IPCE workspace — it is irrelevant to the toolkit
4. THE archive branch SHALL serve as a safety net — if anything was missed during extraction, the archive branch has everything

### Requirement 41: File Migration Mapping [Phase A] *(one-time migration task — execute after Req 39, before Req 40)*

**User Story:** As a developer, I want a clear mapping of which files from the current `ReverseEngineering/` folder go into the new toolkit repository and how they are reorganized, so that the migration is traceable and nothing is lost.

#### Acceptance Criteria

1. THE Toolkit repository SHALL contain all Python bridge scripts from `ReverseEngineering/src/scripts/`, modified to accept parameterized inputs instead of hardcoded IPCE paths
2. THE Toolkit repository SHALL contain all Spoon processor source from `ReverseEngineering/src/spoon-ast-processors/`, modified to accept `--project-dir` parameters
3. THE Toolkit repository SHALL contain all Cypher query files from `ReverseEngineering/src/scripts/queries/`, converted to parameterized templates
4. THE Toolkit repository SHALL contain documentation from `ReverseEngineering/docs/` adapted to be tool-generic (removing IPCE-specific content to `test-data/ipce-benchmark/`)
5. THE Toolkit repository SHALL contain the `.gitignore` from `ReverseEngineering/`, adapted for the new directory structure
6. THE Toolkit repository SHALL contain `setup.sh` and `requirements.txt` from `ReverseEngineering/`, updated for standalone installation
7. THE original files in `ReverseEngineering/` SHALL NOT be deleted until the migration is verified complete and the standalone repository is functional
8. THE Toolkit repository SHALL contain a `MIGRATION.md` documenting the file mapping from the original monorepo location to the new standalone location

### Requirement 42: Documentation Distillation [Phase C]

**User Story:** As a developer, I want the existing IPCE-specific documentation evaluated for distillation into generic templates, so that future projects benefit from the documentation patterns established in the IPCE work.

#### Acceptance Criteria

1. THE current `ReverseEngineering/docs/` SHALL be copied to `test-data/ipce-benchmark/` as-is (reference/test data) during Phase A
2. WHETHER to additionally distill IPCE docs into generic templates SHALL be a design-phase decision — researched during design.md and decided based on findings
3. IF distillation is approved during design, THEN THE Toolkit SHALL produce generic template versions of the documentation structure (00-overview through 07-cross-cutting-concerns) with placeholder content and instructions

### Requirement 43: Test Collection Validation (Optional) [Phase B]

**User Story:** As a developer, I want optional validation of existing test collections for any target project, so that test traceability references are accurate when test collections are available.

#### Acceptance Criteria

1. WHEN `testCollectionPaths` is specified in `project.yaml`, THE Toolkit SHALL validate REST API collections (JSON) and SOAP collections (XML) at those paths for well-formedness
2. THE Toolkit SHALL scan test collections for hardcoded credentials and produce a `credential-scan-report.md` listing findings with severity levels (HIGH for passwords/tokens, MEDIUM for hostnames/IPs, LOW for environment-specific strings). THE pipeline SHALL warn on findings but SHALL NOT block execution.
3. THE Toolkit SHALL check that URLs in test collections use environment variables rather than hardcoded hosts
4. IF `testCollectionPaths` is not specified in `project.yaml`, THEN THE Toolkit SHALL skip test collection validation entirely

