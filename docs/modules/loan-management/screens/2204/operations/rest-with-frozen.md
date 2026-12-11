# REST_WITH_FROZEN — Restructuring with frozen balances

[← 2204 — Operations](../README.md#operations)

*Donmuş hesabla restrukturizasiya*

## Description

REST_WITH_FROZEN denotes a restructuring variant intended to separate eligible existing interest-related obligations from the new principal and ordinary repayment schedule by using frozen balances. A frozen balance is not necessarily forgiven, paid, or excluded from all future collection. Exact eligibility, transfer directions and repayment rules require the actual implementation.

**Implementation status: partially verified.** The 2204 operation-description row exists but contains no lookup, feature or voucher configuration. The active controller has no occurrence of this operation code. A separate OAPI_LOAN REST_LOAN branch selects ISLEM_TIP = 5 when interestAmountType = 1 and sets its working remaining-interest amount to zero without increasing principal. The downstream 2219 controller and actual frozen-account movements are not established.

The LOAN_API body explicitly maps four frozen-account types to GL matrix fields and exposes their balances through portfolio/history logic. These are verified shared capabilities, not proof that 2204 invokes a frozen-balance transfer.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [2204 Execution Boundary](#2204-execution-boundary) · [Frozen Account Model](#frozen-account-model) · [Separate OAPI Path](#separate-oapi-path) · [Schedule Preview](#schedule-preview) · [Accounting](#accounting) · [Related Operations](#related-operations) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Verified behavior |
|---|---|
| Manual availability | Not listed as manual in reviewed operation reference |
| Dedicated loan eligibility | LOAN_LOV_QUERY is NULL |
| Contract type / state | No operation-specific predicates established |
| WOFF | Rejected by common 2204 validation |
| NEW_INFO / LOAN_INFO | Not configured |
| TRN_AMOUNT / allocation features | Not configured |
| Rate, maturity, stop features | Not configured |
| KRD2204_1 / KRD2204_7 | Not configured |
| Tranche-enabled loan | Unsupported by active 2204 dispatch |
| PLAN_CONTROL / DELETE_CONTROL | Y |
| IS_EOD_OPER_YN | N |
| Voucher | No configured query or template |

The supplied configuration and current documentation do not establish an approved manual workflow. Live APP_TRN_LIST and product-specific permissions were not independently verified. Do not inherit [REST](rest.md) eligibility or feature flags merely because the operation names share a prefix.

The business name does not establish that every interest or penalty component must be frozen, the freeze duration, whether it accrues further interest, or how its collection is prioritized.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 25 |
| TRN_CALLER | 2204 |
| OPER_TYPE | REST_WITH_FROZEN |
| OPER_TYPE_NAME | Donmuş hesabla restrukturizasiya |
| DELETE_CONTROL | Y |
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| IS_EOD_OPER_YN | N |
| APEX_CONDITIONS | NULL |
| LOAN_LOV_QUERY | NULL |
| PLAN_CONTROL | Y |
| Voucher templates | 0 in supplied export |

Source: supplied operation-description export line 347. FID 25 is not an external API operation type. The separate 2219 type 5 is described below.

LOAN_REPORT_API.IS_FEATURE_ACTIVE returns false when the operation has no applicable APEX_CONDITIONS row. Consequently, shared field declarations do not establish editable proposed terms or schedule for this operation.

## 2204 Execution Boundary

### Operation fields and preparation

| Field / feature | Evidence |
|---|---|
| DOC_NO / TX_FID | Common transaction identifiers |
| TRN_AMOUNT | No operation-specific initialization identified |
| OFFER_AMOUNT_NEW / INT_AMOUNT_NEW | NEW_INFO not enabled |
| New schedule, rates, maturity and intervals | No enabled update features |
| KRD2204_2 / OPEN_ALLOCATE | Not configured |
| Frozen account selection / amount | No dedicated field or region established |

The active KRD2204_0_API body contains zero exact REST_WITH_FROZEN occurrences. In particular, the shared TOTAL header initialization list includes REST, CAPITALIZATION and PROLONGATION, but not REST_WITH_FROZEN. The conditional capitalization assignment is also a different operation.

The normal schedule copy, generation and application mechanisms are not enabled by the supplied feature profile. Unlike INT_REDEMP there is no active ordinary-plan feature exposing its specific empty-plan replacement path. No proposed rate, maturity, stop or floating-rate mutation is established.

### Lookup and common controller

The missing LOAN_LOV_QUERY leads GET_LOAN_LOV_QUERY to its local query-is-null exception handler, which pipes C0 = ERR and C1 = Lov Query for this operation type not declared. VALIDATE_ROW counts result rows without separately excluding ERR, then retrieves LOAN_PORTFOLIO_LITE and checks the common WOFF restriction. A count of one is not proof of correct eligibility or authorized execution.

~~~mermaid
flowchart TD
    A["Configuration row only; no manual route established"] --> B["Missing loan lookup; ERR sentinel"]
    B -.-> C["Unverified registration and common validation"]
    C --> D{"Tranche information Y?"}
    D -->|Yes| E["Unsupported-operation error"]
    D -->|No| F["Common DO_NEW, no dedicated freezing or plan block"]
    F --> G["Conditional account creation and mapped finalization"]
    G --> H["BOOK_NEW and applicable plan control"]
    H --> I["History and transaction finalization"]
~~~

The diagram is a conditional trace, not an approved workflow. In validation-only mode JUSTDOIT conditionally requests journal CREATE, invokes the collateral helper and FORMCLOSE. The NULL voucher query skips configured journal creation. No specific collateral action is established.

For I/U, DO_NEW initializes current loan context, clears shared additional-data state and stages LAST_CALC_ACCESS_DATE as logical date minus one when its old value is non-NULL. REST_WITH_FROZEN is absent from both active tranche dispatch lists and would reach the undeclared-operation error if a tranche-enabled loan reached that block. No exact operation occurrence was found in the supplied LOAN_TRANCHE_API body.

On the ordinary path, common CREATE_ACCOUNT, FINALIZE_ADDTIONAL_PROCESS, BOOK_NEW, history and applicable overdue correction may run. None independently establishes the financial transfer.

## Frozen Account Model

### GL mapping

Direct review of LOAN_API.GET_GL_ACC_FROM_MATRIX (lines 2867–2900) confirms the following branches.

| Account type | GL matrix record field | KRD_TEKLIF_DETAY account-reference field |
|---|---|---|
| FROZEN_INT | DON_FAIZ_OHD_HES | D_FAIZ_HESAP_NO |
| FROZEN_PEN_INT | DON_CER_FAIZ_OHD_HES | D_TAKIP_HFAIZ_HESAP_NO |
| NPL_FROZEN_INT | UMD_D_FZ_BALANSK_HES | NPL_D_FZ_HESAP_NO |
| NPL_FROZEN_PEN_INT | UMD_D_TKH_BALANSK_HES | NPL_D_TKH_HESAP_NO |

The third column is verified in the common account-reference update (lines 4912–4926). The corresponding account identifiers are drawn from the LOAN_ACCOUNTS record. Actual GL account numbers are product/customer/period/currency matrix values; no specific numeric account is inferred.

The common [CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) selects LOAN_ACC_TYPES_PR rows for which CREATION_OPER_TYPE includes the requested operation, in CREATION_SEQUENCE_ID order, evaluates CREATION_CONDITION and resolves currency and GL matrix values. The controller calls it with P_ACC_TYPE = NULL for operations other than CREATE_ACCOUNT itself.

The supplied operation-specific creation rows were not obtained. Therefore the presence of frozen GL mappings does not establish that REST_WITH_FROZEN creates any of these accounts. Opening an account does not itself transfer an outstanding obligation.

### Balance and reporting evidence

The shared LOAN_API body includes FROZEN_INT_AMOUNT, FROZEN_PEN_INT_AMOUNT, NPL_FROZEN_INT_AMOUNT and NPL_FROZEN_PEN_INT_AMOUNT in portfolio/history processing. Its loan-status control sums their absolute balances with other ordinary or NPL balances (lines 5369–5412). Its account-type pivot and history merge also recognize these four types (lines 5610–5613, 6045–6048).

This supports the distinction between a frozen debt and an extinguished debt: the architecture continues to represent frozen balances separately. Whether an actual type-5 transaction creates those balances, how they are paid and whether they are included in a specific customer's settlement calculation require further evidence.

### Separate payment-related parameters

The OAPI_LOAN.LOAN_OPERATION JSON parser reads payAmtIntSusp and payAmtPenaltyPrincSusp. In its payment branch, manual allocation copies them to G_PAY_AMT_INT_SUSP and G_PAY_AMT_PENALTY_PRINC_SUSP; automatic allocation can also populate these globals through KRD_EOD.LOAN_PAYMENT_ASSIGN. The 2204 payment registration passes CKFD_ACC and CTHD_ACC with these amounts as P_D_FAIZ_HESAP_NO / P_D_FAIZ_TUTAR and P_D_TAKIP_KFAIZ_HESAP_NO / P_D_TAKIP_KFAIZ_TUTAR.

This confirms a separate payment interface for suspended balances, not the creation of frozen debt by the REST_LOAN branch. Do not use its payment parameters as a frozen-transfer voucher. For the current 2204 allocation architecture see [PAYMENT](payment.md).

## Separate OAPI Path

### 1. Entry point and type selection

OAPI_LOAN.RESTRUCTURINGLOANALL calls INIT and LOAN_OPERATION with P_TRN_TYPE = REST_LOAN. The shared API validates input and retrieves CO_CONTRACT_LOANS_LITE by contract number and KRD_ODEME_PLAN by document.

The operation type starts at 2. The explicitly implemented frozen variant is:

~~~sql
if m.Interestamounttype = 1 then
  l_App_Op_Type      := 5;
  l_Total_Int_Amount := 0;
elsif m.Interestamounttype = 2 then
  l_App_Op_Type      := 3;
  l_Total_Ck_Amount  := nvl(l_Total_Ck_Amount, 0)
                        + nvl(l_Total_Int_Amount, 0);
  l_Total_Int_Amount := 0;
end if;
~~~

The source comments identify type 5 as restructuring with transfer to frozen balances. The active assignment establishes type selection, not the actual transfer. The external restructType parameter is separate from interestAmountType and is saved to P_REST_TYPE. Do not confuse interestAmountType = 1, P_ISLEM_TIP = 5 and restructType = 5 (the latter is associated with a different LC/LG interest-change branch).

### 2. Amount formulas

Before the type-specific branch the shared REST_LOAN calculation is:

~~~text
P = -CK_AMOUNT - CT_AMOUNT
I = -CKF_AMOUNT - CTA_AMOUNT - CTH_AMOUNT - CTVB_AMOUNT
    - CKFD_AMOUNT - CTHD_AMOUNT - CTC_AMOUNT
    - NVL(reverseOvdCalcIntAmount,0)
    - NVL(reversePenaltyAmount,0)
~~~

For interestAmountType = 1, P remains unchanged and I is assigned zero. This does not mean I was credited to frozen accounts, waived or paid. The intermediate formula includes existing CKFD and CTHD balances as well as other interest-related components. Do not assume these already-frozen amounts are frozen a second time.

Individual balance components are not NVL-normalized, so NULL can propagate through the sum; the type-5 assignment to I hides such a NULL in that working variable, not necessarily in the separately calculated header total. The principal formula has no explicit zero floor. Actual validation may impose additional restrictions.

For WOFF the API substitutes CUK, CUT, CUKF, CUTF, CUTH, CUTV, CUTC, CUKFD and CUTHD into the working amount fields. The shown substitution changes amounts, not the corresponding account-reference fields in that block. The meaning and correctness of later account references and the approved WOFF route must be checked independently. This is not the 2204 WOFF validation.

### 3. Example

Assume equal currency, CK = -8,000, CT = -1,000, CKF = -300, CTA = -150, CTC = -50, CKFD = -100, CTHD = -40, remaining components zero, reversePenaltyAmount = 20 and reverseOvdCalcIntAmount = 10.

| Calculation | Amount (AZN) |
|---|---:|
| P before and after type-5 assignment | 9,000 |
| Interest-related component sum before requested reversals | 640 |
| Already-frozen components within that sum | 140 |
| Requested reversal amounts | 30 |
| Intermediate I | 610 |
| Final working I | 0 |
| P_QALIQ_CEMI (absolute old components) | 9,640 |

The 610 AZN is an intermediate calculated amount, **not a verified amount newly transferred to frozen accounts**. Under a hypothetical business design that preserves existing frozen balances and moves all remaining eligible non-frozen net interest, the newly frozen amount could be 470 and total frozen 610. That hypothetical result requires confirmed eligibility, reversal allocation and accounting, and is not an implemented formula established by the supplied source.

### 4. Registration

APEX_KRD2219_0_API_P.INS_KRD2219_0 registers state I, old document, customer, product, currency, P_ISLEM_TIP = 5, P_TEKLIF_TUTAR = P, requested rate/schedule type/end date and paymentStartDate for both first-payment dates. It retains existing principal/interest payment periods, passes P_VADE = 0, requested grace defaulted to zero, existing account references and absolute old balances.

P_QALIQ_CEMI sums absolute values of the nine old balance components, including CKFD and CTHD, without subtracting the requested reversals. No separate frozen transfer amount or frozen destination-account argument appears in the reviewed 2219 header call. APEX_KRD2219_0X_API_P separately stores P_REVERSE_CERIME, P_REVERSE_TKH, restructure type and previous/current contract references. The downstream logic must decide how these inputs become accounting.

For REST_LOAN, the API registers caller-provided loanSchedules rows through APEX_KRD2219_1_API_P, ordered by converted paymentDate, with principal, interest and remaining principal. Both payment dates are set from the same input date. No explicit principal/interest sum reconciliation is visible in this loop. The working I = 0 does not force each JSON interestAmount to zero; a new schedule may legitimately contain future interest. Neither does it prove that existing interest is excluded from the supplied rows.

After TRN_BROKER.RMT_STARTTX, the API retrieves the contract through NVL(KRD2219_0_API.G_NEW_CONTRACT_NO, old contract number). The actual 2219 execution controller was not obtained, so creation/closure of contracts, frozen transfer and financial approval remain unverified.

## Schedule Preview

OAPI_LOAN.CALCULATESCHEDULE delegates to CALCULATE_OPERATION with CALC_SCHEDULE. L_INT_AMOUNT is initialized to zero. With an existing contract it loads CO_CONTRACT_LOANS_LITE and KRD_ODEME_PLAN, then computes principal from signed CK and CT. Only interestAmountType = 2 or 3 enters a special balance calculation. Thus type 1 retains principal P and remaining interest zero, and passes them to KRD_SKOR_GLBL.ODEME_PLAN_INS as P_TEKLIF_TUTAR and P_FAIZ_QAL.

| Parameter | CALC_SCHEDULE type 1 | REST_LOAN type 1 |
|---|---|---|
| Principal | CK/CT signed sum | CK/CT signed sum, with WOFF substitution when applicable |
| Working remaining interest | 0 | 0 |
| Rate / term | Existing record overwrites initial request | Requested rate; P_VADE = 0 |
| Maturity | Existing plan or contract | Requested endDate |
| Periods | Requested payment periods | Existing plan periods |
| Reversal amounts | No direct effect on type-1 principal/interest inputs | Saved separately for downstream execution |
| Schedule | Generated ODEME_PLAN_TMP | Supplied JSON rows |

Unlike CAPITALIZATION, the missing reverseOvdCalcIntAmount in preview does not by itself produce a type-1 principal mismatch. However, the preview does not show the same WOFF substitution, and the rate, dates and periods can differ. Reconcile these if a client chains preview to registration. A zero P_FAIZ_QAL is not a zero contractual interest rate.

## Accounting

| Parameter | 2204 REST_WITH_FROZEN |
|---|---|
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| Voucher templates | 0 |
| Debit / credit directions | Not established |
| Actual frozen transfer | Not established |

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips configured voucher processing when the query is NULL. BOOK_NEW conditionally requests POST and invokes [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) for APEX/SS. A plan check does not prove correct frozen-account accounting.

The separate 2219 path needs the actual debit/credit entries, source components, frozen account destinations, reversal amounts, existing frozen balances, currency and new/old document linkage. Neither a GL mapping nor zero working interest proves an accounting effect.

## Related Operations

| Mechanism | REST | CAPITALIZATION | REST_WITH_FROZEN |
|---|---|---|---|
| 2204 feature profile | Active metadata and plan features | Absent | Absent |
| OAPI interestAmountType | 3 (default ordinary type if allowed) | 2 | 1 |
| 2219 ISLEM_TIP | 2 | 3 | 5 |
| API principal | P | P + I | P |
| API working remaining interest | I | 0 | 0 |
| Intended balance treatment | Separate interest | Add eligible debt to principal | Separate frozen debt |
| Actual 2219 accounting | Unverified | Unverified | Unverified |

See [REST](rest.md), [CAPITALIZATION](capitalization.md), [STOP_INT](stop-int.md), and [INT_REDEMP](int-redemp.md). Freezing an existing balance is not equivalent to stopping future accrual or forgiving debt.

## Reversal

DELETE_CONTROL = Y requests deletion-sequence control. Common DO_ERASE / BOOK_ERASE and [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) restore recorded metadata and snapshots and process qualifying linked operations. No operation-specific frozen-account transfer or plan snapshot is established for this 2204 profile.

A 2219 reversal must restore verified journal movements, old and new contracts, frozen balances, previous schedule and any separate reversal amounts. The shared 2204 reversal mechanism cannot establish the 2219 result.

## Dependencies

| Object | Responsibility |
|---|---|
| LOAN_OPERATION_DESC / LOAN_REPORT_API | Configuration, features and lookup |
| KRD2204_0_API | Common lifecycle; no exact operation branch |
| LOAN_API.GET_GL_ACC_FROM_MATRIX / CREATE_ACCOUNT | Shared frozen account mappings and conditional creation |
| LOAN_ACC_TYPES_PR / LOAN_ACCOUNTS / KRD_TEKLIF_DETAY | Account configuration and references |
| LOAN_PORTFOLIO_LITE / LOAN_OPERATION_HISTORY | Frozen balance reporting and history |
| OAPI_LOAN.RESTRUCTURINGLOANALL / LOAN_OPERATION | Separate type-5 registration |
| OAPI_LOAN.CALCULATESCHEDULE / CALCULATE_OPERATION | Schedule preview |
| CO_CONTRACT_LOANS_LITE / KRD_ODEME_PLAN | Existing contract context |
| APEX_KRD2219_0_API_P / APEX_KRD2219_0X_API_P / APEX_KRD2219_1_API_P | Transaction data |
| KRD_SKOR_GLBL / ODEME_PLAN_TMP | Preview calculation |
| KRD2219_0_API / TRN_BROKER | Downstream execution and result |

## Error Handling

Common lookup, WOFF restriction, unsupported tranche dispatch, missing GL matrix values, metadata errors and plan control can prevent conditional execution. JUSTDOIT delegates transaction errors to the common helper. The API has separate input validation, contract/plan lookup and date-conversion errors. Its exception handlers do not independently establish atomic rollback.

### Verification checklist

| Scenario | Evidence required |
|---|---|
| 2204 availability | Actual menu authorization, lookup and feature configuration |
| 2219 type 5 | Full controller and approved transaction path |
| Frozen account creation | CREATION_OPER_TYPE, conditions and actual GL values |
| Existing frozen balance | Preserve, migrate or combine without duplicate debt |
| Reverse amounts | Validate permitted amounts and journal treatment |
| Ordinary / WOFF / tranche | Account mappings, eligibility and approved routing |
| Preview and JSON plan | Reconcile principal, remaining interest, rate and dates |
| Actual accounting | Before/after signed account balances and exact journals |
| Future accrual / collection | Frozen debt calculation and payment priority |
| Contract lifecycle and reversal | Old/new contract linkage, closure and complete restoration |

Source basis: supplied operation/voucher exports, KRD2204_0_API and tranche body search, LOAN_REPORT_API helpers, directly reviewed LOAN_API frozen-account mapping/creation/balance code, OAPI_LOAN body and standalone LOAN_OPERATION, and shared body-based API documentation. Deployed 2219 controller, operation-specific account configuration, authorization, actual journals, freeze/collection rules and runtime rollback remain unverified. Static findings are not confirmed production defects. No runtime tests or application changes were performed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
