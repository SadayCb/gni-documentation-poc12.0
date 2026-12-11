# INT_REDEMP — Interest forgiveness

[← Operations](README.md) · [2204](../README.md)

## Description

Partial interest-forgiveness configuration; debt forgiveness posting is not established.

## Business Rules

Disabled in the supplied operation list. Lookup requires open B/C loan and nonzero balance in an open INT, INT_TRS, OVD_INT or INT_VIRT group account.

## Operation Process

Amount and allocation controls are defined, but the payment-account feature is absent. Generic amount/manual-allocation paths can prepare detail. Ordinary plan feature is conditional, yet the code is absent from explicit copy/generation lists. Tranche application does not list this code.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM and the conditional UPDATE_PAYMENT_PLAN path.

## Error Handling and Important Notes

Do not perform as a standard manual action; confirm waiver authorization, plan preservation and accounting implementation.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
