# STOP_INT — Stop interest calculation

[← 2204 — Operations](../README.md#operations)

*Faizlərin dayandırılması*

## Description

STOP_INT changes interest and penalty calculation suspension intervals and the applicable ordinary repayment plan. It does not itself waive accrued interest, settle debt, or set the contractual interest rate to zero.

The configuration enables both CAN_UPD_STOP_INT and CAN_UPD_STOP_PEN. The first feature takes precedence in DO_NEW and replaces all document stop rows, not just regular-interest rows. Plan generation receives date intervals for INT and ALL account groups and can include the current virtual-interest balance in the proposed remaining interest.

The ordinary 2204 lookup excludes tranche-enabled loans. The controller's active tranche dispatch does not accept STOP_INT, although LOAN_TRANCHE_API implements a separate STOP_INT processing branch. Do not equate the existence of that service with an executable 2204 route.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Stop Interval Replacement](#stop-interval-replacement) · [Schedule Generation](#schedule-generation) · [Interest Accrual](#interest-accrual) · [Tranche Boundary](#tranche-boundary) · [Accounting](#accounting) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Contract state | KDATE IS NULL; KR_STATUS IN (B,C) |
| Loan type | KREDIT_KHAT NOT IN (LZ) |
| Tranche information | WITH_TRANCHE_INFO_YN = N |
| Written-off status | STOP_INT is explicitly exempt from the common WOFF rejection |
| NEW_INFO | Y |
| KRD2204_1 | Conditional on no tranche information |
| KRD2204_2 | Y |
| CAN_UPD_STOP_INT / CAN_UPD_STOP_PEN | Both Y |
| CAN_UPD_INT / CAN_UPD_PEN | Not configured |
| CAN_UPD_SCHE / CAN_UPD_END_DATE | Not configured |
| Regeneration guard | Existing maturity >= logical business date |
| PLAN_CONTROL | Y, conditional on caller |
| DELETE_CONTROL | Y |
| IS_EOD_OPER_YN | N |
| Voucher | No configured query or template |

The normal lookup does not exclude WOFF, and the common validation explicitly exempts this operation. This does not establish that every written-off contract can be processed: it must satisfy the other selection conditions and applicable framework checks. In particular, plan generation and accrual behavior for a written-off loan must be verified rather than assumed identical to NORM.

The lookup has no explicit minimum balance, positive interest rate or future maturity predicate. NULL loan type fails the NOT IN predicate. The normal selection predicates may be transformed for review of an existing transaction; historical visibility is not execution eligibility.

No dedicated begin/end order, overlap, positive-duration or historical-date restriction is visible in VALIDATE_ROW. Required field metadata and delegated validation may impose further constraints.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 26 |
| TRN_CALLER | 2204 |
| OPER_TYPE | STOP_INT |
| OPER_TYPE_NAME | Faizlərin dayandırılması |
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
      "KRD2204_2": "Y",
      "CAN_UPD_STOP_INT": "Y",
      "CAN_UPD_STOP_PEN": "Y"
    }
  ]
}
~~~

Both stop features are enabled, but neither scalar-rate update feature is enabled. The operation is not equivalent to setting FAIZ_ORAN or GEC_F_ORAN to zero.

## Operation Fields

| Field | Behavior under the supplied metadata |
|---|---|
| DOC_NO / DESCRIPTION | Common required operation context |
| KRD2204_6 | Stop-interval region enabled by combined stop features |
| BEGIN_DATE / END_DATE | Required interval dates; editable with CAN_UPD_STOP_INT |
| ACC_GROUP_TYPE | Required; group LOV STOP_ACC_GROUP_TYPES |
| CALC_INT_IN_STOP (detail) | Required Y/N selection; editable |
| CALC_INT_IN_STOP_NEW (header) | Required and editable when CAN_UPD_STOP_INT active |
| INT_RATIO_NEW / PEN_INT_RATIO_NEW | Existing scalar rates, read-only |
| FLOW_RATE_NEW | Existing rate mode, read-only |
| END_DATE_NEW | Existing maturity, read-only |
| KRD2204_1 | Ordinary plan proposal |
| KRD2204_2 | Account detail enabled; display also depends on ALLOCATE_TYPE |
| TRN_AMOUNT / PYMT_ACC / OPEN_ALLOCATE | No dedicated feature enabled |

The field metadata uses separate required/read-only/disabled predicates. The group LOV is referenced by name; the actual deployed LOV values were not independently retrieved. The controller and shared API explicitly use ALL, INT and PEN group codes.

The header CALC_INT_IN_STOP_NEW and the interval-level CALC_INT_IN_STOP are different inputs. The header value affects the APEX schedule preview; the detail value is persisted into LOAN_STOP_RATIO_INFO. No dedicated mapped update of the contract header flag occurs in the STOP_INT block.

## Operation Process

~~~mermaid
flowchart TD
    A["Select eligible ordinary loan"] --> B["Initialize existing rates, amounts and stop rows"]
    B --> C["Edit proposed stop intervals and calculation flags"]
    C --> D["Prepare account detail and ordinary plan"]
    D --> E{"Old maturity >= business date?"}
    E -->|Yes| F["Generate plan using proposed INT/ALL dates and remaining interest"]
    E -->|No| G["Copy / align existing rows; generation skipped"]
    F --> H["Save NEW_INFO and plan proposal"]
    G --> H
    H --> I["JUSTDOIT validation and execution"]
    I --> J["DO_NEW: snapshot and replace all stop rows"]
    J --> K["Snapshot and replace ordinary plan"]
    K --> L["Finalize metadata; plan-end date and calculation marker"]
    L --> M["BOOK_NEW: applicable plan control"]
    M --> N["History and finalization"]
~~~

### 1. Initialize proposal

SET_MULTI_ITEM initializes existing schedule and scalar-rate context. Because CAN_UPD_SCHE is absent, regular MAIN and INT accounts with HAS_PAYMENT_PLAN_YN = Y supply the initial OFFER_AMOUNT_NEW and INT_AMOUNT_NEW. Their absolute net balances include daily movements. Overdue and virtual interest are not included in these two initial group sums.

The proposed begin date, term and end date are initialized from the existing contract. The first-payment dates are derived with GET_PYM_STARTDATE when the old maturity is on or after the business date, otherwise both initially receive old maturity.

The header CALC_INT_IN_STOP_NEW defaults to NVL(G_KTD.CALC_INT_IN_STOP,'N'). Existing stop rows are copied to the KRD2204_6 collection with INFO_TYPE = NEW_INFO; existing floating-rate periods are also copied when applicable. The separate WOFF default stop-row insertion is not a STOP_INT default.

The region-specific penalty-only default/validation of ACC_GROUP_TYPE = PEN applies only when CAN_UPD_STOP_PEN is active and CAN_UPD_STOP_INT is not. STOP_INT enables both and does not enter that penalty-only rule.

A change to P3_CALC_INT_IN_STOP_NEW clears TRANCHE_NO and refreshes KRD2204_2_SUM and KRD2204_2. That event is not itself a journal operation. The proposal's account details and plan must be reviewed before execution.

### 2. Validation and execution boundary

VALIDATE_ROW counts the configured lookup rows and fetches matching LOAN_PORTFOLIO_LITE context. STOP_INT is exempt from the common WOFF restriction. There is no operation-specific positive amount or interval validation in that routine.

The validation-only JUSTDOIT branch conditionally calls the common voucher CREATE service, invokes the collateral helper and requests FORMCLOSE. The NULL voucher query prevents configured journal creation; no specific collateral effect is established.

For I/U execution, JUSTDOIT calls DO_NEW before BOOK_NEW. NEW_INFO is loaded from SS_KRD2204_4_LOG by TX_FID, requiring exactly one row without a separate document/state predicate. The controller stages LAST_CALC_ACCESS_DATE as the business date minus one when its existing value is non-NULL.

## Stop Interval Replacement

### 1. Feature precedence

The controller first tests CAN_UPD_STOP_INT and only in an ELSIF tests CAN_UPD_STOP_PEN. Both are Y for STOP_INT, so the first branch executes and the second does not. The first branch snapshots LOAN_STOP_RATIO_INFO using TABLE_LOG_OPERATION with LOGGING.

~~~sql
delete loan_stop_ratio_info lf
 where lf.doc_no = l.doc_no;

insert into loan_stop_ratio_info
  (doc_no, begin_date, end_date, acc_group_type, calc_int_in_stop)
select l.doc_no, s.begin_date, s.end_date,
       s.acc_group_type, s.calc_int_in_stop
  from ss_krd2204_6_log s
 where s.tx_fid = G_TXFID
   and nvl(s.state, 'I') != 'D'
   and s.info_type = 'NEW_INFO';
~~~

The replacement is document-wide. It does not filter the inserted groups to INT, or require that an interval be current or future. It copies the detail flag without NVL normalization. It filters by transaction and information type, not source DOC_NO; verify detail integrity.

All existing penalty, regular-interest and ALL intervals need to be preserved in the proposal if they are intended to remain. Omitting a row removes it from the replacement. An empty proposal can remove all configured stop intervals, subject to other validations. This is not the same as a verified business procedure for resuming interest.

### 2. Illustrative group behavior

| Group | Existing interval | Proposed behavior |
|---|---|---|
| INT | 01–15 January | Preserve or modify regular-interest stop |
| PEN | 01–31 January | Preserve or modify penalty stop |
| ALL | 01–10 February | Preserve or modify combined stop |

The table is illustrative, not deployed loan data. Unlike the penalty-only ELSIF branch used when CAN_UPD_STOP_INT is absent, STOP_INT replaces the complete set. See [STOP_PEN_INT](stop-pen-int.md) for the separate penalty-only feature profile.

### 3. Metadata separation

The scalar-rate block is not active: neither CAN_UPD_INT nor CAN_UPD_PEN is configured. Therefore the rate operation does not explicitly stage INT_RATIO, PEN_RATIO, FLOW_RATE or CALC_INT_IN_GRACE and does not replace LOAN_FLOW_RATIO_INFO.

No explicit ADD_COLUMN_UPDATE for CALC_INT_IN_STOP is present in the reviewed STOP_INT controller block. Persisted detail flags are authoritative inputs for the later accrual service; the contract-level flag has a separate lifecycle in that service. Do not present the header proposal as a directly persisted contract field merely because it is editable.

## Schedule Generation

### 1. Ordinary plan and account projection

UPDATE_PAYMENT_PLAN checks KRD2204_1, clears temporary plan rows, reads regular MAIN/INT balances less applicable projected payments, copies existing LOAN_PAYMENT_PLAN rows and calls DO_SCHEDULE_ALLIGNMENT for plan-enabled details. KRD2204_2 is enabled, but no dedicated payment-amount or allocation feature establishes a financial payment for STOP_INT.

For APEX, the generation inputs are subsequently taken from the proposed NEW_INFO fields, including the existing/proposed scalar rate, dates, periodicity, offer and interest amounts. Generation is gated by old contract maturity >= logical business date, not the end of a proposed stop interval.

### 2. Virtual interest adjustment

The APEX generation branch contains a specific STOP_INT rule:

~~~sql
if p_oper_type = 'STOP_INT'
   and V$('CALC_INT_IN_STOP_NEW') = 'N' then
  l_cschep.remain_int_amount := l_cschep.remain_int_amount
                               + get_acc_balance('INT_VIRT');
end if;
~~~

GET_ACC_BALANCE sums NVL(BALANCE,0) for the exact ACC_TYPE in APEX_KRD2204_2_VIEW and defaults to zero. This is a projected account-detail balance, not a direct independent CS_ACCOUNT lookup. APEX reads KRD2204_2 collection rows; SS/OAPI/DIRECT use the transaction detail source with nondeleted-state filtering. The APEX collection selection does not explicitly filter state in the viewed query.

| Input (AZN) | Flag N | Flag Y |
|---|---:|---:|
| INT_AMOUNT_NEW | 300 | 300 |
| Projected INT_VIRT balance | 120 | 120 |
| Remaining interest passed to generator | 420 | 300 |

Assume the APEX generation branch is reached and the projected balance is 120. This illustrates the parameter calculation only. It neither transfers 120 AZN nor forgives any amount.

### 3. Stop intervals passed to generator

For APEX, the controller selects KRD2204_6 NEW_INFO rows with ACC_GROUP_TYPE IN (ALL,INT) and builds LOAN_STOP_RATE_TYPE records from BEGIN_DATE and END_DATE only. PEN-only periods do not enter this collection. The SELECT does not explicitly filter STATE; verify the collection view and deleted-row visibility. An empty collection is converted to NULL.

The detail CALC_INT_IN_STOP flag is not a member of the constructed date records. Therefore Y and N rows with the same group and dates produce the same stop-interval input to this generator, even though their later accrual treatment can differ.

For non-APEX callers, existing schedule context is used. When P_STOP_RATIO_FROM_SS = Y, the controller reads nondeleted NEW_INFO transaction rows for ALL/INT; otherwise it reads [GET_STOP_RATIO_INFO](../../../loan-api/api-reference.md#get-stop-ratio-info). That accessor defaults to INT and also includes ALL intervals, filters by a reference-date/maturity cutoff and clips the start. It returns dates only. It does not merge intervals or check reversed clipped bounds. APEX and non-APEX paths are therefore not identical.

When CALC_INT_IN_GRACE = N, the shared preparation can append grace-related stop intervals. The proposed floating-rate context may also be passed to the generator, without changing stored floating-rate metadata.

### 4. Calculation-engine boundary risk

[CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) passes the stop dates to the standard/annuity calculation engines. According to the existing body-based API documentation, their local GET_FACTOR builds boundaries from stop intervals containing an accrual endpoint, then excludes segments wholly contained in a stop interval. A stop interval strictly inside the accrual window can fail to contribute boundaries; an endpoint-containing interval can introduce a boundary outside that window.

Example: for an accrual window 1–31 January and an internal stop 10–20 January, verify that the engine actually excludes the intended days. Do not promise that it does so based solely on the configured stop row. Exact day-count and inclusivity rules must be tested in the applicable engine and in daily accrual separately.

The autonomous CREATE_SCHEDULE_PARAMETRS request log may survive rollback, but the documented flow/stop collection serialization is commented out. Do not assume a logged request can reproduce the complete stop-rate input.

### 5. Apply ordinary plan

The shared non-payment merge retains temporary plan rows before a calculated cutoff and replaces rows at or after it with generated MAIN/INT rows. This is date-based, not a guarantee that every paid row is preserved. Both generated branches use ANAPARA_ODE_TAR as PLAN_DATE.

APEX returns the proposal to KRD2204_1; SS/OAPI can save detail rows, while DIRECT has its own direct replacement path. DO_NEW snapshots LOAN_PAYMENT_PLAN, deletes existing document rows and inserts nondeleted SS_KRD2204_1_LOG rows by TX_FID. No explicit nonempty-row guard is shown between delete and insert.

It stages LOAN_END_DATE_O using MAX(PLAN_DATE) from the applied plan. Contract and facility maturity are not explicitly updated by the dedicated maturity block. A plan with no resulting rows can produce NULL plan maturity. Old maturity before the business date skips generation but does not necessarily prevent stop-table or saved-plan application.

## Interest Accrual

The operation's immediate work is configuration and plan application. Subsequent ordinary EOD/SOD accrual is a distinct process, documented in [DO_INT_CALCULATION](../../../loan-api/api-reference.md#do-int-calculation).

The body-based reference establishes that the ordinary accrual procedure selects eligible non-tranche loans (excluding product 50001), evaluates applicable regular or penalty rates, and checks LOAN_STOP_RATIO_INFO for the rate type or ALL. When an active interval has CALC_INT_IN_STOP = N, the effective rate is zero. The procedure also compares the interval flag with the account's virtual-calculation configuration, zeroing the effective rate when they do not match.

Thus CALC_INT_IN_STOP = Y is not synonymous with normal interest posting during the stop. Eligible virtual-calculation configuration and account selection matter. Product, convention, dates, floating rates, grace and other constraints also apply.

The daily calculation service separately stages CALC_INT_IN_STOP and calculation dates, and may post calculated accrual entries and create INT_CALCULATION history. The STOP_INT controller's LAST_CALC_ACCESS_DATE reset does not prove that existing interest is retroactively reversed.

For illustration only, with constant eligible principal 10,000 AZN, rate 18% and ACT/365, ordinary simple interest for ten days is 49.32 AZN before rounding. If the applicable accrual rate is zero throughout those ten days, that component is zero. This does not imply an existing 49.32 AZN balance is removed or that all virtual accrual is zero.

## Tranche Boundary

The normal 2204 lookup explicitly requires WITH_TRANCHE_INFO_YN = N. The active DO_NEW tranche dispatch accepts CHANGE_INT but not STOP_INT in either its service-call list or its explicit no-action list. If STOP_INT reaches that dispatch on a tranche-enabled contract, it invokes the undeclared-operation error helper.

The separately supplied LOAN_TRANCHE_API body supports STOP_INT in its PAYMENT stage: it rebuilds the tranche list from positive summed balance buckets, processes zero-amount tranche records, snapshots tranche information and applicable plans, and can regenerate noneditable schedules when maturity is strictly greater than the business date. It passes existing stop intervals via GET_STOP_RATIO_INFO. See [DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation).

That is a service capability, not a demonstrated 2204 invocation for STOP_INT. The actual alternate caller and transaction orchestration must be established separately. Do not document direct calls to the service as an approved operational workaround.

## Accounting

VOUCHER_QUERY and QUERY_RESULT_TYPE are NULL; no matching voucher templates were identified. [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips configured voucher processing when the query is NULL. No dedicated debit or credit account, monetary movement or waiver of accrued interest is established.

BOOK_NEW conditionally requests POST when journal lines already exist and accounting context permits, and calls [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) for APEX/SS with PLAN_CONTROL = Y. Shared account creation, applicable overdue correction, history and finalization can have separate effects.

| Mechanism | STOP_INT | CHANGE_INT | STOP_PEN_INT |
|---|---|---|---|
| Scalar rate update | Not enabled | Enabled | Not enabled |
| Stop table | Replace all document rows | Not replaced | PEN-only replacement branch |
| Ordinary plan | Conditional | Conditional | Not configured in supplied operation profile |
| 2204 tranche route | Excluded / unsupported | Service call | No-action branch |
| Direct voucher | None | None | None |

No direct STOP_INT branch was found in the reviewed OAPI_LOAN.LOAN_OPERATION body. External API coverage is not exhaustively established.

## Reversal

DELETE_CONTROL = Y requests deletion-sequence control. On the ordinary deletion path DO_ERASE invokes [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update), which restores logged table snapshots and OLD mapped metadata and processes qualifying linked operations.

The expected restoration includes the complete previous LOAN_STOP_RATIO_INFO set (dates, group and detail flag), original ordinary plan and old plan-end/calculation marker metadata. This is not an independent proof of recalculation or reversal of interest posted after the stop operation. Snapshot integrity, mappings, chronological transaction rules and framework rollback must be verified.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM / UPDATE_PAYMENT_PLAN | Proposal initialization and ordinary plan generation |
| KRD2204_0_API.GET_ACC_BALANCE / APEX_KRD2204_2_VIEW | Projected virtual-interest balance |
| KRD2204_0_API.DO_NEW / BOOK_NEW / DO_ERASE | Apply, control and reverse |
| LOAN_OPERATION_DESC / LOAN_REPORT_API | Eligibility and feature resolution |
| SS_KRD2204_4_LOG / SS_KRD2204_6_LOG | Proposed header context and stop intervals |
| SS_KRD2204_1_LOG / SS_KRD2204_2_LOG | Proposed schedule and account details |
| LOAN_STOP_RATIO_INFO / LOAN_FLOW_RATIO_INFO | Stop and variable-rate configuration |
| LOAN_PAYMENT_PLAN / LOAN_TEMPORARY_PAYMENT_PLAN / ODEME_PLAN_TMP | Plan storage and preparation |
| LOAN_INT_CALC_PARAMETERS / LOAN_ACC_TYPES_PR | Accrual account and virtual configuration |
| [LOAN_API.GET_STOP_RATIO_INFO](../../../loan-api/api-reference.md#get-stop-ratio-info) | Stop interval projection |
| [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) | Schedule orchestration |
| [LOAN_API.DO_INT_CALCULATION](../../../loan-api/api-reference.md#do-int-calculation) | Subsequent ordinary accrual |
| LOAN_HISTORY_MAPPING / LOAN_OPERATION_HISTORY | Metadata mapping and audit |
| LOAN_TRANCHE_API | Separate service capability, not a 2204 STOP_INT route |
| TRN_BROKER | Transaction orchestration |

## Error Handling

Common lookup, missing/duplicate NEW_INFO, invalid schedule parameters, mapping errors, unsupported tranche dispatch and failed plan control can prevent completion. JUSTDOIT marks transaction error and delegates to the common error helper. No explicit rollback in that routine independently proves atomic restoration of stop and plan replacements.

### Verification checklist

| Scenario | Evidence to obtain |
|---|---|
| INT / PEN / ALL intervals | Compare actual group-specific accrual and plan results |
| Header flag N/Y and INT_VIRT balance | Confirm remaining interest input and no unintended journal movement |
| Detail flag N/Y | Compare ordinary and virtual accrual accounts |
| Header/detail flag disagreement | Establish expected validation and actual stored/derived state |
| Overlapping or wholly internal intervals | Check both schedule engines and daily accrual boundaries |
| Deleted collection rows | Confirm preview matches persisted nondeleted proposal |
| Missing proposal rows | Verify complete-set replacement and intended retention |
| Old maturity expired or same-day | Compare regeneration and plan metadata |
| WOFF non-tranche | Confirm eligibility, plan and accrual behavior |
| Tranche-enabled | Verify lookup exclusion and controller error, identify supported alternate caller |
| Reversal | Restore original stop rows, plan and calculation metadata; reconcile later accrual separately |

These are static findings and proposed QA scenarios, not confirmed production defects. Source basis: supplied controller, tranche body, APEX field metadata, operation/voucher exports, OAPI operation source and previous body-based LOAN_API reference. Actual accrual, deployed mappings, LOV values, row-level validations, transaction rollback and exact calculation-engine boundary results remain unverified. No runtime tests were performed.

Related: [CHANGE_INT](change-int.md), [STOP_PEN_INT](stop-pen-int.md), [INT_REDEMP](int-redemp.md).

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
