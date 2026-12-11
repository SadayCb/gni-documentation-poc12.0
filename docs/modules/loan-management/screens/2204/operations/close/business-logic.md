# CLOSE — Business Logic

[← CLOSE](README.md) · [2204](../../portal.md)

**Business Logic** · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Eligibility

Select an open contract in the configured eligible disbursement states. The configured features are PYMT_INFO and KRD2204_2. Actual authorized closure scope and account coverage must be confirmed.

## Business rules

| Control | Behavior |
|---|---|
| Settlement amount | Derived from applicable account balances rather than ordinary repayment amounts |
| Schedule update | Flag N; update type zero |
| Ordinary plan feature | Not configured |
| Tranche-enabled loan | Applicable shared allocation/payment branch |
| Plan control / deletion control | N / Y in A15 |

## Expected effects

Unlike ordinary repayment, CLOSE books before DO_NEW. The closure branch stages status D and closing date/time, requests account closure and invokes collateral processing. Remaining commission alignment is conditional. Closure of written-off loans must not be assumed from this profile.

[Source profile](../../business-workflows.md#close)
