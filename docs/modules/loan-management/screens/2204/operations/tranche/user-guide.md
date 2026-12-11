# TRANCHE — Operation Guide

[← TRANCHE](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · **Operation Guide** · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

Use the [2204 User Guide](../../user-guide.md#initial-navigation) for common navigation and submission.

## Disbursement inputs

| Field / information | What to review |
|---|---|
| Loan document | Eligible contract and disbursement context |
| Operation amount | Requested positive principal; confirm any defaulted offered amount |
| Payment account | Applicable facility coordinates and currency |
| Commission | Applicable amount, range-based calculation and commission schedule choice |
| Tranche type and term | Applicable configured values for tranche-enabled loans |

## Preview

Review account details and the ordinary plan when enabled. For tranche-enabled loans review tranche-specific values instead. Do not interpret the zero allocation-helper input as zero principal. Check the resulting principal, applicable commission and plan against the approved disbursement terms.

Use the common [save and approval process](../../user-guide.md#save-and-approval). The instructions are source-derived; actual role permissions and operation-specific screen behavior require confirmation.
