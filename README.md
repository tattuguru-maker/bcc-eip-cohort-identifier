# BCC EIP — Cohort Identification System

**Birmingham City Council Early Intervention & Prevention**

A data-driven system for identifying low-volume, high-value cohorts for proactive prevention interventions. Goes beyond Excel/Power BI with a visual rule builder, schema mapping with source lineage, versioned criteria sets, and reproducible cohort runs.

## Features

- **Data Source Ingestion** — Upload CSV files with automatic column type detection and configurable schema mapping
- **Input Matrix** — Unified view of all ingested data with search, filtering, and CSV export
- **Visual Criteria Builder** — Nested boolean logic (AND/OR), 14 operators, named and versioned criteria sets
- **Cohort Run Engine** — Execute criteria against the matrix, auto-detect name/contact fields
- **Run Persistence** — Each run stored with criteria version, timestamp, input snapshot metadata, and unique run ID
- **CSV Export** — Export cohort results and compact data dictionary
- **API Feed** — Read-only JSON endpoint (CORS-enabled) for downstream tools

## Tech Stack

- **Next.js 16** (App Router)
- **React 19**
- **TypeScript**
- **Tailwind CSS 4**
- **Lucide React** (icons)

## Getting Started

```bash
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) to access the dashboard.

## Project Structure

```
src/
├── app/
│   ├── page.tsx              # Dashboard
│   ├── sources/page.tsx      # Data source management
│   ├── matrix/page.tsx       # Input matrix view
│   ├── criteria/page.tsx     # Criteria builder
│   ├── runs/page.tsx         # Cohort runs & results
│   ├── feed/page.tsx         # API feed documentation
│   └── api/feed/route.ts     # REST API endpoint
├── components/eip/
│   ├── sidebar.tsx           # Navigation sidebar
│   └── rule-builder.tsx      # Visual rule builder component
└── lib/eip/
    ├── types.ts              # TypeScript type definitions
    ├── context.tsx            # React context provider
    ├── storage.ts             # localStorage persistence
    ├── csv.ts                 # CSV parsing and export
    └── engine.ts              # Criteria evaluation engine
```

## Workflow

1. **Upload Data Sources** → Import CSV files from council data systems
2. **Review Input Matrix** → Unified view with schema mapping and lineage
3. **Define Criteria** → Build boolean rules and threshold filters
4. **Run Identification** → Execute criteria to produce actionable cohort lists
5. **Export & Integrate** → CSV export or JSON API feed for downstream tools
