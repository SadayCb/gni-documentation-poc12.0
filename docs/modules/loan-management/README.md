# Loan Management

[← All Modules](../../index.md)

Loan lifecycle, tranche operations, category management, and related banking services.

## Application documentation

| Area | Purpose | Status |
|---|---|---|
| [Screen catalog](screens/README.md) | Screen inventory, user guides and technical references | 2204 static review candidate; other screens planned |
| [Business processes](business-processes/README.md) | Cross-screen workflows and handoffs | Planned; no verified flows yet |
| [Screen documentation standard](screen-documentation-standard.md) | Evidence requirements, templates, review and build gates | Defined |

## Packages

| Package | Scope | Documentation |
|---|---|---|
| `GAIA.LOAN_API` | Shared loan operations, accounts, payments, interest, schedules and accounting. | [Open package](loan-api/README.md) |
| `GAIA.LOAN_TRANCHE_API` | Tranche lifecycle, payment allocation, interest and repayment schedules. | [Open package](loan-tranche-api/README.md) |
| `GAIA.LOAN_CATEGORY_API` | Loan categories, court decisions, charge-off, loan closure and collection. | [Open package](loan-category-api/README.md) |

Each package includes **Overview**, **API Reference**, **Workflows**, **Data Model**, **Dependencies** and **Error Handling**. Existing package documents remain at their original paths; all 132 public methods were inherited unchanged from POC 11.0. Oracle runtime validation remains separate.
