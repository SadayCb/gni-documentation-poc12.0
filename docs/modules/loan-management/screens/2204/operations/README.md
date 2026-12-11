# Operations

[← 2204](../README.md)

Find an operation by its code or business purpose. Availability depends on application configuration, loan eligibility and user authorization.

[User Guide](../user-guide.md)

<a id="category-disbursement"></a>
## Disbursement & accounts

| Operation | Description | Availability |
|---|---|---|
| [TRANCHE](tranche.md) | Loan or tranche disbursement | Configured |
| [DISBURSE_LOAN](disburse-loan.md) | Initial disbursement — external entry unverified | Not listed |
| [CREATE_ACCOUNT](create-account.md) | Loan account creation — external entry unverified | Not listed |

<a id="category-payment"></a>
## Payment & closure

| Operation | Description | Availability |
|---|---|---|
| [PAYMENT](payment.md) | Ordinary loan repayment | Configured |
| [WOFF_PAYMENT](woff-payment.md) | Written-off debt repayment | Configured |
| [LP_PAYMENT](lp-payment.md) | Legal-process debt repayment | Configured |
| [CLOSE](close.md) | Loan closure | Configured |
| [AUTO_PAYMENT](auto-payment.md) | Automatic repayment — external entry | Not listed |

<a id="category-limit"></a>
## Limit management

| Operation | Description | Availability |
|---|---|---|
| [INCREASE_LIMIT](increase-limit.md) | Increase recorded limit | Configured |
| [DECREASE_LIMIT](decrease-limit.md) | Decrease recorded limit | Configured |
| [CLOSE_LIMIT](close-limit.md) | Limit closure — configuration-only | Not listed |

<a id="category-schedule"></a>
## Schedule & restructuring

| Operation | Description | Availability |
|---|---|---|
| [UPD_SCHEDULE](upd-schedule.md) | Change repayment schedule | Configured |
| [CHANGE_END_DATE](change-end-date.md) | Change maturity | Configured |
| [REST](rest.md) | Restructure loan terms | Configured |
| [PROLONGATION](prolongation.md) | Workflow not established | Configured |
| [CAPITALIZATION](capitalization.md) | Workflow not established | Configured |
| [REST_WITH_FROZEN](rest-with-frozen.md) | Workflow not established | Not listed |

<a id="category-interest"></a>
## Interest & penalty

| Operation | Description | Availability |
|---|---|---|
| [STOP_INT](stop-int.md) | Interest stop | Configured |
| [STOP_PEN_INT](stop-pen-int.md) | Penalty stop | Configured |
| [CHANGE_INT](change-int.md) | Interest rate change | Configured |
| [CHANGE_PEN_INT](change-pen-int.md) | Penalty rate change | Configured |
| [INT_REDEMP](int-redemp.md) | Interest forgiveness — partial profile | Disabled |
| [PEN_REDEMP](pen-redemp.md) | Penalty forgiveness — partial profile | Disabled |

<a id="category-write-off"></a>
## Write-off & legal

| Operation | Description | Availability |
|---|---|---|
| [WOFF](woff.md) | Write-off | Configured |
| [UN_WOFF](un-woff.md) | Restore normal status | Configured |
| [LEGAL_PROC](legal-proc.md) | Recognize legal debt | Configured |
| [DEL_FROM_NPL](del-from-npl.md) | Closure-related external entry | Not listed |

Configured operations are candidates in the operation list, subject to product rules and authorization. Disabled and not-listed codes are documented for reference only; their manual execution is not established.
