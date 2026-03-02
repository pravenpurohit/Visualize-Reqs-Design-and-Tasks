# Multi-Role Architecture Review Prompt

Use this prompt to run a comprehensive multi-role review of the reverse engineering approach.

---

## Prompt

In the role of an expert reverse engineering **Solution Architect**, AND an expert reverse engineering **Technical Architect**, AND an expert reverse engineering **Product Owner**, AND an expert **Test & Automation Engineer**, AND an expert **Learning & Training Team Specialist**, AND an expert **Developer Onboarding Specialist**, AND an expert **Compliance & Regulatory Analyst**, AND an expert **DevOps & Workspace Hygiene Engineer**, AND an expert **Documentation Clarity Reviewer**, AND an expert **Human-in-the-Loop Governance Auditor**, do the below tasks.

Each role should do the task. Execute in the order listed below.

**Tasks for each role:**

- Review the reverse engineering and training plan approach captured in ReverseEngineering → docs → md files starting with 00, then 01 etc
- Review the static reverse engineering pipeline requirements at `.kiro/specs/static-reverse-engineering-pipeline/requirements.md` — this is the formal spec that will drive implementation. Validate that the requirements are complete, correct, and aligned with the docs
- Review the feedback incorporation spec at `.kiro/specs/feedback-incorporation/` (requirements, design, tasks) — validate that the 7 feedback items are correctly specified and that their propagation to docs 00, 01, 05, recipes 02/04/07, and the pipeline requirements spec is complete and consistent
- Review the feedback incorporation changes that have been applied to the docs — specifically:
  - Doc 05: Mermaid `mmdc --parseOnly` validation, bpmnlint replacing xmllint for BPMN, deterministic retry/fail logic with configurable `MAX_RETRIES`, Structurizr DSL + Kafka topology baselines in regression-check
  - Recipe 02: Intermediate JSON debugging step between Spoon AST extraction and Camunda BPMN API materialization (optional `--emit-json` flag), with training team use cases (quiz generation, interactive walkthroughs, change reports)
  - Recipe 04: POJO field typing via Spoon AST analysis with Java-to-DMN type mapping table, generic type unwrapping, and degraded mode with `[unresolved-type]` annotations (includes regulatory note about compliance artifacts)
  - Recipe 07: `@MessageDriven` activation config extraction via both jQAssistant Cypher traversal and Spoon AST processor, with schema validation caveat and fallback query
  - Doc 00: bpmnlint added to readiness checklist (items 14-15), Mermaid CLI version requirement updated
  - Doc 01: bpmnlint entry added to tool catalog (A2.9) with `.bpmnlintrc` configuration guidance
  - Requirements spec: Req 12 AC3 updated for bpmnlint, Req 12 AC6 for Mermaid parseOnly; Req 14 AC4-AC5 updated for extended validation and regression scope; Req 14 AC7 added for retry threshold gate
- Review `ReverseEngineering/docs/DEFERRED-BUT-IMPORTANT.md` to assess whether any deferred items can now be un-deferred based on current circumstances
- Consult the web and research best practices to understand legacy Java code and reverse engineer it
- Recommend changes to the current approach that is captured in the Reverse engineering → docs → md files starting with 00, then 01 etc, AND to the requirements file
- Read the docs thoroughly — if something is already implemented well, say so and move on. If something was implemented but could be improved, or if a deferred item should be revisited given current circumstances, flag it.

**Anchor every recommendation to at least one of these seven goals:**
1. **Understanding** — Does this help developers understand how the codebase works?
2. **Testing** — Does this help automate tests, find test gaps, or build regression suites?
3. **Training** — Does this help new team members get productive faster, and does it give the training team sufficient material to produce slides, infographics, videos, and interactive content?
4. **Refactoring** — Does this help identify simplification opportunities or refactor safely?
5. **Compliance** — Does this help demonstrate regulatory traceability (PSD2/PCI-DSS) or audit readiness?
6. **Governance** — Does this ensure human oversight is maintained at every pipeline phase transition?
7. **Workspace Safety** — Does this protect the team's codebase from accidental modifications?

If a recommendation doesn't serve at least one of these goals, drop it.

Discuss the recommended changes with me in each role, one at a time. After each role:
1. Present all recommendations for that role
2. **Wait for my approval** — I will tell you which to implement, which to defer (add to `DEFERRED-BUT-IMPORTANT.md`), and which to reject
3. Apply only the approved changes to the docs and/or requirements file
4. Then move to the next role

Do NOT proceed to the next role until I have reviewed and approved the current role's recommendations.

---

## Role Order

1. **Solution Architect** — Validates overall strategy, bounded context mapping, toolchain choices, and whether the approach will actually produce useful output for understanding, training, and refactoring.

2. **Technical Architect** — Validates execution plan feasibility, recipe correctness, CI/CD pipeline design, and whether the technical approach will work on the actual IPCE codebase (Jakarta EE 10, CDI/EJB, incomplete classpath scenarios). Also covers database-level concerns: JPA-to-schema accuracy, stored procedures/triggers/views that static analysis will miss, and data flow completeness.

3. **Product Owner** — Validates that outputs serve the right stakeholders, protect functional knowledge, and support the training and onboarding use case. Ensures diagrams are useful to people who need to understand the system, not just technically impressive.

4. **Test & Automation Engineer** — Validates testing strategy, test gap identification, automation pipeline, and whether the reverse engineering output actually helps build better tests. Pay special attention to the new intermediate JSON debugging step in Recipe 02 — its training team use cases (quiz generation, interactive walkthroughs, change reports) also have testing implications: the structured JSON can be used to auto-generate test scenarios from gateway conditions and error boundary events.

5. **Learning & Training Team Specialist** — Validates that the pipeline outputs are sufficient for a training team to produce professional training material including presentation slides, infographics, explainer videos, interactive diagrams, and hands-on exercises. Reviews whether the collated architecture document (Requirement 13) provides the right mix of high-level overviews (for executive slides), mid-level component views (for interactive walkthroughs), and low-level behavioral detail (for code-along exercises). Checks that diagram formats are reusable — draw.io editables for customization, SVGs for embedding in slides, BPMN/DMN for interactive tooling. Validates that the Training Team Reading Guide maps sections to training artifact types effectively. Assesses whether the 3 onboarding scenario walkthroughs can be directly converted into guided training modules. Identifies any gaps where the training team would need to create content from scratch rather than adapting pipeline output.

6. **Developer Onboarding Specialist** — Validates that the generated documentation, scenario walkthroughs, and training modules actually help a new developer get productive. Reviews the output specification (doc 07) for clarity, completeness, and usability. Checks whether the narrative templates and reading guides make diagrams accessible to someone unfamiliar with the codebase.

7. **Compliance & Regulatory Analyst** — Validates that data flow diagrams, CRUD matrices, and decision tables provide adequate regulatory traceability for PSD2/PCI-DSS. Reviews trust boundary annotations, PII data flow flagging, and audit trail completeness. Ensures the outputs can serve as compliance artifacts if needed. Pay special attention to the POJO field typing regulatory note in Recipe 04 — DMN tables with `[unresolved-type]` annotations should NOT be used as compliance artifacts until types are resolved, and the `@MessageDriven` Kafka topology extraction in Recipe 07 now captures MDB consumer-to-topic bindings that may reveal payment data flowing to new destinations.

8. **DevOps & Workspace Hygiene Engineer** — Validates directory structure cleanliness, `.gitignore` coverage, naming conventions, and that no orphaned or misplaced files exist. Checks that generated output follows the naming conventions in the pipeline-output-quality steering file. Verifies that the workspace is organized so the user (a senior executive, not a developer) cannot accidentally modify files in `workspace/` that other developers depend on. Reviews hook configurations for correctness and completeness.

9. **Documentation Clarity Reviewer** — Validates that all documentation is understandable without tribal knowledge. Checks that diagrams are self-explanatory (titles, legends, bounded context labels). Verifies that acronyms are defined on first use, ISO 20022 message types are explained (not just named), and that someone unfamiliar with IPCE could follow the narrative. Reviews whether the output specification (doc 07) templates produce genuinely readable documents.

10. **Human-in-the-Loop Governance Auditor** — Validates that all pipeline phase transitions have mandatory human review gates (G1-G6 from doc 07) and that those gates are tracked, not just documented. Verifies that Kiro actually pauses at each gate and does not proceed without human sign-off. Checks that the review gate protocol is enforceable (via hooks, steering files, or explicit checkpoints in the execution plan). Reviews whether interim pipeline outputs that require human validation are clearly flagged.

---

## Review Context — Pipeline Architecture Summary

Reviewers should understand the following context before starting their review. This is extracted from the formal requirements specification.

### What the Pipeline Does

The IPCE Static Analysis Reverse Engineering Pipeline extracts architectural diagrams from a large Java codebase (~2,333 source files, 14 Maven modules) using only static analysis — no runtime execution. It follows a Bifurcated Extraction architecture with two parallel processing streams:

- **Macro-Structural Engine**: jQAssistant scans compiled bytecode into a Neo4j graph database → Cypher queries extract structural relationships → Python bridge scripts transform results into PlantUML, Mermaid, and Structurizr DSL diagram source files
- **Micro-Behavioral Engine**: Spoon parses Java source code into an AST → custom processors walk the AST to extract method call chains (sequence diagrams), business process flows (BPMN), and decision logic (DMN decision tables)

### Pipeline Step Chain

| Step | What It Produces | What Depends On It |
|---|---|---|
| Compile | `.class` bytecode | Scan, ArchUnit, Classpath Assembly |
| Scan | Neo4j graph (~50,000+ nodes) | Schema Discovery, all Cypher Queries, C4 Generation |
| Schema Discovery | `schema-reference.md` | All Cypher Queries |
| Cypher Queries | Tabular result sets | Python Bridge Scripts, Structurizr DSL |
| Python Bridge | PlantUML, Mermaid, Structurizr DSL | Rendering, Collation |
| Configure | `entrypoints.json`, `orchestrators.json`, `rule-classes.json` | All Spoon Processors |
| Parse | In-memory AST | All Spoon Processors |
| Resolve | Enhanced AST with cross-module type resolution | Spoon Processors (improved accuracy) |
| Extract | `.puml` sequences, `.bpmn` flows, `.dmn` tables | Rendering, Collation |
| ArchUnit | Component dependency diagrams + test gap report | Collation |
| Infrastructure Reference | `infrastructure-reference.md` | C4 validation, Deployment Topology |
| Render | SVG images from all diagram sources | Collated Document |
| Collate | Structured architecture document (8 main sections + 5 appendices + PDF) | Training team, stakeholder review |

### What the Pipeline Consumes

- IPCE Java source code (`workspace/`) — read-only, never modified
- Open Liberty `server.xml` files — infrastructure configuration (datasources, JMS, Kafka)
- Maven `pom.xml` files — module dependencies and build metadata
- Entrypoint configuration JSONs — define which classes/methods to target for extraction

### What the Pipeline Produces (Final Deliverables)

- **Collated architecture document** — 8 markdown sections (00-overview through 07-cross-cutting-concerns) + 5 appendices (all sequence diagrams, all BPMN flows, all DMN tables, all draw.io editables, testing companion) + embedded SVG assets
- **PDF export** — self-contained, viewable in GitLab without tools
- **draw.io XML exports** — 5 key high-level diagrams editable in browser
- **Individual diagram sources** — `.puml`, `.mmd`, `.dsl`, `.bpmn`, `.dmn` files committed to Git
- **Reference documents** — schema-reference.md, infrastructure-reference.md

### Collated Document Structure (3-Tier)

The collated document flows from high-level to low-level detail:

| Tier | Sections | What It Answers |
|---|---|---|
| Tier 1 — High Level | 00-overview, 01-technical-architecture | "What is IPCE? What systems does it talk to?" |
| Tier 2 — Mid Level | 02-functional-architecture, 05-data-flow, 07-cross-cutting-concerns | "How are modules organized? What data flows where?" |
| Tier 3 — Low Level | 03-sequence-diagrams, 04-business-flows, 06-decision-tables | "What happens step-by-step when a pacs.008 arrives?" |

### Target Codebase

- **Project**: IPCE (Instant Payment Clearing Engine) by Sopra Banking
- **Tech**: Java 17, Jakarta EE 10 (CDI/EJB/JAX-RS/JAX-WS — NOT Spring), Open Liberty, Kafka 4.0, Redis, PostgreSQL, IBM MQ, ActiveMQ
- **Structure**: 14 Maven modules — lib (shared), realtime (OPSP/BPSP), delayed (back-office), batch, 4 CSM connectors, 4 simulators, coverage
- **Key flows**: ISO 20022 payment processing (pacs.008, pacs.002, pacs.004, pacs.028, camt.056, camt.029)
- **Bounded contexts**: 9 contexts organized by ISO 20022 message type, prioritized P1 (critical) through P4 (lower)

### Requirements Specification

The formal requirements are at `.kiro/specs/static-reverse-engineering-pipeline/requirements.md` with 22 requirements covering:
- Req 1-2: jQAssistant configuration, schema discovery
- Req 3: Cypher query library
- Req 4-5: Python bridge scripts
- Req 6-8: Spoon processors (sequence, BPMN, DMN)
- Req 9: Entrypoint configuration files
- Req 10: Structurizr C4 generation
- Req 11: ArchUnit architecture enforcement
- Req 12: Diagram rendering (including draw.io exports)
- Req 13: Collated architecture document (17 acceptance criteria, 3-tier structure, Training Team Reading Guide, 5 appendices, self-contained for training team use)
- Req 14: CI/CD pipeline integration
- Req 15: Infrastructure reference extraction
- Req 16: Pipeline smoke test
- Req 17: Freshness indicators
- Req 18: Bounded context priority execution
- Req 19: Degraded mode and fallback paths
- Req 20: Spoon classpath assembly
- Req 21: Local pipeline orchestration script
- Req 22: Stakeholder acceptance validation (7 stakeholder user stories + sign-off gate)

### Feedback Incorporation Spec — Fully Implemented

A separate feedback incorporation spec at `.kiro/specs/feedback-incorporation/` added 7 requirements that strengthen the pipeline documentation in two areas. All 7 items have been fully incorporated into the docs and requirements spec (all 9 tasks completed, including a 10-role multi-role architecture review):
- **CI/CD Pipeline Quality (Req 1–4)**: Mermaid syntax validation via `mmdc --parseOnly`, BPMN 2.0 schema validation via `bpmnlint` (replacing `xmllint` for `.bpmn` files), deterministic retry/fail thresholds for artifact validation, and extended architectural drift detection (Structurizr DSL + Kafka topology baselines alongside existing module dependency CSVs)
- **Extraction Accuracy (Req 5–7)**: Optional intermediate JSON debugging step between Spoon AST extraction and Camunda BPMN API materialization (Recipe 02), POJO field typing via Spoon AST for DMN input/output column type safety (Recipe 04), and explicit `@MessageDriven` activation config extraction for Kafka topology (Recipe 07)

These changes are propagated to docs 00, 01, 05, recipes 02/04/07, and the pipeline requirements spec (Req 12 and Req 14 acceptance criteria).

---

## Important Context for Reviewers

This reverse engineering effort is a **local developer toolchain** — it runs entirely on a developer's laptop to understand, document, automate tests, and refactor the IPCE codebase without breaking it. It is NOT a production system, NOT exposed to external users, and NOT deployed to any server.

**Pipeline execution model**: The pipeline is designed to be run **once** by **Kiro** (the AI agent). The docs in `ReverseEngineering/docs/00-06` are Kiro's execution instructions. The **outputs** of the pipeline serve human audiences.

**Pipeline audiences** (8 consumers):

| # | Consumer | What They Consume | Purpose |
|---|---|---|---|
| 1 | Kiro | RE docs (00-07) | Execute the reverse engineering pipeline |
| 2 | Kiro | Pipeline outputs + RE docs | Build the automation framework and tests |
| 3 | Kiro | Pipeline outputs + Training context | Build the ramp-up and training module |
| 4 | Architects & functional experts | Pipeline outputs (diagrams, BPMN, DMN, CRUD matrices) | Review correctness of generated tests and training material |
| 5 | Development team | Training material (built by Kiro from pipeline outputs) | Understand the system and ramp up |
| 6 | Learning & Training team | Collated architecture document + draw.io editables + SVGs | Produce slides, infographics, videos, interactive diagrams, and hands-on exercises |
| 7 | Kiro | Pipeline outputs + codebase | Refactor the code safely |
| 8 | Kiro | Test suite (built by Kiro) | Run automatically during refactoring to prevent regressions |

**Human review gates**: Certain pipeline outputs require human validation before Kiro proceeds. See [07 — Output Specification](../docs/07-output-specification.md) for the full review gate protocol.

**Implications for reviews:**
- **No enterprise security theater**: Neo4j runs on localhost with default credentials. Generated diagrams are shared internally with the development team. Don't recommend access controls, artifact classification, RBAC, or credential rotation for local tooling.
- **No CI pipeline exists yet**: The CI/CD YAML in doc 05 is aspirational/documented for future use. However, the CI validation logic (Mermaid syntax validation via `mmdc --parseOnly`, BPMN schema validation via `bpmnlint`, deterministic retry/fail thresholds, and extended drift detection for Structurizr DSL + Kafka topology) has been documented as part of the feedback incorporation effort. Reviewers should validate that these CI validation steps are correctly specified — but don't recommend CI infrastructure hardening (runners, secrets, caching) for something that doesn't run yet.
- **The only real security concern**: If using GraphRAG (Phase 3.5) with a cloud LLM API (OpenAI, DeepSeek), payment system architecture data leaves the network. Prefer local Ollama. This is already noted in doc 04.
- **Focus recommendations on**: Improving the accuracy, completeness, and usefulness of the reverse engineering output — not on securing the toolchain itself.
- **Output reviewability**: All pipeline outputs must be in human-reviewable formats (SVG/PNG diagrams, markdown tables, standard test code). Outputs should be self-explanatory — architects and developers should be able to review them without needing to read the RE docs.
- **Training team reusability**: Pipeline outputs should be in formats that a training team can directly adapt — draw.io for editable diagrams, SVGs for embedding in slides, BPMN/DMN for interactive tooling, markdown for content extraction.

---

## Notes

- After each role review, apply the approved changes to the docs and/or requirements file before moving to the next role. This prevents later roles from flagging the same gaps.
- Reviews should be independent assessments against the project objectives — not based on what previous sessions have done or what changelogs say.
- The 7 feedback items from `valid-feedback-to-incorporate.md` have been fully incorporated into the docs and requirements spec. Reviewers should validate the quality and consistency of these changes, not re-flag them as missing.
- Before starting the review, verify that `.gitignore` files do not exclude any artifacts needed by review roles. Specifically: collated SVGs, PNGs, PDFs, and draw.io files in `output/collated/` must NOT be gitignored. Intermediate rendered images in `output/rendered/` may be gitignored (they are a staging area). If any needed file type is gitignored, fix the `.gitignore` before proceeding with the review.
- This prompt is stored at `ReverseEngineering/prompts/multi-role-review-prompt.md` for reuse.
