# LP_PAYMENT — Technical Implementation

[← LP_PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · **Technical Implementation** · [Operation Errors](errors-qa.md)

## Operation-specific integration

| Source | Responsibility |
|---|---|
| A15 703–832 | Legal-balance lookup, five features and two voucher routes |
| A02 642–726 | Eligibility/portfolio checks and PAYMENT/LP_PAYMENT update-type validation |
| A02 2731–2923 | Applicable allocation path |
| A02 1141–1195 | Applicable tranche PAYMENT service |
| A23/A24 | Four voucher templates, legal account types and amount interpretation |

The ordinary plan code has latent LP_PAYMENT branches, but the supplied row lacks KRD2204_1. See [ordinary allocation](../../../../loan-api/api-reference.md#generate-allocated-payment-list) and [tranche operation](../../../../loan-tranche-api/api-reference.md#do-tranche-operation). Actual eligibility, account visibility and currency handling require approved fixtures.

[Dynamic fields](../../technical-reference.md#stage-2-dynamic-field-configuration) · [Transaction lifecycle](../../technical-reference.md#stage-45-transaction-lifecycle) · [Shared integration](../../technical-reference.md#stage-46-shared-api-integration)
