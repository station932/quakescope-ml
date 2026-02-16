# QuakeScope ML

Machine learning models for earthquake impact prediction, magnitude estimation, and anomaly detection.

## What is this?

This repo is a **portfolio project template** from [Encourage](https://encourage.dev). It defines what to build, not how. You write all model code from scratch.

**Target roles:** ML Engineer, Data Scientist

## Prerequisites

- Python 3.12
- Jupyter Notebook or VS Code with Jupyter extension (for EDA notebook)

**Note:** This repo assumes familiarity with scikit-learn, classification metrics, and ML workflow (train/test split, cross-validation, evaluation). If you're new to ML, consider starting with the Frontend or Backend repo first.

## Quick Start

Fork this repo, then build your ML pipeline:

```bash
cp .env.example .env                          # Windows CMD: copy .env.example .env
# Set up your project, fetch training data from USGS (no account, no key)
# Filter to alert_level IS NOT NULL → ~8k events for 2010-2024
# Train, evaluate, serve
```

## Recommended Tech

| Category | Recommended | Alternatives |
|----------|------------|--------------|
| Language | Python 3.12 | — (Python is standard for ML) |
| Classical ML | scikit-learn + XGBoost | LightGBM, CatBoost |
| Deep learning (L2+) | PyTorch | TensorFlow, JAX |
| Experiment tracking (L2+) | MLflow | Weights & Biases, Neptune, DVC |
| Model serving (L1+) | FastAPI | BentoML, Seldon, TorchServe |
| Explainability | SHAP | LIME, Captum |

Document your technology choices in `DECISIONS.md`.

## Tier Progression

Tiers are **sequential** — complete ALL checkboxes in L0 before starting L1. No skipping.

| Tier | What you build | Key skills |
|------|---------------|------------|
| L0 | PAGER alert classifier (4-class, imbalanced). Notebook + CLI. | Feature engineering, class imbalance, evaluation |
| L1 | Early magnitude estimation from partial station data. Serving endpoint. | Regression, temporal features, model serving |
| L2 | Anomaly detection (isolation forest + autoencoder). MLflow tracking. | PyTorch, unsupervised learning, experiment tracking |
| L3 | Production ML: real-time scoring, model registry, A/B testing, drift monitoring. | MLOps, real-time inference, monitoring |

See `tiers/` directory for detailed acceptance criteria.

## When do I need other repos?

- **L0–L1:** No other repos. Fetch training data from USGS API directly.
- **L2+:** Backend recommended (serving endpoint integrates with backend API).

## CRITICAL: PAGER NULL vs Green

**NULL** alert means "not assessed by PAGER" (only runs for ~M5+ or significantly felt events).
**Green** means "assessed, low impact."

A model that learns NULL = green learns the **wrong concept**. You MUST filter to events `WHERE alert_level IS NOT NULL` for training data. This gives ~8k events (2010-2024).

## Data Leakage Warning

The `sig` (significance) field is ~deterministic from magnitude alone when felt/cdi/mmi are NULL (~95% of events). **Do NOT use `sig` as a prediction target** — it's curve-fitting, not ML.

PAGER alert has no such leakage because it incorporates external data (population, infrastructure) not in the USGS features.

## ML Service Endpoints

See `contracts/ml-contract.yaml` for full OpenAPI spec:

| Tier | Endpoint | Input | Output |
|------|----------|-------|--------|
| L0 | `POST /predict/alert` | Seismological features | `{alert_level, confidence, feature_importance}` |
| L1 | `POST /predict/magnitude` | Partial station data | `{predicted_magnitude, confidence_interval}` |
| L2 | `POST /detect/anomaly` | Event features | `{is_anomaly, anomaly_score, explanation}` |

## Repo Contents

```
├── README.md              ← you are here
├── DECISIONS.md           ← document YOUR choices
├── LICENSE / CONTRIBUTING.md
├── tiers/                 ← acceptance criteria per tier
├── docs/                  ← architecture + data sources + leakage warnings
├── contracts/             ← ML service API spec (OpenAPI 3.1)
└── data/sample/           ← 50 real USGS events for testing
```
