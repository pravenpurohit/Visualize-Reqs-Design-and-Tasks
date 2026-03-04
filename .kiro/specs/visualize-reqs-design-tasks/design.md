# Design — Visualize Reqs Design and Tasks

## Architecture Overview

A 4-layer client-side pipeline: File Input → Parser → Analyzer → Renderer. All processing happens in the browser. The parser produces a typed JSON intermediate representation (JSON_IR) consumed by independent analyzer functions, which produce view-specific models rendered by React components wrapping Cytoscape.js, D3.js, and TanStack Table.

```
┌─────────────────────────────────────────────┐
│              Dashboard Shell                 │
│  Sidebar Nav │ View Panel │ Detail Panel     │
├─────────────────────────────────────────────┤
│              Renderer Layer                  │
│  Cytoscape.js │ D3.js │ TanStack Table      │
├─────────────────────────────────────────────┤
│              Analyzer Layer                  │
│  Pure functions: JSON_IR → view models       │
├─────────────────────────────────────────────┤
│              Parser Layer (Web Worker)        │
│  remark-parse + remark-gfm → mdast           │
│  Custom visitors → JSON_IR                   │
├─────────────────────────────────────────────┤
│              File Input Layer                 │
│  Drag-and-drop │ File picker │ FileReader    │
└─────────────────────────────────────────────┘
```

## Component Design

### Component 1: File Input Layer

**Purpose**: Accept spec files from the user and deliver raw text to the parser.

**Interfaces**:
- `FileDropZone` React component — handles drag-and-drop and file picker
- `detectDocumentType(content: string): 'requirements' | 'design' | 'tasks' | 'unknown'` — heuristic detection based on heading patterns
- `FileReader` API for client-side file reading

**Behavior**:
- Accepts `.md` files only
- Detects document type from structural patterns (e.g., `### Requirement N:` → requirements)
- Supports loading multiple files simultaneously
- Emits parsed text + detected type to parser layer via React Context

**Addresses**: Req 12 (File Loading), Req 14 (Client-side only)

### Component 2: Parser Layer

**Purpose**: Transform raw markdown into a typed JSON intermediate representation.

**Interfaces**:
```typescript
// Phase 1 output
type MdastTree = import('mdast').Root

// Phase 2 output — JSON_IR
interface JsonIR {
  documentType: 'requirements' | 'design' | 'tasks'
  requirements: Requirement[]
  tasks: TaskItem[]
  glossary: GlossaryEntry[]
  tables: ParsedTable[]
  flows: FlowDiagram[]
  designComponents: DesignComponent[]
  stakeholders: StakeholderMap
  metadata: DocumentMetadata
}

interface Requirement {
  id: number
  title: string
  userStory: string
  stakeholder: string
  acceptanceCriteria: AcceptanceCriterion[]
  dependencies: number[]
  earsPatterns: EarsClassification[]
  subStories?: SubStory[]
}

interface AcceptanceCriterion {
  index: number
  text: string
  earsPattern: 'ubiquitous' | 'event-driven' | 'state-driven' | 'optional' | 'unwanted' | 'complex' | 'unclassified'
}

interface TaskItem {
  id: string
  text: string
  status: 'not_started' | 'in_progress' | 'completed'
  isOptional: boolean
  children: TaskItem[]
  requirementRefs: number[]
}
```

**Behavior**:
- Phase 1: `remark-parse` + `remark-gfm` → mdast tree
- Phase 2: Custom visitors walk mdast to extract domain entities
- Runs in a Web Worker (`parser.worker.ts`)
- Graceful degradation: catches all errors, returns partial results
- Handles nested sub-stories, dependency blockquotes, arrow/tree flow notation, code-fenced blocks

**Addresses**: Req 1 (Parser), Req 15 (Web Worker)

### Component 3: Analyzer Layer

**Purpose**: Transform JSON_IR into view-specific data models. Each analyzer is a pure function with no side effects.

**Analyzers**:

| Analyzer | Input | Output | Addresses |
|---|---|---|---|
| `buildDependencyGraph` | `Requirement[]` | `DependencyGraph` (nodes, edges, critical path, cycles) | Req 2 |
| `buildStakeholderMap` | `Requirement[]` | `StakeholderMatrix` (stakeholders × requirements, orphans) | Req 3 |
| `extractFlows` | `FlowDiagram[]` | `FlowGraph[]` (directed graphs with labeled edges) | Req 4 |
| `computeCoverage` | `Requirement[]` | `CoverageHeatmap` (per-req AC count, aggregates, zero-AC flags) | Req 5 |
| `buildTaskTree` | `TaskItem[]` | `TaskTree` (hierarchy, progress rollup, status counts) | Req 6 |
| `buildTraceability` | `Requirement[], TaskItem[]` | `TraceabilityMatrix` (req→task links, gaps, coverage stats) | Req 7 |
| `classifyEars` | `AcceptanceCriterion[]` | `EarsDistribution` (pattern counts, per-req breakdown, non-compliant list) | Req 10 |
| `buildGlossary` | `GlossaryEntry[]` | `GlossaryIndex` (terms, definitions, usage frequency) | Req 16 |
| `buildComponentDiagram` | `DesignComponent[]` | `ComponentGraph` (blocks, layers, req coverage overlay) | Req 9 |

**Design principle**: Analyzers are independent and parallelizable. Each takes a slice of JSON_IR and produces a self-contained view model. No analyzer depends on another analyzer's output.

**Addresses**: Req 2-10, Req 16

### Component 4: Renderer Layer — Cytoscape.js Views

**Purpose**: Render graph-based visualizations using Cytoscape.js.

**Views**:
- `DependencyGraphView` — DAG with ELK Sugiyama layout, hover highlighting, critical path overlay, cycle flags (Req 2)
- `TaskTreeView` — Hierarchical tree with dagre layout, progress rollup badges, status color-coding, optional task distinction (Req 6)
- `FlowDiagramView` — Directed graph with labeled edges from extracted flow data (Req 4)
- `ComponentDiagramView` — Block diagram grouped by layer, requirement coverage overlay (Req 9)

**Shared behavior**:
- Zoom, pan, node selection via Cytoscape.js built-in interactions
- ARIA labels on nodes and edges
- SVG export via `cy.svg()`
- Keyboard navigation support

**Addresses**: Req 2, Req 4, Req 6, Req 9, Req 17

### Component 5: Renderer Layer — D3.js Views

**Purpose**: Render chart-based visualizations using D3.js.

**Views**:
- `SankeyView` — Requirement-to-task traceability flow, optional 3-column with design components (Req 7)
- `HeatmapView` — Acceptance criteria coverage grid with color gradient (Req 5)
- `EarsDonutView` — EARS pattern distribution donut chart + per-requirement breakdown (Req 10)
- `StakeholderMatrixView` — Bipartite matrix + chord diagram alternative (Req 3)

**Shared behavior**:
- SVG-based rendering
- Responsive sizing
- PNG export via html-to-image
- High-contrast mode via CSS custom properties

**Addresses**: Req 3, Req 5, Req 7, Req 10

### Component 6: Renderer Layer — Table & Glossary Views

**Purpose**: Render tabular data using TanStack Table and glossary index.

**Views**:
- `TableView` — Interactive sortable/filterable tables with status indicator color-coding, pagination (Req 8)
- `GlossaryView` — Searchable glossary list with usage frequency, hover tooltips (Req 16)

**Addresses**: Req 8, Req 16

### Component 7: Dashboard Shell

**Purpose**: Unified application shell with navigation, search, and file management.

**Sub-components**:
- `Sidebar` — Navigation listing available views, auto-detection of applicable views based on loaded documents
- `SummaryPanel` — Key metrics (requirement count, task count, coverage percentage, EARS distribution)
- `GlobalSearch` — Full-text search across all loaded spec content
- `DetailPanel` — Context-sensitive detail view for selected items
- `ViewContainer` — Lazy-mounted view panel, only active view rendered

**State management**: React Context providing:
- `loadedDocuments: Map<string, JsonIR>` — parsed documents
- `activeView: string` — currently selected view
- `searchQuery: string` — global search term
- `selectedItem: any` — currently selected node/row

**Addresses**: Req 11, Req 12, Req 15

### Component 8: Export Module

**Purpose**: Export visualizations in multiple formats.

**Functions**:
- `exportPng(element: HTMLElement): Promise<Blob>` — via html-to-image
- `exportSvg(cy: Core): string` — via cy.svg() for Cytoscape views
- `exportSvgDom(svgElement: SVGElement): string` — via XMLSerializer for D3 views
- `exportJsonIR(ir: JsonIR): string` — JSON.stringify the intermediate representation
- Print CSS stylesheet for browser print-to-PDF

**Addresses**: Req 13

### Component 9: Accessibility Layer

**Purpose**: Cross-cutting accessibility support.

**Features**:
- `useKeyboardNav()` hook — manages focus and keyboard navigation across views
- `HighContrastProvider` — React Context toggling CSS custom properties for high-contrast mode
- ARIA label generators for graph nodes, edges, chart segments
- Tabular fallback components for every graph view (same data, table format)
- Secondary visual indicators (shapes, patterns) alongside color in all charts

**Addresses**: Req 17

## Correctness Properties

### Parser Properties
1. **Round-trip equivalence**: For any valid JSON_IR, `parse(serialize(ir))` produces an equivalent IR
2. **Entity extraction completeness**: Every `### Requirement N:` heading in the source produces a Requirement in JSON_IR
3. **Graceful degradation**: The parser never throws — any input produces a result (possibly with empty collections)
4. **GFM table preservation**: Table column count and header associations are preserved through parsing
5. **EARS classification completeness**: Every acceptance criterion receives exactly one EARS classification
6. **Dependency extraction**: Every `> **Depends on**: Req N` blockquote produces a dependency edge
7. **Flow extraction**: Arrow notation (`→`) and tree notation (`├──`) in appropriate contexts produce FlowDiagram entries
8. **Sub-story nesting**: Requirements with multiple `#### User Story` headings produce corresponding SubStory entries

### Analyzer Properties
9. **Dependency graph acyclicity detection**: If the dependency graph contains a cycle, `cycles` is non-empty
10. **Critical path correctness**: The critical path is the longest path in the DAG
11. **Transitive closure**: If A depends on B and B depends on C, then A's transitive dependencies include C
12. **Stakeholder orphan detection**: A requirement with no stakeholder appears in the orphan list
13. **Coverage metric bounds**: AC count per requirement is ≥ 0; aggregate stats are consistent with individual counts
14. **Zero-AC flagging**: Requirements with zero acceptance criteria are flagged
15. **Task tree hierarchy**: Parent task progress equals the ratio of completed children to total children
16. **Task status parsing**: `- [ ]` → not_started, `- [x]` → completed, `- [-]` → in_progress
17. **Optional task detection**: Tasks marked with `*` after the checkbox are classified as optional
18. **Traceability gap detection**: Requirements with no linked tasks appear in the gap list
19. **Traceability coverage**: Coverage percentage equals (requirements with ≥1 task) / (total requirements) × 100
20. **EARS pattern distribution**: Sum of all pattern counts equals total acceptance criteria count
21. **Table sort stability**: Sorting by a column and then by another preserves relative order of equal elements
22. **Search filtering**: Filtered results are a subset of unfiltered results; every filtered item contains the search term

### Dashboard Properties
23. **View availability**: A view is available if and only if its required document type is loaded
24. **Summary counts**: Displayed counts match the actual counts in JSON_IR
25. **Global search**: Search results include all items containing the query string (no false negatives for exact substring match)

## Technology Stack

| Layer | Technology | License |
|---|---|---|
| Build | Vite 6.x | MIT |
| UI | React 18+ | MIT |
| Language | TypeScript 5.x | Apache 2.0 |
| Parser | unified + remark-parse + remark-gfm | MIT |
| Graphs | Cytoscape.js 3.x + cytoscape-elk + cytoscape-dagre | MIT + EPL 2.0 |
| Charts | D3.js 7.x + d3-sankey + d3-shape + d3-chord | ISC |
| Tables | TanStack Table 8.x | MIT |
| Export | html-to-image | MIT |
| Testing | Vitest + fast-check + Testing Library | MIT |
| Deploy | GitHub Pages (static) | — |
