# Architecture Guidance

High-level guidance, NOT a prescribed structure. Design your own ML project layout.

## Key Decisions

### Project Organization
Options:
- Notebook-first (EDA + training in notebooks, separate serving code)
- Script-first (everything in Python modules, notebooks for EDA only)
- Both (notebooks for exploration, scripts for production)

### Feature Engineering
USGS fields available for features:
- Magnitude, depth, location (lat/lng)
- Station data: nst (count), gap (azimuthal), rms (residual), dmin (nearest station distance in degrees)
- Felt reports: felt, cdi, mmi (mostly NULL — handle carefully)
- Flags: tsunami, event_type

Derived features to consider:
- Distance to nearest tectonic plate boundary
- Depth category (shallow/intermediate/deep)
- Station coverage quality (gap × dmin interaction)
- Geographic region clustering
- Time-based features (hour of day, month of year — correlation with review delay, not seismology)

### Class Imbalance (L0)
PAGER alert distribution (where alert IS NOT NULL):
- Green: ~85% (most assessed events)
- Yellow: ~10%
- Orange: ~4%
- Red: ~1%

Options: SMOTE, class weights, undersampling, ensemble methods. Document your choice.

### Why PAGER is Real ML
PAGER alert depends on: magnitude × depth × population exposure × building vulnerability × local infrastructure. The USGS features give you magnitude, depth, and location — but NOT population or building data. This means:
- Perfect prediction is impossible (you lack key features)
- But ~70-80% accuracy is achievable (magnitude + depth + location are strong signals)
- The model learns "M6.5 shallow earthquake near a city = likely orange/red"
- This is a genuine classification problem, not a lookup table
