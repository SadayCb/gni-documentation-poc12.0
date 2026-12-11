# CLOSE_LIMIT — Limit closure

[← Operations](README.md) · [2204](../README.md)

## Description

Named configuration entry for resetting or closing a limit.

## Business Rules

Not listed as a manual operation. No dedicated lookup or field configuration is defined.

## Operation Process

No dedicated controller implementation or supported tranche dispatch is established. It must not be confused with the limit-reduction voucher within CLOSE or zero-limit behavior of the shared evaluator.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

Related but distinct: [CLOSE](close.md) and [LOAN_API.EVALUATE_LIMIT_AMOUNT](../../../loan-api/api-reference.md#evaluate-limit-amount).

## Error Handling and Important Notes

Confirm the actual caller and intended behavior before use.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
