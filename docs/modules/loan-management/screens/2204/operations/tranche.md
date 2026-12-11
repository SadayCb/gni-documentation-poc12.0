# TRANCHE — Loan or tranche disbursement

[← 2204 — Operations](../README.md#operations)

*Kreditin təkrar verilməsi*

## Description

TRANCHE disburses principal under an existing eligible loan contract. Despite its operation name, it serves both ordinary loans and contracts with separate tranche records. The operation can perform the initial draw or a subsequent draw depending on the product and disbursement status.

The ordinary route prepares a loan-level repayment plan. The tranche-enabled route creates a tranche or adds its principal to a configured main tranche through LOAN_TRANCHE_API. The operation also handles applicable interest charges, initial commission schedules, credit-limit accounting and cumulative disbursement metadata.

TRANCHE is distinct from [DISBURSE_LOAN](disburse-loan.md), whose initiating workflow and complete accounting mapping have not been established in the reviewed configuration.

**On this page:** [Business Rules](#business-rules) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Ordinary Payment Plan](#ordinary-payment-plan) · [Tranche Creation](#tranche-creation) · [Commission](#commission) · [Accounting](#accounting) · [API Integration](#api-integration) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

### Eligible contracts

| Loan type (KREDIT_KHAT) | Eligible KR_STATUS |
|---|---|
| KX, OV, KK | A, B, C |
| KR, LZ | A |

For both groups, KDATE must be NULL and LOAN_STATUS must not be WOFF. The configured NOT IN predicate also excludes a NULL status. A subsequent draw of a KR/LZ loan already in status B or C is not supported by this lookup.

VALIDATE_ROW requires a single eligible lookup result and a matching LOAN_PORTFOLIO_LITE record. It rejects TRN_AMOUNT <= 0. That comparison does not independently reject NULL, although the amount field is required by the form metadata.

A separate check for KX/OV amount exceeding the absolute limit balance is present but disabled by the condition 1 = 2. Do not claim that this controller enforces available-limit sufficiency. Approved principal, effective limits and authorization need independent validation.

### Operation controls

| Parameter | Value / effect |
|---|---|
| NOT_ALLOCATED_TRN_AMOUNT | Y — principal independent of repayment allocation |
| KRD2204_1 | Enabled when WITH_TRANCHE_INFO = N |
| TRANCHE | Enabled when WITH_TRANCHE_INFO = Y |
| PLAN_CONTROL | Y |
| DELETE_CONTROL | Y |
| IS_EOD_OPER_YN | N |
| Accounting query | SINGLE_ROW; four DEFAULT-group templates |

TRANCHE is not a repayment. The principal is retained in the header even when the shared account allocator receives a zero request.

## Operation Fields

<a id="operation-fields-and-process"></a>

| Field / region | Meaning | Behavior |
|---|---|---|
| OPER_TYPE | Operation type | TRANCHE |
| DOC_NO | Loan document | Select eligible contract |
| TRN_AMOUNT | Disbursement principal | Defaults to offered amount for non-KX/OV/KK loans; read-only under that condition |
| PYMT_BRANCH_NO / PYMT_CUSTOMER_NO / PYMT_ACCOUNT_NO | Payment-account coordinates | Initially populated from facility |
| ALLOCATE_TYPE | Allocation type | Set to 1 at document selection |
| HAS_COM_SCHEDULE | Commission schedule flag | Enabled for initial status A |
| COM_AMOUNT | Commission amount | Initial status A; required when commission schedule flag is Y; read-only when flag is N |
| INT_COM_AMOUNT | Interest charge | Read-only; derived by range when applicable |
| TRANCHE_TYPE | Tranche configuration | Enabled for tranche-aware contracts; LOV_TRANCHE_TYPES |
| TRANCHE_TERM | Caller-defined term | Editable only for a configured MANUAL term |
| KRD2204_2 | Account details | Account context, not a principal-repayment allocation |
| KRD2204_1 | Ordinary schedule | Conditional ordinary-loan preview |

The metadata marks TRANCHE_TERM required when the TRANCHE and PYMT_INFO features apply, but makes it read-only when the configured term is not MANUAL. The shared creation method rejects a non-NULL supplied term for a non-MANUAL configuration. Verify how the form clears or supplies this value for each tranche type.

The field metadata and operation definition describe intended control behavior; exact screen rendering and role permissions depend on deployment.

## Operation Process

```mermaid
flowchart TD
    A["Select eligible contract"] --> B["Set principal and destination account"]
    B --> C["Resolve applicable commission and tranche type"]
    C --> D["Prepare account detail with zero allocation"]
    D --> E{"Tranche-enabled?"}
    E -->|No| F["Prepare ordinary payment plan"]
    E -->|Yes| G["Prepare tranche creation parameters"]
    F --> H["Save and submit"]
    G --> H
    H -.-> I["Authorized transaction dispatch"]
    I --> J["Validate and prepare vouchers"]
    J --> K["DO_NEW — apply ordinary plan if enabled"]
    K --> L["Create initial commission plan if applicable"]
    L --> M["CREATE_TRANCHE if tranche-enabled"]
    M --> N["Finalize status and cumulative amounts"]
    N --> O["BOOK_NEW — post and check plan"]
    O --> P["History and applicable overdue correction"]
```

This is a controller-level flow, not an executed trace or a guarantee of approval or posting.

### 1. Select loan and principal

SET_MULTI_ITEM loads the contract, facility and plan context, initializes DESCRIPTION and ALLOCATE_TYPE, and sets TRN_AMOUNT to TEKLIF_TUTAR for applicable non-credit-line types. KX/OV/KK allow amount entry subject to other controls.

PYMT_ACC is enabled. The controller initializes payment coordinates using ODENIS_SUBE_KOD, ODENIS_MUSTERI_NO and ODENIS_HESAP_NO. CHECK_PYMT_ACC compares the selected account currency to DOVIZ_KOD_LP. A mismatch clears the amount and KRD2204_2 collection and emits a message.

### 2. Prepare account detail and charges

The special tranche repayment ALLOCATE dispatch is for PAYMENT, LP_PAYMENT, WOFF, WOFF_PAYMENT and CLOSE, not TRANCHE. The disbursement uses the generic standard amount-event path even for a tranche-enabled contract.

When INT_CALC_METHOD = BY_RANGE, the amount-change handler calls GET_AMOUNT_BY_RANGE with TRANCHE, INT and the requested principal. It then calls the ordinary account-detail allocator with zero because NOT_ALLOCATED_TRN_AMOUNT is active.

For example:

| Item | Amount (AZN) |
|---|---:|
| Requested draw (TRN_AMOUNT) | 1,000 |
| Request passed to ordinary allocator | 0 |
| Allocated repayment | 0 |
| Disbursement principal | 1,000 |

The helper can return account balances and plan information without any repayment. The controller does not overwrite the header principal with the resulting allocation sum. Actual disbursement is determined by the header-based voucher and application path.

### 3. Save and execute

Use the [2204 User Guide](../user-guide.md#save-and-approval) for common submission steps.

JUSTDOIT validates the header and, in VALIDATE mode, requests CREATE journal processing where the accounting context permits. In insert/update execution, TRANCHE follows DO_NEW before BOOK_NEW, unlike CLOSE.

DO_NEW replaces the ordinary plan where enabled, performs the initial commission branch, calls CREATE_TRANCHE when WITH_TRANCHE_INFO_YN = Y, and stages disbursement metadata. The shared CREATE_ACCOUNT service is then invoked with TRANCHE and no specific account-type selector. Its actual created-account set is controlled by CREATION_OPER_TYPE and creation conditions; required voucher account references must already be resolvable during validation.

### 4. Finalize metadata and posting

| Mapped tag | New value |
|---|---|
| TRANCHE_STATUS | B (old value: KR_STATUS) |
| TRANCHE_AMOUNT | NVL(KRD_TESIS.TRANSH_TUTAR,0) + header TRN_AMOUNT |
| COMMISION_AMOUNT | NVL(KRD_TESIS.KR_KOM_GELIR,0) + NVL(COM_AMOUNT,0) |
| LOAN_END_DATE_O | Maximum resulting ordinary plan date when the ordinary plan feature applies |

On initial status A, the commission branch also stages HAS_COMMISION_PAYMENT_PLAN, and conditionally COM_PYMT_AMOUNT. Common processing stages LAST_CALC_ACCESS_DATE to logical date minus one if the original value is non-NULL.

FINALIZE_ADDTIONAL_PROCESS applies the mapped fields. The mapping configuration determines the physical target columns. BOOK_NEW requests POST when existing journal lines and accounting context permit and invokes plan control for applicable APEX/SS callers. History and applicable overdue correction follow.

The controller does not explicitly commit or roll back this execution block. Verify actual posting, principal, destination funds, plan and tranche data before treating the operation as completed.

## Ordinary Payment Plan

When the ordinary feature is active, UPDATE_PAYMENT_PLAN reads plan-enabled account groups MAIN and INT from the account projection, calculates remaining amounts from balances minus staged payments, and copies existing loan-plan rows. Applicable alignment uses the shared DO_SCHEDULE_ALLIGNMENT helper.

### Existing maturity before the logical date

If BITME_TAR is earlier than the logical business date, the controller does not enter the explicit TRANCHE generation branch. Instead it updates the logical-date MAIN row by adding the new principal and setting IS_CLOSED to N, or inserts a new open row if none matches. It performs corresponding INT-row handling using the calculated remaining interest.

The account types are resolved by the existing loan status. This is a logical-date plan adjustment, not a contractual extension.

### Existing maturity on or after the logical date

The generation branch uses the existing contract and schedule parameters, floating-rate and stop information where applicable. The controller:

1. Resolves principal and interest first-payment dates via [GET_PYM_STARTDATE](../../../loan-api/api-reference.md#get-pym-startdate), passing P_CHECK_IS_CLOSED = N for TRANCHE.
2. Uses the earlier first-payment date or logical date as its generation start.
3. For initial status A, uses KRD_ODEME_PLAN.MAIN_GRACE_PERIOD and INT_GRACE_PERIOD. Otherwise [GET_GRACE_INFO](../../../loan-api/api-reference.md#get-grace-info) derives grace periods from future open zero-amount grace rows.
4. Adds the new principal to the remaining principal amount and increases temporary remaining amounts by the new draw.
5. Calls [CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) with schedule type, dates, interest rate/convention, payment periods, grace settings and applicable rate/stop collections.
6. Deletes temporary rows at or after the calculated regeneration boundary and inserts generated MAIN/INT rows with status-specific account types.

For example, assume an existing eligible regular principal balance of 600 and a new draw of 400. With zero repayment allocation, the generation principal input becomes 1,000. The actual installments depend on the schedule type, rates, dates and product configuration; this is not an annuity calculation or an executed test.

DO_NEW snapshots LOAN_PAYMENT_PLAN, deletes the current document rows and replaces them from nondeleted SS_KRD2204_1_LOG records. The generated schedule is staged until application. CREATE_SCHEDULE also maintains an autonomous request log, which can survive an outer rollback.

## Tranche Creation

For a contract with WITH_TRANCHE_INFO_YN = Y, DO_NEW calls [LOAN_TRANCHE_API.CREATE_TRANCHE](../../../loan-tranche-api/api-reference.md#create-tranche). The ordinary plan feature is inactive in this configuration.

| Parameter | Value |
|---|---|
| P_DOC_NO | Header DOC_NO |
| P_TRANCHE_TYPE | Header TRANCHE_TYPE |
| P_TRACNHE_TERM | Header TRANCHE_TERM (source spelling retained) |
| P_TRANCHE_AMOUNT | Header TRN_AMOUNT |
| P_INT_AMOUNT | Header INT_COM_AMOUNT |
| P_TX_FID | Header TX_FID |
| P_DATE | Logical business date |

The lower-level service resolves LOAN_TRANCHE_PARAMETERS by the loan's COMBINATION_NO and tranche type. It loads the contract plan configuration and calculates grace, maturity, payment dates and merge association.

### Configuration and term rules

| Parameter | Role |
|---|---|
| MERGE_TYPE | Immediate main-tranche merge, deferred merge token or no merge |
| SCHEDULE_CREATION_TYPE | WITH_PAYMENT_PLAN = Y only when value is TRANCHE |
| GRACE_TYPE | Grace-end date calculation |
| TERM_TYPE | Configured term or MANUAL |
| INT_CREATION_TYPE | Interest-invoice/payment date rule |
| INT_RATIO | Stored tranche rate |

MANUAL requires a term matching uppercase M/D/Y followed by digits, e.g. M6 or D30. Other configured terms reject a non-NULL caller term. [CALCULATE_DATE](../../../loan-tranche-api/api-reference.md#calculate-date) interprets built-in period tokens and configured LOAN_TRANCHE_PERIODS rules with payment-day alignment and maturity modes. Actual dynamic rules need their configuration.

### Immediate merge into an existing main tranche

When MERGE_TYPE = TRANCHE, the service looks for a self-linked main tranche (TRANCHE_NO = MAIN_TRANCHE_NO).

If one exists:

- Snapshot its LOAN_TRANCHE_INFO and LOAN_TRANCHE_PAYMENT_PLAN.
- Call CREATE_TRANCHE_HISTORY with positive principal and initial interest deltas for that destination.
- If it has a plan, regenerate the applicable remaining plan using original regular principal plus the new principal, and preserve the saved final MAIN paid amount/date.
- For BY_RANGE, keep existing interest-plan rows and add the positive initial interest charge at the configured invoice date; insert a matching zero MAIN row if required.
- Insert the new tranche record with original TRANCHE_AMOUNT but zero live MAIN_AMOUNT and INT_AMOUNT, linking it to the destination.

Example: an existing main tranche holds 500 principal. A new draw of 200 makes its principal 700 through the history update. The new record retains original TRANCHE_AMOUNT = 200 but MAIN_AMOUNT = 0. Counting both the destination balance and the original draw amount as outstanding would double-count the new principal.

### First main tranche, deferred merge and independent creation

If no self-linked main tranche exists for a non-NULL merge type, the new record becomes self-linked using P_TX_FID. If the merge type is a deferred token and a main tranche exists, the new record has a calculated MERGE_DATE and no immediate main-tranche association. A NULL merge type does not assign that association or date.

The service inserts LOAN_TRANCHE_INFO and initial LOAN_TRANCHE_OPERATION_HISTORY. P_TX_FID serves as the new TRANCHE_NO and transaction identity.

| Path | New record's live principal | Initial plan behavior |
|---|---|---|
| Immediate merge with destination | 0 | Destination plan handled if enabled |
| MERGE_TYPE = TRANCHE without destination | Draw amount | Early return; independent creation branch not reached |
| Deferred or no merge | Draw amount | Generate independent plan when WITH_PAYMENT_PLAN = Y |

For the independent schedule path the service derives initial payment date and maturity and calls CREATE_SCHEDULE. The local interest-rate argument is not assigned from the parameter or contract in that reachable branch, except that ON_DUE_DAY explicitly sets zero. The master record stores INT_RATIO separately. The shared generator normalizes NULL rate to zero. Confirm whether the intended initial schedule requires a nonzero rate.

The source also validates the manual term after the immediate-merge destination changes. The surrounding transaction must handle a later validation failure. No independent commit, rollback or journal posting is performed by CREATE_TRANCHE.

Related lifecycle methods: [DO_MERGE_TRANCHE](../../../loan-tranche-api/api-reference.md#do-merge-tranche), [DO_PAYMENT_PLAN_CREATION](../../../loan-tranche-api/api-reference.md#do-payment-plan-creation). These are separate methods, not additional direct calls from the 2204 TRANCHE branch.

## Commission

### Interest charge (INT_COM_AMOUNT)

For BY_RANGE, [GET_AMOUNT_BY_RANGE](../../../loan-api/api-reference.md#get-amount-by-range) resolves LOAN_AMOUNT_RANGE_INFO by operation TRANCHE, account type INT and inclusive amount bounds. The form does not pass a specific tranche type; only generic NULL tranche-type rows match that call.

The function returns a configured amount, not an amount calculated by multiplying a percentage. Exactly one row must match; overlapping inclusive ranges or a missing range invoke error handling.

For illustration, if the configured interval containing a draw of 1,000 returns 25, INT_COM_AMOUNT becomes 25. That value is passed as initial interest to CREATE_TRANCHE and used in the interest-income voucher. The actual range values must come from authorized configuration.

### Initial commission (COM_AMOUNT)

This is separate from INT_COM_AMOUNT. When the contract's original KR_STATUS = A and COM_AMOUNT > 0 and HAS_COM_SCHEDULE = Y:

1. Snapshot KRD_KOM_PLAN_DETAY.
2. Call [GET_COMMISSION_SCHEDULE](../../../loan-api/api-reference.md#get-commission-schedule) with facility TESIS_TAR, VADE_TAR, header COM_AMOUNT and contract INT_CALC_TYPE.
3. Insert the returned installments with ANAPARA_FAIZ = A, DURUM = A, transaction FID, payment date and remaining amount.
4. Stage COM_PYMT_AMOUNT from KR_KOM_GELIR_ODE to NVL(KR_KOM_GELIR,0) + COM_AMOUNT.

For initial status A the schedule flag is staged regardless of whether positive commission rows were created. For every TRANCHE the accumulated COMMISION_AMOUNT is increased by NVL(COM_AMOUNT,0).

The commission generator allocates the supplied total across monthly periods. Nonfinal shares are truncated to two decimals; the last stored row receives the remaining amount. For equal assumed day counts and commission 100, illustrative shares are 33.33, 33.33 and 33.34. Schedule dates are resolved through the month-end business-calendar rule, not necessarily capped at maturity.

The positive COM_AMOUNT voucher is independent of the commission-plan flag and initial-status branch. Normal form controls restrict commission entry, but verify consistency when a header is supplied by another caller.

## Accounting

TRANCHE uses one SINGLE_ROW query and four DEFAULT-group voucher templates. Two templates have requirement expressions, three supply explicit local amounts on both sides and none has an explicit sequence ID.

### Voucher input

The query joins one active TRANCHE header, KRD_TEKLIF_DETAY and KRD_TESIS for the transaction. It excludes deleted and NULL header states.

| Output | Meaning |
|---|---|
| P_MAIN_ACC | Contract principal account |
| P_AMOUNT | Header TRN_AMOUNT |
| P_AMOUNT_LC | TRN_AMOUNT × contract currency rate |
| P_PYM_BRANCH_NO / P_PYM_CUSTOMER_NO / P_PYM_ACC | Header destination with individual facility fallbacks |
| P_LIM_ACC | Contract limit account |
| P_COUNTER_ACC / P_COUNTER_SUB | Passive counter-account and facility currency subaccount |
| P_INT_ACC / P_INT_AMOUNT | Facility interest account and header INT_COM_AMOUNT |
| P_INCOME_ACC | INT_INCOME matrix account, base MAIN |
| P_COM_ACC / P_COM_AMOUNT | Facility commission account and NVL(COM_AMOUNT,0) |

Notably the fallback customer for P_PYM_CUSTOMER_NO is facility MUSTERI_NO, not ODENIS_MUSTERI_NO. The form defaults the header from ODENIS_MUSTERI_NO; verify fallback behavior when the payment customer differs from the loan customer.

### Four configured movements

| Movement | Debit | Credit | Nominal amount (both sides) | Requirement |
|---|---|---|---|---|
| Principal disbursement | MAIN | Payment account | P_AMOUNT | Default true |
| Limit usage | LIM | Passive counter-account | P_AMOUNT | P_LOAN_TYPE IN (KX, KK) |
| Interest charge | INT | INT_INCOME | P_INT_AMOUNT | Default true |
| Commission collection | Payment account | COM | P_COM_AMOUNT | P_COM_AMOUNT > 0 |

The limit template has no OV condition, although OV is eligible in the loan lookup. Do not assume all credit-line products use the same limit movement.

Principal and limit templates explicitly use P_AMOUNT_LC on both sides. The interest template uses P_INT_AMOUNT for both nominal and explicit local amounts, with the income subaccount using P_COUNTER_SUB (facility currency convention). Commission leaves both local amounts blank, so the journal service derives them independently.

For foreign-currency loans, verify the units of INT_COM_AMOUNT and the actual interest/income account currencies. The template does not multiply P_INT_AMOUNT by the contract rate. The unconditional interest template can be mapped even when the charge is NULL or zero; the journal service filters rows with a zero sum of nominal debit and credit.

### Example — draw of 1,000 AZN

Assume an eligible KX contract, matching local-currency account configuration, initial status A, range-based interest charge 25 and positive initial commission 50.

| Debit | Credit | Amount (AZN) |
|---|---|---:|
| MAIN | Payment account | 1,000 |
| LIM | Passive counter-account | 1,000 |
| INT | INT_INCOME | 25 |
| Payment account | COM | 50 |

Assuming the same destination/funding account and successful posting, the net credit to that account is 950, the principal movement is 1,000, the separate limit movement is 1,000 and the interest-account debit is 25. The commission-plan creation is not itself a further cash debit. These are illustrative account roles, not a guaranteed product pricing or ledger outcome.

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) resolves the query and templates. [GET_VOUCHER_DATA_FROM_QUERY](../../../loan-api/api-reference.md#get-voucher-data-from-query) requires exactly one row for SINGLE_ROW. [DO_JOURNAL_ENTRY](../../../loan-api/api-reference.md#do-journal-entry) applies supplied local amounts or derived conversion and delegates journal creation/posting. Verify actual journals, account identities and transaction state.

## API Integration

TRANCHE is not exclusively a manual screen operation. [LOAN_API.DO_CREATE_TRANCHE](../../../loan-api/api-reference.md#do-create-tranche) is a shared CREATE/DELETE entry point that locates a loan by MUKAVELE_NO.

For ordinary creation, it sets caller OAPI, creates a TRANCHE header with standard allocation and no commission schedule, invokes UPDATE_PAYMENT_PLAN and JUSTDOIT (VALIDATE and execution). It does not forward tranche type, term or interest commission to the ordinary header path.

For a tranche-aware contract it delegates to [LOAN_TRANCHE_API.DO_CREATE_TRANCHE](../../../loan-tranche-api/api-reference.md#do-create-tranche). This wrapper requires a non-NULL tranche type and amount, derives a BY_RANGE interest charge only if the caller has supplied NULL, creates the header and invokes the same controller validation and execution. An explicit zero interest charge is preserved.

Neither wrapper is the lower-level CREATE_TRANCHE mutation routine. The wrappers do not independently establish authorization, positive amount or successful posting. The previously reviewed package references record duplicate local declarations in both wrappers; current compilation has not been verified.

## Reversal

For authorized original-transaction deletion, DO_ERASE invokes [LOAN_TRANCHE_API.DO_DELETE_OPERATION](../../../loan-tranche-api/api-reference.md#do-delete-operation) when the current tranche flag is Y, then [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update). The tranche deletion service restores available snapshots and deletes applicable transaction-linked tranche/history records. Immediate-merge destination snapshots are particularly important.

The shared reversal service restores mapped OLD values and logged tables, including ordinary and commission plans where snapshots exist. BOOK_ERASE conditionally requests journal erasure. DELETE_CONTROL = Y enables the later-operation history-sequence check for the same document and date. It is not deletion authorization.

See the [shared reversal mechanism](../technical-reference.md#reversal). Verify the original journal, principal, destination account, limit, commission and tranche history rather than assuming a complete rollback.

## Dependencies

### Controller procedures

Package: GAIA.KRD2204_0_API

| Procedure | Responsibility |
|---|---|
| VALIDATE_ROW | Eligible loan and positive-amount comparison |
| CHECK_PYMT_ACC | Currency compatibility |
| SET_MULTI_ITEM | Default amount, destination, range charge and account detail |
| UPDATE_PAYMENT_PLAN | Conditional ordinary schedule preparation |
| DO_NEW | Apply plan, commission, tranche creation and mapped fields |
| JUSTDOIT / BOOK_NEW | Execution, accounting and applicable plan control |
| DO_ERASE / BOOK_ERASE | Original-transaction reversal |

### Shared methods

| Method | Purpose |
|---|---|
| [LOAN_API.GET_AMOUNT_BY_RANGE](../../../loan-api/api-reference.md#get-amount-by-range) | Range-based interest charge |
| [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Zero-request account detail |
| [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) | Repayment-plan calculation |
| [LOAN_API.GET_COMMISSION_SCHEDULE](../../../loan-api/api-reference.md#get-commission-schedule) | Initial commission schedule |
| [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) | Configured account creation |
| [LOAN_API.GET_GL_ACC_FROM_MATRIX](../../../loan-api/api-reference.md#get-gl-acc-from-matrix) | Interest-income account |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply mapped metadata |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Applicable plan consistency check |
| [LOAN_TRANCHE_API.CREATE_TRANCHE](../../../loan-tranche-api/api-reference.md#create-tranche) | Create or immediately merge tranche |
| [LOAN_TRANCHE_API.CREATE_TRANCHE_HISTORY](../../../loan-tranche-api/api-reference.md#create-tranche-history) | Destination balance and history update |

### Data objects

| Object | Role |
|---|---|
| KRD_TEKLIF_DETAY / KRD_TESIS / KRD_ODEME_PLAN | Eligibility, principal, accounts and plan configuration |
| LOAN_AMOUNT_RANGE_INFO | Interest-charge ranges |
| LOAN_ACC_TYPES_PR / KRD_PYM_ORDER / CS_ACCOUNT | Account context and eligibility |
| LOAN_PAYMENT_PLAN / LOAN_TEMPORARY_PAYMENT_PLAN / ODEME_PLAN_TMP | Ordinary plan and calculation workspace |
| KRD_KOM_PLAN_DETAY | Initial commission schedule |
| LOAN_TRANCHE_PARAMETERS / LOAN_TRANCHE_PERIODS | Tranche rules and date tokens |
| LOAN_TRANCHE_INFO / LOAN_TRANCHE_PAYMENT_PLAN / LOAN_TRANCHE_OPERATION_HISTORY | Tranche balances, plan and history |
| SS_KRD2204_0_LOG / SS_KRD2204_1_LOG / SS_KRD2204_2_LOG | Operation header and staged detail |
| LOAN_OPERATION_DESC / LOAN_OPERATION_VOUCHER | Operation and accounting rules |
| GL_JOURNAL_LINES / LOAN_OPERATION_HISTORY | Posting evidence and operation history |

## Error Handling

| Situation | Review |
|---|---|
| Loan not eligible | Type-specific A/B/C rule, open contract, non-WOFF status and portfolio |
| Invalid principal | Positive, non-NULL approved amount; effective limit verified separately |
| Currency mismatch | Actual destination account and contract currency |
| Missing or overlapping amount range | LOAN_AMOUNT_RANGE_INFO and inclusive boundaries |
| Invalid tranche term | Configured MANUAL rule and supplied value |
| Missing main tranche or duplicate self-links | Merge association and unique configuration |
| Unexpected initial interest schedule | Effective rate, independent creation path and merge type |
| Commission inconsistency | Initial status, flag, amount, facility dates and day-count |
| Voucher failure | SINGLE_ROW cardinality, account references and requirement conditions |
| Plan inconsistency | Ordinary/tranche schedule, balances and plan-control diagnostics |
| Uncertain execution or reversal | Reconcile actual journals, metadata, snapshots and account balances before retry |

### Implementation details to verify

- The KX/OV available-limit check is disabled in VALIDATE_ROW. The separate <= 0 check does not explicitly reject NULL.
- TRANCHE's header amount is deliberately independent of repayment allocations.
- OV is eligible but is absent from the configured limit voucher requirement.
- Destination customer fallback differs from the form's facility payment customer default.
- COM_AMOUNT and INT_COM_AMOUNT have distinct accounting and plan behavior; the interest voucher uses the nominal charge as explicit local amount.
- Immediate merge with no destination returns before independent plan generation. Independent plan generation also has the unassigned local rate described above.
- The commission schedule and tranche-term validation occur at different stages from voucher preparation. Verify error propagation and transaction atomicity.

These are static implementation observations, not confirmed production defects. Recommended authorized tests include initial KR/LZ disbursement, later KX/KK/OV draw, ordinary and tranche-enabled loans, immediate/deferred/no merge, manual terms, expired maturity, range boundaries, initial commission, foreign currency, unavailable limit and original-transaction reversal.

[2204 Technical Reference](../technical-reference.md) · [Troubleshooting](../error-handling.md) · [← 2204 — Operations](../README.md#operations)
