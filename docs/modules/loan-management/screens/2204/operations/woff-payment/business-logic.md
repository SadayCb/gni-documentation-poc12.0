# WOFF_PAYMENT — Business Logic

[← WOFF_PAYMENT](README.md) · [2204](../../portal.md)

**Business Logic** · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Eligibility

Configured lookup targets open written-off contracts in eligible disbursement statuses.

## Business rules

| Control | Behavior |
|---|---|
| Payment account and amount | Applicable payment information and funding controls enabled |
| Allocation | Account detail, payment and counter features; standard/manual allocation subject to conditions |
| Ordinary plan | Conditional on no tranche information |
| Tranche selector | Conditional; KRD2204_7 is not explicitly enabled even though controller can rebuild tranche details |
| Plan control / deletion control | Y / Y in A15 |

## Expected effects

Repayment of written-off debt through applicable account/counter/reserve and funding movements. The operation does not itself establish a return to normal loan status. See [UN_WOFF](../../business-workflows.md#un-woff) for restoration.

[Source profile](../../business-workflows.md#woff-payment)
