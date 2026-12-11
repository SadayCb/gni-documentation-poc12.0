# CREATE_ACCOUNT — Loan account creation

[← 2204 — Operations](../README.md#operations)

*OAPI-dən icazə verilən subhesabların yaradılması*

## Description

CREATE_ACCOUNT creates requested loan-related subaccounts under an existing loan document. The operation definition explicitly describes an OAPI-oriented purpose: creation of permitted subaccounts. The reviewed 2204 controller takes requested account types from persisted transaction detail and calls the shared LOAN_API.CREATE_ACCOUNT procedure for each one.

The shared procedure is also used by other loan operations, such as [TRANCHE](tranche.md) and [WOFF](woff.md), to create accounts required by their respective configuration. CREATE_ACCOUNT is an operation code; LOAN_API.CREATE_ACCOUNT is a reusable procedure that accepts different operation codes.

The operation creates account structures and synchronizes their loan references. It is not a principal disbursement, repayment or a separate debit/credit settlement.

**On this page:** [Business Rules](#business-rules) · [Operation Configuration](#operation-configuration) · [Operation Process](#operation-process) · [Account Creation Rules](#account-creation-rules) · [GL Matrix](#gl-matrix) · [Account Opening](#account-opening) · [Reference Synchronization](#reference-synchronization) · [Accounting and History](#accounting-and-history) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

## Business Rules

| Rule | Implemented behavior |
|---|---|
| Intended use | OAPI creation of permitted loan subaccounts |
| Existing loan | Requires existing loan, facility and portfolio context |
| Requested accounts | Account types read from persisted SS_KRD2204_2_LOG rows for the transaction |
| Eligibility | Shared account configuration must permit CREATION_OPER_TYPE = CREATE_ACCOUNT |
| Creation condition | Evaluated per configured account type |
| Accounting dimensions | Product, customer classification, period, currency and base type determine the GL matrix row |
| Duplicate account | GET_NEW_ACC checks for an existing account with the same document and account type |
| Written-off loan | CREATE_ACCOUNT is allowed by the common WOFF-status restriction |
| Ordinary/tranche plan | No dedicated plan creation or tranche repayment |
| Authorization | Actual OAPI caller, request validation and permission checks require separate confirmation |

The configuration does not establish a fixed list of permitted account types. The effective set is determined by LOAN_ACC_TYPES_PR and its creation conditions. An account type existing in the general account register is not sufficient evidence that it can be created through this operation.

## Operation Configuration

| Parameter | Value |
|---|---|
| OPER_TYPE | CREATE_ACCOUNT |
| TRN_CALLER | 2204 |
| DELETE_CONTROL | N |
| PLAN_CONTROL | Y |
| IS_EOD_OPER_YN | Y |
| APEX_CONDITIONS | NULL |
| LOAN_LOV_QUERY | NULL |
| VOUCHER_QUERY | NULL |
| QUERY_RESULT_TYPE | NULL |
| Matching voucher templates | 0 in the supplied extract |

CREATE_ACCOUNT is not listed in the reviewed manual operation list. The OAPI purpose is explicit in the operation name, but the originating OAPI endpoint and request construction have not been supplied.

IS_EOD_OPER_YN = Y is an operation-definition flag. It is not evidence of a registered EOD job or actual scheduled execution. With VOUCHER_QUERY = NULL, the normal voucher wrapper does not reach its journal/EOD registration branch.

### Persisted operation input

| Data | Purpose |
|---|---|
| Header DOC_NO | Loan to which accounts belong |
| Header OPER_TYPE | CREATE_ACCOUNT |
| Header TX_FID | Transaction identifier |
| Detail ACC_TYPE | Requested account type |
| Detail TX_FID | Associates request rows with the transaction |

The controller's special creation loop does not use the detail amount or payment account as a creation argument. No dedicated editable amount, allocation or account-selection UI is established. These are persisted inputs, not an OAPI request schema.

## Operation Process

```mermaid
flowchart TD
    A["Authorized OAPI originating request — endpoint unverified"] -.-> B["Persist header and requested account types"]
    B --> C["VALIDATE_ROW — portfolio validation"]
    C --> D["DO_NEW — read requested detail rows"]
    D --> E["LOAN_API.CREATE_ACCOUNT for each ACC_TYPE"]
    E --> F["Evaluate account creation configuration"]
    F --> G["Resolve currency, period and GL matrix"]
    G --> H["GET_NEW_ACC — validate type and duplicate"]
    H --> I["GLBL_HESAP.YENI_M2_HESAPNO"]
    I --> J["Synchronize loan account references"]
    J --> K["Collect created account information"]
    K --> L["Finalize metadata"]
    L --> M["BOOK_NEW — applicable plan control"]
    M --> N["Operation history and finalization"]
```

The diagram represents the intended controller and shared-method responsibilities. It does not establish that the initiating OAPI request is authorized, or that the delegated account service creates and commits each requested account successfully.

### 1. Validate the loan

VALIDATE_ROW first executes a count against LOAN_REPORT_API.GET_LOAN_LOV_QUERY. For CREATE_ACCOUNT it then explicitly sets the count to 1, bypassing the usual zero-row and duplicate-row checks. The portfolio lookup remains active and requires one matching LOAN_PORTFOLIO_LITE row.

This differs from the missing-query sentinel behavior of [DEL_FROM_NPL](del-from-npl.md): CREATE_ACCOUNT has an explicit count override. It does not establish a separate open-loan, disbursement-status or requested-account authorization predicate. The common WOFF restriction permits CREATE_ACCOUNT.

### 2. Process the requested account types

On insert/update execution, JUSTDOIT calls DO_NEW before BOOK_NEW. DO_NEW initializes the shared loan and metadata context. It stages LAST_CALC_ACCESS_DATE to logical date minus one if the existing value is non-NULL.

The CREATE_ACCOUNT branch reads every SS_KRD2204_2_LOG row with the header TX_FID. For each row, it calls the shared procedure with:

| Argument | Value |
|---|---|
| P_DOC_NO | Header DOC_NO |
| P_OPER_TYPE | CREATE_ACCOUNT |
| P_ACC_TYPE | Detail ACC_TYPE |
| P_TX_FID | Header TX_FID |
| P_CREATED_ACC | Output collection |

The controller does not explicitly filter deleted detail rows, remove duplicate account types, reject NULL account types or order this loop. By contrast, the shared procedure orders its matching configuration rows by CREATION_SEQUENCE_ID.

A NULL P_ACC_TYPE has a defined broad-selection meaning in the shared procedure: all matching configured account types are candidates. It is therefore important to validate the requested list before dispatch. Duplicate detail rows can lead to repeated creation attempts and the shared duplicate-account check.

The controller initializes its combined collection to NULL and combines each returned collection through MULTISET UNION, then conditionally serializes the result. The handling of the initial NULL collection, empty outputs and multiple requests should be verified in the deployed Oracle environment; do not assume the accumulation always returns a complete audit list.

### 3. Create and synchronize accounts

[LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) loads the loan and facility, resolves accounting dimensions, evaluates account-type configuration, and calls GET_NEW_ACC for each eligible candidate.

After creation, it synchronizes legacy account-reference fields from LOAN_ACCOUNTS. This is direct DML inside the shared method, not just an OLD/NEW metadata update.

The detailed creation rules are described below.

### 4. Finalize the transaction

When the combined output collection is non-NULL and contains records, the controller calls ADD_ADDITIONAL_INFO using the account type as the tag and branch/customer/subaccount coordinates as the value. It calls FINALIZE_ADDTIONAL_PROCESS for the loan and offer.

No operation-specific repayment or tranche creation is called. The tranche-enabled controller explicitly permits CREATE_ACCOUNT in its no-action tranche dispatch branch.

BOOK_NEW checks existing journal lines before requesting POST, and the common APEX/SS-only plan-control branch applies when enabled. JUSTDOIT records history and, for applicable APEX/SS insert/update callers, invokes overdue correction, processes documents and requests the CLOSED transaction state. The OAPI caller does not automatically enter those APEX/SS-only branches.

## Account Creation Rules

### 1. Establish the accounting context

The shared procedure selects one KRD_TEKLIF_DETAY record and one KRD_TESIS record by SENED_NO. It resolves the following dimensions:

| Dimension | Source |
|---|---|
| Branch and customer | Contract SUBE_KOD and MUSTERI_NO |
| Product | Contract product code |
| Duration | GLBL_TARIH.DAYSBETWEEN(SOZLESME_TAR, BITME_TAR) |
| Customer classification | GLBL_NAME.GET_CUSTOMER_NOVU_CODE |
| Period | SP_FAIZ_GUN_TANIM_PR |
| Matrix period ID | NVL(GROUPED_PERIOD_ID, FID) |
| Main-account link | Current contract KREDI_HESAP_NO |
| Interest rate | Contract FAIZ_ORAN |

The period query selects an entry whose URUN_KSA contains KRD and whose inclusive duration bounds contain the calculated duration. It requires one matching row; missing or ambiguous periods invoke the GNI_2201_1_NOFTERMT error path.

### 2. Select candidate account types

LOAN_ACC_TYPES_PR determines which accounts can be created and under what conditions.

| Configuration field | Responsibility |
|---|---|
| ACC_TYPE | Account-type identifier |
| ACC_TYPE_DESC | Description used in creation error context |
| CREATION_OPER_TYPE | List of operation codes permitted to create this account type |
| CREATION_SEQUENCE_ID | Order of matching candidates within one procedure call |
| CREATION_CONDITION | Dynamic condition evaluated for the candidate |
| ACC_TYPE_GROUP | Logical account grouping and matrix base/rate behavior |
| CURRENCY_SOURCE | LOCAL or contract currency |
| ACC_BALANCE_TYPE | ON, OFF or ALL compatibility |

P_ACC_TYPE restricts candidates to the exact requested type when non-NULL. The operation must also occur in the candidate's CREATION_OPER_TYPE list.

CREATION_CONDITION is evaluated dynamically with bound loan record LP, facility record LT, transaction FID L_TX_FID and account type L_ACC_TYPE. A NULL condition defaults to true; a false or NULL result skips creation. An evaluation failure invokes the error helper.

No matching candidate is not itself an error: the explicit missing-configuration error is commented out. The output can therefore be empty despite normal return.

### Example — requested account types

Assume an authorized request includes MAIN, INT and COM. Suppose the actual configuration allows CREATE_ACCOUNT for INT and COM but not MAIN, and the COM condition evaluates false.

| Requested type | Creation operation allowed? | Condition | Result |
|---|---|---|---|
| MAIN | No | — | Not selected |
| INT | Yes | True | Attempt creation |
| COM | Yes | False | Skip |

This example is hypothetical; the actual allowed account types have not been obtained. It illustrates why a successful procedure return does not prove all requested accounts were created. Reconcile the output and actual CS_ACCOUNT rows with the original request.

## GL Matrix

The procedure calls [GET_GL_ACC_FROM_MATRIX](../../../loan-api/api-reference.md#get-gl-acc-from-matrix) with explicit dimensions. It does not pass P_LOAN_DOC_NO in this call, so the function does not replace those dimensions with values from an existing MAIN account.

### Matrix selection

| Dimension | Rule |
|---|---|
| Product | SP_URUN_PR.FID or FK_ID according to MATRIX_WITH_MAIN_PRODUCT_ID |
| Customer type | MUSTERI_NOVU_LP |
| Period | MUDDET_NOVU_LP |
| Currency category | MV for currency ID 1; XV otherwise |
| Matrix base | OVD_MAIN for OVD_MAIN, OVD_INT and PEN account groups; MAIN for others |
| Base predicate | NEZ_HES is non-NULL for MAIN; NULL for OVD_MAIN |

The account's actual currency ID is 1 when CURRENCY_SOURCE = LOCAL; otherwise it is DOVIZ_KOD_LP from the contract. The matrix requires exactly one matching GL_URUN_HESAP_PR row.

### Selected GL columns

| Account type | Matrix column |
|---|---|
| MAIN / OVD_MAIN | HESAP_NO (different base rows) |
| INT / OVD_INT | FAIZ_OHD_HES |
| OVD_CALC_INT / PEN_MAIN / PEN_INT | CER_FAIZ_OHD_HES |
| LIM | KR_XATTI_HES |
| FROZEN_INT | DON_FAIZ_OHD_HES |
| FROZEN_PEN_INT | DON_CER_FAIZ_OHD_HES |
| MAIN_TRS | MAIN_TRS |
| INT_TRS / TRS_CALC_INT | INT_TRS |
| LP_MAIN | MK_HES |
| NPL_MAIN / NPL_MAIN_TRS | UMD_KR_BALANSK_HES |
| NPL_INT / NPL_INT_TRS / NPL_TRS_CALC_INT | UMD_FZ_BALANSK_HES |
| NPL_LP_MAIN | UMD_MK_HES |
| INT_VIRT | INT_VIRT |
| COM | KOM_OHD_HES |
| FEE | FEE |

These are examples of supported selectors in the shared matrix function, not the authorized CREATE_ACCOUNT list. The full selector mapping is available in the linked method reference. A missing or ambiguous matrix row, unsupported selector or NULL resolved GL account prevents normal creation.

## Account Opening

### Active/passive classification and rates

[GET_GL_ACC_ACTIVE_PASSIVE](../../../loan-api/api-reference.md#get-gl-acc-active-passive) reads GL_ACCOUNT_DEFINE.ACTIVE for the resolved GL account.

| Account group | GL classification | Credit interest rate | Debit interest rate |
|---|---|---|---|
| MAIN / OVD_MAIN | P | FAIZ_ORAN | NULL |
| MAIN / OVD_MAIN | A | NULL | FAIZ_ORAN |
| Other combinations | Any | NULL | NULL |

For a hypothetical MAIN account classified A with contract FAIZ_ORAN = 12, the account service receives debit interest rate 12 and NULL credit interest rate. This is account setup, not an interest accrual or posting.

### Balance-sheet compatibility

[GET_NEW_ACC](../../../loan-api/api-reference.md#get-new-acc) validates that the account type's ACC_BALANCE_TYPE permits the selected GL account:

| First character of GL account | Derived classification |
|---|---|
| 9 | OFF |
| Other (including NULL comparison) | ON |

ACC_BALANCE_TYPE = ALL accepts either classification. This is the implementation's classification rule, not a general accounting numbering standard. A missing/incompatible account configuration invokes the corresponding error.

### Duplicate protection

The function searches CS_ACCOUNT for the same loan document and account type. It does not filter by closed status, branch, currency or tranche. Any matching account invokes the duplicate-account error; the function does not reuse an existing account number.

This check is not an explicit concurrency lock. Concurrent requests and the underlying uniqueness constraints must be considered separately.

### Delegate account creation

GET_NEW_ACC calls GLBL_HESAP.YENI_M2_HESAPNO with the resolved branch, customer, GL account, currency, main-account link, rates, product, period, loan document, account type and transaction FID. It returns the account number supplied by that service.

The shared procedure passes the current contract KREDI_HESAP_NO as the main-account linkage, with NULL detail code and commission rate. The locally loaded contract record is not refreshed within its candidate loop after creating MAIN. Creation order and linkage should therefore be checked where multiple accounts are created in a single call. Separate controller calls reload their context.

The account description is used in the error message but is not forwarded to the underlying account-service creation argument. No separate NULL or positive-result validation is performed on the returned number.

The implementation of GLBL_HESAP.YENI_M2_HESAPNO is not in the reviewed source set. Its internal account insertion, numbering, authorization and transaction behavior remain outside this document's verified boundary.

## Reference Synchronization

After at least one account is returned as created, LOAN_API.CREATE_ACCOUNT reads LOAN_ACCOUNTS for the loan document and synchronizes the corresponding reference fields.

### Facility references

| KRD_TESIS target | LOAN_ACCOUNTS source |
|---|---|
| KREDI_HESAP_NO | MAIN_ACC |
| FAIZ_HESAP_NO | INT_ACC |
| TAKIP_HESAP_NO | OVD_MAIN_ACC |
| TAKIP_AFAIZ_HESAP_NO | OVD_INT_ACC |
| TAKIP_HFAIZ_HESAP_NO | OVD_CALC_INT_ACC |
| CERIME_HESAP_NO | PEN_MAIN_ACC |
| KREDI_HESAP_NO_TRS | MAIN_TRS_ACC |
| FAIZ_HESAP_NO_TRS | INT_TRS_ACC |
| NPL_KR_HESAP_NO | NPL_MAIN_ACC |
| FAIZ_HESAP_NO_VIRT | INT_VIRT_ACC |
| KOM_HESAP_NO | COM_ACC |

These are representative mappings; the shared procedure also assigns other collection, frozen, transit, partner-payment and NPL references. See [CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) for the synchronization contract.

### Contract references

| KRD_TEKLIF_DETAY target | LOAN_ACCOUNTS source |
|---|---|
| KREDI_HESAP_NO | MAIN_ACC |
| LIMIT_HESAP_NO | LIM_ACC |

The UPDATE assigns the view's values directly, including NULLs. A new account can therefore trigger synchronization of references beyond the newly created type. The implementation does not check the affected-row count.

Verify that LOAN_ACCOUNTS is complete and unambiguous for the document. A missing view row, incomplete projection or duplicate row may prevent the intended synchronization or produce unexpected reference values.

## Accounting and History

### No dedicated voucher

The operation has NULL VOUCHER_QUERY and no matching voucher templates. [CREATE_JOURNAL_ENTRIES](../../../loan-api/api-reference.md#create-journal-entries) skips voucher processing when the query is NULL, including the expense-only branch.

This is different from [DISBURSE_LOAN](disburse-loan.md), which has a query but no matching template in the supplied configuration. CREATE_ACCOUNT does not establish an operation-specific monetary debit or credit. The delegated account service's internal effects must be confirmed independently.

### Created-account metadata

The shared procedure returns a collection containing branch, customer, account number and account type. The controller combines the results and records created-account identities through ADD_ADDITIONAL_INFO.

[FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) applies staged mapped changes and writes OLD/NEW and snapshot references to the active metadata workspace. It does not itself insert history or commit.

[CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) serializes the metadata and records monetary movements if qualifying posted journals exist. If no qualifying journal rows exist, it can insert a metadata-only history record. Thus account creation can have history without a monetary movement.

### Plan control and reversal

PLAN_CONTROL = Y, but BOOK_NEW invokes the configured plan-control loop only for APEX/SS callers. The intended OAPI route is not automatically covered by that condition. No ordinary plan replacement or tranche payment is configured.

DELETE_CONTROL = N skips the later-operation history-sequence check in CREATE_LOAN_HISTORY's deletion branch. This is not permission to delete the operation.

The generic [REVERSE_UPDATE](../../../loan-api/api-reference.md#reverse-update) restores mapped OLD fields and logged snapshots. The reviewed controller has no CREATE_ACCOUNT-specific deletion of the newly created subaccounts or restoration of the direct LOAN_ACCOUNTS-based reference synchronization. Recording account identities in additional metadata alone does not establish automatic physical account removal.

Use the [shared reversal mechanism](../technical-reference.md#reversal) only within the authorized recovery workflow; actual account cleanup, references and balances require independent reconciliation.

## Dependencies

### Controller procedures

Package: GAIA.KRD2204_0_API

| Procedure | Responsibility |
|---|---|
| VALIDATE_ROW | Explicit lookup-count override and remaining portfolio/status checks |
| DO_NEW | Read requested account types, invoke shared creation and collect metadata |
| JUSTDOIT | Common validation, execution and history |
| BOOK_NEW | Conditional posting request and caller-gated plan control |
| DO_ERASE / BOOK_ERASE | Generic reversal path |

### Shared methods

| Method | Purpose |
|---|---|
| [LOAN_API.CREATE_ACCOUNT](../../../loan-api/api-reference.md#create-account) | Evaluate account configuration and synchronize references |
| [LOAN_API.GET_GL_ACC_FROM_MATRIX](../../../loan-api/api-reference.md#get-gl-acc-from-matrix) | Resolve accounting matrix and GL account |
| [LOAN_API.GET_GL_ACC_ACTIVE_PASSIVE](../../../loan-api/api-reference.md#get-gl-acc-active-passive) | Stored active/passive classification |
| [LOAN_API.GET_NEW_ACC](../../../loan-api/api-reference.md#get-new-acc) | Account-type compatibility and duplicate check |
| GLBL_HESAP.YENI_M2_HESAPNO | Delegated subaccount opening |
| GLBL_NAME.GET_CUSTOMER_NOVU_CODE | Customer classification |
| GLBL_TARIH.DAYSBETWEEN | Contract-duration calculation |
| [LOAN_API.FINALIZE_ADDTIONAL_PROCESS](../../../loan-api/api-reference.md#finalize-addtional-process) | Mapped metadata application |
| [LOAN_API.CREATE_LOAN_HISTORY](../../../loan-api/api-reference.md#create-loan-history) | Operation and additional metadata history |
| [LOAN_API.DO_PLAN_CONTROL](../../../loan-api/api-reference.md#do-plan-control) | Applicable caller-gated plan validation |

No direct LOAN_CATEGORY_API call or tranche creation is established for CREATE_ACCOUNT.

### Data objects

| Object | Role |
|---|---|
| KRD_TEKLIF_DETAY / KRD_TESIS | Existing loan and account references |
| SS_KRD2204_0_LOG / SS_KRD2204_2_LOG | Header and requested account types |
| LOAN_PORTFOLIO_LITE | Common portfolio validation |
| LOAN_ACC_TYPES_PR | Creation conditions, currency and account classification |
| SP_FAIZ_GUN_TANIM_PR | Accounting period dimension |
| SP_URUN_PR / GL_URUN_HESAP_PR | Product and GL matrix |
| GL_ACCOUNT_DEFINE | Active/passive classification |
| CS_ACCOUNT | Existing account lookup and actual account evidence |
| LOAN_ACCOUNTS | Account-reference projection |
| LOAN_OPERATION_DESC / LOAN_OPERATION_VOUCHER | Operation and voucher configuration |
| LOAN_OPERATION_HISTORY | Operation metadata and history |

## Error Handling

| Situation | What to review |
|---|---|
| Missing loan/facility/portfolio | Document number and matching records |
| No permitted candidate | Requested ACC_TYPE and CREATION_OPER_TYPE |
| Creation skipped | CREATION_CONDITION result and actual output |
| Invalid period | Contract dates and unique matching period bounds |
| Missing or duplicate GL matrix | Product, customer category, period, currency and base |
| NULL GL account | Configured column for the requested account type |
| ON/OFF mismatch | ACC_BALANCE_TYPE and selected GL account classification |
| Existing account | Same document/type, including closed accounts |
| Account-service failure | Authorized service diagnostic and actual returned account |
| Incomplete reference synchronization | LOAN_ACCOUNTS and resulting contract/facility fields |
| Uncertain creation | Reconcile actual accounts and history before retrying |

### Implementation details to verify

- The explicit lookup-count override is not an OAPI authorization check.
- The detail loop has no explicit state filter, NULL-type validation, deduplication or ordering. NULL account type widens the shared candidate selection.
- The controller initializes its aggregate collection to NULL before MULTISET UNION. Test accumulation and recorded metadata for multiple and empty results.
- No matching configuration or false creation condition can return an empty collection without raising a missing-candidate error.
- The duplicate check includes closed accounts and does not provide an explicit locking guarantee.
- The shared procedure can synchronize unrelated account references to NULL when the projection is incomplete.
- Creation and direct reference updates have no explicit commit/rollback in the reviewed shared procedure. Verify delegated transaction behavior and atomicity.
- The original OAPI endpoint, allowed account configuration rows and lower-level account service are not established. No specific account-type permissions or complete reversal behavior can be asserted without them.

Recommended authorized tests include one permitted type, multiple requested types, disallowed and false-condition types, duplicate/closed accounts, NULL and deleted detail rows, local and foreign currency, ON/OFF mismatch, missing/duplicate matrix, initial MAIN linkage, synchronization, partial failure and authorized reversal. These are review cases, not executed results or confirmed production defects.

[2204 Technical Reference](../technical-reference.md) · [Troubleshooting](../error-handling.md) · [← 2204 — Operations](../README.md#operations)
