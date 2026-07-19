---
id: D-001
title: Supplier risk tiering method
status: accepted
date: 2026-05-14
supersedes: null
process: P-023
authors: [procurement-excellence, compliance-office]
---

## Context

Historically, supplier risk has been assessed inconsistently across categories:
some buyers used spend alone, others used ad-hoc qualitative judgment. This
made audits difficult and produced uneven controls for comparable suppliers.
A single, auditable tiering method is required.

## Options considered

- **A) Spend-only tiering.** Simple, but ignores criticality — a low-spend
  sole-source of a safety-critical component would be under-controlled.
- **B) Spend × criticality matrix.** Two-axis matrix combining annual spend
  and criticality (sole-source, safety-critical, regulatory sensitivity).
- **C) Full quantitative risk scoring model.** Weighted multi-factor model
  (spend, criticality, geography, financial health, ESG). Most accurate but
  requires tooling not yet available and is hard to explain to auditors.

## Decision

We adopt **Option B — Spend × criticality matrix** as defined in
`policy.md#risk-tiering`.

## Rationale

- Balances rigor and simplicity; explainable in a single table.
- Covers the sole-source and safety-critical edge cases that Option A misses.
- Compatible with today's data in SAP S/4HANA — no new tool required.
- Option C remains on the roadmap once the risk-scoring engine is available.

## Consequences

- Positive: uniform controls across categories; easier audits.
- Negative: coarse-grained — some borderline suppliers may be over- or
  under-controlled. Mitigated by allowing Compliance to override with
  documented justification.
- Follow-up: revisit within 18 months to evaluate migration to Option C.
