# Project brief: Phase 1

**Population Health Insights Hub** · Weeks 1-7 (30 Nov 2026 - 17 Jan 2027) · Author: Mercy Bello · Draft, 2 Dec 2026

## 1. Audience and reviewers
- **For:** analysts and decision-makers in NHS Integrated Care Boards (ICBs) and council public health teams in Yorkshire & Humber.
- **Reviewers:** NHS and public health analysts, the NHS-R Community, and health/data contacts on LinkedIn.

## 2. The question in plain words
**Why do some Yorkshire & Humber areas have worse health than their deprivation predicts?**
Deprivation explains much of the variation in health. This project finds the areas that sit well above or below the expected level, so local teams know where to look more closely.

## 3. Questions to answer
1. Which local authorities do better or worse than expected, given their level of deprivation?
2. Which health outcomes (e.g. healthy life expectancy, premature mortality) show the biggest gaps between expected and actual?
3. How have these gaps changed over time?
4. Are the same areas which are consistently above or below expected across several outcomes, or does it vary by outcome?
5. How do the gaps differ between the region's ICB areas?

## 4. Success measures
- A working Power BI dashboard with four pages: Overview, Trends, Map and Inequalities.
- An expected-vs-actual measure for each area and outcome, based on a simple regression on deprivation score, with the method documented.
- Data-quality checks (missing values, suppressed values, geography codes) in tested Python cleaning functions.
- Findings written as numbers (e.g. "Area X's healthy life expectancy is N years below expected").
- Written feedback from at least one real reviewer, logged in `docs/feedback.md`.

## 5. Data and constraints
- **Sources:** OHID Fingertips (health outcomes), ONS mid-year population estimates, English Indices of Deprivation 2025 (published 30 Oct 2025; latest corrected files, upper-tier local authority summaries), ONS Open Geography boundaries.
- Public, non-identifiable, aggregate data only, under the Open Government Licence v3.0.
- **Suppressed small numbers:** some indicators are hidden for small areas, which leaves gaps. Phase 1 works at local authority level to reduce this.
- **Boundary changes:** North Yorkshire's districts merged into one unitary authority in April 2023, so older data must be aggregated to current boundaries.
- **ICB boundaries:** no mergers affect our three ICBs. From April 2027, Craven moves from West Yorkshire ICB to Humber and North Yorkshire ICB. This doesn't affect council-level analysis.
- **Geography:** 15 upper-tier councils (to be checked against the deprivation file when downloaded).

## 6. Out of scope
- Patient-level or any personal data.
- Causal claims: the project describes associations, not causes.
- Areas outside Yorkshire & Humber (England figures used only as a benchmark).
- The AI assistant (Phase 2).

## 7. Timeline
| Week | Dates | Focus |
|------|-------|-------|
| 1 | 30 Nov - 6 Dec | Repo setup, project brief, shortlist indicators |
| 2 | 7 - 13 Dec | Download raw data; write and test cleaning functions |
| 3 | 14 - 20 Dec | Join datasets; build the expected-vs-actual model |
| 4 | 21 - 27 Dec | Power BI data model; Overview page (reduced hours over Christmas) |
| 5 | 28 Dec - 3 Jan | Trends and Map pages |
| 6 | 4 - 10 Jan | Inequalities page; write findings; send to reviewers |
| 7 | 11 - 17 Jan | Act on feedback; finalise; **PL-300 exam** (to be booked in week 6) |

## 8. Risks and mitigations
| Risk | Mitigation |
|------|------------|
| Datasets don't join because of boundary changes | Use current local authority codes and ONS lookup files; test that joins give no gaps |
| Suppressed values leave gaps | Work at local authority level; flag gaps clearly on the dashboard rather than filling them |
| Model is over-interpreted as causal | State the limitations on every page; use "associated with", not "caused by" |
| Christmas break and exam revision reduce time | Keep the dashboard to four pages; protect week 7 for the exam and polishing |
| Little or slow reviewer feedback | Share the draft in week 6; contact several reviewers at once |