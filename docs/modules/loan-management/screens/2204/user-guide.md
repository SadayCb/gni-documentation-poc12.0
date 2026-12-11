# 2204 — User Guide

[← 2204](README.md) · [Operations](operations/README.md)

Use this guide for common screen actions. Each operation has its own document describing its inputs, business rules and effects.

## Screen layout

| Page | Purpose |
|---|---|
| 2 — Operation report | Search, review or create operations for the logical business date |
| 3 — Operation form | Select operation and loan, enter applicable information and review details |
| 4 — Manual allocation | Review or modify allocated account amounts where enabled |

The visible fields and regions depend on the selected operation and loan.

## Initial navigation

1. Open the operation report and check the business date.
2. Select the add (+) control for a new operation or open an existing record in the permitted mode.
3. Select the operation type and eligible loan document.
4. Enter the applicable values and check the populated loan, account and proposed information.
5. Review allocation, plan preview or tranche detail where available.
6. Submit with Create or Apply as appropriate and review the confirmation.
7. Verify the approved workflow and applicable financial outcome.

## Fields and controls

| Screen label | Meaning | Purpose |
|---|---|---|
| Əməliyyat Növü | Operation type | Determines the applicable operation |
| Sənəd № | Document number | Selects an eligible loan |
| Əməliyyat Məbləği | Operation amount | Entered or calculated amount, depending on the operation |
| Memorandum | Memorandum | Related memorandum where applicable |
| Açıqlama | Description | Operation description |
| Hesab Məlumatları | Account information | Loan accounts and applicable balances |
| Bölgülənmə Növü | Allocation type | Standard/manual allocation where enabled |
| Cədvəl Yenilənməsi | Schedule update | Applicable configured plan-update option |
| Cari hesab | Current account | Applicable funding or payment account |
| Filial / Müştəri № / Sub | Account coordinates | Identifies the relevant account |
| Qalıqlar | Balances | Review current amounts |
| Kredit cədvəli | Loan schedule | Review the staged repayment plan |
| İmtina / Yarat | Cancel / Create | Navigate away or submit the form |

Operation type, document and description are required in the field metadata. Payment-account requirements and amount editability depend on the applicable features. Document selection can use operation-specific filters; an empty list may reflect either ineligibility or a lookup error.

## Account allocation

Where enabled, standard allocation calculates the relevant payment distribution. Manual allocation allows applicable detail changes. Review the resulting account amounts and operation amount. The auxiliary form has a Close-labelled save control; its exact return and persistence behavior must be confirmed in the deployed environment.

## Schedule preview

Review the applicable dates, principal, interest, paid and outstanding amounts, rates and grace/stop settings. For tranche-enabled loans, review tranche-specific detail instead of assuming ordinary plan behavior. Exact schedule-update labels and permitted choices depend on configuration.

## Save and approval

Saving submits the operation header and applicable details to the transaction framework. Validation, journal preparation, approval, application and posting are distinct activities. The visible confirmation prompt does not establish financial approval.

Confirm actual transaction state, ledger/account outcome and applicable plan changes. Exact approval and rejection screens and role assignments have not been verified here.

## Cancellation, deletion and reversal

Cancel navigates away. The actual unsaved-change and lock-release behavior depends on the surrounding framework. Deletion and financial reversal must follow the approved process; an opposite business operation is not necessarily reversal of the original transaction.

If an outcome is uncertain, use [Troubleshooting](error-handling.md) and reconcile the transaction before retrying.
