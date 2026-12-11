# LP_PAYMENT — Operation Errors

[← LP_PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · **Operation Errors**

## Relevant error paths

| Reference | Condition |
|---|---|
| E03 | Legal-loan eligibility lookup returns no result |
| E07 | Invalid or null PAYMENT/LP_PAYMENT update type |
| E22 | Payment account currency mismatch (where check applies) |
| E25 | Applicable ordinary allocation helper failure |

Refer to [2204 Troubleshooting](../../error-handling.md#stage-54-error-handling-catalog) for exact source conditions and shared error handling. Actual messages and rollback behavior require verification; reconcile uncertain financial outcomes before retrying.

[QA reference](../../qa-matrix.md)
