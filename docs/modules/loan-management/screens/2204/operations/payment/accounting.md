# PAYMENT — Accounting Rules

[← PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · **Accounting Rules** · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Configured voucher summary

| Attribute | PAYMENT |
|---|---|
| Query result | MULTI_ROW |
| Voucher templates | 15 |
| Groups | 15 |
| Explicit local amount mappings | None in supplied extract |

| Movement | Debit role | Credit role |
|---|---|---|
| Ordinary repayment | Funding account | Applicable loan account |
| Conditional limit restoration | Configured counter-account direction | Configured limit-related role |

The second branch is distinct from ordinary customer funding and applies to eligible revolving-loan context. Exact account coordinates, monetary amounts and applicable conditions require accounting-owner review.

These templates describe configured repayment roles, not actual posted lines. Currency conversion, rounding, preparation and posting follow the shared [Accounting Architecture](../../technical-reference.md#stage-51-accounting-and-voucher-architecture). Verify actual ledger balances against approved expectations.

[Accounting business review](../../business-workflows.md#stage-51-accounting-business-review)
