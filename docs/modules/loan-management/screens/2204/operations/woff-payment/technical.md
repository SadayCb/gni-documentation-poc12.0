# WOFF_PAYMENT — Technical Implementation

[← WOFF_PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · **Technical Implementation** · [Operation Errors](errors-qa.md)

## Operation-specific integration

| Source | Responsibility |
|---|---|
| A15 182–284 | Written-off selection, features and voucher query |
| A02 2731–2923 | Applicable ordinary/tranche allocation and staged detail |
| A02 1459–2274 | Ordinary repayment plan path where enabled |
| A02 925–965, 1141–1195 | Applicable persisted ordinary plan or tranche PAYMENT application |
| A23 | Thirteen groups with three sequenced roles each |

The shared ordinary allocation and [tranche operation](../../../../loan-tranche-api/api-reference.md#do-tranche-operation) services are used as applicable. See [ordinary allocation](../../../../loan-api/api-reference.md#generate-allocated-payment-list). No operation-specific status restoration is established. The PAYMENT/LP_PAYMENT update-type validation in A02 691–694 does not explicitly name WOFF_PAYMENT; do not assume identical validation coverage.

[Dynamic fields](../../technical-reference.md#stage-2-dynamic-field-configuration) · [Transaction lifecycle](../../technical-reference.md#stage-45-transaction-lifecycle) · [Shared integration](../../technical-reference.md#stage-46-shared-api-integration)
