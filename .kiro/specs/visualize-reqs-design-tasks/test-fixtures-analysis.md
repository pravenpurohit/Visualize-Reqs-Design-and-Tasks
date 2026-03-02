# Test Fixtures Analysis — Parser Edge Cases & Visualization Challenges

This document catalogs the specific patterns, edge cases, and structural variations found in the two test fixture spec documents. These findings directly inform parser implementation and test case design.

## Source Documents

| Document | Lines | Requirements | Tables | Flow Diagrams | Glossary Terms |
|---|---|---|---|---|---|
| `pipeline-requirements.md` | 644 | 25 | 12+ | 4 (arrow + tree) | 14 |
| `training-requirements.md` | ~200 | 12 | 0 | 0 | 12 |

## Parser Edge Cases Identified

### 1. Nested Stakeholder Sub-Stories (pipeline Req 23)

Requirement 23 contains 7 separate user stories with their own acceptance criteria sections, nested under a single requirement heading. The parser must handle:

```markdown
### Requirement 23: Stakeholder Acceptance Validation

#### User Story 1 — Solution Architect
As a Solution Architect, I want...

**Acceptance Criteria (SA)**
1. THE `01-technical-architecture.md` SHALL...

#### User Story 2 — Business Analyst
As a Business Analyst, I want...

**Acceptance Criteria (BA)**
1. THE `04-business-flows.md` SHALL...
```

This is the most complex structural pattern in the test fixtures. The parser must:
- Detect multiple `#### User Story N` headings under a single `### Requirement N`
- Associate each sub-story's acceptance criteria with the correct stakeholder
- Map all sub-stakeholders to the parent requirement in the Stakeholder_Map

### 2. Dependency Annotation Formats

Two formats observed:

**Blockquote format** (most common):
```markdown
> **Depends on**: Req 2 (jQAssistant scan must complete before bounded context validation can run).
```

**Inline note format**:
```markdown
> **Note**: This is a pre-pipeline hygiene check...
```

The parser must distinguish dependency blockquotes from informational notes.

### 3. Text-Based Flow Diagrams

**Arrow notation** (pipeline Introduction):
```
COMPILE → .class bytecode
  → jQAssistant SCAN → Neo4j Graph (~50,000+ nodes)
    → SCHEMA DISCOVERY → schema-reference.md
```

**Tree notation** (pipeline Introduction):
```
IPCE Java Codebase (workspace/)
  ├──[compile]──→ .class bytecode
  │                 ├──[jQAssistant scan]──→ Neo4j Graph
  │                 │   ├──[Schema discovery]──→ schema-reference.md
  │                 │   └──[Cypher queries]──→ Result Sets
```

**Code-fenced directory trees** (pipeline Output Directory Map):
```
ReverseEngineering/
├── output/
│   ├── archunit/
│   ├── plantuml/
│   │   ├── components/
│   │   ├── data-flow/
│   │   └── sequences/
```

The parser must handle all three formats and distinguish flow diagrams from directory trees.

### 4. Tables with Emoji/Symbol Content

Pipeline requirements contain tables with status indicators:
```markdown
| non-zero = ✅, zero = ❌ |
```

And Yes/No indicators:
```markdown
| ✅ Yes | Small, diffable |
| ❌ No (gitignored) | Large binary |
```

The parser must preserve these symbols and the Renderer must color-code them.

### 5. SHALL vs SHOULD Distinction

Most acceptance criteria use `SHALL` (mandatory), but Req 25 uses `SHOULD` (recommended):
```markdown
1. THE Pipeline SHOULD support a Phase 3.5 step...
```

The parser must distinguish these and the EARS classifier should flag SHOULD-based criteria differently.

### 6. Priority Annotations

Bounded contexts are tagged with priorities (P1-P4):
```markdown
P1 (pacs.008 outbound/inbound), P2 (pacs.002, camt.056/camt.029)
```

These appear in requirement text and config descriptions. The parser could extract these as metadata.

### 7. Cross-Document References

Requirements reference external documents:
```markdown
doc 00, doc 07, ReverseEngineering/docs/06-recommended-stack-and-references.md
```

And other requirements:
```markdown
Req 9 AC-9, Req 22 AC-7
```

The parser should extract these as linkable cross-references.

### 8. Acceptance Criteria Sub-Grouping

Pipeline Req 5 groups acceptance criteria under sub-headings:
```markdown
##### Graph Queries (AC 1–7)
1. THE Pipeline SHALL...

##### Database Cross-Reference (AC 8–9)
8. THE Pipeline SHALL...
```

The parser must handle numbered AC lists that restart or continue across sub-groups.

### 9. Multi-Tier Document Structure

Pipeline Req 16 defines a three-tier abstraction with tables mapping tiers to sections:
```markdown
| **Tier 1 — High Level** | 00-overview, 01-technical-architecture | "What is IPCE?" |
```

This is metadata about the document structure itself — useful for the Coverage_View.

### 10. Inline Code References

Heavy use of inline code for class names, file paths, and commands:
```markdown
`SpoonSequenceExtractor.java`, `config/entrypoints.json`, `mvn compile`
```

The parser should preserve these as typed references (class, file, command).

## Visualization Challenges

### Large Dependency Graph
Pipeline requirements have a dense dependency web. Req 11 (Dashboard) depends on Reqs 2-10. Req 7 (Traceability) depends on Reqs 1 and 6. The ELK layered layout must handle this without excessive edge crossings.

### Stakeholder Diversity
Pipeline Req 23 has 7 stakeholder roles. Training requirements have 4 roles. The Stakeholder_Map matrix must scale from 1 to 7+ stakeholder columns.

### Acceptance Criteria Volume
Pipeline Req 16 has 18 acceptance criteria. Pipeline Req 22 has 11. The heatmap must handle this range (0 to 18+) with a readable color gradient.

### Flow Diagram Complexity
The pipeline's end-to-end flow diagram has ~20 nodes with branching and merging. The Cytoscape.js + ELK layout must produce a readable result.

## Recommended Test Strategy

1. Use `pipeline-requirements.md` as the primary integration test fixture (exercises all edge cases)
2. Use `training-requirements.md` as a secondary fixture (simpler structure, validates basic parsing)
3. Create minimal synthetic fixtures for specific edge cases (circular dependencies, empty documents, malformed markdown)
4. Property-based tests: round-trip parsing (parse → JSON → parse → compare), EARS classification completeness
