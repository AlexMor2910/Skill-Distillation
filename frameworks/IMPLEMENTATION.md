# Implement the authorized change

## Establish a safe local target

The Developer creates the root and initializes Git. Check the target, existing work and ignore rules before implementation. An empty project can use an approved initial layout consistent with similar projects. Avoid scaffolding unrelated features. Make a baseline inventory sufficient to distinguish your changes from prior edits.

Use native Windows paths and commands. Prefer the established IDE and project environment, Conda for Python and npm for JavaScript. Inspect actual versions, manifests, entry points and project conventions. Preserve JavaScript lockfiles. Keep environment values project-specific and secrets in protected, ignored settings such as `.env`. Never copy credentials into code, logs for transfer or conversations.

Prefer existing approved dependencies and local tooling. Identify a missing dependency, purpose, alternatives, known restrictions, cost and expected file effects before requesting permission. Do not run an installer, globally change a manager or accept an implicit package download without the required approval. A validation grant alone cannot authorize a formatter that rewrites source.

## Make narrow, complete changes

1. Prefer modifying existing code. Follow local conventions, DRY, KISS and SOLID in proportion to the problem. Keep readable names, small responsibilities and explicit failure behavior. Avoid duplicate abstractions, speculative features and unrelated formatting. Do not impose universal annotations, inline comments or docstrings.
2. Preserve behavior outside the approved change. Separate warranted simplification from behavioral edits. Compare stable tests and observable outputs before and after cleanup. Seek approval for removal of obsolete code. Report unrelated defects.
3. For multi-write services or transient failures you MAY use existing transaction primitives and bounded retries when a retry is safe. Test partial failure and duplicate effects with permitted fixtures. Do not infer distributed guarantees from a local pass.
4. Deliver complete behavior. DEC-006 allows an intentionally gated feature only when fully implemented, tested and explicitly covered by approved acceptance criteria. Verify the accessible path and the intended restriction. A hidden stub, temporary workaround or silently ignored failure is incomplete.
5. Apply the testing order for the actual work type. A defect correction starts with reproducible failure. Ordinary feature tests follow implementation. After implementation run the complete project suite and verify the resulting deliverable.

## Maintain documentation and portability

During each milestone update the affected README, project AGENTS, usage and setup instructions, history and external Markdown explaining the purpose of every project file, function and class. Keep project-owned guidance separate from any imported framework content. Do not overwrite existing governing instructions without authority. Include diagrams and examples when they aid understanding. Documentation need not change on every edit, but affected material MUST be complete, current and verified before milestone acceptance under DEC-003.

Aim for reproduction on another computer without substantial manual configuration. Document the actual prerequisites, dependency setup, commands, expected behavior and limitations. Distinguish commands verified locally from suggested steps. Do not expose environment secrets or assume a clean-machine test occurred.

## Control Git effects

When changes would interfere, you MAY use an authorized isolated workspace after verifying the base, existing state, path authority and integration plan. Account for extra copies and cleanup. Do not assume isolation covers shared services or data.

Inspect the diff and relevant new files against a known base before a commit and milestone acceptance. Explain changes before committing locally within scope. Milestone commits are preferred over forced per-task commits. The Developer chooses integration and closure. Reset, overwrite, discard, deletion or destructive rollback requires explicit permission and a recoverable checkpoint. Report residual worktrees and uncommitted changes. The Developer alone pushes remotely.
