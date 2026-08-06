# IIPS Engineering Standards

# IES-006 — Banking Sector Engine

## Document 06 — BANKING SCORE ENGINE

**Document ID:** IES-006-D06  
**Version:** 1.0-draft  
**Status:** DRAFT  
**Classification:** Normative (Draft)

---

# 1. Purpose

This document defines the institutional scoring architecture used by the Banking Sector Engine. Scores aggregate related banking metrics into explainable analytical dimensions used by the Decision Engine.

---

# 2. Design Principles

The Banking Score Engine shall:

- Use deterministic calculations.
- Separate metrics from scores.
- Support configuration-driven weights.
- Produce explainable outputs.
- Remain calibration-driven.

---

# 3. Score Hierarchy

```text
Metrics
   │
   ▼
Category Scores
   │
   ▼
Pillar Scores
   │
   ▼
Composite Banking Score
```

---

# 4. Category Scores

| Score | Primary Inputs |
|--------|----------------|
| Asset Quality | GNPA, NNPA, PCR, Slippages |
| Profitability | ROA, ROE, NIM |
| Funding Quality | CASA, Cost of Funds |
| Capital Strength | CET1, CAR, Tier 1 |
| Growth | Loan Growth, Deposit Growth |
| Operating Efficiency | Cost-to-Income, Fee Income |
| Valuation | P/B, P/E, Dividend Yield |
| Governance | Promoter, Compliance, Disclosures |

---

# 5. Composite Banking Score

The Composite Banking Score is derived from calibrated pillar scores.

Illustrative structure:

| Pillar | Contribution |
|---------|-------------:|
| Asset Quality | 25% |
| Profitability | 20% |
| Funding Quality | 15% |
| Capital Strength | 15% |
| Growth | 10% |
| Operating Efficiency | 10% |
| Valuation | 5% |

Actual weights are maintained in calibration profiles.

---

# 6. Score Characteristics

Every score shall include:

- Raw value
- Normalized value
- Confidence
- Supporting evidence
- Version metadata

---

# 7. Explainability

Each score must identify:

- Contributing metrics
- Applied formulas
- Calibration profile
- Confidence rationale

---

# 8. Engineering Summary

The Banking Score Engine converts banking metrics into standardized institutional scores that are deterministic, explainable and reusable across decision models.

---

# Status

**Engineering Standard:** IES-006

**Document:** Banking Score Engine

**Version:** 1.0-draft

**Status:** DRAFT
