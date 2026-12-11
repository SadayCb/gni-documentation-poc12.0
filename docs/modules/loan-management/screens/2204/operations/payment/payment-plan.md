# PAYMENT — Payment Plan Effects

[← PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · **Payment Plan Effects** · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Ordinary loan

The controller can copy and align existing rows, generate a schedule or recalculate interest depending on the enabled feature, allocated principal and update type.

| Update type | Source-derived branch |
|---|---|
| 0 | Applicable copy/alignment; no dedicated regeneration or interest-recalculation branch |
| 1 / 2 | Schedule generation, subject to compatibility checks |
| 3 / 4 | Interest recalculation, subject to applicable allocation and calculation conditions |

Exact business labels and allowed choices have not been verified. For PAYMENT, ordinary-plan application uses persisted plan detail when the feature is active.

## Tranche-enabled loan

Allocation delegates the tranche service in ALLOCATE mode, while application uses PAYMENT mode. Do not use ordinary-plan calculations as an unconditional description of this route.

[Full plan mechanism](../../technical-reference.md#stage-52-payment-plan-changes) · [Plan review guidance](../../user-guide.md#schedule-preview)
