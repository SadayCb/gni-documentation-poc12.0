# Screen Documentation Standard

[← Loan Management](README.md) · [Screen catalog](screens/README.md)

**POC 12.0 | Application documentation | Version 1.0**

## Architecture

```mermaid
flowchart TD
  B["Cross-screen business process"] --> S["APEX screen / user action"]
  S --> P["Page request / validation / process"]
  P --> C["Screen-specific controller / collection"]
  C --> A["Shared package services"]
  A --> D["Database, accounting and history"]
```

Conceptual model only. Actual paths must be verified against the supplied page export and current source. Not every screen has each layer.

## Required evidence and provenance

| Source | Evidence captured |
|---|---|
| APEX page export | Application ID, page ID, version, regions, items, buttons, events, conditions, processes, validations, dynamic actions, LOVs, computations, branches, authorization |
| Controller specification and body | Exact public contract, active branches, DML, transaction ownership and exceptions |
| Collection package | Workspace keys, structure, initialization, mutations, lifecycle |
| Sanitized screenshots / demonstrated workflow | Visible labels, user steps, result and role context |
| Approved configuration / business requirement | Product-specific and operation-specific rules |
| Existing shared package documents | Verified method links; do not duplicate established logic |

Record source identifier, revision/date if supplied, file name, component ID or line range, coverage status, and missing evidence. Never invent an application ID, screen title, field, request, procedure call, outcome or configuration. Distinguish observed source, inferred relationship, runtime verification and planned behavior. If an older version is needed, flag it before using it. A page number alone may not uniquely identify an APEX page across applications.

## Standard deliverables

| File | Responsibility |
|---|---|
| README.md | Purpose, application/page identity, role, source register, status, related screens and documents |
| user-guide.md | Sanitized screenshots, role and prerequisites, fields/actions, step-by-step behavior and result |
| business-workflows.md | Operation catalog, predicates, status transitions, approval/reversal, journals, plan effects and handoffs |
| technical-reference.md | Component inventory, request/condition/execution order, controller/collection interfaces, table access, authorization and traceability |
| error-handling.md | Source-observed errors, layer, trigger, effect, transaction scope and QA scenarios |
| assets/ | Approved sanitized images only |

Keep shared package logic in the existing [LOAN_API](loan-api/README.md), [LOAN_TRANCHE_API](loan-tranche-api/README.md) and [LOAN_CATEGORY_API](loan-category-api/README.md) pages. Link to exact method anchors after verifying the active call site. Cross-screen sequences belong in the [business process catalog](business-processes/README.md). Use English for repository documentation; retain exact UI labels and code identifiers when needed.

## Traceability contract

For each verified operation: operation ID → user action / button → request and condition → ordered validation/process → controller method → shared package method → DML / journal / history → result, status and error. Record missing segments explicitly. Identify pre-submit/client actions separately from server processes. Distinguish direct and delegated writes, explicit commit and rollback, and commented code from active code.

## Completion and review

- Inventory all supplied relevant components, counting active, conditional, disabled and unresolved elements separately.
- Verify exact method signatures and cross-references; identify unresolved dynamic SQL or configuration.
- Check all internal links, anchors, Mermaid fences and MkDocs navigation; run strict MkDocs build.
- Review content for confidentiality and remove sensitive account identifiers, customer data, credentials, raw source and unapproved screenshots.
- Keep static review separate from runtime/QA validation. No completed business workflow may be inferred from a placeholder.
- Work on a review branch; merge after explicit approval.

Status values: Planned, Awaiting evidence, Source review in progress, Static documentation complete, Runtime verified (only when actual tests are recorded). A successful build confirms site generation, not banking behavior.

## Publication boundary

This repository is currently public. Only approved derived documentation and explicitly sanitized assets may be published. Do not commit APEX exports, package bodies, database dumps, actual customer or bank records, credentials, connection strings or production configuration. Prefer private access before detailed internal screen work.
