# Project rules: Population Health Insights Hub

These rules apply to all work in this repository, by people or AI assistants.

## Data
- Use only public, non-identifiable UK data, for example OHID Fingertips, ONS, NHS England statistics and GOV.UK.
- Never use personal or patient-level data, and never add it to this repo.
- Keep raw downloads in `data/raw/` unchanged. Write cleaned outputs to `data/clean/`.
- Record every source and its licence in the "Data sources and licences" section of `README.md`.

## Secrets
- Never put passwords, API keys or tokens in code, notebooks or docs.
- Store them in a `.env` file (already ignored by Git) and load them at runtime, e.g. with `python-dotenv`.
- Clear notebook outputs that might show secrets before committing.

## Code
- Write clear, commented Python.
- Add simple tests (pytest) for every data-cleaning function.

## Working style
- Explain every change in plain English before making it.
- Log significant AI-assisted work in `docs/ai-assist-log.md`.
