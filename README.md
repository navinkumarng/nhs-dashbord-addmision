# NHS Hospital Admissions — Spikes & Younger-Age Dominance

An interactive dashboard analysing nine years of NHS England Hospital Episode Statistics (2015/16 – 2023/24) at the ICD-10 code-block level.

### [▶ Open the live dashboard](https://navinkumarng.github.io/nhs-dashbord-addmision/)

[![NHS admissions dashboard: headline figures and filters](screenshots/overview.jpg)](https://navinkumarng.github.io/nhs-dashbord-addmision/)

> **Research question.** Which diagnosis categories show *unexpected spikes* in emergency admissions? Are there diagnoses where *younger age groups (0–24)* dominate unexpectedly?

## What it shows

- **131.74M admissions**, of which 52.17M were emergencies, across 238 diagnosis categories in 22 ICD-10 chapters
- **502 anomalies** flagged where the emergency-admission spike score is |z| ≥ 1.5
- **218 diagnoses** where the 0–24 age band is unexpectedly dominant (z ≥ 1.0)

Six tabs: **Hierarchy** (drillable treemap), **Anomaly detector**, **Age distribution**, **Patient flow** (Sankey), **Multi-variable** (parallel coordinates) and **Overview** (animated bubble scatter). The year range, chapter, age band and admission type filters update every chart instantly.

[![Drillable treemap of admissions coloured by emergency rate](screenshots/treemap.jpg)](https://navinkumarng.github.io/nhs-dashbord-addmision/)

## Files

| File | What it is |
| --- | --- |
| `nhs_dashboard.html` | The whole dashboard in one self-contained file. Open it in any modern browser; charts use Plotly.js from a CDN. |
| `index.html` | Sends visitors of the live link straight to the dashboard. |

GitHub shows `.html` files as source code, so use the live link above to view the dashboard.

## Source code

The Python data pipeline that builds this file is in [Research-Methods-Data-Visualization](https://github.com/navinkumarng/Research-Methods-Data-Visualization): loading the yearly NHS workbooks, ICD-10 chapter mapping, feature engineering, spike detection and the HTML build.

Built with Python, Pandas and Plotly.js.
