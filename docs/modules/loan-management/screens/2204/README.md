# Screen 2204 — Loan Operations

[← Screen catalog](../README.md) · [Experience pilot](portal.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Static documentation complete for the supplied-source scope — review candidate.** Business, accounting, technical and runtime approval remain pending.

| Attribute | Source-observed value |
|---|---|
| APEX application ID | 2204 |
| Application name | LOAN_OPERATIONS |
| Display title | 2204-Kredit Üzrə Əməliyyatlar |
| APEX export release | 5.0.4.00.12 |
| Export date | 11 December 2026 |
| Main user-facing pages | 2 — report; 3 — operation form; 4 — manual allocation adjustment |
| Configured operation types | 27 distinct rows, caller 2204 |
| Application operation-list configuration | 21 distinct codes: 19 valid, 2 invalid; 6 catalog codes absent (A28) |
| Field metadata | 102 rows for application 2204 |
| Runtime / accounting validation | Not performed |

## Evidence register

Only the newly supplied December 11 materials are used for this stage. Earlier conversation files are not substituted. Line counts exclude trailing blank EOF lines where applicable.

| Source ID | Supplied artifact | Coverage / status |
|---|---|---|
| A01 | f2204.sql, full application export (26,362 physical lines) | Page and shared-component inventory; process sequencing and field-event inspection |
| A02 | KRD2204_0_API Body (2,976 lines) | Routine inventory and full SET_MULTI_ITEM field-change trace |
| A03 | KRD2204_0_API Specification (655 lines) | 12 active public routine declarations; commented alternatives excluded |
| A04–A10 | KRD2204_1_API through KRD2204_7_API Bodies | Seven detail-controller bodies, 1,595 physical lines; directly compared in Stage 4.2; specification files not supplied |
| A11 | APEX_KRD2204_0_API_P Body (378 lines) | Header persistence routines, DML and checksum contract directly reviewed in Stage 4.4 |
| A12 | APEX_KRD2204_0_API_P Specification (153 lines) | Seven public routine declarations including overloads, reconciled to Body in Stage 4.4 |
| A13 | APEX_KRD2204_0_COLL_P Body (675 lines) | Header collection lifecycle directly reviewed in Stage 4.3; 16 routines (4 functions, 12 procedures), independently recounted in Stage 6; specification not supplied |
| A14 | GLBL_#TABLE_FIELDS extract | All 102 rows reviewed; field/region/report rule register |
| A15 | LOAN_OPERATION_DESC extract | 27 rows, caller 2204; operation metadata |
| A16 | Inline APEX_KRD2204_0_COLL_V definition | Header collection column mapping and deletion-marker filter |
| A17–A19 | Three screenshots | Report, initial form and selected-operation form; observed in conversation only |
| A20 | LOAN_REPORT_API Body (1,043 physical lines) | 18 function definitions including the GET_LOAN_INFO overload; selected 2204-facing functions reviewed |
| A21 | EDITABLE_RPT Body (inline, current submission) | Both procedure bodies reviewed; specification and deployment tests not supplied |
| A22 | GLBL_LOV Body (3,155 physical lines) | Current server-side field, LOV, event dispatcher and response lifecycle reviewed for application 2204 |
| A23 | LOAN_OPERATION_VOUCHER extract (current submission) | 129 unique template rows; 10 operation codes; 73 operation/group pairs; directly reconciled in Stage 5.1 |
| A24 | LOAN_ACC_TYPES_PR extract (inline, current submission) | 32 supplied account types; configuration scope, not deployed inventory |
| A25 | Two LOV_DEFINITIONS rows (inline, current submission) | Operation and operation-document lookup definitions |
| A26 | Maintainer's current follow-up query results and local configuration explanation | DISBURSE_LOAN voucher lookup and PEN_INT/NPL_PEN_INT account lookup both returned no rows; reported by maintainer, not independently executed |
| A27 | LOV_USR_ROL_APP_PROD_FNC (inline, current submission) | Operation-list function reviewed; application configuration reconciled in A28 |
| A28 | Maintainer-supplied APP_TRN_LIST query result for application 2204 | 21 unique codes, 19 valid and 2 invalid; reported configuration snapshot, not independently executed or a runtime LOV trace |

The raw source, configuration extracts and screenshots are not committed. Screenshots contain environment and customer/account information and must be sanitized before authorized publication. No credentials, session identifiers, internal host addresses, customer identifiers or real balances are reproduced.

## Documentation

- [User Guide](user-guide.md)
- [Business Workflows](business-workflows.md)
- [Technical Reference](technical-reference.md)
- [Error Handling and QA](error-handling.md)
- [QA and Acceptance Matrix](qa-matrix.md)
- [Business Validation Register](business-validation.md)

## Documentation stages

| Stage | Scope | Status |
|---|---|---|
| 1 | Source inventory, app/page map, initial metadata and UI observations | Complete |
| 2 | Field conditions, LOVs, dynamic changes and per-page execution order | Static review complete; feature evaluator, editable report adapter and GLBL_LOV server-side dispatch documented; client/runtime validation pending |
| 3 | Operation configuration catalog and source-backed operation workflows | 27/27 operation source profiles documented — static catalog complete (including configuration-only and partial profiles); supplied voucher/account/LOV and application operation-list metadata reconciled; external callers and runtime verification pending |
| 4 | Controller, collection and transaction lifecycle; shared API links | Static review complete for supplied sources (4.1–4.6); shared call sites mapped; broker orchestration, detail collection/persistence internals and external implementation/runtime evidence remain open |
| 5 | Posting, plan changes, errors, QA and sanitized user guide | Static deliverables complete for supplied scope (5.1–5.6); 90 QA cases NOT RUN; 14 business decision areas pending |
| 6 | Synchronization, source cross-check and strict build | Static audit complete for checked scope; final revision CI result must be confirmed |

The catalog is not an assertion that every configured operation is selectable, authorized or executable on this screen. A28 establishes 19 configured valid operation-list candidates; 2 invalid and 6 absent catalog operations are not standard list candidates in this snapshot. Actual runtime output and authorization remain unverified. See [operation-list reconciliation](technical-reference.md#application-operation-list-reconciliation-a28).

## Operation documentation progress

| Group | Documented source profiles | Remaining |
|---|---:|---:|
| Disbursement and accounts | 3 | 0 |
| Payment and closure | 5 | 0 |
| Limit management | 3 | 0 |
| Schedule and restructuring | 6 | 0 |
| Interest and penalty | 6 | 0 |
| Write-off and legal | 4 | 0 |
| Total | 27 | 0 |

A profile is a static source-derived operation description, not a runtime certification. See [Stage 3.1](business-workflows.md#stage-31-disbursement-and-account-creation), [Stage 3.2](business-workflows.md#stage-32-payment-and-closure), [Stage 3.3](business-workflows.md#stage-33-limit-management), [Stage 3.4](business-workflows.md#stage-34-schedule-and-restructuring), [Stage 3.5](business-workflows.md#stage-35-interest-and-penalty) and [Stage 3.6](business-workflows.md#stage-36-write-off-and-legal). Supplied voucher and account-creation metadata are now reviewed; missing mappings, product-specific parameters and external entry paths remain pending. Existing shared-package references are reused as documentation links, not as newly reviewed older source files.


## Stage 4 — Controller and collection review

| Substage | Scope | Status |
|---|---|---|
| 4.1 | Main controller (A02/A03) | [Static review complete](technical-reference.md#stage-41-main-controller) |
| 4.2 | Detail controllers (A04–A10) | [Static review complete](technical-reference.md#stage-42-detail-controllers) |
| 4.3 | Header collection management (A13; A01/A11 integration) | [Static review complete for header](technical-reference.md#stage-43-header-collection-management); detail collection bodies not supplied |
| 4.4 | Header persistence (A11/A12) | [Static review complete for header](technical-reference.md#stage-44-header-persistence); detail persistence and log-view DDL not supplied |
| 4.5 | Observed end-to-end transaction lifecycle (A01/A02/A04–A13) | [Static boundary map complete](technical-reference.md#stage-45-transaction-lifecycle); approval/broker internals unverified |
| 4.6 | Shared-service integration (A02/A20/A22 and existing API references) | [Static call-site map complete](technical-reference.md#stage-46-shared-api-integration); external contracts remain open |

These substages are a proposed review structure, not a verified runtime implementation. Stage 4.1 directly reopens the current December 11 controller body and specification. Runtime test evidence, framework implementations and formal business/accounting approval remain outstanding.

Stage 4.2 directly reopens A04–A10 and cross-checks their data responsibilities against A01/A02. The seven bodies have 19 routine definitions each. No corresponding package specifications or independent broker invocation trace were supplied. The next review concerns collection creation, row markers and persistence boundaries.

Stage 4.3 directly reopens A13, A01 and relevant A11 routines. A16 is retained as a previously recorded inline view reference, not a newly retrieved full definition. The seven detail collection packages are distinct from A04–A10 detail controllers; their bodies and specifications are not supplied. The next review is header persistence (4.4).

Stage 4.4 directly reopens A11/A12 and checks their header collection integration against A13/A01. The header persistence interface and body reconcile at source level. The underlying log-view definition, triggers, constraints, key generation and detail persistence implementations remain unavailable; actual concurrency and transaction outcomes are not certified. The next substage is the end-to-end transaction lifecycle (4.5).

Stage 4.5 directly reopens A01 and A02, integrating the preceding header/detail review results. The APEX submission-to-broker handoff and controller entry contracts are separately established; the intervening broker dispatch, approval policy, lock implementation and final commit/rollback contract remain unverified. No assumption is made that CREATE/SAVE automatically approves or posts an operation. The next substage is shared-service integration (4.6).

Stage 4.6 directly reopens A02, A20 and A22. Existing LOAN_API and LOAN_TRANCHE_API documentation links were checked against their published anchors, but their underlying source bodies were not reopened as current December 11 evidence. Stage 4 is complete only within the supplied-source static review scope. Stage 5 will reconcile accounting, plan changes, error handling and QA; approval and runtime certification remain pending.


## Stage 5 — Accounting, plan and verification

| Substage | Scope | Status |
|---|---|---|
| 5.1 | Accounting and voucher architecture | [Static reconciliation complete](technical-reference.md#stage-51-accounting-and-voucher-architecture) |
| 5.2 | Payment plan changes | [Static reconciliation complete](technical-reference.md#stage-52-payment-plan-changes) |
| 5.3 | Reversal and transaction recovery | [Static boundary review complete](technical-reference.md#stage-53-reversal-and-transaction-recovery)
| 5.4 | Error handling | [Static error catalog complete](error-handling.md#stage-54-error-handling-catalog) |
| 5.5 | Functional and technical QA | [Test design complete](qa-matrix.md); 90 cases NOT RUN |
| 5.6 | User guide and business validation | [Guide consolidated](user-guide.md); [14 review areas pending](business-validation.md) |

Stage 5.1 directly reopened A02, A15 and A23, parsed all 27 operation records and 129 voucher records, and reconciled aggregate configuration counts and debit/credit roles. The central journal-service documentation is inherited, not a fresh audit of the current shared package implementation. No accounting execution, actual GL balance reconciliation or analyst sign-off has occurred. The detailed raw accounting configuration is intentionally not reproduced in the public repository.

Stage 5.2 directly reopens A02, A14, A15 and the relevant A01 item declarations. All 27 operation codes are reconciled against the ordinary-plan feature and separate plan-control flag. Eleven operations configure the conditional ordinary-plan feature, and 23 configure plan control. The source does not certify a generated plan, current update-type lookup labels, shared calculation implementation or runtime accounting. The next substage is reversal and transaction recovery (5.3).

Stage 5.3 directly reopened A02 and A15, and checked transaction-related statements in A01/A11/A13. All 27 deletion-control flags and the five distinct ordinary snapshot targets were reconciled. Existing central LOAN_API and LOAN_TRANCHE_API reversal references were reopened, not their current package bodies. The local controller erasure path and the shared loan deletion API are distinct. Actual recovery, authorization, accounting reversal and final transaction ownership remain unverified. The next substage is error handling (5.4).

Stage 5.4 directly reopens A01/A02, the detail controller bodies (A04–A10), A11/A13 and relevant A20/A22 error paths. The catalog separates business errors, UI messages/finalization, report fallback values, persistence exceptions and transaction error propagation. The deployed message translations, framework helper implementations, actual error logs and runtime recovery results are not supplied. Detailed diagnostic payloads remain internal. Next: functional and technical QA (5.5).

Stage 5.5 consolidates the prior source-derived findings into 90 proposed acceptance cases (27 operation, 25 system/integration, 38 error). Priorities and review roles are proposals; actual results and sign-off remain blank. All cases are NOT RUN. Next: user guide and business validation (5.6).

Stage 5.6 consolidates the existing source-derived guide into a user-facing review draft covering all 27 codes, and adds a separate business decision register with 14 pending review areas. Original screenshots were not re-opened or sanitized; no image was added. All 90 QA cases remain NOT RUN. Stage 5 static deliverables are complete for the supplied scope; no business, accounting, technical or QA sign-off is recorded. Stage 6 final audit and strict build are next.


## Stage 6 — Final documentation audit and handoff

**Review candidate, 11 December 2026.** The supplied-source static documentation and test design are complete within the explicitly recorded scope. The approval package is not a certification of deployed loan operations, accounting, authorization or transaction recovery. Review on the feature branch; no merge has been authorized.

### Audit evidence and scope

| Check | Result |
|---|---|
| Source inventory | 18 original file-backed artifacts (A01–A15, A20, A22, A23) available in the review workspace; physical line counts independently recounted. Inline/screenshot/reported evidence A16–A19, A21, A24–A28 remains inherited, not freshly recovered. |
| Configuration recount | A14: 102 field rows; A15: 27 operation rows, 11 voucher queries, 11 conditional ordinary-plan features, 23 plan-control Y and 25 deletion-control Y; A23: 129 templates, 73 operation/group pairs, 29 unique group names. |
| Voucher consistency | 4 requirements, 39 sequence values, 55 both-side local-amount mappings, 40 differing nominal amount source names; template multiplicities reconcile to 129. |
| Controller and persistence | A02: 22 top-level routines plus nested GET_FACTOR; A03: 12 active public declarations; A04–A10: 19 definitions each; A11/A12: seven routine definitions/declarations each; A13: corrected to 16 routines (4 functions, 12 procedures). A13 four explicit commits including one autonomous routine; no explicit commits in the main/detail/header persistence bodies. |
| Source spot-check | A02 validation (642–726), erasure/booking and history (1246–1457), commission and tranche boundaries (1045–1069, 1195–1206), plan error/cleanup and currency check (2266–2285); A11 checksum mismatch (194); A13 routines, marker transitions and refresh boundary. Full independent line-by-line re-audit of all packages was not performed. |
| Documentation coverage | Seven Markdown documents, 27 operation profiles, 38 error catalog entries plus three inactive checks, 90 proposed QA cases and 14 pending business review areas. |
| Link and anchor review | Baseline commit e823157: 285 relative Markdown link occurrences checked against repository paths, explicit IDs and normalized heading slugs, including six linked external-to-screen documentation files; no unresolved targets in that scan. This is not a browser crawl. |
| Diagram and Markdown structure | Baseline: 14 Mermaid fences in the two detailed references; all code-fence counts even. Mermaid client-side rendering was not executed. |
| Publication hygiene | Baseline pattern scan found no obvious raw package/APEX export, XML dump, private-key block, literal IP URL or quoted secret assignment in the seven screen Markdown files. No screenshot or raw artifact is present in the screen assets directory. Automated screening is not a formal confidentiality review or approval to publish company material. |
| Strict MkDocs | Baseline e823157 passed the repository GitHub Actions workflow running `mkdocs build --strict` ([run 48764686308](https://github.com/SadayCb/gni-documentation-poc12.0/actions/runs/48764686308)). The final audit revision requires its own successful workflow run. Check the branch's latest exact-commit build before handoff. |
| Runtime and approval | 0/90 tests executed; 14/14 business decision areas pending; named reviewers unassigned. |

### Corrections made during final audit

- Corrected A13 routine count from 15 to 16 (4 functions, 12 procedures); the previous register already listed the 16 distinct definitions.
- Synchronized the screen, module and navigation status to a static review candidate, retaining the draft/approval boundary and earlier guide anchors.
- Preserved the distinction between operation-list validity, actual availability and authorization; static call paths and runtime outcomes; preparation and posting; deletion and reversal; document approval and production acceptance.

### Review package and remaining gates

Start with the [User Guide](user-guide.md) and [Business Validation Register](business-validation.md) for analyst review, then use [Business Workflows](business-workflows.md), [Technical Reference](technical-reference.md), [Error Handling](error-handling.md) and the [QA and Acceptance Matrix](qa-matrix.md) for evidence and acceptance. Keep detailed internal configurations, test fixtures, screenshots and actual financial evidence within the authorized company environment. This repository is public; company authorization and private review access should be confirmed before broader sharing.

Outstanding: current broker and shared API implementations, role/approval matrix, detail collection/persistence bodies/specifications, physical schema/trigger and temporary-table contracts, source material available only as earlier inline/report observations, exact schedule-update labels and translated messages, approved sanitized screenshots, and actual synthetic plan/journal/reversal/recovery evidence. See BV-01–BV-14 for decisions and the QA matrix for execution. No test result or approval is inferred from source review or a successful build.
