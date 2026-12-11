# CREATE_ACCOUNT — Loan account creation

[← Operations](README.md) · [2204](../README.md)

## Description

Creates configured loan accounts/subaccounts through the loan service.

## Business Rules

Not listed as a manual operation. The metadata refers to OAPI; the upstream request construction and authorization are unverified.

## Operation Process

VALIDATE_ROW has an account-creation-specific lookup treatment, but still checks portfolio context. DO_NEW reads transaction account-detail rows and passes each account type to the shared account creation procedure. Created-account information, when returned, is staged for finalization. No dedicated plan replacement or tranche creation is established.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.VALIDATE_ROW and DO_NEW; [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account); [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process).

## Error Handling and Important Notes

Confirm account-type configuration, GL mapping and the upstream caller. A null or empty return does not prove account creation.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
