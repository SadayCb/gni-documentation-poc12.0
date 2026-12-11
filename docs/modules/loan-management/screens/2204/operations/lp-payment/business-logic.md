# LP_PAYMENT — Business Logic

[← LP_PAYMENT](README.md) · [2204](../../portal.md)

**Business Logic** · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Eligibility

Select an eligible open loan with nonzero outstanding legal-process account balance of a configured type. LP_MAIN and NPL_LP_MAIN are identified as local-currency accounts in the supplied account register.

## Business rules

| Control | Behavior |
|---|---|
| Payment account and amount | Explicitly enabled |
| Account details | Account, payment and counter features enabled |
| Manual allocation / ordinary plan | OPEN_ALLOCATE and KRD2204_1 not explicitly enabled |
| Tranche selector | Not explicitly enabled; applicable shared application path exists |
| Plan control / deletion control | N / N in A15 |

## Expected effects

Settlement of eligible legal debt through ordinary or NPL legal voucher groups. The NPL route has separate reserve and counter-account effects. Deletion-control N is not proof of permission or prohibition; the shared history-sequence check is distinct from authorization.

[Source profile](../../business-workflows.md#lp-payment)
