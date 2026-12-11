# CLOSE — Technical Implementation

[← CLOSE](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · **Technical Implementation** · [Operation Errors](errors-qa.md)

## Operation-specific call sites

| Source | Responsibility |
|---|---|
| A02 1338–1425 | Closure books before DO_NEW; history follows application passes |
| A02 1040–1067 | Account closure and conditional commission alignment/error |
| A02 1141–1195 | Applicable tranche PAYMENT branch |
| A02 1246–1263 | Erasure: applicable tranche deletion, account reopening, collateral helper and shared reversal |

| Shared method | Role |
|---|---|
| [CHANGE_ACCOUNT_STATUS](../../../../loan-api/api-reference.md#change-account-status) | Account status requests |
| [DO_COM_SCHEDULE_ALLIGNMENT](../../../../loan-api/api-reference.md#do-com-schedule-allignment) | Commission alignment |
| [DO_TRANCHE_OPERATION](../../../../loan-tranche-api/api-reference.md#do-tranche-operation) | Applicable tranche settlement |
| [CREATE_LOAN_HISTORY](../../../../loan-api/api-reference.md#create-loan-history) | Operation history |

Actual collateral release/reversal is CLOSE-specific in the local helper. Broker dispatch, guarantee implementation and ledger recovery remain external evidence gaps. See [shared reversal](../../technical-reference.md#stage-53-reversal-and-transaction-recovery).

[Dynamic fields](../../technical-reference.md#stage-2-dynamic-field-configuration) · [Transaction lifecycle](../../technical-reference.md#stage-45-transaction-lifecycle) · [Shared integration](../../technical-reference.md#stage-46-shared-api-integration)
