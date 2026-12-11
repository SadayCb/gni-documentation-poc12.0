# UN_WOFF — Restore written-off loan

[← Operations](README.md) · [2204](../README.md)

## Description

Restores the configured normal loan status and maps outstanding written-off balances back to normal roles.

## Business Rules

Open B/C loan already marked WOFF.

## Operation Process

Review account and plan mappings. DO_NEW stages status NORM and payment order DEFAULT. Ordinary plan retains paid history and maps open amounts back to normal account types without the explicit WOFF regeneration path. Tranche loans delegate to the applicable service. No symmetric clearing of reserve description, category or stop intervals is established.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

24 templates across 12 groups: normal loan debit / reserve credit; counter-account debit / written-off account credit. Query uses nonzero payable balance, not staged payment amount. No explicit sequence; no matching legal-principal restoration group in supplied mapping.

## Dependencies

KRD2204_0_API.UPDATE_PAYMENT_PLAN and DO_NEW; [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation).

## Error Handling and Important Notes

Do not assume complete reversal of WOFF or automatic interest resumption. Reconcile missing groups and currency treatment.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
