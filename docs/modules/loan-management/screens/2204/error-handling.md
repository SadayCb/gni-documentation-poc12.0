# Screen 2204 — Error Handling and QA

[← Screen 2204 overview](README.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Static documentation complete for the supplied-source scope — review candidate.** Business, accounting, technical and runtime approval remain pending.

## Initial evidence and review queue

The export and main controller contain validation and transaction-dependent processing. No comprehensive diagnostic catalog or functional test has been completed. The following are review targets, not confirmed production defects.

| Review target | Source-level verification needed |
|---|---|
| Field configuration reconciliation | Determine why three metadata item names lack a static page declaration and ten static item names lack matching metadata |
| Operation reachability | Distinguish configured operations, LOV eligibility, EOD-specific paths and controller support |
| Dynamic fields | Verify condition evaluation, initial display and dependent refresh against operation and product |
| Collection lifecycle | Verify header/detail initialization, edit/delete markers, persistence, digest and transaction boundaries |
| Report vs form | Verify add, edit, cancellation, approval and navigation |
| Accounting and schedule | Reconcile journal effects, shared API behavior, payment-plan updates and history |
| Error propagation | Trace active validation and exception paths, recovery and rollback ownership |

Screenshots confirm an empty report and form display only. They do not establish a successful transaction, correct accounting or effective access control.

## Verification scope

Static inventory completed. Deep source review, independent checks, authorized runtime fixtures and final synchronization pending. Do not execute the supplied full APEX import or package DDL against any database as part of documentation review.

## Stage 2 — static QA scenarios (not executed)

| Scenario | Source-level assertion / review question |
|---|---|
| Operation/document changes | Preserved state vs cleared fields; collection and temporary-plan scope |
| Metadata-only and export-only items | Generated or technical items; no unsupported assumptions about missing controls |
| Schedule type edit | Unconditional true term in read-only metadata; confirm effective behavior |
| Schedule LOV dependencies | P5 product binds on P3; confirm resolved session context |
| Missing allocation type | Compare default 1 and default 2 in region/item predicates |
| Current vs proposed dates and floating rate | Confirm dependency refresh, requirements and read-only state |
| Schedule selection missing / invalid | Clear period/grace on null; diagnostic on lookup failure |
| Minimum first-payment days | Trigger-gated minimum and fallback date assignment |
| Rate or stop report edits | Proposed info marker, date/group defaults, refresh and fallback rates |
| Tranche vs ordinary allocation | Trigger gate, manual detail, amount recomputation and schedule-update flag |
| Payment account currency mismatch | Clears amount and account detail; verify following routing and preview calls |
| Widget ONLOAD / page 4 | Main SET_MULTI_ITEM page-3 branch skipped; framework-specific behavior unverified |

All 102 metadata rows were inventoried. No runtime or authorization tests were executed. Review exact evaluator and custom LOV contracts before making corrections.

## Supplemental evaluator and report QA (not executed)

| Scenario | Source-level verification |
|---|---|
| Feature lookup with missing or duplicate global operation configuration | FALSE result; distinguish inactive feature from lookup error |
| Multiple feature names with literal Y or dynamic conditions | Verify early-return versus last-assignment and actual IN_LIST order |
| Missing or invalid operation LOV query | NULL SQL text or ERR pipelined row; verify caller behavior |
| Existing-document view versus new entry | Verify query transformation and separate server authorization |
| Stop calculation flag for different documents | Verify document scope and start/end interval behavior |
| Schedule report with date and transaction FID | Verify local FID reset versus original input branch |
| Editable report response | Verify label formatting, bounded output and empty columns list |
| Editable collection handler failure | Verify whether caller detects a failed edit despite suppressed exception |

A20/A21 source review is static. Sensitive diagnostic and authorization details are reserved for authorized internal review, not public documentation.

## GLBL_LOV framework QA (not executed)

| Scenario | Source-level verification |
|---|---|
| Initial REQ/RDO/DSB metadata | Verify initial masks versus subsequent condition evaluation |
| Metadata changes | Verify cached-rule refresh for changed conditions and dependencies |
| Cascading field updates | Distinguish original trigger and current item; verify callback/response ordering |
| Operation document search | Verify configured definition, operation-specific lookup, fallback and 100-row result scope |
| Selected LOV value | Compare selected-value resolution with search and verify output mapping / missing-value behavior |
| Hidden fields | Reconcile initial and dynamic hide-mask conventions with client implementation |
| Wrapper calls | Verify private dispatcher produces response; current public wrapper routines do not |
| Rule and callback failures | Verify diagnostics, empty/partial responses, client behavior and transaction validation |

A22 resolves server-side framework source gaps; runtime behavior, external evaluator and client-side controls remain unverified.

## Stage 3.1 — proposed operation QA (not executed)

| Scenario | Verification target |
|---|---|
| Initial disbursement vs subsequent tranche | Confirm entry caller and operation selection, header/detail and authorized product eligibility |
| TRANCHE amount and loan eligibility | Verify amount, permitted loan state, limit controls and failure response end to end |
| TRANCHE payment currency | Verify payment-account compatibility and header/facility fallback |
| Standard vs tranche-enabled plan | Reconcile preview, persisted plan and tranche master/history effects |
| Initial disbursement commission | Verify schedule prerequisites, total and residual, commission metadata and maturity handling |
| BY_RANGE interest commission | Reconcile computed input with actual voucher mapping |
| CREATE_ACCOUNT selected types | Verify account configuration, output metadata and no-candidate/duplicate cases |
| Voucher mapping | Reconcile template direction, conditions, amounts and FX with authorized accounting fixtures |
| Validation vs final application | Verify no premature final posting, history, rollback/recovery and caller-specific plan control |

These are test design, not production defects. Exact configuration and authorized runtime execution remain necessary.

## Stage 3.2 — configuration and repayment QA (not executed)

| Scenario | Verification target |
|---|---|
| Query-backed operation without supplied voucher templates | A26 confirms no template; verify actual upstream accounting path and generic preparation behavior |
| Voucher group not represented by supplied account extract | A26 confirms both absent locally; verify unmatched voucher references are not emitted in local execution |
| Operation list by role/application/product | A28 supplies configured rows; compare with actual LOV output and verify authorization separately |
| Ordinary repayment | Reconcile grouped amounts, funding, loan credit and conditional limit restoration |
| WOFF repayment | Reconcile three template roles, normal counterpart resolution, reserve mapping and FX |
| LP repayment | Verify ordinary vs NPL routes, payment-account currency and amounts |
| Closure | Reconcile balances, limit movement, booking-before-closure sequence and commission alignment |
| Automatic repayment | Verify resolved operation, candidate selection, transaction context and scheduler registration |
| Standard vs tranche-enabled repayment | Reconcile allocation, plan preview, persistent state, posting and history |

No runtime or accounting tests were performed. The public repository contains only derived summaries; detailed configuration remains subject to authorized internal review.

## Stage 3.3 — Limit QA (not executed)

| Scenario | Verification target |
|---|---|
| Increase/decrease eligible contract | Open loan, eligible type and active limit account; separate role visibility |
| Requested amount | Verify header amount remains independent of zero allocation and zero voucher projection |
| Cumulative metadata | Reconcile old/new increase or decrease totals, including invalid and null inputs |
| Decrease pre-evaluation | Reconcile timing of shared limit evaluation, broker-context restoration and new decrease application |
| Limit ledger | Reconcile configured voucher direction, calculated nonzero difference and actual posted amount |
| Overdraft eligibility | Compare UI selection with shared limit-evaluation service scope |
| CLOSE_LIMIT | Confirm intended upstream caller and execution path before claiming support |

A26 closes the two targeted absence checks; it does not establish the actual accounting outcome or eliminate the need for runtime testing.

## Stage 3.4 — Schedule and restructuring QA (not executed)

| Scenario | Verification target |
|---|---|
| Operation list | Compare A28's 19 valid candidates with actual LOV output; verify role/transaction authorization independently |
| Missing or multiple proposed detail rows | Check exact-row requirement in DO_NEW and error propagation |
| Schedule-only change | Regular principal/interest amount selection; retain eligible paid/history rows; schedule and grace consistency |
| Maturity change | Term-derived date, direct edit conditions, actual contract/facility/plan dates and maximum generated plan date |
| Existing maturity before logical date | Verify generation gate and avoid replacing a plan with unintended empty rows |
| Restructuring amounts | Reconcile broader plan-enabled balances against total header amount and actual accounting |
| Proposed floating/stop rows | Verify NEW_INFO selection, date intervals, all-interest vs penalty-only precedence and snapshots |
| APEX vs non-APEX caller | Verify source of proposed parameters and temporary/persisted plan effects |
| Partial/configuration-only operations | Confirm availability and actual caller; do not infer financial effects from label or dormant branches |
| Plan application and reversal | Reconcile snapshot, replacement, history, metadata and rollback/recovery using authorized fixtures |

These are static test targets; no Oracle/APEX runtime or ledger tests have been run.


## Stage 3.5 — Interest and penalty QA (not executed)

| Scenario | Verification target |
|---|---|
| STOP_INT | Interval scope and preservation; virtual-interest input when calculation-in-stop is N; generated plan |
| STOP_PEN_INT | Preserve non-PEN intervals; proposed PEN group and boundaries |
| CHANGE_INT ordinary and tranche | Rate and floating-rate detail; plan/service route; distinguish rate change from stop removal |
| CHANGE_PEN_INT | Preserve ordinary rate, floating-rate details and unrelated stops |
| Written-off loans | Compare selection rules with stop, rate-change and forgiveness validation |
| INT_REDEMP | Qualifying groups, allocation, ordinary-plan preservation and actual accounting route |
| PEN_REDEMP | Local PEN-group balances, allocation and accounting route |
| Forgiveness on tranche loans | Reconcile lookup with controller support, failure and rollback |
| Posting and reversal | Resolve absent voucher mappings, accounting service, snapshots and plan control |

Static test targets only; no runtime or accounting test performed.


## A28 — operation-list QA supplement (not executed)

| Scenario | Verification target |
|---|---|
| Catalog versus application list | Reconcile 27 catalog codes with 21 application rows, including 19 valid, 2 invalid and 6 absent |
| Invalid forgiveness codes | Verify exclusion from the standard LOV; test any authorized external route separately |
| Valid but incomplete workflows | Do not infer execution support from valid PROLONGATION or CAPITALIZATION rows |
| Display order and styling | Verify LP_PAYMENT with NULL sort order and handling of configured HTML labels; color is not a validity flag |
| Actual LOV versus configured candidates | Verify bind filtering, group expansion and independent transaction authorization |

No runtime LOV execution, accounting test or independent database query was performed.


## Stage 3.6 — Write-off and legal QA (not executed)

| Scenario | Verification target |
|---|---|
| WOFF eligibility | Non-WOFF open contract, configured risk-group rule and authorization |
| WOFF proposed stops | Existing intervals, maturity, all-group stop and calculation flag |
| Ordinary WOFF / UN_WOFF plan | Preserve paid portions, remap unpaid types, zero-row creation, amount conservation, WOFF-only generation |
| WOFF category and metadata | Snapshot, active category history, repeat processing and status/payment order |
| UN_WOFF restoration | Normal status/payment order; confirm description, category and stop behavior rather than assuming symmetry |
| WOFF / UN_WOFF journals | Payable accounts, payment amount vs balance, target-account resolution, reserve/counter roles, currency, missing legal-principal reverse group, local penalty configuration |
| Tranche status transitions | Persisted detail, delegated service outcome, plan and history reconciliation |
| LEGAL_PROC | Entered amount vs zero-allocation input, local legal-account currency, configured counter-account lookup, no implied status change |
| DEL_FROM_NPL | External caller, eligibility, balance closure, no CLOSE-only commission alignment, tranche rejection and reversal |
| All four operations | Conditional journal preparation/posting, closure ordering, plan control, history, authorization and rollback |

These are static QA targets, not confirmed defects or successful test results.


## Stage 4.1 — Main controller QA (not executed)

| Scenario | Verification target |
|---|---|
| Initialization | Fresh/reused session context, empty/multiple headers, correct document and transaction association |
| Validation only | Prepared journal/document side effects versus absence of normal application/history/final state |
| Application request | Caller contract, allowed requests, insert/update/delete sequencing and broker states |
| Closure order | Book before closing; erase in first pass; guarantee helper applies only to CLOSE |
| Error ownership | Failure between application and posting, history/document failure, broker error state and outer rollback |
| Caller switching | APEX/SS/OAPI/DIRECT detail source and plan output; reset package state |
| Workspace scope | Confirm actual temporary table DDL, session/transaction isolation, cleanup and repeat calls |
| Persisted details | Group 1 repeated staging, group 2 duplicate types and deleted-row handling |
| Schedule alignment | Same-date rows, partial/full payment, future dates and zero/negative/NULL amounts |
| Interest recalculation | Types 3/4, ON_DUE_DAY, stop and floating-rate interval boundaries, grace and rounding |
| Shared operations | Conditional booking, reverse-update, overdue correction, documents and context restoration |

No runtime tests or database mutations were performed. The previous DEL_FROM_NPL profile was corrected after directly reviewing the collateral helper: the shared closure branch calls it, but actual guarantee release/erasure is CLOSE-only.


## Stage 4.2 — Detail controller QA (not executed)

| Scenario | Verification target |
|---|---|
| Seven body/spec contracts | Verify public declarations, broker registration and actual invocation order |
| Detail INIT | TX_FID isolation, reused sessions, empty details and view-level state filtering |
| Row state dispatch | I/U/D, missing base row, unexpected state and uniqueness; confirm stale-state risk |
| Group 1 vs groups 2–7 | Empty amend/erase hooks versus step-recording hooks; verify actual persistence owner |
| Amendment fallback | SQL%ROWCOUNT after broker call; distinguish hook fallback from real DML upsert |
| Booking-step loop | Verify behavior for deletion rows and repeated execution; no independent posting inferred |
| Validation and rejection | Logging contract, no explicit local business predicates, group 2 rejection initialization and empty hooks |
| Workflow limit | Reconcile detail broker-derived limit with main controller parameter and approved workflow |
| UI errors | JSON finalization, unused event value and shared field refresh response |
| Master/detail linkage | Current/proposed records, exact-one group 4 row, group 2 state and account mappings, tranche details |
| Transaction recovery | Broker error state, re-raise and outer commit/rollback ownership |

These are static review observations and test targets, not confirmed defects. A04–A10 were reopened and compared; package specifications, log-view DDL, broker runtime trace and collection internals remain outside this substage.


## Stage 4.3 — Header collection QA (not executed)

| Scenario | Verification target |
|---|---|
| Collection recreation | Existing staged edits, transaction filter, checksum option and metadata uniqueness |
| Marker transitions | O→U, N→N, N removal, O/U→D; NULL/unknown marker behavior |
| Identity mapping | SEQ_ID vs FID/TX_FID; missing/deleted member and mismatched FID |
| Numeric conversion | Session numeric settings, invalid values and NULLs |
| Concurrent editing | Original checksum on update, missing digest, deletion path and lock ownership |
| Apply and refresh | Failure before/after commit, missing metadata, refresh disabled and repeated calls |
| Master key | TX_FID predicate branch, G_NEW_FID, PK assignment and detail FK propagation |
| Multi-collection save | Header commit before seven detail applies, later failure and broker start ordering |
| Autonomous sequence state | Session-state persistence across rollback; concurrent tabs/session reuse |
| UPDFK and editable report | No member mutation in UPDFK; first-row JSON handling and non-I/U deletion dispatch |

The normal CREATE_COLL, DROP_COLL and APPLY_CHANGES routines explicitly commit; SET_SEQ_ID commits autonomously. The main controller's lack of explicit commit does not establish atomic end-to-end processing. Detail collection implementations, view DDL/triggers, and runtime verification remain outstanding. These observations are not confirmed production defects.


## Stage 4.4 — Header persistence QA (not executed)

| Scenario | Verification target |
|---|---|
| Body/specification contract | Seven declarations including overloads; 21-field record/collection mapping and deployed column constraints |
| CRUD through the view | Authorized insert, full update, delete semantics and read; check view triggers and state rules |
| Missing or multiple rows | FID uniqueness, read outputs, affected-row count and defined error handling |
| Original checksum | Matching/mismatching digest, consistent serialization and approved reload workflow |
| Concurrent transactions | Verify lock ownership, update/delete consistency and transaction isolation with synthetic records |
| Master/detail identity | FID allocation, transaction-scoped returned context, PK propagation and multiple-header contract |
| Error propagation | View/constraint errors, checksum mismatch, caller recovery and no unintended partial save |
| End-to-end persistence | Distinguish header save, detail save, broker validation, approval and posting |

No runtime tests or database mutations were performed. A11/A12 were directly reviewed; physical schema, view DDL, triggers, key generation, detail persistence contracts and actual lock/rollback behavior remain open. Detailed concurrent-edit and diagnostic tests belong to authorized internal review.


## Stage 4.5 — Transaction lifecycle QA (not executed)

| Scenario | Verification target |
|---|---|
| New and existing entry | Logical-date report, CREATE_MAIN/INIT, transaction and row identities |
| Read/view modes | Approved request semantics and independent authorization |
| Form confirmation | Required fields, editable-row completion, client errors and successful submit |
| Plan/allocate preview | Distinguish staged calculation, manual allocation return and persisted data |
| Multi-group save | Header/detail linkage, successful save, failure handling and transaction boundaries |
| Broker handoff | Actual registered controllers, dispatch order and request contract |
| Approval/rejection | Approved workflow matrix, roles and transition trace; distinguish user confirmation |
| Application and accounting | Controller validation, application order, posting, history and durable completion |
| Delete and cancel | Authorized erasure, normal navigation, lock release and pending versus applied transaction behavior |
| Error recovery | Validation failure, save failure, posting failure and retry/reload through approved procedure |

These scenarios are proposed internal QA cases, not executed tests or a certified approval workflow. Broker source and approved process evidence remain outstanding. The current public documentation contains derived summaries only, not raw workflow/security configurations or customer data.


## Stage 4.6 — Shared-service integration QA (not executed)

| Scenario | Verification target |
|---|---|
| Shared API interface | Confirm deployed signatures/overloads and typed account/tranche records against caller inputs |
| Ordinary versus tranche allocation | Reconcile returned account details, plan indicators and ALLOCATE/PAYMENT boundaries |
| Feature/eligibility and report | Confirm configured condition evaluation and actual document eligibility separately from authorization |
| Shared staged metadata | Verify initialization, snapshots, finalization, history and reversal across operations |
| Plan and account service | Confirm status mapping, schedule/commission inputs and account creation/closure outcomes |
| Accounting integration | Verify preparation/post/erase context, actual journal effects and error recovery |
| Broker and documents | Confirm dispatch, workflow state, context restoration, document output and transaction ownership |
| Auxiliary calculations | Validate approved date, FX, day-count and currency behavior with synthetic fixtures |

A02/A20/A22 were reopened directly. The current underlying shared LOAN_API and LOAN_TRANCHE_API implementations were not re-audited; central documentation links were checked only. Broker, detail persistence, physical schema and runtime evidence remain outstanding. The Stage 4 static review is complete within that scope, not a certified end-to-end implementation.


## Stage 5.1 — Accounting QA (not executed)

| Scenario | Verification target |
|---|---|
| Configuration inventory | Reconcile 27 operations, 11 queries, 129 templates and 73 operation/group pairs |
| Result and template mapping | Authorized synthetic query results, correct group resolution and conditional template selection |
| Nominal and local amounts | Validate matching/differing amount sources, account currencies, FX rate, rounding and actual debit/credit balance |
| Ordinary repayment / closure | Expected allocation, ledger movements, limits and commission effects |
| Write-off / restoration / repayment | Approve reserve and counter-account roles, group coverage and asymmetric legal/penalty cases |
| Legal debt | Verify ordinary and written-off legal paths, amount basis and subsequent repayment |
| Disbursement and limit gaps | Resolve missing mapping and zero projection with actual authorized accounting paths |
| Preparation versus posting | CREATE/POST handoff, applicable context, missing lines, repeat/retry behavior and actual outcome |
| Controller state and accounting errors | Reconcile posting result, plan control, history, status and outer transaction recovery |

For each supported operation capture synthetic input, expected accounting roles and balances, actual journal and ledger output, relevant plan/contract changes, and reviewer decision in the authorized internal test record. No test has been executed or approved. This substage documents configuration and source call sites, not financial certification.


## Stage 5.2 — Payment plan QA (not executed)

| Scenario | Verification target |
|---|---|
| All 27 codes | Reconcile 11 conditional ordinary features, 23 plan-control Y flags, latent code and application-list availability |
| Update types 0–4 | Actual configured labels, applicable product/operation, copy/align vs generation vs interest recalculation |
| Partial and excess payment | Paid/unpaid conservation, duplicate-date allocation, future/zero rows and logical paid date |
| Tranche disbursement | Before/on/after maturity, ordinary amount addition vs separate tranche creation |
| Schedule/maturity/restructuring | Proposed terms, generation cutoffs, paid history, empty output and contract vs plan-end metadata |
| WOFF / UN_WOFF | Status-specific types, paid/unpaid split, zero rows, WOFF-only generation and restored totals |
| Interest and grace | Fixed/floating rates, stop interval boundaries, grace, type-3 carry and ON_DUE_DAY behavior |
| Residual balance | Approved sign convention, account grouping, and closure only when intended balance conditions hold |
| Preview and application | APEX vs SS/OAPI vs DIRECT, staged row ownership, duplicate staging, valid nonempty plan and snapshot/replacement |
| Plan control and reversal | Caller-specific control, independent journal/account reconciliation and authorized recovery |

No runtime test has been executed. The above is an internal test-design register, not a finding that any specific loan plan is incorrect. The current update-type lookup, temporary-table DDL and shared-service implementations remain evidence gaps.


## Stage 5.3 — Reversal and recovery QA (not executed)

| Scenario | Verification target |
|---|---|
| Deletion control | Reconcile all 27 flags; sequence check, independent authorization, later same-date history and rejection handling |
| Cancel versus delete | Staged collection behavior, lock release, broker dispatch and no unintended financial effect |
| Ordinary reversal | Complete before/after/restored plan, metadata, account and ledger reconciliation |
| Closure reversal | Account reopening, CLOSE-only guarantee/commission effects, DEL_FROM_NPL external entry |
| Write-off reversal | Category/stop/plan/status restoration; distinguish erasure from UN_WOFF |
| Snapshot integrity | Correct transaction/document association, complete snapshots, repeated logging and restored field coverage |
| Tranche and related operations | Plan/master recovery, merged tranches, linked operations, interest residuals and history |
| Accounting erasure | Verify local ERASE path versus approved shared deletion/reversal paths, date policy and actual ledger outcome |
| History and status | Sequence validation, residual reopening, state/date consistency and no false completion |
| Interrupted processing | Controlled failure before/after restoration, journal erasure, history/document handling; outer transaction and recovery ownership |

These are internal QA objectives, not confirmed defects or executed tests. The current shared package bodies, broker, guarantee/accounting services, mapping metadata and recovery policy remain outside the verified scope. Production data, detailed accounting credentials/configuration and direct repair instructions are not published.


## Stage 5.4 — Error handling catalog

**Evidence:** A02 main body (directly reopened); A01 relevant form process definitions; A04–A10 detail-controller exception patterns; A11/A13 header persistence and collection bodies; A20 report and A22 LOV framework paths. Existing shared accounting/plan/reversal documentation is inherited evidence. No runtime error reproduction, message translation extract, production logs or approved recovery procedure was supplied. The identifiers below are documentation IDs except where a source message key or explicit Oracle error is named. Messages are paraphrased rather than asserting exact translated UI text. Internal diagnostic payloads and identities are intentionally omitted.

### 5.4.1 Business validation and initialization

| ID | Source / source key when applicable | Trigger or observed symptom | Handling / review target |
|---|---|---|---|
| E01 | A02 51–55 | Missing document during loan initialization | Message, clear document and local finalization; check selection and context |
| E02 | A02 57–108 | Contract, offer, facility or plan lookup fails | Reset cached records; message and finalization; verify expected record cardinality |
| E03 | A02 655–665; GNI_LOAN_LOV_QUERY_CONTROL | Configured loan LOV count is zero | R helper; verify eligibility and operation configuration |
| E04 | A02 666–668 | More than one LOV result | R helper; reconcile lookup cardinality |
| E05 | A02 670–678 | Portfolio view lookup fails | R helper; verify expected loan row |
| E06 | A02 680–683 | TRANCHE amount <= 0 | R helper; verify positive amount and separate NULL handling |
| E07 | A02 691–694; GNI_2204_CEDVEL_YENIELNME | PAYMENT/LP_PAYMENT update type outside 0–4, including NULL | R helper; verify configured allowed choice |
| E08 | A02 696–710; GNI_2204_WOFF | Operation not in the permitted written-off-loan set | R helper; review loan status and approved operation |
| E09 | A02 717–724; GNI_WOFF_RISK_GROUP_ISNOTFIVE | WOFF risk-group rule fails | R helper; verify approved risk-control parameter |
| E10 | A02 1046–1067; GNI_2204_ILKINKOMISSIYA | CLOSE with commission plan and calculated remaining commission < 0 | R helper; reconcile commission figures and outer recovery |
| E11 | A02 1195–1206 | Unsupported operation on tranche-enabled loan | R helper; review applicable ordinary/tranche route |
| E12 | A02 199–210, 263–269 | Collateral helper state/header lookup or mode failure | Explicit application error or R wrapper; confirm original linked transaction and guarantee service outcome |

E03/E04 are local count checks rather than a proof that every returned LOV row denotes valid eligibility. CREATE_ACCOUNT has a specific count override. A20's report-error result contract must be reconciled with the validation consumer in internal QA. A02's nondeletion business validation block is not executed for D; this is not an authorization conclusion. The original G_MESG translation records and implementations of R/M#/S# are not supplied, so exact end-user wording and error numbers are not invented.

### 5.4.2 Plan, interest and UI errors

| ID | Source | Trigger or observed symptom | Handling / review target |
|---|---|---|---|
| E13 | A02 346–348 | Negative alignment payment amount | M# message; no explicit raise at this branch |
| E14 | A02 423–426 | Recalculation type outside 3/4 | Message and document clear; no explicit immediate return at check; NULL behavior separate |
| E15 | A02 470–484 | Matching plan row lookup fails during interest recalculation | Message and document clear; verify corresponding plan rows |
| E16 | A02 535–539 | Floating-rate coverage not resolved for the relevant plan date | R helper, followed by loop exit; verify intervals and date coverage |
| E17 | A02 1483–1488 | Type 1/2 with special/editable schedule | Message only at check; approved compatibility rules require verification |
| E18 | A02 1889–1895 | Type 1/2 with standard schedule in repayment generation | Message at check; do not assume unconditional termination |
| E19 | A02 1993–2001 | Type 2, same annuity and multiple floating-rate intervals | Generic message, document clear and Finalize; verify compatibility |
| E20 | A02 2227–2231 | DIRECT output path with tranche information | R helper; confirm supported caller/plan route |
| E21 | A02 2266–2274 | Unexpected plan-processing exception | Workspace cleanup attempt, cache reset and contextual R error; not explicit rollback |
| E22 | A02 2276–2285 | Payment account and loan currency mismatch | Clear amount and group 2 details; emit message; no explicit raise/return at check |
| E23 | A02 2336–2339 | Selected document is report error sentinel | Clear document and local finalization |
| E24 | A02 2634–2647 | Proposed schedule lookup fails | Message; verify configured schedule and dependent fields |
| E25 | A02 2790–2808 | Ordinary allocation helper fails | Message, document clear and Finalize |
| E26 | A02 2965–2974 | Unexpected dynamic field-processing exception | Message, JSON finalization and logging; no explicit re-raise |

Some routines issue a message and continue unless the external helper interrupts execution. Do not certify that every message blocks submission or leaves staged data unchanged. A02's local Finalize exception is a UI-response control path and may also represent intentional early exit; it is not inherently a failed financial transaction. The dynamic field controller has no direct proof of final approval. Floating-rate/stop detail fallback behavior and actual client rendering remain subject to runtime review.

### 5.4.3 Persistence, report and transaction failures

| ID | Source | Trigger or observed symptom | Handling / review target |
|---|---|---|---|
| E27 | A11 110–196 | Original header checksum does not match | Explicit ORA-20001; review current saved record and authorized reload/concurrency procedure |
| E28 | A11 CRUD; A13 462–570 | DML, conversion or collection apply fails | Exception propagation; no local general recovery; confirm save/commit state |
| E29 | A20 40–101 | Feature lookup/evaluation fails | FALSE fallback; distinguish inactive feature from failure |
| E30 | A20 116–150 | Operation-specific LOV SQL cannot be resolved | NULL fallback; confirm configuration through authorized support |
| E31 | A20 152–256 | Missing or failed pipelined LOV query | ERR result row; verify consumer and safe user-facing diagnostic handling |
| E32 | A22 1972–1980, 2108–2123 | LOV result rendering/lookup exception in relevant handler | Empty result response and logging; verify actual failed lookup vs no eligible records |
| E33 | A22 1741–1747 | Dynamic action dispatcher exception | Error response, private JSON finalization and debug; client behavior unverified |
| E34 | A04–A10 JUSTDOIT | Detail controller transaction error | Log, mark transaction error and re-raise; verify surrounding rollback/recovery |
| E35 | A04–A10 SET_MULTI_ITEM | Detail UI callback error | JSON finalization and logging, no explicit re-raise |
| E36 | A02 1443–1457 | Main transaction controller exception | Cache reset, broker error state and R delegation; outer transaction outcome unknown |
| E37 | A02 1298–1322 | Journal erasure failure or error result | Delegated service; verify accounting outcome and error contract (Stage 5.3) |
| E38 | A01 24841–24842; page 3 submit processes | Form row fetch or server process failure | Configured notification location; confirm actual UI and error handler behavior |

No single Oracle error number is assigned to R, M# or external helper calls. ORA-20001 is explicitly present in the header checksum and collateral application-error calls, but it is not a unique business-error identifier. Diagnostic rendering, localization, log retention and access are external to the reviewed code.

### 5.4.4 Inactive checks (not current validation behavior)

| Source | Control | Status |
|---|---|---|
| A02 684–688 | GNI_2204_LIMIT | Unreachable condition includes 1=2 |
| A02 712–715 | GNI_2204_MORTGAGE_LOAN_RESTRICTION | Commented-out validation |
| A02 2345–2347 | Initial plan diagnostic | Unreachable condition includes 1=2 |

This is not evidence that equivalent controls are absent in other layers. Inactive controls are retained as review context rather than test expectations of the active controller.

### 5.4.5 Shared-service failures and approved escalation

Accounting query preparation, group mapping, conditional journal generation, currency calculation, posting, plan control and reversal may fail in shared services. The current implementation of these services is not part of the directly reviewed A01/A02/A04–A13/A20/A22 error inventory. Cross-reference [central loan error handling](../../loan-api/error-handling.md) and [tranche error handling](../../loan-tranche-api/error-handling.md), and the Stage 5.1–5.3 sections. The local controller's error state does not establish durable rollback or ledger consistency. In a controlled test, record the operation and stage, expected validation/result, observed response, broker state, persistence state and relevant accounting/plan outcome; retain sensitive identifiers and logs only in authorized internal records. A financial operation with uncertain outcome should be reconciled by the responsible owner before retry or repair.

The catalog has 38 documentation entries plus three inactive controls; it is a curated source-path register, not an exhaustive list of Oracle exceptions or every possible runtime failure. No error was reproduced, no production incident was diagnosed, and no runtime fix was attempted. Stage 5.5 will consolidate the accumulated QA scenarios into an acceptance matrix with explicit not-run status and reviewer ownership.

## Stage 5.5 — Consolidated QA register

The [QA and acceptance matrix](qa-matrix.md) consolidates the previously distributed review scenarios into 90 case IDs: 27 operation cases, 25 system/integration cases and 38 error cases covering E01–E38. Earlier stage-specific tables remain as detailed review context. Priorities and reviewer roles are proposed; each case is NOT RUN with no actual result or decision. The three inactive controls are excluded from active error case counts. No production diagnostic data or executed test evidence is published.

## Stage 5.6 — Support and business review

The consolidated [user guide](user-guide.md#when-an-operation-reports-an-error) distinguishes error symptoms from approved recovery. The [business validation register](business-validation.md) requests confirmation of workflow, message translations, support procedures and actual error outcomes. No diagnostic logs or test results were supplied in this substage; all QA cases remain NOT RUN.

## Stage 6 — Final review boundary

The 38-entry error catalog and three inactive controls are retained for review. No actual error was reproduced or operational recovery certified. The final source spot-check and publication limits are documented in the [final audit](README.md#stage-6-final-documentation-audit-and-handoff).
