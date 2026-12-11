# Screen 2204 — Business Workflows

[← Screen 2204 overview](README.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Static documentation complete for the supplied-source scope — review candidate.** Business, accounting, technical and runtime approval remain pending.

## Configuration-driven operations

The supplied LOAN_OPERATION_DESC extract for TRN_CALLER 2204 contains 27 unique operation codes. The functional grouping below is a documentation classification, not a stored grouping or a verified execution order. The existence of a metadata row is not evidence of UI availability. A28 reconciles the catalog to the reported application operation-list configuration: 19 valid, 2 invalid, 6 absent. See [application operation-list reconciliation](technical-reference.md#application-operation-list-reconciliation-a28).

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

INCREASE_LIMIT and DECREASE_LIMIT have equivalent selection predicates in the supplied extract: open loan, eligible disbursement status, an existing nonclosed LIM account and an eligible credit-line, card-line or overdraft loan type. The actual operation-type LOV is driven by APP_TRN_LIST and its configured filters (A27).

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

This describes the controller's normal insertion/update path; it does not prove a nonzero voucher or transaction success. CLOSE_LIMIT is excluded from this diagram because its dedicated path is not established. The schedule and restructuring group is documented below.


## Stage 3.4 — Schedule and restructuring

**Evidence:** A15 345–347, 445–463, 512–529, 662–685; A02 739–965, 1142–1209, 1459–2274 (selected relevant plan branches), 2409–2579, 2593–2655, 2924–2958; A14 field configuration; A23 voucher register. A27 establishes operation-list lookup logic; A28 provides the reported application-list snapshot. Shared API links refer to previously published documentation and are not a new audit of older package source. These profiles are static: three have explicit features and ordinary-plan paths; three are partial/configuration-only.

| Operation | Features | Operation-specific lookup | Voucher query / templates | EOD | Delete control | Plan control |
|---|---:|---|---|---|---|---|
| UPD_SCHEDULE | 3 | Present | None / 0 | N | Y | Y |
| CHANGE_END_DATE | 3 | Present | None / 0 | N | Y | Y |
| REST | 10 | Present | None / 0 | N | Y | Y |
| PROLONGATION | 0 | Absent | None / 0 | N | Y | Y |
| CAPITALIZATION | 0 | Absent | None / 0 | N | Y | Y |
| REST_WITH_FROZEN | 0 | Absent | None / 0 | N | Y | Y |

All six lack a configured voucher query in A15 and corresponding templates in A23. This is not proof of no financial effects through another controller or service. PLAN_CONTROL=Y is a configured flag, not evidence of successful validation. A28 marks five operations in this group valid, with REST_WITH_FROZEN absent. Actual LOV output and execution remain unverified.

### Shared feature-driven plan mechanism

NEW_INFO triggers a proposed loan context in SET_MULTI_ITEM and causes DO_NEW to fetch one persisted proposed-information row by transaction FID (SS_KRD2204_4_LOG). Missing or multiple rows are not explicitly handled in that SELECT. The proposed context is distinct from the current-loan display, enabled by LOAN_INFO.

For proposed amount initialization, A02 sums absolute per-account net balances for plan-enabled account types. With CAN_UPD_SCHE active and an operation other than UPD_SCHEDULE, principal includes MAIN, MAIN_TRS and OVD_MAIN groups; interest includes INT, INT_TRS, OVD_INT and PEN groups. Otherwise only MAIN and INT groups participate. The actual account set remains constrained by HAS_PAYMENT_PLAN_YN. A24 has no plan-enabled penalty account. No capitalization or cash transfer follows merely from these preview calculations.

Schedule, currency, product, current rates, grace periods and flags initialize proposed controls. With CAN_UPD_END_DATE, proposed begin date is the logical business date and proposed term is the existing term; the term event computes proposed end date using ADD_MONTHS. Without that feature, existing begin/end dates and payment day are copied. First payment dates are derived from the existing plan if maturity has not passed; otherwise the existing maturity is used. Date event minimum-day correction is trigger-dependent; schedule selection populates period and grace fields. Current floating-rate and stop rows can be copied into proposed detail collections.

### Plan preview and persistence boundaries

UPDATE_PAYMENT_PLAN is entered on specified non-null amount, schedule-update, recreate-schedule or manual-detail events, not on every individual proposed-field change. CREATE_SCHE can initiate the recreate-schedule field change through the native action. The KRD2204_1 feature gates the ordinary-plan preparation. The generation condition for UPD_SCHEDULE, CHANGE_END_DATE and REST tests the **existing** loan maturity against the logical date, not the proposed maturity. UPD_SCHEDULE and CHANGE_END_DATE copy existing plan rows into the temporary workspace and align relevant account detail; REST does not appear in that initial copy list. Do not assume identical retention of historical rows across these paths.

For the APEX caller, the generation branch uses proposed form values for plan type, payment dates/day, maturity, amount, rate, interest convention, annuity, remaining interest, grace/periods, product and calculation flags. Proposed floating-rate rows are clipped to the logical-date lower bound and proposed ALL/INT stop rows provide stop intervals. The non-APEX branch instead initializes from current contract/plan data with optional persisted rate/stop rows; it must not be described as reading APEX proposed values. The controller calls [create_schedule](../../loan-api/api-reference.md#create-schedule), then replaces the relevant temporary future rows and maps generated principal/interest rows to status-specific account types. The APEX route stages the result in KRD2204_1; other supported callers use their separate persistence/direct paths. The full transaction and temporary-table scope remains to be reviewed.

DO_NEW, when the ordinary-plan feature is active, snapshots the existing LOAN_PAYMENT_PLAN, deletes rows for the document and inserts persisted nondeleted SS_KRD2204_1_LOG rows for the transaction. It stages the maximum resulting plan date as plan-end metadata. This is actual plan mutation in the application phase, not the earlier preview. Shared additional-data finalization applies staged column changes. The controller does not show a dedicated REST cash journal in this branch. Exact approved accounting and rollback boundaries remain pending.

<a id="upd-schedule"></a>
### UPD_SCHEDULE — Change repayment schedule

The configured loan lookup requires an open loan, disbursement status B/C, no tranche-level information and a loan type other than LZ. Three features: NEW_INFO=Y, CAN_UPD_SCHE=Y, KRD2204_1 conditional on no tranche information. No explicit maturity, rate, penalty or stop-update feature is supplied.

The proposed principal/interest initialization is deliberately restricted to the regular MAIN/INT groups, even though CAN_UPD_SCHE is enabled. The proposed maturity is initialized from the existing loan. Schedule type, payment dates/day, principal/interest periods and grace fields follow the dynamic field register. DO_NEW stages schedule identifiers, payment day and dates, periods, grace periods and same-annuity flag from persisted proposed information. Ordinary-plan replacement follows the shared plan path above. A plan-end value is derived from the actual inserted rows, so the final plan end should be checked independently of unchanged contract maturity. There is no dedicated voucher mapping in the supplied configuration. Validate retained paid rows, plan totals, payment dates and period/grace consistency.

<a id="change-end-date"></a>
### CHANGE_END_DATE — Change contractual maturity

The configured selection requires an open B/C contract without tranche information. Unlike UPD_SCHEDULE, its query does not explicitly exclude LZ. Three features: NEW_INFO=Y, CAN_UPD_END_DATE=Y and conditional KRD2204_1. CAN_UPD_SCHE is not configured; the regular principal/interest amount initialization applies. Proposed begin date and term initialize the maturity calculation; direct field editing remains controlled by metadata. DO_NEW stages the new maturity for the loan, facility and plan records. Ordinary-plan replacement separately stages the maximum generated plan date for the plan record; confirm the resulting relationship between contractual maturity and plan maturity. The existing-maturity generation condition also requires testing for already-matured loans. No independent cash movement or extension approval is established by this code.

<a id="rest"></a>
### REST — Restructuring

The configured lookup targets open B/C loans without tranche information. The ten features are LOAN_INFO, NEW_INFO, KRD2204_1 (conditional), KRD2204_2, CAN_UPD_SCHE, CAN_UPD_INT, CAN_UPD_PEN, CAN_UPD_END_DATE, CAN_UPD_STOP_INT and CAN_UPD_STOP_PEN. All except KRD2204_1 are literal Y. This permits broader proposed settings than the other two configured operations, subject to the field-level evaluator and operation visibility.

SET_MULTI_ITEM initializes current and proposed information, uses the broader principal/interest groups described above, and also initializes the transaction amount from the shared TOTAL loan amount. That header amount is not necessarily identical to the plan-enabled amounts. The ordinary-plan generation branch uses the proposed parameters and does not start by copying the current plan in the initial copy block; the effect on prior paid/history rows must be explicitly tested. DO_NEW stages schedule and maturity changes, interest/penalty ratio, grace-calculation and floating-rate flags; it snapshots and replaces floating-rate intervals from nondeleted NEW_INFO rows in SS_KRD2204_5_LOG. The all-interest-stop feature takes precedence over the penalty-only ELSEIF branch, snapshots and replaces document stop intervals from nondeleted NEW_INFO rows in SS_KRD2204_6_LOG. Ordinary-plan snapshot/replacement and shared metadata finalization follow. No dedicated new-contract, refinancing or principal-transfer logic is established by this controller branch. The generic REST_LOAN account-creation configuration is a different operation identifier; do not assume that it is invoked merely because REST is selected. The source establishes parameter/plan mutation, not the entire restructuring accounting process.

<a id="prolongation"></a>
### PROLONGATION — Partial controller profile

A15 contains the operation label but no feature JSON, document lookup or voucher query. SET_MULTI_ITEM includes PROLONGATION in the group that initializes header amount using GET_LOAN_AMOUNT TOTAL (A02 2572–2579). No separate maturity-update feature is supplied and it is absent from the explicit ordinary-plan generation operation list. No dedicated application branch establishes a maturity extension. Do not equate this row with CHANGE_END_DATE. A28 marks this operation valid in the application list, but actual upstream usage and executable behavior remain unverified.

<a id="capitalization"></a>
### CAPITALIZATION — Partial controller profile

A15 contains a named operation row with no feature JSON, document lookup or voucher query. A02 includes a conditional proposed-information calculation that adds interest to principal and sets proposed interest to zero (2468–2474). That code is nested inside NEW_INFO, which the supplied row does not enable. The separate TOTAL amount initialization includes CAPITALIZATION. The source does not establish that this proposed calculation is reachable in the checked configuration, nor that it posts a principal/interest transfer. No explicit capitalization plan-generation or application branch was identified. A28 marks this operation valid in the application list; confirm intended caller and executable behavior before documenting steps.

<a id="rest-with-frozen"></a>
### REST_WITH_FROZEN — Configuration-only profile

A15 supplies the label without features, operation-specific document lookup or voucher query. No dedicated controller branch was identified in the current A02. It is not among the explicitly recognized tranche-enabled operations. A24 contains frozen-interest/frozen-penalty account types, but that does not establish use of these accounts by REST_WITH_FROZEN. No manual guide, accounting effect or new-plan behavior is verified. A28 confirms absence from the reported application list; an upstream restructuring implementation is needed to establish actual usage.

### Proposed-information lifecycle

```mermaid
flowchart TD
  A["Configured schedule / maturity / restructuring operation"] --> B["Select eligible loan"]
  B --> C["Initialize proposed information"]
  C --> D["Feature-gated field changes"]
  D --> E["Applicable recreate-schedule event"]
  E --> F["Temporary plan generation"]
  F --> G["Collection preview"]
  G --> H["Persist header and proposed details"]
  H --> I["Validate and apply operation"]
  I --> J["Feature-gated column and interval changes"]
  J --> K["Snapshot and replace ordinary plan"]
  K --> L["Finalize metadata and history"]
```

This describes the three configured ordinary-plan profiles, with each step subject to its feature and caller conditions. It is not a successful runtime trace. PROLONGATION, CAPITALIZATION and REST_WITH_FROZEN remain partial/configuration-only. The next group is interest and penalty operations.


## Stage 3.5 — Interest and penalty

**Evidence:** A15 287–309, 463–511, 528–552, 685–703; A02 695–711, 763–965, 1142–1209, 1459–1510, 1628–1678, 1750–1829, 2538–2555, 2702–2722, 2776–2815, 2924–2935; A14 and A23. Static review only.

| Operation | Features | Document lookup | Voucher query / templates | EOD | Delete control | Plan control |
|---|---:|---|---|---|---|---|
| STOP_INT | 5 | Present | None / 0 | N | Y | Y |
| STOP_PEN_INT | 2 | Present | None / 0 | N | Y | Y |
| CHANGE_INT | 5 | Present | None / 0 | N | Y | Y |
| CHANGE_PEN_INT | 2 | Present | None / 0 | N | Y | Y |
| INT_REDEMP | 6 | Present | None / 0 | N | Y | Y |
| PEN_REDEMP | 5 | Present | None / 0 | N | Y | Y |

All six select open B/C contracts. The stop and rate-change lookups exclude LZ; STOP_INT also requires no tranche information. The redemption lookups require an open account with nonzero net balance in their respective account groups. No corresponding voucher query or template is supplied; no authorization or accounting outcome is inferred. A28 marks the four stop/rate operations valid and both redemption operations invalid in the application list.

### Shared rate, stop and plan mechanisms

NEW_INFO requires a persisted proposed-information row during DO_NEW. The combined CAN_UPD_INT,CAN_UPD_PEN check stages both ratios, grace calculation and floating-rate flags, and snapshots/replaces LOAN_FLOW_RATIO_INFO from nondeleted proposed rows. Both rates participate even when only penalty editing is enabled; preservation of unrelated values requires testing. The all-interest-stop feature snapshots and replaces document stop intervals; the penalty-only ELSEIF snapshots the same table but replaces only PEN rows. Both use nondeleted proposed detail. Penalty-only report initialization defaults a missing group to PEN and refreshes incompatible groups. Rate change does not itself remove stop intervals.

The ordinary-plan feature gates temporary processing and application-phase snapshot/replacement. STOP_INT and CHANGE_INT explicitly copy existing rows and enter generation if existing maturity has not passed. The APEX branch uses proposed values and ALL/INT stop intervals; non-APEX uses separate current/persisted parameters. INT_REDEMP enables the ordinary-plan feature conditionally but is absent from the explicit copy and generation lists; verify staged rows before application.

<a id="stop-int"></a>
### STOP_INT — Stop interest calculation

Features: NEW_INFO, conditional KRD2204_1, KRD2204_2, CAN_UPD_STOP_INT and CAN_UPD_STOP_PEN. The all-interest-stop branch takes precedence and replaces document stop rows. The APEX plan branch adds the virtual-interest balance to proposed remaining interest when the proposed calculation-in-stop flag is N. This is a calculation input, not a journal. The operation is not proof that accrued debt is forgiven.

<a id="stop-pen-int"></a>
### STOP_PEN_INT — Stop penalty-interest calculation

NEW_INFO and CAN_UPD_STOP_PEN enable the penalty-only replacement branch, preserving non-PEN stop groups. No ordinary-plan feature is configured. The lookup does not explicitly exclude tranche loans; the tranche application branch permits this code without invoking the tranche payment routine. Verify interval boundaries and local penalty configuration.

<a id="change-int"></a>
### CHANGE_INT — Restore/change interest rates

NEW_INFO, conditional KRD2204_1, CAN_UPD_INT, CAN_UPD_PEN and conditional KRD2204_7 enable proposed rate details, an ordinary-plan route and a tranche route. The common rate block stages both rates and replaces floating-rate rows. For tranche loans the controller assembles persisted account and tranche detail and calls the tranche operation service with schedule parameters. Its downstream effects are unverified. Write-off validation excludes CHANGE_INT. There is no configured stop-update feature; restoration does not prove deletion of a stop or backdated accrual.

<a id="change-pen-int"></a>
### CHANGE_PEN_INT — Restore/change penalty rate

NEW_INFO and CAN_UPD_PEN are enabled, not CAN_UPD_INT or ordinary-plan/stop-update features. The common rate block stages both rate fields and replaces floating-rate rows; preserve unrelated interest values. The tranche branch permits this code without a tranche payment call. Write-off validation excludes it. No stop removal, re-accrual or cash transfer is established.

<a id="int-redemp"></a>
### INT_REDEMP — Interest forgiveness (partial accounting profile)

The lookup requires nonzero balance in an open INT, INT_TRS, OVD_INT or INT_VIRT group account. Features: PYMT_INFO, TRN_AMOUNT, conditional KRD2204_1, KRD2204_2, KRD2204_2_PYMT and OPEN_ALLOCATE. PYMT_ACC is not enabled. Generic amount-change allocation and manual allocation recomputation are available subject to event conditions; neither establishes forgiveness posting. Write-off validation permits it, but the tranche application branch does not list it as supported. The ordinary-plan feature has an unresolved preservation boundary because this code is not in the explicit copy/generation lists. No dedicated waiver accounting path is established.

<a id="pen-redemp"></a>
### PEN_REDEMP — Penalty forgiveness (partial accounting profile)

The lookup requires nonzero balance in an open PEN-group account, not a particular account-type identifier. Features: PYMT_INFO, TRN_AMOUNT, KRD2204_2, KRD2204_2_PYMT and OPEN_ALLOCATE. No ordinary-plan or payment-account feature is configured. Generic allocation does not establish debt reduction. Write-off validation permits it, but the tranche application branch does not list it as supported. A24/A26's absent penalty-interest types do not prove all PEN-group balances are absent. Actual debt reduction and counteraccount mapping are unverified.

The four parameter/stop profiles establish conditional controller behavior; two forgiveness profiles establish selection and allocation configuration only. Both forgiveness codes are invalid in A28 and excluded by the standard validity filter. Posting, reversal, actual LOV output and runtime behavior remain pending. The next group is write-off and legal operations.


## Stage 3.6 — Write-off and legal

**Evidence:** A02 696–726, 739–965, 1036–1128, 1142–1263, 1265–1322, 1350–1416, 1480–1627, 1629–1660, 1750–1768, 2185–2274, 2551–2579, 2731–2832; A15 32–107, 108–181, 286, 853–887; A23 voucher extract. A02/A15/A23 were reopened from the December 11 source files for this review. A24/A26/A28 are previously reconciled evidence, not newly executed database queries.

| Operation | A28 list | Features | Document lookup | Voucher query / templates / groups | EOD | Delete / plan control |
|---|---|---:|---|---|---|---|
| WOFF | Valid | 4 | Present | MULTI_ROW / 26 / 13 | N | Y / Y |
| UN_WOFF | Valid | 2 | Present | MULTI_ROW / 24 / 12 | N | Y / Y |
| LEGAL_PROC | Valid | 5 | Present | SINGLE_ROW / 1 / 1 | N | Y / Y |
| DEL_FROM_NPL | Absent | 0 | Absent | None / 0 / 0 | N | Y / Y |

These are configuration and source facts, not runtime certification.

### Shared write-off plan transformation

With the ordinary-plan feature enabled, UPDATE_PAYMENT_PLAN initializes MAIN and INT plan-enabled amounts from balances without deducting the staged payment amounts for WOFF and UN_WOFF. It resolves the target status (WOFF or NORM), maps existing account types through the shared status-mapping service, and splits previously paid/closed portions into closed rows retaining their original type while mapping unpaid portions of open rows to the target type. It also adds missing zero-amount target-type rows at applicable dates from the first open plan date onward, subject to its existence predicate. The in-memory loan status is set to the target status. WOFF, but not UN_WOFF, also participates in explicit schedule generation if the existing maturity has not passed. In APEX the generated plan uses proposed parameters; other callers have separate parameter and persistence routes. The preview and status mapping do not by themselves change the permanent contract. DO_NEW's gated ordinary-plan branch snapshots and replaces permanent plan rows from persisted nondeleted details. Validate totals, paid history, mapped types, duplicate dates, residual amounts and rollback.

<a id="woff"></a>
### WOFF — Write-off

The configured document lookup targets open B/C loans whose status is not WOFF. Validation separately checks the configured risk-group control (default five, with an all-groups override); this is implementation behavior, not a regulatory conclusion. Four features: NEW_INFO, CAN_UPD_STOP_INT, conditional KRD2204_1 for ordinary loans and KRD2204_2. The document-selection event copies proposed stop information, stages an additional all-group stop interval from logical date to maturity with calculation disabled, and initializes the header amount from the shared TOTAL loan amount. Existing maturity and interval validity require testing. The ordinary-plan transformation described above and the separate tranche allocation/application route must be distinguished.

DO_NEW stages loan status and payment order type WOFF, plus the reserve description marker. It snapshots LOAN_CATEGORY, ends applicable open category rows and inserts a new category row; repeat processing and existing matching-category rows require reconciliation. Proposed stop intervals are applied through the shared all-interest-stop branch. Account creation is invoked through the common service, and finalization applies staged metadata. Tranche-enabled contracts delegate to the tranche operation service using persisted account/tranche details; its internals are not re-audited here.

A15 uses nonzero staged payment amounts on payable, nondeleted account detail and resolves the corresponding written-off account type, reserve mappings and counter-account. The query outer-joins the target account; missing or duplicate targets require validation. A23 contains two template roles per each of 13 groups: reserve debit / normal loan credit, and written-off account debit / counter-account credit. Most reserve amounts use local-currency projections; the legal principal group uses its distinct local-currency treatment. There are no explicit sequence values in these 26 templates. The source establishes configured journal roles, not actual posting order or correct ledger balances. Previously reported local absence of PEN_INT must be reconciled with its retained template group.

<a id="un-woff"></a>
### UN_WOFF — Restore written-off credit

The configured selection targets open B/C loans already marked WOFF. Two features: conditional KRD2204_1 for ordinary loans and KRD2204_2. The ordinary-plan transformation retains paid history and maps open portions back to normal account types; it is not the explicit WOFF regeneration route. DO_NEW stages loan status NORM and payment order DEFAULT. No explicit symmetric clearing of the WOFF reserve description, category, or stop intervals is established in this dedicated branch. Do not describe restoration as automatic resumption of interest or complete reversal of every WOFF effect. The tranche branch delegates to the tranche operation service; actual creation of applicable normal accounts and finalization use shared services.

A15 uses nonzero account-detail balance, rather than WOFF's payment amount, for payable nondeleted detail. It resolves the normal account type and reserve/counter dimensions and outer-joins the target account. A23 contains 24 rows across 12 groups: normal loan debit / reserve credit and counter-account debit / written-off account credit. The latter templates leave explicit local-amount fields empty; downstream currency handling must be verified. No explicit template sequence is supplied. The WOFF legal-principal group has no matching UN_WOFF legal-principal template group in this extract; the previously reported NPL_PEN_INT configuration gap also remains relevant. These asymmetries are review findings, not proof of production defects or complete accounting reversal.

<a id="legal-proc"></a>
### LEGAL_PROC — Recognize legal-process debt

The selection requires an open B/C contract without an explicit loan-status exclusion. Five features: TRN_AMOUNT, NOT_ALLOCATED_TRN_AMOUNT, KRD2204_2, KRD2204_2_PYMT and KRD2204_2_COUNTER. The generic allocation path uses zero when the nonallocated-amount feature is active; preserve the entered header amount as a separate value. The single-row voucher query uses the header amount, facility legal-principal account and configured counter-account lookup. The sole template debits legal principal and credits the counter-account. Currency conversion and the fixed counter-account resolution must be validated with approved accounting fixtures; no raw account identifier is published. Missing or ambiguous lookup results are a review target.

No dedicated loan-status change or ordinary-plan replacement feature is established. The tranche application branch explicitly allows LEGAL_PROC without calling the tranche payment routine. The common account-creation and finalization paths still apply. Distinguish legal debt recognition from LP_PAYMENT repayment and WOFF/UN_WOFF status changes.

<a id="del-from-npl"></a>
### DEL_FROM_NPL — Closure-related controller profile (external entry unverified)

A15 contains a named row but no feature JSON, dedicated loan lookup or voucher query; A23 has no template, and A28 has no application-list row. A02's written-off validation permits the code but does not establish a dedicated eligible-status check for it. In DO_NEW it shares the CLOSE branch: stages disbursement status D, closes loan accounts, calls the collateral helper, and stages closure date/time. The collateral helper itself performs guarantee release/reversal only for CLOSE (A02 195–270); therefore DEL_FROM_NPL does not establish a collateral mutation. CLOSE-only commission alignment does not apply to this code. In DO_ERASE the shared closure branch reopens accounts and invokes the same collateral helper before common reverse_update. JUSTDOIT orders booking before DO_NEW for the closure-related codes. The plan copy list includes DEL_FROM_NPL inside the ordinary-plan feature gate, but A15 does not enable that feature for this operation. The tranche application branch does not list DEL_FROM_NPL as supported. No manual creation, successful closure, write-off balance extinction or upstream invocation is proven; identify the external caller and its validations before an executable guide.

### Accounting and reversal boundary

The common controller prepares journals, applies nonclosure operations before BOOK_NEW, applies closure-related operations after BOOK_NEW, and invokes history creation. Posting is conditional on existing journal lines and the applicable accounting context. Deletion invokes reverse_update and the configured journal erasure path subject to transaction state; BOOK_ERASE's REVERSE branch has no explicit action. This is not a verified financial rollback contract. Stage 4 will reconcile the complete transaction and collection lifecycle; Stage 5 will address posting and reversal in depth.

The 27-code catalog now has a source-derived profile for every code, including incomplete and configuration-only paths. This concludes the static Stage 3 profile inventory, not runtime validation.


## Stage 4.1 — Common controller lifecycle

The main controller exposes separate validation and application paths. STARTTX registers the transaction header view; JUSTDOIT initializes persisted header and account details and runs row validation. An explicit VALIDATE request can prepare journal entries under the applicable accounting context and invoke the form-close document stage, then returns without running normal application, posting, history or ENDPROCESS. It is therefore not a read-only validation routine. All other requests follow the normal execution branch; the outer caller's request contract remains to be verified.

For insert/update, ordinary operations apply business changes before booking, whereas CLOSE and DEL_FROM_NPL book first. For deletion, those closure-related operations erase in the first pass; other operations erase in the second pass. History is generated after the two passes. Insert/update from APEX or SS additionally invokes overdue correction before document processing and final transaction state. Actual approval, authorization, commits and recovery remain outside this routine's demonstrated contract. See [main controller](technical-reference.md#stage-41-main-controller).


## Stage 4.2 — Master/detail responsibilities

The main controller consumes operation detail for schedule, account allocation, proposed loan terms, floating rates, stop intervals and tranche processing. The seven detail controller bodies provide similar transaction-broker lifecycle hooks; they are not seven independent implementations of these financial operations. Group 3 is the current-loan information snapshot and group 4 the proposed information record, as established by page 3 collection fetch/upsert and main-controller consumption. A01 establishes page-level collection persistence calls, not their internal implementation. The detail bodies do not directly update permanent loan tables or execute accounting journals. Actual collection and log writes, business validation and financial effects must be traced to the persistence/main-controller/shared-service layers. See [detail controller reference](technical-reference.md#stage-42-detail-controllers).


## Stage 4.3 — Header collection and save boundary

Page 3 initializes one header and seven detail collections for the transaction. The header collection stores current values, independent change markers and optionally an original checksum. New and edited values are staged before WriteDB applies the header and then the detail collections. Deleting a new collection row removes the member; deleting a previously loaded row marks it for a persistence-layer deletion. This is different from the transaction STATE field. APPLY_CHANGES dispatches header insert/update/delete, drops the collection and explicitly commits before optional refresh. A separate autonomous call commits the sequence identifier in session state. These are actual transaction boundaries in the header collection body, not proof that the entire eight-collection save is atomic or that an operation is approved or posted. The page subsequently calls the transaction broker. See [header collection reference](technical-reference.md#stage-43-header-collection-management). The seven detail collection implementations were not supplied; their internal commits and marker rules must not be inferred from the header implementation.


## Stage 4.4 — Header persistence boundary

The header collection passes the operation record to the persistence package. Insert, update, delete and read target the header log view, not the permanent loan or accounting tables. An optional original checksum is compared before an update. A mismatch raises an application error; an approved retry/reload workflow must be confirmed rather than assuming an automatic merge. The persistence package itself has no explicit transaction completion statement. The collection layer's explicit commits and the broker's transaction processing remain distinct boundaries. Saving a header does not prove that the operation was approved, applied or booked. See [header persistence reference](technical-reference.md#stage-44-header-persistence).


## Stage 4.5 — Operation lifecycle and approval boundary

### New operation and amendment

```mermaid
flowchart TD
  A["Page 2: operation list"] --> B{"New or existing?"}
  B -->|New| C["Page 3: CREATE_MAIN"]
  B -->|Existing| D["Page 3: INIT"]
  C --> E["Transaction context and collections"]
  D --> E
  E --> F["Applicable lock and record checks"]
  F --> G["Enter or review operation data"]
  G --> H["Dynamic fields, allocation and plan preview"]
  H --> I["Client checks and confirmation"]
  I --> J["CREATE or SAVE request"]
  J --> K["Stage header and current/proposed data"]
  K --> L["WriteDB: header then detail apply"]
  L --> M["Transaction broker handoff"]
  M -.-> N["Broker workflow / approval: not verified"]
  N -.-> O["Controller validation and application entry points"]
  M --> P["Normal APEX return to operation list"]
```

Solid edges describe the supplied page flow, subject to request conditions and successful completion. Dotted edges identify an external workflow boundary, not a confirmed invocation sequence. User confirmation in the form is not financial approval. Page 2 displays operations for the logical business date; it is not a complete historical register in the supplied query.

### Controller application and deletion

The controller's VALIDATE request prepares eligible journal data and documents, then returns before the main application passes. The non-VALIDATE path applies operation changes, books when applicable, creates history and closes or deletes the transaction in the broker. For closure operations booking precedes account closure; deletion applies erasure/reversal hooks in operation-dependent order. These entry-point contracts are established independently of the APEX broker handoff. The actual approval event that invokes application, authorization policy, rejection workflow and durable commit are not demonstrated by the supplied sources.

Page 3 DELETE is a distinct submission: stage header and available detail deletions, apply changes, hand off to the broker, then return to page 2 if normal processing succeeds. Cancellation is not equivalent to reversing an executed operation. The export declares both a navigation-only Cancel button and request-conditioned cancellation/lock-release processes; the actual client/framework path connecting them requires verification. See [transaction lifecycle reference](technical-reference.md#stage-45-transaction-lifecycle).


## Stage 4.6 — Shared-service responsibility boundaries

The main controller delegates ordinary allocation and schedule creation to the shared loan service, and tranche allocation/application to the shared tranche service. Feature conditions, document selection and schedule capabilities come from the report service. UI event dispatch belongs to the LOV framework. The transaction broker owns an external lifecycle boundary and the document service handles form and after-transaction documents. Journal preparation and posting are distinct calls to the loan service. Account creation, status changes, history and metadata finalization are shared-service operations rather than independent detail-controller financial implementations. See [shared integration map](technical-reference.md#stage-46-shared-api-integration). Existing shared API documentation supplies cross-references, not evidence of a new audit of those package bodies. Actual accounting, workflow approval and runtime execution are not certified.


## Stage 5.1 — Accounting business review

Voucher preparation resolves configured operation-specific query results into debit/credit roles. It is distinct from actual posting and from non-journal changes to the contract or repayment plan. The supplied catalog has 11 query-backed operations, 10 with templates and one query-backed operation without templates (DISBURSE_LOAN). Sixteen operations have no configured voucher query in A15. The absence of a template is not proof of absence of an accounting effect through other services.

| Operation | Configured accounting intent (derived summary) | Analyst confirmation required |
|---|---|---|
| TRANCHE | Principal disbursement; applicable interest, commission and limit-related movements | Confirm component amounts, conditional applicability, currency and product rules |
| PAYMENT | Funding/payment account to payable loan-account balances | Allocation priority, applicable account types and limit restoration effects |
| CLOSE | Settlement of loan balances, with a distinct limit-direction template | Full settlement, limit and commission effects before closure |
| INCREASE_LIMIT / DECREASE_LIMIT | Opposite limit/counter-account directions | Query's zero amount projection versus actual limit evaluation and ledger effect |
| WOFF | Reserve/normal-account movement and written-off account recognition | Correct reserve/counter roles, status change and local-currency basis |
| UN_WOFF | Normal-account/reserve and counter/written-off-account movements | Restoration scope, unmatched legal-principal group and any non-reversed metadata |
| WOFF_PAYMENT | Written-off balance reduction, reserve movement and funding settlement | Three-role grouping, ordering, currency and distinction from status restoration |
| LEGAL_PROC | Legal-principal recognition against configured counter-account | Legal-account amount, currency and approved counter-account resolution |
| LP_PAYMENT | Settlement of legal debt; distinct normal and written-off paths | Local legal balance, funding currency and reserve/counter-account treatment |
| DISBURSE_LOAN | Query present, no template in supplied extract or maintainer's follow-up | Confirm actual initial-disbursement route before asserting a journal outcome |

All entries describe configured roles, not executed debits/credits or accounting-policy approval. The applicable amount, currency, account existence, product-specific rules, posting sequence and actual ledger balances require authorized validation. See [accounting architecture](technical-reference.md#stage-51-accounting-and-voucher-architecture). No exact GL mappings, account coordinates, raw query text or executable requirement configuration are reproduced.


## Stage 5.2 — Payment plan business review

A plan preview, persisted proposed plan, permanent plan and actual loan-account balance represent different states. Eleven catalog operations define the ordinary-plan feature, conditional on the loan not having tranche information; 23 configure the separate plan-control flag. The full 27-code matrix is in the [technical reference](technical-reference.md#stage-52-payment-plan-changes).

| Business event | Source-derived plan effect | Review requirement |
|---|---|---|
| Ordinary repayment / written-off repayment | Allocate to existing plan; applicable update type selects regeneration or interest recalculation | Verify paid amounts, dates, outstanding principal, interest and account balance |
| New disbursement through TRANCHE | Ordinary plan incorporates additional amount, or follows separate tranche creation path | Verify new principal, maturity, grace and product rules |
| Schedule change / maturity change / restructuring | Generate from applicable current or proposed terms; operation-specific history retention differs | Confirm approved terms and historical paid rows, especially REST |
| Interest stop / rate change | Generate applicable ordinary plan with proposed rate/interval data; rate change also has a tranche route | Confirm stop boundaries, accrual, remaining interest and unchanged terms |
| Write-off / restoration | Map unpaid portions between normal and written-off types; WOFF can additionally regenerate | Confirm paid history, outstanding balances and status mapping |
| Closure, legal, limit and penalty-only changes | No ordinary-plan feature in supplied configuration; other effects may be delegated | Do not infer a plan rewrite solely from a code name or plan-control flag |

The repayment update types 1/2 select schedule generation, while 3/4 select interest recalculation within the ordinary-plan gate. Type 0 does not enter either dedicated recalculation branch. The exact business labels and permitted choices require the current update-type configuration; no label is inferred. INT_REDEMP has a conditional ordinary-plan feature but no explicit copy/generation branch and is invalid in the reported application list. These are static descriptions rather than instructions to execute a particular update type. The analyst must confirm expected plan invariants and the approved product behavior using synthetic fixtures before sign-off.


## Stage 5.3 — Reversal and recovery business review

Cancellation of the form, deletion of staged information, erasure of an existing operation, financial reversal and database rollback are separate actions. The current APEX export and controller establish some of their boundaries, not a universal approved recovery procedure.

| Operation family | Forward effects requiring reconciliation on reversal |
|---|---|
| TRANCHE | Principal and commission metadata, ordinary plan or tranche creation, applicable commission plan and accounting |
| PAYMENT / WOFF_PAYMENT / LP_PAYMENT | Applicable allocations, posted balances, ordinary/tranche plan and linked interest or overdue effects |
| CLOSE / DEL_FROM_NPL | Account reopening, closure metadata, applicable plan and accounting; commission alignment and actual guarantee release/reversal are CLOSE-only |
| WOFF / UN_WOFF | Loan status, payment-order metadata, applicable normal/NPL plan mapping and accounting; WOFF also has category and stop effects |
| Schedule, maturity, restructuring and interest changes | Applicable plan, mapped loan fields, floating-rate and stop intervals |
| Limit changes | Cumulative limit metadata, separate evaluation/accounting effects and linked operations |
| Legal recognition / account creation / other partial paths | Actual account and accounting effects depend on the confirmed external and shared-service contract |

A15 contains 25 deletion-control Y flags and two N flags (LP_PAYMENT and CREATE_ACCOUNT). According to the inherited CREATE_LOAN_HISTORY contract, the flag controls a later-operation history-sequence check for the same loan and business date. N does not mean deletion is prohibited; Y does not authorize deletion. The approved workflow and any additional eligibility checks must be verified. See [reversal reference](technical-reference.md#stage-53-reversal-and-transaction-recovery).

The local 2204 controller calls its business erasure routine, then the conditional journal-erasure hook, and later history/document/final state routines. The separate shared LOAN_API.DO_DELETE_OPERATION contract has its own date/history eligibility and accounting route. Do not present those as a single confirmed call chain or imply that UN_WOFF is the same as erasing a WOFF transaction. Actual balances, plan, account states, related operations and history must be reconciled together after any authorized reversal. No reversal was performed for this review.


## Stage 5.4 — Failure handling and business outcome

Business validation, UI messages, persistence failures and accounting/transaction errors have different handling contracts. A field message may leave the form active, a report helper may return an empty/error result, and a transaction error may mark broker state without establishing rollback. A saved header, a normal-looking preview or a completed UI request alone does not prove financial success. The approved operational response is to verify the actual transaction and accounting outcome, preserve the relevant diagnostic reference and consult the responsible support or accounting owner before retrying an uncertain financial operation. See the [error catalog](error-handling.md#stage-54-error-handling-catalog). No approved production repair or recovery procedure is asserted.

## Stage 5.5 — Business acceptance cases

The [QA matrix](qa-matrix.md#operation-acceptance-cases-27) provides one baseline case per catalog code, separating valid, invalid and absent A28 candidates and unresolved entry paths. Analysts and accounting owners must approve the expected outcomes and scope before execution. No runtime result or business approval is recorded.

## Stage 5.6 — Business validation handoff

The consolidated [user guide](user-guide.md) contains a purpose and review/scope note for every catalog operation. The [business validation register](business-validation.md) collects 14 decision areas, including product scope, workflow, accounting, plan, reversal and acceptance questions. These are proposed review items, not approved business rules. See the [QA matrix](qa-matrix.md) for test IDs and not-run status.

## Stage 6 — Review candidate

The 27 profiles are retained for analyst review, including partial/configuration-only cases. All open business rules remain in the [business validation register](business-validation.md), and all 90 QA cases remain NOT RUN. See the [final audit](README.md#stage-6-final-documentation-audit-and-handoff) for source cross-check scope and limitations. No business or accounting approval is recorded.
