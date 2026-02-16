# L3 — Expert

**Goal:** Production ML system with real-time scoring and monitoring.

**Prerequisites:** All L2 checkboxes complete.

## Acceptance Criteria

- [ ] Real-time scoring: new events scored within 60 seconds of ingestion
- [ ] Model registry (MLflow or alternative): versioned models with metadata
- [ ] A/B testing: serve two model versions simultaneously, track performance
- [ ] Monitoring: detect prediction drift and feature drift (alert when distributions shift)
- [ ] Dockerfile for the ML service
- [ ] CI/CD: GitHub Actions with lint + type check + tests + build (must pass on clean clone)
- [ ] At least 15 tests total (including drift detection, A/B routing, registry)
- [ ] `DECISIONS.md` updated: monitoring strategy, drift detection approach, A/B testing design

## What do I need from other repos?

Backend required (provides event stream for real-time scoring).

## L3 is about reliability, not feature count

The engineering challenge is keeping models accurate over time: detecting when the world changes (new seismic activity patterns), managing model versions, and serving predictions with low latency. Don't build more models — make existing ones production-grade.
