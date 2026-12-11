# INT_REDEMP — Interest forgiveness

[← 2204 — Operations](../README.md#operations)

*Faizlərin bağışlanması*

## Description

INT_REDEMP is a partially configured interest-forgiveness operation. Its intended business purpose is to waive an eligible existing interest obligation rather than to collect money from the customer, change the contractual interest rate or suspend future accrual.

**Implementation status: partially verified; disabled in the reviewed operation-list reference. Do not use as a standard manual workflow.** The 2204 definition enables amount entry, account allocation and a conditional ordinary-plan feature. However, the supplied voucher query is NULL, no matching template was identified, and the active controller has no dedicated interest-forgiveness posting or tranche execution branch.

A particularly important implementation gap is the ordinary-plan feature: UPDATE_PAYMENT_PLAN clears its temporary workspace but INT_REDEMP is absent from the existing-plan copy/alignment and new-plan generation lists. DO_NEW nevertheless applies the ordinary-plan replacement when that feature is active. A missing proposal can therefore expose the existing schedule to deletion if execution reaches that path. This is a static conditional risk, not an observed production incident.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Allocation](#allocation) · [Operation Process](#operation-process) · [Ordinary Plan Risk](#ordinary-plan-risk) · [Accounting](#accounting) · [Tranche and WOFF](#tranche-and-woff) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Verified behavior |
|---|---|
| Manual availability | Disabled in reviewed repository operation-list reference |
| Contract state | KDATE IS NULL; KR_STATUS IN (B,C) |
| Loan type | No explicit KREDIT_KHAT restriction in normal LOV |
| Account requirement | At least one open account with nonzero net balance and group INT, INT_TRS, OVD_INT or INT_VIRT |
| WOFF status | Exempt from common WOFF rejection |
| Tranche eligibility | No explicit tranche restriction in LOV; active execution dispatch unsupported |
| PYMT_INFO / TRN_AMOUNT | Y |
| KRD2204_2 / KRD2204_2_PYMT / OPEN_ALLOCATE | Y |
| PYMT_ACC | Not configured |
| KRD2204_1 | Conditional on absence of tranche information |
| PLAN_CONTROL / DELETE_CONTROL | Y |
| IS_EOD_OPER_YN | N |
| Voucher | No configured query or template |

Disabled status is inherited from the existing reviewed repository reference, not independently confirmed against a live APP_TRN_LIST. A row in LOAN_OPERATION_DESC alone does not establish operational availability or authorization.

The normal eligibility predicate is:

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
     and p.acc_type_group in ('INT','INT_TRS','OVD_INT','INT_VIRT')
)
~~~

The expression is a nonzero test, not a positive debt test. The existence of a qualifying account is not a complete waiver-eligibility check for every account in the allocation list. It also does not establish the maximum approved waiver or a specific accounting counterpart.

The common hash-delimited lookup transformation for existing records may relax normal predicates during review. Historical visibility does not imply current eligibility.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 13 |
| TRN_CALLER | 2204 |
| OPER_TYPE | INT_REDEMP |
| OPER_TYPE_NAME | Faizlərin bağışlanması |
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
      "KRD2204_1": "loan_report_api.get_loan_info(p_doc_no => :DOC_NO, p_field => 'WITH_TRANCHE_INFO') = 'N'",
      "KRD2204_2": "Y",
      "KRD2204_2_PYMT": "Y",
      "OPEN_ALLOCATE": "Y"
    }
  ]
}
~~~

NEW_INFO, NOT_ALLOCATED_TRN_AMOUNT, PYMT_ACC, KRD2204_7 and the dedicated rate, maturity and stop features are absent. The configuration does not define the GL expense/income reversal account or waiver authorization policy.

## Operation Fields

| Field | Role |
|---|---|
| DOC_NO / DESCRIPTION | Common required operation context |
| TRN_AMOUNT | Proposed total; required when feature active; read-only in manual allocation mode |
| ALLOCATE_TYPE | Common amount/account-allocation selector |
| KRD2204_2 | Proposed account details |
| KRD2204_2.BALANCE | Account balance context |
| KRD2204_2.PLAN_AMOUNT | Read-only scheduled amount |
| KRD2204_2.PYMT_AMOUNT | Editable in manual allocation mode 2 |
| Payment-account coordinates | Shared detail routing fields; header PYMT_ACC feature absent |
| KRD2204_1 | Conditional ordinary-plan detail |
| KRD2204_7 / TRANCHE_NO | No dedicated tranche detail/selection feature |

The supplied field metadata makes P3_TRN_AMOUNT read-only when NVL(ALLOCATE_TYPE,2) = 2. Detail PYMT_AMOUNT is read-only unless NVL(ALLOCATE_TYPE,1) = 2. These are common payment-oriented structures used by the partial operation profile; the field name PYMT_AMOUNT does not establish a customer payment or waiver accounting.

## Allocation

### 1. Distinguish loan selection from account allocation

SET_MULTI_ITEM uses the shared GENERATE_ALLOCATED_PAYMENT_LIST for the generic KRD2204_2 path, passing the selected document, actual operation code and requested amount. Because NOT_ALLOCATED_TRN_AMOUNT is absent, the request is not forcibly changed to zero by that feature.

The previous body-based [GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) reference establishes a second, independent eligibility mechanism:

- Nonzero absolute account balance and matching loan document.
- INT_REDEMP must be present in the account configuration's ALLOCATION_OPER_TYPE list.
- NVL(ALLOCATION_TYPE,'X') must not equal NONE.
- Allocation order is determined by KRD_PYM_ORDER.ORDER_NO for the contract's PYM_ORDER_TYPE.
- The routine resolves facility or partner payment-account coordinates and requires non-NULL values, even though this operation has no enabled PYMT_ACC header feature.

The account-group list in the loan LOV does not replace the allocation-operation configuration. The supplied operation-specific account allocation rows and live order values were not independently obtained. Do not assert that all four groups are allocatable or that only these four can appear in the actual generated list. The generic allocator does not reuse the exact LOV EXISTS predicate, including its open-account restriction.

### 2. Automatic allocation

The common allocator operates in two passes. In pass 1, BY_SCHEDULE accounts are limited to the due plan amount, while other eligible accounts use their outstanding available balance. Pass 2 uses remaining account balance for any unallocated request. Cumulative assignment above an account balance invokes the error helper. It returns all selected account records, including zero allocations.

The remaining-request variable subtracts the available capacity rather than the assigned amount; nonpositive subsequent allocations are ignored. There is no final full-allocation assertion in the allocator. See the linked reference for precise behavior.

SET_MULTI_ITEM rebuilds KRD2204_2 from the returned collection, sums allocated PYMT_AMOUNT (not full BALANCE for this operation) and, when NOT_ALLOCATED_TRN_AMOUNT is inactive, replaces TRN_AMOUNT if it differs. Thus a request above allocatable capacity can be reduced to the allocated sum during proposal preparation, rather than proving that the original request was accepted in full.

### 3. Manual allocation

For the KRD2204_2_CRT_BTN event, the controller sums NVL(PYMT_AMOUNT,0) from nondeleted KRD2204_2 collection rows and sets TRN_AMOUNT to the result. The event also derives a main-principal schedule indicator, but the following explicit HAS_SCHEDULE_UPD_TYPE/SCHEDULE_UPD_TYPE handling is restricted to PAYMENT, LP_PAYMENT, WOFF_PAYMENT and CLOSE. INT_REDEMP is absent.

This sum is not a waiver-specific server-side assertion that every row is interest-only, positive, within balance or authorized. The reviewed VALIDATE_ROW has no dedicated INT_REDEMP amount or allocation check. Other detail validations may still enforce these requirements. Do not use the generic collection event as evidence that unrestricted manual amounts can be committed.

### 4. Illustrative calculation

Assume a hypothetical valid allocation configuration with four eligible accounts, equal currency, capacities equal to balance, and priority OVD_INT, INT, INT_TRS, INT_VIRT. These priorities are assumptions, not the deployed order.

| Account group | Balance (AZN) | Allocation for 250 AZN |
|---|---:|---:|
| OVD_INT | 150 | 150 |
| INT | 300 | 100 |
| INT_TRS | 80 | 0 |
| INT_VIRT | 120 | 0 |
| Total | 650 | 250 |

For a requested 800 AZN, total allocatable capacity would be 650 AZN under these assumptions. The generic allocator can return a partial allocation, and the screen can adjust the total to 650 AZN. This example shows preparation only. It does not demonstrate any waiver posting, balance reduction or actual allocation priority.

## Operation Process

The following is a conditional source trace, not an approved end-to-end workflow. The initiating route for the disabled operation has not been established.

~~~mermaid
flowchart TD
    A["Configured loan lookup and allocation features"] --> B["Generic allocation / manual proposal"]
    B --> C["UPDATE_PAYMENT_PLAN: ordinary feature gate"]
    C --> D["INT_REDEMP absent from copy and generation lists"]
    D --> E["Potential empty plan proposal"]
    E -.-> F["Unverified registration and authorized execution"]
    F --> G["JUSTDOIT validation"]
    G --> H["DO_NEW"]
    H --> I{"Tranche-enabled?"}
    I -->|Yes| J["Unsupported-operation error"]
    I -->|No| K["Snapshot and apply saved ordinary plan"]
    K --> L["Finalize mapped metadata"]
    L --> M["BOOK_NEW: conditional plan control"]
    M --> N["History and finalization; waiver posting unverified"]
~~~

VALIDATE_ROW counts loan lookup records and requires matching LOAN_PORTFOLIO_LITE context. The common written-off exception list includes INT_REDEMP. The explicit positive amount check applies to TRANCHE; the explicit schedule-update-type whitelist applies to PAYMENT/LP_PAYMENT, not to this code.

For P_REQUEST = VALIDATE, JUSTDOIT conditionally calls CREATE_JOURNAL_ENTRIES with CREATE when BOBACCOUNTING context is not E, invokes the common collateral helper and requests FORMCLOSE. A NULL voucher query skips configured voucher processing. This pass does not establish forgiveness of interest.

On I/U dispatch, DO_NEW precedes BOOK_NEW for INT_REDEMP. It initializes current loan context, clears mapped-update state and stages LAST_CALC_ACCESS_DATE as business date minus one when the old value is non-NULL. No NEW_INFO feature is configured, so the dedicated proposed-rate/maturity/schedule metadata blocks are not active.

The common account creation service and finalization can run subject to configuration. Their presence is not evidence of an interest-waiver journal or approved reduction in account balances.

## Ordinary Plan Risk

### 1. Preparation does not copy or regenerate the plan

The generic amount, schedule and account-detail button events can call UPDATE_PAYMENT_PLAN. The procedure enters its plan block when KRD2204_1 is active for the loan.

The directly reviewed controller (approximately lines 1477–1506) deletes LOAN_TEMPORARY_PAYMENT_PLAN and initializes remaining principal/interest from the account-detail projection. However:

- The WOFF/UN_WOFF conversion branch does not include INT_REDEMP.
- The explicit copy/alignment list (around lines 1629–1680) includes PAYMENT, LP_PAYMENT, CLOSE, TRANCHE, WOFF_PAYMENT, DEL_FROM_NPL, UPD_SCHEDULE, STOP_INT, CHANGE_INT and CHANGE_END_DATE, but not INT_REDEMP.
- The regeneration condition (around lines 1754–1760) likewise excludes INT_REDEMP.
- The alternative payment update types 3/4 and payable-balance close checks are limited to other operations.

Thus for this operation no matching branch repopulates the cleared temporary schedule before the generic output. The ordinary account balance calculation is not itself plan generation.

### 2. Generic output is still reached

| Caller | Output when the temporary proposal is empty |
|---|---|
| APEX | Generic KRD2204_1 transfer reads zero temporary rows; verify collection replacement semantics |
| SS / OAPI | Insert SELECT writes zero new proposal rows |
| DIRECT | Generic direct branch deletes existing plan and inserts zero rows, if reached with ordinary loan |

The DIRECT path is an especially important review point because it does not require the normal DO_NEW snapshot path to perform its direct delete. This is not an instruction to invoke the method; execution authorization and transaction outcome are unverified.

### 3. DO_NEW applies persisted rows regardless of their count

When KRD2204_1 is active, DO_NEW calls TABLE_LOG_OPERATION with LOGGING for LOAN_PAYMENT_PLAN and then performs the common replacement:

~~~sql
delete loan_payment_plan a
 where a.doc_no = l.doc_no;

-- Insert nondeleted proposal rows from SS_KRD2204_1_LOG
-- using TX_FID = L.TX_FID.

select max(pp.plan_date)
  into l_shce_end_date
  from loan_payment_plan pp
 where pp.doc_no = l.doc_no;

loan_api.add_column_update('LOAN_END_DATE_O',
                           G_KOP.Bitme_Tar,
                           l_shce_end_date);
~~~

The insert does not independently filter by DOC_NO, FK_ID or VALID, and no explicit nonempty-proposal guard is visible between the delete and insert. It uses persisted rows, which may be empty, stale or supplied by an alternative caller. An empty proposal produces no inserted rows and MAX(PLAN_DATE) returns NULL. The mapped plan maturity can consequently be staged as NULL.

Example: assume an ordinary loan has 24 existing plan rows, the temporary workspace is cleared, no matching branch creates new rows and no persisted proposal exists. If the controller reaches the replacement block, the immediate DML result is 0 plan rows and a NULL maximum date. This is not a statement that the transaction will commit. Plan control, constraints or framework rollback may prevent the result from persisting.

### 4. Plan control is not a preparation safeguard

BOOK_NEW conditionally requests POST if journal rows already exist and accounting context permits. With PLAN_CONTROL = Y and caller APEX/SS it invokes [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) after DO_NEW. The documented routine checks exemptions and delegates to GET_PLAN_ERROR. It is not a dedicated nonempty-proposal check before the plan delete. A successful final transaction or history entry would not, by itself, prove a correct waiver or preserved schedule.

The existing ordinary plan and associated maturity must be protected in a verified implementation before enabling this operation. This review makes no controller or configuration changes.

## Accounting

| Parameter | Verified value |
|---|---|
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| Voucher templates | 0 in supplied export |
| Debit account | Not established |
| Credit account | Not established |
| Waiver amount posting | Not established |

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips its entire configured voucher branch when VOUCHER_QUERY is NULL, including its expense-only check. Both the validation CREATE request and conditional BOOK_NEW POST request use this service.

No dedicated interest-forgiveness DML or direct accounting path for INT_REDEMP was found in the reviewed controller. Do not borrow debit/credit mappings from PAYMENT, WOFF_PAYMENT, STOP_INT or another operation. The waiver counterpart, treatment of accrued vs virtual interest, currency conversion, expense recognition and approval conditions require source and accounting confirmation.

Business intent differs from verified effect: a 250 AZN approved waiver would be expected to reduce the corresponding eligible obligation if posted correctly, but the observed 250 AZN allocation is not evidence of that reduction. No customer debit, expense account or journal direction can be assigned from the supplied configuration.

The shared CREATE_LOAN_HISTORY and applicable overdue correction can run as part of JUSTDOIT. History metadata or plan change is not proof of financial forgiveness. The operation does not update rate or stop-interval settings; no special mechanism suspending future accrual is established.

No explicit INT_REDEMP branch was found in the reviewed OAPI_LOAN.LOAN_OPERATION body. Other external callers were not exhaustively established.

## Tranche and WOFF

The normal LOV has no WITH_TRANCHE_INFO_YN restriction. However, when G_KTD.WITH_TRANCHE_INFO_YN = Y the active DO_NEW dispatch includes only explicitly supported payment/rate operations and a separate no-action list. INT_REDEMP is absent from both. It reaches the error helper:

~~~sql
r('Not declared operation [' || l.OPER_TYPE ||
  ']. {with_tranche_info_yn=Y}');
~~~

The reviewed tranche body contains no explicit INT_REDEMP occurrence. This does not rule out a separately named alternate workflow, but no supported tranche forgiveness route has been established.

WOFF status is exempt from the common controller rejection. The loan must still have an open nonzero account matching the four configured groups. The actual NPL account-to-group mapping and allocation eligibility require separate confirmation; no equivalence between NPL account codes and eligible groups is assumed.

| Mechanism | INT_REDEMP | STOP_INT | CHANGE_INT |
|---|---|---|---|
| Intended business action | Forgive existing interest | Restrict future calculation | Change rate settings |
| Account amount allocation | Configured | Account context | No dedicated amount feature |
| Rate / stop metadata | Not enabled | Stop table | Rate and flow table |
| Ordinary plan feature | Conditional, preparation gap | Conditional | Conditional |
| Tranche dispatch | Unsupported | Unsupported | Supported service call |
| Dedicated voucher | None | None | None |

See [PEN_REDEMP](pen-redemp.md) for the related penalty-forgiveness profile, which requires separate review.

## Reversal

DELETE_CONTROL = Y requests deletion-sequence control. The ordinary deletion path invokes DO_ERASE and BOOK_ERASE; [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) restores recorded OLD metadata and table snapshots and processes qualifying linked transactions.

If the ordinary replacement was reached and a valid snapshot was created, the expected restoration covers the previous plan and plan-end/calculation marker metadata. For a tranche-enabled deletion the controller can also invoke the common tranche deletion service. That does not establish any forward tranche effect.

The snapshot mechanism cannot establish reversal of a financial waiver whose original accounting is unverified. A direct plan replacement, transaction failure or later intervening transaction requires separate restoration and atomicity evidence.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM | Amount/allocation proposal |
| KRD2204_0_API.UPDATE_PAYMENT_PLAN | Conditional plan preparation with operation gap |
| KRD2204_0_API.DO_NEW / BOOK_NEW / DO_ERASE | Apply, control and restore |
| LOAN_OPERATION_DESC / LOAN_REPORT_API | Operation feature and eligibility resolution |
| CS_ACCOUNT / LOAN_ACC_TYPES_PR / KRD_PYM_ORDER | Eligible accounts and allocation order |
| KRD_TEKLIF_DETAY / KRD_TESIS | Contract and payment-routing context |
| KRD2204_2 / SS_KRD2204_2_LOG | Proposed account detail |
| LOAN_TEMPORARY_PAYMENT_PLAN / SS_KRD2204_1_LOG | Temporary and saved plan proposal |
| LOAN_PAYMENT_PLAN / KRD_ODEME_PLAN | Existing plan and maturity |
| [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Generic allocation |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Configured journal dispatch |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Conditional plan check |
| LOAN_HISTORY_MAPPING / LOAN_OPERATION_HISTORY | Mapped metadata and history |
| TRN_BROKER | Transaction workflow |

## Error Handling

The common controller may reject invalid loan lookup cardinality, missing portfolio context, allocation errors, unsupported tranche dispatch, mapping or plan-control failures. JUSTDOIT marks a transaction error and delegates to the common error helper; explicit atomic rollback is not established by this routine alone.

### Verification checklist

| Scenario | Evidence required |
|---|---|
| Availability and approval | Deployed operation list, authorized waiver workflow and business approval rules |
| Eligible interest groups | Actual allocation-operation configuration and priority, NPL/virtual mapping |
| Negative, zero, excess request | Confirm input validation, partial allocation and total reconciliation |
| Manual allocation | Reject unrelated accounts and amounts exceeding eligible balance |
| Ordinary plan preparation | Preserve existing paid/unpaid rows; prevent empty/stale proposal replacement |
| APEX / SS / OAPI / DIRECT | Verify caller-specific output, snapshot and transactional safeguards |
| Tranche loan | Verify lookup/dispatch mismatch and approved alternate mechanism if any |
| WOFF loan | Verify eligible groups and appropriate accounting |
| Full/partial waiver | Trace actual interest balances, exact debit/credit entries, currency and approval |
| Subsequent calculation | Verify schedule, outstanding interest and future accrual |
| Deletion | Restore plan, metadata and actual journals if posting is implemented |

These are static findings and QA hypotheses, not confirmed production defects. Source basis: supplied operation and voucher exports, KRD2204_0_API controller, field metadata, reviewed tranche and OAPI bodies and previous body-based LOAN_API reference. Manual disabled status is inherited from the existing operation-list documentation. Actual allocation configuration, waiver journal counterpart, authorization, plan collection semantics, physical mappings and runtime rollback remain unverified. No runtime test or production configuration change was performed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
