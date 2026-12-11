# PAYMENT — Operation Errors

[← PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · **Operation Errors**

## Common review targets

| Catalog ID | Symptom / review target |
|---|---|
| E03 / E04 | Loan eligibility / lookup cardinality |
| E07 | Unsupported schedule-update type |
| E22 | Payment-account currency mismatch |
| E25 | Ordinary allocation failure |

Actual user-facing messages and rollback behavior are not verified. If a financial outcome is uncertain, reconcile it through the approved internal process before retrying.


For shared concurrency, persistence and transaction errors, see [2204 Troubleshooting](../../error-handling.md#stage-54-error-handling-catalog).

<a id="acceptance-cases"></a>

[QA reference](../../qa-matrix.md)
