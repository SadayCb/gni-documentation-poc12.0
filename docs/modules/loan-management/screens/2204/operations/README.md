# Operation catalog

[← 2204 overview](../portal.md)

Find an operation by its code or business purpose. Availability depends on application configuration, loan eligibility and user authorization.

[Common User Guide](../user-guide.md) · [Operation-specific guidance](operation-guidance.md)

## Disbursement & accounts

| Operation | Description | Availability in supplied configuration |
|---|---|---|
| [TRANCHE](../business-workflows.md#tranche) | Loan or tranche disbursement | Configured |
| [DISBURSE_LOAN](../business-workflows.md#disburse-loan) | Initial disbursement — external entry unverified | Not listed |
| [CREATE_ACCOUNT](../business-workflows.md#create-account) | Loan account creation — external entry unverified | Not listed |

## Payment & closure

| Operation | Description | Availability in supplied configuration |
|---|---|---|
| [PAYMENT](payment/README.md) | Ordinary loan repayment | Configured |
| [WOFF_PAYMENT](../business-workflows.md#woff-payment) | Written-off debt repayment | Configured |
| [LP_PAYMENT](../business-workflows.md#lp-payment) | Legal-process debt repayment | Configured |
| [CLOSE](../business-workflows.md#close) | Loan closure | Configured |
| [AUTO_PAYMENT](../business-workflows.md#auto-payment) | Automatic repayment — external entry | Not listed |

## Limit management

| Operation | Description | Availability in supplied configuration |
|---|---|---|
| [INCREASE_LIMIT](../business-workflows.md#increase-limit) | Increase recorded limit | Configured |
| [DECREASE_LIMIT](../business-workflows.md#decrease-limit) | Decrease recorded limit | Configured |
| [CLOSE_LIMIT](../business-workflows.md#close-limit) | Limit closure — configuration-only | Not listed |

## Schedule & restructuring

| Operation | Description | Availability in supplied configuration |
|---|---|---|
| [UPD_SCHEDULE](../business-workflows.md#upd-schedule) | Change repayment schedule | Configured |
| [CHANGE_END_DATE](../business-workflows.md#change-end-date) | Change maturity | Configured |
| [REST](../business-workflows.md#rest) | Restructure loan terms | Configured |
| [PROLONGATION](../business-workflows.md#prolongation) | Partial profile | Configured |
| [CAPITALIZATION](../business-workflows.md#capitalization) | Partial profile | Configured |
| [REST_WITH_FROZEN](../business-workflows.md#rest-with-frozen) | Configuration-only profile | Not listed |

## Interest & penalty

| Operation | Description | Availability in supplied configuration |
|---|---|---|
| [STOP_INT](../business-workflows.md#stop-int) | Interest stop | Configured |
| [STOP_PEN_INT](../business-workflows.md#stop-pen-int) | Penalty stop | Configured |
| [CHANGE_INT](../business-workflows.md#change-int) | Interest rate change | Configured |
| [CHANGE_PEN_INT](../business-workflows.md#change-pen-int) | Penalty rate change | Configured |
| [INT_REDEMP](../business-workflows.md#int-redemp) | Interest forgiveness — partial profile | Disabled |
| [PEN_REDEMP](../business-workflows.md#pen-redemp) | Penalty forgiveness — partial profile | Disabled |

## Write-off & legal

| Operation | Description | Availability in supplied configuration |
|---|---|---|
| [WOFF](../business-workflows.md#woff) | Write-off | Configured |
| [UN_WOFF](../business-workflows.md#un-woff) | Restore normal status | Configured |
| [LEGAL_PROC](../business-workflows.md#legal-proc) | Recognize legal debt | Configured |
| [DEL_FROM_NPL](../business-workflows.md#del-from-npl) | Closure-related external entry | Not listed |

Configured means the operation is a candidate in the supplied application list, not confirmation of authorization. Disabled and not-listed operations are retained for reference; do not assume a manual execution path.
