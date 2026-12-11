# STOP_INT — Stop interest calculation

[← Operations](README.md) · [2204](../README.md)

## Description

Changes the interest-stop settings and applicable ordinary repayment plan.

## Business Rules

Open B/C loan, excluding LZ and loans with tranche information.

## Operation Process

Review proposed stop intervals, groups and calculation-in-stop flag. The all-interest-stop branch takes precedence over penalty-only and replaces document stop rows. Ordinary plan generation can use proposed stop information when existing maturity has not passed; if calculation-in-stop is disabled, virtual-interest balance contributes to proposed remaining interest.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM, UPDATE_PAYMENT_PLAN and DO_NEW; [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule).

## Error Handling and Important Notes

Confirm interval boundaries and resulting plan. Stopping calculation does not itself forgive accrued debt.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
