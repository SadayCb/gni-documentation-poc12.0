# Screen 2204 — Technical Reference

[← Screen 2204 overview](README.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Static documentation complete for the supplied-source scope — review candidate.** Business, accounting, technical and runtime approval remain pending.

## APEX application inventory

A01 is a complete application export, not a single-page export. Declaration counting agrees with the export statistics for the following page-level components: 9 pages, 75 items, 18 processes, 30 regions (20 page plugs and 10 report regions), 11 buttons and 7 dynamic-action events. There are also 7 action declarations and 3 page branches.

| Page | Export role / title |
|---:|---|
| 0 | Global Page - Desktop |
| 1 | Page 1 |
| 2 | Report on SSV_KRD2204_0_LOG |
| 3 | Form on SSV_KRD2204_0_LOG |
| 4 | Manual adjustment of balance allocation |
| 5 | Additional form on SSV_KRD2204_0_LOG |
| 10 | success |
| 30 | success |
| 101 | Login |

Page 3 contains 66 item declarations, 11 processes, 5 buttons and 3 dynamic-action events. Page 4 has seven items and two buttons. The shared inventory includes 20 application items, 11 application processes and four shared LOV declarations. The inventory is based on export declarations; generated runtime components are not counted as static declarations.

## Configuration-driven field model

GLBL_#TABLE_FIELDS (A14) is a separate metadata layer for APP_ID 2204. The supplied extract contains 102 records: 101 for page 3 and one for page 4.

| TYPE value | Rows | Interpretation for this extract |
|---|---:|---|
| I | 66 | Item metadata |
| R | 21 | Report field metadata |
| T | 15 | Region/table metadata |
| Total | 102 | Configuration rows, not APEX item count |

| Configuration attribute | Nonempty rows |
|---|---:|
| REQUIRED_CND | 44 |
| READONLY_CND | 80 |
| DISABLE_CND | 39 |
| HIDE_CND | 3 |
| LOV_NAME | 33 |
| TRIGGER_ITEM_YN | 50 |
| INITIAL_DSP | 85 |

Nonempty is not synonymous with enabled or TRUE. These fields include constants and expressions; dependencies are also described by bind and block columns. Compare the metadata with actual generated controls and server-side validation before interpreting a condition as an authorization rule.

Exact item-name reconciliation for pages 3 and 4: 63 matches, three metadata-only names, ten export-only names. This is a review queue, not a defect count. Some names may be virtual, stale, internal or generated at runtime; confirm the rendering and reference path before drawing conclusions.

## Dynamic behavior

The export declares native text fields for operation type, document number and memorandum, while the supplied screenshots show selection controls. Metadata associates these items with LOV configuration. Shared application processes include dynamic JavaScript generation, LOV resolution, dynamic actions, form serialization and editable-report operations. The main controller's SET_MULTI_ITEM contains document/operation change, feature-based field initialization, balance allocation and schedule-related branches.

LOAN_OPERATION_DESC (A15) provides operation-level feature metadata, loan selection SQL and voucher query configuration. The observed controller uses LOAN_REPORT_API.IS_FEATURE_ACTIVE in multiple field initialization and allocation paths. The supplied A20–A22 Bodies establish server-side feature evaluation, metadata generation and event dispatch; the browser-side interpretation and deployment configuration remain separate verification items.

## Source layer inventory

| Layer | Supplied evidence |
|---|---|
| Main controller | KRD2204_0_API Specification and Body; 12 active public declarations |
| Detail controllers | KRD2204_1_API through KRD2204_7_API Bodies; corresponding specs not supplied |
| Header persistence | APEX_KRD2204_0_API_P Specification and Body; seven public declarations (overloads counted separately) |
| Header collection | APEX_KRD2204_0_COLL_P Body; spec not supplied |
| Header projection | APEX_KRD2204_0_COLL_V inline definition |
| Shared services | Existing LOAN_API, LOAN_TRANCHE_API and LOAN_CATEGORY_API documentation |
| External framework | GLBL_LOV, LOAN_REPORT_API, TRN_BROKER and related services; contracts require separate evidence |

Page 3's Create Collection process declares eight collection names corresponding to header and seven detail groups and invokes their collection-creation routines (A01, lines 25159–25217). The supplied header view projects C001–C021 as typed header fields, retaining COLLECTION_NAME and SEQ_ID, and excludes the deletion marker in C022. The header collection body creates its query from the header log source, with original/checked markers and optional digest metadata (A13, lines 40–90). Detailed lifecycle, persistence and conflict semantics remain to be reviewed.

## Verified shared method references (selected)

These call names were observed in the current main controller body; the linked shared documentation was checked for the corresponding anchors. They are not a complete call graph.

| Current controller behavior | Shared method |
|---|---|
| Document change / plan diagnostic | [get_plan_error](../../loan-api/api-reference.md#get-plan-error) |
| Existing loan information / annuity | [get_Annuity_Amount](../../loan-api/api-reference.md#get-annuity-amount) |
| Loan amount and allocation | [get_loan_amount](../../loan-api/api-reference.md#get-loan-amount), [generate_allocated_payment_list](../../loan-api/api-reference.md#generate-allocated-payment-list) |
| Tranche-specific allocation | [do_tranche_operation](../../loan-tranche-api/api-reference.md#do-tranche-operation) |

The remaining method signatures, operation-specific branches, process sequencing, authorization, collection mappings and database effects are pending deep review. No APEX export has been executed or imported into a database.

**Sources:** A01–A16; main controller SET_MULTI_ITEM (A02, lines 2286–2976).

## Stage 2 — Dynamic field configuration

**Evidence:** current A14 extract, all 102 CSV records (physical lines 1–104 including multiline conditions), A01 full application export, A02 controller Body. Only December 11 supplied files were used. This is an exhaustive field-metadata inventory and a static interaction trace, not a reproduction of executable configuration or proof of runtime rendering. The subsequent A20 and A21 sources establish the LOAN_REPORT_API feature evaluator and EDITABLE_RPT adapter behavior (see section below). A22 supplies the GLBL_LOV server-side implementation. Client-side mask application, configured lookup definitions, IN_LIST ordering, external evaluator functions and runtime enforcement remain unverified.

### 1. Configuration schema and display states

The unique review key is page, TYPE, table name where applicable, and field name. APEX items, report columns and region/table settings are distinct. The FID values and executable predicates are not published.

| Attribute | Meaning in this review | Source counts |
|---|---|---|
| REQUIRED_CND / REQ_BL | Requirement condition and named dependency list | 44 nonempty conditions; 28 dependency lists |
| READONLY_CND / READ_BL | Read-only condition and dependency list | 80 conditions; 34 dependency lists |
| DISABLE_CND / DISABLE_BL | Disable condition and dependency list | 39 conditions; 19 dependency lists |
| HIDE_CND / HIDE_BL | Hide condition and dependency list | 3 conditions; zero dependency lists |
| INITIAL_DSP | Initial display code | RDO 57; DSB 20; REQ 8; blank 17 |
| TRIGGER_ITEM_YN | Trigger marker | 50 E; 52 blank |
| CLEAR_ITEM_YN / BINDOUT / REGEXP | Supplied values | All blank |
| FIELD_TYPE | Explicit metadata type | NUMBER 16; DATE 5; VARCHAR2 2; 79 blank |
| FORMAT | Explicit metadata format | N2 12; N0 3; A 2 |
| CONDITION | Additional condition code | D 9; otherwise blank |
| LOV_NAME | Configured lookup | 33 assignments across 15 distinct names |
| HTML_FEATURE | Rendering hint | lov-with-key 8; date 4; lov-wide 1 |

RDO, DSB and REQ are confirmed initial read-only, disabled and required overrides respectively in A22 DYNAMIC_ACTIONS. The later Rander_Page evaluation is a separate step. E and D markers are not interpreted as runtime authorization. Empty values do not establish defaults. Required, read-only, disabled and hidden are independent axes, not mutually exclusive. A nonempty condition may be constant NO or evaluate to NULL.

### 2. Item conditions — complete 66-item metadata inventory

Names below omit the P3_ prefix for readability except where explicitly shown. A feature means the result of the configured LOAN_REPORT_API feature lookup for the document; its internal implementation is unresolved. "Required" and "read-only" refer to metadata expressions, not confirmed server validation. Unmentioned condition axes are either blank or constant NO as supplied.

#### Operation and amount controls (14 items)

| Field | Requirement and dependency | Read-only / disabled behavior |
|---|---|---|
| OPER_TYPE | Required; LOV bound to application context | Not read-only or disabled by its own conditions |
| DOC_NO | Required; operation-dependent loan LOV | Read-only when operation is missing |
| DESCRIPTION | Required | Read-only when operation or document is missing |
| MEMORANDUM_ID | Not required; memorandum LOV | Disable condition YES |
| ALLOCATE_TYPE | PYMT_INFO and OPEN_ALLOCATE | Read-only without OPEN_ALLOCATE; initial RDO |
| TRN_AMOUNT | TRN_AMOUNT feature | Read-only without that feature, when NVL(allocation,2)=2, or for TRANCHE with a loan type outside KX/KK/OV |
| HAS_SCHEDULE_UPD_TYPE | PYMT_INFO | Always read-only |
| SCHEDULE_UPD_TYPE | PYMT_INFO; schedule flag binds LOV | Read-only expression contains an unconditional true term; see review observations |
| HAS_COM_SCHEDULE | PYMT_INFO and TRANCHE with tranche status A | Read-only without operation/document; disabled outside TRANCHE with status A |
| COM_AMOUNT | HAS_COM_SCHEDULE = Y | Read-only without operation/document or commission schedule; same TRANCHE/status disable gate |
| INT_COM_AMOUNT | Not required | Always read-only |
| TRANCHE_NO | Not required; document-dependent LOV | Read-only when NVL(allocation,2)=2; disabled without TRANCHE_NO feature |
| TRANCHE_TYPE | PYMT_INFO and TRANCHE feature | Read-only if loan not tranche-enabled; disabled without TRANCHE |
| TRANCHE_TERM | PYMT_INFO and TRANCHE feature | Read-only if loan not tranche-enabled or configured term type is not MANUAL; disabled without TRANCHE |

#### Payment account (3 items)

PYMT_BRANCH_NO, PYMT_CUSTOMER_NO and PYMT_ACCOUNT_NO all require PYMT_ACC feature. Initial display RDO is configured, but no explicit READONLY_CND is populated for these three. The account LOV depends on branch/customer and current-account selection parameters. Selection eligibility is a separate framework contract.

#### Current loan information (21 items)

All of the following have READONLY_CND = YES: SCHEDULE_NO, PRODUCT_CODE, OFFER_AMOUNT, CCY_ID, INT_RATIO, PEN_INT_RATIO, INT_CALC_TYPE, ANNUITY_AMOUNT, BEGIN_DATE, TERMS, END_DATE, MAIN_PYMT_DATE, PYMT_DAY, INT_PYMT_DATE, MAIN_PYMT_PERIOD, INT_PYMT_PERIOD, MAIN_GRACE_PERIOD, INT_GRACE_PERIOD, SAME_ANNUITY, FLOW_RATE, CALC_INT_IN_GRACE. CALC_INT_IN_STOP is also always read-only but is grouped with technical/reconciliation items below because it has no matching static P3 declaration. Values are initialized from current loan context only under the LOAN_INFO feature in the controller.

#### Proposed loan information (23 items)

| Fields | Requirement | Read-only condition |
|---|---|---|
| PRODUCT_CODE_NEW, OFFER_AMOUNT_NEW, INT_AMOUNT_NEW, BEGIN_DATE_NEW | NO | YES |
| CCY_ID_NEW, INT_CALC_TYPE_NEW | NEW_INFO | YES |
| SCHEDULE_NO_NEW | NEW_INFO | Without CAN_UPD_SCHE |
| ANNUITY_AMOUNT_NEW | NO | Schedule type not ANNUITY or without CAN_UPD_SCHE |
| END_DATE_NEW, TERMS_NEW | NEW_INFO | Without CAN_UPD_END_DATE |
| MAIN_PYMT_DATE_NEW, INT_PYMT_DATE_NEW | NEW_INFO | Without CAN_UPD_SCHE |
| MAIN_PYMT_PERIOD_NEW, INT_PYMT_PERIOD_NEW | NEW_INFO and corresponding schedule PERIOD flag Y | Corresponding flag N or without CAN_UPD_SCHE |
| MAIN_GRACE_PERIOD_NEW, INT_GRACE_PERIOD_NEW, CALC_INT_IN_GRACE_NEW | NEW_INFO and corresponding schedule GRACE flag Y (interest for grace-calculation flag) | Corresponding flag N or without CAN_UPD_SCHE |
| PYMT_DAY_NEW | NEW_INFO and incorrect-day count of current MAIN_PYMT_DATE > 0 | Incorrect-day count of new date = 0 or without CAN_UPD_SCHE |
| FLOW_RATE_NEW | NEW_INFO | Without CAN_UPD_INT or tranche-enabled loan |
| INT_RATIO_NEW | NEW_INFO | Without CAN_UPD_INT or new floating-rate flag Y |
| PEN_INT_RATIO_NEW | Blank | Without CAN_UPD_PEN or new floating-rate flag Y |
| SAME_ANNUITY_NEW | NEW_INFO and current FLOW_RATE Y | New FLOW_RATE N, non-ANNUITY schedule or without CAN_UPD_INT_SCHE |
| CALC_INT_IN_STOP_NEW | CAN_UPD_STOP_INT | Without CAN_UPD_STOP_INT |

The current/new schedule lookups use P5_PRODUCT_CODE and P5_PRODUCT_CODE_NEW in metadata even though these are P3 schedule fields. PYMT_DAY_NEW and SAME_ANNUITY_NEW requirements deliberately use current values, while their read-only predicates use proposed values. These are source observations, not assumed corrections.

#### Technical/reconciliation controls (5 items)

| Name | Metadata behavior |
|---|---|
| P3_ADD_PAYMENT_DEATILS | Hidden YES; trigger E; spelling preserved |
| P3_RECREATE_SCHEDULE | Hidden YES; trigger E |
| P3_CREATE_SCHE | Required, read-only and disable conditions NO; no matching static item; CREATE_SCHE is also a button |
| P3_CALC_INT_IN_STOP | Read-only YES, initial RDO, Y/N LOV and trigger E; no matching static item |
| P4_TX_FID | Hidden YES; trigger E |

CALC_INT_IN_STOP_NEW (listed above) is the third metadata-only item. Total coverage: 14 operation + 3 payment + 21 current + 23 proposed + 5 technical = 66. Exact reconciliation: 63 matched item names; metadata-only P3_CALC_INT_IN_STOP, P3_CALC_INT_IN_STOP_NEW, P3_CREATE_SCHE; export-only P3_STATE, P3_FID, P3_TX_FID, P3_SEQ_ID and P4_SET_ROW, P4_BRANCH_NO, P4_ACCOUNT_NO, P4_SET_ALL, P4_CUSTOMER_NO, P4_ALLOCATE_TYPE. Presence mismatch is not itself a defect; inspect runtime generation and technical state.

### 3. Region/table metadata — all 15 rows

| Region identifier | Disable when (derived predicate) |
|---|---|
| OPER_INFO | No disable expression supplied |
| PYMT_INFO | PYMT_INFO feature absent |
| PYMT_ACC | PYMT_ACC absent |
| KRD2204_1 | KRD2204_1 absent |
| KRD2204_2 | KRD2204_2 absent OR NVL(allocation,1) differs from 2 |
| KRD2204_2_SUM | KRD2204_2 absent OR NVL(allocation,1) equals 2 |
| KRD2204_5 | Combined CAN_UPD_INT,CAN_UPD_PEN feature check false OR proposed flow rate defaults to N |
| KRD2204_6 | Combined CAN_UPD_STOP_INT,CAN_UPD_STOP_PEN feature check false |
| KRD2204_7 | KRD2204_7 absent |
| LOAN_INFO | LOAN_INFO absent |
| LOAN_INFO_KRD2204_5 | LOAN_INFO absent OR current flow rate defaults to N |
| LOAN_INFO_KRD2204_6 | LOAN_INFO absent |
| NEW_INFO | NEW_INFO absent |
| NEW_INFO_KRD2204_5 | Combined CAN_UPD_INT,CAN_UPD_PEN feature check true OR proposed flow rate defaults to N |
| NEW_INFO_KRD2204_6 | Combined CAN_UPD_STOP_INT,CAN_UPD_STOP_PEN feature check true |

The paired proposed-information and editable rate/stop regions have opposite feature polarity, but this is not proof of mutual exclusivity of all rendered regions. OPER_INFO has blank INITIAL_DSP; the other 14 have DSB. Combined feature strings use the evaluator's mixed early-return and last-result behavior described in the supplemental section below; do not simplify them to Boolean OR or AND.

### 4. Report field metadata — all 21 rows

| Group | Fields and rules |
|---|---|
| KRD2204_2 (13) | ACC_NAME, ACC_TYPE, ACCOUNT_NO, BALANCE, BRANCH_NO, CUSTOMER_NO, DOC_NO, PLAN_AMOUNT, PYMT_ACCOUNT_NO, PYMT_BRANCH_NO, PYMT_CUSTOMER_NO, TRANCHE_NO: READONLY_CND YES. PYMT_AMOUNT read-only unless NVL(allocation,1)=2; trigger E. ACC_TYPE also has trigger E. |
| KRD2204_5 (4) | BEGIN_DATE always read-only; END_DATE and INT_RATIO read-only without CAN_UPD_INT; PEN_INT_RATIO has no populated read-only predicate. All four have trigger E. Date/rate fields use date/number metadata where supplied. |
| KRD2204_6 (4) | ACC_GROUP_TYPE read-only for penalty-only stop feature combination. BEGIN_DATE, END_DATE, CALC_INT_IN_STOP required; read-only when NVL(group,'X') is not PEN and CAN_UPD_STOP_INT is absent. Group and calculation flag have option LOVs. Dates trigger E. |

### 5. LOV binding register

| Lookup | Assigned fields or scope | Count |
|---|---|---:|
| LOV_OPTIONS | Allocation, flags, report stop group and stop calculation; option domains include ODE_NOV, YN and STOP_ACC_GROUP_TYPES | 13 |
| LOV_PERIODS | Current/new principal and interest payment periods | 4 |
| LOV_CURRENCY | Current/new currency | 2 |
| LOV_KR_PRODUCT_M | Current/new product | 2 |
| LOV_SCHEDULES | Current/new schedule; binds P5 product names | 2 |
| LOV_AMELIYAT_NOV | OPER_TYPE; pFlowId | 1 |
| LOV_OPER_DOC_NO | DOC_NO; P3_OPER_TYPE | 1 |
| LOV_MEM_ID_2204 | MEMORANDUM_ID | 1 |
| LOV_BRANCH | PYMT_BRANCH_NO | 1 |
| LOV_CUSTOMER | PYMT_CUSTOMER_NO | 1 |
| LOV_ACCOUNT_B | PYMT_ACCOUNT_NO; branch, customer and current-account option | 1 |
| LOV_PYMT_DAYS | PYMT_DAY_NEW; new principal payment date | 1 |
| LOV_SCHEDULE_UPDATE_TYPES | SCHEDULE_UPD_TYPE; HAS_SCHEDULE_UPD_TYPE | 1 |
| LOV_TRANCHE_NO | TRANCHE_NO; document | 1 |
| LOV_TRANCHE_TYPES | TRANCHE_TYPE; document | 1 |

These 33 assignments are not the same inventory as the four APEX shared LOV declarations. The export delegates lookup resolution to GLBL_LOV.SET_MULTI_ITEMS. A20 supplies the operation-specific loan LOV query helpers, but the complete custom LOV definitions, routing to those helpers, deployed results and validation rules remain unverified.

### 6. Application process and client-event trace

A01 lines 215–404 contain the following application process declarations:

| Name / execution point | Observed responsibility |
|---|---|
| WriteJS / AFTER_HEADER | Calls GLBL_LOV.DYNAMI_WRITE_JS, whose current Body returns immediately; no scripts emitted by this routine |
| LOV_MFS / ON_DEMAND | Delegate lookup name, bind values and search to GLBL_LOV.SET_MULTI_ITEMS |
| GET_DYNAMIC_ACTIONS / ON_DEMAND | Request dynamic actions for supplied app/page |
| refresh_apex_items / ON_DEMAND | GLBL.GET_APEX_ITEM_QUE |
| SET_MULTI_ITEMS / ON_DEMAND | SERIALIZE_FORM sets trigger context; PERF_DYN_ACT reads submitted form state, dispatches field callbacks and re-evaluates rules |
| EDITTABLE_RPT_FIELDS / ON_DEMAND | Request editable-report columns through EDITABLE_RPT.RPT_COLUMNS |
| EDITTABLE_RPT_UPS / ON_DEMAND | Pass collection and report data to EDITABLE_RPT.RPT_SET_COLL |
| refresh_seq_id / ON_DEMAND | Set current page sequence item and return JSON |
| GETAPPITEM / ON_DEMAND | Read a named application/session item |
| GetErrorMessage / ON_DEMAND | Echo received error; translation block commented |
| error_handler / ON_DEMAND | Diagnostic response; does not demonstrate a real translation catalog |

Page 3 native DA events (A01 24767–24829): operation/document focusout and description focusin remove a presentation CSS class; both are declared to execute on page initialization. CREATE_SCHE click tests form validity, then increments P3_RECREATE_SCHEDULE (default expression starts from 1); otherwise calls showError. Do not confuse these three native events with the external metadata-generated trigger system.

Page 4 SET_ALL click increments P4_SET_ALL; the DA also has execute-on-page-init Y (A01 25678–25703). The SAVE button calls AJAXSubmit('SAVE'); the resulting collection edit behavior is delegated. Page 5 has analogous focus events for its own fields, not evidence that page 3 metadata applies to page 5.

### 7. Page execution ordering (static declarations)

| Page / point | Sequence and request scope |
|---|---|
| 2 BEFORE_HEADER | 10 Release Lock (CANCEL); 20 Clear Variables (unconditional in export) |
| 3 BEFORE_HEADER | 1 Create New Tx; 10 Create Collection (CREATE_MAIN, INIT, VIEW, RVIEW, RINIT); 20 Lock Record (INIT); 110 EDIT_KONTROL (VIEW, RVIEW, INIT, RINIT) |
| 3 AFTER_HEADER | 10 Fetch Row header; 20 Fetch detail 3; 30 Fetch detail 4; exact process conditions remain subject to operation review |
| 3 AFTER_SUBMIT | 20 Update (SAVE,CREATE); 30 Delete (DELETE,CANCEL); 40 WriteDB (SAVE,DELETE,CREATE); 100 reset page (check actual conditions) |
| 3 AFTER_PROCESSING | Branch 1 CREATE_D2 to page 4; branch 11 CREATE,SAVE,DELETE to page 2 |
| 4 | SAVE AJAXSubmit; SET_ALL native DA; declared redirect to page 30 (condition must be reviewed with request handler) |
| 5 AFTER_SUBMIT | 100 reset page |

Source A01 21722–21760, 23362–23383, 24831–25261, 25517–25555, 25678–25703, 26062 onward. Sequence applies within its execution point, not across all processes as a single global numeric order. This is an inventory of declared process conditions, not an assertion all operations run.

### 8. SET_MULTI_ITEM — field event execution

A02 lines 2287–2974. Public interface accepts item name/value; most calculations read session/form state through V$ and helper functions. First INIT_JSON and CHANGE_UI_FIELDS (both no-op in supplied A22); initialize local logical date, document/operation, amount and schedule flags. The main business block runs only when widget mode is not ONLOAD and page ID is 3. Page 4 behavior is not implemented in that main block. FINAL_JSON is called on normal completion, on the local Finalize exception, and in the generic exception handler; A22 shows it is a no-op, with actual response emission owned by the framework dispatcher.

**Operation/document change (2324–2357; clear_collections at 17–45).** Clear page state through helper except preserved transaction/sequence/state/FID, operation, recreate-schedule, add-payment-details and the changed item. Clear KRD2204_1 and KRD2204_2, delete LOAN_TEMPORARY_PAYMENT_PLAN without a document filter, reset four cached loan records. The actual temp-table scope is not known. TRN_AMOUNT change with allocation exactly 2 exits via Finalize. A non-null document ERR sentinel clears the document and finalizes. Load loan contract, offer, facility and plan records through INIT_GLOBAL_VARIABLES (47–108; cached document check; on failure reset cache, clear document and finalize). For document selection, set description from operation/document and allocation 1; conditionally set amount to offer amount for TRANCHE outside KX/KK/OV. A diagnostic check with 1=2 is inactive.

**Current information (2358–2407).** With LOAN_INFO, set existing schedule, product, currency, offer, rates, calculation type, annuity, dates, periods, grace, same-annuity and stop/grace flags. Resolve grace by status-mapped account types. Populate current floating-rate collection rows when flow rate Y; populate current stop rows; refresh corresponding regions.

**Proposed information (2409–2570).** With NEW_INFO, compute principal and interest from the sum of absolute per-account net debit amounts for plan-enabled account types. If CAN_UPD_SCHE and operation is not UPD_SCHEDULE, principal includes MAIN, MAIN_TRS, OVD_MAIN and interest includes INT, INT_TRS, OVD_INT, PEN; otherwise use MAIN and INT only. CAPITALIZATION adds interest to principal and sets proposed interest to zero. Initialize proposed schedule/product/currency/rates and grace; clear new annuity. With CAN_UPD_END_DATE, initialize new start to logical date and term to existing term; otherwise preserve contract dates and payment day. If maturity has not passed, obtain next principal and interest dates from shared service; otherwise use maturity for both. Initialize grace-calculation default Y, stop-calculation default N, and copy flow/same-annuity flags. Copy proposed flow rows if current flow Y and proposed stop rows. WOFF additionally inserts a proposed ALL-group stop interval from logical date to maturity with calculation N. This is a staged collection row, not posting.

**Amount and account defaults (2572–2592).** WOFF, REST, CAPITALIZATION, PROLONGATION and CLOSE set amount via shared TOTAL loan amount. With PYMT_ACC, copy facility payment coordinates and invoke CHECK_PYMT_ACC. Its source (2275–2285) compares contract and account currencies; mismatch clears amount, clears KRD2204_2 and emits a message. It does not explicitly raise or return a Boolean; NULL comparisons and subsequent caller actions require verification.

**Dates and schedule selection (2593–2655).** Principal/interest new date changes only enter minimum-day correction when the designated trigger name matches DOC_NO or that date. Apply GREATEST(date,new start plus configured minimum first-payment days); fill the other date only if null. Term change with matching trigger and CAN_UPD_END_DATE sets new maturity via ADD_MONTHS. Schedule selection clears four period/grace items on null; otherwise scalar lookup sets them from schedule metadata, and lookup failure emits a schedule-not-found message. New flow rate N (including default) deletes NEW_INFO rows of KRD2204_5.

**Editable rows (2657–2729).** For rate/stop report context mark INFO_TYPE NEW_INFO. For rate rows without framework trigger, default missing begin date from max existing proposed end+1 or new start, request region refresh if begin >= new maturity, use current-day proposed rates (fallback to contract rates on lookup failure), fill missing document. For penalty-only stop context without trigger, default missing group PEN or refresh when non-PEN; fill missing document in that branch. Changes to proposed stop-calculation flag or allocation clear tranche selector and refresh both allocation report variants.

**Allocation dispatch (2731–2832).** For PAYMENT, LP_PAYMENT, WOFF, WOFF_PAYMENT, CLOSE on tranche-enabled loans, amount/schedule changes require non-null event value and matching framework trigger; recreate-schedule and tranche selection are separate accepted events. With allocation 2, load account detail collection into typed records. Delegate DO_TRANCHE_OPERATION in ALLOCATE mode; mark correction. Other loans/operations take the ordinary amount-change path when NVL(allocation,1)=1: TRANCHE with BY_RANGE interest method derives commission; KRD2204_2 feature invokes shared allocated payment list, using zero when NOT_ALLOCATED_TRN_AMOUNT is active, otherwise requested amount. Failure clears document and finalizes. Manual detail create event sums non-deleted payment amounts and marks schedule-update flag if MAIN/NPL_MAIN payment >= plan amount (both NVL zero).

**Schedule flags and detail rebuilding (2834–2922).** For correction or manual detail event and PAYMENT, LP_PAYMENT, WOFF_PAYMENT, CLOSE, set schedule flag Y only if returned flag Y and not CLOSE; if selected schedule type does not match the recreation flag use contract default; otherwise set flag N and type 0. Correction rebuilds KRD2204_2 and KRD2204_7 from returned collections. Recompute amount from balances for CLOSE or payment amounts otherwise; replace form amount only if NOT_ALLOCATED_TRN_AMOUNT is not active and amount differs. Refresh both account reports and tranche region.

**Plan preview and account changes (2924–2957).** Non-null event value for amount, schedule type, recreate-schedule or manual detail create calls UPDATE_PAYMENT_PLAN with current operation/document, amount and schedule type. This call is not evidence of permanent schedule posting; full method review is pending. Branch/customer/account/amount changes with all payment coordinates populated call CHECK_PYMT_ACC then update payment routing in KRD2204_2 and refresh summary. The mismatch helper can clear rows without a local explicit stop, so verify downstream behavior. Generic exception emits diagnostic, finalizes JSON and logs error; no explicit rollback in this handler. No user-specific diagnostic names are reproduced.

### 9. Interaction model and review observations

```mermaid
flowchart TD
  A["Field or editable-report event"] --> B["Framework condition and JSON initialization"]
  B --> C{"Page 3 and not ONLOAD?"}
  C -->|No| Z["Finalize JSON"]
  C -->|Yes| D["Reset / initialize loan context when applicable"]
  D --> E["Apply operation and document defaults"]
  E --> F["Apply date, schedule and row rules"]
  F --> G{"Allocation event?"}
  G -->|Yes| H["Shared ordinary or tranche allocation"]
  G -->|No| I["Other applicable field rules"]
  H --> J["Rebuild collection / refresh"]
  J --> K["Conditional plan preview"]
  I --> K
  K --> L["Conditional payment routing update"]
  L --> Z
```

The diagram is a condensed source trace, not a mandatory path through every conditional block.

Review observations: schedule-update read-only contains OR 1=1; schedule LOV P5 bindings on P3; metadata uses differing NVL defaults for allocation (1 and 2); main/new-date and flow conditions reference different state values; no separate active plan-error check at document selection due to 1=2. Confirm framework handling of blank/NULL, conditions and trigger cascades before declaring defects. UI conditions are not proof of backend authorization. The next stage will reconcile all 27 operation rows with the corresponding controller and voucher logic.


## Supplemental review — feature evaluator and editable reports

**Current evidence:** A20 LOAN_REPORT_API Body and A21 EDITABLE_RPT Body, supplied after the initial Stage 2 commit. These are source-derived behavior summaries, not a new complete public API reference. The corresponding specifications, actual LOV definitions and most detail collection bodies are not provided. The subsequently supplied GLBL_LOV Body is reviewed in sections 16–21. Only derived rules are published; account/customer data, privileged identities, raw diagnostics and executable query text are intentionally omitted.

### 10. LOAN_REPORT_API — operation feature evaluation

A20 lines 7–100.

CREATE_FEATURE_JSON serializes the supplied typed collection into an APEX_CONDITIONS JSON array using APEX_JSON. GET_FEATURE_CONDITION parses the JSON and reads the requested property at array index 1; additional array elements are not searched by this accessor.

IS_FEATURE_ACTIVE accepts a feature name or feature list, document number (default from DOC_NO context) and operation type (default from OPER_TYPE context). In normal mode both context values must be present. The source initializes administrative mode to false; the exceptional administrative behavior is not part of the ordinary screen flow.

The function reads one LOAN_OPERATION_DESC row by OPER_TYPE and non-null APEX_CONDITIONS. The lookup does not independently filter TRN_CALLER. The provided extract for caller 2204 therefore does not by itself prove global uniqueness. Lookup errors return FALSE.

| Configured feature value | Active evaluator behavior |
|---|---|
| Literal Y | Return TRUE immediately |
| Literal N or missing/NULL | Set local result FALSE and continue |
| Other expression | Evaluate configured condition for document context; assign TRUE/FALSE to local result and continue |
| No feature iterations | Return initial FALSE |
| Evaluation exception | Return FALSE |

For multiple feature names, IN_LIST provides the iteration sequence (its definition was not supplied). A literal Y exits early, but a dynamically true condition is not an early-return branch. Without a literal Y, the last evaluated assignment determines the result. For an assumed sequence of dynamic TRUE then N, the result is FALSE; N then dynamic TRUE gives TRUE; literal Y gives TRUE without evaluating subsequent features. An exception before reaching a literal Y can return FALSE. These are logical examples, not execution results.

Accordingly, comma-separated CAN_UPD_INT,CAN_UPD_PEN and CAN_UPD_STOP_INT,CAN_UPD_STOP_PEN checks in region metadata are neither a general Boolean OR nor AND. Their effects depend on the actual feature values and iteration order. A failed lookup and an inactive feature both appear as FALSE to a caller, including when the surrounding field expression negates the result. This is a static observation, not a finding about deployed permissions.

### 11. Operation document lookup helpers

A20 lines 102–257. GET_LOAN_LOV_SQL and GET_LOAN_LOV_QUERY both resolve the operation row by OPER_TYPE (no caller predicate) and use its LOAN_LOV_QUERY. They distinguish ordinary entry context from existing-document historical/view context, so current eligibility filters are not necessarily identical when viewing an existing record. Marked conditional SQL segments are handled differently by the two helpers: one replaces the marked segment with a neutral predicate; the other removes the marked segment. In the ordinary path the delimiter markers alone are removed. The exact configured queries must match the respective transformation contract.

| Helper | Output and handling |
|---|---|
| GET_LOAN_LOV_SQL | SQL text projecting C0/C1 as KOD/ADI; errors return NULL |
| GET_LOAN_LOV_QUERY | Pipelined typed result; describe returned columns, project up to ten, pad missing positions with NULL; bind document; return result rows |
| GET_LOAN_LOV_QUERY, missing query | ERR sentinel row with missing-query diagnostic |
| GET_LOAN_LOV_QUERY, other error | ERR sentinel with diagnostics; do not treat as a valid document |

The second helper describes the query before building its collection projection; only the final bulk-collect dynamic block is active (an earlier constructed block is overwritten). Do not treat the SQL-returning helper and pipelined helper as interchangeable. The supplied export does not establish a direct GET_LOAN_LOV_QUERY call; A22 confirms that SET_MULTI_ITEMS invokes GET_LOAN_LOV_SQL for the 2204 operation-document LOV, with fallback to the configured LOV query. Stage 3 will analyze each supplied operation query in its own context without publishing the executable SQL.

### 12. Schedule and loan attributes

A20 lines 259–294, 661–801.

| Function | Source-derived result |
|---|---|
| GET_SCHEDULE_INFO | GRACE / PERIOD returns Y when matching configured account type or BOTH, otherwise N; EDITABLE / TYPE returns configured attribute; no match or unknown info returns N |
| GET_ACC_NAME | Lookup account-type description; delegates error to R when lookup fails |
| GET_LOAN_INFO (customer, main account, field) | First matching contract from customer/main-account cursor; delegates to document overload; no ordering or explicit fallback return on no match |
| GET_LOAN_INFO (document, field) | LOAN_TYPE, TRANCHE_STATUS, WITH_TRANCHE_INFO, COMBINATION_NO from contract; BLOCKED_ACC_NO from facility; unsupported selector returns uninitialized NULL; exceptions return string 0 |
| GET_TRANCH_PR | Resolve parameter row by combination and tranche type (default DEFAULT); failures return NULL |
| HAS_CALC_INT_IN_STOP | Y if any row qualifies by end date and calculation flag; the supplied document argument is not used in the active cursor |
| GET_COMBINATION_NAME | Scalar name lookup by combination FID; errors propagate |
| GET_ALLOW_PRODUCT_INTEREST_FREE | 1 if minimum configured rate is zero, otherwise 0 |
| IS_OPER_2204_APEX | Y if a transaction header exists with matching FID and IS_EOD_TRN=N; otherwise N |

HAS_CALC_INT_IN_STOP does not check the beginning of the stop interval either. Do not interpret its return as a verified document-specific current stop flag. GET_LOAN_INFO uses exact selector strings and returns 0 on lookup exceptions rather than NULL; consumers must distinguish that behavior. These helpers are related to the existing field-condition and schedule rules, not proof that every helper is invoked by the current form.

### 13. Loan schedule report and preview

A20 lines 297–659; A01 line 21883 (direct report query reference).

GET_SCHEDULE_REPORT selects the tranche flag from the contract and chooses ordinary or tranche plan, then live or logged rows based on whether the input transaction FID is NULL.

| Loan type | Input transaction FID NULL | Input transaction FID supplied |
|---|---|---|
| Tranche-enabled | LOAN_TRANCHE_PAYMENT_PLAN, optional tranche selector | LOAN_TRANCHE_PAYMENT_PLAN_LOG, log FID and optional tranche |
| Other | LOAN_PAYMENT_PLAN | LOAN_PAYMENT_PLAN_LOG, transaction FID |

All four routes join configured account types with HAS_PAYMENT_PLAN_YN=Y. They aggregate per document/date, pivot the six groups MAIN, MAIN_TRS, INT, INT_TRS, OVD_MAIN and OVD_INT, combine transit and regular principal/interest, and order by date. TOTAL_AMOUNT comes from the per-date sum of payment minus NVL(paid,0); the live routes map closed status through the Y/N display lookup. The logged routes retain the status value and do not explicitly populate TRANSIT_DATE in the returned record.

Supplying P_DATE clears the local FID but the live/log branch still tests the original input P_TX_FID. It does not introduce a date filter in these SELECTs. A non-null original FID with a non-null date therefore reaches the logged route with a NULL local FID. Do not label this an as-of-date report without runtime verification.

GET_APEX2204_SCHEDULE_REPORT is the directly observed 2204 preview source. It reads the KRD2204_1 collection view, omits state D, joins plan-enabled account types, pivots the same six groups, combines regular and transit amounts, returns plan dates, statuses, payment/paid amounts and remaining total. It has no document parameter; collection scope supplies the current rows. The APEX report at A01 line 21883 invokes this function. The result is a collection preview, not evidence of permanent payment-plan changes.

### 14. Editable report adapter

A21, RPT_COLUMNS and RPT_SET_COLL; A01 application processes EDITTABLE_RPT_FIELDS and EDITTABLE_RPT_UPS (lines 380–404).

RPT_COLUMNS accepts application, page and region identifier. It reads default interactive report column configuration, excludes FID and SEQ_ID in that interactive-report path, and resolves column labels. It also reads non-hidden columns for classic SQL, function and tabular report regions, ordered by display sequence. EXPENSE uses page 0 in the classic-report query only. The region lookup compares REGION_NAME, despite the P_STATIC_ID parameter name. Both result sets are appended to a JSON-shaped columns list; an empty result produces an empty array. The column metadata response describes report presentation, not write authorization. The response uses a bounded text buffer; label formatting and response validity should be included in runtime verification.

RPT_SET_COLL delegates edits to the collection-specific edit-table routine. The adapter has a WHEN OTHERS handler that suppresses exceptions, without an explicit success result, rollback or diagnostic. A normal return is not evidence that a collection edit succeeded. The generated header collection handler is separately present in A13 (lines 572–675); it parses the first record of its supplied list, extracts header values, obtains transaction FID from context, and dispatches I/U state to UPSERT and other states to DEL. This confirms only the header implementation; the detail collection edit handlers require their own sources. The adapter is not a posting or database commit service.

```mermaid
flowchart TD
  A["Editable report"] --> B["EDITTABLE_RPT_FIELDS"]
  B --> C["RPT_COLUMNS: metadata"]
  C --> D["Column presentation"]
  A --> E["EDITTABLE_RPT_UPS"]
  E --> F["RPT_SET_COLL"]
  F --> G["Collection-specific edit handler"]
  G --> H["Staged row mutation"]
```

### 15. Message resolution and review boundary

A20 lines 804–885. GET_LOAN_MESSAGE resolves the message name, subtype and language (default TR-AZ when the language is null), with a second lookup using subtype 1 after the first lookup fails. It replaces four numbered placeholders with supplied values. Missing message fallback depends on process type: overdue/transit, interest calculation, range interest calculation, or general process/subtype text. This is message generation, not the central error-handler contract; missing messages and non-NO_DATA_FOUND errors are not treated identically.

The Body contains 18 function definitions including two GET_LOAN_INFO overloads. The unrelated LOAN_REPORT query (lines 888–1041) is outside the 2204 field/operation supplement. Public visibility of each function cannot be established without its specification. A20/A21 close the evaluator and report-adapter source gaps. A22 addresses GLBL_LOV dispatch below; client-side condition application, custom LOV definitions, IN_LIST ordering, detail collection handlers and authorization/runtime verification remain open. Stage 3 remains pending; no operation is marked completed by this supplement.


## Supplemental review — GLBL_LOV server-side framework

**Evidence:** A22, supplied current GLBL_LOV Body, 3,155 physical lines. References below are to that Body except where A01/A20 are named. This is a scoped framework review for the 2204 interaction lifecycle, not a complete GLBL_LOV API inventory. Its Specification, the client JavaScript and external rule evaluator implementation were not supplied.

### 16. Initial field metadata and rule caching

DYNAMIC_ACTIONS (576–912) provides the initial metadata response. It hashes selected GLBL_#TABLE_FIELDS attributes for the application (453–493), checks GLBL_#APP_BUSINESS_RULES by application/page, and reuses cached metadata when its comparison succeeds; otherwise it regenerates and stores rule lines and trigger items. The hash query is application-scoped rather than restricted to the requested page, with conditional inclusion of shared application-0 rows. Not every configuration attribute is included in the hash. Cache behavior therefore requires verification after metadata changes; no cache invalidation or transaction outcome is inferred from the wrapper.

For the regenerated metadata, it selects current application/page records, plus applicable shared records, and constructs the initial MASK, LOV and HTML_FEATURE entries. Report fields are qualified by their table/region name. The initial display code overrides its corresponding axis, while other axes are determined separately.

| Metadata axis | Initial response mapping |
|---|---|
| Required / optional | REQ initial override or constant YES produces Q; otherwise O |
| Read-only / editable | RDO initial override or constant YES produces R; otherwise E |
| Disabled / enabled | DSB initial override or constant YES produces D; otherwise B |
| Hide | Literal YES produces H; otherwise the initial axis is blank |
| Type and length | Field type, min/max length and format, or resolved lexical metadata |
| Trigger | E for configured trigger or qualifying dependency reference; otherwise H |
| Lookup | LOV name, input/output mapping and optional HTML rendering feature |

The trigger-generation check for dependent fields uses the stored dependency lists; not every reference necessarily matches the specific detection expression. The initial MASK is not the full dynamic evaluation of every condition. DYNAMIC_ACTIONS also handles queued report output and invalidates queued item entries for the current app/session before subsequent initialization. No direct explicit commit is present in this procedure.

### 17. Actual event dispatcher and field callback

A01 application process SET_MULTI_ITEMS calls SERIALIZE_FORM then PERF_DYN_ACT (289–301). A22 SERIALIZE_FORM (2277–2288) sets the trigger name only; active form extraction is in F2ARR (494–556), called by PERF_DYN_ACT (1484–1747).

F2ARR normalizes submitted field names to uppercase, keeps full and page-prefix-stripped values, updates recognized APEX page-item session state, and collects relevant editable-report field changes. It uses string-based parsing of the submitted structure, rather than a general JSON parser. The application-level item validity lookup checks application and item name (29–44).

The event dispatcher initializes context, distinguishes the original trigger from the current item, resolves a configured controller from URA_APPLICATION, resets its changed-item and response state, reads form values, and processes applicable changed items. The configured screen-controller mapping itself is external data, so the presence of the dispatcher alone does not prove the deployed mapping for application 2204. A02 supplies the intended 2204 SET_MULTI_ITEM implementation.

| Step | Active behavior |
|---|---|
| Request context | Establish application/page/region and original trigger |
| Submitted values | Populate form-state representation and applicable APEX item session state |
| ONLOAD | Include non-null configured trigger/LOV items and applicable process context |
| Changed-item iteration | Process matching app/page or shared field metadata with trigger E or configured LOV, plus applicable framework events |
| Controller | Invoke configured SET_MULTI_ITEM callback with field name and value |
| LOV | Resolve selected value and output mappings after controller callback where configured |
| Final masks | Invoke Rander_Page for affected fields |
| Response | Emit framework JSON via FINAL_JSON_PRIVATE |

The original trigger and current field can differ during cascading changes. The loop condition depends on the changed-item queue length, which can grow when new values are set. This is not a guarantee of a particular number of callback invocations or of a fixed order among equal-priority metadata rows. A missing callback error is handled locally; other exceptions reach the enclosing dispatcher handler. Actual deployment and error presentation require runtime verification.

### 18. Dynamic required/read-only/disabled/hidden rules

Rander_Page (913–1098) materializes changed item names in a working list and selects affected field metadata. It uses field/condition references and region context; shared configuration is also considered. It then evaluates four condition axes separately. Blank/NULL or constant NO is treated as false in the condition selection; YES is true; other expressions pass through SET_RULE_TEXT and the external EVAL_IF function.

SET_RULE_TEXT (2398–2436) uppercases the rule and uses the configured dependency names and current form values to construct the evaluation context through GLBL_FWK. The implementation of EVAL_IF and the framework context parser is not included in A22, so exact expression semantics and error handling inside them are not established here.

| Evaluator result | Required | Read-only | Disabled |
|---|---|---|---|
| true | Q | R | D |
| other non-null result | O | E | B |
| NULL result | No new axis value | No new axis value | No new axis value |

The source emits a different show/hide mapping in the dynamic Rander_Page path than the initial mask-generation convention (A22 1067–1085 compared with 654–725). It also uses a separate mask position for the dynamic hide result. This discrepancy must be checked against the client mask parser before treating either a displayed or hidden control as established runtime behavior. The selection of affected rules also does not explicitly include HIDE_CND in its concatenated condition search. These are static review observations, not confirmed UI defects.

### 19. Lookup search and the 2204 operation-document LOV

A01 LOV_MFS delegates search to GLBL_LOV.SET_MULTI_ITEMS. A22 SET_MULTI_ITEMS (1982–2129) loads matching LOV_DEFINITIONS for the current bank context. **Application 2204 has a dedicated LOV_OPER_DOC_NO branch:** it obtains operation-specific SQL from LOAN_REPORT_API.GET_LOAN_LOV_SQL using current document and operation context, falling back to the configured LOV query if that helper returns NULL. The branch occurs within the LOV-definition cursor, so a matching definition remains necessary. This confirms the linkage between A14 field metadata, A15 operation metadata and A20 feature/lookup helpers.

The search procedure normalizes the search text, supports wildcard conversion, applies search conditions over described result columns when a search value is supplied, and limits returned rows to 100. It binds supplied values and serializes the executed result through APEX_JSON. The ordinary branch includes the configured sort expression; the special 2204 branch does not assign it in the same manner. Missing or invalid queries are not necessarily reported through a uniform error response: the final output block has a handled error path, but the preceding query selection, parsing and execution are outside that inner handler.

GET_SMI_LOV (1105–1390) is the selected-value resolution path, distinct from search. It reads the current form/report value, resolves configured inputs, loads the named LOV definition, queries the result and uses the first fetched row to populate the response and applicable output fields. A NULL selected value clears configured output mappings; an exception emits an empty LOV array and logs the error. It does not repeat the explicit 2204 GET_LOAN_LOV_SQL substitution used in SET_MULTI_ITEMS. Whether its configured definition leads to the same document eligibility result remains to be verified from LOV_DEFINITIONS and actual calls.

Neither helper constitutes a complete authorization contract. Do not assume a lookup's displayed choices prove server-side transaction eligibility.

### 20. State and JSON ownership

ADD_JSON_QUE variants (131–389) provide queued field SET, MASK and other actions. SET and SET_ONLOAD update form state, eligible item session state and changed-item tracking; specific variants treat ONLOAD, prefixes and regions differently. FINAL_JSON_PRIVATE (395–438) emits a row array plus selected-value LOV data, deduplicating serialized entries. No stable last-action-wins ordering is asserted.

The supplied Body establishes four previously uncertain entry-point behaviors:

| Routine | Actual current implementation |
|---|---|
| INIT_JSON | No-op |
| FINAL_JSON | No-op |
| CHANGE_UI_FIELDS | No-op |
| DYNAMI_WRITE_JS | Immediate RETURN before script output |

Private initialization/serialization procedures and PERF_DYN_ACT/Rander_Page own the active server-side lifecycle. A02's calls to these public wrappers must not be described as standalone JSON initialization, output or rule evaluation. DYNAMIC_ACTIONS uses private initialization and a separate private output helper; its call to CHANGE_UI_FIELDS does not evaluate rules in the supplied Body. The location of the active browser script loader is not established by these sources.

### 21. Confirmed 2204 integration and remaining evidence

```mermaid
flowchart TD
  F["GLBL_#TABLE_FIELDS"] --> I["DYNAMIC_ACTIONS: initial masks and LOV metadata"]
  I --> U["APEX form / report"]
  U --> A["SET_MULTI_ITEMS application process"]
  A --> P["PERF_DYN_ACT: form state and trigger queue"]
  P --> C["Configured controller SET_MULTI_ITEM"]
  C --> Q["Queued changes / LOV output"]
  Q --> R["Rander_Page: dynamic masks"]
  R --> J["Private JSON response"]
  U --> L["LOV_MFS search"]
  L --> S["GLBL_LOV.SET_MULTI_ITEMS"]
  S --> O["2204 document LOV: LOAN_REPORT_API.GET_LOAN_LOV_SQL"]
  O --> D["LOAN_OPERATION_DESC"]
```

The two SET_MULTI_ITEMS labels denote different entry points: the APEX on-demand event process and the GLBL_LOV search procedure. The field event flow is confirmed by A01 and A22; the special document-search path is confirmed by A22 and A20. Actual URA_APPLICATION mapping, LOV_DEFINITIONS, shared metadata, external EVAL_IF/context evaluation, client code and runtime fixtures remain missing. This review does not expand the publication scope to raw framework code or internal configuration. Stage 3 operation-by-operation analysis remains pending.

## Stage 3.1 — Operation integration index

| Operation | Current source trace | Shared reference |
|---|---|---|
| DISBURSE_LOAN | A15 348–366; common A02 transaction lifecycle | [Disbursement profile](business-workflows.md#disburse-loan) |
| TRANCHE | A15 553–604; A02 642–726, 925–1022, 1459–2274, 2350–2361, 2775–2815 | [Tranche profile](business-workflows.md#tranche) |
| CREATE_ACCOUNT | A15 888; A02 642–726, 1195–1243 | [Account creation profile](business-workflows.md#create-account) |

The voucher projection is distinct from the actual debit/credit configuration. A23/A24 now provide voucher and account-creation metadata; see the configuration reconciliation below. Product-specific matrix values remain unverified. The general controller and collection lifecycle remains a later review stage.


## Stage 3.2 — Configuration register (A23–A25)

### Voucher coverage

A23 has 129 rows with unique FIDs, spanning ten operation codes. Four rows have explicit requirement expressions and 39 rows have nonempty sequence values. Compared with the 11 configured voucher queries in A15, ten have supplied template rows; DISBURSE_LOAN is the only query-backed operation with no matching template in the extract. A26 records the maintainer's targeted lookup also returning no rows; no generic configured voucher mapping exists in that checked environment. The upstream accounting route is not established.

| Operation | Template rows | Distinct groups |
|---|---:|---:|
| TRANCHE | 4 | 1 |
| PAYMENT | 15 | 15 |
| WOFF_PAYMENT | 39 | 13 |
| LP_PAYMENT | 4 | 2 |
| CLOSE | 14 | 14 |
| INCREASE_LIMIT | 1 | 1 |
| DECREASE_LIMIT | 1 | 1 |
| LEGAL_PROC | 1 | 1 |
| WOFF | 26 | 13 |
| UN_WOFF | 24 | 12 |
| Total | 129 | 73 |

These are grouped counts, not a raw export. A template is a conditional mapping from a query result group to journal fields, not an executed journal. The shared service resolves exact groups, evaluates requirements and applies downstream journal logic. No actual GL mapping, raw requirement SQL, row IDs or customer data are published. Detailed WOFF/UN_WOFF, legal and limit profiles remain in their planned groups.

### Account-type inventory

A24 contains 32 account-type rows. Twelve are marked HAS_PAYMENT_PLAN_YN=Y; 24 are marked IS_PAYABLE=Y. These flags are independent of creation and allocation operation lists. Two legal-principal types specify LOCAL currency; the other 30 specify LOAN.

| Account family | Supplied types | Notes |
|---|---|---|
| Ordinary principal / interest | MAIN, INT, OVD_MAIN, OVD_INT, OVD_CALC_INT, PEN_MAIN | Regular and overdue plan buckets are distinct from calculated interest and penalty |
| Transit | MAIN_TRS, INT_TRS, TRS_CALC_INT | Creation depends on transit/grace configuration and loan characteristics |
| Limit, fund, commission | LIM, FUND_MAIN, FUND_INT, COM, FEE | Different payable/plan flags; not all are repayment allocation types |
| Frozen and virtual | FROZEN_INT, FROZEN_PEN_INT, INT_VIRT | Separate interest, penalty and virtual-account purposes |
| NPL principal / interest / penalty | NPL_MAIN, NPL_INT, NPL_OVD_MAIN, NPL_OVD_INT, NPL_OVD_CALC_INT, NPL_PEN_MAIN | Write-off creation rules and status-dependent mappings |
| NPL transit / frozen | NPL_MAIN_TRS, NPL_INT_TRS, NPL_TRS_CALC_INT, NPL_FROZEN_INT, NPL_FROZEN_PEN_INT | Separate conditional creation and allocation configuration |
| Legal and deprecated partner | LP_MAIN, NPL_LP_MAIN, NPL_LP_PART_MAIN, NPL_LP_PART_PYMT | Legal principal currency is local; deprecated partner types are not marked payable |

The family grouping is explanatory, not a replacement for ACC_TYPE_GROUP. The twelve plan-enabled types are MAIN, INT, OVD_MAIN, OVD_INT, MAIN_TRS, INT_TRS and their six NPL equivalents. Creation sequencing is separate from payment-allocation priority. The supplied account register does not contain PEN_INT or NPL_PEN_INT, although the voucher register references them. A26 records the maintainer's targeted lookup returning no rows and explains that these penalty-interest account types are not used in the Azerbaijani deployment context. Treat this as a local implementation/configuration explanation, not a general legal conclusion or proof that all penalties are absent. Existing voucher references remain in the inventory as unmatched configuration references; their actual reachability is unverified.

### LOV definition reconciliation

A25 supplies two definitions: LOV_AMELIYAT_NOV resolves choices from LOV_USR_ROL_APP_PROD_FNC using FID and APP inputs. LOV_OPER_DOC_NO resolves document options through LOAN_REPORT_API.GET_LOAN_LOV_QUERY with DOC_NO and OPER_TYPE. A22 also establishes the special application-specific GET_LOAN_LOV_SQL search path with fallback to the configured definition. This closes the two lookup-definition gaps. A27 provides the operation-selection function; A28 supplies the reported application-list configuration. Actual runtime LOV output, caller context and authorization remain unverified.

### Remaining integration boundaries

Stage 3.2 profiles are available in [Business Workflows](business-workflows.md#stage-32-payment-and-closure). The automatic-payment profile links to the inherited shared API description rather than reusing older source. Runtime accounting, allocation priorities, configured GL matrix and caller authorization are unverified.

## Stage 3.3 — Limit operation integration index

| Operation | Current source trace | Related documentation |
|---|---|---|
| INCREASE_LIMIT | A15 2–30; A23 row 3; A02 1130–1134 | [Increase profile](business-workflows.md#increase-limit) |
| DECREASE_LIMIT | A15 310–343; A23 row 2; A02 1135–1140, 1364–1385 | [Decrease profile](business-workflows.md#decrease-limit), [evaluate_limit_amount](../../loan-api/api-reference.md#evaluate-limit-amount) |
| CLOSE_LIMIT | A15 344; no dedicated A02 branch identified | [Configuration-only profile](business-workflows.md#close-limit) |

Both increase/decrease voucher queries supply zero amount while their controller uses the header amount for cumulative metadata. DECREASE_LIMIT explicitly evaluates the available limit before applying that new change. These distinct layers must be reconciled with actual transaction evidence. See [Stage 3.3](business-workflows.md#stage-33-limit-management). No additional raw configuration is included.


## Stage 3.4 — Operation-list lookup (A27)

The supplied LOV_USR_ROL_APP_PROD_FNC is a pipelined function with inputs P_PROD and P_APP and output LOV_CKODAD_TT. A25 passes the configured FID and APP binds to it. The name P_PROD does not establish a loan-product filter: in the active query it is compared to APP_TRN_LIST.TRN_TYPE, using the row's transaction type when the input is NULL. The actual source uses configured application identity, validity and parameter-group expansion; duplicate projected type/description/order combinations are grouped and results ordered by configured sort order then transaction type. Output rows carry code, description and NULL third attribute. The supplied function contains no separate join to a loan-product table or role table.

The user-sensitive condition is application-context-specific rather than a general role authorization contract. The actual parameter-group expansion behavior depends on the external IN_LIST implementation, so NULL/empty group behavior and exact result cardinality are not established. The application list is a presentation lookup, not proof of permission to execute or approve a transaction. A27 is reviewed as a source supplement; no raw authorization predicate or deployed user/group values are published in this public repository. A28 supplies the requested application-list extract; the resulting catalog reconciliation is documented below. No raw export, HTML labels or user/group values are published.

## Stage 3.4 — Schedule and restructuring integration index

| Operation | Current source trace | Profile |
|---|---|---|
| UPD_SCHEDULE | A15 445–463; A02 739–816, 925–965, 1632–1678, 1750–1841, 2000–2119, 2409–2571 | [Schedule update](business-workflows.md#upd-schedule) |
| CHANGE_END_DATE | A15 512–529; A02 806–816, 1750–1841, 2500–2540, 2618–2630 | [Maturity change](business-workflows.md#change-end-date) |
| REST | A15 662–685; A02 739–965, 1750–1841, 2409–2579 | [Restructuring](business-workflows.md#rest) |
| PROLONGATION | A15 345; A02 2572–2579 | [Partial profile](business-workflows.md#prolongation) |
| CAPITALIZATION | A15 346; A02 2409–2474, 2572–2579 | [Partial profile](business-workflows.md#capitalization) |
| REST_WITH_FROZEN | A15 347; no dedicated A02 operation branch identified | [Configuration-only profile](business-workflows.md#rest-with-frozen) |

The ordinary-plan flow has distinct proposed-info (group 4), floating-rate (group 5), stop-period (group 6) and plan (group 1) responsibilities. The generation route depends on caller context; the APEX preview does not establish durable plan changes. See [Stage 3.4](business-workflows.md#stage-34-schedule-and-restructuring) and [shared create_schedule](../../loan-api/api-reference.md#create-schedule). Detailed collection contracts and complete posting/reversal review remain planned.


## Stage 3.5 — Interest and penalty integration index

| Operation | Current source trace | Profile |
|---|---|---|
| STOP_INT | A15 463–481; A02 866–887, 925–965, 1628–1678, 1750–1829 | [Stop interest](business-workflows.md#stop-int) |
| STOP_PEN_INT | A15 482–496; A02 889–918, 1195–1209, 2702–2722 | [Stop penalty](business-workflows.md#stop-pen-int) |
| CHANGE_INT | A15 685–703; A02 825–864, 1142–1193, 1628–1678, 1750–1829 | [Interest rate change](business-workflows.md#change-int) |
| CHANGE_PEN_INT | A15 497–511; A02 825–864, 1195–1209 | [Penalty rate change](business-workflows.md#change-pen-int) |
| INT_REDEMP | A15 528–552; A02 695–711, 1459–1510, 2776–2815, 2924–2935 | [Interest forgiveness](business-workflows.md#int-redemp) |
| PEN_REDEMP | A15 287–309; A02 695–711, 2776–2815 | [Penalty forgiveness](business-workflows.md#pen-redemp) |

The rate block writes both ratios and replaces floating-rate detail (group 5); the stop block replaces all or only PEN stop detail (group 6). A14 separately restricts interest-rate editing and non-PEN stop detail. INT_REDEMP's conditional plan feature does not establish dedicated plan generation. A15/A23 contain no voucher query/template for the six operations; other accounting routes remain unverified. No raw source or configuration is published.


## Application operation-list reconciliation (A28)

The maintainer supplied the result of a read-only application-scoped APP_TRN_LIST query with operation code, display description, validity and sort order. All 21 codes are distinct and occur in the 27-code A15 catalog. Nineteen are valid, two invalid and six catalog codes absent. There are no additional application-list codes outside A15 in the supplied result. The source is a reported snapshot, not an independently executed query.

| Documentation group | Valid candidates | Invalid | Absent |
|---|---:|---:|---:|
| Disbursement and accounts | 1 | 0 | 2 |
| Payment and closure | 4 | 0 | 1 |
| Limit management | 2 | 0 | 1 |
| Schedule and restructuring | 5 | 0 | 1 |
| Interest and penalty | 4 | 2 | 0 |
| Write-off and legal | 3 | 0 | 1 |
| Total | 19 | 2 | 6 |

The invalid codes are INT_REDEMP and PEN_REDEMP; A27's NVL(VALID,'Y')='Y' condition excludes them. The six absent codes are DISBURSE_LOAN, CREATE_ACCOUNT, AUTO_PAYMENT, CLOSE_LIMIT, REST_WITH_FROZEN and DEL_FROM_NPL. Absence is not evidence that no other API or background path exists.

The supplied result has a NULL sort order for LP_PAYMENT; Oracle ascending ordering places NULL last by default. Other rows have non-null sort orders. Some configured labels include red HTML presentation markup, including three valid schedule/restructuring candidates (PROLONGATION, REST and CAPITALIZATION) and the two invalid forgiveness codes. Color is not a validity or execution rule in A27; rendering and operational readiness are separate questions.

The 19 valid codes are candidates, not a guarantee of exactly 19 runtime LOV results. Actual P_PROD filtering, parameter-group expansion via IN_LIST, caller context, and runtime authorization still require verification. Loan eligibility in the subsequent document lookup is a separate condition. No user/group identities, raw label markup, or row-level configuration export is published.


## Stage 3.6 — Write-off and legal integration index

| Operation | Current source trace | Profile |
|---|---|---|
| WOFF | A15 108–181; A02 716–726, 866–887, 1078–1122, 1142–1193, 1480–1627, 1750–1768, 2551–2579 | [Write-off](business-workflows.md#woff) |
| UN_WOFF | A15 32–107; A02 1123–1128, 1142–1193, 1480–1627 | [Restoration](business-workflows.md#un-woff) |
| LEGAL_PROC | A15 853–887; A02 696–711, 1195–1209, 2731–2832; A23 one template | [Legal debt recognition](business-workflows.md#legal-proc) |
| DEL_FROM_NPL | A15 286; A02 696–711, 1036–1076, 1256–1263, 1382–1405, 1629–1660 | [Closure-related profile](business-workflows.md#del-from-npl) |

The four codes cover 51 supplied voucher templates across 26 operation-specific groups (26/13 WOFF, 24/12 UN_WOFF, 1/1 LEGAL_PROC, 0/0 DEL_FROM_NPL); none has explicit sequence values. Account creation, status mappings, reserve matrix, tranche service and final posting remain shared-service boundaries. A02/A15/A23 were directly reopened; A24/A26/A28 reconciliation is inherited from earlier documentation. See [Stage 3.6](business-workflows.md#stage-36-write-off-and-legal). No raw source, internal account identifiers or raw configuration is published.


## Stage 4.1 — Main controller

**Evidence:** A02 (2,976 physical lines) and A03 (655 physical lines), reopened directly from the December 11 files. This is a static body/specification review. Prior Stage 2 and 3 profiles remain the detailed field/operation references. Public PL/SQL visibility is distinct from application authorization.

### 4.1.1 Routine and responsibility register

The active specification declares 12 routines. The body additionally defines 10 private top-level helpers and one nested factor helper. Commented alternative declarations are excluded.

| Routine | Visibility | A02 lines | Responsibility |
|---|---|---|---|
| CLEAR_COLLECTIONS | Private | 17–45 | Clear dependent form values, groups 1/2 and temporary plan; reset cached loan records |
| INIT_GLOBAL_VARIABLES | Public | 47–108 | Load contract, offer, facility and plan header; optional forced reset |
| APEX_KRD2204_2_VIEW | Public | 110–182 | Caller-dependent account-detail projection with payable-account fallback |
| GET_ACC_BALANCE | Private | 184–193 | Aggregate projected balances by account type |
| DO_COLLATERAL_OUT | Public | 195–270 | CLOSE-only guarantee release/erasure helper; journal branch has no active action |
| DO_SCHEDULE_ALLIGNMENT | Public | 272–350 | Apply positive amounts to temporary open plan rows in date order |
| RECALCULATE_INT_PAYMENT_PLAN | Public | 352–581 | Recalculate temporary interest plan; nested GET_FACTOR uses day-count basis and stop intervals |
| GETRECORD | Private | 583–593 | Find header record by FID in cached transaction rows |
| STARTTX | Public | 595–602 | Register header view with transaction broker |
| INIT | Public | 604–640 | Initialize transaction context, bulk-load detail/header and set broker summary |
| VALIDATE_ROW | Private | 642–726 | Validate persisted row against applicable business rules |
| SET_PROCESS_PARAMETER | Public | 728–737 | Set workflow LIMIT parameter to the current fixed value; actual user-limit call is commented |
| DO_NEW | Private | 739–1244 | Apply feature/operation-dependent changes and finalize shared staged metadata |
| DO_ERASE | Public | 1246–1263 | Delegate tranche deletion, reopen closure accounts and reverse shared changes |
| BOOK_NEW | Private | 1265–1296 | Conditional posting and caller-specific plan control |
| BOOK_ERASE | Private | 1298–1322 | Conditional journal erasure; REVERSE branch is empty |
| DOCUMENT | Private | 1324–1327 | Delegate form document generation |
| ENDPROCESS | Private | 1329–1336 | Mark deleted or closed transaction state |
| JUSTDOIT | Public | 1338–1457 | Orchestrate validation, application, posting, history and finalization |
| UPDATE_PAYMENT_PLAN | Public | 1459–2274 | Build temporary plan and dispatch output by caller |
| CHECK_PYMT_ACC | Private | 2276–2285 | Compare account/loan currencies; clear dependent state and emit message on mismatch |
| SET_MULTI_ITEM | Public | 2287–2974 | Dynamic UI controller; documented in Stage 2 |

### 4.1.2 State ownership and initialization

A03 declares mutable caller, transaction FID, row FID and risk-control state. The caller defaults to APEX. A02 additionally keeps transaction argument, process identifier, bulk-collected header/account-detail records and cached contract/offer/facility/plan records. These are PL/SQL package state, not automatically isolated per business transaction. Verify caller initialization and reuse across pooled database sessions. INIT_GLOBAL_VARIABLES reloads when the document changes or a reset is requested; failures clear the four loan records, clear the document field and route through the local finalization exception. INIT forces a reload using the first persisted header row, then sets broker summary values (loan/payment account coordinates, amount, currency, local equivalent and description). An empty header set or multiple inconsistent headers is an explicit test boundary. The initial broker-step call precedes assignment of the incoming transaction identifier; verify initialization ownership without assuming a defect.

STARTTX only registers the header view. SET_PROCESS_PARAMETER sets a workflow parameter; the commented user-limit lookup does not demonstrate approval authority. GETRECORD searches cached rows; a missing FID returns an unpopulated record rather than explicitly raising in that helper. DO_ERASE is publicly declared but relies on initialized package context. Public routine visibility does not authorize direct invocation.

### 4.1.3 Validation and application orchestration

A02 642–726 validates nondeletion rows against the configured document lookup (with the CREATE_ACCOUNT-specific result treatment), retrieves a portfolio row, checks applicable tranche amount, schedule-update choice, written-off restrictions and write-off risk group. Disabled/commented checks are not active controls. This is not a complete authorization, balance or accounting contract.

A02 1338–1457 orchestrates the following:

```mermaid
flowchart TD
  A["JUSTDOIT"] --> B["INIT"]
  B --> C["Validate each header"]
  C --> D{"VALIDATE request?"}
  D -->|Yes| E["Conditional journal preparation"]
  E --> F["Collateral journal helper / form-close document"]
  F --> G["Return"]
  D -->|No| H["First pass: ordinary application / closure erasure"]
  H --> I["Second pass: booking then closure application / other erasure"]
  I --> J["Loan history"]
  J --> K["Applicable overdue correction"]
  K --> L["After-transaction documents"]
  L --> M["ENDPROCESS"]
```

The explicit validation branch is not side-effect-free: it can create journal preparation data depending on accounting context, invokes the collateral journal helper and form-close document stage, and returns without the application passes or final state transition. The common application path does not independently recreate the validation-stage journal in this routine; the outer workflow and shared journal service need review. A non-VALIDATE request enters the main branch; allowable requests and broker state transitions must be established by caller evidence.

| Transaction class | First pass | Second pass |
|---|---|---|
| Insert/update, ordinary | DO_NEW; applicable decrease-limit evaluation before it | BOOK_NEW |
| Insert/update, CLOSE / DEL_FROM_NPL | Defer application | BOOK_NEW then DO_NEW |
| Delete, CLOSE / DEL_FROM_NPL | DO_ERASE then BOOK_ERASE | No further erase for this class |
| Delete, other | No erase for this class | DO_ERASE then BOOK_ERASE |

History is created per header after both passes. For APEX/SS insert/update the controller additionally delegates overdue correction, preserving broker context around the call. DOCUMENT defaults to the after-transaction stage; ENDPROCESS sets DELETED for delete, CLOSED otherwise. These are broker status values, not proof of database commit or an approval record. Error handling clears cached loan records, sets transaction error and delegates error reporting. No explicit COMMIT, ROLLBACK, SAVEPOINT or autonomous transaction declaration appears in A02. Commit/rollback ownership and side effects of called services remain unverified. UI field-event exceptions use a separate JSON-finalization/message route and must not be confused with transaction exceptions.

### 4.1.4 Application effects and shared service boundary

DO_NEW clears shared staged additional data, selects persisted proposed information when NEW_INFO is enabled, and reloads the loan context. It stages column changes, snapshots/replaces applicable flow/stop/plan rows, handles operation-specific account/status/category/limit/commission/tranche changes, invokes account creation and finalizes shared metadata. Direct table changes and staged changes are different effects. DO_ERASE delegates tranche erasure when applicable, reopens accounts for closure-related operations and calls shared reverse_update. The collateral helper checks the actual operation internally: release and erasure are CLOSE-only, not DEL_FROM_NPL. BOOK_NEW posts only if journal lines exist and the accounting context permits it; plan control runs for APEX/SS based on configured rows. BOOK_ERASE conditionally erases existing journal entries in its configured broker state; its REVERSE branch is empty. Detailed posting and reverse-update semantics remain Stage 5 work.

### 4.1.5 Plan workspace and caller contracts

| Caller | Account-detail input in APEX_KRD2204_2_VIEW | Plan output in UPDATE_PAYMENT_PLAN |
|---|---|---|
| APEX | Group 2 collection view | Group 1 collection via set_data_from |
| SS | Nondeleted persisted group 2 rows for transaction | Insert group 1 log rows with current FID/transaction context |
| OAPI | Same persisted group 2 route | Same group 1 log insertion route |
| DIRECT | Same persisted group 2 route | Replace permanent LOAN_PAYMENT_PLAN rows directly; rejects tranche-enabled loans at this output branch |

The projection adds payable account rows not represented in the selected input by account type; balance is derived from posted and daily debit/credit fields. The account-type exclusion and document scoping require tests for duplicate types and mixed transaction rows. The fallback is not a confirmed full ledger reconciliation. APEX collection marker behavior must be verified against the actual view definition. UPDATE_PAYMENT_PLAN deletes the temporary workspace at the start of its feature-gated branch, then calculates, maps and aligns plan details before dispatch. It clears document-specific workspace rows on completion or exception. CLEAR_COLLECTIONS also clears the entire workspace without a document predicate. The table's DDL and session/transaction isolation are not provided; do not assume it is a global temporary table based only on its name. DIRECT is a mutation path, not an APEX preview. SS/OAPI append persisted group 1 rows here; deduplication and lifecycle ownership must be checked in the outer caller.

DO_SCHEDULE_ALLIGNMENT distributes positive payment amounts over open plan rows for the specified type, closes fully paid rows except future-dated rows, and separately closes due zero-amount rows. Negative input emits a message; zero does not enter the positive branch. Same-date ordering, partial payment and zero/NULL behavior require tests. RECALCULATE_INT_PAYMENT_PLAN is intended for schedule-update types 3/4; an unexpected type emits a message and clears the document but does not explicitly return at that check. The ON_DUE_DAY posting mode returns early. It reads stop and floating-rate intervals, uses the nested day-count factor helper, applies grace behavior and remaining principal, and updates temporary interest/principal rows. The date boundaries, floating-rate coverage and rounding are review points rather than validated calculation results.

### 4.1.6 Dependency and review boundary

The main controller coordinates LOAN_API for plan/account/journal/history and staged metadata, LOAN_TRANCHE_API for tranche-specific processing, LOAN_REPORT_API for feature and eligibility queries, TRN_BROKER for lifecycle state, GLBL_LOV for field events and GLBL_REPORT for documents. Existing shared API documentation may be linked, but the external implementations are not newly audited by this substage. The next substage is the seven detail controllers, including their row-state handling and integration with persisted data. A full workflow, approval model, runtime checks and independent accounting review are still required.


## Stage 4.2 — Detail controllers

**Evidence:** A04–A10 (the seven original December 11 body files, directly reopened and compared); A01 page 3 collection processes, especially 24849–24975, 25031–25033, 25093 and 25171–25187; A02 selected collection and persisted-detail consumers. The corresponding seven specifications, table/view DDL and runtime broker trace were not supplied. Routine definitions are body inventory, not proof that all routines are public.

### 4.2.1 Data responsibilities and source inventory

| Evidence | Controller | Physical lines | Defined routines | Detail responsibility |
|---|---|---:|---:|---|
| A04 | KRD2204_1_API | 217 | 19 | Payment-plan rows |
| A05 | KRD2204_2_API | 238 | 19 | Account balance, allocation and payment/counter-account details |
| A06 | KRD2204_3_API | 228 | 19 | Current-loan information snapshot |
| A07 | KRD2204_4_API | 228 | 19 | Proposed loan parameters |
| A08 | KRD2204_5_API | 229 | Floating-rate intervals |
| A09 | KRD2204_6_API | 228 | Calculation-stop intervals and account group |
| A10 | KRD2204_7_API | 227 | Tranche-level transaction amount and schedule-update information |
| Total | 7 bodies | 1,595 | 133 | Seven detail groups |

The body definitions share a common version marker and lifecycle structure. After removing comments, normalizing case and substituting group-specific identifiers, groups 3–7 have identical active text; group 2 adds an initialized rejection loop, and group 1 has simpler new/amend/erase hooks. These counts describe body definitions rather than distinct business capabilities.

### 4.2.2 Shared routine register

| Routine(s) | Source-observed responsibility |
|---|---|
| GETVER | Return package version marker |
| ASSERT# | Delegate assertion with cached transaction and row context; no direct invocation in the active body identified |
| GETRECORD | Linear lookup of a row FID in the cached collection; returns unpopulated record if no match |
| STARTTX | Register the matching detail log view with the broker |
| INIT | Set broker initialization step, resolve workflow process and transaction argument, bulk-load matching TX_FID rows |
| VALIDATE_ROW | Mark validation step and invoke diagnostic logging; no explicit field predicate or financial validation in body |
| VALIDATE_ALL | Mark validation step; no cross-row business predicate |
| SET_PROCESS_PARAMETER | Resolve user-limit value through broker and set workflow LIMIT parameter |
| DO_NEW / DO_AMMEND / DO_ERASE | Row lifecycle hooks; behavior differs slightly by group (below) |
| AFTER_TX | Empty hook |
| BOOK_NEW | Record booking step only; no explicit posting |
| BOOK_ERASE | Empty action for ERASE, REVERSE and fallback |
| DOCUMENT | Empty hook |
| REJECT_PROCESS | Empty except group 2 initialization and empty row loop |
| ENDPROCESS | Empty hook; no explicit final transaction state |
| JUSTDOIT | Initialization, validation, row-state dispatch, booking-step loop and final hooks |
| SET_MULTI_ITEM | Initialize response, delegate UI condition refresh and finalize response |

This register contains 19 definitions per body (two functions and 17 procedures). All seven share INIT at lines 49–60 and validation/limit routines at 65–85. The logging method's name alone does not establish whether it raises or merely records a diagnostic; its implementation is not part of this review. The broker-derived limit parameter differs from the main controller's current fixed-value workflow parameter; effective approval precedence needs outer-workflow evidence.

### 4.2.3 Lifecycle variants and exact source locations

| Group | DO_NEW | DO_AMMEND | DO_ERASE | REJECT_PROCESS | JUSTDOIT | SET_MULTI_ITEM |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 87–90 | 92–95 | 96–99 | 129–132 | 139–196 | 200–215 |
| 2 | 92–98 | 100–109 | 112–118 | 153–159 | 161–219 | 220–235 |
| 3 | 88–94 | 95–104 | 106–112 | 146–149 | 151–209 | 210–225 |
| 4 | 88–94 | 95–104 | 106–112 | 146–149 | 151–209 | 210–225 |
| 5 | 89–95 | 96–105 | 107–113 | 147–150 | 152–210 | 211–226 |
| 6 | 88–94 | 95–104 | 106–112 | 146–149 | 151–209 | 210–225 |
| 7 | 88–94 | 95–104 | 106–112 | 145–148 | 150–208 | 209–224 |

Group 1 marks the new-row broker step; amend and erase hooks are empty. Groups 2–7 assign the row FID, retrieve the cached record and set the corresponding broker step. Their amend hook additionally tests SQL%ROWCOUNT and falls back to DO_NEW if it is zero. No active UPDATE appears immediately before that test in the body; the implicit cursor value may depend on preceding or called SQL. Do not interpret this as proof of an update-or-insert implementation. Group 2's rejection hook initializes and iterates its rows but performs no explicit per-row rejection action. Other rejection hooks are empty. None of these bodies has active direct INSERT/UPDATE/DELETE on loan tables, explicit journal posting, COMMIT, ROLLBACK or SAVEPOINT. Effects of broker and logging calls remain external.

### 4.2.4 Transaction and per-row state

```mermaid
flowchart TD
  A["Detail JUSTDOIT"] --> B["INIT: load transaction rows"]
  B --> C["Validate each row and all rows"]
  C --> D{"VALIDATE request?"}
  D -->|Yes| E["Return"]
  D -->|No| F["Read persisted row state"]
  F --> G{"I / U / D"}
  G -->|I| H["DO_NEW"]
  G -->|U| I["DO_AMMEND"]
  G -->|D| J["DO_ERASE"]
  H --> K["After all rows: AFTER_TX"]
  I --> K
  J --> K
  K --> L["BOOK_NEW step for every loaded row"]
  L --> M["DOCUMENT and ENDPROCESS hooks"]
```

INIT loads by TX_FID from the corresponding SSV detail view, without an explicit STATE exclusion in that query; the view definition was not supplied. JUSTDOIT subsequently retrieves each row's STATE from the matching base log using its FID and assigns the package transaction argument. I/U/D dispatch is based on that value, not necessarily the original header transaction argument. If the base row query returns no result, the package variable is not reset in the loop; stale-state reuse is a test target. The searched CASE has no ELSE, so a value outside I/U/D requires verification of exception handling and valid row-state contracts. Multiple matching base rows would leave the last iterated value; uniqueness has not been independently established. Amendment/deletion flags are assigned but their conditional booking block is commented out. The active second loop calls BOOK_NEW for every loaded row, including deletion rows if they were loaded. This records a broker step, not a financial journal. There is no active call to BOOK_ERASE in JUSTDOIT. An explicit VALIDATE returns before state dispatch and the booking loop. Errors are logged, the transaction is marked erroneous and the exception is re-raised; the order and effects of external error handlers remain unverified.

SET_MULTI_ITEM derives an item suffix and calls the shared UI refresh with an unpopulated local field array; no group-specific business field transformation is present. The supplied item value is not used by the active body. On exception it finalizes JSON and logs the error, without an explicit re-raise. Verify shared response handling separately from transaction errors.

### 4.2.5 Integration with the main controller and APEX

| Group | Source-confirmed downstream use |
|---|---|
| 1 | A02 925–965: permanent plan snapshot/replacement from nondeleted persisted rows when feature enabled; 2185–2225: collection or persisted plan output by caller |
| 2 | A02 110–182: caller-specific projection; 1152–1168: tranche account input; 1212–1224: account creation iterates persisted detail without an explicit state exclusion; 2875–2891: APEX staged allocation |
| 3 | A01 24849–24975: current-loan collection fetch/upsert; A01 25093: collection apply; no dedicated group 3 consumption identified in A02 |
| 4 | A02 739–765: exact proposed-information row read by transaction when NEW_INFO enabled; A01 page 3 proposed-parameter upsert |
| 5 | A02 825–864: proposed floating-rate replacement; 1798 and 1849: caller-specific interval reads for generation |
| 6 | A02 866–918: proposed all/PEN stop replacement; 1815 and 1872: caller-specific plan inputs; 2556: staged WOFF stop |
| 7 | A02 1170–1193: nondeleted persisted tranche records passed to shared tranche service; 2896–2908: APEX staged tranche results |

Group 3's current-information snapshot and group 4's proposed terms have different responsibilities. Group 4's exact-row read does not establish that multiple or missing rows are impossible. Group 2's tranche account conversion and account-creation iteration need independent field/state reconciliation. A01 confirms separate collection routines for detail creation, fetch, upsert and application; it does not establish their internal row-state persistence rules. No direct calls from the main controller to the seven detail JUSTDOIT bodies are identified in A02. The transaction broker's invocation order, view filtering, approval authority and persistence mechanisms remain to be established in later substages. The next substage is collection management (4.3).


## Stage 4.3 — Header collection management

**Evidence:** A13, 675 physical lines, directly reopened; A01 page 3 processes (24921–25014, 25017–25063, 25079–25115, 25155–25205); A11 36–202 for targeted persistence cross-check. A16 is an inherited description of the supplied inline view; its exact original text was not retrieved in this session. No collection specification, seven detail collection bodies or runtime APEX session trace was supplied.

### 4.3.1 Routine inventory

| Routine | A13 lines | Responsibility |
|---|---:|---|
| GETVER | 6–9 | Return version marker |
| SET_COLL_NAME / GET_COLL_NAME | 10–20 | Set uppercase package collection context / return it |
| GET_COLL_META | 21–39 | Read stored checksum option and source predicate; missing metadata row returns NULL values |
| CREATE_COLL | 40–119 | Recreate from log view, save metadata and commit |
| DROP_COLL | 120–126 | Delete collection and commit |
| SET_SEQ_ID | 127–132 | Set APEX session sequence identifier using an autonomous transaction |
| INS | 133–189 | Add staged member and return sequence identifier |
| UPSERT | 190–277 | Select insert or update by visible collection sequence |
| UPDFK | 278–313 | Read matching members; local marker assignment only, no member update |
| UPD | 314–389 | Replace staged values; preserve original checksum and new-row marker |
| DEL | 390–412 | Remove new member or mark existing member deleted |
| QRY | 413–461 | Pipelined typed collection projection excluding deletion markers |
| APPLY_CHANGES | 462–570 | Dispatch persistence calls, delete collection, commit and optionally refresh |
| EDIT_TABLE_RPT | 572–665 | Parse first JSON row and dispatch upsert or deletion |
| EDIT_TABLE_FUNC | 668–672 | Empty hook |

There are 16 routine definitions (4 functions and 12 procedures). Visibility cannot be established without the specification. Mutable package collection name defaults to a different name from the page 3 explicit header collection; UPSERT and UPD set context before QRY. Test other callers that rely on default context.

### 4.3.2 Header mapping and original state

The CREATE_COLL query projects 21 business values followed by ORIGINAL_FLAG, CHECKED_FLAG and optional original checksum. The APEX native generated checksum is disabled for that query; the custom persistence checksum is stored in a character attribute instead.

| Slot | Field | Slot | Field |
|---|---|---|---|
| C001 | FID | C013 | HAS_SCHEDULE_UPD_TYPE |
| C002 | TX_FID | C014 | TRANCHE_TYPE |
| C003 | OPER_TYPE | C015 | TRANCHE_TERM |
| C004 | DOC_NO | C016 | INT_COM_AMOUNT |
| C005 | MEMORANDUM_ID | C017 | PYMT_BRANCH_NO |
| C006 | ALLOCATE_TYPE | C018 | PYMT_CUSTOMER_NO |
| C007 | SCHEDULE_UPD_TYPE | C019 | PYMT_ACCOUNT_NO |
| C008 | TRN_AMOUNT | C020 | TRANCHE_NO |
| C009 | COM_AMOUNT | C021 | IS_EOD_TRN |
| C010 | HAS_COM_SCHEDULE | C022 | ORIGINAL_FLAG |
| C011 | DESCRIPTION | C023 | CHECKED_FLAG |
| C012 | STATE | C024 | ORIGINAL_MD5 |

QRY explicitly converts numeric attributes with TO_NUMBER and returns 21 business values plus the sequence and two flags. C024 is not in the returned QRY record. It excludes C022='D' and includes NULL flags. A16 was previously documented with matching mapping and deletion-marker filtering, but no fresh exact-definition comparison is claimed. SEQ_ID is collection member identity, not database FID or TX_FID. STATE in C012 is passed to persistence; it must not be confused with ORIGINAL_FLAG in C022. CHECKED_FLAG is initialized and carried by the write routines; APPLY_CHANGES does not use it to decide whether to persist.

### 4.3.3 Create, edit and delete mechanics

CREATE_COLL deletes an existing named collection, then loads the header log view using a caller-supplied predicate and optional custom checksum. Loaded members have O/N original/checked markers. It creates or updates the GEN_COLL_META record with collection name, checksum option and predicate, then commits. The supplied page 3 process sets all eight collection names and initializes them with checksum enabled and a TX_FID predicate. The metadata row lookup does not explicitly handle multiple rows. Dynamic predicate provenance, duplicate metadata, session reuse and concurrent tabs are review targets; no raw predicate construction beyond the documented scope is published.

UPSERT chooses by SEQ_ID from QRY, not by business key: zero visible matches inserts, otherwise it updates and retains existing FID when none is passed. INS defaults ORIGINAL_FLAG=N and CHECKED_FLAG=N, enables the native member checksum and records the returned SEQ_ID through autonomous SET_SEQ_ID. UPD preserves C024 and converts a non-N original flag to U; new N rows stay N. A NULL flag remains NULL under the actual comparison. DEL physically removes an N member, otherwise sets C022=D. QRY then hides D members, while APPLY_CHANGES still reads them. Reusing a deleted sequence, NULL or unexpected markers, and passing inconsistent FID and sequence are QA boundaries.

| Marker at apply | Persistence action |
|---|---|
| N | INS_KRD2204_0 with 21 values |
| U | UPD_KRD2204_0 with 21 values plus original C024 checksum |
| D | DEL_KRD2204_0 with FID only |
| O / NULL / other | No matching action |

UPDFK reads the marker/checksum for matching rows and assigns a local U marker where applicable, but has no active member write; its value input is not applied. EDIT_TABLE_RPT processes the first JSON element only, takes TX_FID from session state, maps other attributes from parsed values, upserts for I/U and deletes otherwise. Unexpected/NULL STATE, invalid numeric conversion and multiple JSON records need caller-contract verification. EDIT_TABLE_FUNC has no active body logic.

### 4.3.4 Apply, refresh and transaction boundaries

```mermaid
flowchart TD
  A["Page 3 header collection"] --> B["APPLY_CHANGES reads all members"]
  B --> C{"Original marker"}
  C -->|N| D["Persistence insert"]
  C -->|U| E["Persistence update with original checksum"]
  C -->|D| F["Persistence delete"]
  C -->|Other| G["No persistence call"]
  D --> H["Delete collection"]
  E --> H
  F --> H
  G --> H
  H --> I["COMMIT"]
  I --> J{"Refresh enabled?"}
  J -->|Yes| K["Read metadata and recreate collection"]
  J -->|No| L["Return"]
```

The persistence update optionally compares the original checksum with current values; insert/update derive G_NEW_FID from the maximum FID in the transaction's log view. Delete receives FID only, not C024. Full persistence checksum and DML semantics are deferred to Stage 4.4. APPLY_CHANGES iterates without explicit ordering, clears the collection and commits before refreshing. No local exception handler or rollback is defined. CREATE_COLL and DROP_COLL also commit. SET_SEQ_ID has an autonomous transaction and its own commit. These four explicit commit statements span three normal routines and one autonomous routine; normal commits affect the calling transaction, not solely collection work. Consequently a successful header write followed by refresh or later detail failure may already have committed changes; verify the actual framework transaction scope. No runtime failure has been reproduced.

Refresh defaults to Y. It reloads metadata, uses a textual FID predicate check to select the replacement branch, and recreates the collection. L_OLD_FID is declared but not assigned in APPLY_CHANGES; its replacement expression therefore defaults to -1. The branch matching a space followed by FID sets PK from G_NEW_FID, whereas the alternative branch substitutes P_FKID (default NULL) and does not explicitly set PK. The page 3 header initialization uses a TX_FID predicate, not a standalone FID predicate; the header apply call omits P_FKID. Page 3 then reads PK into the master identifier passed to all detail applies. Confirm where PK actually gets populated for new and existing transactions, including any view trigger or framework state side effects. This is a source-level integration gap, not a confirmed missing-key defect. Text replacement and missing metadata require separate refresh tests.

### 4.3.5 APEX integration and evidence limits

Page 3 AFTER_SUBMIT sequence 20 upserts header and groups 3/4 for SAVE/CREATE. Sequence 30 marks header and detail deletion. Sequence 40 WriteDB for SAVE/DELETE/CREATE applies the header, reads PK into the master identifier, applies groups 1–7 with that identifier and then invokes TRN_BROKER.STARTTX. The local CREATE_D1 exception condition appears in WriteDB, but CREATE_D1 is not in the supplied process request list. BEFORE_HEADER collection creation runs for CREATE_MAIN, INIT, VIEW, RVIEW and RINIT; the INIT request also performs the broker lock check. Exact lock/trigger behavior is external. The header collection implementation is not evidence that detail collection bodies have identical mappings, markers, checksums or commit behavior. Obtain their current bodies/specifications or explicitly retain that boundary in the review package. No database statements were executed. Stage 4.4 examines the supplied A11/A12 header persistence contract.


## Stage 4.4 — Header persistence

**Evidence:** A11 (378 physical lines) and A12 (153 physical lines), both original December 11 files directly reopened; A13 40–119 and 462–570; A01 page 3 WriteDB and initialization. No log-view DDL, underlying table DDL, triggers, constraints, sequence definition, detail persistence packages or database execution trace was supplied. This substage reviews the header contract only.

### 4.4.1 Interface and routine inventory

A12 defines KRD2204_0_API_REC with 21 attributes and KRD2204_0_API_TAB as its PL/SQL collection type. Seven public declarations, counting the two GET overloads separately, have corresponding A11 definitions. The shared field order matches the 21 business attributes of the A13 collection mapping. A12's record types are explicit NUMBER/VARCHAR2 declarations; routine parameters are anchored to SSV_KRD2204_0_LOG column types, so exact deployed lengths and constraints cannot be established from the record definition alone. The body additionally declares its private version value and cursor GC_KRD2204_0 (A11 4–30), selecting the 21 attributes by FID.

| Routine | A12 specification | A11 body | Contract |
|---|---:|---:|---|
| GETVER | 27 | 31–34 | Return version marker |
| INS_KRD2204_0 | 29–50 | 36–108 | Write all 21 header attributes |
| UPD_KRD2204_0 | 52–74 | 110–196 | Update 20 non-FID attributes, optional original checksum |
| DEL_KRD2204_0 | 76–77 | 197–202 | Delete by FID |
| BUILD_KRD2204_0_MD5 | 79–102 | 204–252 | Return digest of serialized header fields |
| GET_KRD2204_0 | 104–126 | 254–303 | Read 20 output attributes for input FID |
| GET_KRD2204_0 (digest overload) | 128–151 | 305–376 | Same read plus computed checksum output |

All seven are public PL/SQL declarations, not evidence of end-user execution permission. There is no dedicated approval, financial posting or product-specific business rule in this package.

### 4.4.2 CRUD contract

| Action | Source-observed behavior | Boundary |
|---|---|---|
| Insert | Explicit insert of all 21 parameters into SSV_KRD2204_0_LOG; then resolve transaction-related FID context | Key generation and default handling depend on the view/base schema |
| Update | Optional checksum comparison followed by full assignment of the 20 non-FID attributes for the selected FID | Not a sparse field patch; omitted optional values default to NULL |
| Delete | Issue DELETE against the same view for the selected FID | Logical versus physical deletion and allowed states depend on view/trigger/framework behavior |
| Read | Cursor loop assigns OUT values; digest overload computes the digest from the read row | Missing-row and duplicate-row outcomes require schema/cardinality verification |

The read cursor has no explicit state predicate. Any view-level filtering remains unknown. GET does not use SELECT INTO and has no explicit not-found exception or row-count result; the OUT parameters are not assigned by the loop when no row matches. With multiple matches the assignments repeat and the final iterated row determines the outputs, without a defined order. FID uniqueness must be established by DDL, not assumed from its name. Update/delete do not explicitly assert affected-row count. Database-side constraints, triggers, and authorization must be reviewed separately. The insert supplies FID as an input rather than obtaining it from a sequence in this body. No raw values, source SQL or credentials are published.

### 4.4.3 Optimistic concurrency and checksum lifecycle

A13 CREATE_COLL optionally generates the original digest with A11 BUILD_KRD2204_0_MD5 and retains it in C024. Page 3 initializes the header collection with checksum enabled. A13 UPD preserves the original C024, while APPLY_CHANGES supplies it to the update routine. A11 reads the current header via its cursor and rebuilds the digest when original checksum is supplied. A matching checksum permits the update; a mismatch raises the application error at A11 194. This is an optional optimistic-concurrency comparison, not proof of atomic locking or authorization. The comparison read and write are distinct statements; no explicit row lock appears in A11. The outer lock and view contracts must be reviewed before certifying lost-update prevention. The delete path has no corresponding digest argument. Keep detailed concurrency test cases and diagnostic implementation review in authorized internal QA rather than treating the public document as a security assessment.

The digest function serializes all 21 attributes in fixed order with a configurable separator (default vertical bar), including a trailing separator, and uses the legacy Oracle MD5 toolkit with RAW conversion and a VARCHAR2 return. It relies on implicit string conversion for numeric inputs and does not define a canonical numeric format or explicit escaping. Session numeric settings, null/empty values, delimiter-containing text, input-size limits and consistent serialization across callers are QA targets. It is a change-detection checksum, not encryption, a password hash, a digital signature or a substitute for access control. The GET overload recomputes the checksum from the values fetched by its cursor. The collection's native member checksum and this custom original checksum are different mechanisms.

### 4.4.4 Identity and transaction ownership

Both insert (A11 104–107) and successful update (189–192) query the maximum FID in the log view for the supplied TX_FID, using -1 when no qualifying row exists, and store the result in APEX_KRD2204_0_COLL_P.G_NEW_FID. This is a transaction-scoped lookup, not a sequence generator or a DML RETURNING clause; it is not guaranteed by this code alone to identify the row just written when multiple rows exist. Delete does not refresh that package value. The A13 refresh branch may use G_NEW_FID to populate PK; A01 subsequently passes the master PK to the detail applies. A full key-generation and master/detail linkage proof requires the view/trigger and broker context. SEQ_ID, FID and TX_FID remain distinct identities.

A11 contains no explicit COMMIT, ROLLBACK, SAVEPOINT, autonomous transaction declaration, or local exception handler. DML and conversion errors propagate to the caller; the checksum mismatch is an explicit application error. This does not imply that all called database objects are side-effect-free. A13 explicitly commits during header collection apply and refresh, as documented in Stage 4.3. Persistence success, collection save, approval and posting are separate events. No database DML was executed for this review.

### 4.4.5 Integration trace and remaining evidence

| Collection event | Persistence call | Input/output relationship |
|---|---|---|
| CREATE_COLL | BUILD_KRD2204_0_MD5 (when enabled) | Original header checksum stored in C024 |
| APPLY_CHANGES N | INS_KRD2204_0 | 21 staged header fields, G_NEW_FID context |
| APPLY_CHANGES U | UPD_KRD2204_0 | 21 staged header fields + original checksum, G_NEW_FID context |
| APPLY_CHANGES D | DEL_KRD2204_0 | FID |
| Refresh | CREATE_COLL reload | Current view projection and renewed checksum |

The supplied A13 header implementation does not directly use either GET overload; their independent caller inventory remains open. The seven detail collection/controller paths do not establish the seven detail persistence implementations. Stage 4.5 will consolidate the observed APEX-to-broker lifecycle and distinguish validation, saving, approval, posting, erasure and commit boundaries. Actual runtime concurrency and financial outcomes remain unverified.


## Stage 4.5 — Transaction lifecycle

**Evidence:** A01 (full application export, directly reopened), A02 (main body, directly reopened), A03 and A04–A13 (previously reconciled interface/controller/persistence review), A14/A15/A28 (previous configuration review). A01 and A02 establish the page and controller boundaries, not the internal TRN_BROKER dispatch chain. No broker source, approved workflow-state matrix or execution trace was supplied.

### 4.5.1 Report and transaction entry

Page 2's report (A01 21260–21300) reads header and MAIN account detail for the current logical business date, with an outer join by header FID/detail FK. Multiple matching details can affect report cardinality; the view and keys remain unverified. The detail link (21351) passes PK, TX_FID and the report's INIT request to page 3. The add control (21691–21701) redirects to page 3 with CREATE_MAIN. The report exposes transaction and workflow state information; it is not evidence of a complete approval mechanism. The logical date is obtained through the application framework rather than the client calendar.

### 4.5.2 Page 3 request and process matrix

| Request / event | Export-observed behavior | Evidence (A01) |
|---|---|---|
| CREATE_MAIN | Initialize application/form context, clear PK and sequence, obtain a transaction identifier, create eight collections | 25130–25211 |
| INIT | Initialize context, set existing-row sequence, obtain transaction identifier if missing, create collections, request amendment/erasure lock, perform record check | 25130–25263 |
| VIEW / RVIEW / RINIT | Same configured initialization and collection processes; record check; no INIT-only lock process in this declaration | 25130–25263 |
| CREATE / SAVE | Header and groups 3/4 UPSERT, WriteDB, normal redirect to page 2 | 24919–25008, 25071–25119, 23372–23382 |
| DELETE | Stage deletion of header and seven detail groups, WriteDB, delete-button cache reset, normal page 2 redirect | 25014–25130, 23372–23382 |
| CANCEL | A request-conditioned detail deletion-marking process exists, but the visible Cancel button redirects to page 2 without an explicit CANCEL request | 23303–23314, 25014–25065 |
| CREATE_D2 | After-processing branch to page 4 with transaction and allocation context | 23364–23371 |

The exact framework semantics of RVIEW/RINIT and the origin of CREATE_D2 are not established solely by the declared branches. CREATE_D1 appears in a local WriteDB guard but is not in its declared request list. The export's button conditions distinguish create, amend, delete and read-only contexts through broker predicates (23287–23361). These conditions describe intended presentation; independent server authorization must be established. Page 3 EDIT_KONTROL checks the selected record and sets view mode for the delete-only context. The implementation of the associated framework checks and their runtime enforcement are not supplied. No internal authorization predicates or sensitive identifiers are reproduced here.

### 4.5.3 Page processing and form submission

| Phase | Sequence | Observed process |
|---|---:|---|
| BEFORE_HEADER | 1 | Create New Tx: initialize application context, FORM_REQUEST and TX_FID |
| BEFORE_HEADER | 10 | Create Collection: header plus groups 1–7 |
| BEFORE_HEADER | 20 | Lock Record: INIT only |
| BEFORE_HEADER | 110 | EDIT_KONTROL: VIEW/RVIEW/INIT/RINIT |
| AFTER_HEADER | 10 | Native form fetch from header collection view using PK/FID |
| AFTER_HEADER | 20 | Read group 3 current information |
| AFTER_HEADER | 30 | Read group 4 proposed information |
| AFTER_SUBMIT | 20 | Update: CREATE/SAVE stage header plus groups 3/4 |
| AFTER_SUBMIT | 30 | Delete: DELETE/CANCEL stage deletion |
| AFTER_SUBMIT | 40 | WriteDB: CREATE/SAVE/DELETE persist all groups and call broker |
| AFTER_SUBMIT | 100 | Clear page cache on configured delete button |
| AFTER_PROCESSING | 1 / 11 | Branch for CREATE_D2 / normal CREATE,SAVE,DELETE |

A01 21784–21809: CREATE/SAVE invoke the page confirmation helper, which attempts to finish active editable-report rows, checks the client validation list and requests confirmation before calling AJAXSubmit. Completion and order of asynchronous client edits, error handling and the shared AJAXSubmit implementation require runtime review; the dialog is not an approval decision. CREATE_SCHE is a dynamic-action button, not a final submission. The Stage 2 field/LOV trace establishes the server-side dynamic processing boundary. No external client library was audited in this substage.

### 4.5.4 Save-to-broker handoff

A01 25071–25119 establishes this sequence for WriteDB: enqueue relevant header identifiers, apply header collection, obtain PK into P3_FID/master context, apply detail groups 1 through 7 with that master context, then invoke TRN_BROKER.STARTTX. The header's explicit commit (A13, Stage 4.3) is before later detail applies. Actual overall save atomicity and error recovery are not established. The implementation of the detail collection/persistence routines is still missing. Normal successful processing branches to the report; that redirect is not proof of accounting completion. The broker call in the page is distinct from KRD2204_0_API.STARTTX, which registers a header view (A02 595–602); the intervening dispatch is not inferred from similarly named methods.

### 4.5.5 Independent controller execution contract

| Boundary | Source-confirmed behavior (A02) |
|---|---|
| STARTTX | Register header log view with broker (595–602) |
| INIT | Load header/group 2 persisted data; initialize loan and summary context (604–640) |
| JUSTDOIT: VALIDATE | Validate headers, conditionally prepare journal data, invoke form-close documents, return (1338–1359) |
| JUSTDOIT: other request | Run two application/booking/erasure passes according to transaction argument and operation type (1360–1420) |
| History and post-processing | Create loan history, applicable overdue correction and after-transaction documents (1421–1457) |
| ENDPROCESS | Set broker state DELETED for deletion or CLOSED otherwise (1329–1336) |

See [Stage 4.1](#stage-41-main-controller) for the full two-pass sequence, errors and caller distinctions, and [Stage 4.2](#stage-42-detail-controllers) for independent detail-controller hooks. VALIDATE is not side-effect-free. CLOSED is a reported broker state, not proof that a durable database commit has occurred; nor does it always mean a loan contract is closed. The source does not establish when the broker invokes these entry points, which approvals are required, whether every operation uses the same process, or the final transaction owner. APEX button confirmation and financial approval are separate concepts.

### 4.5.6 Manual allocation and cancellation

A01 25265–25702: page 4 reads group 2 collection rows in configured payment-order sequence, presents manual allocation data, and uses a SAVE control labelled Close. The SET_ALL action changes a page item; its downstream processing depends on framework behavior. The declared SAVE/CLOSE branch targets page 30 with CREATE_D2 (despite a different descriptive branch name). Page 30 invokes a report-refresh helper and contains shared parent report refresh logic (26120–26184). This is an auxiliary UI path, not an independently verified persistence or posting path. The exact runtime route and calculation effects must be tested.

A01 21727–21755 declares page 2 lock release for CANCEL, followed by unconditional clearing of transaction/form context. The page 3 visible Cancel button's URL does not explicitly carry that request; the actual release path requires framework/runtime evidence. Page 3's DELETE/CANCEL staging condition does not make a navigation-only cancellation a database erasure. Do not infer release, rollback or completed deletion from the button label alone.

### 4.5.7 Evidence boundary for internal review

To complete the workflow contract, the remaining evidence is an authorized broker dispatch/approval trace or relevant workflow source, the approved role/state transition matrix, detail collection/persistence contracts, view/trigger and lock behavior, and a representative synthetic transaction trace covering successful and failed validation, save, approval, application, deletion and cancellation. Exact workflow policies and accounting effects should be confirmed with internal owners before sign-off. No runtime tests or database mutations were performed. Stage 4.6 will map shared APIs and their responsibility boundaries; it will not presume that unavailable implementations have been reviewed.


## Stage 4.6 — Shared API integration

**Evidence:** A02 (2,976 lines), A20 (1,043 lines), A22 (3,155 lines) directly reopened; A01/A04–A13 integration from prior substages. The register is scoped to active qualified references in the main controller, with commented code excluded; it is not a transitive dependency graph. Type and package-state references are distinguished from callable routines. Existing central API documentation anchors were checked; the current shared LOAN_API/LOAN_TRANCHE_API bodies were not supplied as new December 11 evidence. A20/A22 are directly reviewed only for relevant paths. Do not equate a confirmed call site with verified downstream execution.

### 4.6.1 Loan service — 27 distinct callable method references

| Shared method(s) | A02 representative lines | Responsibility at the 2204 call site / central reference |
|---|---|---|
| GET_LOAN_AMOUNT | 2576 | Initialize applicable header amount; [loan amount](../../loan-api/api-reference.md#get-loan-amount) |
| GET_AMOUNT_BY_RANGE | 2781 | Conditional tranche interest-commission input; [range calculation](../../loan-api/api-reference.md#get-amount-by-range) |
| GENERATE_ALLOCATED_PAYMENT_LIST | 2790–2801 | Ordinary allocation; returns account-detail list and schedule indication; [allocation](../../loan-api/api-reference.md#generate-allocated-payment-list) |
| CREATE_SCHEDULE | 2007–2030 | Generate schedule from caller-dependent dates, amounts, rates, periods and interval records; [schedule](../../loan-api/api-reference.md#create-schedule) |
| GET_GRACE_INFO / GET_PYM_STARTDATE / GET_ANNUITY_AMOUNT | 1948–1953, 1908–1924, 1886 | Grace configuration, next payment dates and annuity values; [grace](../../loan-api/api-reference.md#get-grace-info), [payment date](../../loan-api/api-reference.md#get-pym-startdate), [annuity](../../loan-api/api-reference.md#get-annuity-amount) |
| GET_PLAN_ERROR / DO_PLAN_CONTROL | 2346, 1293 | Separate plan diagnostic and configured post-booking plan control; [diagnostic](../../loan-api/api-reference.md#get-plan-error), [plan control](../../loan-api/api-reference.md#do-plan-control) |
| GET_STOP_RATIO_INFO / GET_FLOW_RATIO_INFO | 432–433, 1864, 1882 | Read stop and floating-rate information; [stops](../../loan-api/api-reference.md#get-stop-ratio-info), [floating rates](../../loan-api/api-reference.md#get-flow-ratio-info) |
| GET_ACC_TYPE_BY_STATUS | 445, 1517, 1598 | Resolve plan account types according to loan status; [status mapping](../../loan-api/api-reference.md#get-acc-type-by-status) |
| GET_COMMISSION_SCHEDULE / DO_COM_SCHEDULE_ALLIGNMENT | 996, 1056 | Applicable commission schedule calculation and closure alignment; [schedule](../../loan-api/api-reference.md#get-commission-schedule), [alignment](../../loan-api/api-reference.md#do-com-schedule-allignment) |
| CREATE_ACCOUNT / CHANGE_ACCOUNT_STATUS | 1217–1230, 1040, 1257 | Account creation or opening/closing requests; [creation](../../loan-api/api-reference.md#create-account), [status](../../loan-api/api-reference.md#change-account-status) |
| EVALUATE_LIMIT_AMOUNT | 1369–1370 | Decrease-limit pre-evaluation; [limit](../../loan-api/api-reference.md#evaluate-limit-amount) |
| GET_GL_VALUE | 2598, 2610 | Resolve configured GL value during UI initialization; [GL value](../../loan-api/api-reference.md#get-gl-value) |
| CREATE_JOURNAL_ENTRIES | 1351–1353, 1282–1284 | Separate CREATE and POST requests under applicable accounting context; [journal service](../../loan-api/api-reference.md#create-journal-entries) |
| CLEAR_ADDTIONAL_DATA / ADD_COLUMN_UPDATE / TABLE_LOG_OPERATION | 754, 770, 844, 920, 1089 | Clear shared staged changes, queue column updates and snapshot affected tables; [clear](../../loan-api/api-reference.md#clear-addtional-data), [column update](../../loan-api/api-reference.md#add-column-update-1), [table log](../../loan-api/api-reference.md#table-log-operation) |
| ADD_ADDITIONAL_INFO / GET_ADDITIONAL_INFO | 238, 242, 1236 | Additional-operation context and created-account metadata; [add](../../loan-api/api-reference.md#add-additional-info-1), [get](../../loan-api/api-reference.md#get-additional-info) |
| FINALIZE_ADDTIONAL_PROCESS / REVERSE_UPDATE | 1242, 1261 | Apply shared staged changes / delegate reversal; [finalize](../../loan-api/api-reference.md#finalize-addtional-process), [reverse](../../loan-api/api-reference.md#reverse-update) |
| CREATE_LOAN_HISTORY | 1410–1415 | Record operation history after main processing passes; [history](../../loan-api/api-reference.md#create-loan-history) |

The 27 distinct routine names exclude G_LOAN_ACCOUNTS_TAB, G_LOAN_ACCOUNTS_REC_TYPE and ADD_INFO_TAB type references. Exact overload resolution requires the actual deployed shared specification. At the UI allocation call, the nonallocated-amount feature can substitute zero for the entered amount. The ordinary plan diagnostic call is inside an inactive conditional control, as recorded in Stage 2; its presence in active PL/SQL text does not establish reachability. CREATE_JOURNAL_ENTRIES receives separate preparation and posting modes, not a single atomic journal action. The current controller call sites do not demonstrate final posting or reversal success.

### 4.6.2 Tranche service — four callable method references

| Method | A02 lines | Call contract / central reference |
|---|---|---|
| CREATE_TRANCHE | 1016–1022 | Applicable tranche creation: document, type, term, amount, interest amount, transaction and date; [create tranche](../../loan-tranche-api/api-reference.md#create-tranche) |
| DO_TRANCHE_OPERATION | 2761–2770 | ALLOCATE mode from form event with account and tranche data; [tranche operation](../../loan-tranche-api/api-reference.md#do-tranche-operation) |
| DO_TRANCHE_OPERATION | 1183–1193 | PAYMENT mode from persisted operation detail with schedule parameters; same central reference |
| DO_DELETE_OPERATION | 1253 | Delegate tranche-related deletion by transaction identity; [delete](../../loan-tranche-api/api-reference.md#do-delete-operation) |
| OVD_AMOUNT_CORRECTION | 1425–1427 | Applicable APEX/SS insert/update post-processing; [overdue correction](../../loan-tranche-api/api-reference.md#ovd-amount-correction) |

The four names are five observed call sites. G_LOAN_TRANCHE_TAB and G_LOAN_TRANCHE_REC_TYPE are separate type references. ALLOCATE and PAYMENT modes must be distinguished even when the operation code is identical; the first is used to prepare UI allocation, the second during controller application. Their internal transaction effects require shared source and runtime evidence. The controller explicitly preserves/restores broker context around limit evaluation and overdue correction, including exception paths; effective context isolation remains an integration test. Not every operation on a tranche-enabled loan uses DO_TRANCHE_OPERATION; see individual Stage 3 profiles.

### 4.6.3 Directly reviewed report and LOV service contracts

| Service | Main-controller reference | Directly reopened implementation |
|---|---|---|
| LOAN_REPORT_API.GET_LOAN_LOV_QUERY | A02 657 | A20 152 onward: pipelined operation-specific document lookup, including view-state treatment and error-row behavior; see Stage 2 |
| LOAN_REPORT_API.IS_FEATURE_ACTIVE | A02 759 and subsequent feature gates | A20 40 onward: reads configured feature condition, recognizes literal values or evaluates dynamic condition; returns FALSE on lookup/evaluation error |
| LOAN_REPORT_API.GET_SCHEDULE_INFO | A02 1484, 1889 | A20 259 onward: schedule type, editability, grace and dynamic-period capabilities |
| GLBL_LOV.INIT_JSON / CHANGE_UI_FIELDS / FINAL_JSON | A02 2293–2294, 2961–2972 | A22 104, 390, 2437: controller response wrappers and field-condition processing; private dispatcher owns response lifecycle |
| GLBL_LOV.TRIGGER_ITEM / GET_REGION_ID | A02 2594, 2657–2701, 2736 | Framework trigger/region context consumed by conditional field event paths |
| GLBL_LOV.PERF_DYN_ACT / SET_MULTI_ITEMS | A01/A22 | A22 1484 onward: configured controller callback and render; A22 1982 onward, specifically 2027: 2204 document lookup integration with A20 |

The combined-feature evaluator's exact ordering and error semantics are already documented in Stage 2. The report API supplies business conditions and document eligibility, not independent transaction approval. The LOV framework supplies dynamic UI behavior, not proof of server authorization. The operation list configuration remains the A28 snapshot. No raw framework predicates, environment identities or executable configuration are reproduced.

### 4.6.4 Framework and auxiliary service boundary

| Service | Observed responsibility in A02 | Evidence status |
|---|---|---|
| TRN_BROKER | Register, initialize workflow context, summary details, processing steps, state and error reporting; 597–625, 733, 1273, 1305, 1332–1334, 1450 | Call sites confirmed; broker implementation and approval dispatch not supplied |
| GLBL_REPORT.PRINT_FORM_DOCUMENTS | 1326: form-close and after-transaction documents through local DOCUMENT wrapper | Call confirmed; document definitions, actual generation and error contract not reviewed |
| APP_CONTEXT_API | 1280, 1350: accounting context controls journal calls | Call confirmed; context origin and authorized configuration not reviewed |
| PA_API# | 1314: delegated journal erasure in applicable state | Call confirmed; actual erasure, reversal and commit contract not reviewed |
| GLBL / GLBL_CCY / GLBL_FAIZ / GLBL_HESAP | Logical date/time, currency rate, day-count basis, account-currency resolution | Call sites confirmed; implementation and financial correctness unverified |
| GLBL_FWK / GLBL_NAME / GLBL_TRANSACTION | Framework identity and display values, transaction/workflow types | References confirmed; authorization and type definitions external |

The module also contains central LOAN_CATEGORY_API documentation, but no active direct LOAN_CATEGORY_API call was identified in A02. Its potential upstream/downstream relationship is not established by shared business terminology alone. The WOFF category-table effects are described at their actual controller call sites in Stage 3.6. Do not add an unsupported dependency edge.

### 4.6.5 Integration boundary map and conclusion

```mermaid
flowchart TD
  UI["APEX field events"] --> LOV["GLBL_LOV dispatcher"]
  LOV --> C["KRD2204_0_API"]
  C --> R["LOAN_REPORT_API: feature / eligibility"]
  C --> L["LOAN_API: ordinary plan / allocation / account / journal / history"]
  C --> T["LOAN_TRANCHE_API: allocate / apply / delete / overdue"]
  C --> B["TRN_BROKER: context and state"]
  C --> D["GLBL_REPORT: documents"]
  C --> X["Auxiliary accounting and calculation services"]
  L -.-> Y["External implementation and runtime verification"]
  T -.-> Y
  B -.-> Y
```

Solid edges identify source-observed integration, not a universal execution sequence. Stage 4 is complete for the supplied-source static scope. The external broker workflow, detail collection and persistence packages, underlying view/trigger/temporary-table definitions, current shared package contracts and approved runtime/business evidence remain open. Stage 5 will deepen accounting and plan/error/QA review, keeping observed configuration, inferred business meaning and actual executed outcomes separate.


## Stage 5.1 — Accounting and voucher architecture

**Evidence:** A02 1265–1322 and 1338–1457 (directly reopened); A15 and A23 (original semicolon-delimited extracts parsed in full, respecting quoted multiline fields). A24/A26/A28 are inherited reconciled evidence. Central [create_journal_entries](../../loan-api/api-reference.md#create-journal-entries), [get_voucher_data_from_query](../../loan-api/api-reference.md#get-voucher-data-from-query) and [do_journal_entry](../../loan-api/api-reference.md#do-journal-entry) references were reopened; current shared package bodies were not re-audited. The review is static, not an executed voucher query or ledger reconciliation.

### 5.1.1 Catalog and template coverage

| Operation | Query result type | Template rows | Operation/group pairs | Rows with requirement | Rows with sequence | Rows with both local amounts |
|---|---|---:|---:|---:|---:|---:|
| TRANCHE | SINGLE_ROW | 4 | 1 | 2 | 0 | 3 |
| PAYMENT | MULTI_ROW | 15 | 15 | 0 | 0 | 0 |
| CLOSE | MULTI_ROW | 14 | 14 | 0 | 0 | 0 |
| INCREASE_LIMIT | SINGLE_ROW | 1 | 1 | 1 | 0 | 0 |
| DECREASE_LIMIT | SINGLE_ROW | 1 | 1 | 1 | 0 | 0 |
| WOFF | MULTI_ROW | 26 | 13 | 0 | 0 | 26 |
| UN_WOFF | MULTI_ROW | 24 | 12 | 0 | 0 | 12 |
| WOFF_PAYMENT | MULTI_ROW | 39 | 13 | 0 | 39 | 13 |
| LEGAL_PROC | SINGLE_ROW | 1 | 1 | 0 | 0 | 1 |
| LP_PAYMENT | MULTI_ROW | 4 | 2 | 0 | 0 | 0 |
| DISBURSE_LOAN | SINGLE_ROW | 0 | 0 | 0 | 0 | 0 |
| Total | 5 single-row / 6 multi-row definitions | 129 | 73 | 4 | 39 | 55 |

All 129 template identifiers are unique; there are 29 distinct group names across operations, but 73 distinct operation/group pairs. Pair multiplicities are 33 single-template groups, 25 two-template groups, 14 three-template groups and one four-template group (33+50+42+4=129). There are no template rows for operation codes outside the A15 query-backed catalog in this extract. A15 has 27 rows, 11 populated voucher queries (five SINGLE_ROW and six MULTI_ROW), and 16 without a query. A26 confirms that the missing DISBURSE_LOAN mapping also returned no rows in the maintainer's follow-up query. A28 identifies all ten template-backed operation codes as valid application-list candidates; neither visibility nor templates establish successful execution. WOFF, UN_WOFF and WOFF_PAYMENT together account for 89 of 129 templates (69.0%). These are counts of configuration rows, not actual journal entries or transactions.

### 5.1.2 Debit/credit role and amount reconciliation

A23 has populated debit/credit account coordinates, nominal amount and description mappings for all 129 templates. Both local-currency amount mappings are populated for 55 templates and neither is populated for 74; no one-sided local-amount mapping occurs in this extract. Forty templates use different nominal amount source names on the debit and credit sides (12 WOFF, 12 UN_WOFF, 13 WOFF_PAYMENT and 3 LP_PAYMENT); the other 89 use matching source names. This does not establish an actual amount imbalance: foreign-currency amounts, explicit local amounts and account-specific conversion require separate reconciliation. The supplied customer-type, period and product mapping columns on both sides are empty for all templates; downstream defaults and resolved values remain unverified.

| Operation | Derived template role pattern |
|---|---|
| TRANCHE | Four roles in one group: disbursement, limit-related movement, interest-related movement and commission movement; two templates carry explicit conditions |
| PAYMENT | 15 one-template groups, funding-to-loan direction |
| CLOSE | 13 funding-to-loan directions and one opposite limit-related direction |
| INCREASE_LIMIT / DECREASE_LIMIT | One conditional template each, opposite limit/counter-account directions |
| WOFF | 13 groups, two roles per group: reserve/normal-account and written-off/counter-account |
| UN_WOFF | 12 groups, two roles per group: normal/reserve and counter/written-off-account |
| WOFF_PAYMENT | 13 groups, three roles per group: counter/written-off, normal/reserve and funding/normal settlement |
| LEGAL_PROC | One legal-principal/counter-account role |
| LP_PAYMENT | One ordinary legal group (one template) and one written-off legal group (three templates) |

The four explicit requirements belong to TRANCHE (two) and the two limit operations (one each). All 39 explicit sequence values occur in WOFF_PAYMENT. Repeated sequence values across distinct groups do not establish a global posting order; the central documentation describes ordering templates within a returned group. For the remaining 90 templates no sequence value is supplied. Actual returned group order, requirement outcomes and account/currency values have not been executed. No raw mapping expression, account coordinate or requirement text is included here.

### 5.1.3 Journal service pipeline and evidence distinction

```mermaid
flowchart TD
  A["Operation metadata: query and result type"] --> B["Query result: one group record per row"]
  B --> C["Match operation and group templates"]
  C --> D["Map debit/credit fields and evaluate conditions"]
  D --> E["Build journal-entry collection"]
  E --> F["Shared journal staging and currency calculation"]
  F --> G["Journal creation"]
  G --> H{"Mode"}
  H -->|CREATE| I["Prepared journal"]
  H -->|POST| J["Conditional posting service"]
```

This pipeline is based on the existing central API references, not a new execution trace. The query parser returns one group record for each fetched row; it does not necessarily aggregate duplicate group codes. SINGLE_ROW expects one row; MULTI_ROW permits multiple grouped rows. The wrapper resolves templates by exact operation/group and maps returned column names to debit/credit fields. A condition can suppress a template even when a query and mapping exist. The inherited journal service describes separate staging, currency conversion, journal creation and conditional posting, with additional expense-linked processing. Its current implementation, defaults, accounting error contract and transaction scope require authorized verification. The source extract alone cannot establish generated journal cardinality, actual exchange rates, resulting account balances or regulatory correctness.

### 5.1.4 Direct controller accounting boundaries

| Main-controller path | Directly observed call boundary |
|---|---|
| JUSTDOIT VALIDATE (A02 1343–1359) | Initialize and validate all loaded headers; under applicable accounting context call CREATE_JOURNAL_ENTRIES in CREATE mode using first header's operation code; invoke collateral journal helper and form-close documents; return |
| Ordinary insert/update (A02 1361–1405) | Apply business changes in first pass; invoke BOOK_NEW in second pass |
| CLOSE / DEL_FROM_NPL (A02 1393–1399) | Invoke BOOK_NEW before DO_NEW closure changes |
| BOOK_NEW (A02 1265–1296) | Count journal lines by transaction; call POST mode only with existing lines and applicable accounting context; run configured plan control for APEX/SS separately |
| BOOK_ERASE (A02 1298–1322) | Conditional delegation of journal erasure according to broker state and existing journal entries; detailed reversal review deferred to 5.3 |
| Final processing (A02 1408–1457) | History, applicable overdue correction, documents and state update; error reporting path |

CREATE and POST are separate calls, not a single atomic accounting operation. The inherited wrapper description indicates that POST can construct the entry collection again; therefore do not assume prepared entries are simply posted unchanged. Repeated execution, operation identity when multiple headers exist, skipped accounting context, missing prepared lines, plan-control ordering and actual posting error propagation need internal runtime tests. No explicit COMMIT appears in the main controller; Stage 4 identified separate header collection commits. Neither normal completion nor CLOSED status is sufficient evidence of successful accounting. Do not infer that a missing journal proves the operation has no accounting effect.

### 5.1.5 Review exceptions and analyst evidence

| Observation | Required decision / evidence |
|---|---|
| DISBURSE_LOAN query but no supplied template | Confirm authorized initial disbursement accounting path |
| Local account-type absence reported in A26 | Reconcile retained penalty-interest-related templates with deployed product/account availability |
| WOFF/UN_WOFF group asymmetry | Verify legal-principal restoration policy and separate legal debt paths |
| Limit queries project zero journal amount | Reconcile limit evaluation and actual ledger movement, not only header amount |
| Conditional rows and local-currency mappings | Approve product-specific applicability and nominal/local amount interpretation |
| Posting and lifecycle | Obtain a synthetic transaction trace from prepared journal through posted ledger, history and final state |

Accounting/business owners should approve the expected debit and credit roles, nominal/local amounts, exchange-rate date/basis, plan and contract effects, and any required reversals for each supported operation. Keep actual GL matrix, internal account identifiers and detailed posting traces in the authorized internal review environment. No accounting queries or postings were executed in this documentation session. Stage 5.2 will consolidate the payment-plan change paths and invariants.


## Stage 5.2 — Payment plan changes

**Evidence:** A02 272–581, 916–965, 1142–1209, 1288–1295, 1459–2274, 2820–2934; A14 schedule field metadata; A15 all 27 rows; relevant A01 item declarations. These original December 11 files were reopened directly. A24/A28 account-type and application-list reconciliation is inherited from earlier review. Central [create_schedule](../../loan-api/api-reference.md#create-schedule), [do_plan_control](../../loan-api/api-reference.md#do-plan-control) and [tranche operation](../../loan-tranche-api/api-reference.md#do-tranche-operation) are references, not newly audited shared package implementations. No calculation or database transaction was executed.

### 5.2.1 Complete operation-to-plan matrix

The ordinary feature column denotes the supplied A15 KRD2204_1 definition, not an actual evaluated result. All 11 present definitions are conditional on the loan's no-tranche-information flag. The plan-control column is independent and BOOK_NEW checks it for APEX/SS callers. In the table, a latent branch is code present inside a feature gate that is not enabled by the supplied operation row. Tranche route denotes application dispatch in A02, not proof that the shared service successfully executes the operation. External/partial paths remain unverified.

| Operation | Ordinary feature | Ordinary-plan path | Tranche application boundary | PLAN_CONTROL |
|---|---|---|---|---|
| DISBURSE_LOAN | Absent | No dedicated path established | Upstream unverified | Y |
| TRANCHE | Conditional | Copy/align; generate if existing maturity not past; logical-date adjustment if past | CREATE_TRANCHE | Y |
| CREATE_ACCOUNT | Absent | No ordinary rewrite established | Allowed, no tranche payment call | Y |
| PAYMENT | Conditional | Copy/align; type 1/2 generate, 3/4 recalculate interest | PAYMENT service | Y |
| AUTO_PAYMENT | Absent | Indirect through resolved repayment codes, inherited API reference | Upstream unverified | Y |
| WOFF_PAYMENT | Conditional | Copy/align; type 1/2 generate, 3/4 recalculate interest | PAYMENT service | Y |
| LP_PAYMENT | Absent | Latent copy/align and repayment update branches | PAYMENT service | N |
| CLOSE | Absent | Latent copy/align and balance-closure branch | PAYMENT service | N |
| INCREASE_LIMIT | Absent | Limit metadata, not ordinary plan | Allowed, no tranche payment call | N |
| DECREASE_LIMIT | Absent | Limit evaluation/metadata, not ordinary plan | Allowed, no tranche payment call | N |
| CLOSE_LIMIT | Absent | No dedicated path established | Not listed as supported | Y |
| UPD_SCHEDULE | Conditional | Copy/align and generation, maturity-gated | Ordinary selection; not listed in tranche application | Y |
| CHANGE_END_DATE | Conditional | Copy/align and generation, maturity-gated | Ordinary selection; not listed in tranche application | Y |
| REST | Conditional | Generation without initial ordinary copy, maturity-gated | Ordinary selection; not listed in tranche application | Y |
| PROLONGATION | Absent | Partial amount initialization only | Not listed as supported | Y |
| CAPITALIZATION | Absent | Partial proposed calculation behind unconfigured feature | Not listed as supported | Y |
| REST_WITH_FROZEN | Absent | No dedicated path established | Not listed as supported | Y |
| STOP_INT | Conditional | Copy/align and generation, maturity-gated | Ordinary selection; not listed in tranche application | Y |
| STOP_PEN_INT | Absent | Penalty stop detail, not ordinary rewrite | Allowed, no tranche payment call | Y |
| CHANGE_INT | Conditional | Copy/align and generation, maturity-gated | PAYMENT service | Y |
| CHANGE_PEN_INT | Absent | Rate/flow metadata, not ordinary rewrite | Allowed, no tranche payment call | Y |
| INT_REDEMP | Conditional | Feature enabled conditionally but no explicit copy/generation path; invalid application-list row | Not listed as supported | Y |
| PEN_REDEMP | Absent | No ordinary rewrite established; invalid application-list row | Not listed as supported | Y |
| WOFF | Conditional | Status mapping and maturity-gated generation | PAYMENT service | Y |
| UN_WOFF | Conditional | Status mapping without explicit generation | PAYMENT service | Y |
| DEL_FROM_NPL | Absent | Latent copy/align; closure path separate | Not listed as supported | Y |
| LEGAL_PROC | Absent | Legal-account recognition, not ordinary rewrite | Allowed, no tranche payment call | Y |

Totals: 11 conditional ordinary features, 16 absent; 23 plan-control Y, four N (CLOSE, LP_PAYMENT, INCREASE_LIMIT, DECREASE_LIMIT). Of the 11 feature-bearing codes, ten are valid in A28 and INT_REDEMP is invalid. Code references to COURT_DECISION in the residual-balance branch do not add an operation to the A15 catalog. All operation-specific profile qualifications in Stage 3 continue to apply.

### 5.2.2 Event, update type and allocation boundaries

A02 2924–2934 enters UPDATE_PAYMENT_PLAN on applicable non-null amount, schedule-update-type, recreate-schedule or manual-detail-create events. CREATE_SCHE triggers the recreate-schedule flow through the APEX action. The feature evaluator gates ordinary-plan construction; the form also has a separate allocation path for tranche information. A02 2820–2856 derives schedule-update availability from allocation output/manual principal detail and can restore the loan default update type; otherwise the form uses type 0. A14 declares a schedule-update-type LOV and a read-only condition containing an unconditional true term; actual framework/UI behavior requires confirmation. The present sources do not supply the complete deployed update-type lookup. Do not assign business labels to codes 0–4 based on guesses.

| Type | Source-confirmed ordinary repayment behavior |
|---|---|
| 0 | Copy/align where the applicable feature and operation permit; neither explicit generation nor interest-recalculation type branch |
| 1 | Generate schedule via shared service; replace relevant future rows and represent applicable excess allocation as paid logical-date rows |
| 2 | Same generation branch; additional same-annuity/floating-rate compatibility check |
| 3 | Interest recalculation with additional accumulated-interest handling for zero-principal/grace cases |
| 4 | Interest recalculation without the type-3-only accumulation branch |

The generation/recalculation type lists include PAYMENT, WOFF_PAYMENT and LP_PAYMENT; LP_PAYMENT's feature is absent in A15. A02 691–694 explicitly validates types 0–4 for PAYMENT and LP_PAYMENT, not WOFF_PAYMENT in that particular check. Type 1/2 generation has checks for editable/special and standard schedule compatibility, and type 2 has a multiple-floating-interval restriction when same annuity is Y. The behavior of message/field-clear helpers and approved allowed combinations must be confirmed. The matrix does not establish that every update type is selectable or valid for every contract.

### 5.2.3 Ordinary-plan transformation

1. Reload contract context and evaluate the ordinary-plan feature (1477–1481). Clear the temporary plan workspace and derive remaining MAIN/INT plan-enabled amounts from account detail (1490–1504). WOFF/UN_WOFF do not subtract staged payment amounts in that initialization.
2. WOFF/UN_WOFF map existing rows to target-status account types (1506–1627); paid portions are represented as closed original-type rows and unpaid open portions as target-type rows. Other listed codes copy existing rows and align eligible account payments (1629–1678). REST is not in that initial copy list. The copy list also includes latent CLOSE, LP_PAYMENT and DEL_FROM_NPL paths.
3. For TRANCHE after existing maturity, update/insert current logical-date principal and interest rows (1680–1749). For the seven maturity-gated generation operations (TRANCHE, REST, UPD_SCHEDULE, STOP_INT, WOFF, CHANGE_INT, CHANGE_END_DATE), use existing contract maturity as the entry gate (1751–1759). For the repayment family, types 1/2 enter generation independently of that maturity predicate.
4. Populate schedule inputs from proposed APEX form data for six applicable operations (REST, UPD_SCHEDULE, STOP_INT, WOFF, CHANGE_INT, CHANGE_END_DATE), or current plan/contract with optional persisted/current intervals for other cases (1763–1969). For STOP_INT with calculation-in-stop disabled, include applicable virtual-interest balance in the proposed remaining-interest input. For ordinary TRANCHE add requested principal. Preserve the distinction between header amount and plan-enabled amounts.
5. Apply applicable grace and compatibility processing, clear the schedule output workspace and call the shared generator (1971–2030). Repayment regeneration removes temporary rows from the first generated date and adds applicable excess-over-plan paid rows on the logical date (2032–2072). Other generation uses a different cutoff (2074–2085). Generated MAIN/INT rows are inserted using status-specific account types (2088–2117). Do not assume preservation of all original history or that an empty generated schedule is safe.
6. Repayment types 3/4 can recalculate interest when a positive MAIN allocation exists (2120–2156). The residual-balance branch may mark open plan rows closed if its calculated balance is zero (2158–2183). The balance sign convention and account-type join cardinality require explicit internal reconciliation; the branch is not evidence that an actual loan balance is zero.
7. Dispatch the resulting rows according to caller and clear the document-specific temporary workspace (2185–2274). No shared generator or downstream accounting result was executed in this review.

### 5.2.4 Alignment and interest calculation

DO_SCHEDULE_ALLIGNMENT (272–350) uses cumulative unpaid amounts ordered by plan date for the specified plan-enabled account type, allocating a positive payment up to each due amount and assigning the logical payment date. Future-dated rows are forced open even if fully allocated. The positive-payment branch also closes zero-amount rows due on or before the logical date. Negative inputs emit a message; zero/NULL do not take the positive branch. Multiple same-date rows, null amounts, excess payment and row cardinality must be tested rather than assuming unique dates or total conservation.

RECALCULATE_INT_PAYMENT_PLAN (352–581) returns early for ON_DUE_DAY posting. It uses remaining principal, carried interest, applicable overdue principal, rate/stop intervals and the shared day-count function. For fixed rate the conceptual interest component is remaining principal multiplied by annual rate divided by 100 and the calculated day-count factor. Floating-rate paths accumulate applicable interval contributions; grace can suppress interest calculation. Type 3 has additional carry-forward logic, and both types update the matching interest row with rounded planned interest plus previously paid amount and update the remaining principal on matching plan rows. The source does not establish a universal financial formula or approved rounding policy. Review fully contained, boundary-crossing and overlapping stop intervals, missing rate coverage, corresponding MAIN/INT rows, null values and day-count conventions against approved fixtures. No numeric result is claimed.

### 5.2.5 Preview, persistence, application and control

| State / caller | Data destination and meaning |
|---|---|
| Temporary generation | LOAN_TEMPORARY_PAYMENT_PLAN and shared schedule output workspace; actual table isolation unverified |
| APEX | KRD2204_1 collection, staged preview (A02 2185–2188); report projection is not permanent plan |
| SS / OAPI | Insert SS_KRD2204_1_LOG rows with transaction/master context (2189–2226); repeated staging behavior unverified |
| DIRECT | Direct delete/insert of permanent LOAN_PAYMENT_PLAN (2227–2261); no tranche-enabled output supported by that branch |
| DO_NEW ordinary application | Snapshot then replace permanent plan using persisted nondeleted group 1 detail (916–965); derive maximum plan date and stage plan-end metadata |
| BOOK_NEW plan control | Separate call to LOAN_API.DO_PLAN_CONTROL for APEX/SS when configured Y (1288–1295); not conditional on successful journal posting in this local branch |
| Tranche application | CREATE_TRANCHE or DO_TRANCHE_OPERATION PAYMENT as applicable; distinct shared implementation |

The persisted replacement reads group 1 by transaction and deletion state; correct document/master association, nonempty valid staged plan and history retention are critical invariants for authorized internal verification. Direct replacement and normal application are distinct paths; do not assume identical snapshots, metadata or rollback behavior. The plan report, plan-control call and journal are separate evidence. The local controller does not independently establish atomicity or the result of the shared plan control.

### 5.2.6 Review acceptance criteria

For supported operations, obtain synthetic before/after plan and account snapshots, expected and actual paid/unpaid totals, date and status transitions, ordinary/tranche distinction, interest and grace results, and reviewer-approved balance reconciliation. Check the appropriate logical-date boundary (before/on/after maturity), empty-result and repeated-staging cases, status mapping, plan-end vs contractual maturity and rollback behavior. The missing update-type lookup, temporary-table definitions, current shared package bodies and runtime traces remain open. Stage 5.3 will analyze reversal and recovery. No raw financial data or executable configuration is published.


## Stage 5.3 — Reversal and transaction recovery

**Evidence:** A02 (directly reopened, 195–270, 642–726, 739–1243, 1246–1263, 1298–1322, 1329–1457); A15 (all 27 original configuration rows, parsed directly); relevant A01/A11/A13 transaction statements checked. Central LOAN_API and LOAN_TRANCHE_API reversal references were reopened and are explicitly inherited source summaries, not new audits of the current shared bodies. A28 application availability is previously reconciled evidence. No transaction or accounting erasure was executed.

### 5.3.1 Control and lifecycle boundaries

A15 contains 25 rows with DELETE_CONTROL=Y and two with N: LP_PAYMENT and CREATE_ACCOUNT. No direct reference to DELETE_CONTROL appears in A02 or A01. The inherited [create_loan_history](../../loan-api/api-reference.md#create-loan-history) reference describes the D-mode history-sequence check: after marking the history row deleted, it checks for later nondeleted transaction FIDs for the same document and business date when the flag is Y. A later FID is not necessarily a chronological timestamp. The history-state update precedes that check in the inherited implementation; recovery of a rejected deletion requires surrounding transaction handling. This flag is neither an authorization predicate nor a categorical prohibition on deletion. The deployed shared implementation and framework policies still require verification.

The local VALIDATE_ROW sets a broker validation step but skips the nondeletion business validation block when G_TXARG is D (A02 653–725). This is an operation-specific observation, not proof that deletion has no other controls. Page 3 deletion and cancellation processing, lock and broker boundaries are in Stage 4.5. A13 header collection deletion marks/removes staged members and persists through A11; this is not financial reversal. The local controller has no explicit COMMIT/ROLLBACK/SAVEPOINT. A13 has explicit commits and an autonomous session-state commit; do not infer atomicity across these layers. The COMMIT at the end of the A01 export is an application-install script statement, not evidence of a runtime form commit.

### 5.3.2 Direct 2204 erasure path

| Step | Source | Observed responsibility |
|---|---|---|
| INIT / VALIDATE_ROW | A02 1343–1347, 642–726 | Load persisted context and invoke validation hook |
| Closure deletion pass | 1385–1389 | CLOSE/DEL_FROM_NPL: DO_ERASE then BOOK_ERASE |
| Other deletion pass | 1400–1404 | Other operations: DO_ERASE then BOOK_ERASE |
| DO_ERASE | 1246–1263 | Retrieve cached row, delegate tranche deletion where applicable, reopen closure accounts and invoke collateral helper, then REVERSE_UPDATE |
| BOOK_ERASE | 1298–1322 | Conditional journal erasure in the applicable broker state and ERASE mode |
| History | 1408–1416 | Call CREATE_LOAN_HISTORY with D and current logical business date |
| Documents / ENDPROCESS | 1441–1442, 1329–1336 | After-transaction document call and DELETED state |
| Exception | 1443–1457 | Clear cached loan records, mark broker transaction error, delegate diagnostic reporting |

BOOK_ERASE checks the broker's applicable state and existence of journal-entry header records before invoking PA_API# journal erasure; its REVERSE and fallback branches are empty. JUSTDOIT invokes ERASE, not REVERSE, in both deletion passes. The output error variable from the erasure call is not explicitly evaluated in this local routine; the delegated error and transaction contract needs authorized verification. This is not a claim that posted entries are never reversed elsewhere. Deletion does not use the insert/update overdue-correction branch. The main controller passes the current logical business date to history; the shared deletion API described below passes the original date. Whether this distinction affects permitted use depends on broker and history context. No raw state-dependent accounting configuration or diagnostic identity is published.

DO_ERASE calls LOAN_TRANCHE_API.DO_DELETE_OPERATION for a tranche-enabled cached loan, then for CLOSE and DEL_FROM_NPL requests account reopening and calls DO_COLLATERAL_OUT in deletion mode, followed by LOAN_API.REVERSE_UPDATE. The collateral helper only performs actual guarantee release/erasure for CLOSE; it retrieves the related guarantee-operation identifier from history metadata and delegates reversal to KRD22030_0_API when present (A02 238–259). The helper preserves broker context around the delegated call. The guarantee package is not supplied. Reopening accounts and restoring mapped fields are distinct effects; newly created accounts, external guarantees, related operations and actual ledger balances require reconciliation rather than assumption of a full inverse.

### 5.3.3 Snapshot register — five distinct ordinary tables

| Source table | Snapshot table (inherited API reference) | Direct A02 logging sites | Triggering condition |
|---|---|---|---|
| LOAN_FLOW_RATIO_INFO | LOAN_FLOW_RATIO_INFO_LOG | 844–847 | Applicable rate/penalty feature |
| LOAN_STOP_RATIO_INFO | LOAN_STOP_RATIO_INFO_LOG | 870–873, 893–896 | All-stop feature or penalty-only alternative |
| LOAN_PAYMENT_PLAN | LOAN_PAYMENT_PLAN_LOG | 920–923 | Ordinary-plan feature |
| KRD_KOM_PLAN_DETAY | KRD_KOM_PLAN_DETAY_LOG | 974–977, 1047–1050 | Initial TRANCHE commission schedule or applicable CLOSE commission alignment |
| LOAN_CATEGORY | LOAN_CATEGORY_TEMP | 1089–1092 | WOFF category change |

There are seven logging call sites across five distinct ordinary tables. The current controller requests LOGGING before the corresponding mutations. [TABLE_LOG_OPERATION](../../loan-api/api-reference.md#table-log-operation) in the inherited central reference captures before-change rows and registers the table for later restoration; RESTORING replaces scoped rows from the stored snapshot. Snapshot association, completeness, repeated logging behavior, restored-column coverage and later dependent operations must be verified internally. A recorded table name is not proof that a complete and valid snapshot exists. DIRECT plan replacement is a separate path and must not inherit snapshot guarantees from DO_NEW without evidence.

### 5.3.4 Mapped metadata and shared reversal contract

The direct controller invokes CLEAR_ADDTIONAL_DATA, ADD_COLUMN_UPDATE, TABLE_LOG_OPERATION and FINALIZE_ADDTIONAL_PROCESS in its application path; history is created after the application/booking passes. Mapped changes include schedule parameters, maturity, rates, plan-end date, commission/disbursement information, closure fields, write-off status/payment order and limit totals. Additional metadata records related guarantee operations and applicable created-account information. The current mapping configuration is not supplied.

The inherited [finalize_addtional_process](../../loan-api/api-reference.md#finalize-addtional-process) and [create_loan_history](../../loan-api/api-reference.md#create-loan-history) descriptions establish a metadata contract with OLD, NEW, optional TRANCHES, LOGGING and additional operation tags. [reverse_update](../../loan-api/api-reference.md#reverse-update) describes reading the original history, processing linked operations, restoring listed snapshots and staging historical values through current mappings in reversal mode. It is not a replay of all original SQL, nor a complete journal-reversal routine. The mapping version, JSON/snapshot completeness and correct dependency order must be verified before treating restoration as reliable. History D-mode and residual-interest reopening are separate delegated effects, not demonstrated by snapshot replacement alone.

### 5.3.5 Tranche recovery and separate shared deletion path

The controller's direct tranche call is distinct from the public shared [LOAN_TRANCHE_API.do_delete_operation](../../loan-tranche-api/api-reference.md#do-delete-operation) documentation. That inherited reference describes restoration of tranche payment-plan and master snapshots, reversal of applicable interest-history movements and removal of transaction-linked tranche/history/category data. It does not establish a complete financial reversal. Verify snapshots, related or merged tranches, residuals, original creation identity and avoidance of overlapping recovery effects. See [tranche table logging](../../loan-tranche-api/api-reference.md#table-log-operation) and [delete tranche](../../loan-tranche-api/api-reference.md#delete-tranche). Neither the current shared implementation nor an executed reversal trace was reviewed here.

The separate [LOAN_API.do_delete_operation](../../loan-api/api-reference.md#do-delete-operation) reference describes history eligibility/date control, tranche restoration, reverse_update, accounting treatment conditional on posted lines and original business date, deleted transaction/history state and optional plan control. Its inherited accounting contract distinguishes same-business-date deletion from a prior-date compensating voucher path. These rules must not be attributed to the local BOOK_ERASE path without evidence. A02 directly calls REVERSE_UPDATE and the tranche deletion routine, not LOAN_API.DO_DELETE_OPERATION as its main erasure entry. The inherited REVERSE_UPDATE may itself delegate related-operation deletion. The actual caller, broker dispatch and authorized date restrictions remain to be confirmed. No instructions for bypassing the approved workflow are provided.

### 5.3.6 Recovery acceptance boundary

For an authorized synthetic scenario, capture pre-operation, applied-operation and recovered states: transaction identity and status, loan and tranche balances, payment-plan amounts/dates/statuses, account open/closed state, floating/stop intervals, commission/category and guarantee state, journal and actual ledger results, and dependent operations/history. Check all expected changes against the approved business reversal rules, not just the return status. Include interrupted processing and rejected reversal in controlled QA; do not retry or manually repair production data from this documentation. Recovery must follow the approved internal process and be confirmed by the responsible technical/accounting owner. No runtime transaction, journal or database rollback was executed. Stage 5.4 will consolidate the error-handling contracts and diagnostic ownership.


## Stage 5.4 — Error propagation contracts

The directly reviewed A02 body distinguishes local UI finalization from transaction errors. A02 INIT_GLOBAL_VARIABLES (47–108) clears its cached loan records and document field on exception, emits a message and raises the local Finalize exception. SET_MULTI_ITEM (2287–2974) catches Finalize to finalize the JSON response; its general handler emits a diagnostic, finalizes JSON and logs the error. Neither handler contains an explicit re-raise. Message-only M# calls must not be described as unconditional execution stops; the helper implementation is external. JUSTDOIT (1338–1457) clears cached loan records, calls SETTXERROR and delegates error reporting through R. The exact exception/transaction behavior of R and the broker is unverified. UPDATE_PAYMENT_PLAN (2266–2274) attempts document-scoped workspace cleanup, resets cached loan records and delegates an error with context; this is not an explicit database rollback. A04–A10 transaction handlers log, set broker error and explicitly re-raise; their UI handlers finalize JSON and log without an explicit re-raise.

A11 update raises ORA-20001 on an original-checksum mismatch; this is a confirmed explicit application error, not a generic mapping for all R calls. A11/A13 do not provide general CRUD/apply exception recovery. A13 normal commits and autonomous session-state handling were documented in Stage 4.3. A01 declares inline-notification handling for the relevant form processes and a generic row-fetch error; actual rendered UI and shared APEX error handler are unverified.

A20 feature evaluation can return FALSE on lookup/evaluation failures; its LOV SQL helper can return NULL, and its pipelined loan LOV can emit an ERR result row. A22 lookup/render handlers may emit an empty response and log diagnostic context; this is distinct from a legitimate zero-result lookup. The main validation's row-count check and the report's error-result contract require joint verification in authorized internal QA. The shared journal/plan/reversal error contracts remain inherited documentation, not newly audited current implementations. See [error catalog](error-handling.md#stage-54-error-handling-catalog) for the source-indexed symptom and verification register. No raw diagnostic values, user identifiers, error payloads or production data are reproduced.

## Stage 5.5 — Technical acceptance cases

See the [QA matrix](qa-matrix.md#system-and-integration-cases-25) for 25 cross-cutting cases covering configuration, UI, authorization, lifecycle, persistence, plan, accounting, reversal, recovery and integration. Existing evidence references are retained; this is a consolidation of prior source review, not a new audit of unavailable external implementations. All statuses remain NOT RUN.

## Stage 5.6 — Review handoff

The user-facing guide has been consolidated against the existing 27 operation profiles and A28 availability snapshot. The [business validation register](business-validation.md) routes unresolved implementation, configuration and business decisions to proposed reviewer roles. No new package source audit, runtime execution or workflow verification was performed in this consolidation. Stage 6 will check source claims, anchor/link integrity, documentation synchronization, confidentiality and strict build.

## Stage 6 — Source cross-check

The independent recount confirmed A02's 22 top-level routine definitions plus nested GET_FACTOR, A03's 12 active declarations, A04–A10's 133 total definitions, A11/A12's seven definitions/declarations each, and A13's 16 definitions. The A13 prose count was corrected; the existing routine register was already complete. A14/A15/A23 aggregate counts were independently parsed and reconciled. Selected validation, booking, reversal, history and persistence boundaries were re-read. This is a targeted cross-check, not a new full audit of every line or the missing external implementations. See [final audit](README.md#stage-6-final-documentation-audit-and-handoff).
