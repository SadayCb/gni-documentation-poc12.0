# PAYMENT — Loan repayment

Kredit üzrə ödəniş

[← Operation catalog](../README.md) · [2204 overview](../../portal.md)

Repay outstanding obligations of an eligible open loan. Allocation, ordinary repayment-plan changes and tranche processing are separate, configuration-dependent effects.

| Quick facts | Source-observed scope |
|---|---|
| Operation list | Valid candidate in A28; actual eligibility and permission unverified |
| Loan types | Ordinary and tranche-enabled routes |
| Accounting | 15 voucher templates / 15 groups |
| Ordinary plan | Conditional on no tranche information |
| Test | OP-04 — P0, NOT RUN |

> **Review candidate:** These are source-derived rules and review steps, not a confirmed production workflow. Actual approval, posting, balances and recovery must be verified by authorized owners.

## Operation details

Choose the topic that matches your task. Each topic has its own page and uses standard Markdown.

| Topic | What you will find |
|---|---|
| [Business logic](business-logic.md) | Eligibility, business rules and expected effects |
| [User guide](user-guide.md) | Review steps, fields and submission |
| [Accounting](accounting.md) | Voucher configuration and journal roles |
| [Payment plan](payment-plan.md) | Ordinary and tranche-specific plan behavior |
| [Technical](technical.md) | Controller routines, flow and shared API links |
| [Errors & QA](errors-qa.md) | Error references and acceptance cases |

## Sources and review status

A02 controller, A14 fields, A15 operation definition, A23 voucher extract, A28 reported operation list; [source register](../../README.md#evidence-register). All content is migrated from the original static review; no new source audit, financial execution or approval was performed. The [original PAYMENT profile](../../business-workflows.md#payment) remains preserved as the migration baseline.

