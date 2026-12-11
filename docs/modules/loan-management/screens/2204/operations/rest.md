# REST — Loan restructuring

[← 2204 — Operations](../README.md#operations)

*Restrukturizasiya*

## Description

REST changes multiple conditions of an existing ordinary loan: repayment schedule, maturity, scalar and floating interest rates, penalty rates, and interest/penalty suspension periods. It combines features of [CHANGE_END_DATE](change-end-date.md), [UPD_SCHEDULE](upd-schedule.md), [CHANGE_INT](change-int.md) and [STOP_INT](stop-int.md).

The 2204 route is an existing-document metadata and plan replacement mechanism. No dedicated journal, new contract creation or principal/interest reclassification is established. The separate OAPI_LOAN REST_LOAN route registers a 2219 operation and may return a new contract number. Do not equate the two routes.

An important difference from ordinary schedule amendments is that REST is absent from the initial plan copy/alignment list but included in the generation list. Generation is gated by the OLD maturity, not the proposed maturity. This can affect paid history and expired-loan processing. The following is a static source review, not a runtime test.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Balance Calculation](#balance-calculation) · [Operation Process](#operation-process) · [Plan Preparation](#plan-preparation) · [Metadata Application](#metadata-application) · [Separate OAPI Path](#separate-oapi-path) · [Accounting](#accounting) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Contract status | KDATE IS NULL; KR_STATUS IN (B,C) |
| Loan type | No explicit KREDIT_KHAT filter |
| Tranche information | WITH_TRANCHE_INFO_YN = N |
| WOFF status | Rejected by common VALIDATE_ROW restriction |
| LOAN_INFO / NEW_INFO | Both Y |
| Ordinary plan | KRD2204_1 conditional on absence of tranche information |
| KRD2204_2 | Y |
| Schedule, rate, maturity, stop features | All six update flags Y |
| CAN_UPD_INT_SCHE | Not configured |
| Regeneration condition | Old G_KTD.BITME_TAR >= logical business date |
| PLAN_CONTROL / DELETE_CONTROL | Y |
| IS_EOD_OPER_YN | N |
| Voucher | No configured query or template |

The normal LOV does not require a positive balance, a future maturity or a particular product. Review-state processing can remove hash-delimited eligibility predicates for historical viewing; it is not new-operation authorization. No dedicated REST amount cap, approval authority or old/new terms reconciliation is visible in VALIDATE_ROW. Other field, detail and framework checks may apply.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 23 |
| TRN_CALLER | 2204 |
| OPER_TYPE | REST |
| OPER_TYPE_NAME | Restrukturizasiya |
| DELETE_CONTROL | Y |
| VOUCHER_QUERY / QUERY_RESULT_TYPE | NULL / NULL |
| IS_EOD_OPER_YN | N |
| PLAN_CONTROL | Y |
| Voucher templates | 0 in supplied export |

~~~json
{
  "APEX_CONDITIONS": [
    {
      "LOAN_INFO": "Y",
      "NEW_INFO": "Y",
      "KRD2204_1": "loan_report_api.get_loan_info(p_doc_no => :DOC_NO, p_field => 'WITH_TRANCHE_INFO') = 'N'",
      "KRD2204_2": "Y",
      "CAN_UPD_SCHE": "Y",
      "CAN_UPD_INT": "Y",
      "CAN_UPD_PEN": "Y",
      "CAN_UPD_END_DATE": "Y",
      "CAN_UPD_STOP_INT": "Y",
      "CAN_UPD_STOP_PEN": "Y"
    }
  ]
}
~~~

The supplied operation export lines 662–684 establish this profile. No dedicated TRN_AMOUNT, PYMT_ACC, OPEN_ALLOCATE, KRD2204_2_PYMT or KRD2204_7 feature is configured. The account-detail feature is not proof of a customer payment.

## Operation Fields

| Field | Behavior |
|---|---|
| DOC_NO / DESCRIPTION | Common transaction context |
| OFFER_AMOUNT_NEW / INT_AMOUNT_NEW | Calculated read-only principal and interest-related amounts |
| TRN_AMOUNT | Initialized TOTAL; no editable amount feature |
| TERMS_NEW / END_DATE_NEW | Proposed term and maturity editable through CAN_UPD_END_DATE |
| BEGIN_DATE_NEW | Initialized to logical business date |
| SCHEDULE_NO_NEW | Editable schedule type |
| MAIN_PYMT_DATE_NEW / INT_PYMT_DATE_NEW | Editable first-payment dates |
| PYMT_DAY_NEW / payment periods / grace periods | Conditional editability and required rules |
| INT_RATIO_NEW / PEN_INT_RATIO_NEW | Editable in fixed mode; read-only in floating mode |
| FLOW_RATE_NEW | Editable for this ordinary-loan feature profile |
| KRD2204_5 | Floating interval proposal |
| KRD2204_6 | Stop interval proposal |
| CALC_INT_IN_GRACE_NEW | Conditional according to schedule and grace capability |
| CALC_INT_IN_STOP_NEW | Header input; not a dedicated persisted metadata tag in this operation |
| SAME_ANNUITY_NEW | Initialized, but separate CAN_UPD_INT_SCHE edit feature absent |
| INT_CALC_TYPE_NEW / PRODUCT_CODE_NEW / CCY_ID_NEW | Existing context, not general amendment features |
| KRD2204_1 / KRD2204_2 | Proposed schedule and account details |

SET_MULTI_ITEM initializes current and proposed contexts, copies old flow/stop rows as LOAN_INFO and NEW_INFO as applicable, and initializes rate, grace and plan settings. With CAN_UPD_END_DATE active it sets BEGIN_DATE_NEW to GLBL.GETSYSDATE and TERMS_NEW to existing VADE. The term event computes END_DATE_NEW by ADD_MONTHS(BEGIN_DATE_NEW, TERMS_NEW) when its trigger condition is satisfied. This is not a calculation from the original contract date.

Existing first-payment dates are derived through GET_PYM_STARTDATE for old maturity >= logical date, otherwise initially set to old maturity. A changed schedule type loads configured periods and grace defaults from LOAN_SCHEDULE_TYPES. Review the final proposed dates and periods before generation. The controller does not explicitly stage a new VADE or SOZLESME_TAR in its maturity block.

## Balance Calculation

Because both NEW_INFO and CAN_UPD_SCHE are active and the code is not UPD_SCHEDULE, SET_MULTI_ITEM uses the broader account-group calculation:

| Proposed amount | Included groups |
|---|---|
| OFFER_AMOUNT_NEW | MAIN, MAIN_TRS, OVD_MAIN |
| INT_AMOUNT_NEW | INT, INT_TRS, OVD_INT, PEN |

Both sums join CS_ACCOUNT and LOAN_ACC_TYPES_PR, require HAS_PAYMENT_PLAN_YN = Y and sum the absolute net balance per account, including daily debit and credit. There is no explicit open-account or currency-conversion filter in these statements. INT_VIRT and LIM are not explicitly included. Configuration cardinality matters.

REST does not execute the special CAPITALIZATION assignment that adds interest to principal. The two proposed amounts remain distinct. The PEN group can contribute to remaining interest for schedule generation if it is plan-enabled; this does not move a penalty account balance to an interest account.

Separately the controller sets TRN_AMOUNT using [GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount) with TOTAL and no operation filter. TOTAL can include nonpayable accounts, including LIM, and is not a new loan principal or an approved restructuring amount.

### Example

Assume equal currency, valid unique configuration and the following eligible plan groups:

| Group | Balance (AZN) |
|---|---:|
| MAIN | 8,000 |
| OVD_MAIN | 1,000 |
| INT | 300 |
| OVD_INT | 150 |
| PEN | 50 |
| LIM | 2,000 |

The REST proposal gives OFFER_AMOUNT_NEW = 9,000, INT_AMOUNT_NEW = 500 and TOTAL header = 11,500, assuming LIM is included in TOTAL and no other balances. A hypothetical broader CAPITALIZATION proposal would give principal 9,500 and remaining interest zero, but its supplied feature profile is inactive. Neither calculation is a journal posting. See [CAPITALIZATION](capitalization.md).

## Operation Process

~~~mermaid
flowchart TD
    A["Select open ordinary loan"] --> B["Load current and proposed conditions"]
    B --> C["Review broad balance amounts, dates, rates and intervals"]
    C --> D["UPDATE_PAYMENT_PLAN: clear temporary plan"]
    D --> E{"Old maturity >= logical date?"}
    E -->|Yes| F["CREATE_SCHEDULE from proposed APEX parameters"]
    E -->|No| G["Generation skipped; potential empty proposal"]
    F --> H["Save metadata, interval and schedule details"]
    G --> H
    H --> I["JUSTDOIT validation and authorized execution"]
    I --> J["DO_NEW: stage metadata and replace interval tables"]
    J --> K["Snapshot and replace ordinary plan"]
    K --> L["Finalize mapped changes"]
    L --> M["BOOK_NEW: applicable plan control"]
    M --> N["History and finalization"]
~~~

VALIDATE_ROW checks configured lookup cardinality, retrieves LOAN_PORTFOLIO_LITE and rejects WOFF. In validation-only mode JUSTDOIT conditionally calls journal CREATE, invokes the common collateral helper and requests FORMCLOSE. It does not apply new terms.

For I/U execution DO_NEW precedes BOOK_NEW. NEW_INFO is selected from SS_KRD2204_4_LOG by TX_FID; exactly one row is required, without explicit DOC_NO or state predicate in the SELECT. The controller initializes loan context and clears shared additional-data state.

## Plan Preparation

### 1. Existing plan is not copied for REST

UPDATE_PAYMENT_PLAN checks KRD2204_1 and clears LOAN_TEMPORARY_PAYMENT_PLAN. It initially reads regular MAIN and INT balances less projected account-detail payments. REST is not in the explicit existing-plan copy/alignment list (controller lines 1629–1678). Nor is it in WOFF/UN_WOFF conversion. Hence the ordinary REST path does not copy paid/closed rows or run the normal alignment loop before generation.

REST is included in the subsequent generation list (lines 1751–1769), subject to OLD G_KTD.BITME_TAR >= L_DATE. A future proposed END_DATE_NEW does not satisfy that guard when the old maturity is already past. This differs from INT_REDEMP, which is absent from both lists; REST does have a generator when the old-date guard passes.

### 2. APEX and non-APEX input differences

For APEX, generation overwrites the initial amount variables with OFFER_AMOUNT_NEW and INT_AMOUNT_NEW, and consumes the proposed schedule type, dates, day, rate, interest convention, annuity, grace periods, payment periods, product and same-annuity setting. The generator begin date is local L_BEGIN_DATE initialized to logical date. The STOP_INT-specific INT_VIRT addition does not run for REST.

For non-APEX callers the alternate branch uses existing G_KTD/G_KOP schedule/rate context and the initially calculated regular MAIN/INT amounts, derives first payment dates and grace from existing plan data, and can read stored or staged intervals according to caller flags. It does not automatically consume the proposed broad APEX balances or proposed new maturity/rate. Compare caller-specific preparation with later metadata application.

APEX passes proposed floating-rate periods ending on/after logical date with start clipped to that date, and INT/ALL stop periods as date-only records. The detail CALC_INT_IN_STOP flag is not passed in those records. The APEX interval selection does not explicitly filter state; the persisted replacement does. Existing grace-related stop intervals can be derived from temporary plan rows, but REST has not copied the old plan into that workspace. See [STOP_INT](stop-int.md) for the separate virtual-interest and interval concerns.

### 3. Generated rows and persistence

[CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) receives RETURN_TYPE = NO_ZERO after ODEME_PLAN_TMP is cleared. The shared non-payment merge deletes temporary rows at/after a calculated cutoff, but it cannot preserve original paid rows that REST never copied. Generated MAIN and INT rows both use ANAPARA_ODE_TAR for PLAN_DATE, PAID_AMOUNT = 0 and IS_CLOSED = N.

APEX transfers temporary rows to KRD2204_1; SS/OAPI inserts saved detail by transaction; DIRECT performs direct delete/insert with a tranche guard. DIRECT is not equivalent to full DO_NEW history and metadata processing.

For an illustrative loan with 24 old plan rows, including 8 paid rows, a new 18-row proposal will not automatically include those 8 old rows via this generation branch. Prior history may exist in snapshots or other records, but preservation in active LOAN_PAYMENT_PLAN is not established.

If old maturity is before logical date, no generator runs and no ordinary copy branch repopulates the cleared temporary workspace. Generic output can consequently contain no rows. If an empty saved proposal reaches DO_NEW, the existing plan is deleted and MAX(PLAN_DATE) returns NULL. Runtime validation, plan control and rollback may prevent persistence; this is a conditional static risk.

## Metadata Application

### 1. Staged metadata

DO_NEW stages LAST_CALC_ACCESS_DATE as logical date minus one when its old value is non-NULL. The active feature blocks stage:

| Feature | Tags |
|---|---|
| CAN_UPD_SCHE | SCHEDULE_NO, SCHEDULE_NO_T, PYMT_DAY, MAIN_PYMT_DATE, INT_PYMT_DATE, MAIN_PYMT_PERIOD, INT_PYMT_PERIOD, MAIN_GRACE_PERIOD, INT_GRACE_PERIOD, SAME_ANNUITY |
| CAN_UPD_END_DATE | LOAN_END_DATE, LOAN_END_DATE_T, LOAN_END_DATE_O |
| CAN_UPD_INT / CAN_UPD_PEN | CALC_INT_IN_GRACE, FLOW_RATE, INT_RATIO, PEN_RATIO |

This is 17 distinct proposed tags plus the conditional calculation marker. OFFER_AMOUNT_NEW and INT_AMOUNT_NEW are generator inputs, not dedicated principal/interest metadata mutations in these blocks. Physical targets depend on LOAN_HISTORY_MAPPING. Read-only or missing values may still be staged; no general old-value-preserving NVL is applied by these calls.

### 2. Full interval replacement

The rate block snapshots LOAN_FLOW_RATIO_INFO, deletes all rows for the document and inserts nondeleted NEW_INFO from SS_KRD2204_5_LOG. Both rates are normalized from NULL to zero. It does not separately check FLOW_RATE_NEW before insertion.

CAN_UPD_STOP_INT takes precedence over CAN_UPD_STOP_PEN, so the controller snapshots and replaces all LOAN_STOP_RATIO_INFO rows from SS_KRD2204_6_LOG, not just PEN. The detail CALC_INT_IN_STOP is copied unchanged. Both inserts filter TX_FID and state/info type, not source DOC_NO. Missing or stale detail can affect the entire set. Validate gaps/overlaps and retained ALL/PEN intervals.

### 3. Apply ordinary plan and resolve duplicate maturity tag

DO_NEW snapshots LOAN_PAYMENT_PLAN, deletes document rows and inserts nondeleted SS_KRD2204_1_LOG rows by TX_FID, without explicit DOC_NO/FK_ID/VALID filtering or nonempty guard. It stages LOAN_END_DATE_O again using MAX(PLAN_DATE).

The directly reviewed LOAN_API.ADD_COLUMN_UPDATE body (lines 1657–1695) stores updates at G_COLUMN_UPDATES(L_RN * L_MAX + LHM.FID). For the same non-tranche tag and stable mapping the second call overwrites the first staged record. Thus the plan-header maturity ultimately uses MAX(PLAN_DATE), not necessarily LN.END_DATE_NEW.

Example: requested END_DATE_NEW = 31.12.2027; last generated plan date = 30.12.2027. Assuming correct mappings and successful execution, LOAN_END_DATE and LOAN_END_DATE_T receive 31 December; LOAN_END_DATE_O receives 30 December. Empty plan yields a proposed NULL for the latter. [FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) applies the staged differences and records OLD/NEW history.

REST is absent from supported tranche dispatch lists and raises the undeclared-operation error if a tranche-enabled loan reaches that branch. The normal LOV already excludes such loans.

## Separate OAPI Path

OAPI_LOAN.RESTRUCTURINGLOANALL calls INIT and LOAN_OPERATION with REST_LOAN. The common API validates input, retrieves CO_CONTRACT_LOANS_LITE and KRD_ODEME_PLAN, and for WOFF substitutes corresponding off-balance CUK/CUT and related fields in its working record. This does not establish approved WOFF eligibility.

The default operation code is 2. The active branch selects type 5 when interestAmountType = 1 and type 3 when interestAmountType = 2. For ordinary restructuring, interestAmountType = 3 (or other values if validation allows) retains code 2 and the separate calculated amounts:

~~~text
P = -CK_AMOUNT - CT_AMOUNT
I = -CKF_AMOUNT - CTA_AMOUNT - CTH_AMOUNT - CTVB_AMOUNT
    - CKFD_AMOUNT - CTHD_AMOUNT - CTC_AMOUNT
    - NVL(reverseOvdCalcIntAmount,0) - NVL(reversePenaltyAmount,0)
~~~

The formula assumes source signs; individual component terms are not NVL-normalized. For CK=-8000, CT=-1000, CKF=-300, CTA=-150, CTC=-50 and all other components zero, reversals 10 and 20 give P=9000 and I=470. For ordinary REST the working I is not added to P. Type 2 of interestAmountType instead yields P=9470 and I=0; type 1 retains P and sets I=0. These are API variable calculations, not ledger changes.

### Registration and schedule

APEX_KRD2219_0_API_P receives ISLEM_TIP=2 for ordinary restructuring, P_TEKLIF_TUTAR=P, requested schedule type, interest rate, endDate and paymentStartDate for both first-payment dates, existing plan periods, and requested grace defaulted to zero. P_VADE is zero. It passes old balance fields, absolute total balance P_QALIQ_CEMI and old contract settings separately.

APEX_KRD2219_0X_API_P records requested reversals (P_REVERSE_CERIME and P_REVERSE_TKH), requested/previous restructure type and contract references. The API reads loanSchedules JSON, orders by converted paymentDate and registers principal, interest and remaining principal through APEX_KRD2219_1_API_P. Both principal and interest dates are the supplied paymentDate. The visible loop does not independently reconcile principal/interest sums with the header. In this REST_LOAN branch the calculated I is not passed to a local schedule generator; the caller-supplied rows determine the proposed schedule. Downstream validation must be verified.

After TRN_BROKER.RMT_STARTTX, the API retrieves the contract using NVL(KRD2219_0_API.G_NEW_CONTRACT_NO, old contract number). The actual 2219 controller was not obtained, so new contract creation, old closure, approval, actual balances, journals and reversal are not established.

### Preview versus registration

The separate CALCULATESCHEDULE/CALCULATE_OPERATION path with existing contract and interestAmountType=3 computes principal from CK/CT and separate interest from the same seven interest-related components minus reversePenaltyAmount only. Its JSON_TABLE does not parse reverseOvdCalcIntAmount. The example above produces preview I=480 versus registration working I=470. With the existing-contract SELECT, requested rate and term in the working record are overwritten; maturity uses existing plan/contract maturity. The preview uses requested payment periods, whereas registration header uses existing periods.

The preview generates loanSchedules via KRD_SKOR_GLBL.ODEME_PLAN_INS; registration consumes supplied rows. No automatic linkage between these calls is established. Reconcile inputs and resulting schedule if a client chains them. See [CAPITALIZATION](capitalization.md) for the analogous principal discrepancy.

## Accounting

The 2204 REST definition has NULL voucher query and result type and no matching voucher template. [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips configured voucher processing for a NULL query. No dedicated debit/credit or account balance reclassification is established.

BOOK_NEW conditionally requests POST and invokes [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) for APEX/SS. This happens after DO_NEW and has exemptions; it is not a guaranteed guard against an empty or incorrect proposed plan before deletion. Shared account creation, history and applicable overdue correction may have separate effects.

| Mechanism | REST (2204) | REST_LOAN (OAPI / 2219) |
|---|---|---|
| Contract context | Existing document | New-contract result variable with old fallback |
| Principal proposal | Plan-enabled MAIN/MAIN_TRS/OVD_MAIN | Signed CK/CT |
| Interest proposal | Plan-enabled INT/INT_TRS/OVD_INT/PEN | Signed component sum less reversals |
| Plan | APEX generation / saved proposal | Supplied JSON rows |
| Rate and maturity | Mapped changes | New header values |
| Accounting | No configured voucher | Downstream controller unverified |

Related: [REST_WITH_FROZEN](rest-with-frozen.md), [PROLONGATION](prolongation.md).

## Reversal

DELETE_CONTROL=Y requests deletion-sequence control. DO_ERASE / BOOK_ERASE use [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) to restore OLD mapped values and document snapshots of LOAN_PAYMENT_PLAN, LOAN_FLOW_RATIO_INFO and LOAN_STOP_RATIO_INFO, and process qualifying linked transactions. Check maturity tags, previous paid rows, rate mode, stop flags and calculation marker.

Restoration requires retained snapshots, correct mappings and transaction ordering. The DIRECT preparation route is distinct. No independent guarantee of atomic rollback or reversal of the 2219 new/old contract accounting is established.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM / UPDATE_PAYMENT_PLAN | Proposal, balance groups and schedule |
| KRD2204_0_API.DO_NEW / BOOK_NEW / DO_ERASE | Apply, control, reverse |
| LOAN_OPERATION_DESC / LOAN_REPORT_API | Features and eligibility |
| CS_ACCOUNT / LOAN_ACC_TYPES_PR | Balance selection |
| KRD_TEKLIF_DETAY / KRD_TESIS / KRD_ODEME_PLAN | Existing terms |
| SS_KRD2204_4_LOG / SS_KRD2204_5_LOG / SS_KRD2204_6_LOG | Proposed metadata and intervals |
| LOAN_TEMPORARY_PAYMENT_PLAN / ODEME_PLAN_TMP / SS_KRD2204_1_LOG | Schedule preparation |
| LOAN_PAYMENT_PLAN / LOAN_FLOW_RATIO_INFO / LOAN_STOP_RATIO_INFO | Applied rows |
| LOAN_HISTORY_MAPPING / LOAN_OPERATION_HISTORY | Metadata and audit |
| LOAN_API | Generation, metadata, snapshot, plan control |
| OAPI_LOAN / APEX_KRD2219_0_API_P / APEX_KRD2219_0X_API_P / APEX_KRD2219_1_API_P | Separate registration |
| KRD_SKOR_GLBL / KRD2219_0_API / TRN_BROKER | Preview and downstream orchestration |

## Error Handling

Lookup, WOFF restriction, missing/duplicate proposed metadata, schedule calculation errors, invalid mappings, unsupported tranche execution and plan-control failures may prevent completion. JUSTDOIT marks transaction error and delegates to the common error helper. The reviewed source does not independently establish rollback atomicity.

### Verification checklist

| Scenario | Evidence required |
|---|---|
| Broad balances | Compare groups, plan flags, currency and signed debt; exclude LIM from principal |
| Current and expired maturity | Confirm generation guard even with future proposed end date |
| Paid history | Compare old and applied rows; verify intentional treatment |
| Empty/stale proposal | Verify rejection before replacement and full rollback |
| APEX vs SS/OAPI/DIRECT | Compare consumed terms, balances and persisted plan |
| Term and dates | Verify contractual term, three maturity tags and final plan date |
| Float/stop periods | Verify full replacement, NULL values, overlaps and preview parity |
| Tranche / WOFF | Verify 2204 exclusion and approved external path separately |
| OAPI ordinary type | Reconcile working amounts, reversal parameters, header and supplied JSON |
| New contract and accounting | Trace actual 2219 execution, old/new balances and exact journals |
| Reversal | Restore all snapshots and metadata; separately reconcile external journals |

Source basis: supplied operation/voucher exports, controller body, APEX field metadata, directly reviewed LOAN_API.ADD_COLUMN_UPDATE and OAPI_LOAN body/standalone operation, and earlier body-based shared API references. Static findings are not confirmed production defects. Physical mappings, deployed 2219 controller, full validation, actual accounting and runtime rollback remain unverified. No runtime test was performed. Only documentation was changed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
