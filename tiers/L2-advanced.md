# L2 — Advanced

**Goal:** Anomaly detection with experiment tracking.

**Prerequisites:** All L1 checkboxes complete.

## Acceptance Criteria

- [ ] Anomaly detection: isolation forest + autoencoder (PyTorch or alternative) ensemble
- [ ] Detect: deep quakes in shallow zones, high magnitude with low felt, unusual station patterns
- [ ] MLflow (or alternative) experiment tracking: ≥3 experiments with different architectures/hyperparameters
- [ ] SHAP explanations for anomaly predictions (why is this event unusual?)
- [ ] Anomaly injection evaluation: insert known synthetic anomalies, measure detection rate
- [ ] Serving endpoint matching `contracts/ml-contract.yaml` POST /detect/anomaly
- [ ] At least 10 tests total (including anomaly detection, autoencoder, SHAP)
- [ ] `DECISIONS.md` updated: autoencoder architecture, anomaly definition, experiment tracking choice

## What do I need from other repos?

Backend recommended (serving endpoint integrates with backend API).
