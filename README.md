# Wildfire-Exposure-of-California-Transmission-Infrastructure
Screening-Level Spatial Analysis

This repository implements a **screening-level spatial exposure analysis** of publicly available (and incomplete by design) California **≥115 kV** transmission line geometries against:

- **CAL FIRE Fire Hazard Severity Zones (FHSZ)** (modeled hazard classifications)
- **CAL FIRE FRAP historical fire perimeters** (observed occurrence polygons)

The core outputs quantify (in kilometers) where transmission geometry overlaps:

- **FHSZ hazard classes**
- **historical fire perimeters**
- **joint exposure** (segments intersecting both **Very High** FHSZ and the historical fire footprint)

The goal is not to predict fires, assess grid reliability, or estimate damages. Instead, the project organizes fragmented public datasets into a clear, reproducible spatial framework that highlights where exposure persistently accumulates and where deeper engineering, planning, or policy analysis may be most warranted.

## Scope & Design

This project is intentionally descriptive and retrospective, rather than predictive. All spatial overlap is treated strictly as exposure, not risk, vulnerability, or likelihood of failure.

Core design principles:
* Exposure ≠ risk ≠ failure: Spatial overlap indicates co-location only. It does not imply causality, probability, or operational outcome.
* Public data only: No confidential system maps, asset-condition data, mitigation measures, or reliability metrics are used.
* Scope discipline over completeness: Where public data cannot support defensible inference, questions are left unanswered rather than filled with assumptions.

Within these constraints, the analysis focuses on identifying where wildfire hazard and historical fire occurrence repeatedly intersect transmission infrastructure, how concentrated that exposure is, and whether joint exposure is diffuse or localized across the system.

The project does not attempt to estimate ignition probability, fire spread, vegetation conditions, protection systems, outage likelihood, or economic consequences.

## Data Sources

All analysis relies exclusively on publicly available, authoritative datasets published by state and federal agencies:

* CAL FIRE Fire Hazard Severity Zones (FHSZ)
Statewide hazard classification maps (LRA + SRA) representing modeled wildfire hazard based on fire behavior, fuels, and environmental conditions. These are treated as institutional hazard designations, not probabilistic risk estimates.

* CAL FIRE Fire and Resource Assessment Program (FRAP) Fire Perimeters
Historical fire perimeter polygons indicating where fires have occurred. These indicate occurrence, not infrastructure damage or operational impact.

* High-Voltage Transmission Line Geometry (Federal / HIFLD sources)
Publicly released geometries representing ≥115 kV transmission infrastructure. Coverage is incomplete by design and treated as indicative rather than exhaustive.

No attempt is made to infer missing assets, reconstruct confidential system maps, or replace undisclosed infrastructure with assumptions.

## Repository Structure
```
Wildfire-Exposure-of-California-Transmission-Infrastructure/
|--- .gitignore
|--- LICENSE
|--- README.md
|--- requirements.txt
|--- data/
|    |--- .gitkeep
|--- docs/
|    |--- index.html
|    |--- tiles/
|         |--- exposure.pmtiles
|         |--- joint.pmtiles
|         |--- tx.pmtiles
|--- map/
|    |--- config.json
|    |--- docker-compose.yml
|    |--- sql/
|    |    |--- create_map_layers.sql
|    |--- scripts/
|    |    |--- map_01_export_layers.py
|    |    |--- map_02_build_tiles.sh
|    |    |--- map_03_serve_local.sh
|    |--- web/
|         |--- index.html
|--- notebooks/
|    |--- 01_ingest_fire_hazard_severity_zones.ipynb
|    |--- 02_ingest_fire_perimeters.ipynb
|    |--- 03_ingest_transmission_lines.ipynb
|    |--- 04_compute_transmission_and_fhsz_exposure.ipynb
|    |--- 05_compute_transmission_and_historical_fire_exposure.ipynb
|    |--- 06_compute_joint_exposure.ipynb
|    |--- 07_results_synthesis.ipynb
|--- outputs/
|    |--- figures/
|    |    |--- fig_exposure_funnel.png
|    |    |--- fig_fhsz_overlap_by_class.png
|    |    |--- fig_joint_exposure_pareto.png
|    |--- tables/
|         |--- report_exec_summary.csv
|         |--- report_overlap_by_hazard_class.csv
|         |--- report_top25_joint_exposure_lines.csv
|         |--- tx_joint_exposure_by_line.csv
|         |--- tx_joint_exposure_summary.csv
|         |--- tx_joint_exposure_top25_lines.csv
|         |--- tx_length_by_fhsz_class.csv
|         |--- tx_overlap_any_fire_by_line.csv
|         |--- tx_overlap_any_fire_total.csv
|         |--- tx_overlap_fhsz_by_line.csv
```

## Analytical Pipeline

The notebooks implement a database-centered pipeline where expensive spatial intersections are computed once in **PostGIS** and then reused for reporting and mapping.

### Ingestion & canonicalization

- `01_ingest_fire_hazard_severity_zones.ipynb`: ingest FHSZ (LRA + SRA), standardize hazard classes, write canonical hazard tables.
- `02_ingest_fire_perimeters.ipynb`: ingest FRAP fire perimeters, apply temporal filters/standardization, write canonical fire tables.
- `03_ingest_transmission_lines.ipynb`: ingest public transmission geometry, filter to ≥115 kV, validate geometry and compute lengths, write canonical transmission tables.

### Exposure computation

- `04_compute_transmission_and_fhsz_exposure.ipynb`: compute per-line (and segment) overlap with FHSZ hazard classes.
- `05_compute_transmission_and_historical_fire_exposure.ipynb`: compute per-line (and segment) overlap with historical fire perimeters.
- `06_compute_joint_exposure.ipynb`: combine cached exposures to compute **joint exposure** (Very High FHSZ ∩ historical fire footprint).

### Synthesis & visualization

- `07_results_synthesis.ipynb`: generate report-ready tables and figures from cached exposure results.

---

## Outputs & Figures

This repo includes pre-built, report-facing artifacts:

- **Three flagship figures** in `outputs/figures/`:
  - `fig_exposure_funnel.png`
  - `fig_fhsz_overlap_by_class.png`
  - `fig_joint_exposure_pareto.png`
- **One interactive map** (see below)
- **CSV tables designed for reporting** in `outputs/tables/` (executive summary, overlap summaries, and ranked line-level extracts)

Figures are designed to be **report-grade and policy-readable**: legible, conservative, and interpretable without needing to read the code.

---

## Interactive Map

The map is a communication layer for **visual inspection**, **exploration**, and **sharing**. It is not the analysis engine.

Two viewing modes are included:

- **Static site (recommended for sharing)**: `docs/index.html` uses **PMTiles** from `docs/tiles/` (intended for GitHub Pages or any static host).
- **Local tileserver (development)**: `map/web/index.html` is configured to read vector tiles served by **TileServer-GL** (`map/docker-compose.yml`) from MBTiles under `map/tiles/`.

If you are rebuilding map artifacts from PostGIS, the map-specific SQL for generating map-ready tables lives at `map/sql/create_map_layers.sql`.
---

## Execution Notes

This project is designed for transparent, defensible analysis—not plug-and-play reuse.

- **Dependencies**: Python environment from `requirements.txt`
- **Database**: PostGIS is required for the core spatial computation
- **Inputs**: Raw datasets are not committed; see ingestion notebooks for expected sources and formats

If running locally, set PostGIS connection settings via environment variables (or a `.env` file in the repo root): `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`.

```
python -m venv .venv
source .venv/bin/activate        # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
jupyter lab
```

## Closing Note

This project is a focused, public-data analytics exercise. Its contribution is not predictive power, but a reproducible way to see **where wildfire exposure repeatedly co-locates with transmission infrastructure** and where deeper planning/engineering questions may be most warranted.
