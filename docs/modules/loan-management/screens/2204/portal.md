# 2204 — Loan Operations

Kredit Üzrə Əməliyyatlar

[← Loan Management screen catalog](../README.md)

Manage configured loan operations: disbursement, repayment, loan term changes, limits, write-off and legal debt.

!!! info "Documentation experience pilot"
    The original static review is preserved. PAYMENT is the first operation in the new layout. No new banking runtime tests or approvals have been recorded.

## What do you need to do?

<div class="grid cards" markdown>

- **Perform an operation**

    Find the appropriate operation, understand the fields and review steps before submission.

    [User guide](user-guide.md) · [Operation catalog](operations/README.md)

- **Understand business rules**

    Review eligibility, allocation, accounting effects and repayment-plan changes by operation.

    [PAYMENT pilot](operations/payment.md) · [All operation profiles](operations/README.md)

- **Investigate implementation**

    Locate APEX page behavior, controller routines, collection persistence and shared API contracts.

    [Technical reference](technical-reference.md) · [Transaction lifecycle](technical-reference.md#stage-45-transaction-lifecycle)

- **Investigate an error**

    Find validation, UI, concurrency, accounting and transaction error paths.

    [Error catalog](error-handling.md#stage-54-error-handling-catalog)

- **Review accounting**

    Understand voucher preparation, posting, account roles and reversal boundaries.

    [Accounting architecture](technical-reference.md#stage-51-accounting-and-voucher-architecture) · [Reversal](technical-reference.md#stage-53-reversal-and-transaction-recovery)

- **Test or approve documentation**

    Find expected results, open decisions and verification status.

    [QA matrix](qa-matrix.md) · [Business validation](business-validation.md)

</div>

## Explore operations

| Business area | Examples |
|---|---|
| [Disbursement & accounts](operations/README.md#disbursement-accounts) | TRANCHE, CREATE_ACCOUNT |
| [Payment & closure](operations/README.md#payment-closure) | PAYMENT, WOFF_PAYMENT, LP_PAYMENT, CLOSE |
| [Limit management](operations/README.md#limit-management) | INCREASE_LIMIT, DECREASE_LIMIT |
| [Schedule & restructuring](operations/README.md#schedule-restructuring) | UPD_SCHEDULE, CHANGE_END_DATE, REST |
| [Interest & penalty](operations/README.md#interest-penalty) | STOP_INT, CHANGE_INT |
| [Write-off & legal](operations/README.md#write-off-legal) | WOFF, UN_WOFF, LEGAL_PROC |

[Browse all 27 operations](operations/README.md) · [Open PAYMENT pilot](operations/payment.md)

## About the screen

| Item | Description |
|---|---|
| Application | 2204 — Loan Operations |
| Main pages | 2: operation report; 3: operation form; 4: manual allocation |
| Source snapshot | 11 December 2026 |
| Operation coverage | 27 source profiles; 19 valid list candidates, 2 invalid, 6 absent in A28 |
| Acceptance | 90 proposed tests NOT RUN; 14 business review areas pending |

The approval and posting paths require authorized runtime evidence. See [source register and final audit](README.md#stage-6-final-documentation-audit-and-handoff) for the preserved review baseline.

[Experience design and migration standard](experience-standard.md)
