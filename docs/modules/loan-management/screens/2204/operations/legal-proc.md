# LEGAL_PROC — Recognize legal debt

[← Operations](README.md) · [2204](../README.md)

## Description

Recognizes an approved legal-principal amount through configured accounting.

## Business Rules

Open B/C contract; no explicit loan-status exclusion in the lookup.

## Operation Process

Review loan document, approved legal amount and account detail. The amount is independent of repayment allocation; the ordinary helper receives zero while the header retains the requested amount. No dedicated loan-status change or ordinary plan replacement. Tranche dispatch allows the code without a tranche repayment call.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

One SINGLE_ROW template: debit legal principal, credit configured counter-account. Query uses header amount and facility legal-principal account. Confirm currency and counter-account resolution.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM, DO_NEW and BOOK_NEW (shared paths); LOAN_OPERATION_VOUCHER.

## Error Handling and Important Notes

Check missing or ambiguous account lookup, approved legal amount and actual ledger. Distinguish recognition from LP_PAYMENT.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
