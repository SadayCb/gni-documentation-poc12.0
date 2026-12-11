# CLOSE — Loan closure

[← 2204 — Operations](../README.md#operations)

## Description

Kreditin bağlanması

Settle an eligible open loan and apply the applicable account and contract closure effects.

**On this page:** [Business Rules](#business-rules) · [Operation Fields and Process](#operation-fields-and-process) · [Payment Plan](#payment-plan) · [Accounting](#accounting) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

---

## Business Rules

### Eligibility

Select an open contract in the configured eligible disbursement states. The configured features are PYMT_INFO and KRD2204_2. Actual authorized closure scope and account coverage must be confirmed.

### Business rules

| Control | Behavior |
|---|---|
| Settlement amount | Derived from applicable account balances rather than ordinary repayment amounts |
| Schedule update | Flag N; update type zero |
| Ordinary plan feature | Not configured |
| Tranche-enabled loan | Applicable shared allocation/payment branch |
| Plan control / deletion control | N / Y in operation configuration |

### Expected effects

Unlike ordinary repayment, CLOSE books before DO_NEW. The closure branch stages status D and closing date/time, requests account closure and invokes collateral processing. Remaining commission alignment is conditional. Closure of written-off loans must not be assumed from this profile.

## Operation Fields and Process

Use the [2204 User Guide](../user-guide.md#initial-navigation) for common screen actions.

### Closure checks

| Information | What to review |
|---|---|
| Loan document | Open eligible loan and authorized settlement context |
| Settlement amount | Calculated total and corresponding account balances |
| Account details | Outstanding balances and applicable limit amount |
| Commission | Remaining commission plan where applicable |
| Collateral | Applicable closure-related guarantee handling |

### Before submission

Review the calculated settlement and confirm applicable commission and collateral conditions. The ordinary schedule-update flag is reset and type is zero; do not use ordinary repayment schedule choices as closure instructions. For tranche-enabled loans review applicable tranche settlement detail. Confirm actual ledger, account and contract status after approved processing.

Use the common [save and approval process](../user-guide.md#save-and-approval). The instructions are subject to role permissions and actual screen configuration.

## Payment Plan

### Ordinary loan

KRD2204_1 is absent in the supplied CLOSE configuration. Although code contains a latent closure branch inside the ordinary plan gate, do not infer ordinary plan replacement. The schedule-update flag is N and type is zero.

### Tranche-enabled loan

The applicable shared allocation/payment path handles tranche-enabled closure. The actual tranche plan and balance effects require the shared service contract and runtime evidence.

### Commission plan

The closure branch can snapshot and align remaining commission schedule information. A negative remaining commission triggers an error; a nonnegative amount is passed to the shared alignment routine. Plan-control flag N is distinct from the actual requirement to reconcile settlement.

See [Payment Plan Architecture](../technical-reference.md#payment-plan) for common calculation and persistence.

## Accounting

### Configured voucher rules

| Attribute | Value |
|---|---|
| Query result | MULTI_ROW |
| Templates / groups | 14 / 14 |
| Explicit local amount mappings on both sides | None |

The query groups nondeleted account balances rather than requested repayment amounts and separately derives limit balance.

| Movement | Direction |
|---|---|
| Ordinary settlement (13 templates) | Funding-to-loan account roles |
| Limit reduction (1 template) | Opposite limit-related direction |

No dedicated NPL closure groups appear in this extract. Reconcile actual account rows and group coverage, especially for any proposed written-off closure. Booking precedes DO_NEW in the local closure path; this is not evidence of successful posting.

See [Accounting Architecture](../technical-reference.md#accounting) for shared preparation/posting and conversion mechanisms.

## Dependencies

### Controller procedures

Package: `GAIA.KRD2204_0_API`

| Procedure | Purpose |
|---|---|
| `JUSTDOIT` | Books before applying closure, then records history. |
| `DO_NEW` | Closes accounts and applies applicable commission alignment and tranche settlement. |
| `DO_ERASE` | Requests applicable tranche deletion, account reopening and reversal. |

| Shared method | Role |
|---|---|
| [CHANGE_ACCOUNT_STATUS](../../../loan-api/api-reference.md#change-account-status) | Account status requests |
| [DO_COM_SCHEDULE_ALLIGNMENT](../../../loan-api/api-reference.md#do-com-schedule-allignment) | Commission alignment |
| [DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) | Applicable tranche settlement |
| [CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) | Operation history |

Actual collateral release/reversal is CLOSE-specific in the local helper. The surrounding approval workflow and ledger recovery depend on the transaction framework. See [shared reversal](../technical-reference.md#reversal).

[Dynamic fields](../technical-reference.md#field-configuration) · [Transaction lifecycle](../technical-reference.md#transaction-lifecycle) · [Shared integration](../technical-reference.md#shared-services)

## Error Handling

### Relevant error paths

| Condition | What to review |
|---|---|
| Negative remaining commission during closure | Remaining commission amounts and schedule. |
| Collateral helper failure | Guarantee and collateral processing outcome. |
| Loan eligibility lookup returns no result | Loan status, eligibility and applicable account data. |
| Journal-erasure failure during authorized recovery | Applicable inputs and authorized support diagnostics. |

Refer to [2204 Troubleshooting](../error-handling.md) for shared error handling. Actual messages and rollback behavior require verification; reconcile uncertain financial outcomes before retrying.



[← 2204 — Operations](../README.md#operations)
