# WOFF — Loan write-off

[← 2204 — Operations](../README.md#operations)

*Kreditin ümidsiz hesab edilməsi*

## Description

WOFF transfers eligible outstanding loan balances into written-off account types, applies the configured reserve and counter-account movements, and changes the loan's status and repayment order. It also prepares the applicable interest-stop and repayment-plan changes.

The operation is a reclassification of debt, not a customer repayment or debt forgiveness. The written-off debt can remain collectible through [WOFF_PAYMENT](woff-payment.md) and, for eligible legal debt, [LP_PAYMENT](lp-payment.md). [UN_WOFF](un-woff.md) is a distinct status-restoration operation, not necessarily a complete inverse of every WOFF effect.

**On this page:** [Business Rules](#business-rules) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Account Allocation](#account-allocation) · [Status and Category Changes](#status-and-category-changes) · [Payment Plan](#payment-plan) · [Accounting](#accounting) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Behavior |
|---|---|
| Contract eligibility | KDATE is NULL; KR_STATUS is B or C; LOAN_STATUS is not WOFF |
| Risk group | Must match G_22040_CONTROL; default is 5, with ALL bypassing the group-specific check |
| Amount | Initially calculated from TOTAL loan balance; applicable account allocation subsequently determines the operation amount |
| Account selection | Account types and payment order must allow WOFF |
| Customer funding | No customer funding-account feature enabled; voucher transfers debt between account roles |
| Interest stop | Proposed ALL interval from logical business date to contractual maturity, with calculation-in-stop disabled |
| Ordinary plan | KRD2204_1 enabled only when WITH_TRANCHE_INFO returns N |
| Tranche processing | Separate allocation and application when the tranche flag is Y |
| Plan control / deletion control | Y / Y |
| EOD operation definition | N |

VALIDATE_ROW requires exactly one eligible loan and its LOAN_PORTFOLIO_LITE record. The risk check compares NVL(RISK_GROUP,-1) against NVL(G_22040_CONTROL,5); the package specification initializes the control to 5. The group name comes from the configured RISK_TYPES options. The exception ALL applies to this risk-group test only, not to loan eligibility, other validations or authorization.

The application check is not a determination that a particular loan meets applicable write-off policy. The approved business decision and accounting treatment must be established separately.

## Operation Fields

| Field / region | Meaning | Use |
|---|---|---|
| OPER_TYPE | Əməliyyat Növü | WOFF |
| DOC_NO | Sənəd № | Select eligible contract |
| TRN_AMOUNT | Operation amount | Initialized from total balance and recalculated from eligible allocation |
| KRD2204_2 | Account information | Normal account balances and staged write-off amounts |
| NEW_INFO / KRD2204_4 | Proposed loan information | Context for applicable plan and stop changes |
| KRD2204_6 | Stop intervals | Proposed calculation-stop dates, groups and flags |
| CALC_INT_IN_STOP_NEW | Calculate interest during stop | Proposed calculation setting; interval records carry their own flag |
| KRD2204_1 | Ordinary plan | Conditional plan preview |

The definition enables NEW_INFO, CAN_UPD_STOP_INT, KRD2204_2 and conditional KRD2204_1. It does not explicitly enable TRN_AMOUNT, OPEN_ALLOCATE, PYMT_INFO, PYMT_ACC, TRANCHE_NO or KRD2204_7. TRN_AMOUNT is still initialized programmatically; its ordinary editable control is disabled when the amount feature is absent. Do not present WOFF as a manual repayment amount-entry workflow.

The visible layout depends on the deployed field metadata. Tranche collections are prepared in the controller even though their feature is not explicitly enabled in the operation row.

## Operation Process

```mermaid
flowchart TD
    A["Select eligible loan"] --> B["Load balances and proposed stop intervals"]
    B --> C["Initialize total amount"]
    C --> D{"Tranche-enabled?"}
    D -->|No| E["Prepare account allocation and ordinary plan"]
    D -->|Yes| F["Prepare account and tranche allocation"]
    E --> G["Persist operation and details"]
    F --> G
    G -.-> H["Authorized transaction dispatch"]
    H --> I["Validate and prepare journal"]
    I --> J["Apply stop, plan and category changes"]
    J --> K["Apply tranche plan if applicable"]
    K --> L["Conditional account creation and mapped status changes"]
    L --> M["Book vouchers and plan control"]
    M --> N["History and applicable overdue correction"]
```

The diagram describes controller responsibilities, not a demonstrated transaction trace. The approval/dispatch boundary and actual accounting result depend on the transaction framework.

### 1. Select the loan and initialize data

SET_MULTI_ITEM loads current and proposed loan information, copies existing stop intervals into the NEW_INFO collection and appends a WOFF-specific interval:

| Stop field | Initial value |
|---|---|
| BEGIN_DATE | GLBL.GETSYSDATE |
| END_DATE | Contract BITME_TAR |
| ACC_GROUP_TYPE | ALL |
| CALC_INT_IN_STOP | N |

Existing proposed stop rows are not automatically removed before this interval is appended. Review overlaps, interval boundaries and the case of an already-matured loan. The stop is not an unconditional lifetime suspension.

The initial header amount is calculated with GET_LOAN_AMOUNT(document, TOTAL, logical date), without an operation-code filter.

### 2. Prepare account and plan information

For ordinary loans, the amount-change path calls LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST with WOFF. For tranche-enabled loans the controller includes WOFF in the ALLOCATE dispatch family. The resulting account and applicable tranche collections are rebuilt, and TRN_AMOUNT is adjusted to the sum of returned payment amounts.

Review these values as proposed transfer amounts, not cash repayments. See [Account Allocation](#account-allocation) and [Payment Plan](#payment-plan).

### 3. Save and validate

Use the common [2204 User Guide](../user-guide.md#save-and-approval). Save persists the applicable header and details, then hands off to the transaction framework. JUSTDOIT validates the eligible loan and risk group and, in VALIDATE mode, requests journal CREATE where the accounting context permits.

The voucher query needs existing, uniquely resolved written-off target accounts and reserve/counter-account mappings. Journal preparation precedes the normal DO_NEW execution stage; a conditional account-creation call later in DO_NEW does not prove that a missing target at validation will be repaired.

### 4. Apply and post

For insert/update execution, WOFF follows DO_NEW before BOOK_NEW.

DO_NEW snapshots and replaces applicable stop and ordinary-plan rows, stages status/payment-order/description changes, updates the category records, dispatches applicable tranche PAYMENT processing, calls the shared account-creation service and finalizes mapped metadata changes.

BOOK_NEW requests POST when existing journal lines and the accounting context permit. It invokes applicable plan control for APEX/SS callers. JUSTDOIT then creates history, performs the common overdue-correction call for applicable APEX/SS insert/update callers and finalizes transaction state.

The main controller does not explicitly commit or roll back this execution block. Confirm the actual posted journal, account balances, category, status and schedule before treating the write-off as complete.

## Account Allocation

### Ordinary loans

[GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount) in TOTAL mode sums absolute nonzero linked account balances, without the payable-only filter or an operation-specific filter when P_OPER_TYPE is omitted. This can include balances not eligible for WOFF.

[GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) selects nonzero linked accounts whose ALLOCATION_OPER_TYPE includes WOFF and whose allocation mode is not NONE. It processes accounts in KRD_PYM_ORDER.ORDER_NO sequence. Schedule-based accounts use outstanding due amounts in the first pass and remaining balance in the second pass; other modes use remaining balances.

The ordinary allocator requires resolved normal or partner-payment coordinates even though the WOFF voucher itself does not debit those coordinates. A zero or partial eligible allocation can result when configuration limits the available accounts. The allocator has no final full-allocation assertion.

| Example (illustrative) | Amount |
|---|---:|
| Principal balance (eligible) | 1,000 |
| Interest balance (eligible) | 100 |
| Nonpayable limit balance (assumed not eligible) | 500 |
| Initial TOTAL amount | 1,600 |
| Resulting WOFF allocation | 1,100 |

With these assumed account parameters, the transfer is 1,100, not the full initial TOTAL of 1,600. The header amount is recalculated from the returned allocations. The actual eligible set comes from configuration.

WOFF uses the account-level PYMT_AMOUNT field to carry a write-off transfer, not a payment by the customer. The voucher query additionally filters IS_PAYABLE = Y and nonzero amounts. Reconcile allocated accounts against the supported voucher groups before posting.

### Tranche-enabled loans

[LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) in ALLOCATE mode obtains account-level amounts and passes them through the [tranche allocation wrapper](../../../loan-tranche-api/api-reference.md#generate-allocated-payment-list). The distributor uses scheduled and balance-derived candidates and configured tranche priorities. It returns applicable tranche allocations without posting.

WOFF is not included in the operation set that promotes the individual schedule-update marker to the overall repayment-update flag. The routine resets the update type to zero when the overall flag remains N. The controller persists account and tranche detail for execution.

The wrapper does not actively filter by the forwarded tranche selector and has no final complete-allocation check. Positive tranche records are derived from generated marker keys; separately retained legal-principal rows do not independently create those keys. Review all expected outstanding tranches and legal accounts rather than assuming every tranche is included.

## Status and Category Changes

### Contract metadata

DO_NEW stages the following mapped updates through ADD_COLUMN_UPDATE and applies them through FINALIZE_ADDTIONAL_PROCESS:

| Field | New value |
|---|---|
| LOAN_STATUS | WOFF |
| PYM_ORDER_TYPE | WOFF |
| DESCRIPTION1 | RESERVE |

These values are separate from KR_STATUS, which is not explicitly changed to a closed status by WOFF. The new payment-order type affects subsequent allocation configuration, including WOFF_PAYMENT.

Common processing also stages LAST_CALC_ACCESS_DATE as the logical date minus one when the original value is non-NULL. This is distinct from the interest-stop interval.

### Stop intervals

The controller calls TABLE_LOG_OPERATION to snapshot LOAN_STOP_RATIO_INFO for the document. It deletes the existing document stop records and inserts the nondeleted NEW_INFO rows from SS_KRD2204_6_LOG for the transaction.

This is a replacement of the stop set, not just insertion of one WOFF interval into the permanent table. The copied existing intervals and the new ALL interval become the proposed set. Verify that any intended prior intervals are preserved and that the stop is correctly applied in downstream interest calculations.

### Loan category

DO_NEW snapshots LOAN_CATEGORY and checks for open records with CATEGORY_CODE = 677. If such records exist, it closes those whose CATEGORY_SUB_CODE differs from 1 at the logical date. It then inserts a new open record:

| Field | Value |
|---|---|
| CATEGORY_CODE | 677 |
| CATEGORY_SUB_CODE | 1 |
| DOC_NO | Loan document |
| OP_TX_FID | Current transaction FID |
| CATEGORY_BEGIN_DATE | Logical business date |
| CATEGORY_END_DATE | NULL |

The code does not close an already-open subcategory 1 before inserting the new row. NULL subcategory values also do not satisfy the inequality. The exact business label for the numeric category must be confirmed against the authorized category register. This is a direct category-table change in KRD2204_0_API, not a direct call to LOAN_CATEGORY_API.

### Account creation

The common DO_NEW branch invokes [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) with operation WOFF and no specific account-type selector. The service selects LOAN_ACC_TYPES_PR rows whose CREATION_OPER_TYPE contains WOFF, evaluates each creation condition, resolves the account currency and GL matrix, and creates applicable accounts. It updates facility/contract account references when accounts are created.

This does not establish that every NPL account will be created or that normal accounts will be closed. The actual creation-condition rows are required to establish the account set.

## Payment Plan

### Ordinary plan transformation

When KRD2204_1 is active, UPDATE_PAYMENT_PLAN first computes outstanding plan-enabled principal and interest from account balances. For WOFF and UN_WOFF it deliberately does **not** subtract the staged PYMT_AMOUNT values, because these are reclassification amounts.

The routine maps every existing ordinary plan row to its WOFF account type using [GET_ACC_TYPE_BY_STATUS](../../../loan-api/api-reference.md#get-acc-type-by-status), with the existing loan status as source.

| Existing row | Temporary plan treatment |
|---|---|
| Positive paid amount or closed row | Insert a closed row in the original account type, with payment and paid amounts equal to the original paid amount |
| Open row | Insert mapped WOFF account type with payment = original payment minus NVL(paid,0), paid = 0 |
| Missing mapped type/date from earliest open date | Supplement a zero-amount mapped row when the configured NOT EXISTS condition applies |

For example, a MAIN installment of 200 with 80 already paid initially becomes:

| Account type | Payment amount | Paid amount | Closed |
|---|---:|---:|---|
| MAIN | 80 | 80 | Y |
| NPL_MAIN | 120 | 0 | N |

This assumes a valid MAIN-to-NPL_MAIN mapping. It illustrates the intermediate transformation, not the final regenerated schedule.

### Conditional regeneration

The temporary context's loan status is set to WOFF. WOFF enters the ordinary schedule-generation branch when existing contract maturity is on or after the logical date. For APEX, the generator receives proposed schedule parameters and applicable ALL/INT stop intervals from NEW_INFO.

[LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) generates applicable remaining installments. The controller removes temporary rows from the calculated regeneration boundary and inserts generated principal/interest amounts under the mapped WOFF account types. The original paid-row transformation is therefore not a guarantee that every intermediate row survives regeneration.

For an already-matured loan the specific WOFF regeneration branch does not run; the mapping path still applies when the ordinary feature is enabled. Reconcile paid history, dates and unpaid totals under both cases.

During DO_NEW, the controller snapshots LOAN_PAYMENT_PLAN, deletes its document rows and inserts applicable nondeleted SS_KRD2204_1_LOG records. The maximum plan date is staged as plan-end metadata. The preview is not permanent until this execution path is applied.

### Tranche plan transformation

The ordinary feature is absent when the tranche-information condition is Y. DO_NEW reconstructs account and tranche data from SSV_KRD2204_2_LOG and SSV_KRD2204_7_LOG, then dispatches DO_TRANCHE_OPERATION with process PAYMENT.

For WOFF, the tranche wrapper uses the supplied tranche collection; unlike certain stop/change/court operations it does not automatically add all positive-balance tranches. Processing requires a positive operation amount for each supplied tranche.

The service snapshots applicable LOAN_TRANCHE_INFO rows and, for plan-enabled tranches, LOAN_TRANCHE_PAYMENT_PLAN. Its private plan helper maps closed/paid and unpaid rows to WOFF account types and replaces the applicable tranche plan. WOFF is not in the explicit tranche schedule-generation branch.

A crucial distinction from normal repayment: although the private pivot calculates signed balance deltas, the wrapper **skips CREATE_TRANCHE_HISTORY for WOFF**. Consequently the normal repayment balance-decrement path is not invoked by this wrapper. This is consistent with a status/account reclassification, rather than extinguishing the tranche debt. The actual stored tranche balances and subsequent status-based account mapping must be reconciled independently.

### Plan control

PLAN_CONTROL is Y. BOOK_NEW calls [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) for applicable APEX/SS callers. This wrapper delegates to GET_PLAN_ERROR unless an applicable document exemption exists in LOAN_EOD_CONTROL_EXP. A normal return is not evidence of validation for an exempt loan.

## Accounting

WOFF uses a MULTI_ROW query and 26 voucher templates across 13 normal account groups. Each group has two templates, with no configured requirement expression or sequence ID.

### 1. Select the transfer amounts

The query joins SS_KRD2204_2_LOG to the operation header, contract and LOAN_ACC_TYPES_PR. It selects the WOFF transaction, payable account types, nonzero absolute PYMT_AMOUNT and nondeleted/non-NULL detail state.

The amounts are selected per detail row; unlike WOFF_PAYMENT, this query does not group and sum the rows. A negative staged amount passes its ABS nonzero filter and is not converted to positive in the projected amount. The standard allocator rejects negative requests, but the voucher predicate is not itself positive-value validation.

| Output | Purpose |
|---|---|
| GROUP_CODE | Source normal ACC_TYPE |
| P_LOAN_BRANCH_NO / P_LOAN_CUSTOMER_NO / P_LOAN_ACC_NO | Original account coordinates |
| P_WOFF_ACC_NO | Mapped written-off target subaccount |
| P_PYMT_AMOUNT | Staged transfer amount |
| P_PYMT_AMOUNT_LC | Transfer amount multiplied by contract rate |
| P_MAIN_RES / P_INT_RES | Reserve-account selectors |
| P_RES_SUB | Local reserve subaccount convention |
| P_COUNTER_ACC / P_COUNTER_SUB | Configured active-account counter-account and applicable currency subaccount |

The query calls GET_ACC_TYPE_BY_STATUS with source NORM and target WOFF and outer-joins CS_ACCOUNT by document and mapped type. It does not explicitly exclude closed target accounts. Missing targets can yield NULL coordinates; duplicate target accounts or multiple joined header/configuration rows can duplicate voucher inputs.

Note the difference in status mapping: the ordinary plan uses the actual existing status as source, whereas the voucher query hardcodes NORM. The eligibility lookup excludes WOFF but does not require NORM. Confirm the intended mapping for other permitted statuses.

### 2. Resolve reserve and counter-account roles

[GET_GL_ACC_FROM_MATRIX](../../../loan-api/api-reference.md#get-gl-acc-from-matrix) resolves the reserve account using product, customer class, period, currency and principal/overdue base dimensions derived from the loan context.

| Account-type group | Query output | Reserve selector | Base |
|---|---|---|---|
| MAIN, MAIN_TRS | P_MAIN_RES | MAIN_RES | MAIN |
| OVD_MAIN | P_MAIN_RES | MAIN_RES | OVD_MAIN |
| INT, INT_TRS | P_INT_RES | INT_RES | MAIN |
| OVD_INT | P_INT_RES | INT_RES | OVD_MAIN |
| PEN | P_INT_RES | PEN_RES | OVD_MAIN |

The matrix selectors use ADI_EHT_FON, ADI_FAIZ_EHT and CER_FAIZ_EHT respectively. Other account groups return NULL for the corresponding reserve output, so the actual account-type group and the template's reserve role must agree.

The counter-account is obtained through GLBL_HESAP.GET_ACCOUNT_PR. Its subaccount uses the local currency convention when CURRENCY_SOURCE = LOCAL, otherwise the contract currency convention. The reserve subaccount uses the local convention. Actual internal account numbers are not included.

### 3. Two accounting movements per account group

| Movement | Debit | Credit |
|---|---|---|
| Remove normal balance | Applicable reserve account | Original normal loan account |
| Recognize written-off balance | Mapped NPL loan account | Active-account counter-account |

The voucher has no customer funding debit. For an eligible transfer, the original loan-account exposure is credited and the NPL account is debited. Actual net balance changes depend on account classification and successful posting.

### 4. Configured groups

| Normal group | Reserve output | Expected written-off counterpart (subject to mapping) |
|---|---|---|
| MAIN | P_MAIN_RES | NPL_MAIN |
| MAIN_TRS | P_MAIN_RES | NPL_MAIN_TRS |
| OVD_MAIN | P_MAIN_RES | NPL_OVD_MAIN |
| LP_MAIN | P_MAIN_RES | NPL_LP_MAIN |
| INT | P_INT_RES | NPL_INT |
| INT_TRS | P_INT_RES | NPL_INT_TRS |
| OVD_INT | P_INT_RES | NPL_OVD_INT |
| OVD_CALC_INT | P_INT_RES | NPL_OVD_CALC_INT |
| TRS_CALC_INT | P_INT_RES | NPL_TRS_CALC_INT |
| PEN_MAIN | P_INT_RES | NPL_PEN_MAIN |
| PEN_INT | P_INT_RES | NPL_PEN_INT |
| FROZEN_INT | P_INT_RES | NPL_FROZEN_INT |
| FROZEN_PEN_INT | P_INT_RES | NPL_FROZEN_PEN_INT |

All groups have two templates. There is no explicit sequence, so the order of the two roles in this document is explanatory, not guaranteed execution order. Verify that other payable account types do not produce unsupported GROUP_CODE values.

### 5. Amount and currency mappings

For the 12 nonlegal groups, the reserve movement has nominal debit P_PYMT_AMOUNT_LC and nominal credit P_PYMT_AMOUNT. The NPL/counter movement uses nominal P_PYMT_AMOUNT on both sides. All four explicit local amounts across the pair use P_PYMT_AMOUNT_LC.

LP_MAIN is an exception: both templates use P_PYMT_AMOUNT for debit and credit nominal amounts and for both explicit local amounts, without multiplying by the contract rate in those mappings.

Example: a nonlegal principal amount of 100 foreign-currency units at an illustrative rate of 1.70 produces reserve debit nominal 170, normal principal credit nominal 100, NPL debit nominal 100 and counter credit nominal 100. All four local amount fields are 170. The LP_MAIN template pair instead uses the original amount in all fields. Actual account currencies and accounting conversions must match the configuration.

### 6. Example — write off principal and interest

Assume an eligible local-currency loan with 1,000 principal and 100 interest outstanding, sufficient applicable reserve balances and correctly mapped accounts.

| Debit | Credit | Amount (AZN) |
|---|---|---:|
| MAIN_RES | MAIN | 1,000 |
| NPL_MAIN | Active-account counter-account | 1,000 |
| INT_RES | INT | 100 |
| NPL_INT | Active-account counter-account | 100 |

After successful posting and the expected active-account classifications, the original principal and interest balances decrease by 1,100 in total, and the written-off balances increase by 1,100. There is no customer cash collection. The four entries do not represent 2,200 of collectible debt.

A later eligible repayment of 200 through WOFF_PAYMENT reduces written-off balances using the separate three-role settlement configuration. The example does not prescribe regulatory reserve levels or write-off eligibility.

### 7. Journal preparation, history and reversal

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) executes the configured query, maps each returned row to its group templates and delegates [DO_JOURNAL_ENTRY](../../../loan-api/api-reference.md#do-journal-entry). The supplied local amounts take precedence over derived conversion, subject to the journal service's local amount expression. The number of actual posted entries depends on returned rows and posting outcome, not simply the 26 templates.

[CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) records monetary movements from qualifying posted journals and the mapped/snapshot metadata. A metadata-only history fallback exists. Confirm posted normal and NPL account movements rather than relying solely on the history record.

For authorized reversal, DO_ERASE calls the tranche deletion service where applicable and the shared [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update). BOOK_ERASE handles conditional journal erasure. DELETE_CONTROL = Y enforces the later-operation history-sequence check; it is not deletion authorization. See [shared reversal](../technical-reference.md#reversal). UN_WOFF is a separate business operation.

## Dependencies

### Controller procedures

Package: GAIA.KRD2204_0_API

| Procedure | Purpose |
|---|---|
| VALIDATE_ROW | Loan eligibility, portfolio and risk-group validation |
| SET_MULTI_ITEM | Total amount, allocation, proposed stop and plan information |
| UPDATE_PAYMENT_PLAN | Ordinary plan mapping and conditional regeneration |
| JUSTDOIT | Validation, application, booking and history |
| DO_NEW | Stop/plan snapshots, category and status changes, tranche dispatch and account creation |
| BOOK_NEW | Conditional posting and consistency control |
| DO_ERASE / BOOK_ERASE | Applicable reversal and journal erasure |

### Shared procedures and functions

| Method | Purpose |
|---|---|
| [LOAN_API.GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount) | Initial total balance |
| [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Eligible transfer allocation |
| [LOAN_API.GET_ACC_TYPE_BY_STATUS](../../../loan-api/api-reference.md#get-acc-type-by-status) | Map normal and written-off account types |
| [LOAN_API.GET_GL_ACC_FROM_MATRIX](../../../loan-api/api-reference.md#get-gl-acc-from-matrix) | Reserve and GL mapping |
| [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) | Applicable ordinary plan regeneration |
| [LOAN_API.TABLE_LOG_OPERATION](../../../loan-api/api-reference.md#table-log-operation) | Snapshot stop, plan and category data |
| [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) | Conditional target account creation |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply mapped status and metadata changes |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Voucher-driven accounting |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Applicable consistency check |
| [LOAN_API.CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) | Operation history |
| [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) | Tranche allocation and plan mapping |

LOAN_CATEGORY_API is related to other category and court-decision workflows, but the reviewed WOFF branch directly manipulates LOAN_CATEGORY. No direct call to that package is established.

### Data objects

| Object | Role |
|---|---|
| KRD_TEKLIF_DETAY / KRD_TESIS | Contract status, risk group, payment order and account references |
| CS_ACCOUNT | Normal and written-off balances and account identities |
| LOAN_ACC_TYPES_PR / KRD_PYM_ORDER | Account eligibility, creation and priority |
| LOAN_ACC_TYPE_MAPPING | Status-dependent mapping |
| GL_URUN_HESAP_PR / GL_SEGMENT_DEFINE / SP_URUN_PR | Reserve matrix and dimensions |
| LOAN_STOP_RATIO_INFO / SS_KRD2204_6_LOG | Permanent and proposed stop intervals |
| SS_KRD2204_4_LOG | Proposed loan context |
| LOAN_CATEGORY | Category records |
| LOAN_PAYMENT_PLAN / LOAN_TEMPORARY_PAYMENT_PLAN / ODEME_PLAN_TMP | Ordinary plan and calculation workspaces |
| SS_KRD2204_0_LOG / SS_KRD2204_1_LOG / SS_KRD2204_2_LOG | Operation, plan and account details |
| SSV_KRD2204_7_LOG | Tranche detail |
| LOAN_TRANCHE_INFO / LOAN_TRANCHE_PAYMENT_PLAN | Tranche balances and plan |
| LOAN_OPERATION_DESC / LOAN_OPERATION_VOUCHER | Operation and voucher definitions |
| GL_JOURNAL_LINES / LOAN_OPERATION_HISTORY | Financial movements and operation history |

## Error Handling

| Situation | What to check |
|---|---|
| Loan not eligible | Open B/C contract, non-WOFF status and lookup cardinality |
| Risk group rejected | Approved risk group and effective G_22040_CONTROL |
| Initial total differs from allocation | TOTAL versus operation-specific eligible balances |
| Missing allocation configuration | Account-type operation filter, payment order and required routing |
| Missing written-off counterpart | NORM-to-WOFF mapping, target account existence and uniqueness |
| Reserve resolution fails | Account-type group, matrix dimensions and reserve selector |
| Unsupported voucher group | Actual payable allocation and the 13 configured group codes |
| Stop period or plan unexpected | Existing maturity, proposed intervals, mapping and regeneration boundary |
| Missing tranche or inconsistent balance | Persisted tranche scope, plan snapshots and status mapping |
| Existing plan inconsistency | DO_PLAN_CONTROL diagnostic and exemptions |
| Uncertain posting or reversal | Reconcile actual transaction, journal and affected records before retrying |

### Implementation details to verify

- Risk-group ALL bypasses the specific group comparison, not every operation check.
- The voucher hardcodes NORM as mapping source; ordinary plan transformation uses the existing contract status.
- Existing open category 677/subcategory 1 is not closed before inserting another such row. Confirm uniqueness constraints and intended category lifecycle.
- The proposed ALL stop is appended to existing stop intervals and ends at contractual maturity; confirm overlap and expired-loan handling.
- The WOFF query admits negative nonzero detail amounts and does not explicitly aggregate repeated rows or restrict mapped target accounts to open ones.
- WOFF skips the tranche history balance-delta call, and processing is limited to positive supplied tranche records; reconcile every eligible tranche.
- The ordinary plan can regenerate after initial mapping, unlike the explicit tranche WOFF mapping path. Verify preservation of paid history and total unpaid balances.
- The shared account creation stage follows validation-stage voucher preparation. Check target account readiness at validation.
- LP_MAIN uses a distinct local-amount mapping; foreign-currency and legal-account cases need independent reconciliation.

These are static implementation observations, not confirmed production defects. Recommended authorized tests include ordinary and tranche loans, allowed/disallowed risk groups, matured loans, partially paid installments, existing stop/category records, local and foreign currencies, legal/frozen accounts, missing mappings, subsequent WOFF_PAYMENT and reversal.

[2204 Technical Reference](../technical-reference.md) · [Troubleshooting](../error-handling.md) · [← 2204 — Operations](../README.md#operations)
