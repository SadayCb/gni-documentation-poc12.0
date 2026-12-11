# DISBURSE_LOAN — Initial loan disbursement

[← Operations](README.md) · [2204](../README.md)

## Description

Represents initial disbursement of an existing loan contract.

## Business Rules

Not listed as a manual operation. The upstream entry point, initial loan/facility creation and authorization have not been established.

## Operation Process

The voucher query reads the operation header, loan and facility; it projects principal, currency conversion, facility payment account and limit/counter-account information. Where dispatched to 2204, common validation, application, booking and history apply. No dedicated ordinary plan or tranche creation branch is established.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

SINGLE_ROW voucher input exists but no matching voucher template is present. Debit/credit roles and actual posting are unverified.

## Dependencies

KRD2204_0_API.JUSTDOIT, DO_NEW and BOOK_NEW (common pipeline); [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries).

## Error Handling and Important Notes

Do not use as a manual disbursement instruction. Confirm the approved upstream caller and mappings.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
