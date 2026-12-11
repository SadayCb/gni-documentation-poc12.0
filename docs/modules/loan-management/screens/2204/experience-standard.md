# 2204 — Documentation standard

Internal maintainer reference.

## Structure

- One operation, one Markdown document in operations/.
- Each document begins with a plain-language description, then business rules, fields and process, payment-plan effects (where applicable), accounting, dependencies, errors and source references.
- Common screen navigation, fields, framework, accounting and plan mechanisms remain in the shared 2204 references. Link to them instead of repeating their full implementation.
- Keep configuration and runtime uncertainty where it affects the user; maintain test execution and review records separately.
- Use portable Markdown and stable heading links. Do not create separate topic pages for a single operation.
- Superseded layouts remain in Git history, not in the active documentation tree.

## Migration

PAYMENT, TRANCHE, CLOSE, WOFF_PAYMENT and LP_PAYMENT have single-page references. Remaining operation profiles and guidance stay in the existing source-based business reference until migrated. Preserve their source facts and limitations.

Before updating the branch, verify links, navigation, evidence references and the strict build. Do not equate a documentation build with business approval or runtime testing.
