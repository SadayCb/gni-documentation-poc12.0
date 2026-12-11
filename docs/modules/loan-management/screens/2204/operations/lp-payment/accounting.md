# LP_PAYMENT — Accounting Rules

[← LP_PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · **Accounting Rules** · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Configured voucher rules

| Attribute | Value |
|---|---|
| Query result | MULTI_ROW |
| Templates / groups | 4 / 2 |
| Both-side explicit local amount mappings | None |

| Group | Configured movement |
|---|---|
| Ordinary legal (1 template) | Funding debit / legal loan account credit |
| Written-off legal (3 templates) | Funding settlement, reserve movement and counter-account/write-off movement |

The query derives a currency-adjusted payment-side value. P_PYMT_AMOUNT_LC is context-dependent and cannot be assumed to be a uniformly local amount in every currency combination. Reconcile the nominal and local amounts, matrix/account roles and actual currency treatment before approving posting.

See [Accounting Architecture](../../technical-reference.md#stage-51-accounting-and-voucher-architecture) for shared preparation/posting and conversion mechanisms.
