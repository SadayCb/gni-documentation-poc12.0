# CAPITALIZATION — Interest capitalization

[← 2204 — Operations](../README.md#operations)

*Kapitalizasiya*

## Description

CAPITALIZATION denotes the incorporation of eligible accrued interest-related debt into principal. The business intention is a reclassification of obligations, not a new cash disbursement or an automatic forgiveness of debt.

**Implementation status: partially verified.** The 2204 controller has two explicit references: initializing the TOTAL header amount and combining proposed principal and interest amounts inside NEW_INFO. The supplied configuration does not enable NEW_INFO, the ordinary-plan feature, or a voucher query. No active end-to-end capitalization workflow is established for 2204.

A separate, directly reviewed OAPI_LOAN REST_LOAN branch uses interestAmountType = 2 to prepare a 2219 operation with P_ISLEM_TIP = 3 and an increased proposed principal. This is a verified API preparation mechanism, not a demonstrated call from 2204 or proof of downstream accounting.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [2204 Calculation](#2204-calculation) · [Operation Process](#operation-process) · [Separate OAPI Path](#separate-oapi-path) · [Preview and Registration Differences](#preview-and-registration-differences) · [Accounting](#accounting) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Verified behavior |
|---|---|
| Manual availability | Configured candidate; executable workflow not established |
| Contract eligibility | No dedicated LOAN_LOV_QUERY |
| Loan type / state | No operation-specific predicate established |
| WOFF | Rejected by common 2204 controller validation |
| Header amount | TOTAL account balance initialized on applicable document event |
| Capitalization proposal | Code exists but requires NEW_INFO |
| NEW_INFO / CAN_UPD_SCHE | Not configured |
| KRD2204_1 / KRD2204_7 | Not configured |
| Ordinary plan | No dedicated preparation or application route |
| Tranche-enabled loan | Unsupported by active DO_NEW dispatch |
| PLAN_CONTROL / DELETE_CONTROL | Y |
| IS_EOD_OPER_YN | N |
| Voucher | No configured query or template |

Do not infer eligibility from another restructuring operation or from the business name. The configured candidate status in the screen reference is not independent evidence of deployed APP_TRN_LIST authorization. No operation-specific amount cap, eligible interest components, minimum remaining term or approval policy is established for 2204.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 24 |
| TRN_CALLER | 2204 |
| OPER_TYPE | CAPITALIZATION |
| OPER_TYPE_NAME | Kapitalizasiya |
| DELETE_CONTROL | Y |
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| IS_EOD_OPER_YN | N |
| APEX_CONDITIONS | NULL |
| LOAN_LOV_QUERY | NULL |
| PLAN_CONTROL | Y |
| Voucher templates | 0 in supplied export |

The direct source of this row is the supplied operation-description export, line 346. FID 24 is a configuration identifier, not the 2219 operation type or the external API interestAmountType.

LOAN_REPORT_API.IS_FEATURE_ACTIVE retrieves an operation row only when APEX_CONDITIONS is non-NULL and returns false if that lookup fails. Thus the feature-gated proposal and plan blocks are not enabled for this configuration.

## Operation Fields

| Field / feature | Verified behavior |
|---|---|
| DOC_NO / TX_FID | Shared transaction identifiers |
| TRN_AMOUNT | Programmatically initialized from TOTAL; no enabled editable-amount feature |
| OFFER_AMOUNT_NEW | Conditional principal plus interest calculation, inactive in supplied profile |
| INT_AMOUNT_NEW | Conditional zero remaining-interest proposal, inactive in supplied profile |
| LOAN_INFO / NEW_INFO | Not enabled |
| CAN_UPD_INT / CAN_UPD_PEN | Not enabled |
| CAN_UPD_SCHE / CAN_UPD_END_DATE | Not enabled |
| KRD2204_1 / KRD2204_2 / KRD2204_7 | Not enabled |
| PYMT_ACC / OPEN_ALLOCATE | Not enabled |

Shared field declarations and initialization code must not be mistaken for the actual operation's enabled UI. No approved capitalization amount editor, account selection or new schedule input is established by this profile.

## 2204 Calculation

### 1. TOTAL header amount

SET_MULTI_ITEM includes CAPITALIZATION in a shared list with WOFF, REST, PROLONGATION and CLOSE:

~~~sql
S#('TRN_AMOUNT',
   loan_api.get_loan_amount(
       p_doc_no      => l_doc_no,
       p_amount_type => 'TOTAL',
       p_date        => glbl.getsysdate));
~~~

[GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount) in TOTAL mode sums absolute nonzero current net account balances, including daily debit/credit movements, for the loan. It does not apply the payable filter used in DEBT and DUE. No P_OPER_TYPE argument is supplied, so the operation-specific allocation filter is absent.

The documented function does not explicitly exclude closed accounts or convert currencies, and P_DATE does not choose a historical balance in TOTAL mode. Configuration join cardinality matters. TOTAL is not a principal amount, an eligible interest amount or an approved capitalization amount.

### 2. Conditional proposed-information calculation

Inside the NEW_INFO feature block, SET_MULTI_ITEM selects account balances and then applies the explicit capitalization calculation:

~~~sql
if l_oper_type in ('CAPITALIZATION') then
  l_main_amount := l_main_amount + l_int_amount;
  l_int_amount  := 0;
end if;

S#('OFFER_AMOUNT_NEW', l_main_amount);
S#('INT_AMOUNT_NEW', l_int_amount);
~~~

The account-group selection immediately preceding that calculation depends on CAN_UPD_SCHE:

| Context | Principal groups | Interest-related groups |
|---|---|---|
| NEW_INFO with CAN_UPD_SCHE active (and not UPD_SCHEDULE) | MAIN, MAIN_TRS, OVD_MAIN | INT, INT_TRS, OVD_INT, PEN |
| NEW_INFO without CAN_UPD_SCHE | MAIN | INT |

Both branches join CS_ACCOUNT and LOAN_ACC_TYPES_PR, require HAS_PAYMENT_PLAN_YN = Y, sum absolute net balances per account including daily movements, and default the total to zero. No explicit closed-account or currency-conversion filter appears in these sums. INT_VIRT is not explicitly included in either group list.

The broader calculation can therefore include penalties as well as interest, but only where the account groups and plan flag qualify. It does not independently determine which components are legally or contractually eligible for capitalization.

**Neither conditional calculation is reachable through the supplied CAPITALIZATION feature profile because NEW_INFO is absent.** Enabling only NEW_INFO would not establish a complete workflow either.

### 3. Illustrative comparison

Assume equal currency, valid unique configuration rows and plan-enabled account groups:

| Account group | Balance (AZN) |
|---|---:|
| MAIN | 8,000 |
| OVD_MAIN | 1,000 |
| INT | 300 |
| OVD_INT | 150 |
| PEN | 50 |
| LIM (nonpayable) | 2,000 |

| Calculation | Amount |
|---|---:|
| TOTAL header amount | 11,500 |
| Hypothetical NEW_INFO without CAN_UPD_SCHE: new principal | 8,300 |
| Hypothetical NEW_INFO with CAN_UPD_SCHE: new principal | 9,500 |
| Proposed INT_AMOUNT_NEW in either hypothetical branch | 0 |

The two proposed calculations exclude LIM. They differ by the eligible overdue principal, overdue interest and penalty balances. Neither is actually enabled by the supplied profile. No ledger transfer or debt reduction follows from these arithmetic assignments.

## Operation Process

This is a conditional source trace, not an approved manual workflow.

~~~mermaid
flowchart TD
    A["Document-selection event"] --> B["Initialize TOTAL header amount"]
    B -.-> C["NEW_INFO absent: proposed capitalization block inactive"]
    C -.-> D["Unverified transaction registration"]
    D --> E["JUSTDOIT / VALIDATE_ROW"]
    E --> F{"Tranche-enabled?"}
    F -->|Yes| G["Undeclared-operation error in DO_NEW"]
    F -->|No| H["Common DO_NEW; no configured plan or capitalization posting"]
    H --> I["BOOK_NEW: applicable plan control"]
    I --> J["History and finalization"]
~~~

### Lookup and validation boundary

LOAN_REPORT_API.GET_LOAN_LOV_QUERY raises its local query-is-null exception when the operation's lookup is absent, catches it and pipes a record with C0 = ERR and C1 = Lov Query for this operation type not declared.

VALIDATE_ROW counts the piped rows without filtering the ERR sentinel. Consequently a count of one does not establish valid loan eligibility in this case. It separately retrieves a LOAN_PORTFOLIO_LITE row, and the common WOFF restriction applies. Other validation and authorization may prevent execution.

The validation-only JUSTDOIT path requests configured voucher creation when applicable, calls the common collateral helper, requests FORMCLOSE and returns. A NULL voucher query does not create operation-configured accounting.

### Apply and finalize

For I/U, CAPITALIZATION follows DO_NEW before BOOK_NEW. The common controller initializes the loan context, clears additional metadata and stages LAST_CALC_ACCESS_DATE as the business date minus one when the previous value is not NULL.

There is no dedicated capitalization mutation in DO_NEW. The rate, schedule, maturity and ordinary-plan application blocks require their own features. CAPITALIZATION is also absent from the ordinary plan copy and generation lists. Unlike INT_REDEMP, it has no enabled KRD2204_1 feature in the supplied profile, so the identified empty-plan replacement risk does not follow from this configuration.

When tranche information is Y, CAPITALIZATION is absent from both the service-call and explicit no-action dispatch lists and reaches the undeclared-operation error helper. No explicit CAPITALIZATION branch was identified in the supplied LOAN_TRANCHE_API body.

On the ordinary path the shared CREATE_ACCOUNT and FINALIZE_ADDTIONAL_PROCESS may run subject to configuration. BOOK_NEW conditionally requests POST and calls [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) for APEX/SS when configured. History and applicable overdue correction follow. None of these generic steps independently establishes the principal transfer.

## Separate OAPI Path

### 1. Entry point and active operation codes

OAPI_LOAN.RESTRUCTURINGLOANALL calls INIT and delegates to LOAN_OPERATION with P_TRN_TYPE = REST_LOAN. The shared API validates input, obtains CO_CONTRACT_LOANS_LITE by contract number and KRD_ODEME_PLAN by document. For WOFF status it substitutes the corresponding CUK/CUT and related off-balance values in the working record. This is not independent proof of WOFF capitalization eligibility.

The shared restructuring branch starts with L_APP_OP_TYPE = 2. Active REST_LOAN assignments are:

| interestAmountType | P_ISLEM_TIP | Amount handling |
|---|---:|---|
| 1 | 5 | Retain calculated principal; set separate interest amount to zero |
| 2 | 3 | Add calculated interest-related amount to principal; set separate interest amount to zero |
| Other / NULL if allowed by input validation | 2 | Retain separate principal and interest-related amounts |

These are active assignments rather than historical comments. Exact allowed values and 2219 downstream interpretation require deployed validation and controller evidence.

### 2. Amount formulas

Before capitalization:

~~~text
P = -CK_AMOUNT - CT_AMOUNT

I = -CKF_AMOUNT - CTA_AMOUNT - CTH_AMOUNT
    - CTVB_AMOUNT - CKFD_AMOUNT - CTHD_AMOUNT - CTC_AMOUNT
    - NVL(reverseOvdCalcIntAmount,0)
    - NVL(reversePenaltyAmount,0)
~~~

For interestAmountType = 2:

~~~sql
l_App_Op_Type      := 3;
l_Total_Ck_Amount  := nvl(l_Total_Ck_Amount, 0)
                      + nvl(l_Total_Int_Amount, 0);
l_Total_Int_Amount := 0;
~~~

The component formulas assume the source balance signs. CTC_AMOUNT participates in the interest-related sum. Individual source terms are not NVL-normalized; one NULL may nullify an entire initial expression, which is subsequently converted to zero at the addition stage. There is no explicit zero floor or reversal-limit test in this calculation block. Other API validation may constrain these values.

### 3. Numerical example

Assume CK = -8,000, CT = -1,000, CKF = -300, CTA = -150, CTC = -50, all other listed components zero. Assume reversal inputs of 20 penalty and 10 overdue calculated interest, in AZN.

| Calculation | Result |
|---|---:|
| Existing principal component | 9,000 |
| Interest-related sum before reversals | 500 |
| Requested reversals | 30 |
| Net amount added to principal | 470 |
| P_TEKLIF_TUTAR | 9,470 |
| Working L_TOTAL_INT_AMOUNT | 0 |
| P_QALIQ_CEMI (absolute old component balances) | 9,500 |

The difference between the new proposed principal and P_QALIQ_CEMI is the assumed 30 AZN reversal amount, not an error by itself. This is arithmetic on API parameters and does not prove that 470 is posted to principal or that the 30 is actually reversed.

### 4. Register the 2219 transaction

APEX_KRD2219_0_API_P.INS_KRD2219_0 receives the operation type 3, calculated principal, requested schedule type, interest rate, payment start date and maturity. It uses existing principal/interest periodicity, requested grace defaulted to zero, old balance components and old contract/plan values.

APEX_KRD2219_0X_API_P.INS_KRD2219_0X then saves requested reversePenaltyAmount and reverseOvdCalcIntAmount separately as P_REVERSE_CERIME and P_REVERSE_TKH, along with prior and requested restructure types and contract references.

For REST_LOAN, the procedure does not invoke the alternate schedule-generator branch. It reads the supplied loanSchedules JSON array, selects nonempty rows, orders by converted paymentDate and inserts APEX_KRD2219_1_API_P rows with principal, interest and remaining principal. Both payment dates are set from paymentDate. The visible loop does not independently reconcile the sum of principal rows against the newly calculated principal; delegated validations may still do so.

The common path invokes TRN_BROKER.RMT_STARTTX. For REST_LOAN it subsequently uses NVL(KRD2219_0_API.G_NEW_CONTRACT_NO, old contract number) to retrieve the result. The actual new contract creation, old-contract closure, schedule persistence, approval and postings cannot be verified without the deployed 2219 execution body.

## Preview and Registration Differences

The separate OAPI_LOAN.CALCULATESCHEDULE wrapper calls CALCULATE_OPERATION with CALC_SCHEDULE. The directly reviewed calculation routine has a capitalization formula for interestAmountType = 2 and an existing contract number:

~~~text
preview principal =
  -CK - CT - CKF - CTA - CTH - CTC - CTVB - CKFD - CTHD
  - NVL(reversePenaltyAmount,0)
~~~

Its JSON_TABLE does not parse reverseOvdCalcIntAmount. Its interest amount is initialized to zero. The routine retrieves the existing contract and plan; that SELECT overwrites the previously initialized requested rate and term in the working contract record, and the maturity is replaced with NVL(existing plan BITME_TAR, existing contract VADE_TAR).

The preview calls KRD_SKOR_GLBL.ODEME_PLAN_INS using that working principal, rate, term, maturity, requested schedule type/payment dates/periods and returns loanSchedules from ODEME_PLAN_TMP. It uses the existing annuity when scheduleUpdateType = 2.

| Parameter | CALC_SCHEDULE with existing contract | REST_LOAN registration, type 2 |
|---|---|---|
| Principal in previous example | 9,480 | 9,470 |
| reversePenaltyAmount | Subtracted | Subtracted |
| reverseOvdCalcIntAmount | Not parsed/subtracted | Subtracted |
| Rate | Working existing contract rate | Requested interestRate |
| Maturity | Existing plan/contract maturity | Requested endDate |
| Periods | Requested princPayPeriod/intPayPeriod | Existing plan intervals in header |
| Schedule source | Generated ODEME_PLAN_TMP | Supplied loanSchedules JSON |

The 10 AZN difference assumes identical non-NULL source balances and the same penalty reversal; WOFF substitution and other data differences may introduce additional discrepancies. No direct automatic chaining between these endpoints is established. If the preview is used to build the registration request, compare the resulting principal sum, dates and new terms before execution. These are static parameter observations, not confirmed production defects.

## Accounting

| Parameter | 2204 CAPITALIZATION |
|---|---|
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| Voucher templates | 0 |
| Debit / credit | Not established |
| Principal / interest transfer | Not established |

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips configured voucher processing when the query is NULL. No debit/credit account or amount can be assigned to this operation from the supplied data.

The OAPI type-2 path computes and registers a new proposed principal, but the exact 2219 account movements, treatment of penalties, reversal of accrued interest, closure of old accounts, new contractual amount, currency handling and approval remain unverified. Do not infer them from the registration fields or the working interest amount becoming zero. Future interest calculated on an increased principal is an intended business consequence only if the capitalization is actually applied.

| Mechanism | CAPITALIZATION (2204) | REST_LOAN type 2 (OAPI) |
|---|---|---|
| Principal addition calculation | Exists behind inactive feature | Active |
| Separate interest amount | Hypothetically zero | Working amount zero |
| Schedule preparation | Not enabled | Supplied JSON rows registered |
| Contract result | Not established | New-contract variable or old fallback |
| Actual accounting | Not established | 2219 execution unverified |

Related operations: [REST](rest.md), [REST_WITH_FROZEN](rest-with-frozen.md), [PROLONGATION](prolongation.md), [INT_REDEMP](int-redemp.md). These are distinct business mechanisms, not interchangeable implementations.

## Reversal

DELETE_CONTROL = Y requests deletion-sequence control. The common DO_ERASE/BOOK_ERASE route uses [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) to restore recorded OLD metadata and snapshots and process qualifying linked transactions. No capitalization-specific balance transfer or plan snapshot is established for the current 2204 profile.

The separate 2219 route requires its own verified reversal of contract changes, journal entries, capitalization components, reversal amounts and plan state. Metadata restoration alone does not establish financial reversal.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM | TOTAL amount and conditional proposed capitalization |
| KRD2204_0_API.VALIDATE_ROW / DO_NEW / BOOK_NEW | Common transaction lifecycle |
| LOAN_OPERATION_DESC / LOAN_REPORT_API | Configuration and lookup |
| CS_ACCOUNT / LOAN_ACC_TYPES_PR | Conditional balance selection |
| LOAN_PORTFOLIO_LITE | Validation context |
| LOAN_API.GET_LOAN_AMOUNT / CREATE_JOURNAL_ENTRIES | Total amount and configured accounting |
| LOAN_API.DO_PLAN_CONTROL / REVERSE_UPDATE | Common control and restoration |
| OAPI_LOAN.RESTRUCTURINGLOANALL / LOAN_OPERATION | Separate 2219 registration |
| OAPI_LOAN.CALCULATESCHEDULE / CALCULATE_OPERATION | Separate schedule preview |
| CO_CONTRACT_LOANS_LITE / KRD_ODEME_PLAN | Existing balances and terms |
| APEX_KRD2219_0_API_P / APEX_KRD2219_0X_API_P / APEX_KRD2219_1_API_P | Header, extension and plan registration |
| KRD_SKOR_GLBL.ODEME_PLAN_INS / ODEME_PLAN_TMP | Preview schedule generation |
| KRD2219_0_API / TRN_BROKER | Downstream transaction and contract result |

## Error Handling

Common missing loan context, WOFF restriction, unsupported tranche dispatch, mapped-update and plan-control errors can prevent conditional 2204 execution. JUSTDOIT marks transaction error and delegates to the common error helper. The null lookup sentinel needs separate handling verification.

The API validates input before registration; missing or ambiguous contract/plan data and date-conversion failures may raise errors. LOAN_OPERATION delegates exceptions to GLBL_OAPI.CATCH_EXCEPTION; the wrapper uses ERRCATCH. CALCULATE_OPERATION has separate exception handling. The deployed validation matrix and transaction rollback behavior are not established by these excerpts.

### Verification checklist

| Scenario | Evidence required |
|---|---|
| 2204 availability | Deployed operation list, valid lookup, enabled features and approved route |
| Eligible balances | Account groups, sign, plan flags and allowed capitalization components |
| TOTAL vs capitalization | Confirm nonpayable limit excluded from actual principal |
| NULL balance components | Confirm input normalization and prevent loss of valid amounts |
| Reversal amounts | Verify permitted amount and preview/registration reconciliation |
| Preview rate/maturity/periods | Compare requested vs consumed values |
| Supplied plan rows | Reconcile principal sum, dates, remaining balance and header |
| WOFF/tranche eligibility | Confirm approved execution path and mappings |
| Accounting | Trace old/new accounts, exact journals and new principal |
| New contract | Confirm old/new contract linkage and closure behavior |
| Reversal | Restore both contracts, account balances, schedules and linked journals |

Source basis: supplied operation/voucher exports, KRD2204_0_API controller, LOAN_REPORT_API feature and lookup helpers, OAPI_LOAN body and standalone LOAN_OPERATION, tranche body search and prior body-based LOAN_API documentation. The deployed 2219 execution controller and validation matrix, actual journal mappings, contract changes, preview-to-registration integration and rollback remain unverified. No runtime tests were performed. Only documentation was changed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
