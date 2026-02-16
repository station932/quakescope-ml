# L1 — Intermediate

**Goal:** Early magnitude estimation from partial station data, with a serving endpoint.

**Prerequisites:** All L0 checkboxes complete.

## Acceptance Criteria

- [ ] Regression model: predict final reviewed magnitude from partial station data (nst, gap, rms, dmin, depth, location)
- [ ] Training data: events with `review_status = 'reviewed'` (ground truth magnitudes)
- [ ] Evaluation on `automatic → reviewed` pairs where magnitude changed
- [ ] FastAPI (or alternative) serving endpoint matching `contracts/ml-contract.yaml` POST /predict/magnitude
- [ ] Response includes predicted magnitude + confidence interval
- [ ] At least 6 tests total (L0 tests + regression evaluation, serving endpoint)
- [ ] `DECISIONS.md` updated: regression approach, feature selection, serving framework choice

## What do I need from other repos?

Nothing. Fetch data directly from USGS API.
