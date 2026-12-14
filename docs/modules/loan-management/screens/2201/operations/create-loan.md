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

**On this page:** [Business Rules](#business-rules) · [Product Conditions](#product-conditions) · [Contract Initialization](#contract-initialization) · [Account Creation](#account-creation) · [Payment Schedule](#payment-schedule) · [Collateral](#collateral-registration) · [Transaction Execution](#transaction-execution) · [Accounting](#accounting) · [Deletion](#deletion-and-reversal)

## Business Rules

The master controller validates the number of non-deleted detail rows for non-delete transactions and delegates detail validation to KRD2201_1_API.JUSTDOIT. The detail controller checks the product combination and contract data before preparing related records.

| Rule | Reviewed behavior |
|---|---|
| Contract detail | Exactly one non-deleted detail is expected for a non-delete master transaction. |
| Product conditions | Term, rate, amount and currency must match the **same** eligible product combination. |
| Product-check exception | The combination check is skipped when G_IS_ONLINE_OFFER = Y and product = 50001, or when loan type = OV. Other validations still apply. |
| Line type | KK and KX require KHAT_TIP. |
| Guarantee schedule | QN rejects plan types outside 20 and 4 in the reviewed condition. |
| Dates | Agreement date must equal the logical business date. For types other than KK/OV, MAIN_PYMT_DATE is required and must be later than the agreement date. |
| Additional inputs | The plan parameter record (3) and supplementary record (1X) must each be retrievable by TX_FID. |
| Duplicate references | Insert checks for existing memorandum and agreement numbers in KRD_TEKLIF_DETAY. These are separate checks. |
| Schedule conversion | If the product requires schedule conversion, DO_NEW requires a conversion date from 1Y. |
| Accounting | The supplied limit voucher applies to KX, OV and KK. |

### Product conditions

KRD2201_1_API.VALIDATE_ROW reads PKRD_TURKOD_PR by URUN_KOD and joins PKRD_ORAN_PR by FK_ID, restricting the combination rows to CHANGE_TX_FID IS NULL. A combination passes only if all four dimensions match simultaneously.

| Dimension | Comparison | Defaults in the initial matching loop |
|---|---|---|
| Term | VADE between ROUND(MIN_AY / 30, 2) and ROUND(MAX_AY / 30, 2) | MIN_AY = 0; MAX_AY = 999 |
| Interest | FAIZ_ORAN between MIN_FAIZ_ORAN and MAX_FAIZ_ORAN | 0 to 999 |
| Amount | TEKLIF_TUTAR between MIN_TUTAR and MAX_TUTAR | 0 to 99999999 |
| Currency | DOVIZ_KOD_LP matches DOVIZ_KOD or its configured group | 1 |

| Configured currency code | Accepted contract currency codes |
|---|---|
| Ordinary code | Exact match |
| 900 | Any |
| 901 | 1, 2 |
| 902 | 1, 2, 21 |
| 903 | 1, 21 |

The conversion of VADE into a comparison with day-based bounds uses the controller's 30-day convention, not an exact calendar-month duration calculation.

If no combination matches, the controller searches again for the combination with the lowest accumulated mismatch weight: amount 1.1, term 1.0, interest 0.9 and currency 1.2. The later row wins a tie in the loop; no explicit ordering is supplied. If the minimum score reaches the full mismatch threshold (4.2), a general product-configuration error is prepared. Otherwise the controller builds dimension-specific messages for the selected combination. The diagnostic loop uses the raw configuration values rather than the NVL defaults of the initial matching loop. It must not be treated as a separate eligibility algorithm or a promise of a unique recommended product.

### Validation dispatch

```mermaid
flowchart TD
    A["Master VALIDATE_ALL"] --> B["Check non-delete detail cardinality"]
    B --> C["Detail JUSTDOIT - VALIDATE"]
    C --> D["Validate product and contract fields"]
    D --> E["Prepare current account if applicable"]
    E --> F["Validate collateral and schedule controllers"]
    F --> G["Collateral preparation call"]
    G --> H["Return to master validation"]
```

This is the ordinary non-migration validation route. The detail controller invokes collateral and schedule validation in VALIDATE_ALL, and the schedule controller delegates to its plan-row validator. OPEN_CARI_ACC and the later collateral DO_NEW(NULL) call mean that VALIDATE is not necessarily read-only. See [Transaction and Data Boundaries](../technical-reference.md#transaction-and-data-boundaries) and [Troubleshooting](../error-handling.md).

## Contract Initialization

The master header and detail form represent different persistence responsibilities. The header contains common party and registration information; the detail form defines the individual contract. One TX_FID relates their staging records.

| Stage | Primary staging component | Examples of information |
|---|---|---|
| Page 3 — header | 0 | Branch, customer/group, description, staff, header category and limits |
| Page 4 — contract | 1 | Product, currency, agreement amount, type, dates, interest, payment account |
| Page 4 — supplementary inputs | 1X and 1Y | Memorandum, reporting attributes, payment and product-related conditions |
| Page 5 — plan | 3, 4 and 6 | Plan parameters, payment rows and rate intervals |
| Page 7 — collateral | 2 | Collateral selections |
| Page 4 / Page 13 — related information | 5 / 10 | Categories and additional guarantee/contract details |

### Memorandum integration

Automatic population is controlled by G_FILL_DATA_FROM_MEMORANDUM, copied from KRD2201_0_API into the detail package at package initialization. In the reviewed specification the master default is N. Independently, the master VALIDATE_ALL mandatory-memorandum flag is a local variable initialized to N, so its guarded check is inactive in the supplied body. Neither condition proves that memorandum import or mandatory entry is enabled in a particular deployment.

When the import flag is Y, the customer or memorandum change event and a non-null memorandum number activate the following source relationships:

| Source | Purpose |
|---|---|
| KRD_SKOR_ICLAS / KRD_SKOR_ICLAS_DAILY | Committee protocol number and date |
| KRD_SCOR_MAIN | Application identity, product, amount, currency, rate, term, schedule and loan type |
| KRD_NEW_CONDITION | Supplementary approved conditions, periodicity and commission-related inputs |
| KRD_BUSINESS_INFO / KRD_PROJECT | Application-specific maturity, interest calculation and representative information |
| PKRD_OVERDRAFT_PR | Tranche conditions associated with the selected configuration |
| KRD_SCOR_CUSTOMER | Partner customer |
| LM_FLOW | Existing agreement number when available |
| SCOR_TEMINAT | Collateral-presence indicator |

The event populates form values through S# calls. For QN the imported schedule is mapped to 4. Outside ONLOAD the controller attempts to reuse an LM_FLOW agreement number and otherwise calls KRD_SKOR_GLBL.GET_MUKAVELE_NO_IMON. Some fields, including interest rate, have separate ONLOAD guards.

The code calculates a candidate maturity, including a product-50001 date adjustment, but actually writes the selected source END_DATE to BITME_TAR in this branch. Do not document the unused candidate as the effective imported maturity.

Tranche and commission terms may be captured; this does not establish independent tranche or commission schedule creation by 2201. Refer to [LOAN_TRANCHE_API](../../../loan-tranche-api/README.md) for its separate responsibilities.

### Dynamic field behavior

| Trigger in KRD2201_1_API.SET_MULTI_ITEM | Source-observed action |
|---|---|
| P4_VADE | Set maturity using ADD_MONTHS of the logical business date and term. |
| Product change | Read PKRD_TURKOD_PR and populate KHAT_TIP and KREDIT_KHAT. |
| Interest-rate change | Mirror the rate to FAIZ_ORAN2; outside VIEW/RVIEW, clear KRD2201_4 when the recorded plan rate differs. |
| Product, rate, amount or term change | When all are present and penalty rate is null or zero, look up the maximum matching configured penalty rate. |
| Customer change | Populate customer type; types 10 and 11 set the first purpose code to 00. |
| Loan-type change | Set SHOULD_OPEN_BLOCKED_ACC to N for non-QN values. |
| MB_REQUEST_ID change | Warn when a guarantee record already has the request ID; load currency and amount from JURI_GUA_PROFILE. This warning is not an independently established backend uniqueness rule. |

The penalty-rate lookup uses the entered term multiplied by 30 and checks product amount and interest ranges. It is a UI defaulting routine, not the full backend combination check. Parametric field configuration further controls required, readonly and hidden states, including the KK/OV combination, KX/KK line type and QN blocked-account choice.

Some field changes also invoke expense preparation in MUH1201_0_API.EXPENSE_BLOCK. The availability and final charge posting must be verified separately; this event alone does not establish that a fee was charged.

## Account Creation

Account creation combines the header record, contract detail, facility and shared account-opening service. Distinguish account staging from actual account creation.

```mermaid
flowchart TD
    A["Master DO_NEW"] --> B["Insert KRD_TEKLIF"]
    B --> C["Return FID to detail controller"]
    C --> D["Detail DO_NEW reads staged inputs and product"]
    D --> E{"Blocked current account requested?"}
    E -->|Yes| F["Resolve and open blocked account"]
    E -->|No| G["Insert contract and facility"]
    F --> G
    G --> H["Set shared loan identifiers"]
    H --> I["LOAN_API.CREATE_ACCOUNT"]
    I --> J["Applicable collateral registration"]
```

### 1. Master record

KRD2201_0_API.DO_NEW reads the header, uses the logical business date for TEKLIF_TAR and SON_ONAY_TAR, and inserts KRD_TEKLIF. It copies customer/group, branch, limits, description, staff and header-category attributes. The effective FIFD is read from 1X (null on the handled lookup failure). The returned KRD_TEKLIF.FID is assigned to KRD2201_1_API.G_FKID.

### 2. Contract detail and facility

KRD2201_1_API.DO_NEW loads the master (0), supplementary (1X/1Y), and schedule (3) log rows by TX_FID, and retrieves the product from PKRD_TURKOD_PR. If schedule conversion is required by the product, the conversion date cannot be absent.

| Target | Principal data origin |
|---|---|
| KRD_TEKLIF_DETAY.FK_ID | Returned master FID |
| KRD_TEKLIF_DETAY.SENED_NO | Detail document number |
| KRD_TEKLIF_DETAY.TEKLIF_ID | Header agreement identifier |
| KRD_TEKLIF_DETAY.TEKLIF_TUTAR / ESKI_TEKLIF_TUTAR | Initial agreement amount |
| KRD_TEKLIF_DETAY.MEMORANDUM_ID | 1X |
| KRD_TEKLIF_DETAY.ODEME_PLAN / INT_CALC_TYPE | 3 |
| KRD_TEKLIF_DETAY.PYM_ORDER_TYPE | 1Y override, otherwise product default |
| KRD_TEKLIF_DETAY.FLOW_RATE / SAME_ANNUITY / CALC_INT_IN_GRACE | 3 |
| KRD_TEKLIF_DETAY.COMBINATION_NO / SCHEDULE_CONVERSION_DATE | 1Y |
| KRD_TEKLIF_DETAY.HAS_COMMISSION and interest/penalty calculation settings | Product configuration |
| KRD_TESIS | Branch, customer, product, document, currency, facility dates and payment coordinates |
| KRD_TESIS.AUTO_PAYMENT_TYPE | 1Y |
| KRD_TESIS.BLOK_HESAP_NO | Result of the optional blocked-account opening path |

KRD_TEKLIF_DETAY is inserted with LIMIT_HESAP_NO and EHTIYAT_HESAP_NO initially null. Several KRD_TESIS loan-account coordinates are likewise initially null. The shared service is called after the records exist; the initial INSERT alone does not establish the final account mapping.

LOAN_STATUS is initialized to NORM and KR_STATUS to A. The BOB-specific online-offer branch sets KR_STATUS to B for non-QN loans. The source also updates LM_FLOW.MUKAVELE_NO and later sets STATUS_END to OKK for the memorandum. These values are implementation outcomes, not proof of disbursement or a guarantee that an upstream workflow row was updated.

### 3. Automatic payment account preparation

OPEN_CARI_ACC runs from the detail controller during ordinary validation and execution. If OTOMATIK_ODENIS_EH = 3, it maps the loan product through KRD_CARI_URUN_KP_PR: CNT_TYPE = KKART selects current-account product 140001, otherwise 140000 (including the default CARI type).

It resolves the balance account through GL_URUN_HESAP_PR using customer type, period code 62, the local/foreign currency mapping and SP_URUN_PR. It obtains the account coordinate through KREDI_API.GET_ACC_NO with account type CARI. If the corresponding TX_FID/customer/account entry is absent in SS_MX1411_0_LOG, it inserts a staged account-opening record. This is a preparation step; the source does not establish that the current account is opened merely by that insert.

### 4. Optional blocked current account

When 1Y.SHOULD_OPEN_BLOCKED_ACC = Y, DO_NEW resolves the configured balance account for product 140051 by customer type and local/foreign currency. It invokes GLBL_HESAP.YENI_M2_HESAPNO with period 62 and the loan document/transaction context and stores the resulting account coordinate in KRD_TESIS.BLOK_HESAP_NO. Missing or ambiguous balance-account configuration raises an error. The UI limits this option to the applicable QN context; the backend call itself is guarded by the flag.

### 5. Shared loan-account creation

Once the detail and facility exist, the controller sets G_SENED and G_MEMORANDUM, then calls LOAN_API.CREATE_ACCOUNT with:

| Parameter | Value |
|---|---|
| P_DOC_NO | Detail SENED_NO |
| P_OPER_TYPE | CREATE_LOAN |
| P_TX_FID | Detail TX_FID |
| P_CREATED_ACC | Returned loan-account collection |

The shared service determines the applicable configured accounts; see [LOAN_API](../../../loan-api/README.md). The controller subsequently calls KRD2201_2_API.DO_NEW(NULL) in the non-migration branch. Related plan, category, rate and supplementary controllers follow in the master AFTER_TX sequence.

Do not infer that every account type is opened for every loan, or that account creation alone transfers loan funds.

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
