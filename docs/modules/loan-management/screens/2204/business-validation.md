# Screen 2204 — Business validation register

[← Screen overview](README.md) · [User guide](user-guide.md) · [QA and acceptance matrix](qa-matrix.md)

**Status: Proposed internal review agenda — 14 decision areas, all pending.**

This register is a review aid for the team lead, business analysts, accounting owner and QA. It consolidates previous source-derived observations and does not certify deployed behavior. The proposed role labels are not assignments or approvals. No internal account coordinates, raw configuration, personal data, diagnostic payloads or production screenshots are included.

## Review baseline

| Item | Source-derived coverage | Approval status |
|---|---|---|
| Operation profiles | 27/27 (including partial and configuration-only) | Pending |
| Application operation list | 19 valid / 2 invalid / 6 absent catalog codes (A28) | Pending |
| Voucher architecture | 129 templates / 73 operation-group pairs | Pending |
| Ordinary plan feature / plan control | 11 conditional / 23 Y | Pending |
| Error catalog | 38 entries + 3 inactive controls | Pending |
| QA design | 90 cases; 0 executed | Pending |

## Decision register

BA = business analyst; AC = accounting owner; TL = team lead/technical owner; QA = test executor. The references point to the [evidence register](README.md#evidence-register), [business profiles](business-workflows.md), [technical reference](technical-reference.md) and [QA matrix](qa-matrix.md).

| ID | Review topic | Proposed reviewers | Evidence / QA cases | Decision required | Status | Approved decision / evidence |
|---|---|---|---|---|---|---|
| BV-01 | Operation scope and terminology | BA + TL | A15/A28; OP-01–27, SYS-01 | Confirm 27 catalog codes, 19 valid candidates, 2 invalid, 6 absent; approve active scope and exact user-facing terms per product. | PENDING | — |
| BV-02 | Partial or external entry paths | BA + TL + AC | OP-01,03,05,11,15–17,22–23,26 | Confirm upstream or partial operation contracts and exclusions; do not infer a manual route from a label. | PENDING | — |
| BV-03 | Eligibility and roles | BA + TL | SYS-02,05,06; ERR-03–12 | Approve contract eligibility, risk rules, product features, workflow roles and independent server authorization. | PENDING | — |
| BV-04 | Disbursement and tranche | BA + AC | OP-01–02; SYS-18–20 | Confirm initial disbursement accounting route, ordinary vs tranche creation, principal and commission behavior. | PENDING | — |
| BV-05 | Repayment and closure | BA + AC | OP-04–08; SYS-13,17,18 | Approve payment priority, legal/normal/NPL balances, full closure and applicable commission/collateral effects. | PENDING | — |
| BV-06 | Limit operations | BA + AC | OP-09–11; SYS-18–20 | Confirm actual limit evaluation, ledger movements and treatment of zero query projections. | PENDING | — |
| BV-07 | Schedule and restructuring | BA + AC | OP-12–17; SYS-13–17 | Approve update-type labels/choices, history preservation, maturity/plan end, REST and other restructuring scope. | PENDING | — |
| BV-08 | Interest and penalty | BA + AC | OP-18–23; SYS-14; ERR-13–25 | Confirm fixed/floating rate, grace, stop interval boundaries, rounding and disabled waiver policy. | PENDING | — |
| BV-09 | Write-off and restoration | BA + AC | OP-24–25; SYS-17–19 | Approve WOFF/UN_WOFF status, reserve and category/stop treatment, legal-principal and penalty-account asymmetries. | PENDING | — |
| BV-10 | Legal debt and NPL closure | BA + AC + TL | OP-07,26–27; SYS-18–23 | Confirm legal-account recognition/repayment, currency, DEL_FROM_NPL caller and distinction from restoration. | PENDING | — |
| BV-11 | Journal and ledger approval | AC + TL | A23/A24/A26; SYS-18–20 | Confirm query/template roles, amount and currency rules, actual journal results and approved posting evidence. | PENDING | — |
| BV-12 | Transaction and recovery | TL + AC + BA | SYS-06–12,21–24; ERR-27–38 | Approve broker workflow, save/approval/posting distinction, commit/rollback boundaries, locking, deletion and recovery. | PENDING | — |
| BV-13 | User guide and support | BA + QA + TL | A17–A19; SYS-02–04,07; ERR-01–38 | Approve terminology, observed UI steps, role-specific approval, cancellation, message translations and sanitized screenshots. | PENDING | — |
| BV-14 | QA and release disposition | QA + TL + BA + AC | QA matrix; all 90 cases | Confirm approved expected results, test variants, priorities, actual evidence and unresolved-case disposition before operational acceptance. | PENDING | — |

For each decision, record the approved business rule, applicable product/environment scope, reviewer, date and authorized internal evidence reference. Suggested dispositions: APPROVED, CHANGE REQUIRED, AWAITING EVIDENCE, or APPROVED OUT OF SCOPE. Do not treat scope exclusion as a passed test. Record unresolved source gaps explicitly and update the relevant operation profile, user guide and QA acceptance target after an approved decision.

## Review sequence

1. Business scope and eligibility: BV-01–03.
2. Operation and accounting rules: BV-04–11.
3. Technical workflow, recovery and user experience: BV-12–13.
4. QA and acceptance: BV-14, with actual test evidence in the approved environment.

Documentation review is separate from financial and operational certification. A static documentation approval may record accepted scope and open issues; it does not certify posting, reversal, approval workflow or production correctness. No decisions or named reviewers have been recorded.

## Sign-off

| Role | Reviewer | Decision | Date | Evidence |
|---|---|---|---|---|
| Business analyst | Unassigned | Pending | — | — |
| Accounting owner | Unassigned | Pending | — | — |
| Team lead | Unassigned | Pending | — | — |
| QA | Unassigned | Pending | — | — |

Before external or broader publication, obtain authorization for the derived documentation and any sanitized assets. Use an internal channel for detailed evidence. The [Stage 6 audit](README.md#stage-6-final-documentation-audit-and-handoff) records the targeted source cross-check, link/structure scan, publication limits and baseline strict-build evidence. Confirm the final revision build and company authorization before handoff. No merge or release approval is implied.
