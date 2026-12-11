# WOFF_PAYMENT — Payment Plan Effects

[← WOFF_PAYMENT](README.md) · [2204](../../portal.md)

[Business Logic](business-logic.md) · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · **Payment Plan Effects** · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Ordinary loan

The configured ordinary plan feature is conditional on no tranche information. The repayment family can copy/align existing plan rows, generate a schedule for update types 1/2, or recalculate interest for types 3/4, subject to applicable allocation and constraints. Type 0 has no dedicated regeneration or interest-recalculation branch. Exact option labels are unverified.

## Tranche-enabled loan

Applicable tranche allocation and PAYMENT application routes are separate. The configured selector is conditional, and the row does not explicitly enable KRD2204_7. Verify the effective UI and shared plan behavior rather than assuming the ordinary plan path applies.

Plan control Y applies in the applicable APEX/SS route; it does not establish a successful control result.

See [Payment Plan Architecture](../../technical-reference.md#stage-52-payment-plan-changes) for common calculation and persistence.
