# WOFF_PAYMENT — Written-off debt repayment

[← 2204 — Operations](../README.md#operations)

## Description

Ümidsiz kredit üzrə ödəniş

Repay eligible written-off loan debt without assuming restoration of normal loan status.

**On this page:** [Business Rules](#business-rules) · [Operation Fields and Process](#operation-fields-and-process) · [Payment Plan](#payment-plan) · [Accounting](#accounting) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

---

## Business Rules

### Eligibility

Configured lookup targets open written-off contracts in eligible disbursement statuses.

### Business rules

| Control | Behavior |
|---|---|
| Payment account and amount | Applicable payment information and funding controls enabled |
| Allocation | Account detail, payment and counter features; standard/manual allocation subject to conditions |
| Ordinary plan | Conditional on no tranche information |
| Tranche selector | Conditional; KRD2204_7 is not explicitly enabled even though controller can rebuild tranche details |
| Plan control / deletion control | Y / Y in operation configuration |

### Expected effects

Repayment of written-off debt through applicable account/counter/reserve and funding movements. The operation does not itself establish a return to normal loan status. See [UN_WOFF](un-woff.md) for restoration.

## Operation Fields and Process

Use the [2204 User Guide](../user-guide.md#initial-navigation) for common screen actions.

### Written-off repayment checks

| Input / detail | What to review |
|---|---|
| Loan document | Eligible written-off open contract |
| Payment account | Approved funding account |
| Amount | Approved repayment amount against applicable written-off balances |
| Allocation | Payable detail amounts and account roles |
| Schedule update | Applicable approved update choice on ordinary loans |

Review the staged allocation and, where enabled, ordinary plan or tranche information. Reconcile payment, reserve and counter-account effects with accounting; do not expect the operation to restore the loan to normal status.

Use the common [save and approval process](../user-guide.md#save-and-approval). The instructions are subject to role permissions and actual screen configuration.

## Payment Plan

### Ordinary loan

The configured ordinary plan feature is conditional on no tranche information. The repayment family can copy/align existing plan rows, generate a schedule for update types 1/2, or recalculate interest for types 3/4, subject to applicable allocation and constraints. Type 0 has no dedicated regeneration or interest-recalculation branch. Exact option labels are unverified.

### Tranche-enabled loan

Applicable tranche allocation and PAYMENT application routes are separate. The configured selector is conditional, and the row does not explicitly enable KRD2204_7. Verify the effective UI and shared plan behavior rather than assuming the ordinary plan path applies.

Plan control Y applies in the applicable APEX/SS route; it does not establish a successful control result.

See [Payment Plan Architecture](../technical-reference.md#payment-plan) for common calculation and persistence.

## Accounting

### Configured voucher rules

| Attribute | Value |
|---|---|
| Query result | MULTI_ROW |
| Templates / groups | 39 / 13 |
| Explicit sequence values | 39 |
| Both-side local amount mappings | 13 |

The query groups positive payable nondeleted detail amounts, derives local amount from contract rate and resolves normal-account counterparts and reserve dimensions.

| Role within each group | Movement |
|---|---|
| Written-off balance reduction | Counter-account / written-off account |
| Reserve movement | Normal-account / reserve roles |
| Funding settlement | Funding debit / normal-account credit |

Principal-like and interest/penalty-like groups use different configured reserve mappings. The reserve side uses local-currency inputs. Sequence orders templates within each returned group; no global ordering is established. Account resolution, local amounts and actual ledger effects require reconciliation.

See [Accounting Architecture](../technical-reference.md#accounting) for shared preparation/posting and conversion mechanisms.

## Dependencies

### Controller procedures

Package: `GAIA.KRD2204_0_API`

| Procedure | Purpose |
|---|---|
| `VALIDATE_ROW` | Checks applicable loan eligibility and portfolio context. |
| `SET_MULTI_ITEM` | Prepares ordinary or tranche allocation. |
| `UPDATE_PAYMENT_PLAN` | Prepares applicable ordinary repayment plan. |
| `DO_NEW` | Applies ordinary plan or delegates tranche repayment. |

The shared ordinary allocation and [tranche operation](../../../loan-tranche-api/api-reference.md#do-tranche-operation) services are used as applicable. See [ordinary allocation](../../../loan-api/api-reference.md#generate-allocated-payment-list). No operation-specific status restoration is established. The PAYMENT/LP_PAYMENT update-type validation in VALIDATE_ROW does not explicitly name WOFF_PAYMENT; do not assume identical validation coverage.

[Dynamic fields](../technical-reference.md#field-configuration) · [Transaction lifecycle](../technical-reference.md#transaction-lifecycle) · [Shared integration](../technical-reference.md#shared-services)

## Error Handling

### Relevant error paths

| Condition | What to review |
|---|---|
| Operation incompatible with written-off status | Loan status, eligibility and applicable account data. |
| Payment account currency mismatch | Funding-account and loan currencies. |
| Ordinary allocation failure where applicable | Applicable inputs and authorized support diagnostics. |
| Ordinary plan-processing failure where applicable | Applicable inputs and authorized support diagnostics. |

Refer to [2204 Troubleshooting](../error-handling.md) for shared error handling. Actual messages and rollback behavior require verification; reconcile uncertain financial outcomes before retrying.



[← 2204 — Operations](../README.md#operations)
