# Screen 2204 — Error Handling and QA

[← Screen 2204 overview](README.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Source review in progress — Stage 5.3 (reversal and transaction recovery; static review).** Business-rule, configuration and runtime reconciliation remain pending.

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
