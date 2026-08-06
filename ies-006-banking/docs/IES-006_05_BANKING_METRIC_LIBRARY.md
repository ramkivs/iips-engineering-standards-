# IIPS Engineering Standards

# IES-006 — Banking Sector Engine

## Document 05 — BANKING METRIC LIBRARY (Part 1)

**Document ID:** IES-006-D05  
**Version:** 1.0-draft  
**Status:** DRAFT  
**Classification:** Normative (Draft)

---

# Purpose

This document defines the canonical banking metrics used by the Banking Sector Engine. Each metric includes its business purpose, interpretation, indicative calibration guidance and relationships with other metrics.

> **Note:** The complete Banking Metric Library is expected to span multiple sections because of its size. This document establishes the structure and the first set of core institutional metrics.

---

# Metric Specification Template

Every banking metric shall be documented using the following structure:

- Definition
- Business Significance
- Formula
- Interpretation
- Preferred Direction
- Indicative Calibration Bands
- Related Metrics
- Data Quality Notes
- Institutional Commentary

---

# BM-001 — Return on Assets (ROA)

## Definition

Net profit generated for every unit of average assets.

## Business Significance

ROA is the primary profitability metric for banks because assets are the engine of earnings.

## Formula

```text
ROA = Net Profit / Average Total Assets
```

## Preferred Direction

Higher is better.

## Indicative Calibration

| ROA | Interpretation |
|------|----------------|
| > 1.8% | Elite |
| 1.5–1.8% | Excellent |
| 1.2–1.5% | Strong |
| 0.9–1.2% | Average |
| < 0.7% | Weak |

## Related Metrics

- ROE
- NIM
- Credit Cost
- GNPA

---

# BM-002 — Return on Equity (ROE)

## Definition

Profit generated for shareholders' capital.

## Formula

```text
ROE = Net Profit / Average Equity
```

## Business Significance

Measures shareholder value creation.

## Preferred Direction

Higher is generally better when supported by healthy ROA and prudent leverage.

---

# BM-003 — Net Interest Margin (NIM)

## Definition

Difference between interest earned and interest paid relative to earning assets.

## Formula

```text
NIM = Net Interest Income / Average Earning Assets
```

## Business Significance

Core indicator of banking franchise quality.

## Related Metrics

- Cost of Funds
- Yield on Assets
- CASA Ratio

---

# BM-004 — CASA Ratio

## Definition

Current Account and Savings Account deposits as a percentage of total deposits.

## Business Significance

Represents funding quality and cost advantage.

## Preferred Direction

Higher is generally favourable.

---

# BM-005 — Gross Non-Performing Assets (GNPA)

## Definition

Percentage of loans classified as non-performing before provisions.

## Business Significance

Primary measure of asset quality.

## Preferred Direction

Lower is better.

## Indicative Calibration

| GNPA | Interpretation |
|-------|----------------|
| <1% | Excellent |
| 1–2% | Strong |
| 2–3% | Acceptable |
| 3–5% | Weak |
| >5% | Critical |

---

# BM-006 — Net Non-Performing Assets (NNPA)

## Definition

Residual non-performing assets after provisions.

## Business Significance

Measures remaining credit impairment.

## Preferred Direction

Lower is better.

---

# Engineering Summary

These foundational metrics form the core analytical vocabulary of the Banking Sector Engine. Subsequent revisions will extend the library to include approximately 60–80 institutional banking KPIs.

---

# Status

**Engineering Standard:** IES-006

**Document:** Banking Metric Library (Part 1)

**Version:** 1.0-draft

**Status:** DRAFT
