# Operation-specific guidance

[← Operations](README.md) · [2204 User Guide](../user-guide.md)

Review the applicable operation below. Use the common guide for navigation and submission. Availability depends on configuration, eligibility and authorization; do not use an unestablished external path as a manual operation.

[PAYMENT — Operation Guide](payment/user-guide.md)

## Disbursement and account creation

| Operation | Purpose | What to review / limitation |
|---|---|---|
| [TRANCHE](../business-workflows.md#tranche) | Disburse additional principal or create a tranche, as applicable. | Review eligible document, requested amount, applicable tranche/commission fields and plan/account preview. |
| [DISBURSE_LOAN](../business-workflows.md#disburse-loan) | Initial disbursement; upstream entry unverified. | Do not use this as a manual action from the supplied list. |
| [CREATE_ACCOUNT](../business-workflows.md#create-account) | Configured loan account creation; external entry unverified. | Confirm the approved upstream process. |

## Repayment and closure

| Operation | Purpose | What to review / limitation |
|---|---|---|
| [WOFF_PAYMENT](../business-workflows.md#woff-payment) | Repay written-off debt. | Review written-off account balances, applicable allocation and accounting outcome. |
| [LP_PAYMENT](../business-workflows.md#lp-payment) | Repay legal-process debt. | Review legal balance, funding account and amount; currency handling requires confirmation. |
| [CLOSE](../business-workflows.md#close) | Settle and close eligible loan. | Review calculated settlement amount, balances, applicable commission and closure requirements. |
| [AUTO_PAYMENT](../business-workflows.md#auto-payment) | Automated repayment orchestration. | Not a verified manual operation; confirm background service with the owner. |

## Limit management

| Operation | Purpose | What to review / limitation |
|---|---|---|
| [INCREASE_LIMIT](../business-workflows.md#increase-limit) | Increase recorded limit. | Review eligible loan with active limit and requested increase. |
| [DECREASE_LIMIT](../business-workflows.md#decrease-limit) | Decrease recorded limit. | Review requested decrease and applicable limit evaluation. |
| [CLOSE_LIMIT](../business-workflows.md#close-limit) | Reset limit; configuration-only profile. | No verified manual workflow. |

## Schedule and restructuring

| Operation | Purpose | What to review / limitation |
|---|---|---|
| [UPD_SCHEDULE](../business-workflows.md#upd-schedule) | Change ordinary repayment schedule. | Review proposed dates, periods and grace settings; compare generated plan with current plan. |
| [CHANGE_END_DATE](../business-workflows.md#change-end-date) | Change ordinary loan maturity. | Review proposed maturity and resulting plan-end date. |
| [REST](../business-workflows.md#rest) | Restructure ordinary loan terms. | Review applicable schedule, maturity, rates, stops and plan. |
| [PROLONGATION](../business-workflows.md#prolongation) | Partial profile; maturity-extension execution not established. | Confirm approved process before use; do not substitute CHANGE_END_DATE automatically. |
| [CAPITALIZATION](../business-workflows.md#capitalization) | Partial profile; financial and plan effects not established. | Confirm approved accounting and plan contract before use. |
| [REST_WITH_FROZEN](../business-workflows.md#rest-with-frozen) | Configuration-only profile. | No verified manual workflow. |

## Interest and penalty

| Operation | Purpose | What to review / limitation |
|---|---|---|
| [STOP_INT](../business-workflows.md#stop-int) | Change interest-stop information. | Review proposed stop dates, scope and resulting ordinary plan. |
| [STOP_PEN_INT](../business-workflows.md#stop-pen-int) | Change penalty-only stop information. | Review penalty interval and preserve unrelated stop groups. |
| [CHANGE_INT](../business-workflows.md#change-int) | Change interest rate information. | Review applicable rate/interval information and ordinary or tranche result. |
| [CHANGE_PEN_INT](../business-workflows.md#change-pen-int) | Change penalty rate information. | Review proposed penalty rate and confirm unrelated terms are preserved. |
| [INT_REDEMP](../business-workflows.md#int-redemp) | Partial interest-waiver profile; disabled in supplied list. | No standard manual action in the supplied configuration. |
| [PEN_REDEMP](../business-workflows.md#pen-redemp) | Partial penalty-waiver profile; disabled in supplied list. | No standard manual action in the supplied configuration. |

## Write-off and legal

| Operation | Purpose | What to review / limitation |
|---|---|---|
| [WOFF](../business-workflows.md#woff) | Move eligible credit into written-off status. | Review risk eligibility, account/plan changes, stop information and accounting requirements. |
| [UN_WOFF](../business-workflows.md#un-woff) | Restore normal loan status. | Review account/plan status mapping; do not assume all stop/category/reserve effects are undone. |
| [LEGAL_PROC](../business-workflows.md#legal-proc) | Recognize legal-principal debt. | Review eligible document, legal amount and approved accounting treatment. |
| [DEL_FROM_NPL](../business-workflows.md#del-from-npl) | Closure-related profile; external entry unverified. | Not a verified manual action or equivalent to UN_WOFF. |

