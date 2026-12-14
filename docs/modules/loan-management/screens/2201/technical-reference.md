# 2201 — Technical Reference

[← 2201](README.md) · [Operations](README.md#operations)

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

For these suffixes the object family includes `KRD2201_<suffix>_API`, `APEX_KRD2201_<suffix>_COLL_P`, `APEX_KRD2201_<suffix>_API_P`, `APEX_KRD2201_<suffix>_COLL_V`, `SSV_KRD2201_<suffix>_LOG` and `SS_KRD2201_<suffix>_LOG`. The inventory also contains suffix 9; its active role was not established and it is not included in the execution map.

KRD2201_1_API exposes shared contract identifiers including G_FKID, G_SENED, G_MEMORANDUM and G_TXFID, consumed by related controllers. Its specification also exposes branch, loan type, product, start date and online-offer context.

## APEX Persistence

Page 3 initializes the collections for CREATE_MAIN, INIT and VIEW. Initialization uses the following staging relationships:

| Collection suffix | Initialization selector |
|---|---|
| 0 | Master log FID (PK) |
| 1, 5, 6, 10 | FK_ID in master collection FIDs |
| 2, 3 | FK_ID in detail collection FIDs |
| 4 | FK_ID in schedule parameter collection FIDs |
| 1X, 1Y | TX_FID in master collection transaction IDs |

The Page 3 Lock Record process runs on INIT and checks `TRN_BROKER.WF_LOCK_AMEND_ERASE` for the current transaction and application user. The separate EDIT_KONTROL process runs on VIEW/INIT: it changes FORM_REQUEST to VIEW when the broker reports delete-only access, rejects editing transactions dated before the logical business date, and rejects access if the corresponding master collection record is absent. These checks are not a complete specification of broker authorization.

The active WriteDB process persists these collections and invokes the broker. Its exact sequence is documented in [Transaction Execution](operations/create-loan.md#transaction-execution). Staging FIDs are not interchangeable with the permanent KRD_TEKLIF.FID returned during contract creation.

The reviewed master collection package uses a collection change flag, distinct from the persisted transaction argument or log STATE.

| Collection flag | Meaning | APPLY_CHANGES action |
|---|---|---|
| O | Existing, unchanged | None |
| N | New | Insert |
| U | Modified existing member | Update |
| D | Deleted existing member | Delete through persistence API |

A new unsaved member can be removed directly. A modified new member remains N. When a checksum is supplied, the persistence API compares it against the current row before updating; a mismatch raises an error. These details are established for the master implementation, not automatically for every child package.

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

The reviewed master collection package commits in CREATE_COLL, DROP_COLL and APPLY_CHANGES. SET_SEQ_ID uses an autonomous transaction. Schedule request logging and online source-link creation also have autonomous transaction paths. Therefore the staging lifecycle and final business execution cannot be described as one atomic rollback boundary. Validation is not necessarily read-only: the contract controller contains account-log and collateral preparation calls. Actual rollback behavior requires verification in the transaction framework.

Workflow parameter calculation is described in [Workflow and approval](operations/create-loan.md#3-workflow-and-approval). Effective role assignment and transitions remain unverified. A workflow parameter is not an authorization decision.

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
