# STOP_PEN_INT — Stop penalty calculation

[← 2204 — Operations](../README.md#operations)

*Cərimə faizlərinin dayandırılması*

## Description

STOP_PEN_INT changes the penalty-only calculation suspension intervals of an existing loan. It preserves the other account-group rows in LOAN_STOP_RATIO_INFO during forward execution and does not explicitly change the contractual penalty rate or waive accrued penalties.

Unlike [STOP_INT](stop-int.md), only CAN_UPD_STOP_PEN is configured. The penalty-only ELSIF branch replaces all PEN rows for the document, not merely the selected interval. INT and ALL rows remain untouched by that statement. This means a retained ALL interval can continue to affect penalty accrual or overlap a new PEN interval.

The normal lookup allows both ordinary and tranche-enabled contracts subject to the other conditions. The active tranche dispatch accepts STOP_PEN_INT without calling the tranche payment or schedule service. The subsequent ordinary and tranche accrual routines read the stop table separately and implement different treatment of CALC_INT_IN_STOP.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Penalty Interval Replacement](#penalty-interval-replacement) · [Ordinary Accrual](#ordinary-accrual) · [Tranche Accrual](#tranche-accrual) · [Interval Overlap](#interval-overlap) · [Accounting](#accounting) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Contract state | KDATE IS NULL; KR_STATUS IN (B,C) |
| Loan type | KREDIT_KHAT NOT IN (LZ) |
| Tranche information | No exclusion in normal LOV |
| Written-off status | STOP_PEN_INT is exempt from the common WOFF rejection |
| NEW_INFO | Y |
| CAN_UPD_STOP_PEN | Y |
| CAN_UPD_STOP_INT | Not configured |
| CAN_UPD_INT / CAN_UPD_PEN | Not configured |
| CAN_UPD_SCHE / CAN_UPD_END_DATE | Not configured |
| KRD2204_1 / KRD2204_2 / KRD2204_7 | Not configured |
| PLAN_CONTROL | Y, conditional on caller |
| DELETE_CONTROL | Y |
| IS_EOD_OPER_YN | N |
| Voucher | No configured query or template |

There is no explicit requirement in the normal selection for a positive overdue balance, a positive penalty rate, a penalty account or future maturity. NULL KREDIT_KHAT fails NOT IN in Oracle SQL. Historical viewing may relax hash-delimited eligibility predicates through the common lookup mechanism; it does not prove current authorization.

The common WOFF exception means the operation is not rejected solely because of that status. It does not establish eligibility of every written-off loan or confirm accrual behavior for every product.

There is no dedicated interval-order, overlap, past-date or maximum-duration check in the reviewed VALIDATE_ROW. Required field conditions, collection validation and delegated services may still reject invalid intervals.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 27 |
| TRN_CALLER | 2204 |
| OPER_TYPE | STOP_PEN_INT |
| OPER_TYPE_NAME | Cərimə faizlərinin dayandırılması |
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
      "CAN_UPD_STOP_PEN": "Y"
    }
  ]
}
~~~

Absence of CAN_UPD_STOP_INT is essential: if it were active, the earlier full-document replacement branch would take precedence. CAN_UPD_STOP_PEN is distinct from CAN_UPD_PEN, which changes rate settings rather than stop intervals.

## Operation Fields

| Field | Behavior in supplied metadata |
|---|---|
| DOC_NO / DESCRIPTION | Common required operation context |
| KRD2204_6 | Proposed stop-interval detail |
| ACC_GROUP_TYPE | Read-only for penalty-only feature profile; new absent value defaults to PEN |
| BEGIN_DATE / END_DATE | Required; editable for PEN rows, read-only for non-PEN rows |
| CALC_INT_IN_STOP (detail) | Required Y/N value; editable for PEN rows, read-only for non-PEN rows |
| CALC_INT_IN_STOP_NEW (header) | Read-only; required only when CAN_UPD_STOP_INT is active |
| INT_RATIO_NEW / PEN_INT_RATIO_NEW | Existing rates; read-only |
| FLOW_RATE_NEW | Existing mode; read-only |
| END_DATE_NEW | Existing maturity; read-only |
| KRD2204_1 / KRD2204_7 | No configured plan proposal feature |
| TRN_AMOUNT / PYMT_ACC / OPEN_ALLOCATE | No dedicated payment feature |

The region field metadata uses separate required, read-only and disabled predicates. For the stop interval dates and flag, the read-only expression is NVL(:ACC_GROUP_TYPE,'X') NOT IN ('PEN') AND NOT IS_FEATURE_ACTIVE('CAN_UPD_STOP_INT',...). It protects non-PEN values in this feature profile, but does not establish the region's entire insertion/deletion authorization model.

The group LOV is STOP_ACC_GROUP_TYPES. The actual deployed options were not independently retrieved. The controller explicitly defaults the group to PEN for the penalty-only feature combination.

## Operation Process

~~~mermaid
flowchart TD
    A["Select eligible loan"] --> B["SET_MULTI_ITEM: initialize NEW_INFO and copy stop rows"]
    B --> C["Review INT / ALL rows; prepare PEN intervals"]
    C --> D["Persist header and nondeleted proposed detail"]
    D --> E["JUSTDOIT validation and authorization"]
    E --> F["DO_NEW: snapshot full stop table for document"]
    F --> G["Delete existing PEN rows only"]
    G --> H["Insert nondeleted NEW_INFO PEN rows"]
    H --> I["No configured plan replacement; tranche no-action dispatch"]
    I --> J["Finalize mapped changes"]
    J --> K["BOOK_NEW: applicable plan control"]
    K --> L["History and transaction finalization"]
    L -.-> M["Separate later ordinary or tranche interest calculation"]
~~~

### 1. Prepare the proposal

SET_MULTI_ITEM initializes shared NEW_INFO from the existing contract and plan. Existing scalar rates, maturity, schedule fields and mode are retained. The header CALC_INT_IN_STOP_NEW defaults to NVL(G_KTD.CALC_INT_IN_STOP,'N'), but it is read-only in this operation. Existing floating periods are copied when appropriate; there is no rate replacement feature.

The controller copies all existing LOAN_STOP_RATIO_INFO rows into KRD2204_6 with INFO_TYPE = NEW_INFO. The copy is not restricted to PEN rows. Non-PEN rows are intended to be preserved. The special default ALL interval creation for WOFF is a different operation and does not run for STOP_PEN_INT.

During KRD2204_6 row initialization, when GLBL.TRIGGER_ITEM is NULL, the controller tests CAN_UPD_STOP_PEN and the absence of CAN_UPD_STOP_INT. If the group is NULL it sets ACC_GROUP_TYPE to PEN. If the group is not PEN it calls R#('KRD2204_6'). An absent DOC_NO is set to the selected loan document.

Do not interpret R# as an independently proven exception or authorization check: the observed call is a region helper. The actual forward DML also filters PEN explicitly, which provides a separate restriction at the write boundary.

### 2. Validate and dispatch

VALIDATE_ROW checks loan lookup cardinality and fetches matching LOAN_PORTFOLIO_LITE context. The common WOFF rejection list excludes STOP_PEN_INT. No dedicated interval conflict check is visible in this routine.

JUSTDOIT in validation-only mode conditionally calls CREATE_JOURNAL_ENTRIES with CREATE unless BOBACCOUNTING is E, invokes the common collateral helper, requests FORMCLOSE and returns. The NULL voucher query prevents configured journal preparation. This pass does not apply the stop intervals.

On I/U execution STOP_PEN_INT follows DO_NEW before BOOK_NEW. DO_NEW clears additional-data state and reads NEW_INFO from SS_KRD2204_4_LOG by TX_FID, requiring exactly one record without an explicit document or state predicate. It initializes loan context and stages LAST_CALC_ACCESS_DATE as logical date minus one when its old value is non-NULL.

## Penalty Interval Replacement

### 1. Feature precedence and physical writes

CAN_UPD_STOP_INT is checked first and CAN_UPD_STOP_PEN second, in an ELSIF. For STOP_PEN_INT the second branch applies. Before modification the controller calls TABLE_LOG_OPERATION with LOGGING for LOAN_STOP_RATIO_INFO for the loan document. The snapshot scope is the document table, whereas forward DML is PEN-only.

~~~sql
delete loan_stop_ratio_info lf
 where lf.doc_no = l.doc_no
   and lf.acc_group_type = 'PEN';

insert into loan_stop_ratio_info
  (doc_no, begin_date, end_date, acc_group_type, calc_int_in_stop)
select l.doc_no, s.begin_date, s.end_date,
       s.acc_group_type, s.calc_int_in_stop
  from ss_krd2204_6_log s
 where s.tx_fid = G_TXFID
   and nvl(s.state, 'I') != 'D'
   and s.acc_group_type = 'PEN'
   and s.info_type = 'NEW_INFO';
~~~

The delete does not restrict to the current interval or future dates. All previous PEN rows are removed, then the nondeleted proposed PEN set is inserted. The insert uses the header DOC_NO, not the source detail DOC_NO; transaction/detail integrity must be verified. It copies the interval flag unchanged, without NVL normalization.

An omitted PEN row is removed from the resulting set. An empty valid proposal removes all PEN-only intervals, but retained ALL rows can still suppress penalty accrual. That is not an unconditional resumption mechanism.

### 2. Before and after example

Assume an existing ordinary contract has the following nonoverlapping or group-separated stop intervals and the operation changes only the PEN proposal.

| Group | Before | After |
|---|---|---|
| INT | 01–05 January 2027 | Unchanged |
| PEN | 06–10 January 2027 | 06–15 January 2027 |
| ALL | 20–25 January 2027 | Unchanged |

This is illustrative data, not a production record. The actual implementation deletes/reinserts the PEN row, preserves INT and ALL rows, and retains the previous document snapshot for reversal. On 20–25 January the ALL row remains relevant to penalty calculations even if the PEN row is later removed.

### 3. Metadata and plan separation

The scalar-rate update block is not active, so INT_RATIO, PEN_RATIO, FLOW_RATE and CALC_INT_IN_GRACE are not explicitly staged and LOAN_FLOW_RATIO_INFO is not replaced by this operation. No dedicated ADD_COLUMN_UPDATE for the contract CALC_INT_IN_STOP flag appears in the stop branch.

No KRD2204_1 feature is configured and STOP_PEN_INT is absent from the ordinary schedule-generation list. The controller does not explicitly regenerate or replace LOAN_PAYMENT_PLAN or restage LOAN_END_DATE_O for this operation.

The separate STOP_INT virtual-interest adjustment is guarded by P_OPER_TYPE = STOP_INT and applies to its APEX schedule path. It does not apply to STOP_PEN_INT. Neither this adjustment nor the read-only header flag should be assigned a financial movement for this operation.

For tranche-enabled contracts STOP_PEN_INT is explicitly included in the no-action dispatch list together with CHANGE_PEN_INT and other operations. The controller does not call DO_TRANCHE_OPERATION for this code, so no specific tranche plan or balance mutation is established in that branch. The common stop-table change still applies at loan-document level.

## Ordinary Accrual

Subsequent accrual is distinct from the operation itself. The directly reviewed supplied DO_INT_CALCULATION extract (lines 294–370) confirms the date and group selection and flag handling described in [LOAN_API.DO_INT_CALCULATION](../../../loan-api/api-reference.md#do-int-calculation).

For each calculation date, the working stop flag defaults to N and the active-stop marker to N. The applicable fixed or floating rate is obtained first. A stop row is then fetched with the following selection:

~~~sql
select 'Y', k.calc_int_in_stop, k.end_date
  into l_is_int_calc_stopped, l_calc_int_in_stop, l_stop_end_date
  from loan_stop_ratio_info k
 where k.doc_no = m.doc_no
   and least(l_dates(i), m.end_date)
       between k.begin_date and k.end_date
   and k.acc_group_type in (nn.rate_type, 'ALL');
~~~

For a penalty account with NN.RATE_TYPE = PEN this matches PEN or ALL. BEGIN_DATE and END_DATE are inclusive in this predicate. LEAST caps the lookup date at maturity; it does not automatically expire the stop after maturity. If a stop covers maturity, a later processed date can still match it, subject to the surrounding eligibility and account-selection logic.

The effective rate is then adjusted:

~~~sql
if (l_is_int_calc_stopped = 'Y' and l_calc_int_in_stop = 'N')
   or l_calc_int_in_stop != nn.is_virtual_calc then
  l_int_ratio := 0;
end if;
~~~

L_INT_RATIO is the working rate variable for the current account, including PEN accounts. When a single active interval has N, the rate is zero. When the flag is Y, an ordinary N virtual-configuration account is suppressed, while a matching Y virtual-configuration account is not zeroed by this particular predicate. This is not proof that an eligible virtual PEN account exists, or that it posts a nonzero amount.

The detail flag is copied without normalization; if NULL is persisted, SQL/PLSQL three-valued logic affects the predicate. Do not interpret NULL as an enforced N. Other validation may prohibit it.

After this decision, an exact equality between L_STOP_END_DATE and the actual L_DATES(I) resets the working flag to N. The comparison is not against the maturity-capped lookup date. That reset is after rate selection and must not be interpreted as excluding the final day from the stop lookup.

Other rate, grace, account and day-count conditions remain applicable. Actual amounts depend on the eligible penalty base and convention; see the two [GET_AMOUNT_FOR_PEN_CALC](../../../loan-api/api-reference.md#get-amount-for-pen-calc-1) [overloads](../../../loan-api/api-reference.md#get-amount-for-pen-calc-2). No accrued penalty balance is reversed merely by changing the effective future rate.

## Tranche Accrual

The supplied LOAN_TRANCHE_API body contains a separate DO_INT_CALCULATION routine (declaration around line 1778). In its reviewed per-date branch after the applicable grace condition, the working penalty ratio starts from the tranche record's PEN_INT_RATIO. The stop lookup is separate from the regular-interest lookup.

~~~sql
select 0
  into l_pen_ratio
  from loan_stop_ratio_info k
 where k.doc_no = m.doc_no
   and least(l_dates(i), h.end_date)
       between k.begin_date and k.end_date
   and k.acc_group_type in ('PEN', 'ALL');
~~~

For exactly one matching row, the working penalty ratio is zero irrespective of the row's CALC_INT_IN_STOP value. This query does not select that flag. No matching row leaves the initialized rate unchanged; multiple matching rows invoke the error helper.

The adjacent INT/ALL query does read CALC_INT_IN_STOP and chooses zero or the tranche interest ratio. That is a different branch and must not be used to infer penalty behavior.

| Single applicable stop | Ordinary PEN rate gate | Tranche PEN rate gate |
|---|---|---|
| No matching row | Existing rate, subject to other rules | Existing tranche rate |
| N | Zero | Zero |
| Y, ordinary nonvirtual account | Zero | Zero |
| Y, matching virtual configuration | Not zeroed by this predicate | Zero |
| Multiple rows | Error helper | Error helper |

This compares static branches, not final accrual results or proof that all account configurations exist. The operation's no-action tranche dispatch does not imply no effect on subsequent tranche accrual: the accrual procedure independently reads document stop rows.

## Interval Overlap

Both reviewed accrual queries use scalar SELECT INTO without aggregation, group priority or row limiting. Therefore an overlapping PEN and ALL interval can produce TOO_MANY_ROWS on the relevant calculation date even when both rows carry the same flag. Two overlapping PEN rows can cause the same issue.

Example:

| Group | Begin | End | Flag |
|---|---|---|---|
| ALL (retained) | 01.01.2027 | 15.01.2027 | N |
| PEN (proposed) | 10.01.2027 | 20.01.2027 | N |

For an applicable PEN calculation on 12 January 2027, assuming the maturity-capped date is also 12 January, both rows match. The ordinary routine invokes the error helper with a message referring to LOAN_STOP_RATIO_INFO. The tranche routine invokes an error helper whose literal message refers to LOAN_FLOW_RATIO_INFO despite querying LOAN_STOP_RATIO_INFO. This is a diagnostic naming mismatch in the reviewed source.

The same issue can arise when one interval ends on the exact date another begins, because BETWEEN includes both boundaries. No overlap precedence such as PEN overrides ALL is established. Preservation of ALL rows in forward execution therefore requires checking conflicts with the proposed PEN rows.

This is a code-level consequence if duplicate matches reach accrual; it is not an observed production incident. Other save validation may prevent the overlapping configuration.

## Accounting

VOUCHER_QUERY and QUERY_RESULT_TYPE are NULL; no matching voucher templates were found in the supplied export. [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips the configured voucher branch when the query is NULL. No dedicated debit/credit direction, penalty write-off amount or payment is established.

For an illustrative constant eligible overdue base of 2,000 AZN, annual penalty rate 24%, ACT/365 and ten days, theoretical ordinary penalty is 13.15 AZN before product-specific rounding. If the effective rate is zero for six of the ten calculation days, the remaining four days give 5.26 AZN and the theoretical difference is 7.89 AZN. This assumes no changing balance, guarantee adjustment, minimum threshold, cap, grace or day-count special handling. It does not represent a reversal of already posted penalties.

BOOK_NEW conditionally requests POST when journal lines exist and accounting context permits. With PLAN_CONTROL = Y it calls [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) for APEX/SS. This is not plan creation or a dedicated interval-overlap validator. The shared history, account creation where configured, overdue correction and finalization paths can have separate effects.

No direct STOP_PEN_INT branch was identified in the reviewed OAPI_LOAN.LOAN_OPERATION body. This does not establish exhaustive external API coverage.

### Related operations

| Mechanism | STOP_PEN_INT | STOP_INT | CHANGE_PEN_INT |
|---|---|---|---|
| Stop rows changed | PEN only | All groups | None |
| Scalar rate update | Not configured | Not configured | Shared rate block |
| Floating-rate replacement | No | No | Yes |
| Header stop flag editable | No | Yes | No |
| Ordinary plan regeneration | Not configured | Conditional | Not configured |
| Tranche dispatch | No-action | Unsupported | No-action |
| WOFF common exception | Yes | Yes | No |
| Dedicated voucher | None | None | None |

See [STOP_INT](stop-int.md), [CHANGE_PEN_INT](change-pen-int.md) and [PEN_REDEMP](pen-redemp.md) for the separate full stop, rate change and penalty redemption mechanisms.

## Reversal

DELETE_CONTROL = Y requests deletion-sequence control. On ordinary deletion, DO_ERASE calls [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update), which restores logged table snapshots and OLD mapped metadata and processes qualifying linked transactions.

The forward write is PEN-only, but the snapshot and documented restoration of LOAN_STOP_RATIO_INFO are document-wide. The reversal is therefore not merely an inverse update of a selected PEN interval. The expected result is restoration of the pre-operation stop set, including INT and ALL rows, subject to correct snapshots and chronological deletion controls. Intervening changes and later linked accrual require separate verification.

For tranche-enabled loans the common DO_ERASE path also calls LOAN_TRANCHE_API.DO_DELETE_OPERATION, despite the no-action forward tranche dispatch. This does not prove that this operation created tranche-specific snapshots.

No automatic reversal of daily penalty accrual after the operation is established by the stop-table restoration alone. Validate transaction sequencing, journal reconciliation and subsequent rate calculation independently.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM | Prepare stop rows and PEN default |
| KRD2204_0_API.VALIDATE_ROW / DO_NEW / BOOK_NEW / DO_ERASE | Validate, apply, check and reverse |
| LOAN_OPERATION_DESC / LOAN_REPORT_API | Feature and loan-selection configuration |
| SS_KRD2204_4_LOG / SS_KRD2204_6_LOG | Proposed loan context and stop detail |
| APEX_KRD2204_6_COLL_V | Temporary stop proposal |
| LOAN_STOP_RATIO_INFO | Applied group-specific stop intervals |
| LOAN_FLOW_RATIO_INFO | Separate variable rates |
| KRD_TEKLIF_DETAY / LOAN_TRANCHE_INFO | Contract and tranche rate context |
| LOAN_INT_CALC_PARAMETERS | Accrual and virtual account configuration |
| [LOAN_API.DO_INT_CALCULATION](../../../loan-api/api-reference.md#do-int-calculation) | Ordinary accrual |
| LOAN_TRANCHE_API.DO_INT_CALCULATION | Separate tranche accrual |
| [LOAN_API.TABLE_LOG_OPERATION / REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) | Snapshot restoration |
| LOAN_HISTORY_MAPPING / LOAN_OPERATION_HISTORY | Metadata and audit |
| TRN_BROKER | Transaction orchestration |

## Error Handling

Common loan lookup, missing/duplicate NEW_INFO, invalid detail, mapped-update and plan-control failures can prevent completion. JUSTDOIT marks transaction error and delegates to the common error helper. No explicit rollback in that routine independently establishes atomicity of the PEN delete/insert.

The later accrual code explicitly handles no matching stop row and multiple matches differently. Preserve the distinction between a successful stop transaction and a subsequent calculation error.

### Verification checklist

| Scenario | Evidence to obtain |
|---|---|
| Fixed PEN interval | Effective rate before, during and after stop |
| Existing INT and ALL rows | Forward preservation and penalty suppression by ALL |
| Empty PEN proposal | Removal of PEN only; retained ALL still applies |
| Overlapping PEN/PEN or PEN/ALL | Confirm save validation or later cardinality error |
| Shared end/start date | Verify inclusive boundary and overlap |
| Post-maturity date | Verify maturity-capped stop lookup |
| Detail flag N/Y/NULL | Compare ordinary and virtual configurations and tranche results |
| Non-PEN detail | Confirm read-only behavior and PEN-only DML |
| WOFF and tranche contracts | Confirm actual eligibility and accrual route |
| Existing accrued penalty | Confirm no unintended waiver or movement |
| Reversal | Restore full old snapshot and reconcile later accrual separately |

These are static findings and proposed QA scenarios, not confirmed production defects. Source basis: supplied 2204 controller, operation/voucher exports, field metadata, standalone ordinary accrual extract, LOAN_TRANCHE_API body and existing body-based LOAN_API reference. Deployed history mappings, region-level validation, actual virtual PEN account configurations, runtime accrual and rollback have not been independently verified. No runtime tests were performed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
