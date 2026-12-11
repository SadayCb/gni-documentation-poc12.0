# DECREASE_LIMIT — Decrease loan limit

[← Operations](README.md) · [2204](../README.md)

## Description

Records a decrease in the cumulative approved loan limit.

## Business Rules

Open eligible credit-line, card-line or overdraft contract with nonclosed LIM account and eligible disbursement status.

## Operation Process

Review requested decrease and current limit. JUSTDOIT calls the shared limit evaluator before DO_NEW; the latter adds the header amount to the cumulative limit-decreased value. The observed call order does not establish that evaluation already includes the new decrease. No ordinary plan replacement or tranche repayment call is configured.

For common screen actions and submission, see the [User Guide](../user-guide.md).

## Accounting

One conditional voucher: debit customer limit account, credit passive counter-account. The query supplies literal zero; actual posting requires reconciliation.

## Dependencies

KRD2204_0_API.JUSTDOIT and DO_NEW; [LOAN_API.EVALUATE_LIMIT_AMOUNT](../../../loan-api/api-reference.md#evaluate-limit-amount).

## Error Handling and Important Notes

Check approved decrease and used/available limit before and after processing. The shared evaluator's documented scope is credit/card lines, not every overdraft in the UI lookup.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
