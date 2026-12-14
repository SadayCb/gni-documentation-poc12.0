# 2201 — Loan Agreement Registration

[← Loan Management](../../README.md)

*Maliyyə müqaviləsinin qeydiyyatı*

Screen 2201 registers a loan agreement and its related loan accounts, repayment conditions, collateral and supplementary information. Registration is distinct from actual loan disbursement or repayment, which belongs to [2204 — Loan Operations](../2204/README.md).

## Screen identity and scope

| Component | Reference |
|---|---|
| APEX application | 2201 — KRTEK (reviewed export) |
| Main working pages | 2 — report; 3 — header; 4 — contract details; 5 — schedule; 7 — collateral; 13 — additional information where applicable |
| Main controller | KRD2201_0_API |
| Contract controller | KRD2201_1_API |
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

Initial reference based on the supplied December 2026 APEX export, controller bodies, representative collection and persistence packages, master log view and triggers, field configuration, operation/voucher configuration and schedule-type catalog. Deployment-specific approval routing and special-case activation remain open. The documentation is statically reviewed, not runtime-certified. Original company source files and exports are not included in this deliverable. Publication of company-specific derived technical material requires appropriate organizational approval.
