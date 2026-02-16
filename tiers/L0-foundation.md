# L0 — Foundation

**Goal:** Train a PAGER alert level classifier (green/yellow/orange/red) from USGS earthquake features.

## Acceptance Criteria

- [ ] Training data fetched from USGS API (handle 20k query limit via date-range pagination)
- [ ] Data filtered to events WHERE alert_level IS NOT NULL (document training set size in notebook)
- [ ] Feature engineering: at least 10 features derived from raw USGS fields
- [ ] Class imbalance handled explicitly (document strategy: SMOTE, class weights, or undersampling)
- [ ] Train/test split: 80/20, stratified by alert level. If any class has <20 test samples, use stratified 5-fold CV as primary evaluation
- [ ] Model trained: XGBoost or RandomForest (or alternative — document choice), ≥3 hyperparameter configurations compared
- [ ] Evaluation: accuracy, precision, recall, F1 per class, confusion matrix
- [ ] Feature importance plot (top 10 features) + at least basic SHAP analysis
- [ ] Cross-validation: 5-fold stratified, reported mean ± std
- [ ] Notebook: complete EDA → feature engineering → training → evaluation flow
- [ ] Baseline comparison: beat "always predict green" baseline by ≥15% macro-F1 (baseline ~25%, target ≥40%), AND achieve ≥0.50 weighted-F1
- [ ] Error handling: graceful handling of USGS API failures and empty/malformed responses
- [ ] At least 3 tests (feature engineering, data loading, model prediction shape)
- [ ] `DECISIONS.md` documents: model choice, class imbalance strategy, feature selection rationale, NULL filtering rationale

## What do I need from other repos?

Nothing. Fetch training data directly from USGS API.

## Open-ended (for differentiation)

Feature engineering creativity, model selection, evaluation depth, visualization quality — these distinguish candidates. Two people completing L0 should have very different notebooks.
