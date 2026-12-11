# Screen 2204 — User Guide

[← Screen 2204 overview](README.md) · [Documentation standard](../../screen-documentation-standard.md)

**Status: Source review in progress — Stage 5.5 (QA acceptance matrix; test design only).** Business-rule, configuration and runtime reconciliation remain pending.

## Observed screens

Three supplied screenshots establish the following initial UI states. The guide records only visible labels and generic observations; no account, customer, balance or environment values are retained.

| Screen | Observed UI |
|---|---|
| Report (page 2) | Loan Operations heading, search controls, options, instruction button and add (+) control; empty result state prompts the user to add information |
| Initial form (page 3) | Operation section, operation type, document number, amount, memorandum and description; Cancel and Create controls |
| Selected TRANCHE form (page 3) | Operation, Account Information, Current Account, Balances and Loan Schedule sections; additional tranche and commission-related fields |

## Initial navigation

The report's CREATE control redirects to page 3 with CREATE_MAIN (source A01, page 2). The initial form screenshot shows the operation type as required. Selecting an operation and a document can change visible fields and regions. The screenshot with TRANCHE selected shows additional account and balance information; this is one observed form state, not a guarantee for every product or operation.

| Visible label | English meaning |
|---|---|
| Əməliyyat Növü | Operation type |
| Sənəd № | Document number |
| Əməliyyat Məbləği | Operation amount |
| Memorandum | Memorandum |
| Açıqlama | Description |
| Hesab Məlumatları | Account information |
| Bölgülənmə Növü | Allocation type |
| Cədvəl Yenilənməsi | Schedule update |
| Cari hesab | Current account |
| Filial / Müştəri № / Sub | Branch / customer / subaccount |
| Qalıqlar | Balances |
| Kredit cədvəli | Loan schedule |
| İmtina / Yarat | Cancel / Create |

Visible labels are taken from supplied screenshots; the full field requirements and conditional behavior belong to the [Technical Reference](technical-reference.md). No successful creation, approval, accounting posting or reversal was demonstrated. Detailed instructions will be added after source trace and authorized screenshot sanitization.

**Sources:** A01, A14, A17–A19 (see [source register](README.md)).

## Conditional form behavior — static review

The supplied metadata marks operation, document and description required. Document lookup is operation-dependent. Payment-account fields become required with PYMT_ACC; amount, allocation, commission and tranche fields depend on their own conditions. The controller initializes document-specific values and can regenerate allocation/plan previews when applicable. Current and proposed loan information are separated, with schedule, maturity, rate and stop fields controlled by feature rules. See [dynamic field configuration](technical-reference.md#stage-2-dynamic-field-configuration) for the complete rule register. The user guide still awaits operation-specific trace and authorized sanitized screenshots; these conditions are not proof of UI permissions or successful creation.

## Schedule preview

The loan-schedule region reads the current operation's staged KRD2204_1 collection through a reporting helper. The preview summarizes regular and transit principal and interest plus overdue amounts; deleted rows are excluded. A displayed preview is not evidence that the permanent loan plan was updated. Editable report presentation and collection updates use separate framework helpers; successful saving still requires operation-specific verification.

## Document lookup and dependent field changes

The operation-document search is configured specifically for application 2204. It can use the selected operation's loan lookup rules, with the configured default lookup as fallback. Search results are limited to 100 rows per response. Field events can recalculate required/read-only/disabled masks and refresh related controls; exact visual behavior depends on client interpretation and operation configuration. These are source-observed mechanics, not confirmation of authorization or successful transaction execution.

## TRANCHE — observed entry context

The supplied selected-operation screenshot shows TRANCHE with document selection, operation amount, account information, current/payment account, balances and loan schedule. Start from the report's add action, choose the operation and an eligible document, review the amount and payment account, and review the applicable tranche, commission and plan information. The observed screen contains a Create action, but no successful submission or approval was demonstrated. See [TRANCHE business profile](business-workflows.md#tranche) for conditional behavior. Detailed submission and recovery instructions await verified workflow evidence. No manual guide is asserted for DISBURSE_LOAN or CREATE_ACCOUNT because their upstream entry and UI availability are not verified.

## Repayment and closure — source-derived guide outline

PAYMENT and WOFF_PAYMENT have operation-dependent document lookup, amount, payment-account and allocation controls. Review the applicable account detail and payment-plan preview before submission. LP_PAYMENT has separate legal-account eligibility and payment-account controls. CLOSE derives its amount from closure balances; do not treat it as an ordinary partial repayment. AUTO_PAYMENT is described as a background collection service, not a verified manual Create workflow. A28 marks PAYMENT, WOFF_PAYMENT, LP_PAYMENT and CLOSE valid; AUTO_PAYMENT is absent from the reported application list. Actual selection depends on caller context, and no successful submission or closure was demonstrated. See [Stage 3.2 operation profiles](business-workflows.md#stage-32-payment-and-closure).

## Limit operations — source-derived guide outline

For a supported and authorized INCREASE_LIMIT or DECREASE_LIMIT operation, the configured document selection targets an open loan with an active limit account. Review the requested amount and account information; the limit change is distinct from a loan repayment. Actual operation visibility, valid amount constraints, booking outcome and approval steps remain subject to verified deployment behavior. CLOSE_LIMIT has no verified manual workflow in the supplied sources. See [limit management](business-workflows.md#stage-33-limit-management).

## Schedule and restructuring — source-derived guide outline

For a configured and authorized UPD_SCHEDULE, CHANGE_END_DATE or REST operation, select an eligible loan without tranche information. Review proposed schedule parameters; only fields enabled by the operation's features and field conditions can be expected to participate. Use the applicable recreate-schedule action and review the resulting preview before any authorized submission. UPD_SCHEDULE concerns schedule parameters; CHANGE_END_DATE concerns maturity; REST exposes broader proposed loan parameters. A preview is not a posted or approved restructuring. PROLONGATION and CAPITALIZATION are configured valid in A28, but no verified manual workflow is established for either; REST_WITH_FROZEN is absent from the reported application list. See [Stage 3.4](business-workflows.md#stage-34-schedule-and-restructuring).


## Interest and penalty — source-derived guide outline

Where available and authorized, STOP_INT and STOP_PEN_INT concern proposed stop intervals, while CHANGE_INT and CHANGE_PEN_INT concern rate information. Review applicable proposed values, interval scope and plan information. INT_REDEMP and PEN_REDEMP are invalid in the reported A28 operation list and therefore excluded by the standard validity filter. Their amount and allocation features are documented for source analysis only; no successful waiver or accounting path has been established. See [Stage 3.5](business-workflows.md#stage-35-interest-and-penalty). No new screenshot or successful execution was supplied.


## Operation availability — configuration snapshot

A28 reports 19 valid application-list candidates, two invalid and six catalog codes not listed. This is not a runtime availability or authorization test. The invalid forgiveness operations must not be presented as standard selectable actions in this configuration. Red display labels alone do not indicate inactive status. See [operation-list reconciliation](technical-reference.md#application-operation-list-reconciliation-a28).


## Write-off and legal — source-derived guide outline

WOFF, UN_WOFF and LEGAL_PROC are valid application-list candidates in A28. For an authorized workflow, review the eligible contract, applicable account details, proposed plan and stop intervals where configured, and accounting review requirements. WOFF changes status to written-off; UN_WOFF restores normal status but does not establish that all stops or reserve/category metadata are cleared. LEGAL_PROC recognizes a separate legal-principal amount, not a normal repayment. DEL_FROM_NPL is absent from the supplied application list and has no verified manual workflow; do not present it as equivalent to restoration. See [Stage 3.6](business-workflows.md#stage-36-write-off-and-legal). No successful execution or new screenshot has been supplied.


## Controller processing boundary

The application distinguishes validation/preparation from applying and posting an operation. A successful preview or validation is not evidence of final execution, approval or durable database commit. Closure-related operations have a distinct booking/application order. See [common controller lifecycle](business-workflows.md#stage-41-common-controller-lifecycle). Exact UI approval and rejection steps require the remaining workflow review and authorized runtime evidence.


## Detail information on the operation form

The operation form separates current loan information, proposed changes, plan, allocation, floating-rate and stop intervals, and tranche details. Which sections are available depends on operation features. A displayed or edited detail record is staged information; the individual detail controller's booking-step hook is not proof of financial posting. See [master/detail responsibilities](business-workflows.md#stage-42-masterdetail-responsibilities). Actual save, approval and cancellation behavior remains subject to collection/persistence and runtime review.


## Staged changes and save

Form changes are staged in APEX collections; saving invokes a separate persistence process. New and previously stored rows have different deletion handling. A successful collection save does not itself establish transaction approval, posting or financial completion. The exact behavior of cancellation, retry after a partial save and concurrent edits requires runtime confirmation. See [header collection and save boundary](business-workflows.md#stage-43-header-collection-and-save-boundary).


## Concurrent changes and saved operation information

The header persistence layer compares an original checksum during the normal checksum-enabled collection update path. A concurrent-change error means the saved information should be reviewed and reloaded through the approved workflow before retrying; the exact UI recovery steps remain unverified. A successful header save is distinct from financial completion. See [header persistence boundary](business-workflows.md#stage-44-header-persistence-boundary).


## Creating, amending and reviewing an operation — source-derived flow

1. From the operation list, use the add control for a new operation or open an existing row where authorized.
2. Select the operation type and eligible loan, complete applicable fields and review the generated allocation or repayment-plan preview.
3. Use Create or Apply as applicable; the form presents a confirmation prompt after client-side checks.
4. On successful normal page processing, the application returns to the operation list. Confirm the transaction's actual workflow state through the approved business process before treating it as completed.

A confirmation prompt or return to the report does not establish approval or posting. The supplied export does not establish the actual approval screen, rejection path or exact cancellation/lock-release behavior. Delete is a separate controlled action and is not interchangeable with cancellation. The manual allocation screen stages account details and has a Close-labelled SAVE control; no independent financial posting is established. See [operation lifecycle](business-workflows.md#stage-45-operation-lifecycle-and-approval-boundary). These steps are based on source, not a demonstrated successful end-to-end execution.


## Shared processing services

The operation form uses common loan, tranche, report and transaction services. The applicable allocation, schedule, account changes and documents depend on the operation and caller. A calculated preview or completed form request is not confirmation of posting or approval. See the [shared integration map](technical-reference.md#stage-46-shared-api-integration) for technical ownership. No new runtime user steps were established by this substage.


## Accounting review after operation submission

Depending on the operation, configured accounting entries may be prepared before actual posting. Some operations change loan parameters or plans without a dedicated voucher query. A successful form save, preview or validation alone is not financial completion. Confirm the authorized transaction and accounting status through the approved workflow. See [accounting business review](business-workflows.md#stage-51-accounting-business-review). Detailed account mappings and ledger examples require internal analyst approval; no verified posting screenshot is available.


## Reviewing the repayment plan

Where the operation supports a plan preview, review the applicable dates, principal and interest amounts, paid amounts and remaining balances before submission. For tranche-enabled loans review the separate tranche information. An operation may update contract terms, penalty intervals or balances without enabling the ordinary plan preview. The schedule update option must follow the approved product and operation rules; exact configured labels and runtime outcomes have not been verified. A preview is staged data, not proof of permanent plan replacement or approval. See [payment plan business review](business-workflows.md#stage-52-payment-plan-business-review).


## Cancellation, deletion and reversal

Cancel leaves the form through the configured navigation path; it is not confirmation that a posted operation was reversed. Where the approved workflow allows deletion of an existing operation, the system has separate business restoration, accounting and history processing. The source does not establish the full approval, date eligibility, recovery or journal reversal policy. Do not assume that the opposite business operation (for example, restoring a written-off loan) is equivalent to deleting the original transaction. Confirm the actual outcome through the responsible workflow and accounting owner. See [reversal business review](business-workflows.md#stage-53-reversal-and-recovery-business-review). No verified end-user reversal procedure or successful runtime screenshot was supplied.


## When an operation reports an error

If the form reports invalid loan selection, amount, schedule choice or incompatible account currency, review the applicable operation and input values through the approved workflow. If an update reports a concurrent change, review the currently saved record and use the approved reload process rather than overwriting it. An empty lookup is not necessarily proof that no eligible loan exists. If an error occurs during saving, approval, posting, deletion or reversal, check the actual transaction status and consult the responsible support/accounting owner before submitting again. Do not assume the failed request was rolled back or that a second submission is harmless. Record the operation type, business date, stage and a permitted transaction reference in the authorized support channel; avoid customer or diagnostic data in public channels. See [error catalog](error-handling.md#stage-54-error-handling-catalog). These are review guidelines, not a runtime-verified support procedure.

## Review and acceptance status

The [QA and acceptance matrix](qa-matrix.md) is a proposed internal validation plan, not a list of completed tests. User guide instructions remain source-derived and must be reviewed against authorized runtime evidence. Business and accounting approval is pending.
