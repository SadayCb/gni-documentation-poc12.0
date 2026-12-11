# UPD_SCHEDULE — Change repayment schedule

[← Operations](README.md) · [2204](../README.md)

## Description

Changes the repayment schedule parameters for an ordinary loan.

## Business Rules

Open contract in disbursement state B/C, without tranche information, excluding LZ loan type.

## Operation Process

Review proposed schedule type, payment dates/day, principal/interest periods, grace and same-annuity choice. Initial plan amounts use regular MAIN/INT groups. The proposed maturity starts from the existing maturity. The controller copies/aligns plan rows and can regenerate if existing maturity has not passed; DO_NEW applies the proposed schedule values and replaces applicable plan rows.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM, UPDATE_PAYMENT_PLAN and DO_NEW; [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule).

## Error Handling and Important Notes

Verify paid rows, plan totals, dates and grace settings; actual plan-end date may differ from unchanged contract maturity.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
