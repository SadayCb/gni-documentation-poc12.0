# LEGAL_PROC — Legal debt recognition

[← 2204 — Operations](../README.md#operations)

*Məhkəmə icraatına verilməsi üçün müraciət*

## Description

LEGAL_PROC records the amount associated with a loan's referral for legal proceedings. In the configured accounting workflow, it debits the facility's legal-principal account and credits a designated legal counter-account.

The amount is entered as a separate operation amount, rather than distributed as a loan repayment. The operation recognizes legal debt; [LP_PAYMENT](lp-payment.md) collects that debt later.

LEGAL_PROC does not itself establish a court judgment, transfer all outstanding loan balances to legal accounts, change the contract's loan status to LEGAL_PROC or automatically stop interest calculation. The separate court-decision workflow has additional rules.

**On this page:** [Business Rules](#business-rules) · [Operation Fields](#operation-fields) · [Operation Process](#operation-process) · [Accounting](#accounting) · [Payment Plan and Controls](#payment-plan-and-controls) · [Related Processes](#related-processes) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Behavior |
|---|---|
| Loan eligibility | Open contract (KDATE IS NULL) with KR_STATUS B or C |
| Loan status | No explicit LOAN_STATUS restriction in the configured lookup; LEGAL_PROC is permitted by the controller's WOFF-status check |
| Operation amount | Header TRN_AMOUNT; independent of repayment allocation |
| Legal account | Facility LP_KREDI_HESAP_NO supplies the debit subaccount |
| Payment account | Not an enabled funding-account feature; recognition does not require a customer repayment |
| Ordinary plan | KRD2204_1 is not enabled |
| Plan control | Y |
| Deletion-sequence control | Y |
| EOD operation definition | N |

The legal amount should be supported by the authorized business documentation. The reviewed controller does not contain a dedicated positive-amount or legal-expense-limit validation for LEGAL_PROC; the TRANCHE-specific amount check and PAYMENT/LP_PAYMENT-specific update-type range check do not cover it.

The lookup establishes eligibility to select a loan, not the validity of the underlying legal request. Actual permissions and any additional upstream validation depend on the deployed workflow.

## Operation Fields

| Field / region | Meaning | Use |
|---|---|---|
| OPER_TYPE | Əməliyyat Növü | LEGAL_PROC |
| DOC_NO | Sənəd № | Eligible loan document |
| TRN_AMOUNT | Əməliyyat Məbləği | Approved legal amount; source of the voucher amount |
| DESCRIPTION | Açıqlama | Required common operation description |
| KRD2204_2 | Account detail | Review applicable linked accounts and balances |
| KRD2204_2_PYMT | Payment-detail feature | Configured account-detail presentation |
| KRD2204_2_COUNTER | Counter-account feature | Configured account-detail presentation |

The operation enables TRN_AMOUNT, NOT_ALLOCATED_TRN_AMOUNT, KRD2204_2, KRD2204_2_PYMT and KRD2204_2_COUNTER. PYMT_INFO, PYMT_ACC, OPEN_ALLOCATE, KRD2204_1 and TRANCHE_NO are not explicitly enabled. Enabled detail features do not turn this recognition operation into repayment.

The common field metadata requires an amount when TRN_AMOUNT is active and controls editability through allocation mode and other conditions. Verify actual default values and visibility in the deployed screen. Do not assume manual allocation or ordinary plan preview is available.

## Operation Process

```mermaid
flowchart TD
    A["Select LEGAL_PROC and eligible loan"] --> B["Enter approved legal amount"]
    B --> C["Prepare account detail with zero allocation request"]
    C --> D["Keep header legal amount"]
    D --> E["Save and submit"]
    E -.-> F["Authorized transaction dispatch"]
    F --> G["Validate loan and prepare journal"]
    G --> H["Apply shared account / metadata processing"]
    H --> I["Post applicable legal-debt voucher"]
    I --> J["Plan control and history"]
    J --> K["Later legal-debt collection via LP_PAYMENT"]
```

The diagram describes the configured and controller-level responsibilities. The authorization/dispatch boundary is not a demonstrated runtime trace. Later collection is a separate operation, not an automatic consequence of LEGAL_PROC.

### 1. Select the loan

Select an eligible open B/C contract. The operation-specific lookup uses the loan document and optional document filter. It does not require an existing nonzero legal balance, unlike LP_PAYMENT.

VALIDATE_ROW checks that the operation lookup returns exactly one matching loan and that LOAN_PORTFOLIO_LITE supplies its portfolio context. LEGAL_PROC is explicitly allowed in the written-off loan restriction. This permission does not establish a separate NPL_LP_MAIN accounting route.

### 2. Enter the legal amount

Enter the amount authorized for recognition. The configured voucher uses the operation header, not a sum of allocated account payments.

The feature NOT_ALLOCATED_TRN_AMOUNT is important. In the standard amount-change path, SET_MULTI_ITEM passes zero to [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list), while retaining the header amount.

| Value | Example |
|---|---:|
| Header TRN_AMOUNT | 150 |
| Amount supplied to the allocation helper | 0 |
| Positive allocation required to recognize the legal amount | No |
| Configured voucher nominal amount | 150 |

A zero request to the allocator is a supported account-information retrieval path. It may return eligible account rows and plan information without positive payments. The controller's account-detail correction does not replace TRN_AMOUNT with the returned allocation sum when NOT_ALLOCATED_TRN_AMOUNT is active.

This distinction is the main difference from a repayment operation. The account detail can show zero payment while the legal-debt voucher has a nonzero amount.

### 3. Save and validate

Use the [2204 User Guide](../user-guide.md#save-and-approval) for common submission and review actions. The form persists the header and applicable details before passing the operation to the transaction framework.

The VALIDATE stage of JUSTDOIT requests journal preparation in CREATE mode when the accounting context permits. The voucher query must find the header, loan and facility and resolve the required legal and counter-account coordinates.

### 4. Apply and post

LEGAL_PROC is not a closure operation. In insert/update execution, JUSTDOIT calls DO_NEW before BOOK_NEW.

DO_NEW initializes the loan context, stages common mapped metadata changes (including LAST_CALC_ACCESS_DATE when the existing value is non-NULL), and calls [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) with the operation code and no specific account-type selector. That shared method can create accounts whose CREATION_OPER_TYPE includes LEGAL_PROC, subject to configuration and creation conditions. The actual set of created accounts is not established by this call alone.

[FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) applies the staged mapped changes. There is no dedicated LEGAL_PROC branch that sets LOAN_STATUS or transfers principal/interest balances.

BOOK_NEW checks existing journal lines and accounting context before requesting POST. It also invokes plan control for applicable APEX/SS callers because PLAN_CONTROL is Y. JUSTDOIT then records history and calls the common overdue-correction service for applicable APEX/SS insert/update processing.

Journal preparation can occur before the shared account-creation stage. The required facility legal-account reference must therefore be available at the relevant voucher stage; do not rely on DO_NEW to repair an earlier missing-account error.

## Accounting

### 1. Resolve the voucher input

LEGAL_PROC uses one SINGLE_ROW query and one DEFAULT voucher template. The query joins SS_KRD2204_0_LOG, KRD_TEKLIF_DETAY and KRD_TESIS by document, filters the transaction FID and operation code, and excludes deleted or NULL header states.

It does not read SS_KRD2204_2_LOG to determine the legal amount.

| Query output | Source / purpose |
|---|---|
| P_BRANCH_NO | Contract branch (SUBE_KOD) |
| P_CUSTOMER | Contract customer (MUSTERI_NO) |
| P_MAIN_ACC | Facility legal-principal subaccount (LP_KREDI_HESAP_NO) |
| P_AMOUNT | Header TRN_AMOUNT |
| P_AMOUNT_LC | TRN_AMOUNT multiplied by the rate for contract DOVIZ_KOD_LP |
| P_DESC | Operation code |
| P_COUNTER_BRANCH | Branch resolved from the designated legal counter-account |
| P_COUNTER_ACC | Account identifier resolved from that counter-account |
| P_COUNTER_SUB | 9000 plus the facility DOVIZ_KOD |

The configured legal counter-account is found through scalar lookups against GL_ACCOUNT_SUB_BALANCE using a fixed original-account identifier. The exact internal account identifier is omitted here. Both lookups must resolve the intended record: zero matches can return NULL, and multiple matches can cause a scalar-query cardinality error.

The legal subaccount is taken directly from the facility; the query does not use GET_ACC_TYPE_BY_STATUS to select an NPL legal account.

### 2. Debit and credit

| Side | Account role | Nominal amount | Explicit local amount |
|---|---|---|---|
| Debit | Facility legal-principal account | P_AMOUNT | P_AMOUNT_LC |
| Credit | Designated legal counter-account | P_AMOUNT | P_AMOUNT_LC |

The voucher contains no additional requirement expression or sequence ID. The default requirement is therefore true in the shared voucher engine.

The debit creates or increases the applicable legal receivable under the configured account mapping. The credit is the balancing counter-account movement. Neither side is a debit to the customer's payment account.

### 3. Example — recognize 150 AZN of legal debt

Assume the facility legal account has a zero outstanding balance, the legal amount is 150 AZN and all account mappings are valid.

| Debit | Credit | Amount |
|---|---|---:|
| Legal principal | Legal counter-account | 150 AZN |

After successful posting, the legal receivable increases by 150 AZN, assuming the account has the expected active classification. There is no customer cash collection at this stage.

If the customer later pays 60 AZN through an eligible [LP_PAYMENT](lp-payment.md) normal legal-account route:

| Event | Legal balance |
|---|---:|
| Initial balance | 0 |
| LEGAL_PROC recognition | 150 |
| LP_PAYMENT settlement | 90 |

These examples illustrate the configured roles, not executed tests or a rule for determining the legally approved amount.

### 4. Currency considerations

The legal-account register identifies LP_MAIN and NPL_LP_MAIN as local-currency account types. However, the LEGAL_PROC voucher uses the same header nominal amount on both sides and explicitly maps both local amounts to the header amount multiplied by the contract rate. The counter subaccount is derived from the facility currency, which is a separate source from the contract currency used for the rate.

For an illustrative header amount of 100 and contract rate of 1.70, the template maps nominal debit 100, nominal credit 100, local debit 170 and local credit 170. It does not convert the nominal legal-account debit to 170 automatically in the voucher query.

That is the literal configured mapping, not a recommendation to post a particular foreign-currency legal expense. For foreign-currency contracts, confirm the intended unit of the header amount, actual legal-account currency, counter-account currency and effective local amount with accounting.

Unlike the LP_PAYMENT templates, LEGAL_PROC explicitly supplies local amounts to the shared journal service. [DO_JOURNAL_ENTRY](../../../loan-api/api-reference.md#do-journal-entry) uses supplied local amounts in preference to its derived conversion and applies its minimum local-amount expression. The eventual journal must be checked independently.

### 5. Journal preparation and cardinality

[CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) executes the configured voucher query for the transaction and calls [GET_VOUCHER_DATA_FROM_QUERY](../../../loan-api/api-reference.md#get-voucher-data-from-query).

SINGLE_ROW requires exactly one result row; zero or multiple rows are rejected. Because the query is transaction-scoped, multiple active LEGAL_PROC headers or duplicate joined records can violate this expectation.

The query has no explicit positive-amount predicate. The shared journal service stages a record only when the sum of nominal debit and credit values is nonzero; it does not itself establish a valid positive legal amount or independently validate balanced local equivalents. Confirm the authorized amount before submission and the actual posted journal after execution.

## Payment Plan and Controls

### Ordinary loan

The LEGAL_PROC configuration does not enable ordinary repayment-plan processing, schedule modification, maturity modification, rate changes or interest-stop features. There is no dedicated plan-generation or replacement path for this operation.

Common events may call UPDATE_PAYMENT_PLAN, but the routine gates ordinary-plan processing through KRD2204_1. A call alone does not establish a plan change.

### Tranche-enabled loan

DO_NEW explicitly permits LEGAL_PROC in the tranche-enabled operation dispatch, in the branch that performs no tranche PAYMENT call. The amount-change handler also does not include LEGAL_PROC in its tranche ALLOCATE operation family.

Therefore the reviewed controller does not establish a dedicated tranche allocation, tranche balance change or tranche plan update for LEGAL_PROC. Common account, metadata, history and overdue-correction processing can still apply.

### Plan consistency control

PLAN_CONTROL = Y is independent of the ordinary plan feature. BOOK_NEW invokes [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) for applicable APEX/SS callers even though LEGAL_PROC does not generate a new schedule.

The wrapper checks exemptions in LOAN_EOD_CONTROL_EXP and otherwise delegates to GET_PLAN_ERROR. An existing plan inconsistency can therefore be reported during LEGAL_PROC processing; the control is not a repair mechanism.

### History and reversal

[CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) derives signed monetary movements from qualifying posted journals. A correctly linked legal account can contribute to LP_MAIN_AMOUNT or NPL_LP_MAIN_AMOUNT according to its actual account type. History can also be recorded without qualifying posted monetary movements; verify the journal and legal balance.

DELETE_CONTROL = Y invokes the shared history-sequence rule for later nondeleted transaction FIDs on the same document and transaction date. This is distinct from authorization to delete. DO_ERASE and BOOK_ERASE follow the common reversal/erasure path; review the original journal and mapped changes before any recovery action.

## Related Processes

| Process | Relationship to LEGAL_PROC |
|---|---|
| [LP_PAYMENT](lp-payment.md) | Repays the recognized legal receivable using normal or written-off legal-account templates |
| [PAYMENT](payment.md) | General repayment; includes a configured legal-principal group |
| [WOFF_PAYMENT](woff-payment.md) | Written-off repayment; includes a written-off legal-principal group |
| [AUTO_PAYMENT](auto-payment.md) | Can generate LP_PAYMENT for eligible loans; does not generate LEGAL_PROC as its payment operation |
| [LOAN_CATEGORY_API.APPLY_COURT_DECISION](../../../loan-category-api/api-reference.md#apply-court-decision) | Separate court-decision processing, with its own declared debt components, historical payments, accounting and category/plan rules |

LEGAL_PROC is not equivalent to COURT_DECISION. The latter processes pending decision records from LOAN_COURT_DECISION_LIST and considers declared principal, interest, penalty and legal expenses. Some decision branches adjust existing legal-account balances and consider payments made after the decision date.

The reviewed LEGAL_PROC controller does not directly invoke APPLY_COURT_DECISION or insert a court-decision record. Do not assume the referral automatically initiates or completes the separate decision workflow.

The automatic-payment service excludes contracts whose LOAN_STATUS is exactly LEGAL_PROC, but this recognition operation does not itself set that status. These are different concepts: operation code versus contract status.

## Dependencies

### Controller procedures

Package: GAIA.KRD2204_0_API

| Procedure | Purpose |
|---|---|
| VALIDATE_ROW | Eligibility lookup, portfolio and applicable status validation |
| SET_MULTI_ITEM | Preserve header legal amount while preparing account information |
| UPDATE_PAYMENT_PLAN | Common gated plan preparation; ordinary feature absent here |
| JUSTDOIT | Validation, execution, booking and history |
| DO_NEW | Shared metadata and account creation/finalization |
| BOOK_NEW | Conditional journal posting and plan control |
| DO_ERASE / BOOK_ERASE | Common reversal and journal erasure |

### Shared procedures and functions

| Method | Purpose |
|---|---|
| [LOAN_API.GENERATE_ALLOCATED_PAYMENT_LIST](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Account information with zero allocation request |
| [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) | Conditional creation of configured loan accounts |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Apply mapped metadata changes |
| [LOAN_API.CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) | Configured legal-debt voucher |
| [LOAN_API.GET_VOUCHER_DATA_FROM_QUERY](../../../loan-api/api-reference.md#get-voucher-data-from-query) | SINGLE_ROW query conversion and cardinality |
| [LOAN_API.DO_JOURNAL_ENTRY](../../../loan-api/api-reference.md#do-journal-entry) | Journal staging and posting |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Applicable consistency check |
| [LOAN_API.CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) | Posted monetary history and metadata |
| GLBL_CCY.GET_CUR_RATE | Explicit local amount from contract currency |
| LOAN_REPORT_API.GET_LOAN_LOV_QUERY | Operation-specific eligible loan lookup |
| LOAN_REPORT_API.IS_FEATURE_ACTIVE | Applicable feature gates |

### Data objects

| Object | Role |
|---|---|
| KRD_TEKLIF_DETAY | Loan eligibility, branch/customer and contract currency |
| KRD_TESIS | Legal account reference and facility currency |
| GL_ACCOUNT_SUB_BALANCE | Designated legal counter-account resolution |
| LOAN_OPERATION_DESC / LOAN_OPERATION_VOUCHER | Operation and accounting definitions |
| SS_KRD2204_0_LOG | Header amount, operation and transaction FID |
| SS_KRD2204_2_LOG | Shared account detail; not the legal voucher amount source |
| LOAN_PORTFOLIO_LITE | Portfolio validation context |
| LOAN_ACC_TYPES_PR / KRD_PYM_ORDER | Account-information and conditional account creation configuration |
| LOAN_EOD_CONTROL_EXP | Plan-control exemption |
| GL_JOURNAL_LINES / LOAN_OPERATION_HISTORY | Accounting and history evidence |

## Error Handling

| Situation | What to check |
|---|---|
| Loan unavailable or duplicate result | Open B/C contract, operation lookup and portfolio context |
| Legal amount invalid or missing | Authorized amount, form validation and persisted TRN_AMOUNT |
| Missing legal account reference | KRD_TESIS.LP_KREDI_HESAP_NO and configured account creation/reference synchronization |
| Missing or ambiguous counter-account | Designated original-account mapping in GL_ACCOUNT_SUB_BALANCE |
| SINGLE_ROW query failure | Active header count and joined contract/facility cardinality |
| Local amount mismatch | Contract rate, facility currency, actual debit/credit account currencies and supplied local amounts |
| Existing plan inconsistency | DO_PLAN_CONTROL diagnostic and applicable exemption |
| Uncertain posting or reversal | Original transaction, journal and actual legal balance before retry |

### Implementation details to verify

- The configured legal voucher consumes the header amount regardless of the zero-allocation request. Confirm the amount is not accidentally overwritten by an unintended UI event.
- The controller lacks a dedicated positive-amount validation for LEGAL_PROC; confirm the approved validation path for zero, negative and excessive legal requests.
- The operation allows WOFF loan selection, but the voucher uses the facility's LP_KREDI_HESAP_NO without a status-dependent NPL mapping. Verify the intended account treatment for written-off contracts.
- The shared account creation runs after validation-stage journal preparation. Verify the required legal account is present when the query runs.
- The operation uses a fixed counter-account lookup and explicit local amounts. Verify both currency dimensions, especially for a foreign-currency loan.
- Plan control is enabled even though no ordinary plan change is configured. Check existing plan consistency.
- Repeated recognition is not prevented by a dedicated duplicate legal-request check in the reviewed operation logic; the surrounding business workflow must prevent unauthorized duplicate recognition.

These are implementation observations, not confirmed production defects. Recommended test cases include normal and written-off contracts, local and foreign currencies, missing legal/counter accounts, zero and negative amounts, repeated requests, tranche-enabled contracts, subsequent LP_PAYMENT and authorized reversal.

[2204 Technical Reference](../technical-reference.md) · [Troubleshooting](../error-handling.md) · [← 2204 — Operations](../README.md#operations)
