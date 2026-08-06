# IIPS Engineering Standards

# IES-006 — Banking Sector Engine

## Document 09 — BANKING DECISION ENGINE

**Document ID:** IES-006-D09
**Version:** 1.0-draft
**Status:** DRAFT
**Classification:** Normative (Draft)

---

# 1. Purpose

This document defines how the Banking Sector Engine converts calibrated analytical outputs into consistent, explainable institutional investment decisions.

The Decision Engine consumes calibrated scores and evidence. It does not calculate banking metrics or formulas directly.

---

# 2. Responsibilities

The Decision Engine shall:

- Consume calibrated pillar scores
- Apply decision policies
- Evaluate override conditions
- Produce recommendation categories
- Generate supporting rationale
- Preserve deterministic behaviour

---

# 3. Decision Pipeline

```text
Raw Metrics
      │
      ▼
Metric Library
      │
      ▼
Score Engine
      │
      ▼
Formula Library
      │
      ▼
Calibration
      │
      ▼
Decision Engine
      │
      ▼
Evidence Package
```

---

# 4. Decision Inputs

Mandatory inputs include:

- Composite Banking Score
- Asset Quality Score
- Profitability Score
- Funding Quality Score
- Capital Strength Score
- Growth Score
- Valuation Score
- Confidence Score
- Override Flags

---

# 5. Decision Categories

| Category | Interpretation |
|----------|----------------|
| Strong Buy | Exceptional institutional quality with attractive valuation |
| Buy | High-quality institution with favourable outlook |
| Accumulate | Fundamentally sound; suitable for phased allocation |
| Hold | Stable franchise but limited upside or elevated uncertainty |
| Watch | Monitor for improving fundamentals or valuation |
| Avoid | Unfavourable risk-adjusted profile |

---

# 6. Decision Rules

Illustrative policy:

- Severe governance failure → Maximum decision: Avoid
- Critical capital deficiency → Maximum decision: Watch
- Persistent asset quality deterioration → Reduce recommendation level
- Low confidence → Restrict strongest recommendations

Final policies are governed by the active calibration profile.

---

# 7. Confidence Integration

Confidence modifies recommendation strength but does not alter the underlying analytical scores.

Low-confidence recommendations shall clearly state the reasons for reduced confidence.

---

# 8. Explainability Requirements

Every decision shall include:

- Final recommendation
- Composite score
- Pillar score summary
- Key supporting metrics
- Applied calibration profile
- Confidence level
- Override explanation (if applicable)

---

# 9. Determinism

Given identical:

- input data
- framework version
- methodology version
- calibration profile

the Decision Engine shall always produce identical outputs.

---

# 10. Engineering Summary

The Banking Decision Engine standardizes institutional recommendations by combining calibrated analytical scores with governed decision policies while maintaining transparency, consistency and replayability.

---

# Status

**Engineering Standard:** IES-006

**Document:** Banking Decision Engine

**Version:** 1.0-draft

**Status:** DRAFT
