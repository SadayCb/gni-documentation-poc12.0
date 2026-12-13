# 2204 — Troubleshooting

[← 2204](README.md) · [Technical Reference](technical-reference.md)

## Loan selection and fields

| Symptom | What to check | Related routine |
|---|---|---|
| Loan not found or unavailable | Operation-specific eligibility, document, lookup result and authorization | `VALIDATE_ROW`, `INIT_GLOBAL_VARIABLES` |
| Lookup returns ERR instead of a loan | Missing operation lookup or lookup exception; the controller's row count alone does not prove valid eligibility | `GET_LOAN_LOV_QUERY`, `VALIDATE_ROW` |
| Unexpected multiple loan results | Loan lookup cardinality | `VALIDATE_ROW` |
| Missing loan portfolio | Expected portfolio record and context | `VALIDATE_ROW` |
| Nonpositive disbursement amount | Approved TRANCHE amount | `VALIDATE_ROW` |
| Unsupported schedule-update type | Applicable configured value; PAYMENT/LP_PAYMENT check accepts 0–4 | `VALIDATE_ROW` |
| Written-off loan restriction | Loan status and permitted operation family | `VALIDATE_ROW` |
| Write-off risk restriction | Approved risk-group configuration | `VALIDATE_ROW` |
| Account currency mismatch | Funding-account and loan currencies; amount/detail may be cleared | `CHECK_PYMT_ACC` |

## Allocation and repayment plan

| Symptom | What to check | Related routine |
|---|---|---|
| Allocation fails | Loan, account, amount and allocation inputs | `SET_MULTI_ITEM` |
| Empty or stale plan proposal | Feature gate, caller, old maturity, saved plan rows and applicable replacement path; do not assume plan control protects the pre-delete state | `UPDATE_PAYMENT_PLAN`, `DO_NEW`, `BOOK_NEW` |
| Schedule generation fails | Schedule compatibility, maturity, rate/stop intervals and required rows | `UPDATE_PAYMENT_PLAN` |
| Interest recalculation fails | Corresponding plan rows, rate coverage and applicable calculation type | `RECALCULATE_INT_PAYMENT_PLAN` |
| Negative alignment amount | Payment input and applicable plan-enabled account | `DO_SCHEDULE_ALLIGNMENT` |
| Unsupported tranche operation | Operation eligibility and supported ordinary/tranche route | `DO_NEW` |
| Negative remaining commission at closure | Commission schedule and settlement values | `DO_NEW` |

## Save, posting and reversal

| Symptom | What to check |
|---|---|
| Concurrent header change | Reload the saved record using the approved procedure; do not overwrite another change |
| Missing or failed dependent fields | Feature configuration, lookup and authorized diagnostic information |
| Save or detail processing fails | Actual persisted header/detail state and transaction outcome |
| Journal preparation or posting fails | Actual journal status, configured mappings and transaction state |
| Reversal or collateral processing fails | Original linked operation, financial outcome and authorized recovery procedure |

Some validation branches emit messages or clear fields without an explicit local exception; other branches delegate error handling to the framework. Do not assume that every message rolls back the transaction.

Before retrying an uncertain financial operation, reconcile the actual transaction and ledger outcome through the approved support process. Share only permitted references through authorized channels.

For operation-specific errors, eligibility and known implementation limitations, use the corresponding [operation reference](README.md#operations). For the distinction between a staged proposal, a saved operation and an applied financial result, see [Transaction and data boundaries](technical-reference.md#transaction-and-data-boundaries).
