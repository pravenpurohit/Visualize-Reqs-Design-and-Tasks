# Visualize Reqs, Design & Tasks

A standalone, open-source, browser-based tool for visualizing Kiro spec documents (`requirements.md`, `design.md`, `tasks.md`) as interactive diagrams.

## What It Does

Parses structured markdown spec documents and generates multiple visual representations:

- Requirement Dependency Graphs
- Stakeholder-to-Requirement Maps
- Data Flow Diagrams (auto-extracted from text-based flow descriptions)
- Acceptance Criteria Heatmaps
- Task Trees with Progress
- Requirement-to-Task Traceability (Sankey diagrams)
- Interactive Tables (sortable, filterable, color-coded)
- Design Component Diagrams
- EARS Pattern Analysis
- Glossary Cross-References

## Quick Start

npm install
npm run dev

Open http://localhost:5173 and drag-and-drop any .md spec file.

## Test Fixtures

The test-fixtures/ directory contains a real-world 644-line requirements document (pipeline-requirements.md) with 25 requirements, stakeholder stories, data flow diagrams, tables, and glossary.

## Tech Stack

- All open-source (MIT/Apache 2.0/BSD/ISC licenses only)
- Runs entirely in the browser, no backend server required
- Deployable as a static site on GitHub Pages

## Status

Under development. Requirements phase complete, design phase next.

## License

MIT
