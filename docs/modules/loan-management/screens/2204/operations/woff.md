# WOFF — Loan write-off

[← Operations](README.md) · [2204](../README.md)

## Description

Moves an eligible loan into written-off status and applies the configured plan, account and reserve effects.

## Business Rules

Open B/C contract not already WOFF. The controller checks configured risk-group eligibility (default five, with an all-groups override).

## Operation Process

Review eligible loan, account balances and proposed stop information. Document selection stages an all-group stop from logical date to maturity with calculation disabled and initializes TOTAL amount. DO_NEW stages WOFF status and payment order, reserve description, category changes and stop intervals. Ordinary plan maps paid portions to original closed rows and open amounts to written-off account types; generation is gated by existing maturity. Tranche loans delegate to the tranche service.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

26 templates across 13 groups: reserve debit / normal loan credit; written-off account debit / counter-account credit. Query uses nonzero staged payable amounts; reserve mapping and local-currency treatment depend on group. No explicit sequence. Missing target accounts require reconciliation.

## Dependencies

KRD2204_0_API.VALIDATE_ROW, SET_MULTI_ITEM, UPDATE_PAYMENT_PLAN and DO_NEW; [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation); LOAN_CATEGORY.

## Error Handling and Important Notes

Verify risk rule, stop dates, reserve/counter mappings and target accounts. This is configured implementation, not a regulatory write-off determination.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
