# UN_WOFF — Restore written-off loan

[← 2204 — Operations](../README.md#operations)

*Ümidsiz kreditdən bərpa*

## Description

UN_WOFF returns an eligible written-off loan to normal status and transfers the applicable outstanding written-off balances back to their normal loan-account counterparts. It also maps outstanding repayment-plan amounts back to normal account types where the applicable plan-processing path is active.

This is a new business operation on the current debt, not deletion or reversal of the original [WOFF](woff.md) transaction. Repayments already made through [WOFF_PAYMENT](woff-payment.md) are not intended to be collected again. The configured accounting reads remaining staged balances rather than the original write-off amount.

The operation does not explicitly undo every WOFF metadata change: the reserve description, category and calculation-stop intervals have no symmetric restoration branch in this controller.

**On this page:** [Business Rules](#business-rules) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Status and Category Changes](#status-and-category-changes) · [Payment Plan](#payment-plan) · [Accounting](#accounting) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Behavior |
|---|---|
| Contract | Open loan (KDATE IS NULL), KR_STATUS B or C |
| Loan status | LOAN_STATUS = WOFF |
| Risk group | No dedicated UN_WOFF risk-group test; the WOFF-specific check does not apply |
| Transfer basis | Nonzero payable BALANCE in persisted account detail, rather than PYMT_AMOUNT |
| Funding | No customer payment-account feature; accounting transfers existing debt |
| Ordinary plan | KRD2204_1 enabled if WITH_TRANCHE_INFO returns N |
| Plan control / deletion control | Y / Y |
| EOD operation definition | N |

VALIDATE_ROW checks lookup cardinality and the portfolio context. UN_WOFF is permitted by the controller's written-off loan restriction. The operation definition does not require a specific original WOFF transaction FID or an explicit nonzero account balance in the loan lookup.

A zero-balance loan may satisfy the lookup, but journal preparation has a separate nonempty-result requirement. Business authorization and the reason for restoration must be established independently.

## Operation Fields

| Field / region | Meaning | Use |
|---|---|---|
| OPER_TYPE | Əməliyyat Növü | UN_WOFF |
| DOC_NO | Sənəd № | Select a written-off contract |
| DESCRIPTION | Açıqlama | Common operation description |
| KRD2204_2 | Account information | Review written-off accounts and recorded balances |
| BALANCE | Outstanding account balance in detail | Amount basis of the UN_WOFF voucher query |
| PYMT_AMOUNT | Staged allocation amount | Shared detail field; not the voucher amount basis |
| KRD2204_1 | Ordinary repayment plan | Conditional plan preview and transformation |

Only KRD2204_2 and conditional KRD2204_1 are explicitly enabled in the operation definition. TRN_AMOUNT, PYMT_ACC, PYMT_INFO, OPEN_ALLOCATE, NEW_INFO, CAN_UPD_STOP_INT, TRANCHE_NO and KRD2204_7 are not enabled there.

Do not interpret UN_WOFF as a manual partial repayment or an editable restoration-amount workflow. The common document-selection event sets ALLOCATE_TYPE to 1, but the operation is absent from the dedicated TOTAL amount initialization list. The exact deployed field-event sequence that populates all required account detail needs confirmation.

## Operation Process

```mermaid
flowchart TD
    A["Select open WOFF loan"] --> B["Review current written-off balances"]
    B --> C["Prepare applicable account and plan detail"]
    C --> D["Save and submit"]
    D -.-> E["Authorized transaction dispatch"]
    E --> F["Validate and prepare vouchers from BALANCE"]
    F --> G["Apply ordinary or applicable tranche plan"]
    G --> H["Stage NORM status and DEFAULT payment order"]
    H --> I["Conditional account creation and metadata finalization"]
    I --> J["Post accounting and check plan"]
    J --> K["History and applicable overdue correction"]
```

This diagram is a conceptual summary of responsibilities, not a verified UI-to-posting trace. In DO_NEW, ordinary plan replacement occurs before status staging; tranche dispatch follows status staging and precedes metadata finalization.

### 1. Select and review the loan

Select an eligible open WOFF contract. Review the current written-off balances, the corresponding normal loan accounts and any earlier collections. The accounting basis is the persisted detail BALANCE for the new transaction, not the amount recorded by the original WOFF transaction.

The generic SET_MULTI_ITEM amount event can call [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) with UN_WOFF when KRD2204_2 is active and the allocation mode is standard. The helper selects eligible nonzero-balance accounts and can return account information for a zero request.

The controller may rebuild the account collection and calculate the header amount from allocated payments. Unlike WOFF, UN_WOFF is not in the document-selection TOTAL initializer. Its voucher uses BALANCE even if PYMT_AMOUNT differs or is zero. Neither a header amount nor an allocation total alone proves what will be restored.

### 2. Prepare the applicable plan and account detail

For an ordinary loan, UPDATE_PAYMENT_PLAN maps eligible schedule rows to normal account types and exposes the resulting staged plan. Review the preserved paid amounts and the unpaid schedule.

For tranche-enabled loans, the execution controller supports UN_WOFF, but the form's special tranche ALLOCATE dispatch list omits it. There is no explicit tranche-detail feature. Do not assume a complete tranche collection is generated automatically; verify the persisted account/tranche rows and caller path.

### 3. Save and validate

Use the [2204 User Guide](../user-guide.md#save-and-approval). The operation header and applicable details are saved and dispatched through the transaction framework.

JUSTDOIT validates the document and portfolio and, for a VALIDATE request, prepares the configured journal in CREATE mode when the accounting context permits. Normal-account targets, reserve accounts and counter-account roles must be resolvable at this stage.

### 4. Apply and post

UN_WOFF follows the ordinary non-closure execution order: DO_NEW before BOOK_NEW for insert/update processing.

DO_NEW snapshots and replaces the ordinary plan where enabled, stages LOAN_STATUS = NORM and PYM_ORDER_TYPE = DEFAULT, invokes the tranche PAYMENT path where applicable, calls the common account-creation service and finalizes staged metadata.

BOOK_NEW requests POST when existing journal lines and the accounting context permit. It also calls plan control for applicable APEX/SS callers. JUSTDOIT records operation history and invokes the common overdue correction for applicable APEX/SS insert/update processing.

The main controller has no explicit COMMIT or ROLLBACK for this execution block. The actual posted account movements, restored status and plan must be reconciled before completion is asserted.

## Status and Category Changes

### What is explicitly restored?

| Field or record | WOFF | UN_WOFF |
|---|---|---|
| LOAN_STATUS | WOFF | NORM |
| PYM_ORDER_TYPE | WOFF | DEFAULT |
| DESCRIPTION1 | RESERVE | No dedicated update |
| Category 677/1 | New open category record | No dedicated closure or restoration |
| Interest-stop intervals | Proposed ALL stop, then replacement | No dedicated removal or replacement |
| Existing plan | Map unpaid rows to WOFF types | Map unpaid rows to NORM types |
| Repayment history | Preserve paid portions | Preserve paid portions |
| Ordinary schedule regeneration | Conditional WOFF generation | No explicit UN_WOFF generation branch |

The two status/order updates are staged by ADD_COLUMN_UPDATE and applied by [FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process). DEFAULT is a fixed target value, not retrieval of the loan's pre-WOFF payment-order configuration.

The controller does not explicitly change KR_STATUS or restore a prior risk group. Common processing can stage LAST_CALC_ACCESS_DATE as logical date minus one when the existing value is non-NULL, but this does not remove an interest-stop interval.

Consequently, automatic resumption of interest calculation, clearing of DESCRIPTION1 = RESERVE, and closure of category 677/1 cannot be inferred from UN_WOFF alone. Review the actual records and any separate approved operations, such as the stop-interval maintenance described in [STOP_INT](stop-int.md).

### Conditional account creation

The common DO_NEW path calls [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) using UN_WOFF and no explicit account-type selector. It evaluates operation-specific creation conditions in LOAN_ACC_TYPES_PR and resolves account currency and the GL matrix. The resulting account set depends on configuration.

The accounting query expects normal counterparts; it does not itself open them. Validation-stage journal preparation occurs before the common creation stage, so account readiness must be established separately.

### Difference from transaction reversal

UN_WOFF does not load the original WOFF transaction's OLD metadata or snapshots. [LOAN_API.REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) is a separate reversal mechanism that uses the original history FID, mapped OLD values and logged snapshots.

[LOAN_API.DO_DELETE_OPERATION](../../../loan-api/api-reference.md#do-delete-operation) provides a related shared original-transaction reversal route, including accounting treatment and history state changes. The local screen's DO_ERASE/BOOK_ERASE path is described in [Technical Reference](../technical-reference.md#reversal). Do not substitute a new UN_WOFF transaction for an authorized correction of an erroneous original WOFF.

## Payment Plan

### Ordinary loans

When KRD2204_1 is active, UPDATE_PAYMENT_PLAN calculates plan-enabled principal and interest from balances without subtracting staged PYMT_AMOUNT for WOFF and UN_WOFF.

It sets the target status to NORM and maps existing account types with [GET_ACC_TYPE_BY_STATUS](../../../loan-api/api-reference.md#get-acc-type-by-status), using the existing contract status as source.

| Original plan condition | Temporary plan treatment |
|---|---|
| Paid amount > 0 or row is closed | Retain a closed row of the original account type with payment amount = paid amount and paid amount = original paid amount |
| Open row | Insert the mapped normal account type with payment amount = original payment less NVL(paid,0), paid amount = 0 |
| Missing mapped type/date at or after earliest open date | Supplement a zero-amount row when the NOT EXISTS predicate applies |

The mapping is applied even to source rows for which only a paid/closed record is retained. A missing configuration can therefore affect historical account types, not only currently outstanding ones.

Example: a written-off principal installment of 300 AZN with 120 AZN already repaid is transformed as follows, assuming the appropriate mapping:

| Account type | Payment amount | Paid amount | IS_CLOSED |
|---|---:|---:|---|
| NPL_MAIN (historical paid portion) | 120 | 120 | Y |
| MAIN (remaining debt) | 180 | 0 | N |

The original paid amount remains historical. The remaining scheduled amount is restored, not the full original 300.

UN_WOFF is absent from the explicit ordinary generation list that includes WOFF and from the PAYMENT/LP_PAYMENT/WOFF_PAYMENT type-1/2 generation branch. Its explicit plan behavior is mapping, not creation of a new annuity or restoration of the original pre-WOFF schedule.

The APEX route exposes the temporary rows in KRD2204_1; SS/OAPI can stage rows in SS_KRD2204_1_LOG. In DO_NEW the controller snapshots LOAN_PAYMENT_PLAN, deletes the document's existing rows, inserts the nondeleted persisted rows and stages the maximum plan date as plan-end metadata.

### Tranche-enabled loans

DO_NEW includes UN_WOFF in the dispatch list for [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation), process PAYMENT. It rebuilds collections from nondeleted SSV_KRD2204_2_LOG and SSV_KRD2204_7_LOG records for the transaction.

The PAYMENT service processes supplied positive-amount tranche records. It does not automatically expand the UN_WOFF collection to every positive-balance tranche. The private plan helper snapshots applicable records and maps paid/unpaid schedule rows to NORM types where WITH_PAYMENT_PLAN = Y.

A material asymmetry exists: the shared tranche wrapper calculates signed deltas from account PYMT_AMOUNT and skips CREATE_TRANCHE_HISTORY only for WOFF, **not for UN_WOFF**. If positive UN_WOFF payments reach that wrapper, its ordinary negative-delta/history logic can execute. This is not sufficient evidence that tranche balances remain unchanged during restoration.

For example, a supplied 100 principal payment row mapped to MAIN would project a -100 delta in the private pivot. Whether such a row is generated in a deployed UN_WOFF workflow, and whether the eventual tranche balance reflects the intended reclassification, needs a runtime test.

The controller reconstructs PYMT_ACCOUNT_NO from the loan account number rather than the persisted funding subaccount in this shared path. No funding debit is used by the UN_WOFF voucher itself. Verify the downstream effect of the reconstruction independently.

### Plan control

PLAN_CONTROL = Y. [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) delegates to GET_PLAN_ERROR unless a document exemption exists in LOAN_EOD_CONTROL_EXP. Verify account balances, mapped plan totals and tranche records. A normal return does not prove an exempt loan was checked.

## Accounting

UN_WOFF uses a MULTI_ROW voucher query and 24 templates across 12 written-off account groups. Every supported group has two templates. All requirement expressions and sequence IDs are blank.

### 1. Determine restoration amount

The query joins SS_KRD2204_2_LOG, the operation header, LOAN_ACC_TYPES_PR and KRD_TEKLIF_DETAY. It filters the transaction and UN_WOFF operation, requires IS_PAYABLE = Y, excludes deleted and NULL detail state, and selects rows where ABS(NVL(BALANCE,0)) is positive.

| Query output | Source |
|---|---|
| GROUP_CODE | Written-off account ACC_TYPE |
| P_WOFF_ACC_NO | Original written-off account subaccount |
| P_LOAN_ACC_NO | Mapped normal account subaccount |
| P_PYMT_AMOUNT | A.BALANCE |
| P_PYMT_AMOUNT_LC | A.BALANCE × contract currency rate |
| P_MAIN_RES / P_INT_RES | Resolved reserve account |
| P_RES_SUB | Local reserve subaccount convention |
| P_COUNTER_ACC | Configured active-account counter-account |
| P_COUNTER_SUB | 9000 plus contract currency ID |

The query uses each detail row's signed BALANCE as projected; ABS is only in the filter. It does not aggregate duplicate detail rows or query fresh account balances at voucher time. Its output can differ from the sum of PYMT_AMOUNT and header TRN_AMOUNT.

The normal account type is mapped from WOFF to NORM through GET_ACC_TYPE_BY_STATUS, then outer-joined to CS_ACCOUNT by document and type. Missing or duplicate normal counterparts and closed counterpart accounts must be reviewed; the join has no explicit open-account predicate.

### 2. Reserve mapping

[GET_GL_ACC_FROM_MATRIX](../../../loan-api/api-reference.md#get-gl-acc-from-matrix) derives accounting dimensions from the loan's MAIN account and resolves the configured reserve column in GL_URUN_HESAP_PR.

| ACC_TYPE_GROUP | Reserve selector | Matrix base | Output |
|---|---|---|---|
| MAIN, MAIN_TRS | MAIN_RES | MAIN | P_MAIN_RES |
| OVD_MAIN | MAIN_RES | OVD_MAIN | P_MAIN_RES |
| INT, INT_TRS | INT_RES | MAIN | P_INT_RES |
| OVD_INT | INT_RES | OVD_MAIN | P_INT_RES |
| PEN | PEN_RES | OVD_MAIN | P_INT_RES |

Other groups leave the corresponding reserve output NULL. The active-account counter-account comes from GLBL_HESAP.GET_ACCOUNT_PR. In contrast to WOFF's currency-source-sensitive counter subaccount selection, UN_WOFF uses the contract currency ID directly. Exact internal account identifiers are omitted.

### 3. Two voucher movements

| Movement | Debit | Credit | Nominal debit | Nominal credit |
|---|---|---|---|---|
| Restore normal balance | Mapped normal loan account | Applicable reserve | P_PYMT_AMOUNT | P_PYMT_AMOUNT_LC |
| Reduce written-off balance | Active-account counter-account | Written-off loan account | P_PYMT_AMOUNT | P_PYMT_AMOUNT |

Both explicit local amounts on the first template equal P_PYMT_AMOUNT_LC. The second template leaves both local amounts blank. These mappings were verified for all 12 groups. There is no customer funding debit.

### 4. Configured account groups

| Written-off group | Expected normal counterpart, subject to mapping | Reserve output |
|---|---|---|
| NPL_MAIN | MAIN | P_MAIN_RES |
| NPL_MAIN_TRS | MAIN_TRS | P_MAIN_RES |
| NPL_OVD_MAIN | OVD_MAIN | P_MAIN_RES |
| NPL_INT | INT | P_INT_RES |
| NPL_INT_TRS | INT_TRS | P_INT_RES |
| NPL_OVD_INT | OVD_INT | P_INT_RES |
| NPL_OVD_CALC_INT | OVD_CALC_INT | P_INT_RES |
| NPL_TRS_CALC_INT | TRS_CALC_INT | P_INT_RES |
| NPL_PEN_MAIN | PEN_MAIN | P_INT_RES |
| NPL_PEN_INT | PEN_INT | P_INT_RES |
| NPL_FROZEN_INT | FROZEN_INT | P_INT_RES |
| NPL_FROZEN_PEN_INT | FROZEN_PEN_INT | P_INT_RES |

WOFF has 13 groups, including LP_MAIN. UN_WOFF has no NPL_LP_MAIN template in the reviewed configuration. Its query has no explicit exclusion for that account type. If a payable nonzero NPL_LP_MAIN detail row is returned, the shared voucher engine cannot find a matching template and reports the missing group. Do not assume legal debt is restored or safely ignored.

### 5. Example — partial recovery followed by restoration

Assume a local-currency loan whose original WOFF moved 1,000 principal and 100 interest to written-off accounts. Assume earlier WOFF_PAYMENT collections of 200 principal and 40 interest have been successfully posted, leaving 800 principal and 60 interest in the written-off accounts.

| Account | Original written-off amount | Repaid | Remaining |
|---|---:|---:|---:|
| NPL_MAIN | 1,000 | 200 | 800 |
| NPL_INT | 100 | 40 | 60 |
| Total | 1,100 | 240 | 860 |

Assuming persisted balances agree with the current account balances and all mappings are valid, UN_WOFF prepares:

| Debit | Credit | Amount (AZN) |
|---|---|---:|
| MAIN | MAIN_RES | 800 |
| Counter-account | NPL_MAIN | 800 |
| INT | INT_RES | 60 |
| Counter-account | NPL_INT | 60 |

The restored outstanding debt is 860 AZN, not 1,100 AZN. The earlier 240 AZN remains paid. No new customer collection is generated by this operation. These are illustrative results under the stated account classifications and successful posting, not executed tests.

### 6. Foreign-currency behavior

For an illustrative foreign-currency balance of 100 units and contract rate of 1.70, the first template maps nominal debit 100 and nominal credit 170, both explicit local amounts 170. The counter/NPL template maps nominal 100 on each side and leaves local amounts to the shared accounting service.

Unlike the reviewed nonlegal WOFF template pair, not all four local amount fields are explicitly supplied. [DO_JOURNAL_ENTRY](../../../loan-api/api-reference.md#do-journal-entry) computes unspecified local amounts independently using account currency and its accounting-rate mechanism. Reconcile rates and local amounts before assuming exact financial symmetry with WOFF.

### 7. Journal execution and history

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) executes the configured query and uses [GET_VOUCHER_DATA_FROM_QUERY](../../../loan-api/api-reference.md#get-voucher-data-from-query) to build the group records. MULTI_ROW requires at least one result row. Every returned group requires a matching template. Templates are ordered by sequence ID within a group, but all UN_WOFF sequence IDs are NULL; the role order shown here is explanatory.

[CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) records signed posted monetary movements and mapped metadata/snapshots. History presence alone does not establish posting because a metadata-only fallback is supported.

DELETE_CONTROL = Y enables the shared later-transaction history-sequence check for the same document and date. Reversal of UN_WOFF itself follows the authorized original-transaction correction mechanism, not a new WOFF by default.

## Dependencies

### Controller procedures

Package: GAIA.KRD2204_0_API

| Procedure | Purpose |
|---|---|
| VALIDATE_ROW | Eligible WOFF loan lookup and portfolio validation |
| SET_MULTI_ITEM | Common account and plan preparation |
| UPDATE_PAYMENT_PLAN | Map outstanding ordinary plan rows to normal types |
| DO_NEW | Plan replacement, status staging, tranche dispatch and shared account creation |
| JUSTDOIT | Validate, apply, book and record history |
| BOOK_NEW | Conditional posting and plan control |
| DO_ERASE / BOOK_ERASE | Applicable reversal and journal erasure |

### Shared procedures and functions

| Method | Purpose |
|---|---|
| [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Common account-detail preparation |
| [LOAN_API.GET_ACC_TYPE_BY_STATUS](../../../loan-api/api-reference.md#get-acc-type-by-status) | WOFF-to-NORM account mapping |
| [LOAN_API.GET_GL_ACC_FROM_MATRIX](../../../loan-api/api-reference.md#get-gl-acc-from-matrix) | Reserve-account resolution |
| [LOAN_API.TABLE_LOG_OPERATION](../../../loan-api/api-reference.md#table-log-operation) | Applicable plan snapshots |
| [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) | Conditional account creation |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply mapped metadata |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Voucher-driven accounting |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Applicable plan consistency check |
| [LOAN_API.CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) | Posted movement and metadata history |
| [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) | Applicable tranche plan and balance processing |
| [LOAN_TRANCHE_API.CREATE_TRANCHE_HISTORY](../../../loan-tranche-api/api-reference.md#create-tranche-history) | Shared signed balance/history path |
| [LOAN_API.REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) | Original-transaction restoration, distinct from UN_WOFF |

No direct LOAN_CATEGORY_API call or dedicated category-table change is established for UN_WOFF.

### Data objects

| Object | Role |
|---|---|
| KRD_TEKLIF_DETAY / KRD_TESIS | Contract status, payment order and account references |
| CS_ACCOUNT | Written-off and normal account identities and balances |
| LOAN_ACC_TYPES_PR / KRD_PYM_ORDER | Shared account eligibility and order |
| LOAN_ACC_TYPE_MAPPING | Status-to-account-type mapping |
| GL_URUN_HESAP_PR / GL_SEGMENT_DEFINE / SP_URUN_PR | Accounting matrix and dimensions |
| SS_KRD2204_0_LOG / SS_KRD2204_2_LOG | Persisted header and balance details |
| LOAN_PAYMENT_PLAN / LOAN_TEMPORARY_PAYMENT_PLAN / SS_KRD2204_1_LOG | Ordinary plan transformation and persistence |
| SSV_KRD2204_2_LOG / SSV_KRD2204_7_LOG | Tranche dispatch detail |
| LOAN_TRANCHE_INFO / LOAN_TRANCHE_PAYMENT_PLAN | Tranche balances and plan |
| LOAN_STOP_RATIO_INFO / LOAN_CATEGORY | Existing WOFF effects to review; no dedicated UN_WOFF restoration |
| LOAN_OPERATION_DESC / LOAN_OPERATION_VOUCHER | Operation and journal configuration |
| LOAN_OPERATION_HISTORY / GL_JOURNAL_LINES | Actual operation and financial movement evidence |

## Error Handling

| Situation | What to check |
|---|---|
| Loan unavailable | Open B/C contract in WOFF status, lookup cardinality and portfolio |
| Missing or stale detail | Persisted BALANCE compared with actual current account balance |
| No eligible voucher rows | Nonzero payable detail, correct transaction and state |
| Unexpected negative transfer | Signed BALANCE; ABS predicate does not normalize the projected amount |
| Missing normal counterpart | WOFF-to-NORM mapping and unique account reference |
| Unsupported legal group | NPL_LP_MAIN has no template in this configuration |
| Reserve or FX mismatch | Account group, matrix dimensions, contract and account currencies |
| Schedule inconsistency | Preserved paid rows, mapped unpaid amounts and control result |
| Missing tranche detail | UI preparation versus execution dispatch; verify persisted tranche collection |
| Interest remains stopped | Existing stop intervals and calculation settings |
| Uncertain financial outcome | Reconcile status, journal, plan and actual balances before retry |

### Implementation details to verify

- UN_WOFF restores DEFAULT payment order rather than the original historical order, and does not explicitly clear the reserve description, 677/1 category or WOFF stop intervals.
- Voucher amounts use staged BALANCE instead of PYMT_AMOUNT. Duplicate, stale or negative rows require reconciliation.
- The ordinary plan maps the outstanding amounts without WOFF's explicit regeneration branch.
- The special form tranche allocation list excludes UN_WOFF, but execution dispatch includes it. Confirm how positive tranche records are produced in actual supported workflows.
- The shared tranche wrapper skips the history call only for WOFF. Test UN_WOFF balance deltas rather than assuming symmetry.
- The 24 templates omit NPL_LP_MAIN; if the query returns that group, the voucher engine's missing-template check applies.
- Conditional account creation follows validation-stage journal preparation. Required normal account references must be available in time.
- An open WOFF loan is not necessarily eligible for a successful financial restoration when no nonzero payable detail exists.

These are static observations, not confirmed production defects. Recommended authorized tests include a loan partially repaid after WOFF, ordinary and tranche-enabled contracts, original custom payment order, existing category and stop records, local/foreign currency, legal debt, zero remaining balance, missing mappings and authorized reversal.

[2204 Technical Reference](../technical-reference.md) · [Troubleshooting](../error-handling.md) · [← 2204 — Operations](../README.md#operations)
