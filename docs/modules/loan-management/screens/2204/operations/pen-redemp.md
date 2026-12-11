# PEN_REDEMP — Penalty forgiveness

[← 2204 — Operations](../README.md#operations)

*Cərimələrin bağışlanması*

## Description

PEN_REDEMP is a partially configured operation intended to waive an existing eligible penalty obligation. It is distinct from [CHANGE_PEN_INT](change-pen-int.md), which changes rate settings, and [STOP_PEN_INT](stop-pen-int.md), which changes future calculation suspension intervals.

**Implementation status: partially verified; disabled in the reviewed operation-list reference.** Amount entry and automatic/manual account allocation are configured. The supplied voucher query is NULL, no matching template was found, and no dedicated penalty-forgiveness posting is established by the reviewed active controller.

Unlike [INT_REDEMP](int-redemp.md), PEN_REDEMP does not configure KRD2204_1. Therefore the empty ordinary-plan replacement risk identified for INT_REDEMP is not present through that feature in the supplied PEN_REDEMP profile. Neither operation has an established active tranche execution route.

Do not treat a successful allocation, plan-control result or operation history as proof that a penalty balance has been forgiven.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Allocation](#allocation) · [Operation Process](#operation-process) · [Plan Behavior](#plan-behavior) · [Accounting](#accounting) · [Tranche and WOFF](#tranche-and-woff) · [Related Operations](#related-operations) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Verified behavior |
|---|---|
| Manual availability | Disabled in reviewed repository operation-list reference |
| Contract state | KDATE IS NULL; KR_STATUS IN (B,C) |
| Loan type | No explicit KREDIT_KHAT restriction in normal LOV |
| Account requirement | At least one open account with nonzero net balance in PEN group |
| Written-off status | Exempt from common WOFF rejection |
| Tranche eligibility | Not excluded by LOV; unsupported in active DO_NEW dispatch |
| PYMT_INFO / TRN_AMOUNT | Y |
| KRD2204_2 / KRD2204_2_PYMT / OPEN_ALLOCATE | Y |
| PYMT_ACC / NOT_ALLOCATED_TRN_AMOUNT | Not configured |
| NEW_INFO / KRD2204_1 / KRD2204_7 | Not configured |
| PLAN_CONTROL / DELETE_CONTROL | Y |
| IS_EOD_OPER_YN | N |
| Voucher | No configured query or template |

Disabled status is inherited from the previous repository operation-list documentation, not independently confirmed against live APP_TRN_LIST. LOAN_OPERATION_DESC alone does not establish menu availability or authority to waive debt.

The normal loan lookup uses:

~~~sql
and x.kdate is null
and x.kr_status in ('B','C')
and exists (
  select null
    from cs_account c, loan_acc_types_pr p
   where c.loan_doc_no = x.sened_no
     and c.acc_closed_date is null
     and nvl(c.debit,0) + nvl(c.daily_debit,0)
         - nvl(c.credit,0) - nvl(c.daily_credit,0) <> 0
     and c.acc_type = p.acc_type
     and p.acc_type_group in ('PEN')
)
~~~

The nonzero balance test admits either sign; it does not distinguish a collectible debt from an abnormal opposite-sign balance. The group code is obtained from LOAN_ACC_TYPES_PR rather than requiring CS_ACCOUNT.ACC_TYPE itself to equal PEN. A matching account proves only loan-selection eligibility, not the approved waiver amount or eligible account set for allocation.

Hash-delimited predicates in the lookup may be transformed by the common review-state logic. Historical transaction visibility is not evidence of present execution eligibility.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 14 |
| TRN_CALLER | 2204 |
| OPER_TYPE | PEN_REDEMP |
| OPER_TYPE_NAME | Cərimələrin bağışlanması |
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
      "PYMT_INFO": "Y",
      "TRN_AMOUNT": "Y",
      "KRD2204_2": "Y",
      "KRD2204_2_PYMT": "Y",
      "OPEN_ALLOCATE": "Y"
    }
  ]
}
~~~

No dedicated counter-account, interest/penalty rate update, stop-period, ordinary-plan or tranche feature is present. In particular, CAN_UPD_PEN and CAN_UPD_STOP_PEN are distinct features and neither is enabled.

## Operation Fields

| Field | Role |
|---|---|
| DOC_NO / DESCRIPTION | Common required operation context |
| TRN_AMOUNT | Proposed total; required when feature active |
| ALLOCATE_TYPE | Automatic (1) or manual (2) allocation mode |
| KRD2204_2.BALANCE | Existing account balance context |
| KRD2204_2.PLAN_AMOUNT | Read-only plan amount |
| KRD2204_2.PYMT_AMOUNT | Editable in manual allocation mode |
| KRD2204_2.PYMT_BRANCH_NO / PYMT_CUSTOMER_NO / PYMT_ACCOUNT_NO | Shared routing context, read-only in supplied detail metadata |
| PYMT_ACC | Header payment-account feature disabled by absence |
| KRD2204_1 / KRD2204_7 | No configured plan/tranche proposal feature |

The supplied field metadata makes P3_TRN_AMOUNT read-only in allocation mode 2 and PYMT_AMOUNT read-only unless allocation mode is 2. The use of common payment field names is not evidence of an actual customer payment or approved financial waiver. For common screen actions see the [User Guide](../user-guide.md), but this reference does not authorize a disabled operation.

## Allocation

### 1. Account selection is independent of the loan LOV

SET_MULTI_ITEM uses the generic amount-event path for PEN_REDEMP, rather than the dedicated tranche allocator. When the amount event is processed in automatic allocation mode 1 and KRD2204_2 is active, it calls LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST with the actual operation code and requested amount. Because NOT_ALLOCATED_TRN_AMOUNT is absent, the request is not forced to zero.

The directly reviewed LOAN_API body (lines 6388–6536) establishes the independent allocation predicates:

~~~sql
and exists (
  select null
    from in_list(p.allocation_oper_type)
   where column_value = p_oper_type
)
and cs.acc_type = o.param_id(+)
and o.type_id(+) = k.pym_order_type
and nvl(o.allocation_type, 'X') != 'NONE'
and abs(nvl(cs.daily_credit,0) - nvl(cs.daily_debit,0)
      + nvl(cs.credit,0) - nvl(cs.debit,0)) != 0
and cs.loan_doc_no = p_doc_no
order by o.order_no
~~~

The account-specific ALLOCATION_OPER_TYPE must include PEN_REDEMP. The shared cursor does not repeat the PEN group or open-account predicate from the loan LOV. Actual allocation rows, account mappings and order values have not been obtained; it cannot be asserted that every PEN account is eligible or that every configured allocation account belongs to PEN. Verify the operation-specific account configuration and reject unrelated accounts.

The allocator computes absolute balance, which loses the sign of the net ledger position. A nonzero opposite-sign balance requires business validation before any debt reduction. The allocator does not establish this sign-sensitive waiver rule.

The routine also resolves facility payment coordinates from ODENIS_* or partner payment coordinates according to IS_PARTNER_PYMT_YN and invokes the error helper if any are NULL. This requirement exists despite the absent header PYMT_ACC feature. These coordinates are allocation context, not a verified debit source for penalty forgiveness.

### 2. Automatic amount distribution

See [GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) for the full algorithm. The reviewed source accepts a nonnegative request (NULL becomes zero), uses configured order, and processes up to two passes:

| Pass | BY_SCHEDULE account | Other allocation type |
|---|---|---|
| 1 | Due amount from GET_PLAN_PAYMENT_AMOUNT | Remaining account balance |
| 2 | Remaining account balance | Remaining account balance |

For positive capacity, the candidate assignment is the lesser of remaining request and capacity. The code subtracts capacity, not the assigned amount, from the remaining request. Nonpositive assignments are ignored. It checks that each cumulative allocated amount does not exceed the account's balance. Zero requests return debt-information rows with no positive allocation. Negative requests invoke the error helper. There is no final assertion that the full request was allocated.

The controller rebuilds KRD2204_2 from the returned collection, sums the allocated PYMT_AMOUNT values, and adjusts TRN_AMOUNT to that sum when it differs. This applies because NOT_ALLOCATED_TRN_AMOUNT is inactive. A larger request can therefore become a smaller proposal, rather than demonstrating acceptance or full forgiveness.

### 3. Manual allocation

For KRD2204_2_CRT_BTN the controller sums NVL(PYMT_AMOUNT,0) across nondeleted collection rows and writes the resulting TRN_AMOUNT. This event does not establish a penalty-specific server-side positive-amount, per-account balance, sign or approval assertion.

The generic event derives a principal schedule-update flag based on MAIN/NPL_MAIN rows, but the subsequent explicit schedule-update flag handling is restricted to PAYMENT, LP_PAYMENT, WOFF_PAYMENT and CLOSE. PEN_REDEMP is absent. Principal amounts appearing in a penalty-only proposal should be treated as a configuration/validation issue, not a supported waiver capability.

The shared [ADD_PAYMENT_DETAILS](../../../loan-api/api-reference.md#add-payment-details) procedure has independent validation for explicit payment lists, but no dedicated call for PEN_REDEMP has been established in the manual button path. Do not assign that procedure's checks to this event without caller evidence.

### 4. Illustrative allocation

Assume two eligible PEN-group accounts in the same currency, with non-schedule capacities equal to their balances and the first account prioritized. The actual account codes and priority are deliberately not assumed.

| Requested amount (AZN) | Account A (balance 120) | Account B (balance 80) | Allocated total | Unallocated |
|---:|---:|---:|---:|---:|
| 50 | 50 | 0 | 50 | 0 |
| 150 | 120 | 30 | 150 | 0 |
| 200 | 120 | 80 | 200 | 0 |
| 250 | 120 | 80 | 200 | 50 |

For the last request, the generic controller can set TRN_AMOUNT to 200. An actual approved 150 AZN waiver would leave 50 AZN of the original 200 AZN obligation only if corresponding accounting were correctly executed. This is a hypothetical allocation example; no balance movement, posting or waiver approval has been established.

## Operation Process

The following is a conditional code trace, not an approved end-to-end workflow.

~~~mermaid
flowchart TD
    A["Configured loan selection: nonzero open PEN-group account"] --> B["Generic automatic / manual amount proposal"]
    B --> C["Save account detail; actual registration route unverified"]
    C -.-> D["JUSTDOIT validation and authorized dispatch"]
    D --> E["DO_NEW: current loan context and calculation marker"]
    E --> F{"Tranche-enabled?"}
    F -->|Yes| G["Unsupported-operation error"]
    F -->|No| H["No ordinary-plan replacement; shared account and metadata services"]
    H --> I["BOOK_NEW: applicable plan control"]
    I --> J["History and finalization"]
    J -.-> K["Actual penalty-forgiveness posting unverified"]
~~~

VALIDATE_ROW checks the configured loan lookup cardinality and fetches LOAN_PORTFOLIO_LITE. The explicit positive amount check for TRANCHE and schedule-update whitelist for PAYMENT/LP_PAYMENT do not apply to PEN_REDEMP. WOFF is explicitly exempt. No dedicated PEN_REDEMP total-versus-detail, amount-limit or business-approval assertion was identified in that routine; other validation can exist.

In validation-only mode JUSTDOIT conditionally calls CREATE_JOURNAL_ENTRIES with CREATE when BOBACCOUNTING is not E, invokes the common collateral helper and requests FORMCLOSE. The NULL voucher query skips configured journal creation. No specific collateral effect is established.

On I/U execution DO_NEW precedes BOOK_NEW. DO_NEW clears shared additional-data state, loads header and initializes current loan context. NEW_INFO is inactive, so the proposed-rate/maturity/schedule metadata is not loaded through that feature. When LAST_CALC_ACCESS_DATE is non-NULL the controller stages the logical date minus one. This is a calculation marker, not a direct change to accrued penalties.

The ordinary path can call the shared CREATE_ACCOUNT with operation code, then register additional information and finalize mapped changes. Creation of accounts depends on configuration, not proof of financial forgiveness. The common history and applicable overdue-correction paths can run later.

## Plan Behavior

PEN_REDEMP and INT_REDEMP differ materially at the ordinary-plan feature boundary:

| Stage | PEN_REDEMP | INT_REDEMP |
|---|---|---|
| KRD2204_1 configuration | Absent | Conditional on no tranche information |
| UPDATE_PAYMENT_PLAN | Feature block not entered | Can enter and clear temporary rows |
| Explicit copy / generation lists | Not included | Not included |
| DO_NEW plan replacement | Feature block not entered | Can replace with saved proposal |
| LOAN_END_DATE_O from MAX(PLAN_DATE) | Not staged by plan block | Can be staged, including NULL if empty |
| PLAN_CONTROL | Y | Y |

The common amount/manual events can invoke UPDATE_PAYMENT_PLAN, but its preparation block is conditional on KRD2204_1. Under the supplied PEN_REDEMP configuration it does not clear or rebuild the ordinary plan in that block. DO_NEW also checks this feature before snapshot, delete, insert and MAX date staging. Consequently the direct empty-plan replacement identified for INT_REDEMP does not follow from this PEN_REDEMP configuration.

This is a feature-dependent conclusion, not a guarantee that no shared service could ever modify a plan. Changes to feature configuration, an alternative caller or an external process need separate review.

BOOK_NEW invokes [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) when PLAN_CONTROL = Y and caller is APEX or SS. The control may apply configured exemptions and delegates to GET_PLAN_ERROR. Checking a plan is not equivalent to regenerating it or confirming penalty accounting.

## Accounting

| Parameter | Verified value |
|---|---|
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| Voucher templates | 0 in supplied export |
| Debit account | Not established |
| Credit account | Not established |
| Actual waiver journal | Not established |

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips its configured voucher-processing branch when VOUCHER_QUERY is NULL, including the expense-only path. BOOK_NEW conditionally requests POST when existing journal lines are present and accounting context permits; that call still uses the same operation definition.

No dedicated PEN_REDEMP posting or penalty-balance DML was found in the supplied active controller. A debit to an expense account or reversal of previously recognized income might be a business accounting design, but neither may be asserted as the implemented mapping. The distinction between accrued, overdue, off-balance and virtual penalties must be validated with the actual account and journal definitions.

PEN_REDEMP does not enable scalar-rate or stop-interval update blocks. An approved waiver of existing penalty debt would not inherently suspend subsequent penalty accrual. The ordinary and tranche calculation services described in [STOP_PEN_INT](stop-pen-int.md) continue to depend on their own eligibility, rates, intervals, flags and amount bases. The calculation marker reset alone does not establish cancellation of prior accrual.

No explicit PEN_REDEMP branch was found in the reviewed OAPI_LOAN.LOAN_OPERATION or LOAN_TRANCHE_API bodies. Other integrations and accounting-context-specific mechanisms are not exhaustively established.

## Tranche and WOFF

The normal loan lookup contains no WITH_TRANCHE_INFO_YN restriction. The generic amount event is not one of the dedicated tranche allocation operations. The active DO_NEW tranche dispatch includes neither PEN_REDEMP in the tranche-service list nor in the no-action list. If a tranche-enabled document reaches that dispatch, the controller invokes:

~~~sql
r('Not declared operation [' || l.OPER_TYPE ||
  ']. {with_tranche_info_yn=Y}');
~~~

This is distinct from STOP_PEN_INT and CHANGE_PEN_INT, which are in the explicit no-action list. A generic allocation result on a tranche-enabled contract is not evidence of executable tranche penalty forgiveness.

WOFF contracts are exempt from the common controller rejection, but still require a qualifying open nonzero PEN-group account. Verify the actual NPL penalty account mapping, allocation operation list, sign and accounting treatment; do not infer eligibility from the WOFF exception alone.

## Related Operations

| Mechanism | PEN_REDEMP | INT_REDEMP | STOP_PEN_INT | CHANGE_PEN_INT |
|---|---|---|---|---|
| Business intent | Forgive penalty | Forgive interest | Suspend penalty accrual | Change penalty rate |
| Loan lookup account group | PEN | INT / INT_TRS / OVD_INT / INT_VIRT | No nonzero-group requirement | No nonzero-group requirement |
| Automatic/manual amount proposal | Configured | Configured | Not configured | Not configured |
| Ordinary plan feature | Absent | Conditional, preparation gap | Absent | Absent |
| Stop intervals | Not changed by dedicated block | Not changed | PEN replacement | Not changed |
| Scalar rates and floating periods | Not changed by dedicated block | Not changed | Not changed | Shared rate block |
| Tranche dispatch | Unsupported | Unsupported | No-action | No-action |
| Dedicated voucher | None | None | None | None |

The two redemption operations are documented as partial profiles; the stop and rate operations must not be represented as substitutes for a verified waiver.

## Reversal

DELETE_CONTROL = Y requests chronological deletion control. DO_ERASE and BOOK_ERASE follow the common deletion path; [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) restores recorded OLD metadata and snapshots and requests deletion of qualifying linked operations. There is no ordinary-plan snapshot created by the disabled plan feature in the forward PEN_REDEMP path.

The expected metadata restoration includes the prior calculation-access marker if it was changed. The common tranche deletion call can be reached for tranche-enabled loans, but this does not establish any forward tranche effect. No financial waiver reversal can be verified without the original accounting path, journal entries and applicable transaction controls.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM | Amount proposal and account detail |
| KRD2204_0_API.UPDATE_PAYMENT_PLAN | Shared method, plan feature inactive |
| KRD2204_0_API.VALIDATE_ROW / DO_NEW / BOOK_NEW / DO_ERASE | Common transaction lifecycle |
| LOAN_OPERATION_DESC / LOAN_REPORT_API | Feature and eligibility resolution |
| CS_ACCOUNT / LOAN_ACC_TYPES_PR / KRD_PYM_ORDER | Balance, group and allocation configuration |
| KRD_TEKLIF_DETAY / KRD_TESIS | Loan and routing context |
| APEX_KRD2204_2_COLL_V / SS_KRD2204_2_LOG | Proposed account detail |
| LOAN_PAYMENT_PLAN | Existing schedule; no configured replacement |
| LOAN_HISTORY_MAPPING / LOAN_OPERATION_HISTORY | Metadata and history |
| LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST | Generic allocation |
| LOAN_API.CREATE_JOURNAL_ENTRIES | Configured journal processing |
| LOAN_API.DO_PLAN_CONTROL / REVERSE_UPDATE | Plan control and restoration |
| TRN_BROKER | Transaction framework |

## Error Handling

Common lookup cardinality, missing loan context, negative automatic request, missing allocation configuration, missing routing, excessive per-account allocation, unsupported tranche dispatch, mapped-update errors and plan-control failures can prevent completion. JUSTDOIT marks transaction error and delegates to the shared error helper. Atomic rollback and approval enforcement are not independently established by this routine.

### Verification checklist

| Scenario | Evidence required |
|---|---|
| Operation availability | Deployed APP_TRN_LIST status and approved waiver authorization |
| PEN group vs allocation list | Actual account configuration, exclusions and priority |
| Opposite-sign balance | Reject non-debt balances or establish correct treatment |
| Zero, negative, excessive request | Verify allocation, validation and total reconciliation |
| Manual amount | Confirm per-account limit, sign, operation eligibility and authorization |
| Missing payment coordinates | Verify allocation error or approved alternative context |
| Ordinary plan | Confirm existing rows and maturity remain unchanged |
| WOFF | Verify NPL penalty account mapping and financial treatment |
| Tranche-enabled loan | Confirm unsupported dispatch and identify approved alternative if any |
| Partial/full waiver | Verify exact debit/credit, amount, currency and actual balance |
| Later accrual | Check subsequent penalty calculation and unchanged stop/rate settings |
| Deletion | Verify original journal reversal and metadata restoration |

These are static findings and proposed QA scenarios, not confirmed production defects. Source basis: supplied operation and voucher exports, controller body, field metadata, directly reviewed LOAN_API allocation implementation, tranche/OAPI operation bodies and earlier body-based shared API documentation. Disabled status is inherited from the previous operation-list reference. Actual allocation configuration, waiver counterpart, complete validations, approved operational route, runtime accrual and transaction rollback remain unverified. No runtime tests were performed and no application or financial configuration was changed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
