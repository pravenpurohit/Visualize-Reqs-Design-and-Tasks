# Bifurcated Extraction

## Purpose

This template describes the dual-engine approach to codebase analysis. Complex codebases require two complementary perspectives to produce comprehensive architecture documentation:

- **Macro-Structural Analysis** (graph-based): Captures module dependencies, call chains, entity relationships, and system-level topology. Answers "what connects to what?" and "how is the system organized?"
- **Micro-Behavioral Analysis** (AST-based): Captures method-level execution flows, business process logic, and decision rules. Answers "what happens when this method runs?" and "what are the branching rules?"

Neither engine alone covers both perspectives. The macro engine misses behavioral detail; the micro engine misses structural context. Together, they produce a complete picture.

## When to Use

- You are reverse-engineering or documenting a codebase with both structural complexity (many modules, services, entities) and behavioral complexity (business logic, orchestration flows, decision rules)
- You need architecture documentation that serves both high-level stakeholders (C4 diagrams, module maps) and developers (sequence diagrams, BPMN flows, DMN tables)
- The codebase is large enough that manual analysis would miss cross-module dependencies or buried business logic

## How to Apply

### 1. Macro-Structural Engine

**Tool Chain**: Static analysis scanner → Graph database → Query templates → Bridge scripts → Diagrams

**What It Produces**:
- Module dependency graphs
- Service call chain diagrams
- Entity-relationship diagrams
- System topology (C4 views)
- Messaging topology (if applicable)

**How to Run**:
1. Scan the target codebase into a graph database
2. Discover the graph schema (node labels, relationship types, annotation coverage)
3. Run parameterized query templates against the graph
4. Transform query results into diagram source files via bridge scripts
5. Validate and render diagrams

**Key Principle**: The macro engine works with compiled bytecode and metadata. It sees the forest, not the trees.

### 2. Micro-Behavioral Engine

**Tool Chain**: AST parser → Source code traversal → Diagram/model generation

**What It Produces**:
- Sequence diagrams (method invocation traces from entrypoints)
- Business process models (control flow of orchestrator services)
- Decision tables (routing/validation logic from rule classes)
- Test hint companion files (mock boundaries, input variations, error paths)

**How to Run**:
1. Assemble the classpath from compiled modules (for cross-module type resolution)
2. Parse source code into an AST
3. For each configured entrypoint/orchestrator/rule class, trace the relevant patterns
4. Generate diagram source files and companion test hints
5. Validate output format compliance

**Key Principle**: The micro engine works with source code AST. It sees the trees — every branch, every leaf.

### 3. How Outputs Complement Each Other

| Macro Output | Micro Output | Combined Insight |
|---|---|---|
| Module A calls Module B | Method `A.process()` invokes `B.validate()` then `B.persist()` | Full call chain with behavioral detail |
| Entity X has relationship to Entity Y | `XService.create()` sets `x.setY(y)` conditionally | Data flow with business rules |
| Service S is a messaging consumer | `S.onMessage()` branches on message type, calls 3 downstream services | Message processing flow with decision logic |
| 15 REST endpoints discovered | Each endpoint's full invocation sequence with layer transitions | API surface with implementation depth |

### 4. Execution Order

1. **Macro first**: Scan → graph → queries → structural diagrams. This gives you the map.
2. **Micro second**: AST → sequences → BPMN → DMN. This fills in the behavioral detail.
3. **Render and collate**: Combine both into a unified architecture document.

The macro engine's discovery output (entrypoints, bounded contexts) feeds into the micro engine's configuration. This is why macro runs first.

### 5. Degraded Mode

If one engine fails, the other can still produce partial results:

| Failure | Impact | Fallback |
|---|---|---|
| Compilation fails | No bytecode for macro scanner | Source-only AST analysis (micro), reduced macro via raw annotation queries |
| Graph database plugins fail | Reduced macro coverage | Raw annotation queries instead of plugin-specific queries |
| AST type resolution fails | Unresolved cross-module calls | Per-module processing with `[unresolved]` annotations |

Always document reduced capabilities in the output summary.

## Template

```markdown
## Bifurcated Extraction Plan for [INSERT OBJECTIVES]

### Macro-Structural Analysis
- **Target**: [INSERT PATH]
- **Scanner**: [tool and version]
- **Graph Database**: [tool and version]
- **Query Templates**: [list of parameterized queries]
- **Bridge Scripts**: [list of transformation scripts]
- **Expected Outputs**: [list of structural diagrams]

### Micro-Behavioral Analysis
- **Target**: [INSERT PATH]
- **AST Parser**: [tool and version]
- **Entrypoints**: [config file path]
- **Orchestrators**: [config file path]
- **Rule Classes**: [config file path]
- **Expected Outputs**: [list of behavioral diagrams and companion files]

### Integration
- **Collated Document**: [output path]
- **Rendering Pipeline**: [tools used]
- **Degraded Mode Plan**: [fallback strategy if either engine fails]
```

## Placeholders

- `[INSERT PATH]` — Path to the target codebase being analyzed
- `[INSERT OBJECTIVES]` — The analysis objectives driving the extraction

## Cross-References

- `phased-workflow.md` — Macro and micro engines typically run in separate phases
- `review-gate-protocol.md` — Review gates between macro and micro phases
- `thoroughness-bar.md` — Quality standards for each output type
