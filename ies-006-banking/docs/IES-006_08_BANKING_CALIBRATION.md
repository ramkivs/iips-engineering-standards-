# IIPS Engineering Standards

# IES-006 — Banking Sector Engine

## Document 08 — BANKING CALIBRATION

**Document ID:** IES-006-D08  
**Version:** 1.0-draft  
**Status:** DRAFT  
**Classification:** Normative (Draft)

---

# 1. Purpose

This document defines the calibration methodology used by the Banking Sector Engine. Calibration converts normalized scores into institutionally governed interpretations while remaining external to application code.

---

# 2. Calibration Principles

The calibration framework shall be:

- Configuration-driven
- Deterministic
- Version-controlled
- Explainable
- Replay-compatible

Thresholds and weights belong to calibration profiles and shall never be hard-coded.

---

# 3. Calibration Flow

```text
Raw Metrics
     │
Normalization
     │
Category Scores
     │
Calibration Profile
     │
Confidence Adjustment
     │
Composite Banking Score
     │
Decision Engine
```

---

# 4. Illustrative Metric Bands

## Return on Assets (ROA)

| ROA | Interpretation |
|-----:|----------------|
| >1.8% | Elite |
| 1.5–1.8% | Excellent |
| 1.2–1.5% | Strong |
| 0.9–1.2% | Average |
| <0.7% | Weak |

## Gross NPA

| GNPA | Interpretation |
|------:|----------------|
| <1% | Excellent |
| 1–2% | Strong |
| 2–3% | Acceptable |
| 3–5% | Weak |
| >5% | Critical |

## CASA Ratio

| CASA | Interpretation |
|------:|----------------|
| >45% | Exceptional |
| 35–45% | Strong |
| 25–35% | Adequate |
| <25% | Weak |

---

# 5. Calibration Profiles

Profiles encapsulate:

- Metric thresholds
- Score weights
- Penalty rules
- Confidence adjustments
- Verdict mappings

Each profile is immutable and versioned.

---

# 6. Override Rules

Overrides may be applied for:

- Severe asset quality deterioration
- Capital adequacy breaches
- Governance failures
- Data quality exceptions

Every override must be recorded in the evidence trail.

---

# 7. Confidence Adjustments

Confidence may be reduced for:

- Incomplete data
- Conflicting signals
- Low data quality
- Exceptional one-off events

Confidence adjustments never alter raw metric values.

---

# 8. Governance

Calibration changes require:

1. Version increment
2. Regression validation
3. Compatibility assessment
4. Engineering approval

---

# Engineering Summary

The Banking Calibration Framework separates institutional judgement from implementation logic, enabling controlled evolution of thresholds and decision behaviour while preserving deterministic execution.

---

# Status

**Engineering Standard:** IES-006

**Document:** Banking Calibration

**Version:** 1.0-draft

**Status:** DRAFT
