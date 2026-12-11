# AUTO_PAYMENT — Automatic loan repayment

[← 2204 — Operations](../README.md#operations)

*Avto ödəniş*

## Description

AUTO_PAYMENT is an important automated loan collection process used during End-of-Day (EOD) and supported in the Start-of-Day (SOD) processing context. It collects eligible loan obligations from the customer's configured payment account without requiring a user to create each repayment manually in screen 2204.

The main entry point is [LOAN_API.DO_AUTO_PAYMENT](../../../loan-api/api-reference.md#do-auto-payment). It selects loans, prioritizes collections, allocates available money and creates the corresponding 2204 operations.

**On this page:** [Business Rules](#business-rules) · [Operation Process](#operation-process) · [Payment Example](#payment-example) · [Payment Plan](#payment-plan) · [Accounting](#accounting) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

### Eligible loans

| Condition | Meaning |
|---|---|
| `KDATE IS NULL` | Open loan contract |
| `OTOMATIK_EH = 'E'` | Automatic payment enabled |
| `AUTO_PAYMENT_TYPE` | Determines the eligible collection passes |
| Loan and product eligibility | The procedure applies its status and product exclusions |
| Payment account | Facility payment-account coordinates must exist; account feature and positive-balance filters apply |
| EOD exclusions | Loans listed in the applicable EOD exception register are excluded |
| Processing scope | Optional branch range and document filter restrict candidates |

The documented contract-selection query excludes status LEGAL_PROC. This does not eliminate the separate LP_PAYMENT processing family: selection and collectible legal-account balances are evaluated under that family's rules.

### Automatic payment types

| Type | First pass | Second pass |
|---|---|---|
| 1 | Collect eligible due amount | Not selected |
| 2 | Collect eligible due amount | Collect remaining eligible debt, subject to available funds and allocation |

The first pass uses the DUE amount calculated for the resolved operation. The second uses DEBT as its eligibility target. For type 2 in pass 2, the requested amount is the refreshed available account balance, not automatically capped at DEBT; the allocation and controller determine the actual result.

### Collection priority

Within each operation family and pass, candidates are processed in this order:

1. Longest overdue duration first (the greater of overdue principal and overdue interest days).
2. Largest applicable due/debt sorting amount first.
3. Earliest next ordinary repayment-plan date first.

This matters when several loans share one payment account. The available account balance is refreshed before each candidate rather than reused from the initial selection.

### Generated operation types

| Processing context | Actual 2204 operation |
|---|---|
| PAYMENT family, loan outside WOFF status | [PAYMENT](payment.md) |
| PAYMENT family, loan in WOFF status | [WOFF_PAYMENT](woff-payment.md) |
| LP_PAYMENT family | [LP_PAYMENT](lp-payment.md) |

AUTO_PAYMENT is the orchestration process, not the voucher code used for every generated repayment. It is not a separate manual selection in the reviewed operation list.

## Operation Process

```mermaid
flowchart TD
    A["EOD / supported SOD invocation"] --> B["Select payment family and pass"]
    B --> C["Select and prioritize eligible loans"]
    C --> D["Refresh available payment-account balance"]
    D --> E{"Positive requested amount?"}
    E -->|No| F["Skip repayment"]
    E -->|Yes| G{"Tranche-enabled loan?"}
    G -->|No| H["Ordinary allocation"]
    G -->|Yes| I["Tranche allocation"]
    H --> J["Create 2204 header and account details"]
    I --> J
    J --> K["Applicable ordinary plan preparation"]
    K --> L["Validate and execute"]
    L --> M["Commit candidate"]
    L -.-> N["Rollback and log candidate exception"]
    F --> O["Continue / check batch errors"]
    M --> O
    N --> O
```

### 1. Select and prioritize loans

The procedure captures the logical business date from `GLBL.GETSYSDATE`, processes the LP_PAYMENT and PAYMENT families, and runs the eligible due and debt passes. It resolves the operation code and uses [GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount) to determine eligible amounts and [GET_OVD_DATE](../../../loan-api/api-reference.md#get-ovd-date) to calculate overdue priority.

### 2. Determine the requested payment

`GLBL_BAKIYE.REAL_BALANCE` refreshes the payment-account balance. The LP_PAYMENT family applies the configured contract currency rate using `GLBL_CCY.GET_CUR_RATE`.

For the first pass, the requested payment is the smaller of the eligible due amount and refreshed available funds. For type 2 in the second pass, it requests the refreshed available amount. A zero or negative request does not create a repayment.

### 3. Allocate the payment

Obtain the transaction identifier through `TRN_BROKER.GET_ID`.

- Ordinary loan: [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list).
- Tranche-enabled loan: [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) with process ALLOCATE.

The allocator returns applicable loan-account detail and the schedule-update indicator; the tranche route also returns tranche details. Requested amount, allocated amount and posted amount must be distinguished.

### 4. Create the operation

The service inserts the header with the resolved repayment code, standard allocation type 1, transaction/document context and `IS_EOD_TRN = 'Y'`. The generated header FID connects account and tranche details.

| Procedure | Purpose |
|---|---|
| `APEX_KRD2204_0_API_P.INS_KRD2204_0` | Insert the operation header |
| `APEX_KRD2204_2_API_P.INS_KRD2204_2` | Insert loan-account allocation details |
| `APEX_KRD2204_7_API_P.INS_KRD2204_7` | Insert applicable tranche details |

### 5. Prepare the plan and execute

Set the 2204 controller context to caller SS and the generated transaction/header identifiers. For ordinary loans with the tranche flag exactly N, call `KRD2204_0_API.UPDATE_PAYMENT_PLAN`; the operation configuration controls applicable plan effects.

Call `KRD2204_0_API.JUSTDOIT` first with VALIDATE and then again for execution, passing the EOD/SOD history marker. Validation can prepare journal data. For repayment operations the controller applies DO_NEW before BOOK_NEW, records history and runs the applicable overdue-amount correction for SS callers.

The normal candidate path commits; exceptions enter the rollback and batch-error logging path.

## Payment Example

Suppose an eligible type-2 loan has 130 in due obligations, 530 in total eligible debt and 200 available in its payment account.

| Step | Available funds | Requested repayment |
|---|---:|---:|
| First pass — due | 200 | 130 |
| Second pass — debt, assuming 70 remains after first-pass execution | 70 | 70 |
| Total requested | | 200 |

For type 1, only the first-pass request of 130 is made. This example illustrates request calculation; actual allocation, currency handling and posting depend on account and operation configuration.

## Payment Plan

Automatic repayment reuses the 2204 repayment mechanisms. The allocator indicates whether a schedule-update type is applicable. The header uses the configured loan update type when that indicator is Y, otherwise zero.

Ordinary loans may prepare and apply a repayment-plan change according to the resolved operation's enabled features. Tranche-enabled loans use the separate allocation/application service. Refer to [PAYMENT](payment.md), [WOFF_PAYMENT](woff-payment.md) and [LP_PAYMENT](lp-payment.md) for their distinct plan rules.

## Accounting

There is no separate AUTO_PAYMENT voucher template in the reviewed operation configuration. Accounting follows the resolved repayment operation:

| Operation | Configured accounting purpose |
|---|---|
| PAYMENT | Ordinary loan-account settlement; conditional limit restoration |
| WOFF_PAYMENT | Written-off balance, reserve/counter-account and funding movements |
| LP_PAYMENT | Ordinary or written-off legal debt settlement |

The automated process prepares and executes the corresponding 2204 operation, so its accounting effects depend on the same voucher, account and currency rules as the generated operation. A successful allocation is not itself proof of posting.

## Dependencies

### Entry point and parameters

[LOAN_API.DO_AUTO_PAYMENT](../../../loan-api/api-reference.md#do-auto-payment)

| Parameter | Purpose |
|---|---|
| `P_MIN_ID`, `P_MAX_ID` | Inclusive branch range for batch processing |
| `P_DOC_NO` | Optional restriction to one loan document |
| `P_EOD_SOD` | Processing/history marker; defaults to E |
| `P_TEST_PARAM` | NULL: both passes; 1 or 2: selected pass only |

P_TEST_PARAM controls passes, not simulation. Selected passes can create and commit real transactions. The logical business date comes from GLBL.GETSYSDATE, not the EOD/SOD marker.

### Procedures and functions

| Method | Purpose |
|---|---|
| [LOAN_API.GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount) | Determine due or eligible debt amounts |
| [LOAN_API.GET_OVD_DATE](../../../loan-api/api-reference.md#get-ovd-date) | Determine overdue dates for prioritization |
| [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Ordinary allocation |
| [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) | Tranche allocation and application |
| `GLBL_BAKIYE.REAL_BALANCE` | Refresh available payment-account funds |
| `KRD2204_0_API.UPDATE_PAYMENT_PLAN` | Prepare applicable ordinary plan |
| `KRD2204_0_API.JUSTDOIT` | Validate and execute generated repayment |
| `GNI_UTILITY.DELETE_BATCH_ERROR`, `LOG_BATCH_ERROR`, `HAS_BATCH_ERROR` | Batch error lifecycle |

### Data objects

| Object | Purpose |
|---|---|
| `KRD_TEKLIF_DETAY` | Loan contract and eligibility information |
| `KRD_TESIS` | Facility and configured payment-account coordinates |
| `CS_ACCOUNT` | Payment-account balance and feature information |
| `EOD_PROGRAMS_EXCEPTION` | Applicable EOD loan exclusions |
| `LOAN_PAYMENT_PLAN` | Ordinary next-plan-date sorting information |

## Error Handling

| Situation | Behavior / review |
|---|---|
| No positive available funds | No repayment is created for that request |
| Invalid automatic payment type | Error handling is invoked for an unsupported amount-calculation branch |
| Allocation, save or execution exception | Rollback and batch-error logging for the affected candidate |
| Failure after other candidates completed | Earlier committed candidates are not automatically rolled back |
| Batch setup or candidate-query failure | May propagate outside the per-candidate exception handler |
| Batch error cleanup | Per-family cleanup is scoped by date, operation and branch argument, not by the optional document filter |

The batch utility checks errors after each operation family. Confirm the actual transaction and ledger outcome before reprocessing a failed batch or document.

The EOD business role is established; the exact deployed scheduler entry, execution order relative to interest/overdue processing and SOD registration are environment-specific and must be confirmed separately.

[Detailed LOAN_API reference](../../../loan-api/api-reference.md#do-auto-payment) · [Automatic payment workflow](../../../loan-api/workflows.md#automatic-payment) · [2204 Troubleshooting](../error-handling.md)
