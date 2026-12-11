# LP_PAYMENT — Legal-process debt repayment

[← 2204 — Operations](../README.md#operations)

## Description

Məhkəmə borcu üzrə ödəniş

Repay eligible legal-process debt through the applicable ordinary or written-off legal-account route.

**On this page:** [Business Rules](#business-rules) · [Operation Fields and Process](#operation-fields-and-process) · [Payment Plan](#payment-plan) · [Accounting](#accounting) · [Dependencies](#dependencies) · [Error Handling](#error-handling)

---

## Business Rules

### Eligibility

Select an eligible open loan with nonzero outstanding legal-process account balance of a configured type. LP_MAIN and NPL_LP_MAIN are identified as local-currency accounts in the supplied account register.

### Business rules

| Control | Behavior |
|---|---|
| Payment account and amount | Explicitly enabled |
| Account details | Account, payment and counter features enabled |
| Manual allocation / ordinary plan | OPEN_ALLOCATE and KRD2204_1 not explicitly enabled |
| Tranche selector | Not explicitly enabled; applicable shared application path exists |
| Plan control / deletion control | N / N in operation configuration |

### Expected effects

Settlement of eligible legal debt through ordinary or NPL legal voucher groups. The NPL route has separate reserve and counter-account effects. Deletion-control N is not proof of permission or prohibition; the shared history-sequence check is distinct from authorization.

## Operation Fields and Process

Use the [2204 User Guide](../user-guide.md#initial-navigation) for common screen actions.

### Legal debt repayment checks

| Input / detail | What to review |
|---|---|
| Loan document | Eligible open contract with nonzero legal debt |
| Payment account | Approved funding account and relevant currency |
| Amount | Approved legal debt repayment amount |
| Account detail | Ordinary legal or written-off legal balance and applicable counterpart |

Review the applicable legal-account amounts and funding account. Do not assume ordinary manual-allocation or plan-preview controls are available: the corresponding features are absent in the supplied row. Confirm actual currency treatment and settlement with the accounting owner.

Use the common [save and approval process](../user-guide.md#save-and-approval). The instructions are subject to role permissions and actual screen configuration.

## Payment Plan

### Ordinary loan

The ordinary plan feature is absent in the supplied LP_PAYMENT row. Although repayment-family copy/alignment and update-type branches include LP_PAYMENT in code, the supplied feature does not activate them. Do not infer a normal repayment-plan rewrite from these latent branches.

### Tranche-enabled loan

Applicable tranche PAYMENT service calls exist in the controller; the configuration does not explicitly enable a tranche selector. Verify the actual shared-service path before claiming tranche plan effects.

PLAN_CONTROL=N in operation configuration. The absence of this control flag is not evidence that legal balance reconciliation is unnecessary.

See [Payment Plan Architecture](../technical-reference.md#payment-plan) for common calculation and persistence.

## Accounting

### Configured voucher rules

| Attribute | Value |
|---|---|
| Query result | MULTI_ROW |
| Templates / groups | 4 / 2 |
| Both-side explicit local amount mappings | None |

| Group | Configured movement |
|---|---|
| Ordinary legal (1 template) | Funding debit / legal loan account credit |
| Written-off legal (3 templates) | Funding settlement, reserve movement and counter-account/write-off movement |

The query derives a currency-adjusted payment-side value. P_PYMT_AMOUNT_LC is context-dependent and cannot be assumed to be a uniformly local amount in every currency combination. Reconcile the nominal and local amounts, matrix/account roles and actual currency treatment before approving posting.

See [Accounting Architecture](../technical-reference.md#accounting) for shared preparation/posting and conversion mechanisms.

## Dependencies

### Controller procedures

Package: `GAIA.KRD2204_0_API`

| Procedure | Purpose |
|---|---|
| `VALIDATE_ROW` | Checks eligibility, portfolio and update-type range. |
| `SET_MULTI_ITEM` | Prepares applicable repayment allocation. |
| `DO_NEW` | Delegates applicable tranche PAYMENT route. |

The ordinary plan code has latent LP_PAYMENT branches, but the supplied row lacks KRD2204_1. See [ordinary allocation](../../../loan-api/api-reference.md#generate-allocated-payment-list) and [tranche operation](../../../loan-tranche-api/api-reference.md#do-tranche-operation). Actual eligibility, account visibility and currency handling require approved fixtures.

[Dynamic fields](../technical-reference.md#field-configuration) · [Transaction lifecycle](../technical-reference.md#transaction-lifecycle) · [Shared integration](../technical-reference.md#shared-services)

## Error Handling

### Relevant error paths

| Condition | What to review |
|---|---|
| Legal-loan eligibility lookup returns no result | Loan status, eligibility and applicable account data. |
| Invalid or null PAYMENT/LP_PAYMENT update type | Approved schedule update option. |
| Payment account currency mismatch (where check applies) | Funding-account and loan currencies. |
| Applicable ordinary allocation helper failure | Applicable inputs and authorized support diagnostics. |

Refer to [2204 Troubleshooting](../error-handling.md) for shared error handling. Actual messages and rollback behavior require verification; reconcile uncertain financial outcomes before retrying.



[← 2204 — Operations](../README.md#operations)
