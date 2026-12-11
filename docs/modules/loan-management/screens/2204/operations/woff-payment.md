# WOFF_PAYMENT — Written-off debt repayment

[← Operations](README.md) · [2204 — Loan Operations](../portal.md)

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
| Plan control / deletion control | Y / Y in A15 |

### Expected effects

Repayment of written-off debt through applicable account/counter/reserve and funding movements. The operation does not itself establish a return to normal loan status. See [UN_WOFF](../business-workflows.md#un-woff) for restoration.

[Source profile](../business-workflows.md#woff-payment)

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

Use the common [save and approval process](../user-guide.md#save-and-approval). The instructions are source-derived; actual role permissions and operation-specific screen behavior require confirmation.

## Payment Plan

### Ordinary loan

The configured ordinary plan feature is conditional on no tranche information. The repayment family can copy/align existing plan rows, generate a schedule for update types 1/2, or recalculate interest for types 3/4, subject to applicable allocation and constraints. Type 0 has no dedicated regeneration or interest-recalculation branch. Exact option labels are unverified.

### Tranche-enabled loan

Applicable tranche allocation and PAYMENT application routes are separate. The configured selector is conditional, and the row does not explicitly enable KRD2204_7. Verify the effective UI and shared plan behavior rather than assuming the ordinary plan path applies.

Plan control Y applies in the applicable APEX/SS route; it does not establish a successful control result.

See [Payment Plan Architecture](../technical-reference.md#stage-52-payment-plan-changes) for common calculation and persistence.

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

See [Accounting Architecture](../technical-reference.md#stage-51-accounting-and-voucher-architecture) for shared preparation/posting and conversion mechanisms.

## Dependencies

### Operation-specific integration

| Source | Responsibility |
|---|---|
| A15 182–284 | Written-off selection, features and voucher query |
| A02 2731–2923 | Applicable ordinary/tranche allocation and staged detail |
| A02 1459–2274 | Ordinary repayment plan path where enabled |
| A02 925–965, 1141–1195 | Applicable persisted ordinary plan or tranche PAYMENT application |
| A23 | Thirteen groups with three sequenced roles each |

The shared ordinary allocation and [tranche operation](../../../loan-tranche-api/api-reference.md#do-tranche-operation) services are used as applicable. See [ordinary allocation](../../../loan-api/api-reference.md#generate-allocated-payment-list). No operation-specific status restoration is established. The PAYMENT/LP_PAYMENT update-type validation in A02 691–694 does not explicitly name WOFF_PAYMENT; do not assume identical validation coverage.

[Dynamic fields](../technical-reference.md#stage-2-dynamic-field-configuration) · [Transaction lifecycle](../technical-reference.md#stage-45-transaction-lifecycle) · [Shared integration](../technical-reference.md#stage-46-shared-api-integration)

## Error Handling

### Relevant error paths

| Reference | Condition |
|---|---|
| E08 | Operation incompatible with written-off status |
| E22 | Payment account currency mismatch |
| E25 | Ordinary allocation failure where applicable |
| E21 | Ordinary plan-processing failure where applicable |

Refer to [2204 Troubleshooting](../error-handling.md#stage-54-error-handling-catalog) for exact source conditions and shared error handling. Actual messages and rollback behavior require verification; reconcile uncertain financial outcomes before retrying.

[QA reference](../qa-matrix.md)

---

## Source References

Source: A15 182–284; A02 ordinary/tranche allocation and application paths; A23/A28; Stage 5.2 matrix; [source profile](../business-workflows.md#woff-payment) · [source register](../README.md#evidence-register). Actual availability, approval and posting depend on the authorized configuration and workflow.

[← Operations](README.md)
