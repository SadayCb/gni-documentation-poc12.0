# LP_PAYMENT — Operation Guide

[← LP_PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · **Operation Guide** · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

Use the [2204 User Guide](../../user-guide.md#initial-navigation) for common navigation and submission.

## Legal debt repayment checks

| Input / detail | What to review |
|---|---|
| Loan document | Eligible open contract with nonzero legal debt |
| Payment account | Approved funding account and relevant currency |
| Amount | Approved legal debt repayment amount |
| Account detail | Ordinary legal or written-off legal balance and applicable counterpart |

Review the applicable legal-account amounts and funding account. Do not assume ordinary manual-allocation or plan-preview controls are available: the corresponding features are absent in the supplied row. Confirm actual currency treatment and settlement with the accounting owner.

Use the common [save and approval process](../../user-guide.md#save-and-approval). The instructions are source-derived; actual role permissions and operation-specific screen behavior require confirmation.
