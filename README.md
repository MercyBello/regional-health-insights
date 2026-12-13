# Population Health Insights Hub

An open research project into regional health inequalities in Yorkshire & Humber, built entirely on public, non-identifiable UK data. It is also a reusable health analytics and AI assistant hub that NHS Integrated Care Boards (ICBs) and council public health teams can adapt for their own areas.

## Research question

**Why do some Yorkshire & Humber areas have worse health than their deprivation predicts?**

The project compares health outcomes with deprivation levels to find areas that do better or worse than expected, then looks for factors that might explain the gap.

## Target users

- Analysts in NHS Integrated Care Boards (ICBs)
- Public health intelligence teams in local councils
- Directors of Public Health and commissioners who need clear, evidence-based briefings
- Students and researchers interested in health inequalities

## Planned stages

1. **Power BI dashboard:** interactive view of health outcomes against deprivation for Yorkshire & Humber areas.
2. **Microsoft 365 Copilot readiness:** structure data, documents and metadata so the work can be used safely with Microsoft 365 Copilot.
3. **AI assistant:** a question-answering assistant that explains the findings in plain English, grounded in the project's public data.
4. **Automated briefing:** a regularly generated summary of key changes for public health teams.

## Repository structure

| Folder | Contents |
|--------|----------|
| `data/raw/` | Original downloaded data, never edited |
| `data/clean/` | Cleaned, analysis-ready data |
| `notebooks/` | Jupyter notebooks for exploration and analysis |
| `docs/` | AI-assist log and reviewer feedback |
| `project/` | Weekly progress log |

## Data sources and licences

Only public, non-identifiable data is used. No personal or patient-level data is collected or stored.

| Source | Publisher | What it provides | Licence |
|--------|-----------|------------------|---------|
| [Fingertips](https://fingertips.phe.org.uk/) | Office for Health Improvement and Disparities (OHID) | Public health indicators by area | Open Government Licence v3.0 (to confirm per dataset) |
| [ONS](https://www.ons.gov.uk/) | Office for National Statistics | Population estimates, geography lookups | Open Government Licence v3.0 (to confirm per dataset) |
| [NHS England statistics](https://www.england.nhs.uk/statistics/) | NHS England | NHS activity and performance statistics | Open Government Licence v3.0 (to confirm per dataset) |
| [GOV.UK](https://www.gov.uk/) | UK government departments | English Indices of Deprivation and other official statistics | Open Government Licence v3.0 (to confirm per dataset) |

Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

Each dataset added to `data/raw/` should be listed here with its download date and source URL.

## Licence

The code in this repository is released under the MIT Licence (see [LICENSE](LICENSE)). Data remains under its original licence, as listed above.
# Data

Raw files are not stored in this repo (the largest is 210 MB). Download them into `data/raw/` using the steps below.

## 1. OHID Fingertips: Public Health Outcomes Framework
- **Where:** fingertips.phe.org.uk → Public Health Outcomes Framework → Data view: Download → Profile
- **Settings:** Area type: Counties & UAs; Geography version: Counties & UAs (from Apr 2023); Group: Yorkshire and the Humber region
- **Downloaded:** 13 Dec 2026

| Saved as | Original name | What it is |
|---|---|---|
| `fingertips_phof_england.csv` | `indicators-CountiesUAsfromApr2023.data.csv` | All 153 upper-tier councils in England (210 MB) |
| `fingertips_phof_yorkshire_humber.csv` | `indicators-CountiesUAsfromApr2023.data.csv` | The 15 Yorkshire and the Humber councils (34.7 MB) |
| `fingertips_phof_definitions.csv` | `PublicHealthOutcomesFramework.metadata.csv` | Indicator definitions (1.4 MB) |

- **Licence:** Open Government Licence v3.0
- **Cite as:** Office for Health Improvement & Disparities. Public Health Profiles. 2026. https://fingertips.phe.org.uk © Crown copyright 2026
- **Note:** Fingertips is being replaced by a new public health data service; check before future refreshes.
- **Indicators used:** see `indicator_list.md`

## 2. English Indices of Deprivation 2025
- **Where:** gov.uk → "English indices of deprivation 2025"
- **Published:** 30 Oct 2025; File 11 reissued 17 Nov 2025 (v2, corrects an ONS look-up error)
- **Downloaded:** 12 Dec 2026

| File | What it is |
|---|---|
| File 11 (upper tier, v2) | Summary measures for 153 upper-tier councils |
| File 13 | Summary measures for 42 ICBs (2025 boundaries) |

- **Licence:** Open Government Licence v3.0
- **Cite as:** Ministry of Housing, Communities and Local Government. English Indices of Deprivation 2025.

## Data issues noted
- File 11 and File 13 column names have trailing spaces (e.g. `IMD - Average rank `). To be trimmed during cleaning.
- File 13 notes contain a copy error (says "3793 BUAs"); the data covers 42 ICBs.
- File 13 uses 2025 ICB boundaries. Some ICBs elsewhere merged in April 2026; the three Yorkshire and the Humber ICBs did not.
- The IMD includes a Health domain (13.5%), so using it to predict health is partly circular. The Income domain is used as a check.