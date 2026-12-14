# 2201 — Troubleshooting

[← 2201 — Loan Agreement Registration](README.md)

## Validation and processing errors

| Condition or message identifier | Investigation |
|---|---|
| GNI_2201_0_NODF / GNI_2201_0_NOMDF / GNI_2201_0_ERRTF | Check the required non-deleted contract detail and master/detail consistency in the staging transaction. |
| GNI_SYSTEM_LOAN_PRODUCT_PERIOD_CONTROL / GNI_SYSTEM_LOAN_PRODUCT_PERCENT_CONTROL / GNI_SYSTEM_LOAN_PRODUCT_AMOUNT_CONTROL / GNI_SYSTEM_LOAN_PRODUCT_CURRENCY_CONTROL | Verify the requested values against one valid product combination, not independent limits from different combinations. |
| GNI_SYSTEM_LOAN_PRODUCT_FULL_ERROR | Verify the product configuration and active combinations. |
| GNI_2201_1_3INFOWRONG | Check the plan parameter record for the transaction. |
| GNI_2201_1_KTKX | Check the line type for KK/KX. |
| GNI_2201_1_GUATC | QN requires schedule 20 or 4 in the reviewed controller. |
| GNI_2201_1_OBT / GNI_2201_1_OBTKVT | Verify first payment date for applicable loan types. |
| GNI_2201_1_KVT | Check contract date against the logical business date. |
| GNI_2201_1_1INFOWRONG | Verify the additional contract staging record. |
| GNI_2201_1_MKM / GNI_2201_1_MKK | Check duplicate memorandum or agreement references on insert. |
| Data has been updated by another user | Reload the current staged record and review differences before retrying. |
| Proses Closed duzeltilemez | The master log trigger rejects insert/update for a closed transaction. Use the authorized lifecycle rather than editing closed log records. |
| Edit lock failure / prior-business-date transaction | Check broker edit permissions, concurrent access and the transaction date. |
| Master collection record absent | Verify that the requested transaction and its staging master remain accessible. |
| Collateral currency missing | Verify the scoring collateral currency and corresponding source record. |
| SCHEDULE_CONVERSION_DATE_NOTNULL | Verify the product's conversion requirement and 1Y conversion date. |
| GNI_MAIN_GRACE_PERIOD_FORMAT / GNI_INT_GRACE_PERIOD_FORMAT | Check the comma-separated numeric or range syntax of grace values. |
| Floating-rate data missing / payment after maturity | Check the applicable Page 5 rate intervals and editable plan dates. |
| Blocked-account mapping error | Verify product 140051, customer type and currency configuration. |
| External request/profile error | Check the guarantee request ID or applicable online transaction context before retrying. |

Message identifiers and conditions are source-observed; descriptive conditions are not exact message text. Actual localized text depends on message configuration.

## Investigation sequence

Identify the transaction by TX_FID; use SENED_NO for permanent loan records. Investigate according to the last established completion boundary:

| Area | Inspect |
|---|---|
| Transaction | GLBL_TRANSACTION and applicable broker error/step information |
| Staging | SS_KRD2201_0_LOG, SS_KRD2201_1_LOG and relevant child logs |
| Contract and accounts | KRD_TEKLIF, KRD_TEKLIF_DETAY, KRD_TESIS and loan-linked CS_ACCOUNT |
| Schedule | CREATE_SCHEDULE_PARAMETRS, KRD_ODEME_PLAN, LOAN_PAYMENT_PLAN and LOAN_FLOW_RATIO_INFO |
| Accounting and history | GL_JOURNAL_LINES (including JE_STATUS), LOAN_OPERATION_HISTORY |
| Related data | KRD_SCOR_TEMINAT_ALAKA_C, LOAN_CATEGORY, KRD_GUARANTEE_INFO and applicable external references |

These are diagnostic references, not a prescription to edit records. Compare the applicable data against the [operation flow](operations/create-loan.md#transaction-execution).

Do not manually rerun individual creation routines, change transaction states, delete logs or reverse journals to resolve an uncertain result. The staging commit and some external/validation side effects can survive an error in a later step. Establish the actual completion boundary first and use the authorized recovery procedure.

## Open Questions

The following are static source observations, not confirmed production defects.

| Area | Observation to verify |
|---|---|
| Memorandum | Master mandatory-memorandum flag is initialized to N in the supplied path; automatic population flag is also defaulted to N. Verify deployment configuration. |
| Workflow | Effective approval transitions, roles and interpretation of LIMIT remain unverified. |
| Amendments | In several controllers the I/U branch precedes a separate U branch, making that latter branch unreachable as written. Category and floating-rate amendment routines are empty. |
| Validation | Account-log and collateral preparation can occur during validation; verify repeat execution and recovery semantics. |
| Collateral collection | Page 7 UPD_INS removes KRD2201_2 members but passes COLL_NAME_D4 to the collateral insert; D4 is initialized as KRD2201_4. Verify deployed mapping. |
| Collateral | DO_NEW(NULL) begins with an insert using a record lookup by NULL; verify intended handling. DO_ERASE uses G_FID rather than PFID. |
| Category deletion | DO_ERASE uses a local record without populating it. |
| Floating rates | The Page 5 SELECT lacks explicit ordering/state filtering; DO_ERASE removes intervals by document. Verify interval order, coverage and deletion scope. |
| Temporary schedules | Verify isolation of ODEME_PLAN_TMP and ODEME_PLAN_TMP2 and the scope of unfiltered temporary-table DML. |
| Additional information | Amendment calls DO_NEW; deletion is empty in the reviewed body. Check uniqueness and cleanup elsewhere. |
| Plan detail | Verify the intended INT date and remaining-amount mapping in KRD2201_4_API. |
| Collection mapping | Review the suffix-6 collection filter in the Page 3 foreign-key propagation loop. |
| Online integration | Bank-specific availability, external approval, autonomous transaction and deletion behavior require deployment confirmation. |
| Migration | Verify initialization/reset of G_MIG across transaction contexts. |
| Deletion and history | Verify supporting-detail cleanup, reused collateral, returned unblock/cancellation error handling, and rollback if the same-date history sequence check rejects deletion. |
| Document printing | Main JUSTDOIT does not invoke the commented document-generation call. Verify the actual print route. |

See [Transaction and Data Boundaries](technical-reference.md#transaction-and-data-boundaries) before diagnosing partial execution.
