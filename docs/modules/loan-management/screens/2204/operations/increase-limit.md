# INCREASE_LIMIT — Increase loan limit

[← Operations](README.md) · [2204](../README.md)

## Description

Records an increase in the cumulative approved loan limit.

## Business Rules

Open eligible credit-line, card-line or overdraft contract with a nonclosed LIM account and eligible disbursement status.

## Operation Process

Review the requested increase and current limit/account information. The amount remains separate from payment allocation (the ordinary helper receives zero). DO_NEW adds the header amount to the cumulative limit-increased value, treating null as zero. No ordinary plan replacement or tranche repayment call is configured. A dedicated positive/upper-limit check is not established here.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

One conditional voucher: debit passive counter-account, credit customer limit account. The query supplies literal zero, so a nonzero posting cannot be inferred.

## Dependencies

KRD2204_0_API.SET_MULTI_ITEM and DO_NEW. No operation-specific EVALUATE_LIMIT_AMOUNT call was found.

## Error Handling and Important Notes

Confirm approved limit, product eligibility and subsequent available-limit reconciliation.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
