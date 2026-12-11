# Screen 2204 — Error Handling and QA

[← Screen 2204 overview](README.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Source review in progress — Stage 2 (dynamic field configuration and interaction trace).** Business-rule, configuration and runtime reconciliation remain pending.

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
