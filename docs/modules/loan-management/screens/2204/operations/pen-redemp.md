# PEN_REDEMP — Penalty forgiveness

[← Operations](README.md) · [2204](../README.md)

## Description

Partial penalty-forgiveness configuration; actual debt reduction is not established.

## Business Rules

Disabled in the supplied operation list. Lookup requires open B/C loan and nonzero balance in an open PEN-group account.

## Operation Process

Amount and allocation controls are configured without a payment-account or ordinary plan feature. Generic allocation does not establish forgiveness or counter-account treatment. Tranche application does not list the code.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM (generic allocation path).

## Error Handling and Important Notes

Confirm approved waiver process and account mapping; do not treat allocation as debt reduction.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
