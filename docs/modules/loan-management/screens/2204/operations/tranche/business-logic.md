# TRANCHE — Business Logic

[← TRANCHE](README.md) · [2204](../../portal.md)

**Business Logic** · [Operation Guide](user-guide.md) · [Accounting Rules](accounting.md) · [Payment Plan Effects](payment-plan.md) · [Technical Implementation](technical.md) · [Operation Errors](errors-qa.md)

## Eligibility

Select an open contract satisfying configured loan status, disbursement status and loan-type predicates. The amount must be positive; portfolio context must exist. The lookup is not a general list of every loan, and authorization and effective limit eligibility must be established separately.

## Business rules

| Control | Behavior |
|---|---|
| Amount | Requested principal; may default to the offered amount for applicable loan types |
| Payment account | Facility coordinates populate the form; currency compatibility applies |
| Allocation | NOT_ALLOCATED_TRN_AMOUNT is enabled: the ordinary account-detail helper receives zero, without making the header disbursement amount zero |
| Commission | Range-based interest commission may be calculated; commission schedule is conditional |
| Ordinary loan | KRD2204_1 plan feature applies for loans without tranche information |
| Tranche-enabled loan | TRANCHE feature enables the separate creation path |
| Plan control / deletion control | Y / Y in A15; neither flag grants authorization |

## Expected effects

Disbursement status B, accumulated facility tranche principal and commission metadata, and applicable ordinary plan or tranche creation. Positive commission on initial disbursement with HAS_COM_SCHEDULE=Y can generate a commission plan. Actual balances and accounting require reconciliation.

[Source profile](../../business-workflows.md#tranche)
