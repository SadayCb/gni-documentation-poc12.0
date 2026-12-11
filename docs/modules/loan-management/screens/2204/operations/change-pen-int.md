# CHANGE_PEN_INT — Change penalty rate

[← Operations](README.md) · [2204](../README.md)

## Description

Changes the proposed penalty-rate settings.

## Business Rules

Open B/C loan, excluding LZ; written-off status is excluded by validation.

## Operation Process

Review the proposed penalty rate and preserve unrelated interest values. The common rate block stages both rate fields and replaces floating-rate rows even though only penalty editing is enabled. No ordinary plan/stop-update feature is configured. Tranche dispatch permits the code without a tranche repayment call.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM and DO_NEW; LOAN_FLOW_RATIO_INFO.

## Error Handling and Important Notes

Confirm the saved rate and unaffected interest settings. No stop removal, re-accrual or cash transfer is established.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
