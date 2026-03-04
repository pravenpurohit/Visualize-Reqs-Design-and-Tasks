# Implementation Tasks

## Task 1: Project Scaffolding and Core Type Definitions

- [ ] 1.1 Initialize Vite + React + TypeScript project with strict tsconfig (Req 14)
- [ ] 1.2 Install core dependencies: react, react-dom, typescript, vite, vitest, @testing-library/react (Req 14)
- [ ] 1.3 Define JSON_IR types: `JsonIR`, `Requirement`, `AcceptanceCriterion`, `TaskItem`, `GlossaryEntry`, `ParsedTable`, `FlowDiagram`, `DesignComponent`, `StakeholderMap`, `DocumentMetadata` (Req 1)
- [ ] 1.4 Define analyzer output types: `DependencyGraph`, `StakeholderMatrix`, `CoverageHeatmap`, `TaskTree`, `TraceabilityMatrix`, `EarsDistribution`, `GlossaryIndex`, `ComponentGraph`, `FlowGraph` (Req 2-10, 16)
- [ ] 1.5 Define dashboard state types: `AppState`, `ViewConfig`, `SearchResult` (Req 11)
- [ ]* 1.6 Write property-based tests for type invariants using fast-check (Design Properties 1-8)

## Task 2: Checkpoint — Verify Build

- [ ] 2.1 Verify `npm run build` succeeds with zero errors (Req 14)
- [ ] 2.2 Verify `npm run dev` starts without errors (Req 14)

## Task 3: Parser Layer — Document Detection and Web Worker

- [ ] 3.1 Implement `detectDocumentType(content: string)` with heuristic pattern matching (Req 1 AC 1, Req 12)
- [ ] 3.2 Set up Web Worker (`parser.worker.ts`) with message-based API (Req 1 AC 7, Req 15 AC 4)
- [ ] 3.3 Install remark dependencies: unified, remark-parse, remark-gfm (Req 1 AC 2)
- [ ] 3.4 Implement Phase 1: raw markdown → mdast tree via remark pipeline (Req 1 AC 2)
- [ ]* 3.5 Write property-based test: parser never throws on arbitrary string input (Design Property 3)

## Task 4: Parser Layer — Phase 2 Visitors

- [ ] 4.1 Implement requirement visitor: extract `### Requirement N: Title` blocks with user stories, acceptance criteria, dependencies (Req 1 AC 3, 4, 9, 10)
- [ ] 4.2 Implement EARS classifier: keyword-based pattern detection on acceptance criteria text (Req 1 AC 5)
- [ ] 4.3 Implement task visitor: extract checkbox items with status, optional flag, hierarchy, requirement refs (Req 1 AC 4, Req 6)
- [ ] 4.4 Implement glossary visitor: extract glossary entries from bold-term patterns (Req 1 AC 4, Req 16)
- [ ] 4.5 Implement table visitor: extract GFM tables preserving column associations (Req 1 AC 4)
- [ ] 4.6 Implement flow visitor: extract arrow notation, tree notation, and code-fenced flow diagrams (Req 1 AC 4, Req 4)
- [ ] 4.7 Implement design component visitor: extract component blocks from design.md structure (Req 1 AC 4, Req 9)
- [ ] 4.8 Implement stakeholder visitor: extract stakeholder names from user stories (Req 1 AC 4, Req 3)
- [ ] 4.9 Implement JSON_IR builder: assemble all visitor outputs into typed JsonIR (Req 1 AC 6)
- [ ] 4.10 Add graceful degradation: try-catch wrappers on all visitors, partial results on failure (Req 1 AC 8)
- [ ]* 4.11 Write property-based tests: entity extraction completeness, EARS classification completeness, round-trip equivalence (Design Properties 1, 2, 5, 6, 7, 8)

## Task 5: Checkpoint — Parser Complete

- [ ] 5.1 Run parser against `test-fixtures/pipeline-requirements.md` (644 lines, 25 reqs) — verify all requirements extracted (Req 1)
- [ ] 5.2 Run parser against `test-fixtures/training-requirements.md` (~200 lines, 12 reqs) — verify extraction (Req 1)
- [ ] 5.3 Verify Web Worker communication works end-to-end (Req 15)

## Task 6: Analyzer Layer — Graph, Stakeholder, Coverage

- [ ] 6.1 Implement `buildDependencyGraph`: construct nodes/edges from requirements, detect cycles, compute critical path, transitive closure (Req 2)
- [ ] 6.2 Implement `buildStakeholderMap`: construct stakeholder × requirement matrix, detect orphans, handle nested sub-stories (Req 3)
- [ ] 6.3 Implement `computeCoverage`: compute per-requirement AC counts, aggregates, flag zero-AC requirements (Req 5)
- [ ]* 6.4 Write property-based tests: acyclicity detection, critical path, transitive closure, orphan detection, coverage bounds (Design Properties 9-14)

## Task 7: Analyzer Layer — Tasks, Traceability, EARS, Glossary, Components, Flows

- [ ] 7.1 Implement `buildTaskTree`: construct hierarchy, compute progress rollup, parse status, detect optional tasks (Req 6)
- [ ] 7.2 Implement `buildTraceability`: construct req→task links, detect gaps, compute coverage stats (Req 7)
- [ ] 7.3 Implement `classifyEars`: aggregate EARS pattern counts, per-requirement breakdown, flag non-compliant (Req 10)
- [ ] 7.4 Implement `buildGlossary`: construct term index, compute usage frequency (Req 16)
- [ ] 7.5 Implement `buildComponentDiagram`: construct component graph with layer grouping, req coverage overlay (Req 9)
- [ ] 7.6 Implement `extractFlows`: construct directed flow graphs from extracted flow data (Req 4)
- [ ]* 7.7 Write property-based tests: task hierarchy, progress rollup, traceability gaps, EARS distribution, sort stability (Design Properties 15-22)

## Task 8: Checkpoint — Analyzers Complete

- [ ] 8.1 Run all analyzers against parsed pipeline-requirements.md fixture — verify output shapes (Req 2-10, 16)
- [ ] 8.2 Run all analyzers against parsed training-requirements.md fixture (Req 2-10, 16)

## Task 9: UI Shell — Dashboard, Navigation, Search

- [ ] 9.1 Create React Context for app state: loaded documents, active view, search query, selected item (Req 11)
- [ ] 9.2 Implement `FileDropZone` component with drag-and-drop and file picker (Req 12)
- [ ] 9.3 Implement `Dashboard` layout: sidebar + view panel + detail panel (Req 11 AC 1)
- [ ] 9.4 Implement `SummaryPanel`: requirement count, task count, coverage percentage (Req 11 AC 5)
- [ ] 9.5 Implement `GlobalSearch`: full-text search across loaded content (Req 11 AC 3)
- [ ] 9.6 Implement `DetailPanel`: context-sensitive detail for selected items (Req 11)
- [ ] 9.7 Implement view auto-detection: show only views applicable to loaded document types (Req 11 AC 2)
- [ ] 9.8 Implement lazy view mounting: only active view rendered, others computed on-demand (Req 15 AC 3)

## Task 10: Checkpoint — Dashboard Functional

- [ ] 10.1 Verify file loading, document detection, and dashboard navigation work end-to-end (Req 11, 12)
- [ ] 10.2 Verify summary panel shows correct counts from parsed fixtures (Req 11)

## Task 11: Renderer — Cytoscape.js Views

- [ ] 11.1 Install Cytoscape.js dependencies: cytoscape, cytoscape-elk, cytoscape-dagre, elkjs (Req 14)
- [ ] 11.2 Implement `DependencyGraphView`: DAG with ELK layout, hover highlighting, critical path, cycle flags (Req 2)
- [ ] 11.3 Implement `TaskTreeView`: hierarchical tree with dagre, progress badges, status colors, optional task styling (Req 6)
- [ ] 11.4 Implement `FlowDiagramView`: directed graph with labeled edges (Req 4)
- [ ] 11.5 Implement `ComponentDiagramView`: block diagram with layer grouping, coverage overlay (Req 9)
- [ ] 11.6 Add shared Cytoscape behaviors: zoom, pan, selection, ARIA labels, keyboard nav (Req 2, 17)

## Task 12: Renderer — D3.js Views

- [ ] 12.1 Install D3 dependencies: d3, d3-sankey, d3-shape, d3-chord (Req 14)
- [ ] 12.2 Implement `SankeyView`: requirement-to-task flow, optional 3-column with design (Req 7)
- [ ] 12.3 Implement `HeatmapView`: AC coverage grid with color gradient (Req 5)
- [ ] 12.4 Implement `EarsDonutView`: pattern distribution donut + per-requirement breakdown (Req 10)
- [ ] 12.5 Implement `StakeholderMatrixView`: bipartite matrix + chord diagram toggle (Req 3)
- [ ] 12.6 Add shared D3 behaviors: responsive sizing, high-contrast mode, ARIA labels (Req 17)

## Task 13: Renderer — TanStack Table and Glossary

- [ ] 13.1 Install TanStack Table: @tanstack/react-table (Req 14)
- [ ] 13.2 Implement `TableView`: sortable, filterable tables with status color-coding, pagination (Req 8)
- [ ] 13.3 Implement `GlossaryView`: searchable list with usage frequency, hover tooltips (Req 16)

## Task 14: Checkpoint — All Views Implemented

- [ ] 14.1 Load pipeline-requirements.md and verify all applicable views render correctly (Req 2-10, 16)
- [ ] 14.2 Load training-requirements.md and verify views render (Req 2-10, 16)
- [ ] 14.3 Load toolkit-design.md alongside toolkit-requirements.md and verify 3-column traceability (Req 7, 9)

## Task 15: Export, Accessibility, Performance

- [ ] 15.1 Install html-to-image (Req 14)
- [ ] 15.2 Implement PNG export for all views (Req 13 AC 1)
- [ ] 15.3 Implement SVG export for Cytoscape and D3 views (Req 13 AC 2)
- [ ] 15.4 Implement JSON_IR export (Req 13 AC 3)
- [ ] 15.5 Create print CSS stylesheet (Req 13 AC 4)
- [ ] 15.6 Implement `useKeyboardNav` hook and keyboard navigation across all views (Req 17 AC 1)
- [ ] 15.7 Implement `HighContrastProvider` with CSS custom property toggling (Req 17 AC 3)
- [ ] 15.8 Add tabular fallback views for all graph visualizations (Req 17 AC 5)
- [ ] 15.9 Add secondary visual indicators (shapes, patterns) to all color-coded elements (Req 17 AC 4)
- [ ] 15.10 Performance test: parse + render pipeline-requirements.md within 3 seconds (Req 15 AC 1)
- [ ] 15.11 Implement simplified rendering mode for 100+ requirement documents (Req 15 AC 5)
- [ ]* 15.12 Write property-based tests: view availability, summary counts, global search (Design Properties 23-25)

## Task 16: Build Configuration and GitHub Pages Deployment

- [ ] 16.1 Configure Vite for static site build with correct base path (Req 14)
- [ ] 16.2 Set up GitHub Actions workflow for automated deployment to GitHub Pages (Req 14)
- [ ] 16.3 Verify production build deploys and loads correctly (Req 14)

## Task 17: Final Checkpoint — Full Integration Verification

- [ ] 17.1 End-to-end test: load all test fixtures, navigate all views, verify interactions (Req 1-17)
- [ ] 17.2 Verify all exports work (PNG, SVG, JSON, print) (Req 13)
- [ ] 17.3 Verify accessibility: keyboard nav, ARIA labels, high-contrast mode (Req 17)
- [ ] 17.4 Verify performance targets met with pipeline-requirements.md (Req 15)
