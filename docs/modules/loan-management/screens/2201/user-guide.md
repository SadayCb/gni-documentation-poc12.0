# 2201 — User Guide

[← 2201 — Loan Agreement Registration](README.md)

## Initial Navigation

Use the transaction report (Page 2) to locate an existing transaction or open the registration form. Screen access, permitted actions and field availability depend on application authorization and deployed configuration.

The working sequence is the contract header (Page 3), contract details (Page 4), repayment plan (Page 5), collateral (Page 7), and additional information (Page 13) where applicable. Not every loan requires every optional region.

## Enter the agreement

1. Identify the customer or group, branch, responsible staff and transaction description on the header.
2. Enter the product and agreement identifiers on the detail form. Review any supplied memorandum data; automatic population is conditional and is not guaranteed by the presence of a memorandum number.
3. Confirm loan type, currency, amount, term, maturity, interest and penalty rates, payment account and applicable product conditions.
4. Complete conditional fields such as line type, tranche combination, guarantee information or commission parameters when the form requires them.

| Field | Meaning |
|---|---|
| P4_URUN_KOD | Product |
| P4_KREDIT_KHAT | Loan type |
| P4_TEKLIF_TUTAR / P4_DOVIZ_KOD_LP | Agreement amount and currency |
| P4_VADE / P4_BITME_TAR | Term and maturity |
| P4_FAIZ_ORAN / P4_GECIKME_F_ORAN | Interest and penalty rates |
| P4_MEMORANDUM_ID / P4_MUKAVALE_NO | Memorandum and agreement references |
| P4_ODENIS_HESAP_NO | Payment account |
| P4_ODEME_PLAN_EH | Schedule type |

## Review the repayment plan

Open the repayment plan form from the detail page. Select or confirm the applicable schedule type, first payment dates, periodicity and grace conditions. Generate and review the plan where available. Only schedules configured as editable permit manual changes; type 2 has a dedicated custom schedule path. KK and OV do not use the normal Page 5 generation path.

If floating interest is enabled, enter and review the applicable rate intervals. Check payment dates against maturity and the contract date. See [Payment Schedule](operations/create-loan.md#payment-schedule).

## Review collateral and supplementary information

Select applicable collateral in the collateral page. Confirm existing collateral references and any collateral sourced from the memorandum. For guarantee or leasing products, complete supplementary information where available. The request identifier may populate guarantee data automatically if the corresponding profile exists.

## Save and approval

Save or submit the agreement using the permitted form action. The screen persists staged data before invoking the transaction framework. A saved form, generated plan or validation response does not establish that the agreement was approved or accounting posted.

Check the transaction state and applicable approval information in the transaction report. After authorized execution, verify the contract number, linked accounts, repayment plan, collateral and relevant accounting. Exact approval roles and transitions depend on the deployment.

For the backend sequence, see [CREATE_LOAN](operations/create-loan.md#transaction-execution). For failures, see [Troubleshooting](error-handling.md).

## After registration

An approved agreement may be used by the relevant [2204 operation](../2204/README.md) when the product, account state and operation eligibility allow it. Do not treat registration alone as disbursement.
