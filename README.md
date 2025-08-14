# NIW EWS Toolkit — dbt+DuckDB (Medallion Demo)

A reproducible, vendor-neutral demo of a **K–12 Early Warning System (EWS) 360** built on a **Modern Data Stack** using **dbt + DuckDB** (for local reproducibility).  
The same modeling pattern maps to **Databricks + Delta** in production. This repo also includes a draft **Statement of Proposed Endeavor (SPE)** aligned to EB2-NIW RFE requirements.

## Goals
- Show a **Medallion architecture** (bronze/silver/gold) for **attendance, behavior, grades, assessments, enrollment, calendar**.
- Provide **dbt data contracts & tests** to enforce Ed-Fi/CEDS-aligned schemas.
- Compute transparent **EWS features** and a **composite risk score** (gold).
- Document **governance for AI/LLM & agents** (PII handling, lineage, auditability).
- Be 100% **open & vendor-neutral**; quick to run on any laptop via DuckDB.

## Quickstart
1) Install Python & dbt-duckdb:
```bash
pip install dbt-duckdb==1.8.2 duckdb==1.0.0
```
2) Copy `profiles.yml` to your local `~/.dbt/profiles.yml` (or set `DBT_PROFILES_DIR` to this repo folder).
3) Seed + run + test:
```bash
dbt deps || true
dbt seed
dbt run
dbt test
```
4) Explore results in `data/niw_ews.duckdb` (DuckDB file) or plug into a BI tool.

## Project Layout
- `spe/` – Draft Statement of Proposed Endeavor (markdown).
- `models/` – dbt models grouped by medallion layers:
  - `staging/` → **bronze**
  - `intermediate/` → **silver**
  - `marts/` → **gold** (EWS & reporting)
- `seeds/` – synthetic CSVs for a minimal K–12 dataset.
- `macros/` – helpers (code-to-standard mapping, KPI macros).
- `docs/` – governance & playbooks (LLM/agents, privacy, FERPA-aware hints).
- `ops/` – convenience scripts/configs (docker-compose stub, Makefile).
- `profiles.yml` – example DuckDB profile (copy to `~/.dbt/`).

## Notes
- This demo uses **DuckDB** for portability; production target is **Databricks + Delta Lake** with the same dbt code (minor config changes).
- All artifacts are **MIT licensed** and intended for **nationwide reuse** (train-the-trainer friendly).
