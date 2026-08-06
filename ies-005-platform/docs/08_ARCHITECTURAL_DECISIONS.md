# IIPS Engineering Standards

# IES-005 — Sector Engine Calibration Platform

## Volume 1 — Production Architecture Specification

# Document 08 — ARCHITECTURAL DECISIONS

**Document ID:** IES-005-V1-D08  
**Version:** 1.0  
**Status:** FROZEN  
**Classification:** Normative

---

# Purpose

This document records the fundamental Architectural Decision Records (ADRs) that govern IES-005. Each ADR captures the context, decision, rationale, and long-term consequences of major architectural choices.

---

# ADR-001 — Framework / Methodology Separation

**Decision:** Separate reusable framework infrastructure from sector-specific analytical methodology.

**Rationale:** Allows the framework to evolve independently while sector methodologies remain autonomous.

---

# ADR-002 — Plugin-Based Sector Engines

**Decision:** Every sector engine shall be implemented as a governed plugin.

**Rationale:** Enables additive growth without modifying the framework.

---

# ADR-003 — Immutable Registries

**Decision:** Metrics, scores, formulas, taxonomy, snapshots and transport definitions shall be maintained in immutable registries.

**Rationale:** Provides a single source of truth and simplifies compatibility management.

---

# ADR-004 — Configuration-Driven Calibration

**Decision:** Methodology shall be expressed through calibration profiles rather than duplicated application logic.

**Rationale:** Reduces maintenance effort and supports governed evolution.

---

# ADR-005 — Deterministic Execution

**Decision:** Analytical execution shall always be deterministic.

**Rationale:** Enables replay, certification and auditability.

---

# ADR-006 — Replay-First Architecture

**Decision:** Replay is a core platform capability rather than a debugging feature.

**Rationale:** Preserves historical reproducibility and institutional confidence.

---

# ADR-007 — Evidence-Centric Analytics

**Decision:** Every recommendation shall be accompanied by structured evidence.

**Rationale:** Improves explainability and transparency.

---

# ADR-008 — Unified Runtime Lifecycle

**Decision:** All engines shall follow a common lifecycle:

```text
Discovery
→ Registration
→ Initialization
→ Execution
→ Evidence
→ Snapshot
→ Transport
→ Certification
→ Qualification
→ Activation
```

---

# ADR-009 — Transport Isolation

**Decision:** Transport DTOs shall remain isolated from analytical models.

**Rationale:** Presentation changes must not affect analytical execution.

---

# ADR-010 — Snapshot Immutability

**Decision:** Snapshots are immutable after publication.

**Rationale:** Protects replay integrity.

---

# ADR-011 — Explicit Versioning

Every shared artifact shall declare an explicit version.

Examples:

- Framework
- Runtime
- Registries
- Transport
- Snapshot
- Calibration
- Methodology

---

# ADR-012 — Certification Before Qualification

Production readiness requires:

Implementation → Certification → Qualification → Activation

---

# ADR-013 — Observability Without Influence

Telemetry, logging and diagnostics shall never modify analytical behaviour.

---

# ADR-014 — Append-Only Evidence

Evidence archives, snapshots and certificates shall remain append-only.

---

# ADR-015 — Framework Owns Infrastructure

Shared runtime services are framework responsibilities; sector engines consume them but do not replace them.

---

# Governance

New architectural decisions shall:

1. identify the problem;
2. evaluate alternatives;
3. document rationale;
4. assess compatibility impact;
5. receive formal architectural approval.

---

# Engineering Summary

These ADRs establish the enduring architectural direction of IES-005 and provide the decision history against which future changes shall be evaluated.

---

# Document Status

**Engineering Standard:** IES-005

**Document:** ARCHITECTURAL DECISIONS

**Version:** 1.0

**Status:** FROZEN
