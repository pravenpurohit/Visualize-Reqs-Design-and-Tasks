# Visualize Reqs Design and Tasks — Project Context

## Purpose

A standalone, open-source tool that parses Kiro spec documents (`requirements.md`, `design.md`, `tasks.md`) and generates multiple interactive visual representations. The tool transforms structured markdown into dependency graphs, flow diagrams, stakeholder mappings, coverage views, and other visual formats.

## Tech Stack

- React 18+ / TypeScript 5.x / Vite 6.x
- Cytoscape.js + ELK (layered DAG layout) + dagre (hierarchical tree) for graph visualizations
- D3.js for charts (Sankey via d3-sankey, heatmaps, donut via d3-shape, matrix, chord via d3-chord)
- TanStack Table for interactive sortable/filterable tables
- unified / remark-parse / remark-gfm for AST-based markdown parsing
- html-to-image for PNG export, cy.svg() for SVG export
- Vitest + fast-check + Testing Library for testing
- Deployed as static site on GitHub Pages

## Architecture

4-layer pipeline:

1. **File Input Layer** — Drag-and-drop / file picker, document type detection, FileReader API
2. **Parser Layer** — Runs in Web Worker. Phase 1: remark-parse + remark-gfm → mdast. Phase 2: custom visitors extract domain entities into typed JSON_IR
3. **Analyzer Layer** — Pure functions: JSON_IR → view-specific models. Independent, parallelizable, no side effects
4. **Renderer Layer** — Cytoscape.js (graphs), D3.js (charts), TanStack Table (tables). React components, lazy-rendered

### Key Design Decisions

- Client-side only, no backend server
- JSON_IR as canonical data exchange format (enables round-trip testing)
- Lazy rendering: only active view mounted, others computed on-demand
- Web Worker for parsing to prevent UI thread blocking
- React Context for shared state

## Visualizations (11 types)

1. Requirement dependency graph (Cytoscape.js + ELK, Sugiyama layout)
2. Stakeholder-to-requirement matrix + chord diagram alternative (D3.js)
3. Data flow diagrams from arrow notation and tree-style text (Cytoscape.js)
4. Acceptance criteria coverage heatmap (D3.js)
5. Task dependency tree with progress rollup (Cytoscape.js + dagre)
6. Requirement-to-task traceability Sankey (D3.js d3-sankey), optional 3-column with design
7. Interactive sortable/filterable tables (TanStack Table)
8. Design component block diagram with requirement coverage overlay (Cytoscape.js)
9. EARS pattern distribution donut chart + per-requirement breakdown (D3.js)
10. Glossary term index with cross-document usage frequency
11. Interactive dashboard with sidebar navigation, global search, file loading

## Requirements Summary (17 requirements)

1. Markdown Spec Parser — two-phase remark + visitor extraction, EARS classification, graceful degradation
2. Requirement Dependency Graph — DAG with ELK layout, hover highlighting, critical path, cycle detection
3. Stakeholder-to-Requirement Mapping — bipartite matrix, chord diagram, orphan detection, nested sub-stories
4. Data Flow Diagram Extraction — arrow notation + tree-style + code-fenced blocks
5. Acceptance Criteria Coverage Heatmap — per-requirement metrics, aggregate stats, zero-AC flagging
6. Task Dependency Tree — hierarchical tree, progress rollup, status filtering, optional task distinction
7. Requirement-to-Task Traceability — Sankey diagram, gap detection, coverage stats, 3-column view
8. Table Visualization — sortable, filterable, status indicator color-coding, pagination
9. Design Document Component Visualization — block diagram, layer grouping, requirement coverage overlay
10. EARS Pattern Analysis — donut chart, per-requirement breakdown, non-compliant flagging
11. Interactive Dashboard — sidebar nav, auto-detection of applicable views, global search, multi-file loading
12. File Loading and Input Handling — drag-and-drop, file picker, client-side only, reload support
13. Export and Sharing — PNG (html-to-image), SVG (cy.svg/XMLSerializer), JSON (JSON_IR), print CSS
14. Open-Source Technology Stack — all MIT/Apache/BSD/ISC/EPL licensed, static site, Vite build
15. Performance with Large Documents — 3s parse+render for 25+ reqs, 30+ FPS, lazy rendering, Web Worker, simplified mode for 100+ reqs
16. Glossary and Cross-Reference — term index, hover tooltips, usage frequency, searchable list
17. Accessibility — keyboard nav, ARIA labels, high-contrast mode, secondary visual indicators, tabular fallbacks

## Correctness Properties (35 properties in design)

Key properties include:
- Parser round-trip (serialize/deserialize equivalence)
- Parser entity extraction completeness
- Parser graceful degradation (never throws)
- GFM table column association preservation
- Arrow/tree flow extraction correctness
- EARS pattern classification correctness
- Dependency graph construction, cycle detection, critical path, transitive closure
- Stakeholder mapping with nested sub-stories, orphan detection
- Coverage metrics and zero-AC flagging
- Task tree hierarchy, progress rollup, status filtering, cross-reference linking
- Traceability matrix construction, gap detection
- Table search filtering, column sorting, status indicator detection
- View availability detection, summary counts, global search

## Test Fixtures

- `test-fixtures/pipeline-requirements.md` — 644 lines, 25 requirements, complex (nested sub-stories, flow diagrams, tables with emoji, dependency annotations)
- `test-fixtures/training-requirements.md` — ~200 lines, 12 requirements, simpler structure
- `test-fixtures/toolkit-requirements.md` and `test-fixtures/toolkit-design.md` — additional fixtures

## Implementation Plan Summary (17 top-level tasks)

1. Project scaffolding and core type definitions (Vite + React + TS, JSON_IR types, analyzer model types, dashboard types)
2. Checkpoint — verify build
3. Parser layer — document type detection, Web Worker setup
4. Parser layer — Phase 1 remark + Phase 2 visitors (requirements, EARS, tasks, glossary, tables, flows, design components, stakeholders, JSON_IR builder)
5. Checkpoint — parser complete
6. Analyzer layer — dependency graph, stakeholder mapping, coverage
7. Analyzer layer — task tree, traceability, EARS, glossary, components, flows
8. Checkpoint — analyzers complete
9. UI shell — React Context, FileDropZone, Dashboard, summary panel, global search, detail panel
10. Checkpoint — dashboard functional
11. Renderer layer — Cytoscape.js views (dependency graph, task tree, flow diagrams, component diagram)
12. Renderer layer — D3.js views (Sankey, heatmap, EARS donut, stakeholder matrix/chord)
13. Renderer layer — TanStack Table + glossary views
14. Checkpoint — all views implemented
15. Export, accessibility, performance
16. Build configuration and GitHub Pages deployment
17. Final checkpoint — full integration verification

## Notes

- Optional tasks (property-based tests) marked with `*`
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation after each layer
