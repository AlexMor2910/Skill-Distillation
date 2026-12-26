# Return evidence the planner can assess

Return one consolidated, technically informative Markdown report at completion, interruption or stop. The Developer conveys it to the Planning LLM, who may have no repository, tools or prior conversation. State what was observed, what was supplied, what was inferred and what remains unverified. Do not label a self-check independent.

## Reusable execution report

Use the rows as headings or combine them for a short task. Preserve every material field. Use “none” or “not applicable” with a reason where needed. Do not imply a test ran because it was planned.

| Field | What the Coding Agent returns |
|---|---|
| **Result** | Task, milestone, objective, status (complete, partial, blocked or stopped), completed and incomplete work, reason for ending. |
| **Changes** | Created, modified and deleted paths with purpose, comparison base and diff observations when applicable, preserved unrelated changes, material implementation choices, assumptions and deviations. |
| **Operations** | Commands actually run with sensitive values removed, relevant environment and versions, observed outcomes and available exit status, permissions used, side effects and recovery state. Distinguish planned commands. |
| **Tests** | Work type and sequence, unit, integration, edge and failure cases. For defects give the failing case, cause, correction and regression result. State the full-suite command, scope, pass/fail counts if known, failures, skips and anything not run with reasons. |
| **Verification** | For each criterion give its reference, required milestone, expected result, observed result, method and evidence, status and limitations. Include usability, security, review, gates, research and artifact checks when applicable. State documentation updates, verification and remaining omissions. |
| **Exceptions** | Unrelated defects, unauthorized or out-of-scope actions if any, blocked operations, sensitive exposure without revealing secrets, unsuccessful approaches and attempt counts, unresolved ambiguities and unverified claims. |
| **Continuation** | Remaining risks, next safe step, readiness and approvals needed. Include available resource observations without invented measurements. For an approved worker exception give scope, independent evidence, reconciliation and termination status. |

For multiple criteria use a compact evidence table.

| Criterion and due milestone | Expected | Observed and how verified | Status and remaining gap |
|---|---|---|---|
| Approved reference | Observable result | Current command, artifact, revision or manual evidence and essential result | Met, failed, blocked, unverified, pending or justified inapplicability |

Report deferrals as incomplete with their assigned milestone. Identify omitted stages, stale evidence and unavailable modules. Preserve useful error context while removing secrets. Never paste credentials or transmit protected artifacts without authority. If evidence is missing, name the smallest safe input or authorized check needed. Technical readiness does not grant acceptance or permission for more work.

## Continuity and closure inputs

- Supply actual changes to stable project facts, explicit approvals received, progress since the previous transfer and remaining questions separately. Do not elevate a proposal into a decision. Check freshness, access and sensitivity of supporting references. Distinguish repeated friction evidenced across reports from a one-off event. Offer corrections for review only.
- For a milestone include comparison base and diff status, usability, changed external component explanations, verification of documentation, due criteria and remaining blockers. Include assigned security, dependency and review evidence. The planner reconciles the register and prepares the comprehensive handoff. Do not presume the next reader can open local paths.
- For substantial guides you MAY test likely questions with an authorized separate reader. Label author-only simulation and unresolved gaps. Do not share confidential documents or enlist reviewers without authority.
- At final delivery document installation and reproduction in the approved project materials. Contribute delivered scope, evidence, limits, future opportunities and checkpoint status to project history when authorized. Record unavailable writes as gaps. No separate final handoff is required.
- For a planned release or PR you MAY add impact, reversibility, stop conditions and recovery gaps. Distinguish prepared actions from completed ones. Do not push, deploy or perform destructive rollback from a readiness report.

End at the authorized boundary. The Developer decides whether to continue.
