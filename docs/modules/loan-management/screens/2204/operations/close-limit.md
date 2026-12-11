# CLOSE_LIMIT — Limit closure

[← 2204 — Operations](../README.md#operations)

*Limitin sıfırlanması*

## Description

CLOSE_LIMIT is a named limit-reset operation in the 2204 configuration. Its intended business purpose is to remove remaining drawing capacity, not necessarily to settle the outstanding loan principal or close the entire contract.

**Implementation status: partially verified; originating workflow and financial effects require confirmation.** The reviewed 2204 controller does not contain an explicit CLOSE_LIMIT implementation. The operation is not listed for manual selection in the reviewed screen reference, has no dedicated eligibility query or voucher configuration, and is not accepted by the active tranche dispatch.

A separately reviewed OAPI_LOAN entry point uses the same operation name but registers a **2206** limit operation. It calculates the unused limit and requests a new remaining limit of zero. This is evidence of a separate API pathway, not proof that the 2204 definition executes that pathway or posts the expected balance movement.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Accounting](#accounting) · [Separate OAPI Path](#separate-oapi-path) · [Available Limit Reconciliation](#available-limit-reconciliation) · [Related Operations](#related-operations) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Established behavior |
|---|---|
| Business purpose | Limit reset, as named in the configuration |
| Manual selection | Not listed in the reviewed manual operation list |
| Eligible loan type | No CLOSE_LIMIT-specific lookup predicate established |
| Open contract / open LIM account | Not explicitly enforced by a dedicated CLOSE_LIMIT lookup |
| WOFF loan | Rejected by the common 2204 written-off status restriction |
| Operation amount | No dedicated 2204 amount input or calculation established |
| Tranche-enabled loan | Unsupported by the active DO_NEW tranche dispatch |
| Plan control | Y; subject to caller and execution conditions |
| Deletion-sequence control | Y |
| EOD operation definition | N |
| Voucher | No configured query or template |

Do not import the KX/KK/OV, KDATE, KR_STATUS or open LIM predicates from [DECREASE_LIMIT](decrease-limit.md) into this operation. The absent eligibility definition is not equivalent to eligibility for every loan.

Limit reset must be distinguished from three different states: zero **available** limit, zero **approved** commitment and a closed **account**. A facility with outstanding principal can have no remaining drawing capacity without the principal being extinguished. Whether subsequent repayment restores availability depends on the actual persistent business rule used by the executing service.

## Operation Configuration

| LOAN_OPERATION_DESC field | Value |
|---|---|
| FID | 19 |
| TRN_CALLER | 2204 |
| OPER_TYPE | CLOSE_LIMIT |
| OPER_TYPE_NAME | Limitin sıfırlanması |
| DELETE_CONTROL | Y |
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| IS_EOD_OPER_YN | N |
| APEX_CONDITIONS | NULL |
| LOAN_LOV_QUERY | NULL |
| PLAN_CONTROL | Y |
| Voucher templates | 0 in the supplied template export |

FID 19 is an operation-description identifier; it is not a transaction FID, nor is it the 2206 internal operation code 3.

The configuration row has no VALID column. Its existence does not establish authorization or availability through APP_TRN_LIST.

## Operation Fields

The standard 2204 header carries OPER_TYPE, DOC_NO, TX_FID and other common transaction attributes. No CLOSE_LIMIT-specific APEX_CONDITIONS are configured.

| Field or feature | Verified status |
|---|---|
| TRN_AMOUNT | No dedicated enablement or required amount established |
| NOT_ALLOCATED_TRN_AMOUNT | Not configured |
| KRD2204_2 | Not configured |
| PYMT_INFO / PYMT_ACC / OPEN_ALLOCATE | Not configured |
| KRD2204_1 | No configured ordinary-plan replacement |
| TRANCHE_NO | Not configured |

The reviewed LOAN_REPORT_API.IS_FEATURE_ACTIVE returns false when a matching operation definition with non-NULL APEX_CONDITIONS cannot be obtained. Do not infer a working form from the presence of shared header fields. See the [User Guide](../user-guide.md) for common screen actions only; it is not a verified CLOSE_LIMIT execution procedure.

## Operation Process

The following is a **conditional controller trace**, not an approved business workflow. It assumes a transaction has already been registered and dispatched to KRD2204_0_API.JUSTDOIT despite the absence of a demonstrated 2204 initiating route.

~~~mermaid
flowchart TD
    A["2204 header supplied by an unverified caller"] -.-> B["INIT and VALIDATE_ROW"]
    B --> C{"Validation-only request?"}
    C -->|Yes| D["Common CREATE request; NULL voucher query"]
    D --> E["FORMCLOSE and return"]
    C -->|No; I or U| F["DO_NEW before BOOK_NEW"]
    F --> G{"Tranche-enabled?"}
    G -->|Yes| H["Unsupported operation error"]
    G -->|No| I["Common metadata and account processing"]
    I --> J["BOOK_NEW: conditional POST and plan control"]
    J --> K["History and applicable overdue correction"]
    K --> L["Document and transaction finalization"]
~~~

### 1. Validation

VALIDATE_ROW counts rows from LOAN_REPORT_API.GET_LOAN_LOV_QUERY for the supplied document and operation. A zero count or multiple rows invokes the error helper. A single matching LOAN_PORTFOLIO_LITE record is also required.

The missing lookup has an important technical consequence. GET_LOAN_LOV_QUERY handles its NULL-query exception by piping one record with C0 = ERR and an explanatory C1. VALIDATE_ROW counts all returned records without explicitly excluding this sentinel. The count can therefore be one even though the configured loan lookup failed.

This does not guarantee that validation or authorization succeeds: the portfolio lookup, common WOFF restriction and other framework checks may reject the request. It does mean the row count is not sufficient evidence of successful loan eligibility validation.

The common WOFF exception list does not include CLOSE_LIMIT. No dedicated positivity, maximum-limit, principal-coverage or open-account check for CLOSE_LIMIT is present in the reviewed VALIDATE_ROW.

### 2. Validation-only request

For P_REQUEST = VALIDATE, JUSTDOIT conditionally calls LOAN_API.CREATE_JOURNAL_ENTRIES with CREATE unless the BOBACCOUNTING context equals E. It calls the common collateral helper and requests FORMCLOSE before returning.

The NULL voucher query prevents operation-configured journal preparation. No dedicated collateral-release action for CLOSE_LIMIT is established. This branch does not call the limit evaluator, modify the approved limit or perform DO_NEW.

### 3. Insert or update execution

For G_TXARG IN (I,U), JUSTDOIT first calls DO_NEW for operations outside the CLOSE / DEL_FROM_NPL family. CLOSE_LIMIT would follow this ordinary order if it reached the execution pass.

The direct EVALUATE_LIMIT_AMOUNT invocation in JUSTDOIT is restricted to DECREASE_LIMIT. It is not called for CLOSE_LIMIT by that branch.

DO_NEW clears additional-data state, obtains the header and initializes loan context. It stages common LAST_CALC_ACCESS_DATE metadata when applicable and may execute other common feature-gated processing.

The dedicated cumulative limit updates apply only to INCREASE_LIMIT and DECREASE_LIMIT. No CLOSE_LIMIT-specific update to LIMIT_INCREASED_AMOUNT, LIMIT_DECREASED_AMOUNT or TEKLIF_TUTAR is established. The CLOSE / DEL_FROM_NPL account-closure path is also distinct.

For a non-tranche contract the common CREATE_ACCOUNT service may run with the operation name and no explicit account selector; actual account creation depends on account configuration. FINALIZE_ADDTIONAL_PROCESS applies staged information. Neither call establishes a persistent zero-limit rule for CLOSE_LIMIT.

### 4. Tranche-enabled contracts

The active DO_NEW dispatch checks WITH_TRANCHE_INFO_YN = Y and handles supported repayment, schedule and no-action operation groups. INCREASE_LIMIT and DECREASE_LIMIT are explicitly present in the no-action branch. CLOSE_LIMIT is absent.

It consequently reaches the error helper with a message indicating an undeclared operation for a tranche-enabled contract. Earlier common work in DO_NEW does not establish that any such changes survive the error; transaction rollback behavior must be checked in the framework.

A commented historical example in another operation source invokes LOAN_TRANCHE_OPERATIONS.CHANGE_LIMIT with CLOSE_LIMIT, new limit zero and a linked transaction FID. That example is within a disabled block and does not demonstrate a live 2204 call or an active replacement for this error branch.

### 5. Booking and finalization

If DO_NEW returns normally, BOOK_NEW counts GL_JOURNAL_LINES for the transaction and conditionally requests POST. The NULL voucher query still applies. For G_CALLER IN (APEX,SS), PLAN_CONTROL = Y additionally enables LOAN_API.DO_PLAN_CONTROL.

Plan control is distinct from plan creation or repayment. The documented [DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) checks the relevant exclusion configuration and otherwise delegates to plan-error evaluation. It does not reset LIM or prove a limit was closed.

JUSTDOIT subsequently calls the common history service, applicable APEX/SS overdue correction, document processing and ENDPROCESS. A normal final state or history row labelled CLOSE_LIMIT is not proof of a financial limit movement.

## Accounting

CLOSE_LIMIT differs materially from the other configured limit-maintenance operations.

| Operation | Query | Template direction | Amount |
|---|---|---|---|
| INCREASE_LIMIT | SINGLE_ROW | Counter-account → LIM | Literal zero |
| DECREASE_LIMIT | SINGLE_ROW | LIM → counter-account | Literal zero |
| CLOSE_LIMIT | NULL | Not configured | Not configured |

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips its voucher-processing branch when VOUCHER_QUERY is NULL. This is not the same as a defined voucher whose amount is zero.

No CLOSE_LIMIT-specific debit or credit account, amount, currency conversion, journal sequence or requirement predicate can be established from the 2204 export. Do not borrow the accounting entry of CLOSE or DECREASE_LIMIT and label it as CLOSE_LIMIT.

For comparison, [CLOSE](close.md) has a dedicated limit-reduction component within its broader settlement and account-closure workflow. The shared LIMIT_EVALUATION mechanism also has its own transaction caller and accounting. Both must remain separately identifiable.

## Separate OAPI Path

The separately supplied OAPI_LOAN body contains CLOSELOANLIMIT, which initializes API context and delegates to LOAN_OPERATION with P_TRN_TYPE = CLOSE_LIMIT.

LOAN_OPERATION allocates a transaction identifier, logs the request, runs VALIDATE_INPUT and returns early when its response code differs from 000. It reads contract and other request fields from JSON and processes the limit-operation group.

| External operation code | 2206 internal operation type |
|---|---:|
| REDUCE_LIMIT | 1 |
| INCREASE_LIMIT | 2 |
| CLOSE_LIMIT | 3 |

The API code REDUCE_LIMIT must not be silently renamed DECREASE_LIMIT: that is the separate 2204 operation name.

### Remaining limit calculation

The API computes:

~~~text
remaining_limit = TEKLIF_TUTAR - (ABS(CK_AMOUNT) + ABS(CT_AMOUNT))
transaction_amount = remaining_limit
new_remaining_limit = remaining_limit - transaction_amount
~~~

For CLOSE_LIMIT it overrides the incoming transaction amount with the calculated remaining limit. When the inputs are non-NULL the new remaining limit is zero. The expression does not explicitly use NVL or GREATEST around the calculated remainder, or add cumulative increase and decrease fields. Its relationship to the effective offer and available-limit evaluator needs verification.

### Registration and dispatch

The API calls APEX_KRD2206_0_API_P.INS_KRD2206_0, not the 2204 controller, with the following principal parameters:

| Parameter | Value or source |
|---|---|
| P_SENED_NO | Contract document |
| P_ISLEM_TIP | 3 |
| P_LIMITKAPA_EH | H |
| P_TUTAR | NVL(calculated transaction amount, 0) |
| P_MOVCUD_LIMIT | TEKLIF_TUTAR |
| P_QALAN_LIMIT | Calculated remaining limit |
| P_YENI_QALAN_LIM | Calculated new remaining limit |
| P_LIM_EHT_HES | CL_ACC |
| P_KREDI_HESAP_NO | CK_ACC |
| P_TX_FID | Allocated transaction FID |
| P_STATE | I |

The literal H in P_LIMITKAPA_EH must not be interpreted as a physical account-closure instruction without the downstream implementation.

The common API path then calls TRN_BROKER.RMT_STARTTX, retrieves the contract through GETLOANBYCONTRACTNO and returns result information. The 2206 controller, its deployed voucher definitions, validations and reversal implementation were not available for this review. The API registration parameters do not establish actual ledger posting, account closure, or the meaning of a zero remaining limit after later repayment.

### Calculation example

Assume a contract with offer 10,000 AZN, CK outstanding magnitude 3,000 AZN and CT outstanding magnitude 500 AZN.

| Value | AZN |
|---|---:|
| Offer | 10,000 |
| Total outstanding principal magnitude | 3,500 |
| Calculated remaining limit | 6,500 |
| Requested limit reduction | 6,500 |
| Requested new remaining limit | 0 |

These are derived API input values, not a runtime test. The example does not show a principal repayment, a confirmed decrease of the physical LIM balance, a changed approved limit or a closed contract.

## Available Limit Reconciliation

The documented [EVALUATE_LIMIT_AMOUNT](../../../loan-api/api-reference.md#evaluate-limit-amount) selects qualifying open NORM KX/KK contracts with matching limit accounts. For a contract with future maturity and no open category 667, its available-limit target is the nonnegative rounded difference between effective approved limit and used principal. The effective approved limit includes the original offer plus cumulative increases minus cumulative decreases.

For maturity on or before the business date or an open category 667, the target is zero. A positive difference between actual LIM and target produces a debit to LIM and a credit to the counter-account; a negative difference produces the opposite direction.

Neither zero-target condition is explicitly set by CLOSE_LIMIT in the reviewed 2204 controller. A zero result of a standalone evaluation is not evidence of a CLOSE_LIMIT transaction. Likewise, the OAPI calculation and the evaluator are not identical formulas and must not be conflated.

A durable drawing restriction requires evidence of the stored commitment, maturity, category or other applicable control used by the downstream service. The 2204 CLOSE_LIMIT row and a zero API request alone do not establish such a control.

## Related Operations

| Behavior | INCREASE_LIMIT | DECREASE_LIMIT | CLOSE_LIMIT (2204) |
|---|---|---|---|
| Manual selection in reviewed reference | Listed | Listed | Not listed |
| Amount feature | Y | Y | Not configured |
| Dedicated metadata update | Cumulative increase | Cumulative decrease | Not established |
| Direct limit evaluator in JUSTDOIT | No | Before DO_NEW | No |
| Voucher amount | 0 | 0 | No query or template |
| Tranche dispatch | No-action branch | No-action branch | Unsupported-operation branch |
| PLAN_CONTROL | N | N | Y |
| DELETE_CONTROL | Y | Y | Y |

See [INCREASE_LIMIT](increase-limit.md), [DECREASE_LIMIT](decrease-limit.md) and [CLOSE](close.md) for the implemented mechanisms in those operations.

## Reversal

The configured DELETE_CONTROL = Y requests deletion-sequence control; it does not establish that a CLOSE_LIMIT financial movement exists or can be reversed successfully.

On the conditional 2204 deletion path, CLOSE_LIMIT follows the ordinary second-pass DO_ERASE and BOOK_ERASE order. DO_ERASE may call the shared tranche deletion service when tranche information is enabled and invokes LOAN_API.REVERSE_UPDATE for the transaction. It does not use the CLOSE / DEL_FROM_NPL-specific account reopening or collateral reversal path.

BOOK_ERASE conditionally requests journal handling according to the common transaction state and accounting logic. No dedicated restoration of the original drawing capacity is established. A separate 2206 transaction must be reversed through its own verified workflow rather than assuming the 2204 reversal can undo it.

## Dependencies

| Object | Responsibility |
|---|---|
| KRD2204_0_API | Conditional shared validation, execution and deletion |
| LOAN_OPERATION_DESC | 2204 operation definition and feature flags |
| SSV_KRD2204_0_LOG / SS_KRD2204_0_LOG | Operation header and transaction identity |
| LOAN_PORTFOLIO_LITE | Loan context used by validation |
| LOAN_REPORT_API.GET_LOAN_LOV_QUERY | Loan-selection lookup and error sentinel |
| LOAN_REPORT_API.IS_FEATURE_ACTIVE | Operation feature gates |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Conditional voucher handling |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply staged metadata |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Common plan validation |
| [LOAN_API.EVALUATE_LIMIT_AMOUNT](../../../loan-api/api-reference.md#evaluate-limit-amount) | Separate available-limit reconciliation |
| GL_JOURNAL_LINES | Existing journal-line check |
| OAPI_LOAN.CLOSELOANLIMIT / LOAN_OPERATION | Separate API registration path |
| CO_CONTRACT_LOANS_LITE | API contract context |
| APEX_KRD2206_0_API_P.INS_KRD2206_0 | 2206 registration |
| TRN_BROKER | Transaction orchestration |

## Error Handling

The 2204 controller may reject invalid lookup counts, missing portfolio context, written-off status, tranche-enabled dispatch or common plan-control failures. Its exception handler marks the transaction error and invokes the shared error helper; an explicit rollback is not shown in JUSTDOIT.

The OAPI path delegates validation and exception handling to its shared API services. Do not assume that a successfully generated transaction FID or a returned contract JSON is proof that the intended accounting is complete.

### Verification checklist

| Scenario | Evidence to obtain |
|---|---|
| Manual operation list | Confirm deployed visibility and authorization for caller 2204 |
| Null LOV | Confirm error sentinel is rejected upstream rather than counted as a valid loan |
| Non-tranche 2204 request | Identify actual caller; capture metadata and LIM before/after |
| Tranche-enabled 2204 request | Verify unsupported-operation handling and rollback |
| 2206 API request with positive remainder | Trace registration, approval, committed balances and journal direction |
| Zero, negative or NULL calculated remainder | Verify deployed validation and error response |
| Prior cumulative changes | Compare OAPI remainder against effective approved and available limit |
| Principal repayment after limit closure | Establish whether availability reopens |
| Deletion | Verify metadata, account balances and linked journal reversal |
| Plan control | Establish what it checks and whether failures block finalization |

These are proposed QA scenarios, not observed production defects. Source basis: supplied 2204 controller, operation and voucher exports, LOAN_REPORT_API lookup/feature implementation, separate OAPI_LOAN source and existing body-based LOAN_API documentation. The manual-selection status is inherited from the reviewed repository reference. The 2206 execution body and current deployment configuration have not been verified; no runtime test was performed.

[Shared technical reference](../technical-reference.md) · [Troubleshooting](../error-handling.md)
