# PROLONGATION — Loan prolongation

[← Operations](README.md) · [2204](../README.md)

## Description

Named operation for prolongation with a partially implemented controller profile.

## Business Rules

Listed as a configured candidate, but no dedicated lookup or field features are defined.

## Operation Process

SET_MULTI_ITEM initializes the header amount from the shared TOTAL loan amount. No separate maturity-update feature or dedicated ordinary plan generation/application branch is established.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM; [LOAN_API.GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount). Related: [CHANGE_END_DATE](change-end-date.md).

## Error Handling and Important Notes

Do not assume this is equivalent to CHANGE_END_DATE. Confirm the authorized caller and actual maturity effect before use.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
