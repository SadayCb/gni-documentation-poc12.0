# CHANGE_END_DATE — Change contractual maturity

[← Operations](README.md) · [2204](../README.md)

## Description

Changes the loan maturity and prepares the applicable ordinary repayment plan.

## Business Rules

Open B/C contract without tranche information. The lookup does not explicitly exclude LZ.

## Operation Process

Review proposed begin date, term and maturity; the term event calculates proposed end date. DO_NEW stages maturity for contract, facility and plan records. Ordinary plan preparation copies/aligns rows and can regenerate when existing maturity has not passed. The actual generated plan end is recorded separately.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

No dedicated voucher query or template is configured for this operation. This does not rule out effects through shared services or other callers.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM, UPDATE_PAYMENT_PLAN and DO_NEW; [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule).

## Error Handling and Important Notes

Check existing maturity, approved new term and resulting contract/plan maturity; no extension approval or independent cash movement is established.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
