# Documentation experience — migration standard

[← 2204 overview](portal.md)

**Status: Pilot for review; no full migration authorized yet.**

## Information architecture

| Destination | Purpose | Pilot status |
|---|---|---|
| Overview | Task-oriented entry points | Implemented |
| Operations | Business grouping and an overview plus topic pages per operation | Catalog complete; PAYMENT, TRANCHE, CLOSE, WOFF_PAYMENT and LP_PAYMENT migrated |
| User guide | Shared UI and user workflow | Existing guide linked |
| Architecture / accounting | Shared components, common logic, data and lifecycle | Existing references linked; decomposition pending |
| Troubleshooting | Canonical error IDs and diagnostic scope | Existing catalog linked |
| QA & validation | Canonical test status and approved decision records | Existing registers linked |
| Reference library | Preserved analysis, source provenance and audit | Existing files retained |

## Operation-page contract

Each operation folder starts with a README overview containing purpose, configuration availability, important effects and approval status. The six topic pages use Business Logic, Operation Guide, Accounting Rules, Payment Plan Effects, Technical Implementation and Operation Errors. Preserve the existing file paths. Each page uses ordinary Markdown headings, tables and links, with a sibling navigation row. A section may explicitly say not applicable or not established; do not manufacture a workflow. Link exact shared methods, existing error IDs and test IDs. Keep detailed source references at the bottom.

Use portable Markdown in the user-facing pilot so headings, lists and tables render in both GitHub and MkDocs. Mermaid fenced diagrams remain supported where the viewer renders them. Do not rely on Material-only content tabs, admonitions or grid-card syntax for navigation. Actual browser usability still requires review.

## Shared versus operation-specific ownership

| Shared 2204 reference | Operation-specific page |
|---|---|
| User Guide: navigation, common fields, submission | Operation Guide: operation-specific inputs and checks |
| Accounting Architecture: voucher engine and journal lifecycle | Accounting Rules: applicable roles and conditional movements |
| Payment Plan Architecture: shared calculation and persistence | Payment Plan Effects: applicable branches and effects |
| Technical Reference: shared controller, collection and framework | Technical Implementation: specific call sites and flow |
| Troubleshooting: common errors and diagnostic handling | Operation Errors: specific triggers |

Keep execution status and migration notes in canonical review records, not user-facing overviews. Preserve material uncertainty about eligibility, authorization and financial effects. The 22 remaining operation-specific notes are retained in operations/operation-guidance.md until migrated.

## Single source of truth

During the pilot, the original operation profile and source registers remain authoritative. The new page is a migrated review view. After approval and complete migration, operation-specific facts should live in the operation page, shared mechanisms in shared references, QA status only in the QA register, and historical evidence in the appendix. A brief linked summary is permitted; do not maintain competing detailed copies. Preserve stable identifiers and redirect or retain old anchors when changing paths.

## Migration and acceptance

1. Review the portal, all-operation catalog and PAYMENT layout.
2. Obtain user feedback on navigation, density, topic labels and technical depth.
3. After the approved PAYMENT layout, migrate the other profiles in batches and decompose large shared references. Preserve each prior profile and verify catalog coverage.
4. Reconcile all source facts, operation coverage, links, QA IDs and approval status; strict build and browser checks before handoff.

The original static review branch and main branch remain unchanged. The new layout does not imply operational or accounting certification.

## Single-page operation reference trial

PAYMENT is now presented as one standalone Markdown reference: operations/payment.md. The description, rules, inputs, process, plan, accounting, dependencies and error conditions appear on the same page. Use heading links for navigation and shared package links for deeper technical detail. The previous topic files are retained for link compatibility during the trial, not included in the primary MkDocs navigation. Apply the single-page layout to other operations only after review.
