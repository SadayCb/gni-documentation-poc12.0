# PAYMENT — Technical Implementation

[← PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · **Technical Implementation** · [Operation Errors](errors-qa.md)

## Main execution boundaries

```mermaid
flowchart TD
  A["Page 3: amount / allocation event"] --> B{"Applicable loan path"}
  B -->|Ordinary| C["Shared allocation"]
  B -->|Tranche| D["Tranche ALLOCATE"]
  C --> E["Staged detail / applicable preview"]
  D --> E
  E --> F["Save and broker handoff"]
  F -.-> G["Approval / dispatch not verified"]
  G -.-> H["Controller application"]
  H --> I["Applicable posting and history"]
```

Solid edges represent source-observed responsibilities, not a verified complete runtime sequence. Dotted edges mark the unverified workflow boundary.

| Routine / evidence | Responsibility |
|---|---|
| A02 642–726 | VALIDATE_ROW: eligibility, portfolio and schedule-type checks |
| A02 2731–2923 | SET_MULTI_ITEM: allocation events and staged details |
| A02 1459–2274 | UPDATE_PAYMENT_PLAN: conditional ordinary-plan processing |
| A02 925–965, 1141–1195 | DO_NEW: applicable ordinary or tranche application |
| [LOAN_API allocation](../../../../loan-api/api-reference.md#generate-allocated-payment-list) | Shared ordinary allocation |
| [LOAN_TRANCHE_API operation](../../../../loan-tranche-api/api-reference.md#do-tranche-operation) | Shared tranche allocation/application |

The shared API references are inherited documentation, not newly audited package bodies.

[Dynamic fields](../../technical-reference.md#stage-2-dynamic-field-configuration) · [Transaction lifecycle](../../technical-reference.md#stage-45-transaction-lifecycle) · [Shared integration](../../technical-reference.md#stage-46-shared-api-integration)
