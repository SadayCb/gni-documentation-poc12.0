# PAYMENT — Operation Guide

[← PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · **Operation Guide** · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

Use the [2204 User Guide](../../user-guide.md#initial-navigation) for opening, saving and reviewing an operation. This page covers repayment-specific inputs and checks.

## Before starting

Confirm [PAYMENT eligibility](business-logic.md#purpose-and-eligibility), the approved funding account and repayment amount.

## Review payment details

<a id="review-and-submit"></a>

| Input | PAYMENT-specific check |
|---|---|
| Əməliyyat Növü | Select PAYMENT, not WOFF_PAYMENT or LP_PAYMENT |
| Sənəd № | Eligible open loan outside write-off status |
| Əməliyyat Məbləği | Approved repayment amount |
| Cari hesab | Applicable funding account; review currency compatibility |
| Bölgülənmə Növü | Review standard or manual allocation |
| Cədvəl Yenilənməsi | Review approved update choice where available |

## Allocation and preview

1. Review the selected funding account, amount, loan balances and allocated account details.
2. Where manual allocation is enabled, review adjusted detail amounts and the resulting operation amount.
3. For an ordinary loan, review the applicable schedule update and staged plan. For a tranche-enabled loan, review the tranche details instead.

See [Payment Plan Effects](payment-plan.md) for applicable calculation branches. Exact update-type display labels and permitted choices require confirmation.

Proceed using the common [save and approval process](../../user-guide.md#save-and-approval). Reconcile the repayment outcome to the approved allocation, applicable plan and financial movements.

No PAYMENT-specific runtime screenshot or demonstrated approval was supplied. The observed field labels come from the general screen.
