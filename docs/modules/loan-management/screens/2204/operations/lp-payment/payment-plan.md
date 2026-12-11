# LP_PAYMENT — Payment Plan Effects

[← LP_PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · **Payment Plan Effects** · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Ordinary loan

The ordinary plan feature is absent in the supplied LP_PAYMENT row. Although repayment-family copy/alignment and update-type branches include LP_PAYMENT in code, the supplied feature does not activate them. Do not infer a normal repayment-plan rewrite from these latent branches.

## Tranche-enabled loan

Applicable tranche PAYMENT service calls exist in the controller; the configuration does not explicitly enable a tranche selector. Verify the actual shared-service path before claiming tranche plan effects.

PLAN_CONTROL=N in A15. The absence of this control flag is not evidence that legal balance reconciliation is unnecessary.

See [Payment Plan Architecture](../../technical-reference.md#stage-52-payment-plan-changes) for common calculation and persistence.
