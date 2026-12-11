# PAYMENT — Loan repayment

Kredit üzrə ödəniş

[← Operation catalog](README.md) · [2204 overview](../portal.md)

Repay outstanding obligations of an eligible open loan. Allocation, ordinary repayment-plan changes and tranche processing are separate, configuration-dependent effects.

| Quick facts | Source-observed scope |
|---|---|
| Operation list | Valid candidate in A28; actual eligibility and permission unverified |
| Loan types | Ordinary and tranche-enabled routes |
| Accounting | 15 voucher templates / 15 groups |
| Ordinary plan | Conditional on no tranche information |
| Test | OP-04 — P0, NOT RUN |

!!! warning "Review candidate"
    These are source-derived rules and review steps, not a confirmed production workflow. Actual approval, posting, balances and recovery must be verified by authorized owners.

## Operation details

Choose the tab that matches your task.

=== "Business logic"

    ### Purpose and eligibility

    - Select an eligible open contract with the applicable disbursement status, outside write-off status (A15 367–445).
    - The selected document drives configured account, amount, allocation and schedule controls.
    - Written-off and legal-process debt have distinct operation profiles: [WOFF_PAYMENT](../business-workflows.md#woff-payment) and [LP_PAYMENT](../business-workflows.md#lp-payment).

    ### Outcome

    Applicable loan-account movements, payment allocation and plan updates are expected; their actual amounts, approved allocation priorities and posting outcome require validation.

    **Ordinary versus tranche-enabled:** ordinary loans use the shared allocation service and gated plan preparation. Tranche-enabled loans use a separate tranche allocation/application contract.

    | Business control | Source-derived behavior |
    |---|---|
    | Account selection | Payment account required under applicable feature |
    | Allocation | Standard/manual allocation available subject to field conditions |
    | Schedule update | Update type and plan applicability are conditional |
    | Plan control | Y in A15, for applicable APEX/SS execution path |
    | Delete control | Y in A15; later-operation sequence check is separate from deletion authorization |

    [Original business profile](../business-workflows.md#payment) · [Business validation](../business-validation.md)

=== "User guide"

    ### Before starting

    Confirm the approved operation, loan eligibility, payment account, amount and permitted workflow. The configuration snapshot does not establish actual user authorization.

    ### Review and submit

    1. On page 2, open the authorized new operation form.
    2. Select PAYMENT and an eligible loan document.
    3. Review the selected payment account, amount and applicable balances.
    4. Review standard allocation or the applicable manual allocation details.
    5. Review the configured schedule-update choice and staged preview if available; for tranche-enabled loans review the relevant tranche details instead.
    6. Use the permitted Create or Apply control and review the confirmation.
    7. Confirm actual workflow and accounting outcome through the approved process after submission.

    | UI label | What to review |
    |---|---|
    | Əməliyyat Növü | PAYMENT |
    | Sənəd № | Eligible loan |
    | Əməliyyat Məbləği | Approved repayment amount |
    | Cari hesab | Funding account |
    | Bölgülənmə Növü | Applicable allocation |
    | Cədvəl Yenilənməsi | Approved schedule-update option |
    | Kredit cədvəli | Staged repayment-plan preview |

    These labels were recorded from the original general screen observations; no PAYMENT-specific runtime screenshot has been supplied. A confirmation or return to the report is not financial approval.

    [Full user guide](../user-guide.md#initial-navigation) · [Save and approval](../user-guide.md#save-and-approval)

=== "Accounting"

    ### Configured voucher summary

    | Attribute | PAYMENT |
    |---|---|
    | Query result | MULTI_ROW |
    | Voucher templates | 15 |
    | Groups | 15 |
    | Explicit local amount mappings | None in supplied extract |

    | Movement | Debit role | Credit role |
    |---|---|---|
    | Ordinary repayment | Funding account | Applicable loan account |
    | Conditional limit restoration | Configured counter-account direction | Configured limit-related role |

    The second branch is distinct from ordinary customer funding and applies to eligible revolving-loan context. Exact account coordinates, monetary amounts and applicable conditions require accounting-owner review.

    Journal preparation (CREATE) and posting (POST) are separate shared-service actions. Do not infer actual posted lines from template count. Verify currency conversion, rounding and ledger balances against approved expectations.

    [Voucher engine and journal lifecycle](../technical-reference.md#stage-51-accounting-and-voucher-architecture) · [Accounting business review](../business-workflows.md#stage-51-accounting-business-review)

=== "Payment plan"

    ### Ordinary loan

    The controller can copy and align existing rows, generate a schedule or recalculate interest depending on the enabled feature, allocated principal and update type.

    | Update type | Source-derived branch |
    |---|---|
    | 0 | Applicable copy/alignment; no dedicated regeneration or interest-recalculation branch |
    | 1 / 2 | Schedule generation, subject to compatibility checks |
    | 3 / 4 | Interest recalculation, subject to applicable allocation and calculation conditions |

    Exact business labels and allowed choices have not been verified. The displayed plan is staged information; normal application uses persisted plan detail when the ordinary-plan feature is active.

    ### Tranche-enabled loan

    Allocation delegates the tranche service in ALLOCATE mode, while application uses PAYMENT mode. Do not use ordinary-plan calculations as an unconditional description of this route.

    [Full plan mechanism](../technical-reference.md#stage-52-payment-plan-changes) · [Plan review guidance](../user-guide.md#schedule-preview)

=== "Technical"

    ### Main execution boundaries

    ```mermaid
    flowchart TD
      A["Page 3: amount / allocation event"] --> B{"Applicable loan path"}
      B -->|Ordinary| C["Shared allocation"]
      B -->|Tranche| D["Tranche ALLOCATE"]
      C --> E["Staged detail / applicable preview"]
      D --> E
      E --> F["Save and broker handoff"]
      F -.-> G["Approval / dispatch not verified"]
      G -.-> H["Controller application"]
      H --> I["Applicable posting and history"]
    ```

    Solid edges represent source-observed responsibilities, not a verified complete runtime sequence. Dotted edges mark the unverified workflow boundary.

    | Routine / evidence | Responsibility |
    |---|---|
    | A02 642–726 | VALIDATE_ROW: eligibility, portfolio and schedule-type checks |
    | A02 2731–2923 | SET_MULTI_ITEM: allocation events and staged details |
    | A02 1459–2274 | UPDATE_PAYMENT_PLAN: conditional ordinary-plan processing |
    | A02 925–965, 1141–1195 | DO_NEW: applicable ordinary or tranche application |
    | [LOAN_API allocation](../../../loan-api/api-reference.md#generate-allocated-payment-list) | Shared ordinary allocation |
    | [LOAN_TRANCHE_API operation](../../../loan-tranche-api/api-reference.md#do-tranche-operation) | Shared tranche allocation/application |

    The shared API references are inherited documentation, not newly audited package bodies.

    [Dynamic fields](../technical-reference.md#stage-2-dynamic-field-configuration) · [Transaction lifecycle](../technical-reference.md#stage-45-transaction-lifecycle) · [Shared integration](../technical-reference.md#stage-46-shared-api-integration)

=== "Errors & QA"

    ### Common review targets

    | Catalog ID | Symptom / review target |
    |---|---|
    | E03 / E04 | Loan eligibility / lookup cardinality |
    | E07 | Unsupported schedule-update type |
    | E22 | Payment-account currency mismatch |
    | E25 | Ordinary allocation failure |
    | E27 | Concurrent header change |
    | E36 | Transaction controller failure |

    Actual user-facing messages and rollback behavior are not verified. If a financial outcome is uncertain, reconcile it through the approved internal process before retrying.

    ### Acceptance cases

    | Test | Scope | Status |
    |---|---|---|
    | OP-04 | Partial, full, excess and manual repayment; ordinary/tranche variants | NOT RUN |
    | SYS-13 | Schedule update types and payment amounts | NOT RUN |
    | SYS-18 / SYS-20 | Voucher/ledger reconciliation and preparation/posting | NOT RUN |
    | ERR-07 / ERR-22 | Schedule validation and account currency | NOT RUN |

    [Error catalog](../error-handling.md#stage-54-error-handling-catalog) · [Canonical QA matrix](../qa-matrix.md) · [Reversal review](../technical-reference.md#stage-53-reversal-and-transaction-recovery)

## Sources and review status

A02 controller, A14 fields, A15 operation definition, A23 voucher extract, A28 reported operation list; [source register](../README.md#evidence-register). All content is migrated from the original static review; no new source audit, financial execution or approval was performed. The [original PAYMENT profile](../business-workflows.md#payment) remains preserved as the migration baseline.
