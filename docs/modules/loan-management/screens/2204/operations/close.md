# CLOSE — Loan closure

[← 2204 — Operations](../README.md#operations)

*Kreditin bağlanması*

## Description

CLOSE settles the applicable outstanding loan-account balances, removes the remaining credit-limit balance where applicable, requests closure of the linked loan accounts and records the contract's closure information. It also performs the configured commission-plan settlement and delegates guarantee release to the relevant guarantee service.

Unlike [PAYMENT](payment.md), this is a full closure operation rather than an ordinary repayment with an optional schedule update. The controller books the configured financial movements before executing the closure-related account and metadata changes.

**On this page:** [Business Rules](#business-rules) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Settlement Amount](#settlement-amount) · [Accounting](#accounting) · [Account and Contract Closure](#account-and-contract-closure) · [Commission Plan](#commission-plan) · [Collateral and Guarantees](#collateral-and-guarantees) · [Payment Plan and Tranches](#payment-plan-and-tranches) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Behavior |
|---|---|
| Loan eligibility | KDATE IS NULL and KR_STATUS IN (B, C) |
| Loan status | No explicit LOAN_STATUS filter in the configured lookup; the common WOFF restriction permits CLOSE |
| Settlement amount | Header initialized from TOTAL; subsequently calculated from the returned account BALANCE fields |
| Funding | Facility normal/partner payment routing returned by the shared allocator |
| Credit limit | Separate voucher branch obtains the contract limit-account balance |
| Schedule-update choice | HAS_SCHEDULE_UPD_TYPE = N and SCHEDULE_UPD_TYPE = 0 |
| Ordinary plan feature | Not enabled |
| Commission plan | Conditional alignment when KR_KOM_PLAN_EH = Y |
| Guarantee processing | Delegated to KRD22030_0_API |
| Plan control / deletion control | N / Y |
| EOD operation definition | N |

VALIDATE_ROW checks that the loan-selection query returns exactly one row and that the portfolio context exists. The reviewed CLOSE-specific rules do not independently assert that all balances are collectible, that sufficient funding exists, or that all linked accounts are already zero before closure. Actual authorization and financial validation must be established through the applicable business workflow and downstream services.

The ability to select a written-off loan does not establish support for its settlement. The supplied CLOSE accounting configuration has no NPL-specific voucher group.

## Operation Fields

<a id="operation-fields-and-process"></a>

| Field / region | Meaning | Purpose |
|---|---|---|
| OPER_TYPE | Əməliyyat Növü | CLOSE |
| DOC_NO | Sənəd № | Select eligible open contract |
| DESCRIPTION | Açıqlama | Common operation description |
| TRN_AMOUNT | Operation amount | Calculated settlement amount |
| PYMT_INFO | Payment information feature | Display applicable payment context |
| KRD2204_2 | Account information | Balances, allocated amounts and funding coordinates |
| BALANCE | Staged account balance | Source of ordinary closure voucher amount |
| PYMT_AMOUNT | Staged payment allocation | Used by applicable tranche execution; not the ordinary voucher amount basis |
| HAS_SCHEDULE_UPD_TYPE / SCHEDULE_UPD_TYPE | Internal schedule settings | Reset to N / 0 |
| KRD2204_7 | Tranche detail collection | Prepared by the applicable controller path; not an explicitly enabled feature |

Only PYMT_INFO and KRD2204_2 are explicitly enabled in the operation definition. TRN_AMOUNT, PYMT_ACC, OPEN_ALLOCATE, KRD2204_1 and TRANCHE_NO are not explicitly enabled. The header amount is still calculated programmatically. Do not treat the closure amount as a freely editable partial repayment or assume that the separate payment-account selection and manual allocation controls are available.

Review the facility payment-account routing returned by the allocator. The common document-selection event that sets editable payment coordinates and invokes CHECK_PYMT_ACC is gated by PYMT_ACC; its presence in other operation types does not establish that this field-event check runs for CLOSE.

## Operation Process

```mermaid
flowchart TD
    A["Select eligible open loan"] --> B["Calculate initial total and account details"]
    B --> C["Review settlement balances and applicable tranche allocations"]
    C --> D["Save and submit"]
    D -.-> E["Authorized transaction dispatch"]
    E --> F["Validate and prepare closure vouchers"]
    F --> G["BOOK_NEW — applicable posting request"]
    G --> H["DO_NEW — request account closure"]
    H --> I["Release guarantees through delegated service"]
    I --> J["Settle applicable commission schedule"]
    J --> K["Stage closure date, time and status"]
    K --> L["Apply applicable tranche changes"]
    L --> M["Conditional account creation and finalize metadata"]
    M --> N["History, overdue correction and finalization"]
```

The diagram represents controller responsibilities, not a demonstrated runtime trace. The approval and transaction-dispatch boundary belongs to the transaction framework.

### 1. Select the loan

The operation lookup selects open contracts in disbursement states B/C. The common document-selection event initializes allocation type and loads loan/facility context.

SET_MULTI_ITEM initializes TRN_AMOUNT using LOAN_API.GET_LOAN_AMOUNT in TOTAL mode, then prepares applicable account or tranche information through the amount-change events.

### 2. Review the full settlement

For an ordinary loan the controller calls the standard account allocator with operation CLOSE. For a tranche-enabled loan it calls LOAN_TRANCHE_API.DO_TRANCHE_OPERATION in ALLOCATE mode.

When rebuilding account details, the controller calculates TRN_AMOUNT from the sum of returned BALANCE fields, not the sum of PYMT_AMOUNT. It suppresses the schedule-update choice for CLOSE even when the allocation helper reports a positive principal prepayment indicator.

Review the calculated amount, all relevant balances, payment routing, available funding, applicable limit and commission details. The header amount is not a guaranteed total of every financial movement, especially the separate limit movement.

### 3. Save and validate

Use the [2204 User Guide](../user-guide.md#save-and-approval). The header and applicable details are persisted before dispatch. JUSTDOIT validates the records and, for a VALIDATE request, invokes CREATE_JOURNAL_ENTRIES in CREATE mode when the accounting context permits.

The collateral helper is invoked in CREATE_JOURNAL mode during validation. That branch contains no actual collateral journal creation for CLOSE.

### 4. Book before applying closure

In the first insert/update pass of JUSTDOIT, CLOSE is excluded from DO_NEW. In the second pass BOOK_NEW runs first, then DO_NEW.

BOOK_NEW counts existing journal lines for the transaction and requests POST only when lines exist and BOBACCOUNTING context does not equal E (NULL is treated as X). The configured PLAN_CONTROL = N means the operation-specific DO_PLAN_CONTROL loop does not run for CLOSE.

Booking first allows the applicable settlement to be requested before account closure. It does not independently prove that posting succeeded: the shared journal procedure can set an ERR state on a nonzero posting result without explicitly raising solely for that result. Verify the actual transaction and journal status and the surrounding error handling.

### 5. Apply closure changes

DO_NEW stages closure metadata, requests account closure, delegates guarantee release, conditionally aligns the commission plan and dispatches applicable tranche settlement. The shared account-creation routine is also called with operation CLOSE; it creates accounts only if matching creation configuration and conditions allow it. Mapped values are applied through FINALIZE_ADDTIONAL_PROCESS.

JUSTDOIT records loan history, invokes applicable overdue correction for APEX/SS insert/update callers, processes documents and requests the CLOSED transaction state. This state is not proof of successful posting or closure of every account.

## Settlement Amount

### Initial total

[GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount) in TOTAL mode sums absolute nonzero linked account balances, including daily movements. CLOSE passes no operation filter at this stage, and TOTAL has no payable-only restriction. It does not convert every account to a common currency. Therefore the initial amount can include balances not eligible for settlement or amounts in different account currencies.

### Eligible account detail

[GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) filters linked nonzero balances by ALLOCATION_OPER_TYPE containing CLOSE and allocation mode different from NONE. It reads the loan's PYM_ORDER_TYPE and processes accounts in configured ORDER_NO sequence.

The standard allocator calculates payments in up to two passes:

| Allocation type | First pass | Second pass |
|---|---|---|
| BY_SCHEDULE | Outstanding due plan amount | Remaining account balance |
| Other eligible mode | Remaining account balance | Remaining account balance |

Normal payment coordinates come from KRD_TESIS.ODENIS_SUBE_KOD, ODENIS_MUSTERI_NO and ODENIS_HESAP_NO. Partner-payment types use the applicable partner coordinates. The allocator requires all three resolved coordinates and returns account records even where the allocated payment is zero.

The controller sums the returned balances for CLOSE rather than the allocated amounts. There is no complete-allocation assertion in the shared allocator; the ordinary voucher query uses the persisted balances.

For example, if eligible principal is 1,000, interest is 80 and penalty is 20, the returned eligible balance total is 1,100. If a nonpayable limit balance of 500 was included in the initial TOTAL but excluded from allocation, the initial amount is 1,600 and the recalculated header amount is 1,100 under these assumptions. The limit is handled separately in the configured accounting.

The example assumes a single currency and a unique account/configuration match. Compare the initial total, returned account balances, allocated amount, funding debits and posted settlement separately.

## Accounting

CLOSE has a MULTI_ROW query and 14 voucher templates covering 14 groups. All requirement expressions, sequence IDs and explicit local-amount mappings are blank.

### 1. Settlement from account detail

The first query branch joins SS_KRD2204_2_LOG to SS_KRD2204_0_LOG by transaction FID, filters the CLOSE header and excludes deleted or NULL detail states.

It groups the detail rows by account type, loan coordinates, payment coordinates and operation code, then uses SUM(A.BALANCE) as P_PYMT_AMOUNT. It does not use A.PYMT_AMOUNT, explicitly filter IS_PAYABLE or require a positive nonzero balance. The header-state predicate applies to the separate limit branch, not this first branch.

| Output | Source |
|---|---|
| GROUP_CODE | A.ACC_TYPE |
| P_LOAN_BRANCH_NO / P_LOAN_CUSTOMER_NO / P_LOAN_ACC_NO | Staged loan-account coordinates |
| P_PYMT_BRANCH_NO / P_PYMT_CUSTOMER_NO / P_PYMT_ACCOUNT_NO | Staged funding coordinates |
| P_PYMT_AMOUNT | SUM(A.BALANCE) |
| P_DESC | Operation code and account type |

The use of persisted balances means the query does not refresh each ordinary account's current balance. Compare those details with current account balances before execution; multiple matching header or detail rows can affect the aggregated amount.

### 2. Supported settlement groups

For the following 13 groups, the configured debit is the returned funding account and the credit is the corresponding loan account. Both nominal amounts use P_PYMT_AMOUNT.

| Group | Meaning |
|---|---|
| MAIN | Regular principal |
| INT | Regular interest |
| MAIN_TRS / INT_TRS | Principal / interest in transit |
| OVD_MAIN / OVD_INT | Overdue principal / interest |
| OVD_CALC_INT / TRS_CALC_INT | Calculated overdue / transit interest |
| PEN_MAIN / PEN_INT | Principal / interest penalty |
| FROZEN_INT / FROZEN_PEN_INT | Frozen interest / penalty |
| LP_MAIN | Legal principal |

There is no FEE, COM or NPL group among these templates. The actual returned group set must match the voucher configuration. A group without a matching template invokes the shared voucher engine's error helper, even if its returned amount is zero.

### 3. Limit removal

The UNION ALL branch joins a nondeleted/non-NULL CLOSE header to KRD_TEKLIF_DETAY. It returns group LIM and obtains P_PYMT_AMOUNT by calling GLBL_BAKIYE.ACCOUNT_BALANCE for the contract's branch, customer and LIMIT_HESAP_NO.

The query resolves the passive-account counter role using GLBL_HESAP.GET_ACCOUNT_PR('COUNTER_FOR_PASSIVE_ACC') and subaccount 9000 + contract DOVIZ_KOD_LP. No concrete internal account number is included here.

| Debit | Credit | Nominal amount |
|---|---|---|
| Customer limit account | Configured passive counter-account | Returned limit-account balance |

This is the opposite limit-account direction to the restoration movement in PAYMENT. It is not a second customer funding debit. The query does not explicitly restrict loan product, require a non-NULL limit account, filter a nonzero balance or apply ABS to the returned value. The actual account-service behavior and returned balance sign must be established.

The limit branch reads the balance when the voucher query runs, whereas the settlement branch reads saved detail. CREATE and POST can execute the query at different stages. Reconcile the resulting amounts, particularly if balances change between preparation and execution. If the detail branch also returns LIM, UNION ALL does not deduplicate that group.

### 4. Example — close a credit line

Assume all eligible accounts and routing are correctly configured, the amounts are in local currency, the normal principal/interest/penalty balances are 1,000 / 80 / 20, and the applicable remaining limit-account balance is 500.

| Debit | Credit | Amount (AZN) |
|---|---|---:|
| Payment account | MAIN | 1,000 |
| Payment account | INT | 80 |
| Payment account | PEN_MAIN | 20 |
| LIM | Passive counter-account | 500 |

The customer funding debit is 1,100 AZN and the separate limit movement is 500 AZN. The 1,600 sum of voucher pair amounts is not the customer's repayment. Successful posting is assumed; this is not a database test or evidence that every loan with these balances can be closed.

### 5. Journal creation and posting

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) executes the configured query and maps each group to its template. [GET_VOUCHER_DATA_FROM_QUERY](../../../loan-api/api-reference.md#get-voucher-data-from-query) requires at least one result row for MULTI_ROW.

[DO_JOURNAL_ENTRY](../../../loan-api/api-reference.md#do-journal-entry) stages records when the sum of nominal debit and credit amounts is nonzero. Both explicit local fields are absent in CLOSE, so the service derives local amounts separately from each side's account currency and accounting rate, using its rounding/minimum expression.

This matters for LP_MAIN, which is a local-currency account type. CLOSE does not supply the separate currency conversion formula used by LP_PAYMENT; the nominal amount is the same on both sides. Confirm the intended funding and legal-account currency treatment.

No sequence ID is configured, and no template requirement is defined. The number of posted rows depends on the actual returned groups and journal result, not the template count.

## Account and Contract Closure

### Contract metadata

DO_NEW stages these mapped updates using the existing contract values as the old values:

| Mapped field | New value |
|---|---|
| TRANCHE_STATUS | D, from current KR_STATUS |
| ACC_CLOSE_DATE | Logical business date, from KDATE |
| ACC_CLOSE_TIME | GLBL.GETTIME, from KTIME |

The TRANCHE_STATUS tag is a mapped contract-status update; it is not by itself an update to each tranche record. No dedicated LOAN_STATUS = NORM or WOFF change is performed. Common processing also stages LAST_CALC_ACCESS_DATE as logical date minus one if its existing value is non-NULL.

[FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) resolves and applies these mapped updates. The physical target columns depend on the authorized mapping configuration.

### Linked accounts

[CHANGE_ACCOUNT_STATUS](../../../loan-api/api-reference.md#change-account-status) with C requests GLBL_HESAP.HESAPNO_KAPA for every linked CS_ACCOUNT whose ACC_TYPE differs from PYMT. It does not filter current account status, balance, currency or tranche number, and it does not inspect the PRESULT returned by the account service.

For a loan with MAIN, INT, LIM and PYMT accounts, closure is requested for the first three; PYMT is excluded. The wrapper does not establish whether a downstream account service rejects a nonzero balance or how any failure is handled. Verify actual account statuses.

For KREDIT_KHAT = OV, the wrapper also invokes [LOAN_CATEGORY_API.CHANGE_OV_STATUS](../../../loan-category-api/api-reference.md#change-ov-status). That procedure delegates to CREATE_OVERDRAFTS in CLOSE_LOAN mode using the customer number, not a specific loan document. The actual overdraft reconciliation belongs to that shared service.

## Commission Plan

When NVL(KRD_TESIS.KR_KOM_PLAN_EH, N) = Y, the CLOSE branch snapshots KRD_KOM_PLAN_DETAY using TABLE_LOG_OPERATION.

The remaining commission is calculated as:

```sql
NVL(KR_KOM_GELIR, 0) - NVL(KR_KOM_GELIR_ODE, 0)
```

| Result | Controller behavior |
|---|---|
| Positive | Call commission alignment with option T and plan type A; stage total commission as paid metadata |
| Zero | Call the same helper with zero; stage total commission as paid metadata |
| Negative | Invoke the GNI_2204_ILKINKOMISSIYA error message |

[DO_COM_SCHEDULE_ALLIGNMENT](../../../loan-api/api-reference.md#do-com-schedule-allignment) first resolves the facility/account group. For a positive amount with option T it selects active commission rows (NVL(DURUM,A) = A), exact ANAPARA_FAIZ = A, ordered by VADE ascending. There is no logical-date cutoff.

It allocates to the oldest outstanding installments first, marks fully settled rows T, updates the paid amount and operation date, and records the running remaining commission in SON_QALIQ. SON_OD_TUT receives the original operation amount for each updated row, not that installment's individual payment.

For example, suppose total commission is 120 AZN, recorded paid commission is 70 AZN, and remaining active plan rows are 30 and 20 AZN. The controller passes 50 to the helper. Assuming valid matching data, both rows become fully paid. COM_PYMT_AMOUNT is staged from 70 to 120. The helper itself creates no journal; commission schedule settlement does not prove a separate cash collection.

The shared helper does not assert that all input has been allocated. Its initial facility aggregate can multiply commission when more than one joined account matches. Even for a zero amount the facility lookup runs. Validate the plan rows and final paid amount separately. CLOSE has no dedicated COM voucher among its 14 templates.

## Collateral and Guarantees

The actual controller helper is KRD2204_0_API.DO_COLLATERAL_OUT, not the similarly named LOAN_API collateral-release routine.

| Mode | State | Active behavior for CLOSE |
|---|---|---|
| CREATE_JOURNAL | I / U / D | No explicit action |
| TABLE_UPD | I / U | KRD22030_0_API.RELEASE_GUARANTEE_2204 |
| TABLE_UPD | D | Retrieve stored guarantee transaction FID and invoke KRD22030_0_API.DOERASE_ANYWHERE if non-NULL |

DO_COLLATERAL_OUT first loads exactly one SS_KRD2204_0_LOG record by G_TXFID. Missing or multiple records invoke its error handling. It checks that the state is an accepted I/U/D value and only performs the actual release/reversal branch when OPER_TYPE = CLOSE.

During closure, the release routine receives the loan document and returns a guarantee transaction FID through L_TX_FID. The controller saves and restores the broker's G_PRIN_ID and G_ACIN_ID, including the exception path. It records the returned identifier as GUARANTEE_CLOSE_TX_FID through LOAN_API.ADD_ADDITIONAL_INFO.

During authorized reversal, it reads the identifier from the original operation history through GET_ADDITIONAL_INFO. If present, it delegates reversal of the guarantee operation and restores broker context.

The KRD22030_0_API body is not present in the reviewed source set. Its eligibility, shared-collateral protection, deposit block release, exact journal roles and transaction behavior are not established here.

The separate [LOAN_API.DO_LOAN_COLLATERAL_OUT](../../../loan-api/api-reference.md#do-loan-collateral-out) has its own collateral rules, but is not the direct release call in CLOSE. Do not substitute those rules for the missing KRD22030_0_API implementation.

## Payment Plan and Tranches

### Ordinary loans

KRD2204_1 is absent in the CLOSE operation definition. Although UPDATE_PAYMENT_PLAN includes CLOSE inside its ordinary copy/alignment and residual-closing logic, those branches are feature-gated. The DO_NEW ordinary plan snapshot/replacement is also gated. Do not infer that CLOSE directly marks every ordinary schedule row closed or regenerates a schedule.

The latent residual check in the common ordinary plan routine contains a double-negative subtraction of PYMT_AMOUNT; it must not be described as a verified balance-minus-payment check. With the supplied CLOSE feature disabled this is not an established active closure path.

### Tranche-enabled loans

The controller calls [DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) with ALLOCATE when preparing the applicable tranche-enabled repayment. The overall schedule-update flag remains N for CLOSE, and the update type is reset to zero.

In DO_NEW, after requesting account closure, guarantee release and applicable commission alignment, the controller reconstructs account and tranche detail from nondeleted SSV_KRD2204_2_LOG and SSV_KRD2204_7_LOG rows and calls the tranche service in PAYMENT mode.

The service processes supplied positive-amount tranche records; it does not automatically add every outstanding tranche for CLOSE. For plan-enabled tranches it snapshots the existing plan, copies and aligns eligible rows. Where the projected balance-minus-payment sum is zero, it closes remaining open temporary rows by setting payment amount equal to paid amount. It replaces the applicable tranche plan.

The private pivot computes signed balance deltas from PYMT_AMOUNT, maps account types to normal logical buckets, and passes the deltas to [CREATE_TRANCHE_HISTORY](../../../loan-tranche-api/api-reference.md#create-tranche-history). It does not skip this call for CLOSE. The ordinary closure voucher uses BALANCE, so reconcile the two amounts and all tranche records before concluding that the financial and tranche balances are zero.

For example, if the entire remaining eligible tranche principal of 300 and interest of 20 are allocated, the service can apply -300 and -20 to the corresponding buckets, assuming unique mappings and applicable positive tranche records. Missing allocation details can prevent that result. This example is not an executed test.

## Related Automatic Closure

[LOAN_API.DO_LOAN_CLOSE_WITH_COLLATERAL_OUT](../../../loan-api/api-reference.md#do-loan-close-with-collateral-out) is a separate automatic closure and matured-limit-correction procedure. It checks selected portfolio balances and date/product conditions, can perform a KX limit correction, and only enters its loan-closure branch when the selected LOAN_AMOUNT equals zero.

It registers AUTO_CLOSE history and records LOAN_EOD_AUTO_CLOSE as applicable. Its collateral-release calls are commented out in the reviewed implementation. It is not a direct substitute for the manual 2204 CLOSE transaction or its guarantee-release procedure.

Likewise, [DEL_FROM_NPL](del-from-npl.md) shares the closure branch but has no dedicated voucher configuration, guarantee release or commission alignment in the reviewed controller. Its originating settlement workflow remains an open question.

## Reversal

The delete execution path for CLOSE calls DO_ERASE and BOOK_ERASE in the first pass of JUSTDOIT:

1. Invoke tranche reversal if the current tranche flag is Y.
2. Request reopening of linked non-PYMT accounts using CHANGE_ACCOUNT_STATUS(document, O).
3. Invoke DO_COLLATERAL_OUT(TABLE_UPD, D) to reverse the recorded guarantee transaction when applicable.
4. Call [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) to restore recorded OLD values and available snapshots, including the commission plan when logged.
5. BOOK_ERASE requests journal erasure if the broker state is WFDAP and a journal header exists. Its returned accounting error code is not checked locally. The REVERSE branch has no explicit action.
6. CREATE_LOAN_HISTORY marks the history deleted and checks later nondeleted FIDs for the same document and date because DELETE_CONTROL is Y.

The history-sequence check occurs after the history status update. Reversal does not guarantee that all original journal, collateral or account effects are restored without the authorized transaction handling. See [shared reversal](../technical-reference.md#reversal).

## Dependencies

### Controller procedures

Package: GAIA.KRD2204_0_API

| Procedure | Purpose |
|---|---|
| VALIDATE_ROW | Loan lookup and portfolio/status validation |
| SET_MULTI_ITEM | Total amount, account/tranche detail, schedule flag |
| JUSTDOIT | Closure-specific booking order and operation history |
| BOOK_NEW | Conditional journal posting before closure |
| DO_NEW | Account closure, guarantee release, commission alignment and metadata |
| DO_COLLATERAL_OUT | Delegate guarantee release and reversal |
| UPDATE_PAYMENT_PLAN | Common ordinary plan branch; feature disabled here |
| DO_ERASE / BOOK_ERASE | Reopening, snapshot restoration and journal erasure |

### Shared procedures and functions

| Method | Purpose |
|---|---|
| [LOAN_API.GET_LOAN_AMOUNT](../../../loan-api/api-reference.md#get-loan-amount) | Initial total |
| [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Eligible account detail |
| [LOAN_API.CHANGE_ACCOUNT_STATUS](../../../loan-api/api-reference.md#change-account-status) | Request closure/reopening |
| [LOAN_API.DO_COM_SCHEDULE_ALLIGNMENT](../../../loan-api/api-reference.md#do-com-schedule-allignment) | Commission settlement |
| [LOAN_API.TABLE_LOG_OPERATION](../../../loan-api/api-reference.md#table-log-operation) | Snapshot applicable records |
| [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) | Conditional configured account creation |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply mapped closure fields |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Voucher-driven settlement |
| [LOAN_API.CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) | Posted movement and metadata history |
| [LOAN_TRANCHE_API.DO_TRANCHE_OPERATION](../../../loan-tranche-api/api-reference.md#do-tranche-operation) | Applicable tranche settlement |
| [LOAN_TRANCHE_API.DO_DELETE_OPERATION](../../../loan-tranche-api/api-reference.md#do-delete-operation) | Tranche reversal |
| KRD22030_0_API.RELEASE_GUARANTEE_2204 | Direct guarantee release call |
| KRD22030_0_API.DOERASE_ANYWHERE | Recorded guarantee transaction reversal |
| GLBL_BAKIYE.ACCOUNT_BALANCE | Limit balance at voucher query time |
| GLBL_HESAP.GET_ACCOUNT_PR | Passive counter-account resolution |

### Data objects

| Object | Role |
|---|---|
| KRD_TEKLIF_DETAY / KRD_TESIS | Contract status, closure dates, limit and commission context |
| CS_ACCOUNT | Linked accounts and balances |
| LOAN_ACC_TYPES_PR / KRD_PYM_ORDER | Eligible allocation, priority and routing |
| LOAN_PORTFOLIO_LITE | Eligibility validation context |
| SS_KRD2204_0_LOG / SS_KRD2204_2_LOG | Header and persisted account balances |
| SSV_KRD2204_2_LOG / SSV_KRD2204_7_LOG | Tranche dispatch detail |
| KRD_KOM_PLAN_DETAY | Commission schedule |
| LOAN_PAYMENT_PLAN | Ordinary schedule, with no dedicated replacement enabled |
| LOAN_TRANCHE_INFO / LOAN_TRANCHE_PAYMENT_PLAN | Tranche balance and schedule |
| LOAN_OPERATION_DESC / LOAN_OPERATION_VOUCHER | Operation and voucher definitions |
| GL_JOURNAL_LINES / GL_JOURNAL_ENTRIES | Accounting evidence |
| LOAN_OPERATION_HISTORY | Signed posted movements and restoration metadata |

## Error Handling

| Situation | What to check |
|---|---|
| Loan unavailable | Open B/C eligibility, lookup cardinality and portfolio |
| Initial total differs from settlement | TOTAL versus eligible returned BALANCE and separate limit |
| Missing funding route | Facility normal/partner payment coordinates |
| Unsupported group | Returned account type and configured voucher group, especially NPL, FEE or COM |
| Stale ordinary balance or changed limit | Persisted account detail and live limit amount at each voucher stage |
| Account closure fails | Actual GLBL_HESAP result and account statuses |
| Negative remaining commission | KR_KOM_GELIR versus KR_KOM_GELIR_ODE |
| Commission plan mismatch | Active type-A rows, remaining amounts and final metadata |
| Guarantee release fails | Single header lookup, delegated guarantee service and stored transaction identifier |
| Tranche inconsistency | BALANCE versus PYMT_AMOUNT, positive tranche records and actual remaining buckets |
| Journal posting uncertain | Actual journal state and account balances before retry |
| Reversal fails | Original metadata, snapshots, guarantee FID and later-operation history |

### Implementation details to verify

- The lookup and common WOFF restriction permit CLOSE for written-off loans, but the supplied voucher definitions have no NPL groups.
- The settlement query uses BALANCE without a positive/payable filter; the tranche service uses PYMT_AMOUNT. Reconcile both and ensure complete settlement.
- The separate LIM branch reads the live balance and does not explicitly exclude NULL/zero limit accounts or duplicate LIM groups.
- The controller requests account closure before guarantee, commission and tranche processing complete. Downstream exceptions and transaction rollback behavior need verification.
- PLAN_CONTROL = N is not evidence that all account and schedule balances are reconciled.
- The common journal service can report ERR without a dedicated raise solely for the returned posting error, and ENDPROCESS requests CLOSED on normal completion. Check the actual framework behavior.
- The guarantee package implementation and exact mapping configuration for closure metadata are not available in this source set.

These are source-observed properties and review questions, not confirmed production defects. Recommended authorized tests include ordinary full settlement, a credit line with remaining limit, commission plan enabled/disabled, zero/negative remaining commission, collateral release and reversal, tranche closure, local/foreign currency, WOFF eligibility, insufficient funds and posting failure. Confirm actual settlement, account status, schedule, commission and guarantee outcome before treating a loan as closed.

[2204 Technical Reference](../technical-reference.md) · [Troubleshooting](../error-handling.md) · [← 2204 — Operations](../README.md#operations)
