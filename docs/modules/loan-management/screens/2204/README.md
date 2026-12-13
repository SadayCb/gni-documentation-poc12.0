# 2204 — Loan Operations

[← Loan Management](../../README.md)

*Kredit üzrə əməliyyatlar*

Screen 2204 manages operations on existing loan contracts: disbursement, repayment, closure, limit maintenance, schedule and rate changes, restructuring, write-off and legal debt. It stages the applicable operation and delegates execution to loan services and the transaction framework.

## Screen identity and scope

| Component | Reference |
|---|---|
| APEX application | 2204 (default application ID in the reviewed export) |
| Main working pages | 2 — operation report; 3 — operation form; 4 — manual allocation |
| Main controller | `KRD2204_0_API` |
| Shared services | [LOAN_API](../../loan-api/README.md), [LOAN_TRANCHE_API](../../loan-tranche-api/README.md) |
| Documentation coverage | 27 individual operation references; four screen-level documents including this overview |

The scope is the verified 2204 operation workflow and its relevant integrations, not a catalog of every page in the application export. Other screens and external execution routes are covered only where the individual operation establishes a relationship.

## Operations

Select an operation to open its documentation.

| Operation | Description |
|---|---|
| [AUTO_PAYMENT](operations/auto-payment.md) | Automatic loan repayment during EOD processing |
| [CAPITALIZATION](operations/capitalization.md) | Interest capitalization — workflow not established |
| [CHANGE_END_DATE](operations/change-end-date.md) | Change maturity |
| [CHANGE_INT](operations/change-int.md) | Interest rate change |
| [CHANGE_PEN_INT](operations/change-pen-int.md) | Penalty rate change |
| [CLOSE](operations/close.md) | Loan closure |
| [CLOSE_LIMIT](operations/close-limit.md) | Limit closure — configuration-only (not listed for manual selection) |
| [CREATE_ACCOUNT](operations/create-account.md) | Create permitted loan subaccounts through the OAPI-oriented workflow |
| [DECREASE_LIMIT](operations/decrease-limit.md) | Decrease recorded limit |
| [DEL_FROM_NPL](operations/del-from-npl.md) | Off-balance-sheet debt removal — closure-related controller path; accounting and initiating workflow not established |
| [DISBURSE_LOAN](operations/disburse-loan.md) | Loan disbursement — configured voucher query; initiating workflow and voucher mapping need confirmation |
| [INCREASE_LIMIT](operations/increase-limit.md) | Increase recorded limit |
| [INT_REDEMP](operations/int-redemp.md) | Interest forgiveness — partial profile (disabled) |
| [LEGAL_PROC](operations/legal-proc.md) | Recognize legal debt |
| [LP_PAYMENT](operations/lp-payment.md) | Legal-process debt repayment |
| [PAYMENT](operations/payment.md) | Ordinary loan repayment |
| [PEN_REDEMP](operations/pen-redemp.md) | Penalty forgiveness — partial profile (disabled) |
| [PROLONGATION](operations/prolongation.md) | Loan prolongation — workflow not established |
| [REST](operations/rest.md) | Restructure loan terms |
| [REST_WITH_FROZEN](operations/rest-with-frozen.md) | Restructuring with frozen balances — workflow not established (not listed for manual selection) |
| [STOP_INT](operations/stop-int.md) | Interest stop |
| [STOP_PEN_INT](operations/stop-pen-int.md) | Penalty stop |
| [TRANCHE](operations/tranche.md) | Loan or tranche disbursement |
| [UN_WOFF](operations/un-woff.md) | Restore normal status |
| [UPD_SCHEDULE](operations/upd-schedule.md) | Change repayment schedule |
| [WOFF](operations/woff.md) | Write-off |
| [WOFF_PAYMENT](operations/woff-payment.md) | Written-off debt repayment |

Operation availability depends on product configuration, loan eligibility and authorization. Disabled and not-listed operations are documented for reference; their manual execution is not established. The 27 entries include the automated AUTO_PAYMENT process and partially verified operation profiles; the catalog is not a list of 27 independently executable manual actions.

## Documentation

| Section | Description |
|---|---|
| [User Guide](user-guide.md) | Common screen actions and fields |
| [Technical Reference](technical-reference.md) | Controllers, shared procedures, plan and accounting mechanisms |
| [Troubleshooting](error-handling.md) | Common validation, processing and recovery issues |

## Evidence and review boundary

| Evidence | Coverage |
|---|---|
| APEX application export | Application identity, working pages, controls, requests and page-level processing |
| Controller and related package source | Active operation branches, calculation, plan, accounting, history and reversal boundaries |
| Operation and voucher definitions | Operation eligibility, conditional features, control flags and configured journal roles |
| Shared package documentation | References to the underlying loan and tranche services |
| External operation source | Relevant OAPI preparation and dispatch paths, where established |

The individual operation references identify implementation limitations and distinguish source-observed behavior from inferred business intent. Eight operation profiles retain explicit unresolved implementation questions; the remaining references also retain their applicable runtime and deployment caveats. These documents are statically reviewed, not runtime-certified. A saved operation is not necessarily approved or posted.

The source exports and original package files are not part of this documentation deliverable. Publication of company-specific derived technical material requires the appropriate organizational approval.

