# Static Analysis Pipeline — Requirements Document (v2-merged)

## Introduction

This document specifies the requirements for the IPCE Static Analysis Reverse Engineering Pipeline — the executable code layer that transforms the documentation suite (docs 00–07, 8 recipes) into a working static analysis toolchain. The pipeline follows a Bifurcated Extraction architecture: a Macro-Structural Engine (jQAssistant → Neo4j → Cypher → Structurizr/PlantUML) and a Micro-Behavioral Engine (Spoon → AST Visitors → PlantUML/BPMN/DMN). All code targets macOS ARM (Apple Silicon) and a Java 17 / Jakarta EE 10 codebase with 14 Maven modules and ~2,333 source files.

This spec covers static analysis only — extracting architecture from source code and bytecode without executing the application. A future runtime analysis spec may cover dynamic tracing, profiling, and live message flow capture (see DEFERRED-BUT-IMPORTANT.md).

### Pipeline Step Chain — How Each Step Enables the Next

| Step | What It Produces | Why It Matters | What Depends On It |
|---|---|---|---|
| **Compile** (Macro Step 1) | `.class` bytecode in `target/classes/` | Bytecode contains resolved type information, annotation metadata, and method signatures. jQAssistant and ArchUnit cannot operate without it. | Scan, ArchUnit, Classpath Assembly |
| **Scan** (Macro Step 2) | Neo4j graph database (~50,000+ nodes) | Transforms 2,333 files into a queryable graph. Without the graph, every structural question requires manual grep. | Schema Discovery, all Cypher Queries, C4 Generation |
| **Schema Discovery** (Macro Step 3) | `schema-reference.md` — validated node labels and relationship types | jQAssistant's graph schema varies by plugin version. Schema discovery catches mismatches before queries silently return zero rows. | All Cypher Queries |
| **Cypher Queries** (Macro Step 4) | Tabular result sets (module deps, call chains, CRUD matrix, Kafka topology) | The raw graph answers nothing specific. Cypher queries extract specific architectural views. | Python Bridge Scripts, Structurizr DSL Generation |
| **Python Bridge** (Macro Step 5) | PlantUML `.puml`, Mermaid `.mmd`, Structurizr `workspace.dsl` | Query results are CSV/JSON tables — the bridge transforms tabular data into diagram syntax. | Rendering, Collation |
| **Configure** (Micro Step 1) | `entrypoints.json`, `orchestrators.json`, `rule-classes.json` | Config files focus Spoon extraction on specific bounded contexts and entrypoints. | All Spoon Processors |
| **Parse** (Micro Step 2) | In-memory AST | A navigable code model for processors to walk. | All Spoon Processors, Type Resolution |
| **Resolve** (Micro Step 3) | Enhanced AST with cross-module type resolution | Without resolution, cross-module calls show as `[unresolved]`. | Spoon Processors (improved accuracy) |
| **Extract** (Micro Step 4) | `.puml` sequence diagrams, `.bpmn` business flows, `.dmn` decision tables | Each processor walks the AST to extract different information. | Rendering, Collation |
| **ArchUnit** (Supporting) | Component dependency diagrams + test gap report | Validates layer architecture and identifies untested JAX-RS endpoints. | Collation, CI regression checks |
| **Infrastructure Reference** (Supporting) | `infrastructure-reference.md` with datasource/JMS/Kafka mappings | Cross-references code-level analysis with actual runtime config from `server.xml`. | C4 Container view validation, EAR Deployment Topology |
| **Render** (Final) | SVG images from all diagram source files | Makes diagrams universally viewable. | Collated Architecture Document |
| **Collate** (Final) | Structured architecture document with all diagrams and cross-references | The deliverable. | Stakeholder review, onboarding validation |

## Pipeline Input — What the Pipeline Consumes

The sole input is the **IPCE Java codebase** located in `workspace/`. Additionally:
- **Open Liberty `server.xml` files** — infrastructure configuration (datasources, JMS, Kafka, Jakarta EE features)
- **Maven `pom.xml` files** — module dependencies, plugin configurations, build metadata
- **Entrypoint configuration files** (`config/entrypoints.json`, `config/orchestrators.json`, `config/rule-classes.json`) — JSON files defining extraction targets by bounded context
- **Database SQL scripts** in `sopra-banking-ipce-lib/sopra-banking-ipce-database/` — PostgreSQL/Oracle/DB2/SQL Server DDL for cross-referencing with JPA entities

The pipeline does NOT consume runtime data, logs, database contents, or external API responses.


## Pipeline Data Flow — How Inputs Become Diagrams

### Macro-Structural Engine (Structural Diagrams)

```
COMPILE → .class bytecode
  → jQAssistant SCAN → Neo4j Graph (~50,000+ nodes)
    → SCHEMA DISCOVERY → schema-reference.md (validated labels/relationships)
    → CYPHER QUERIES → Result Sets (module deps, call chains, CRUD, Kafka)
      → PYTHON BRIDGE → PlantUML / Mermaid / Structurizr DSL
        → RENDER → SVG images
```

### Micro-Behavioral Engine (Behavioral Diagrams)

```
CONFIGURE → entrypoints.json, orchestrators.json, rule-classes.json
  → Spoon PARSE → In-memory AST
    → RESOLVE (optional) → Enhanced AST with cross-module type resolution
      → EXTRACT → .puml sequences, .bpmn flows, .dmn decision tables
        → RENDER → SVG images + validated XML
```

### Supporting Inputs

- **ArchUnit analysis** (Req 13): Runs as JUnit test against bytecode → PlantUML component diagrams + test gap report
- **Infrastructure reference** (Req 18): Parses `server.xml` → markdown reference document
- **Database cross-reference** (Req 5): Compares JPA entities against SQL DDL scripts → unmapped tables report

### End-to-End Summary

```
IPCE Java Codebase (workspace/)
  ├──[compile]──→ .class bytecode
  │                 ├──[jQAssistant scan]──→ Neo4j Graph
  │                 │   ├──[Schema discovery]──→ schema-reference.md
  │                 │   └──[Cypher queries]──→ Result Sets ──→ [Python bridge] ──→ PlantUML/Mermaid/Structurizr
  │                 ├──[ArchUnit test]──→ Component diagrams + test gap report
  │                 └──[Classpath assembly]──→ Spoon classpath JARs
  ├──[Spoon parse]──→ AST
  │   ├──[SpoonSequenceExtractor]──→ Sequence diagrams + test hints
  │   ├──[SpoonBpmnExtractor]──→ Business flows (.bpmn) + BPMN test hints
  │   └──[SpoonDmnExtractor]──→ Decision tables (.dmn) + DMN test cases
  ├──[server.xml scan]──→ Infrastructure reference
  ├──[SQL script scan]──→ Unmapped tables report
  └──[config files]──→ Entrypoint/orchestrator/rule-class targeting

All diagram sources ──[render]──→ SVG images ──[collate]──→ Architecture Document + PDF
```

## Pipeline Output Directory Map

```
ReverseEngineering/
├── output/
│   ├── archunit/                    # ArchUnit component diagrams (.puml + .svg) + test-gap-report.md
│   ├── plantuml/
│   │   ├── components/              # Module dependency diagrams from Cypher queries
│   │   ├── data-flow/               # Service-to-entity data flow diagrams
│   │   └── sequences/               # Sequence diagrams from Spoon + *-test-hints.md companions
│   ├── mermaid/                     # Mermaid flowcharts + kafka-topology.csv baseline
│   ├── structurizr/                 # Structurizr C4 workspace DSL
│   ├── bpmn-dmn/                    # BPMN flows + DMN tables + test hint/case companions
│   │   └── intermediate/            # Optional JSON from Spoon BPMN extractor (--emit-json)
│   ├── maven-deps/                  # Maven dependency tree (.dot) + unmapped tables report
│   ├── rendered/                    # Rendered SVG/PNG from all diagram sources
│   │   └── slides/                  # Slide-ready 1920×1080 renders of key diagrams
│   ├── collated/                    # Final architecture document
│   │   ├── 00-overview.md ... 07-cross-cutting-concerns.md
│   │   ├── appendix-a through appendix-e
│   │   ├── ipce-architecture.pdf
│   │   └── assets/                  # SVGs + draw.io XML files
│   ├── baselines/                   # Regression check baselines (module deps, DSL, Kafka)
│   └── soot/                        # Soot call graph output (future/optional)
├── src/scripts/
│   └── queries/
│       ├── *.cypher                 # Cypher query files
│       ├── schema-reference.md      # Validated Neo4j graph schema
│       └── infrastructure-reference.md
├── config/                          # Entrypoint/orchestrator/rule-class JSON configs
├── smoke-test/                      # Minimal canary project for toolchain validation
└── tools/
    └── spoon-classpath/             # Assembled module JARs for Spoon type resolution
```

## Artifact Persistence Strategy

| Category | Committed to Git? | Rationale |
|---|---|---|
| Text diagram sources (`.puml`, `.mmd`, `.dsl`, `.bpmn`, `.dmn`, `.cypher`) | ✅ Yes | Small, diffable, reviewable in MRs |
| Test hint/case companion files (`*-test-hints.md`, `*-bpmn-test-hints.md`, `*-dmn-test-cases.md`) | ✅ Yes | Actionable by QA, text-based |
| Schema/infrastructure references (`.md`) | ✅ Yes | Standalone documentation value |
| Entrypoint configs (`.json`) | ✅ Yes | Reproducibility |
| Collated document sections + assets (`.md`, `.svg`, `.drawio`, `.pdf`) | ✅ Yes | Final deliverable must be self-contained |
| ArchUnit test gap report | ✅ Yes | Actionable by QA |
| Kafka topology CSV baseline | ✅ Yes | Regression detection |
| Intermediate JSON (`output/bpmn-dmn/intermediate/`) | ❌ No (gitignored) | Debugging only, regenerated each run |
| Rendered SVGs in `output/rendered/` | ❌ No (gitignored) | Staging area, copied to collated/assets/ |
| Neo4j graph database (`.jqassistant/store/`) | ❌ No (gitignored) | Large binary, rebuilt each scan |
| `.class` bytecode (`target/classes/`) | ❌ No (gitignored) | Standard Maven output |
| Spoon classpath JARs (`tools/spoon-classpath/`) | ❌ No (gitignored) | Rebuilt from Maven output |

**Key Principle**: Commit text, gitignore binaries — except collated deliverable assets.

## Glossary

- **Pipeline**: The complete static analysis reverse-engineering toolchain
- **Macro_Engine**: jQAssistant → Neo4j → Cypher query processing stream (structural diagrams)
- **Micro_Engine**: Spoon AST → PlantUML/BPMN/DMN processing stream (behavioral diagrams)
- **Bridge_Script**: Python script connecting Neo4j query results to diagram formats
- **Spoon_Processor**: Custom Java class using Spoon AST framework for behavioral extraction
- **Entrypoint_Config**: JSON configuration defining extraction targets by bounded context
- **Schema_Reference**: Validated document mapping actual Neo4j labels/relationships to query patterns
- **Bounded_Context**: Domain-driven grouping by ISO 20022 message type
- **Review_Gate**: Mandatory human approval checkpoint between pipeline phases (G1–G6)
- **Collated_Document**: Final architecture document assembling all diagrams with narrative
- **Freshness_Indicator**: Timestamp + Git commit hash embedded in every generated diagram
- **IPCE**: Instant Payment Clearing Engine — the target Java codebase
- **CSM**: Clearing and Settlement Mechanism — external payment networks
- **OPSP**: Outbound Payment Service Processor
- **BPSP**: Beneficiary Payment Service Processor


## Requirements

### Requirement 1: Pipeline Smoke Test

**User Story:** As a pipeline operator, I want a smoke test that validates the entire toolchain end-to-end on a minimal canary project before running on the full IPCE codebase, so that tool version incompatibilities and configuration errors are caught early.

#### Acceptance Criteria

1. THE Pipeline SHALL provide a minimal smoke test project at `ReverseEngineering/smoke-test/` with a `pom.xml`, at least one JAX-RS resource, one CDI service, one EJB, one JPA entity, and one Kafka consumer class
2. WHEN the smoke test pipeline is executed, THE Pipeline SHALL compile the project, run ArchUnit, scan with jQAssistant, execute at least one Cypher query, generate a Structurizr DSL, and run Spoon on one entrypoint
3. WHEN the smoke test completes, THE Pipeline SHALL verify that output files exist in `output/archunit/`, `output/plantuml/sequences/`, and `output/structurizr/`
4. IF any smoke test step fails, THEN THE Pipeline SHALL report the failure with a diagnostic message before the operator invests time running on the full IPCE codebase
5. WHEN the smoke test Spoon extraction completes, THE Pipeline SHALL verify that at least one `*-test-hints.md` companion file exists in `output/plantuml/sequences/`
6. THE Pipeline SHALL provide a `run-smoke-test.sh` script at `ReverseEngineering/smoke-test/` that executes all smoke test steps (compile, ArchUnit, jQAssistant scan, Cypher query, Structurizr DSL generation, Spoon extraction) in sequence and exits with a non-zero code on first failure, printing a summary of passed/failed steps

### Requirement 2: jQAssistant Configuration and Scan

**User Story:** As a pipeline operator, I want to configure and run jQAssistant against the IPCE bytecode, so that a Neo4j graph database is populated with all structural relationships for Cypher-based macro-analysis.

#### Acceptance Criteria

1. THE Pipeline SHALL provide a `jqassistant.yml` configuration file at `.jqassistant/` that declares the Java, CDI, EJB, JPA, Maven, and PlantUML Report plugins for jQAssistant 2.5.0
2. WHEN `mvn compile jqassistant:scan jqassistant:analyze -DskipTests` is executed, THE Macro_Engine SHALL populate a Neo4j graph containing Class, Method, Field, Annotation, and Maven Project nodes
3. WHEN the scan completes, THE Macro_Engine SHALL contain nodes for Jakarta EE annotations (`jakarta.ws.rs.Path`, `jakarta.inject.Inject`, `jakarta.ejb.Stateless`, `jakarta.ejb.MessageDriven`, `jakarta.persistence.Entity`, `jakarta.enterprise.context.ApplicationScoped`)
4. IF a jQAssistant plugin fails to load, THEN THE Pipeline SHALL log a diagnostic message identifying the failed plugin and provide a fallback Cypher query using raw annotation nodes
5. WHEN `mvn jqassistant:server` is executed, THE Macro_Engine SHALL start a Neo4j browser accessible at `http://localhost:7474`
6. THE Pipeline SHALL verify plugin loading immediately after scan by running plugin verification queries (Java class count, CDI bean count, EJB count, JPA entity count, Maven project count) and reporting any zero-count results
7. THE `jqassistant.yml` SHALL pin specific versions for all declared plugins (Java, CDI, EJB, JPA, Maven, PlantUML Report) to ensure reproducible graph schemas across environments

### Requirement 3: Schema Discovery and Validation

**User Story:** As a pipeline operator, I want to discover and validate the Neo4j graph schema after scanning, so that all subsequent Cypher queries are written against verified node labels and relationship types.

#### Acceptance Criteria

1. WHEN the jQAssistant scan completes, THE Pipeline SHALL generate a `schema-reference.md` file at `ReverseEngineering/src/scripts/queries/schema-reference.md` listing all node labels, relationship types, and their counts
2. THE Schema_Reference SHALL include a Jakarta EE Annotation Coverage table showing the count of classes annotated with each Jakarta EE annotation (`@Path`, `@Inject`, `@Stateless`, `@MessageDriven`, `@Entity`, `@ApplicationScoped`)
3. THE Schema_Reference SHALL include a Recipe Query Validation table confirming that each Recipe (1–8) query pattern matches the actual graph schema, with a per-recipe row showing: recipe name, expected node labels, expected relationship types, actual count (non-zero = ✅, zero = ❌), and suggested corrective action for any ❌ result
4. IF any expected node label or relationship type is missing from the graph, THEN THE Pipeline SHALL flag the discrepancy and suggest a corrective action (plugin reload or fallback query)

### Requirement 4: Bounded Context Validation

> **Depends on**: Req 2 (jQAssistant scan must complete before bounded context validation can run against the Neo4j graph).

**User Story:** As a pipeline operator, I want to validate that the assumed bounded context mapping matches the actual codebase before writing Cypher queries or configuring Spoon entrypoints, so that extraction targets the correct classes.

#### Acceptance Criteria

1. THE Pipeline SHALL verify that all P1 and P2 entrypoint classes (`OpspIsoProcessorService`, `BpspIsoProcessorService`, CSM Bridge, Timeout Manager, `CSMFileProcessJob`) exist in the Neo4j graph with expected package and method signatures
2. IF any entrypoint class is missing, renamed, or in a different package, THEN THE Pipeline SHALL document the discrepancy and update the bounded context mapping and config files accordingly
3. THE Pipeline SHALL verify method signatures for Spoon targeting by querying the Neo4j graph for target methods (e.g., `processMessage`) and their parameter types

### Requirement 5: Cypher Query Library for Macro-Analysis

**User Story:** As a pipeline operator, I want a library of reusable Cypher queries, so that I can extract module dependencies, service call chains, JPA entity relationships, CRUD matrices, and Kafka topology from the Neo4j graph.

#### Acceptance Criteria

##### Graph Queries (AC 1–7)

1. THE Pipeline SHALL provide a `module-dependencies.cypher` query file that extracts Maven module parent-child and inter-module dependency relationships
2. THE Pipeline SHALL provide a `service-call-chains.cypher` query file that traces JAX-RS `@Path` endpoints through CDI/EJB service invocations to a depth of 5 hops, excluding `java.*`, `jakarta.*`, and `org.apache.*` packages
3. THE Pipeline SHALL provide a `jpa-entity-relationships.cypher` query file that extracts all `@Entity` classes with their `@Table` names and maps service-to-repository CRUD operations
4. THE `jpa-entity-relationships.cypher` query SHALL include a PII classification column that flags `@Entity` classes whose `@Column`-annotated fields match payment-sensitive name patterns (containing `account`, `iban`, `bic`, `beneficiary`, `amount`, `creditor`, `debtor`) for PSD2/PCI-DSS compliance traceability. THE PII classification is a heuristic based on field name patterns and SHALL be flagged as "Requires Manual Compliance Review" in the output. False positives and false negatives are expected.
5. THE Pipeline SHALL provide a Kafka topology Cypher query that identifies producer and consumer classes for each Kafka topic, including priority level annotations and `@MessageDriven` activation config traversal for MDB consumer-to-topic bindings
6. THE Pipeline SHALL store all `.cypher` files in `ReverseEngineering/src/scripts/queries/`
7. WHEN a Cypher query is executed against the Neo4j graph, THE Macro_Engine SHALL return results that can be transformed into PlantUML or Mermaid diagram source by the Bridge_Script

##### Database Cross-Reference (AC 8–9)

8. THE Pipeline SHALL cross-reference JPA entities against database SQL scripts in `sopra-banking-ipce-lib/sopra-banking-ipce-database/` to identify unmapped tables, stored procedures, triggers, and views not visible through JPA (TA-1). This is a file-system analysis, not a Cypher query.
9. THE Pipeline SHALL detect native SQL queries (`createNativeQuery`, `@NamedNativeQuery`) that bypass JPA abstraction and flag them for manual review (TA-2). This is a source-code grep, not a Cypher query.

### Requirement 6: Python Bridge Script — Cypher to PlantUML

**User Story:** As a pipeline operator, I want a Python script that transforms Neo4j Cypher query results into PlantUML diagram source files, so that structural diagrams are generated automatically from the graph.

#### Acceptance Criteria

1. THE Bridge_Script `cypher-to-plantuml.py` SHALL accept a `--query` parameter pointing to a `.cypher` file and a `--neo4j` parameter for the Neo4j bolt URI
2. THE Bridge_Script SHALL connect to Neo4j using the official `neo4j` Python driver (not `py2neo`)
3. WHEN a module dependency query is executed, THE Bridge_Script SHALL produce a PlantUML component diagram at the path specified by `--output`
4. THE Bridge_Script SHALL embed a Freshness_Indicator (timestamp and Git commit short hash) as a PlantUML footer in every generated `.puml` file
5. IF the Neo4j connection fails, THEN THE Bridge_Script SHALL exit with a non-zero exit code and a descriptive error message
6. THE Bridge_Script SHALL apply the naming convention `{bounded-context}-{diagram-type}-{message-type}.puml` to all output files

### Requirement 7: Python Bridge Script — Macro Diagram Extraction

**User Story:** As a pipeline operator, I want a comprehensive Python script that runs all macro-analysis Cypher queries and produces the full set of structural diagrams, so that Phase 3 can be executed in a single command.

> **Relationship to Req 6**: `extract-macro-diagrams.py` MAY delegate to `cypher-to-plantuml.py` (Req 6) for PlantUML generation, or MAY implement the bridge logic directly. The key constraint is that both scripts use the same `neo4j` Python driver and produce identical output format.

#### Acceptance Criteria

1. THE Bridge_Script `extract-macro-diagrams.py` SHALL accept `--neo4j`, `--output-plantuml`, and `--output-mermaid` parameters
2. WHEN executed, THE Bridge_Script SHALL run all Cypher queries in `ReverseEngineering/src/scripts/queries/` and produce corresponding PlantUML and Mermaid diagram files
3. THE Bridge_Script SHALL produce PlantUML component diagrams in `ReverseEngineering/output/plantuml/components/`
4. THE Bridge_Script SHALL produce PlantUML data flow diagrams in `ReverseEngineering/output/plantuml/data-flow/`
5. THE Bridge_Script SHALL produce Mermaid flowcharts in `ReverseEngineering/output/mermaid/`
6. THE Bridge_Script SHALL embed a Freshness_Indicator in every generated diagram file
7. IF any individual query fails, THEN THE Bridge_Script SHALL log the error and continue processing remaining queries
8. THE Bridge_Script SHALL produce a `kafka-topology.csv` alongside the Kafka topology Mermaid file, with columns `topic_name`, `producer_class`, `consumer_class` for regression baseline comparison

### Requirement 8: Spoon Sequence Diagram Extractor

**User Story:** As a pipeline operator, I want a Spoon AST processor that extracts method call chains from specified entrypoints and produces PlantUML sequence diagrams, so that behavioral flows are documented per bounded context.

#### Acceptance Criteria

1. THE Spoon_Processor `SpoonSequenceExtractor.java` SHALL accept an `--entrypoints` parameter pointing to `config/entrypoints.json` and an `--output` directory path
2. WHEN executed, THE Spoon_Processor SHALL parse the source code using Spoon 11.2.x+ and trace method invocations from each configured entrypoint to the configured depth limit
3. THE Spoon_Processor SHALL exclude packages matching the patterns defined in the `excludePatterns` array of `config/entrypoints.json` (including `java.*`, `jakarta.*`, `org.apache.*`, `com.ibm.websphere.*`, `com.ibm.ws.*`)
4. THE Spoon_Processor SHALL produce one PlantUML sequence diagram `.puml` file per entrypoint, using the `outputFile` name from the configuration
5. THE Spoon_Processor SHALL group participants into PlantUML `box` sections by architectural layer (JAX-RS Resource, CDI/EJB Service, DAO/Repository, External System)
6. THE Spoon_Processor SHALL use `autonumber` for call sequence numbering
7. THE Spoon_Processor SHALL include a title containing the bounded context name and ISO 20022 message type from the entrypoint configuration
8. WHEN the Spoon classpath is provided via `setSourceClasspath()`, THE Spoon_Processor SHALL resolve cross-module method calls using the compiled dependency JARs in `ReverseEngineering/tools/spoon-classpath/`
9. IF type resolution fails for a method call, THEN THE Spoon_Processor SHALL include the call in the diagram with an `[unresolved]` annotation
10. THE Spoon_Processor SHALL be configured with sufficient JVM heap (recommended minimum: 8 GB via `-Xmx8g`) and SHALL process one bounded context at a time to manage memory consumption
11. FOR EACH sequence diagram produced, THE Spoon_Processor SHALL generate a companion `*-test-hints.md` file containing: (a) mock boundaries — every DAO/Repository and external service client, (b) input variations — every `CtIf`/`CtSwitch` branch with condition and suggested test case, (c) error paths — every `CtTry`/`CtCatch` block with exception type and negative test case, (d) suggested test skeleton with `@Test` method names, (e) cross-reference to corresponding Postman/SOAP test collection file in `Testing/` if one exists

### Requirement 9: Spoon BPMN Business Flow Extractor

**User Story:** As a pipeline operator, I want a Spoon AST processor that extracts business process flows from orchestrator services and produces Camunda BPMN 2.0 XML files, so that business analysts can review payment processing flows.

#### Acceptance Criteria

1. THE Spoon_Processor `SpoonBpmnExtractor.java` SHALL accept a `--services` parameter pointing to `config/orchestrators.json` and an `--output` directory path
2. WHEN executed, THE Spoon_Processor SHALL analyze the control flow of each configured orchestrator class and produce a Camunda BPMN 2.0 XML file
3. THE Spoon_Processor SHALL map method calls to BPMN Service Tasks, conditional branches to Exclusive Gateways, loops (`CtForEach`/`CtFor`/`CtWhile`) to BPMN loop markers, parallel streams to Parallel Gateways, and try-catch blocks to Error Boundary Events
4. THE Spoon_Processor SHALL produce one `.bpmn` file per ISO 20022 message type per direction, using the `outputFile` name from the configuration
5. THE Spoon_Processor SHALL annotate each BPMN Service Task with the source method name for traceability
6. THE Spoon_Processor SHALL embed a Freshness_Indicator as a BPMN documentation element
7. WHEN the generated `.bpmn` file is validated, THE output SHALL pass `bpmnlint` (with `.bpmnlintrc` config at `ReverseEngineering/.bpmnlintrc`) and `xmllint --schema` against the BPMN 2.0 XSD without errors. WHEN opened in bpmn.io, THE output SHALL render correctly.
8. FOR EACH BPMN file produced, THE Spoon_Processor SHALL generate a companion `*-bpmn-test-hints.md` file containing: (a) each Exclusive Gateway decision point as a test case with both true/false branch conditions, (b) each Error Boundary Event as a negative test case
9. THE Spoon_Processor SHALL support an optional `--emit-json` flag that outputs a structured intermediate JSON representation of the extracted process to `output/bpmn-dmn/intermediate/` for debugging, review, and training team use (quiz generation, interactive walkthroughs, change reports between extraction runs)

### Requirement 10: Spoon DMN Decision Table Extractor

**User Story:** As a pipeline operator, I want a Spoon AST processor that extracts routing and validation logic from specified classes and produces Camunda DMN 1.3 XML files, so that business rules are documented as auditable decision tables.

#### Acceptance Criteria

1. THE Spoon_Processor `SpoonDmnExtractor.java` SHALL accept a `--classes` parameter pointing to `config/rule-classes.json` and an `--output` directory path
2. WHEN executed, THE Spoon_Processor SHALL analyze if-else chains, switch statements, and conditional expressions in each configured rule class and produce a Camunda DMN 1.3 XML file
3. THE Spoon_Processor SHALL map each condition to a DMN input column and each outcome to a DMN output column
4. THE Spoon_Processor SHALL set the DMN hit policy based on the control flow structure (FIRST for if-else chains, UNIQUE for switch statements)
5. THE Spoon_Processor SHALL produce one `.dmn` file per configured rule class, using the `outputFile` name from the configuration
6. THE Spoon_Processor SHALL produce a companion markdown table as a human-readable fallback alongside each `.dmn` file
7. WHEN the generated `.dmn` file is validated, THE output SHALL pass `xmllint` well-formedness check and namespace validation against the DMN 1.3 namespace (`https://www.omg.org/spec/DMN/20191111/MODEL/`). WHEN opened in bpmn.io DMN viewer, THE output SHALL render correctly.
8. FOR EACH DMN file produced, THE Spoon_Processor SHALL generate a companion `*-dmn-test-cases.md` file containing: (a) one test case per DMN rule row specifying input values and expected output, (b) boundary value test cases for each numeric or date input column
9. THE Spoon_Processor SHALL perform POJO field type resolution via Spoon's type system to assign correct DMN types (string, double, boolean, date, integer) to input/output columns, with generic type unwrapping for `Optional<T>`, `List<T>`, etc., using the Java-to-DMN type mapping: `String`→`string`, `BigDecimal`→`double`, `LocalDate`→`date`, `boolean`/`Boolean`→`boolean`
10. IF type resolution is unavailable (no classpath), THEN THE Spoon_Processor SHALL fall back to `string` type for all columns with `[unresolved-type]` annotations and flag the table as "Regulatory Review: Blocked — types unresolved". THE Pipeline SHALL surface all "Regulatory Review: Blocked" flags in the `pipeline-run-summary.md` (Req 22 AC-7) and in the collated document's `06-decision-tables.md` section as a prominent warning.

### Requirement 11: Entrypoint Configuration Files

**User Story:** As a pipeline operator, I want JSON configuration files that define extraction targets organized by bounded context, so that the Spoon processors and CI pipeline know which classes to analyze.

#### Acceptance Criteria

1. THE Pipeline SHALL provide `config/entrypoints.json` defining sequence diagram extraction targets with fields: `boundedContext`, `messageType`, `className`, `methodName`, `depth`, and `outputFile`
2. THE Pipeline SHALL provide `config/orchestrators.json` defining BPMN extraction targets with fields: `messageType`, `className`, and `outputFile`
3. THE Pipeline SHALL provide `config/rule-classes.json` defining DMN extraction targets with fields: `purpose`, `className`, and `outputFile`
4. THE Entrypoint_Config files SHALL include P1 bounded contexts (Payment Initiation pacs.008 outbound, Payment Reception pacs.008 inbound) and P2 bounded contexts (Status Reporting pacs.002, Recall camt.056/camt.029) as initial targets
5. THE Entrypoint_Config `entrypoints.json` SHALL include an `excludePatterns` array listing package prefixes to filter from extraction
6. WHEN a new bounded context is identified, THE Entrypoint_Config files SHALL support adding new entries without modifying the extractor code
7. THE config files SHALL be populated with actual IPCE class names confirmed via Schema Discovery (Req 3) and Bounded Context Validation (Req 4) — not illustrative placeholders. Verify no file contains placeholder names like `PaymentController`, `PaymentRouter`, `PaymentValidator` that don't match actual IPCE FQNs.
8. THE Pipeline SHALL provide a documented procedure (script or step-by-step instructions in `run-pipeline.sh`) for populating config files from Schema Discovery and Bounded Context Validation outputs, so that the operator knows how to go from an empty config to a validated one
9. EACH Entrypoint_Config file SHALL include a metadata header comment recording `last-modified-by`, `date`, and `validated-against` (schema-reference.md commit hash), so that config provenance is auditable.

### Requirement 12: Structurizr C4 Architecture Generation

**User Story:** As a pipeline operator, I want to generate a Structurizr DSL workspace from jQAssistant Cypher query results, so that C4 System Context, Container, and Component views are produced automatically.

#### Acceptance Criteria

1. THE Pipeline SHALL provide a Python bridge script `cypher-to-structurizr.py` that queries Neo4j for Jakarta EE annotated classes and produces a `workspace.dsl` file at `ReverseEngineering/output/structurizr/`
2. THE `workspace.dsl` SHALL define a C4 System Context view showing IPCE and all external systems (CSMs, IPE, ABAM, MKTP, SFLM, Hermes, Bespin). External systems are defined as constants in the script based on the domain model in doc 00 — they are not auto-discovered from the Neo4j graph.
3. THE `workspace.dsl` SHALL define a C4 Container view showing each deployable module, databases (PostgreSQL), message brokers (Kafka, IBM MQ, ActiveMQ), and cache (Redis)
4. THE `workspace.dsl` SHALL define at least one C4 Component view showing CDI/EJB components within a container, with technology labels derived from Jakarta EE annotations
5. WHEN `structurizr-cli validate -workspace workspace.dsl` is executed, THE generated DSL SHALL pass validation without errors
6. WHEN `structurizr-cli export -workspace workspace.dsl -format plantuml/c4plantuml` is executed, THE Pipeline SHALL produce C4 PlantUML files in `ReverseEngineering/output/plantuml/components/`
7. THE `workspace.dsl` SHALL include a Freshness_Indicator in the workspace description field
8. THE `cypher-to-structurizr.py` script SHALL be standalone, accepting `--neo4j` and `--output` parameters, using the official `neo4j` Python driver

### Requirement 13: ArchUnit Architecture Enforcement Test

**User Story:** As a pipeline operator, I want an ArchUnit JUnit test that validates layer dependencies and exports PlantUML component diagrams, so that architectural rules are enforced and component dependency diagrams are generated automatically.

#### Acceptance Criteria

1. THE Pipeline SHALL provide an `ArchitectureEnforcementTest.java` class in `src/test/java/` that imports all classes from the `com.sopra.banking.ipce` package
2. THE ArchUnit test SHALL define layers for REST (`..jaxrs..`, `..jaxrsendpoint..`), SOAP (`..jaxws..`, `..jaxwsendpoint..`), EJB (`..ejb..`), Services (`..business..`, `..service..`), and DAOs (`..database..`, `..dao..`)
3. WHEN `mvn test -Dtest=ArchitectureEnforcementTest` is executed, THE ArchUnit test SHALL produce PlantUML component dependency `.puml` files
4. THE ArchUnit test SHALL include a test gap detection rule that identifies JAX-RS `@Path` endpoints with no corresponding test class
5. THE ArchUnit test gap detection rule SHALL produce a test gap report at `ReverseEngineering/output/archunit/test-gap-report.md` in markdown table format
6. WHEN the ArchUnit test completes, THE Pipeline SHALL render the `.puml` output to SVG in `ReverseEngineering/output/archunit/`

### Requirement 14: Spoon Classpath Assembly

**User Story:** As a pipeline operator, I want an automated classpath assembly step that collects compiled module JARs for Spoon's type resolution, so that cross-module method calls are resolved accurately in sequence diagrams.

#### Acceptance Criteria

1. WHEN Phase 0 compilation completes, THE Pipeline SHALL collect all compiled module JARs (excluding test and sources JARs) into `ReverseEngineering/tools/spoon-classpath/`. For modules that produce WAR or EAR artifacts instead of JARs, THE Pipeline SHALL include the module's `target/classes/` directory on the classpath.
2. THE Pipeline SHALL verify that the classpath contains JARs for the key IPCE modules (api, common, realtime, delayed)
3. WHEN Spoon extractors are invoked, THE Pipeline SHALL pass the assembled classpath via the `-cp` flag alongside the Spoon JAR
4. IF full compilation failed (Phase 0-Alt), THEN THE Pipeline SHALL assemble a partial classpath from successfully compiled modules and available framework JARs from the local Maven repository

### Requirement 15: Diagram Rendering Pipeline

**User Story:** As a pipeline operator, I want all generated diagram source files to be rendered to SVG and key high-level diagrams exported to draw.io format, so that the diagrams are viewable without specialized tools and editable by architects and managers.

#### Acceptance Criteria

1. WHEN PlantUML `.puml` files exist in `ReverseEngineering/output/plantuml/`, THE Pipeline SHALL render them to SVG using `plantuml -tsvg` and place the output in `ReverseEngineering/output/rendered/`
2. WHEN Mermaid `.mmd` files exist in `ReverseEngineering/output/mermaid/`, THE Pipeline SHALL render them to SVG using `mmdc` and place the output in `ReverseEngineering/output/rendered/`
3. WHEN BPMN `.bpmn` files exist, THE Pipeline SHALL validate them using `bpmnlint` (with `.bpmnlintrc` config at `ReverseEngineering/.bpmnlintrc`) in addition to `xmllint`. IF a BPMN file fails validation, THEN THE Pipeline SHALL report the error and skip rendering that file without aborting.
4. WHEN DMN `.dmn` files exist, THE Pipeline SHALL validate them as well-formed XML using `xmllint`. IF a DMN file fails validation, THEN THE Pipeline SHALL report the error and skip rendering that file without aborting.
5. IF a PlantUML file fails syntax validation (`plantuml -checkonly`), THEN THE Pipeline SHALL report the error and skip rendering that file without aborting
6. IF a Mermaid file fails syntax validation (`mmdc --parseOnly`), THEN THE Pipeline SHALL report the error and skip rendering that file
7. THE Pipeline SHALL produce draw.io XML exports for the 5 key high-level diagrams: C4 System Context, C4 Container, Kafka topology, EAR deployment topology, module dependency graph
8. THE Pipeline SHALL produce draw.io XML exports for the primary sequence diagram and BPMN flow used in each of the 3 onboarding scenario walkthroughs
9. THE Pipeline SHALL render the 5 key high-level diagrams at 1920×1080 resolution (slide-ready) in `ReverseEngineering/output/rendered/slides/`


### Requirement 16: Collated Architecture Document Assembly

**User Story:** As a pipeline operator, I want all generated diagrams and analysis results assembled into a structured, self-contained collated architecture document organized from high-level overview to low-level behavioral specifics, so that a learning and training team with no prior codebase context can use it as the sole reference for understanding the IPCE system.

#### Document Structure — Three-Tier Abstraction

| Tier | Sections | What It Answers |
|---|---|---|
| **Tier 1 — High Level** | 00-overview, 01-technical-architecture | "What is IPCE? What systems does it talk to?" |
| **Tier 2 — Mid Level** | 02-functional-architecture, 05-data-flow, 07-cross-cutting-concerns | "How are the 14 modules organized? What data flows where?" |
| **Tier 3 — Low Level** | 03-sequence-diagrams, 04-business-flows, 06-decision-tables | "What happens step-by-step when a pacs.008 arrives?" |

#### Training Team Reading Guide

| Document Section | Training Artifact Type | Suggested Training Use |
|---|---|---|
| 00-overview (System Context + Bounded Context Map) | Orientation module | Day-1 onboarding: "What is IPCE and where does it fit?" |
| 01-technical-architecture (C4 views) | Architecture walkthrough | Architecture deep-dive session |
| 02-functional-architecture (Module dependencies) | Module map exercise | Hands-on: "Given this module, what depends on it?" |
| 03-sequence-diagrams (per bounded context) | Code walkthrough companion | Pair-programming sessions: follow diagram while stepping through code |
| 04-business-flows (BPMN per message type) | Business process training | BA onboarding: "How does a payment flow through the system?" |
| 05-data-flow (CRUD matrix + DFD) | Data architecture reference | Database and persistence training |
| 06-decision-tables (DMN per rule class) | Business rules reference | Compliance and routing logic training |
| 07-cross-cutting-concerns (Kafka, deployment) | Infrastructure orientation | DevOps onboarding |
| Appendix A–C | Reference library | Self-study: browse all diagrams by bounded context |
| Appendix D | Editable diagram library | Presentation preparation: download, edit, annotate |
| Appendix E | Test planning reference | QA onboarding: test gap identification, test creation prioritization |

#### Acceptance Criteria

1. THE Pipeline SHALL produce a collated document at `ReverseEngineering/output/collated/` with main sections `00-overview.md` through `07-cross-cutting-concerns.md`, appendices `appendix-a` through `appendix-e`, and an `assets/` subdirectory
2. THE Collated_Document SHALL copy all rendered SVGs and draw.io XML files into `assets/`
3. THE `00-overview.md` SHALL contain:
   - A Training Team Reading Guide (the table above) as the first content after the title
   - A Training Module Mapping table mapping each of the 6 training modules to their content source recipes and target audience
   - A Business Glossary with `<!-- GLOSSARY-START -->` / `<!-- GLOSSARY-END -->` markers for programmatic extraction
   - A Bounded Context Map showing all 9 bounded contexts with priority, ISO 20022 message types, key modules, and primary entrypoints
   - A Stakeholder-to-Artifact Mapping table
   - A Diagram Consumer Guide explaining how to read each diagram type
   - A Jakarta EE → Spring Mapping table (for developers from a Spring background)
   - An executive summary of the system
   - A Module-to-Section Cross-Reference table mapping each of the 14 Maven modules to specific collated document sections and diagrams
   - A Pipeline Review Gate Log table recording each mandatory review gate (G1–G6) with date, reviewer, and verdict
4. THE Pipeline SHALL extract the Business Glossary (between `<!-- GLOSSARY-START -->` and `<!-- GLOSSARY-END -->` markers) into a standalone `glossary.md` at `ReverseEngineering/output/collated/` for independent distribution to training teams.
5. THE `01-technical-architecture.md` SHALL embed C4 System Context, Container, and Component SVGs with narrative reading guides and linked draw.io editables
6. THE `02-functional-architecture.md` SHALL embed module dependency diagrams and package coupling analysis with narrative explaining the 14-module structure
7. THE `03-sequence-diagrams.md` SHALL embed sequence diagram SVGs organized by bounded context (P1 first), each accompanied by: title identifying bounded context and ISO 20022 message type, reading guide explaining the call chain, key findings, and known limitations (depth limits, unresolved calls)
8. THE `04-business-flows.md` SHALL embed BPMN flow SVGs organized by ISO 20022 message type per direction, each accompanied by: narrative explaining the business process, mapping of BPMN service tasks to actual `class.method()` names, and links to corresponding sequence diagrams
9. THE `05-data-flow.md` SHALL embed DFD SVGs, CRUD matrix as markdown table with Redis data flows shown separately, and test coverage gap overlay identifying untested CRUD operations
10. THE `06-decision-tables.md` SHALL embed DMN renderings with markdown fallback tables using business-meaningful column headers, and narrative explaining what business decision each table encodes
11. THE `07-cross-cutting-concerns.md` SHALL embed Kafka topology (with draw.io editable), EAR deployment topology (with draw.io editable), module dependency graph (with draw.io editable), and cross-cutting patterns found via Cypher queries
12. EACH section SHALL follow the narrative template: Context → Diagram → Reading Guide → Key Findings → Known Limitations → Cross-References → Review Status. Reading guides in Tier 1 sections (00-overview, 01-technical-architecture) SHALL use business-accessible language suitable for non-technical stakeholders; Tier 3 sections (03-sequence-diagrams, 04-business-flows, 06-decision-tables) MAY use technical language appropriate for developers and analysts.
13. THE Collated_Document SHALL include cross-reference traceability linking each diagram to its source recipe, test scenario, bounded context, pipeline phase, and reviewer
14. THE Collated_Document SHALL include five appendices:
    - **Appendix A — Sequence Diagrams**: Every sequence diagram SVG organized by bounded context, with table of contents
    - **Appendix B — BPMN Business Flows**: Every BPMN flow SVG with links to source `.bpmn` files. Where `--emit-json` intermediate JSON exists (Req 9 AC-9), link it as an optional training resource for quiz generation and interactive walkthroughs.
    - **Appendix C — DMN Decision Tables**: Every DMN rendering plus markdown fallback, with links to source `.dmn` files
    - **Appendix D — draw.io Editable Diagrams**: Index of all draw.io XML files with thumbnail SVG previews and instructions
    - **Appendix E — Testing Companion**: Consolidated reference for QA engineers containing:
      - E.1 — Test Hint Index (all `*-test-hints.md` files inlined, organized by bounded context)
      - E.1a — BPMN Test Hint Index (all `*-bpmn-test-hints.md` files inlined)
      - E.1b — DMN Test Case Index (all `*-dmn-test-cases.md` files inlined)
      - E.2 — Test Gap Heat Map (by ISO 20022 message type, by CSM connector, by batch job)
      - E.3 — CRUD Test Coverage Overlay (CRUD matrix with test coverage column)
      - E.4 — Pact Contract Test Scaffolds (for ABAM, MKTP, SFLM, CSM integrations)
      - E.5 — PIT Mutation Testing Baseline (per-module mutation scores)
      - E.6 — Diagram-to-Test Traceability Matrix (every diagram → test collection mapping)
      - E.7 — Recommended Test Creation Priority (ordered by business risk)
15. WHEN all sections and appendices are populated, THE Pipeline SHALL verify completeness: every bounded context (P1–P4) represented, every diagram type represented, every main section references at least one asset, every appendix contains at least one artifact, Appendix E contains at least one test hint file and the traceability matrix. IF any completeness check fails, THE Pipeline SHALL insert a `<!-- COMPLETENESS WARNING: {missing item} -->` banner at the top of the affected section and list all warnings in the `pipeline-run-summary.md`.
16. THE Collated_Document SHALL be entirely self-contained — readable without access to the IPCE codebase or `ReverseEngineering/docs/`
17. THE Pipeline SHALL generate a PDF export at `ReverseEngineering/output/collated/ipce-architecture.pdf` with all SVGs embedded inline
18. THE Collated_Document SHALL include three guided onboarding scenario walkthroughs:
    - Scenario 1: Follow a pacs.008 outbound payment (sequence → BPMN → Kafka topology → CRUD matrix)
    - Scenario 2: Follow a pacs.008 inbound payment (sequence → BPMN → Kafka topology → test scenarios)
    - Scenario 3: Understand CSM routing (DMN decision table → C4 Container view → deployment topology)
    These walkthroughs SHALL reference diagrams within the collated document itself using section cross-references. Each scenario SHALL include explicit learning objectives (e.g., "After completing this scenario, you will be able to trace a pacs.008 payment from IPE initiation to CSM delivery") so that training teams can build assessments.

### Requirement 17: CI/CD Pipeline Integration

**User Story:** As a pipeline operator, I want a GitLab CI pipeline definition that automates the full extraction-transform-render workflow, so that diagrams are regenerated automatically on every merge to main.

#### Acceptance Criteria

1. THE Pipeline SHALL provide a GitLab CI YAML configuration with stages: `compile`, `architecture-scan`, `macro-analysis`, `micro-analysis`, `render`, and `collate`
2. THE CI pipeline SHALL combine jQAssistant scan and macro-analysis in a single job with a health-check loop (max 60 seconds) for Neo4j readiness including bolt protocol verification
3. THE CI pipeline SHALL run each Spoon extractor in a separate JVM process with `-Xmx8g` heap and explicit JAR paths (no wildcard classpath expansion)
4. THE CI pipeline SHALL validate all artifacts before rendering with configurable retry threshold (`MAX_RETRIES`): PlantUML syntax, Mermaid syntax, Structurizr DSL, BPMN 2.0 schema (bpmnlint), DMN XML well-formedness
5. THE CI pipeline SHALL include a regression check job comparing module dependencies, Structurizr DSL, and Kafka topology CSV against saved baselines in `ReverseEngineering/output/baselines/` using `diff` with freshness indicators (timestamps, commit hashes) excluded via `grep -v` filter. A non-empty diff SHALL fail the job.
6. WHEN the CI pipeline completes, THE Pipeline SHALL publish rendered SVG artifacts and the collated document as CI artifacts
7. IF any artifact fails validation after retries, THEN THE CI pipeline SHALL fail the render stage and prevent publication
8. THE CI pipeline SHALL require a minimum 16GB RAM runner (memory budget: ~4GB jQAssistant/Neo4j, 8GB per Spoon extractor, ~2GB Maven, ~2GB OS overhead). IF a 16GB runner is unavailable, THE CI pipeline SHALL support a `LIGHTWEIGHT_MODE` variable that skips Spoon extraction (the most memory-intensive step) and runs only macro-analysis phases.
9. THE CI pipeline SHALL support a `GATES_APPROVED` variable (or `gates-approved.json` file committed to the repo) that records previously approved review gates (G1–G6). In CI mode, the pipeline SHALL skip gate pauses for gates already approved and SHALL fail if a gate has not been previously approved locally via `run-pipeline.sh`.

### Requirement 18: Infrastructure Reference Extraction

**User Story:** As a pipeline operator, I want to extract infrastructure configuration from Open Liberty `server.xml` files, so that datasource names, JMS queues, Kafka bootstrap servers, and enabled features are documented alongside the code-level analysis.

#### Acceptance Criteria

1. THE Pipeline SHALL scan all `server.xml` files within the IPCE codebase (`workspace/`) and any Open Liberty configuration directories referenced by the build, extracting datasource IDs, JNDI names, JMS queue configurations, and Kafka bootstrap server references
2. THE Pipeline SHALL produce an `infrastructure-reference.md` at `ReverseEngineering/src/scripts/queries/infrastructure-reference.md`
3. THE infrastructure reference SHALL include tables for Datasources, JMS/MQ Queues, Kafka Bootstrap Servers, and Enabled Jakarta EE Features
4. THE infrastructure reference SHALL be cross-referenced with the C4 Container view to validate code-level dependencies match actual infrastructure wiring — discrepancies flagged explicitly

### Requirement 19: Freshness Indicators and Diagram Metadata

**User Story:** As a diagram consumer, I want every generated diagram to include a visible timestamp and source commit hash, so that I can immediately assess whether the diagram is current.

#### Acceptance Criteria

1. THE Pipeline SHALL embed a Freshness_Indicator (timestamp `YYYY-MM-DD HH:MM` + Git commit short hash) in every PlantUML file as `center footer`
2. THE Pipeline SHALL embed a Freshness_Indicator in every Mermaid file as a comment line
3. THE Pipeline SHALL embed a Freshness_Indicator in the Structurizr DSL workspace description
4. THE Pipeline SHALL embed a Freshness_Indicator as a BPMN/DMN documentation element
5. WHEN the CI pipeline runs, THE Pipeline SHALL use `$CI_COMMIT_SHORT_SHA` (or `git rev-parse --short HEAD` locally)
6. EVERY `*-test-hints.md` file SHALL include a freshness indicator as the first line

### Requirement 20: Bounded Context Priority Execution

**User Story:** As a pipeline operator, I want the pipeline to execute extraction in bounded context priority order (P1 → P2 → P3 → P4), so that the highest business value flows are documented first.

#### Acceptance Criteria

1. THE Entrypoint_Config files SHALL organize targets by priority: P1 (pacs.008 outbound/inbound), P2 (pacs.002, camt.056/camt.029), P3 (pacs.004, CSM Connectivity), P4 (pacs.028, Reconciliation, Back-Office)
2. THE Pipeline SHALL support running extraction for a single bounded context without requiring all contexts
3. THE Pipeline SHALL include the bounded context name and ISO 20022 message type in every diagram title

### Requirement 21: Degraded Mode and Fallback Paths

**User Story:** As a pipeline operator, I want the pipeline to support degraded execution modes when compilation fails or plugins are incompatible, so that partial extraction is still possible.

#### Acceptance Criteria

1. IF compilation fails, THEN THE Pipeline SHALL support source-only extraction using Spoon `--no-classpath` and JavaParser
2. IF jQAssistant CDI/EJB plugins fail to load, THEN THE Pipeline SHALL fall back to raw annotation queries
3. IF Spoon type resolution fails, THEN THE Pipeline SHALL process one module at a time and annotate unresolved calls with `[unresolved]`
4. WHEN operating in degraded mode, THE Pipeline SHALL document reduced capabilities in the collated document overview

### Requirement 22: Local Pipeline Orchestration Script

**User Story:** As a pipeline operator, I want a single orchestration script that chains all pipeline phases with prerequisite checks and review gate pauses.

#### Acceptance Criteria

1. THE Pipeline SHALL provide a `run-pipeline.sh` script at `ReverseEngineering/` orchestrating Phases 0–6
2. BEFORE each phase, THE script SHALL verify prerequisites
3. WHEN a mandatory Review_Gate is reached (G1–G6), THE script SHALL pause and prompt for approval. THE script SHALL accept three responses: `approve` (proceed to next phase), `approve-with-corrections` (re-run current phase after operator makes corrections), or `reject` (log rejection reason and exit with non-zero code). THE authorized reviewer for each gate follows doc 07: G1 — Technical Architect, G2 — Solution Architect + Tech Lead, G3 — Technical Architect, G4 — Solution Architect, G5 — Business Analyst + Lead Developer, G6 — Full team.
4. THE script SHALL accept `--phase` values corresponding to pipeline phases (0, 1, 2, 2.5, 3, 3.5, 4, 5, 6) and `--bounded-context` values matching entries in the entrypoint config files. IF an invalid value is provided, THE script SHALL exit with a usage message listing valid options.
5. IF any phase fails, THE script SHALL log the error, suggest corrective actions, and exit
6. THE script SHALL log phase start/end times and exit codes to `ReverseEngineering/output/pipeline-run.log`
7. WHEN the pipeline completes (or is aborted), THE script SHALL produce a `pipeline-run-summary.md` at `ReverseEngineering/output/` consolidating: phases executed, artifacts produced (count by type), errors encountered, review gates reached and their status, and total elapsed time
8. THE script SHALL report elapsed time per phase and total elapsed time. THE full pipeline execution (Phases 0–6) SHOULD complete within 2 hours on the reference hardware (macOS ARM, 16GB RAM). Individual Spoon extractions SHOULD complete within 15 minutes per bounded context.
9. THE Pipeline SHALL be idempotent — re-running any phase SHALL overwrite previous outputs for that phase without requiring manual cleanup. THE script SHALL clear the relevant output subdirectory before each phase execution.
10. THE script SHALL append a timestamped entry to `ReverseEngineering/output/pipeline-run-history.log` (cumulative, never overwritten) recording: run date, phases executed, bounded contexts processed, and final status. The per-run `pipeline-run.log` MAY be overwritten on each execution.
11. THE `pipeline-run-summary.md` SHALL include an "Artifacts Changed" section listing artifacts that were added, modified, or deleted compared to the previous run (based on file hash comparison against `output/baselines/`), so that training teams can identify which materials need updating.

### Requirement 23: Stakeholder Acceptance Validation

**User Story:** As a pipeline operator, I want to ensure every pipeline output serves its intended human audience and can be found, understood, and used without tribal knowledge.

#### User Story 1 — Solution Architect

As a Solution Architect, I want C4 views with editable draw.io exports and narrative reading guides, so that I can validate module boundaries and present architecture to stakeholders.

**Acceptance Criteria (SA)**
1. THE `01-technical-architecture.md` SHALL contain a C4 System Context SVG showing IPCE and all 7 external systems with narrative reading guide
2. THE `01-technical-architecture.md` SHALL contain a C4 Container SVG showing all deployable modules, databases, message brokers, and cache with technology labels
3. EACH C4 diagram SHALL have a corresponding draw.io editable linked alongside it
4. THE `02-functional-architecture.md` SHALL contain a module dependency diagram showing all 14 Maven modules with inter-module dependency arrows

#### User Story 2 — Business Analyst

As a Business Analyst, I want BPMN flows organized by ISO 20022 message type with plain-language narrative, so that I can verify extracted flows match actual business processes.

**Acceptance Criteria (BA)**
1. THE `04-business-flows.md` SHALL contain at least one BPMN flow SVG for each P1 and P2 ISO 20022 message type with plain-language narrative
2. EACH BPMN flow SHALL include a traceability table mapping every Service Task to the actual `class.method()` name
3. THE `06-decision-tables.md` SHALL contain DMN tables with business-meaningful column headers (not raw code variable names)
4. EACH DMN table SHALL include narrative explaining the business decision it encodes

#### User Story 3 — Developer (New Team Member)

As a new developer, I want sequence diagrams for my assigned bounded context with reading guides and cross-references, so that I can trace payment flows without asking a senior developer.

**Acceptance Criteria (DEV)**
1. THE `03-sequence-diagrams.md` SHALL contain at least one sequence diagram for each P1 bounded context with participant names matching actual class names
2. EACH sequence diagram SHALL be accompanied by a reading guide explaining the entrypoint, architectural layers, persistence points, and external system calls
3. THE `00-overview.md` SHALL contain the Jakarta EE → Spring Mapping table
4. THE Collated_Document SHALL include the three onboarding scenario walkthroughs with all references pointing within the document
5. THE CRUD matrix in `05-data-flow.md` SHALL show service-entity relationships with Redis data flows shown separately

#### User Story 4 — Learning & Training Team

As a Training team member, I want reusable formats (draw.io, SVG, BPMN/DMN XML) at multiple abstraction levels, so that I can produce training material by adapting pipeline output.

**Acceptance Criteria (TRAIN)**
1. THE `00-overview.md` SHALL begin with a Training Team Reading Guide mapping every section to training artifact types
2. THE Collated_Document SHALL provide draw.io editables for at least the 5 key high-level diagrams, indexed in Appendix D with thumbnails
3. ALL BPMN files SHALL be downloadable `.bpmn` XML (linked from Appendix B), all DMN files as `.dmn` XML (linked from Appendix C)
4. THE three-tier structure SHALL be clearly labeled in document navigation
5. THE onboarding walkthroughs SHALL be structured as extractable guided modules with learning objectives

#### User Story 5 — QA / Test Engineer

As a QA engineer, I want test gap heat maps and test hint files, so that I can identify untested flows and prioritize new test creation.

**Acceptance Criteria (QA)**
1. THE `05-data-flow.md` SHALL include a test coverage gap overlay on the CRUD matrix. Full test artifacts also consolidated in Appendix E.
2. EACH sequence diagram SHALL have a companion `*-test-hints.md` file. These are consolidated in Appendix E.
3. THE `03-sequence-diagrams.md` SHALL cross-reference each diagram with its test scenario from the Diagram-to-Test Traceability Matrix. Full matrix in Appendix E (E.6).

#### User Story 6 — DevOps / Operations Engineer

As a DevOps engineer, I want Kafka topology, EAR deployment topology, and infrastructure reference showing actual runtime wiring.

**Acceptance Criteria (OPS)**
1. THE `07-cross-cutting-concerns.md` SHALL contain a Kafka topology diagram with topics grouped by function, priority levels, and transport protocol labels on CSM edges
2. THE `07-cross-cutting-concerns.md` SHALL contain an EAR deployment topology showing EAR-to-server mapping and infrastructure connections
3. THE `infrastructure-reference.md` SHALL be cross-referenced from `07-cross-cutting-concerns.md` with validation notes on code-vs-infrastructure discrepancies

#### User Story 7 — Compliance / Regulatory Analyst

As a Compliance Analyst, I want data flow diagrams with trust boundaries and a CRUD matrix showing payment data access, so that I can demonstrate regulatory traceability.

**Acceptance Criteria (COMP)**
1. THE `05-data-flow.md` SHALL include DFDs with trust boundary annotations distinguishing internal processing from external system interactions
2. THE CRUD matrix SHALL identify PII-bearing entities and which services have write access
3. THE DMN tables in `06-decision-tables.md` SHALL be traceable to source classes via `className` from config
4. THE Collated_Document SHALL cross-reference data flow diagrams with the Functional Knowledge Protection Checklist (defined in `ReverseEngineering/docs/06-recommended-stack-and-references.md` — the pipeline cross-references it but does not generate it; it is a pre-existing upstream document)

#### Stakeholder Sign-Off Gate
After collated document assembly, a stakeholder acceptance review SHALL be conducted with at least one representative from each stakeholder group. Each representative SHALL confirm artifacts are present, understandable, and sufficient. Sign-off status recorded in `00-overview.md` as a Stakeholder Acceptance Table (role, reviewer, date, verdict). This is a manual process step — the pipeline produces the empty table template; humans fill it in during the review.

### Requirement 24: Postman Collection Validation (Pre-Pipeline)

> **Note**: This is a pre-pipeline hygiene check, not a core extraction requirement. It can be deferred if test traceability is not immediately needed. It operates on the `Testing/` directory rather than the `ReverseEngineering/` pipeline.

**User Story:** As a pipeline operator, I want to validate existing Postman collections before the pipeline runs, so that test traceability references are accurate.

#### Acceptance Criteria

1. THE Pipeline SHALL validate all REST API collections in `Testing/RestApiCollection/` parse as valid JSON
2. THE Pipeline SHALL validate SOAP collection files in `Testing/Soap Collection/` for XML well-formedness
3. THE Pipeline SHALL scan for hardcoded credentials (passwords, tokens, API keys) in all test collections and produce a `credential-scan-report.md` at `ReverseEngineering/output/` listing each finding with file path, line number, and the flagged pattern — lines NOT using `{{variable}}` syntax are flagged. This report SHALL be referenced from the pipeline run summary.
4. THE Pipeline SHALL check that URLs in test collections use environment variables (`{{baseUrl}}` or similar) rather than hardcoded hosts

### Requirement 25: GraphRAG AI-Assisted Analysis (Recommended)

**User Story:** As a pipeline operator, I want to use AI-assisted analysis over the jQAssistant Neo4j graph to accelerate understanding of complex business logic and refine entrypoint selection.

#### Acceptance Criteria

1. THE Pipeline SHOULD support a Phase 3.5 step using jQAssistant GraphRAG for semantic summaries over the Neo4j graph
2. WHEN GraphRAG is available, THE Pipeline SHOULD use it to refine the Phase 5 entrypoint list by generating bounded context insights and identifying correct entrypoints
3. THE Pipeline SHALL always validate GraphRAG output against manual Cypher query results — LLM-generated summaries can hallucinate
4. THE Pipeline SHALL prefer local Ollama over cloud LLM APIs (OpenAI, DeepSeek) — GraphRAG sends the structural map of the payment system to the LLM; check company data policy before using cloud APIs. THE script SHALL require an explicit `--allow-cloud-llm` flag to enable cloud API usage; without this flag, only local Ollama SHALL be attempted.
5. IF GraphRAG is unavailable, THE Pipeline SHALL fall back to manual analysis using Phase 3 Cypher query results without blocking pipeline execution
