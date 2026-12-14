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

**On this page:** [Business Rules](#business-rules) · [Product Conditions](#product-conditions) · [Contract Initialization](#contract-initialization) · [Account Creation](#account-creation) · [Payment Schedule](#payment-schedule) · [Floating Interest Rates](#floating-interest-rates) · [Collateral](#collateral-registration) · [Transaction Execution](#transaction-execution) · [Accounting](#accounting) · [Deletion](#deletion-and-reversal)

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

The repayment schedule is prepared on Page 5 before final contract execution. Three components separate schedule parameters (KRD2201_3), generated installment rows (KRD2201_4) and floating-rate intervals (KRD2201_6). The calculation engine is shared; 2201 supplies the contract context and persists its result.

```mermaid
flowchart TD
    A["Select schedule type and contract conditions"] --> B["Set dates, periods and grace rules"]
    B --> C{"Loan type KK or OV?"}
    C -->|Yes| D["Skip normal schedule generation"]
    C -->|No| E["Prepare applicable floating-rate intervals"]
    E --> F{"Type 2 without CREATE_OP?"}
    F -->|Yes| G["Retain existing schedule rows"]
    F -->|No| H["LOAN_API.CREATE_SCHEDULE"]
    H --> I["KRD2201_4 collection"]
    G --> J["Check editable plan dates"]
    I --> J
    D --> J
    J --> K["Upsert KRD2201_3 parameters"]
    K -.-> L["Authorized contract execution"]
    L --> M["Persist plan parameters and rows"]
```

### 1. Schedule configuration

The supplied LOAN_SCHEDULE_TYPES catalog contains 13 active configurations. The calculation type selects the engine; grace and dynamic-period settings govern which caller inputs may vary.

| No. | Name | Engine | Grace type | Dynamic period | Main / interest period | Editable |
|---|---|---|---|---|---|---|
| 1 | Annuitet | ANNUITY | NONE | BOTH | 1 / 1 | N |
| 2 | Annuitet Xüsusi Cədvəl | ANNUITY | BOTH | BOTH | 1 / 1 | Y |
| 3 | Streyt | STANDART | NONE | BOTH | 1 / 1 | N |
| 4 | Korporativ | STANDART | NONE | INT | -1 / 1 | N |
| 5 | Plastik Kart | ANNUITY | NONE | NONE | 1 / 1 | N |
| 7 | Müddət Sonu | STANDART | NONE | NONE | -1 / -1 | N |
| 10 | Annuitet Güzəştli (Faiz) | ANNUITY | INT | BOTH | 1 / 1 | N |
| 11 | Annuitet Güzəştli (Əsas) | ANNUITY | MAIN | BOTH | 1 / 1 | N |
| 12 | Streyt Güzəştli (Əsas) | STANDART | MAIN | BOTH | 1 / 1 | N |
| 13 | Streyt Güzəştli (Faiz) | STANDART | INT | BOTH | 1 / 1 | N |
| 14 | Annuitet Güzəştli | ANNUITY | BOTH | BOTH | 1 / 1 | N |
| 15 | Streyt Güzəştli | STANDART | BOTH | BOTH | 1 / 1 | N |
| 20 | Tək faiz qrafik ilə | STANDART | NONE | INT | -1 / 1 | N |

All 13 rows have VALID=Y, CALC_INT_IN_GRACE=Y and INT_BY_SCHEDULE=Y. MAIN_BY_SCHEDULE=Y except type 20. Type 5 additionally fixes MAIN_GRACE to 1-12 and INT_GRACE to 0 despite GRACE_TYPE=NONE. These are supplied catalog values, not evidence that all types are selectable for every product.

| Configuration | Meaning in the shared generator |
|---|---|
| GRACE_TYPE = NONE | Both grace patterns come from configuration. |
| GRACE_TYPE = MAIN / INT | The selected side may retain caller input; the other is configured. |
| GRACE_TYPE = BOTH | Both caller patterns may be retained. |
| DYNAMIC_PERIOD = NONE | Both periods come from configuration. |
| DYNAMIC_PERIOD = MAIN / INT | The selected side may vary; the other is configured. |
| DYNAMIC_PERIOD = BOTH | Both caller periods may vary. |
| Period = -1 | Special maturity/grace handling in the calculation engine; not a negative monthly interval. |
| MAIN_BY_SCHEDULE = N | Generated principal payments are set to zero and remaining principal to the offer amount. |

See [LOAN_API.CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) for the exact normalization and dispatch rules.

### 2. Form defaults and validation

KRD2201_3_API.SET_MULTI_ITEM loads period, grace and interest-in-grace defaults from LOAN_SCHEDULE_TYPES when the schedule changes. It fills missing first-payment dates with the logical business date plus one month and fills the missing payment day from that business date. It clears the prior plan collection and refreshes the display. Selecting no schedule clears the associated period and grace settings.

| Field or event | Reviewed behavior |
|---|---|
| MAIN_PYMT_DATE | Copies the date into INT_PYMT_DATE when the latter is null. |
| INT_PYMT_DATE for QN | Copies the date into MAIN_PYMT_DATE. |
| Product 50034 | Sets both first-payment dates to maturity, schedule to 20 and payment day from BEGIN_DATE. |
| MAIN_GRACE_PERIOD / INT_GRACE_PERIOD | Accepts numeric entries or ranges separated by commas, such as 1-3,6; an invalid format clears the field and displays a message. |
| PYMT_DATE | Outside ONLOAD, checks incorrect-day handling; a date no more than 15 days after business date is cleared with a message. This is the named PYMT_DATE event, not a universal rule for every date field. |
| INT_CALC_TYPE | Loaded from PKRD_TURKOD_PR.INT_CALC_TYPE_FINAL when DOC_NO is present in the relevant event path. |

Most of these event actions are guarded against ONLOAD. The form's dynamic configuration separately switches between editable and readonly plan regions. The report filters by document, collection and non-deleted state, displaying principal, interest, total payment and remaining principal.

### 3. Schedule generation

The Page 5 AFTER_SUBMIT process Create SCHE runs for SAVE, CREATE and CREATE_OP. It rejects a missing loan type. Normal generation is skipped for KK and OV; for other types it prepares floating-rate inputs when required. For type 2, SAVE/CREATE preserve the existing plan rather than regenerating it; CREATE_OP explicitly requests generation.

| Input group | Page 5 values forwarded to LOAN_API.CREATE_SCHEDULE |
|---|---|
| Identity | Schedule number, product, document, memorandum, customer, master FK and TX_FID |
| Dates | Begin date, maturity, first principal and interest dates, payment day |
| Amounts and rates | Offer amount, interest ratio, explicit annuity amount, interest calculation convention |
| Schedule conditions | Main/interest periods, grace patterns, SAME_ANNUITY, CALC_INT_IN_GRACE |
| Rate intervals | LOAN_FLOW_RATE_TAB when the floating-rate branch applies |
| Output | P_COLL_NAME = KRD2201_4; P_RETURN_TYPE = NO_ZERO |

The shared procedure uses ODEME_PLAN_TMP for generated rows and can populate the named APEX collection. It dispatches to the memorandum schedule for type 2 with a memorandum when eligible rows exist; otherwise it falls back to the configured annuity or standard engine. NO_ZERO omits ordinary zero-amount rows but retains applicable grace rows. The shared generator also records an autonomous request/error log in CREATE_SCHEDULE_PARAMETRS; not every input is serialized in that log.

The screen then checks editable schedules using LOAN_REPORT_API.GET_SCHEDULE_INFO (EDITABLE). If any KRD2201_4 principal payment date exceeds maturity, submission raises an error. The subsequent Page 5 process UPSERTs the parameter record in KRD2201_3. These actions prepare staging data, not the permanent plan.

Calculation detail is maintained in the shared [annuity](../../../loan-api/api-reference.md#get-annuity-schedule), [standard](../../../loan-api/api-reference.md#get-standart-schedule) and [memorandum](../../../loan-api/api-reference.md#get-schedule-from-memo) references.

### 4. Custom schedule (type 2)

The editable KRD2201_4 region has a separate recalculation event, KRD2201_4_CRT_BTN. This is distinct from the CREATE_OP submission path.

- The event selects non-deleted rows whose entered total differs from principal plus interest, normalizes applicable dates using product QEYRI_IS_GUNU, and updates collection values. A zero entered total is temporarily changed to 0.1 in this branch.
- It clears ODEME_PLAN_TMP2, copies the collection dates, original totals and grace flags under temporary document value 1, and invokes KREDI_API.CALC_SENET_OZEL2 with the offer amount, rate, begin date, interest convention and interest-in-grace setting.
- The calculated rows replace KRD2201_4 and the editable region is refreshed.

The temporary table's isolation and the calculation procedure's internal formulas are not established by the 2201 source. In particular, the unfiltered clear of ODEME_PLAN_TMP2 requires the appropriate session-isolation assumptions. Do not equate the temporary document value with the actual loan document.

### 5. Permanent payment plan

During master AFTER_TX, KRD2201_3_API persists plan parameters in KRD_ODEME_PLAN, followed by KRD2201_4_API writing plan rows to LOAN_PAYMENT_PLAN. These stages are distinct from the earlier APEX generation.

| KRD_ODEME_PLAN field | Origin |
|---|---|
| FK_ID | KRD2201_1_API.G_FKID |
| SENED_NO / MUSTERI_NO | Plan DOC_NO / CUSTOMER_NO |
| ODEME_PLAN_TIP_LP | SCHEDULE_NO |
| TEKLIF_TUTAR / FAIZ_ORAN | OFFER_AMOUNT / INT_RATIO |
| MAIN_PYMT_DATE / INT_PYMT_DATE | First principal / interest payment date |
| KREDI_ODEME_ARALIK / KREDI_FAIZ_ARALIK | Main / interest period |
| BITME_TAR / PYMT_DAY | Maturity / payment day |
| MAIN_GRACE_PERIOD / INT_GRACE_PERIOD | Grace patterns |

KRD2201_3_API.VALIDATE_ALL delegates to KRD2201_4_API.JUSTDOIT with VALIDATE. The detail controller persists separate MAIN and INT plan rows. In the reviewed implementation both use ANAPARA_ODE_TAR as the date and ANAPARA_KALAN_TUTAR as the remaining amount; KX sets the amounts and remaining amounts to zero. These mappings require business confirmation and are not silently reinterpreted as independent principal/interest dates or balances.

The plan header's separate U branch is unreachable after the preceding I/U condition; its DO_ERASE is empty. The detail contract's deletion path removes the plan header and rows by document. Refer to [Open Questions](../error-handling.md#open-questions) for the remaining lifecycle concerns.

### Floating Interest Rates

Floating rates use date intervals rather than a single scalar interest rate for the full loan term. In the supplied screen, rate conditions are maintained in KRD2201_6 while schedule parameters retain the FLOW_RATE and SAME_ANNUITY flags.

| Field | Purpose |
|---|---|
| BEGIN_DATE / END_DATE | Applicable rate interval |
| INT_RATIO | Interest rate for the interval |
| PEN_INT_RATIO | Penalty rate stored for the interval |
| SAME_ANNUITY | Flag forwarded to the shared annuity generator |

When P5_FLOW_RATE changes, the form clears the existing rate collection. In the KRD2201_6 region, a new interval's begin date defaults to the latest non-deleted end date plus one day, or the logical business date when no interval exists. The END_DATE event caps a regional end date that exceeds maturity. An additional region-refresh condition includes 1=2 and is inactive; these UI events do not guarantee complete interval validation.

For non-KK/OV loans with FLOW_RATE=Y, Create SCHE reads the rate collection and builds LOAN_FLOW_RATE_TYPE records using begin/end dates, INT_RATIO and the page's main/interest periods. The offer-amount slot is null; PEN_INT_RATIO is not forwarded by this constructor. The process rejects an empty collection. The shown SELECT has no explicit state filter or ORDER BY, so the exact returned row sequence is not guaranteed by the page code.

The shared [CREATE_SCHEDULE](../../../loan-api/api-reference.md#create-schedule) implementation validates first/last boundaries and contiguity in supplied order, adjusts nonfinal inclusive end dates for calculation boundaries, and applies configured period/grace rules. For example, adjacent inclusive intervals 1–31 January and 1–28 February are normalized to calculation boundaries at 1 February. This is separate from permanent interval storage.

KRD2201_6_API.DO_NEW inserts FK_ID from G_FKID, DOC_NO from G_SENED and the original BEGIN_DATE, END_DATE, INT_RATIO and PEN_INT_RATIO from the log into LOAN_FLOW_RATIO_INFO. The controller dispatches by each base log row's STATE: I inserts, U invokes an empty amendment routine, and D deletes by document. Its row/all validation routines contain no additional interval-coverage checks in the supplied body. Verify ordering, updates and deletion scope rather than assuming the screen or storage controller enforces every rate invariant.

The interval controller stores the conditions; it does not itself calculate or post interest. See [LOAN_API interest calculation](../../../loan-api/api-reference.md#do-int-calculation) for the shared calculation service.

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
