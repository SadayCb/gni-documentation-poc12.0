# Screen 2204 — Business Workflows

[← Screen 2204 overview](README.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Source review in progress — Stage 2 (dynamic field configuration and interaction trace).** Business-rule, configuration and runtime reconciliation remain pending.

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

The operation/document selection and allocation events are now traced in [Technical Reference — Dynamic field configuration](technical-reference.md#stage-2-dynamic-field-configuration). A configured operation's existence alone does not establish that a user can select it or that each feature is active. The detailed 27-operation review is the next stage.

## Feature and lookup evaluation — confirmed source behavior

The current LOAN_REPORT_API Body (A20) establishes the operation feature evaluator and loan lookup helper behavior. Multi-feature conditions are not general OR expressions: literal Y returns immediately; other values update the local result and continue. Missing configuration or evaluation errors can return FALSE. The two operation LOV helpers distinguish new-entry from existing-document view context and have different return contracts. See [supplemental review](technical-reference.md#supplemental-review-feature-evaluator-and-editable-reports). Operation-level eligibility and the 27-operation review remain pending.

## Confirmed server-side operation selection

The current GLBL_LOV Body (A22) confirms that the application 2204 LOV_OPER_DOC_NO search resolves operation-specific SQL through LOAN_REPORT_API.GET_LOAN_LOV_SQL, falling back to the configured LOV definition. A selected document then participates in the field-event dispatcher, configured controller callback and dynamic mask evaluation. These are separate search and event paths. See [GLBL_LOV server-side framework](technical-reference.md#supplemental-review-glbl_lov-server-side-framework) for the verified source trace and remaining deployment requirements. The 27 individual operation reviews remain pending.
