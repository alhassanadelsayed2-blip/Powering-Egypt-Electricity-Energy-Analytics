# Powering Egypt — Egypt Electricity & Energy Analytics (2016–2024)

DEPI (Digital Egypt Pioneers Initiative) graduation project — December 2026.

**Team:** AlHassan Adel Sayed (Team Leader), Romany, Mariam Sayed, Yassin, Shrouk Seddik, Fatma Sayed.
**Supervisor & Mentor:** Eng. Mohamed Ahmed.

An interactive Power BI dashboard (5 pages) plus an ML Scenario Explorer that answers three questions: how much electricity will Egypt consume in 2030, can generation cover it, and will the summer peak cross the limit?

## What is inside this ZIP

| Folder / file | Contents |
| ------------- | -------- |
| `power-bi/` | The Power BI dashboard (`.pbix` and the `.pbip` project folder when available). Open the `.pbix` in Power BI Desktop. |
| `sql/` | `PoweringEgypt_Full_Setup.sql` — one file that creates the `PoweringEgyptDB` database, all 20 tables, loads every CSV and verifies the row counts. `README_SQL.md` explains how to run it. The original Python loader (`PoweringEgypt_Import_CSV_to_SQL.py`) and its import log are included too. |
| `data/` | The 20 cleaned CSVs the project runs on, plus `MANIFEST.csv`, which inventories every file (rows, columns, grain, candidate key). |
| `ml-scenario-explorer/` | The ML Scenario Explorer (`powering_egypt_themed_final.html`, by Yassin and Mariam). Open it in any browser — no server needed. |
| `docs/` | `Powering_Egypt_Dashboard_Implementation_Specification.pdf` — the dashboard build specification. |

## How to run it

1. **Dashboard:** open the `.pbix` in Power BI Desktop.
2. **Database (to rebuild it):** in SQL Server Management Studio, run `sql/PoweringEgypt_Full_Setup.sql` — change `@DataFolder` at the top to the folder holding the CSVs first. Requires SQL Server 2017+. Or run the Python loader instead.
3. **Scenario Explorer:** open the `.html` file in a browser and move the heat slider or change the year.

## Data

17 datasets from 20 documented sources (IRENA, ERA5-Land reanalysis and others), covering 2016–2024. The data model is a Galaxy schema (fact constellation) modelled in Power BI, with four shared dimensions (Dim_Date, Dim_Year, Dim_Month, Dim_Energy_Source) plus a MANIFEST table and a DAX measures table; SQL Server is storage only (see the documentation). Two honest notes: monthly consumption is modelled, not measured, and the 2024 renewable generation series is partial (hydro + solar PV only).

## Links

- Live dashboard (Power BI Service): https://app.powerbi.com/groups/me/reports/9fbb287c-85a5-4c4f-a43b-c044b74daf56/bd29d0bf5e25efe87986?experience=power-bi
- Portfolio: https://hassan-data-portfolio.vercel.app/
- GitHub: https://github.com/alhassanadelsayed2-blip/Powering-Egypt-Electricity-Energy-Analytics
