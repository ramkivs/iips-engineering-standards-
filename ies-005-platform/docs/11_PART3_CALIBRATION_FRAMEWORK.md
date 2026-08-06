# IIPS Engineering Standards

# IES-005 — Sector Engine Calibration Platform

## Volume 1 — Production Architecture Specification

# Part 3 — CALIBRATION FRAMEWORK

**Document ID:** IES-005-V1-P3  
**Version:** 1.0  
**Status:** FROZEN  
**Classification:** Normative

---

# 1. Purpose

Part 3 defines the Calibration Framework—the architectural layer that represents institutional investment methodology independently from runtime execution. It standardizes metrics, scores, formulas, calibration profiles, evidence, explainability and methodology contracts.

---

# 2. Scope

This part defines:

- Metric framework
- Score framework
- Formula framework
- Calibration profiles
- Confidence model
- Verdict mapping
- Evidence framework
- Explainability
- Sector Engine Methodology Contract (SEMC)

---

# 3. Calibration Architecture

```text
Runtime
   │
Calibration
├── Metrics
├── Scores
├── Formulas
├── Profiles
└── Evidence
   │
Sector Engine
```

The runtime executes. The calibration layer interprets.

---

# 4. Metric Framework

Metrics represent measurable business characteristics.

Examples:

- Revenue Growth
- ROE
- ROCE
- ROA
- CASA
- GNPA
- NIM
- RevPAR
- Operating Margin
- Cash Flow

Every metric is owned by the Metric Registry.

---

# 5. Score Framework

Scores normalize metrics into reusable analytical dimensions.

Typical scores include:

- Growth
- Quality
- Profitability
- Valuation
- Stability
- Governance
- Risk
- Composite

---

# 6. Formula Framework

Formulas provide deterministic transformations.

Supported categories:

- Linear
- Threshold
- Band
- Percentile
- Weighted Average
- Composite

Formula implementations are reusable platform assets.

---

# 7. Calibration Profiles

Calibration Profiles define institutional methodology using configuration rather than framework code.

Profiles contain:

- thresholds
- weights
- penalties
- confidence bands
- verdict mappings
- adjustment rules

Profiles are immutable and version-controlled.

---

# 8. Sector Engine Methodology Contract (SEMC)

Every engine shall publish:

- supported taxonomy
- supported metrics
- supported scores
- supported formulas
- calibration profile
- methodology version
- evidence provider
- explanation provider

---

# 9. Evidence Framework

Evidence explains analytical reasoning.

Evidence shall include:

- contributing metrics
- contributing scores
- formulas applied
- calibration profile
- assumptions
- confidence rationale

Evidence is immutable.

---

# 10. Explainability

Every recommendation shall answer:

- Why?
- Which metrics contributed?
- Which scores changed?
- Which formulas were applied?
- Which profile was active?
- What confidence was assigned?

---

# 11. Confidence Model

Confidence is produced by calibration and may consider:

- data completeness
- score consistency
- evidence quality
- methodology coverage
- calibration stability

---

# 12. Verdict Mapping

Calibration converts normalized scores into governed recommendations.

Typical outputs:

- Strong Buy
- Buy
- Accumulate
- Hold
- Watch
- Avoid

---

# 13. Compatibility

Calibration evolution shall maintain:

- metric compatibility
- score compatibility
- formula compatibility
- profile compatibility
- replay compatibility

---

# 14. Engineering Summary

The Calibration Framework captures institutional methodology in reusable, governed and versioned artifacts while remaining independent from runtime infrastructure.

---

# Document Status

**Engineering Standard:** IES-005

**Document:** Part 3 – Calibration Framework

**Document ID:** IES-005-V1-P3

**Version:** 1.0

**Status:** FROZEN
