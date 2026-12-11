# Operation catalog

[← 2204 overview](../portal.md)

Find the operation by code or by business purpose. This catalog covers all 27 source profiles. Only PAYMENT has been migrated to the new operation-page layout; all other links open the original, preserved profiles.

| List status (A28) | Count | Meaning |
|---|---:|---|
| Valid | 19 | Configured candidates, not proof of authorization or runtime availability |
| Invalid | 2 | Not a standard list candidate in the supplied configuration |
| Absent | 6 | Not listed in the supplied configuration; external use may exist |

## Disbursement & accounts

| Operation | Purpose / scope | List status | QA case |
|---|---|---|---|
| [TRANCHE](../business-workflows.md#tranche) | Loan or tranche disbursement | Valid | OP-02 |
| [DISBURSE_LOAN](../business-workflows.md#disburse-loan) | Initial disbursement — external entry unverified | Absent | OP-01 |
| [CREATE_ACCOUNT](../business-workflows.md#create-account) | Loan account creation — external entry unverified | Absent | OP-03 |

## Payment & closure

| Operation | Purpose / scope | List status | QA case |
|---|---|---|---|
| [PAYMENT](payment.md) | Ordinary loan repayment | Valid | OP-04 |
| [WOFF_PAYMENT](../business-workflows.md#woff-payment) | Written-off debt repayment | Valid | OP-06 |
| [LP_PAYMENT](../business-workflows.md#lp-payment) | Legal-process debt repayment | Valid | OP-07 |
| [CLOSE](../business-workflows.md#close) | Loan closure | Valid | OP-08 |
| [AUTO_PAYMENT](../business-workflows.md#auto-payment) | Automatic repayment — external entry | Absent | OP-05 |

## Limit management

| Operation | Purpose / scope | List status | QA case |
|---|---|---|---|
| [INCREASE_LIMIT](../business-workflows.md#increase-limit) | Increase recorded limit | Valid | OP-09 |
| [DECREASE_LIMIT](../business-workflows.md#decrease-limit) | Decrease recorded limit | Valid | OP-10 |
| [CLOSE_LIMIT](../business-workflows.md#close-limit) | Limit closure — configuration-only | Absent | OP-11 |

## Schedule & restructuring

| Operation | Purpose / scope | List status | QA case |
|---|---|---|---|
| [UPD_SCHEDULE](../business-workflows.md#upd-schedule) | Change repayment schedule | Valid | OP-12 |
| [CHANGE_END_DATE](../business-workflows.md#change-end-date) | Change maturity | Valid | OP-13 |
| [REST](../business-workflows.md#rest) | Restructure loan terms | Valid | OP-14 |
| [PROLONGATION](../business-workflows.md#prolongation) | Partial profile | Valid | OP-15 |
| [CAPITALIZATION](../business-workflows.md#capitalization) | Partial profile | Valid | OP-16 |
| [REST_WITH_FROZEN](../business-workflows.md#rest-with-frozen) | Configuration-only profile | Absent | OP-17 |

## Interest & penalty

| Operation | Purpose / scope | List status | QA case |
|---|---|---|---|
| [STOP_INT](../business-workflows.md#stop-int) | Interest stop | Valid | OP-18 |
| [STOP_PEN_INT](../business-workflows.md#stop-pen-int) | Penalty stop | Valid | OP-19 |
| [CHANGE_INT](../business-workflows.md#change-int) | Interest rate change | Valid | OP-20 |
| [CHANGE_PEN_INT](../business-workflows.md#change-pen-int) | Penalty rate change | Valid | OP-21 |
| [INT_REDEMP](../business-workflows.md#int-redemp) | Interest forgiveness — partial profile | Invalid | OP-22 |
| [PEN_REDEMP](../business-workflows.md#pen-redemp) | Penalty forgiveness — partial profile | Invalid | OP-23 |

## Write-off & legal

| Operation | Purpose / scope | List status | QA case |
|---|---|---|---|
| [WOFF](../business-workflows.md#woff) | Write-off | Valid | OP-24 |
| [UN_WOFF](../business-workflows.md#un-woff) | Restore normal status | Valid | OP-25 |
| [LEGAL_PROC](../business-workflows.md#legal-proc) | Recognize legal debt | Valid | OP-27 |
| [DEL_FROM_NPL](../business-workflows.md#del-from-npl) | Closure-related external entry | Absent | OP-26 |

!!! note "Migration boundary"
    The original profiles remain the baseline until each new page is reviewed and reconciled. The A28 availability snapshot is not a live authorization check. [Review scope and source register](../README.md) · [QA matrix](../qa-matrix.md).
