# CLOSE — Payment Plan Effects

[← CLOSE](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · **Payment Plan Effects** · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Ordinary loan

KRD2204_1 is absent in the supplied CLOSE configuration. Although code contains a latent closure branch inside the ordinary plan gate, do not infer ordinary plan replacement. The schedule-update flag is N and type is zero.

## Tranche-enabled loan

The applicable shared allocation/payment path handles tranche-enabled closure. The actual tranche plan and balance effects require the shared service contract and runtime evidence.

## Commission plan

The closure branch can snapshot and align remaining commission schedule information. A negative remaining commission triggers an error; a nonnegative amount is passed to the shared alignment routine. Plan-control flag N is distinct from the actual requirement to reconcile settlement.

See [Payment Plan Architecture](../../technical-reference.md#stage-52-payment-plan-changes) for common calculation and persistence.
