# STOP_PEN_INT — Stop penalty calculation

[← Operations](README.md) · [2204](../README.md)

## Description

Changes penalty-only stop intervals without replacing unrelated stop groups.

## Business Rules

Open B/C loan, excluding LZ; the lookup does not explicitly exclude tranche loans.

## Operation Process

Review proposed penalty stop dates and PEN group. DO_NEW replaces only PEN stop rows, preserving other groups. No ordinary plan feature is configured. Tranche-enabled dispatch permits the code without a tranche repayment call.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM and DO_NEW; proposed stop details.

## Error Handling and Important Notes

Verify dates, group selection and preservation of non-penalty stops.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
