# Screen 2204 — Technical Reference

[← Screen 2204 overview](README.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Source review in progress — Stage 2 (dynamic field configuration and interaction trace).** Business-rule, configuration and runtime reconciliation remain pending.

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

LOAN_OPERATION_DESC (A15) provides operation-level feature metadata, loan selection SQL and voucher query configuration. The observed controller uses LOAN_REPORT_API.IS_FEATURE_ACTIVE in multiple field initialization and allocation paths. The exact link between configuration evaluation and UI generation requires review of external framework services.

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

**Evidence:** current A14 extract, all 102 CSV records (physical lines 1–104 including multiline conditions), A01 full application export, A02 controller Body. Only December 11 supplied files were used. This is an exhaustive field-metadata inventory and a static interaction trace, not a reproduction of executable configuration or proof of runtime rendering. The implementation of GLBL_LOV, EDITABLE_RPT and LOAN_REPORT_API is not supplied; the exact evaluation order, comma-separated feature semantics, short-circuit behavior and client/server enforcement remain unverified.

### 1. Configuration schema and display states

The unique review key is page, TYPE, table name where applicable, and field name. APEX items, report columns and region/table settings are distinct. The FID values and executable predicates are not published.

| Attribute | Meaning in this review | Source counts |
|---|---|---|
| REQUIRED_CND / REQ_BL | Requirement condition and named dependency list | 44 nonempty conditions; 28 dependency lists |
| READONLY_CND / READ_BL | Read-only condition and dependency list | 80 conditions; 35 dependency lists |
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

RDO, DSB and REQ are preserved as metadata codes; their names suggest read-only, disabled and required initial display respectively, but the framework's mapping has not been audited. E and D markers are not interpreted as runtime authorization. Empty values do not establish defaults. Required, read-only, disabled and hidden are independent axes, not mutually exclusive. A nonempty condition may be constant NO or evaluate to NULL.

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

The paired proposed-information and editable rate/stop regions have opposite feature polarity, but this is not proof of mutual exclusivity of all rendered regions. OPER_INFO has blank INITIAL_DSP; the other 14 have DSB. Do not reinterpret the combined feature string as Boolean OR or AND without its evaluator.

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

These 33 assignments are not the same inventory as the four APEX shared LOV declarations. The export delegates lookup resolution to GLBL_LOV.SET_MULTI_ITEMS. The SQL/results for the custom LOV names and their validation rules are not supplied.

### 6. Application process and client-event trace

A01 lines 215–404 contain the following application process declarations:

| Name / execution point | Observed responsibility |
|---|---|
| WriteJS / AFTER_HEADER | Generate dynamic JavaScript through GLBL_LOV.DYNAMI_WRITE_JS for current app/page |
| LOV_MFS / ON_DEMAND | Delegate lookup name, bind values and search to GLBL_LOV.SET_MULTI_ITEMS |
| GET_DYNAMIC_ACTIONS / ON_DEMAND | Request dynamic actions for supplied app/page |
| refresh_apex_items / ON_DEMAND | GLBL.GET_APEX_ITEM_QUE |
| SET_MULTI_ITEMS / ON_DEMAND | Serialize form then perform dynamic action; actual dispatcher external |
| EDITTABLE_RPT_FIELDS / ON_DEMAND | Request editable-report columns |
| EDITTABLE_RPT_UPS / ON_DEMAND | Pass collection and report data to editable-report service |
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

A02 lines 2287–2974. Public interface accepts item name/value; most calculations read session/form state through V$ and helper functions. First INIT_JSON and CHANGE_UI_FIELDS; initialize local logical date, document/operation, amount and schedule flags. The main business block runs only when widget mode is not ONLOAD and page ID is 3. Page 4 behavior is not implemented in that main block. Final JSON is called on normal completion, on the local Finalize exception, and in the generic exception handler.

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
