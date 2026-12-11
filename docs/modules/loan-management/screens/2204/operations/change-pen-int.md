# CHANGE_PEN_INT — Change penalty rate

[← 2204 — Operations](../README.md#operations)

*Cərimə faizlərinin bərpası (configured label); cərimə faizinin dəyişdirilməsi*

## Description

CHANGE_PEN_INT changes the proposed penalty-interest rate on an existing loan. The operation description names it "Cərimə faizlərinin bərpası", but the reviewed controller implements rate metadata and floating-rate interval replacement, not removal of penalty-stop periods, forgiveness of existing penalties or retrospective penalty accrual.

The operation enables only CAN_UPD_PEN and NEW_INFO. However, the shared execution block is triggered by either CAN_UPD_INT or CAN_UPD_PEN and stages both regular and penalty rates, floating mode and grace-calculation settings. Preserving unrelated values is therefore a central requirement.

Unlike [CHANGE_INT](change-int.md), no ordinary-plan or tranche-plan feature is configured. The active tranche dispatch explicitly accepts CHANGE_PEN_INT through a no-action branch.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Shared Rate Block](#shared-rate-block) · [Floating Rates](#floating-rates) · [Plan and Tranche Behavior](#plan-and-tranche-behavior) · [Accounting](#accounting) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Contract state | KDATE IS NULL; KR_STATUS IN (B,C) |
| Loan type | KREDIT_KHAT NOT IN (LZ) |
| Written-off status | WOFF rejected by common validation |
| Tranche eligibility | No tranche exclusion in normal LOV |
| NEW_INFO | Y |
| CAN_UPD_PEN | Y |
| CAN_UPD_INT | Not configured |
| CAN_UPD_SCHE / CAN_UPD_END_DATE | Not configured |
| CAN_UPD_STOP_INT / CAN_UPD_STOP_PEN | Not configured |
| Ordinary plan | KRD2204_1 not configured |
| Tranche detail | KRD2204_7 not configured |
| PLAN_CONTROL | Y, conditional on caller |
| DELETE_CONTROL | Y |
| IS_EOD_OPER_YN | N |
| Voucher | No configured query or template |

The normal loan selection contains no explicit positive overdue balance, open penalty-account or future-maturity condition. NULL KREDIT_KHAT fails the NOT IN predicate. A historical review may use the common lookup transformation of hash-delimited predicates; this does not establish eligibility for new execution.

The controller does not require an existing accrued penalty to change the rate. Rate change is separate from penalty redemption, stopping penalty calculation, or reversing already accrued amounts. No dedicated rate-bound or positivity validation is visible in VALIDATE_ROW. Other field, detail and product validation may still constrain the rate.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 29 |
| TRN_CALLER | 2204 |
| OPER_TYPE | CHANGE_PEN_INT |
| OPER_TYPE_NAME | Cərimə faizlərinin bərpası |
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
      "CAN_UPD_PEN": "Y"
    }
  ]
}
~~~

A missing feature is not necessarily a stored literal N; it is absent from this configuration. The configured label does not enable the stop-period modification blocks.

## Operation Fields

The supplied field metadata separates required, read-only and disabled conditions.

| Field | Behavior for CHANGE_PEN_INT |
|---|---|
| DOC_NO / DESCRIPTION | Common required operation context |
| PEN_INT_RATIO_NEW | Editable in fixed-rate mode; read-only when FLOW_RATE_NEW = Y |
| INT_RATIO_NEW | Read-only because CAN_UPD_INT is absent |
| FLOW_RATE_NEW | Read-only because CAN_UPD_INT is absent |
| KRD2204_5 | Enabled by the shared rate feature when existing/proposed FLOW_RATE_NEW = Y |
| KRD2204_5.INT_RATIO | Read-only because CAN_UPD_INT is absent |
| KRD2204_5.PEN_INT_RATIO | No dedicated read-only expression in supplied field row |
| KRD2204_5.BEGIN_DATE / END_DATE | Read-only because CAN_UPD_INT is absent |
| CALC_INT_IN_GRACE_NEW | Read-only without CAN_UPD_SCHE; initialized from existing setting |
| SCHEDULE_NO_NEW / dates / periods | General editing not enabled |
| END_DATE_NEW | Existing maturity; read-only |
| OFFER_AMOUNT_NEW / INT_AMOUNT_NEW | Calculated read-only regular MAIN/INT context |
| KRD2204_1 / KRD2204_7 | Not enabled by operation configuration |
| KRD2204_6 | Stop-period editing not enabled |

In fixed-rate mode the intended user input is the new scalar penalty rate. In existing floating-rate mode the scalar rate is read-only and the applicable penalty rates are edited in interval details, while the regular rates and dates should be preserved. Region-level row insertion/deletion restrictions were not independently verified; read-only field metadata alone is not a proof that row-level changes are impossible.

No payment allocation or transaction amount feature is explicitly configured.

## Operation Process

~~~mermaid
flowchart TD
    A["Select eligible loan"] --> B["SET_MULTI_ITEM: load existing rates and NEW_INFO"]
    B --> C{"Existing floating mode?"}
    C -->|N| D["Edit scalar penalty rate"]
    C -->|Y| E["Edit penalty rates in existing interval details"]
    D --> F["Save metadata and rate details"]
    E --> F
    F --> G["JUSTDOIT: validate and authorize"]
    G --> H["DO_NEW: load NEW_INFO"]
    H --> I["Shared CAN_UPD_INT,CAN_UPD_PEN block"]
    I --> J["Stage four metadata tags and snapshot/replace flow intervals"]
    J --> K["No ordinary or tranche plan update for this code"]
    K --> L["Finalize mapped metadata"]
    L --> M["BOOK_NEW: applicable plan control"]
    M --> N["History, applicable overdue correction and finalization"]
~~~

### 1. Initialize and preserve context

SET_MULTI_ITEM initializes the existing contract rate, penalty rate, mode, term, maturity, schedule type and grace information. Since CAN_UPD_SCHE is not configured, proposed principal and interest fields are initialized from regular MAIN and INT account groups with HAS_PAYMENT_PLAN_YN = Y, using absolute current net balance including daily movements. These are common NEW_INFO fields, not a request to generate a new schedule or a penalty accrual base.

CALC_INT_IN_GRACE_NEW is initialized using NVL(G_KTD.CALC_INT_IN_GRACE,'Y'). Even without user editing, a previously NULL grace flag may therefore become Y if this proposal is applied. Existing floating periods are copied to KRD2204_5 as NEW_INFO when the current flow flag is Y; existing stop periods are loaded separately. The latter are not edited by this operation.

The user should verify both the old and proposed interest settings, not only the editable penalty value. APEX field events and persistence of read-only values are part of the contract with the shared controller.

### 2. Validation

VALIDATE_ROW counts results from GET_LOAN_LOV_QUERY and requires exactly one matching LOAN_PORTFOLIO_LITE record. CHANGE_PEN_INT is not in the written-off status exception list, so WOFF is rejected. There is no dedicated comparison between old and new regular rates or a server-side preservation assertion in this routine.

The validation-only JUSTDOIT branch conditionally requests journal CREATE when BOBACCOUNTING is not E, invokes the common collateral helper, requests FORMCLOSE and returns. The NULL voucher query does not prepare operation-specific entries. No CHANGE_PEN_INT-specific collateral action is established.

### 3. Execute

For I/U the operation is outside the CLOSE / DEL_FROM_NPL family, so JUSTDOIT calls DO_NEW before BOOK_NEW. DO_NEW clears additional-data state, obtains the operation header and selects NEW_INFO from SS_KRD2204_4_LOG by TX_FID. Exactly one row is required; this SELECT does not filter by DOC_NO or state.

The shared calculation-access marker is staged as logical date minus one when its existing value is non-NULL. The rate block then stages the proposed metadata and replaces the floating-rate rows before finalizing mapped updates.

## Shared Rate Block

### 1. Confirm the feature gate

The controller calls:

~~~sql
if loan_report_api.is_feature_active(
       p_feature_name => 'CAN_UPD_INT,CAN_UPD_PEN',
       p_doc_no       => l.doc_no,
       p_oper_type    => l.oper_type) then
  ...
end if;
~~~

The supplied LOAN_REPORT_API body (IS_FEATURE_ACTIVE, lines 40 onward) splits P_FEATURE_NAME using IN_LIST, obtains each feature condition, and immediately returns TRUE when a condition is the literal Y. An absent condition is treated as N. Thus CAN_UPD_PEN = Y alone is sufficient for this specific combined call.

This is not an AND requirement. Nor should the helper be described as a general short-circuit OR for arbitrary dynamic expressions: a dynamic result can be overwritten by later conditions because only literal Y returns immediately. Lookup or evaluation exceptions return FALSE.

### 2. Actual staged fields

The common block registers four mapped values irrespective of which one of the two features activated it:

| Tag | Old source | Proposed source |
|---|---|---|
| CALC_INT_IN_GRACE | G_KTD.CALC_INT_IN_GRACE | LN.CALC_INT_IN_GRACE_NEW |
| FLOW_RATE | G_KTD.FLOW_RATE | LN.FLOW_RATE_NEW |
| INT_RATIO | G_KTD.FAIZ_ORAN | LN.INT_RATIO_NEW |
| PEN_RATIO | G_KTD.GEC_F_ORAN | LN.PEN_INT_RATIO_NEW |

The proposed regular rate is also copied to L_SCHEDULE_PARAMETRS.INT_RATIO. This record is not consumed by a tranche plan update for CHANGE_PEN_INT, because its tranche dispatch is explicitly a no-op.

The physical table and column are resolved by LOAN_HISTORY_MAPPING. [ADD_COLUMN_UPDATE](../../../loan-api/api-reference.md#add-column-update-1) stages mapped values; it does not assert that the caller-provided old value matches the actual database. [FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) applies differing OLD/NEW values, including NULL changes, and serializes history metadata.

### 3. Preservation is not independently enforced

| Example | Existing | Submitted | Staged outcome |
|---|---:|---:|---|
| Regular interest | 18% | 18% | No difference |
| Penalty | 24% | 20% | Change to 20% |
| Regular interest, missing read-only value | 18% | NULL | Proposed change to NULL |
| Regular interest, stale proposal | 18% | 16% | Proposed change to 16% |

The last two rows are hypothetical invalid/stale proposal scenarios, not observed errors. The controller does not replace LN.INT_RATIO_NEW with G_KTD.FAIZ_ORAN specifically for CHANGE_PEN_INT, nor does it independently reject unrelated changes in this block. The same consideration applies to FLOW_RATE and CALC_INT_IN_GRACE. Whether these scenarios can reach execution depends on save validation and authorization. They are important because no regular plan regeneration is configured.

## Floating Rates

### 1. Current-date scalar values

In floating mode, SET_MULTI_ITEM attempts to retrieve exactly one nondeleted NEW_INFO interval from KRD2204_5 that covers the logical date. It sets both scalar proposed rates from the selected interval. Any exception falls back to existing contract rates, including NO_DATA_FOUND and TOO_MANY_ROWS.

An absent row begin date may be initialized to MAX(existing nondeleted interval end) + 1 or BEGIN_DATE_NEW. This shared row event does not establish that interval creation is allowed by the operation UI. Dates and regular rate fields have read-only conditions under this feature profile. When FLOW_RATE_NEW becomes N or NULL, the shared field event clears NEW_INFO floating rows.

A gap or overlap is not necessarily rejected by the current-date lookup itself. Other validation may still reject it.

### 2. Full replacement rather than penalty-only UPDATE

DO_NEW snapshots LOAN_FLOW_RATIO_INFO with TABLE_LOG_OPERATION / LOGGING, deletes all rows for the loan and then executes:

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

The statement is not a column-specific UPDATE of PEN_INT_RATIO. It reinserts every eligible proposed row and both rates. It filters by transaction/state/info type, not source DOC_NO, and has no separate FLOW_RATE_NEW = Y condition.

A missing proposal can remove all existing intervals, and a NULL regular-rate value is normalized to zero. A nondeleted stale interval can be reinserted even in fixed mode if it survives preparation. The prior snapshot is relevant for reversal, but it is not a substitute for checking the proposal.

### 3. Illustration

| Interval | Regular rate before / after | Penalty before | Penalty proposed |
|---|---|---:|---:|
| 01.01–31.03.2027 | 18% / 18% | 24% | 20% |
| 01.04–30.06.2027 | 15% / 15% | 22% | 19% |
| 01.07–31.12.2027 | 12% / 12% | 20% | 18% |

Assume all dates, regular rates and mode are correctly preserved in the saved detail. The intended result changes only the penalty column values but the physical implementation replaces complete rows. If the second row's proposed regular rate were NULL, its inserted regular rate would instead be zero. This illustrates the visible NVL expression, not a verified permitted UI outcome.

## Plan and Tranche Behavior

CHANGE_PEN_INT does not enable KRD2204_1, CAN_UPD_SCHE or CAN_UPD_END_DATE. It is not in the ordinary regeneration list for rate change and does not trigger ordinary schedule replacement or LOAN_END_DATE_O restaging through that feature. The plan-control check is a separate operation from generation.

For tranche-enabled loans the active DO_NEW dispatch includes:

~~~sql
elsif l.oper_type in ('CHANGE_PEN_INT',
                      'STOP_PEN_INT',
                      'TRANCHE',
                      'DECREASE_LIMIT',
                      'INCREASE_LIMIT',
                      'CREATE_ACCOUNT',
                      'LEGAL_PROC') then
  null;
~~~

It does not call LOAN_TRANCHE_API.DO_TRANCHE_OPERATION for this code. The common rate metadata block still executes before this dispatch. No dedicated update of tranche-specific rates or tranche balances is established by the no-action branch. Verify which rate source the subsequent penalty-calculation service uses for tranche-enabled loans.

The CAN_UPD_STOP_INT/PEN features are absent. LOAN_STOP_RATIO_INFO is not replaced by the rate block; existing penalty stops are not explicitly removed. A nonzero new rate is therefore not proof that penalty accrual resumes during a configured stop interval.

### Related operations

| Mechanism | CHANGE_PEN_INT | CHANGE_INT | STOP_PEN_INT |
|---|---|---|---|
| CAN_UPD_PEN | Y | Y | Separate stop feature |
| CAN_UPD_INT | Not configured | Y | Not a scalar rate change |
| Shared rate metadata | Four tags | Four tags | Separate stop logic |
| Floating-rate replacement | Yes | Yes | Not established by rate block |
| Ordinary plan regeneration | No configured path | Conditional | Separate review |
| Tranche execution | Explicit no-op dispatch | Tranche service | Explicit no-op dispatch |
| Penalty-stop modification | Not enabled | Not enabled | Separate operation |

See [CHANGE_INT](change-int.md) for the shared block and distinct schedule generation; [STOP_PEN_INT](stop-pen-int.md) and [PEN_REDEMP](pen-redemp.md) for the separate stop and redemption operations. The latter two require their own detailed review.

## Accounting

VOUCHER_QUERY and QUERY_RESULT_TYPE are NULL and the supplied template export contains no matching voucher. [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips configured voucher processing for a NULL query. No dedicated debit/credit movement or accrued-penalty reduction is established.

For an illustrative constant eligible overdue base of 2,000 AZN, annual penalty rates 24% and 18%, ACT/365 and ten days without changes, simple arithmetic gives approximately 13.15 AZN and 9.86 AZN respectively. This is not the actual penalty algorithm. The documented [GET_AMOUNT_FOR_PEN_CALC](../../../loan-api/api-reference.md#get-amount-for-pen-calc-1) includes monetary-base adjustments for guarantee coverage and thresholds; its [other overload](../../../loan-api/api-reference.md#get-amount-for-pen-calc-2) has different overdue-plan and weighted-day behavior. Product configuration, rate convention, stops and rounding must be verified before calculating actual accrual.

BOOK_NEW conditionally requests POST when existing journal lines and accounting context permit. With PLAN_CONTROL = Y, APEX and SS invoke [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control). This checks exemptions and delegates to plan-error evaluation; it does not generate a new plan. Common history, account creation where configured, applicable overdue correction and transaction finalization remain possible.

No direct CHANGE_PEN_INT branch was found in the reviewed OAPI_LOAN.LOAN_OPERATION body. CHANGE_INT_RATE is a different external operation; its 2219/2220 paths must not be assigned to this operation without further evidence.

## Reversal

DELETE_CONTROL = Y requests deletion-sequence control. The ordinary deletion path calls DO_ERASE and BOOK_ERASE. [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) restores logged snapshots and OLD mapped metadata, including the old rates, mode, grace flag and calculation-access marker, and processes qualifying linked operations.

For tranche-enabled loans DO_ERASE also calls LOAN_TRANCHE_API.DO_DELETE_OPERATION even though CHANGE_PEN_INT used the no-action forward tranche branch. The presence of this common call does not prove that this transaction created any tranche snapshots.

Successful reversal requires retained LOAN_FLOW_RATIO_INFO snapshots, correct mappings and framework transaction behavior. Do not infer retroactive correction of penalties accumulated after the original operation solely from metadata restoration.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM | Initialize and synchronize rate proposal |
| KRD2204_0_API.VALIDATE_ROW / DO_NEW / BOOK_NEW / DO_ERASE | Validate, apply, check, reverse |
| LOAN_REPORT_API.IS_FEATURE_ACTIVE / LOAN_OPERATION_DESC | Feature and eligibility resolution |
| SS_KRD2204_4_LOG | Proposed scalar metadata |
| KRD2204_5 / SS_KRD2204_5_LOG | Proposed floating-rate rows |
| LOAN_FLOW_RATIO_INFO | Applied floating-rate intervals |
| LOAN_STOP_RATIO_INFO | Separate stop configuration, not replaced here |
| KRD_TEKLIF_DETAY | Existing loan rate context |
| LOAN_HISTORY_MAPPING / LOAN_OPERATION_HISTORY | Mapping and audit |
| LOAN_API.TABLE_LOG_OPERATION / ADD_COLUMN_UPDATE | Snapshot and stage |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply metadata |
| [LOAN_API.REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) | Restore |
| LOAN_TRANCHE_API.DO_DELETE_OPERATION | Common conditional deletion path |
| TRN_BROKER | Transaction orchestration |

## Error Handling

Common lookup failure, missing/duplicate NEW_INFO, mapping errors, invalid values or plan-control failures may prevent completion. The controller marks the transaction error and delegates handling to the common error helper. The absence of explicit rollback in JUSTDOIT does not establish atomic restoration of the flow-table delete/insert if a later step fails.

### Verification checklist

| Scenario | Evidence to obtain |
|---|---|
| Fixed-rate loan | Change penalty only; verify unchanged regular rate, mode and plan |
| Existing NULL grace flag | Check whether proposal normalizes it to Y |
| Missing/stale read-only metadata | Confirm rejection or preservation before mapped updates |
| Floating-rate loan | Preserve interval dates and regular rates while changing penalties |
| NULL regular interval rate | Verify upstream rejection or resulting zero normalization |
| Missing/stale interval details | Confirm no inadvertent removal or reinsertion |
| Current-date gap/overlap | Check fallback and independent interval validation |
| Existing penalty stop | Confirm whether and when penalty accrual resumes |
| Tranche-enabled loan | Compare before/after tranche state and next-day accrual source |
| Expired loan | Verify permitted rate change and accrual behavior |
| Reversal | Restore old metadata and complete interval snapshot |

These are static code findings and proposed QA scenarios, not confirmed production defects. Source basis: supplied KRD2204_0_API body, LOAN_REPORT_API feature helper, field metadata, operation and voucher exports, reviewed OAPI_LOAN.LOAN_OPERATION and earlier body-based LOAN_API documentation. Deployed mappings, complete detail validation, actual penalty accrual, runtime rollback and external API coverage have not been independently confirmed. No runtime tests were performed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
