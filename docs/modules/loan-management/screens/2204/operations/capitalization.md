# CAPITALIZATION — Interest capitalization

[← Operations](README.md) · [2204](../README.md)

## Description

Named capitalization operation with a partial proposed-information calculation.

## Business Rules

Listed as a configured candidate, but no dedicated lookup or field features are defined.

## Operation Process

The controller initializes the TOTAL header amount. Inside the proposed-information path, code adds interest to principal and sets proposed interest to zero; the supplied operation configuration does not enable that path. No explicit plan-generation or application branch establishes capitalization.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM; [LOAN_API.GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount).

## Error Handling and Important Notes

Do not interpret a proposed calculation as a principal/interest transfer. Confirm the executable route and accounting before use.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
