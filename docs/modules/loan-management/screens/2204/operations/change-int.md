# CHANGE_INT — Change interest rate

[← 2204 — Operations](../README.md#operations)

*Faizlərin bərpası (configured label); faiz dərəcəsinin dəyişdirilməsi*

## Description

CHANGE_INT changes loan interest and penalty-rate settings, including configured floating-rate intervals, and prepares or recalculates the applicable repayment plan. The supplied operation-description export labels it "Faizlərin bərpası"; the active feature profile and controller implement rate changes. Do not infer from the label that this operation removes an interest-stop period or reverses an interest waiver.

Both CAN_UPD_INT and CAN_UPD_PEN are enabled. Ordinary contracts use KRD2204_1 plan preparation and replacement; tranche-enabled contracts use LOAN_TRANCHE_API.DO_TRANCHE_OPERATION. The latter is a distinct execution path, not a copy of the ordinary plan algorithm.

A separate OAPI_LOAN.CHANGEINTERESTRATE entry point routes CHANGE_INT_RATE to 2219 or 2220 depending on restructType. Its behavior is not established as a call from 2204.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Rate Metadata and Intervals](#rate-metadata-and-intervals) · [Ordinary Plan](#ordinary-plan) · [Tranche Plan](#tranche-plan) · [Separate OAPI Path](#separate-oapi-path) · [Accounting](#accounting) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Contract state | KDATE IS NULL; KR_STATUS IN (B,C) |
| Loan type | KREDIT_KHAT NOT IN (LZ) |
| Written-off status | WOFF rejected by shared VALIDATE_ROW restriction |
| Tranche eligibility | No exclusion in the normal LOV |
| NEW_INFO | Y |
| CAN_UPD_INT / CAN_UPD_PEN | Both Y |
| CAN_UPD_SCHE / CAN_UPD_END_DATE | Not configured |
| CAN_UPD_STOP_INT / CAN_UPD_STOP_PEN | Not configured |
| Ordinary plan | KRD2204_1 when no tranche information |
| Tranche detail | KRD2204_7 when tranche information exists |
| PLAN_CONTROL | Y, conditional on caller |
| DELETE_CONTROL | Y |
| IS_EOD_OPER_YN | N |
| Voucher | No configured query or template |

The normal lookup does not require positive principal, an open LIM account or future maturity. NULL loan type fails the NOT IN predicate. Review-state lookup transformations may relax hash-delimited predicates for existing historical records; they do not establish eligibility for new execution.

The controller has no CHANGE_INT-specific validation of a minimum/maximum rate, positive rate, continuous floating-rate coverage, or absence of overlapping intervals in VALIDATE_ROW. Other field, detail and delegated validations may apply. Do not treat absence of a check at this call site as absence across the system.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 28 |
| TRN_CALLER | 2204 |
| OPER_TYPE | CHANGE_INT |
| OPER_TYPE_NAME | Faizlərin bərpası |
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
      "CAN_UPD_INT": "Y",
      "CAN_UPD_PEN": "Y",
      "KRD2204_7": "loan_report_api.get_loan_info(p_doc_no => :DOC_NO, p_field => 'WITH_TRANCHE_INFO') = 'Y'"
    }
  ]
}
~~~

The two rate features enable a shared rate-update block. The ordinary and tranche conditions are separate. CAN_UPD_INT_SCHE is not configured; it must not be inferred from CAN_UPD_INT.

## Operation Fields

| Field | Source / behavior |
|---|---|
| DOC_NO / DESCRIPTION | Common required context |
| INT_RATIO_NEW | Existing regular interest rate initially; editable when CAN_UPD_INT and FLOW_RATE_NEW is not Y |
| PEN_INT_RATIO_NEW | Existing penalty rate initially; editable when CAN_UPD_PEN and FLOW_RATE_NEW is not Y |
| FLOW_RATE_NEW | Existing mode initially; editable under CAN_UPD_INT only for non-tranche contracts |
| KRD2204_5 | Floating-rate details; disabled by field metadata when neither rate feature is active or FLOW_RATE_NEW is N |
| KRD2204_5.BEGIN_DATE / END_DATE | Proposed rate interval bounds |
| KRD2204_5.INT_RATIO / PEN_INT_RATIO | Proposed interval rates |
| CALC_INT_IN_GRACE_NEW | Initialized with NVL(existing,Y); read-only rule requires CAN_UPD_SCHE and relevant grace capability |
| OFFER_AMOUNT_NEW / INT_AMOUNT_NEW | Read-only regular MAIN/INT balances |
| END_DATE_NEW | Existing maturity; read-only without CAN_UPD_END_DATE |
| SCHEDULE_NO_NEW / payment dates and periods | Existing or derived schedule context; general schedule editing is not enabled |
| SAME_ANNUITY_NEW | Existing value; separate edit condition includes CAN_UPD_INT_SCHE, not enabled |
| KRD2204_1 / KRD2204_7 | Ordinary/tranche detail according to the configured feature expressions |

The field metadata makes scalar rates read-only when floating mode is enabled. The FLOW_RATE_NEW toggle is itself read-only on tranche-enabled contracts. This is not a guarantee that no preexisting floating-rate tranche contract can be processed.

The proposal is not a payment allocation: no TRN_AMOUNT, PYMT_ACC, OPEN_ALLOCATE or KRD2204_2 feature is explicitly enabled. Shared execution still reads persisted account/tranche detail when present; verify any nonzero payment values.

## Operation Process

~~~mermaid
flowchart TD
    A["Select eligible loan"] --> B["Initialize proposed rates and plan context"]
    B --> C{"Floating-rate mode?"}
    C -->|No| D["Propose scalar interest and penalty rates"]
    C -->|Yes| E["Review rate intervals and current-day scalar rates"]
    D --> F["Save proposed metadata and applicable plan details"]
    E --> F
    F --> G["JUSTDOIT: validate and dispatch"]
    G --> H["DO_NEW: stage rate metadata and replace flow intervals"]
    H --> I{"Tranche information?"}
    I -->|No| J["Snapshot and apply ordinary plan proposal"]
    I -->|Yes| K["Tranche service: select positive-balance tranches and process plans"]
    J --> L["Finalize mapped updates"]
    K --> L
    L --> M["BOOK_NEW: applicable plan control"]
    M --> N["History, applicable overdue correction and finalization"]
~~~

### Initialization and field events

SET_MULTI_ITEM initializes NEW_INFO from the contract and existing plan. Since CAN_UPD_SCHE is not enabled, the proposed principal and remaining interest amounts come from regular MAIN and INT account groups only, with HAS_PAYMENT_PLAN_YN = Y. Each included account contributes its absolute net balance including daily movements. Overdue, transit and penalty groups are not automatically included. This is not the broader balance selection used by some restructuring operations.

The existing contract start, term and maturity are retained in the proposed context. First payment dates are derived using GET_PYM_STARTDATE when old maturity is on/after the business date; otherwise they initially receive old maturity. The existing rate mode, scalar rates, interest convention and grace settings initialize the proposal. Existing floating and stop periods may be copied into NEW_INFO collections.

On KRD2204_5 row initialization, an absent begin date is set to MAX(existing nondeleted interval end) + 1, or BEGIN_DATE_NEW when no matching end exists. This assists contiguous entry but does not by itself validate complete coverage.

The same region logic attempts to select exactly one nondeleted NEW_INFO interval covering the logical date. It sets INT_RATIO_NEW and PEN_INT_RATIO_NEW from that interval. If the query raises any exception (including zero or multiple matching rows), the scalar rates fall back to the current G_KTD values. This is not a rejection of a gap or overlap.

When FLOW_RATE_NEW is set to N or NULL, the controller clears NEW_INFO floating-rate collection rows. Review the rate values and any resulting plan proposal before submission; the user interface event sequence is relevant.

### Validation and execution boundary

VALIDATE_ROW checks the configured loan lookup count, retrieves LOAN_PORTFOLIO_LITE and rejects WOFF because CHANGE_INT is not in the common written-off exception list. No dedicated rate-range check appears there.

The validation-only JUSTDOIT branch conditionally calls CREATE_JOURNAL_ENTRIES with CREATE, invokes the common collateral helper and requests FORMCLOSE before returning. It does not apply the rate changes. No dedicated collateral effect is established.

For insert/update execution CHANGE_INT follows DO_NEW before BOOK_NEW. NEW_INFO is read from SS_KRD2204_4_LOG by TX_FID; the query requires exactly one row and has no explicit document/state predicate. Header/detail integrity is essential.

## Rate Metadata and Intervals

DO_NEW clears additional-data state and initializes existing loan context. If LAST_CALC_ACCESS_DATE is not NULL it stages the logical date minus one.

The common CAN_UPD_INT,CAN_UPD_PEN feature test enables the following updates:

| Tag | Old source | Proposed value |
|---|---|---|
| CALC_INT_IN_GRACE | G_KTD.CALC_INT_IN_GRACE | LN.CALC_INT_IN_GRACE_NEW |
| FLOW_RATE | G_KTD.FLOW_RATE | LN.FLOW_RATE_NEW |
| INT_RATIO | G_KTD.FAIZ_ORAN | LN.INT_RATIO_NEW |
| PEN_RATIO | G_KTD.GEC_F_ORAN | LN.PEN_INT_RATIO_NEW |

The actual target columns are resolved through LOAN_HISTORY_MAPPING. Values are staged, not immediately applied by ADD_COLUMN_UPDATE. The proposed new interest rate is also assigned to L_SCHEDULE_PARAMETRS.INT_RATIO for the later tranche service. There is no equivalent assignment of the whole floating-rate interval collection to this record in the reviewed block.

Even though CALC_INT_IN_GRACE_NEW is read-only under the supplied field rules for CHANGE_INT, the controller stages it. A NULL or missing proposed value can therefore matter. There is no explicit old-value-preserving NVL for the four metadata calls.

### Floating-rate replacement

The controller calls TABLE_LOG_OPERATION with LOGGING for LOAN_FLOW_RATIO_INFO, deletes existing rows by loan document and inserts the NEW_INFO proposal:

~~~sql
insert into loan_flow_ratio_info
  (fk_id, doc_no, begin_date, end_date, int_ratio, pen_int_ratio)
select G_KTD.FID, l.doc_no, s.begin_date, s.end_date,
       nvl(s.int_ratio, 0), nvl(s.pen_int_ratio, 0)
  from ss_krd2204_5_log s
 where s.tx_fid = G_TXFID
   and nvl(s.state, 'I') != 'D'
   and s.info_type = 'NEW_INFO';
~~~

The replacement is unconditional once the shared rate feature block is entered, not separately gated by FLOW_RATE_NEW = Y. Turning floating mode off in the UI is intended to clear the NEW_INFO rows, but the execution insert itself does not explicitly test the mode. It reads rows by transaction and info type, not DOC_NO, and normalizes NULL rates to zero. A stale proposal, missing interval or duplicated interval can therefore affect the resulting data; verify upstream validation and transaction linkage.

The stop-rate table LOAN_STOP_RATIO_INFO is handled in separate CAN_UPD_STOP_INT/PEN blocks. Neither is enabled for CHANGE_INT. The operation does not explicitly delete existing interest-stop periods, forgive interest or post a backdated accrual correction merely because the label says restoration.

### Illustrative rate change

| Setting | Before | Proposed |
|---|---:|---:|
| Regular interest rate | 18% | 15% |
| Penalty rate | 24% | 20% |
| Floating mode | N | N |

Assume valid fixed-rate configuration, no stale interval details and successful application. Both scalar rates are staged, and the old floating-period snapshot is available for restoration. For a constant principal of 10,000 AZN, ACT/365, 30 days and no payments, stops or grace adjustments, simple regular interest at 18% is about 147.95 AZN and at 15% about 123.29 AZN, a difference of about 24.66 AZN before rounding policy. This is illustrative arithmetic, not a forecast of journal entries, a retrospective refund or a verified generator result.

## Ordinary Plan

KRD2204_1 is enabled for non-tranche contracts. UPDATE_PAYMENT_PLAN copies the current LOAN_PAYMENT_PLAN into the temporary workspace and invokes DO_SCHEDULE_ALLIGNMENT for applicable detail payments. Existing plan rows are not proof of actual financial movement.

The generation branch includes CHANGE_INT when existing maturity is on/after the business date. For APEX it consumes proposed schedule context and INT_RATIO_NEW, OFFER_AMOUNT_NEW, INT_AMOUNT_NEW, dates, grace and periods. The generation begin date is the local logical date. Existing stop periods are passed for ALL/INT; proposed floating-rate periods with end dates on/after the business date are supplied when FLOW_RATE_NEW = Y, with starts clipped to that date. Grace-related stop periods can also be added.

The alternate non-APEX branch initializes from existing plan/contract fields and reads current or staged rate/stop intervals according to its flags. It does not automatically read the proposed scalar APEX rate. Verify how a non-APEX 2204 caller prepares the plan.

[LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) performs generation with RETURN_TYPE = NO_ZERO. It uses configured calendar, schedule type and rate conventions. The non-payment merge deletes temporary rows from a calculated cutoff based on generated main date, business date and existing first-payment context. Retention is date-based, not an unconditional preservation of every paid row. Both generated MAIN and INT rows use ANAPARA_ODE_TAR as PLAN_DATE in this shared 2204 branch.

For APEX the temporary proposal is transferred to KRD2204_1; SS/OAPI can insert transaction detail rows; DIRECT has a separate direct replacement path. DO_NEW uses the saved SS_KRD2204_1_LOG rows rather than regenerating them on demand. It snapshots LOAN_PAYMENT_PLAN, deletes the old document plan, inserts nondeleted transaction detail, then stages LOAN_END_DATE_O from MAX(PLAN_DATE). The insert filters transaction ID/state, not document or VALID. No explicit nonempty-row guard is shown.

Contract/facility maturity and general schedule metadata are not amended by their dedicated blocks because CAN_UPD_END_DATE and CAN_UPD_SCHE are absent. Plan-header maturity can still change, or become NULL for an empty resulting plan. Expired contracts may have rates staged while regeneration is skipped.

## Tranche Plan

The controller reads nondeleted account and tranche rows from SSV_KRD2204_2_LOG and SSV_KRD2204_7_LOG and calls [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) with P_PROCESS = PAYMENT, the transaction/document identifiers and L_SCHEDULE_PARAMETRS. The controller does not use the ordinary plan replacement for a tranche-enabled contract.

The directly reviewed tranche body confirms the following:

1. For CHANGE_INT and STOP_INT the PAYMENT stage replaces the incoming tranche list with all document tranches whose sum of ten stored balance buckets is positive. Each selected record has TRN_AMOUNT = 0 and HAS_SCHEDULE_UPD_TYPE = N. The sum is not NVL-normalized; a NULL bucket can exclude a tranche.
2. CHANGE_INT is processed even with zero operation amount. The service snapshots LOAN_TRANCHE_INFO and, if WITH_PAYMENT_PLAN = Y, LOAN_TRANCHE_PAYMENT_PLAN, then calls its private UPDATE_PAYMENT_PLAN.
3. That helper calculates remaining amounts from tranche balances and projected payment detail, copies and aligns the tranche plan and regenerates only when old maturity is strictly greater than the business date and the schedule EDITABLE flag is N.
4. For CHANGE_INT it uses P_SCHEDULE_PARAMETRS.INT_RATIO as the proposed scalar rate. Existing plan and tranche context supplies other parameters. The maximum annuity comes from the current tranche plan. Update type 2 uses that as explicit annuity and reports an unsupported standard-schedule combination.
5. The generator call passes the scalar rate and existing stop-rate collection from LOAN_API.GET_STOP_RATIO_INFO, but does not pass the proposed floating-rate collection. In the ON_DUE_DAY branch, the shared helper can zero the scalar rate and adjust remaining amounts; see the tranche API reference for the surrounding logic.
6. It replaces the tranche plan using temporary rows and computes signed balance deltas from payment detail through its private pivot. CREATE_TRANCHE_HISTORY is called with P_NULL_CALC_ACCESS = Y. With no payment detail amounts the expected deltas are zero, but this is not a guarantee for arbitrary persisted detail.

The reviewed CHANGE_INT dispatch supplies a proposed rate for plan calculation; no explicit dedicated assignment of that rate to LOAN_TRANCHE_INFO.INT_RATIO is established in this dispatch. Verify any tranche-specific rate persistence and the rate source used by future accrual, especially if tranche and contract rates originally differ.

### Ordinary versus tranche generation

| Scenario | Ordinary 2204 path | Tranche path |
|---|---|---|
| Old maturity > business date | Regeneration branch eligible | Eligible if EDITABLE = N |
| Old maturity = business date | Eligible | Not eligible |
| Old maturity < business date | Skipped | Skipped |
| Editable special schedule | Shared restrictions may apply | Rate-change generation skipped |
| Proposed floating intervals | Passed in APEX when enabled | Not explicitly passed in reviewed generator call |
| Rate supplied | Proposed APEX rate | P_SCHEDULE_PARAMETRS.INT_RATIO |

The different conditions are confirmed code observations, not proof of incorrect business behavior.

## Separate OAPI Path

OAPI_LOAN.CHANGEINTERESTRATE initializes API context and delegates with P_TRN_TYPE = CHANGE_INT_RATE. The shared procedure validates input, reads the existing contract and plan, and branches on restructType.

| restructType | Active route |
|---|---|
| 3 | 2219; shared restructuring-family branch, P_ISLEM_TIP = 2 |
| 4 | 2219; distinct regular-balance calculation, P_ISLEM_TIP = 2 |
| 5 | 2220; LCLG branch, P_OPTION_KOD_LP = 5 |

These are active branch assignments, not interpretations of historical comments. Exact allowed input combinations depend on the API validation rules.

### 2219 path: types 3 and 4

For type 4 the procedure computes principal = -CK_AMOUNT and interest-related amount = -CKF_AMOUNT if IS_PAYMENT_DATE is N, otherwise zero. For type 3 it computes principal = -CK_AMOUNT - CT_AMOUNT and interest-related amount from the negative sum of CKF, CTA, CTH, CTVB, CKFD, CTHD and CTC, less requested reverseOvdCalcIntAmount and reversePenaltyAmount. These formulas rely on stored sign and non-NULL assumptions.

For example, with CK = -8,000, CT = -1,000, CKF = -300 and other fields and reversals zero, type 3 passes principal 9,000 and interest-related amount 300; type 4 passes principal 8,000 and interest-related amount 300 on a non-payment day or zero on a payment day. These are API parameter values, not posted amounts.

The API preserves the requested new interest rate but substitutes the existing plan/facility maturity. It derives the payment start date and selects schedule type 3 when the new rate is zero; old types 11/12 may become 1/3 when recalculated grace is zero. Both 2219 header and generator use the calculated type for CHANGE_INT_RATE.

The API inserts 2219 header and 0x detail (including reversal and restructure information), calls KRD_SKOR_GLBL.ODEME_PLAN_INS and stages generated principal/interest rows in 2219_1. A comment labels type 4 as a decision-related change with no accounting, but the deployed 2219 execution body is needed before asserting that actual posting is excluded.

### 2220 path: type 5

The LCLG branch sets the amount to ABS(CK_AMOUNT) + ABS(CT_AMOUNT), derives the payment-account identifier from the CKO account fields, sets KRD2220_0_API.G_RESTRUCTTYPE and registers the operation using APEX_KRD2220_0_API_P.INS_KRD2220_0. It passes the old rate and requested P_YENI_FAIZ_ORAN separately. P_YENI_BAG_TARIH is parsed from the supplied endDate in this branch.

If LCLGONETIMECOMAMOUNT is positive the code calls MUH1201_0_API.EXPENSE_BLOCK_RMT_CALL. This is a separate expense request, not the 2204 rate-change voucher. Actual journal effects and 2220 execution require verification.

The shared OAPI path invokes TRN_BROKER.RMT_STARTTX and returns contract/result information. Neither downstream controller's final execution, approval or reversal has been independently confirmed here.

## Accounting

The 2204 export has NULL VOUCHER_QUERY, NULL QUERY_RESULT_TYPE and no matching voucher templates. [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips the configured voucher branch for a NULL query. No direct debit/credit direction or amount is established.

DO_NEW finalizes metadata after the plan and tranche processing; BOOK_NEW conditionally requests POST if existing journal lines and accounting context permit. With PLAN_CONTROL = Y it calls [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) for APEX/SS. The control can be bypassed by configured exemptions. History and applicable overdue correction follow.

Resetting LAST_CALC_ACCESS_DATE to business date minus one when non-NULL is a recalculation marker, not evidence of retroactive accounting, fee forgiveness or immediate interest posting. Future accrual treatment must be verified against the relevant calculation services.

## Reversal

DELETE_CONTROL = Y requests deletion-sequence control. The ordinary DO_ERASE/BOOK_ERASE path uses [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update), which restores OLD mapped metadata and logged snapshots and requests deletion of qualifying linked operations. For tranche-enabled loans DO_ERASE also delegates to LOAN_TRANCHE_API.DO_DELETE_OPERATION, which restores tranche plan/info snapshots and handles relevant tranche history.

The expected restoration scope includes scalar rates, floating mode, grace-calculation setting, flow interval rows, applicable plan rows and calculation markers. Correct mapping, snapshots, transaction ordering and framework rollback are prerequisites. The 2219 and 2220 paths require separate reversal verification.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM / UPDATE_PAYMENT_PLAN | Proposed rates and ordinary plan |
| KRD2204_0_API.DO_NEW / BOOK_NEW / DO_ERASE | Apply, control, reverse |
| LOAN_OPERATION_DESC / LOAN_REPORT_API | Eligibility and feature gates |
| SS_KRD2204_4_LOG / SS_KRD2204_5_LOG | Proposed metadata and floating intervals |
| SS_KRD2204_1_LOG / SS_KRD2204_7_LOG / SSV_KRD2204_2_LOG | Plan, tranche and account details |
| LOAN_FLOW_RATIO_INFO / LOAN_STOP_RATIO_INFO | Rate and stop intervals |
| KRD_TEKLIF_DETAY / KRD_ODEME_PLAN | Existing rate and plan context |
| CS_ACCOUNT / LOAN_ACC_TYPES_PR | Plan-enabled account balances |
| LOAN_PAYMENT_PLAN / LOAN_TRANCHE_PAYMENT_PLAN | Applied schedules |
| LOAN_TRANCHE_INFO / LOAN_TRANCHE_OPERATION_HISTORY | Tranche context and changes |
| LOAN_HISTORY_MAPPING / LOAN_OPERATION_HISTORY | Mapped metadata and audit |
| [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) | Schedule generation |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply metadata |
| [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) | Tranche execution |
| OAPI_LOAN / APEX_KRD2219_0_API_P / APEX_KRD2220_0_API_P | Separate external paths |
| KRD_SKOR_GLBL / TRN_BROKER | Separate generation and orchestration |

## Error Handling

Common lookup, missing/duplicate NEW_INFO, generator date/convention errors, invalid mappings, tranche service errors and plan-control diagnostics can prevent completion. JUSTDOIT marks transaction error and delegates to the common error helper; atomic rollback is not established by this source alone. Autonomous schedule-parameter logging may persist after failure.

### Verification checklist

| Scenario | Evidence to obtain |
|---|---|
| Fixed rate change | Both scalar rates, history and new plan; no unintended penalty change |
| Floating interval covers logical date | Scalar rates match selected interval |
| Gap/overlap on logical date | Confirm fallback behavior and actual validation |
| Switch floating mode off | No stale NEW_INFO rows reinserted |
| Missing rate values | Confirm NULL-to-zero interval behavior and scalar metadata |
| Existing stop periods | Verify no unintended removal and accrual continues/stops as configured |
| Ordinary vs tranche maturity boundary | Compare same-day and expired contracts |
| Positive-balance tranche selection | Verify zero/NULL buckets and all selected tranches |
| Tranche-specific rate | Verify persisted rate and subsequent accrual, not just generated plan |
| Paid and overdue rows | Verify retained amounts, dates and no unintended movement |
| OAPI types 3/4/5 | Compare input, downstream accounting, rate and schedule results |
| Reversal | Restore both rates, intervals, markers and applicable plan snapshots |

These are static findings and QA scenarios, not confirmed production defects. Source basis: supplied 2204 controller, tranche body, APEX field metadata, operation/voucher configuration, OAPI_LOAN code and prior body-based shared API documentation. Physical history mappings, full detail validation, downstream 2219/2220 execution, accrued-interest results and rollback behavior remain unverified in a deployed environment. No runtime tests were performed.

Related: [UPD_SCHEDULE](upd-schedule.md), [CHANGE_PEN_INT](change-pen-int.md), [STOP_INT](stop-int.md), [STOP_PEN_INT](stop-pen-int.md).

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
