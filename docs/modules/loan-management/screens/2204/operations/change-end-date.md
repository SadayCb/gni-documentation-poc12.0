# CHANGE_END_DATE — Change contractual maturity

[← 2204 — Operations](../README.md#operations)

*Bitmə tarixinin dəyişdirilməsi*

## Description

CHANGE_END_DATE changes the proposed maturity of an existing ordinary loan and prepares and applies the relevant repayment-plan detail. Unlike [PROLONGATION](prolongation.md), this operation has an explicit CAN_UPD_END_DATE feature and an ordinary-plan feature conditional on the absence of tranche information.

The controller stages the requested maturity for contract, facility and plan metadata, then replaces the ordinary plan with the transaction's staged rows. It stages the plan-header maturity a second time using MAX(PLAN_DATE) from the applied rows. Based on the documented shared mapped-update implementation, the second registration of that tag replaces the first. Thus the requested contractual maturity and the last recorded plan date need not coincide.

The operation does not have a dedicated voucher query or template. Changing contractual dates and schedules is not equivalent to principal repayment, debt forgiveness, capitalization or a cash disbursement.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Schedule Preparation](#schedule-preparation) · [Maturity Metadata](#maturity-metadata) · [Date Examples](#date-examples) · [Accounting](#accounting) · [Related Operations](#related-operations) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Contract state | KDATE IS NULL and KR_STATUS IN (B,C) in normal lookup |
| Tranche information | WITH_TRANCHE_INFO_YN = N |
| Loan type | No explicit KREDIT_KHAT filter, including no explicit LZ exclusion |
| WOFF status | Rejected by the common controller restriction |
| Maturity change | CAN_UPD_END_DATE = Y |
| New information | NEW_INFO = Y |
| Ordinary plan | KRD2204_1 enabled when GET_LOAN_INFO(WITH_TRANCHE_INFO) = N |
| General schedule parameter update | CAN_UPD_SCHE not configured |
| Interest/penalty rate update | CAN_UPD_INT and CAN_UPD_PEN not configured |
| Regeneration condition | Existing contract maturity >= logical business date |
| Plan control | Y, conditional on caller |
| Deletion-sequence control | Y |
| EOD definition | N |
| Voucher | No configured query or template |

The lookup contains no explicit positive balance, open LIM account, minimum remaining term or future-maturity predicate. In particular, it can select a contract whose old maturity has already passed, provided the other lookup conditions hold.

The source does not establish an extension-only rule: shortening and unchanged-date scenarios require the same approved business validation as extensions. No dedicated controller check compares END_DATE_NEW against old BITME_TAR, checks a positive integer term, or enforces a contractual minimum or maximum term. Downstream generator and UI validations may still reject invalid dates.

The hash-delimited eligibility predicates are subject to the common lookup helper's review/state-dependent transformation; do not infer that historical view access proves current execution eligibility.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 50 |
| TRN_CALLER | 2204 |
| OPER_TYPE | CHANGE_END_DATE |
| OPER_TYPE_NAME | Bitmə tarixinin dəyişdirilməsi |
| DELETE_CONTROL | Y |
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| IS_EOD_OPER_YN | N |
| PLAN_CONTROL | Y |
| Voucher templates | 0 in supplied export |

Configured feature expressions:

~~~json
{
  "APEX_CONDITIONS": [
    {
      "NEW_INFO": "Y",
      "KRD2204_1": "loan_report_api.get_loan_info(p_doc_no => :DOC_NO, p_field => 'WITH_TRANCHE_INFO') = 'N'",
      "CAN_UPD_END_DATE": "Y"
    }
  ]
}
~~~

This is not the same feature profile as UPD_SCHEDULE. A plan can be regenerated and replaced without enabling the general schedule-metadata update block.

## Operation Fields

The supplied APEX export and controller establish the following proposed-value fields. The table describes data sources and usage, not a guarantee that every field is editable.

| Field | Initialization / purpose |
|---|---|
| DOC_NO | Eligible existing loan |
| BEGIN_DATE_NEW | GLBL.GETSYSDATE |
| TERMS_NEW | Existing contract VADE, in months |
| END_DATE_NEW | ADD_MONTHS of proposed begin date and term on applicable field event |
| OFFER_AMOUNT_NEW | Absolute current regular MAIN balances with plan flag |
| INT_AMOUNT_NEW | Absolute current regular INT balances with plan flag |
| SCHEDULE_NO_NEW | Existing plan type |
| INT_RATIO_NEW / PEN_INT_RATIO_NEW | Existing rates |
| INT_CALC_TYPE_NEW | Existing interest convention |
| ANNUITY_AMOUNT_NEW | Cleared during initialization |
| MAIN_PYMT_DATE_NEW / INT_PYMT_DATE_NEW | Derived first payment dates, or old maturity when expired |
| MAIN_GRACE_PERIOD_NEW / INT_GRACE_PERIOD_NEW | Derived from existing maturity and account type |
| PYMT_DAY_NEW | Used by generator; the explicit old-day assignment is in the alternate non-maturity-update branch |
| MAIN_PYMT_PERIOD_NEW / INT_PYMT_PERIOD_NEW | Proposed payment intervals consumed by generator |
| SAME_ANNUITY_NEW | Existing setting |
| FLOW_RATE_NEW / CALC_INT_IN_GRACE_NEW / CALC_INT_IN_STOP_NEW | Existing settings and common defaults |

The common header TRN_AMOUNT exists, but its feature is not explicitly enabled. No manual allocation or payment-account feature is enabled in the definition. OFFER_AMOUNT_NEW is a proposed schedule amount, not a new disbursement or an approved-credit-limit change.

NEW_INFO requires a row in SS_KRD2204_4_LOG during DO_NEW. The SELECT is by TX_FID alone and must return exactly one row; it does not itself select by DOC_NO or exclude deleted state. Verify header/detail linkage and save completeness.

## Operation Process

~~~mermaid
flowchart TD
    A["Select eligible ordinary loan"] --> B["Initialize proposed dates, balances and schedule context"]
    B --> C["Calculate END_DATE_NEW from logical date and term"]
    C --> D["Explicitly prepare / review replacement plan"]
    D --> E{"Old maturity >= business date?"}
    E -->|Yes| F["CREATE_SCHEDULE; merge generated and existing rows"]
    E -->|No| G["Copy and align only; regeneration branch skipped"]
    F --> H["Persist header, NEW_INFO and plan detail"]
    G --> H
    H --> I["JUSTDOIT validation and authorized dispatch"]
    I --> J["DO_NEW: stage requested maturity"]
    J --> K["Snapshot and replace LOAN_PAYMENT_PLAN"]
    K --> L["Restage plan maturity from MAX PLAN_DATE"]
    L --> M["Finalize mapped metadata"]
    M --> N["BOOK_NEW: applicable plan control"]
    N --> O["History and finalization"]
~~~

### 1. Initialize proposed amounts and dates

SET_MULTI_ITEM initializes allocation mode 1 and common header context. With NEW_INFO enabled and CAN_UPD_SCHE not enabled, it selects current regular MAIN and INT account-group balances from CS_ACCOUNT joined to LOAN_ACC_TYPES_PR with HAS_PAYMENT_PLAN_YN = Y.

For each included account the magnitude is calculated from debit plus daily debit minus credit and daily credit. The sum is defaulted to zero. OVD_MAIN, MAIN_TRS, OVD_INT, PEN and other groups are not automatically included in these two initial amount fields. No explicit closed-account filter or currency conversion is shown in this calculation.

The proposed begin date is the logical business date, not the original contract date. The proposed term initially comes from G_KTD.VADE. The shared field event for P3_TERMS_NEW, triggered by DOC_NO or TERMS_NEW with CAN_UPD_END_DATE enabled, sets:

~~~sql
S#('END_DATE_NEW',
   add_months(to_date(V$('BEGIN_DATE_NEW'), 'dd/mm/yyyy'),
              V$('TERMS_NEW')));
~~~

The term therefore acts as a number of months from the proposed begin date, not necessarily the number of months added to the old maturity.

The source does not stage a change to contract start date or VADE in the dedicated maturity block. BEGIN_DATE_NEW and TERMS_NEW must not be presented as independently persisted contractual fields solely because they are displayed.

First principal and interest dates use GET_PYM_STARTDATE with existing plan periodicity and old maturity if the old maturity is on/after the business date. For an already matured loan both are initially assigned the old maturity. Shared field events can enforce MIN_DAYS_TO_FIRST_PAYMENT relative to BEGIN_DATE_NEW and fill a missing counterpart date. The exact field-event sequence and final values must be checked in the form.

### 2. Prepare and submit the operation

The common controller contains a recalculation dispatch for TRN_AMOUNT, SCHEDULE_UPD_TYPE, RECREATE_SCHEDULE and the account detail creation button, with a non-NULL item value. The term field event itself calculates END_DATE_NEW; do not assume that this alone refreshes all schedule rows.

Use the [User Guide](../user-guide.md) to review common save and approval actions. Confirm the proposed dates and resulting plan before submission. The applicable header, NEW_INFO and plan detail must be persisted before controller execution.

VALIDATE_ROW counts loan lookup results and requires a matching LOAN_PORTFOLIO_LITE record. The common WOFF status restriction applies. For P_REQUEST = VALIDATE, JUSTDOIT conditionally requests CREATE through the voucher service when BOBACCOUNTING context is not E, calls the common collateral helper, requests FORMCLOSE and returns.

The validation-only path does not apply the new maturity. No CHANGE_END_DATE-specific collateral release is established.

## Schedule Preparation

### 1. Copy and align existing rows

UPDATE_PAYMENT_PLAN initializes global loan context and checks the KRD2204_1 feature. It checks the existing schedule's EDITABLE flag against update type 1/2 and invokes the message helper for the unsupported combination.

It clears LOAN_TEMPORARY_PAYMENT_PLAN, reads initial MAIN and INT amounts from APEX_KRD2204_2_VIEW joined to plan-enabled account types, and copies all existing LOAN_PAYMENT_PLAN rows for the loan into the temporary plan.

For each plan-enabled account detail it calls DO_SCHEDULE_ALLIGNMENT. Positive payment amounts are allocated against unpaid rows by plan date, updating the paid amount, paid date and closed flag; future rows remain open even if fully allocated. Zero payment amounts do not enter the positive-payment branch. Negative amounts invoke the message helper. This is a temporary-plan adjustment, not financial posting.

CHANGE_END_DATE has no dedicated payment-allocation feature. Verify that any detail amounts provided to the shared alignment helper are appropriate for a maturity-only operation.

### 2. Regeneration condition and caller differences

The generation block includes CHANGE_END_DATE only when G_KTD.BITME_TAR >= L_DATE. The comparison uses the existing maturity and logical date, not the new proposed maturity. Equality is included.

For APEX, the generator receives proposed SCHEDULE_NO_NEW, payment start dates, payment day, END_DATE_NEW, OFFER_AMOUNT_NEW, INT_AMOUNT_NEW, existing or proposed rate and convention, annuity, grace patterns, periods, product, and same-annuity settings. The calculation begin date in this branch is the local L_BEGIN_DATE initialized to the logical business date, rather than an independent read of BEGIN_DATE_NEW.

When FLOW_RATE_NEW = Y the flow-rate collection supplies applicable NEW_INFO periods ending on/after the logical date, with starts clipped to that date. Stop-rate periods are read from NEW_INFO rows for ALL or INT. When CALC_INT_IN_GRACE = N, the shared code may append grace-related stop intervals.

For non-APEX callers, the alternate branch initializes the generation inputs from existing plan/contract metadata, including G_KOP.BITME_TAR. It uses current or staged flow/stop configuration according to its parameters, and derives payment dates and grace periods from the old plan. Thus passing CHANGE_END_DATE to UPDATE_PAYMENT_PLAN outside APEX does not by itself prove that the requested new maturity was used to generate the plan.

### 3. Generate and merge the replacement plan

The controller clears ODEME_PLAN_TMP and calls [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) with RETURN_TYPE = NO_ZERO. This is plan generation, not payment posting. The shared API validates the presence of first-payment dates, date relationships, interest convention and maturity. It uses product/schedule-type configuration, calendar rules, rate periods and annuity or standard algorithms. Product 50001 has a documented working-maturity normalization to the first day of the month.

The non-payment regeneration path removes temporary rows with PLAN_DATE on/after the least of:

- the earlier of the minimum generated ANAPARA_ODE_TAR and the logical date;
- GET_PYM_STARTDATE evaluated using the existing main payment context and old maturity.

Rows before that cutoff are retained. This is a date-based deletion, not a blanket guarantee that every already-paid row is retained. An empty result or NULL date can affect the cutoff expression; Oracle LEAST with a NULL argument returns NULL.

The controller inserts generated MAIN and INT rows into the temporary plan, maps account types to loan status, initializes PAID_AMOUNT = 0 and IS_CLOSED = N and carries generated remaining principal and grace indicators.

Both inserted branches use ANAPARA_ODE_TAR as PLAN_DATE, including the INT branch, rather than FAIZ_ODE_TAR. If generated principal and interest dates differ, verify the intended alignment and final row dates. This is a direct observation of the controller, not a confirmed production defect.

### 4. Transfer and persist staged rows

| Caller | UPDATE_PAYMENT_PLAN output |
|---|---|
| APEX | Load KRD2204_1 collection from temporary rows for DOC_NO |
| SS / OAPI | Insert rows into SS_KRD2204_1_LOG with transaction and header identifiers |
| DIRECT | Separate direct plan-replacement path with tranche guard |

The DIRECT branch is not proof that full maturity metadata is updated by calling the schedule preparation procedure alone.

Review the staged rows, paid/unpaid totals and generated last date. The 2204 execution will use SS_KRD2204_1_LOG; it does not automatically regenerate a missing proposal inside DO_NEW.

## Maturity Metadata

### 1. Stage the requested maturity

For I/U execution, JUSTDOIT calls DO_NEW before BOOK_NEW because CHANGE_END_DATE is outside the CLOSE / DEL_FROM_NPL family.

DO_NEW clears additional-data state, loads the header and NEW_INFO detail, initializes current contract context and stages LAST_CALC_ACCESS_DATE as logical date minus one when the existing value is non-NULL.

The CAN_UPD_END_DATE block stages three DATE mappings:

| Tag | Old source | First new value |
|---|---|---|
| LOAN_END_DATE | G_KTD.BITME_TAR | LN.END_DATE_NEW |
| LOAN_END_DATE_T | G_KTS.VADE_TAR | LN.END_DATE_NEW |
| LOAN_END_DATE_O | G_KOP.BITME_TAR | LN.END_DATE_NEW |

The intended target contexts are KRD_TEKLIF_DETAY, KRD_TESIS and KRD_ODEME_PLAN respectively. The physical mappings must match deployed LOAN_HISTORY_MAPPING; ADD_COLUMN_UPDATE is tag-based, not direct target-column DML.

CAN_UPD_SCHE is not enabled, so the separate mapped updates for plan type, payment day, payment start dates, periods, grace and same-annuity metadata do not run solely because a new schedule is generated. Rate and stop/flow metadata update blocks also require their own feature flags.

### 2. Snapshot and replace the ordinary plan

With KRD2204_1 active, DO_NEW invokes TABLE_LOG_OPERATION for LOAN_PAYMENT_PLAN with LOGGING, deletes all current rows for the document and inserts the transaction's nondeleted SS_KRD2204_1_LOG rows.

The insert filters TX_FID and NVL(STATE,'X') != 'D'; it does not add DOC_NO, FK_ID or VALID predicates in that statement. Transaction/detail integrity is therefore important. No explicit count guard between delete and insert is shown.

It then calculates MAX(PLAN_DATE) for the document and stages LOAN_END_DATE_O again using that value.

### 3. Last registration wins

The existing body-based [ADD_COLUMN_UPDATE](../../../loan-api/api-reference.md#add-column-update-1) reference establishes that the associative-array index is based on mapping FID and tranche rank. A second registration for the same non-tranche mapping replaces the prior record, including old/new values.

The [DATE overload](../../../loan-api/api-reference.md#add-column-update-2) serializes dates as dd.mm.yyyy, discarding time-of-day. [FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) applies the staged changes using configured mappings and serializes OLD/NEW history metadata.

Accordingly, for the ordinary-plan path the final staged new value of LOAN_END_DATE_O is the maximum persisted plan date, not necessarily END_DATE_NEW. If there are no resulting rows, MAX returns NULL, which can be staged as the new plan maturity. Actual updates and history depend on mapping integrity and successful transaction completion.

### 4. Book and control

BOOK_NEW conditionally requests POST when journal lines exist and the accounting context permits. With PLAN_CONTROL = Y, APEX and SS callers invoke [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) after DO_NEW.

The shared plan-control wrapper checks exemptions and otherwise delegates to GET_PLAN_ERROR. It is not a universal guarantee that contract/facility maturity equals the final plan date, and an exempt document may bypass the check. The controller then creates history, performs applicable APEX/SS overdue correction and requests final transaction state.

## Date Examples

All examples are static illustrations with assumed successful validation, correct mapping and no concurrent changes.

### Example A — Remaining term is measured from the logical date

| Input | Date or value |
|---|---|
| Logical business date | 11.12.2026 |
| Existing maturity | 11.06.2027 |
| TERMS_NEW | 12 months |
| Proposed maturity | 11.12.2027 |
| Difference from old maturity | 6 months |

Twelve months in TERMS_NEW does not extend the old maturity by twelve months; the calculation is ADD_MONTHS(11.12.2026,12). A shorter proposed term may even produce a maturity earlier than the existing one.

### Example B — Contract and schedule maturity differ

| Metadata | Before | Requested | Final staged value |
|---|---|---|---|
| LOAN_END_DATE | 11.06.2027 | 11.12.2027 | 11.12.2027 |
| LOAN_END_DATE_T | 11.06.2027 | 11.12.2027 | 11.12.2027 |
| LOAN_END_DATE_O | 11.06.2027 | 11.12.2027 | 10.12.2027 |

Assume the applied plan has MAX(PLAN_DATE) = 10.12.2027. The last registration of LOAN_END_DATE_O replaces the earlier request. The example does not assert that the generator produces that specific date.

### Example C — Already matured contract

Assume the old maturity is 10.12.2026, business date is 11.12.2026 and requested new maturity is 11.06.2027. The normal loan lookup can still admit this loan, but UPDATE_PAYMENT_PLAN skips its CHANGE_END_DATE regeneration block. Existing rows can still be copied and aligned. If those rows are subsequently persisted and applied, contract/facility dates can be changed while plan maturity reflects the last copied row. Whether plan control or another validation prevents this must be tested.

## Accounting

VOUCHER_QUERY and QUERY_RESULT_TYPE are NULL and no matching template is present. The configured voucher-processing branch of [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) is skipped for a NULL query.

There is no dedicated debit/credit direction, monetary amount or currency conversion for CHANGE_END_DATE. A changed plan may alter future expected interest or overdue treatment, but that is not proof of a current journal entry. Common account creation, overdue correction or other services may have separate effects; verify linked transactions independently.

## Related Operations

| Mechanism | CHANGE_END_DATE | PROLONGATION (2204) | UPD_SCHEDULE |
|---|---|---|---|
| CAN_UPD_END_DATE | Y | Not configured | Not configured |
| CAN_UPD_SCHE | Not configured | Not configured | Y |
| Ordinary plan | Conditional on no tranche info | Not configured | Configured |
| Proposed maturity | Logical begin plus term | Not established | Existing maturity initially retained |
| Plan-header maturity | Maximum applied plan date | Not established | Maximum applied plan date |
| Dedicated voucher | None | None | None |

See [PROLONGATION](prolongation.md) for the separate 2219 OAPI workflow and [UPD_SCHEDULE](upd-schedule.md) for changes to general schedule parameters.

## Reversal

DELETE_CONTROL = Y requests deletion-sequence control. On ordinary 2204 deletion, JUSTDOIT executes DO_ERASE then BOOK_ERASE in its second pass. DO_ERASE calls [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update), which restores logged table snapshots and OLD metadata and requests deletion of qualifying linked operations according to the existing body-based reference.

For this operation, successful restoration should recover the pre-change contract/facility/plan maturity and original LOAN_PAYMENT_PLAN rows, not just the previous final date. Correct history mappings, snapshot availability, transaction order and downstream journal handling are prerequisites. No dedicated rollback or commit in JUSTDOIT establishes atomicity independently of the framework.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM / UPDATE_PAYMENT_PLAN | Proposed inputs and plan preparation |
| KRD2204_0_API.DO_SCHEDULE_ALLIGNMENT | Temporary-plan alignment |
| KRD2204_0_API.DO_NEW / BOOK_NEW / DO_ERASE | Apply, check and reverse |
| LOAN_OPERATION_DESC / LOAN_REPORT_API | Eligibility and feature configuration |
| KRD_TEKLIF_DETAY / KRD_TESIS / KRD_ODEME_PLAN | Contract, facility and plan context |
| CS_ACCOUNT / LOAN_ACC_TYPES_PR | Current plan-related balances |
| SS_KRD2204_4_LOG | Proposed loan metadata |
| SS_KRD2204_1_LOG | Persisted plan proposal |
| LOAN_TEMPORARY_PAYMENT_PLAN / ODEME_PLAN_TMP | Preparation workspace |
| LOAN_PAYMENT_PLAN | Applied ordinary schedule |
| LOAN_HISTORY_MAPPING / LOAN_OPERATION_HISTORY | Mapping and audit metadata |
| [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) | Schedule orchestration |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Plan validation |
| [LOAN_API.REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) | Restoration |

## Error Handling

Common lookup, missing/duplicate NEW_INFO row, invalid generator parameters, mapping errors, tranche dispatch, plan-control failures and transaction-framework errors can prevent completion. JUSTDOIT marks transaction error and invokes the common error helper. Its source alone does not prove rollback of prior DML. The schedule API's documented autonomous parameter logging may survive caller rollback.

### Verification checklist

| Scenario | Evidence to obtain |
|---|---|
| Future / same-day / expired old maturity | Confirm regeneration guard and applied rows |
| Shorter or zero proposed term | Confirm UI, generator and business approval validation |
| End-of-month date | Confirm Oracle ADD_MONTHS calendar behavior and working-day plan rules |
| Requested date vs last installment | Compare all three date mappings and history |
| Separate principal/interest dates | Confirm use of ANAPARA_ODE_TAR in both inserted groups |
| Empty or stale plan detail | Verify replacement guard and MAX(PLAN_DATE) result |
| Missing/duplicate NEW_INFO or multiple documents | Verify transaction/detail integrity |
| APEX vs SS/OAPI/DIRECT | Compare proposed dates consumed by each path |
| Paid, partly paid and overdue installments | Verify retained rows and amounts after date-based merge |
| Schedule parameter consistency | Compare generated values with unchanged header fields |
| Reversal | Compare complete before/after metadata and schedule snapshots |

These are static findings and QA scenarios, not confirmed production defects. Source basis: supplied controller body, APEX export, operation and voucher configuration, and previous body-based LOAN_API reference. Physical history mappings, runtime field-event sequence, generated payment dates and transaction-framework behavior have not been independently verified in a deployed environment. No runtime testing was performed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
