# DEL_FROM_NPL — Written-off loan closure route

[← Operations](README.md) · [2204](../README.md)

## Description

Closure-related controller route; the actual external entry is not established.

## Business Rules

Not listed as a manual operation. No dedicated lookup or feature configuration. Written-off validation permits the code but does not establish its own eligibility check.

## Operation Process

JUSTDOIT books before DO_NEW. The closure branch stages disbursement status D and closing date/time, closes loan accounts and calls the collateral helper; that helper only performs release/reversal for CLOSE. CLOSE-only commission alignment does not apply. DO_ERASE can request account reopening and shared reversal. No enabled ordinary plan feature or supported tranche route is established.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.JUSTDOIT, DO_NEW, DO_ERASE and DO_COLLATERAL_OUT; [LOAN_API.CHANGE_ACCOUNT_STATUS](../../../loan-api/api-reference.md#change-account-status); [LOAN_API.REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update).

## Error Handling and Important Notes

Do not assume extinguishment of written-off balance, successful collateral release or approved manual closure. Confirm external caller and accounting.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
