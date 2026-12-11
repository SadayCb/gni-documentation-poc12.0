# PAYMENT — Loan repayment

[← Operations](README.md) · [2204 — Loan Operations](../portal.md)

*Kredit üzrə ödəniş*

## Description

The PAYMENT operation repays outstanding obligations of an eligible open loan. It allocates the payment amount to applicable loan accounts, prepares the relevant repayment information and processes the corresponding financial movements.

Ordinary loans and tranche-enabled loans follow different allocation and plan-processing paths.

**On this page:** [Business Rules](#business-rules) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Payment Plan](#payment-plan) · [Accounting](#accounting) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

---

## Business Rules

<a id="purpose-and-eligibility"></a>

- The loan must be open and satisfy the configured disbursement-status and document-selection rules.
- PAYMENT targets loans outside written-off status. Use the separate [WOFF_PAYMENT](woff-payment/README.md) and [LP_PAYMENT](lp-payment/README.md) profiles for written-off and legal-process debt.
- Select the applicable funding account and repayment amount. Payment-account and loan-currency compatibility is checked by the controller.
- Allocation may be standard or manual, subject to the configured controls.
- Repayment-plan processing depends on loan type, allocated amounts and the selected update type.
- The supplied configuration enables plan control and deletion-sequence control. Neither establishes authorization to approve, post or reverse a transaction.

## Operation Fields

| Field | Screen label / meaning | Purpose |
|---|---|---|
| `OPER_TYPE` | Əməliyyat Növü | Select PAYMENT |
| `DOC_NO` | Sənəd № | Identify the eligible loan |
| `TRN_AMOUNT` | Əməliyyat Məbləği | Requested or allocation-derived repayment amount |
| `PYMT_ACC` | Cari hesab | Applicable funding-account control |
| `ALLOCATE_TYPE` | Bölgülənmə Növü | Standard or manual allocation |
| `SCHEDULE_UPD_TYPE` | Cədvəl Yenilənməsi | Applicable repayment-plan update choice |
| `TRANCHE_NO` | Tranche number | Conditional tranche selection |
| `KRD2204_2` | Account detail | Review balances and allocated payment amounts |
| `KRD2204_1` | Kredit cədvəli | Staged ordinary repayment plan, where enabled |
| `KRD2204_7` | Tranche detail | Conditional tranche-enabled information |

Fields and detail regions depend on the configured features and runtime context. Amount editability is conditional; the exact deployed schedule-option labels have not been established.

## Operation Process

```mermaid
flowchart TD
    A["Select eligible loan"] --> B["Review funding account and amount"]
    B --> C{"Tranche information enabled?"}
    C -->|No| D["Ordinary payment allocation"]
    C -->|Yes| E["Tranche allocation"]
    D --> F["Review allocation and applicable plan"]
    E --> F
    F --> G["Save header and details"]
    G -.-> H["Authorized approval / dispatch"]
    H -.-> I["Apply operation"]
    I --> J["Applicable accounting and history"]
```

*Conceptual source-derived flow. The dotted edges mark the approval/dispatch boundary, which has not been demonstrated in a runtime trace.*

### 1. Select the loan and prepare payment information

The operation-specific lookup selects eligible open contracts outside write-off status. Selecting a document loads its current loan context and applicable payment controls. Review the funding account, outstanding balances and approved payment amount.

### 2. Allocate the payment

For an ordinary loan, the controller calls [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list).

For a tranche-enabled loan, it calls [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) in ALLOCATE mode.

Where manual allocation is enabled, eligible detail changes recompute the operation amount and schedule-update state. The returned account set and allocation amounts must be reviewed; the configuration does not establish a universal repayment priority.

### 3. Prepare the applicable repayment plan

Ordinary loans can produce a staged plan preview when KRD2204_1 is active. For tranche-enabled loans, review the applicable tranche detail instead. See [Payment Plan](#payment-plan) below.

### 4. Save and apply the operation

Use the common [2204 User Guide](../user-guide.md#initial-navigation) for screen actions and [save and approval](../user-guide.md#save-and-approval). Form submission saves the applicable header and details and hands off to the transaction framework.

The controller validates the eligible document, portfolio context and supported schedule-update type. On the applicable ordinary route, DO_NEW snapshots and replaces persisted plan rows; on the tranche route it delegates PAYMENT mode to the tranche service. Applicable accounting, history and plan-control processing follow the shared transaction mechanism.

A saved form or return to the report is not proof of financial approval or posting. Reconcile the actual allocated amounts, balances and plan outcome before treating the repayment as complete.

## Payment Plan

### Ordinary loans

The ordinary plan feature is conditional on the absence of tranche-level information. Existing rows can be copied and aligned with applicable payment amounts; generation or interest recalculation depends on the update type.

| Update type | Source-observed behavior |
|---|---|
| 0 | Applicable copy and alignment; no dedicated regeneration/recalculation branch |
| 1 | Schedule generation, subject to compatibility checks |
| 2 | Schedule generation with additional same-annuity/floating-rate compatibility check |
| 3 | Interest recalculation, including the type-3-specific accumulated-interest handling |
| 4 | Interest recalculation without the type-3-specific accumulation branch |

Types 3/4 can recalculate interest when positive principal allocation exists. Exact display labels and allowed combinations must be confirmed. The preview is staged; permanent plan replacement occurs only in the applicable execution path.

### Tranche-enabled loans

The tranche service handles allocation in ALLOCATE mode and application in PAYMENT mode. Do not apply ordinary-plan formulas unconditionally to this route.

For shared calculation, persistence and control details, see [Payment Plan Architecture](../technical-reference.md#stage-52-payment-plan-changes).

## Accounting

The PAYMENT voucher query aggregates nondeleted staged repayment amounts by loan account and funding-account coordinates. A separate conditional branch handles principal-related limit restoration for eligible revolving contracts.

| Configuration | Value |
|---|---|
| Query result type | MULTI_ROW |
| Voucher templates | 15 |
| Voucher groups | 15 |
| Explicit local-amount mappings | None in the supplied PAYMENT extract |

| Movement | Debit role | Credit role |
|---|---|---|
| Ordinary repayment | Funding account | Applicable loan account |
| Conditional limit restoration | Configured counter-account direction | Configured limit-related role |

The limit branch is distinct from ordinary customer funding. The template count is not a count of actual journal lines, and not every configured group must be returned by the allocation engine.

Actual currency conversion, rounding, account coordinates and posted balances require reconciliation. See [Accounting Architecture](../technical-reference.md#stage-51-accounting-and-voucher-architecture) for journal preparation and posting.

## Dependencies

### Controller routines

| Routine | Responsibility |
|---|---|
| `KRD2204_0_API.VALIDATE_ROW` | Loan lookup, portfolio and schedule-type validation |
| `KRD2204_0_API.SET_MULTI_ITEM` | Field events, allocation and staged detail |
| `KRD2204_0_API.UPDATE_PAYMENT_PLAN` | Conditional ordinary-plan preparation |
| `KRD2204_0_API.DO_NEW` | Applicable ordinary plan application or tranche PAYMENT dispatch |

### Shared packages

| Procedure / function | Purpose |
|---|---|
| [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Ordinary payment allocation |
| [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) | Tranche allocation and repayment application |
| [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) | Applicable ordinary schedule generation |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Shared journal preparation and posting mechanism |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Applicable plan consistency control |

### Data and configuration

| Object / region | Role |
|---|---|
| `LOAN_OPERATION_VOUCHER` | Configured voucher templates and account roles |
| `LOAN_TEMPORARY_PAYMENT_PLAN` | Temporary ordinary plan generation workspace |
| `KRD2204_1` | Staged ordinary plan collection |
| `KRD2204_2` | Staged account and payment detail |
| `KRD2204_7` | Applicable tranche detail |

These are relevant objects and regions, not an exhaustive dependency list. Shared package references describe their contracts; the [Technical Reference](../technical-reference.md) covers common controller and persistence mechanisms.

## Error Handling

| Condition | What to review |
|---|---|
| No eligible loan or unexpected lookup cardinality (E03/E04) | Loan eligibility and operation-specific selection rules |
| Portfolio lookup failure (E05) | Expected loan portfolio context |
| Unsupported or null update type (E07) | Approved configured schedule-update choice; controller accepts types 0–4 |
| Payment account currency mismatch (E22) | Funding-account and loan currencies; amount/detail may be cleared |
| Ordinary allocation failure (E25) | Applicable allocation inputs and account detail |
| Applicable plan processing failure (E21) | Plan conditions and authorized support diagnostics |

For common concurrency, persistence and transaction errors, use [2204 Troubleshooting](../error-handling.md#stage-54-error-handling-catalog). Actual message text and rollback behavior are not established by this reference. Reconcile uncertain financial outcomes before retrying.

---

## Source References

A15 367–445 (operation configuration); A02 642–726, 925–965, 1141–1195, 1459–2274, 2276–2285, 2731–2923 (controller); A14 (fields); A23 (voucher templates); A28 (operation list).

[Source profile](../business-workflows.md#payment) · [Source register](../README.md#evidence-register)

[↑ Back to top](#payment--loan-repayment) · [← Operations](README.md)
