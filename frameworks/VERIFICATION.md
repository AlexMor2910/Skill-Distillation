# Verify claims against the delivered state

## Establish the evidence boundary

You MUST verify your own work even when another assessment exists. For each material claim, identify the applicable acceptance criterion, required milestone, current artifact or revision, expected behavior, actual observation, check and limits. Use fresh complete results. Reuse a result only when its inputs, environment and relevant state are still valid.

Inspect the command, actual output, exit status, failures and omissions. A clean exit proves only what the command checks. Confirm successful execution, absence of observed crashes or unexpected behavior and preservation of existing functionality. For DEC-006 gates verify actual implementation and both intended access states against explicitly approved criteria. A screenshot, checklist or feature flag alone cannot prove completeness.

Classify evidence as directly observed, supplied, inferred or unverified. Mark failed, blocked, skipped and unrun checks separately. Never infer completion from a targeted pass while the full implementation suite remains incomplete.

## Bounded validation

Under DEC-005 confirm the exact prior grant for testing, linting, builds or validation, including event, target, permitted reads and writes and stop conditions. You SHOULD order permitted checks for early feedback. If an early failure blocks later checks, identify the unrun stages and complete verification after an authorized repair. A validation trigger cannot authorize source formatting, installation, remote uploads, activating a service or port, destructive cleanup, another implementation or deployment.

For an approved import boundary you MAY compare an allowed and a prohibited example with the existing linter in an authorized isolated fixture. Verify the failure reason and the caller's handling. Scanner output, process status, configured gating and actual merge protection are separate claims. Do not assume event hooks or technical enforcement from written instructions.

## Select checks by claim

Mandatory project criteria still apply when their preferred technique is unavailable. Record missing evidence and withhold the affected claim. Other techniques are conditional on relevant scope, available safe inputs and actual authority.

| Trigger | Check and evidence |
|---|---|
| Research or data pipeline | Preserve raw data, processed inputs and generated results separately. Record transformations, versions and conditions. Scrutinize hypotheses, methodology and relevant code. Identify unresolved methodological issues and resolve those within scope. Supply evidence for the Developer's manual verification. Compare references when material. Only on Developer instruction, and when feasible, you SHOULD reproduce through an alternative method. Do not claim manual or independent validation that did not occur. |
| Interface or web behavior | At each milestone assess usability. For visible changes you SHOULD inspect relevant viewports and loading, empty, failure and recovery states against approved expectations. Separate observed differences from visual judgment. Use only authorized targets and captures. Without rendered access label source-only findings. |
| Accessible interaction | You MAY check keyboard access, focus, feedback and barriers. Add assistive checks or scanners only with an agreed target, approved tools and suitable access. Report severity, retests and omissions. A quiet scanner does not establish conformance. |
| Requested documents or artifacts | You MAY inspect actual output with authorized tools and safe copies. Check Word structure and page layouts, PDF interactive fields or positions, slide relationships and rendered previews, workbook formulas, inputs, errors and cached values after recalculation. Record unsupported cells and rendering limits. No implied macro, conversion, replacement or cleanup authority. |
| Expensive machine learning or large queries | You SHOULD benchmark a representative smaller workload before a full run. State workload, conditions, uncertainty and supervision needs. Stop substantially unexpected resource use. No assumed hardware or extrapolated guarantee. |
| Approved performance improvement | You MAY vary one factor on comparable data, preserve correctness checks and report neutral or adverse results. Do not automatically roll back or defer a due obligation. |
| Security-sensitive change | Earlier asset, trust-boundary, invalid-input, access-denial and dependency exposure checks are recommended unless required by a due criterion. Stay inside approved defensive checks with safe data. No credential exposure or unapproved external transfer. |

## Gate milestone and final readiness

1. Compare actual progress with the unified register. DEC-004 requires every applicable criterion due through the current milestone, including MVP. Final acceptance covers all remaining applicable items. Flag every missing, failed, deferred or newly disputed item with its due milestone. Never mark a deferral satisfied.
2. Inspect the actual scoped change set before milestone acceptance. Verify current behavior, full-suite results, integration and usability. Account for unresolved critical review findings.
3. Under DEC-003 verify that affected documentation matches the actual deliverable before acceptance. Check coverage of changed files, functions and classes in external Markdown, including renamed or removed interfaces. Check relevant README, project AGENTS, usage and setup instructions and history. Prefer source links, navigable examples and useful diagrams. Check commands only when authorized and distinguish static inspection from execution. No staleness allowance.
4. Security assessment is mandatory at the penultimate milestone. Repeat security and dependency review for final audit. Report scope, identified risks, mitigation evidence and unknown exposure. A tool or green build cannot replace the assessment.
5. At final closure account for every known bug, installation and reproduction guidance, security and dependency findings, final documentation and outstanding obligations. All known bugs must be resolved. Send the evidence and any holds to the Planning LLM through the Developer. Do not grant acceptance or perform release actions.
