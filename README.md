# ForensiFuse — Confidence-Calibrated Cross-Tool Digital Evidence Corroboration

**ForensiFuse** is a Next.js (App Router) + TypeScript web application for cross-tool digital evidence ingestion, association analysis, redundancy-aware evidence fusion, mismatch auditing, and probability calibration.

## Features

- **Overview Dashboard**: Live KPIs and Recharts visualizations computed directly from the active investigation state.
- **Evidence Ingestion**:
  - Drag-and-drop and file upload for **Standard Schema** (`JSON`, `JSONL`, `CSV`), **Sysmon JSONL** (flat and nested `Event.System` / `Event.EventData`, prioritizing `SHA-256`), and **Volatility 3 JSON** (`pslist`, `psscan`, `pstree`, `netscan`, `netstat`, `malfind`).
  - **Append mode**, raw paste importer, complete **Manual Evidence Entry** form (all schema fields), and per-row deletion.
  - Downloadable read-only **Windows Live Evidence Collector** (`public/scripts/collect-windows-evidence.ps1`) capturing running processes, SHA-256 executable hashes, active TCP connections, and recent Sysmon Operational events into a `.jsonl` file.
- **Association Engine**: Four case-local, host-scoped grouping rules (`image_path`, `content_hash`, `transitive_path_hash`, and `actor_guid` control) with Union-Find connected components and mixed-GUID diagnostics.
- **Evidence Fusion Engine**: Geometric redundancy discounting (`w_i = delta^r_i`), supporting vs. refuting totals, explainable per-record trace, and side-by-side comparators (Naive, Max/group, ESS, Grouped/Ungrouped Dempster, Global Yager).
- **Mismatch Review**: Conservative attribute comparator (Hash `0.4`, Owner `0.3`, Timestamp `0.2`) with differing-instance guard and optional shrinkage (`rho_max`).
- **Calibration & Evaluation**: Deterministic synthetic generators A and B with 60/20/20 dev/cal/test split, L2 logistic calibration, Brier score, ECE, Log-loss, ROC-AUC, and reliability diagrams.
- **Settings**: Configurable investigation metadata, association rule, POSIX path sensitivity, `delta`, `rho_max`, bias `b`, execution mode (client-side local TS or `POST /api/analyze`), `sessionStorage` save/restore toggle, synthetic evaluation defaults, and PDF report options.
- **Investigation Reports**: Multi-page PDF export (`jsPDF`) with optional mismatch flags and evidence trace, plus normalized JSON and association CSV exports.

## Architecture

- `app/` — Next.js App Router UI (`page.tsx`) and stateless API routes (`/api/analyze`, `/api/synthetic`)
- `components/` — Modular client views (`Sidebar`, `OverviewDashboard`, `IngestionModule`, `AssociationModule`, `FusionModule`, `CalibrationModule`, `MismatchModule`, `ReportsModule`, `MethodologyModule`, `SettingsModule`)
- `lib/` — Pure TypeScript engines (`parsers/`, `association/`, `fusion/`, `mismatch/`, `synthetic/`, `calibration/`, `metrics/`)
- `public/scripts/` — Downloadable read-only Windows collector script (`collect-windows-evidence.ps1`)
- `types/` — Shared TypeScript interfaces (`forensifuse.ts`)
- `data/` — Built-in demonstration investigation (`sampleInvestigation.ts`)
- `tests/` — Vitest unit tests (`forensifuse.test.ts`)

## Local Development

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Testing & Verification

```bash
npx tsc --noEmit
npx vitest run
npm run lint
npm run build
```

## Collecting Live Windows Artifacts

Download `collect-windows-evidence.ps1` from the **Evidence Ingestion** page (or `public/scripts/collect-windows-evidence.ps1`) and run it on the affected Windows host (Administrator recommended for full paths, owners, and Sysmon logs):

```powershell
powershell -ExecutionPolicy Bypass -File .\collect-windows-evidence.ps1
```

Upload the generated `.jsonl` file in **Evidence Ingestion → Standard Schema**.

## Environment Variables

No environment variables or secrets are required.

## Vercel Deployment

1. Import `https://github.com/Harshhinii/Projectwork1` in [Vercel](https://vercel.com/new).
2. Framework preset: **Next.js** (keep build command `npm run build` and output directory `.next`).
3. Leave Environment Variables empty and click **Deploy**.
