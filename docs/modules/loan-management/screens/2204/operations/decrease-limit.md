# DECREASE_LIMIT — Decrease loan limit

[← 2204 — Operations](../README.md#operations)

*Limitin azaldılması*

## Description

DECREASE_LIMIT records an approved reduction in the cumulative loan limit. It adds the requested decrease to LIMIT_DECREASED_AMOUNT without directly replacing the original offer amount or repaying the outstanding principal.

The operation has two distinct components: a call to the shared available-limit evaluator and a mapped update of the cumulative decrease. The controller calls the evaluator **before** applying the new decrease. The configured DECREASE_LIMIT voucher itself carries a literal zero amount.

Consequently, an updated approved limit does not by itself establish that the accounting balance of LIM already reflects that decrease. This distinction is particularly important when reviewing the operation alongside [INCREASE_LIMIT](increase-limit.md).

**On this page:** [Business Rules](#business-rules) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Limit Metadata](#limit-metadata) · [Accounting](#accounting) · [Available Limit Reconciliation](#available-limit-reconciliation) · [Execution Order Example](#execution-order-example) · [Related Operations](#related-operations) · [Reversal](#reversal) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Contract eligibility | KDATE IS NULL; KR_STATUS IN (B,C) |
| Loan type | KREDIT_KHAT IN (KX, KK, OV) |
| Limit account | At least one linked CS_ACCOUNT record with ACC_TYPE = LIM and ACC_CLOSED_DATE IS NULL |
| Written-off loan | WOFF is rejected by the common controller status restriction |
| Decrease amount | Header TRN_AMOUNT, independent of payment allocation |
| Limit evaluator | Called for insert/update execution before DO_NEW |
| Ordinary plan | No KRD2204_1 feature |
| Tranche processing | Explicitly permitted no-action branch |
| Plan control | N |
| Deletion-sequence control | Y |
| EOD operation definition | N |
| Voucher | SINGLE_ROW, one conditional DEFAULT template, nominal amount zero |

The loan-selection query checks existence of an open LIM account, not whether that account equals the contract LIMIT_HESAP_NO. It has no explicit positive balance, future maturity or active-category predicate.

VALIDATE_ROW requires one lookup result and matching LOAN_PORTFOLIO_LITE context. It contains no dedicated DECREASE_LIMIT check for positive amount, maximum allowable decrease, available limit sufficiency or whether the revised approved limit covers the used principal. The form-required amount and the TRANCHE-specific amount validation do not establish such checks for this operation.

Confirm the approved decrease, current commitment and business restrictions before submission. The evaluator's zero floor is not a validation of the requested decrease.

## Operation Fields

| Field / feature | Purpose |
|---|---|
| OPER_TYPE | DECREASE_LIMIT |
| DOC_NO | Eligible loan document |
| TRN_AMOUNT | Increment to cumulative decreases, not the new total limit |
| DESCRIPTION | Common operation description |
| KRD2204_2 | Account information |
| NOT_ALLOCATED_TRN_AMOUNT | Retain the header amount independently of repayment allocation |

The supplied definition enables TRN_AMOUNT, NOT_ALLOCATED_TRN_AMOUNT and KRD2204_2. PYMT_ACC, PYMT_INFO, OPEN_ALLOCATE, KRD2204_1 and TRANCHE_NO are not explicitly enabled.

The common field metadata makes TRN_AMOUNT required when its feature is active. It is read-only when allocation type is 2 or the amount feature is inactive. The common document-selection event initializes standard allocation mode.

No dedicated manual payment allocation or customer funding-account selection is established for this operation.

## Operation Process

```mermaid
flowchart TD
    A["Select eligible loan and enter approved decrease"] --> B["Prepare account information: zero allocation request"]
    B --> C["Save and submit"]
    C -.-> D["Authorized transaction dispatch"]
    D --> E["Validate and prepare zero-amount voucher"]
    E --> F["JUSTDOIT execution: I or U"]
    F --> G["EVALUATE_LIMIT_AMOUNT using current database state"]
    G --> H["Restore broker context"]
    H --> I["DO_NEW: stage new cumulative decrease"]
    I --> J["Finalize mapped metadata"]
    J --> K["BOOK_NEW: conditional posting request"]
    K --> L["History and applicable overdue correction"]
    L -.-> M["Subsequent reconciliation if separately invoked"]
```

The dashed final connection is not a demonstrated automatic call. Validation and execution may be separate requests; the evaluator is called on the execution path, not within the VALIDATE-only request.

### 1. Prepare account context

SET_MULTI_ITEM uses the common standard amount-change branch. Because NOT_ALLOCATED_TRN_AMOUNT is active, it passes zero to [GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list), with operation DECREASE_LIMIT.

The allocator selects account records subject to nonzero balances, ALLOCATION_OPER_TYPE, payment-order configuration and routing requirements. The zero request retrieves applicable account information rather than allocating a repayment of the requested decrease.

The common collection correction preserves the header amount when NOT_ALLOCATED_TRN_AMOUNT is active. Thus a requested reduction of 1,000 can remain TRN_AMOUNT = 1,000 even when no positive payment is allocated.

### 2. Validate and submit

Follow the [2204 User Guide](../user-guide.md#save-and-approval) for common submission steps. The header and applicable detail are persisted before dispatch.

JUSTDOIT initializes and validates the records. For P_REQUEST = VALIDATE, it requests journal CREATE when BOBACCOUNTING context is not E, calls the common collateral helper and requests FORMCLOSE, then returns. The DECREASE_LIMIT evaluator is not called in this validation-only branch.

The collateral helper has no dedicated DECREASE_LIMIT action.

### 3. Evaluate the existing limit before application

For each DECREASE_LIMIT header in the insert/update execution pass, JUSTDOIT calls:

```sql
loan_api.evaluate_limit_amount(
    p_doc_no        => current_document,
    p_caller_tx_fid => current_transaction_fid
);
```

The argument names are the actual method parameters; the values above are explanatory placeholders.

The controller preserves TRN_BROKER.G_PRIN_ID and G_ACIN_ID before this call and restores them after normal return or exception. Exceptions propagate to the outer controller handler.

No requested decrease amount is passed to the evaluator. Its documented calculation reads the contract's persisted cumulative decreases. The new DECREASE_LIMIT mapped update occurs later in DO_NEW. Accordingly, this call can reconcile the existing limit state but cannot be assumed to incorporate the current requested decrease.

The evaluator call is not gated by G_CALLER = APEX/SS or the BOBACCOUNTING context check used for normal journal preparation. The operation's EOD definition is N; the separate evaluator can register its own EOD-marked transaction.

### 4. Apply the cumulative decrease

After the evaluator returns, DO_NEW initializes loan context and stages the new LIMIT_DECREASED_AMOUNT. The common LAST_CALC_ACCESS_DATE update applies when its existing value is non-NULL.

For tranche-enabled contracts the operation is explicitly allowed in the no-action dispatch branch. No tranche repayment or creation call is made. Ordinary plan replacement is disabled by configuration.

The common CREATE_ACCOUNT service is called with the operation code and no specific account selector. Actual creation is conditional on its configuration. FINALIZE_ADDTIONAL_PROCESS applies staged metadata.

### 5. Book and finalize

In the second execution pass BOOK_NEW runs. It requests POST only when journal lines exist and the accounting context permits. PLAN_CONTROL = N means its operation-configured plan-control loop does not run.

JUSTDOIT records history and, for APEX/SS insert/update callers, calls the shared overdue-correction service. No second explicit EVALUATE_LIMIT_AMOUNT call for DECREASE_LIMIT appears after DO_NEW in the reviewed controller.

The controller requests document processing and final transaction state. It contains no explicit commit or rollback in JUSTDOIT. Verify actual journal status and limit balance rather than treating transaction finalization as proof that the new available limit has been reconciled.

## Limit Metadata

DO_NEW stages the following mapped change:

```sql
NVL(existing_limit_decreased_amount, 0) + TRN_AMOUNT
```

The tag is LIMIT_DECREASED_AMOUNT, and the original value comes from G_KTD.LIMIT_DECREASED_AMOUNT.

| Existing cumulative decrease | Requested decrease | New cumulative decrease |
|---:|---:|---:|
| NULL | 500 | 500 |
| 200 | 1,000 | 1,200 |
| 1,200 | 300 | 1,500 |

[FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) resolves the configured target and applies the new value. It also records the OLD and NEW metadata for operation history. The physical mapping must be confirmed against deployed configuration.

The expression does not apply NVL to TRN_AMOUNT. A NULL request can produce NULL, and a negative amount can reduce cumulative decreases rather than increase them. These are consequences of the arithmetic, not approved business scenarios.

The controller does not subtract the decrease directly from TEKLIF_TUTAR, make a repayment, or reduce the account's balance through this mapped update.

## Accounting

### Voucher query

The SINGLE_ROW query joins SSV_KRD2204_0_LOG to KRD_TEKLIF_DETAY by loan document. It filters the transaction FID, operation DECREASE_LIMIT, and nondeleted/non-NULL header state.

| Returned field | Source |
|---|---|
| P_BRANCH_NO | Contract SUBE_KOD |
| P_CUSTOMER | Contract MUSTERI_NO |
| P_LIM_ACC | Contract LIMIT_HESAP_NO |
| P_COUNTER_ACC | GLBL_HESAP.GET_ACCOUNT_PR for passive counter-account |
| P_COUNTER_SUB | 9000 plus DOVIZ_KOD_LP |
| P_AMOUNT | Literal 0 |
| P_DESC | LOAN_API_DECREASE_LIMIT message with contract number |
| P_LOAN_TYPE | KREDIT_KHAT |

The query does not use header TRN_AMOUNT as the journal amount. Exactly one result is required by [GET_VOUCHER_DATA_FROM_QUERY](../../../loan-api/api-reference.md#get-voucher-data-from-query); DEFAULT is the group when no GROUP_CODE is returned.

### Template direction

| Debit | Credit | Nominal amounts | Requirement |
|---|---|---|---|
| Customer LIM account | Passive counter-account | P_AMOUNT on both sides | P_LOAN_TYPE IN (KX, OV, KK) |

The explicit local amount fields and sequence ID are blank. The template direction is opposite to INCREASE_LIMIT, but the nominal amount of both operations is zero.

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) maps the query result and evaluates the requirement. [DO_JOURNAL_ENTRY](../../../loan-api/api-reference.md#do-journal-entry) inserts monetary staging records only when NVL(DR_AMOUNT,0) + NVL(CR_AMOUNT,0) is nonzero.

Thus this zero pair does not become a monetary staging row. The shared routine can still call the downstream journal creator with a nonempty collection whose rows are filtered out; expense processing and the actual journal result must be assessed separately.

The separate LIMIT_EVALUATION operation may produce nonzero accounting, but it must not be attributed to the zero-amount DECREASE_LIMIT template.

## Available Limit Reconciliation

[LOAN_API.EVALUATE_LIMIT_AMOUNT](../../../loan-api/api-reference.md#evaluate-limit-amount) selects open NORM contracts of types KX or KK, with a matching limit account and document/branch filters. OV is absent from its cursor even though the 2204 operation lookup allows OV. Other statuses or a missing account match can also result in no selected row. The card expiry predicate is commented out.

For an eligible contract whose maturity is after the logical business date and which has no open category 667, the target is:

```text
ROUND(GREATEST(
    NVL(TEKLIF_TUTAR,0)
  + NVL(LIMIT_INCREASED_AMOUNT,0)
  - NVL(LIMIT_DECREASED_AMOUNT,0)
  - NVL(used_principal,0),
  0),2)
```

When maturity is on or before the logical date or an open category 667 exists, the target is zero.

| KHAT_TIP | Used principal source |
|---|---|
| 2 (non-revolving per source comment) | MAIN_AMOUNT from nondeleted TRANCHE and MIGRATION_MAIN history |
| Other | Absolute net balances of MAIN and OVD_MAIN, including daily movements |

The evaluator compares the signed credit-minus-debit balance of the limit account with this target. The difference is existing balance minus target.

| Difference | Debit | Credit |
|---|---|---|
| Positive | LIM | Passive counter-account |
| Negative | Passive counter-account | LIM |
| Zero | No reconciliation movement | — |

The amount is ABS(difference). A decrease transaction can therefore trigger an increase-side reconciliation if the pre-existing limit balance is below its current calculated target.

The evaluator obtains its own transaction FID, posts with EOD flag Y and records LIMIT_EVALUATION history. The supplied caller FID is stored under CALLER_TX_FID. Its explicit per-contract commit is limited to bulk mode where both the document and caller FID are NULL; the 2204 call supplies both and does not enter that explicit commit branch.

The detailed evaluator reference is shared with [INCREASE_LIMIT](increase-limit.md#available-limit-reconciliation). Its exact current package body and deployment schedule have not been independently reverified in this review.

## Execution Order Example

Assume an open NORM KX contract with future maturity, no category-667 exclusion, all amounts in AZN, unchanged used principal and no concurrent changes.

| Input | Before transaction |
|---|---:|
| Original offer | 10,000 |
| Cumulative increases | 500 |
| Cumulative decreases | 200 |
| Used principal | 3,000 |
| Existing LIM balance | 7,300 |
| Requested new decrease | 1,000 |

### Step A — evaluator before DO_NEW

The stored decrease is still 200. The target is 10,000 + 500 - 200 - 3,000 = 7,300. Existing balance is also 7,300; difference is zero and the evaluator does not create a nonzero reconciliation movement.

### Step B — DO_NEW

The cumulative decrease becomes 200 + 1,000 = 1,200. The revised approved limit is 9,300 and the newly calculated available limit is 6,300.

The original operation voucher still carries zero. The directly reviewed path has no second explicit evaluator call. Without other effects or a later reconciliation, LIM can therefore remain at 7,300 while the calculated target is 6,300.

### Step C — subsequent evaluator, if invoked

The difference is 7,300 - 6,300 = 1,000. The separate accounting movement would debit LIM and credit the passive counter-account by 1,000. A successful posting would bring LIM to 6,300.

| Stage | Cumulative decrease | Calculated target | Illustrative LIM balance |
|---|---:|---:|---:|
| Before execution | 200 | 7,300 | 7,300 |
| Initial evaluator | 200 | 7,300 | 7,300 |
| Metadata finalized | 1,200 | 6,300 | 7,300 |
| Later successful evaluation | 1,200 | 6,300 | 6,300 |

These are conditional arithmetic examples, not executed database results. Other upstream or downstream effects may alter the actual outcome. The observed call order is a review finding, not proof of a production defect.

### Additional case — decrease exceeds unused limit

If the approved limit after a decrease becomes 2,500 and used principal remains 3,000, the evaluator's calculated available limit is zero rather than -500. This does not settle the outstanding principal, and does not independently reject the requested decrease. Confirm the intended business policy for reductions below used principal.

## Related Operations

| Operation | Relationship |
|---|---|
| [INCREASE_LIMIT](increase-limit.md) | Adds cumulative increases; no direct evaluator call in reviewed controller |
| DECREASE_LIMIT | Adds cumulative decreases; evaluator called before application |
| [TRANCHE](tranche.md) | Disbursement and conditional limit-use voucher |
| [PAYMENT](payment.md) | Repayment and conditional revolving-limit restoration |
| LIMIT_EVALUATION | Separate calculated-versus-accounting balance reconciliation |
| [CLOSE](close.md) | Settlement and separate remaining-limit movement |
| [CLOSE_LIMIT](close-limit.md) | Named operation whose complete implementation is not established |

Neither increasing nor decreasing the approved limit necessarily changes the outstanding debt. A revised approved limit, available limit and actual LIM balance must be reconciled separately.

## Reversal

DELETE_CONTROL = Y enables the common later-operation history-sequence check for the same document and date. It is not deletion authorization.

DO_ERASE uses [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) to restore recorded OLD mapped values and any logged snapshots. Before restoration, the shared routine selects same-document, original-date history records with ADDITIONAL_INFO.CALLER_TX_FID equal to the parent FID and delegates their deletion.

This is relevant to LIMIT_EVALUATION because the pre-application evaluator receives the current DECREASE_LIMIT transaction FID. If an evaluation movement was generated and its history recorded with that caller link, it can fall within the related-operation reversal selection.

A later independent evaluation may not carry that parent link. The controller has no explicit DECREASE_LIMIT delete-path recalculation of the current available limit. BOOK_ERASE follows the common conditional journal-erasure mechanism.

Reconcile the restored cumulative value, related evaluation history and current LIM ledger. Do not assume a new INCREASE_LIMIT is equivalent to authorized original-transaction reversal. See the [shared reversal mechanism](../technical-reference.md#reversal).

## Dependencies

| Method | Role |
|---|---|
| KRD2204_0_API.VALIDATE_ROW | Eligibility and portfolio checks |
| KRD2204_0_API.SET_MULTI_ITEM | Zero-request account information and header amount |
| KRD2204_0_API.JUSTDOIT | Pre-application evaluation and transaction coordination |
| KRD2204_0_API.DO_NEW | Stage cumulative decrease |
| KRD2204_0_API.BOOK_NEW | Conditional normal journal posting |
| [LOAN_API.EVALUATE_LIMIT_AMOUNT](../../../loan-api/api-reference.md#evaluate-limit-amount) | Separate limit reconciliation and caller-linked history |
| [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Applicable account detail |
| [LOAN_API.ADD_COLUMN_UPDATE](../../../loan-api/api-reference.md#add-column-update-1) | Stage mapped decrease |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply metadata |
| [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) | Conditional common account creation |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Zero-amount voucher handling |
| [LOAN_API.CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) | Monetary or metadata-only history |

### Data objects

| Object | Role |
|---|---|
| KRD_TEKLIF_DETAY | Contract offer, status, limit adjustments and account reference |
| CS_ACCOUNT | Open LIM eligibility, limit balance and current principal |
| LOAN_CATEGORY | Category-667 evaluator exclusion |
| LOAN_OPERATION_HISTORY | Non-revolving use and parent/child transaction history |
| SS_KRD2204_0_LOG / SSV_KRD2204_0_LOG | Persisted operation header and voucher input |
| SS_KRD2204_2_LOG | Account context |
| LOAN_ACC_TYPES_PR / KRD_PYM_ORDER | Account-detail configuration |
| LOAN_PORTFOLIO_LITE | Common validation context |
| LOAN_OPERATION_DESC / LOAN_OPERATION_VOUCHER | Operation and voucher configuration |
| GL_JOURNAL_LINES | Actual financial evidence |

## Error Handling

| Situation | Review |
|---|---|
| Loan unavailable | Open B/C loan, KX/KK/OV type, open LIM account and portfolio |
| Invalid decrease | Approved positive non-NULL amount, used principal and policy restrictions |
| WOFF loan | Common status validation |
| Voucher cardinality failure | Active header and unique matching contract |
| No evaluation movement | Existing balance versus old target, evaluator eligibility and query result |
| Available limit remains unchanged | Pre-application evaluation order and subsequent reconciliation |
| OV or non-NORM loan | Evaluator selection differs from operation lookup |
| Target becomes zero | Category 667, maturity or arithmetic floor |
| Reversal inconsistency | OLD values, CALLER_TX_FID and independent later evaluations |

### Implementation details to verify

- The evaluator runs before DO_NEW; the new decrease is not passed as an input.
- There is no second explicit evaluator call after metadata finalization in JUSTDOIT.
- The voucher amount is zero; separate evaluation movements have a different transaction identity.
- The evaluator can skip OV and non-NORM contracts admitted by the screen lookup.
- No dedicated controller amount/available-limit sufficiency check is present for DECREASE_LIMIT.
- A reduction below used principal yields a zero available-limit target, not a repayment or an automatic business rejection.
- Related evaluator history can be selected for reversal by CALLER_TX_FID; independent later reconciliations require separate review.

Recommended authorized tests include an already-reconciled limit, a stale existing balance above or below the target, an increase-side reconciliation during a decrease, OV, revolving and non-revolving contracts, decreases exceeding unused limit, zero/negative/NULL amounts, expired maturity, category 667 and original-transaction reversal.

These observations are static review findings. The actual reconciliation timing, delegated accounting behavior and runtime transaction atomicity remain to be confirmed.

[2204 Technical Reference](../technical-reference.md) · [Troubleshooting](../error-handling.md) · [← 2204 — Operations](../README.md#operations)
