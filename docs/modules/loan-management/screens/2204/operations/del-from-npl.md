# DEL_FROM_NPL — Off-balance-sheet debt removal

[← 2204 — Operations](../README.md#operations)

*Balansdankənar borcun silinməsi*

## Description

DEL_FROM_NPL is a configured operation for removing off-balance-sheet debt. The implemented 2204 controller treats it as a closure-related operation: it requests closure of linked loan accounts and stages the contract's closure metadata.

The reviewed configuration does not contain a dedicated accounting query, voucher templates or loan-selection query for this operation. Therefore the financial removal of the outstanding written-off debt, the approved initiating workflow and its exact eligibility rules cannot be established from this controller alone.

This is distinct from [WOFF](woff.md), which reclassifies debt, [WOFF_PAYMENT](woff-payment.md), which collects written-off debt, and [UN_WOFF](un-woff.md), which restores normal status. It shares some controller branches with [CLOSE](close.md) but does not implement every CLOSE-specific action.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Process](#operation-process) · [Account Closure](#account-closure) · [Payment Plan and Tranches](#payment-plan-and-tranches) · [Accounting](#accounting) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Business purpose | Removal of off-balance-sheet debt, as named in operation configuration |
| Manual selection | Not listed in the reviewed manual operation list |
| Loan eligibility | No dedicated loan-selection query; an open-loan or WOFF-only predicate is not established |
| Written-off status | Permitted by the common WOFF-status restriction |
| Portfolio context | Common validation requires a matching LOAN_PORTFOLIO_LITE record |
| Account closure | Requests closure of linked non-payment accounts |
| Financial settlement | No operation-specific voucher or balance-zeroing implementation established |
| Plan control / deletion control | Y / Y |

Permission within the WOFF-status restriction is not a requirement that the selected loan must be in WOFF status. Likewise, the operation name does not establish authorization to forgive a debt, remove a receivable or close a loan with outstanding balances.

The initiating service must be identified before presenting an executable business procedure. No manual entry or automatic EOD invocation is established in the reviewed materials.

## Operation Configuration

| Parameter | Value |
|---|---|
| OPER_TYPE | DEL_FROM_NPL |
| OPER_TYPE_NAME | Balansdankənar borcun silinməsi |
| TRN_CALLER | 2204 |
| IS_EOD_OPER_YN | N |
| PLAN_CONTROL | Y |
| DELETE_CONTROL | Y |
| APEX_CONDITIONS | NULL |
| LOAN_LOV_QUERY | NULL |
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| Voucher templates | 0 in the supplied operation configuration |

The common persisted header contains OPER_TYPE, DOC_NO and TX_FID. These fields identify the requested operation and document, but no operation-specific amount, allocation, funding-account, proposed-information, ordinary-plan or tranche feature is enabled.

LOAN_REPORT_API.IS_FEATURE_ACTIVE requires an operation definition with non-NULL APEX_CONDITIONS and returns false on lookup failure. For the reviewed DEL_FROM_NPL definition this makes the feature-gated branches inactive.

## Operation Process

```mermaid
flowchart TD
    A["Authorized originating workflow — not established"] -.-> B["Persisted 2204 transaction"]
    B --> C["Common validation"]
    C --> D["Validation-stage journal request — no configured voucher"]
    D -.-> E["Execution dispatch"]
    E --> F["BOOK_NEW — applicable plan control"]
    F --> G["DO_NEW — request account closure"]
    G --> H["Stage closure date, time and status"]
    H --> I{"Tranche-enabled loan?"}
    I -->|Yes| J["Unsupported operation error in controller"]
    I -->|No| K["Conditional account creation and finalize metadata"]
    K --> L["History and applicable overdue correction"]
    L --> M["Document processing and transaction finalization"]
```

This is a source-derived controller flow, not a verified end-to-end workflow. It deliberately does not invent a prior accounting settlement or approved external caller.

### 1. Validate the transaction

JUSTDOIT initializes the transaction and invokes VALIDATE_ROW for every loaded header. For non-delete processing, VALIDATE_ROW:

- Counts rows returned by LOAN_REPORT_API.GET_LOAN_LOV_QUERY for the document and operation.
- Invokes the error helper for zero rows or multiple rows.
- Requires exactly one matching portfolio record.
- Permits DEL_FROM_NPL when the portfolio loan status is WOFF.

A significant validation limitation is that GET_LOAN_LOV_QUERY pipes a single record with C0 = ERR when LOAN_LOV_QUERY is NULL. VALIDATE_ROW counts all returned records; it does not explicitly filter the error sentinel. The count can therefore equal one without a successful eligibility lookup.

This is a static observation, not proof of successful or authorized execution. Confirm the actual upstream validation and the intended handling of the error record.

### 2. Prepare journal information

For a VALIDATE request, JUSTDOIT calls the shared journal-creation procedure in CREATE mode when the accounting context permits. It also invokes the collateral helper and requests FORMCLOSE document processing before returning.

For DEL_FROM_NPL, the configured VOUCHER_QUERY is NULL, so the shared voucher-processing branch is skipped. The collateral helper performs no DEL_FROM_NPL-specific release. Validation alone does not establish that any off-balance-sheet amount has been removed.

### 3. Book before closure

DEL_FROM_NPL is one of two operations (with CLOSE) whose DO_NEW call is deferred until after BOOK_NEW. For insert/update processing, the first execution pass skips DO_NEW for these operations; the second pass calls BOOK_NEW and then DO_NEW.

BOOK_NEW:

- Counts existing GL_JOURNAL_LINES for the transaction; if rows exist and the accounting context permits, requests POST through the operation's shared voucher service.
- Invokes plan control for APEX/SS callers if PLAN_CONTROL is Y.

The POST request still uses the NULL voucher query, so it does not establish posting of those existing journal rows by this operation. The enabled plan control is evaluated before the closure metadata is applied.

### 4. Apply closure-related changes

DO_NEW initializes loan context and clears the shared additional-data workspace. It stages LAST_CALC_ACCESS_DATE as the logical date minus one when the previous value is non-NULL.

The common CLOSE/DEL_FROM_NPL branch then performs the following:

| Controller action | Result or boundary |
|---|---|
| ADD_COLUMN_UPDATE for TRANCHE_STATUS | Stages target D using the contract's current KR_STATUS as the old value |
| CHANGE_ACCOUNT_STATUS(document, C) | Requests closure of linked non-payment accounts |
| DO_COLLATERAL_OUT(TABLE_UPD, I) | Calls the shared helper; actual release is implemented only for CLOSE |
| ADD_COLUMN_UPDATE for ACC_CLOSE_DATE | Stages logical business date using KDATE as the old value |
| ADD_COLUMN_UPDATE for ACC_CLOSE_TIME | Stages GLBL.GETTIME using KTIME as the old value |

The named mapped updates are applied later through FINALIZE_ADDTIONAL_PROCESS. The actual physical target columns depend on the configured field mapping. No dedicated change to LOAN_STATUS, debt balance or category 677/1 is implemented by this branch.

Unlike CLOSE, DEL_FROM_NPL does not enter the explicit remaining-commission alignment branch.

### 5. Finalize and record history

If execution reaches the common finalization stage, the controller calls [CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) with the operation code and no specific account-type selector. This routine evaluates creation configuration and conditions; no dedicated DEL_FROM_NPL account creation is established without those rows.

[FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) applies eligible staged metadata. JUSTDOIT then records loan history, invokes applicable overdue correction for APEX/SS insert/update callers, processes documents and requests the CLOSED transaction state.

CLOSED is a transaction-framework state, not evidence that every balance was cleared or every account closed. The controller has no explicit commit or rollback in JUSTDOIT; downstream transaction handling remains relevant.

## Account Closure

[LOAN_API.CHANGE_ACCOUNT_STATUS](../../../loan-api/api-reference.md#change-account-status) is the shared account-status service used in DO_NEW and DO_ERASE.

It selects linked CS_ACCOUNT rows with ACC_TYPE different from PYMT, without filtering balance, existing account status, currency or tranche number. NULL account types do not satisfy the inequality.

| Action | Service |
|---|---|
| C | GLBL_HESAP.HESAPNO_KAPA |
| O | GLBL_HESAP.HESAPNO_AC |

The wrapper does not inspect the returned PRESULT after either call. Its implementation does not establish whether an account with a nonzero balance can be closed, whether such a request is rejected, or whether a downstream service performs another financial action.

For example, assume a written-off loan has NPL_MAIN, NPL_INT, MAIN and PYMT accounts. Action C requests closure of the first three linked account types and excludes PYMT. This describes account selection only, not guaranteed closure or balance settlement.

### Overdraft integration

For a contract with KREDIT_KHAT = OV, CHANGE_ACCOUNT_STATUS also invokes [LOAN_CATEGORY_API.CHANGE_OV_STATUS](../../../loan-category-api/api-reference.md#change-ov-status) with the customer number.

That routine delegates to [LOAN_API.CREATE_OVERDRAFTS](../../../loan-api/api-reference.md#create-overdrafts) in CLOSE_LOAN mode. The request is customer-scoped and can occur for either C or O action; its selection and reconciliation rules are owned by the delegated service. This is an indirect category-package dependency, not a direct DEL_FROM_NPL category update.

## Payment Plan and Tranches

### Ordinary loan

The common UPDATE_PAYMENT_PLAN procedure includes DEL_FROM_NPL in its existing-plan copy/alignment family. However, that code is inside the KRD2204_1 feature gate. The supplied operation definition has no APEX_CONDITIONS, so this feature is inactive.

DO_NEW likewise gates ordinary-plan snapshot and replacement through KRD2204_1. No dedicated ordinary-plan settlement or rewrite is established for this configuration.

PLAN_CONTROL = Y is independent of plan replacement. [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) checks LOAN_EOD_CONTROL_EXP and otherwise delegates to GET_PLAN_ERROR. The check occurs in BOOK_NEW before DO_NEW for this closure family. It does not prove that a later account closure leaves the plan consistent.

### Tranche-enabled loan

The 2204 DO_NEW tranche dispatch does not include DEL_FROM_NPL in its PAYMENT call list or its permitted no-action list. If WITH_TRANCHE_INFO_YN = Y, execution reaches the unsupported-operation error helper.

The tranche package's private plan helper does mention DEL_FROM_NPL in a copy/alignment branch, but the reviewed controller does not dispatch the operation to that helper. This latent branch is not evidence of a supported tranche closure workflow.

The controller requests account closure before reaching its unsupported-tranche error. Confirm the surrounding rollback and downstream account-service transaction behavior; do not assume earlier effects are automatically undone.

## Accounting

### Configuration and posting boundary

The supplied operation definitions contain no voucher query or result type for DEL_FROM_NPL. None of the 129 supplied voucher templates belongs to this operation.

[LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips its full voucher-processing branch when VOUCHER_QUERY is NULL, including its internal expense-only check. This differs from an empty result returned by an existing query.

Consequently no dedicated debit account, credit account, amount source, currency conversion or debt-extinguishment journal can be documented for this operation. An authorized external settlement or other accounting process may exist, but its implementation has not been established.

Account closure is not a substitute for accounting settlement.

### Illustrative reconciliation

Assume a written-off loan has the following current balances before the closure request:

| Account | Outstanding amount (AZN) |
|---|---:|
| NPL_MAIN | 800 |
| NPL_INT | 60 |
| Total | 860 |

From the reviewed DEL_FROM_NPL implementation it is possible to identify the requested account-status and mapped closure changes, but not a journal reducing the 860 AZN to zero. It would be incorrect to invent a counter-account entry or describe the debt as extinguished merely because the controller requests account closure.

For an authorized test, establish the originating accounting operation, compare the posted ledger and account balances before and after processing, and reconcile the closure metadata and applicable plan. This example is not a transaction instruction or an executed test.

### Comparison with related operations

| Operation | Configured accounting | Controller objective |
|---|---|---|
| [WOFF](woff.md) | 26 templates / 13 groups | Reclassify eligible debt to written-off accounts |
| [WOFF_PAYMENT](woff-payment.md) | 39 templates / 13 groups | Collect written-off debt |
| [UN_WOFF](un-woff.md) | 24 templates / 12 groups | Restore eligible debt to normal accounts |
| [CLOSE](close.md) | 14 templates / 14 groups | Applicable settlement and closure |
| DEL_FROM_NPL | No query or templates | Closure-related metadata/account requests; financial removal path not established |

[CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) derives monetary history from qualifying posted journals and supports a metadata-only fallback. A DEL_FROM_NPL history row therefore does not prove a monetary reduction of written-off debt.

## Reversal

DEL_FROM_NPL follows the closure-related delete branch during the first execution pass of JUSTDOIT:

1. DO_ERASE calls the tranche deletion service if the current tranche flag is Y.
2. CHANGE_ACCOUNT_STATUS(document, O) requests reopening of linked non-payment accounts.
3. DO_COLLATERAL_OUT(TABLE_UPD, D) runs the common helper, whose actual guarantee reversal is CLOSE-specific.
4. [LOAN_API.REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) restores recorded OLD mapped values and available table snapshots using the original history FID.
5. BOOK_ERASE(ERASE) conditionally requests journal erasure when the broker state is WFDAP and a journal header exists. The returned accounting error value is not inspected locally.
6. CREATE_LOAN_HISTORY marks history as deleted and, because DELETE_CONTROL = Y, checks later nondeleted FIDs for the same document and transaction date.

The history-sequence rule occurs after the history status update. The controller requests DELETED at the end of successful processing; it does not establish that every original financial or downstream account effect was reversed. Follow the [shared reversal mechanism](../technical-reference.md#reversal) and approved recovery process.

## Dependencies

### Controller procedures

Package: GAIA.KRD2204_0_API

| Procedure | Purpose |
|---|---|
| VALIDATE_ROW | Common lookup count, portfolio and status restriction |
| JUSTDOIT | Validation, closure-specific booking order and history |
| BOOK_NEW | Conditional posting request and enabled plan control |
| DO_NEW | Account closure and mapped closure metadata |
| DO_COLLATERAL_OUT | Shared helper; no DEL_FROM_NPL-specific collateral action |
| UPDATE_PAYMENT_PLAN | Latent ordinary plan branch; feature absent |
| DO_ERASE / BOOK_ERASE | Applicable reopening, metadata reversal and journal erasure |
| ENDPROCESS | Transaction state request |

### Shared procedures and functions

| Method | Purpose |
|---|---|
| LOAN_REPORT_API.GET_LOAN_LOV_QUERY | Configured loan-selection lookup and error sentinel |
| LOAN_REPORT_API.IS_FEATURE_ACTIVE | Feature gates |
| [LOAN_API.CHANGE_ACCOUNT_STATUS](../../../loan-api/api-reference.md#change-account-status) | Linked account closure/reopening |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply mapped closure metadata |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Shared voucher entry point; no query configured |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Applicable plan consistency check |
| [LOAN_API.CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) | Monetary or metadata-only history |
| [LOAN_API.REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) | Restore recorded original values and snapshots |
| [LOAN_TRANCHE_API.DO_DELETE_OPERATION](../../../loan-tranche-api/api-reference.md#do-delete-operation) | Conditional tranche reversal path |
| [LOAN_CATEGORY_API.CHANGE_OV_STATUS](../../../loan-category-api/api-reference.md#change-ov-status) | Indirect overdraft reconciliation |

### Data objects

| Object | Role |
|---|---|
| LOAN_OPERATION_DESC | Operation definition, missing query and feature configuration |
| LOAN_OPERATION_VOUCHER | No matching template in supplied configuration |
| SS_KRD2204_0_LOG / SSV_KRD2204_0_LOG | Persisted operation context |
| KRD_TEKLIF_DETAY | Loan contract and closure context |
| LOAN_PORTFOLIO_LITE | Common validation context |
| CS_ACCOUNT | Linked account identities and statuses |
| LOAN_PAYMENT_PLAN | Existing plan; no dedicated replacement established |
| LOAN_EOD_CONTROL_EXP | Plan-control exemption |
| GL_JOURNAL_LINES / GL_JOURNAL_ENTRIES | Accounting evidence and erasure conditions |
| LOAN_OPERATION_HISTORY | Posted movements, mapped metadata and deletion sequence |

## Error Handling

| Situation | What to check |
|---|---|
| Operation not selectable | Approved originating workflow and actual operation-list configuration |
| ERR lookup result | Missing LOAN_LOV_QUERY; count-only validation does not establish eligibility |
| Missing portfolio record | Loan document and portfolio lookup |
| Existing nonzero debt | Actual authorized settlement and ledger evidence; account closure does not establish a zero balance |
| Account closure unsuccessful | Delegated account-service result and actual account status |
| Plan-control diagnostic | Existing plan consistency and exemption configuration |
| Unsupported tranche operation | WITH_TRANCHE_INFO_YN and missing controller dispatch |
| Missing closure metadata | Configured mapping, finalization and actual contract fields |
| Reversal rejected | Original history, later-operation sequence and actual journal/account state |

### Open implementation questions

Before this operation is approved as a complete business workflow, identify:

- The actual application, package or external caller that creates DEL_FROM_NPL transactions.
- The approved eligibility criteria, including whether all written-off balances must already be zero.
- The accounting process responsible for off-balance-sheet debt removal, if separate.
- The intended treatment of collateral, commission and tranche-enabled loans.
- Actual account-service failure behavior, transaction atomicity and permitted reversal.

The observations above follow the reviewed configuration and controller implementation. They do not establish a complete operational recipe. Recommended authorized validation includes a zero-balance written-off loan, nonzero written-off balances, a non-WOFF loan, an overdraft, a tranche-enabled loan, missing lookup configuration and reversal. Do not execute these cases against live loans merely to resolve documentation gaps.

[2204 Technical Reference](../technical-reference.md) · [Troubleshooting](../error-handling.md) · [← 2204 — Operations](../README.md#operations)
