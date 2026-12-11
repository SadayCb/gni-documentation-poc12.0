# 2204 — Loan Operations

[← Loan Management](../../README.md)

*Kredit üzrə əməliyyatlar*

Screen 2204 manages operations on existing loan contracts: disbursement, repayment, closure, limit maintenance, schedule and rate changes, restructuring, write-off and legal debt.

## Operations

| Category | Operations |
|---|---|
| [Disbursement & accounts](operations/README.md#disbursement--accounts) | TRANCHE, DISBURSE_LOAN, CREATE_ACCOUNT |
| [Payment & closure](operations/README.md#payment--closure) | PAYMENT, WOFF_PAYMENT, LP_PAYMENT, CLOSE, AUTO_PAYMENT |
| [Limit management](operations/README.md#limit-management) | INCREASE_LIMIT, DECREASE_LIMIT, CLOSE_LIMIT |
| [Schedule & restructuring](operations/README.md#schedule--restructuring) | UPD_SCHEDULE, CHANGE_END_DATE, REST, PROLONGATION, CAPITALIZATION, REST_WITH_FROZEN |
| [Interest & penalty](operations/README.md#interest--penalty) | STOP_INT, STOP_PEN_INT, CHANGE_INT, CHANGE_PEN_INT, INT_REDEMP, PEN_REDEMP |
| [Write-off & legal](operations/README.md#write-off--legal) | WOFF, UN_WOFF, LEGAL_PROC, DEL_FROM_NPL |

[View all operations](operations/README.md)

## Documentation

| Section | Description |
|---|---|
| [User Guide](user-guide.md) | Common screen actions and fields |
| [Technical Reference](technical-reference.md) | Controllers, shared procedures, plan and accounting mechanisms |
| [Troubleshooting](error-handling.md) | Common validation, processing and recovery issues |

Available actions depend on loan eligibility, product configuration and user permissions. A saved operation is not necessarily approved or posted.
