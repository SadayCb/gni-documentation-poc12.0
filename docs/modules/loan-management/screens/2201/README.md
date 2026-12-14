# 2201 — Loan Agreement Registration

[← Loan Management](../../README.md)

*Maliyyə müqaviləsinin qeydiyyatı*

Screen 2201 registers a loan agreement and its related loan accounts, repayment conditions, collateral and supplementary information. Registration is distinct from actual loan disbursement or repayment, which belongs to [2204 — Loan Operations](../2204/README.md).

## Screen identity and scope

| Component | Reference |
|---|---|
| APEX application | 2201 — KRTEK (reviewed export) |
| Main working pages | 2 — report; 3 — header; 4 — contract details; 5 — schedule; 7 — collateral; 13 — additional information where applicable |
| Main controller | `KRD2201_0_API` |
| Contract controller | `KRD2201_1_API` |
| Documentation coverage | One operation reference and four screen-level documents including this overview |
| Shared services | [LOAN_API](../../loan-api/README.md), [LOAN_CATEGORY_API](../../loan-category-api/README.md), [LOAN_TRANCHE_API](../../loan-tranche-api/README.md) |

## Operations

| Operation | Description |
|---|---|
| [CREATE_LOAN](operations/create-loan.md) | Register the loan contract, prepare accounts and repayment conditions, persist related information and perform applicable accounting. |

There is one configured loan operation for caller 2201 in the supplied operation catalog. Its sub-processes are documented together rather than as separate operations.

## Documentation

| Section | Description |
|---|---|
| [User Guide](user-guide.md) | Enter, review and submit a contract |
| [Technical Reference](technical-reference.md) | APEX persistence, controllers, transaction and data boundaries |
| [Troubleshooting](error-handling.md) | Validation failures, recovery considerations and open implementation questions |

## Evidence and review boundary

| Evidence | Coverage |
|---|---|
| APEX application 2201 export (14 December 2026) | Working pages, requests, collection initialization, submission and form processing |
| Controller bodies and specifications | Contract creation, related data, validation, booking, deletion and conditional integrations |
| Representative master collection, persistence packages, view and triggers | Staging lifecycle and broker registration; child implementation details may differ |
| Operation, voucher, schedule and field configuration | Supplied CREATE_LOAN definition, conditional accounting, schedule types and UI behavior |
| Shared package references | Existing account, plan, accounting and history documentation |

The scope is the established CREATE_LOAN workflow, not a catalog of every exported page. Deployment-specific approval routing, external integration availability and transaction recovery remain [open questions](error-handling.md#open-questions). These documents describe static source behavior, not runtime certification.

Original company source files and exports are not part of this deliverable. Publication of company-specific derived technical material requires appropriate organizational approval.
