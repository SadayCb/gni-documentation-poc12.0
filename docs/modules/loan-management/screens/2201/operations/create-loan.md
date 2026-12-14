# CREATE_LOAN — Loan Agreement Registration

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

**On this page:** [Business Rules](#business-rules) · [Product Conditions](#product-conditions) · [Contract Initialization](#contract-initialization) · [Account Creation](#account-creation) · [Payment Schedule](#payment-schedule) · [Floating Interest Rates](#floating-interest-rates) · [Collateral](#collateral-registration) · [Loan Categories](#loan-categories) · [Additional Information](#additional-information) · [Transaction Execution](#transaction-execution) · [Accounting](#accounting) · [Deletion](#deletion-and-reversal) · [Special Scenarios](#special-scenarios)

## Business Rules

The master controller validates the number of non-deleted detail rows for non-delete transactions and delegates detail validation to KRD2201_1_API.JUSTDOIT. The detail controller checks the product combination and contract data before preparing related records.

| Rule | Reviewed behavior |
|---|---|
| Contract detail | Exactly one non-deleted detail is expected for a non-delete master transaction. |
| Product conditions | Term, rate, amount and currency must match the **same** eligible product combination. |
| Product-check exception | The combination check is skipped when G_IS_ONLINE_OFFER = Y and product = 50001, or when loan type = OV. Other validations still apply. |
| Line type | KK and KX require KHAT_TIP. |
| Guarantee schedule | QN rejects non-null plan types outside 20 and 4 in the reviewed condition; the NOT IN predicate alone does not reject NULL. |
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

The shared service determines the applicable configured accounts; see [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account). The controller subsequently calls KRD2201_2_API.DO_NEW(NULL) in the non-migration branch. Related plan, category, rate and supplementary controllers follow in the master AFTER_TX sequence.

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

Collateral registration associates the financial agreement with relevant security records. KRD2201_2_API distinguishes collateral selected in the transaction log from collateral originating in the scoring memorandum. Creating collateral records, establishing their relationship to the loan, and preparing financial security movements are separate responsibilities.

### 1. Selection and execution context

Page 7 presents the collateral selection. Its UPD_INS process removes the current document's members from KRD2201_2 and processes the selected checkbox values. Each checkbox encodes the collateral identifier followed by the two-character type; the insert call forwards the document, transaction, memorandum, type and identifier, with an initial amount of 1.

The supplied export passes COLL_NAME_D4 to APEX_KRD2201_2_COLL_P.INS, although the master initializes D4 as KRD2201_4 and D2 as KRD2201_2. This mismatch requires verification; the process cannot be described as reliably replacing only the collateral collection without checking the deployed behavior.

The collateral controller loads log rows by TX_FID and the detail controller's G_SENED. The ordinary CREATE_LOAN path invokes its VALIDATE request from KRD2201_1_API.VALIDATE_ALL, and separately invokes DO_NEW(NULL) during detail validation and non-migration creation. The master AFTER_TX does not independently invoke KRD2201_2_API.JUSTDOIT with ALL.

```mermaid
flowchart TD
    A["Collateral DO_NEW"] --> B["Initial KRD_TEMINAT_ALAKA insert"]
    B --> C["Read selected log or memorandum collateral"]
    C --> D{"Memorandum reference present?"}
    D -->|No| E["Link existing collateral ID"]
    D -->|Yes| F["Read facility and SCOR_TEMINAT"]
    F --> G["Check currency and prepare applicable journal"]
    G --> H{"Memorandum-driven copy branch?"}
    H -->|Yes| I["Copy eligible security or reuse supported reference"]
    I --> J["Create loan-collateral relationship"]
    E --> J
    H -->|No| K["No copy or final relation insert in this branch"]
```

DO_NEW first attempts an insert into KRD_TEMINAT_ALAKA using GETRECORD(PFID). Its subsequent UNION ALL reads a selected log row by FID and, when NVL(PFID,-2)=-2, the memorandum's scoring collateral using G_MEMORANDUM. The unconditional initial insert is significant because a NULL PFID cannot match a row through ordinary equality. Constraints, trigger behavior and retry safety are not established. The diagram describes the source branches, not successful execution of every branch during validation.

### 2. Collateral types and source records

| Code | Collateral | Scoring source | Contract-side target |
|---|---|---|---|
| A1 | Real estate | KRD_SCOR_REAL_ESTATE | KRD_SCOR_REAL_ESTATE_C |
| B1 | Vehicle | KRD_SCOR_AUTO | KRD_SCOR_AUTO_C |
| B2 | Guarantee | KRD_SCOR_QARANT | KRD_SCOR_QARANT_C |
| B3 | Other pledge | KRD_SKOR_GIROV_OTHER | KRD_SKOR_GIROV_OTHER_C |
| C1 | Deposit | KRD_SCOR_EMANET | KRD_SCOR_EMANET_C |
| D1 | Pledged goods | KRD_SCOR_ESYA | KRD_SCOR_ESYA_C |
| E1 | Shares | KRD_SCOR_SEHMLER | KRD_SCOR_SEHMLER_C |
| YY | Personal guarantor | KRD_SCOR_ZAMIN | KRD_SCOR_ZAMIN_C |

For a row with ERIZE_KOD, the controller reads the contract facility (KRD_TESIS) and the matching SCOR_TEMINAT record by FID and type. A missing currency on that record raises an application error. New A1/B1/B2/D1/E1 records are copied when NVL(OLD_NEW_TEM,2)=2 and TEM_ID is null. A1/B1/B2/E1 then fall back to the existing SCOR_TEMINAT.TEM_ID if no new FID was returned. B3 and YY do not have the same new/existing predicate; C1 instead joins the deposit by IBAN and its OLD_NEW_TEM predicate is commented out. D1 does not have the same explicit existing-ID fallback.

Selected source details are also copied where applicable:

| Type | Supporting information |
|---|---|
| A1 | Property composition, owners and powers of attorney |
| B1 / C1 | Powers of attorney |
| D1 | Gold/pledged-goods breakdown |
| YY | Guarantor income and expenses |

Several copies use a new item transaction identifier from GLBL_TRANSACTION_SEQ to relate valid supporting rows. The final KRD_SCOR_TEMINAT_ALAKA_C insert stores SENED_NO, TEM_FID and the logical OPEN_DATE. For a source row with no ERIZE_KOD, the controller inserts the relationship directly using TEM_ID instead of the memorandum copy route.

### 3. Collateral accounting and deposit blocking

| Type | Source-observed action |
|---|---|
| A1 / D1 | Resolve an account coordinate through GLBL_HESAP.YENIHESAPNO_IFEXISTS using the collateral account mapping from GLBL_PMF.KRTEM_DK_AL; append KRTEM2 journal input through PA_API#.APPEND_JWSQL. |
| C1 | Copy deposit information, resolve CS_ACCOUNT by IBAN and request BLOKE_API.BLOKE_KOY_KALDIR with action B, pledged amount, LOAN_BLOCK parameter and the new collateral FID as reference. |
| YY | For loan types outside KX/QN/OV, calculate L_TUTAR from the sum of non-deleted principal and interest plan rows. The guarantor insert nevertheless uses C.TUTAR for TEM_DEYER. |

KRTEM2 preparation is separate from the CREATE_LOAN limit voucher. Appending journal input is not proof of posting. The C1 routine receives an error output from BLOKE_API but does not explicitly check it in the reviewed block. The actual block, journal and relationship must be reconciled through the transaction context.

The collateral controller's standalone DO_ERASE retrieves a record using G_FID instead of its PFID argument and deletes KRD_TEMINAT_ALAKA by the retrieved FID. The detail controller also has a separate deletion path for contract-side collateral and deposit unblocking. See [Deletion and Reversal](#deletion-and-reversal) and [Open Questions](../error-handling.md#open-questions).

## Loan Categories

The editable Page 4 KRD2201_5 region is distinct from the header CATEGORY_KOD field. It reads category rows from APEX_KRD2201_5_COLL_V using COLL_NAME_D5. Category names are resolved by CATEGORY_ID in SP_LOAN_CATEGORY_PR; subcategory names by ID and CATEGORY_ID in SP_LOAN_SUB_CATEGORY_PR. The region exposes the category, subcategory, decision and associated document, with the document hidden in the display.

| Input | Responsibility |
|---|---|
| CATEGORY_CODE | Category classification |
| CATEGORY_SUB_CODE | Subcategory within the selected category |
| DECISION | Associated decision |
| DOC_NO | Loan document |
| FK_ID | Relationship propagated during staging; permanent master relationship is assigned by the controller |

Page 3 initializes KRD2201_5 from the relevant header staging rows. Its active WriteDB process calls the collection foreign-key propagation and APPLY_CHANGES before broker dispatch.

The reviewed KRD2201_5_API logic closes active LOAN_CATEGORY rows for the same document/category with a different subcategory, then inserts the selected category with the master FK, document, logical begin date, operator and decision. An existing matching subcategory is not described as deduplicated merely by this close-and-insert logic.

This is direct category persistence within CREATE_LOAN, not the separate category lifecycle managed by [LOAN_CATEGORY_API](../../../loan-category-api/README.md). Category amendment/deletion behavior remains an [open question](../error-handling.md#open-questions). The category body was reviewed during discovery but was not available for direct reinspection during the later editing pass.

## Additional Information

Page 13 captures product-dependent supplementary data such as guarantees and leasing information. Its insert, update and delete processes operate on KRD2201_10 through APEX_KRD2201_10_COLL_P; Page 3 WriteDB subsequently applies the staged changes. KRD2201_10_API persists the records during the master AFTER_TX sequence.

### 1. Guarantee profile integration

The central-bank request identifier can populate related data in two distinct form contexts. The Page 4 event in KRD2201_1_API checks for an existing MB_REQUEST_ID in KRD_GUARANTEE_INFO and displays a warning if found; it then retrieves JURI_GUA_PROFILE and fills agreement currency and amount. This warning alone does not establish a backend uniqueness constraint.

The Page 13 P13_MB_REQUEST_ID event in KRD2201_10_API retrieves JURI_GUA_PROFILE by REQUEST_ID and fills the following fields before calling the dynamic UI framework.

| Page 13 field | Source |
|---|---|
| PURPOSE_GUARANTEE | PURPOSE |
| PURCHASE_CONTRACT_DATE | CONTRACT_DATE |
| PURCHASE_CONTRACT_NUMBER | ECONTRACT_NUMBER |
| PURCHASE_CONTRACT_NAME | Fixed label: Müqavilə razılaşması |
| BENEFICIAR_ADRES | BENEFICIARY_LGL_ADDR |
| BENEFICIAR_NAME | BENEFICIARY_NAME |
| BENEFICIAR_VOEN | BENEFICIARY_TIN |
| GUARANTEE_TYPE | Performance = 3; AdvancePayment = 2; other values map to null |

The event requires a non-null request identifier. Its exception handler finalizes the UI JSON and logs the error; successful automatic population is not guaranteed for missing or ambiguous profile records.

### 2. Permanent supplementary data

KRD2201_10_API.DO_NEW inserts KRD_GUARANTEE_INFO using the selected staged record. Unlike controllers that explicitly use the permanent master globals for linkage, this insert takes FK_ID and SENED_NO from the log and TX_FID from the controller context.

| Information group | Representative stored fields |
|---|---|
| Identification | FK_ID, SENED_NO, TX_FID, REFERENCE_CODE, MB_REQUEST_ID |
| Guarantee and purpose | GUARANTEE_TYPE, CONTRACT_PURPOSE, PURPOSE_GUARANTEE, SOURCE_GUARANTEE_ISSUANCE, LOAN_PURPOSE |
| Beneficiary | BENEFICIAR_NAME, BENEFICIAR_VOEN, BENEFICIAR_ADRES |
| Banks and payment | CONFIRMING_BANK, ADVISING_BANK, PAYMENT_TERMS, PRINCIPAL_ACCOUNT_CHARGES, BENEFICIARY_ACCOUNT_CHARGES |
| Security and signatory | COLLATERAL_AMOUNT, SIGNATORY, SIGNATORY_POSITION |
| Leasing and purchase contract | LEASING_DELIVERY_ADRES, LEASING_STORAGE_ADRES, PURCHASE_CONTRACT_DATE, PURCHASE_CONTRACT_NUMBER, PURCHASE_CONTRACT_NAME |

The controller dispatches by each log row's STATE. I inserts, U invokes DO_AMMEND which unconditionally calls DO_NEW, and D invokes an empty DO_ERASE. Its reviewed validation routines only set/log the validation step. Therefore the form's update/delete functionality must not be described as proof of permanent in-place update/deletion. Verify uniqueness, foreign-key mapping and cleanup elsewhere.

This record describes additional contract terms. It does not independently establish issuance of a guarantee, financial posting, or creation of a separate loan operation.

## Transaction Execution

The transaction framework connects the staged form data to the master controller. The operation has distinct preparation, validation, authorization, execution and financial completion responsibilities. The exact workflow transitions between these responsibilities are deployment-dependent.

### 1. Submit and register staged data

The active Page 3 WriteDB process (sequence 40, AFTER_SUBMIT) runs for SAVE, CREATE and DELETE. It sets the broker transaction context, applies the master collection, obtains the staging PK and propagates applicable relationships to the remaining collections. It applies components in the following order:

| Order | Component | Relationship or responsibility |
|---|---|---|
| 1 | 0 | Master staging record and PK |
| 2 | 1 | Contract detail |
| 3 | 3 | Schedule parameters, associated through document number |
| 4–6 | 5, 6, 10 | Category, rate intervals and supplementary information |
| 7 | 2 | Collateral, associated through document number |
| 8 | 4 | Plan detail, associated through the schedule document |
| 9–10 | 1X, 1Y | Supplementary contract staging records |

The calls include UPDFK and APPLY_CHANGES; this is the intended propagation sequence rather than a guarantee that every generated collection routine updates its relationship correctly. The suffix-6 lookup uses the KRD2201_1 collection filter in the supplied code and remains an open question.

The process then calls TRN_BROKER.STARTTX for the applicable request. The master log view trigger registers row changes against KRD2201_0_API. Staging commits do not by themselves constitute final contract creation. See [Technical Reference](../technical-reference.md#apex-persistence) for the collection states and log DML mechanism.

### 2. Initialize and validate

KRD2201_0_API.JUSTDOIT begins by clearing LOAN_API additional-information data and calling INIT. INIT obtains the workflow process, TX_FID and transaction argument, loads master records and prepares the transaction summary using TRN_BROKER.SETTXDETAILS.

| Transaction summary | Source |
|---|---|
| Branch and description | First master log record |
| Customer and currency | MAX of the corresponding detail-log columns |
| Foreign-currency amount | SUM of detail TEKLIF_TUTAR |
| Local-currency amount | Amount multiplied by configured currency rate, rounded to 2 decimals |
| Book identifier | LOAN |

The aggregate is restricted by TX_FID but does not explicitly exclude deleted detail rows. The separate non-delete master validation enforces a single non-deleted detail record.

For the ordinary non-migration path, master VALIDATE_ALL invokes detail JUSTDOIT with VALIDATE. This includes product/contract checks, current-account staging where applicable, collateral and schedule validation, and the direct collateral preparation call described in [Collateral Registration](#collateral-registration). Online integration is also invoked when its condition applies.

If P_REQUEST = VALIDATE, the master calls LOAN_API.CREATE_JOURNAL_ENTRIES with CREATE for ordinary registration and returns. It does not continue into the main DO_NEW or AFTER_TX loop in that request. Validation can nevertheless have preparation side effects; it is not a read-only preview.

### 3. Workflow and approval

KRD2201_0_API.SET_PROCESS_PARAMETER retrieves the product/branch limit configuration, with fallback to branch 801 and then 5000, calculates the transaction amount in local currency, and retrieves the current user's maximum R-type limit from URA_USER_LIMIT.

The active code does not compare these values to decide the final LIMIT parameter: the amount comparison is commented. It passes -1 when CHECK_ONLINE_SALE is true and 1 otherwise. The concrete routing, voting requirements and interpretation of those values belong to the deployed workflow configuration and have not been established. A LIMIT value must not be interpreted as an authorization decision in isolation.

### 4. Authorized execution and component order

```mermaid
flowchart TD
    A["Broker dispatch to master JUSTDOIT"] --> B["Initialize and run applicable validation"]
    B --> C["Applicable online integration"]
    C --> D{"VALIDATE request?"}
    D -->|Yes| E["Prepare applicable journals and return"]
    D -->|No| F{"Transaction argument"}
    F -->|I or U| G["Master DO_NEW"]
    F -->|D| H["Master DO_ERASE"]
    G --> I["AFTER_TX - related controllers"]
    H --> I
    I --> J{"Ordinary non-migration path?"}
    J -->|Yes| K["Applicable booking or erase and history"]
    J -->|No| L["Skip ordinary booking and history"]
    K --> M["ENDPROCESS"]
    L --> M
```

The non-VALIDATE execution path (normally ALL) dispatches both I and U to DO_NEW. A separate U/DO_AMMEND branch follows and is unreachable in the reviewed code. Do not infer in-place amendment semantics from the U label.

AFTER_TX invokes the following controllers with ALL, in order:

| Step | Controller | Responsibility |
|---|---|---|
| 1 | KRD2201_1_API | Contract, facility, accounts and applicable collateral |
| 2 | KRD2201_1X_API | Supplementary staging lifecycle |
| 3 | KRD2201_1Y_API | Supplementary staging lifecycle |
| 4 | KRD2201_3_API | Plan parameters |
| 5 | KRD2201_4_API | Permanent payment-plan rows |
| 6 | KRD2201_5_API | Loan categories |
| 7 | KRD2201_6_API | Floating-rate intervals |
| 8 | KRD2201_10_API | Additional guarantee and contract information |

This is the backend call order, not the Page 3 staging-write order. The detail controller repeats applicable validation during its ALL request. Some child controllers dispatch by their individual staged row STATE rather than only the master transaction argument, and some request transaction-state changes themselves. Exact broker state timing and commit/rollback behavior require runtime verification.

### 5. Financial completion and history

For ordinary I/U transactions, the master calls BOOK_NEW, retrieves one detail log record by TX_FID and calls LOAN_API.CREATE_LOAN_HISTORY with CREATE_LOAN, SENED_NO, logical business date, TX_FID and transaction argument. Failure to retrieve a single detail record is reported by the master as a detail-log lookup failure.

For D, the ordinary path calls BOOK_ERASE with ERASE and CREATE_LOAN_HISTORY in deletion mode. ENDPROCESS requests DELETED for D and CLOSED otherwise.

The shared [CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) procedure can insert monetary history derived from posted journals, or a minimal history record when no qualifying monetary movements are present. History therefore does not by itself prove disbursement or posting. Its U path inserts history rather than updating a prior row in place.

The master DOCUMENT procedure delegates to GLBL_REPORT.PRINT_FORM_DOCUMENTS, but its calls inside JUSTDOIT are commented. No automatic contract-document printing is established by the active master execution path.

## Accounting

### 1. Accounting configuration and applicability

The supplied LOAN_OPERATION_DESC and LOAN_OPERATION_VOUCHER configuration identifies one CREATE_LOAN voucher template:

| Attribute | Value |
|---|---|
| Operation | CREATE_LOAN |
| Voucher FID | 61 |
| Group | DEFAULT |
| Requirement | P_LOAN_TYPE in ('KX', 'OV', 'KK') |
| SEQUENCE_ID | Not supplied (NULL) |

This template records the applicable contractual limit through the configured passive counter-account and loan limit account. It is distinct from an actual drawdown, principal repayment, or collateral voucher. Other loan types do not match this particular requirement, but additional configured expense or collateral processing is not excluded.

### 2. Voucher query and account mapping

The supplied operation query reads SS_KRD2201_0_LOG and SS_KRD2201_1_LOG for the transaction and left-joins KRD_TEKLIF_DETAY by SENED_NO. Deleted master rows are excluded. The mapping uses the following query aliases:

| Alias | Source or calculation |
|---|---|
| P_BRANCH_NO | Detail SUBE_KOD |
| P_CUSTOMER | Detail MUSTERI_NO |
| P_LIM_ACC | Permanent contract LIMIT_HESAP_NO |
| P_LOAN_TYPE | Detail KREDIT_KHAT |
| P_COUNTER_ACC | GLBL_HESAP.GET_ACCOUNT_PR('COUNTER_FOR_PASSIVE_ACC') |
| P_COUNTER_SUB | 9000 + permanent contract DOVIZ_KOD_LP |
| P_AMOUNT | NVL(detail TEKLIF_TUTAR, 0) |
| P_AMOUNT_LC | Configured currency rate for detail currency multiplied by P_AMOUNT |
| P_DESC | Master ACIKLAMA |

The left join means that the limit subaccount and the currency-dependent counter subaccount may not be available from the permanent contract at initial validation. Their resolution and successful journal creation depend on the shared service and actual transaction context. Do not replace missing coordinates with assumed account numbers.

| Journal field | Debit | Credit |
|---|---|---|
| Branch | P_BRANCH_NO | P_BRANCH_NO |
| Account | P_COUNTER_ACC | P_CUSTOMER |
| Subaccount | P_COUNTER_SUB | P_LIM_ACC |
| Transaction-currency amount | P_AMOUNT | P_AMOUNT |
| Local-currency amount | P_AMOUNT_LC | P_AMOUNT_LC |
| Description | P_DESC | P_DESC |
| Customer type / period / product | NULL | NULL |

The shared [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) resolves the operation, maps returned query columns to the configured template fields, evaluates the requirement and delegates the applicable journal records to the accounting service. The mapping is configuration-driven; no fixed deployed balance-account number was supplied.

### 3. Journal preparation versus posting

```mermaid
flowchart TD
    A["Master VALIDATE"] --> B["CREATE_JOURNAL_ENTRIES - CREATE"]
    B --> C["Evaluate configured voucher and prepare journal"]
    C -.-> D["Authorized business execution"]
    D --> E["Master BOOK_NEW"]
    E --> F{"Journal rows exist for TX_FID?"}
    F -->|Yes| G["Request CREATE_JOURNAL_ENTRIES - POST"]
    F -->|No| H["No POST call in BOOK_NEW"]
    G --> I["Create loan history"]
    H --> I
```

The master BOOK_NEW sets BOOKNEW and counts GL_JOURNAL_LINES for TX_FID. If any rows exist, it calls the shared journal service in POST mode. Its count does not filter JE_STATUS. The shared service's own template evaluation and posting conditions still apply.

A1/D1 collateral can append KRTEM2 journal input, and certain form events prepare expense-related data. Neither is proof of an additional posted CREATE_LOAN voucher. Reconcile actual GL_JOURNAL_LINES and linked accounts, including the posted status, against the transaction history before concluding that accounting has completed.

## Deletion and Reversal

Deleting the original registration is not equivalent to closing an existing loan through [2204 CLOSE](../../2204/operations/close.md). Deletion operates on the registration transaction and attempts to remove or reverse its effects. The supplied operation descriptor enables DELETE_CONTROL, but the full authorization and eligibility workflow is not supplied.

### 1. Staging and authorization

The master INSTEAD OF trigger maps deletion of a log-view record to STATE=D and VALID=Y rather than physically deleting the log row. It permits the delete action for CLOSED transactions while rejecting inserts/updates; this is a log-level constraint, not sufficient authorization to delete an approved agreement.

The online-sale removal/rejection guard may prevent deletion through the applicable framework path. See [Special Scenarios](#special-scenarios).

### 2. Master journal cancellation and contract cleanup

On transaction argument D, the master DO_ERASE counts posted journal lines (JE_STATUS=P) for TX_FID. If any exist, it invokes PA_API#.MUHASEBE_FISSIL with mode 2 before AFTER_TX.

The detail DO_ERASE subsequently retrieves KRD_TESIS and KRD_TEKLIF_DETAY by SENED_NO and performs these actions:

| Sequence | Action |
|---|---|
| 1 | Call LOAN_API.CHANGE_ACCOUNT_STATUS with status C for the document. |
| 2 | Delete KRD_TESIS, LOAN_PAYMENT_PLAN, KRD_ODEME_PLAN and KRD_TEKLIF_DETAY records by document. |
| 3 | Set the corresponding LM_FLOW.STATUS_END to OK. |
| 4 | Iterate the contract's KRD_SCOR_TEMINAT_ALAKA_C links and delete the applicable contract-side collateral records restricted by collateral FID and transaction FID. |
| 5 | For applicable deposit collateral, resolve open CS_ACCOUNT records by IBAN and request unblocking through BLOKE_API.BLOKE_KOY_KALDIR (action BI, recorded pledged amount/block reference, LOAN_BLOCK parameter). |
| 6 | Delete the matching deposit record and the document's contract-side collateral relationships. |

For ordinary non-migration deletion, the detail JUSTDOIT also deletes KRD_TEKLIF by the staged TEKLIF_ID. This is separate from the earlier master journal cancellation. The old explicit current-account closing call in detail DO_ERASE is commented; the shared account-status routine defines the actual account-closing scope.

The deposit lookup suppresses exceptions and the unblock call returns an error output that is not explicitly checked in the shown block. Supporting-detail deletion, foreign-key cascades and behavior for reused collateral must be verified rather than assumed.

### 3. History and subsequent-operation control

After the related controllers, the ordinary master deletion path calls BOOK_ERASE('ERASE'). That routine attempts journal cancellation only if broker state is WFDAP and posted rows remain. Its REVERSE branch is empty. This second conditional cancellation path is distinct from DO_ERASE.

LOAN_API.CREATE_LOAN_HISTORY in D mode marks existing history TRN_TYPE=D. For DELETE_CONTROL=Y, the shared history procedure checks for later non-deleted operation FIDs for the same document and transaction date and raises an error if prerequisites remain. This is a same-date FID-based sequence check, not a proof that every possible later loan operation is covered. The history update precedes the check, making correct surrounding transaction handling important.

ENDPROCESS requests DELETED. A DELETED state alone is not enough to establish that every external or financial effect was reversed.

### 4. Cleanup boundaries

The floating-rate controller deletes by its shared document identifier, the category deletion path has unresolved record-context handling, and the additional-information controller has an empty DO_ERASE. Some component amendments and collateral deletion also have unresolved behavior. No complete automatic cascade or recovery guarantee is established. See [Open Questions](../error-handling.md#open-questions).

## Special Scenarios

### Migration

The supplied master recognizes a dedicated migration description and sets G_MIG=1. The exact marker is a source-specific internal condition, not a user-facing migration instruction. In that branch it skips the ordinary master validation and the ordinary booking/history block. The detail controller also skips its normal validation/current-account preparation, non-migration collateral copy and certain cleanup actions. The VALIDATE request skips journal preparation for the migration description.

The master still initializes its context, invokes AFTER_TX on non-VALIDATE execution and calls ENDPROCESS. Other child controllers may run their own validation and persistence. Thus migration is not a separate configured operation and must not be described as bypassing all backend processing. The lifecycle and reset of the package-global migration flag require session-context verification.

### Online-sale integration

CHECK_ONLINE_SALE reads the transaction's master/detail logs and uses master CATEGORY_KOD=5 as the active condition. The function returns false on its handled errors. This flag is distinct from the detail controller's G_IS_ONLINE_OFFER, which is used in product checking and the BOB-specific KR_STATUS branch.

When the online-sale condition applies, master JUSTDOIT calls PEAK_PROCESS before the VALIDATE/ALL dispatch. Its principal responsibilities are:

| Responsibility | Reviewed mechanism |
|---|---|
| External context | Resolve the initiating user, map the branch and initialize IBS.API_CONTEXT. |
| Source relationship | Read SRC_TRANSACTION_LINK; create a missing link through an autonomous transaction with an independent commit. |
| Application synchronization | Resolve the external customer code and contract number, then use IBS.JUI_ONLINE_CREDIT / JUI_CREDIT_CSH to synchronize the source application and state. |
| Signature-related condition | The ALL/non-delete path raises an error when its loaded external state differs from ONLINE_CRD_DIRECTOR_ACCEPTED. A null state does not satisfy an ordinary PL/SQL inequality, so this must not be characterized as a complete external-signature validation guarantee. |
| State processing | The source contains NEW, SENDED_PEAK, REEVALUATION and DIRECTOR_ACCEPTED handling, including a request to set DONE_GNI. |
| Additional file integration | Products 70010, 70012 and 70015 enter the applicable file-service branch. |
| Removal/rejection | The controller includes conditional external deletion processing and a separate removal guard. CHECK_REMOVE_OPERTION rejects online-sale transactions based on the category condition, without independently checking the external acceptance state. |

The source-link commit can survive a subsequent local transaction error. Actual external calls, accepted-state transitions, response/error handling and deployment availability have not been tested. The BOB-specific online-offer status branch in contract creation does not establish that the IBS/PEAK integration is active at BOB. The external integration is documented as a conditional path, not the universal 2201 workflow.

### Other configuration-dependent paths

The guarantee request integration, product-specific schedule behavior, account options and memorandum autofill are described in their respective sections. They remain variants of the same CREATE_LOAN operation, not additional operation codes.

## Dependencies and Error Handling

See the [Technical Reference](../technical-reference.md) for the full component mapping, transaction boundaries and shared services, and [Troubleshooting](../error-handling.md) for source-observed error identifiers and unresolved issues. This reference is based on static inspection and supplied configuration; it does not certify runtime behavior. See the [evidence boundary](../README.md#evidence-and-review-boundary).
