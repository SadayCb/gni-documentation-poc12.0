# CLOSE — Accounting Rules

[← CLOSE](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · **Accounting Rules** · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Configured voucher rules

| Attribute | Value |
|---|---|
| Query result | MULTI_ROW |
| Templates / groups | 14 / 14 |
| Explicit local amount mappings on both sides | None |

The query groups nondeleted account balances rather than requested repayment amounts and separately derives limit balance.

| Movement | Direction |
|---|---|
| Ordinary settlement (13 templates) | Funding-to-loan account roles |
| Limit reduction (1 template) | Opposite limit-related direction |

No dedicated NPL closure groups appear in this extract. Reconcile actual account rows and group coverage, especially for any proposed written-off closure. Booking precedes DO_NEW in the local closure path; this is not evidence of successful posting.

See [Accounting Architecture](../../technical-reference.md#stage-51-accounting-and-voucher-architecture) for shared preparation/posting and conversion mechanisms.
