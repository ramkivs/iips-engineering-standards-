# IIPS Engineering Standards

# IES-006 — Banking Sector Engine

## Document 07 — BANKING FORMULA LIBRARY

**Document ID:** IES-006-D07  
**Version:** 1.0-draft  
**Status:** DRAFT  
**Classification:** Normative (Draft)

---

# 1. Purpose

This document defines the canonical formula library for the Banking Sector Engine. Formulas transform raw banking metrics into normalized analytical values used by the Score Engine and Decision Engine.

---

# 2. Design Principles

All formulas shall be:

- Deterministic
- Version-controlled
- Explainable
- Replay-compatible
- Independent of presentation logic

---

# 3. Formula Categories

| Category | Purpose |
|----------|---------|
| Profitability | Measure earnings quality |
| Asset Quality | Measure credit risk |
| Funding | Measure franchise strength |
| Capital | Measure solvency |
| Growth | Measure sustainable expansion |
| Valuation | Measure market attractiveness |
| Composite | Aggregate multiple dimensions |

---

# BF-001 — Return on Assets

```text
ROA = Net Profit / Average Total Assets
```

Purpose: Primary profitability measure for banking institutions.

---

# BF-002 — Return on Equity

```text
ROE = Net Profit / Average Shareholders' Equity
```

Purpose: Measures value creation for equity holders.

---

# BF-003 — Net Interest Margin

```text
NIM = Net Interest Income / Average Earning Assets
```

Purpose: Core measure of earning efficiency.

---

# BF-004 — Provision Coverage Ratio

```text
PCR = Loan Loss Provisions / Gross NPAs
```

Purpose: Indicates resilience against credit losses.

---

# BF-005 — Credit Risk Composite (Illustrative)

```text
Credit Risk Score =
40% × GNPA
+20% × NNPA
+20% × Slippage Ratio
+20% × PCR Modifier
```

Actual weights are governed by the active calibration profile.

---

# BF-006 — Composite Banking Score (Illustrative)

```text
Composite Score =
Σ(Pillar Score × Calibration Weight)
```

Pillar weights are configuration-driven and versioned.

---

# 4. Formula Metadata

Each published formula shall define:

- Identifier
- Version
- Inputs
- Output
- Units
- Dependencies
- Validation Rules
- Applicable Banking Models

---

# 5. Engineering Constraints

Formula implementations shall not:

- embed calibration constants in code;
- depend on UI logic;
- produce non-deterministic outputs.

Calibration values belong exclusively to calibration profiles.

---

# 6. Relationship to Other Documents

This library is consumed by:

- Banking Metric Library
- Banking Score Engine
- Banking Calibration
- Banking Decision Engine

---

# Engineering Summary

The Banking Formula Library standardizes institutional mathematical models, ensuring that every implementation calculates banking indicators consistently and transparently.

---

# Status

**Engineering Standard:** IES-006

**Document:** Banking Formula Library

**Version:** 1.0-draft

**Status:** DRAFT
