# TRANCHE — Payment Plan Effects

[← TRANCHE](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · **Payment Plan Effects** · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Ordinary loan

When KRD2204_1 is active, the controller prepares the ordinary plan from existing plan and account detail. For maturity before the logical date it adjusts or creates logical-date principal/interest rows. Otherwise the generation route adds new principal to the schedule calculation, resolves payment dates and grace periods and calls the shared schedule generator.

Initial disbursement uses grace values from the contract plan; later disbursement uses shared grace logic. Generated rows use status-specific principal and interest account types. Application snapshots and replaces persisted ordinary plan details and stages maximum plan date as plan-end metadata.

## Tranche-enabled loan

The ordinary feature is not active under this configuration. The controller delegates CREATE_TRANCHE with document, type, term, principal, interest commission, transaction FID and logical date. Tranche plan creation or merge is governed by the shared service.

## Commission schedule

Initial disbursement with positive commission and HAS_COM_SCHEDULE=Y can snapshot and insert commission schedule rows using facility dates and day-count type.

See [Payment Plan Architecture](../../technical-reference.md#stage-52-payment-plan-changes) for common calculation and persistence.
