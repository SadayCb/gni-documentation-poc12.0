# PAYMENT — Accounting

[← PAYMENT overview](README.md) · [Operation catalog](../README.md) · [2204 overview](../../portal.md)

[Business logic](business-logic.md) · [User guide](user-guide.md) · **Accounting** · [Payment plan](payment-plan.md) · [Technical](technical.md) · [Errors & QA](errors-qa.md)

> **Review candidate:** Source-derived documentation; runtime verification and approvals remain pending.

## Configured voucher summary

| Attribute | PAYMENT |
|---|---|
| Query result | MULTI_ROW |
| Voucher templates | 15 |
| Groups | 15 |
| Explicit local amount mappings | None in supplied extract |

| Movement | Debit role | Credit role |
|---|---|---|
| Ordinary repayment | Funding account | Applicable loan account |
| Conditional limit restoration | Configured counter-account direction | Configured limit-related role |

The second branch is distinct from ordinary customer funding and applies to eligible revolving-loan context. Exact account coordinates, monetary amounts and applicable conditions require accounting-owner review.

Journal preparation (CREATE) and posting (POST) are separate shared-service actions. Do not infer actual posted lines from template count. Verify currency conversion, rounding and ledger balances against approved expectations.

[Voucher engine and journal lifecycle](../../technical-reference.md#stage-51-accounting-and-voucher-architecture) · [Accounting business review](../../business-workflows.md#stage-51-accounting-business-review)

---

[Business logic](business-logic.md) · [User guide](user-guide.md) · **Accounting** · [Payment plan](payment-plan.md) · [Technical](technical.md) · [Errors & QA](errors-qa.md)

[Source register and review status](README.md#sources-and-review-status)
