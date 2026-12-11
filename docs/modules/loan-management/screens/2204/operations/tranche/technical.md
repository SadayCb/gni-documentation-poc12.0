# TRANCHE — Technical Implementation

[← TRANCHE](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · **Technical Implementation** · [Operation Errors](errors-qa.md)

## Operation-specific call sites

| Source | Responsibility |
|---|---|
| A02 642–726 | VALIDATE_ROW: eligibility, portfolio and positive amount |
| A02 2350–2361, 2572–2592, 2775–2815 | Form defaults, account selection, commission and amount handling |
| A02 1459–2274 | Ordinary plan preparation; maturity-dependent paths |
| A02 925–965 | Applicable ordinary plan application |
| A02 967–1022 | Conditional commission schedule, metadata staging and tranche creation |

The ordinary plan replacement occurs before the TRANCHE branch; commission schedule creation precedes CREATE_TRANCHE within that branch. Account creation/finalization and conditional booking follow shared controller mechanisms.

| Shared method | Role |
|---|---|
| [CREATE_SCHEDULE](../../../../loan-api/api-reference.md#create-schedule) | Ordinary schedule generation |
| [GET_COMMISSION_SCHEDULE](../../../../loan-api/api-reference.md#get-commission-schedule) | Commission schedule |
| [CREATE_TRANCHE](../../../../loan-tranche-api/api-reference.md#create-tranche) | Separate tranche creation |
| [FINALIZE_ADDTIONAL_PROCESS](../../../../loan-api/api-reference.md#finalize-addtional-process) | Apply staged metadata |

Shared service implementations are inherited references; dispatch and actual financial effects are not verified.

[Dynamic fields](../../technical-reference.md#stage-2-dynamic-field-configuration) · [Transaction lifecycle](../../technical-reference.md#stage-45-transaction-lifecycle) · [Shared integration](../../technical-reference.md#stage-46-shared-api-integration)
