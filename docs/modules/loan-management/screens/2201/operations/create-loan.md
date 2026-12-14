# CREATE_LOAN — Loan agreement registration

[← 2201 — Operations](../README.md#operations)

*Maliyyə müqaviləsinin qeydiyyatı*

## Description

CREATE_LOAN registers a loan agreement and creates its relevant contract/facility records and accounts. The operation also persists repayment conditions, collateral, loan categories and supplementary information where applicable. It is not the actual disbursement operation; see [2204](../../2204/README.md).

| Configuration | Supplied value |
|---|---|
| Operation code / caller | CREATE_LOAN / 2201 |
| Operation descriptor | FID 2 |
| Delete control | Y |
| Plan control | Y |
| EOD | N |
| Row mode | SINGLE_ROW |

**On this page:** [Business Rules](#business-rules) · [Contract Initialization](#contract-initialization) · [Account Creation](#account-creation) · [Payment Schedule](#payment-schedule) · [Collateral](#collateral-registration) · [Transaction Execution](#transaction-execution) · [Accounting](#accounting) · [Deletion](#deletion-and-reversal)

## Business Rules

| Rule | Reviewed behavior |
|---|---|
| Contract detail | Master validation expects one non-deleted contract detail. |
| Product conditions | Requested term, rate, amount and currency must satisfy a valid product combination. The reviewed source bypasses this check for online offer product 50001 or OV. |
| Loan type | KK and KX require line type; QN requires schedule 20 or 4. |
| Dates | Agreement date equals the logical business date; first principal payment date is required and must be later than agreement date for types other than KK/OV. |
| Additional inputs | Plan parameter and 1X staging data must be retrievable. |
| Duplicate references | Insert checks for existing memorandum and agreement numbers. |
| Accounting | Configured limit voucher applies to KX, OV and KK. |

Product combinations are read from PKRD_TURKOD_PR and PKRD_ORAN_PR. Term bounds are converted from configured days using division by 30 and rounding to two decimals. Currency combinations include exact currency, 900 (any), 901 (1, 2), 902 (1, 2, 21), and 903 (1, 21). A failure identifies relevant invalid dimensions using the controller's error-priority logic.

## Contract Initialization

Page 3 captures customer or group, branch, staff and header details. Page 4 captures product, loan type, currency, amount, maturity, repayment terms and agreement references. The memorandum integration is conditional: the main package's G_FILL_DATA_FROM_MEMORANDUM defaults to N and the mandatory-memorandum validation flag in the reviewed path is initialized to N. Do not assume all loans originate from an automatically imported memorandum.

The contract detail controller reads supplementary staging records (1X, 1Y) and plan parameters (3). Product-driven dynamic UI configuration controls required and editable fields. Examples include the KK/OV tranche combination, KX/KK line type and QN blocked-account choice. Tranche and commission terms may be captured; this does not establish that a tranche or commission schedule is independently created by 2201.

## Account Creation

KRD2201_0_API.DO_NEW inserts the master KRD_TEKLIF record. KRD2201_1_API.DO_NEW creates the KRD_TEKLIF_DETAY and KRD_TESIS records and establishes the shared loan identifiers used by related controllers.

The detail controller invokes LOAN_API.CREATE_ACCOUNT for CREATE_LOAN. The applicable account setup is product- and loan-type-dependent; refer to the [LOAN_API documentation](../../../loan-api/README.md) for shared account creation behavior. Automatic payment type 3 has a separate current-account product lookup, and the controller contains current-account staging logic. An optional blocked account uses a configured branch of the account-opening path.

The memorandum workflow may be updated with the contract number and decision status. A BOB-specific online-offer branch can set KR_STATUS to B for non-QN loans; the ordinary path sets A. LOAN_STATUS is initialized to NORM in the supplied implementation. These are implementation values rather than a guarantee that funds were disbursed.

## Payment Schedule

Page 5 prepares the repayment plan using LOAN_API.CREATE_SCHEDULE with the KRD2201_4 collection. The normal generation path skips KK and OV; custom schedule type 2 is regenerated only on the applicable explicit generation path. Editable plan dates are checked against maturity.

KRD2201_3_API persists plan parameters to KRD_ODEME_PLAN. Its custom schedule path uses KREDI_API.CALC_SENET_OZEL2 and ODEME_PLAN_TMP2. KRD2201_4_API persists MAIN and INT plan rows to LOAN_PAYMENT_PLAN. The reviewed KX path zeros the amount and remaining amount; both row types use the principal payment date and principal remaining field in the supplied source, which needs business confirmation.

### Configured schedule types

| No. | Name | Calculation type | Grace | Main / interest period | Editable |
|---|---|---|---|---|---|
| 1 | Annuitet | ANNUITY | NONE | 1 / 1 | N |
| 2 | Annuitet Xüsusi Cədvəl | ANNUITY | BOTH | 1 / 1 | Y |
| 3 | Streyt | STANDART | NONE | 1 / 1 | N |
| 4 | Korporativ | STANDART | NONE | -1 / 1 | N |
| 5 | Plastik Kart | ANNUITY | NONE (MAIN_GRACE 1-12; INT_GRACE 0) | 1 / 1 | N |
| 7 | Müddət Sonu | STANDART | NONE | -1 / -1 | N |
| 10 | Annuitet Güzəştli (Faiz) | ANNUITY | INT | 1 / 1 | N |
| 11 | Annuitet Güzəştli (Əsas) | ANNUITY | MAIN | 1 / 1 | N |
| 12 | Streyt Güzəştli (Əsas) | STANDART | MAIN | 1 / 1 | N |
| 13 | Streyt Güzəştli (Faiz) | STANDART | INT | 1 / 1 | N |
| 14 | Annuitet Güzəştli | ANNUITY | BOTH | 1 / 1 | N |
| 15 | Streyt Güzəştli | STANDART | BOTH | 1 / 1 | N |
| 20 | Tək faiz qrafik ilə | STANDART | NONE | -1 / 1 | N |

All 13 rows are VALID=Y in the supplied catalog. Period values are configuration codes; type 20 additionally sets MAIN_BY_SCHEDULE=N and INT_BY_SCHEDULE=Y. Calculation algorithms are covered by the shared [LOAN_API](../../../loan-api/README.md) reference rather than duplicated here.

### Floating interest rates

When the floating-rate indicator is active, the schedule generator uses the intervals in KRD2201_6 and rejects missing intervals in the applicable path. KRD2201_6_API stores BEGIN_DATE, END_DATE, INT_RATIO and PEN_INT_RATIO in LOAN_FLOW_RATIO_INFO, linked by the contract document and master foreign key. It persists rate conditions; it does not itself calculate interest.

## Collateral Registration

Page 7 prepares collateral selections. KRD2201_2_API handles log-selected collateral and collateral obtained from scoring records for the memorandum. The detail controller invokes the collateral routine with NULL to select the memorandum-driven branch. Existing references can be reused; eligible new collateral is copied to contract-side tables and linked by KRD_SCOR_TEMINAT_ALAKA_C. The initial insert and repeated execution semantics of the NULL path remain open.

| Type | Collateral | Contract-side table |
|---|---|---|
| A1 | Real estate | KRD_SCOR_REAL_ESTATE_C |
| B1 | Vehicle | KRD_SCOR_AUTO_C |
| B2 | Guarantee | KRD_SCOR_QARANT_C |
| B3 | Other pledge | KRD_SKOR_GIROV_OTHER_C |
| C1 | Deposit | KRD_SCOR_EMANET_C |
| D1 | Pledged goods | KRD_SCOR_ESYA_C |
| E1 | Shares | KRD_SCOR_SEHMLER_C |
| YY | Personal guarantor | KRD_SCOR_ZAMIN_C |

The source includes copying relevant owner, authorization and supporting detail records. A1 and D1 prepare KRTEM2 journal data using PA_API#.APPEND_JWSQL. C1 resolves the deposit account by IBAN and requests a block through BLOKE_API using the LOAN_BLOCK parameter. YY calculates a schedule-based amount for loan types outside KX/QN/OV; use of that value in downstream persistence requires confirmation. Collateral without a required currency raises an error.

## Loan Categories

KRD2201_5_API closes active records with the same document/category code and a different subcategory, then inserts the new category into LOAN_CATEGORY with the logical date, operator and decision. This direct persistence should not be confused with the header CATEGORY_KOD field or the separate [LOAN_CATEGORY_API](../../../loan-category-api/README.md) lifecycle functions.

## Additional Information

KRD2201_10_API persists guarantee, beneficiary, bank, payment terms, signatory, contract and leasing details in KRD_GUARANTEE_INFO. Page 13 can obtain a profile by MB_REQUEST_ID from JURI_GUA_PROFILE and populate the corresponding fields; Performance maps to guarantee type 3 and AdvancePayment to 2. Availability depends on the deployed UI and product configuration.

## Transaction Execution

```mermaid
flowchart TD
    A["Enter header and contract terms"] --> B["Prepare schedule and collateral where applicable"]
    B --> C["Save staging data"]
    C -.-> D["Broker validation and authorization"]
    D --> E["Prepare applicable journals"]
    E -.-> F["Authorized ALL request"]
    F --> G["Create master and contract records"]
    G --> H["Execute related controllers"]
    H --> I["Applicable journal posting"]
    I --> J["Loan history and transaction completion"]
```

The master JUSTDOIT initializes transaction context and validates unless the migration path applies. A VALIDATE request prepares CREATE_LOAN journal data and returns. The ALL request dispatches I/U to DO_NEW and D to DO_ERASE. AFTER_TX calls the detail and related controllers in the order 1, 1X, 1Y, 3, 4, 5, 6, 10; collateral is handled by the detail controller. For non-migration I/U, BOOK_NEW performs applicable posting and LOAN_API.CREATE_LOAN_HISTORY records history. D invokes BOOK_ERASE and history. ENDPROCESS requests CLOSED or DELETED.

The exact workflow transitions are not inferred from this diagram. Validation may have preparation side effects; see [Transaction and Data Boundaries](../technical-reference.md#transaction-and-data-boundaries).

## Accounting

The supplied CREATE_LOAN voucher (FID 61, DEFAULT) applies when P_LOAN_TYPE is KX, OV or KK.

| Role | Debit | Credit |
|---|---|---|
| Branch | P_BRANCH_NO | P_BRANCH_NO |
| Account | P_COUNTER_ACC | P_CUSTOMER |
| Sub-account | P_COUNTER_SUB | P_LIM_ACC |
| Amount | P_AMOUNT | P_AMOUNT |
| Local currency amount | P_AMOUNT_LC | P_AMOUNT_LC |
| Description | P_DESC | P_DESC |

The descriptor derives the counter account through COUNTER_FOR_PASSIVE_ACC, its sub-account as 9000 plus contract currency code, and the credit sub-account from the recorded limit account. The amount is the agreement amount (default zero); local currency amount uses the configured exchange rate. The voucher query excludes deleted master rows.

The master VALIDATE path requests LOAN_API.CREATE_JOURNAL_ENTRIES with CREATE; BOOK_NEW requests POST when journal rows exist. Other loan types do not match this supplied voucher, but collateral accounting or other configured processes may still apply. The presence of a voucher definition does not prove a posted journal.

## Deletion and Reversal

The deletion path coordinates contract/account cleanup, plan and facility deletion, collateral cleanup and deposit unblocking in the reviewed detail controller, with applicable journal cancellation in the master controller and loan history recording. The master log uses a logical deletion state rather than physical deletion through the view. Confirm the authorized transaction route, subsequent operations and actual financial reversal before treating deletion as complete.

Several component deletion/amendment routines are incomplete or have uncertain scope in the reviewed source; see [Open Questions](../error-handling.md#open-questions).

## Special Scenarios

The controller recognizes a migration description and bypasses ordinary validation, booking and history in that path. Online-sale detection invokes a separate integration path with external transaction context, signature-related conditions and autonomous transaction handling. The actual bank-specific activation and approval behavior is deployment-dependent. Neither route should be used as a substitute for ordinary registration controls.

## Dependencies and Error Handling

See the [Technical Reference](../technical-reference.md) for the full component mapping, transaction boundaries and shared services, and [Troubleshooting](../error-handling.md) for source-observed error identifiers and unresolved issues. This initial reference is based on static inspection and supplied configuration; it does not certify runtime behavior.
