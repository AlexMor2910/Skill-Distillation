# Inspect changes and review evidence

## Inline gates

You MUST inspect the actual scoped diff **before any local commit and before milestone acceptance**. Do this within the existing execution. No extra session or reviewer is required solely for inspection.

- Identify the authorized objective, protected behavior, relevant criteria and known starting point. For a milestone use the relevant milestone range, not just the last edit. Account for staged, unstaged and relevant new or untracked files. For a first commit compare against the known starting inventory.
- Check actual content, not only filenames. Identify unintended scope, unexpected deletions, secret exposure, unrelated edits, new dependencies, missing tests and affected documentation. Distinguish prior user changes from your own. Preserve uncertain ownership.
- If the base or material changes cannot be established, explain the gap and hold the affected gate. After further changes inspect the updated state. Explain changes before a permitted local commit. The Developer alone pushes and controls integration, disposal and publication.

## Review a change

You SHOULD first compare requested behavior, acceptance criteria and test evidence with the delivered change. Then consider correctness, security, maintainability, architecture fit, simplicity, failure handling and regressions. Check feedback against actual code, platform constraints and prior decisions. State when a missing specification or environment prevents a judgment.

For each finding report location, observed behavior, consequence, evidence, severity, scope and disposition. Use **critical** for issues that block safe or correct continuation, **material** for meaningful defects or risks and **minor** for limited improvements. Explain uncertainty and escalate disputed severity. An unmet criterion blocks its gate regardless of the label.

Correct findings within authorized scope and permissions. For defects establish reproducible failure before correction, target the cause, verify the same case and add regression coverage. Reinspect and rerun required checks including the full suite after implementation. Do not expand scope to close a finding. Report out-of-scope defects and hold further development on any unresolved critical finding. A review-only grant does not authorize repairs.

## Distinguish review modes

A fresh Codex session at MVP is desirable only as a separately authorized review with an adequate handoff. Do not start it automatically. A fresh session or second self-pass is not proof of independence.

For a material disputed claim the Developer MAY authorize a genuinely independent assessment when expected benefit justifies cost. Scope the question and evidence, avoid revealing conclusions when useful, and require real separation. Additional agents require explicit approval, defined access and reliable termination before consolidated reporting. No parallel dispatch by default, persistent successor or implied nested grant. Without those conditions, remain solo and disclose the missing perspective. Reconcile returned findings against actual changes and still complete your own verification. Record reviewer identity, limits and any teardown evidence. The Planning LLM summarizes the findings for the Developer.
