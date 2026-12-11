# Screen 2204 — User Guide

[← Screen overview](README.md) · [Business validation](business-validation.md) · [QA matrix](qa-matrix.md)

**Status: Static review candidate — not runtime-verified or approved for production use.**

## Screen overview

Screen 2204 (Loan Operations / Kredit Üzrə Əməliyyatlar) supports configured credit operations, including disbursement, repayment, changes to loan terms, limit management, write-off and legal-debt operations. This guide is intended for authorized loan operations staff and business reviewers. Actual roles, product-specific rules, approval steps and current deployment availability must be confirmed internally before operational use.

Sources: A01 application export, A14 field metadata, A15 operation configuration, A17–A19 previously recorded screenshot observations and A28 reported application list; supported by the preceding controller and configuration review. The original screenshots were not reopened for this consolidation, and no new or sanitized images have been supplied. No screenshots, customer data or internal account values are published.

## Observed screens

| Page | Function | Evidence and limitation |
|---|---|---|
| 2 | Operation report | Previously observed heading, search/options, instruction and add (+) controls; export uses logical business date |
| 3 | Operation form | Previously observed operation, document, amount, memorandum and description; selected TRANCHE showed account/balance/schedule areas |
| 4 | Manual allocation | Export-observed auxiliary account allocation form; exact runtime return and persistence behavior pending |

The layout is operation-, product- and context-dependent. The observed TRANCHE form does not establish identical fields for every operation.

## Initial navigation

<a id="creating-amending-and-reviewing-an-operation-source-derived-flow"></a>

1. Open the operation report and confirm the logical business date and intended transaction scope.
2. For an authorized new operation, select the add (+) control. For an existing operation, open the corresponding row in the permitted view/edit mode.
3. Select the operation type and eligible document. Review populated current-loan information and the applicable fields.
4. Enter approved values; review dependent account allocation, proposed terms, tranche details and schedule preview when available.
5. Use the applicable Create or Apply action. Review the confirmation dialogue before submitting.
6. After normal return to the operation report, verify the actual workflow/accounting outcome through the approved process. A saved record or confirmation prompt alone does not establish approval or posting.

Steps 1–6 are based on source and earlier UI observations, not a demonstrated successful end-to-end transaction. Exact approval/rejection screens, role assignments and release of locks have not been established. See [operation lifecycle](business-workflows.md#stage-45-operation-lifecycle-and-approval-boundary).

## Fields and controls

<a id="conditional-form-behavior-static-review"></a>
<a id="detail-information-on-the-operation-form"></a>
<a id="document-lookup-and-dependent-field-changes"></a>

| Observed label | English meaning | Review guidance |
|---|---|---|
| Əməliyyat Növü | Operation type | Required in supplied metadata; determines applicable lookup and features |
| Sənəd № | Document number | Required; choose an eligible document using configured lookup |
| Əməliyyat Məbləği | Operation amount | Operation-specific; may be derived, editable or unavailable |
| Memorandum | Memorandum | Review when required by the operation/product |
| Açıqlama | Description | Required in supplied metadata; review generated or entered description |
| Hesab Məlumatları | Account information | Review relevant accounts and balances |
| Bölgülənmə Növü | Allocation type | Standard/manual path where enabled |
| Cədvəl Yenilənməsi | Schedule update | Use approved configured choice; exact labels of update types unverified |
| Cari hesab | Current account | Review applicable payment/funding account |
| Filial / Müştəri № / Sub | Branch / customer / subaccount | Confirm selected account internally; do not share actual identifiers |
| Qalıqlar | Balances | Review applicable loan amounts and account information |
| Kredit cədvəli | Loan schedule | Review staged plan where supported |
| İmtina / Yarat | Cancel / Create | Cancel navigates away; Create submits the form under applicable conditions |

Payment-account fields become required when the applicable feature is enabled. Current and proposed information, schedule, rate, maturity, stop, tranche and commission controls are conditional. The supplied document lookup can use operation-specific rules or a configured default, with a limit of 100 results per response; empty results may also reflect a lookup failure. See [dynamic field configuration](technical-reference.md#stage-2-dynamic-field-configuration).

## Operation availability — configuration snapshot

| Availability in A28 | Count | Interpretation |
|---|---:|---|
| Valid | 19 | Configured list candidates, not proof of visibility, eligibility or authorization |
| Invalid | 2 | Excluded by standard validity filter |
| Absent | 6 | Not present in the supplied application list; external invocation may exist |
| Total | 27 | All operation profiles covered |

Red display labels alone do not indicate inactivity. Of the 19 valid candidates, PROLONGATION and CAPITALIZATION have partial profiles; their executable manual workflow has not been established. The remaining 17 have source-derived review guidance, not runtime-verified approval or execution steps. The [operation-list reconciliation](technical-reference.md#application-operation-list-reconciliation-a28) contains the detailed evidence.

## Operation guide

<a id="tranche-observed-entry-context"></a>
<a id="repayment-and-closure-source-derived-guide-outline"></a>
<a id="limit-operations-source-derived-guide-outline"></a>
<a id="schedule-and-restructuring-source-derived-guide-outline"></a>
<a id="interest-and-penalty-source-derived-guide-outline"></a>
<a id="write-off-and-legal-source-derived-guide-outline"></a>

Use the applicable approved workflow only. The following is a review checklist, not authorization to execute operations with unresolved scope. Test IDs refer to the [QA matrix](qa-matrix.md#operation-acceptance-cases-27).

### Disbursement and account creation

| Operation | A28 list | Purpose | Review before submission / scope limitation | QA case |
|---|---|---|---|---|
| [TRANCHE](business-workflows.md#tranche) | Valid | Disburse additional principal or create a tranche, as applicable. | Review eligible document, requested amount, applicable tranche/commission fields and plan/account preview. | OP-02 |
| [DISBURSE_LOAN](business-workflows.md#disburse-loan) | Absent | Initial disbursement; upstream entry unverified. | Do not use this as a manual action from the supplied list. | OP-01 |
| [CREATE_ACCOUNT](business-workflows.md#create-account) | Absent | Configured loan account creation; external entry unverified. | Confirm the approved upstream process. | OP-03 |

[Detailed business profiles](business-workflows.md#stage-31-disbursement-and-account-creation).

### Repayment and closure

| Operation | A28 list | Purpose | Review before submission / scope limitation | QA case |
|---|---|---|---|---|
| [PAYMENT](business-workflows.md#payment) | Valid | Repay eligible normal loan debt. | Review payment account, amount, allocation and applicable schedule preview. | OP-04 |
| [WOFF_PAYMENT](business-workflows.md#woff-payment) | Valid | Repay written-off debt. | Review written-off account balances, applicable allocation and accounting outcome. | OP-06 |
| [LP_PAYMENT](business-workflows.md#lp-payment) | Valid | Repay legal-process debt. | Review legal balance, funding account and amount; currency handling requires confirmation. | OP-07 |
| [CLOSE](business-workflows.md#close) | Valid | Settle and close eligible loan. | Review calculated settlement amount, balances, applicable commission and closure requirements. | OP-08 |
| [AUTO_PAYMENT](business-workflows.md#auto-payment) | Absent | Automated repayment orchestration. | Not a verified manual operation; confirm background service with the owner. | OP-05 |

[Detailed business profiles](business-workflows.md#stage-32-payment-and-closure).

### Limit management

| Operation | A28 list | Purpose | Review before submission / scope limitation | QA case |
|---|---|---|---|---|
| [INCREASE_LIMIT](business-workflows.md#increase-limit) | Valid | Increase recorded limit. | Review eligible loan with active limit and requested increase. | OP-09 |
| [DECREASE_LIMIT](business-workflows.md#decrease-limit) | Valid | Decrease recorded limit. | Review requested decrease and applicable limit evaluation. | OP-10 |
| [CLOSE_LIMIT](business-workflows.md#close-limit) | Absent | Reset limit; configuration-only profile. | No verified manual workflow. | OP-11 |

[Detailed business profiles](business-workflows.md#stage-33-limit-management).

### Schedule and restructuring

| Operation | A28 list | Purpose | Review before submission / scope limitation | QA case |
|---|---|---|---|---|
| [UPD_SCHEDULE](business-workflows.md#upd-schedule) | Valid | Change ordinary repayment schedule. | Review proposed dates, periods and grace settings; compare generated plan with current plan. | OP-12 |
| [CHANGE_END_DATE](business-workflows.md#change-end-date) | Valid | Change ordinary loan maturity. | Review proposed maturity and resulting plan-end date. | OP-13 |
| [REST](business-workflows.md#rest) | Valid | Restructure ordinary loan terms. | Review applicable schedule, maturity, rates, stops and plan. | OP-14 |
| [PROLONGATION](business-workflows.md#prolongation) | Valid | Partial profile; maturity-extension execution not established. | Confirm approved process before use; do not substitute CHANGE_END_DATE automatically. | OP-15 |
| [CAPITALIZATION](business-workflows.md#capitalization) | Valid | Partial profile; financial and plan effects not established. | Confirm approved accounting and plan contract before use. | OP-16 |
| [REST_WITH_FROZEN](business-workflows.md#rest-with-frozen) | Absent | Configuration-only profile. | No verified manual workflow. | OP-17 |

[Detailed business profiles](business-workflows.md#stage-34-schedule-and-restructuring).

### Interest and penalty

| Operation | A28 list | Purpose | Review before submission / scope limitation | QA case |
|---|---|---|---|---|
| [STOP_INT](business-workflows.md#stop-int) | Valid | Change interest-stop information. | Review proposed stop dates, scope and resulting ordinary plan. | OP-18 |
| [STOP_PEN_INT](business-workflows.md#stop-pen-int) | Valid | Change penalty-only stop information. | Review penalty interval and preserve unrelated stop groups. | OP-19 |
| [CHANGE_INT](business-workflows.md#change-int) | Valid | Change interest rate information. | Review applicable rate/interval information and ordinary or tranche result. | OP-20 |
| [CHANGE_PEN_INT](business-workflows.md#change-pen-int) | Valid | Change penalty rate information. | Review proposed penalty rate and confirm unrelated terms are preserved. | OP-21 |
| [INT_REDEMP](business-workflows.md#int-redemp) | Invalid | Partial interest-waiver profile; disabled in supplied list. | No standard manual action in the supplied configuration. | OP-22 |
| [PEN_REDEMP](business-workflows.md#pen-redemp) | Invalid | Partial penalty-waiver profile; disabled in supplied list. | No standard manual action in the supplied configuration. | OP-23 |

[Detailed business profiles](business-workflows.md#stage-35-interest-and-penalty).

### Write-off and legal

| Operation | A28 list | Purpose | Review before submission / scope limitation | QA case |
|---|---|---|---|---|
| [WOFF](business-workflows.md#woff) | Valid | Move eligible credit into written-off status. | Review risk eligibility, account/plan changes, stop information and accounting requirements. | OP-24 |
| [UN_WOFF](business-workflows.md#un-woff) | Valid | Restore normal loan status. | Review account/plan status mapping; do not assume all stop/category/reserve effects are undone. | OP-25 |
| [LEGAL_PROC](business-workflows.md#legal-proc) | Valid | Recognize legal-principal debt. | Review eligible document, legal amount and approved accounting treatment. | OP-27 |
| [DEL_FROM_NPL](business-workflows.md#del-from-npl) | Absent | Closure-related profile; external entry unverified. | Not a verified manual action or equivalent to UN_WOFF. | OP-26 |

[Detailed business profiles](business-workflows.md#stage-36-write-off-and-legal).

## Schedule preview

<a id="reviewing-the-repayment-plan"></a>

When the ordinary plan feature is enabled, review dates, principal, interest, paid amounts, outstanding amounts, status and applicable grace/stop/rate conditions against the current loan and approved proposed terms. The displayed staged plan summarizes configured account groups and excludes deleted rows. For tranche-enabled loans, use the applicable tranche-specific information; do not assume ordinary-plan logic applies.

The recreate-schedule control and update-type choices are conditional. The actual update-type display labels and approved choices are pending confirmation. A preview is not a permanent plan update, nor a ledger result. See [payment plan business review](business-workflows.md#stage-52-payment-plan-business-review).

## Save and approval

<a id="controller-processing-boundary"></a>
<a id="staged-changes-and-save"></a>
<a id="shared-processing-services"></a>
<a id="accounting-review-after-operation-submission"></a>

Form information is staged before saving. The page submits the header and detail information through the transaction framework. Validation can prepare journal data; actual application, posting and history are separate effects. Shared loan, tranche and accounting services perform applicable operations. The visible confirmation prompt is not financial approval.

Before treating an operation as complete, confirm the actual transaction state, approved workflow decision, applicable account/journal outcome and plan changes. CLOSED transaction state does not necessarily mean the loan itself is closed, and status alone is not proof of durable posting. No approval screen or successful runtime trace is supplied. See [transaction lifecycle](technical-reference.md#stage-45-transaction-lifecycle) and [accounting review](business-workflows.md#stage-51-accounting-business-review).

## Cancellation, deletion and reversal

Cancel is a navigation action; the actual lock-release and unsaved-change behavior still requires confirmation. Deletion and financial reversal must follow the approved workflow. The opposite business operation (for example, UN_WOFF) is not necessarily reversal of the original WOFF transaction. Confirm state, actual ledger and recovered balances with the responsible owner. See [reversal business review](business-workflows.md#stage-53-reversal-and-recovery-business-review).

## When an operation reports an error

<a id="concurrent-changes-and-saved-operation-information"></a>

| Symptom | Review action |
|---|---|
| Loan not found or unavailable | Check operation and eligibility; escalate possible lookup failure through approved support |
| Amount, schedule or currency message | Review approved inputs and applicable product conditions |
| Concurrent change | Review currently saved record and use the approved reload procedure; do not overwrite another change |
| Save/approval/posting failure | Reconcile actual transaction/accounting outcome before retrying |
| Delete/reversal error | Consult technical and accounting owners; do not assume rollback or manually repair production data |

Record operation, business date, processing stage and permitted transaction reference only in the authorized support channel. See the [error catalog](error-handling.md#stage-54-error-handling-catalog). These are review guidelines, not a verified support runbook.

## Review and acceptance status

The guide is a static candidate for authorized internal review; verify the final revision build and publication permission before sharing. No runtime tests or business approvals have been recorded. Use the [business validation register](business-validation.md) to resolve scope, terminology and workflow questions, and the [90-case QA matrix](qa-matrix.md) for authorized testing. Approved sanitized screenshots, exact role/approval steps and verified examples remain outstanding. See [final audit](README.md#stage-6-final-documentation-audit-and-handoff).
