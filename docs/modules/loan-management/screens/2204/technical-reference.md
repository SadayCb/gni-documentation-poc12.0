# Screen 2204 — Technical Reference

[← Screen 2204 overview](README.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Source review in progress — Stage 1 (source inventory and initial architecture).** Business-rule, configuration and runtime reconciliation remain pending.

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
