# INCREASE_LIMIT — Increase loan limit

[← 2204 — Operations](../README.md#operations)

*Limitin artırılması*

## Description

INCREASE_LIMIT records an increase in the cumulative approved limit of an eligible credit-line contract. It adds the requested amount to LIMIT_INCREASED_AMOUNT through the mapped-update mechanism.

The approved limit and the accounting balance of the LIM account are separate values. In the supplied configuration, the INCREASE_LIMIT voucher projects a literal zero amount. The operation does not itself establish a nonzero limit-account posting. A separate shared service, LOAN_API.EVALUATE_LIMIT_AMOUNT, reconciles available limits for qualifying credit-line contracts, but no direct call to that service for INCREASE_LIMIT is present in the reviewed 2204 controller.

Unlike [TRANCHE](tranche.md), increasing an approved limit does not itself disburse principal or credit the customer's payment account.

**On this page:** [Business Rules](#business-rules) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Limit Metadata](#limit-metadata) · [Accounting](#accounting) · [Available Limit Reconciliation](#available-limit-reconciliation) · [Related Operations](#related-operations) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Contract | KDATE IS NULL and KR_STATUS IN (B, C) |
| Loan type | KREDIT_KHAT IN (KX, KK, OV) |
| Limit account | At least one linked CS_ACCOUNT row with ACC_TYPE = LIM and ACC_CLOSED_DATE IS NULL |
| Loan status | WOFF is rejected by the common controller restriction |
| Increase amount | Header TRN_AMOUNT; separate from repayment allocations |
| Ordinary schedule | KRD2204_1 not enabled |
| Tranche processing | Explicitly permitted no-action branch in tranche dispatch |
| Plan control | N |
| Deletion-sequence control | Y |
| EOD operation definition | N |
| Voucher | SINGLE_ROW; one conditional DEFAULT template; amount zero |

The selection query does not require a positive existing limit balance, future maturity or a particular active category. It checks existence of an open LIM account, not that this account is necessarily the same subaccount as the contract LIMIT_HESAP_NO used in accounting.

VALIDATE_ROW requires exactly one returned document and a matching LOAN_PORTFOLIO_LITE row. It does not contain a dedicated positive-amount, maximum-limit or approved-limit validation for INCREASE_LIMIT. The positive-amount comparison in this routine applies to TRANCHE, not to this operation. Confirm the authorized increase and any upstream limits before submission.

## Operation Fields

| Field / feature | Meaning | Role |
|---|---|---|
| OPER_TYPE | Əməliyyat Növü | INCREASE_LIMIT |
| DOC_NO | Sənəd № | Eligible loan document |
| TRN_AMOUNT | Əməliyyat Məbləği | Requested increase, not the new total limit |
| DESCRIPTION | Açıqlama | Common operation description |
| KRD2204_2 | Account information | Applicable linked account details |
| NOT_ALLOCATED_TRN_AMOUNT | Active | Preserve the requested header amount independently of allocation |

Only TRN_AMOUNT, NOT_ALLOCATED_TRN_AMOUNT and KRD2204_2 are explicitly enabled. PYMT_ACC, PYMT_INFO, OPEN_ALLOCATE, KRD2204_1 and TRANCHE_NO are not explicitly enabled.

The amount field is required when the amount feature is active. Its common read-only condition includes allocation mode 2; document selection sets allocation type to 1. No special manual allocation or payment-account selection is established for this operation.

## Operation Process

```mermaid
flowchart TD
    A["Select eligible credit line"] --> B["Enter approved increase amount"]
    B --> C["Prepare account information with zero allocation request"]
    C --> D["Preserve header TRN_AMOUNT"]
    D --> E["Save and submit"]
    E -.-> F["Authorized transaction dispatch"]
    F --> G["Validate and prepare zero-amount voucher"]
    G --> H["DO_NEW: stage cumulative limit increase"]
    H --> I["Conditional account creation and mapped finalization"]
    I --> J["BOOK_NEW: conditional posting request"]
    J --> K["History and applicable overdue correction"]
    K -.-> L["Separate available-limit reconciliation if invoked"]
```

The final dashed connection is a business dependency, not an established automatic call or schedule. The diagram shows controller responsibilities and not a successful runtime trace.

### 1. Select the contract

The operation-specific lookup permits eligible KX, KK and OV contracts with an open limit account. The common document-selection event loads the loan context and initializes standard allocation mode.

Review the approved increase, the recorded offer amount, prior increases/decreases and the existing limit-account balance. An increase is a delta to the recorded approved limit, not a replacement of the total.

### 2. Enter the amount and prepare account context

SET_MULTI_ITEM uses the common standard amount-change branch. Because NOT_ALLOCATED_TRN_AMOUNT is active, it calls [GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) with operation INCREASE_LIMIT and a requested payment of zero.

The helper can return eligible nonzero-balance account records, subject to ALLOCATION_OPER_TYPE, payment-order configuration and funding-coordinate checks. Those records are account information, not an allocation of the requested increase.

When the common correction rebuilds KRD2204_2 and KRD2204_7, it does not replace the header amount with the returned payment sum because the nonallocated-amount feature is active.

Example: an increase of 500 remains TRN_AMOUNT = 500 even when the allocation request and resulting allocated amount are zero.

### 3. Save and validate

Follow the common [2204 User Guide](../user-guide.md#save-and-approval). The header and applicable details are persisted and handed to the transaction framework.

JUSTDOIT invokes VALIDATE_ROW and, for a VALIDATE request, requests journal preparation in CREATE mode when the accounting context permits. The configured voucher contains zero nominal amounts; successful validation does not establish a change to the LIM balance.

### 4. Apply the increase

For insert/update execution, JUSTDOIT calls DO_NEW before BOOK_NEW. The specific limit-increase branch stages LIMIT_INCREASED_AMOUNT by adding the header amount to its existing cumulative value.

For tranche-enabled loans, INCREASE_LIMIT is explicitly in the permitted no-action list. No tranche PAYMENT or CREATE_TRANCHE call is made in that branch.

The common CREATE_ACCOUNT procedure can still run with the operation code INCREASE_LIMIT and no specific account-type selector. The actual accounts created depend on operation-specific creation configuration; account creation is not a required monetary limit increase.

FINALIZE_ADDTIONAL_PROCESS applies the mapped metadata changes. No ordinary plan snapshot or replacement is enabled.

### 5. Book and finalize

BOOK_NEW requests POST only if journal lines exist for the transaction and the accounting context permits. PLAN_CONTROL = N means its configured plan-control loop is not executed for this operation.

JUSTDOIT records history, invokes the common overdue-correction service for applicable APEX/SS insert/update callers, processes documents and requests the CLOSED transaction state. The main controller has no explicit COMMIT or ROLLBACK in this block.

A CLOSED transaction or a history record does not by itself show that the available-limit account has been reconciled.

## Limit Metadata

The explicit DO_NEW rule is:

```sql
NVL(existing_limit_increased_amount, 0) + TRN_AMOUNT
```

The controller uses ADD_COLUMN_UPDATE with tag LIMIT_INCREASED_AMOUNT, the old value from G_KTD and the calculated new value. [FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) resolves the mapped target and applies the update, recording OLD and NEW values. The physical target mapping should be confirmed in the deployed configuration.

| Existing cumulative increase | Requested increase | New cumulative increase |
|---:|---:|---:|
| NULL | 500 | 500 |
| 200 | 500 | 700 |
| 700 | 100 | 800 |

These values are illustrative arithmetic, not executed database results.

There is no NVL around TRN_AMOUNT in the addition. A NULL input can yield NULL, a negative amount can reduce the cumulative increase and a zero input leaves the numeric value unchanged. Form-required metadata is not a substitute for server-side validation of every caller.

The controller does not replace TEKLIF_TUTAR with the entered amount or directly update the LIM balance through this metadata branch. Common processing also stages LAST_CALC_ACCESS_DATE as logical date minus one when the previous value is non-NULL.

## Accounting

### Voucher query

The supplied SINGLE_ROW query joins SSV_KRD2204_0_LOG to KRD_TEKLIF_DETAY by document, selects the transaction FID and INCREASE_LIMIT operation, and excludes deleted or NULL header states.

| Output | Source |
|---|---|
| P_BRANCH_NO | Contract SUBE_KOD |
| P_CUSTOMER | Contract MUSTERI_NO |
| P_LIM_ACC | Contract LIMIT_HESAP_NO |
| P_COUNTER_ACC | Configured passive counter-account role |
| P_COUNTER_SUB | 9000 plus contract DOVIZ_KOD_LP |
| P_AMOUNT | Literal 0 |
| P_DESC | LOAN_API_INCREASE_LIMIT message with contract number |
| P_LOAN_TYPE | Contract KREDIT_KHAT |

The query does not read TRN_AMOUNT as a voucher amount. [GET_VOUCHER_DATA_FROM_QUERY](../../../loan-api/api-reference.md#get-voucher-data-from-query) requires exactly one result row and assigns DEFAULT when no GROUP_CODE column is supplied.

### Configured voucher direction

| Debit | Credit | Nominal amounts | Requirement |
|---|---|---|---|
| Passive counter-account | Customer LIM account | P_AMOUNT on both sides | P_LOAN_TYPE IN (KX, OV, KK) |

Both explicit local amounts and sequence ID are blank. The one template specifies the direction of an increase, but the current query returns zero on both sides.

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) maps the returned fields into the voucher collection. For a permitted product the requirement evaluates true. [DO_JOURNAL_ENTRY](../../../loan-api/api-reference.md#do-journal-entry) then inserts staging rows only when NVL(DR_AMOUNT,0) + NVL(CR_AMOUNT,0) is nonzero. This zero pair therefore does not become a monetary staging row.

The journal routine can nevertheless reach its downstream journal-creation call with a nonempty collection whose rows were filtered out. Its actual handling, expense records and framework status require runtime verification. Do not describe the zero template as a nonzero accounting entry or infer a successful posting from the template alone.

## Available Limit Reconciliation

### Separate shared service

[LOAN_API.EVALUATE_LIMIT_AMOUNT](../../../loan-api/api-reference.md#evaluate-limit-amount) is the shared reconciliation method. Its documented scope is open NORM contracts of type KX or KK with a matching limit account and eligible branch/document filters. OV is not included in this cursor, although it is eligible for INCREASE_LIMIT.

The method computes the target available limit using contract offer, cumulative increases/decreases and used principal.

For qualifying contracts without an active category 667 and with maturity later than the logical business date:

```text
Target available limit =
ROUND(GREATEST(
    NVL(TEKLIF_TUTAR, 0)
  + NVL(LIMIT_INCREASED_AMOUNT, 0)
  - NVL(LIMIT_DECREASED_AMOUNT, 0)
  - NVL(used_principal, 0),
  0), 2)
```

The target becomes zero if an open category 667 exists or the maturity is on or before the logical date.

### Used principal

| KHAT_TIP | Used principal source |
|---|---|
| 2 (non-revolving according to source comment) | Sum MAIN_AMOUNT in nondeleted TRANCHE and MIGRATION_MAIN history |
| Other values | Sum absolute current net balances of MAIN and OVD_MAIN accounts, including daily movements |

The evaluator compares the signed existing limit-account credit-minus-debit balance to its target.

### Difference and actual accounting

```text
Difference = Existing limit balance - Target available limit
```

| Difference | Debit | Credit | Amount |
|---|---|---|---|
| Negative | Passive counter-account | LIM | ABS(difference) |
| Positive | LIM | Passive counter-account | ABS(difference) |
| Zero | No reconciliation movement | — | 0 |

The evaluator creates a separate transaction identifier, invokes DO_JOURNAL_ENTRY in POST mode with EOD flag Y, and records LIMIT_EVALUATION history. If a caller transaction FID is supplied, it is recorded as CALLER_TX_FID. The method explicitly commits per processed contract only in the bulk mode with both document and caller FID NULL.

### Example — increasing a revolving credit line

Assume an eligible open NORM KX contract with future maturity, no category-667 exclusion, local currency and unchanged used principal.

| Item | Before INCREASE_LIMIT | After metadata increase |
|---|---:|---:|
| Initial offer | 10,000 | 10,000 |
| Cumulative increases | 500 | 1,500 |
| Cumulative decreases | 200 | 200 |
| Used principal | 3,000 | 3,000 |
| Calculated available limit | 7,300 | 8,300 |

The requested increase is 1,000. If the existing LIM balance is still 7,300 after the metadata operation, the evaluator's difference is -1,000 when it is subsequently invoked with the new values. Its configured movement is debit counter-account and credit LIM for 1,000.

The INCREASE_LIMIT voucher itself still projects zero. The second movement belongs to LIMIT_EVALUATION, not to the original increase template. The example assumes successful separate evaluation and posting; no immediate synchronization or EOD schedule has been established.

### Invocation boundary

The reviewed KRD2204_0_API.JUSTDOIT contains an explicit EVALUATE_LIMIT_AMOUNT call for DECREASE_LIMIT before DO_NEW. It has no corresponding call for INCREASE_LIMIT. The existence of a shared evaluator does not establish that it automatically runs after an increase.

Identify the actual EOD job, upstream orchestration or other authorized caller if immediate or scheduled reconciliation is expected. The observed common overdue-correction call is not evidence of direct limit evaluation.

## Related Operations

| Operation | Primary role |
|---|---|
| INCREASE_LIMIT | Increase cumulative approved limit |
| [DECREASE_LIMIT](decrease-limit.md) | Increase cumulative decrease; explicit evaluator call before metadata application |
| [TRANCHE](tranche.md) | Disburse principal and use limit where configured |
| [PAYMENT](payment.md) | Repay debt; conditional revolving-limit restoration |
| [CLOSE](close.md) | Settle debt and remove the applicable remaining limit balance |
| [CLOSE_LIMIT](close-limit.md) | Named configuration; complete initiating workflow not established |

The approved limit, used principal, available limit and actual LIM ledger balance are separate concepts. An increase in one recorded amount is not proof of equal changes in the other three.

## Reversal

DELETE_CONTROL = Y enables the common history-sequence check for later nondeleted transaction FIDs of the same document and date. It is not authorization to delete a transaction.

The generic DO_ERASE invokes [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update), which restores recorded OLD mapped values and available snapshots and requests deletion of related caller-linked operations from the original date. A linked LIMIT_EVALUATION history record may be relevant if such a caller relationship was actually established.

BOOK_ERASE conditionally requests journal erasure. The controller has no dedicated INCREASE_LIMIT reversal accounting branch that independently recalculates the current available limit.

Verify the original history, cumulative values, related reconciliation transactions and current ledger before concluding that a reversal is complete. A new DECREASE_LIMIT is a separate business action, not automatically equivalent to reversing an earlier increase.

See [shared reversal](../technical-reference.md#reversal).

## Dependencies

| Method | Role |
|---|---|
| KRD2204_0_API.VALIDATE_ROW | Common eligibility and portfolio validation |
| KRD2204_0_API.SET_MULTI_ITEM | Header increase and zero-request account context |
| KRD2204_0_API.DO_NEW | Stage cumulative limit increase |
| KRD2204_0_API.JUSTDOIT / BOOK_NEW | Generic validation, application and conditional booking |
| [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Account information |
| [LOAN_API.ADD_COLUMN_UPDATE](../../../loan-api/api-reference.md#add-column-update-1) | Stage mapped metadata |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply mapped updates |
| [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) | Conditional common account creation |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Configured voucher processing |
| [LOAN_API.CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) | Operation history |
| [LOAN_API.EVALUATE_LIMIT_AMOUNT](../../../loan-api/api-reference.md#evaluate-limit-amount) | Related reconciliation, not a direct INCREASE_LIMIT call |

### Data objects

| Object | Role |
|---|---|
| KRD_TEKLIF_DETAY | Offer, cumulative adjustments, product and limit reference |
| CS_ACCOUNT | Open LIM eligibility, existing limit and used principal |
| SS_KRD2204_0_LOG / SSV_KRD2204_0_LOG | Persisted header and voucher input |
| SS_KRD2204_2_LOG | Account information |
| LOAN_OPERATION_DESC / LOAN_OPERATION_VOUCHER | Operation and voucher definitions |
| LOAN_ACC_TYPES_PR / KRD_PYM_ORDER | Shared account context configuration |
| LOAN_PORTFOLIO_LITE | Common validation |
| LOAN_CATEGORY | Related evaluator exclusion |
| LOAN_OPERATION_HISTORY | Operation metadata and non-revolving principal history |
| GL_JOURNAL_LINES | Actual financial evidence |

## Error Handling

| Situation | Review |
|---|---|
| Loan unavailable | Open B/C contract, KX/KK/OV type and open LIM account |
| Invalid increase | Approved positive, non-NULL amount and upstream limit policy |
| WOFF loan | Common status restriction |
| Account-context error | Eligible account parameters, payment order and routing |
| Voucher cardinality error | One matching active header and contract |
| No nonzero journal movement | Literal zero voucher amount; actual reconciliation caller |
| Available limit unchanged | Evaluator eligibility, invocation and actual posted history |
| OV reconciliation uncertain | Separate overdraft process; shared evaluator excludes OV |
| Maturity or active category 667 | Evaluator target-zero rule |
| Reversal uncertain | Original metadata, related transaction history and ledger balance |

### Implementation details to verify

- The operation-specific lookup allows OV while the shared evaluator selects only KX/KK NORM loans.
- There is no dedicated server-side positive/maximum increase validation in the reviewed controller.
- The open LIM existence predicate does not establish that the selected account equals LIMIT_HESAP_NO.
- The voucher projects zero, independent of the entered increase.
- No direct evaluator call for INCREASE_LIMIT is established; the reconciliation schedule must be confirmed.
- Plan control is disabled, and no dedicated ordinary or tranche plan update is enabled.
- Concurrent changes to cumulative limit metadata and reversals need validation through the surrounding transaction framework.

These are static implementation observations, not confirmed production defects. Recommended authorized tests include eligible KX/KK/OV contracts, zero/negative/NULL increase, missing or mismatched limit account, prior cumulative adjustments, revolving and non-revolving use, expired maturity, category 667, separate reconciliation and reversal. No runtime test is claimed.

[2204 Technical Reference](../technical-reference.md) · [Troubleshooting](../error-handling.md) · [← 2204 — Operations](../README.md#operations)
