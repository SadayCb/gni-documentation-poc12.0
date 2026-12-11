# PAYMENT — Payment plan

[← PAYMENT overview](README.md) · [Operation catalog](../README.md) · [2204 overview](../../portal.md)

[Business logic](business-logic.md) · [User guide](user-guide.md) · [Accounting](accounting.md) · **Payment plan** · [Technical](technical.md) · [Errors & QA](errors-qa.md)

> **Review candidate:** Source-derived documentation; runtime verification and approvals remain pending.

## Ordinary loan

The controller can copy and align existing rows, generate a schedule or recalculate interest depending on the enabled feature, allocated principal and update type.

| Update type | Source-derived branch |
|---|---|
| 0 | Applicable copy/alignment; no dedicated regeneration or interest-recalculation branch |
| 1 / 2 | Schedule generation, subject to compatibility checks |
| 3 / 4 | Interest recalculation, subject to applicable allocation and calculation conditions |

Exact business labels and allowed choices have not been verified. The displayed plan is staged information; normal application uses persisted plan detail when the ordinary-plan feature is active.

## Tranche-enabled loan

Allocation delegates the tranche service in ALLOCATE mode, while application uses PAYMENT mode. Do not use ordinary-plan calculations as an unconditional description of this route.

[Full plan mechanism](../../technical-reference.md#stage-52-payment-plan-changes) · [Plan review guidance](../../user-guide.md#schedule-preview)

---

[Business logic](business-logic.md) · [User guide](user-guide.md) · [Accounting](accounting.md) · **Payment plan** · [Technical](technical.md) · [Errors & QA](errors-qa.md)

[Source register and review status](README.md#sources-and-review-status)
