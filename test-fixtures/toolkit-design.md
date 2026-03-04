# Design: Codebase Transformation Toolkit

## Overview

This design specifies the implementation of two private GitHub repositories that together form a reusable, project-agnostic Java codebase transformation toolkit:

- **Repo A** (`purohit-kiro-sop`): A standalone methodology SOP repository containing steering files, review protocols, process templates, and self-improvement mechanisms that any Kiro project can reference.
- **Repo B** (`java-codebase-transformation-toolkit`): A parameterized transformation pipeline covering six objectives (O1→O6), where reverse engineering (O1) is fully implemented in Phase A. The toolkit accepts any Java 17+ project via per-instance `project.yaml` configuration and produces comprehensive architecture documentation.

The design retains all proven patterns from the IPCE-specific pipeline (bifurcated extraction, review gates, freshness indicators, degraded mode) while making every component project-agnostic through parameterization, auto-discovery, and instance isolation.

### Key Design Decisions

| Decision | Rationale |
|---|---|
| Two repos (SOP + Toolkit) | Separation of concerns: methodology is project-independent; toolkit is Java-specific. SOP can be referenced by non-Java projects. |
| SOP as hard dependency | Structurally impossible to skip methodology. `run-pipeline.sh` blocks if SOP is missing. |
| Per-instance isolation | Parallel project analysis without shared mutable state. Each instance has its own config, state, and output. |
| `project.yaml` as single config | One file per instance defines everything target-specific. JSON Schema validation catches errors early. |
| Auto-discovery + manual override | Discovery scripts produce drafts; operator edits before extraction. Balances automation with accuracy. |
| Kiro-first, CLI-independent | Kiro drives the pipeline via steering files; CLI scripts are independently executable for CI/CD and non-Kiro use. |
| Bifurcated architecture preserved | jQAssistant/Neo4j for macro-structural, Spoon AST for micro-behavioral. No single tool covers both. |
| Python bridge scripts (not Java) | Faster iteration for data transformation. Official `neo4j` Python driver (not `py2neo`). |
| Camunda model APIs for BPMN/DMN | Only viable programmatic method for industry-standard BPMN 2.0 / DMN 1.3 XML from AST data. |
| IPCE as Tier 2 benchmark | Original pipeline output becomes the quality bar, not the primary deliverable. |
| Phase stubs with detailed READMEs | Future-me has enough context for cold-start implementation of O2–O6. |
| State triad (state.yaml + context.md + session-log.md) | Machine-readable progress, human-readable recovery narrative, and append-only audit trail. |

### Implementation Phases

| Phase | Scope | Dependencies |
|---|---|---|
| **Phase A (MVP)** | SOP repo, toolkit repo with O1 fully implemented, instance management, state persistence, context recovery, IPCE benchmark passing | None — first |
| **Phase B** | Dashboard, generic benchmark, phase stubs O2–O6, GraphRAG, test collection validation | Phase A |
| **Phase C** | SOP self-improvement mechanism, documentation distillation | Phase A |

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Repo A: purohit-kiro-sop"
        SOP_STEER["Steering Files<br/>(dual-perspective, review gates)"]
        SOP_TEMPLATES["Process Templates<br/>(phased workflow, thoroughness bar)"]
        SOP_REVIEW["Review Protocols<br/>(multi-role: requirements, design, tasks)"]
        SOP_MANIFEST["sop-manifest.yaml<br/>(version, required files)"]
        SOP_CHANGELOG["CHANGELOG.md"]
    end

    subgraph "Repo B: java-codebase-transformation-toolkit"
        subgraph "Kiro Interface Layer"
            KIRO_STEER[".kiro/steering/<br/>session-recovery.md<br/>pipeline-guidance.md"]
            KIRO_HOOKS[".kiro/hooks/<br/>agentStop checkpoint"]
        end

        subgraph "Instance Management"
            INST_MGR["run-pipeline.sh<br/>--new / --instance / --list / --status"]
            INST_DIR["instances/<name>/<br/>project.yaml<br/>state.yaml<br/>context.md<br/>session-log.md<br/>output/"]
        end

        subgraph "Configuration Layer"
            PROJ_YAML["project.yaml<br/>(per-instance config)"]
            PROJ_SCHEMA["config/project-schema.json"]
            TOOLKIT_CFG["toolkit-config.yaml<br/>(SOP repo path)"]
        end

        subgraph "Phase 01: Reverse Engineering (O1)"
            subgraph "Macro-Structural Engine"
                JQSCAN["jQAssistant 2.5.0 Scan"]
                NEO4J["Neo4j Graph"]
                SCHEMA_DISC["Schema Discovery"]
                CYPHER["Parameterized Cypher Queries"]
                BRIDGE["Python Bridge Scripts"]
                STRUCT["cypher-to-structurizr.py"]
                ARCHUNIT["ArchUnit Enforcement"]
                DISCOVER["discover-entrypoints.py"]
            end

            subgraph "Micro-Behavioral Engine"
                SEQ["SpoonSequenceExtractor"]
                BPMN_EXT["SpoonBpmnExtractor"]
                DMN_EXT["SpoonDmnExtractor"]
            end

            subgraph "Rendering & Collation"
                RENDER["PlantUML / mmdc / Structurizr CLI<br/>bpmnlint / xmllint"]
                COLLATE["Collated Architecture Document"]
            end
        end

        subgraph "Phases 02-06 (Stubs)"
            STUBS["README.md per phase<br/>O2: Test Generation<br/>O3: Test Execution<br/>O4: Simplification<br/>O5: Onboarding<br/>O6: Defect Resolution"]
        end

        subgraph "Quality Assurance"
            SMOKE["Smoke Test (canary project)"]
            BENCH_IPCE["IPCE Benchmark (Tier 2)"]
            BENCH_GEN["Generic Benchmark (Tier 1, Phase B)"]
        end
    end

    subgraph "Target Project"
        TARGET["Any Java 17+ Codebase"]
    end

    SOP_STEER -->|"hard dependency"| KIRO_STEER
    SOP_TEMPLATES -->|"referenced by"| INST_MGR
    SOP_MANIFEST -->|"validated at startup"| INST_MGR
    PROJ_YAML -->|"configures"| JQSCAN
    PROJ_YAML -->|"configures"| CYPHER
    PROJ_YAML -->|"configures"| DISCOVER
    TARGET -->|"scanned by"| JQSCAN
    JQSCAN --> NEO4J
    NEO4J --> SCHEMA_DISC
    NEO4J --> CYPHER
    NEO4J --> DISCOVER
    NEO4J --> STRUCT
    CYPHER --> BRIDGE
    BRIDGE --> RENDER
    STRUCT --> RENDER
    SEQ --> RENDER
    BPMN_EXT --> RENDER
    DMN_EXT --> RENDER
    RENDER --> COLLATE
    ARCHUNIT --> COLLATE
    SCHEMA_DISC --> COLLATE
```

### Pipeline Phase Chain (Parameterized)

```
Phase 0: Compile Target Project → .class bytecode
Phase 1: Smoke Test → toolchain validation (first run only)
Phase 2: ArchUnit → component dependency diagrams + test gap report
Phase 3: jQAssistant Scan → Neo4j graph + Neo4j startup
Phase 4: Schema Discovery + Auto-Discovery + Cypher Queries + Structurizr C4
Phase 5: Spoon Extraction → sequences, BPMN, DMN + companion files
Phase 6: Render + Collate + Neo4j shutdown → SVG + architecture document
```

Review gates G1–G6 are inserted between phases. `--skip-gates` bypasses all for CI; `GATES_APPROVED` allows granular per-gate approval.

### Execution Modes

| Mode | Description | Trigger |
|---|---|---|
| Full Pipeline | All phases, all bounded contexts | `run-pipeline.sh --instance <name>` |
| Single Bounded Context | One context at a time | `--bounded-context <name>` |
| Single Phase | Resume from a specific phase | `--phase <N>` |
| Lightweight (CI) | Skip Spoon extraction | `LIGHTWEIGHT_MODE=true` |
| Degraded | Compilation failed | Auto-detected, source-only Spoon |
| Skip Gates (CI) | Bypass all review gates | `--skip-gates` |

## Components and Interfaces

### Component 1: SOP Repository (`purohit-kiro-sop`)

**Purpose**: Standalone methodology repository that captures project-independent process, review protocols, and steering files. Hard dependency for the toolkit.

**Directory Structure**:
```
purohit-kiro-sop/
├── .kiro/
│   ├── steering/
│   │   └── dual-perspective-review.md    # Auto-activating review protocol
│   └── hooks/
├── process-templates/
│   ├── phased-workflow.md
│   ├── bifurcated-extraction.md
│   ├── review-gate-protocol.md
│   ├── critic-driven-iteration.md
│   ├── requirements-design-tasks-cycle.md
│   └── thoroughness-bar.md
├── review-protocols/
│   ├── review-requirements.md            # 8-role requirements review
│   ├── review-design.md                  # 8-role design review
│   └── review-tasks.md                   # 7-role task plan review
├── sop-manifest.yaml                     # Version, required files list
├── CHANGELOG.md
├── deferred-improvements.md              # Phase C: deferred SOP changes
└── README.md
```

**Key Interfaces**:

- `sop-manifest.yaml`: Lists all required SOP files, `version` (semver), `minCompatibleVersion`. Consumed by toolkit's `run-pipeline.sh` for completeness validation.
- Dual-Perspective Review steering file: Auto-activates in any project referencing the SOP. Produces improved artifacts transparently; logs reconciliation changes to session-log.md.
- Multi-Role Review templates: On-demand execution. Use `[INSERT PATH]` and `[INSERT OBJECTIVES]` placeholders. Support role skipping and subset selection.
- Phase C self-improvement: Prompts for lessons learned after phase completion. Produces diffs with apply/defer/discard workflow.

**Migration Source**: `ReverseEngineering/prompts/dual-perspective-review-protocol.md`, `review-requirements.md`, `review-design.md`, `review-tasks.md` → SOP repo with IPCE-specific references replaced by generic placeholders.

**Validates**: Requirements 1, 2, 3

---

### Component 2: Toolkit Repository Structure (`java-codebase-transformation-toolkit`)

**Purpose**: The complete transformation pipeline with parameterized components, instance management, and quality benchmarks.

**Root-Level Scripts**:

| Script | Purpose | Key Parameters |
|---|---|---|
| `setup.sh` | Install all dependencies, configure SOP path | `--sop-path`, `--reconfigure` |
| `run-pipeline.sh` | Pipeline orchestration + instance management | `--new`, `--instance`, `--list`, `--status`, `--phase`, `--bounded-context`, `--skip-gates`, `--force`, `--archive`, `--delete` |
| `run-smoke-test.sh` | Toolchain validation on canary project | None |
| `run-benchmark.sh` | Quality benchmark comparison | `--all`, `--tier1`, `--tier2` |
| `generate-project-config.py` | Interactive project.yaml generation | `--target`, `--output` |
| `discover-entrypoints.py` | Auto-discovery from Neo4j graph | `--neo4j`, `--config`, `--output` |
| `dashboard.sh` | Generate HTML dashboard (Phase B) | None |

**Validates**: Requirements 4, 5, 6, 7, 8, 12, 27

---

### Component 3: Instance Manager

**Purpose**: Creates, lists, resumes, archives, and deletes per-target-project instances with fully isolated state.

**Instance Directory Structure**:
```
instances/<name>/
├── project.yaml          # Target-specific configuration (validated against JSON Schema)
├── state.yaml            # Machine-readable progress tracking
├── context.md            # Human-readable "where was I?" narrative
├── session-log.md        # Append-only audit trail
├── neo4j-connection.yaml # Neo4j bolt URL + credentials (written during Phase 3)
└── output/               # All generated artifacts for this instance
    ├── plantuml/
    ├── mermaid/
    ├── structurizr/
    ├── bpmn-dmn/
    ├── archunit/
    ├── rendered/
    │   └── slides/       # 1920×1080 slide-ready renders
    ├── collated/
    ├── pipeline-run.log
    ├── pipeline-run-history.log
    └── pipeline-run-summary.md
```

**Operations**:
- `--new <name> --target /path`: Creates skeleton instance with minimal `project.yaml`
- `--instance <name>`: Resumes pipeline from last checkpoint
- `--list`: Shows all instances with phase, step, status, last activity
- `--status <name>`: Detailed state including pending decisions and next step
- `--archive <name>`: Moves to `instances/.archived/<name>/`
- `--delete <name>`: Permanent removal after confirmation

**Validates**: Requirements 6, 7

---

### Component 4: State Persistence Engine

**Purpose**: Maintains the state triad (state.yaml, context.md, session-log.md) with auto-updates after every meaningful step.

**state.yaml** (machine-readable):
- `currentPhase`, `currentStep`, `lastCompletedGate`
- `timestamps`: `started`, `lastActivity`, `lastCheckpoint`
- `pendingDecisions`: list of items awaiting user input
- `completedSteps`: list with timestamps
- `filesModified`: list of files created/modified in current session

**context.md** (human-readable, auto-generated):
- "Where was I?" — plain English summary
- "What was I doing?" — last action and rationale
- "What's next?" — immediate next step with enough detail to resume cold
- "What's pending my review?" — artifacts awaiting approval
- "Key decisions made so far" — prevents re-litigation
- "Open questions" — needing user input

**session-log.md** (append-only):
- Every action with timestamp and outcome
- Every user decision with rationale
- Every file created or modified
- Flushed after each entry (survives crashes)
- `[LESSON]` tagged entries for Phase C processing

**Validates**: Requirements 7, 8

---

### Component 5: Kiro Session Recovery

**Purpose**: Automated session recovery via steering files and hooks so Kiro picks up exactly where it left off after crashes or gaps.

**Artifacts**:
- `.kiro/steering/session-recovery.md`: On startup, checks for instance state. Auto-includes active instance's `context.md`. Lists instances if multiple exist. Guides first-run experience if none exist.
- `.kiro/hooks/agentStop`: Auto-triggers checkpoint write on unexpected stops.

**Recovery Flow**:
```
Kiro starts → steering file activates
  → No instances? → Guide user through --new
  → One active instance? → Auto-include context.md, resume
  → Multiple instances? → List all, ask which to resume
```

**Validates**: Requirements 8

---

### Component 6: Project Configuration and Validation

**Purpose**: Single `project.yaml` per instance defines everything target-specific. Validated against JSON Schema before execution.

**JSON Schema** at `config/project-schema.json`:
- Validates mandatory keys: `targetRepo`, `outputDir`, `sopRepoPath`
- Validates optional keys with types and defaults
- Reports all validation errors before starting

**`generate-project-config.py`**: Scans target project's POM files, package structure, and annotation usage to interactively generate a comprehensive `project.yaml`.

**`outputGitOps` mode**: When `true`, checks output branch, clean working tree, and authentication before committing. Falls back to local-only with warning on failure.

**Validates**: Requirements 9

---

### Component 7: Auto-Discovery Engine

**Purpose**: Automatically discovers bounded contexts, entrypoints, and architectural patterns from the Neo4j graph after jQAssistant scan.

**`discover-entrypoints.py`** detects:
- JAX-RS `@Path` endpoints
- EJB `@MessageDriven` beans
- CDI `@ApplicationScoped` services
- JPA `@Entity` classes
- Kafka consumer/producer classes
- Spring `@RestController`/`@Service`/`@Repository` classes

**Outputs**:
- Draft `config/entrypoints.json`, `config/orchestrators.json`, `config/rule-classes.json`
- `discovery-report.md`: total classes, per-annotation counts, suggested bounded contexts, ambiguities
- Default extraction depths (3 for entrypoints, 2 for orchestrators), overridable

**Post-Discovery**: Operator edits drafts → toolkit re-validates against JSON Schema before proceeding.

**Validates**: Requirements 10, 29

---

### Component 8: Parameterized Cypher Query Library

**Purpose**: Reusable Cypher query templates that accept parameters from `project.yaml` and Schema Reference instead of hardcoding project-specific values.

**Location**: `phases/01-reverse-engineering/src/scripts/queries/`

**Template Syntax**: `${PARAM}` placeholders substituted at execution time.

**Query Templates**:

| Template | Parameters | Output |
|---|---|---|
| `module-dependencies.cypher` | `${ROOT_PACKAGE}` | Maven module relationships |
| `service-call-chains.cypher` | `${ROOT_PACKAGE}`, `${EXCLUDE_PATTERNS}`, `${HOP_DEPTH}` (default: 5) | JAX-RS → Service → DAO chains |
| `jpa-entity-relationships.cypher` | `${ROOT_PACKAGE}`, `${PII_PATTERNS}` | Entity-table mappings + PII flags |
| `kafka-topology.cypher` | `${ROOT_PACKAGE}` | Producer/consumer per topic (Jakarta + Spring) |

**Parameter Substitution**: The Macro Engine reads `project.yaml` and Schema Reference, substitutes `${PARAM}` values before executing each query against Neo4j.

**Validates**: Requirements 11

---

### Component 9: jQAssistant Configuration Generator

**Purpose**: Dynamically generates `.jqassistant.yml` based on `project.yaml` technology stack detection.

**Plugin Selection Logic**:
- Always: Java, Maven (or Gradle equivalent)
- If Jakarta EE detected: CDI, EJB, JPA
- If Spring detected: Spring plugin
- If both: all plugins

**Neo4j Lifecycle**: Start as part of scan phase → keep running for downstream queries → shut down after macro-analysis. Connection details written to `{instance}/neo4j-connection.yaml`.

**Plugin Verification**: After scan, run verification queries (class count, bean count, entity count, etc.). Zero-count results trigger diagnostic warning + fallback to raw annotation queries.

**Validates**: Requirements 13, 14

---

### Component 10: Python Bridge Scripts (Parameterized)

**Purpose**: Transform Cypher query results into diagrams using project-specific naming from `project.yaml`.

**Scripts**:
- `cypher-to-plantuml.py`: `--query`, `--neo4j`, `--output`, `--config` (project.yaml)
- `extract-macro-diagrams.py`: `--neo4j`, `--output-plantuml`, `--output-mermaid`, `--config`
- `cypher-to-structurizr.py`: `--neo4j`, `--output`, `--config`

**Behavior**:
- Uses official `neo4j` Python driver (not `py2neo`)
- Embeds Freshness Indicator in every output file
- Configurable output naming: `{bounded-context}-{diagram-type}.puml`
- Produces `kafka-topology.csv` for regression baseline
- On individual query failure: log error, continue remaining queries
- On Neo4j connection failure: exit non-zero with descriptive error

**Validates**: Requirements 15, 20, 26

---

### Component 11: Spoon Sequence Diagram Extractor (Parameterized)

**Purpose**: Parses Java source via Spoon AST, traces method invocations from configured entrypoints, produces PlantUML sequence diagrams with companion test hint files.

**Interface**:
```bash
java -Xmx8g -cp "..." SpoonSequenceExtractor \
  --entrypoints config/entrypoints.json \
  --output {instance}/output/plantuml/sequences/ \
  --project-dir /path/to/target/repo
```

**Parameterization**:
- Reads entrypoints from config (not hardcoded FQNs)
- Exclude patterns from config (defaulting to `java.*`, `jakarta.*`, `org.apache.*`)
- Layer detection based on configurable annotation patterns (not hardcoded layer names)
- Cross-module resolution via assembled classpath in `tools/spoon-classpath/`
- Unresolved calls annotated with `[unresolved]`
- Processes one bounded context at a time (memory management)

**Companion Output**: `*-test-hints.md` per sequence diagram with mock boundaries, input variations, error paths, suggested test skeleton.

**Validates**: Requirements 16

---

### Component 12: Spoon BPMN Extractor (Parameterized)

**Purpose**: Extracts business process flows from orchestrator services, produces Camunda BPMN 2.0 XML.

**AST-to-BPMN Mapping** (unchanged from original):

| Java AST Construct | BPMN Element |
|---|---|
| `CtMethod` entry | Start Event |
| Sub-method invocations | Service Task (annotated with source method) |
| `CtIf` / `CtSwitch` | Exclusive Gateway |
| `CtForEach` / `CtFor` / `CtWhile` | Loop markers |
| Parallel streams | Parallel Gateway |
| `CtTry` / `CtCatch` | Error Boundary Event |

**Validation**: `bpmnlint` + `xmllint --schema` against BPMN 2.0 XSD.
**Optional**: `--emit-json` for intermediate JSON debugging output.
**Companion Output**: `*-bpmn-test-hints.md` with gateway decision and error boundary test cases.

**Validates**: Requirements 17

---

### Component 13: Spoon DMN Extractor (Parameterized)

**Purpose**: Extracts routing/validation logic from rule classes, produces Camunda DMN 1.3 XML.

**Behavior**:
- Maps conditions → DMN input columns, outcomes → DMN output columns
- Hit policy: FIRST for if-else chains, UNIQUE for switch statements
- POJO field type resolution via Spoon type system with generic unwrapping (`Optional<T>`, `List<T>`)
- Fallback: `string` type with `[unresolved-type]` annotation
- Companion markdown table as human-readable fallback
- Companion `*-dmn-test-cases.md` with one test case per rule row + boundary values

**Validates**: Requirements 18

---

### Component 14: Spoon Classpath Assembly

**Purpose**: Collects compiled module JARs for Spoon's cross-module type resolution.

**Behavior**:
- Collects JARs from `target/` (Maven) or Gradle output directories
- Handles JAR, WAR/EAR module types (including `target/classes/` for non-JAR modules)
- Verifies classpath contains JARs for modules listed in `project.yaml`
- Partial classpath assembly from successfully compiled modules on compilation failure
- Gradle support via `gradle properties` or `build.gradle` parsing when `buildTool: gradle`

**Validates**: Requirements 22

---

### Component 15: ArchUnit Architecture Enforcement (Parameterized)

**Purpose**: Validates layer dependencies and exports PlantUML component diagrams + test gap report.

**Parameterization**: Reads layer definitions from `project.yaml`'s `layers` section instead of hardcoding package patterns. Sensible defaults for Jakarta EE and Spring Boot when no `layers` defined.

**Test Gap Detection**: Identifies REST endpoints (`@Path` or `@RestController`) with no corresponding test class → `test-gap-report.md`.

**Validates**: Requirements 21

---

### Component 16: Diagram Rendering Pipeline

**Purpose**: Renders all diagram source files to SVG with validation, produces draw.io exports and slide-ready renders.

**Rendering Chain**:

| Input | Validation | Render Tool | Output |
|---|---|---|---|
| `.puml` | `plantuml -checkonly` | `plantuml -tsvg` | SVG |
| `.mmd` | `mmdc --parseOnly` | `mmdc` | SVG |
| `.bpmn` | `bpmnlint` + `xmllint` | — | Validated XML |
| `.dmn` | `xmllint` | — | Validated XML |
| `.dsl` | `structurizr-cli validate` | `structurizr-cli export` | C4 PlantUML → SVG |

**Error Handling**: On validation failure, report error and skip that file — never abort the entire rendering pipeline.

**draw.io Exports**: Configurable list in `project.yaml` (default: C4 System Context, C4 Container, module dependency graph).

**Slide-Ready**: Key diagrams at 1920×1080 in `output/rendered/slides/`.

**Validates**: Requirements 23

---

### Component 17: Collated Architecture Document Assembler

**Purpose**: Assembles all diagrams and analysis results into a structured, self-contained architecture document.

**Output Structure** (`{output-dir}/collated/`):
```
00-overview.md              # Training guide, glossary, bounded context map
01-technical-architecture.md # C4 views
02-functional-architecture.md # Module dependencies
03-sequence-diagrams.md      # Sequences by bounded context
04-business-flows.md         # BPMN by orchestrator
05-data-flow.md              # DFD, CRUD matrix, test coverage gap overlay
06-decision-tables.md        # DMN + markdown fallback
07-cross-cutting-concerns.md # Kafka topology, deployment, cross-cutting
appendix-a/ through appendix-e/
glossary.md                  # Standalone extraction
assets/                      # All SVGs + draw.io XML
```

**Three-Tier Abstraction**: Tier 1 (High Level: overview, technical arch), Tier 2 (Mid Level: functional arch, data flow, cross-cutting), Tier 3 (Low Level: sequences, business flows, decision tables).

**Narrative Template**: Context → Diagram → Reading Guide → Key Findings → Known Limitations → Cross-References → Review Status.

**Completeness Verification**: Every bounded context represented, every diagram type represented, every section references at least one asset. Failures insert `<!-- COMPLETENESS WARNING -->` banners.

**PDF/HTML Export**: Optional via `--export-pdf` or `exportPdf: true`. Falls back to HTML if PDF fails.

**Validates**: Requirements 24, 42

---

### Component 18: Schema Discovery and Validation

**Purpose**: Discovers and validates the Neo4j graph schema after scanning, producing a reference document for all subsequent Cypher queries.

**Output**: `schema-reference.md` with node labels, relationship types, annotation coverage, and query template validation table (per-query ✅/❌ with corrective actions).

**Dual Namespace**: Checks for both `jakarta.*` and legacy `javax.*` annotations. Flags affected modules and selects appropriate namespace-specific query variants.

**Validates**: Requirements 14

---

### Component 19: Infrastructure Reference Extractor

**Purpose**: Scans application server config files for datasource, messaging, and feature configurations.

**Supported Formats**: Open Liberty `server.xml`, WildFly `standalone.xml`, Tomcat `context.xml`, Spring `application.yml`/`application.properties`.

**Config**: Paths specified in `project.yaml`'s `appServerConfigPaths`. Skips if none specified.

**Validates**: Requirements 25

---

### Component 20: Database Cross-Reference Analyzer

**Purpose**: Cross-references JPA entities against database SQL scripts to identify unmapped tables and native SQL bypasses.

**Behavior**:
- Cross-references `@Entity` classes against DDL scripts at `databaseScriptPaths`
- Detects `createNativeQuery` / `@NamedNativeQuery` bypasses
- Skips if no `databaseScriptPaths` specified

**Validates**: Requirements 34

---

### Component 21: Pipeline Orchestration Script (`run-pipeline.sh`)

**Purpose**: Single script chaining all pipeline phases with prerequisite checks, review gate pauses, instance awareness, and SOP validation.

**Phase Chain**: Phase 0 (Compile) → Phase 1 (Smoke Test) → Phase 2 (ArchUnit) → Phase 3 (jQAssistant Scan + Neo4j) → Phase 4 (Schema + Cypher + C4) → Phase 5 (Spoon) → Phase 6 (Render + Collate + Neo4j shutdown).

**Prerequisite Checks**: Before each phase, verify prerequisites AND check Target Project Git HEAD matches last scan commit. Warn on mismatch, offer re-run from Phase 0. `--force` bypasses.

**Review Gates**: G1–G6 pause for `approve` / `approve-with-corrections` / `reject`. `--skip-gates` bypasses all. `GATES_APPROVED` for granular per-gate CI approval.

**Idempotency**: Re-running any phase overwrites previous outputs for that phase.

**Logging**: Per-run `pipeline-run.log`, cumulative `pipeline-run-history.log`, summary `pipeline-run-summary.md`.

**SOP Check**: At startup, validates SOP repo exists and required files present per `sop-manifest.yaml`.

**Validates**: Requirements 5, 27

---

### Component 22: Setup Script (`setup.sh`)

**Purpose**: Installs all required tools and configures SOP path.

**Tools Installed**: Java 17+ (SDKMAN/Homebrew), Maven, Python 3.11+, PlantUML, mmdc, Structurizr CLI, bpmnlint, xmllint, jQAssistant 2.5.0, Spoon 11.2.x, Camunda model APIs, ArchUnit.

**Behavior**:
- Creates Python venv, installs from `requirements.txt`
- Downloads tool JARs to `tools/` with version pinning
- Verifies each tool via version check (pass/fail per tool)
- Skips already-installed compatible versions
- Checks system requirements (16 GB RAM recommended, 10 GB disk, macOS ARM or Linux x86_64) — warns but doesn't block
- Continues on individual failures, produces summary at end

**Validates**: Requirements 12

---

### Component 23: Smoke Test (`run-smoke-test.sh`)

**Purpose**: Validates the entire toolchain end-to-end on a bundled canary project.

**Canary Project** at `phases/01-reverse-engineering/smoke-test/`: Minimal Maven project with one JAX-RS resource, one CDI service, one EJB, one JPA entity, one Kafka consumer — generic names.

**Validation**: Compile → ArchUnit → jQAssistant scan → Cypher query → Structurizr DSL → Spoon on one entrypoint. Verifies output files exist AND PlantUML files contain at least one `participant` and one `->` arrow. Verifies at least one `*-test-hints.md` exists.

**Validates**: Requirements 30

---

### Component 24: IPCE Quality Benchmark (Tier 2)

**Purpose**: Stores current IPCE pipeline output as reference. Validates toolkit output quality against known-good baseline.

**Location**: `test-data/ipce-benchmark/`

**Contents**: Reference docs, configs (with IPCE-specific steering rules as instance-level config), expected output artifacts.

**Comparison**: Diagram types per bounded context, collated document section coverage, bounded context coverage, structural completeness (no `COMPLETENESS WARNING` banners). Failures produce `benchmark-gap-report.md`.

**Validates**: Requirements 31

---

### Component 25: Generic Quality Benchmark (Tier 1, Phase B)

**Purpose**: Validates toolkit is truly project-agnostic with both Jakarta EE and Spring patterns.

**Location**: `test-data/generic-benchmark/`

**Contents**: Minimal multi-module Maven project with JAX-RS, Spring `@RestController`, CDI service, JPA entity, Kafka consumer.

**Validates**: Requirements 32

---

### Component 26: CI/CD Pipeline

**Purpose**: Automates the extraction workflow for both GitHub Actions and GitLab CI.

**GitHub Actions** (`.github/workflows/ci.yml`): Jobs for `smoke-test`, `compile`, `architecture-scan`, `macro-analysis`, `micro-analysis`, `render`, `collate`.

**GitLab CI** (`.gitlab-ci.yml.template`): Equivalent stages as a copyable template.

**Key Design Points**:
- jQAssistant scan + macro-analysis in single job (Neo4j store not portable)
- Neo4j health-check loop: max 60 seconds with bolt protocol verification
- Each Spoon extractor in separate JVM with `-Xmx8g`
- `LIGHTWEIGHT_MODE=true` default on <16 GB runners
- `GATES_APPROVED` for granular per-gate approval in CI
- Regression check via `diff` with freshness indicators excluded

**Validates**: Requirements 33

---

### Component 27: Phase Stubs (O2–O6, Phase B)

**Purpose**: Detailed README stubs for future phases with enough context for cold-start implementation.

Each `phases/0N-*/README.md` contains: objective, inputs (specific artifact names/formats), outputs, dependencies, success criteria, prerequisites from prior phases.

**Validates**: Requirements 36

---

### Component 28: Dashboard (Phase B)

**Purpose**: Single-page HTML dashboard showing all instance statuses at a glance.

**Generated by**: `dashboard.sh` reading `instances/*/state.yaml` and `context.md`.
**Auto-regenerated**: Via Kiro hook after each pipeline step.
**No server/framework/build step**: Open `dashboard.html` in browser.
**Gitignored**: Generated artifact.

**Validates**: Requirements 37

---

### Component 29: GraphRAG AI-Assisted Analysis (Phase B)

**Purpose**: Optional LLM-powered semantic analysis over Neo4j graph.

**Preference**: Local Ollama over cloud APIs. `--allow-cloud-llm` required for cloud usage.
**Data Policy**: Cloud API receives only structural metadata (class names, method signatures, annotation types, package structure) — never source code or PII-flagged values.
**Fallback**: Manual analysis if unavailable — never blocks pipeline.

**Validates**: Requirements 35

---

### Component 30: File Migration and Cleanup

**Purpose**: Traceable migration from `ReverseEngineering/` to the new toolkit repo, with spec consolidation and IPCE workspace cleanup.

**Migration Mapping**:

| Source | Destination | Transformation |
|---|---|---|
| `ReverseEngineering/src/scripts/` | `phases/01-reverse-engineering/src/scripts/` | Parameterize hardcoded paths |
| `ReverseEngineering/src/spoon-ast-processors/` | `phases/01-reverse-engineering/src/spoon-ast-processors/` | Add `--project-dir` parameter |
| `ReverseEngineering/src/scripts/queries/*.cypher` | `phases/01-reverse-engineering/src/scripts/queries/` | Convert to `${PARAM}` templates |
| `ReverseEngineering/docs/` | `test-data/ipce-benchmark/docs/` (as-is) + `docs/` (generic) | IPCE content to benchmark, generic to docs |
| `ReverseEngineering/prompts/` | `purohit-kiro-sop/` | Replace IPCE refs with placeholders |
| `ReverseEngineering/.gitignore` | Root `.gitignore` | Adapt for new structure |
| `ReverseEngineering/setup.sh` | Root `setup.sh` | Update for standalone installation |
| `ReverseEngineering/requirements.txt` | Root `requirements.txt` | Update for standalone |

**Cleanup Order**: Req 39 (spec consolidation) → Req 41 (file migration) → Req 40 (IPCE workspace cleanup).

**Safety Net**: Archive branch `archive/reverse-engineering-extraction` in IPCE repo before any deletion.

**`MIGRATION.md`**: Documents complete file mapping from monorepo to standalone.

**Validates**: Requirements 39, 40, 41

---

### Component 31: Documentation Suite

**Purpose**: Comprehensive documentation for toolkit users.

**Files**:
- `README.md`: Quick-start, feature list, supported project types
- `docs/user-guide.md`: Installation through troubleshooting
- `docs/configuration-reference.md`: Every `project.yaml` field with type, default, examples
- `docs/tool-catalog.md`: All tools with version, purpose, license
- `docs/output-specification.md`: Every output artifact type, format, location
- `docs/architecture-and-decisions.md`: Bifurcated extraction rationale and key decisions
- `docs/getting-started-tutorial.md`: Complete worked example with annotated terminal output

**Validates**: Requirements 38

---

### Component 32: Test Collection Validator (Phase B)

**Purpose**: Optional validation of existing REST/SOAP test collections.

**Behavior**: Validates JSON/XML well-formedness, scans for hardcoded credentials (HIGH/MEDIUM/LOW severity), checks for environment variable usage in URLs. Warns but doesn't block.

**Validates**: Requirements 43


## Data Models

### project.yaml Schema

```yaml
# Mandatory fields
targetRepo: /path/to/java/project          # Absolute path to target repo
outputDir: ./output                         # Relative to instance dir, or absolute
sopRepoPath: /path/to/purohit-kiro-sop     # Validated at startup

# Optional fields
projectName: "My Java Project"              # Used in headings and references
rootPackage: "com.example.myproject"        # For Cypher query parameterization
sourceDirectories:                          # Default: ["src/main/java"]
  - src/main/java
  - src/generated/java
mavenModules:                               # Auto-discovered if omitted
  - module-api
  - module-core
  - module-web
externalSystems:                            # For C4 System Context view
  - name: "Payment Gateway"
    technology: "REST API"
  - name: "Message Broker"
    technology: "Kafka"
boundedContexts:                            # Auto-discovered if omitted
  - name: "payment-processing"
    packages: ["com.example.myproject.payment"]
excludePatterns:                            # For Cypher and Spoon
  - "java.*"
  - "jakarta.*"
  - "org.apache.*"
appServerConfigPaths:                       # For infrastructure extraction
  - /path/to/server.xml
databaseScriptPaths:                        # For DB cross-reference
  - /path/to/sql/scripts/
testCollectionPaths:                        # Phase B: test collection validation
  - /path/to/postman/collections/
buildTool: maven                            # "maven" or "gradle"
framework: auto-detect                      # "jakarta-ee", "spring-boot", "mixed", "auto-detect"
layers:                                     # ArchUnit layer definitions
  rest: ["..jaxrs..", "..controller.."]
  service: ["..business..", "..service.."]
  dao: ["..database..", "..dao..", "..repository.."]
outputGitOps: false                         # Commit outputs to Git branch
exportPdf: false                            # Generate PDF export
piiFieldPatterns:                           # For JPA entity PII flagging
  - "account"
  - "iban"
  - "bic"
drawioExportDiagrams:                       # Diagrams to export as draw.io XML
  - "c4-system-context"
  - "c4-container"
  - "module-dependencies"
```

### state.yaml Schema

```yaml
instanceName: "my-project"
currentPhase: 4
currentStep: "cypher-query-execution"
lastCompletedGate: "G2"
timestamps:
  started: "2026-03-01T10:00:00Z"
  lastActivity: "2026-03-15T22:30:00Z"
  lastCheckpoint: "2026-03-15T22:30:00Z"
pendingDecisions:
  - id: "pd-001"
    description: "Review discovery report — 3 ambiguous bounded contexts need manual assignment"
    since: "2026-03-15T22:00:00Z"
completedSteps:
  - step: "compile"
    timestamp: "2026-03-01T10:05:00Z"
    outcome: "success"
  - step: "jqassistant-scan"
    timestamp: "2026-03-01T10:20:00Z"
    outcome: "success"
  - step: "schema-discovery"
    timestamp: "2026-03-01T10:25:00Z"
    outcome: "success"
filesModified:
  - path: "output/schema-reference.md"
    action: "created"
    timestamp: "2026-03-01T10:25:00Z"
targetCommitAtLastScan: "abc1234"
degradedMode: false
degradedReasons: []
```

### sop-manifest.yaml Schema

```yaml
version: "1.0.0"
minCompatibleVersion: "1.0.0"
requiredFiles:
  steeringFiles:
    - ".kiro/steering/dual-perspective-review.md"
  processTemplates:
    - "process-templates/phased-workflow.md"
    - "process-templates/review-gate-protocol.md"
  reviewProtocols:
    - "review-protocols/review-requirements.md"
    - "review-protocols/review-design.md"
    - "review-protocols/review-tasks.md"
```

### toolkit-config.yaml Schema

```yaml
sopRepoPath: /Users/praveenpurohit/Github/KiroExperiments/purohit-kiro-sop
sopVersion: "1.0.0"
configuredAt: "2026-03-01T10:00:00Z"
```

### Entrypoint Configuration Schema (Parameterized)

```json
{
  "_metadata": {
    "last-modified-by": "operator-name",
    "date": "2026-03-15",
    "validated-against": "abc1234"
  },
  "excludePatterns": [
    "java.*", "jakarta.*", "org.apache.*"
  ],
  "entrypoints": [
    {
      "boundedContext": "payment-processing",
      "messageType": "create-payment",
      "className": "com.example.myproject.payment.PaymentResource",
      "methodName": "createPayment",
      "depth": 3,
      "outputFile": "payment-processing-create-payment-sequence.puml",
      "priority": "P1"
    }
  ]
}
```

### Orchestrator Configuration Schema (Parameterized)

```json
{
  "_metadata": {
    "last-modified-by": "operator-name",
    "date": "2026-03-15",
    "validated-against": "abc1234"
  },
  "orchestrators": [
    {
      "messageType": "create-payment",
      "className": "com.example.myproject.payment.PaymentOrchestrator",
      "outputFile": "create-payment-flow.bpmn",
      "priority": "P1"
    }
  ]
}
```

### Rule Class Configuration Schema (Parameterized)

```json
{
  "_metadata": {
    "last-modified-by": "operator-name",
    "date": "2026-03-15",
    "validated-against": "abc1234"
  },
  "ruleClasses": [
    {
      "purpose": "Payment Routing",
      "className": "com.example.myproject.payment.RoutingService",
      "outputFile": "payment-routing-rules.dmn",
      "priority": "P1"
    }
  ]
}
```

### Neo4j Connection Schema (`neo4j-connection.yaml`)

```yaml
boltUrl: "bolt://localhost:7687"
username: "neo4j"
password: "neo4j"
startedAt: "2026-03-15T22:00:00Z"
pid: 12345
```

### Pipeline Run Summary Structure

```markdown
# Pipeline Run Summary
# Instance: <name>
# Generated: [timestamp]

## Execution
| Phase | Status | Duration | Artifacts Produced |
|---|---|---|---|

## Review Gates
| Gate | Phase | Status | Date |
|---|---|---|---|

## Errors
| Phase | Error | Suggested Action |
|---|---|---|

## Completeness Warnings
| Section | Missing Item |
|---|---|

## Totals
- Phases executed: N
- Artifacts produced: N (by type)
- Errors: N
- Total elapsed time: HH:MM:SS
```

### Freshness Indicator Format

All generated artifacts embed:
```
Generated: YYYY-MM-DD HH:MM | Commit: {short-hash}
```

Embedding by artifact type:
- PlantUML: `center footer` element
- Mermaid: comment line (`%% Generated: ...`)
- Structurizr DSL: workspace description field
- BPMN/DMN: documentation element
- Test hints: first line of file
- CI mode: `$CI_COMMIT_SHORT_SHA` or `$GITHUB_SHA`; local: `git rev-parse --short HEAD`
- Non-Git target: `no-git` as commit hash placeholder

### Output File Naming Conventions

| Artifact Type | Pattern | Example |
|---|---|---|
| PlantUML sequence | `{bounded-context}-{message-type}-sequence.puml` | `payment-processing-create-payment-sequence.puml` |
| PlantUML component | `{project}-{diagram-type}.puml` | `myproject-module-dependencies.puml` |
| BPMN flow | `{message-type}-flow.bpmn` | `create-payment-flow.bpmn` |
| DMN table | `{purpose}-rules.dmn` | `payment-routing-rules.dmn` |
| Mermaid | `{project}-{diagram-type}.mmd` | `myproject-kafka-topology.mmd` |
| Structurizr | `workspace.dsl` | `workspace.dsl` |
| Test hints | `*-test-hints.md` | `payment-processing-create-payment-sequence-test-hints.md` |
| BPMN test hints | `*-bpmn-test-hints.md` | `create-payment-flow-bpmn-test-hints.md` |
| DMN test cases | `*-dmn-test-cases.md` | `payment-routing-rules-dmn-test-cases.md` |
| Kafka baseline | `kafka-topology.csv` | `kafka-topology.csv` |

### Review Gate Model

| Gate | After Phase | Blocks |
|---|---|---|
| G1 | Phase 4 (Schema Discovery) | All Cypher queries |
| G2 | Phase 4 (Macro-Analysis complete) | C4 generation, entrypoint selection |
| G3 | Phase 4 (GraphRAG, if used) | Entrypoint selection |
| G4 | Phase 4 (Structurizr C4) | Collated document |
| G5 | Phase 5 (Spoon Extraction) | Collated document |
| G6 | Phase 6 (Collation) | Final deliverable |


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Project-agnostic content invariant

*For any* file in the toolkit's steering files directory (`.kiro/steering/`) and *for any* SOP template file in the SOP repo's `process-templates/` directory, the file content shall not contain hardcoded project-specific references (e.g., IPCE package names like `com.sopra.banking.ipce`, IPCE-specific bounded contexts like `pacs.008`, or IPCE-specific external systems like `CSM`, `IPE`, `ABAM`). All project-specific content shall reside in instance configuration or benchmark test data only.

**Validates: Requirements 1.6, 4.8**

### Property 2: Instance isolation

*For any* two instances `A` and `B` under `instances/`, performing any pipeline operation on instance `A` (creating files, updating state, modifying config) shall not modify any file under instance `B`'s directory. The set of files modified by an operation on `A` shall be a subset of files within `instances/A/`.

**Validates: Requirements 6.1, 6.2**

### Property 3: Instance creation produces valid skeleton

*For any* valid instance name (non-empty, filesystem-safe string) and *for any* valid target repo path (existing directory), `run-pipeline.sh --new <name> --target <path>` shall produce a directory `instances/<name>/` containing at minimum `project.yaml`, `state.yaml`, `context.md`, and `session-log.md`, where `project.yaml` contains the provided target repo path as `targetRepo`.

**Validates: Requirements 6.3**

### Property 4: Instance listing completeness

*For any* set of instances created under `instances/` (excluding `.archived/`), `run-pipeline.sh --list` output shall contain exactly those instance names, each with a non-empty status and a valid timestamp.

**Validates: Requirements 6.5**

### Property 5: Instance archival removes from active listing

*For any* instance, after `run-pipeline.sh --archive <name>`, the instance directory shall exist under `instances/.archived/<name>/` and shall no longer appear in `run-pipeline.sh --list` output.

**Validates: Requirements 6.7**

### Property 6: project.yaml schema validation

*For any* `project.yaml` file, validation against `config/project-schema.json` shall reject the file if any mandatory key (`targetRepo`, `outputDir`, `sopRepoPath`) is missing, and shall accept the file if all mandatory keys are present and all provided optional keys have valid types. The validation shall report all errors (not just the first).

**Validates: Requirements 9.1, 9.4, 9.5**

### Property 7: State file schema conformance

*For any* `state.yaml` produced by the toolkit after any pipeline step, the file shall conform to the state schema (containing `currentPhase`, `currentStep`, `timestamps.lastActivity`, `completedSteps` as a list). *For any* `context.md` produced by the toolkit, it shall contain all required sections: "Where was I?", "What was I doing?", "What's next?", "What's pending my review?", "Key decisions made so far", and "Open questions".

**Validates: Requirements 7.1, 7.2**

### Property 8: Session log append-only invariant

*For any* sequence of N pipeline operations on an instance, the `session-log.md` shall contain at least N entries, and the content of the file after operation K shall be a prefix of the content after operation K+1 (append-only — no entries are ever removed or modified).

**Validates: Requirements 7.3, 7.5**

### Property 9: State files updated after every step

*For any* pipeline step that completes (successfully or with error), all three state files (`state.yaml`, `context.md`, `session-log.md`) shall have a `lastActivity` or entry timestamp greater than or equal to the step's start time.

**Validates: Requirements 7.4, 8.4**

### Property 10: SOP dependency enforcement

*For any* execution of `run-pipeline.sh`, if the SOP repo path in `toolkit-config.yaml` points to a non-existent directory or a directory missing any file listed in `sop-manifest.yaml`'s `requiredFiles`, then the script shall exit with a non-zero code before executing any pipeline phase.

**Validates: Requirements 5.2, 5.3, 27.11**

### Property 11: SOP manifest completeness

*For any* `sop-manifest.yaml` in the SOP repo, every file path listed in `requiredFiles` shall correspond to an existing file in the SOP repo. The manifest shall contain a valid semver `version` and `minCompatibleVersion`.

**Validates: Requirements 1.15**

### Property 12: Discovery script output validity

*For any* Neo4j graph produced by a jQAssistant scan of a Java project, `discover-entrypoints.py` shall produce: (a) `entrypoints.json`, `orchestrators.json`, and `rule-classes.json` that each parse as valid JSON conforming to their respective schemas, (b) a `discovery-report.md` containing sections for total classes, per-annotation counts, suggested bounded contexts, and ambiguities, (c) default extraction depth of 3 for entrypoints and 2 for orchestrators, and (d) every discovered class assigned to exactly one bounded context.

**Validates: Requirements 10.2, 10.3, 10.4, 10.5, 10.6**

### Property 13: Cypher template parameterization

*For any* `.cypher` file in `phases/01-reverse-engineering/src/scripts/queries/`, the file shall not contain hardcoded package names. All project-specific values shall use `${PARAM}` placeholder syntax. *For any* template with `${PARAM}` placeholders and a valid `project.yaml`, parameter substitution shall replace all placeholders, leaving no unsubstituted `${...}` tokens in the executed query.

**Validates: Requirements 11.1, 11.6**

### Property 14: Freshness indicator universality

*For any* artifact generated by the toolkit (PlantUML, Mermaid, Structurizr DSL, BPMN, DMN, test hints), the artifact shall contain a freshness indicator matching the pattern `Generated: YYYY-MM-DD HH:MM | Commit: {hash}` where `{hash}` is either a 7-character Git short hash or `no-git`.

**Validates: Requirements 15.4, 26.1, 26.2, 26.3, 26.4, 26.5, 26.6, 26.7**

### Property 15: Spoon extractor output-per-input invariant

*For any* Spoon extractor (Sequence, BPMN, DMN) and *for any* valid configuration file listing N extraction targets, the extractor shall produce exactly N primary output files (`.puml`, `.bpmn`, or `.dmn` respectively) and exactly N companion files (`*-test-hints.md`, `*-bpmn-test-hints.md`, or `*-dmn-test-cases.md` respectively).

**Validates: Requirements 16.4, 16.10, 17.4, 17.8, 18.5, 18.8**

### Property 16: BPMN/DMN validation invariant

*For any* `.bpmn` file produced by SpoonBpmnExtractor, the file shall pass `xmllint` well-formedness check and contain valid BPMN 2.0 namespace declarations. *For any* `.dmn` file produced by SpoonDmnExtractor, the file shall pass `xmllint` well-formedness check and contain valid DMN 1.3 namespace declarations.

**Validates: Requirements 17.7, 18.7**

### Property 17: DMN hit policy correctness

*For any* rule class analyzed by SpoonDmnExtractor, if the control flow is an if-else chain, the DMN hit policy shall be FIRST; if the control flow is a switch statement, the DMN hit policy shall be UNIQUE.

**Validates: Requirements 18.4**

### Property 18: Rendering fault tolerance

*For any* set of diagram source files where some fail validation, the rendering pipeline shall skip invalid files (reporting each error) and successfully render all valid files. The count of rendered files plus the count of skipped files shall equal the total input file count.

**Validates: Requirements 23.3, 23.4, 23.5, 23.6**

### Property 19: Structurizr DSL validation

*For any* `workspace.dsl` produced by `cypher-to-structurizr.py`, the file shall pass `structurizr-cli validate` without errors and shall contain the target project name from `project.yaml` (not a hardcoded project name).

**Validates: Requirements 20.5, 20.2**

### Property 20: Collated document completeness

*For any* collated architecture document produced by the toolkit, every bounded context defined in `project.yaml` (or auto-discovered) shall be represented in at least one section, every diagram type (sequence, BPMN, DMN, C4, module dependency) shall be represented, and every section shall reference at least one asset. Missing items shall produce `<!-- COMPLETENESS WARNING: {missing item} -->` banners.

**Validates: Requirements 24.6**

### Property 21: Pipeline idempotency

*For any* pipeline phase N, running phase N twice in succession on the same instance with no source changes shall produce identical output files (excluding freshness indicator timestamps).

**Validates: Requirements 27.8**

### Property 22: Pipeline prerequisite enforcement

*For any* pipeline phase N > 0, if the prerequisite phase (N-1) has not completed successfully (as recorded in `state.yaml`), `run-pipeline.sh --phase N` shall exit with a non-zero code and a message identifying the missing prerequisite.

**Validates: Requirements 27.3**

### Property 23: Degraded mode documentation

*For any* pipeline execution in degraded mode (compilation failure, plugin failure, or type resolution failure), the `pipeline-run-summary.md` and the collated document's overview section shall both contain explicit documentation of the reduced capabilities.

**Validates: Requirements 28.4**

### Property 24: jQAssistant configuration generation

*For any* `project.yaml` specifying a framework value (`jakarta-ee`, `spring-boot`, `mixed`, or `auto-detect`), the dynamically generated `.jqassistant.yml` shall declare plugins appropriate for that framework: CDI+EJB+JPA for Jakarta EE, Spring plugin for Spring Boot, all plugins for mixed/auto-detect.

**Validates: Requirements 13.1, 13.3**

### Property 25: Plugin version pinning

*For any* plugin declared in the generated `.jqassistant.yml`, the version shall be an exact version string (not a range, not "latest", not "RELEASE").

**Validates: Requirements 13.5**

### Property 26: Schema reference dual namespace detection

*For any* Neo4j graph containing `javax.*` annotations, the schema reference shall flag the affected modules and the Macro Engine shall select `javax`-specific Cypher query variants for those modules.

**Validates: Requirements 14.5**

### Property 27: Setup script tool verification

*For any* tool in the required tool list, `setup.sh` shall run a version check command and report pass/fail. *For any* tool already installed at a compatible version, `setup.sh` shall skip installation and report "already installed". *For any* set of tool installations where some fail, the summary shall list all tools with their pass/fail status.

**Validates: Requirements 12.4, 12.7, 12.9**

### Property 28: Benchmark comparison invariant

*For any* toolkit run against the IPCE benchmark, the comparison shall verify: (a) diagram type count per bounded context matches or exceeds the reference, (b) all collated document sections are present, (c) all configured bounded contexts are represented, and (d) no `COMPLETENESS WARNING` banners exist. Failures shall produce a `benchmark-gap-report.md` listing specific deficiencies.

**Validates: Requirements 31.4**

### Property 29: Phase stub completeness

*For any* phase stub directory (`phases/02-*` through `phases/06-*/`), the `README.md` shall contain all required sections: objective summary, inputs from prior phases, outputs produced, dependencies, success criteria, and prerequisites from prior phases.

**Validates: Requirements 36.1**

### Property 30: Cloud LLM data policy

*For any* GraphRAG execution with `--allow-cloud-llm`, the data sent to the cloud API shall contain only structural metadata (class names, method signatures, annotation types, package structure) and shall not contain source code content or values from PII-flagged fields.

**Validates: Requirements 35.5**

### Property 31: Multi-Role Review template placeholders

*For any* Multi-Role Review template in the SOP repo, the template shall contain `[INSERT PATH]` and `[INSERT OBJECTIVES]` placeholders and shall not contain project-specific references (e.g., "O1-O6", "Jakarta EE 10", "IPCE").

**Validates: Requirements 1.12**

### Property 32: Credential scan severity classification

*For any* test collection file scanned by the test collection validator, detected credentials shall be classified as HIGH (passwords/tokens), MEDIUM (hostnames/IPs), or LOW (environment-specific strings), and the scan shall warn but not block pipeline execution.

**Validates: Requirements 43.2**


## Error Handling

### Pipeline-Level Error Handling

| Error Condition | Behavior | Recovery |
|---|---|---|
| SOP repo missing or incomplete | Block execution with clear error listing missing files | `--reconfigure` to update SOP path |
| `project.yaml` validation failure | Block with all validation errors listed | Fix config, re-run |
| Target repo path invalid | Block with descriptive error | Fix path in `project.yaml` |
| Compilation failure | Enter degraded mode: source-only Spoon, no ArchUnit/jQAssistant | Fix compilation, re-run from Phase 0 |
| jQAssistant plugin failure | Log diagnostic, fall back to raw annotation queries | Reload plugin or use fallback |
| Neo4j connection failure | Bridge scripts exit non-zero with descriptive error | Check Neo4j lifecycle, re-run Phase 3 |
| Spoon type resolution failure | Process one module at a time, annotate `[unresolved]` | Provide classpath, re-run Phase 5 |
| Individual Cypher query failure | Log error, continue remaining queries | Fix query, re-run Phase 4 |
| Diagram validation failure | Skip invalid file, report error, continue rendering | Fix source file, re-run Phase 6 |
| Review gate rejection | Log rejection reason to session-log.md, exit | Fix issue, re-run current phase |
| Git HEAD mismatch (source changed since scan) | Warn user, offer re-run from Phase 0 | `--force` to bypass, or re-run |
| `outputGitOps` commit failure | Fall back to local-only with warning | Fix Git auth/branch, retry |
| PDF export failure | Fall back to HTML export, log PDF failure reason | Install PDF dependencies |
| Kiro crash | `agentStop` hook writes checkpoint; on restart, steering file auto-recovers | Resume via session recovery |
| Tool installation failure (setup.sh) | Continue installing remaining tools, produce summary | Install failed tools manually |
| Benchmark comparison failure | Produce `benchmark-gap-report.md` with specific deficiencies | Fix deficiencies, re-run benchmark |

### Degraded Mode Cascade

```
Full Mode (all tools available)
  ↓ compilation fails
Degraded Mode Level 1: Source-only Spoon (--no-classpath), no ArchUnit
  ↓ jQAssistant plugins fail
Degraded Mode Level 2: Raw annotation queries, reduced macro-analysis
  ↓ Spoon type resolution fails
Degraded Mode Level 3: Per-module processing, [unresolved] annotations
```

Each degraded level is documented in `pipeline-run-summary.md` and the collated document overview.

### Session Log Durability

- `session-log.md` writes are flushed after each entry (not buffered)
- The `agentStop` Kiro hook triggers a checkpoint write on unexpected stops
- Session logs are retained for the lifetime of the instance (no automatic purging)
- The log always reflects the last completed step, even after crashes

## Testing Strategy

### Dual Testing Approach

The toolkit requires both unit tests and property-based tests for comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, integration points, and error conditions
- **Property-based tests**: Verify universal properties across randomly generated inputs using a PBT library

### Property-Based Testing Configuration

- **Library**: [Hypothesis](https://hypothesis.readthedocs.io/) for Python components, [jqwik](https://jqwik.net/) for Java components
- **Minimum iterations**: 100 per property test
- **Tag format**: `Feature: codebase-transformation-toolkit, Property {number}: {property_text}`
- Each correctness property from the design document shall be implemented by a single property-based test

### Test Categories

#### Python Component Tests (Hypothesis)

| Property | Test Target | Generator Strategy |
|---|---|---|
| P1: Project-agnostic content | Steering/template files | Scan all files, regex for banned terms |
| P6: project.yaml validation | Schema validator | Generate random YAML with/without mandatory keys |
| P11: SOP manifest completeness | Manifest validator | Generate manifests with random file lists |
| P12: Discovery output validity | discover-entrypoints.py | Generate random Neo4j graph fixtures |
| P13: Cypher template parameterization | Template substitution | Generate random project.yaml + template combos |
| P14: Freshness indicator | All generators | Generate artifacts, check for indicator pattern |
| P18: Rendering fault tolerance | Rendering pipeline | Generate mix of valid/invalid diagram files |
| P19: Structurizr DSL validation | cypher-to-structurizr.py | Generate random project configs + graph data |
| P30: Cloud LLM data policy | GraphRAG data filter | Generate random class metadata + PII fields |
| P32: Credential scan | Test collection validator | Generate collections with embedded credentials |

#### Java Component Tests (jqwik)

| Property | Test Target | Generator Strategy |
|---|---|---|
| P15: Output-per-input | Spoon extractors | Generate random entrypoint configs |
| P16: BPMN/DMN validation | Spoon BPMN/DMN extractors | Generate random orchestrator/rule configs |
| P17: DMN hit policy | SpoonDmnExtractor | Generate random if-else and switch ASTs |
| P24: jQAssistant config | Config generator | Generate random project.yaml framework values |
| P25: Plugin version pinning | Config generator | Generate configs, verify no version ranges |

#### Shell Script Tests

| Property | Test Target | Approach |
|---|---|---|
| P2: Instance isolation | run-pipeline.sh | Create two instances, operate on one, verify other unchanged |
| P3: Instance creation | run-pipeline.sh --new | Generate random names/paths, verify skeleton |
| P4: Instance listing | run-pipeline.sh --list | Create N instances, verify listing completeness |
| P5: Instance archival | run-pipeline.sh --archive | Archive instances, verify moved and delisted |
| P8: Session log append-only | session-log.md | Perform operations, verify log only grows |
| P10: SOP dependency | run-pipeline.sh | Remove SOP files, verify blocking |
| P21: Pipeline idempotency | run-pipeline.sh --phase | Run phase twice, diff outputs (excluding timestamps) |
| P22: Prerequisite enforcement | run-pipeline.sh --phase | Skip prerequisites, verify blocking |
| P27: Setup tool verification | setup.sh | Run setup, verify per-tool pass/fail reporting |

#### Integration Tests (Unit-Style)

| Test | Target | Type |
|---|---|---|
| Smoke test end-to-end | run-smoke-test.sh | Example |
| IPCE benchmark comparison | run-benchmark.sh --tier2 | Example |
| Generic benchmark (Phase B) | run-benchmark.sh --tier1 | Example |
| First-run experience | New toolkit clone → setup → smoke test | Example |
| Session recovery after crash | Simulate crash, verify context.md recovery | Example |
| Degraded mode cascade | Remove compilation, verify fallback chain | Example |
| outputGitOps commit flow | Enable GitOps, verify commit or fallback | Example |
| Multi-Role Review template migration | Compare migrated vs. original (minus IPCE refs) | Example |

### Test Execution Order

1. Unit tests (fast, no external dependencies)
2. Property-based tests (100+ iterations each)
3. Smoke test (validates toolchain)
4. Tier 1 generic benchmark (Phase B, when available)
5. Tier 2 IPCE benchmark
6. Integration tests

### CI Test Configuration

- GitHub Actions: All tests run on every push to main
- `LIGHTWEIGHT_MODE=true` on runners with <16 GB RAM (skips Spoon-dependent tests)
- Regression check: `diff` key outputs against baselines with freshness indicators excluded
- `GATES_APPROVED` for CI gate management
