# PAYMENT — Errors & QA

[← PAYMENT overview](README.md) · [Operation catalog](../README.md) · [2204 overview](../../portal.md)

[Business logic](business-logic.md) · [User guide](user-guide.md) · [Accounting](accounting.md) · [Payment plan](payment-plan.md) · [Technical](technical.md) · **Errors & QA**

> **Review candidate:** Source-derived documentation; runtime verification and approvals remain pending.

## Common review targets

| Catalog ID | Symptom / review target |
|---|---|
| E03 / E04 | Loan eligibility / lookup cardinality |
| E07 | Unsupported schedule-update type |
| E22 | Payment-account currency mismatch |
| E25 | Ordinary allocation failure |
| E27 | Concurrent header change |
| E36 | Transaction controller failure |

Actual user-facing messages and rollback behavior are not verified. If a financial outcome is uncertain, reconcile it through the approved internal process before retrying.

## Acceptance cases

| Test | Scope | Status |
|---|---|---|
| OP-04 | Partial, full, excess and manual repayment; ordinary/tranche variants | NOT RUN |
| SYS-13 | Schedule update types and payment amounts | NOT RUN |
| SYS-18 / SYS-20 | Voucher/ledger reconciliation and preparation/posting | NOT RUN |
| ERR-07 / ERR-22 | Schedule validation and account currency | NOT RUN |

[Error catalog](../../error-handling.md#stage-54-error-handling-catalog) · [Canonical QA matrix](../../qa-matrix.md) · [Reversal review](../../technical-reference.md#stage-53-reversal-and-transaction-recovery)

---

[Business logic](business-logic.md) · [User guide](user-guide.md) · [Accounting](accounting.md) · [Payment plan](payment-plan.md) · [Technical](technical.md) · **Errors & QA**

[Source register and review status](README.md#sources-and-review-status)
