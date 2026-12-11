# UPD_SCHEDULE — Change repayment schedule

[← 2204 — Operations](../README.md#operations)

*Ödəniş cədvəllərinin dəyişdirilməsi*

## Description

UPD_SCHEDULE changes the repayment-plan structure of an existing ordinary loan. It enables proposed schedule type, payment dates, payment day, periodicity and grace parameters, then applies the mapped schedule metadata and staged ordinary-plan rows.

Unlike [CHANGE_END_DATE](change-end-date.md), it does not enable the contractual maturity-update feature. The original maturity is the initial proposed end date. The plan-header maturity is nevertheless restaged from the maximum applied plan date. Consequently the last plan date may differ from unchanged contract maturity.

A separate OAPI_LOAN.UPDATE_LOANSCHEDULE path routes the same operation name to 2209 and uses a different calculation input and schedule generator. This is not a demonstrated call from the 2204 controller.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Schedule Preparation](#schedule-preparation) · [Metadata and Plan Application](#metadata-and-plan-application) · [Separate OAPI Path](#separate-oapi-path) · [Calculation Example](#calculation-example) · [Accounting](#accounting) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Contract state | KDATE IS NULL; KR_STATUS IN (B,C) |
| Loan type | KREDIT_KHAT NOT IN (LZ) |
| Tranche information | WITH_TRANCHE_INFO_YN = N |
| Written-off loan | WOFF rejected by common controller restriction |
| NEW_INFO | Y |
| CAN_UPD_SCHE | Y |
| CAN_UPD_END_DATE | Not configured |
| Ordinary plan | KRD2204_1 conditional on no tranche information |
| Rate and stop configuration | Dedicated update features not enabled |
| Schedule generation | Existing maturity >= logical business date |
| Plan control | Y, for applicable callers |
| Deletion-sequence control | Y |
| EOD operation definition | N |
| Voucher | No configured query or template |

The normal loan lookup repeats KDATE IS NULL, which has no additional filtering effect. It has no explicit positive balance, open LIM account or future-maturity condition. A NULL loan type does not satisfy the NOT IN predicate in Oracle SQL. The common review-state lookup transformation can remove hash-delimited eligibility predicates for historical viewing; it is not proof of execution eligibility.

The operation is not a repayment, interest-rate amendment or contract maturity extension. Do not assume that modifying a future repayment schedule settles overdue balances, changes approved principal or automatically grants a new contractual term.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 21 |
| TRN_CALLER | 2204 |
| OPER_TYPE | UPD_SCHEDULE |
| OPER_TYPE_NAME | Ödəniş cədvəllərinin dəyişdirilməsi |
| DELETE_CONTROL | Y |
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| IS_EOD_OPER_YN | N |
| PLAN_CONTROL | Y |
| Voucher templates | 0 in supplied export |

~~~json
{
  "APEX_CONDITIONS": [
    {
      "NEW_INFO": "Y",
      "KRD2204_1": "loan_report_api.get_loan_info(p_doc_no => :DOC_NO, p_field => 'WITH_TRANCHE_INFO') = 'N'",
      "CAN_UPD_SCHE": "Y"
    }
  ]
}
~~~

NEW_INFO provides the proposed-value context. CAN_UPD_SCHE enables the general schedule-metadata update block. KRD2204_1 governs ordinary-plan preparation and replacement. These features have different responsibilities.

## Operation Fields

| Field | Behavior in supplied metadata and controller |
|---|---|
| DOC_NO / DESCRIPTION | Common required operation context |
| SCHEDULE_NO_NEW | Required with NEW_INFO; editable when CAN_UPD_SCHE is active |
| MAIN_PYMT_DATE_NEW / INT_PYMT_DATE_NEW | Proposed first payment dates; required with NEW_INFO, editable through CAN_UPD_SCHE |
| PYMT_DAY_NEW | Conditional requirement based on incorrect-day count; read-only when new count is zero or CAN_UPD_SCHE inactive |
| MAIN_PYMT_PERIOD_NEW / INT_PYMT_PERIOD_NEW | Required and editable according to schedule-type PERIOD capability and CAN_UPD_SCHE |
| MAIN_GRACE_PERIOD_NEW / INT_GRACE_PERIOD_NEW | Required/editable according to schedule-type GRACE capability and CAN_UPD_SCHE |
| SAME_ANNUITY_NEW | Initialized from existing contract; field read-only condition also requires CAN_UPD_INT_SCHE, not enabled here |
| BEGIN_DATE_NEW / TERMS_NEW | Existing contract start date and term |
| END_DATE_NEW | Existing maturity; required with NEW_INFO and read-only without CAN_UPD_END_DATE |
| OFFER_AMOUNT_NEW / INT_AMOUNT_NEW | Read-only calculated regular MAIN/INT balance context |
| INT_RATIO_NEW / PEN_INT_RATIO_NEW | Existing rates; update features not enabled |
| INT_CALC_TYPE_NEW | Existing convention; read-only |
| FLOW_RATE_NEW | Existing value; rate amendment feature not enabled |
| ANNUITY_AMOUNT_NEW | Cleared on document initialization; used by generator if supplied |

The field-metadata export explicitly distinguishes REQUIRED_CND from READONLY_CND. In particular, SAME_ANNUITY_NEW is not freely editable merely because CAN_UPD_SCHE is Y. Its separate condition uses CAN_UPD_INT_SCHE and checks the flow-rate flag and annuity schedule type. The controller still stages the value from NEW_INFO when applying CAN_UPD_SCHE.

No TRN_AMOUNT, PYMT_ACC, OPEN_ALLOCATE or KRD2204_2 feature is explicitly enabled in the operation definition. Header and detail structures may still be used by shared logic, but the operation is not a manual payment-allocation form.

## Operation Process

~~~mermaid
flowchart TD
    A["Select eligible ordinary loan"] --> B["SET_MULTI_ITEM: initialize existing terms and regular balances"]
    B --> C["Choose schedule type and permitted payment parameters"]
    C --> D["Prepare and review proposed plan"]
    D --> E{"Existing maturity >= business date?"}
    E -->|Yes| F["CREATE_SCHEDULE and date-based merge"]
    E -->|No| G["Copy / align old rows; generation skipped"]
    F --> H["Save NEW_INFO and plan details"]
    G --> H
    H --> I["JUSTDOIT: validation and authorized execution"]
    I --> J["DO_NEW: stage schedule metadata"]
    J --> K["Snapshot and replace LOAN_PAYMENT_PLAN"]
    K --> L["Stage plan maturity from MAX PLAN_DATE"]
    L --> M["Finalize mapped updates"]
    M --> N["BOOK_NEW: applicable plan control"]
    N --> O["History and finalization"]
~~~

### 1. Initialize existing terms and balance context

SET_MULTI_ITEM initializes allocation mode 1 and proposed information. The balance-selection branch that includes MAIN_TRS, OVD_MAIN, INT_TRS, OVD_INT and PEN explicitly excludes UPD_SCHEDULE even when CAN_UPD_SCHE is active.

The alternate branch sums the absolute net current balance for regular MAIN and regular INT separately, joining CS_ACCOUNT and LOAN_ACC_TYPES_PR and requiring HAS_PAYMENT_PLAN_YN = Y. Daily debit and credit movements are included. The result is defaulted to zero, with no explicit closed-account or currency-conversion predicate.

These values initialize OFFER_AMOUNT_NEW and INT_AMOUNT_NEW. Overdue principal and penalty balances are not automatically capitalized or included in these two values.

Because CAN_UPD_END_DATE is absent, BEGIN_DATE_NEW is the original SOZLESME_TAR, TERMS_NEW is the existing VADE, END_DATE_NEW is G_KTD.BITME_TAR and PYMT_DAY_NEW is the existing plan payment day. The term event's ADD_MONTHS maturity calculation does not run for this operation.

First-payment dates are derived with GET_PYM_STARTDATE and old plan parameters when old maturity is on or after the logical date; otherwise both initially receive old maturity. Shared field events enforce MIN_DAYS_TO_FIRST_PAYMENT relative to BEGIN_DATE_NEW and fill an absent counterpart date. This does not establish a separate minimum interval from the current business date.

### 2. Select schedule type

When P3_SCHEDULE_NO_NEW is processed, the controller selects LOAN_SCHEDULE_TYPES by schedule number. It populates MAIN_PYMT_PERIOD_NEW, INT_PYMT_PERIOD_NEW, MAIN_GRACE_PERIOD_NEW and INT_GRACE_PERIOD_NEW using the selected configuration. A NULL schedule number clears those four fields. Lookup errors invoke the message helper with Qrafik tapilmadi!.

Review the defaults after changing the type; they may replace values already proposed in the form. Field editability remains conditional on the selected type's PERIOD and GRACE capabilities.

Changing the type alone is not proof that the saved schedule rows have been regenerated. The shared calculation dispatch responds to non-NULL events for TRN_AMOUNT, SCHEDULE_UPD_TYPE, RECREATE_SCHEDULE or the account detail creation button. Use the [User Guide](../user-guide.md) for common review and submission steps.

### 3. Validate and submit

VALIDATE_ROW counts configured loan-lookup results, requires a matching LOAN_PORTFOLIO_LITE record and enforces the common WOFF restriction. The payment-specific schedule-update-type whitelist applies to PAYMENT and LP_PAYMENT, not UPD_SCHEDULE.

JUSTDOIT with P_REQUEST = VALIDATE conditionally requests journal CREATE unless BOBACCOUNTING context equals E, invokes the common collateral helper and requests FORMCLOSE before returning. The NULL voucher query prevents operation-configured journal generation. The proposed terms are not applied in this validation-only branch.

## Schedule Preparation

### 1. Existing plan copy and alignment

UPDATE_PAYMENT_PLAN checks KRD2204_1. It invokes the message helper if P_SCHEDULE_UPD_TYPE is 1/2 and the existing schedule is marked EDITABLE. This is a shared restriction based on the old schedule and update-type argument, not the proposed schedule type.

It clears LOAN_TEMPORARY_PAYMENT_PLAN, calculates initial regular MAIN and INT balances less applicable detail payments from APEX_KRD2204_2_VIEW, and copies all existing LOAN_PAYMENT_PLAN rows for the document.

DO_SCHEDULE_ALLIGNMENT is called for every plan-enabled account detail. Positive amounts increase paid amounts in date order and update paid dates and closure flags; future rows are kept open even when fully allocated. Zero amounts do not enter the allocation branch, and negative amounts invoke the message helper. This changes temporary schedule data, not ledger balances.

For the APEX UPD_SCHEDULE generation branch the initial amount variables are subsequently replaced with OFFER_AMOUNT_NEW and INT_AMOUNT_NEW. Do not confuse this with the allocation amount used for an ordinary repayment.

### 2. Generation inputs

Regeneration occurs only when existing G_KTD.BITME_TAR >= L_DATE. The loan lookup itself does not exclude expired loans. If the old maturity has passed, existing rows may be copied/aligned without entering CREATE_SCHEDULE.

For APEX, the procedure uses proposed fields for schedule type, principal/interest dates, payment day, end date, principal and interest balances, rate, interest convention, annuity, grace patterns, periods, product and same-annuity setting. The actual generator begin date is local L_BEGIN_DATE initialized to the logical business date, not BEGIN_DATE_NEW displayed as the original contract date.

Existing flow-rate and stop-rate information can be copied to NEW_INFO collections and supplied to the generator. Applicable flow-rate starts are clipped to the logical date; stop periods include account groups ALL and INT. Grace-related stop intervals may be appended if CALC_INT_IN_GRACE = N. Passing these inputs to the generator is not equivalent to persisting rate or stop configuration.

For other callers, the alternate branch uses existing G_KOP/G_KTD schedule parameters, derives payment dates and grace from the old schedule, and reads flow/stop configuration from existing or staged sources according to the supplied flags. It does not consume the same proposed APEX fields. Verify caller-specific preparation rather than assuming identical output.

### 3. Generate and merge rows

[LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) is invoked after ODEME_PLAN_TMP is cleared, with RETURN_TYPE = NO_ZERO. The existing body-based reference documents date, convention and product/schedule validations and delegates standard or annuity calculation to its respective engine. The generator has its own calendar behavior; product 50001 normalizes the working maturity to the first day of the month.

The non-payment regeneration branch deletes temporary rows whose PLAN_DATE is at or after the least of the minimum generated principal date, logical date and derived existing main-payment start date. The earlier rows are retained. This is not a blanket preservation of all paid rows: a paid row at or after the cutoff may be removed. A NULL argument can make the LEAST cutoff NULL.

Generated MAIN and INT rows are inserted with PAID_AMOUNT = 0, IS_CLOSED = N, generated remaining principal and respective grace indicators. Both branches use ANAPARA_ODE_TAR for PLAN_DATE; INT does not use FAIZ_ODE_TAR here. Check differing principal/interest periodicity and dates.

### 4. Output

| Caller | Plan output |
|---|---|
| APEX | KRD2204_1 collection |
| SS/OAPI | SS_KRD2204_1_LOG rows linked by TX_FID and FK_ID |
| DIRECT | Direct LOAN_PAYMENT_PLAN replacement, with tranche guard |

The DIRECT path performs its own delete/insert and is not equivalent to full JUSTDOIT metadata, snapshot and history processing. The procedure clears document-specific temporary rows on normal completion and in its exception handler.

Review the staged plan, totals and dates before execution. DO_NEW reads persisted plan detail, not a newly calculated plan on demand.

## Metadata and Plan Application

For insert/update execution JUSTDOIT calls DO_NEW before BOOK_NEW. DO_NEW clears shared metadata state, loads NEW_INFO from SS_KRD2204_4_LOG by TX_FID and initializes loan context. That SELECT requires exactly one row, with no explicit document or nondeleted-state predicate in the statement.

It stages LAST_CALC_ACCESS_DATE as the business date minus one when the existing date is non-NULL. CAN_UPD_SCHE enables these ten mapped updates:

| Tag | Old source | New source in LN |
|---|---|---|
| SCHEDULE_NO | G_KOP.ODEME_PLAN_TIP_LP | SCHEDULE_NO_NEW |
| SCHEDULE_NO_T | G_KTD.ODEME_PLAN | SCHEDULE_NO_NEW |
| PYMT_DAY | G_KOP.PYMT_DAY | PYMT_DAY_NEW |
| MAIN_PYMT_DATE | G_KOP.MAIN_PYMT_DATE | MAIN_PYMT_DATE_NEW |
| INT_PYMT_DATE | G_KOP.INT_PYMT_DATE | INT_PYMT_DATE_NEW |
| MAIN_PYMT_PERIOD | G_KOP.KREDI_ODEME_ARALIK | MAIN_PYMT_PERIOD_NEW |
| INT_PYMT_PERIOD | G_KOP.KREDI_FAIZ_ARALIK | INT_PYMT_PERIOD_NEW |
| MAIN_GRACE_PERIOD | G_KOP.MAIN_GRACE_PERIOD | MAIN_GRACE_PERIOD_NEW |
| INT_GRACE_PERIOD | G_KOP.INT_GRACE_PERIOD | INT_GRACE_PERIOD_NEW |
| SAME_ANNUITY | G_KTD.SAME_ANNUITY | SAME_ANNUITY_NEW |

The actual physical target is resolved through LOAN_HISTORY_MAPPING. No separate NVL preservation of old values is applied by this controller to the proposed new values; the shared metadata service may apply NULL when old and new differ. Verify disabled/read-only field persistence and missing detail values.

CAN_UPD_END_DATE is inactive, so LOAN_END_DATE and LOAN_END_DATE_T are not explicitly staged. CAN_UPD_INT/PEN and CAN_UPD_STOP_INT/PEN are also absent, so their metadata and table replacement blocks do not run merely because the generator receives rate information.

When KRD2204_1 is active, DO_NEW snapshots LOAN_PAYMENT_PLAN using TABLE_LOG_OPERATION with LOGGING, deletes existing rows for DOC_NO, and inserts the transaction's nondeleted SS_KRD2204_1_LOG rows. The insert filters TX_FID and state, not DOC_NO, FK_ID or VALID. No explicit nonempty-row guard is shown between the delete and insert.

It then stages:

~~~sql
select max(pp.plan_date)
  into l_shce_end_date
  from loan_payment_plan pp
 where pp.doc_no = l.DOC_NO;

loan_api.add_column_update('LOAN_END_DATE_O',
                           G_KOP.Bitme_Tar,
                           l_shce_end_date);
~~~

This changes the plan-header maturity even though the requested contractual maturity was not changed. MAX returns NULL for an empty plan. [FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) applies the mapped changes and serializes OLD/NEW information.

BOOK_NEW conditionally requests POST and, for APEX/SS callers, invokes [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control). That wrapper checks exemptions and otherwise delegates to GET_PLAN_ERROR; it is not a guarantee that all plan rows are correct or that every loan is checked.

JUSTDOIT creates history, invokes applicable overdue correction for APEX/SS I/U requests and requests final transaction state. No explicit commit or rollback in JUSTDOIT establishes atomicity on its own.

## Separate OAPI Path

OAPI_LOAN.UPDATE_LOANSCHEDULE calls INIT and delegates to LOAN_OPERATION with P_TRN_TYPE = UPD_SCHEDULE. The shared API allocates a transaction FID, validates input and retrieves the contract and existing plan. The branch calls APEX_KRD2209_0_API_P.INS_KRD2209_0, not the 2204 controller.

| Parameter | Source |
|---|---|
| P_ODEME_SART_LP | scheduleType |
| P_TEKLIF_TUTAR | ABS(CK_AMOUNT) + ABS(CT_AMOUNT) |
| P_VADE_KBAS_TAR / P_VADE_FBAS_TAR | Converted paymentStartDate |
| P_KREDI_ODEME_ARALIK | princPayPeriod |
| P_KREDI_FAIZ_ARALIK | intPayPeriod |
| P_OZEL_TAKSIT_SAYI | gracePeriod |
| P_FAIZ_ORAN | Existing CK_INT_RATIO |
| P_BITME_TAR | NVL(existing plan BITME_TAR, facility VADE_TAR) |
| P_ANNUNITET_MEBLEG | Existing annuity when scheduleUpdateType = 2; otherwise local default zero |
| P_CEDVEL_YENILENMESI | scheduleUpdateType |
| P_VADE_KBAS_TAR_OLD | Existing Vade_Kbas_Tar |
| P_VADE_FBAS_TAR_OLD | Existing Vade_Kbas_Tar, not Vade_Fbas_Tar |
| P_STATE | I |

The old interest-start parameter receives the old principal-start value. If the existing dates differ, this is a concrete asymmetry requiring downstream verification.

After reading the new header FID from APEX_KRD2209_0_COLL_P.G_NEW_FID, the API invokes KRD_SKOR_GLBL.ODEME_PLAN_INS with P_FORM_REQUEST = S, the requested schedule type and periods, current interest rate, the same principal amount and P_FAIZ_QAL = ABS(CKF_AMOUNT).

The result is read from ODEME_PLAN_TMP for the contract and registered through APEX_KRD2209_1_API_P.INS_KRD2209_1. The principal and interest dates are supplied separately from their respective generated columns. CEMI_ODENISH is principal plus interest, and CEMI_ODENISH_ORG and ANAPARA_ORG are zero.

The common path then requests TRN_BROKER.RMT_STARTTX, retrieves the contract and returns result information. The deployed 2209 controller, validation matrix, final posting, schedule application and reversal were not verified in this review.

## Calculation Example

Assume same-currency balances and valid unique account-type configuration: regular principal 8,000 AZN, overdue principal 1,000 AZN, regular interest 300 AZN, overdue interest 150 AZN. Assume CK = -8,000, CT = -1,000 and CKF = -300 in the API view.

| Input amount | 2204 APEX | OAPI / 2209 |
|---|---:|---:|
| Principal for generator | 8,000 | 9,000 |
| Remaining interest for generator | 300 | 300 |
| Overdue interest explicitly included in these inputs | 0 | 0 |
| Principal difference | | 1,000 |

This is arithmetic for the observed parameter selection, not a production result. It does not establish whether the remaining overdue principal is represented in retained old plan rows or subsequently processed by another service.

A second example: contractual maturity 11.12.2027, new schedule last date 10.12.2027. The contract and facility dates are not explicitly amended by UPD_SCHEDULE; the plan-header tag receives 10.12.2027 from MAX(PLAN_DATE). This assumes successful execution and correct mappings, not a specific prediction of generated dates.

## Accounting

The supplied 2204 operation has NULL VOUCHER_QUERY, NULL QUERY_RESULT_TYPE and no matching voucher templates. [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips its voucher-processing branch for a NULL query. No dedicated debit/credit accounts or accounting amount are established.

Plan amounts describe scheduled obligations, not actual payments. Common overdue correction, account creation or external execution may have separate effects; do not assume absence of all financial changes.

| Mechanism | UPD_SCHEDULE (2204) | CHANGE_END_DATE | PROLONGATION (2204) |
|---|---|---|---|
| CAN_UPD_SCHE | Y | Not configured | Not configured |
| CAN_UPD_END_DATE | Not configured | Y | Not configured |
| Ordinary plan | Conditional | Conditional | Not configured |
| Contract maturity update | Not configured | Staged | Not established |
| Plan-header maturity | MAX applied date | MAX applied date | Not established |
| Dedicated voucher | None | None | None |

## Reversal

DELETE_CONTROL = Y requests deletion-sequence control. The ordinary JUSTDOIT deletion branch calls DO_ERASE then BOOK_ERASE. [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) restores logged table snapshots, stages prior metadata from OLD history and requests deletion of qualifying caller-linked transactions.

Successful reversal should restore original LOAN_PAYMENT_PLAN rows, schedule type, dates, periods, grace and plan maturity, subject to retained snapshots and valid current mappings. The shared method is not an independent guarantee of transaction atomicity. The separate 2209 workflow requires its own verified reversal.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM / UPDATE_PAYMENT_PLAN | Proposed inputs and generation orchestration |
| KRD2204_0_API.DO_SCHEDULE_ALLIGNMENT | Temporary-plan alignment |
| KRD2204_0_API.DO_NEW / BOOK_NEW / DO_ERASE | Apply, control, reverse |
| LOAN_OPERATION_DESC / LOAN_REPORT_API | Features and eligibility |
| LOAN_SCHEDULE_TYPES | Type, period and grace configuration |
| CS_ACCOUNT / LOAN_ACC_TYPES_PR | Plan-related balances |
| KRD_TEKLIF_DETAY / KRD_TESIS / KRD_ODEME_PLAN | Existing loan and schedule context |
| SS_KRD2204_4_LOG / SS_KRD2204_1_LOG | Proposed metadata and plan |
| LOAN_TEMPORARY_PAYMENT_PLAN / ODEME_PLAN_TMP | Temporary plan data |
| LOAN_PAYMENT_PLAN / LOAN_HISTORY_MAPPING / LOAN_OPERATION_HISTORY | Applied schedule and history |
| [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) | Shared generator |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Consistency check |
| OAPI_LOAN.UPDATE_LOANSCHEDULE | Separate external API |
| APEX_KRD2209_0_API_P / APEX_KRD2209_1_API_P | API header and detail registration |
| KRD_SKOR_GLBL.ODEME_PLAN_INS | Separate 2209 schedule generator |
| TRN_BROKER | Transaction orchestration |

## Error Handling

Common lookup failures, missing or duplicate NEW_INFO, invalid schedule parameters, mapping errors, unsupported tranche paths and plan-control failures may prevent completion. JUSTDOIT marks transaction error and delegates to the common error helper. The shared schedule API's autonomous parameter log may survive a caller rollback.

### Verification checklist

| Scenario | Expected verification |
|---|---|
| Schedule type change | Defaults and permitted period/grace values match selected type |
| Same-annuity field | Read-only rule and persisted value agree |
| Overdue principal | Compare generator inputs and retained overdue rows across 2204 and OAPI |
| Paid and partly paid rows | Compare original and merged rows around regeneration cutoff |
| Old maturity passed | Verify whether new metadata can coexist with unchanged plan rows |
| Empty or stale plan detail | Verify replacement guard and resulting MAX date |
| Separate payment dates | Verify 2204 INT date mapping and 2209 old-start parameter |
| APEX vs SS/OAPI/DIRECT | Compare actual consumed inputs and transaction/history effects |
| Changed plan last date | Compare unchanged contract maturity and mapped plan-header maturity |
| Reversal | Restore prior schedule and metadata, including snapshot and linked transactions |

These observations are static findings and QA scenarios, not confirmed production defects. Source basis: supplied 2204 controller, APEX field metadata, operation/voucher exports, separate OAPI_LOAN body and existing body-based LOAN_API documentation. Physical mappings, 2209 implementation, runtime results and transaction rollback behavior have not been independently verified. No runtime tests were performed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
