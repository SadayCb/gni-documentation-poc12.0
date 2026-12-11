# PROLONGATION — Loan prolongation

[← 2204 — Operations](../README.md#operations)

*Prolonqasiya — kredit müddətinin uzadılması*

## Description

PROLONGATION is the configured 2204 operation name for loan prolongation. Its intended purpose is to extend the repayment horizon of an existing loan. The supplied controller contains an explicit header-amount initialization for this operation, but no dedicated maturity-update, ordinary-plan application, accounting or supported tranche execution path.

**Implementation status: partially verified.** A separate OAPI_LOAN.PROLONGATELOAN entry point routes PROL_LOAN to the 2219 transaction family and generates proposed repayment-plan rows. The reviewed sources do not establish that the 2204 operation calls that mechanism. Do not equate either operation with [CHANGE_END_DATE](change-end-date.md) merely because the business descriptions are similar.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Header Amount](#header-amount) · [Separate OAPI Path](#separate-oapi-path) · [Schedule Generation](#schedule-generation) · [Accounting](#accounting) · [Related Operations](#related-operations) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Established behavior |
|---|---|
| Business purpose | Prolongation, as named by the operation definition |
| Manual selection | Configured candidate in the earlier screen reference; executable manual workflow not established |
| Contract eligibility | No dedicated loan-selection query |
| Loan type | No PROLONGATION-specific predicate established |
| WOFF status | Rejected by common 2204 status validation |
| New maturity | No configured CAN_UPD_END_DATE feature for PROLONGATION |
| Header amount | TOTAL loan balance initialized in a shared field event |
| Ordinary plan | No configured KRD2204_1 feature |
| Tranche-enabled contract | Unsupported by active DO_NEW tranche dispatch |
| Plan control | Y, conditional on caller |
| Deletion-sequence control | Y |
| EOD operation definition | N |
| Voucher | No configured query or template |

An extension should be distinguished from a schedule-only adjustment, interest-rate change, capitalization and debt restructuring. No dedicated 2204 check proving that the requested maturity is later than the existing maturity was found. Eligibility criteria from CHANGE_END_DATE or UPD_SCHEDULE must not be copied to PROLONGATION.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 22 |
| TRN_CALLER | 2204 |
| OPER_TYPE | PROLONGATION |
| OPER_TYPE_NAME | Prolongazasiya |
| DELETE_CONTROL | Y |
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| IS_EOD_OPER_YN | N |
| APEX_CONDITIONS | NULL |
| LOAN_LOV_QUERY | NULL |
| PLAN_CONTROL | Y |
| Voucher templates | 0 in supplied export |

FID 22 is the configuration row identifier, not an OAPI restructuring type or 2219 operation code. The configuration row does not establish APP_TRN_LIST authorization or runtime availability.

## Operation Fields

| Field / feature | Verified behavior |
|---|---|
| OPER_TYPE | PROLONGATION |
| DOC_NO / TX_FID | Common header identifiers |
| TRN_AMOUNT | Set programmatically by SET_MULTI_ITEM under its document-selection event |
| LOAN_INFO | No configured feature |
| NEW_INFO | No configured feature |
| CAN_UPD_END_DATE | No configured feature |
| CAN_UPD_SCHE | No configured feature |
| KRD2204_1 | No configured feature |
| KRD2204_2 / PYMT_ACC | No configured feature |

LOAN_REPORT_API.IS_FEATURE_ACTIVE returns false when a matching row with non-NULL APEX_CONDITIONS cannot be obtained. Consequently the separate header amount initialization does not make the amount an editable or required field, or enable the maturity and schedule editor.

The common controller contains proposed-date and proposed-term fields for other operations. Their existence is not evidence that PROLONGATION activates them. See the [User Guide](../user-guide.md) only for shared screen conventions.

## Operation Process

The diagram is a static conditional trace, not an approved operational workflow. It assumes that a valid header has already been supplied to the controller by an authorized but currently unverified caller.

~~~mermaid
flowchart TD
    A["Document-selection event"] --> B["SET_MULTI_ITEM: initialize TOTAL amount"]
    B -.-> C["Unverified registration and dispatch"]
    C --> D["JUSTDOIT: INIT and VALIDATE_ROW"]
    D --> E{"VALIDATE-only?"}
    E -->|Yes| F["Conditional CREATE; NULL voucher query; FORMCLOSE"]
    E -->|No; I or U| G["DO_NEW"]
    G --> H{"Tranche-enabled?"}
    H -->|Yes| I["Undeclared-operation error"]
    H -->|No| J["Common processing; no configured maturity or plan change"]
    J --> K["BOOK_NEW and applicable plan control"]
    K --> L["History, applicable overdue correction and finalization"]
~~~

### 1. Document and amount initialization

SET_MULTI_ITEM has one explicit PROLONGATION reference in the reviewed body. It includes the operation in a shared list with WOFF, REST, CAPITALIZATION and CLOSE and initializes TRN_AMOUNT using GET_LOAN_AMOUNT in TOTAL mode.

This occurs within the common document-selection handling. Separate feature checks govern loan information, new information and payment-account routing. No configured PROLONGATION features enable those sections.

The calculation is a read of balances, not a disbursement, principal repayment or determination of the number of extension months.

### 2. Validate the loan

VALIDATE_ROW counts results from LOAN_REPORT_API.GET_LOAN_LOV_QUERY and separately fetches a matching LOAN_PORTFOLIO_LITE row. The common written-off restriction does not exempt PROLONGATION.

The NULL LOAN_LOV_QUERY causes the lookup helper to pipe a single error record with C0 = ERR. The controller counts records without filtering this sentinel, so the lookup count may equal one even though no eligibility query executed successfully. The portfolio lookup and other controls may still reject the request.

There is no dedicated maturity-extension check, old/new term comparison, amount-coverage check or eligible product list for PROLONGATION in the reviewed VALIDATE_ROW.

### 3. Validation-only execution

JUSTDOIT initializes and validates its records. For P_REQUEST = VALIDATE it conditionally requests CREATE through the shared voucher service when BOBACCOUNTING context differs from E, calls the collateral helper, requests FORMCLOSE and returns.

The operation has a NULL voucher query. No PROLONGATION-specific collateral action, financial movement or maturity update is established in this branch.

### 4. Maturity and schedule processing

PROLONGATION falls outside the CLOSE / DEL_FROM_NPL family, so an insert/update request would call DO_NEW before BOOK_NEW.

DO_NEW stages the common LAST_CALC_ACCESS_DATE change when applicable and runs other shared feature-gated logic. The maturity update is guarded by CAN_UPD_END_DATE:

~~~sql
loan_api.add_column_update('LOAN_END_DATE',
                           G_KTD.Bitme_Tar, ln.End_Date_New);
loan_api.add_column_update('LOAN_END_DATE_T',
                           G_KTS.Vade_Tar, ln.End_Date_New);
loan_api.add_column_update('LOAN_END_DATE_O',
                           G_KOP.Bitme_Tar, ln.End_Date_New);
~~~

These are the actual shared mappings for contract, facility and plan maturity. **The guard is not enabled for PROLONGATION in the supplied configuration.** The shared term field event that computes ADD_MONTHS(BEGIN_DATE_NEW, TERMS_NEW) is also guarded by CAN_UPD_END_DATE.

Ordinary schedule preparation in UPDATE_PAYMENT_PLAN and replacement in DO_NEW are gated by KRD2204_1. That feature is not configured here. The controller therefore does not establish a PROLONGATION-specific copy, regeneration or application of plan details.

### 5. Tranche and common processing

The active tranche branch of DO_NEW accepts defined payment/schedule operations and an explicit no-action list. PROLONGATION belongs to neither. When WITH_TRANCHE_INFO_YN = Y and execution reaches this dispatch, the error helper is invoked for an undeclared operation.

For a non-tranche contract, shared CREATE_ACCOUNT and FINALIZE_ADDTIONAL_PROCESS can execute. Account creation is conditional on account configuration; common processing is not proof that maturity changed.

### 6. Booking and history

BOOK_NEW counts GL_JOURNAL_LINES and conditionally requests POST if rows exist and accounting context permits. The NULL voucher query still applies.

For G_CALLER IN (APEX,SS), PLAN_CONTROL = Y invokes [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control). This is a consistency check, not a request to extend maturity or generate a new repayment schedule.

The remaining common steps create loan history, invoke applicable APEX/SS overdue correction, process documents and request final transaction state. A history row labelled PROLONGATION or a closed workflow is not evidence of an actual contractual extension.

## Header Amount

The active SET_MULTI_ITEM branch calls:

~~~sql
S#('TRN_AMOUNT',
   loan_api.get_loan_amount(
       p_doc_no      => l_doc_no,
       p_amount_type => 'TOTAL',
       p_date        => glbl.getsysdate));
~~~

[GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount) in TOTAL mode uses the absolute current net balance per eligible linked account, including daily debit and credit movements. It does not apply the IS_PAYABLE filter used by DEBT and DUE modes. No P_OPER_TYPE is supplied in this call, so the optional operation-specific allocation filter is absent.

According to the existing body-based API reference, TOTAL does not perform currency conversion, explicitly exclude closed account records, or obtain a historical balance using P_DATE. Nonzero account amounts and valid configuration cardinality matter to the result.

### Example

Assume the following same-currency balances and unique valid configuration rows.

| Account | Absolute net balance (AZN) |
|---|---:|
| Regular principal | 8,000 |
| Overdue principal | 1,000 |
| Interest | 300 |
| Nonpayable limit | 2,000 |
| TOTAL header amount | 11,300 |
| Outstanding principal | 9,000 |

The header amount is not necessarily the principal to be rescheduled. A limit balance may contribute to TOTAL even though it is not payable debt. This is illustrative arithmetic, not a tested database result.

## Separate OAPI Path

The supplied OAPI_LOAN body exposes PROLONGATELOAN. The wrapper calls INIT and delegates to LOAN_OPERATION with P_TRN_TYPE = PROL_LOAN; its exception handler calls ERRCATCH.

LOAN_OPERATION allocates a transaction FID, logs the request, validates input and stops when the response code is not 000. The common JSON parser reads contractNo, endDate, interestRate, scheduleType, restructType, reversePenaltyAmount, reverseOvdCalcIntAmount and other fields.

The exact required-field matrix for PROL_LOAN was not supplied as a verified deployment configuration.

The procedure obtains the contract from CO_CONTRACT_LOANS_LITE by MUKAVELE_NO and the existing plan from KRD_ODEME_PLAN by SENED_NO. The shared code substitutes written-off balance fields for ordinary ones when LOAN_STATUS_FOR_BR = WOFF; this is not proof that a written-off loan is eligible for prolongation.

### 1. Operation family and codes

The main branch handles PROL_LOAN, REST_LOAN and some CHANGE_INT_RATE requests together. For PROL_LOAN the active code initializes L_APP_OP_TYPE = 2 and does not change it through the REST_LOAN-only branch.

| Value | Meaning established by source |
|---|---|
| PROL_LOAN | External API operation name |
| L_APP_OP_TYPE = 2 | Actual value passed to 2219 P_ISLEM_TIP for PROL_LOAN |
| M.RESTRUCTTYPE | Request value passed separately to P_REST_TYPE |
| PROLONGATION / FID 22 | Separate 2204 configuration |

Comments describe several historical operation-type mappings, including one that labels code 1 prolongation and code 2 ordinary restructuring, and another that labels restructType 2 prolongation. Do not use those comments to override the active assignment. The deployed 2219 code interpretation requires confirmation.

### 2. Amounts

For PROL_LOAN the shared branch computes:

~~~text
principal = -CK_AMOUNT - CT_AMOUNT
interest_related =
    -CKF_AMOUNT - CTA_AMOUNT - CTH_AMOUNT
    - CTVB_AMOUNT - CKFD_AMOUNT - CTHD_AMOUNT - CTC_AMOUNT
    - NVL(reverseOvdCalcIntAmount,0)
    - NVL(reversePenaltyAmount,0)
~~~

The calculation assumes the source balance signs. Unlike 2204 TOTAL it selects explicit fields and subtracts requested reversal amounts from the interest-related total. There is no explicit zero floor or NVL on each source balance in this expression.

For REST_LOAN only, INTERESTAMOUNTTYPE may switch to operation type 5 with zero interest-related amount or to type 3 with the interest-related amount added to principal. PROL_LOAN does not enter that REST_LOAN-specific capitalization/frozen branch.

### 3. Dates, rate and grace

For PROL_LOAN, the procedure calls GET_PYM_STARTDATE with the loan document, old principal start date and existing facility maturity. It overrides the incoming interest rate with the existing CK_INT_RATIO.

The requested endDate is retained for PROL_LOAN and converted through OAPI_CUSTOMER.TO_DATE_WITH_EXC. The CHANGE_INT_RATE branch instead substitutes the existing plan/facility end date.

For nonzero interest and old schedule types 11 or 12, the grace month count is recalculated against the requested end date. If that result is zero, the proposed schedule type becomes 1 for old type 11 or 3 for old type 12. When the rate is zero, the proposed schedule type is set to 3. Other cases pass the existing type. A NULL grace count is later passed as zero.

Neither the date-conversion call nor the existing-rate preservation is proof that a requested maturity is later than the current one. Verify the API validation configuration and 2219 execution body.

### 4. Register the 2219 header

The API calls APEX_KRD2219_0_API_P.INS_KRD2219_0 with the transaction ID, document, principal amount, current interest rate, derived payment start dates, requested maturity, old payment intervals, grace and account balances.

| Parameter | PROL_LOAN input |
|---|---|
| P_ISLEM_TIP | 2 |
| P_TEKLIF_TUTAR | Computed principal |
| P_FAIZ_ORAN | Existing CK_INT_RATIO |
| P_VADE_KBAS_TAR / P_VADE_FBAS_TAR | Derived payment start |
| P_BITME_TAR | Converted requested endDate |
| P_ODEME_PLAN_TIP | Existing plan type |
| P_VADE | 0 |
| P_OZEL_ODE_SAYI2 | NVL(calculated grace,0) |
| P_KREDI_ODEME_ARALIK / P_KREDI_FAIZ_ARALIK | Existing plan intervals |
| P_STATE | I |

The previous maturity, offer, rate, payment dates, plan type and intervals are also supplied in the old-value fields. The P_QALIQ_CEMI field sums absolute magnitudes of the listed balance components, rather than the reversal-adjusted interest total.

The API obtains the new header FID from APEX_KRD2219_0_COLL_P.G_NEW_FID and inserts the 2219_0x extension record. This includes reversal amounts, prior prolongation/restructuring dates, reserve ratios, memorandum ID, incoming and prior restructure types, and previous/current contract references.

## Schedule Generation

Unlike REST_LOAN, which reads explicit loanSchedules JSON rows, PROL_LOAN generates a proposed schedule through KRD_SKOR_GLBL.ODEME_PLAN_INS.

| Generator input | Value |
|---|---|
| P_ODEME_SART_LP | M.SCHEDULETYPE |
| P_TEKLIF_TUTAR | Computed principal |
| P_FAIZ_QAL | Computed reversal-adjusted interest-related amount |
| P_FAIZ_ORAN | Existing interest rate |
| P_VADE_KBAS_TAR / P_VADE_FBAS_TAR | Derived start date |
| P_BITME_TAR | Requested end date |
| P_OZEL_TAKSIT_SAYI | NVL(calculated grace,0) |
| Principal and interest periods | Existing intervals |
| P_ANNUNITET_MEBLEG | NULL |

The API reads ODEME_PLAN_TMP for the same SENED_NO, orders by NVL(ANAPARA_ODE_TAR, FAIZ_ODE_TAR), and inserts each row using APEX_KRD2219_1_API_P.INS_KRD2219_1. Each staged row carries principal and interest payment dates, amounts and remaining principal, linked to the new header and transaction FID.

### Header versus generator schedule-type asymmetry

The header uses the existing schedule type for PROL_LOAN, while the generator uses the calculated M.SCHEDULETYPE. They can differ even in the same transaction.

| Existing type | Rate | Grace condition | Header type | Generator type |
|---:|---|---|---:|---:|
| 1 | Nonzero | Not applicable | 1 | 1 |
| 1 | Zero | Not applicable | 1 | 3 |
| 11 | Nonzero | Recalculated grace = 0 | 11 | 1 |
| 12 | Nonzero | Recalculated grace = 0 | 12 | 3 |

These are consequences of the visible parameter assignments, not observed production defects. The downstream 2219 logic may normalize the header or validate consistency; that behavior has not been established.

### Illustrative balance calculation

Assume CK = -8,000, CT = -1,000, CKF = -200, CTA = -100, CTH = -50, CTC = -40 and remaining listed interest-related balances zero. Assume requested penalty reversal 20 and overdue calculated-interest reversal 10, all in AZN.

| Calculation | Result |
|---|---:|
| Principal passed to 2219 and schedule generator | 9,000 |
| Interest-related balance before reversal inputs | 390 |
| Reversal inputs | 30 |
| P_FAIZ_QAL | 360 |
| Header P_QALIQ_CEMI | 9,390 |

This is arithmetic for the API parameters, not a promise that the reversals or the proposed plan are posted. No particular repayment installment can be derived without the actual schedule algorithm and calendar.

After preparation the common API invokes TRN_BROKER.RMT_STARTTX, retrieves loan details and returns success or exception information. The 2219 controller, schedule-generator body and deployed accounting were not independently verified, so final maturity persistence, plan replacement and financial effects remain open.

## Accounting

The 2204 PROLONGATION operation has no VOUCHER_QUERY, QUERY_RESULT_TYPE or matching template. [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips the configured voucher-processing branch when the query is NULL.

No debit/credit accounts, journal amount, currency conversion or sequence can be assigned to this operation. PLAN_CONTROL = Y is not a posting rule.

The 2219 API path supplies interest-related balances and reversal parameters. Their presence does not prove that a particular account is debited or credited. Review 2219 accounting and execution separately, especially for accrued interest, overdue components and penalty reversal.

## Related Operations

| Mechanism | PROLONGATION (2204) | CHANGE_END_DATE (2204) | UPD_SCHEDULE (2204) | PROL_LOAN (OAPI) |
|---|---|---|---|---|
| Dedicated maturity path | Not configured | Feature-gated metadata updates | Existing maturity normally retained | Requested maturity passed to 2219 |
| Ordinary plan preparation | Not enabled | Configured | Configured | Separate generator and 2219 detail rows |
| Amount | TOTAL header initialization | Proposed plan context | Proposed plan context | Explicit principal and interest-related balances |
| Interest rate | No dedicated update | See operation configuration | See operation configuration | Existing rate preserved |
| Voucher | No query/template | No dedicated query/template | No dedicated query/template | 2219 accounting unverified |
| Final implementation status | Partial | Separate operation review | Separate operation review | Registration verified; execution unverified |

Related: [CHANGE_END_DATE](change-end-date.md), [UPD_SCHEDULE](upd-schedule.md), [REST](rest.md), [CAPITALIZATION](capitalization.md).

## Reversal

DELETE_CONTROL = Y enables configured deletion-sequence control. A conditional 2204 deletion follows the ordinary second-pass DO_ERASE and BOOK_ERASE order. The shared reversal service restores mapped changes associated with the transaction; tranche deletion can also be called when applicable.

No PROLONGATION-specific restoration of old maturity, old schedule or financial balances is established. A 2219 API transaction requires its own verified reversal workflow. Neither the 2204 configuration nor the common reverse-update call proves that 2219 plan or journal changes can be undone.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API.SET_MULTI_ITEM | TOTAL header amount |
| KRD2204_0_API.VALIDATE_ROW / JUSTDOIT | Shared conditional dispatch |
| LOAN_OPERATION_DESC | Operation and feature configuration |
| LOAN_REPORT_API.GET_LOAN_LOV_QUERY / IS_FEATURE_ACTIVE | Lookup and feature gates |
| LOAN_PORTFOLIO_LITE | Validation context |
| [LOAN_API.GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount) | TOTAL balance |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Shared plan consistency control |
| OAPI_LOAN.PROLONGATELOAN / LOAN_OPERATION | Separate external API |
| CO_CONTRACT_LOANS_LITE / KRD_ODEME_PLAN | Existing contract and plan |
| OAPI_CUSTOMER.TO_DATE_WITH_EXC | Date parsing |
| APEX_KRD2219_0_API_P / APEX_KRD2219_0X_API_P | 2219 header and extension registration |
| APEX_KRD2219_0_COLL_P.G_NEW_FID | Header identifier |
| KRD_SKOR_GLBL.ODEME_PLAN_INS / ODEME_PLAN_TMP | Proposed schedule generation |
| APEX_KRD2219_1_API_P | Proposed detail registration |
| TRN_BROKER | Transaction orchestration |

## Error Handling

The conditional 2204 path may reject invalid lookup counts, missing portfolio context, WOFF status, undeclared tranche operations or failed plan control. JUSTDOIT marks transaction error and delegates error handling; rollback is not established by the controller alone.

The separate OAPI path validates input, raises on missing or ambiguous contract/plan retrieval, converts dates through a shared helper and delegates exceptions to GLBL_OAPI.CATCH_EXCEPTION. The PROLONGATELOAN wrapper has its own ERRCATCH handler. Exact API required fields and downstream 2219 validation must be confirmed.

### Verification checklist

| Scenario | Evidence to obtain |
|---|---|
| 2204 initiating caller | Deployed APP_TRN_LIST, authorization, actual workflow |
| NULL LOV | Rejection of ERR sentinel before execution |
| Header TOTAL | Compare with payable debt and actual principal |
| Extension vs earlier date | Validate endDate greater than current maturity where required |
| Existing zero-rate loan | Compare header and generated schedule types |
| Existing type 11/12 with exhausted grace | Verify conversion and header/detail consistency |
| Overdue balance and reversals | Compare input totals, resulting schedule and actual journals |
| 2219 operation type | Confirm interpretation of active P_ISLEM_TIP = 2 and P_REST_TYPE |
| Plan application | Compare old/new contract, facility, plan maturity and paid/unpaid rows |
| Tranche-enabled loan | Confirm error behavior and supported alternative workflow |
| Reversal | Verify old dates, schedule, history and journals are restored |

These are QA hypotheses, not confirmed production defects. Source basis: supplied 2204 controller, operation/voucher exports, LOAN_REPORT_API lookup/feature source, separate OAPI_LOAN body and existing body-based LOAN_API documentation. The deployed 2219 execution controller, validation configuration and schedule generator were not independently verified. No runtime tests were performed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
