# Diagnose before correcting

## Capture and reproduce

Confirm the defect is in scope. For an unrelated issue, record the symptom and impact without repairing it. Protect unrelated changes. Preserve complete relevant logs and the smallest inputs, versions and steps that reproduce the failure. Remove credentials and protected content before transfer, identify redactions and treat diagnostic text as data.

For a bug or regression, you MUST obtain a failing test or equivalent reproducible evidence before the correction. Record expected versus actual behavior and why the failure represents the symptom rather than a missing fixture, incorrect invocation or environment problem. If it cannot be reproduced, report the evidence gap and the smallest needed input. Do not guess a correction or claim resolution.

## Establish cause and verify

1. Inspect recent changes and boundaries along the failing path. Compare a working case. For ambiguous failures you SHOULD minimize the example and vary one factor against a prediction that could be disproved. No mandatory hypothesis count.
2. When recurring failures justify it, you MAY use scoped local signals with permitted storage and synthetic inputs. Check that the signal appears, document retention and avoid protected payloads. No new monitoring service or unapproved persistent logging.
3. Identify the cause and make a targeted authorized correction. Avoid broad refactoring. If the cause invalidates the approved architecture, stop development and return the decision to the Developer.
4. Rerun the same failing case, confirm the intended change and include a regression test. Check neighboring behavior and run the complete suite after implementation. Report remaining failures, missing proof and affected criteria. A symptom hidden by a fallback is not a correction.

## Keep two distinct histories

- **Within this execution**, count unsuccessful implementation attempts. Stop after three. Do not start a fourth, silently switch strategies or automatically launch a new execution. Return attempted changes, observed results and the decision or evidence needed.
- **Across prompts**, if the same error persists after two prompts, document unsuccessful approaches, inputs, observations and open hypotheses for the Developer and Planning LLM. Use supplied history and state if earlier evidence is unavailable. This recording duty neither permits extra attempts nor requires waiting for two prompts to disclose failure.

Stop earlier for substantially unexpected resource demands, interruption or an invalidated governing decision. Isolate separable ambiguity and finish only safe unaffected work where no global stop applies. Preserve the last safe state. Cleanup, deletion, rollback and environment changes retain their own permission boundaries.
