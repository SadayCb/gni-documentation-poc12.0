# CHANGE_INT — Change interest rate

[← Operations](README.md) · [2204](../README.md)

## Description

Changes interest-rate settings and the applicable repayment plan.

## Business Rules

Open B/C loan, excluding LZ; written-off status is excluded by validation.

## Operation Process

Review proposed interest/penalty values, floating-rate intervals and applicable plan preview. The common rate block stages both rates and replaces floating-rate rows. Ordinary plan generation is gated by existing maturity; tranche-enabled loans use the applicable tranche service with persisted details and schedule parameters.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM, UPDATE_PAYMENT_PLAN and DO_NEW; [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule); [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation); LOAN_FLOW_RATIO_INFO.

## Error Handling and Important Notes

Confirm interval coverage, unrelated rate preservation and plan effects. No stop removal or backdated accrual is established.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
