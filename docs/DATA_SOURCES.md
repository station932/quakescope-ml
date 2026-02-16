# Data Sources for ML

## USGS Earthquake API

Same API as other QuakeScope repos. Key ML-specific notes:

### Training Data
- Filter: `WHERE alert_level IS NOT NULL` (~8k events, 2010-2024)
- Fetch via USGS search API with `alertlevel` parameter or fetch all and filter locally
- For 2010-2024: ~2M total events, ~8k with alert level assigned

### Feature Fields

| Field | Type | ML Notes |
|-------|------|----------|
| `mag` | float | Primary predictor. Range: -2 to ~9.5 |
| `depth` (coordinates[2]) | float | Range: 0-750 km. Strong signal for alert level |
| `lat/lng` (coordinates) | float | Location proxy for population exposure |
| `felt` | int/null | DYFI reports. NULL for ~95% of events. Strong signal when present |
| `cdi` | float/null | Community intensity. NULL for most events |
| `mmi` | float/null | Instrumental intensity. NULL for most. Note: derived from ShakeMap which uses population data |
| `nst` | int/null | Station count. Proxy for data quality |
| `gap` | float/null | Azimuthal gap (degrees). >180 = poor coverage |
| `rms` | float/null | Travel time residual. Lower = better location quality |
| `dmin` | float/null | Nearest station distance (**degrees**, 1° ≈ 111 km) |
| `tsunami` | 0/1 | Flag (advisory issued, not confirmation) |
| `event_type` | string | "earthquake", "quarry blast", etc. Filter to "earthquake" for training |

### Leakage Warnings

**DO NOT use as prediction target:**
- `sig` (significance) — nearly deterministic from magnitude when felt/cdi/mmi are NULL
- Formula: sig ≈ f(mag) for 95% of events. Training on this = curve fitting

**DO NOT use as features (when predicting alert):**
- `alert` itself (obviously)
- `sig` — correlated with alert through shared magnitude dependency
- `mmi` — derived from ShakeMap which uses population data that also feeds PAGER. Exclude from alert prediction or document your rationale in DECISIONS.md

### Sample Data
`data/sample/sample-earthquakes.json` — 50 real USGS events for testing transforms and feature engineering. Same data as other QuakeScope repos.
