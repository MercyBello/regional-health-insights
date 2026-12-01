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
