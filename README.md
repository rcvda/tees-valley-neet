# Tees Valley NEET & Re-engagement — a living dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25157242.svg)](https://doi.org/10.5281/zenodo.25157242)

The figures and boundaries behind RCVDA's **NEET & re-engagement** dashboard for the five Tees Valley
local authorities (Darlington, Hartlepool, Middlesbrough, Redcar & Cleveland, Stockton-on-Tees):
16–17 NEET, 16–24 and 18–24 youth claimant demand, schools context, and the re-engagement provision.

This repo is the live source the [`rcvda-neet`](https://github.com/rcvda/rcvda-neet) WordPress plugin
reads over the jsDelivr CDN (`cdn.jsdelivr.net/gh/rcvda/tees-valley-neet@main/…`), with a bundled copy
inside the plugin as a fallback.

## Files

- `data/neet-data.json` — the dashboard payload: `meta`, `neet` (16–17 NEET+NK), `claimant`
  (16–24 and 18–24), `schools` (KS4 destinations, FSM, absence) and `provision` (providers and their
  programmes). GSS codes for each borough are in `meta.gss`.
- `data/geo/tv-boroughs.geojson` — the five Local Authority District boundaries, keyed on the ONS GSS
  code (`LAD26CD`) so the choropleth joins by code, not by name.

## Provenance

- **NEET (16–17)** — DfE *Participation in education, training and NEET* by local authority
  (16–17 NEET and not-known), latest release.
- **Youth claimant demand (16–24, 18–24)** — ONS *Claimant Count* via Nomis, over ONS mid-year
  population, for the headline rates and counts.
- **Schools context** — DfE *KS4 destination measures*, *school census* (FSM-ever) and *pupil absence
  in schools* (persistent and overall absence).
- **Re-engagement provision** — provider programme counts from the FE+ Task Force deck. These are
  **programme counts, not learner numbers**, and are not an open register; they update when the
  providers supply revised figures.
- **Boundaries** — ONS Local Authority Districts (GSS-keyed), Open Government Licence v3.0.

## How it updates

New DfE participation/NEET and ONS claimant releases are folded into `data/neet-data.json` as they
land (there is no weekly runner — these are periodic official releases). jsDelivr caches `main` for up
to ~12h, so the dashboard picks up a change within half a day of a push.

## Licensing

- **Data** (everything under `data/`): Creative Commons Attribution 4.0 International (CC BY 4.0) —
  see `data/LICENSE`. Underlying DfE and ONS source data are Crown copyright, available under the Open
  Government Licence v3.0.
- **Any code** added later (refresh scripts): MIT — see `LICENSE`.

Please cite as in `CITATION.cff`.
