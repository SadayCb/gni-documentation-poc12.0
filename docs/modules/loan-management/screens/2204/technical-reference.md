# 2204 — Technical Reference

[← 2204](README.md) · [Operations](README.md#operations)

The screen stages operation data, validates the request and delegates financial processing to the applicable loan, tranche and transaction services. For operation-specific logic, open its individual reference.

## Application components

| Component | Responsibility |
|---|---|
| Page 2 | Operation report and navigation |
| Page 3 | Operation header, fields and detail regions |
| Page 4 | Applicable manual allocation |
| `GAIA.KRD2204_0_API` | Main operation controller |
| `KRD2204_1` | Ordinary repayment-plan details |
| `KRD2204_2` | Account and allocation details |
| `KRD2204_3` | Current loan information |
| `KRD2204_4` | Proposed loan information |
| `KRD2204_5` | Floating-rate intervals |
| `KRD2204_6` | Interest/penalty stop intervals |
| `KRD2204_7` | Tranche details |

The detail groups have separate controller responsibilities. Their lifecycle hooks do not independently establish posting or business validation.

## Data and component boundaries

| Layer | Responsibility |
|---|---|
| APEX form and detail collections | Staging the operation header and applicable proposed data |
| Persisted operation header and detail logs | Saved transaction data, linked by transaction and master identifiers |
| Current loan context | Existing contract, facility, account balances and schedule |
| Ordinary plan workspace | Preparation of proposed schedule rows before application |
| Applied loan data and history | Operation-dependent metadata, account, plan and historical changes |
| Transaction and ledger services | Workflow, journal preparation, posting and applicable reversal |

The APEX collection, persisted proposal and applied loan records are distinct layers. The presence of a row in one layer does not prove that another has been updated. See the individual references for exact objects and operation-specific mutations.

## Controller procedures

Package: `GAIA.KRD2204_0_API`

| Routine | Purpose |
|---|---|
| `CLEAR_COLLECTIONS` | Clear operation workspaces |
| `INIT_GLOBAL_VARIABLES` | Load and initialize contract context |
| `SET_MULTI_ITEM` | Handle dependent field changes and prepare detail |
| `CHECK_PYMT_ACC` | Check payment-account currency compatibility |
| `VALIDATE_ROW` | Validate loan selection, portfolio and operation-specific rules |
| `UPDATE_PAYMENT_PLAN` | Prepare applicable ordinary repayment-plan changes |
| `DO_SCHEDULE_ALLIGNMENT` | Align payments with eligible schedule rows |
| `RECALCULATE_INT_PAYMENT_PLAN` | Recalculate interest for applicable plan-update choices |
| `DO_NEW` | Apply operation-specific data changes |
| `BOOK_NEW` | Execute applicable booking and plan-control responsibilities |
| `DO_ERASE` | Apply operation-specific reversal actions |
| `BOOK_ERASE` | Request applicable journal erasure |
| `JUSTDOIT` | Coordinate validation, application, booking and reversal |
| `ENDPROCESS` | Set the resulting transaction process state |

## Field configuration

Operation definitions determine the eligible loan lookup, visible features, amount and allocation controls, ordinary/tranche details, voucher query and control flags. Field metadata further controls visibility, required values, read-only conditions and dependent events.

| Feature | Purpose |
|---|---|
| `PYMT_INFO`, `PYMT_ACC` | Payment information and account controls |
| `TRN_AMOUNT` | Operation amount |
| `NOT_ALLOCATED_TRN_AMOUNT` | Keep the header amount independent of repayment allocation |
| `OPEN_ALLOCATE` | Allocation control |
| `LOAN_INFO`, `NEW_INFO` | Current and proposed loan information |
| `CAN_UPD_SCHE`, `CAN_UPD_END_DATE` | Schedule and maturity settings |
| `CAN_UPD_INT`, `CAN_UPD_PEN` | Rate settings |
| `CAN_UPD_STOP_INT`, `CAN_UPD_STOP_PEN` | Stop-interval settings |
| `KRD2204_1`, `KRD2204_7` | Conditional ordinary-plan and tranche details |

A feature definition is not proof that a control is visible for every product or user.

## Transaction lifecycle

```text
Select operation and loan
          |
          v
Prepare header and detail
          |
          v
Save and hand off
          |
          v  (subject to authorization)
Authorized transaction dispatch
          |
          v
Validate / prepare journal
          |
          v
Closure-related operation?
     |                 |
     No                Yes
     |                 |
     v                 v
Apply then book   Book then apply
     |                 |
     +--------+--------+
              |
              v
History and finalization
```

The diagram summarizes controller responsibilities, not a guaranteed runtime trace. The approval and dispatch boundary depends on the transaction framework.

### Page submission boundary

Page 3 has separate create, save and delete requests. The reviewed `WriteDB` process runs after submission for `SAVE`, `DELETE` and `CREATE`. It applies the header collection, obtains the master identifier, applies detail collections 1–7, and hands off to the transaction broker. The page-level request condition and the broker's eventual execution are distinct. This description does not imply that every detail collection contains rows for every operation.

### Controller execution boundary

Header and detail information is staged before submission. The page-level save path commits the header before completing applicable detail processing and calls the transaction broker. Validation can prepare journals before final application. For insert/update execution, DO_NEW precedes BOOK_NEW except for CLOSE and DEL_FROM_NPL, which book before applying the closure-related changes. History and transaction state follow the applicable processing passes. `JUSTDOIT` also has a validation-only path which prepares applicable journal information and returns without applying the loan changes. The execution path records history and performs applicable APEX/SS overdue correction before document processing and final state assignment. A closed transaction state is not a guarantee that every hypothesized business effect occurred.

## Payment plan

Ordinary plan processing is feature-gated and distinct from tranche processing. The controller can copy and align plan rows, generate a new schedule, recalculate interest or map account types according to the operation. It uses temporary plan data before routing to the APEX collection, persisted detail or direct plan path as applicable.

Application snapshots and replaces relevant ordinary plan rows when the applicable feature is active. The preparation path can also route to saved details or a direct application path, depending on the caller. These paths must not be assumed to have identical inputs, transaction boundaries or history effects. Tranche-enabled loans use the separate tranche service where supported; other explicit branches perform no tranche-specific action or reject the operation. The presence of a shared service is not evidence of a supported controller route.

Relevant shared methods: [CREATE_SCHEDULE](../../loan-api/api-reference.md#create-schedule), [DO_PLAN_CONTROL](../../loan-api/api-reference.md#do-plan-control), [DO_TRANCHE_OPERATION](../../loan-tranche-api/api-reference.md#do-tranche-operation).

## Accounting

Operation-specific voucher queries prepare the applicable account, amount and transaction context. `LOAN_OPERATION_VOUCHER` defines configured journal roles, conditions and amounts. A voucher template is not an actual posted entry. A NULL voucher query skips configured journal processing; a non-NULL query without a matching template is not proof of an executable posting. PLAN_CONTROL checks applicable plan consistency and does not itself generate a schedule.

Journal creation and posting are separate actions. Actual account roles, currency conversion and amounts depend on the returned query data and product/account mappings. See [CREATE_JOURNAL_ENTRIES](../../loan-api/api-reference.md#create-journal-entries) and [DO_JOURNAL_ENTRY](../../loan-api/api-reference.md#do-journal-entry).

## Reversal

DO_ERASE handles applicable operation-specific account, tranche and mapped-data reversal. BOOK_ERASE delegates journal erasure under applicable transaction conditions; its REVERSE branch contains no explicit action. Do not assume that every delete request automatically restores every financial balance.

The shared [REVERSE_UPDATE](../../loan-api/api-reference.md#reverse-update) and [DO_DELETE_OPERATION](../../loan-api/api-reference.md#do-delete-operation) contracts describe related mechanisms; the latter is not a direct replacement for the local screen reversal path.

## Shared services

| Package / method | Role |
|---|---|
| [LOAN_API](../../loan-api/README.md) | Shared loan, schedule, account and accounting services |
| [LOAN_TRANCHE_API](../../loan-tranche-api/README.md) | Tranche creation and repayment operations |
| [GENERATE_ALLOCATED_PAYMENT_LIST](../../loan-api/api-reference.md#generate-allocated-payment-list) | Ordinary payment allocation |
| [CREATE_ACCOUNT](../../loan-api/api-reference.md#create-account) | Configured account creation |
| [FINALIZE_ADDTIONAL_PROCESS](../../loan-api/api-reference.md#finalize-addtional-process) | Apply staged metadata |
| [CREATE_LOAN_HISTORY](../../loan-api/api-reference.md#create-loan-history) | Record operation history |
| `TRN_BROKER` | Transaction registration and dispatch integration |

No direct dependency on LOAN_CATEGORY_API is established in the reviewed main controller. The package is available separately within Loan Management.

## Transaction and data boundaries

The main controller does not explicitly commit or roll back its application routine. Collection and page-level save routines have separate commit behavior; sequence allocation can be autonomous. A header commit is not proof of a completed financial transaction. Actual transaction atomicity, role authorization and downstream recovery require confirmation in the deployed environment.

For specific failure scenarios, see [Troubleshooting](error-handling.md).
