# CLOSE — Operation Errors

[← CLOSE](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · **Operation Errors**

## Relevant error paths

| Reference | Condition |
|---|---|
| E10 | Negative remaining commission during closure |
| E12 | Collateral helper failure |
| E03 | Loan eligibility lookup returns no result |
| E37 | Journal-erasure failure during authorized recovery |

Refer to [2204 Troubleshooting](../../error-handling.md#stage-54-error-handling-catalog) for exact source conditions and shared error handling. Actual messages and rollback behavior require verification; reconcile uncertain financial outcomes before retrying.

[QA reference](../../qa-matrix.md)
