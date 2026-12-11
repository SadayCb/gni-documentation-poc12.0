# Documentation experience — migration standard

[← 2204 overview](portal.md)

**Status: Pilot for review; no full migration authorized yet.**

## Information architecture

| Destination | Purpose | Pilot status |
|---|---|---|
| Overview | Task-oriented entry points | Implemented |
| Operations | Business grouping and one page per operation | Catalog complete; PAYMENT pilot only |
| User guide | Shared UI and user workflow | Existing guide linked |
| Architecture / accounting | Shared components, common logic, data and lifecycle | Existing references linked; decomposition pending |
| Troubleshooting | Canonical error IDs and diagnostic scope | Existing catalog linked |
| QA & validation | Canonical test status and approved decision records | Existing registers linked |
| Reference library | Preserved analysis, source provenance and audit | Existing files retained |

## Operation-page contract

Each operation page starts with purpose, configuration availability, important effects and approval status. The six tabs are Business logic, User guide, Accounting, Payment plan, Technical, and Errors & QA. A section may explicitly say not applicable or not established; do not manufacture a workflow. Link exact shared methods, existing error IDs and test IDs. Keep detailed source references at the bottom.

The pilot uses standard MkDocs Material cards, admonitions and content tabs rather than custom scripts. The design is meant to work with search and narrow screens; actual browser usability still requires review.

## Single source of truth

During the pilot, the original operation profile and source registers remain authoritative. The new page is a migrated review view. After approval and complete migration, operation-specific facts should live in the operation page, shared mechanisms in shared references, QA status only in the QA register, and historical evidence in the appendix. A brief linked summary is permitted; do not maintain competing detailed copies. Preserve stable identifiers and redirect or retain old anchors when changing paths.

## Migration and acceptance

1. Review the portal, all-operation catalog and PAYMENT layout.
2. Obtain user feedback on navigation, density, tab labels and technical depth.
3. Only after approval migrate the remaining 26 profiles and decompose large shared references.
4. Reconcile all source facts, operation coverage, links, QA IDs and approval status; strict build and browser checks before handoff.

The original static review branch and main branch remain unchanged. The new layout does not imply operational or accounting certification.
