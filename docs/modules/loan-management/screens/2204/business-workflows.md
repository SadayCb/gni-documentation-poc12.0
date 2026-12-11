# Screen 2204 — Business Workflows

[← Screen 2204 overview](README.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Source review in progress — Stage 3.3 (limit management; configuration clarifications).** Business-rule, configuration and runtime reconciliation remain pending.

## Configuration-driven operations

The supplied LOAN_OPERATION_DESC extract for TRN_CALLER 2204 contains 27 unique operation codes. The functional grouping below is a documentation classification, not a stored grouping or a verified execution order. The existence of a metadata row is not evidence of UI availability.

| Group | Operation codes | Count |
|---|---|---:|
| Disbursement and accounts | DISBURSE_LOAN, TRANCHE, CREATE_ACCOUNT | 3 |
| Payment and closure | PAYMENT, AUTO_PAYMENT, WOFF_PAYMENT, LP_PAYMENT, CLOSE | 5 |
| Limit management | INCREASE_LIMIT, DECREASE_LIMIT, CLOSE_LIMIT | 3 |
| Schedule and restructuring | UPD_SCHEDULE, CHANGE_END_DATE, PROLONGATION, CAPITALIZATION, REST, REST_WITH_FROZEN | 6 |
| Interest and penalty | STOP_INT, STOP_PEN_INT, CHANGE_INT, CHANGE_PEN_INT, INT_REDEMP, PEN_REDEMP | 6 |
| Write-off and legal | WOFF, UN_WOFF, DEL_FROM_NPL, LEGAL_PROC | 4 |

## Configuration dimensions

| Metadata dimension | Counts in supplied extract |
|---|---|
| VOUCHER_QUERY populated | 11 of 27 |
| QUERY_RESULT_TYPE | 5 SINGLE_ROW; 6 MULTI_ROW; 16 blank |
| APEX_CONDITIONS populated | 19 of 27 |
| LOAN_LOV_QUERY populated | 19 of 27 |
| IS_EOD_OPER_YN | 2 Y; 25 N |
| DELETE_CONTROL | 25 Y; 2 N |
| PLAN_CONTROL | 23 Y; 4 N |

These flags describe the supplied configuration, not verified deletion permission, posting success, EOD execution or plan validation. For instance, the two EOD-marked operation rows still require separate caller and eligibility analysis. The dynamic predicates and voucher-query semantics will be reviewed individually in the operation stage.

## Initial page flow

```mermaid
flowchart TD
  R["Page 2: report"] -->|"CREATE / CREATE_MAIN"| F["Page 3: operation form"]
  F --> C["Transaction context and collection initialization"]
  C --> S["Operation / document selection"]
  S --> D["Dynamic field behavior and controller calculations"]
  D --> O["Configured request and processing"]
  O -.-> A["Page 4: manual allocation adjustment"]
  O -.-> R
  A -.-> P["Page 30: success page"]
```

The solid links summarize source-observed entry and initialization; dashed links represent export-declared navigation whose complete conditions and runtime handoffs still need analysis. Page 3 includes both a branch to page 4 and a branch to page 2. Page 4 includes a branch to page 30. This is not a complete transaction state machine.

## Next review

Trace every configured operation through metadata, dynamic field behavior, document eligibility, header/detail persistence, controller dispatch, accounting, plan and history effects. Distinguish UI-driven, direct, EOD and unresolved paths; do not infer reachability from operation names.

**Sources:** A01, A02, A14, A15, A17–A19.

## Dynamic interaction prerequisites

The operation/document selection and allocation events are now traced in [Technical Reference — Dynamic field configuration](technical-reference.md#stage-2-dynamic-field-configuration). A configured operation's existence alone does not establish that a user can select it or that each feature is active. The detailed operation review has begun below.

## Feature and lookup evaluation — confirmed source behavior

The current LOAN_REPORT_API Body (A20) establishes the operation feature evaluator and loan lookup helper behavior. Multi-feature conditions are not general OR expressions: literal Y returns immediately; other values update the local result and continue. Missing configuration or evaluation errors can return FALSE. The two operation LOV helpers distinguish new-entry from existing-document view context and have different return contracts. See [supplemental review](technical-reference.md#supplemental-review-feature-evaluator-and-editable-reports). Operation-level eligibility is now being documented by group.

## Confirmed server-side operation selection

The current GLBL_LOV Body (A22) confirms that the application 2204 LOV_OPER_DOC_NO search resolves operation-specific SQL through LOAN_REPORT_API.GET_LOAN_LOV_SQL, falling back to the configured LOV definition. A selected document then participates in the field-event dispatcher, configured controller callback and dynamic mask evaluation. These are separate search and event paths. See [GLBL_LOV server-side framework](technical-reference.md#supplemental-review-glbl_lov-server-side-framework) for the verified source trace and remaining deployment requirements. The first three operation profiles are documented below.


## Stage 3.1 — Disbursement and account creation

**Scope:** current A15 operation extract (DISBURSE_LOAN 348–366, TRANCHE 553–604, CREATE_ACCOUNT 888), A02 main-controller Body and the already-reviewed A14/A20/A22 UI mechanism. Shared API links refer to existing POC 11.0-derived documentation in this repository; no older source file is substituted. Voucher queries are summarized as input projections, not executable SQL. The subsequently supplied A23–A25 extracts resolve part of the voucher, account and LOV configuration; see the reconciliation below. Deployed configuration and upstream callers remain unverified. The three profiles are statically documented at this level; accounting and runtime certification are pending.

### Configuration comparison

| Attribute | DISBURSE_LOAN | TRANCHE | CREATE_ACCOUNT |
|---|---|---|---|
| Business label | Kreditin verilməsi | Kreditin təkrar verilməsi | OAPI account creation |
| VOUCHER_QUERY | Present | Present | Empty |
| QUERY_RESULT_TYPE | SINGLE_ROW | SINGLE_ROW | Empty |
| APEX_CONDITIONS | Empty | Seven features | Empty |
| LOAN_LOV_QUERY | Empty | Present | Empty |
| IS_EOD_OPER_YN | N | N | Y |
| DELETE_CONTROL | Y | Y | N |
| PLAN_CONTROL | Y | Y | Y |

The flags are configuration values, not a direct authorization or caller contract. In particular CREATE_ACCOUNT's label refers to OAPI, but its EOD flag alone does not prove an actual scheduled execution. A blank operation-specific lookup can fall back to a configured LOV search; neither an operation row nor a default lookup establishes usable UI execution.

<a id="disburse-loan"></a>
### DISBURSE_LOAN — Initial loan disbursement

**Purpose and entry boundary.** The supplied row describes initial disbursement. It has voucher metadata but no operation-specific field features or loan lookup query. This differs from TRANCHE, for which the current screenshots and field rules provide an actual observed selection state. No DISBURSE_LOAN-specific branch is found in the active 2204 DO_NEW tranche creation or ordinary-plan creation logic. The origin of the header, initial loan/facility creation and authorized invocation must be established from the upstream disbursement source, not inferred from the operation name.

**Voucher input.** The configured query reads the operation header, linked loan contract and facility by document and transaction. It supplies loan branch/customer/main-account coordinates, operation amount and rate-converted local amount, facility payment-account coordinates, a localized description, loan type and limit/counter-account information. The configured query has SINGLE_ROW result type. It does not itself post or determine debit/credit direction; those roles are selected by the configured voucher mapping. See [create_journal_entries](../../loan-api/api-reference.md#create-journal-entries). In contrast to TRANCHE, the payment coordinates come from the facility rather than a header-level override.

**2204 execution scope.** Where this operation reaches the ordinary controller pipeline, JUSTDOIT initializes and validates the transaction, calls DO_NEW for applicable insertion/update processing, then BOOK_NEW and history finalization. DO_NEW stages common additional metadata and delegates configured account creation, but the supplied operation metadata has no ordinary schedule feature. The tranche-specific disbursement mutation described below does not apply to DISBURSE_LOAN. The controller's supported-operation dispatch for tranche-enabled loans must be reconciled with the upstream caller; do not present this route as an approved way to originate every loan.

**Evidence needed:** the actual initial-disbursement entry point (including the relevant 2201 or other caller if applicable), associated header construction, voucher templates and product/account configuration. No successful initial-disbursement transaction is demonstrated in the supplied screenshots.

<a id="tranche"></a>
### TRANCHE — Loan or tranche disbursement

**Purpose and document eligibility.** The operation represents disbursement against a loan contract. The selected-operation screenshot establishes that TRANCHE is displayed on page 3 in at least one observed context. The configured loan selection considers open contracts, loan status and permitted combinations of loan type and disbursement status; it is not a general lookup of every loan. The operation-specific query is used by the current 2204 document-search path. Exact selection and validation must be verified against the deployed definitions and authorized fixtures, including initial and subsequent disbursement.

**Feature register (all seven configured features).**

| Feature | Configured behavior |
|---|---|
| PYMT_INFO | Y — payment/operation detail context |
| PYMT_ACC | Y — payment-account controls |
| TRN_AMOUNT | Y — transaction amount |
| NOT_ALLOCATED_TRN_AMOUNT | Y — transaction amount is not an allocated repayment |
| KRD2204_1 | Enabled for loans without tranche-level information |
| KRD2204_2 | Y — account balance/detail region |
| TRANCHE | Enabled for tranche-information loans |

Other feature keys are not defined in this supplied row. The feature evaluator described in the Technical Reference determines runtime values. The current and proposed loan-information regions are not assumed to be enabled merely because loan context is loaded.

**Form defaults and amount.** Document selection sets standard allocation and initializes operation description. For the applicable loan types the offered amount is assigned as the initial operation amount. Facility payment coordinates populate the form; the currency compatibility check participates in account selection. The amount-change handler computes range-based interest commission when the loan uses BY_RANGE. The account-detail helper receives zero as the allocation amount because NOT_ALLOCATED_TRN_AMOUNT is active. This is not a zero disbursement: the operation header retains the requested amount independently of the repayment-allocation calculation. Commission schedule, tranche type and term remain subject to the metadata gates described in the field register. See A02 2350–2361, 2572–2592, 2775–2815 and A14.

**Validation.** A02 VALIDATE_ROW (642–726) checks the loan lookup result, requires valid portfolio context and rejects nonpositive TRANCHE amounts. Write-off status has separate operation restrictions. This routine is not a complete limit or authorization guarantee; limit eligibility and downstream validation must be tested through the supported entry point.

**Standard-loan plan.** With KRD2204_1 active, UPDATE_PAYMENT_PLAN prepares the ordinary plan in the temporary workspace, beginning with account detail and existing plan information. For past maturity, it adjusts or creates current logical-date principal and interest rows. For maturity on or after the logical date, the generation path resolves payment dates and grace periods, adds the new principal to the schedule calculation and invokes [create_schedule](../../loan-api/api-reference.md#create-schedule). For initial disbursement status, grace values come from the existing contract plan record; otherwise they are resolved through shared grace logic. Generated rows are mapped to the loan's status-specific principal/interest account types. APEX routes the preview into the KRD2204_1 collection, while other supported callers use their corresponding persisted detail or direct plan path. On transaction application DO_NEW snapshots and replaces the ordinary plan using persisted nondeleted plan details; the schedule's maximum date is staged as plan-end metadata. The general transaction/plan lifecycle will receive further review in stages 4–5. Sources: A02 925–965, 1459–1496, 1628–1759, 1900–1971, 2000–2119, 2185–2274.

**Tranche-enabled plan.** With tranche information enabled, the ordinary KRD2204_1 feature is not active for the supplied TRANCHE row. DO_NEW instead delegates [create_tranche](../../loan-tranche-api/api-reference.md#create-tranche) with document, tranche type, term, principal, interest commission, transaction FID and logical date. The shared service controls tranche master/history and plan creation or configured merge behavior; do not apply the ordinary-plan formulas unconditionally. Actual parameter values require the deployed tranche configuration.

**Commission and contract updates.** In initial disbursement status, positive commission and HAS_COM_SCHEDULE=Y cause a snapshot of KRD_KOM_PLAN_DETAY and insertion of schedule rows from [get_commission_schedule](../../loan-api/api-reference.md#get-commission-schedule). The schedule uses facility start/maturity and contract day-count type. Commission-payment and has-commission-plan metadata are staged in the corresponding branch. For TRANCHE, the controller stages disbursement status B, accumulates the requested principal into the facility's recorded tranche total and accumulates commission (NULL commission normalized to zero). These staged updates are applied through [finalize_addtional_process](../../loan-api/api-reference.md#finalize-addtional-process). A02 967–1022. Whether a particular commission or repayment plan is generated must be reconciled with actual products and transaction inputs.

**Voucher inputs and posting.** The SINGLE_ROW TRANCHE query reads the header, contract and facility. Besides the common disbursement projection it includes header payment coordinates with per-field fallback to facility coordinates, interest account, interest-commission amount, matrix-derived interest-income account, commission account and commission amount. The requested amount is projected in loan currency and converted to local currency using the contract rate. The input projection is not a journal; exact debit/credit directions, conditions, sequence and local-currency treatment require LOAN_OPERATION_VOUCHER. Both validation-time journal preparation and final booking are delegated to the shared journal mechanism under the controller's normal accounting conditions.

```mermaid
flowchart TD
  A["TRANCHE: choose eligible loan"] --> B["Amount, payment account and conditional commission"]
  B --> C["Account detail and plan preview"]
  C --> D["Persist transaction header and applicable detail"]
  D --> E["Controller validation / journal preparation"]
  E --> F{"Tranche information enabled?"}
  F -->|No| G["Apply ordinary plan from persisted detail"]
  F -->|Yes| H["Shared create_tranche"]
  G --> I["Conditional commission plan and staged metadata"]
  H --> I
  I --> J["Configured account creation / finalize"]
  J --> K["Conditional booking, history and plan control"]
```

The diagram groups source-observed responsibilities; commission creation actually precedes CREATE_TRANCHE within the TRANCHE branch, and the ordinary plan replacement precedes that branch. It is not a literal execution-order trace or an assertion of successful accounting.

<a id="create-account"></a>
### CREATE_ACCOUNT — Configured loan account creation

**Purpose and entry boundary.** The metadata label refers to account/subaccount creation for OAPI. No voucher query, query-result type, field feature JSON or operation-specific loan lookup is supplied. This is not evidence that it is an ordinary selectable manual 2204 operation. Identify its authorized upstream entry and transaction header/detail construction from the current OAPI source before writing a user instruction.

**Controller behavior.** The validation routine contains an account-creation-specific lookup-result treatment, but still performs portfolio lookup and common transaction checks. The operation is included among the tranche-enabled controller's recognized non-payment paths. It does not invoke CREATE_TRANCHE merely because the loan is tranche-enabled.

In DO_NEW, the CREATE_ACCOUNT-specific branch reads account detail rows belonging to the operation transaction, passing each account type to [LOAN_API.create_account](../../loan-api/api-reference.md#create-account). Other operations call the same shared service with no explicit account-type selector. Returned created-account information is collected and added to additional transaction metadata when available, followed by shared finalization. A02 1195–1243. The configuration-driven shared service, not the operation's name alone, determines account eligibility, creation order, GL matrix, currency and account references. A zero-row or null result is not proof of a newly opened account.

**Accounting and recovery.** There is no configured voucher query for this operation in A15, so no operation-specific journal mapping can be derived from it. Common booking and history orchestration still exists; do not conclude that all external callers have identical journal or transaction behavior. DELETE_CONTROL=N is metadata, not independent proof of irreversible behavior. No dedicated user-facing field flow has been verified.

**Evidence needed:** authorized CREATE_ACCOUNT/OAPI entry point, current LOAN_ACC_TYPES_PR account-creation rules and the relevant product-specific GL mapping if exact account effects are required.

### Shared lifecycle and source boundary

For all three operations, the normal 2204 JUSTDOIT flow separates validation (including optional journal preparation and form-close return) from transaction application. For insertion/update these non-closure operations run DO_NEW before BOOK_NEW; history is delegated afterward. Configured plan control depends on the caller and operation metadata. Actual workflow states, approval authority, accounting mode and error/rollback boundaries require stages 4–5. See [create_journal_entries](../../loan-api/api-reference.md#create-journal-entries), [create_loan_history](../../loan-api/api-reference.md#create-loan-history) and [do_plan_control](../../loan-api/api-reference.md#do-plan-control). Sources: A02 583–726, 739–1243, 1265–1296, 1338–1457.

**Pending evidence (updated):** the DISBURSE_LOAN upstream accounting route (no template in the checked configuration), product-specific account/GL and tranche parameters, operation role-selection implementation, and upstream entry points for DISBURSE_LOAN and CREATE_ACCOUNT. The repository stores no raw configuration or live customer/account data.


### Stage 3.1 — configuration reconciliation (A23–A25)

The current voucher extract provides four TRANCHE templates, all in the default result group. Their business roles are principal disbursement (loan principal debit, payment account credit), conditional revolving-limit movement, interest-to-income recognition, and conditional positive commission collection. The interest pair has explicit identical foreign/local amount inputs; the commission pair has no explicit local-currency fields. The principal and interest templates have no explicit requirement in this extract; downstream amount handling is a separate shared-service concern. See [create_journal_entries](../../loan-api/api-reference.md#create-journal-entries). No explicit sequence is populated for these four rows, so no deterministic relative order is asserted.

DISBURSE_LOAN has a voucher query but zero matching rows in A23. A26 confirms that the maintainer's direct operation-specific lookup also returned no rows. The configured template is therefore absent in the checked environment, not merely missing from the extract. This does not establish that no accounting occurs through another caller, or that generic journal preparation would silently skip the operation. The upstream accounting route is unverified. CREATE_ACCOUNT has neither a voucher query nor a template row. A24 supplies four account types with CREATE_ACCOUNT among creation operations: LP_MAIN, NPL_LP_MAIN, FROZEN_PEN_INT and FEE. The legal account types use local currency; the frozen penalty and fee types use loan currency. The shared account service still evaluates account-specific conditions and configured matrix dimensions. No actual account numbers, product-specific mapping values or executable conditions are published.

A25 establishes that the operation-type LOV delegates to a user/role/application/product selection function. Its implementation is not supplied. The default operation-document LOV delegates to GET_LOAN_LOV_QUERY; the special 2204 search path can instead use GET_LOAN_LOV_SQL. The existence of either definition is not proof that every operation is visible to a particular user.

## Stage 3.2 — Payment and closure

**Evidence:** A15 operation metadata, A23 voucher extract, A24 account configuration, A25 lookup definitions, current A02 controller and A14 field rules. Shared API pages are linked as already published documentation; no older package source is silently substituted. These five operation profiles describe static business behavior and available configuration, not verified accounting results.

| Operation | Features | Voucher templates | Result type | EOD | Delete control | Plan control |
|---|---:|---:|---|---|---|---|
| PAYMENT | 10 | 15 | MULTI_ROW | N | Y | Y |
| AUTO_PAYMENT | 0 | 0 | Blank | Y | Y | Y |
| WOFF_PAYMENT | 9 | 39 | MULTI_ROW | N | Y | Y |
| LP_PAYMENT | 5 | 4 | MULTI_ROW | N | N | N |
| CLOSE | 2 | 14 | MULTI_ROW | N | Y | N |

The counts reflect supplied rows, not transactions or generated journal counts. In particular WOFF_PAYMENT has 13 groups with three templates per group, while LP_PAYMENT has two groups with one and three templates respectively. A23 has no AUTO_PAYMENT row. The automatic-collection service resolves actual repayment operation types, rather than proving an independent AUTO_PAYMENT voucher path.

<a id="payment"></a>
### PAYMENT — Ordinary loan repayment

**Selection and field behavior.** A15 367–445: the configured lookup targets open contracts with eligible disbursement status outside write-off status. PYMT_INFO, PYMT_ACC, TRN_AMOUNT, OPEN_ALLOCATE, KRD2204_2, KRD2204_2_PYMT and KRD2204_2_COUNTER are enabled. TRANCHE_NO and KRD2204_7 depend on tranche-enabled loan context; KRD2204_1 is for ordinary loans. The field register defines standard/manual allocation and schedule controls.

**Allocation and preview.** A02 2731–2923: standard allocation uses [generate_allocated_payment_list](../../loan-api/api-reference.md#generate-allocated-payment-list). Tranche allocation delegates [do_tranche_operation](../../loan-tranche-api/api-reference.md#do-tranche-operation) in ALLOCATE mode and uses typed account/tranche detail rows; eligible manual detail events recompute requested amount and schedule-update state. The controller can regenerate a standard plan preview through UPDATE_PAYMENT_PLAN. The validation routine checks configured lookup/portfolio and the supported schedule update values. Ordinary-plan application snapshots and replaces persisted plan rows when the configured feature is active; tranche-enabled repayment delegates PAYMENT mode during DO_NEW. See A02 642–726, 925–965, 1141–1195, 1459–2274.

**Voucher behavior.** The MULTI_ROW query aggregates staged repayment amount by account and funding coordinates. The main branch is based on nondeleted detail; a separate conditional limit-restoration branch derives principal-related repayments for eligible revolving contracts. The 15 templates comprise repayment account groups and the limit group. The ordinary debit is the funding account and the credit is the corresponding loan account; the limit-restoration branch uses its configured counter-account coordinates instead of customer funding. Explicit local amount fields are blank in these templates; conversion and journal behavior are delegated. Template presence does not establish that each group is returned by the allocation engine. The returned account set must be reconciled with the account configuration.

<a id="auto-payment"></a>
### AUTO_PAYMENT — Automatic repayment orchestration

A15 line 285 supplies an EOD-marked operation row, without voucher SQL, features or an operation-specific loan lookup. A23 has no template for this code. The existing [LOAN_API.do_Auto_Payment](../../loan-api/api-reference.md#do-auto-payment) documentation describes the automatic collection service: select eligible contracts, prioritize due amounts and overdue duration, refresh available payment-account funds, allocate an eligible amount, stage header/account/tranche details and invoke the KRD2204 validation/application pipeline. Actual generated headers use PAYMENT, WOFF_PAYMENT or LP_PAYMENT according to the service's resolved operation family and loan status. Standard and tranche allocation take separate paths; the standard path can stage plan changes. The existing API reference distinguishes the due/debt passes and per-candidate transaction handling. This is a cross-reference to inherited documentation, not a new source audit or proof of the current scheduler configuration. The live EOD registration and authorized job invocation remain unverified. Do not interpret AUTO_PAYMENT's metadata row as a user-facing Create action or the actual accounting operation code.

<a id="woff-payment"></a>
### WOFF_PAYMENT — Repayment of written-off debt

A15 182–284: the configured lookup targets open written-off contracts in eligible disbursement statuses. Its nine features enable payment information/account, amount, allocation, account detail/payment/counter features, with conditional tranche selector and ordinary plan. It does not explicitly enable KRD2204_7 in the supplied row, although the controller can rebuild tranche detail. A02's ordinary/tranche allocation and application routes apply as relevant; no WOFF_PAYMENT-specific restoration of normal loan status is established by this route.

The voucher query groups positive, payable, nondeleted detail amounts, derives local amount using the contract rate, resolves the normal-account counterpart and reserve dimensions, and obtains the corresponding account when available. The 39 templates represent three roles for each of 13 groups: remove the written-off balance through its counter-account, recognize the corresponding normal-account/reserve movement, and debit the funding account/credit the normal counterpart. Principal-like groups use principal reserve mapping; interest/penalty-like groups use the appropriate configured reserve mapping. The reserve movement uses local-currency inputs on its reserve side. All 39 rows carry sequence values; the per-group sequence is ordered by the shared voucher service, not a proven global ordering among returned groups. Normal-account resolution, reserve configuration, actual currency conversion and ledger effects must be verified together. The metadata's business label does not by itself imply UN_WOFF or a status restoration.

<a id="lp-payment"></a>
### LP_PAYMENT — Legal-process debt repayment

A15 703–832: loan selection requires an eligible open contract with a nonzero outstanding legal-process account of the configured types. The five features enable payment account, amount and account/payment/counter details; PYMT_INFO, OPEN_ALLOCATE, KRD2204_1 and tranche selector are not explicitly enabled in this row. The account register identifies LP_MAIN and NPL_LP_MAIN as local-currency accounts. The configured query distinguishes ordinary legal repayment from written-off legal repayment and derives a currency-adjusted payment-side value. The controller still applies applicable allocation/validation rules; verify actual field visibility and account selection with authorized fixtures.

A23 contains one ordinary legal template and three written-off legal templates. The ordinary pair debits funding and credits the legal loan account. The NPL route contains funding repayment, reserve movement and counter-account/write-off movement. The payment-side amount uses the currency-adjusted query output in the funding pair; the meaning of the column named P_PYMT_AMOUNT_LC is context-dependent, not necessarily a uniformly local amount in every currency combination. The two branches must be reconciled with account currencies and matrix values before approving posting. DELETE_CONTROL and PLAN_CONTROL are N in A15; these do not establish authorization or final irreversibility.

<a id="close"></a>
### CLOSE — Loan closure

A15 612–659: configured selection targets open contracts in eligible disbursement states. PYMT_INFO and KRD2204_2 are the only explicit features. The controller initializes total loan amount, obtains applicable allocation details and derives closure amount from their balances rather than ordinary payment amounts. The schedule-update flag is reset to N and schedule type to zero for closure. Tranche-enabled loans use the applicable shared allocation/payment branch.

The voucher query groups nondeleted account balances (not requested repayment amounts) and separately derives the limit balance. A23 contains 14 templates: ordinary account repayment and the opposite-direction limit reduction pair. This extract does not include dedicated NPL closure groups; the actual combination of account rows and configured voucher groups must be reconciled before claiming coverage for written-off loan closure.

**Execution ordering:** for CLOSE the controller books before DO_NEW, unlike the ordinary non-closure insertion/update path (A02 1338–1425). The subsequent closure branch stages status D and closing date/time, delegates account closure and collateral processing, and conditionally aligns remaining commission plan amounts. A negative remaining commission produces an error; a nonnegative amount is passed to the shared commission alignment routine. The tranche-enabled common branch also applies the corresponding tranche operation. Reversal/deletion sequencing and eligibility are reserved for the transaction review. See [change_account_status](../../loan-api/api-reference.md#change-account-status), [do_com_schedule_allignment](../../loan-api/api-reference.md#do-com-schedule-allignment) and [create_loan_history](../../loan-api/api-reference.md#create-loan-history).

### Payment and closure workflow

```mermaid
flowchart TD
  A["Manual repayment or automatic collection"] --> B["Resolved operation and loan context"]
  B --> C{"Tranche-enabled?"}
  C -->|No| D["Ordinary allocation / applicable plan preview"]
  C -->|Yes| E["Tranche allocation"]
  D --> F["Persist header and account details"]
  E --> F
  F --> G["Validate and prepare applicable journals"]
  G --> H{"Closure?"}
  H -->|Yes| I["Book then apply closure"]
  H -->|No| J["Apply operation then book"]
  I --> K["History and finalization"]
  J --> K
```

This summarizes controller routes, not all workflow states or a successful runtime trace. The limit-management group is documented below. Account allocation priority, product mapping, missing voucher rows and scheduler/caller contracts remain evidence-dependent.


## Stage 3.3 — Limit management

**Evidence:** A15 lines 2–30 and 310–344; A23 voucher rows 2–3; A24 LIM account configuration; A02 lines 1130–1140, 1195–1207, 1360–1389 and the field/allocation trace from Stage 2. The shared limit-evaluation API is linked to the existing repository documentation, not re-audited from older source. All descriptions are static; actual accounting and caller-specific behavior require authorized execution.

| Operation | Features | Loan lookup | Voucher result | Templates | EOD | Delete control | Plan control |
|---|---:|---|---|---:|---|---|---|
| INCREASE_LIMIT | 3 | Present | SINGLE_ROW | 1 | N | Y | N |
| DECREASE_LIMIT | 3 | Present | SINGLE_ROW | 1 | N | Y | N |
| CLOSE_LIMIT | 0 | Absent | None | 0 | N | Y | Y |

### Shared selection and UI rules

INCREASE_LIMIT and DECREASE_LIMIT have equivalent selection predicates in the supplied extract: open loan, eligible disbursement status, an existing nonclosed LIM account and an eligible credit-line, card-line or overdraft loan type. The actual operation-type LOV still applies configured role/application/product selection.

Both rows define TRN_AMOUNT, NOT_ALLOCATED_TRN_AMOUNT and KRD2204_2 as Y. No PYMT_INFO, PYMT_ACC, OPEN_ALLOCATE, KRD2204_1 or NEW_INFO feature is explicitly defined. The amount field and account region therefore participate in the configured interaction, subject to their own field and framework conditions; this is not an assertion that every payment control is visible. On the ordinary allocation path the controller passes zero to the account-detail allocation helper because NOT_ALLOCATED_TRN_AMOUNT is active, preserving the requested operation amount rather than replacing it with the returned repayment total. A24 classifies LIM as an off-balance, non-payable, non-plan account in loan currency, with both increase and decrease among allocation operation codes. This is limit maintenance, not ordinary loan repayment.

<a id="increase-limit"></a>
### INCREASE_LIMIT — Increase the recorded limit

The header amount is the requested increase. In DO_NEW the controller stages the cumulative limit-increased field as the previous value (NULL normalized to zero) plus the header amount (A02 1130–1134). The operation is recognized as a non-payment route for tranche-enabled loans; it does not invoke the tranche repayment branch. Common account-creation/finalization and booking/history orchestration still apply. The supplied metadata does not enable ordinary-plan replacement. Neither the metadata nor the reviewed validation routine establishes a dedicated positive-amount or upper-limit validation for this operation; confirm the applicable UI, shared services and transaction controls before use.

The single voucher template describes a debit of the passive counter-account and a credit of the customer's limit account, conditional on the supported loan type. The configured query projects a literal zero amount rather than the header amount. Consequently this template alone does not prove a nonzero journal for the requested increase. No explicit INCREASE_LIMIT-specific call to EVALUATE_LIMIT_AMOUNT is found in the reviewed 2204 controller; the timing of subsequent limit-balance reconciliation remains an upstream or downstream integration question.

<a id="decrease-limit"></a>
### DECREASE_LIMIT — Decrease the recorded limit

The selection and field rules mirror increase. The header amount is used to accumulate the limit-decreased field in DO_NEW (A02 1135–1140). The voucher direction is the reverse of increase: debit customer's limit account, credit passive counter-account, conditional on supported loan type. The supplied query also projects literal zero. A nonzero posting cannot be inferred from the template alone.

The insertion/update path in JUSTDOIT explicitly invokes [evaluate_limit_amount](../../loan-api/api-reference.md#evaluate-limit-amount) **before** DO_NEW for DECREASE_LIMIT (A02 1364–1385). It supplies the current document and originating transaction FID and preserves/restores broker process context on success or exception. The existing shared API reference describes calculation of available limit from recorded offer, cumulative changes and utilized principal, with a zero-limit condition for ineligible or matured contracts; it posts the difference when applicable. Its documented contract selection covers credit/card lines, not the entire overdraft-inclusive UI lookup. Because the call precedes staging and applying the new decrease, the observed order does not prove that this call already incorporates the new requested decrease. Reconcile pre/post balances and any subsequent evaluation or caller actions. No fresh shared package body has been reviewed in this stage.

<a id="close-limit"></a>
### CLOSE_LIMIT — Reset limit (configuration-only profile)

A15 contains a named operation row with no voucher query, feature JSON, operation-specific document lookup or template in A23. No dedicated CLOSE_LIMIT branch is found in the reviewed A02 controller. It is not included in the recognized non-payment routes for tranche-enabled loans. The generic lookup fallback does not establish a valid manual transaction, and the metadata flag for plan control does not prove actual plan execution. No user-facing instructions or independent accounting effect can be verified. Do not conflate CLOSE_LIMIT with the separate limit-balance movement inside the CLOSE loan-closure voucher, or with the zero-limit rules in the shared evaluation service. Its actual caller, usage and active status remain open.

### Limit flow — confirmed controller relationships

```mermaid
flowchart TD
  A["Increase / decrease request"] --> B["Eligible loan and requested amount"]
  B --> C["Applicable account detail preview"]
  C --> D["Validation and configured voucher preparation"]
  D --> E{"Decrease?"}
  E -->|Yes| F["Shared limit evaluation"]
  E -->|No| G["DO_NEW"]
  F --> G
  G --> H["Stage cumulative change and finalize"]
  H --> I["Conditional booking and history"]
```

This describes the controller's normal insertion/update path; it does not prove a nonzero voucher or transaction success. CLOSE_LIMIT is excluded from this diagram because its dedicated path is not established. The next operation group is schedule and restructuring.
