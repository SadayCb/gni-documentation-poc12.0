# TRANCHE — Loan or tranche disbursement

[← 2204 — Operations](../README.md#operations)

## Description

Kredit və ya tranşın verilməsi

Disburse principal under an eligible loan contract. The operation follows an ordinary-loan or tranche-enabled route.

**On this page:** [Business Rules](#business-rules) · [Operation Fields and Process](#operation-fields-and-process) · [Payment Plan](#payment-plan) · [Accounting](#accounting) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

---

## Business Rules

### Eligibility

Select an open contract satisfying configured loan status, disbursement status and loan-type predicates. The amount must be positive; portfolio context must exist. The lookup is not a general list of every loan, and authorization and effective limit eligibility must be established separately.

### Business rules

| Control | Behavior |
|---|---|
| Amount | Requested principal; may default to the offered amount for applicable loan types |
| Payment account | Facility coordinates populate the form; currency compatibility applies |
| Allocation | NOT_ALLOCATED_TRN_AMOUNT is enabled: the ordinary account-detail helper receives zero, without making the header disbursement amount zero |
| Commission | Range-based interest commission may be calculated; commission schedule is conditional |
| Ordinary loan | KRD2204_1 plan feature applies for loans without tranche information |
| Tranche-enabled loan | TRANCHE feature enables the separate creation path |
| Plan control / deletion control | Y / Y in operation configuration; neither flag grants authorization |

### Expected effects

Disbursement status B, accumulated facility tranche principal and commission metadata, and applicable ordinary plan or tranche creation. Positive commission on initial disbursement with HAS_COM_SCHEDULE=Y can generate a commission plan. Actual balances and accounting require reconciliation.

## Operation Fields and Process

Use the [2204 User Guide](../user-guide.md#initial-navigation) for common screen actions.

### Disbursement inputs

| Field / information | What to review |
|---|---|
| Loan document | Eligible contract and disbursement context |
| Operation amount | Requested positive principal; confirm any defaulted offered amount |
| Payment account | Applicable facility coordinates and currency |
| Commission | Applicable amount, range-based calculation and commission schedule choice |
| Tranche type and term | Applicable configured values for tranche-enabled loans |

### Preview

Review account details and the ordinary plan when enabled. For tranche-enabled loans review tranche-specific values instead. Do not interpret the zero allocation-helper input as zero principal. Check the resulting principal, applicable commission and plan against the approved disbursement terms.

Use the common [save and approval process](../user-guide.md#save-and-approval). The instructions are subject to role permissions and actual screen configuration.

## Payment Plan

### Ordinary loan

When KRD2204_1 is active, the controller prepares the ordinary plan from existing plan and account detail. For maturity before the logical date it adjusts or creates logical-date principal/interest rows. Otherwise the generation route adds new principal to the schedule calculation, resolves payment dates and grace periods and calls the shared schedule generator.

Initial disbursement uses grace values from the contract plan; later disbursement uses shared grace logic. Generated rows use status-specific principal and interest account types. Application snapshots and replaces persisted ordinary plan details and stages maximum plan date as plan-end metadata.

### Tranche-enabled loan

The ordinary feature is not active under this configuration. The controller delegates CREATE_TRANCHE with document, type, term, principal, interest commission, transaction FID and logical date. Tranche plan creation or merge is governed by the shared service.

### Commission schedule

Initial disbursement with positive commission and HAS_COM_SCHEDULE=Y can snapshot and insert commission schedule rows using facility dates and day-count type.

See [Payment Plan Architecture](../technical-reference.md#payment-plan) for common calculation and persistence.

## Accounting

### Configured voucher rules

| Attribute | Value |
|---|---|
| Query result | SINGLE_ROW |
| Templates / groups | 4 / 1 |
| Conditional templates | 2 |
| Both-side explicit local amount mappings | 3 |

The query projects the header amount in loan currency and local currency using the contract rate, payment coordinates with facility fallback, interest-commission and commission values and relevant account roles.

| Configured role | Business purpose |
|---|---|
| Disbursement | Principal-related movement |
| Limit-related movement | Applicable limit accounting |
| Interest-related movement | Applicable interest component |
| Commission movement | Applicable commission component |

Exact debit/credit accounts, conditions, nominal/local amounts and generated entries depend on the authorized configuration. The four templates do not establish four posted entries.

See [Accounting Architecture](../technical-reference.md#accounting) for shared preparation/posting and conversion mechanisms.

## Dependencies

### Controller procedures

Package: `GAIA.KRD2204_0_API`

| Procedure | Purpose |
|---|---|
| `VALIDATE_ROW` | Checks loan eligibility, portfolio context and positive disbursement amount. |
| `SET_MULTI_ITEM` | Initializes amount and account fields and handles commission calculation. |
| `UPDATE_PAYMENT_PLAN` | Prepares ordinary plan according to existing maturity. |
| `DO_NEW` | Applies ordinary plan, conditional commission schedule, tranche creation and contract metadata. |

The ordinary plan replacement occurs before the TRANCHE branch; commission schedule creation precedes CREATE_TRANCHE within that branch. Account creation/finalization and conditional booking follow shared controller mechanisms.

| Shared method | Role |
|---|---|
| [CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) | Ordinary schedule generation |
| [GET_COMMISSION_SCHEDULE](../../../loan-api/api-reference.md#get-commission-schedule) | Commission schedule |
| [CREATE_TRANCHE](../../../loan-tranche-api/api-reference.md#create-tranche) | Separate tranche creation |
| [FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply staged metadata |

Shared services perform the applicable downstream processing. Actual approval and financial results must be confirmed.

[Dynamic fields](../technical-reference.md#field-configuration) · [Transaction lifecycle](../technical-reference.md#transaction-lifecycle) · [Shared integration](../technical-reference.md#shared-services)

## Error Handling

### Relevant error paths

| Condition | What to review |
|---|---|
| Nonpositive disbursement amount | Approved positive principal amount. |
| Payment account and loan currency mismatch | Funding-account and loan currencies. |
| Ordinary allocation helper failure (where applicable) | Applicable inputs and authorized support diagnostics. |
| Ordinary plan processing failure (where applicable) | Applicable inputs and authorized support diagnostics. |

Refer to [2204 Troubleshooting](../error-handling.md) for shared error handling. Actual messages and rollback behavior require verification; reconcile uncertain financial outcomes before retrying.



[← 2204 — Operations](../README.md#operations)
