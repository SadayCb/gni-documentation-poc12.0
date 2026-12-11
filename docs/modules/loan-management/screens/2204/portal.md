# 2204 — Loan Operations

[← Loan Management](../../README.md)

Kredit üzrə əməliyyatlar

Screen 2204 supports loan disbursement, repayment, limit changes, repayment schedule adjustments, restructuring, write-off and legal debt operations.

## Operations

| Category | Description |
|---|---|
| [Disbursement & accounts](operations/README.md#disbursement-accounts) | Loan and tranche disbursement, account creation. |
| [Payment & closure](operations/README.md#payment-closure) | Loan repayment, legal debt repayment and loan closure. |
| [Limit management](operations/README.md#limit-management) | Increase, decrease and closure of loan limits. |
| [Schedule & restructuring](operations/README.md#schedule-restructuring) | Repayment schedules, maturity changes and restructuring. |
| [Interest & penalty](operations/README.md#interest-penalty) | Interest and penalty rates, stop periods and forgiveness. |
| [Write-off & legal](operations/README.md#write-off-legal) | Write-off, restoration and legal debt recognition. |

[View all operations](operations/README.md)

## Documentation

| Section | Description |
|---|---|
| [User Guide](user-guide.md) | Screen navigation, fields, account allocation and operation submission. |
| [Accounting Architecture](technical-reference.md#stage-51-accounting-and-voucher-architecture) | Voucher configuration, journal preparation and posting. |
| [Payment Plan Architecture](technical-reference.md#stage-52-payment-plan-changes) | Shared schedule generation, recalculation and persistence. |
| [Technical Reference](technical-reference.md) | Application pages, controllers, collections and shared APIs. |
| [Troubleshooting](error-handling.md#stage-54-error-handling-catalog) | Validation, processing errors and recovery considerations. |

Operation availability and behavior depend on configuration and authorization. Follow the approved workflow; actual approval and posting behavior has not been runtime-verified in this documentation.
