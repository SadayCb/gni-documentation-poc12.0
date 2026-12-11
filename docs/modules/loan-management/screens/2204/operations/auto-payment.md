# AUTO_PAYMENT — Automatic repayment

[← Operations](README.md) · [2204](../README.md)

## Description

Represents automated loan collection orchestration, rather than a separate manual repayment action.

## Business Rules

Not listed as a manual operation; marked for end-of-day processing in configuration. Live scheduler registration is unverified.

## Operation Process

The shared automatic payment service selects eligible contracts, prioritizes due amounts and overdue duration, refreshes available funds, allocates payments and stages details. Actual headers use PAYMENT, WOFF_PAYMENT or LP_PAYMENT depending on loan status and the resolved operation. Ordinary and tranche allocation routes differ.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No separate AUTO_PAYMENT voucher template; the resolved repayment operation governs applicable accounting.

## Dependencies

[LOAN_API.DO_AUTO_PAYMENT](../../../loan-api/api-reference.md#do-auto-payment); [PAYMENT](payment.md), [WOFF_PAYMENT](woff-payment.md), [LP_PAYMENT](lp-payment.md).

## Error Handling and Important Notes

Use the authorized background service; do not assume job timing, successful collection or identical behavior for every loan.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
