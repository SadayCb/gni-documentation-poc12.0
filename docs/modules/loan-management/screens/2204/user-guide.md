# Screen 2204 — User Guide

[← 2204](portal.md)

## Screen overview

This guide covers shared navigation, fields, account allocation and submission. For individual business rules use the [Operations catalog](operations/README.md). Screen availability depends on configuration and authorization. Actual approval and rejection steps require confirmation through the approved workflow.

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

Exact approval/rejection screens, role assignments and release of locks have not been established. See [operation lifecycle](business-workflows.md#stage-45-operation-lifecycle-and-approval-boundary).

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

## Account allocation

Where available, review the applicable standard or manual allocation and account detail before submission. The auxiliary form uses a Close-labelled SAVE control in the export; actual return and persistence behavior require confirmation. Staged allocation is not independent posting.

## Operation guide

<a id="tranche-observed-entry-context"></a>
<a id="repayment-and-closure-source-derived-guide-outline"></a>
<a id="limit-operations-source-derived-guide-outline"></a>
<a id="schedule-and-restructuring-source-derived-guide-outline"></a>
<a id="interest-and-penalty-source-derived-guide-outline"></a>
<a id="write-off-and-legal-source-derived-guide-outline"></a>
<a id="disbursement-and-account-creation"></a>
<a id="repayment-and-closure"></a>
<a id="limit-management"></a>
<a id="schedule-and-restructuring"></a>
<a id="interest-and-penalty"></a>
<a id="write-off-and-legal"></a>
<a id="operation-availability-configuration-snapshot"></a>

Find the operation in the [Operations catalog](operations/README.md). For PAYMENT, use the [Operation Guide](operations/payment/user-guide.md); for other operations, use the [operation-specific guidance](operations/operation-guidance.md).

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

Record operation, business date, processing stage and permitted transaction reference only in the authorized support channel. See the [error catalog](error-handling.md#stage-54-error-handling-catalog). 

<a id="review-and-acceptance-status"></a>

Source: A01, A14, A15, A17–A19 and A28; [source register](README.md#evidence-register). No demonstrated end-to-end approval path was supplied.
