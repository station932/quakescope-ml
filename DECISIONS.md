# Decisions

Document your architectural decisions here using the ADR format below.
Aim for 3-5 decisions per tier.

---

## [Decision Title]

**Context:** What problem or choice did you face?

**Options considered:**
1. Option A — [brief description]
2. Option B — [brief description]

**Decision:** Which option you chose and why.

**Tradeoffs:** What you gained and what you gave up.

**Consequences:** What changed as a result. Any follow-up decisions needed.

---

## Example decisions to document

### L0
- Class imbalance strategy (SMOTE vs class weights vs undersampling)
- Feature selection and encoding approach
- NULL imputation strategy for sparse features (felt, cdi, mmi)
- Train/test split methodology given small dataset (~8k events)

### L1+
- Model serialization format (pickle vs joblib vs ONNX)
- Serving framework choice
- Experiment tracking setup
- Anomaly threshold calibration approach
