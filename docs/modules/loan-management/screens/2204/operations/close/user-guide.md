# CLOSE — Operation Guide

[← CLOSE](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · **Operation Guide** · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

Use the [2204 User Guide](../../user-guide.md#initial-navigation) for common navigation and submission.

## Closure checks

| Information | What to review |
|---|---|
| Loan document | Open eligible loan and authorized settlement context |
| Settlement amount | Calculated total and corresponding account balances |
| Account details | Outstanding balances and applicable limit amount |
| Commission | Remaining commission plan where applicable |
| Collateral | Applicable closure-related guarantee handling |

## Before submission

Review the calculated settlement and confirm applicable commission and collateral conditions. The ordinary schedule-update flag is reset and type is zero; do not use ordinary repayment schedule choices as closure instructions. For tranche-enabled loans review applicable tranche settlement detail. Confirm actual ledger, account and contract status after approved processing.

Use the common [save and approval process](../../user-guide.md#save-and-approval). The instructions are source-derived; actual role permissions and operation-specific screen behavior require confirmation.
