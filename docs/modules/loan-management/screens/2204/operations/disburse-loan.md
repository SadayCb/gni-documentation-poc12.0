# DISBURSE_LOAN — Initial loan disbursement

[← 2204 — Operations](../README.md#operations)

*Kreditin verilməsi*

## Description

DISBURSE_LOAN is the configured code for loan disbursement. Its voucher query reads an existing loan contract, facility and persisted operation header and returns principal, destination-account, limit and currency information.

The supplied configuration does not contain a corresponding voucher template, loan-selection query or manual-screen feature definition. The reviewed 2204 controller also has no dedicated DISBURSE_LOAN application branch. The originating transaction, actual journal directions and full initial disbursement workflow therefore remain to be established.

This code must not be confused with [TRANCHE](tranche.md), which has a documented implementation for initial and subsequent disbursements, including ordinary and tranche-enabled contracts. Absence from the manual operation list is not evidence that DISBURSE_LOAN is unused in all environments.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Process](#operation-process) · [Accounting](#accounting) · [Comparison with TRANCHE](#comparison-with-tranche) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Established behavior |
|---|---|
| Business purpose | Loan disbursement, as named in operation configuration |
| Manual operation list | DISBURSE_LOAN not listed in the supplied list |
| Existing loan context | Voucher requires matching KRD_TEKLIF_DETAY and KRD_TESIS rows |
| Loan eligibility | No configured loan-selection query; product, open-contract and disbursement-status predicates are not established |
| Written-off loans | Not permitted by the common WOFF-status restriction |
| Principal | Persisted header TRN_AMOUNT; no dedicated positive-amount check in VALIDATE_ROW for this code |
| Ordinary plan / tranche creation | No enabled ordinary-plan feature or dedicated tranche-creation branch |
| Plan control / deletion control | Y / Y |
| EOD operation definition | N; does not establish actual caller or schedule |

The voucher query joins existing records; it does not originate a contract, approve a loan or create a facility. The approved upstream workflow and actual eligibility must be identified before documenting a user procedure.

## Operation Configuration

| Parameter | Value |
|---|---|
| OPER_TYPE | DISBURSE_LOAN |
| OPER_TYPE_NAME | Kreditin verilməsi |
| TRN_CALLER | 2204 |
| IS_EOD_OPER_YN | N |
| APEX_CONDITIONS | NULL |
| LOAN_LOV_QUERY | NULL |
| VOUCHER_QUERY | Configured |
| QUERY_RESULT_TYPE | SINGLE_ROW |
| PLAN_CONTROL | Y |
| DELETE_CONTROL | Y |
| Matching voucher templates | 0 in the supplied extract |

The common header has fields for DOC_NO, TRN_AMOUNT, TX_FID and operation state. There are no operation-specific enabled amount, payment-account, allocation, ordinary-plan or tranche controls in the supplied definition.

LOAN_REPORT_API.IS_FEATURE_ACTIVE returns false when the operation has no non-NULL APEX_CONDITIONS. This prevents assuming that the shared controller's feature-gated branches run for DISBURSE_LOAN.

## Operation Process

```mermaid
flowchart TD
    A["Originating disbursement workflow — not established"] -.-> B["Persisted 2204 header and existing contract"]
    B --> C["Common VALIDATE_ROW"]
    C --> D{"Accounting context permits CREATE?"}
    D -->|Yes| E["Execute SINGLE_ROW voucher query"]
    E --> F{"Exactly one row?"}
    F -->|No| G["Cardinality error"]
    F -->|Yes| H["DEFAULT group"]
    H --> I["Missing template error in supplied configuration"]
    D -->|No| J["Journal preparation bypassed"]
    J -.-> K["Separate execution request, if authorized"]
    K --> L{"Tranche-enabled?"}
    L -->|Yes| M["Unsupported operation branch"]
    L -->|No| N["Common metadata and conditional account processing"]
    N --> O["BOOK_NEW, history and finalization if successful"]
```

The diagram shows the observed controller and accounting conditions, not a successful disbursement trace. The separate execution path is conditional; bypassing journal preparation is not an approved alternative disbursement method.

### 1. Identify the initiating transaction

No direct DISBURSE_LOAN caller was identified in the reviewed 2204 export, controller body or shared LOAN_API, LOAN_TRANCHE_API and LOAN_CATEGORY_API references. The reviewed LOAN_API.DO_CREATE_TRANCHE wrappers generate TRANCHE headers rather than DISBURSE_LOAN.

The operation definition alone does not identify the originating screen, API, loan-approval stage or external accounting workflow. The persisted header and existing contract/facility must be available when the voucher query executes.

### 2. Common validation

For non-delete transactions, VALIDATE_ROW counts records from LOAN_REPORT_API.GET_LOAN_LOV_QUERY for the selected document and operation. It invokes the error helper for zero or multiple results and requires one LOAN_PORTFOLIO_LITE record.

The report service pipes one error record (C0 = ERR) when LOAN_LOV_QUERY is NULL. VALIDATE_ROW does not explicitly exclude that sentinel. With the supplied DISBURSE_LOAN definition, the count may therefore be one without a successful configured eligibility lookup.

The common WOFF-status restriction does not include DISBURSE_LOAN in its permitted set. The dedicated positive TRN_AMOUNT and disabled limit-balance tests belong to TRANCHE, not DISBURSE_LOAN.

These are implementation observations, not evidence of authorized eligibility or successful execution.

### 3. Prepare accounting

JUSTDOIT in VALIDATE mode requests [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) with mode CREATE when the BOBACCOUNTING context is not E (NULL treated as X). It uses the first loaded header's operation code.

For DISBURSE_LOAN the query is present but the required DEFAULT template is absent from the supplied configuration. If the query returns exactly one row, the voucher engine reaches its missing-template error. Zero or multiple rows fail the separate SINGLE_ROW cardinality check.

This is different from [DEL_FROM_NPL](del-from-npl.md), whose NULL voucher query causes the voucher-processing branch to be skipped entirely.

### 4. Conditional common application

If a valid originating workflow reaches an insert/update execution request, the common non-closure order is DO_NEW before BOOK_NEW.

With the supplied feature definition, DO_NEW does not enter ordinary plan replacement, proposed schedule, rate, maturity or stop-interval changes. It also does not enter the TRANCHE-specific branch that creates a tranche, generates initial commission installments, sets disbursement status B and increases cumulative facility principal/commission.

The common code initializes the loan context and stages LAST_CALC_ACCESS_DATE to the logical business date minus one when the previous value is non-NULL.

For WITH_TRANCHE_INFO_YN = Y, DISBURSE_LOAN is absent from both the supported PAYMENT dispatch list and the permitted no-action list. The controller invokes its unsupported-operation error.

For other tranche flag values, the common CREATE_ACCOUNT service can be reached with operation DISBURSE_LOAN and no explicit account-type selector. Account creation is conditional on matching CREATION_OPER_TYPE and creation rules. The operation-specific account configuration is not established by this call. Created-account identities, if returned, are added to the additional history information before FINALIZE_ADDTIONAL_PROCESS.

None of these common steps constitutes a dedicated loan disbursement implementation.

### 5. Booking and finalization

BOOK_NEW checks existing GL_JOURNAL_LINES and accounting context before requesting POST. The same missing voucher-template limitation applies if the reviewed DISBURSE_LOAN query is processed.

PLAN_CONTROL is Y; applicable APEX/SS callers invoke [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control), subject to its document exemption. If processing completes, JUSTDOIT records loan history and invokes applicable overdue correction for APEX/SS insert/update callers, then processes documents and requests the CLOSED transaction state.

The controller's generic finalization does not establish that principal was actually transferred, that KR_STATUS was updated, or that a repayment plan exists. Verify the originating workflow and posted journal before asserting those effects.

## Accounting

### 1. Voucher query inputs

The configured query joins SS_KRD2204_0_LOG, KRD_TEKLIF_DETAY and KRD_TESIS through the loan document number. It filters OPER_TYPE = DISBURSE_LOAN, the transaction FID and NVL(header state, D) != D.

It does not filter KDATE, KR_STATUS, LOAN_STATUS, positive amount or loan type. Those are not validated merely by obtaining a voucher-query result.

| Returned column | Source / purpose |
|---|---|
| P_BRANCH_NO | Contract SUBE_KOD |
| P_CUSTOMER | Contract MUSTERI_NO |
| P_MAIN_ACC | Contract KREDI_HESAP_NO |
| P_AMOUNT | Header TRN_AMOUNT |
| P_AMOUNT_LC | Header TRN_AMOUNT × GET_CUR_RATE(contract DOVIZ_KOD_LP) |
| P_PYM_BRANCH_NO | Facility ODENIS_SUBE_KOD |
| P_PYM_CUSTOMER_NO | Facility MUSTERI_NO |
| P_PYM_ACC | Facility ODENIS_HESAP_NO |
| P_DESC | GLBL_FUNCTIONS.TRING with contract MUKAVELE_NO |
| P_LOAN_TYPE | Contract KREDIT_KHAT |
| P_COUNTER_ACC | Configured passive-account counter role via GLBL_HESAP.GET_ACCOUNT_PR |
| P_COUNTER_SUB | Facility DOVIZ_KOD + 9000 |
| P_LIM_ACC | Contract LIMIT_HESAP_NO |

The query uses facility MUSTERI_NO, not ODENIS_MUSTERI_NO, for the destination customer. It does not read the header's payment-account coordinates or use a fallback expression. Confirm intended routing where the destination account belongs to a different customer.

The local amount uses contract currency; the counter subaccount uses facility currency. Exact internal account identifiers are intentionally omitted.

### 2. Result cardinality and missing template

[GET_VOUCHER_DATA_FROM_QUERY](../../../loan-api/api-reference.md#get-voucher-data-from-query) returns one DEFAULT group for a SINGLE_ROW query without a GROUP_CODE column. It rejects zero or multiple rows.

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) then selects LOAN_OPERATION_VOUCHER rows matching the exact operation and group. Missing templates invoke its error helper, rather than automatically constructing journal directions from the query aliases.

None of the 129 supplied voucher rows matches DISBURSE_LOAN. Therefore P_MAIN_ACC, P_PYM_ACC and P_LIM_ACC can be identified as available input values, but their presence does not prove a particular debit or credit role. The missing mapping must be confirmed from the authorized deployment or originating accounting process.

### 3. Example — query result, not a posting

Assume a single valid active header for a draw of 1,000, a contract-currency rate of 1.70 and unique matching loan/facility rows.

| Query value | Illustrative result |
|---|---:|
| P_AMOUNT | 1,000 |
| P_AMOUNT_LC | 1,700 |
| Result group | DEFAULT |
| Number of matching templates in supplied extract | 0 |

The arithmetic is supported by the query. It does not establish that 1,000 is credited to the customer's account or debited to principal, or that the limit is reduced. No debit/credit table is invented for this operation.

The shared [DO_JOURNAL_ENTRY](../../../loan-api/api-reference.md#do-journal-entry) processes mapped entries only after the relevant configuration and conditions have been resolved. Without the required mapping, the supplied query alone is insufficient to produce the documented journal.

## Comparison with TRANCHE

| Feature | DISBURSE_LOAN | TRANCHE |
|---|---|---|
| Business name | Kreditin verilməsi | Loan or tranche disbursement |
| Manual list | Not listed | Listed |
| Selection query | NULL | Product/status-specific |
| APEX features | NULL | Configured |
| Principal source in voucher | Header TRN_AMOUNT | Header TRN_AMOUNT |
| Voucher result type | SINGLE_ROW | SINGLE_ROW |
| Templates | 0 supplied | 4 supplied |
| Destination | Facility coordinates, facility customer | Header coordinates with individual facility fallbacks |
| Initial commission / interest charge | Not projected | COM_AMOUNT and INT_COM_AMOUNT projected |
| Ordinary schedule | No enabled branch | Conditional generation |
| Tranche creation | No dedicated branch; unsupported in tranche dispatch | CREATE_TRANCHE for tranche-enabled loan |
| Disbursement status and cumulative amounts | No dedicated update | Staged in TRANCHE branch |
| Plan control / deletion control | Y / Y | Y / Y |

Do not replace the missing DISBURSE_LOAN mapping with the four TRANCHE templates without an authorized business and accounting decision. The operations may have different initiating contexts even though their query inputs overlap.

## History and Reversal

The controller's generic CREATE_LOAN_HISTORY call passes the operation code, document, logical business date and transaction identity. [LOAN_API.CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) derives monetary history from qualifying posted journal lines, with a metadata-only fallback.

No dedicated DISBURSE_LOAN history-creation caller was identified. One additional textual reference to the code exists in the supplied KRD2204_0_API specification, but it is inside a block comment: the inactive GET_TRANSH_INFO DATE mode would find the maximum nondeleted DISBURSE_LOAN/TRANCHE history date for a document and compare monitoring dates with that date. It must not be presented as an active monitoring integration.

For original-transaction deletion, DO_ERASE uses the shared tranche deletion call when applicable and REVERSE_UPDATE for recorded mapped values/snapshots. BOOK_ERASE conditionally requests journal erasure. DELETE_CONTROL = Y enables the later-operation history-sequence check for the same document and transaction date. These common branches do not establish a specialized undo of initial loan/facility creation.

See [shared reversal](../technical-reference.md#reversal). The actual original transaction, upstream records and financial effects must be identified before prescribing a recovery procedure.

## Dependencies

### Controller procedures

Package: GAIA.KRD2204_0_API

| Procedure | Responsibility |
|---|---|
| VALIDATE_ROW | Common lookup count, portfolio and written-off status restriction |
| JUSTDOIT | Conditional journal preparation and generic execution |
| DO_NEW | Common metadata and conditional account creation; no dedicated disbursement branch |
| BOOK_NEW | Conditional posting and enabled plan control |
| DO_ERASE / BOOK_ERASE | Shared reversal mechanisms |

### Shared methods

| Method | Role |
|---|---|
| LOAN_REPORT_API.GET_LOAN_LOV_QUERY | Missing-query error sentinel |
| LOAN_REPORT_API.IS_FEATURE_ACTIVE | Inactive features for NULL definition |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Query-to-voucher mapping; requires matching template |
| [LOAN_API.GET_VOUCHER_DATA_FROM_QUERY](../../../loan-api/api-reference.md#get-voucher-data-from-query) | DEFAULT group and SINGLE_ROW cardinality |
| [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) | Conditional common account creation |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply mapped metadata |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Applicable plan consistency check |
| [LOAN_API.CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) | Posted monetary or metadata-only history |
| GLBL_CCY.GET_CUR_RATE | Query local amount |
| GLBL_HESAP.GET_ACCOUNT_PR | Resolve passive counter role |

### Data objects

| Object | Role |
|---|---|
| LOAN_OPERATION_DESC | Operation definition, query, feature and control flags |
| LOAN_OPERATION_VOUCHER | No matching template in supplied configuration |
| SS_KRD2204_0_LOG / SSV_KRD2204_0_LOG | Persisted operation header |
| KRD_TEKLIF_DETAY / KRD_TESIS | Existing contract and facility |
| LOAN_PORTFOLIO_LITE | Common validation context |
| LOAN_ACC_TYPES_PR | Conditional account creation rules |
| LOAN_PAYMENT_PLAN / LOAN_EOD_CONTROL_EXP | Applicable consistency control |
| GL_JOURNAL_LINES / LOAN_OPERATION_HISTORY | Financial and historical evidence |

## Error Handling

| Situation | Review |
|---|---|
| Operation not selectable | Actual approved caller and deployed operation-list configuration |
| ERR lookup record | NULL LOAN_LOV_QUERY; count alone does not establish successful eligibility |
| Missing portfolio | Existing document and portfolio context |
| SINGLE_ROW failure | Active header and unique contract/facility records |
| Missing DEFAULT template | Authorized LOAN_OPERATION_VOUCHER extract for DISBURSE_LOAN |
| Invalid amount or routing | Upstream validation, TRN_AMOUNT, actual destination and currency |
| Unsupported tranche operation | Controller dispatch and actual initiating service |
| Uncertain execution | Actual account balances, disbursement status, plan, journal and transaction history |

### Open implementation questions

Complete the following at the final clarification stage:

1. Identify the actual package, screen or service that creates DISBURSE_LOAN, including whether another module performs initial contract and facility creation.
2. Confirm whether the operation is currently used and in which product or deployment.
3. Obtain the actual DISBURSE_LOAN voucher templates, or identify the separate accounting service that owns the initial disbursement.
4. Establish upstream eligibility, approved amount validation, plan creation, status/metadata updates and any tranche support.
5. Reconcile the destination customer and currency rules with the authorized accounting configuration.

The missing query/template/dispatch elements are source-observed gaps, not confirmed production defects or proof of an unused operation. No successful disbursement or reversal has been executed in this review.

[2204 Technical Reference](../technical-reference.md) · [Troubleshooting](../error-handling.md) · [← 2204 — Operations](../README.md#operations)
