---
id: P-023
name: Supplier Qualification
version: 1.0.0
status: draft
owner: procurement-excellence
last_reviewed: 2026-07-19
next_review: 2027-07-19

scope:
  in:
    - Direct material suppliers, EU + US
    - New suppliers and periodic re-qualification cycles
    - Suppliers of components used in regulated medical devices
  out:
    - Indirect / services suppliers (see P-041)
    - One-off spot buys under €10k (see P-012)
    - Intra-group / captive suppliers

objectives:
  - Ensure supplier compliance with FDA 21 CFR 820 and EU MDR 2017/745
  - Reduce average qualification lead time to 30 days or less
  - Maintain a single source of truth in the Approved Supplier List (ASL)
  - Ensure risk-tiered controls are consistently applied across categories

governance:
  raci:
    responsible: [category-buyer]
    accountable: [category-manager]
    consulted:   [quality-lead, compliance-officer, r-and-d-lead]
    informed:    [finance-controller, supplier-development]
  policy_refs:
    - policy.md#risk-tiering
    - policy.md#documentation-retention
    - external:FDA-21CFR820
    - external:EU-MDR-2017-745
  approval_authority: D-002

inputs:
  - id: RFX-PACKAGE
    from: P-020-sourcing
    schema: inputs/rfx-package.schema.json
    required: true
  - id: SUPPLIER-SELF-ASSESSMENT
    from: external:supplier
    required: true
  - id: QUALITY-AUDIT-REPORT
    from: P-031-supplier-audit
    required: false

outputs:
  - id: APPROVED-SUPPLIER-RECORD
    to: P-024-supplier-onboarding
    deliverable: deliverables/supplier-file.template.md
  - id: QUALIFICATION-REPORT
    to: archive
    deliverable: deliverables/qualification-report.template.md
  - id: ASL-UPDATE-REQUEST
    to: P-030-asl-management
    deliverable: deliverables/asl-update-request.template.md

decisions:
  - D-001-risk-tier
  - D-002-approval-authority

systems:
  - SAP-S4HANA
  - GEP-SMART
  - QMS

kpis:
  - name: qualification_lead_time_days
    target: "<=30"
  - name: first_pass_yield_pct
    target: ">=85"
  - name: overdue_requalifications_pct
    target: "<=5"
---

## Purpose

Supplier Qualification establishes, in a controlled and auditable way, that a
prospective supplier meets Philips' quality, regulatory, financial and ethical
standards **before** any purchase order is placed for regulated materials. It
is the gate that feeds the Approved Supplier List (ASL) and unlocks downstream
onboarding.

## Trigger

The process starts when **any** of the following events occurs:

- A new supplier reaches the shortlist stage in Sourcing (`P-020`).
- An existing supplier's qualification is within 90 days of expiry.
- A change of scope (new commodity, new site, new legal entity) at an existing
  supplier is flagged by the category buyer.

## Preconditions

- The `RFX-PACKAGE` input from `P-020` is complete and signed off.
- A category manager is assigned and accountable.
- The applicable risk tier has been determined per **D-001**.

## Steps

1. **Receive inputs.** Retrieve `RFX-PACKAGE` from `P-020` and request the
   `SUPPLIER-SELF-ASSESSMENT` from the supplier via GEP SMART.
2. **Risk tiering.** Apply the tiering rules from **D-001** (spend × criticality
   matrix) to determine which controls are mandatory.
3. **Documentation review.** Verify certifications (ISO 13485, ISO 9001, etc.),
   financial health, and regulatory declarations.
4. **On-site or remote audit (Tier 1 & 2 only).** Coordinate with Quality to
   execute per `P-031`; capture `QUALITY-AUDIT-REPORT`.
5. **Consolidate findings.** Draft the `QUALIFICATION-REPORT` using the
   template in `deliverables/`.
6. **Approval.** Route to the authority defined in **D-002**. Rejections return
   to step 3 with a documented CAPA.
7. **Publish.** Emit `APPROVED-SUPPLIER-RECORD` to `P-024` and
   `ASL-UPDATE-REQUEST` to `P-030`. Archive the qualification report.

## Exceptions & escalations

- **Missing self-assessment after 15 days** → escalate to category manager;
  after 30 days → automatic close-out as "not qualified".
- **Audit finding classified as critical** → hold; open CAPA in QMS; supplier
  cannot be approved until closure.
- **Conflict between Quality and Procurement recommendations** → escalated to
  the approval authority defined in **D-002**.

## Diagram

See `diagrams/flow.mmd` for the end-to-end flow and `diagrams/swimlane.mmd`
for the RACI-aligned swimlane view.

## Related processes

- Upstream: `P-020` Sourcing, `P-031` Supplier Audit
- Downstream: `P-024` Supplier Onboarding, `P-030` ASL Management
- Peer: `P-041` Services Supplier Qualification (out of scope here)

## References

- `policy.md` — risk tiering rules and documentation retention.
- FDA 21 CFR 820 — Quality System Regulation.
- EU MDR 2017/745 — Medical Device Regulation.
