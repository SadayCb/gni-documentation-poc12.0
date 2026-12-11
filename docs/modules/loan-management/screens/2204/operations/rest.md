# REST — Loan restructuring

[← Operations](README.md) · [2204](../README.md)

## Description

Changes multiple proposed loan conditions, including repayment schedule, maturity, rates and stop intervals.

## Business Rules

Open B/C loan without tranche information.

## Operation Process

Review current and proposed principal/interest, schedule, maturity, rate, penalty and stop settings. The header total is initialized separately from plan-enabled amounts. Ordinary plan generation uses proposed parameters and does not start with the initial ordinary copy branch; retention of paid history needs confirmation. DO_NEW applies schedule and maturity, rate/flag changes, replaces applicable floating-rate and stop intervals and replaces the ordinary plan. All-interest stop takes precedence over penalty-only stop.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM, UPDATE_PAYMENT_PLAN and DO_NEW; [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule); LOAN_FLOW_RATIO_INFO, SS_KRD2204_5_LOG and SS_KRD2204_6_LOG.

## Error Handling and Important Notes

Review approved restructuring terms and preserved paid history. This route does not establish a new contract, refinancing or a principal transfer.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
