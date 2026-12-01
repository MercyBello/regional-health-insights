# Weekly log

## Week 1: 1 Dec 2026

### Done
- Set up the repository structure (`data/raw`, `data/clean`, `notebooks`, `docs`, `project`).
- Wrote project rules in `CLAUDE.md` (public non-identifiable data only, no secrets in code, commented Python with tests).
- Started the AI-assist log and the reviewer feedback log.
- Rewrote the README with the research question, target users, planned stages and a data sources section.

### This week
- Shortlist health outcome indicators for Yorkshire & Humber local authorities from OHID Fingertips (e.g. healthy life expectancy, premature mortality).
- Get the deprivation data (English Indices of Deprivation) and ONS population estimates.
- Choose a consistent geography (local authority or ICB sub-location) and check for boundary changes.
- Write the first data-cleaning functions and their tests.

### Risks
- Geography boundary changes may make datasets hard to join.
- Small numbers may be suppressed in some indicators, which leaves gaps.
- Scope creep: the four planned stages are a lot, so the research question comes first.

### Feedback needed from reviewers
- Is the research question specific enough to answer with public data?
- Which health outcome measure would be most useful to ICB and council public health teams?

### Progress %
5%
