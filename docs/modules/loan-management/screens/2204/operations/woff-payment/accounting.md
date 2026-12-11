# WOFF_PAYMENT — Accounting Rules

[← WOFF_PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · **Accounting Rules** · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Configured voucher rules

| Attribute | Value |
|---|---|
| Query result | MULTI_ROW |
| Templates / groups | 39 / 13 |
| Explicit sequence values | 39 |
| Both-side local amount mappings | 13 |

The query groups positive payable nondeleted detail amounts, derives local amount from contract rate and resolves normal-account counterparts and reserve dimensions.

| Role within each group | Movement |
|---|---|
| Written-off balance reduction | Counter-account / written-off account |
| Reserve movement | Normal-account / reserve roles |
| Funding settlement | Funding debit / normal-account credit |

Principal-like and interest/penalty-like groups use different configured reserve mappings. The reserve side uses local-currency inputs. Sequence orders templates within each returned group; no global ordering is established. Account resolution, local amounts and actual ledger effects require reconciliation.

See [Accounting Architecture](../../technical-reference.md#stage-51-accounting-and-voucher-architecture) for shared preparation/posting and conversion mechanisms.
