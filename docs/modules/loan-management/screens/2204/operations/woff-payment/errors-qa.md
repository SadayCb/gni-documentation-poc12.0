# WOFF_PAYMENT — Operation Errors

[← WOFF_PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · **Operation Errors**

## Relevant error paths

| Reference | Condition |
|---|---|
| E08 | Operation incompatible with written-off status |
| E22 | Payment account currency mismatch |
| E25 | Ordinary allocation failure where applicable |
| E21 | Ordinary plan-processing failure where applicable |

Refer to [2204 Troubleshooting](../../error-handling.md#stage-54-error-handling-catalog) for exact source conditions and shared error handling. Actual messages and rollback behavior require verification; reconcile uncertain financial outcomes before retrying.

[QA reference](../../qa-matrix.md)
