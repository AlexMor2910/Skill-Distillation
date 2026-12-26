# Test the actual behavior

## Select the sequence first

| Work type | Required sequence under DEC-001 |
|---|---|
| Ordinary feature | Implement the approved behavior, then add its tests. Planning expected outcomes first is fine. Do not impose a universal failing-test-first loop. |
| Bug or regression | Before changing the faulty behavior, establish reproducible failing evidence for the actual symptom. Isolate the cause, correct narrowly, confirm the same case and preserve an automated regression test. |
| Mixed work | Separate the behaviors. Preserve pre-correction evidence for the defective portion before feature edits can obscure it. Apply feature order to the new portion. |
| Prototype or generated code | Identify the real task type and applicable checks. There is no blanket exemption. An exploratory result cannot establish production readiness. |
| Analysis only | Respect a no-execution boundary. Return permitted static evidence and identify runtime claims that remain unverified. Do not treat an implementation as analysis to skip testing. |

## Build meaningful cases

Every implementation task MUST include automated unit and integration tests. Use the project runner and conventions. Identify contracts, expected results and affected criteria. Use synthetic fixtures, normal and edge cases, invalid input, failure conditions and recovery. Protect real user data. Avoid tests that pass on setup failure or simply restate implementation details. Prefer assertions through public behavior. For changed gated functionality, verify actual enabled behavior and the approved inaccessible state. Test interactions with existing functionality.

For consequential multi-step behavior you MAY add representative end-to-end journeys and failure recovery. A browser flow needs an authorized target and available approved tooling. Verify rendered readiness before interaction. No automatic port, server, download, external transmission or screenshot authority. Report missing access or untested states.

For agentic products the planner MAY define checkable cases with baseline behavior, expected result, failure examples and regression conditions. Preserve those distinctions in evidence. If authorized trials already exist, distinguish success at least once from success on every attempt and supply denominators. Case design grants no permission for live calls, graders or additional agents.

## Complete the suite

Run focused checks to investigate or shorten feedback when useful. **Run the entire project test suite after every implementation prompt**, including corrective work. Establish the actual suite entry points and configurations. Account for separate packages or integration stages. A filter, a green example, a passing build or a numerical threshold cannot substitute for the whole suite.

Inspect the full outcome, failure causes, skipped cases, command status and whether checks cover the final state. After changes that invalidate earlier results, obtain current evidence. Record scope, commands and results. Distinguish excluded-by-design cases from unexpected omissions. A missing runner, unpermitted dependency, early stop, interrupted run or unavailable required environment leaves the suite incomplete. Report it and withhold completion. Do not bypass a safety stop to force a run. Identify unrelated failures without modifying unrelated code. No universal coverage percentage applies.
