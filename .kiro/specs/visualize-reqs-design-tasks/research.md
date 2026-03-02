# Research Notes — Spec Document Visualizer

## 1. Markdown Parsing Strategy

### Recommended: `unified` / `remark` ecosystem

The `remark` library (part of the [unified](https://unifiedjs.com/) collective) is the strongest choice for this tool's parser layer. Key reasons:

- Produces a well-defined **mdast** (Markdown Abstract Syntax Tree) that can be traversed and transformed programmatically
- Rich plugin ecosystem: `remark-parse` for parsing, `remark-gfm` for GitHub Flavored Markdown (tables, task lists), `remark-frontmatter` for YAML front matter
- AST-based approach means we can write custom visitors to extract requirements, tasks, glossary entries, and flow descriptions without fragile regex
- Works in the browser (no Node.js server required) — critical for our client-side-only architecture
- MIT licensed

### Alternatives considered

| Library | Pros | Cons | Verdict |
|---|---|---|---|
| `marked` | Fast, lightweight, high downloads | No AST — outputs HTML directly. Hard to extract structured data. | ❌ Not suitable for data extraction |
| `markdown-it` | Fast, extensible plugin system | Plugin system is rendering-focused, not AST-focused. Less suited for structural extraction. | ❌ Possible but awkward |
| `remark` | Full AST, plugin ecosystem, browser-compatible | Slightly heavier than marked. Transformation chains can be slower on very large docs. | ✅ Best fit |
| `commonmark` | Spec-compliant | Minimal ecosystem, no GFM tables/task lists out of box | ❌ Missing GFM support |

### Parser Architecture

The parser should work in two phases:

1. **Phase 1 — Generic Markdown AST**: Use `remark-parse` + `remark-gfm` to produce an mdast tree
2. **Phase 2 — Domain-Specific Extraction**: Walk the mdast tree with custom visitors to extract:
   - Requirement blocks (heading pattern: `### Requirement N: Title`)
   - User stories (paragraph starting with `**User Story:**`)
   - Acceptance criteria (ordered lists under `#### Acceptance Criteria`)
   - Dependency annotations (blockquotes containing `Depends on: Req N`)
   - Glossary entries (definition lists or bold-term patterns in `## Glossary`)
   - Task items (list items with checkbox syntax `- [ ]`, `- [x]`, `- [-]`)
   - Tables (GFM table nodes)
   - Flow diagrams (code blocks or paragraphs with arrow notation `→`)
   - EARS pattern classification (keyword detection: WHEN, WHILE, WHERE, IF/THEN, THE...SHALL)

### EARS Pattern Detection

Based on the [EARS specification](https://en.wikipedia.org/wiki/Easy_Approach_to_Requirements_Syntax), the five patterns can be detected via keyword matching on acceptance criteria text:

| EARS Pattern | Detection Rule | Regex Pattern |
|---|---|---|
| Ubiquitous | Contains `THE...SHALL` without WHEN/WHILE/WHERE/IF | `^THE\s+\w+.*\bSHALL\b` (no preceding keyword) |
| Event-driven | Starts with `WHEN` | `^WHEN\b` |
| State-driven | Starts with `WHILE` | `^WHILE\b` |
| Optional feature | Starts with `WHERE` | `^WHERE\b` |
| Unwanted behavior | Contains `IF...THEN` | `^IF\b.*\bTHEN\b` |
| Complex | Multiple EARS keywords | Multiple keyword matches |

Source: EARS patterns as defined by Alistair Mavin at Rolls-Royce. Content was rephrased for compliance with licensing restrictions. [Original source](https://alistairmavin.com/ears/)

## 2. Graph Visualization Libraries

### Primary recommendation: Cytoscape.js + ELK layout

For the dependency graph, task tree, and traceability views, **Cytoscape.js** is the strongest choice:

- Purpose-built for graph/network visualization (unlike D3 which is a general-purpose data viz toolkit)
- Built-in support for: node selection, hover events, zoom/pan, compound nodes (groups), styling via CSS-like selectors
- Layout algorithm plugins: `cytoscape-elk` (ELK layered layout — ideal for DAGs), `cytoscape-dagre` (Dagre hierarchical layout), `cytoscape-cola` (force-directed with constraints)
- Handles 1000+ nodes with good performance
- jQuery-like API — easy to learn
- MIT licensed
- 10K+ GitHub stars, actively maintained

Source: [Cytoscape.js](https://js.cytoscape.org/) and [cytoscape-elk npm](https://www.npmjs.com/package/cytoscape-elk). Content was rephrased for compliance with licensing restrictions.

### Layout algorithm choice: ELK (Eclipse Layout Kernel)

For directed acyclic graphs (requirement dependencies), the **ELK layered layout** (Sugiyama-style) is ideal:

- Produces clean top-to-bottom or left-to-right hierarchical layouts
- Minimizes edge crossings
- Supports port-based edge routing
- Available as `elkjs` npm package (compiled from Java to JS via GWT)
- Works with Cytoscape.js via `cytoscape-elk` adapter

Source: [elkjs on npm](https://www.npmjs.com/package/elkjs). Content was rephrased for compliance with licensing restrictions.

### D3.js — use selectively

D3.js is better suited for:
- **Sankey diagrams** (Req 7 traceability view) — via `d3-sankey`
- **Heatmaps** (Req 5 coverage view) — custom SVG grid with D3 scales
- **Donut charts** (Req 10 EARS pattern distribution) — via `d3-shape`
- **Matrix visualizations** (Req 3 stakeholder mapping) — custom SVG

D3 gives pixel-level control for these chart types where Cytoscape.js would be overkill.

### Library comparison for this project

| Visualization Type | Recommended Library | Why |
|---|---|---|
| Dependency graph (Req 2) | Cytoscape.js + ELK | DAG layout, interactive nodes, zoom/pan |
| Task tree (Req 6) | Cytoscape.js + dagre | Hierarchical tree, compound nodes for parent/child |
| Traceability Sankey (Req 7) | D3.js + d3-sankey | Purpose-built for flow visualization |
| Stakeholder matrix (Req 3) | D3.js (custom SVG) | Grid/matrix layout with click interactions |
| Coverage heatmap (Req 5) | D3.js (custom SVG) | Color-scaled grid cells |
| EARS donut chart (Req 10) | D3.js + d3-shape | Standard chart type |
| Flow diagrams (Req 4) | Cytoscape.js + ELK | Directed graph with labeled edges |
| Component diagram (Req 9) | Cytoscape.js + ELK | Block diagram with connections |
| Interactive tables (Req 8) | TanStack Table (headless) | Sorting, filtering, pagination |
| Chord diagram (Req 3 alt) | D3.js + d3-chord | Arc-based relationship view |

## 3. Application Architecture

### Recommended: React + Vite + TypeScript

- **React 18+**: Component-based UI, good ecosystem for dashboards
- **Vite**: Fast build tool, excellent for static site deployment to GitHub Pages
- **TypeScript**: Type safety for the complex data model (requirements, tasks, dependencies)
- All MIT licensed, widely adopted

### Architecture layers

```
┌─────────────────────────────────────────────┐
│                  UI Layer                     │
│  React Components + Dashboard Layout         │
│  (sidebar nav, view panels, detail panels)   │
├─────────────────────────────────────────────┤
│              Renderer Layer                   │
│  Cytoscape.js (graphs) + D3.js (charts)     │
│  + TanStack Table (tables)                   │
├─────────────────────────────────────────────┤
│              Analyzer Layer                   │
│  Dependency graph builder                    │
│  Coverage metrics calculator                 │
│  EARS pattern classifier                     │
│  Traceability matrix builder                 │
│  Stakeholder mapper                          │
├─────────────────────────────────────────────┤
│               Parser Layer                    │
│  remark-parse + remark-gfm                   │
│  Custom mdast visitors                       │
│  JSON intermediate representation            │
├─────────────────────────────────────────────┤
│              File Input Layer                 │
│  Drag-and-drop / file picker                 │
│  File type detection                         │
│  Client-side FileReader API                  │
└─────────────────────────────────────────────┘
```

### Key architectural decisions

1. **Client-side only**: All parsing and rendering in the browser. No server. Deployable as static site on GitHub Pages.
2. **JSON intermediate representation**: Parser outputs a normalized JSON model consumed by all analyzers. This enables the round-trip property (Req 1 AC 8).
3. **Lazy rendering**: Only render the active visualization view. Other views are computed on-demand when navigated to (Req 15).
4. **Web Workers for parsing**: Large documents (600+ lines) should be parsed in a Web Worker to avoid blocking the UI thread.

## 4. Export Strategy

### PNG Export
- Use `html-to-image` library (fork of dom-to-image, actively maintained)
- Captures any DOM node as PNG via Canvas API
- Works for both SVG-based (D3) and Canvas-based visualizations

### SVG Export
- For Cytoscape.js: use `cy.svg()` built-in method
- For D3.js: serialize the SVG DOM node directly via `XMLSerializer`
- Clean, scalable output

### JSON Export
- Serialize the parser's intermediate JSON representation
- Already part of the architecture

### Print/PDF
- CSS `@media print` stylesheet
- Linear layout of all active visualizations
- Browser's native print-to-PDF

Source: [html-to-image](https://www.npmjs.com/package/html-to-image). Content was rephrased for compliance with licensing restrictions.

## 5. Accessibility Approach

- Cytoscape.js supports ARIA labels on graph elements via extensions
- All interactive elements need `tabindex`, `role`, and `aria-label` attributes
- High-contrast mode: CSS custom properties (variables) for all colors, toggled via a class on `<body>`
- Secondary visual indicators: shapes + patterns alongside colors (not color-only)
- Tabular fallbacks: every graph view should have an equivalent table view showing the same data

## 6. Performance Considerations

Based on research, the performance targets in Req 15 are achievable:

- **Cytoscape.js**: Handles 1000+ nodes at 30+ FPS with ELK layout. For 25-100 requirement nodes, performance will be excellent.
- **D3.js**: SVG rendering is smooth for up to ~5000 elements. Our heatmaps and charts will have far fewer.
- **remark parsing**: Processes large markdown files in milliseconds. A 600-line document will parse in <100ms.
- **Web Workers**: Offload parsing to prevent UI jank during file load.

## 7. Insights from Test Fixtures

### Pipeline Requirements (`pipeline-requirements.md`)

This is a complex, real-world spec document (644 lines, 25 requirements) that exercises many of the parser's edge cases:

1. **Rich dependency annotations**: Multiple requirements use `> **Depends on**: Req N` blockquote syntax
2. **Complex tables**: Pipeline step chain table, artifact persistence table, output directory map, stakeholder acceptance criteria tables
3. **Text-based flow diagrams**: Multiple arrow-notation flows (`COMPILE → .class bytecode → jQAssistant SCAN → Neo4j Graph`) and tree-style flows (`├──[step]──→ output`)
4. **Nested stakeholder stories**: Req 23 contains 7 sub-user-stories with their own acceptance criteria — the parser must handle this nesting
5. **EARS patterns**: Heavy use of WHEN/SHALL, IF/THEN/SHALL, and ubiquitous THE...SHALL patterns
6. **Cross-document references**: References to external docs (doc 00-07), config files, and other requirements
7. **Code blocks**: Bash-style directory trees, pipeline flow diagrams in code fences
8. **Glossary**: Well-structured glossary with bold terms and dash definitions
9. **Priority annotations**: P1-P4 bounded context priorities
10. **Optional requirements**: Req 25 uses SHOULD instead of SHALL

### Training Requirements (`training-requirements.md`)

A moderately complex spec (12 requirements) with different patterns:

1. **Simpler dependency structure**: Fewer cross-requirement dependencies
2. **Role-based user stories**: Stories from 4 different stakeholder roles
3. **Output format requirements**: Video scripts, mind maps, flow diagrams — different artifact types
4. **Traceability requirement**: Req 11 explicitly requires a traceability matrix
5. **Quality standards**: Req 12 defines meta-requirements about the artifacts themselves

### Key parser challenges identified from fixtures

- Handling nested user stories within a single requirement (pipeline Req 23)
- Extracting flow diagrams from both code blocks and inline arrow notation
- Parsing the `> **Depends on**:` blockquote pattern reliably
- Distinguishing between SHALL (mandatory) and SHOULD (recommended) requirements
- Handling tables with emoji/symbol content (✅, ❌)
- Parsing directory tree structures in code blocks

## 8. Recommended Technology Stack Summary

| Layer | Technology | License | Purpose |
|---|---|---|---|
| Build | Vite 6.x | MIT | Fast dev server + static build |
| UI Framework | React 18+ | MIT | Component-based dashboard |
| Language | TypeScript 5.x | Apache 2.0 | Type safety |
| Markdown Parser | unified + remark-parse + remark-gfm | MIT | AST-based markdown parsing |
| Graph Viz | Cytoscape.js 3.x | MIT | Interactive graph/network diagrams |
| Graph Layout | elkjs (via cytoscape-elk) | EPL 2.0 | Layered DAG layout |
| Graph Layout | cytoscape-dagre | MIT | Hierarchical tree layout |
| Charts | D3.js 7.x | ISC | Sankey, heatmap, donut, matrix |
| Tables | TanStack Table 8.x | MIT | Headless sortable/filterable tables |
| Export (PNG) | html-to-image | MIT | DOM-to-PNG capture |
| Testing | Vitest + Testing Library | MIT | Unit + component tests |
| Deployment | GitHub Pages (via Vite build) | — | Static site hosting |

All libraries are open-source with MIT, Apache 2.0, ISC, or EPL 2.0 licenses — satisfying Req 14 AC 1.
