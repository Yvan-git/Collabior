---
id: POL-023
title: Supplier Qualification Policy
version: 1.0.0
status: draft
applies_to: [P-023, P-024, P-030]
regulatory_refs:
  - FDA-21CFR820
  - EU-MDR-2017/745
  - ISO-13485
owner: compliance-office
last_reviewed: 2026-07-19
---

## 1. Purpose

Define the mandatory rules that govern how suppliers of direct materials
are qualified, re-qualified, and maintained on the Approved Supplier List.

## 2. Scope

Applies to all direct material suppliers globally. Indirect and services
suppliers follow `POL-041`.

## 3. Risk tiering {#risk-tiering}

Every supplier **must** be assigned one of three risk tiers before approval.

| Tier | Criteria (annual spend × criticality) | Mandatory controls |
|------|--------------------------------------|--------------------|
| 1 – High     | Spend > €5M OR sole-source OR safety-critical  | Full on-site audit, financial deep-dive, executive sponsor |
| 2 – Medium   | Spend €0.5M–€5M AND non-safety-critical         | Remote audit, documentation review, annual re-qualification |
| 3 – Low      | Spend < €0.5M AND multi-source                  | Self-assessment, biennial re-qualification |

Tier assignment method is defined in **D-001**. Deviations require Compliance
sign-off documented in the qualification report.

## 4. Approval authority {#approval-authority}

Approval authority per tier is defined in **D-002**. Authority may not be
delegated below the level stated there.

## 5. Documentation retention {#documentation-retention}

- Qualification reports: retained for **10 years** after supplier deactivation.
- Audit evidence: retained per QMS record control procedure.
- All records must be stored in the QMS system of record; local copies are
  not authoritative.

## 6. Re-qualification cadence

- Tier 1: every 12 months.
- Tier 2: every 24 months.
- Tier 3: every 36 months.

A supplier whose qualification lapses is **automatically blocked** in SAP
S/4HANA until re-qualification completes.

## 7. Conflicts of interest

Buyers with a personal relationship to a supplier employee must recuse
themselves from the qualification decision and disclose the relationship
in writing.

## 8. Exceptions

Any deviation from this policy requires written approval from the
Compliance Officer and must be logged in the qualification report with
a documented justification and mitigation plan.
