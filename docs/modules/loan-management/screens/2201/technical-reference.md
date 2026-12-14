# 2201 — Technical Reference

[← 2201 — Loan Agreement Registration](README.md)

## Architecture

```mermaid
flowchart TD
    A["APEX contract forms"] --> B["Session collections"]
    B --> C["Collection APPLY_CHANGES"]
    C --> D["APEX persistence API"]
    D --> E["Log view and INSTEAD OF trigger"]
    E --> F["Transaction log tables"]
    E --> G["TRN_BROKER registration"]
    F --> H["Authorized controller execution"]
    G --> H
    H --> I["Loan contract and shared services"]
```

The diagram describes responsibilities, not a guarantee of a single database transaction.

## Controller and data mapping

| Component suffix | Responsibility | Main permanent data or role |
|---|---|---|
| 0 | Master transaction and orchestration | KRD_TEKLIF |
| 1 | Contract validation, creation and accounts | KRD_TEKLIF_DETAY, KRD_TESIS |
| 1X | Additional contract inputs | Consumed by contract controller; no independent creation DML in reviewed lifecycle |
| 1Y | Supplementary contract inputs | Consumed by contract controller; no independent creation DML in reviewed lifecycle |
| 2 | Collateral registration | KRD_TEMINAT_ALAKA, KRD_SCOR_TEMINAT_ALAKA_C and collateral tables |
| 3 | Plan parameters | KRD_ODEME_PLAN |
| 4 | Plan rows | LOAN_PAYMENT_PLAN |
| 5 | Loan categories | LOAN_CATEGORY |
| 6 | Floating-rate intervals | LOAN_FLOW_RATIO_INFO |
| 10 | Guarantee and related information | KRD_GUARANTEE_INFO |

For these suffixes the object family includes KRD2201_<suffix>_API, APEX_KRD2201_<suffix>_COLL_P, APEX_KRD2201_<suffix>_API_P, APEX_KRD2201_<suffix>_COLL_V, SSV_KRD2201_<suffix>_LOG and SS_KRD2201_<suffix>_LOG. The inventory also contains suffix 9; its active role was not established and it is not included in the execution map.

KRD2201_1_API exposes shared contract identifiers including G_FKID, G_SENED, G_MEMORANDUM and G_TXFID, consumed by related controllers. Its specification also exposes branch, loan type, product, start date and online-offer context.

## APEX Persistence

Page 3 initializes the relevant collections and its active WriteDB process applies changes in the order 0, 1, 3, 5, 6, 10, 2, 4, 1X, 1Y, including foreign-key propagation before broker dispatch. This persistence order is not the same as the business execution order.

The reviewed master collection package maintains an original flag: O (existing unchanged), N (new), U (modified), D (deleted). APPLY_CHANGES maps N/U/D to the persistence API. A new unsaved member can be removed from the collection directly. When a checksum is supplied, the persistence API compares it against the current row before updating. A mismatch raises an error rather than silently overwriting the row.

The master log view exposes valid rows associated with caller 2201 and transaction metadata, with initiating-user/request filtering. The INSTEAD OF trigger resolves the transaction ID from the row or broker, logs the action, blocks insert/update for CLOSED transactions, maps DML to the base table and registers the row against KRD2201_0_API. A delete marks STATE = D and preserves VALID = Y. The base-table trigger assigns a sequence-generated FID when needed and maintains creation/update audit information.

## Transaction and Data Boundaries

```mermaid
flowchart TD
    A["Form and collection changes"] --> B["Persist staging records"]
    B --> C["Staging commit"]
    C --> D["Broker dispatch and authorization"]
    D --> E["VALIDATE request"]
    E --> F["Applicable journal preparation"]
    F -.-> G["Authorized ALL execution"]
    G --> H["Business persistence and related controllers"]
    H --> I["Applicable booking and history"]
    I --> J["CLOSED or DELETED"]
```

The reviewed master collection package commits in CREATE_COLL, DROP_COLL and APPLY_CHANGES. SET_SEQ_ID uses an autonomous transaction. Online integration also contains an autonomous transaction path. Therefore the staging lifecycle and final business execution cannot be described as one atomic rollback boundary. Validation is not necessarily read-only: the contract controller contains account-log and collateral preparation calls. Actual rollback behavior requires verification in the transaction framework.

KRD2201_0_API.SET_PROCESS_PARAMETER calculates limit context, but the active supplied implementation sets LIMIT to -1 for online sale and 1 otherwise; the amount-comparison code is commented. The actual workflow interpretation of these values, role assignment and transitions is not established by that procedure alone. Do not infer authorization from LIMIT or bypass the configured approval process.

## Configuration and Shared Services

| Source | Purpose |
|---|---|
| LOAN_OPERATION_DESC / LOAN_OPERATION_VOUCHER | CREATE_LOAN metadata and conditional accounting |
| PKRD_TURKOD_PR / PKRD_ORAN_PR | Product eligibility and permitted combinations |
| LOAN_SCHEDULE_TYPES | Schedule type, periods, grace and editability |
| Parametric field configuration / GLBL_LOV | Required, readonly, disabled, hidden and dependent LOV rules |
| [LOAN_API](../../loan-api/README.md) | Account creation, schedule calculation, journals and loan history |
| [LOAN_CATEGORY_API](../../loan-category-api/README.md) | Shared category-related services; 2201 also has direct category persistence |
| [LOAN_TRANCHE_API](../../loan-tranche-api/README.md) | Related tranche services; 2201 captures terms, but direct tranche creation is not established |

See [CREATE_LOAN](operations/create-loan.md) for the business execution sequence and [Open Questions](error-handling.md#open-questions) for implementation limitations.
