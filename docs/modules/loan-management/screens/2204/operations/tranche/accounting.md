# TRANCHE — Accounting Rules

[← TRANCHE](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · **Accounting Rules** · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Configured voucher rules

| Attribute | Value |
|---|---|
| Query result | SINGLE_ROW |
| Templates / groups | 4 / 1 |
| Conditional templates | 2 |
| Both-side explicit local amount mappings | 3 |

The query projects the header amount in loan currency and local currency using the contract rate, payment coordinates with facility fallback, interest-commission and commission values and relevant account roles.

| Configured role | Business purpose |
|---|---|
| Disbursement | Principal-related movement |
| Limit-related movement | Applicable limit accounting |
| Interest-related movement | Applicable interest component |
| Commission movement | Applicable commission component |

Exact debit/credit accounts, conditions, nominal/local amounts and generated entries depend on the authorized configuration. The four templates do not establish four posted entries.

See [Accounting Architecture](../../technical-reference.md#stage-51-accounting-and-voucher-architecture) for shared preparation/posting and conversion mechanisms.
