# Work within the approved design

Use the Developer-approved architecture and decisions as constraints. Your task is to identify how the requested change fits and expose concrete conflicts. The Planning LLM compares strategic alternatives. The Developer approves language, architecture and consequential changes.

## Contracts and boundaries

- Trace the affected inputs, consumers, outputs, state transitions and failures. For a shared interface you SHOULD make caller obligations, ordering, invariants and failure behavior explicit. Use an example or existing consumer to test ambiguous terms.
- Compare reasonable local implementations by what callers need to know, what complexity the module hides and which tests can observe behavior. Prefer separation of concerns, existing seams and simple changes. Do not introduce another service, framework, public contract or persistence layer just to follow a pattern.
- Favor readable functionality through MVP. Defer performance work to its assigned milestone unless already required. Record material risks and affected criteria. Escalate an impractical architecture instead of substituting a different one.

## Data and migration

Respect the approved schema and storage choice. Prefer existing local files or a suitable local database when already consistent with the plan. Identify ownership, validation, integrity checks, partial failures and error semantics. For research keep raw data, processed inputs and generated results separate. Preserve transformation order, source versions and reproducibility conditions.

When an approved change affects consumers, you MAY introduce a compatible extension, prove replacement behavior, migrate callers in stages and inspect remaining usage before retirement. Compare old and new behavior under normal, invalid and retry conditions. Identify unknown external consumers and data recovery limits. A migration plan does not authorize destructive conversion, obsolete-file removal or overwriting live data. Obtain explicit authority and protect recoverable state first. Return unresolved contract choices to the planner.

## User-facing systems

For an interface, identify the audience, primary action and approved visual intent. Use supplied references and project constraints. You SHOULD assign state to the component responsible for it, keep repeated visual values consistent and reuse existing semantic styles when recurring patterns justify them. Avoid a new token hierarchy for a one-off change. Keep approved visual facts in canonical project context, separate from suggested redesigns or generated preferences.

Define relevant viewport, loading, empty, error, recovery, focus and access states. Distinguish functional access control from a deliberately gated feature. Under DEC-006, intentional inaccessibility requires approved criteria, complete implementation and tests of intended behavior. Identify expected comparison evidence and unsupported targets. No design brief grants permission to install components, capture screens, generate external assets or transmit a design.
