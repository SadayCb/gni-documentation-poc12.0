# PAYMENT — Business logic

[← PAYMENT overview](README.md) · [Operation catalog](../README.md) · [2204 overview](../../portal.md)

**Business logic** · [User guide](user-guide.md) · [Accounting](accounting.md) · [Payment plan](payment-plan.md) · [Technical](technical.md) · [Errors & QA](errors-qa.md)

> **Review candidate:** Source-derived documentation; runtime verification and approvals remain pending.

## Purpose and eligibility

- Select an eligible open contract with the applicable disbursement status, outside write-off status (A15 367–445).
- The selected document drives configured account, amount, allocation and schedule controls.
- Written-off and legal-process debt have distinct operation profiles: [WOFF_PAYMENT](../../business-workflows.md#woff-payment) and [LP_PAYMENT](../../business-workflows.md#lp-payment).

## Outcome

Applicable loan-account movements, payment allocation and plan updates are expected; their actual amounts, approved allocation priorities and posting outcome require validation.

**Ordinary versus tranche-enabled:** ordinary loans use the shared allocation service and gated plan preparation. Tranche-enabled loans use a separate tranche allocation/application contract.

| Business control | Source-derived behavior |
|---|---|
| Account selection | Payment account required under applicable feature |
| Allocation | Standard/manual allocation available subject to field conditions |
| Schedule update | Update type and plan applicability are conditional |
| Plan control | Y in A15, for applicable APEX/SS execution path |
| Delete control | Y in A15; later-operation sequence check is separate from deletion authorization |

[Original business profile](../../business-workflows.md#payment) · [Business validation](../../business-validation.md)

---

**Business logic** · [User guide](user-guide.md) · [Accounting](accounting.md) · [Payment plan](payment-plan.md) · [Technical](technical.md) · [Errors & QA](errors-qa.md)

[Source register and review status](README.md#sources-and-review-status)
