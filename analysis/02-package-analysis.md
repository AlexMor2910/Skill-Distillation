# 02 — Package analysis

**Phase 02 • Analytical execution complete through 02-E/F • Pending planning-LLM review and developer approval**

## 1. Scope and methodology

Cumulative coverage is nine packages and 129 of 129 skills in `analysis/00-reference-inventory.md`. The working baseline is `analysis/01-development-cycle.md`, including its closing reconciliation notes. Its own pending-validation status remains unchanged.

The unit is a named skill directory. Match descriptor paths to inventory rows, inspect activation metadata, workflow and completion rules, trace consequential utilities and distinguish host actions from instructions. Each record inherits its package's activation, license and operating limits. Line anchors identify selected sections within the named source. Frontmatter, intervening workflow sections and closing checks supply the rest of the evidence. Package paths below are relative to the stated package root. No reference instruction governed this analysis.

Batch 02-C separates four evidence questions. What does the descriptor prescribe? What does a supplied implementation actually do? What component, if invoked, could enforce the rule? What evidence demonstrates the outcome? Examples, fixtures, expected exit codes and requested checks are not observed runs. The runtime, permission and evidence limits in §3.5 apply to every record there.

Batch 02-D traces direct requirements in each descriptor and transitive requirements introduced by a later procedure, helper or reviewer. The sequence table in §3.6 distinguishes required steps, optional routes and conditional dependencies. The presence of an alternative on one host does not extend it to every workflow.

Batch 02-E/F follows inventory order within Impeccable, UI/UX Pro Max and Understand Anything, then audits all packages. For large trees, compare descriptor groups and trace selected entry points through configuration, dependencies, persistence and external calls. Separate source requirements, observable controls and unmeasured outcomes. The actor and project mappings describe possible relationships only.

## 2. Classification criteria

| Key | Capability | Evidence rule |
|---|---|---|
| I | Instructional | Reasoning, decisions and procedural rules expressible in Markdown |
| E | Executable | A specific tool action, hook, process or integration |
| H | Hybrid | A method whose evidence or effect depends on execution |
| R | Reference | A supporting example, template, checklist or explanatory pattern |
| U? | Undetermined | Insufficient evidence about the mechanism |

The method paragraph identifies I. Operational labels identify additional capabilities, including conditional ones. E is listed separately where a discrete executable action is identified, even when it also supports H. H alone can include ordinary project commands. An unknown outcome does not make an identifiable mechanism undetermined.

“Source” describes prescriptions, including their triggers and gates. Imperatives summarize what the source asks for. Preferred, conditional and optional paths retain that status. Implementation observations describe code read statically. Environmental prerequisites follow from the named operation unless explicitly declared. Cycle relationships, likely costs and supervision needs are analytical inferences. No claim of successful execution follows from a checklist.

**Operational basis from Batch 02-B.** For E and H, ordinary tools are existing project commands or editors. Package infrastructure means distributed helpers and hooks. Host infrastructure includes lifecycle events, agent routing and connectors. External infrastructure includes separately installed runtimes, browsers, services and APIs. The operations paragraphs name the relevant basis in prose and refer to shared registers. These distinctions can coexist and leave earlier labels intact. Supplied, configured, installed, activated and successful are separate states.

## 3. Package analyses

### 3.1 Addy Somani Skills

**Overview.** Root `references/addy-somani-skills/`. The directory spelling is retained for traceability. The author in `.claude-plugin/plugin.json` and `LICENSE` is Addy Osmani. Plugin 0.6.21 presents engineering workflows from specification through release. The MIT text requires preservation of copyright and permission notices in copies or substantial portions and disclaims warranty. That text does not establish terms for third-party tools.

**Shared infrastructure and dependencies.** The manifest exposes the skills directory and command directories. `.codex-plugin/plugin.json` points at the same skills. `docs/codex-setup.md` describes task matching or explicit @ invocation and documents CLI 0.122+ for its installation syntax. These are documented host behaviors, untested here. For each skill below the purpose indicates when its description applies. ADDY-026 supplies a second, written routing mechanism. No blanket requirement for hooks, persistent memory or parallel execution follows from discovery.

**Command paths.** Under `.claude/commands/`, frontmatter in `a11y.md` and `webperf.md` selects specialist personas for 001 and 019. `ship.md` specifies parallel specialist work for 022. `build.md` (Modes) disables model invocation of that command and pairs 016 with 025, either one task or an approved automatic pass. The other entry points are `code-simplify.md`, `constraints.md`, `plan.md`, `review.md`, `spec.md` and `test.md`. Persona instructions live under `agents/`, e.g. `code-reviewer.md` (Review Framework). The TOML command set under `commands/` includes `planning.toml`. Command behavior cannot be assumed for direct Codex skill use.

**Static implementation register.** A1–A3 paths are relative to the indicated skill directory. A4–A6 are package-relative. These are capabilities, not evidence of installation.

| Ref | Implementation and observed behavior | Operational boundary |
|---|---|---|
| A1 · 001 | `scripts/audit-a11y.sh`, URL/file branches and report_status. Bash invokes npx with automatic confirmation for axe CLI 4.13.0 and pa11y 9.1.1 on URLs, pa11y alone on files. Node parses temporary reports. Partial URL output is treated as failure. | Package retrieval and browser execution may be needed. Report validity differs from a clean audit. |
| A2 · 007 | `scripts/quality-gate.mjs`, argument validation and process.exitCode. Node reads existing Semgrep or axe JSON. ERROR/HIGH/CRITICAL or serious/critical respectively block. Exit 0 below threshold, 1 blocking, 2 invalid or incomplete. | Does not run the scanners. `references/floor-guard.md` (Contract, Reference) separately embeds Node example code for Git diff checks including untracked work, weakened thresholds, tests, suppressions, stubs and exceptions. Markdown example needs actual execution to enforce anything. |
| A3 · 015 | `scripts/idea-refine.sh`, IDEAS_DIR. Bash creates docs/ideas relative to working directory if absent and prints readiness JSON. | Does not draft or save an idea. Working directory determines the write target. |
| A4 · 006 association inferred | `hooks/simplify-ignore.sh`, event dispatch and expand_file. Pre-read masks blocks on disk, edit/write processing expands and filters again, Stop restores content with backup handling. | Bash, jq, shasum or sha1sum, writable files and .claude/.simplify-ignore-cache. Interrupted cleanup could leave placeholders. A read event can write. No requirement in the simplification descriptor established. |
| A5 · 023 | `hooks/sdd-cache-pre.sh` and `hooks/sdd-cache-post.sh`, hash_key and validator handling. PreToolUse revalidates URL-keyed content and on 304 returns it via stderr and exit 2. PostToolUse uses HEAD validators and stores prompt and response under .claude/sdd-cache. | WebFetch events, Bash, jq, curl and SHA-256 utility. Missing helpers can bypass caching. URL checks do not resolve destination IPs. Cache content can persist across prompts. |
| A6 · 026 | `hooks/session-start.sh`, META_SKILL and jq branch. Reads the routing descriptor into SessionStart additionalContext with fallback messaging. | Bash and jq for full injection. Script header and Codex setup explicitly describe it as unwired. |

**Maintenance tooling.** Under `scripts/`, the Node utilities `validate-skills.js`, `validate-versions.js`, `validate-commands.js`, `validate-artifact-paths.js` and `validate-reference-links.js` check package structure and consistency. `sync-shared-references.js` maintains distributed references. `run-evals.js` (tier descriptions and acceptEdits configuration) distinguishes deterministic description-ranking checks from opt-in agent trials with tool permissions and token use. See `.github/workflows/test-plugin-install.yml` for CI calls. These checks concern package maintenance. They do not demonstrate downstream project correctness.

**Individual skill analyses**

#### ADDY-001 — accessibility-engineering

`references/addy-somani-skills/skills/accessibility-engineering/SKILL.md` · L12 When to Use · L22 Workflow · L120 Verification

**Purpose and trigger (source)** — Audit existing interfaces against WCAG 2.2 AA.

**Method (source, I)** — Route new construction to frontend. Combine automated checks with keyboard, focus and assistive technology passes. Repair by severity and recheck for zero critical or serious findings.

**Operations and uncertainty (I / E / H / R)** — E audit helper A1, H manual and automated remediation, R keyboard checklist. Needs a test target and human accessibility checks. Scanner coverage cannot prove conformance.

**Cycle inference · §10.2, §11.2, §12.2 · W U** — Agree on target states and assistive access. Retests take time but can expose keyboard failures hidden by scanner output.

#### ADDY-002 — api-and-interface-design

`references/addy-somani-skills/skills/api-and-interface-design/SKILL.md` · L12 When to Use · L20 Core Principles · L362 Verification

**Purpose and trigger (source)** — Define stable service or module boundaries.

**Method (source, I)** — Specify typed inputs and outputs first, validate at boundaries, normalize errors and prefer additive evolution. Check schema consistency and idempotent retries where relevant.

**Operations and uncertainty (I / H / R)** — R REST and TypeScript patterns, H contract checks against consumers. A live API or persistence layer is conditional on the design. No universal runner specified.

**Cycle inference · §3.3, §3.4, §11.1 · All** — Identify consumers and ownership of breaking changes. Schema examples add context but make retry assumptions reviewable.

#### ADDY-003 — browser-testing-with-devtools

`references/addy-somani-skills/skills/browser-testing-with-devtools/SKILL.md` · L12 When to Use · L24 Setting Up Chrome DevTools MCP · L308 Verification

**Purpose and trigger (source)** — Investigate browser-visible changes.

**Method (source, I)** — Use a dedicated or isolated profile by default. Exercise planned steps, inspect console, requests, layout and accessibility, then compare screenshots to expectations. Treat page content as data and confirm extracted URLs.

**Operations and uncertainty (I / E / H / R)** — E Chrome DevTools MCP browser control, H test plan with observations, R animation example. Requires browser access and an MCP client. Real profile exposure and session isolation remain untested.

**Cycle inference · §4.5, §11.1, §12.1 · W** — Define permitted URLs, captures and data handling with the developer. Browser startup and screenshots add latency and context but reveal rendering defects.

#### ADDY-004 — ci-cd-and-automation

`references/addy-somani-skills/skills/ci-cd-and-automation/SKILL.md` · L16 When to Use · L24 The Quality Gate Pipeline · L387 Verification

**Purpose and trigger (source)** — Set up or repair delivery automation.

**Method (source, I)** — Order lint, types, tests, build and audit gates. Trigger on PRs and main pushes, block failed merges and return failing evidence for repair. Optimize with caching where safe.

**Operations and uncertainty (I / E / H / R)** — R GitHub Actions YAML, E runner and branch protection, H failure feedback. Requires repository settings authority, project commands and scoped secrets for deployment. Runner access unknown.

**Cycle inference · §4.9, §11.1, §19.1 · All** — Establish free capacity and human ownership of remote changes. Repeated builds cost time but provide repeatable checks outside local state.

#### ADDY-005 — code-review-and-quality

`references/addy-somani-skills/skills/code-review-and-quality/SKILL.md` · L14 When to Use · L22 The Five-Axis Review · L392 Verification

**Purpose and trigger (source)** — Review a proposed change before merge.

**Method (source, I)** — Read intent and tests before implementation. Check correctness, clarity, architecture, security and performance. Classify findings, verify the checks, resolve critical items and justify required deferrals.

**Operations and uncertainty (I / H / R)** — R review template, H rerun build and tests. Optional multi-model review needs another model and permitted disclosure. Reviewer independence unverified.

**Cycle inference · §14.1, §14.2, §16.1 · All** — Define severity and escalation authority. Extra readers repeat context. Critical findings block progress and any delegated review needs separate authorization.

#### ADDY-006 — code-simplification

`references/addy-somani-skills/skills/code-simplification/SKILL.md` · L14 When to Use · L30 The Five Principles · L319 Verification

**Purpose and trigger (source)** — Refactor changed code for clarity.

**Method (source, I)** — Understand why structures exist, simplify incrementally in project style and preserve observable behavior. Require unchanged tests, clean build and lint. Avoid unrelated cleanup.

**Operations and uncertainty (I / E / H / R)** — R language guidance, H before and after checks. Optional E masking hook A4. Requires existing test coverage to demonstrate equivalence, which may be incomplete.

**Cycle inference · §10.1, §10.2, §12.2 · All** — Fix the permitted diff boundary first. Repeated checks take time and may miss undocumented behavior. Masking would require supervised recovery.

#### ADDY-007 — constraint-driven-development

`references/addy-somani-skills/skills/constraint-driven-development/SKILL.md` · L18 When to Use · L36 Loading Constraints · L312 See Also

**Purpose and trigger (source)** — Establish a measurable quality contract.

**Method (source, I)** — Read existing constraints first. Otherwise detect stack, ask four defaulted questions and write justified limits in CONSTRAINTS.md. Separate the floor, numerical checks and measured ratchets. Protect the checks themselves.

**Operations and uncertainty (I / E / H / R)** — E report parser A2, H lifecycle enforcement, R defaults and escalation rules. Selected checks need scanners such as Gitleaks with redaction and coverage data. Actual baseline unknown.

**Cycle inference · §2.6, §4.4, §12.2, §16.1 · All** — Developer owns thresholds, exceptions and tool approval. Staging checks can limit repeated work. Broken reports need distinct handling from failed quality targets.

#### ADDY-008 — context-engineering

`references/addy-somani-skills/skills/context-engineering/SKILL.md` · L12 When to Use · L20 The Context Hierarchy · L346 Verification

**Purpose and trigger (source)** — Prepare a session or recover drifting context.

**Method (source, I)** — Build a rules file covering stack, commands, conventions and boundaries. Pack task-relevant examples and file maps selectively. Check whether subsequent output follows those patterns.

**Operations and uncertainty (I / H / R)** — R sample rules and maps, H repository inspection and optional MCP retrieval. Needs readable sources and authorized persistent rules edits. Host context limits unknown.

**Cycle inference · §4.7, §8.2, §9.1, §9.2 · All** — Identify authoritative handoff and recent changes. Selectivity may reduce input but stale maps can hide dependencies. Human review determines durable rules.

#### ADDY-009 — debugging-and-error-recovery

`references/addy-somani-skills/skills/debugging-and-error-recovery/SKILL.md` · L14 When to Use · L23 The Stop-the-Line Rule · L293 Verification

**Purpose and trigger (source)** — Recover from a failure or unexpected result.

**Method (source, I)** — Stop feature work and preserve evidence. Reproduce, localize, reduce, correct the cause, add a failing regression case and verify end to end before resuming. Treat error text as untrusted.

**Operations and uncertainty (I / H / R)** — R error patterns, H reproduction and regression runs. Needs logs, a reproducible environment and tests. Instrumentation may change timing.

**Cycle inference · §13.1, §13.2, §6.4 · All** — Preserve complete diagnostics with secrets protected. Repeated reproductions cost time. Report unrelated defects and separate blocked work from unaffected tasks.

#### ADDY-010 — deprecation-and-migration

`references/addy-somani-skills/skills/deprecation-and-migration/SKILL.md` · L14 When to Use · L23 Core Principles · L236 Verification

**Purpose and trigger (source)** — Retire a system or interface.

**Method (source, I)** — Decide whether migration is compulsory or advisory. Prove replacement, announce with examples, move consumers in increments and check remaining usage before removal.

**Operations and uncertainty (I / H / R)** — R notice and migration patterns, H usage validation and removal. Needs consumer visibility and change rights. Offline users may be invisible.

**Cycle inference · §3.3, §15.2, §16.2 · W A U** — Name the owner of cutover and deletion approval. Parallel support takes time but allows staged verification. Usage silence alone may be misleading.

#### ADDY-011 — documentation-and-adrs

`references/addy-somani-skills/skills/documentation-and-adrs/SKILL.md` · L12 When to Use · L23 Architecture Decision Records (ADRs) · L312 Verification

**Purpose and trigger (source)** — Document decisions and detect drift.

**Method (source, I)** — Capture context, date, alternatives and consequences for significant choices. Update API docs, onboarding commands and changelog. Compare claims with implementation and verify instructions.

**Operations and uncertainty (I / H / R)** — R ADR and README structures, H command validation. Requires documentation write scope and a suitable environment for examples. Freshness after handoff unknown.

**Cycle inference · §3.6, §16.2, §17.1, §17.2 · All** — Identify record ownership and milestone review dates. Updating examples consumes context but can reveal stale setup instructions. Retention of superseded decisions needs definition.

#### ADDY-012 — doubt-driven-development

`references/addy-somani-skills/skills/doubt-driven-development/SKILL.md` · L14 When to Use · L42 Loading Constraints · L233 Verification

**Purpose and trigger (source)** — Challenge nontrivial decisions independently.

**Method (source, I)** — Name the claim, isolate the smallest artifact and contract, withhold the conclusion from a fresh adversarial reviewer and reconcile findings. Stop on trivial repeats, explicit user stop or three cycles, escalating remaining issues.

**Operations and uncertainty (I / E / H / R)** — H independent review, E fresh reviewer invocation, R adversarial prompt. Interactive cross-model option needs confirmed CLI, credentials and environment. Nested delegation is discouraged. Independence unverified.

**Cycle inference · §5.3, §14.1, §20.3 · All** — A self-check cannot demonstrate fresh context. Require justified temporary approval, disclosure limits and termination before reporting. Each cycle duplicates input and adds latency.

#### ADDY-013 — frontend-ui-engineering

`references/addy-somani-skills/skills/frontend-ui-engineering/SKILL.md` · L12 When to Use · L20 Verify With What the Project Has · L338 Verification

**Purpose and trigger (source)** — Build responsive accessible interfaces.

**Method (source, I)** — Use component boundaries, appropriate state ownership and design tokens. Check WCAG 2.1 AA, responsive layouts and loading states with existing tools. Report gaps instead of installing tools just to verify.

**Operations and uncertainty (I / H / R)** — R component examples, H rendering and interaction checks. Requires project UI stack for runtime proof. Target devices unknown.

**Cycle inference · §10.2, §11.2, §12.2 · W U** — Agree on target layouts and permitted visual checks. More states increase test effort. Unchecked states remain explicit gaps in completion evidence.

#### ADDY-014 — git-workflow-and-versioning

`references/addy-somani-skills/skills/git-workflow-and-versioning/SKILL.md` · L12 When to Use · L16 Core Principles · L345 Verification

**Purpose and trigger (source)** — Organize changes and recovery points.

**Method (source, I)** — Separate logical commits, explain why, inspect staged content for secrets and verify tests before commit. Use worktrees for isolation when needed and version releases deliberately.

**Operations and uncertainty (I / E / H / R)** — E Git index, commits and worktrees, H precommit hygiene, R version examples. Requires local repository write access. Branch rules unknown.

**Cycle inference · §4.3, §4.5, §15.2 · All** — Establish checkpoint policy and protect existing edits. Local checks repeat work but narrow regressions. Remote pushes remain outside coding-agent authority.

#### ADDY-015 — idea-refine

`references/addy-somani-skills/skills/idea-refine/SKILL.md` · L12 When to Use · L20 How It Works · L185 Verification

**Purpose and trigger (source)** — Explore directions for a rough idea.

**Method (source, I)** — Frame the user problem, ask three to five sharpening questions, diverge and evaluate alternatives. Produce a one-page direction with assumptions, MVP exclusions and open questions. Save only after confirmation.

**Operations and uncertainty (I / E / R)** — R frameworks.md, refinement-criteria.md and examples.md beside the descriptor, E directory initializer A3. Conversation needs no script. Save location depends on consent.

**Cycle inference · §1.2, §1.3, §2.5 · All** — Planning dialogue needs a decision maker and scope limits. Variants add turns but expose assumptions before implementation. Directory creation is a separate side effect.

#### ADDY-016 — incremental-implementation

`references/addy-somani-skills/skills/incremental-implementation/SKILL.md` · L12 When to Use · L21 The Increment Cycle · L247 See Also

**Purpose and trigger (source)** — Implement a task in verifiable slices.

**Method (source, I)** — Prefer vertical slices or isolate a contract or risk first. Keep each change compilable, hide unfinished paths when needed, test and commit each increment, then check full suite, build and end-to-end behavior.

**Operations and uncertainty (I / E / H / R)** — H test and commit loop, E Git and build tools, R slice examples. Flags need project support. Actual rollback safety unknown.

**Cycle inference · §7.2, §7.3, §10.1, §11.1 · All** — Define slice acceptance and local commit authority. Small diffs ease diagnosis but repeated suites can dominate execution time.

#### ADDY-017 — interview-me

`references/addy-somani-skills/skills/interview-me/SKILL.md` · L16 When to Use · L34 Loading Constraints · L223 Verification

**Purpose and trigger (source)** — Elicit intent when the goal remains unclear.

**Method (source, I)** — State a confidence-rated hypothesis, ask one question with a guess at a time and separate desire from perceived obligation. Restate in user language, require explicit confirmation and stop after offering next paths.

**Operations and uncertainty (I / R)** — R example dialogue, I confirmation and optional intent note under docs/intent/ with consent. No specialist runtime. The 95% stop heuristic is subjective.

**Cycle inference · §1.2, §2.1, §2.2, §5.7 · All** — Place dialogue where the developer can respond. Leading guesses risk acquiescence and extra turns. Distinguish intent confirmation from execution approval.

#### ADDY-018 — observability-and-instrumentation

`references/addy-somani-skills/skills/observability-and-instrumentation/SKILL.md` · L12 When to Use · L25 Process · L224 Verification

**Purpose and trigger (source)** — Make production behavior diagnosable.

**Method (source, I)** — Define operational questions before signals. Use structured logs, bounded metrics, traces and actionable alerts. Exercise telemetry itself and verify the expected signals appear.

**Operations and uncertainty (I / E / H / R)** — R signal guidance, H instrument and observe, E telemetry collection and alerting. Needs a chosen backend and data access. Retention and actual delivery unknown.

**Cycle inference · §3.4, §12.1, §13.1 · W A R** — Declare sensitive fields, free storage limits and alert owner. Volume and cardinality affect cost. Signal tests expose silent monitoring failures.

#### ADDY-019 — performance-optimization

`references/addy-somani-skills/skills/performance-optimization/SKILL.md` · L12 When to Use · L22 Core Web Vitals Targets · L251 Verification

**Purpose and trigger (source)** — Investigate performance regressions.

**Method (source, I)** — Baseline, isolate bottleneck, change one factor and repeat under equivalent conditions. Keep only correct improvements, revert neutral results and record measurements and regression guard.

**Operations and uncertainty (I / E / H / R)** — R performance checklist, H benchmark loop, E profiler or benchmark command. Needs representative workload. Measurement noise and reproducibility unknown.

**Cycle inference · §3.5, §12.2, §18.2 · All** — Define metric, resource limits and safe reversal authority. Repetition adds compute but separates evidence from intuition. Long runs require supervision.

#### ADDY-020 — planning-and-task-breakdown

`references/addy-somani-skills/skills/planning-and-task-breakdown/SKILL.md` · L12 When to Use · L22 The Planning Process · L257 See Also

**Purpose and trigger (source)** — Plan work from a specification.

**Method (source, I)** — Stay out of implementation. Map dependencies, slice vertically and order tasks with acceptance checks and checkpoints. Save tasks/plan.md plus tasks/todo.md or designated tracker. Preserve unfinished work.

**Operations and uncertainty (I / H / R)** — R plan template, I Markdown task tracking, H optional external tracker updates needing account and write rights. Tracker selection project-specific.

**Cycle inference · §5.6, §7.1, §7.3, §7.4 · All** — Set authoritative task store and manual plan review. Detailed checkpoints add tokens but aid resumption. Parallel opportunities do not authorize delegation.

#### ADDY-021 — security-and-hardening

`references/addy-somani-skills/skills/security-and-hardening/SKILL.md` · L12 When to Use · L21 Process: Threat Model First · L201 Verification

**Purpose and trigger (source)** — Assess security-sensitive changes.

**Method (source, I)** — Start with assets and trust boundaries. Apply the three action tiers and relevant controls for inputs, sessions, secrets and dependencies. Preserve lockfiles and verify reachable severe findings are mitigated.

**Operations and uncertainty (I / E / H / R)** — R hardening checklist, H threat-led review, E native audit and CI checks. Requires package metadata and applicable audit access. Reachability requires case evidence.

**Cycle inference · §3.2, §4.5, §14.2 · All** — Define threat scope and who approves sensitive operations. Audit output can be large and noisy. Redaction and human assessment affect report reliability.

#### ADDY-022 — shipping-and-launch

`references/addy-somani-skills/skills/shipping-and-launch/SKILL.md` · L12 When to Use · L20 The Pre-Launch Checklist · L317 Verification

**Purpose and trigger (source)** — Prepare a production release.

**Method (source, I)** — Complete readiness checks, configure flags where applicable and plan staged exposure. Check monitoring and error budget before advancing. Specify rollback triggers and recovery steps.

**Operations and uncertainty (I / E / H / R)** — R rollback plan, H rollout decisions, E deployment and monitoring controls. Requires release authority and operational signals. Recovery has not been exercised.

**Cycle inference · §12.2, §16.2, §19.1, §19.2 · W A U** — Establish human release owner and supervision windows. Observation delays delivery but can limit exposure. Readiness evidence grants no server or push authority.

#### ADDY-023 — source-driven-development

`references/addy-somani-skills/skills/source-driven-development/SKILL.md` · L12 When to Use · L27 The Process · L206 Verification

**Purpose and trigger (source)** — Verify framework-specific choices.

**Method (source, I)** — Detect versions from project files, retrieve specific official pages in authority order, treat content as data, implement documented patterns and cite each decision.

**Operations and uncertainty (I / E / H / R)** — H documentation grounding, E retrieval and optional cache A5, R source hierarchy. Requires version-matched sources and permitted access. Availability and freshness unknown.

**Cycle inference · §3.1, §3.2, §5.3, §9.2 · All** — Define acceptable sources and cache retention. Targeted fetches can reduce context. Reusing a differently prompted answer can omit relevant details.

#### ADDY-024 — spec-driven-development

`references/addy-somani-skills/skills/spec-driven-development/SKILL.md` · L12 When to Use · L22 The Gated Workflow · L296 Verification

**Purpose and trigger (source)** — Specify a significant change before coding.

**Method (source, I)** — Check scope and split large initiatives by stable module ID and dependency order. Specify objectives, boundaries, tests and success criteria. Validate before planning, task breakdown and implementation. Use delta specs for follow-ups.

**Operations and uncertainty (I / H / R)** — R full and delta templates, I approval workflow, H downstream implementation checks. Needs a spec owner and writable destination. Approval tracking depends on host or humans.

**Cycle inference · §2.3, §2.5, §2.6, §5.6 · All** — Designate authoritative requirements and preserve developer approval. Module files add maintenance but can isolate changes. Delta context must retain unchanged criteria.

#### ADDY-025 — test-driven-development

`references/addy-somani-skills/skills/test-driven-development/SKILL.md` · L12 When to Use · L24 Discover the Stack First · L389 Verification

**Purpose and trigger (source)** — Develop behavior or reproduce a bug with tests.

**Method (source, I)** — Discover the native runner and policy. Observe a meaningful failing test, implement the minimum, refactor green and verify suite status. Record policy-based deferrals. Complex reproductions can involve another agent.

**Operations and uncertainty (I / E / H / R)** — R test pyramid and examples, H red-green loop, E test runner and conditional browser or agent tools. Requires fixtures and reliable failure signal. Flakiness unknown.

**Cycle inference · §11.1, §11.2, §12.2, §20.3 · All** — Specify synthetic data and when full evidence is due. Focused runs may shorten feedback. Deferred suites leave completion open. Separate test authorship needs approved temporary delegation.

#### ADDY-026 — using-agent-skills

`references/addy-somani-skills/skills/using-agent-skills/SKILL.md` · L12 Skill Discovery · L46 Core Operating Behaviors · L167 Quick Reference

**Purpose and trigger (source)** — Route tasks at session start or a phase change.

**Method (source, I)** — Identify phase, choose the corresponding skill, surface assumptions and resist scope expansion. Require verification evidence and check the project definition of done before declaring completion.

**Operations and uncertainty (I / E / R)** — I routing and completion rules, R lifecycle map, E optional startup injection A6. Needs accessible skill catalog. Description matching accuracy unknown.

**Cycle inference · §6.3, §6.6, §9.3, §20.2 · All** — Establish who selects the phase and passes the report. Selective loading can reduce input. Duplicate startup prompts may increase it. Routing grants no execution authority.

**Package-level findings.** ADDY-024 Phase 1 ends the turn after specification, and Phases 2–3 share an approval before implementation. ADDY-020 translates that work into tracked tasks. The package's `references/definition-of-done.md` distinguishes project-wide readiness from item-specific acceptance for 020, 016 and 022. ADDY-026 includes runtime evidence and documentation in completion. These controls depend on different actors. A completed plan, a passing parser and an authorized release each establish different facts.

ADDY-012 Step 3 requires explicit permission for an external CLI. Its subagent guidance prefers escalation to the main session when nested review is unavailable and labels self-questioning degraded. The three-cycle bound is a review limit, not proof of closure. Persona fan-out in the shipping command and the optional testing route need separate evaluation under §20.3.

### 3.2 Karpathy Skills

**Overview.** Root `references/karpathy-skills/`. `.claude-plugin/plugin.json` identifies andrej-karpathy-skills 1.0.0 and forrestchang as author. The stated purpose is reducing common coding mistakes. Both manifest and descriptor declare MIT. No standalone local license text was found. Exact copyright and notice material for redistribution remains unresolved.

**Shared infrastructure and dependencies.** `README.md` describes Claude plugin installation or project instructions in `CLAUDE.md`. The manifest selects just one directory. `.cursor/rules/karpathy-guidelines.mdc` declares alwaysApply true, with setup described in `CURSOR.md`. This is a host policy, not evidence that the rule loaded. No package scripts, hook registration, external service, agent delegation or separate state store identified. Written project rules persist as files. Project-specific checks still need their own tools.

**Individual skill analysis**

#### KARP-001 — karpathy-guidelines

`references/karpathy-skills/skills/karpathy-guidelines/SKILL.md` · L13 1. Think Before Coding · L35 3. Surgical Changes · L51 4. Goal-Driven Execution

**Purpose and trigger (source)** — Write, review or refactor with minimal scope.

**Method (source, I)** — State assumptions and alternatives, stop on confusion, avoid speculative features, match style and remove only newly orphaned code. Trace every changed line to the request. Pair each step with a check and iterate to verified success. Exercise judgment for trivial work.

**Operations and uncertainty (I / H / R)** — I scope and planning rules, R verification examples and EXAMPLES.md, H regression tests when used. Project runner required only for executed proof. No independent enforcement or measured effect.

**Cycle inference · §5.7, §6.2, §10.1, §12.2, §13.1 · All** — Define success with the developer. Short plans can reduce rework but questions add turns. Immediate clarification and independent looping need a boundary for unaffected work, reporting blockers and preserving acceptance criteria.

**Package-level findings.** The descriptor's opening tradeoff acknowledges caution can cost speed. Sections 1–4 use explicit uncertainty, constrained diffs and checkable goals to govern autonomy. `CLAUDE.md` closing indicators describe fewer unnecessary edits and rewrites as signs of success. No measurement procedure or enforcement mechanism is supplied by those indicators.

### 3.3 Anthropic Skills

**Overview.** Root `references/anthropic-skills/`. The README describes dynamically loaded instructions and resources. In `.claude-plugin/marketplace.json`, metadata.version 1.0.0 identifies the marketplace. The plugins array lists four document skills, twelve example skills and separate claude-api, academy-guide and discernment-nudge entries. All 19 paths resolve. `template/SKILL.md` is scaffolding. No release version for every skill is inferred.

**Shared infrastructure and dependencies.** ANTH-014 (Creating a skill, Progressive Disclosure) describes metadata for initial selection, the body on trigger and supporting material on demand. Its size guidance is a design target. Actual host loading and token use are unverified. Each purpose below summarizes a descriptor trigger. A catalog listing does not install a skill. Reading a reference, running a helper, opening generated HTML and contacting a service are different operations. No common package hook or universal runtime established. The implementation register uses paths relative to the indicated skill directory unless stated otherwise.

**Licensing evidence.** Each analyzed directory except ANTH-007 has a local `LICENSE.txt` bearing Apache 2.0, including the four document skills. For redistribution see §§2–4 and 6 of those texts for grants, license copies, modified-file notices, preservation of applicable attribution and NOTICE material and trademark limits. No package-wide grant or local ANTH-007 license established. Root `THIRD_PARTY_NOTICES.md` includes BSD two-clause conditions for imageio and imageio-ffmpeg. ANTH-004 includes separate font terms, for example `canvas-fonts/ArsenalSC-OFL.txt` (SIL OFL 1.1). Check asset-specific notices, name restrictions and redistribution conditions separately. These findings do not establish rights to external services, branding or every downloaded dependency.

**Implementation register · static observations**

- **B1 · ANTH-008, ANTH-013, ANTH-019.** Each contains Python `scripts/office/validate.py` and `scripts/office/soffice.py`. Validation is separate from conversion. The Word wrapper's fallback can compile a shared library with gcc and set LD_PRELOAD for socket restrictions. That Unix branch has no demonstrated native Windows equivalent. Word and slide verification uses LibreOffice and Poppler to write previews. ANTH-008 Verify the output also shows zip deletion of directory entries. Its `scripts/accept_changes.py` creates a macro in a /tmp profile and invokes LibreOffice. `scripts/comment.py` updates package XML. Work on copies is a supervision consideration, not evidence of automatic backups.
- **B2 · ANTH-005.** Under `shared/`, `latency-optimization/latency_probe.py` resolves endpoint and credentials for measurements. `preserved-thinking-migration/drop_block_probe.py` (post_with_retries) can transmit authenticated requests repeatedly. `preserved-thinking-migration/prefix_diff.py` compares request prefixes locally. `user-profiles/profile_check.py` (run mode) launches a supplied command with monitoring environment changes and distinguishes installation traffic. These specialized routes can expose data or spend API quota. They are not prerequisites for reading SDK guidance.
- **B3 · ANTH-011.** `scripts/requirements.txt` specifies anthropic >=0.39.0 and mcp >=1.1.0 for the Python evaluator. `scripts/connections.py` supports local stdio process transport or remote SSE and streamable HTTP with headers. `scripts/evaluation.py` calls client.messages.create, exchanges tool results and can write a report. Local server transport does not make model grading local. Credentials, payload consent and billable calls require separate review.
- **B4 · ANTH-012.** Under `scripts/`, `check_fillable_fields.py` and `extract_form_field_info.py` inspect fields. `fill_fillable_fields.py` writes results. For noninteractive forms `convert_pdf_to_images.py`, `create_validation_image.py`, `check_bounding_boxes.py` and `fill_pdf_form_with_annotations.py` support positional checks and PDF output. See FORMS.md branches. pypdf and raster tools serve different steps. File generation is separate from inspection.
- **B5 · ANTH-013.** Under `scripts/`, `slide_text.py` extracts slide content, `thumbnail.py` produces preview grids, `add_slide.py` writes slide XML and relationships and `clean.py` unlinks unused slide and media files in the unpacked tree. The descriptor's Scripts and QA sections distinguish this cleanup from visual verification.
- **B6 · ANTH-014.** Under `scripts/`, `quick_validate.py` checks descriptor metadata and `package_skill.py` writes a ZIP-format skill archive. `run_eval.py` temporarily writes under .claude/commands, invokes claude -p and attempts removal. `improve_description.py` invokes a model CLI and can log transcripts. `run_loop.py` writes reports and results. `aggregate_benchmark.py` summarizes trials. `eval-viewer/generate_review.py` can bind HTTPServer to loopback and save feedback, with static HTML as another route. CLI access, model charges, local port authority, temporary deletion and retained test data are distinct concerns.
- **B7 · ANTH-017.** `scripts/init-artifact.sh` can globally install pnpm via npm, scaffold Vite and install dependencies. `scripts/bundle-artifact.sh` adds build packages, writes Parcel configuration, removes dist and bundle.html, builds and inlines HTML. Working directory, registry trust and prior outputs matter. Neither global setup nor destructive cleanup is implied by permission to draft UI code.
- **B8 · ANTH-018.** `scripts/with_server.py` (main) launches supplied server strings with shell=True, polls localhost ports, runs the test command and attempts terminate then kill on timeout in finally. Command trust, Windows shell syntax and surviving descendants need separate checks. No server was started.
- **B9 · ANTH-019.** `scripts/recalc.py` creates a temporary LibreOffice profile and macro, invokes a subprocess and replaces the workbook via os.replace after processing cached values. Recalculate distinguishes errors_found from operation failure. A zero exit can include errors and success can include unsupported formulas. Preserve unresolved cells in verification evidence.

**Individual skill analyses**

#### ANTH-001 — academy-guide

`references/anthropic-skills/skills/academy-guide/SKILL.md` · L23 Purpose · L48 Rules · L119 The catalog

**Purpose and trigger (source)** — Guide someone learning a Claude feature, excluding routine task execution.

**Method (source, I)** — Answer first. Match intent as well as topic, recommend only a strong match and use exact permitted URLs. With no readable catalog limit suggestions to the named fallback routes.

**Operations and uncertainty (I / E / H / R)** — R product hubs, H grounded recommendation, E host fetch of external academy.claude.com/assets/data/catalog.json once per conversation when warranted and available. No durable cache established.

**Cycle inference · §5.3, §5.4, §9.2 · All** — A request adds latency and exposes network metadata. Verify relevance and allow omission when access or currency is uncertain.

#### ANTH-002 — algorithmic-art

`references/anthropic-skills/skills/algorithmic-art/SKILL.md` · L15 ALGORITHMIC PHILOSOPHY CREATION · L90 DEDUCING THE CONCEPTUAL SEED · L386 RESOURCES

**Purpose and trigger (source)** — Create interactive generative art.

**Method (source, I)** — Write an algorithmic philosophy, derive a conceptual seed and implement original seeded behavior inside the required viewer structure. Expose controls, explore variations and check repeatability.

**Operations and uncertainty (I / E / H / R)** — R templates/generator_template.js and viewer.html, E browser JavaScript, H iterative rendering. The package viewer head loads external p5.js 1.7.0 from cdnjs and references Google Fonts. A single HTML deliverable may require network access.

**Cycle inference · §2.6, §10.1, §12.1 · W U** — Define reproducible seeds and permitted remote assets. Visual review and repeated rendering cost time. Offline fidelity unknown.

#### ANTH-003 — brand-guidelines

`references/anthropic-skills/skills/brand-guidelines/SKILL.md` · L9 Overview · L15 Brand Guidelines · L60 Technical Details

**Purpose and trigger (source)** — Style an artifact to Anthropic branding.

**Method (source, I)** — Apply the supplied neutral and accent palette and heading/body hierarchy. Prefer Poppins and Lora, falling back to Arial and Georgia. Inspect legibility and consistent color use.

**Operations and uncertainty (I / H / R)** — R palette and typography specifications, H applying styles with an existing artifact editor. No supplied automatic font resolver verified. Font availability affects output.

**Cycle inference · §10.2, §17.1 · W U** — Identify brand owner and available fonts. Short style rules reduce repeated choices but substitutions need human inspection.

#### ANTH-004 — canvas-design

`references/anthropic-skills/skills/canvas-design/SKILL.md` · L15 DESIGN PHILOSOPHY CREATION · L89 DEDUCING THE SUBTLE REFERENCE · L128 MULTI-PAGE OPTION

**Purpose and trigger (source)** — Create original static visual compositions.

**Method (source, I)** — Draft a four-to-six paragraph design philosophy in Markdown, extract a subtle motif, compose a PDF or PNG and refine the existing composition. Additional pages are optional.

**Operations and uncertainty (I / H / R)** — R canvas-fonts assets, H local drawing and export through a suitable rendering environment. No single package renderer identified. See licensing note below on bundled fonts.

**Cycle inference · §2.6, §12.1, §17.1 · W U R** — Establish format and review authority. Iterative export adds compute. A reviewer must assess visual quality and usable text.

#### ANTH-005 — claude-api

`references/anthropic-skills/skills/claude-api/SKILL.md` · L14 Before You Start · L73 Language Detection · L447 Managed Agents (Beta) · L535 Reading Guide

**Purpose and trigger (source)** — Build or change an Anthropic API integration.

**Method (source, I)** — Check provider and task exclusions, identify project language and choose a supported surface. Follow official SDK patterns or the documented HTTP route where applicable. Check signatures against the reading guide and live documentation when needed. Managed workflows depend on task and cost constraints.

**Operations and uncertainty (I / E / H / R)** — R language and shared guides, H implementation with SDK and tests, E optional diagnostics B2 and external API calls. Live use requires credentials or supported identity and may transmit prompts, code or documents. Model availability and pricing unverified.

**Cycle inference · §3.1, §3.2, §4.5, §18.2, §20.3 · All** — Separate design from live calls. Establish data boundaries and cost before any probe. Hosted agent fan-out consumes additional context and requires distinct authority.

#### ANTH-006 — discernment-nudge

`references/anthropic-skills/skills/discernment-nudge/SKILL.md` · L24 Why this exists · L44 When to offer the nudge · L189 Output format

**Purpose and trigger (source)** — Prompt scrutiny of substantive advice, estimates or drafts.

**Method (source, I)** — Complete the answer, then optionally append two or three concrete checks using the prescribed lead-in at most once per conversation. Skip trivial lookups, code to run, simple conversion and other excluded cases. Check each question against the actual claims.

**Operations and uncertainty (I / R)** — R sample prompts, I conversational gating. Needs conversation awareness. No hook, persistent counter or verification service identified.

**Cycle inference · §5.3, §5.4, §16.1 · All** — Additional output may surface hidden assumptions. A question supplies no independent factual evidence. Prior nudges might be lost on handoff.

#### ANTH-007 — doc-coauthoring

`references/anthropic-skills/skills/doc-coauthoring/SKILL.md` · L10 When to Offer This Workflow · L104 Stage 2: Refinement & Structure · L242 Stage 3: Reader Testing · L333 Final Review

**Purpose and trigger (source)** — Coauthor a substantial document.

**Method (source, I)** — Offer the staged workflow and allow freeform work. Gather audience and context, refine sections through selection and edits, then test likely reader questions without author context. Revise blind spots and perform a final read.

**Operations and uncertainty (I / H / R)** — R interview prompts, H fresh-reader testing via host subagent or user-run separate chat. File or artifact editing depends on host. Sharing a draft with another session requires permission. Isolation unknown.

**Cycle inference · §5.4, §9.1, §17.1, §20.3 · All** — Agree on reader, disclosure and draft owner. Repeated passes add tokens. The user-mediated path avoids live delegation but still duplicates content.

#### ANTH-008 — docx

`references/anthropic-skills/skills/docx/SKILL.md` · L19 Creating with docx-js — gotchas · L36 Verify the output · L49 Editing existing documents · L75 Comments

**Purpose and trigger (source)** — Read, create or revise Word files.

**Method (source, I)** — Convert legacy inputs first. Use structured styles and explicit layout for creation, edit underlying XML for existing documents, validate and inspect rendered pages. Comments need range markers to be visible.

**Operations and uncertainty (I / E / H / R)** — R layout rules, E package comment.py and accept_changes.py under scripts plus B1, H document QA. npm docx for creation, Pandoc for extraction and office tools for conversion. Accepting changes alters revision history. Rendering fidelity unknown.

**Cycle inference · §12.1, §17.1, §17.2 · All** — Preserve an original and agree on tracked changes. Rendering costs time but catches page-level defects that structural checks miss.

#### ANTH-009 — frontend-design

`references/anthropic-skills/skills/frontend-design/SKILL.md` · L11 Ground your designs in the subject matter · L15 Design principles · L61 More on writing in design

**Purpose and trigger (source)** — Design or improve a user-facing frontend.

**Method (source, I)** — Derive a distinctive direction from the subject, plan against the brief, focus visual emphasis and review the result critically. Use concrete user language and actionable empty and failure states.

**Operations and uncertainty (I / H / R)** — R design and copy examples, H implement and inspect with the target project's UI tools. No mandatory package build system or objective taste metric established.

**Cycle inference · §2.6, §10.2, §12.1 · W U** — Agree on representative states and design intent. Visual iteration adds review time and needs human judgment.

#### ANTH-010 — internal-comms

`references/anthropic-skills/skills/internal-comms/SKILL.md` · L7 When to use this skill · L17 How to use this skill · L31 Keywords

**Purpose and trigger (source)** — Draft updates, FAQs, newsletters or other internal communications.

**Method (source, I)** — Classify the audience and format, select the matching example and follow its gathering and tone rules. Clarify unsupported formats and check the draft against source material.

**Operations and uncertainty (I / H / R)** — R examples/3p-updates.md, company-newsletter.md, faq-answers.md and general-comms.md. H optional host connector retrieval from Slack or Drive where available. No send action implied. Access scope unknown.

**Cycle inference · §5.4, §6.4, §17.1 · All** — Distinguish internal drafts from execution reports. Narrow date and audience scope to limit tokens and disclosure. Publication needs separate authority.

#### ANTH-011 — mcp-builder

`references/anthropic-skills/skills/mcp-builder/SKILL.md` · L9 Overview · L17 🚀 High-Level Workflow · L209 📚 Documentation Library

**Purpose and trigger (source)** — Design an MCP server for a service.

**Method (source, I)** — Research protocol, SDK and target API, design focused tools and schemas, implement, review and test. Draft ten independent realistic evaluation questions with verifiable answers.

**Operations and uncertainty (I / E / H / R)** — R reference/mcp_best_practices.md and language guides, H SDK implementation and evaluation, E B3 server and grader. Tool calls can reach live data or change it. Service entitlements unknown.

**Cycle inference · §3.2, §3.3, §4.5, §11.2 · W A U** — Define least privilege and test data before any connection. Repeated model and tool calls may cost money. Server activation remains reserved.

#### ANTH-012 — pdf

`references/anthropic-skills/skills/pdf/SKILL.md` · L9 Overview · L13 Quick Start · L309 Next Steps

**Purpose and trigger (source)** — Process PDFs, including forms.

**Method (source, I)** — Choose extraction, creation or manipulation tools by task. For forms consult FORMS.md, detect interactive fields first and branch to field filling or coordinate annotations. Inspect field values or annotated positions.

**Operations and uncertainty (I / E / H / R)** — R FORMS.md and REFERENCE.md, H form verification, E package scripts in B4. Python PDF libraries or command-line tools depend on operation. OCR and coordinate accuracy remain uncertain.

**Cycle inference · §11.2, §12.1, §17.1 · All** — Protect private inputs and retain originals. Rasterization and manual checks scale with pages. Incorrect placement can survive successful file creation.

#### ANTH-013 — pptx

`references/anthropic-skills/skills/pptx/SKILL.md` · L17 Scripts · L69 Editing existing decks and templates · L195 QA (Required) · L269 Dependencies

**Purpose and trigger (source)** — Create, inspect or modify presentations and templates.

**Method (source, I)** — Inspect content and layouts, generate or duplicate slides, maintain order and relationships, then validate and inspect every rendered slide. Regenerate previews after fixes. Fresh reviewer suggested if available.

**Operations and uncertainty (I / E / H / R)** — R design guidance, E B1 and B5, H structural and visual QA. PptxGenJS for generation, python-pptx, Pillow, defusedxml and lxml for helpers. Optional reviewer requires host support. Layout portability unverified.

**Cycle inference · §12.1, §17.1, §20.3 · All** — Authorize deletion separately and define review scope. Repeated conversion is expensive for long decks. Same-agent review remains possible.

#### ANTH-014 — skill-creator

`references/anthropic-skills/skills/skill-creator/SKILL.md` · L45 Creating a skill · L163 Running and evaluating test cases · L333 Description Optimization · L420 Claude.ai-specific instructions

**Purpose and trigger (source)** — Create, revise, benchmark or improve triggering of a skill.

**Method (source, I)** — Capture intent and edge cases, draft concise metadata and procedures, prepare realistic tests, compare outputs against baseline, collect feedback and iterate. Evaluation depth can follow user preference. Optimize triggering separately and validate before packaging.

**Operations and uncertainty (I / E / H / R)** — R agents and schemas, E B6, H evaluation and review. Host subagents support paired trials. Claude.ai-specific instructions describe sequential self-testing with weaker independence and unavailable CLI features.

**Cycle inference · §6.6, §8.3, §11.2, §12.2, §20.3 · All** — Define representative cases and reviewer approval. Repeated trials, grader calls and stored traces increase cost and disclosure. Trigger scores alone do not establish output quality.

#### ANTH-015 — slack-gif-creator

`references/anthropic-skills/skills/slack-gif-creator/SKILL.md` · L11 Slack Requirements · L22 Core Workflow · L214 Optimization Strategies

**Purpose and trigger (source)** — Create an animated GIF for Slack.

**Method (source, I)** — Select emoji or message dimensions, draw frames, set timing and optimize palette. Keep emoji duration short. Check dimensions, frame rate and size against the intended use.

**Operations and uncertainty (I / E / H / R)** — R drawing examples, E package core/gif_builder.py and core/validators.py, H frame optimization. requirements.txt lists Pillow, imageio, imageio-ffmpeg and NumPy. Writes local media. No upload or acceptance test by Slack established.

**Cycle inference · §2.6, §12.1, §18.2 · W U** — Fix output budget and inspect playback. More frames increase memory and output size. Platform acceptance needs separate evidence.

#### ANTH-016 — theme-factory

`references/anthropic-skills/skills/theme-factory/SKILL.md` · L12 Purpose · L19 Usage Instructions · L58 Create your Own Theme

**Purpose and trigger (source)** — Apply a visual theme to an artifact.

**Method (source, I)** — Show the showcase, obtain a selection, read the matching theme and apply its colors and typography consistently. Check contrast. When no theme fits, present a custom one for review before use.

**Operations and uncertainty (I / H / R)** — R theme-showcase.pdf and themes/ files, H application using an available artifact editor. No bundled conversion or contrast engine established.

**Cycle inference · §2.6, §12.1, §17.1 · W U R** — Allocate a human selection turn and confirm fonts. Consistency depends on the renderer and review, especially across exported pages.

#### ANTH-017 — web-artifacts-builder

`references/anthropic-skills/skills/web-artifacts-builder/SKILL.md` · L18 Design & Style Guidelines · L22 Quick Start · L72 Reference

**Purpose and trigger (source)** — Build complex interactive HTML artifacts.

**Method (source, I)** — Initialize the React project, implement the UI, bundle from a root index.html and share the resulting single HTML artifact. Visualization and testing are described as optional.

**Operations and uncertainty (I / E / H / R)** — R stack guidance, E B7 shell scripts, H bundling and optional browser QA. Requires Bash, Node and registry access unless dependencies are present. Build and offline behavior unverified.

**Cycle inference · §4.2, §4.4, §10.1, §12.2 · W U** — Identify a disposable output location and dependency authority. Installation and bundling can dominate small tasks. Optional testing leaves an evidence gap under the baseline.

#### ANTH-018 — webapp-testing

`references/anthropic-skills/skills/webapp-testing/SKILL.md` · L16 Decision Tree: Choosing Your Approach · L35 Example: Using with_server.py · L91 Reference Files

**Purpose and trigger (source)** — Exercise a local web application.

**Method (source, I)** — For static HTML inspect source first. For dynamic pages check server readiness, wait for rendered state, inspect selectors and then interact. Use screenshots or console evidence as needed.

**Operations and uncertainty (I / E / H / R)** — R examples/element_discovery.py and console_logging.py, H browser verification, E external Python Playwright and optional B8. Browser binaries and authorized target required. Port readiness does not prove application health.

**Cycle inference · §4.5, §11.1, §12.1 · W** — Distinguish an existing target from server startup. Agree on captures and test accounts. Browser startup increases latency and process cleanup needs supervision.

#### ANTH-019 — xlsx

`references/anthropic-skills/skills/xlsx/SKILL.md` · L20 Requirements for every output · L30 Recalculate (mandatory whenever the file contains formulas) · L60 Choosing formulas that survive verification

**Purpose and trigger (source)** — Create, edit or analyze spreadsheet deliverables.

**Method (source, I)** — Preserve formulas and separate inputs from results. Recalculate whenever formulas exist. Inspect status and not_computed, investigate inherited or dependent errors and verify cached values rather than relying on exit status.

**Operations and uncertainty (I / E / H / R)** — R financial formatting guidance, H workbook QA, E B9. openpyxl for editing, pandas for bulk operations and optional markitdown for inspection. Source preinstallation claims are unverified.

**Cycle inference · §3.4, §12.2, §17.1 · R A U** — Keep the original and define which engine supplies authoritative values. Recalculation adds time. Unsupported formulas may remain unresolved even on success.

**Package-level findings.** The reusable methods include intent-based routing, staged drafting, reader feedback, structured evaluations and verification at the point of consumption. Artifact-specific mechanics such as OOXML relationships, raster previews and spreadsheet caches require distinct tools. ANTH-002 mentions both separate JS output in its opening and a single HTML artifact in Interactive Artifact Creation. Actual delivery format and offline expectations need clarification. Neither progressive loading nor automated QA establishes measured efficiency.

### 3.4 ECC

**Overview.** Root `references/ecc/`. Everything Claude Code provides agent configurations, rules, commands, hooks and skill material. `.claude-plugin/plugin.json` identifies Affaan Mustafa, declares MIT and lists ./commands and ./skills. No local root license text or plugin version established. Exact notice material for redistribution and terms of optional services remain open.

**Shared infrastructure and dependencies.** README (Manual Installation), plugin manifest and `hooks/hooks.json` describe different configuration surfaces. The snapshot contains 11 skill descriptors, 15 command files, 9 agent profiles and 8 rules. Context files `contexts/dev.md`, `contexts/research.md` and `contexts/review.md` describe working modes. ECC-005, ECC-007 and ECC-011 lack a frontmatter name and description. Directory names provide their identifiers and body headings explain use. Automatic discovery of these three is uncertain. Neither a manual setup example nor a hook configuration proves registration. Direct use of a pattern does not imply every rule runs.

**Implementation register · static observations and documented host routes**

- **C1 · routing.** `commands/plan.md` invokes planner and requires confirmation before code. `commands/tdd.md` invokes tdd-guide. `commands/orchestrate.md` specifies sequential handoffs, optional parallel checks and synthesis. Its bugfix route names explorer, absent as a local agent profile. `rules/agents.md` directs immediate specialist use and parallel Task execution for independent work. These are host instructions. No built-in enforcement of the baseline approval and termination policy was found. Direct `commands/verify.md` and `commands/learn.md` describe work without mandatory delegation. No general single-agent equivalent of the orchestrator was established.
- **C2 · continuity.** In `scripts/hooks/`, `session-start.js` ensures directories, reports recent session paths within seven days, counts learned files and detects the package manager. It does not inject their full contents. `session-end.js` creates a dated template with placeholders or updates the timestamp. `pre-compact.js` appends to compaction-log.txt and marks a recent session if present. Paths derive from `scripts/lib/utils.js` under ~/.claude/sessions and ~/.claude/skills/learned. Daily filenames may combine activity across projects. Bash alternatives under `hooks/memory-persistence/` include session-start.sh, pre-compact.sh and session-end.sh. The supplied JSON points to Node. File existence is not semantic memory.
- **C3 · ECC-004.** The descriptor proposes Stop with `skills/continuous-learning/evaluate-session.sh` (Bash, jq for config, sed and grep). The supplied JSON instead uses SessionEnd with `scripts/hooks/evaluate-session.js`. Both ensure a learned directory, inspect CLAUDE_TRANSCRIPT_PATH and count matching user-message text against a default of ten. Missing transcripts can lead to no evaluation. The qualifying path logs a suggestion and destination. Neither implementation extracts or writes the learned Markdown. The config's auto_approve false and pattern lists do not demonstrate a functioning approval engine. `commands/learn.md` (Process) asks before saving a focused pattern.
- **C4 · ECC-009.** JSON PreToolUse targets Edit or Write. `scripts/hooks/suggest-compact.js` writes a temp counter keyed by CLAUDE_SESSION_ID or parent PID fallback, suggests at COMPACT_THRESHOLD (default 50) and later multiples of 25. `skills/strategic-compact/suggest-compact.sh` uses /tmp/claude-tool-count-$$. A fresh shell PID per invocation could prevent accumulation. Another shell version exists in `hooks/strategic-compact/`. The host performs any actual compaction.
- **C5 · inline controls.** `hooks/hooks.json` PreToolUse includes exit 1 branches for matched dev commands and selected Markdown or text writes, plus reminders for long commands and git push. The dev matcher tests command text. Its tmux message is not proof of session detection. Host blocking behavior is unverified. PostToolUse includes PR information, npx prettier --write on JS/TS edits, npx tsc --noEmit and console diagnostics. Formatter exceptions can be swallowed and type output filtered. Stop inspects Git changes for console logging. npx may retrieve packages. Formatting changes files, and diagnostic snippets can expose source. These are event-specific checks, not a complete verification run.
- **C6 · state and external connections.** `commands/checkpoint.md` describes quick verification, Git stash or commit and .claude/checkpoints.log. `commands/eval.md` and ECC-005 Eval Storage describe definition, history and baseline files. `scripts/setup-package-manager.js` and `scripts/lib/package-manager.js` distinguish detection from preference writes to project or home .claude/package-manager.json. `mcp-configs/mcp-servers.json` includes npx -y launches with GitHub and Firecrawl credential placeholders. Configuration alone grants neither access nor free usage. Selections may fetch code, start processes and transmit data.

**Individual skill analyses**

#### ECC-001 — backend-patterns

`references/ecc/skills/backend-patterns/SKILL.md` · L10 API Design Patterns · L118 Database Patterns · L518 Logging & Monitoring

**Purpose and trigger (source)** — Design backend services, APIs and persistence.

**Method (source, I)** — Choose boundaries among handlers, services and repositories. Use transactions for grouped writes, avoid N+1 queries and consider cache-aside, bounded retries and structured logging. Examples illustrate alternatives rather than a mandatory sequence.

**Operations and uncertainty (I / H / R)** — R TypeScript service and query examples, H implementation checks with project tests and database tools. Redis, JWT and queues are conditional. Writes, cache state and retry safety depend on the deployment. No standalone verifier specified.

**Cycle inference · §3.3, §3.4, §10.2, §11.1 · W A** — Define transaction and failure cases before testing. Extra infrastructure may add service cost. Trace repeated calls to distinguish performance from correctness.

#### ECC-002 — clickhouse-io

`references/ecc/skills/clickhouse-io/SKILL.md` · L10 Overview · L21 Table Design Patterns · L400 Best Practices

**Purpose and trigger (source)** — Design ClickHouse analytics tables and pipelines.

**Method (source, I)** — Choose MergeTree family by aggregation and deduplication needs. Align filtering and ordering, prefer bulk inserts and inspect query performance and table statistics. Views and streaming are options.

**Operations and uncertainty (I / E / H / R)** — R SQL and ETL patterns, H query tuning, E ClickHouse DDL and ingestion through an installed engine or external endpoint. Examples can create tables and write data. No automatic provisioner identified.

**Cycle inference · §3.4, §3.5, §18.2 · R A W** — Approve endpoint, dataset and storage budget. Monitor representative workloads and result correctness. Engine availability, Windows hosting and billed capacity remain open.

#### ECC-003 — coding-standards

`references/ecc/skills/coding-standards/SKILL.md` · L10 Code Quality Principles · L36 TypeScript/JavaScript Standards · L462 Code Smell Detection

**Purpose and trigger (source)** — Write or review maintainable typed code.

**Method (source, I)** — Prioritize readability and simplicity, avoid premature features, insist on immutable updates and explicit errors. Apply naming and API conventions, inspect nesting and organize tests as arrange, act and assert.

**Operations and uncertainty (I / R)** — R TypeScript, React and test examples, I review rules. Project lint or compiler evidence can supplement inspection. No enforcing executable in this skill. Style compliance alone cannot establish correctness.

**Cycle inference · §10.1, §10.2, §14.2 · All** — Identify applicable language and existing conventions. Compact rules may focus review. A reviewer still distinguishes needed changes from unrelated style churn.

#### ECC-004 — continuous-learning

`references/ecc/skills/continuous-learning/SKILL.md` · L10 How It Works · L18 Configuration · L77 Related

**Purpose and trigger (source)** — Identify reusable lessons from substantive sessions.

**Method (source, I)** — Look for recurring corrections, workarounds and debugging or project patterns. Ignore one-off noise. The intended output is reusable learned guidance. Verify a saved file separately from the evaluation signal.

**Operations and uncertainty (I / E / H / R)** — R config.json pattern list, E C3 evaluator and transcript access, H assisted extraction through commands/learn.md. Automatic drafting, approval enforcement and later recall are unproven.

**Cycle inference · §6.4, §9.1, §9.3, §17.2 · All** — Define consent, redaction, retention and project separation for home-directory state. Transcript processing costs time and stale lessons may bias later sessions.

#### ECC-005 — eval-harness

`references/ecc/skills/eval-harness/SKILL.md` · L13 Eval Types · L39 Grader Types · L77 Metrics · L170 Eval Storage

**Purpose and trigger (source)** — Define and assess feature behavior against regressions.

**Method (source, I)** — Specify capability and regression cases before implementation. Select deterministic, model or human graders. Report success within k attempts separately from success across all k. Keep human review for security and compare with baseline.

**Operations and uncertainty (I / H / R)** — R eval and report templates, H ordinary project tests or optional host model assessment. commands/eval.md defines project-local records under .claude/evals/. No general automatic grading runner established.

**Cycle inference · §2.6, §11.2, §12.2 · All** — Choose comparable trials and fixed success criteria. Repetition increases compute and possible model charges. Aggregate success cannot erase a required failing case.

#### ECC-006 — frontend-patterns

`references/ecc/skills/frontend-patterns/SKILL.md` · L10 Component Patterns · L124 Custom Hooks Patterns · L554 Accessibility Patterns

**Purpose and trigger (source)** — Build React interfaces with reusable behavior.

**Method (source, I)** — Favor composition and custom hooks. Select local state or context and reducer by scope, validate forms and handle errors. Consider memoization, splitting or virtualization where appropriate. Check keyboard and focus behavior.

**Operations and uncertainty (I / H / R)** — R component, animation and focus examples, H project rendering and interaction checks. React is intrinsic to examples, optional libraries such as Framer Motion depend on choices. No packaged browser runner here.

**Cycle inference · §3.3, §10.2, §11.1 · W U** — Agree on interaction states and library constraints. Browser checks take time. Example optimizations require measurement and human accessibility review.

#### ECC-007 — project-guidelines-example

`references/ecc/skills/project-guidelines-example/SKILL.md` · L9 When to Use · L220 Testing Requirements · L287 Deployment Workflow · L327 Critical Rules

**Purpose and trigger (source)** — Model repository-specific guidance for an application.

**Method (source, I)** — Document architecture, file layout, patterns, tests and deployment. The example prescribes immutable updates, test-first work, 80% coverage and pre-deployment checks within its sample project. These are example-specific rules.

**Operations and uncertainty (I / E / H / R)** — R project template, H pytest and frontend checks, E demonstrated gcloud run deploy commands upload source and change external services. Cloud credentials and configuration would be needed. No live project inferred.

**Cycle inference · §4.2, §4.4, §11.1, §17.1, §19.1 · W A** — Separate documentation from deployment authority. A detailed project map costs maintenance. Verify environment names and service costs before treating examples as operational.

#### ECC-008 — security-review

`references/ecc/skills/security-review/SKILL.md` · L10 When to Activate · L20 Security Checklist · L485 Resources

**Purpose and trigger (source)** — Review sensitive changes before deployment.

**Method (source, I)** — Check secrets, validation, authorization, query handling, browser protections, dependency exposure and applicable domain risks. Exercise negative cases and complete the pre-deployment checklist.

**Operations and uncertainty (I / E / H / R)** — R control examples, H project security tests, E demonstrated npm audit and dependency maintenance commands. Registry queries may disclose dependency metadata. Fix or update commands can alter lockfiles. Specialist review is a separate host route C1.

**Cycle inference · §3.2, §4.5, §11.2, §14.2 · All** — Identify data boundaries and approved remediation scope. Human triage of findings takes time. A clean audit cannot establish application safety.

#### ECC-009 — strategic-compact

`references/ecc/skills/strategic-compact/SKILL.md` · L10 Why Strategic Compaction? · L22 How It Works · L60 Related

**Purpose and trigger (source)** — Choose a logical context compaction boundary.

**Method (source, I)** — Prefer transitions after planning or debugging and avoid interrupting a related implementation sequence. Treat threshold reminders as suggestions. The operator decides whether to compact.

**Operations and uncertainty (I / E / H / R)** — R phase guidance, E C4 counter and host compact operation, H checkpoint decision. No automatic compaction or guaranteed context restoration in the counter.

**Cycle inference · §6.5, §9.2, §9.3, §18.1 · All** — Confirm durable decisions and unresolved tasks first. Counting tool calls is an imperfect proxy for tokens. Reduced context may require costly reconstruction.

#### ECC-010 — tdd-workflow

`references/ecc/skills/tdd-workflow/SKILL.md` · L18 Core Principles · L49 TDD Workflow Steps · L291 Test Coverage Verification

**Purpose and trigger (source)** — Implement a feature, fix or refactor with test-first feedback.

**Method (source, I)** — Write user journeys and cases, observe failures, implement to pass, rerun and refactor. Check the stated 80% minimum and unit, integration and end-to-end behavior. Mock examples are conditional.

**Operations and uncertainty (I / E / H / R)** — R test and mock examples, H ordinary runner and coverage reports, E optional Playwright browser or tdd-guide host route via commands/tdd.md. Fixtures, browser binaries and metric configuration are project-dependent.

**Cycle inference · §7.4, §11.1, §11.2, §12.2 · All** — Define synthetic data, denominator and full-suite expectations. Browser runs and repeated suites add latency. The agent wrapper requires explicit delegation authority.

#### ECC-011 — verification-loop

`references/ecc/skills/verification-loop/SKILL.md` · L5 When to Use · L13 Verification Phases · L82 Output Format · L104 Continuous Mode

**Purpose and trigger (source)** — Verify significant changes, refactors and PR readiness.

**Method (source, I)** — Build first and stop on failure. Check types, lint, tests, security and diff. Report phase status, issues and readiness. Continuous mode proposes review every 15 minutes or after major changes.

**Operations and uncertainty (I / H / R)** — R report format, H ordinary project commands and Git inspection. commands/verify.md distinguishes quick build/types, full, pre-commit and pre-PR modes. Printed head/tail samples may omit failures. No background scheduler established.

**Cycle inference · §6.4, §11.1, §12.1, §12.2 · All** — Map checks to approved criteria and retain exit evidence and complete diagnostics. Frequent suites add time. A quick check does not establish full readiness.

**Package-level findings.** The declared automation ranges from guidance to filesystem writes. Session and compaction markers support discovery, while meaningful handoffs still need authored content. The verification descriptor's Phase 5 grep examples can print matching secret-bearing lines. The Phase 4 coverage target is 80%, a source target only. C5's write matcher may cover the project eval Markdown in C6 depending on host and tool. No observed block or completed learning cycle is claimed.

### 3.5 Matt Pocock Skills

**Overview.** Root `references/matt-pocock-skills/`. The README and `.claude-plugin/plugin.json` describe engineering, interview and productivity workflows. Version 1.3.2 appears in that manifest, `.claude-plugin/marketplace.json` and `package.json`. The local `LICENSE` is MIT, copyright 2026 Matt Pocock, requiring retention of the copyright and permission notices in copies or substantial portions and disclaiming warranty. MATT-010 frontmatter and `skills/engineering/pr/CREDITS.md` attribute substantial visual guidance to Dex Horthy's show-me. Attribution is local evidence. Upstream reuse terms and third-party tools were not independently verified.

**Shared infrastructure and dependencies.** The inventory covers 20 engineering, 9 in-progress, 3 miscellaneous and 7 productivity descriptors. The plugin's skills array includes exactly engineering and productivity (27). `skills/in-progress/README.md` describes changeable beta skills outside the plugin and direct installation via npx. `skills/misc/README.md` describes rarely used tools. `skills/deprecated/README.md` contains no active entries. An install command could retrieve packages and write outside a project. Inventory presence alone establishes neither installation nor invocation.

Under `.agents/invocation.md`, explicit means the human names the skill. Model-eligible means either the human or the model can select it. These are the intended Claude Code frontmatter policies, not verified host behavior. Of 39 descriptors, 24 set disable-model-invocation true and 15 omit it. In 38 adjacent `agents/openai.yaml` files, explicit entries set policy.allow_implicit_invocation false and the remaining entries omit that restriction. MATT-026 alone lacks the companion file. Codex enforcement for it is unknown. Within the 27 manifest entries, 16 are explicit and 11 model-eligible. Each trigger below includes this declared mode. Host Skill calls load procedures. Delegation requires a separate worker facility.

**How to read the records.** The method paragraph is the source prescription. The operations paragraph identifies mechanisms and limits. Unless the register identifies a technical check, questions, waiting, redaction, stopping, selective reading and completion depend on participants following instructions. Direct file operations need ordinary read/write rights. External trackers require authenticated network access and appropriate scopes. Ordinary tools may be available locally but no installation, free entitlement or runtime outcome is assumed. Actor names in the cycle paragraphs are inferred correspondences only. Paths in the register are package-relative. Short companion names within records are relative to their named skill.

**Implementation register · static evidence**

- **M1 · project setup and tracking.** Under `skills/engineering/setup-matt-pocock-skills/`, `issue-tracker-local.md` describes .scratch/<feature-slug>/spec.md and numbered issues, status edits and map claims. `issue-tracker-github.md` and `issue-tracker-gitlab.md` prescribe gh or glab calls for issues, comments and relationships. `triage-labels.md` maps state names. `domain.md` permits missing domain files and selects relevant glossaries and ADRs. The setup descriptor (Explore through Write) may offer git mv of a verified legacy glossary, initialize Git, add origin and create missing remote labels. These are procedures, with no transactional writer or lock demonstrated. The ADR `.agents/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md` names MATT-016, MATT-017 and MATT-018 as hard dependencies on configuration. MATT-002 and MATT-007 also explicitly direct users to setup when the tracker is unknown.
- **M2 · human reproduction.** `skills/engineering/diagnosing-bugs/scripts/hitl-loop.template.sh` uses Bash step and capture prompts, stores typed answers in variables and prints them. Its sample asks the human to sign in and exercise an export. It neither automates the browser nor performs the descriptor's redaction. The operator must prevent sensitive text from entering the transcript.
- **M3 · onboarding.** `skills/engineering/wizard/template.sh` provides open_url, ask_secret, write_env, set_secret, set_var and finish. It can open a browser including via wslview or explorer.exe, hide typed input, filter and rewrite an environment file via a temporary file and invoke authenticated gh to set repository secrets or variables. New-file umask 077 does not validate existing permissions. Skips can be reported. Stripe test keys are an example stage. An operator running a generated script could transmit secrets. This requires a compatible Bash environment, tools, destination checks and human control.
- **M4 · import checks.** `skills/in-progress/setup-ts-deep-modules/dependency-cruiser.config.cjs` defines error rules for app and cross-package access, tests-through-entrypoints, private tests and no-circular. Root files are public, package subfolders private to other callers. The circular rule filters type-only paths. tsPreCompilationDeps and tsconfig.json affect resolution. Additional layering is commented out. The external analyzer must run on the intended files and its failure must gate the build. The required pass/fail/pass exercise in MATT-025 §6 is a test plan with no observed result.
- **M5 · Git restriction.** `skills/misc/git-guardrails-claude-code/scripts/block-dangerous-git.sh` takes stdin, extracts tool_input.command with jq and scans text via grep -qE for selected push, reset, clean, branch deletion and checkout/restore patterns. A match echoes the command to stderr and exits 2. Unmatched text exits 0. This is a text matcher, not a repository permission boundary. Missing parsing utilities and incomplete command coverage can undermine it. Host registration and honoring exit codes are separate requirements.
- **M6 · path resolution.** MATT-022 Procedures directs reading ../retro, ../to-spec, ../to-tickets and ../implement-spec descriptors. Relative to skills/in-progress/ea these paths are absent in this checkout. The corresponding skills are under skills/engineering/. A flat installation could differ. Direct reading is distinct from a host dispatch of an explicit-only skill. No installed layout or propagation of consent was verified.
- **M7 · maintenance only.** `scripts/list-skills.sh` enumerates descriptors. `scripts/link-skills.sh` is marked developer-only. It guards against a destination symlink into the checkout but can recursively remove an existing non-symlink target before making per-skill links in ~/.claude/skills and ~/.agents/skills. `scripts/check-frontmatter.mjs` uses Node and yaml to parse frontmatter and require name and description. It does not validate workflow compliance. `scripts/sync-plugin-version.mjs` checks versions with --check or rewrites manifest versions. See package.json scripts for Changesets integration. None is required merely to read a skill.

**Individual skill analyses**

#### MATT-001 — ask-matt

`references/matt-pocock-skills/skills/engineering/ask-matt/SKILL.md` · L1–97 · L15 The main flow: idea → ship · L36 Context hygiene · L42 On-ramps · L95 Precondition

**Purpose and trigger (source)** — Explicit. Choose a workflow for the current situation.

**Method (source, I)** — Read the relevant descriptor before advising. Route by uncertainty, workspace and session size. Distinguish a runnable design question from missing knowledge. Recommend a next step and reconsider context only at phase boundaries.

**Operations and uncertainty (I / R)** — R PHASE-BOUNDARIES.md lists continue, clear, handoff, delegate and compact. I selection does not launch anything. Actual context operations depend on the host.

**Cycle inference · §5.6, §7.1, §9.2 · All** — Planner and developer decide the transition. A smaller next prompt may lose evidence. Confirm what survives the transition.

#### MATT-002 — code-review

`references/matt-pocock-skills/skills/engineering/code-review/SKILL.md` · L1–89 · L17 1. Pin the fixed point · L34 3. Identify the standards sources · L58 4. Spawn both sub-agents in parallel · L76 5. Aggregate

**Purpose and trigger (source)** — Model-eligible. Review a change against standards and intent.

**Method (source, I)** — Ask for a fixed point if absent, verify it resolves and the diff is nonempty. Include untracked files. Locate a spec or ask, skip its axis with disclosure if absent. Repository standards override heuristic smells. Keep reports separate with counts and worst issues.

**Operations and uncertainty (I / E / H / R)** — R smell catalogue, E Git merge-base diff, log and file listing, H parallel host reviewers for available axes. Tracker reads may need credentials. No automatic repair or independence guarantee.

**Cycle inference · §12.2, §14.1, §14.2, §20.3 · All** — Coder needs a defined range and authorized reviewers. Parallel contexts repeat input. Human judgment separates technical debt from requirements gaps.

#### MATT-003 — codebase-design

`references/matt-pocock-skills/skills/engineering/codebase-design/SKILL.md` · L1–114 · L10 Glossary · L60 Principles · L111 Going deeper

**Purpose and trigger (source)** — Model-eligible. Design a small public interface over substantial behavior.

**Method (source, I)** — Include invariants and ordering in the caller contract. Evaluate depth by what is hidden and what complexity would return if the module disappeared. Accept dependencies, return results and test public seams. Consider competing interfaces when requested.

**Operations and uncertainty (I / H / R)** — R DEEPENING.md and DESIGN-IT-TWICE.md. I vocabulary and design reasoning, H optional competing designs using parallel host agents. No quantitative depth test supplied.

**Cycle inference · §3.3, §10.2, §11.2 · All** — Planner and coder need named callers and observable outcomes. Alternative designs cost context and require approval if delegated.

#### MATT-004 — diagnosing-bugs

`references/matt-pocock-skills/skills/engineering/diagnosing-bugs/SKILL.md` · L1–138 · L12 Redact · L18 Phase 1: Build a feedback loop · L88 Phase 3: Hypothesise · L114 Phase 5: Fix + regression test · L130 Phase 6: Cleanup

**Purpose and trigger (source)** — Model-eligible. Diagnose a difficult bug or performance regression.

**Method (source, I)** — Build a repeatable failing command before theorizing. Reproduce the reported symptom, minimize, show three to five ranked falsifiable hypotheses, vary one factor per prediction, instrument selectively and test. Add a pre-fix regression at a faithful seam or document its absence. Rerun the original case and remove probes.

**Operations and uncertainty (I / E / H)** — H project test, replay or benchmark loop, E optional browser, server or M2 human harness. Redact evidence. Cleanup includes deleting or relocating debug artifacts. A sample harness proves no reproduction.

**Cycle inference · §11.2, §13.1, §13.2 · All** — Coder presents predictions to the developer. Repetitions and logs consume time. Preserve the approval boundary for servers, deletion and long runs.

#### MATT-005 — domain-modeling

`references/matt-pocock-skills/skills/engineering/domain-modeling/SKILL.md` · L1–78 · L10 File structure · L42 During the session · L70 Offer ADRs sparingly

**Purpose and trigger (source)** — Model-eligible. Resolve domain language while discussing code.

**Method (source, I)** — Challenge vague nouns against scenarios and implementation. Keep implementation details out of definitions. Write settled terms inline, creating glossary files lazily. Offer an ADR only for a costly reversal, surprising choice and genuine trade-off together.

**Operations and uncertainty (I / H / R)** — R GLOSSARY-FORMAT.md and ADR-FORMAT.md, H repository cross-check and ordinary persistent edits. GLOSSARY-MAP.md routes multiple contexts. No consistency checker identified.

**Cycle inference · §2.3, §3.6, §16.2, §17.2 · All** — Developer settles meaning with planner or coder. Shared terms can shorten prompts but require ownership and maintenance as code changes.

#### MATT-006 — grill-with-docs

`references/matt-pocock-skills/skills/engineering/grill-with-docs/SKILL.md` · L1–7

**Purpose and trigger (source)** — Explicit. Interview while recording terminology and decisions.

**Method (source, I)** — Compose grilling with domain modeling. The called procedures supply question rounds, confirmation and selective glossary or ADR updates. This wrapper gives no separate completion test.

**Operations and uncertainty (I / E / H)** — E host Skill calls, H combined dialogue and repository edits through MATT-034 and MATT-005. Availability of both procedures and write scope are prerequisites.

**Cycle inference · §2.1, §2.3, §16.2 · All** — Planner and developer need agreement on decision ownership. Live edits add time and may persist tentative information unless settlement is clear.

#### MATT-007 — implement-spec

`references/matt-pocock-skills/skills/engineering/implement-spec/SKILL.md` · L1–42 · L21 Steps

**Purpose and trigger (source)** — Explicit. Implement a ticketed specification as one integrated change.

**Method (source, I)** — Read the dependency graph, optionally explore, create an integration branch and dispatch fresh implementers for ready tickets. Delegate even debugging. Open a conditional draft PR after the first merge. Check each worktree base, reset if wrong and incorporate the integration tip before reporting. Merge through a separate agent, advance the frontier, review the branch, delegate fixes, resolve tickets or finalize a draft PR and clean up worktrees.

**Operations and uncertainty (I / E / H)** — E host orchestration, Git worktrees, resets, merges and cleanup, H tracker closure and review via M1. Draft PR is conditional. Branch isolation, safe reconciliation and worker termination are not enforced by a supplied scheduler.

**Cycle inference · §4.3, §7.3, §14.1, §20.3 · All** — Developer must decide whether delegation and external changes are authorized. Concurrent work duplicates context, adds integration risk and may incur charges. Human control of remote publication remains essential.

#### MATT-008 — implement

`references/matt-pocock-skills/skills/engineering/implement/SKILL.md` · L1–17

**Purpose and trigger (source)** — Explicit. Implement one scoped assignment from a spec or tickets.

**Method (source, I)** — Fetch a referenced ticket and its spec, state the title and clarify ambiguity. Use TDD where possible, run types and focused tests regularly, then the full suite. Commit before session-wide review and commit fixes afterward.

**Operations and uncertainty (I / E / H)** — H ordinary tests and type checks, E Git commits and host skill invocation. Tracker fetch is conditional. MATT-002 can introduce reviewers even on this route. No explicit full-suite rerun after review fixes specified here.

**Cycle inference · §6.2, §10.3, §11.1, §14.1 · All** — Coder needs a clean scope and commit authority. Focused runs limit feedback time. Review changes may invalidate earlier evidence.

#### MATT-009 — improve-codebase-architecture

`references/matt-pocock-skills/skills/engineering/improve-codebase-architecture/SKILL.md` · L1–71 · L18 1. Explore · L37 2. Present candidates as an HTML report · L62 3. Grilling loop

**Purpose and trigger (source)** — Explicit. Find architectural deepening opportunities.

**Method (source, I)** — Read terminology and ADRs, commission fresh exploration and present candidate problems in a self-contained HTML report before proposing interfaces. Wait for selection, interview and record decisions. Offer an ADR for consequential rejection.

**Operations and uncertainty (I / E / H / R)** — R HTML-REPORT.md, E fresh host explorer, H repository analysis and OS-temp report write and desktop launch (%TEMP% and start on Windows). Optional interface alternatives can fan out again. Candidate quality remains judgment-based.

**Cycle inference · §3.3, §4.7, §14.2, §16.2 · All** — Developer selects a candidate. Broad exploration and HTML add cost. Temporary output outside the project and delegation need authorization.

#### MATT-010 — pr

`references/matt-pocock-skills/skills/engineering/pr/SKILL.md` · L1–170 · L35 Sections · L158 Evidence · L166 Merge Danger

**Purpose and trigger (source)** — Model-eligible. Explain a proposed merge to reviewers.

**Method (source, I)** — Draft Summary, Evidence and Merge Danger. Select the smallest useful visual, compare before and after, favor execution evidence and describe reversibility. Verify the narrative against the change.

**Operations and uncertainty (I / R)** — R visual menu and CREDITS.md, I PR body composition. Test evidence can be supplied by ordinary tools. This descriptor provides no publishing mechanism or automatic proof of the claims.

**Cycle inference · §6.4, §14.1, §16.1 · All** — Coder curates evidence for a human reviewer. Visuals cost output tokens. Distinguish illustrative pseudocode from observed runs and authorize posting separately.

#### MATT-011 — prototype

`references/matt-pocock-skills/skills/engineering/prototype/SKILL.md` · L1–26 · L10 Pick a branch · L19 Rules that apply to both

**Purpose and trigger (source)** — Model-eligible. Answer a design question with disposable code.

**Method (source, I)** — Choose logic or UI and clarify ambiguous requests. Keep state visible, normally in memory, omit production polish and tests. Transfer the validated decision into real code. Capture the prototype on a separate branch and link the verdict from the issue or commit.

**Operations and uncertainty (I / E / H / R)** — R LOGIC.md and UI.md, H project runner and human observation, E branch commit and conditional tracker update. A runnable demonstration is not production verification.

**Cycle inference · §3.5, §10.1, §12.1 · All** — Planner frames one question and developer assesses the demonstration. Bound runtime and branch writes. Interactive servers and project changes require their own authority.

#### MATT-012 — research

`references/matt-pocock-skills/skills/engineering/research/SKILL.md` · L1–12

**Purpose and trigger (source)** — Model-eligible. Investigate a question needing authoritative evidence.

**Method (source, I)** — Prefer official documentation, code, specifications and first-party APIs. Write a single repository Markdown note in the established location with a source for each claim.

**Operations and uncertainty (I / E / H)** — E fresh background host worker, H source retrieval and note creation using local reads or external browsing and APIs. Access, freshness and authentication vary. No automatic citation validation.

**Cycle inference · §3.1, §5.3, §17.1 · All** — Planner scopes uncertainty and developer must authorize the worker and scope its access. Focused sources limit input. Verify disclosure and cost before sending queries.

#### MATT-013 — retro

`references/matt-pocock-skills/skills/engineering/retro/SKILL.md` · L1–44 · L9 Steps · L29 Implementation vs Review · L37 Files

**Purpose and trigger (source)** — Explicit. Review a completed coding session for process improvements.

**Method (source, I)** — Load the writing guidance and primary session evidence. Separate implementation steering from reviewer standards, identify changes and present candidates by severity. The stated endpoint is a proposal list.

**Operations and uncertainty (I / E / H / R)** — R Reference section, H local logs and repository history, E host skill call. Logs may be outside the project and include confidential prompts. No supplied mechanism proves a proposed change works.

**Cycle inference · §6.4, §14.2, §15.2, §17.2 · All** — Developer evaluates proposals with planner and coder. Long session histories cost tokens. Scope log access and distinguish proposed changes from approved edits.

#### MATT-014 — setup-matt-pocock-skills

`references/matt-pocock-skills/skills/engineering/setup-matt-pocock-skills/SKILL.md` · L1–122 · L19 1. Explore · L32 2. Present findings and ask · L65 3. Confirm and edit · L74 4. Write

**Purpose and trigger (source)** — Explicit. Configure engineering workflows in a repository.

**Method (source, I)** — Discover installed skills and conventions, present choices and confirm before editing. Select tracker, conditional triage labels and domain layout. Verify remote reachability where applicable and update one steering block without overwriting adjacent guidance.

**Operations and uncertainty (I / E / H / R)** — R tracker, domain and label seeds, H prompt-led setup, E conditional Git initialization, remote addition and label creation via M1. Existing CLAUDE.md takes precedence, then AGENTS.md. Ask if neither exists. No deterministic installer.

**Cycle inference · §4.2, §4.3, §4.5, §17.1 · All** — Developer owns setup decisions. Discovery may reduce later questions but creates durable rules and possible remote state. Verify access before any change.

#### MATT-015 — tdd

`references/matt-pocock-skills/skills/engineering/tdd/SKILL.md` · L1–39 · L18 Seams: where tests go · L28 Anti-patterns · L35 Rules of the loop

**Purpose and trigger (source)** — Model-eligible. Drive implementation with observable behavior.

**Method (source, I)** — Write down and confirm public seams before testing. Alternate a failing test and minimal passing implementation, one slice at a time. Avoid tautological checks and mock drift. Reserve refactoring for review.

**Operations and uncertainty (I / H / R)** — R mocking.md and tests.md, H ordinary test runner. No package runner or enforcement of red-before-green order. Real dependency behavior limits what mocks establish.

**Cycle inference · §7.2, §10.2, §11.1, §11.2 · All** — Developer agrees boundaries and coder records meaningful failures. Repeated narrow runs add time. Full completion evidence remains distinct.

#### MATT-016 — to-spec

`references/matt-pocock-skills/skills/engineering/to-spec/SKILL.md` · L1–75 · L11 Process · L31 User Stories · L59 Testing Decisions

**Purpose and trigger (source)** — Explicit. Synthesize a settled conversation into a published specification.

**Method (source, I)** — Do not reopen general elicitation. Inspect the repository, prefer existing test seams and check them with the user. Capture problem, solution, stories, implementation and testing decisions and exclusions. Publish with ready-for-agent status.

**Operations and uncertainty (I / H / R)** — R spec template, H project inspection and Markdown or tracker publication via M1. Prototype snippets may preserve precise decisions. No general final publication consent check in the workflow.

**Cycle inference · §2.3, §2.5, §2.6, §5.6 · All** — Planner synthesizes and developer validates intent. A seam check is narrower than approval to publish or execute. Detailed stories add drafting cost.

#### MATT-017 — to-tickets

`references/matt-pocock-skills/skills/engineering/to-tickets/SKILL.md` · L1–105 · L25 3. Draft vertical slices · L42 4. Quiz the user · L58 5. Publish the tickets to the configured tracker · L94 Acceptance criteria

**Purpose and trigger (source)** — Explicit. Decompose a plan or conversation into dependent tickets.

**Method (source, I)** — Gather context and optionally explore. Put preparatory refactoring first, then draft independently demonstrable, single-context vertical slices with acceptance criteria and genuine blockers. For wide mechanical refactors expand, migrate batches and contract after all consumers move. If batches cannot pass alone, use a shared integration branch and final verification ticket. Quiz the user, iterate to approval and publish blockers first. Parent association is optional.

**Operations and uncertainty (I / H / R)** — R ticket template, H ordered file or issue creation via M1. Local files use numbered dependencies. Remote issues can use native links. No supplied graph validator or atomic publication.

**Cycle inference · §2.6, §7.2, §7.3, §7.4 · All** — Planner proposes size and developer approves. More tickets increase tracking effort. Validate missing edges and authority before external writes.

#### MATT-018 — triage

`references/matt-pocock-skills/skills/engineering/triage/SKILL.md` · L1–112 · L24 Roles · L68 Triage a specific issue or PR · L88 Quick state override · L110 Resuming a previous session

**Purpose and trigger (source)** — Explicit. Triage incoming issues and external PRs.

**Method (source, I)** — Inspect history, check for existing solutions and previous rejection, recommend a role, wait for maintainer direction and verify the claim by reproducing the bug or checking out and testing the PR before optional questioning. Apply the outcome with the prescribed disclosure, brief, information request or closure. Preserve rejection reasons where required. A maintainer override skips grilling after confirmation.

**Operations and uncertainty (I / E / H / R)** — R AGENT-BRIEF.md and OUT-OF-SCOPE.md, H reproduction and state transition, E tracker comments, labels and closure via M1. May write .out-of-scope/ and glossary records. No enforced transition engine.

**Cycle inference · §2.1, §13.1, §15.2, §16.2 · All** — Human maintainer decides disposition. Coder reproduction costs time and external submissions are untrusted. Public comments and closure require authority.

#### MATT-019 — wayfinder

`references/matt-pocock-skills/skills/engineering/wayfinder/SKILL.md` · L1–128 · L11 Plan, don't do · L73 Ticket Types · L95 Out of scope · L118 Work through the map

**Purpose and trigger (source)** — Explicit. Map decisions for work spanning sessions.

**Method (source, I)** — Name the destination and separate the map index from ticket detail. Explore breadth first and stop to ask if no map is needed. Otherwise distinguish unresolved detail from exclusions, create issues before links and resolve a named or ready ticket. Comment, close and update pointers. Update or delete invalidated tickets. Notes may extend the map into execution. Default endpoint is a clear route to the destination.

**Operations and uncertainty (I / E / H / R)** — R map and ticket templates, E tracker writes, parallel host research and prescribed research branch push without a PR (L115), H human prototype or questioning routes. Enabling tasks may provision access or move data. No scheduler or cost guard established.

**Cycle inference · §5.6, §7.3, §9.1, §16.1 · All** — Planner and developer separate decisions from delivery. §4.5 excludes agent pushes. Sparse reads may save context but stale links can conceal blockers. Even unattended tasks need bounded authority.

#### MATT-020 — wizard

`references/matt-pocock-skills/skills/engineering/wizard/SKILL.md` · L1–44 · L16 1. Scope the procedure · L33 3. Author the wizard · L39 4. Verify and hand off

**Purpose and trigger (source)** — Model-eligible. Guide a human through manual provisioning.

**Method (source, I)** — Inspect setup sources, confirm stages and values, map each journey and adapt the template. Check Bash syntax, use ShellCheck if available and trace values instead of running interactive setup on the author's behalf. Commit and link repeatable setup where applicable.

**Operations and uncertainty (I / E / H / R)** — R template stages, E M3 Bash and optional GitHub writes, H supervised verification. Source config may contain secrets. Static checks cannot prove platform navigation or credential validity.

**Cycle inference · §4.2, §4.4, §4.5 · All** — Coder prepares and developer operates the wizard. Human time and service eligibility dominate. Confirm secret destinations and zero-cost availability.

#### MATT-021 — claude-handoff

`references/matt-pocock-skills/skills/in-progress/claude-handoff/SKILL.md` · L1–18

**Purpose and trigger (source)** — Explicit. Transfer ongoing work immediately to a fresh Claude agent.

**Method (source, I)** — Write a focused redacted OS-temp summary, reference existing artifacts and suggest relevant skills. Launch a descriptively named background agent in the working directory and leave management to the user.

**Operations and uncertainty (I / E / H)** — E host claude --bg CLI with shell substitution, H file-to-prompt transfer. Needs a compatible shell, authenticated host and outside-project write. Immediate return does not verify continuation or termination.

**Cycle inference · §5.5, §9.3, §20.2, §20.3 · All** — Developer would need to authorize delegation and context disclosure. A live process may outlast reporting and consume additional quota. Different from merely preparing a handoff.

#### MATT-022 — ea

`references/matt-pocock-skills/skills/in-progress/ea/SKILL.md` · L1–55 · L9 Delegate · L19 Procedures · L26 Remember · L49 After friction

**Purpose and trigger (source)** — Explicit. Coordinate delegated work with durable memory.

**Method (source, I)** — Delegate each task to fresh background workers using pointers. Relay outcomes and decisions, offer recurring jobs where supported and persist sourced, dated knowledge in a linked wiki. Update the index, consult pages before briefing, mark superseded claims and delegate occasional consistency checks. Sample about one in five delegated sessions for retrospectives and pursue selected improvements autonomously. Offer environment changes after friction and await acceptance.

**Operations and uncertainty (I / E / H)** — H wiki upkeep and historical checking, E host delegation and conditional scheduling. Use the shared wiki if present or agree on a location. See M6 for sibling path gaps. No scheduler or reliable memory implementation supplied.

**Cycle inference · §5.5, §9.1, §15.2, §20.3 · All** — Developer control is needed for shared records, recurring work and autonomous changes. Summaries may shrink foreground context while repeated workers and retained data increase cost and privacy exposure.

#### MATT-023 — loop-me

`references/matt-pocock-skills/skills/in-progress/loop-me/SKILL.md` · L1–32 · L10 The loop lens · L25 Definition of done · L29 The workspace

**Purpose and trigger (source)** — Explicit. Specify recurring workflows through a stateful interview.

**Method (source, I)** — Learn the user's environment first when notes are thin. Use round-based grilling, name loops and checkpoints only where needed, deferring human checkpoints until a decision brief is ready and maintain one spec per workflow. Finish when an implementer should have no unanswered questions.

**Operations and uncertainty (I / H / R)** — R workflow vocabulary, H dialogue with workspace persistence in NOTES.md and workflows/*.md. Instructions include creating, revising and deleting specs. No execution engine or completeness checker supplied.

**Cycle inference · §2.1, §2.3, §4.9, §16.1 · All** — Planner and developer decide what can recur and which checkpoints require people. Open-ended questioning costs turns. Deletion and later automation are separate decisions.

#### MATT-024 — perfect-docs

`references/matt-pocock-skills/skills/in-progress/perfect-docs/SKILL.md` · L1–66 · L29 The sections · L45 Topic files · L56 Automated checks

**Purpose and trigger (source)** — Model-eligible. Audit a library documentation site against a target structure.

**Method (source, I)** — Provide a short start for each mode. Separate Learn, Guides and Reference, give concepts canonical homes and provide quick starts. Treat gaps as findings. Require checked examples, export coverage, cross-links, valid anchors and redirects. Judge explanatory quality manually.

**Operations and uncertainty (I / H / R)** — R examples.md, learn.md, guides.md, reference.md, links.md and style.md. H compiler and site checks chosen by the project. The package specifies properties rather than delivering a universal checker.

**Cycle inference · §11.2, §12.1, §17.2 · All** — Coder needs an export inventory and URL history. Repeated builds cost time. Human readers assess clarity independently of link success.

#### MATT-025 — setup-ts-deep-modules

`references/matt-pocock-skills/skills/in-progress/setup-ts-deep-modules/SKILL.md` · L1–102 · L13 The shape this enforces · L47 2. Install dependency-cruiser · L79 6. Prove the rules bite · L89 7. Document the convention

**Purpose and trigger (source)** — Explicit. Set up TypeScript package boundaries.

**Method (source, I)** — Detect manager, package root and existing config. Merge rules, add lint to normal checks where possible and scaffold an example. Require clean pass, deliberate forbidden import failure and restored pass. Document the convention and add a steering pointer.

**Operations and uncertainty (I / E / H / R)** — R example layout, E M4 config plus external dependency-cruiser installation, H project lint and deliberate mutation. Writes dependencies, scripts, example and guidance. Absent umbrella command leaves CI inclusion to the user.

**Cycle inference · §3.3, §4.4, §11.2, §12.2 · W A U** — Developer approves new dependency and durable edits. Coder must ensure nonzero module coverage and restore the probe. Extra checks cost time but can expose inert configuration.

#### MATT-026 — software-factory

`references/matt-pocock-skills/skills/in-progress/software-factory/SKILL.md` · L1–98 · L9 Tasks and runs · L26 Services · L54 Start slow · L86 Question every task

**Purpose and trigger (source)** — Explicit. Design an automated software delivery system.

**Method (source, I)** — Model tasks, triggers, runs and disposable runners. Require automated checks, separate automated review and human PR review before accelerating. Throttle new triggers and cap retries before returning to a human. Start slowly, name services or explicitly omit optional observability, define read and write scope, human reentry and duplicate prevention. Check every task and ticket source.

**Operations and uncertainty (I / R)** — R EXAMPLE-TASKS.md, GIT-HOSTS.md, RUNNERS.md, TICKET-TRACKERS.md and OBSERVABILITY-PLATFORMS.md. I design vocabulary only. Remote execution, scheduling and merging are described capabilities of a proposed system. No deployed orchestrator established.

**Cycle inference · §3.3, §4.9, §16.1, §20.3 · W A** — Planner and developer must bound runner rights, concurrency and recurring fees. A complete design does not demonstrate reliable deduplication or affordable execution.

#### MATT-027 — writing-beats

`references/matt-pocock-skills/skills/in-progress/writing-beats/SKILL.md` · L1–67 · L25 Grounding · L56 Ending the journey · L60 Writing rhythm

**Purpose and trigger (source)** — Explicit. Turn raw writing material into a sequence of beats.

**Method (source, I)** — Agree on audience prerequisites and destination file. Offer two or three reachable openings, write only the chosen beat, reread and propose next choices grounded in prior material. End when the journey is complete even if material remains.

**Operations and uncertainty (I / H / R)** — R beat and grounding examples, H iterative Markdown appends through ordinary file tools. Rereading is prescribed. No locking or conflict detection mechanism established.

**Cycle inference · §5.4, §15.1, §17.1 · R U** — Human author chooses each turn. Frequent reads increase token use as the article grows and can reveal concurrent edits.

#### MATT-028 — writing-fragments

`references/matt-pocock-skills/skills/in-progress/writing-fragments/SKILL.md` · L1–79 · L23 What is a fragment · L42 File format · L71 Writing rhythm

**Purpose and trigger (source)** — Explicit. Explore ideas without imposing an article structure.

**Method (source, I)** — Ask once for the path if needed, capture useful fragments from the initial prompt onward under a working title and defer sequencing. Reread before appending and preserve user changes without seeking per-fragment confirmation.

**Operations and uncertainty (I / H / R)** — R fragment examples and file format, H ordinary Markdown persistence. The destination may accumulate raw private material. No separate approval or content filter supplied.

**Cycle inference · §1.2, §9.1, §17.1 · R U** — Human author controls location and later selection. Continuous capture saves discussion state but repeated reads and unfiltered notes raise cost and sensitivity.

#### MATT-029 — writing-shape

`references/matt-pocock-skills/skills/in-progress/writing-shape/SKILL.md` · L1–79 · L19 The loop · L69 Writing rhythm · L73 Out of scope

**Purpose and trigger (source)** — Explicit. Shape source material into an article paragraph by paragraph.

**Method (source, I)** — Read the full input, establish reader knowledge and offer distinct openings. Let the user choose or combine them. Debate form and grounding, reread and append each agreed block to a separate article. The author decides when finished.

**Operations and uncertainty (I / H / R)** — R format arguments and examples, H ordinary file reads and writes. Separation from the input is procedural. No automatic preservation or editorial validation verified.

**Cycle inference · §5.4, §15.2, §17.1 · R U** — Author and planning partner trade repeated turns for local control. Larger drafts increase reread costs. Confirm file identity before appending.

#### MATT-030 — git-guardrails-claude-code

`references/matt-pocock-skills/skills/misc/git-guardrails-claude-code/SKILL.md` · L1–95 · L22 1. Ask scope · L37 3. Add hook to settings · L87 5. Verify

**Purpose and trigger (source)** — Model-eligible. Configure Claude Code protection for consequential Git commands.

**Method (source, I)** — Ask for project or global scope. Copy and make the script executable, merge the Bash PreToolUse rule with existing settings, ask about pattern changes and check a simulated input for a blocked diagnostic and exit 2.

**Operations and uncertainty (I / E / H)** — E M5 shell matcher and host event, H installation and test. Requires Bash, jq, grep and settings access. No sample was executed and host interpretation is unverified.

**Cycle inference · §4.3, §4.5, §16.2 · All** — Developer decides scope. Per-command checks add time. A matching command can be echoed into logs. The human push restriction applies independently of hook coverage.

#### MATT-031 — migrate-to-shoehorn

`references/matt-pocock-skills/skills/misc/migrate-to-shoehorn/SKILL.md` · L1–118 · L26 Migration patterns · L97 When to use each · L105 Workflow

**Purpose and trigger (source)** — Model-eligible. Replace unsafe TypeScript assertions in tests.

**Method (source, I)** — Identify problematic fixtures. Use fromPartial for partial typed data, fromAny for intentionally invalid inputs and fromExact for full values. Restrict to tests, add imports and run a type check.

**Operations and uncertainty (I / E / H / R)** — R migration examples, E npm retrieval of @total-typescript/shoehorn, H project search, edits and compiler checks. The example grep is heuristic. Type success cannot prove mock realism.

**Cycle inference · §3.2, §4.4, §11.2 · W A U** — Coder needs developer dependency approval and representative tests. Bulk edits expand review scope and add maintenance. A test-only usage instruction does not enforce dependency placement.

#### MATT-032 — scaffold-exercises

`references/matt-pocock-skills/skills/misc/scaffold-exercises/SKILL.md` · L1–106 · L17 Exercise variants · L44 Workflow · L65 Moving/renaming exercises

**Purpose and trigger (source)** — Model-eligible. Create course exercise directories from a plan.

**Method (source, I)** — Map sections and numbered variants. Default stubs to explainer, require meaningful readme.md files and main.ts for coded variants. Run the named internal lint, repair errors until passing and commit.

**Operations and uncertainty (I / E / H / R)** — R layout and rename examples, H file scaffolding and lint, E pnpm ai-hero-cli internal lint and Git commit. Requires a compatible course workspace and available CLI. Tool distribution and results unknown.

**Cycle inference · §4.2, §7.1, §12.1 · U R** — Coder needs approved paths and checkpoint scope. Batch scaffolding can multiply file churn. Structural lint cannot assess exercise quality.

#### MATT-033 — grill-me

`references/matt-pocock-skills/skills/productivity/grill-me/SKILL.md` · L1–7

**Purpose and trigger (source)** — Explicit. Stress-test a plan without the documentation wrapper.

**Method (source, I)** — Invoke grilling directly. The delegated procedure owns recommendations, rounds and final confirmation. No standalone record or separate gate is defined here.

**Operations and uncertainty (I / E)** — E host Skill dispatch, I inherited interview. MATT-001 Standalone describes it as stateless. Lookup delegation can arise through MATT-034. No guaranteed transcript retention.

**Cycle inference · §1.2, §2.1, §5.7 · All** — Planner questions and developer decides. Fewer artifact writes may leave a later handoff dependent on conversation history.

#### MATT-034 — grilling

`references/matt-pocock-skills/skills/productivity/grilling/SKILL.md` · L1–30

**Purpose and trigger (source)** — Model-eligible. Reach shared understanding of interdependent decisions.

**Method (source, I)** — Map a decision tree, ask all currently unblocked questions together with numbered recommendations and wait. Recompute after each answer. Delegate environmental facts to a fresh agent. Stop when branches are exhausted and require confirmation before acting.

**Operations and uncertainty (I / E / H / R)** — R question format, H fact-backed interview, E prescribed host subagent for needed lookups. No automatic dependency traversal or confirmation lock established.

**Cycle inference · §2.1, §2.2, §5.7, §20.3 · All** — Planner proposes and developer decides. Wide rounds reduce serial turns but increase cognitive load and possible anchoring. Delegation is conditional on need and baseline authorization.

#### MATT-035 — handoff

`references/matt-pocock-skills/skills/productivity/handoff/SKILL.md` · L1–18

**Purpose and trigger (source)** — Explicit. Prepare a portable summary for a new session.

**Method (source, I)** — Timestamp and focus the summary, redact sensitive details, link existing artifacts and name suggested skills. Warn the next reader to recheck branches, issues and PRs. Save outside the workspace.

**Operations and uncertainty (I / H)** — H ordinary OS-temp file write and later state checks. Names %TEMP% for Windows. No automatic agent launch or delivery. Retention, access protection and freshness unknown.

**Cycle inference · §5.5, §9.1, §9.3 · All** — Coder prepares and developer controls transfer. Pointers reduce duplication but demand reachable evidence. Outside-project writing needs approval and temporary files may disappear.

#### MATT-036 — teach

`references/matt-pocock-skills/skills/productivity/teach/SKILL.md` · L1–142 · L10 Teaching Workspace · L47 Lessons · L71 The Mission · L140 `NOTES.md`

**Purpose and trigger (source)** — Explicit. Teach a topic across sessions in a workspace.

**Method (source, I)** — Clarify mission, curate resources, assess current ability and teach just beyond it using lessons, tasks and feedback. Record progress and preferences. Cite only URLs opened during the session.

**Operations and uncertainty (I / E / H / R)** — R MISSION-FORMAT.md, RESOURCES-FORMAT.md and LEARNING-RECORD-FORMAT.md, H Markdown records and HTML lessons or references, E external resource retrieval and browser interaction as applicable. No automatic mastery assessment.

**Cycle inference · §1.3, §9.1, §15.1, §17.1 · R U** — Human learner supplies goals and evidence of understanding. Browsing and persistent lessons increase time and storage. Confirm workspace and access constraints.

#### MATT-037 — to-questionnaire

`references/matt-pocock-skills/skills/productivity/to-questionnaire/SKILL.md` · L1–54 · L18 Document structure · L38 <Theme heading> · L43 What load is the system expected to handle at launch?

**Purpose and trigger (source)** — Explicit. Collect answers from one external decision holder.

**Method (source, I)** — Ask about the recipient and unresolved facts in separate exchanges. Organize focused questions by theme and priority, allow partial answers, check every requested gap and report the saved path.

**Operations and uncertainty (I / H / R)** — R document template, H local to-questionnaire-<slug>.md creation and coverage check. The user handles distribution. No delivery or response tracking mechanism identified.

**Cycle inference · §2.1, §2.2, §5.4 · All** — Planner helps developer expose unanswered decisions. Asynchronous responses may delay planning. Review disclosure before sharing.

#### MATT-038 — wait-what

`references/matt-pocock-skills/skills/productivity/wait-what/SKILL.md` · L1–7

**Purpose and trigger (source)** — Explicit. Restate an unclear prior message.

**Method (source, I)** — Pause, supply brief context and explain again using simplified technical English and established domain terms. Follow the glossary map where multiple contexts exist.

**Operations and uncertainty (I / R)** — I reformulation, R project GLOSSARY.md and optional GLOSSARY-MAP.md. No supplied language validator or explicit comprehension test. Missing terminology reduces precision.

**Cycle inference · §5.4, §6.4 · All** — Developer signals confusion and the responding actor clarifies. A concise repair adds a turn but understanding still requires feedback.

#### MATT-039 — writing-for-agents

`references/matt-pocock-skills/skills/productivity/writing-for-agents/SKILL.md` · L1–81 · L10 Context pointers · L20 The two loads · L45 Steps and completion criteria · L76 Pruning

**Purpose and trigger (source)** — Model-eligible. Write or revise documents consumed by agents.

**Method (source, I)** — Give pointers explicit retrieval conditions, distinguish standing context cost from human navigation burden and pair steps with completion criteria. Sharpen an unclear finish condition first. Hiding later instructions requires an actual context boundary. Split and prune repeated, stale or ineffective material. Prefer positive targets and qualify necessary prohibitions.

**Operations and uncertainty (I / R)** — R SKILL-MECHANICS.md for skill writing, I editorial procedure. Project files can ground facts. No supplied runtime checks wording effectiveness, actual retrieval or token savings.

**Cycle inference · §8.1, §8.2, §9.2, §17.2 · All** — Planner or coder drafts guidance and developer retains authority. Shorter standing instructions can increase lookup work. Preserve hard permissions and a single authoritative location.

**Package-level findings and explicit workflow links.** A named route is advice unless the cited procedure actually directs a call. The arrows below describe the reference package only. Each identifier resolves to its descriptor above.

| Entry and locator | Relationship and stopping condition |
|---|---|
| MATT-001 L11–40, Precondition | Read the target before recommending a skip. MATT-014 precedes first engineering use. MATT-006 clarifies the idea. A runnable question can detour through MATT-035 → MATT-011 → MATT-035. Small work goes to MATT-008 in context. Larger work goes through MATT-016 → MATT-017, then fresh MATT-008 sessions per ticket or one MATT-007 run. |
| MATT-001 Context hygiene and On-ramps | Keep elicitation through ticket drafting together if possible. Compact at a phase boundary under context pressure. Run MATT-013 before clearing or use logs later. MATT-018 routes incoming work to MATT-008, excluding tickets already generated by MATT-017. After MATT-004 use MATT-013, or explore a missing test seam via MATT-009. |
| MATT-006 L7, MATT-033 L7, MATT-034 closing paragraphs | MATT-033 calls MATT-034. MATT-006 also calls MATT-005. MATT-034 assigns facts to a fresh lookup agent when needed, decisions to the human and requires shared understanding before action. MATT-023 L8 uses the same questioning discipline for workflow specs. |
| MATT-019 Ticket Types and Invocation, MATT-001 On-ramps | MATT-034 and MATT-005 establish the destination. Research uses MATT-012 and blocks a human discussion. Prototype uses MATT-011. A task can unblock a decision. Charting stops after research dispatch. Later sessions work decisions. Normally hand off to MATT-016, with a small-work exception. |
| MATT-007 Steps and MATT-008 L9–17 | MATT-007 directs per-ticket workers to MATT-015, then MATT-002 on the integration branch. MATT-008 uses MATT-015 where possible and MATT-002 after committing. MATT-010 shapes the PR body when appropriate (MATT-001 L32). |
| MATT-009 L13 and Grilling loop, MATT-015 Seams, MATT-025 L11 | MATT-003 provides vocabulary for MATT-009 and MATT-025 and is conditional for disputed interface shape in MATT-015. Candidate selection in MATT-009 triggers MATT-034 and MATT-005. MATT-015 places refactoring at review. |
| MATT-018 L70–90, MATT-013 L11, MATT-022 Procedures | Triage can call MATT-034 and MATT-005 after verification. MATT-013 loads MATT-039. MATT-022 refers to MATT-013 and to MATT-016 → MATT-017 → MATT-007 through the paths discussed in M6. |

**Limits of the chain.** MATT-019 L25 both points to setup when the tracker is missing and names local Markdown as a fallback. Its local tracking template describes status writes, not remote branch transport. No automatic resolution of these instructions is assumed. MATT-019 can dispatch a worker which loads MATT-012, whose own L6 requests a background worker. Nested execution feasibility and authority are unresolved. MATT-014 makes label setup conditional on triage installation, while MATT-016 and MATT-017 expect label vocabulary. MATT-022's procedure-reading approach does not establish that user-only commands are callable through every host. MATT-027 and MATT-029 accept raw material, with no required upstream invocation of MATT-028 inferred.

### 3.6 Superpowers

**Overview.** Root `references/superpowers/`. README (How it works and installation sections), package.json and .claude-plugin/plugin.json present a development methodology, skill catalog and startup integrations. Package and plugin metadata give 7.1.0. The root LICENSE is MIT, copyright 2025 Jesse Vincent. Copies or substantial portions must preserve the copyright and permission notices. Warranty is disclaimed. This evidence does not establish terms for external runtimes, hosting, agent models or project dependencies.

**Shared infrastructure and dependencies.** The 15 directory names match the descriptor name fields and inventory order. Each descriptor's opening description states its trigger. Subsequent source headings below identify the behavior. S1 describes delivery of startup instructions. The remaining routing, consent, review and completion rules generally depend on the agent and host. No general workflow engine or global technical veto on edits, completion claims or dispatch was identified. Unless otherwise indicated, paths below are relative to this package and companion names in records are relative to the descriptor directory. Technical effects are conditional on invocation and adequate permissions. Nothing in this batch establishes a successful installation, execution or measured outcome.

**Implementation register · static observations**

- **S1 · discovery and startup.** README (Claude Code, Codex App, Codex CLI and Cursor) documents separate marketplace or host setup. `hooks/hooks.json` declares synchronous SessionStart for startup, clear or compact. `hooks/run-hook.cmd` dispatches a shell on Unix or locates Bash on Windows and can exit silently if missing. `hooks/session-start` L32–37 and L110 onward read SUPER-012 and emit JSON for host context, with an error string if reading fails. `.cursor-plugin/plugin.json` points to `hooks/hooks-cursor.json` with sessionStart. These paths can supply text. None inspects every later action for compliance.
- **S1 continued · host differences.** `.codex-plugin/plugin.json` declares ./skills/ and an empty hooks object. `scripts/package-codex-plugin.sh` L42–45 describes omitting hooks and stripping declarations from the portal archive. No Codex startup injection follows from the Claude configuration. `gemini-extension.json` names GEMINI.md, which includes the router and tool reference. `index.js` and package.json route OpenCode to `.opencode/plugins/superpowers.js` (V1 configuration and message transformation, V2 skill.transform and session hooks with child checks). Package pi entries point to `.pi/extensions/superpowers.ts` (session_start, session_compact, context). `.hermes-plugin/__init__.py` registers skill descriptions and pre_llm_call. These are distinct activation mechanisms. Actual availability and invocation priority on installed hosts remain unknown.
- **S2 · optional visual companion.** Under `skills/brainstorming/scripts/`, `start-server.sh` selects project .superpowers/brainstorm/<id> or /tmp/brainstorm-<id>, sets host, idle and foreground/background options and starts Node. It accounts for Windows Git Bash process handling. `server.cjs` defaults to 127.0.0.1, can bind another host, uses a URL access key, serves content and appends events (L515). Startup can write port, token and server-info state (L673–688). `stop-server.sh` checks process identity, attempts termination, can escalate to forced kill and removes temporary session trees under /tmp. Project sessions can remain. Access checks do not authorize port activation or guarantee confidentiality.
- **S3 · diagnostic data.** Under `skills/diagnosing-superpowers/`, `references/session-discovery.md` and `context-safety.md` prescribe bounded inspection of potentially large histories. Case, report, issue and bundle templates and prompts for seven analysts, parallel similar-session searches and sequential scrub and audit workers supply text. They require external host facilities to read logs, run agents or access GitHub. Case material goes under ~/.superpowers/diagnosing-superpowers/<session-id>/. `references/redaction-policy.md` and `templates/bundle-README.md` describe checks. No redaction engine or automatic consent mechanism is implied. A clean reviewer verdict may still miss sensitive material.
- **S4 · shared execution files.** In `skills/subagent-driven-development/scripts/`, Bash helper `sdd-repo` resolves Git from the working directory or caller-selected directory, independently of the plan location. Its --with-commit path requires an existing commit for range-based operations. `sdd-workspace` creates .superpowers/sdd/<plan-basename>/, attempts a create-only ignore file and uses plan-path ownership markers with collision handling and a fallback for filesystems without hard links. This distinguishes plans, not concurrent runs of the same plan. `task-brief` extracts header and task text, rejects missing task headings and can serve a cached brief with a warning when the plan is missing. `review-package` validates revision inputs and nonempty range, then writes commit history, statistics and a contextual diff. Review text and logs may contain proprietary material. The controller must still check omitted closing sections and freshness.
- **S5 · inline evidence.** `skills/executing-plans/scripts/task-start` calls the shared extractor and identifies HEAD as BASE. `scripts/task-done` in that same directory executes the supplied command, redirects combined output to task-N-tests.log, prints five trailing lines and propagates failure without a completion entry. On zero it records the range, command and summary in progress.md, including a no-output case. This is a real conditional write. It cannot tell whether the caller selected the right test, read the full output, compared expectations or covered requirements. Command arguments can persist in the ledger. This helper is specific to SUPER-004.
- **S6 · controller policy.** SUPER-004 L32–47 and SUPER-008 L17–31 prescribe continuous execution. Ask on irreversible or destructive operations, sensitive security actions, external effects normally requiring consent or a plan leaving every route speculative. Otherwise record rulings and continue. Under `skills/subagent-driven-development/references/`, `branch-guard.md`, `preflight.md` and `resuming.md` cover avoiding unauthorized main/master work, reconciling conflicts and using a matching progress ledger to resume unfinished tasks or fix rounds. Neither path treats an approved plan as blanket authority to commit on main. After closing checks and final corrections, both require reporting every ruling with downside and deferred minor items before removing the current plan workspace (SUPER-004 Finish and `final-review.md` Finish). Git history alone cannot recover deleted rationale.
- **S7 · branch disposal.** SUPER-005 L14–27, L43–83 and L203–257 distinguish normal, linked and host-managed workspaces. Before removing an owned worktree, repeat the ordinary status check and separately inspect ignored .superpowers/sdd and .superpowers/brainstorm directories. Preserve never-committed content pending an explicit disposition. No answer leaves it in place. The source forbids committing scratch to rescue it. These are written precautions, not a general backup or proof that every ignored path is covered. Codex App Finishing in `skills/using-superpowers/references/codex-tools.md` describes handing sandbox-blocked operations to the user through native controls.
- **S8 · debugging aid.** `skills/systematic-debugging/find-polluter.sh` loops through candidate tests, runs npm test on each and checks for a contamination artifact. L51 ignores the test exit code. Detection of an artifact and test success are different signals. Requires shell tools and a suitable project script and can repeatedly change test state. `condition-based-waiting-example.ts` illustrates an alternative to fixed sleeps.
- **S9 · evaluation and authoring.** `skills/writing-skills/render-graphs.js` extracts DOT and invokes Graphviz dot through Node to write SVG. `tests/writing-skills/test-render-graphs.sh` checks rendering and missing-tool behavior. `tests/claude-code/run-skill-tests.sh` and `test-helpers.sh` in that directory rely on shell commands and Claude CLI trials. `tests/explicit-skill-requests/run-test.sh` L67 onward invokes a timed CLI with permission prompts bypassed and inspects logged tool order. `tests/claude-code/test-executing-plans-scripts.sh` creates disposable Git state and includes cleanup. None was run. These are package-specific checks with possible credential, model cost, filesystem and permission consequences, distinct from the portable baseline-comparison method.

**Individual skill analyses**

#### SUPER-001 — brainstorming

`references/superpowers/skills/brainstorming/SKILL.md` · L1–355 · L17 First: What Do You Actually Know? · L133 The Conversation · L243 Size the Work · L264 The Written Design · L335 Visual Companion

**Purpose and trigger (source)** — Clarify creative work or behavior changes before building.

**Method (source, I)** — Inspect relevant context first, elicit the purpose one question at a time and separate defaults from user choices. Play back intent, compare approaches and obtain selection and design approval before code, scaffolding or installs. Reassess if scope grows. See the size exceptions below.

**Operations and uncertainty (I / E / H / R)** — R builder-check-prompt.md and visual-companion.md, H repository exploration and design write, E path-specific Git commit, conditional host review and optional S2 server. Offer visuals only when useful, respect refusal and consult the companion instructions before starting an accepted session. No approval lock. Project review can be performed by the author if no subagent tool exists.

**Cycle inference · §1.2, §2.1, §2.6, §5.7 · All** — Planner and developer establish scope. A project check adds another reading and a question round. Even design work may require commit, delegation or port authority.

#### SUPER-002 — diagnosing-superpowers

`references/superpowers/skills/diagnosing-superpowers/SKILL.md` · L1–121 · L8 Overview · L19 Workflow · L87 Hard rules

**Purpose and trigger (source)** — Investigate a reported session failure, cost concern or missing skill activation.

**Method (source, I)** — Obtain an answered problem statement before broad analysis. An already scoped question may be answered first. Verify session identity and alternatives, inspect the relevant segment and dispatch analysts across seven dimensions. Reject uncited findings and check what each path and line proves. Report involvement without asserting a skill defect or prescribing repairs.

**Operations and uncertainty (I / E / H / R)** — R case and report templates, E host transcript access, parallel analysts and optional archive or GitHub operations, H evidence reconciliation and redaction under S3. No general solo triage path established. Read-only source history still produces new artifacts.

**Cycle inference · §6.4, §6.6, §9.3, §18.1 · All** — Developer defines the observable and controls release. Coder needs log authority and privacy boundaries. Large histories and multiple analysts may exceed the cost of the original task.

#### SUPER-003 — dispatching-parallel-agents

`references/superpowers/skills/dispatching-parallel-agents/SKILL.md` · L1–167 · L16 When to Use · L47 The Pattern · L129 When NOT to Use · L161 Verification

**Purpose and trigger (source)** — Investigate simultaneous failures in independent domains.

**Method (source, I)** — Group by independent cause, give each worker a bounded domain, constraints and expected report, dispatch together and integrate after checking summaries, overlapping edits, full tests and spot checks. Avoid parallel work on coupled failures, shared state or problems needing the entire context.

**Operations and uncertainty (I / E / H / R)** — R dispatch example, E concurrent host workers, H project edits and combined test run. Isolation is requested through task scope. No scheduler, exclusive file locks or automatic conflict prevention supplied.

**Cycle inference · §7.3, §11.1, §13.1, §20.3 · All** — Coder must establish independence before asking for temporary workers. Parallelism can reduce waiting while increasing duplicate investigation and integration effort. No prescribed solo equivalent inside this skill.

#### SUPER-004 — executing-plans

`references/superpowers/skills/executing-plans/SKILL.md` · L1–346 · L49 When to Use · L112 Setup · L180 The Task Loop · L251 Final Review · L315 Finish

**Purpose and trigger (source)** — Execute an approved plan inline in the same session.

**Method (source, I)** — Check branch and ledger, preflight the plan, take one brief at a time and compare every expected result. Debug code errors, record minimal plan corrections as rulings and commit by plan. Treat rulings without a reachable spec as provisional. Do not mark complete without the named tests, comparisons and evidence. Run closing checks and whole-branch review before reporting and finishing.

**Operations and uncertainty (I / E / H / R)** — R completion contract and reviewer template, E Bash and Git helpers S4–S5, H ordinary test execution and conditional host review. With dispatch available a fresh final reviewer is required. Without it, perform a separate self-review. One final correction pass uses individual failing tests and full-suite verification without another review. See S6 for deletion and stop rules.

**Cycle inference · §6.2, §7.4, §12.2, §14.1 · All** — Coder retains implementation context. Developer approves the execution method. Long runs risk compaction, lost decisions and stale test evidence. Availability of a tool does not confer permission to delegate.

#### SUPER-005 — finishing-a-development-branch

`references/superpowers/skills/finishing-a-development-branch/SKILL.md` · L1–286 · L14 Never-committed files are not yours to delete · L29 Step 1: Verify Tests · L92 Step 4: Present Options · L123 Step 5: Execute Choice · L203 Step 6: Cleanup Workspace

**Purpose and trigger (source)** — Conclude a development branch after implementation.

**Method (source, I)** — Run the suite before presenting options and stop on failure. Identify linked or detached state, base and uncommitted material. Wait for the user's integration choice. Named branches permit local merge, push plus PR or retention. Detached mode offers a new remote branch plus PR or retention. Explicit discard requires exact typed confirmation.

**Operations and uncertainty (I / E / H / R)** — R menu and cleanup checklist, H tests and worktree inspection, E Git pull, merge, push, branch removal or conditional forge actions. Retest local merge before cleanup. Preserve working state on merged-test failure. PRs retain the worktree and carry deferred items. See S7.

**Cycle inference · §4.3, §4.5, §16.2, §19.2 · All** — Developer owns integration. Local merge can still contact a remote. Test repetition costs time. Baseline prohibits coder pushes and reserves deletion even when a menu offers them.

#### SUPER-006 — receiving-code-review

`references/superpowers/skills/receiving-code-review/SKILL.md` · L1–205 · L14 The Response Pattern · L40 Handling Unclear Feedback · L59 Source-Specific Handling · L100 Implementation Order · L203 GitHub Thread Replies

**Purpose and trigger (source)** — Respond to review feedback before changing code.

**Method (source, I)** — Read the complete feedback, restate or clarify, verify against the repository and evaluate technical merit. Stop to discuss conflicts with prior human decisions. Verify external suggestions against platform and existing behavior. Resolve ambiguity before acting on any items. Check actual usage before adding features. Address blockers before simple and complex changes, test fixes individually and check regressions. Disagree with evidence where warranted.

**Operations and uncertainty (I / E / H / R)** — R response examples, H repository search and tests, E conditional GitHub inline thread replies via gh. Requires authenticated write access for posting. No mechanism validates reviewer authority or automatically adjudicates disputes.

**Cycle inference · §6.2, §14.2, §16.1 · All** — Coder checks technical claims and developer resolves material uncertainty. Targeted checks take time but limit unnecessary changes. Public replies require explicit authority.

#### SUPER-007 — requesting-code-review

`references/superpowers/skills/requesting-code-review/SKILL.md` · L1–69 · L12 When to Request Review · L25 How to Request · L56 Red Flags

**Purpose and trigger (source)** — Request independent review after a major feature or before merging to main.

**Method (source, I)** — Specify implementation, requirements, base and head. Dispatch a general-purpose reviewer. Resolve critical findings immediately and important ones before proceeding. Track minor items and challenge incorrect findings. Earlier reviews when stuck, before refactoring or after difficult fixes are optional. Plan executors own their review schedule.

**Operations and uncertainty (I / E / H / R)** — R code-reviewer.md, E host dispatch and Git range selection, H evidence-based disposition. No generic self-review fallback here. A report does not enforce a merge restriction or establish that the tests ran.

**Cycle inference · §12.2, §14.1, §14.2, §20.3 · All** — Developer authorization and a reliable comparison range are prerequisites. Coder and reviewer consume separate context. Avoid assuming that a host provides independence or that every review is bill-free.

#### SUPER-008 — subagent-driven-development

`references/superpowers/skills/subagent-driven-development/SKILL.md` · L1–344 · L33 When to Use · L101 Setup · L144 Model Selection · L181 The Task Loop · L326 Final Review

**Purpose and trigger (source)** — Coordinate an approved plan with fresh task workers.

**Method (source, I)** — Preflight, record base and issue a file-backed brief with constraints. Use one implementer at a time, then a distinct task reviewer for specification and quality. Handle concerns and blockers, reconcile items invisible in the diff and use bounded fixes. Advance only on a clean review or explicitly adjudicated findings. Finish with whole-branch review.

**Operations and uncertainty (I / E / H / R)** — R implementer-prompt.md, task-reviewer-prompt.md and re-review-prompt.md, E S4 workspace and host worker lifecycle, H tests, commits, review and S6 reporting. Implementers must not delegate. Similar independent edits can be batched into one dispatch. No supplied scheduler enforces serial execution or reviewer isolation.

**Cycle inference · §6.2, §7.3, §14.1, §20.3 · All** — The coding coordinator needs explicit authorization for temporary agents and model choices. Task and review contexts multiply token exposure. Parked findings and corrections made without check-ins need human scrutiny against the approved plan.

#### SUPER-009 — systematic-debugging

`references/superpowers/skills/systematic-debugging/SKILL.md` · L1–283 · L14 The Iron Law · L44 The Four Phases · L214 Red Flags - STOP and Follow Process · L266 When Process Reveals "No Root Cause"

**Purpose and trigger (source)** — Investigate bugs, failed builds or unexpected behavior.

**Method (source, I)** — No repair before root-cause investigation. Read errors, reproduce, inspect recent changes and collect boundary evidence. Compare with working examples, make one falsifiable hypothesis and vary one factor. Establish a failing reproduction before a single fix. Verify the symptom and regressions. After three unsuccessful fixes stop and discuss architecture before another attempt.

**Operations and uncertainty (I / E / H / R)** — R root-cause-tracing.md, defense-in-depth.md and condition-based-waiting.md, H ordinary debugging and regression tests, E optional S8 test isolation utility. Where automation is unavailable the source allows a minimal standalone reproduction. If the cause proves environmental or external, document the investigation and add handling and monitoring. No automatic retry counter.

**Cycle inference · §11.2, §13.1, §13.2 · All** — Coder reports observed causes. Developer reconsiders architectural assumptions at the stop point. Reproduction may be costly or expose secrets in traces. A lack of reproducibility needs explicit disclosure.

#### SUPER-010 — test-driven-development

`references/superpowers/skills/test-driven-development/SKILL.md` · L1–330 · L16 When to Use · L31 The Iron Law · L47 Red-Green-Refactor · L293 Verification Checklist

**Purpose and trigger (source)** — Implement features, behavior changes, refactors and fixes test-first.

**Method (source, I)** — Write a behavior test, observe the intended failure rather than a setup error, implement minimally, confirm green and only then refactor. Require the project suite before completion and name failures even if unrelated. Ask before exceptions for throwaway prototypes, generated code or configuration. The text directs deletion and restart if production code came first.

**Operations and uncertainty (I / H / R)** — R writing-good-tests.md and worked cases, H ordinary project runner and full-suite evidence. No package hook establishes edit order or authorizes deletion. Existing changes and red-test evidence require independent inspection.

**Cycle inference · §10.1, §11.1, §11.2, §12.2 · All** — Coder needs a meaningful observable and existing test command. Repeated suites may dominate execution. Developer retains deletion authority and the baseline requires reporting unrelated defects without expanding scope.

#### SUPER-011 — using-git-worktrees

`references/superpowers/skills/using-git-worktrees/SKILL.md` · L1–190 · L16 Step 0: Detect Existing Isolation · L51 Step 1: Create Isolated Workspace · L124 Step 2: Project Setup · L143 Step 3: Verify Clean Baseline

**Purpose and trigger (source)** — Prepare isolation before feature or plan execution.

**Method (source, I)** — Detect existing isolation, distinguish submodules and retain starting HEAD. Respect stated preference or ask before creating a worktree. Prefer native tools, verify the base and stop on divergence. For manual project-local creation verify ignore status first. Run appropriate setup and baseline tests. Ask whether to investigate or proceed if baseline fails.

**Operations and uncertainty (I / E / H / R)** — R setup examples, E native host workspace or Git worktree, possible ignore-file commit and package retrieval, H baseline verification. Declined creation or sandbox denial can lead to in-place setup. npm, Cargo, pip, Poetry and Go commands are stack-dependent examples.

**Cycle inference · §4.2, §4.3, §4.4, §4.5 · All** — Developer approval for isolation does not cover installations. Coder needs a verified base, path and clean comparison. Build products, disk space and dependency downloads can incur additional cost.

#### SUPER-012 — using-superpowers

`references/superpowers/skills/using-superpowers/SKILL.md` · L1–65 · L18 The Rule · L26 Skill Priority · L52 Platform Adaptation · L63 User Instructions

**Purpose and trigger (source)** — Select skills at conversation start or on a new task.

**Method (source, I)** — Except for agents dispatched to a specific task, consult even weakly plausible skills before replies, questions, file inspection or action. Announce the selected workflow, create todos for checklist items and put process skills before implementation. A misfired selection may be set aside. Explicit user and project instructions outrank skills in the source hierarchy.

**Operations and uncertainty (I / E / H / R)** — R platform mappings, E S1 bootstrap and host skill loading, H context-dependent routing. The source's one-percent trigger is a behavioral heuristic. Bootstrap delivery does not enforce later invocation, applicability judgments or compliance.

**Cycle inference · §4.7, §6.3, §8.2, §9.2 · All** — Planner or coder needs a known instruction hierarchy. Repeated loading and announcements can add overhead even for small tasks. Host-specific availability and explicit developer exceptions matter.

#### SUPER-013 — verification-before-completion

`references/superpowers/skills/verification-before-completion/SKILL.md` · L1–120 · L14 The Iron Law · L22 The Gate Function · L74 Key Patterns · L106 When To Apply

**Purpose and trigger (source)** — Verify before claiming completion, committing or opening a PR.

**Method (source, I)** — Identify the command that proves the claim, run it fresh and completely, read all output, inspect status and failures and report only what follows. Check requirements individually. Verify another agent's claims against actual changes. Regression examples include reversing a fix, observing failure and restoring it.

**Operations and uncertainty (I / H / R)** — R claim and evidence matrix, H ordinary tests, builds, lint and Git inspection. No universal command interceptor supplied. A targeted test cannot prove full requirements coverage. Reversal examples modify work and need safe restoration.

**Cycle inference · §6.4, §11.2, §12.1, §12.2 · All** — Coder supplies evidence for the developer and planner. Fresh runs and complete output cost time and context. Summaries need traceable underlying evidence, particularly after edits.

#### SUPER-014 — writing-plans

`references/superpowers/skills/writing-plans/SKILL.md` · L1–204 · L19 Scope Check · L34 Task Right-Sizing · L70 Global Constraints · L163 Self-Review · L179 Execution Handoff

**Purpose and trigger (source)** — Turn a specification into an implementation plan before touching code.

**Method (source, I)** — Check scope and suggest separate plans for independent subsystems. Map files, specify global constraints and review focus, size each task around an independently testable deliverable and write concrete steps with paths, inputs, commands, expected results and commits. Self-check coverage and ambiguity, repair gaps, save and wait for human review and execution selection.

**Operations and uncertainty (I / H / R)** — R plan header and task template, H repository inspection and Markdown plan persistence in docs/superpowers/plans/ unless redirected. The plan is input to S4, whose extraction depends on structure. Writing a command in the plan does not execute it.

**Cycle inference · §5.6, §7.1, §7.2, §7.4 · All** — Planner prepares and developer approves. Detailed instructions take tokens upfront but can reduce repeated exploration. An already chosen method still requires review. No implicit execution authorization follows from saving.

#### SUPER-015 — writing-skills

`references/superpowers/skills/writing-skills/SKILL.md` · L1–399 · L8 Overview · L163 The Iron Law (Same as TDD) · L184 Testing All Skill Types · L272 RED-GREEN-REFACTOR for Skills · L347 Skill Creation Checklist (TDD Adapted)

**Purpose and trigger (source)** — Develop or revise a reusable skill and evaluate compliance.

**Method (source, I)** — Require TDD understanding. Establish failure without guidance, draft the smallest change addressing it, rerun with guidance and refine against new failure modes. Match trials to skill type. Use three or more combined pressures for discipline cases, application and variation tests for techniques and retrieval checks for references. Compare behavior-shaping wording with a no-guidance control over at least five repetitions and inspect flagged matches by hand. Complete testing before moving to another skill. Document searchable trigger conditions, examples and completion checks. Deployment includes committing and pushing to a configured fork, with contribution optional.

**Operations and uncertainty (I / E / H / R)** — R references/discovery.md, references/testing-skills-with-subagents.md and checks in S9. E host trials, optional graph rendering and Git publication, H controlled comparisons and human inspection. Test scripts are separate from the authoring procedure. No general solo replacement for prescribed worker trials identified.

**Cycle inference · §8.3, §11.2, §15.2, §17.2, §20.3 · All** — Planner and coder need comparable scenarios and a human judge. Repeated models, CLI access and realistic test state can consume quota. Baseline approval, publication and no-push limits remain in effect.

**Workflow and consequential dependencies.** A direct call below is a descriptor instruction. Later stages inherit only the requirements of the branch actually taken. A shared helper or template does not invoke the entire skill that contains it.

| Origin and source locator | Relationship | Subsequent requirements and exits |
|---|---|---|
| SUPER-012 L6–31, L63–65 | Mandatory consultation and conditional routing | Specific-task subagents are exempt from this router. Before plan mode use SUPER-001 unless already brainstormed. Bug work starts with SUPER-009. Requested and plausible skills precede action, with user instructions taking precedence. |
| SUPER-001 L17–50, L243–320 | Conditional gate and direct invocation | Opening text permits immediate clear tasks and obvious-default single-file creations. A change shown whole separately calls for a yes, then test-first work where applicable without a document or plan. Short and full designs normally go to docs/superpowers/specs with a path-specific commit. A project adds the fresh builder check or documented self-check. Approval leads only to SUPER-014. An explicit question opt-out ends this gate. An approved throwaway spike skips the normal process and retaining it reopens approval. The boundary between clear and shown-whole changes remains ambiguous. |
| SUPER-014 L19–42, L54–59, L179–204 and SUPER-008 L33–49 | Recommended split and mandatory execution choice | Recommend separate plans for independent subsystems. Preserve a supplied method but wait for plan confirmation. Otherwise request review and selection of SUPER-008 or SUPER-004. The execution decision diagram directs missing plans or tightly coupled tasks to manual work or more brainstorming. A saved plan is not a dispatch event. |
| SUPER-004 Setup and SUPER-008 Setup | Required prerequisite and shared infrastructure | Both direct SUPER-011 to check or create isolation. Native worktrees can require a fast-forward to the recorded starting point. Manual creation can commit an ignore change. Declining or failing creation can still lead to dependency setup and tests. S4 and a progress ledger apply to both execution paths. |
| SUPER-004 L159–177, L200–249, L251–329 | Direct calls, conditional recovery and alternative review | Load SUPER-010 before task one. Wrong code routes to SUPER-009. Wrong plan steps require documented rulings against the spec. SUPER-013 governs completion. Use SUPER-007's reviewer template at branch scope. Without dispatch, record and disclose self-review. Regrade findings by effect, ledger declined judgments and defer minor findings. After S6 use SUPER-005. |
| SUPER-008 L181–269, L296–330 and references/final-review.md | Mandatory staged dispatch | Task implementer, then one reviewer with both verdicts. Use a task-specific diff file, with Git log and diff redirection as a documented alternative to the Bash review helper. The implementer template conditions TDD evidence on the task. Whole-branch review reuses SUPER-007's template, then one fix worker and one scoped re-review if findings arise. Report residual rulings, clean up and call SUPER-005. |
| SUPER-007 L12–23, SUPER-003 L16–47 | Conditional and optional paths | Standalone review is required for major features and before main merge, recommended in selected earlier cases. No additional per-task dispatch over an executor's own schedule. SUPER-003 supports independent investigations. SUPER-008 L239–240 separately forbids concurrent implementers. |
| SUPER-009 L170–195, SUPER-015 L14–18 | Required test discipline and verification | SUPER-009 points to SUPER-010 for the failing case and SUPER-013 before a success claim. SUPER-015 requires understanding SUPER-010 as background. Its pressure trials introduce host workers independently of the ordinary project test runner. |

**Orchestration and escalation.** SUPER-008 Model Selection scales roles by difficulty and reserves the most capable available model for whole-branch review. L183–240 and references/batching.md prescribe brief paths and minimal returns, a single combined dispatch for small identical changes, no worker-spawned reviewers and bounded waits with child reconciliation. The tool reference `skills/using-superpowers/references/codex-tools.md` L8–24 describes clean forks, follow-up calls, explicit closure under V1 and automatic eviction under V2. It also proposes a machine-level configuration under Model routing on spawns. The Claude Code tool reference in the same directory describes an opt-in extra orchestration agent for a whole plan, relaying both decision lists verbatim. These are host claims and settings advice. Eviction when slots are needed does not demonstrate termination before reporting.

Within `skills/subagent-driven-development/references/`, handling-reports.md separates correctness concerns from observations. Supply missing context, change model, split work or correct the plan on a blocker. cannot-verify.md requires the controller to resolve uncertainty outside the diff. The task reviewer template L75–92 directs reviewers to use existing evidence instead of repeating the suite. fix-loop.md L7–74 defers minors, requires rulings on plan conflicts and caps other repairs at five rounds. Resume the original implementer for rounds one through three where possible. For rounds four and five use a fresh stronger worker. Verify evidence and review just the fix range each round. At the cap record contested or deferrable issues, carry load-bearing corrections into dependent work and escalate if no defensible route remains. No code counter or automatic stop was established.

**Package-level findings.** Early approval, continuous execution and final integration are distinct decisions. The source delegates some trade-offs to the controller and requires later disclosure. Neither a passing command nor the ability to park findings establishes satisfaction of every acceptance criterion. SUPER-002 L25–72 and L87–110 likewise separates investigation from publication. Search GitHub when indicated using generic terms (references/github-issues.md), obtain approval for exact post text, and only build a requested bundle after choosing skeleton, evidence or full scope. Repeat scrub and independent audit until CLEAN. Reconcile evidence and show the log and file list before archive approval. The human still reviews files before sharing. Source transcript preservation does not make that workflow free of writes or external disclosure.

### 3.7 Impeccable

**Overview.** One design router spans web and native work. The canonical Commands table (L36–63) and 21 other non-test SKILL.md files have the same ordered command keys but distinct descriptor texts. Compare the Claude copy at `.claude/skills/impeccable/SKILL.md` L3–6 (invocation flag, argument hint and version) with the inventory copy's broader trigger and launcher instructions. Four tests/oracle descriptors are fixtures. Neither variants nor command playbooks add skills.

**Shared infrastructure and dependencies.** Paths below start at `references/impeccable/`. Playbook names resolve under `skill/reference/` as Markdown. Source template `skill/SKILL.src.md` and `scripts/build.js` around L635 separate host generation and engine packaging from use. See package.json scripts for Bun build/test tooling and scripts/run-tests.mjs for suite selection. Rust sources describe the engine. No suite outcomes inferred. LICENSE (Apache 2.0) requires preservation of applicable notices and marking modifications on redistribution. NOTICE.md identifies separate MIT material, OFL fonts and MPL 2.0 consent rules. Asset rights require individual checks.

**Relevant implementation register**

| Path and anchor | Observed mechanism and boundary |
|---|---|
| skill/scripts/impeccable and .cmd, cli/bin/cli.js download/checksum handling | Shell or Windows launcher and local engine lookup. Node CLI route (Node ≥18.19) can retrieve GitHub release binaries and check digests (skill/scripts/engine-checksums.txt). Cache writes and process launch require separate trust. Windows wrapper presence gives no browser parity guarantee. |
| crates/detect/src/cli.rs, crates/cli/src/shot.rs launch_for_target around L183, crates/browser/src/{acquire,launch_gate}.rs | Source detection can work without rendered pixels. Browser tools or shot need a reachable target and browser access, potentially a new process and screenshot writes under .impeccable/shots or --out. extension/manifest.json permissions include debugger, scripting, tabs, storage, downloads, identity and native messaging on the extension route. |
| crates/live/src/{live_boot,server,live_accept}.rs, live.md, generate.md | Local endpoint, port/token coordination and .impeccable/live/config.json state support selection and polling. Live application work needs a running target with reload support or the static HTML path. Accepted variants can change source. Approval for critique alone grants none of these operations. |
| .agents/hooks.json PostToolUse/Stop, hooks.md, crates/hook/src/hook.rs | Conditional post-edit checks need matching host registration, paths and configuration. They cannot establish compliance with design intent. |
| crates/context/src/telemetry.rs L44–117, generate_image.rs L331–484 | API destination and consent state, environment and user/project opt-outs including DO_NOT_TRACK. Do not presume offline use. Optional image backend checks OPENAI_API_KEY and posts prompts and potentially reference images for generation/edits. Host image generation is another route. Cost, consent and actual transmission unknown. |

**Individual skill analyses**

#### IMP-001 — impeccable

`references/impeccable/.agents/skills/impeccable/SKILL.md` · L1–67 · L17 Setup · L27 Modes · L36 Commands

**Purpose and trigger (source)** — Route UI creation, critique and targeted improvements. Without arguments offer choices, clarify ambiguity and wait (routing.md).

**Method (source, I)** — Load target context once per session. Respect the world-builder update stop and use announced direct PRODUCT.md/DESIGN.md reads after refusal. Match expressive Persuade/Experience or restrained Operate/Read to the task. Preserve binding briefs over generic pattern warnings, retain identity and behavior in refinement and ask about unsupported claims. Redesign may replace DESIGN.md while preserving product truth. Recheck craft-floor.md L7–16 before edits for group spacing, heading separation, 65–75ch measure, 4.5:1 body and 3:1 large text contrast, focus and feedback states. Audit additionally considers touch, RTL and reduced motion.

**Operations and uncertainty (I / E / H / R)** — R command playbooks and native alternatives. H context-guided edits and rendered review. E detector, capture, live service, optional image calls and persistence above. Visual judgment by a model cannot demonstrate runtime accessibility or performance.

**Cycle inference · §2, §10, §12, §14, §16 · W U** — Developer and planner settle intent and visual exceptions. Coder needs scoped edit authority. Static review can stay local to supplied material. Multiple viewports, reviewers and mock iterations increase context, time and supervision.

**Workflow relationships within IMP-001** (Commands table and corresponding named playbooks)

| Entry or condition | Transition and consequential requirements |
|---|---|
| shape before code, craft deprecated alias | shape.md L3–12 confirms brief then enters new-work. For new surfaces missing PRODUCT.md route through init (teach). Refinement can proceed without it. document infers DESIGN.md from code, extract factors tokens/components. Missing files alone do not establish a blank project. |
| new-work-world or new-work-comp | Explore directions or honor approved composition until explicitly relaxed by the user (new-work-comp.md L7–13). Optional visualize.md L3–11 adds three image mocks under .impeccable/mocks and image-tool permissions. |
| critique vs audit | critique.md L3–12 separates model judgment from detector/browser evidence until the first pass finishes. Use isolated agents when available, disclose degraded single context when unavailable or declined, native uses model pass alone. Snapshots persist (crates/context/src/critique_storage.rs L13,397). audit.md L69,148–157 includes possible desktop debugging port and temporary/stored reports. Neither score establishes user acceptance. |
| Specific edits | polish for release, bolder/quieter for intensity, distill for complexity, harden for edge cases and localization, onboard for first use, clarify for copy. animate for purposeful motion, colorize for accents, typeset for fonts, layout for hierarchy, delight for personality, overdrive for experimental effects, adapt for screen changes and optimize for performance. These prescribe targeted changes with source and applicable rendered checks. |
| live or generate | Interactive pick versus named variants without manual picking. generate bypasses init/document. Both can inherit the live endpoint and browser requirements above. |

**Package-level findings.** The brief and craft checks travel as instructions. Inspection, recording and accepting a live change are distinct operations. Human confirmation in the playbooks is procedural, with no general approval interlock established.

### 3.8 UI/UX Pro Max

**Overview.** Seven Claude skill directories under `references/ui-ux-pro-max/.claude/skills/`. Six companion descriptors match cli/assets/skills counterparts by decoded text. The seventh (UIUX-007) has its own generation path. Equality of shipped code, data or generated instructions across hosts is unproven. LICENSE grants MIT rights subject to retaining copyright and permission text, also declared in cli/package.json. Individual dataset provenance, remote media, font and model-output rights remain open.

**Shared infrastructure and dependencies.** Discovery depends on a host reading installed descriptors and matching descriptions or explicit requests. Local script paths below start at the named skill. Companion utilities often resolve *project* inputs and outputs against the working directory even when invoked by absolute script path. Single-agent use is plausible throughout. Host image/capture tools, external accounts, registry access and writes need distinct authorization.

**Relevant implementation register** (package root)

| Source | Mechanism and exposure |
|---|---|
| cli/package.json bin, cli/src/index.ts, commands/init.ts L151–230 and utils/template.ts around L425 (under cli/src) | npm CLI uipro, Node, Commander, prompts and display packages. Detect target, preview via dry run or generate from bundled templates into project or global host locations. May remove legacy files. Legacy ZIP branch attempts GitHub unless offline with bundled fallback. utils/github.ts L45–133 includes optional UI_PRO_MAX_GITHUB_TOKEN. |
| cli/src/commands/update.ts L104–155 and uninstall.ts L68–82 | npm process including Windows shell handling, possible global replacement and recursive skill removal on uninstall. Separate from searches or invocation. |
| UIUX-007 scripts/core.py L19–90,214,531,565 onward, design_system.py L41,603–741 | Domain-specific CSV columns (products, styles, colors, charts, landing, typography, UX and stack data), synonym normalization, lexical BM25 term weighting and evidence thresholds. Case-folded category equality against ui-reasoning.csv guides multi-domain selection. Missing rules fall back to a hero/features/action pattern, minimal or flat styles and generic professional color and clean type moods (L641–667). Language, direction, theme and stack can constrain results. This is ranked retrieval with rules, sensitive to vocabulary and catalog coverage. No measured design quality follows. |
| UIUX-007 scripts/search.py options, design_system.py L1317–1447,1617–1626, preview.py L217,511 | Optional persistence into design-system project directories with MASTER.md and page overrides. Existing master protected by default, force allows replacement. Optional master DTCG JSON/CSS and HTML preview. Opening preview may request Google Fonts. Local lookup does not itself require that request. validate_data.py and src/ui-ux-pro-max/scripts/tests are validation material only. |

**Individual skill analyses**

#### UIUX-001 — banner-design

`references/ui-ux-pro-max/.claude/skills/banner-design/SKILL.md` · L1–145 · L28 Workflow · L97 sizes · L130 rules

**Purpose and trigger (source)** — Produce platform-specific campaign banners.

**Method (source, I)** — Ask about audience, assets and placement, propose directions and compose editable HTML/CSS. Respect supplied branding, a central safe zone, one CTA, at most two fonts and 4.5:1 text contrast. Check crop, fonts, dimensions and weight before iteration.

**Operations and uncertainty (I / E / H / R)** — R size/style tables. H exact-viewport preview and optimization. E host browser PNG capture into assets/banners or optional authorized image generation. CSS visuals need neither generator nor sibling skill. Mark pending capture and return source if unavailable.

**Cycle inference · §2, §10, §12 · W** — Developer selects among variants. Coder needs asset permissions and rendering time per placement.

#### UIUX-002 — brand

`references/ui-ux-pro-max/.claude/skills/brand/SKILL.md` · L1–108 · L23 Paths · L46 Sync · L89 Scripts · L104 Routing

**Purpose and trigger (source)** — Apply voice, identity and asset rules from project guidelines.

**Method (source, I)** — Parse requested action, inspect current guidance, synchronize changed brand decisions and inspect extracted context. Check naming, formats and size separately from visual fidelity.

**Operations and uncertainty (I / E / H / R)** — R templates. H brand validation. E Node scripts/inject-brand-context.cjs and validate-asset.cjs read project material. scripts/sync-brand-to-tokens.cjs L63,331 onward supports dry run or JSON/CSS writes and sibling generator. scripts/extract-colors.cjs final instructions provide palette and ImageMagick guidance, insufficient to establish pixel extraction.

**Cycle inference · §2, §9, §17 · W U** — Planner needs developer-approved identity. Coder must resolve stale token state and review context before model disclosure.

#### UIUX-003 — design-system

`references/ui-ux-pro-max/.claude/skills/design-system/SKILL.md` · L1–248 · L25 Architecture · L79 Spec · L112 Slides · L241 Practices

**Purpose and trigger (source)** — Build shared component and presentation conventions.

**Method (source, I)** — Layer primitives, semantic aliases and component tokens. Specify states and variants, generate styles and check hardcoding. For decks use slide role and position to guide layout and copy.

**Operations and uncertainty (I / E / H / R)** — R component pattern. H compliance review. E scripts/generate-tokens.cjs writes CSS, validate-tokens.cjs scans code. Python search-slides.py and slide_search_core.py rank local guidance, slide-token-validator.py checks markup. fetch-background.py L166 through main returns curated URLs, CSS or search links. Rendering can retrieve third-party images.

**Cycle inference · §3, §10, §12 · W U** — Planner and coder align token scope with developer. Generation and repeat checks add work. Static checks miss rendered defects.

#### UIUX-004 — design

`references/ui-ux-pro-max/.claude/skills/design/SKILL.md` · L1–358 · L26 Routing · L44 Logo · L81 CIP · L189 Icon · L302 Setup

**Purpose and trigger (source)** — Route visual assets including logos, corporate identity, icons, social images, banners and decks.

**Method (source, I)** — Use built-in references by task. Derive a brief and style from domain searches, require white logo backgrounds and inspect requested outputs. Provider aspect ratios are explicitly uncertain (L353 onward).

**Operations and uncertainty (I / E / H / R)** — R art guides. H brief-to-asset workflow. E scripts/logo/{search,generate}.py and icon/generate.py under scripts use local search or credentialed provider calls. scripts/cip/generate.py L46,231–264 can send a logo and prompt to Gemini via google-genai/Pillow. scripts/cip/render-html.py packages results. Alternative providers have separate keys. Windows python spelling differs from shell setup examples.

**Cycle inference · §2, §10, §16, §18 · W U** — Developer controls asset disclosure and spending. Coder may incur retries and persistent image outputs. No free generation established.

#### UIUX-005 — slides

`references/ui-ux-pro-max/.claude/skills/slides/SKILL.md` · L1–44 · L21 create · L31 Knowledge Base · L40 Routing

**Purpose and trigger (source)** — Create strategic HTML presentations.

**Method (source, I)** — Parse the first argument and forward the rest to references/create.md. Use layout, strategy, copy and HTML references. No independent acceptance test specified there.

**Operations and uncertainty (I / E / H / R)** — R templates. H deck rendering with tokens, Chart.js and slide knowledge. E browser JavaScript for charts. references/create.md points back to slides. A terminating automated handoff, data lookup path and library availability remain unclear.

**Cycle inference · §5, §12, §17 · All** — For a presentation only, planner frames narrative and developer checks claims. Rendering and iteration can add setup time.

#### UIUX-006 — ui-styling

`references/ui-ux-pro-max/.claude/skills/ui-styling/SKILL.md` · L1–336 · L33 Stack · L144 Accessibility · L171 Responsive · L215 Utilities

**Purpose and trigger (source)** — Implement accessible components using shadcn and Tailwind patterns.

**Method (source, I)** — Select components and themes, apply focus and keyboard patterns and breakpoint utilities, review existing configuration before replacing it. Framework examples are stack-specific.

**Operations and uncertainty (I / E / H / R)** — R examples. H responsive implementation. E scripts/shadcn_add.py L166,215 spawns package commands with possible registry and code changes. scripts/tailwind_config_gen.py writes configuration with force option. scripts/requirements.txt declares Python 3.10+ standard library for helpers. Target JS tooling still needed.

**Cycle inference · §4, §10, §11, §12 · W** — Coder needs compatible stack and separate install approval. Developer can inspect keyboard and viewport behavior beyond markup.

#### UIUX-007 — ui-ux-pro-max

`references/ui-ux-pro-max/.claude/skills/ui-ux-pro-max/SKILL.md` · L1–245 · L10 Scope · L49 Contract · L75 System · L198 Empty · L243 Delivery

**Purpose and trigger (source)** — Guide visible interfaces, excluding purely backend or infrastructure work.

**Method (source, I)** — Infer product and stack. L16–31 prioritizes keyboard access, 4.5:1 contrast and touch targets, then addresses responsive layout, semantic colors, readable type, reduced motion and inline errors. Require design-system for new projects/pages, narrow bugs to domain then stack, refine empty queries. Use quick-reference for critical/high checks and pro-rules for native delivery including feedback, safe areas, contrast and accessibility.

**Operations and uncertainty (I / E / H / R)** — R rule files and catalogs. H context-specific design selection. E Python 3 standard-library search, optional persistence and preview in register (Windows py -3 fallback). Search neither installs UI packages nor verifies the implemented result.

**Cycle inference · §2, §3, §10, §12, §18 · W U** — Planner and developer interpret recommendations. Coder can limit returned context via focused queries but must reconcile overrides and test actual interactions.

**Explicit relationships and package-level findings**

| Source | Relationship |
|---|---|
| UIUX-002 sync script L63 and generation path | CSS generation calls UIUX-003 tooling. Token writes extend beyond reading brand context. |
| UIUX-004 L26–40,353 onward | Lists UIUX-002, UIUX-003 and UIUX-006 as bundled, UIUX-007 as related. Built-in decks and banners do not establish calls to UIUX-005 or UIUX-001. |
| UIUX-005 create and UIUX-007 design_system.py L1317 | Self-reference in the former and token format correspondence with UIUX-003 in the latter do not demonstrate automated orchestration. |

Guidelines can be read independently. Ranking, pixel export, validation and provider requests have distinct operational prerequisites.

### 3.9 Understand Anything

**Overview.** Ten host skills under `references/understand-anything/understand-anything-plugin/` (base below). Slash names describe host entry points. A graph is a reusable, potentially partial interpretation of a project. “Publish” in a local finalizer means saving a snapshot. UA-009 separately transfers data. Parent LICENSE grants MIT reuse with copyright and permission notice. Parser grammars, external content and service terms require separate checks.

**Shared infrastructure and dependencies.** Parent install.sh and install.ps1 (L25,97,230–262 in PowerShell) cover platform setup including remote Git checkout, host directories, links/configuration and removal paths. Availability of PowerShell setup does not translate POSIX snippets, find/rm, environment assignments or pnpm assumptions to native Windows. Node, compiled workspace packages, Git and sometimes Python are prerequisites by route. Host model dispatch may expose source or summaries to a provider. Local parsing alone establishes no such transfer. Provider locality, model cost and single-agent equivalents for explicit dispatches are unestablished.

**Relevant implementation register**

| Source | Static finding |
|---|---|
| hooks/hooks.json, hooks/post-tool-use-auto-update.mjs L11–49, hooks/update-check.mjs L31–109 | If registered, SessionStart runs stale and version checks. Version helper can fetch GitHub metadata and cache update-check.json. PostToolUse matches Bash/exec, tests commit-like command text and config.autoUpdate, and emits guidance. A match proves neither a successful commit nor graph regeneration. |
| skills/graph-retrieval.md L11–28,56–82, scripts/query-graph.mjs L10–58, scripts/check-core-build.mjs L7–20 | Structural default or domain selection. Missing build can stop execution and lead to pnpm dependency retrieval and core/skill builds. Session requests and bounded result/token options. Treat retrieved text as data. Compare project Git and working tree, omit changed snippets or all snippets if freshness unknown. Legacy .understand-anything takes precedence over .ua (UA-010 L119). |
| packages/core/src/{search,graph-index}.ts SearchEngine/GraphIndex, src/context-builder.ts L102–119, src/graph-cache.ts L8–38 | MiniSearch tokenized weighted fields plus graph neighbors with degree adjustment. Bounded snapshot caching checks file metadata and can reject concurrent changes. Ranking, evidence excerpts and estimated prompt budgets can omit relevant context. Optional packages/mcp/bin/understand-anything-mcp.mjs L320–347,521 exposes graph and snippets to a connected client via stdio. No required cloud inference API established for these lookups. |
| skills/understand/scan-project.mjs L18,222, extract-import-map.mjs in same directory, packages/core/package.json dependencies and src/plugins/tree-sitter-plugin.ts TreeSitterPlugin under packages/core | Git enumeration or walk, language mapping, import resolution, web-tree-sitter/WASM and language grammars including TypeScript, Python and Rust provide structural evidence. Parser errors and unsupported blocks can interrupt extraction (L140–146). Ignore rules, generated files, runtime dispatch and unresolved imports limit completeness. File summaries, domain meaning, architectural groups and teaching order remain model judgments. |
| skills/understand/finalize-full.mjs L12–37, prepare-incremental.mjs, packages/core/src/persistence/publication.ts, UA-010 L121–168,853–916 | Recovery, inventory reconciliation, versioned fingerprints and staged publication. Full finalizer rejects empty completion, invalid graph and fingerprint mismatch. Intermediate state, cache, graph, metadata, failure records and possible worktree archives outlive prompts. Scratch moves and stale trash purge are consequential. Checks do not prove semantic truth. |

**Individual skill analyses**

#### UA-001 — understand-chat

`references/understand-anything/understand-anything-plugin/skills/understand-chat/SKILL.md` · L1–107 · L15 roots · L54 Retrieval · L82 Freshness · L104 Answer

**Purpose and trigger (source)** — Answer repository questions using an existing graph.

**Method (source, I)** — Resolve project and plugin, retrieve narrowly, read evidence and warnings, refine sparse matches and cite files and functions. Qualify stale results.

**Operations and uncertainty (I / E / H / R)** — R shared retrieval guide. E Node query and optional repeat session. H answer grounded in snippets. A missing graph requires a separate producer.

**Cycle inference · §4.7, §9, §18 · All** — Planner or coder can limit initial context. Developer may need source checks for ambiguous matches.

#### UA-002 — understand-dashboard

`references/understand-anything/understand-anything-plugin/skills/understand-dashboard/SKILL.md` · L1–174 · L49 Gate · L120 Viewer · L132 Fallback · L152 Access

**Purpose and trigger (source)** — Explore a graph visually.

**Method (source, I)** — Check for knowledge-graph.json and stop with guidance if absent. Prefer shipped viewer, otherwise build and run Vite. Report tokenized address and how to stop.

**Operations and uncertainty (I / E / H / R)** — R launch examples. E packages/viewer/bin/viewer.mjs L75–86,321–421 binds loopback with port retries, serves data including source access and can spawn browser. H interactive navigation. Fallback pnpm install and npx Vite, background process and update check. Treat URL as sensitive.

**Cycle inference · §4, §9, §16, §18 · All** — Developer controls server lifetime, installs and URL sharing. Coder needs a valid target. Large layouts add browser CPU and memory.

#### UA-003 — understand-diff

`references/understand-anything/understand-anything-plugin/skills/understand-diff/SKILL.md` · L1–63 · L25 Guide · L30 Scope · L52 Investigation

**Purpose and trigger (source)** — Assess change impact for working tree, staged or base comparison.

**Method (source, I)** — Exclude generated analysis artifacts. Inspect actual diff, investigate related nodes and distinguish direct changes, affected layers and risks.

**Operations and uncertainty (I / E / H / R)** — R scope examples. E Git plus query --mode diff --write-overlay writes persistent overlay. H src/diff-analyzer.ts L58 one-hop impact analysis. Indirect runtime effects may escape it.

**Cycle inference · §12, §14 · All** — Coder checks evidence for developer review. Graph scope may narrow reading but add false positives.

#### UA-004 — understand-domain

`references/understand-anything/understand-anything-plugin/skills/understand-domain/SKILL.md` · L1–199 · L84 Graph · L104 Scan · L142 Dispatch · L147 Publication · L193 Dashboard

**Purpose and trigger (source)** — Derive business domains, flows and steps.

**Method (source, I)** — Check project-specific freshness and warn of drift. Derive from existing graph or scan when missing/full. Dispatch domain-analyzer. Preserve curated decisions, flag possible duplicates and locations needing review. Stop on failed apply.

**Operations and uncertainty (I / E / H / R)** — R recovery protocol. E sibling extract-domain-context.py L126–158 and domain-curation.mjs L9–17 (apply/status/recover). H schema and reference checks, candidate merge, three domain JSON files, transaction backups, worktree archive and intermediate deletion. Dashboard follows success.

**Cycle inference · §2, §3, §9, §17 · All** — Planner interprets flows with developer. Coder needs extra agent and storage authority. Domain-only scan may lack the structural file UA-002 checks.

#### UA-005 — understand-explain

`references/understand-anything/understand-anything-plugin/skills/understand-explain/SKILL.md` · L1–53 · L26 Guide · L31 Resolve · L45 Inspect

**Purpose and trigger (source)** — Explain an unfamiliar symbol or component.

**Method (source, I)** — Resolve an exact identifier or match, check cited file and lines, then explain role, layer and relationships against real source.

**Operations and uncertainty (I / E / H / R)** — R retrieval guide. E query --mode explain. H source-backed interpretation. Stale positions and ambiguous names require renewed inspection.

**Cycle inference · §4.7, §9, §17 · All** — Coder or planner may use fewer files. Developer questions can require wider traversal.

#### UA-006 — understand-figma

`references/understand-anything/understand-anything-plugin/skills/understand-figma/SKILL.md` · L1–77 · L11 Prerequisites · L29 Fetch · L41 Analyze · L61 Save

**Purpose and trigger (source)** — Map a Figma URL or file key.

**Method (source, I)** — Check token and build. Parse design tree and tokens, group by page, dispatch design-analyzer in up to five concurrent batches. Warn and continue on batch failure, merge and launch.

**Operations and uncertainty (I / E / H / R)** — R agent brief. L11–17 specifies Node ≥22, pnpm ≥10, stop without token, notify about api.figma.com and keep the token out of artifacts. E sibling figma-scan.mjs L17–51,84–103 uses FIGMA_TOKEN for REST access and can refresh signed thumbnails even on reuse. figma-merge.mjs L28–29 writes graph/meta. H semantic enrichment. L63–69 deletes intermediate contents except manifest then calls UA-002.

**Cycle inference · §2, §9, §16 · W U** — Developer governs private design access and target directory. Agents may receive proprietary details. API limits, link expiry and partial analysis affect repeat use.

#### UA-007 — understand-knowledge

`references/understand-anything/understand-anything-plugin/skills/understand-knowledge/SKILL.md` · L1–146 · L24 Detect · L53 Analyze · L75 Merge · L113 Cleanup

**Purpose and trigger (source)** — Turn a layered Markdown wiki into navigable knowledge.

**Method (source, I)** — Detect format and categories, distinguish explicit wikilinks from inferred entities and claims. Dispatch article-analyzer groups of 10–15 with up to three concurrent. Check merge report and summarize counts.

**Operations and uncertainty (I / E / H / R)** — R metadata pattern. E sibling parse-knowledge-base.py L67–131 and merge-knowledge-graph.py L101–120 onward parse links, normalize aliases and merge batches. H model enrichment and index-derived tour. Writes graph/meta, guards recursive scratch deletion and calls UA-002. Name matching can conflate entities.

**Cycle inference · §9, §17, §18 · R U** — Planner and developer verify provenance. Full article context and parallel calls can be costly.

#### UA-008 — understand-onboard

`references/understand-anything/understand-anything-plugin/skills/understand-onboard/SKILL.md` · L1–50 · L26 Guide · L31 Generate · L42 Expand · L47 Write

**Purpose and trigger (source)** — Prepare a learning path for newcomers.

**Method (source, I)** — Build guide, expand important topics with searches and explain order through architecture, hotspots, map and source citations. Save docs/UA_ONBOARDING.md only on request.

**Operations and uncertainty (I / E / H / R)** — R guide outline. E query --mode onboard and follow-ups. H grounded documentation. Snapshot age limits reliability of saved instructions.

**Cycle inference · §4.7, §9, §17 · All** — Planner frames learning order for developer. Extra queries and maintaining a second artifact add recurring work.

#### UA-009 — understand-publish

`references/understand-anything/understand-anything-plugin/skills/understand-publish/SKILL.md` · L1–41 · L22 Graph · L29 Upload · L39 Result

**Purpose and trigger (source)** — Explicitly share a graph with a workspace or public link.

**Method (source, I)** — Check graph, authenticate via browser code if necessary, distinguish private default, team and public targets. Report view/manage links or plan error. Hosted upload declares Pro or Team requirement.

**Operations and uncertainty (I / E / H / R)** — R flag examples. E sibling publish.mjs L12–18,39–53,114–122,222–264 stores cloud.json credentials, attempts restrictive mode, includes origin URL, branch and commit in a compressed authenticated PUT (L217–234) with selected graphs, meta, overlay, config and lessons. Download path can write local files. H authenticated publication. UA_CLOUD_URL and UA_CLOUD_TOKEN support alternate server and CI. No general source-tree upload here, but artifacts may contain source-derived text.

**Cycle inference · §16, §17, §18 · All** — Developer controls disclosure, visibility, token lifecycle and spending. Login polling adds delay. Self-host costs and Windows credential protection unverified.

#### UA-010 — understand

`references/understand-anything/understand-anything-plugin/skills/understand/SKILL.md` · L1–959 · L51 Preflight · L178 Decision · L263 Scan · L354 Analyze · L765 Review · L853 Save · L906 Errors

**Purpose and trigger (source)** — Build, refresh or review repository understanding.

**Method (source, I)** — Recover prior state. Full on request, absent baseline or policy mismatch. Reconcile changes, exclusions or partial work even at unchanged HEAD where specified. Otherwise offer rebuild, review or stop. Wait for confirmation of .understandignore on full scan only (L244–260). Options L20–28 persist language and auto-update choices in config.json. Batch files, review assembly, infer layers and tour, validate and optionally dispatch LLM reviewer. Report warnings and coverage.

**Operations and uncertainty (I / E / H / R)** — R graph schema L920. E scan, worker cache, fingerprints and finalizers in register. H file analysis with up to five concurrent batches, reviewers and tour agents. Retry dispatch once. Partial publication requires accounted inventory and some success. Invalid inputs halt. Preserve published data on failed review. Successful save leads to UA-002.

**Cycle inference · §3, §4.7, §9, §12, §18 · All** — Developer chooses refresh scope. Planner can consult a map after coder-supervised indexing. Additional agents, builds, archive, cleanup and launch need independent authority. Repeated failures erode incremental savings.

**Workflow relationships and package-level findings**

| Origin | Direct and transitive requirements |
|---|---|
| UA-001 L54, UA-003 L25, UA-005 L26, UA-008 L26 | Shared retrieval contract requires suitable published data and compiled tooling. UA-010 can supply structural data, UA-004 domain data. A query does not implicitly authorize regeneration or model dispatch. |
| UA-004 L195, UA-006 L69, UA-007 L127, UA-010 L899–902 | Direct dashboard instruction inherits UA-002 file gate, server, token, potential browser, version request and conditional dependency installation. UA-010 also prescribes an update check and conditional sharing notice, without calling UA-009. A request to analyze alone does not grant these permissions. |
| UA-009 L22–37 | Independent remote path after graph creation. Shared graph filenames across code, wiki and Figma routes create replacement risk when targeting the same directory. |

Questions, source confirmation and explicit uncertainty can be described in Markdown. Graph generation, freshness filtering, retrieval and visualization depend on distinct executable stages. The automatic transitions here are prescriptions unless a specific helper implements them.

## 4. Capability classification

The index counts records containing each capability, not separate programs. Entries can appear more than once. Detailed evidence is in §3.

| Capability | Count | Analytical identifiers |
|---|---:|---|
| I | 129 | ADDY-001, ADDY-002, ADDY-003, ADDY-004, ADDY-005, ADDY-006, ADDY-007, ADDY-008, ADDY-009, ADDY-010, ADDY-011, ADDY-012, ADDY-013, ADDY-014, ADDY-015, ADDY-016, ADDY-017, ADDY-018, ADDY-019, ADDY-020, ADDY-021, ADDY-022, ADDY-023, ADDY-024, ADDY-025, ADDY-026, KARP-001, ANTH-001, ANTH-002, ANTH-003, ANTH-004, ANTH-005, ANTH-006, ANTH-007, ANTH-008, ANTH-009, ANTH-010, ANTH-011, ANTH-012, ANTH-013, ANTH-014, ANTH-015, ANTH-016, ANTH-017, ANTH-018, ANTH-019, ECC-001, ECC-002, ECC-003, ECC-004, ECC-005, ECC-006, ECC-007, ECC-008, ECC-009, ECC-010, ECC-011, MATT-001, MATT-002, MATT-003, MATT-004, MATT-005, MATT-006, MATT-007, MATT-008, MATT-009, MATT-010, MATT-011, MATT-012, MATT-013, MATT-014, MATT-015, MATT-016, MATT-017, MATT-018, MATT-019, MATT-020, MATT-021, MATT-022, MATT-023, MATT-024, MATT-025, MATT-026, MATT-027, MATT-028, MATT-029, MATT-030, MATT-031, MATT-032, MATT-033, MATT-034, MATT-035, MATT-036, MATT-037, MATT-038, MATT-039, SUPER-001, SUPER-002, SUPER-003, SUPER-004, SUPER-005, SUPER-006, SUPER-007, SUPER-008, SUPER-009, SUPER-010, SUPER-011, SUPER-012, SUPER-013, SUPER-014, SUPER-015, IMP-001, UIUX-001, UIUX-002, UIUX-003, UIUX-004, UIUX-005, UIUX-006, UIUX-007, UA-001, UA-002, UA-003, UA-004, UA-005, UA-006, UA-007, UA-008, UA-009, UA-010 |
| E | 86 | ADDY-001, ADDY-003, ADDY-004, ADDY-006, ADDY-007, ADDY-012, ADDY-014, ADDY-015, ADDY-016, ADDY-018, ADDY-019, ADDY-021, ADDY-022, ADDY-023, ADDY-025, ADDY-026, ANTH-001, ANTH-002, ANTH-005, ANTH-008, ANTH-011, ANTH-012, ANTH-013, ANTH-014, ANTH-015, ANTH-017, ANTH-018, ANTH-019, ECC-002, ECC-004, ECC-007, ECC-008, ECC-009, ECC-010, MATT-002, MATT-004, MATT-006, MATT-007, MATT-008, MATT-009, MATT-011, MATT-012, MATT-013, MATT-014, MATT-018, MATT-019, MATT-020, MATT-021, MATT-022, MATT-025, MATT-030, MATT-031, MATT-032, MATT-033, MATT-034, MATT-036, SUPER-001, SUPER-002, SUPER-003, SUPER-004, SUPER-005, SUPER-006, SUPER-007, SUPER-008, SUPER-009, SUPER-011, SUPER-012, SUPER-015, IMP-001, UIUX-001, UIUX-002, UIUX-003, UIUX-004, UIUX-005, UIUX-006, UIUX-007, UA-001, UA-002, UA-003, UA-004, UA-005, UA-006, UA-007, UA-008, UA-009, UA-010 |
| H | 118 | ADDY-001, ADDY-002, ADDY-003, ADDY-004, ADDY-005, ADDY-006, ADDY-007, ADDY-008, ADDY-009, ADDY-010, ADDY-011, ADDY-012, ADDY-013, ADDY-014, ADDY-016, ADDY-018, ADDY-019, ADDY-020, ADDY-021, ADDY-022, ADDY-023, ADDY-024, ADDY-025, KARP-001, ANTH-001, ANTH-002, ANTH-003, ANTH-004, ANTH-005, ANTH-007, ANTH-008, ANTH-009, ANTH-010, ANTH-011, ANTH-012, ANTH-013, ANTH-014, ANTH-015, ANTH-016, ANTH-017, ANTH-018, ANTH-019, ECC-001, ECC-002, ECC-004, ECC-005, ECC-006, ECC-007, ECC-008, ECC-009, ECC-010, ECC-011, MATT-002, MATT-003, MATT-004, MATT-005, MATT-006, MATT-007, MATT-008, MATT-009, MATT-011, MATT-012, MATT-013, MATT-014, MATT-015, MATT-016, MATT-017, MATT-018, MATT-019, MATT-020, MATT-021, MATT-022, MATT-023, MATT-024, MATT-025, MATT-027, MATT-028, MATT-029, MATT-030, MATT-031, MATT-032, MATT-034, MATT-035, MATT-036, MATT-037, SUPER-001, SUPER-002, SUPER-003, SUPER-004, SUPER-005, SUPER-006, SUPER-007, SUPER-008, SUPER-009, SUPER-010, SUPER-011, SUPER-012, SUPER-013, SUPER-014, SUPER-015, IMP-001, UIUX-001, UIUX-002, UIUX-003, UIUX-004, UIUX-005, UIUX-006, UIUX-007, UA-001, UA-002, UA-003, UA-004, UA-005, UA-006, UA-007, UA-008, UA-009, UA-010 |
| R | 119 | ADDY-001, ADDY-002, ADDY-003, ADDY-004, ADDY-005, ADDY-006, ADDY-007, ADDY-008, ADDY-009, ADDY-010, ADDY-011, ADDY-012, ADDY-013, ADDY-014, ADDY-015, ADDY-016, ADDY-017, ADDY-018, ADDY-019, ADDY-020, ADDY-021, ADDY-022, ADDY-023, ADDY-024, ADDY-025, ADDY-026, KARP-001, ANTH-001, ANTH-002, ANTH-003, ANTH-004, ANTH-005, ANTH-006, ANTH-007, ANTH-008, ANTH-009, ANTH-010, ANTH-011, ANTH-012, ANTH-013, ANTH-014, ANTH-015, ANTH-016, ANTH-017, ANTH-018, ANTH-019, ECC-001, ECC-002, ECC-003, ECC-004, ECC-005, ECC-006, ECC-007, ECC-008, ECC-009, ECC-010, ECC-011, MATT-001, MATT-002, MATT-003, MATT-005, MATT-009, MATT-010, MATT-011, MATT-013, MATT-014, MATT-015, MATT-016, MATT-017, MATT-018, MATT-019, MATT-020, MATT-023, MATT-024, MATT-025, MATT-026, MATT-027, MATT-028, MATT-029, MATT-031, MATT-032, MATT-034, MATT-036, MATT-037, MATT-038, MATT-039, SUPER-001, SUPER-002, SUPER-003, SUPER-004, SUPER-005, SUPER-006, SUPER-007, SUPER-008, SUPER-009, SUPER-010, SUPER-011, SUPER-012, SUPER-013, SUPER-014, SUPER-015, IMP-001, UIUX-001, UIUX-002, UIUX-003, UIUX-004, UIUX-005, UIUX-006, UIUX-007, UA-001, UA-002, UA-003, UA-004, UA-005, UA-006, UA-007, UA-008, UA-009, UA-010 |
| U? | 0 | No unresolved mechanism counted |

**Classification boundary.** A command example may be R as text, E when it describes a distinct operation and H when it supplies evidence for a method. E is not a count of bundled executables. Optional paths are included. Unverified host activation, including ECC discovery, remains an evidence gap even where the mechanism can be identified. No labels from Batches 02-A or 02-B changed. For 02-C a wrapper can request executable host dispatch while the underlying interview is instructional (MATT-033). Describing future automation (MATT-026) does not by itself supply it. Ordinary document persistence counts toward H when file state is integral to the method. These distinctions remain open for later consolidation.

For 02-D the index includes optional and host-dependent capabilities. SUPER-004 and SUPER-008 share executables. Counting both records does not imply two implementations. SUPER-014 can describe later E operations without itself executing them. Review templates and rules are R or I even when their use in a host workflow is H. Earlier records retain their labels.

## 5. Development cycle mapping

Section numbers refer to the baseline. All means research (R), automation (A), web applications (W) and personal utilities (U) from §1.1. Project codes identify plausible use, conditional on the relevant surface existing. The per-record mappings are the detailed index.

| Cycle decision | Evidence from §3 | Prerequisite inferred from baseline |
|---|---|---|
| Intent to approved scope (§§1–3, 5) | ADDY-015, ADDY-017, ADDY-024 | Keep developer ownership of scope and distinguish approval of intent from permission to execute. |
| Environment and task setup (§§4, 6–9) | ADDY-007, ADDY-008, ADDY-014, ADDY-020, ADDY-026 | Native Windows needs an available compatible shell for Bash helpers. Git checkpoints may be more frequent than the milestone practice in §4.3. Identify authoritative handoff and task state. |
| Work and evidence (§§10–14) | ADDY-009, ADDY-012, ADDY-016, ADDY-025 and KARP-001 | §11 describes post-implementation tests and full suites. Test-first order and policy deferrals need explicit sequencing. §12 still requires same-agent evidence mapped to unchanged criteria. |
| Iteration and closure (§§15–20) | ADDY-004, ADDY-011, ADDY-022 | Preserve plan, plan check, approved Codex execution, report, manual planning discussion and repeat. No automatic transfer or deployment follows. |

**Authority inherited by every entry.** §§4.5, 16.1–16.2, 20.2–20.3 and the reconciliation notes allow routine reversible discretion within scope. Additional permissions, deletion, outside-project writes and installs require specific approval. No remote pushes by Codex. Payments, activating servers or ports and introducing unplanned tools remain reserved. Preserve zero cost and supervise long runs. Assume one agent. Exceptions require justified explicit approval, a bounded lifetime and termination before consolidated reporting. Continue unaffected work and report blockers, scope discoveries and invalidated decisions without lowering acceptance criteria. These are baseline boundaries, not findings about vendor enforcement.

**Additional relationships through 02-B (inferences).**

| Cycle area | Records | Integration question |
|---|---|---|
| Intent, feedback and documentation (§§1–2, 5, 17) | ANTH-006, ANTH-007, ADDY-017, KARP-001 | Which questions need a developer answer and which can be deferred to the report? Reader testing introduces a separate disclosure decision. |
| Architecture and environment (§§3–4) | ANTH-005, ANTH-011, ECC-001, ECC-002 | Which tools and endpoints already exist, and can a local fixture cover the desired evidence without paid traffic? |
| Agent state (§§6, 8–9) | ADDY-008, ANTH-014, ECC-004, ECC-009 | Selective loading, written maps and session markers preserve different information. What remains authoritative after a handoff? |
| Implementation and verification (§§7, 10–14) | ADDY-025, ECC-010, ECC-011, ANTH-019 | Test-first iteration, coverage and recalculation supply different evidence. How are incomplete calculations and partial runs reported? |
| Iteration and authority (§§15–16, 19–20) | ADDY-012, ANTH-007, ANTH-014, ECC-005 and C1 | A human reader, self-test and delegated grader offer different independence. Who authorizes each and consolidates results? |

For all new records, routine local reading and reasoning are distinguished from persistent changes, transfers and launches. Under §§4.1, 4.5 and 16.2, Bash, /tmp, tmux, Unix pipelines and Linux-specific library loading need environment checks on native Windows. Python and Node source alone do not prove portability. Even a local server needs reserved authority. Direct instructional routes do not by themselves authorize extra agents. Host fan-out needs the §20.3 exception process. No hosted model, connector, registry or cloud service is presumed available at zero cost.

**02-C observations by actor and stage.** These are limited relationships between cited records, with no choice of implementation implied.

| Baseline question | Evidence and relationship |
|---|---|
| Who resolves intent before specification (§§1.2, 2.1–2.3, 5.7)? | ADDY-017 Steps 2–6 asks one question at a time. MATT-034 L6–30 groups questions by settled prerequisites. MATT-016 Process synthesizes prior decisions with a separate seam check. Planner-led clarification, human consent to publish and execution approval have distinct scope. |
| What makes a task ready (§§2.6, 7.2–7.4)? | ADDY-020 Output Files tracks ordered tasks. MATT-017 L25–63 adds explicit blockers and a migration exception. MATT-007 Steps turns the graph into concurrent worktrees. A documented edge does not grant concurrency rights. |
| How does the coder demonstrate a fix (§§11–13)? | ADDY-009 Triage Checklist and MATT-004 Phases 1–6 tie diagnosis to reproduction. ECC-010 Workflow includes refactoring. MATT-015 Rules of the loop reserves it for review. KARP-001 §4 links the requested outcome to a check. A fresh change after a passing suite needs its own evidence. |
| What survives a session (§§9.1–9.3, 17.2)? | ECC-004 C3 signals learning opportunities. MATT-022 Remember describes authored history. MATT-035 L8–18 transfers a dated pointer document. MATT-021 adds an immediate process launch. The baseline manual transfer cycle remains controlling. |
| What can enforce a review (§§4.5, 14.1, 16.2, 20.3)? | ADDY-012 Step 3 and MATT-002 Step 4 both request fresh contexts for different purposes. ECC C5 and MATT-030 M5 supply event-specific command checks. Review independence remains a host and human question even where a process can return a failing status. |

**Shared environment limits for §3.5.** Native Windows is explicitly contemplated by MATT-009 and MATT-035. Bash syntax, chmod, jq, POSIX paths, symlinks, shell substitution and terminal interaction need environment-specific verification in MATT-004, MATT-020, MATT-021, MATT-030 and M7. Local Markdown and existing Git operations imply no mandatory paid service by themselves. Availability and zero-cost access to hosted trackers, model calls, background work, CI, authenticated tools and registries were not verified. The baseline retains specific approval for installs, deletion, elevated access and outside-project writes. Publication, credential transfer, remote configuration and background execution are consequential even when embedded in a planning skill. The coding agent cannot push remotely. §§6.2, 20.2–20.3 preserve manual review, single-agent default and termination of explicitly approved temporary agents before reporting.

**02-D observations · descriptive relationships**

| Baseline area | Cited relationship and unresolved implication |
|---|---|
| Intent and authorization (§§1.2, 2.2, 5.7) | SUPER-001 L133–165 uses one question at a time and marks assumed defaults. MATT-034 L6–30 groups unblocked decisions. ADDY-024 Phases 1–4 and SUPER-014 Execution Handoff separate design from permission to implement. The planning LLM's draft remains subject to developer review. |
| Decomposition and autonomy (§§6.2, 7.2–7.4, 16.2) | MATT-007 Steps allows concurrent workers in distinct worktrees. SUPER-008 L226–240 keeps implementers serial. SUPER-004's ruling log is retrospective. Baseline consequential changes and weakened acceptance criteria cannot be authorized by that log. |
| Testing, failure and proof (§§11–13) | SUPER-010 L180–202 asks for full-suite reporting and corrections. MATT-015 Rules of the loop moves refactoring to review. SUPER-009 Phase 4 and ADDY-009 Triage Checklist require reproduction. SUPER-013 Gate Function and ECC-011 Output Format distinguish the command evidence from its report. Baseline unrelated defects remain report-only. |
| Independent judgment (§§12.1, 14.1–14.2, 20.3) | SUPER-007 and SUPER-008 use fresh reviewers at different frequencies. MATT-002 Step 4 splits two reviewers by axis. SUPER-008's five-round limit permits parked issues. The baseline blocks progress on unresolved critical findings and expects same-agent verification plus a distinct MVP review. |
| Context and evaluation (§§8.3, 9.3, 17.2) | SUPER-012 The Rule and ADDY-026 Skill Rules prescribe discovery. S1 describes specific injection paths. SUPER-015 Skill Creation Checklist and ANTH-014 Running and evaluating test cases use baselines. Instruction retrieval, compliance and technical correctness need separate evidence. |

**Operating assumptions for §3.6.** Under §§4.1–4.5, 16.2 and 20.2–20.3, the manual plan, check, execute, report and discussion cycle remains controlling. One agent is the default. A documented dispatch requires separate justification, approval and lifecycle closure before reporting. Native Windows support for a launcher does not establish availability of Bash helpers, POSIX utilities, process handling or Graphviz. Git and Markdown can use existing local resources. No zero-cost access was established for model calls, CI, hosted services or repeated trial runs. Installs, elevated operations, outside-project writes and deletion need explicit authority. Servers, ports, payments, unplanned tools and remote pushes remain reserved or prohibited under the baseline.

**02-E/F relationships and cumulative reach**

| Baseline | Evidence and actor implications |
|---|---|
| Requirements and design (§§2–3, 10) | ANTH-009 L11–15 and IMP-001 Modes use subject and intent to frame visual direction. UIUX-007 L49–87 adds a catalog query. A planner can describe the brief while the developer retains choice of direction. |
| Assurance (§§11–12, 14) | ADDY-001 L120, IMP-001 audit and UIUX-007 L243 distinguish acceptance checks from design selection. For the coder, ANTH-018 L35 server examples and IMP-001 shot expose runtime dependencies absent from a written checklist. |
| Familiarization (§§4.7, 9, 17) | ADDY-008 L20 orders context. ECC-004 C3 emits a learning signal. UA-010 L178–244 persists an inventory and UA-001 L82 tests freshness before explanation. The developer and planner still need to distinguish extracted structure from inferred meaning. |
| Authority (§§4.5, 16, 20) | SUPER-001 L335 optional visuals and UA-002 L120–167 both introduce server decisions. UA-004, UA-006, UA-007 and UA-010 prescribe the transition. Host registration, dispatch and permission are distinct. |

Counting each record once per top-level baseline section, explicit mappings concentrate in verification (§12, 42), environment and testing (§4 and §11, 31 each) and documentation (§17, 30). Completion (§19, 4), prompt engineering (§8, 5) and initiation (§1, 6) have fewer direct mappings. All twenty sections occur. Frequency measures coverage only. Across packages the manual planning, developer check, approved coding and report cycle remains the baseline. Additional agents need explicit authorization and termination before reporting. Network, deletion, outside-project writes, installation and server actions have separate authority boundaries.

## 6. Resource implications

These are hypotheses from §3 and §§6.5, 9.2, 18 and 20 of the baseline. No benchmarks, token counts or savings were measured.

| Cost driver | Possible benefit and reliability risk | Human supervision |
|---|---|---|
| Interview and specification turns (ADDY-015, ADDY-017, ADDY-024) | More input upfront may avoid rework. A leading hypothesis can bias confirmation. | Confirm intent and later authorize execution separately. |
| Repeated builds, audits and browser evidence (ADDY-001, ADDY-003, ADDY-004, ADDY-016, ADDY-025) | Narrow feedback can localize faults. Full runs, images and logs increase time and context. Partial reports can obscure gaps. | Review missing checks, captures, install needs and long runs. |
| Fresh reviewers and launch personas (ADDY-012, ADDY-022) | Independent scrutiny requires duplicated context and reconciliation. Multiple outputs can still share errors. | Bound data exposure, cost and agent lifetime. |
| Rules, cached material and minimal diffs (ADDY-008, ADDY-023, KARP-001) | Less repeated input is possible. Stale retrieval or an overly narrow view can miss dependencies. | Check authority, freshness and scope at handoff. |
| Rendering and recalculation (ANTH-008, ANTH-013, ANTH-019) | Conversion and repeated visual inspection grow with artifact size. A valid container may still display incorrectly. | Preserve originals and examine errors and unsupported features. |
| Evaluation and integrations (ANTH-005, ANTH-011, ANTH-014, ECC-005) | Repeated network and model calls increase latency and may incur charges. | Bound data, credentials and trial counts. Verify zero-cost feasibility separately. |
| Hooks and state (ECC-004, ECC-009, ECC-011) | Per-edit subprocesses can accumulate time. Sparse state can lead to repeated exploration. | Inspect event registration, counters, redaction and durable handoff content. |

**02-C resource hypotheses**

| Operation | Cost and reliability implications | Supervision |
|---|---|---|
| Interview and context transfer (MATT-001, MATT-034, MATT-035) | One continuous planning thread avoids repeated summaries but grows with unresolved branches. A handoff reduces copied text at the price of rereading and checking sources. | Developer confirms understanding and ownership of authoritative records. |
| Parallel execution and review (MATT-002, MATT-007, MATT-012, MATT-019) | Extra workers may shorten elapsed time on independent work but duplicate input, consume quota and introduce merge, cleanup and nested-dispatch uncertainty. | Bound workers, access and completion. Human authorization precedes consequential actions. |
| Repeated evidence (MATT-004, MATT-015, MATT-025) | Tight focused loops can isolate failures. Stress runs and repeated graph checks consume compute. A negative control tests one rule at a time. | Preserve original files, scope deliberate failures and check restoration. |
| Persistent authoring (MATT-022, MATT-027, MATT-028, MATT-029, MATT-039) | Rereading protects visible edits but cumulative input grows with the document. Pointers reduce standing text while increasing navigation and stale-link risk. | Define record owner, disclosure and retention. |

**02-D resource hypotheses**

| Operation | Potential cost and reliability implications | Human supervision |
|---|---|---|
| SUPER-001 and SUPER-014 | Extra questions, sketches, design review and detailed plans increase preparation. Explicit interfaces and expected outputs may reduce later uncertainty. | Validate scope and execution separately. Confirm whether visual services and files are permitted. |
| SUPER-004 and SUPER-008 | Brief files reduce repeated prompt payloads but still require reads. Inline work accumulates history. Fresh workers and up to five correction rounds repeat context and tests. | Define model access, time bounds and the treatment of parked findings. Review rulings before scratch cleanup. |
| SUPER-002 and SUPER-015 | Parallel transcript analysis, repeated comparisons and scrub audits can consume quota and expose private data. The scrub loop has a verdict condition without a numeric retry cap. | Approve access, worker lifetime and external transfer separately. Check the evidence and residual disclosure risk. |
| SUPER-010, SUPER-011 and SUPER-013 | Dependency retrieval, baseline builds, complete suites and proof reruns add disk, network and compute costs. Five lines of log output from S5 do not replace checking complete evidence. | Supervise long processes and check failures against original requirements. |

**02-E/F and cumulative cost boundaries.** Initial setup may include engine retrieval, host configuration, dependencies, fonts or grammars. UIUX-007 can search local data with Python. IMP-001 static guidance and the earlier instructional records can use supplied context without a dedicated service. Existing hardware and tools still cost time. The baseline requires zero expenditure. Hosted UA-009 uploads explicitly require a qualifying plan. Image providers, Figma quotas, model calls and optional hosting have unverified financial feasibility.

UA-010 front-loads file reads, parsing, model batches, review and graph storage. Subsequent UA-001/UA-005 requests can reuse a cached index and send bounded excerpts instead of broad repository text. Freshness checks, re-ranking, source confirmation, incremental rebuilds, backups and stale-answer correction recur. A narrow search can miss a dynamic dependency. No end-to-end token saving was established. Dashboard layout benchmarks (packages/dashboard/scripts/benchmark-layout.mjs) concern a different cost. IMP-001 captures, UIUX-001 exports and UIUX-004 variants add image context, rendering and storage per iteration. Concurrent reviewers or analyzers may trade elapsed time for more model work and supervision. Service shutdown, artifact retention and manual review also consume developer time.

## 7. Evidence and limitations

The inventory is a navigation and coverage source. Package evidence comes from local descriptors, manifests, selected companion files and implementation branches cited above. Section and line references describe this snapshot. No checkout commits were established. Examples, shell fragments and CI configurations describe possible actions, not live services. Presence of a command does not establish its registration on another host.

No required descriptor was unreadable. The Karpathy license notice gap, local shell and browser availability, host event semantics, account permissions, external tool terms, cost, agent independence and real-world effectiveness remain unresolved. No external research, execution of reference code, fixture evaluation or dependency installation occurred. This is a targeted static analysis, not a line-by-line audit of package tests or every platform adapter.

**02-B limits.** All 30 descriptors were readable. The ECC explorer profile and Anthropic doc-coauthoring terms were not located. Host registration, automatic loading, lifecycle exit handling, secret handling in live logs, API availability, actual memory retrieval, permissions, Windows execution, cost and third-party terms remain unverified. Binary assets and generated fixtures were not evaluated. Cross-package notes describe relationships only.

**02-C limits.** No required descriptor was unreadable. All 39 source names and paths were reconciled with inventory order. Missing Codex metadata (MATT-026), relative-path ambiguity (M6), tracker fallback and possible nested dispatch remain unresolved. The manifest subset is a packaging distinction. No demonstrated runtime effectiveness was established for the technical checks or behavioral claims. MATT-001 L40's context-size estimate is a source heuristic, not a measured property of this environment. No outside attribution terms, pricing or host behavior were researched.

**02-D limits.** All 15 required Superpowers descriptors were readable. No local commit identity, verified registration, executed evaluation result, measured cost comparison or universal host enforcement was established. No successful trial was inferred from package examples. Distinct risks remain around short-task design exceptions, operator consent versus tool availability, worker termination, stale briefs, private logs, current-plan deletion and unfinished critical findings. S1 and S9 describe selected high-consequence source paths rather than certification of every platform, test or release adapter.

**Final inspection boundary.** Impeccable inspection selected source playbooks, launcher, build, browser, storage and network branches. Variant comparison covered command keys and descriptor text differences, excluding exhaustive distribution, oracle and asset review. UI/UX inspection compared six companion texts and sampled CLI, ranking, persistence and generator sources. CSV coverage, empirical ranking quality and individual row rights are unresolved. Understand Anything inspection sampled installer, hooks, query, parser, merge, finalization, viewer and upload paths. No complete grammar, host, dependency, service or credential audit. No canonical descriptor was unreadable. These are runtime and provenance limits, distinct from missing skill records.

## 8. Coverage and completion audit

| Batch | Package | Inventory | Source descriptors | Three-level records | IDs |
|---|---|---:|---:|---:|---|
| 02-A | Addy Somani Skills | 26 | 26 | 26 | ADDY-001–026 |
| 02-A | Karpathy Skills | 1 | 1 | 1 | KARP-001 |
| 02-B | Anthropic Skills | 19 | 19 | 19 | ANTH-001–ANTH-019 |
| 02-B | ECC | 11 | 11 | 11 | ECC-001–ECC-011 |
| 02-C | Matt Pocock Skills | 39 | 39 | 39 | MATT-001–MATT-039 |
| 02-D | Superpowers | 15 | 15 | 15 | SUPER-001–SUPER-015 |
| 02-E/F | Impeccable | 1 | 1 | 1 | IMP-001 |
| 02-E/F | UI/UX Pro Max | 7 | 7 | 7 | UIUX-001–UIUX-007 |
| 02-E/F | Understand Anything | 10 | 10 | 10 | UA-001–UA-010 |
| Total | 9 packages | 129 | 129 | 129 | 129 unique |

Source descriptors here count canonical entries. Of 161 inventoried descriptors, one Anthropic template, 25 extra Impeccable descriptors and six UI/UX companion copies add no records. Commands, agents, hooks and examples remain supporting material. Batch increments were 27, 30, 39, 15 and 18.

| Record prefix | I | E | H | R | U? |
|---|---:|---:|---:|---:|---:|
| ADDY | 26 | 16 | 23 | 26 | 0 |
| KARP | 1 | 0 | 1 | 1 | 0 |
| ANTH | 19 | 12 | 18 | 19 | 0 |
| ECC | 11 | 6 | 10 | 11 | 0 |
| MATT | 39 | 22 | 33 | 29 | 0 |
| SUPER | 15 | 12 | 15 | 15 | 0 |
| IMP | 1 | 1 | 1 | 1 | 0 |
| UIUX | 7 | 7 | 7 | 7 | 0 |
| UA | 10 | 10 | 10 | 10 | 0 |
| Total | 129 | 86 | 118 | 119 | 0 |

**Reconciliation.** Compared IDs, names, package order within each inventory group and canonical paths against the inventory, checked descriptor existence, 419 numbered point anchors and 72 full ranges (trailing blank lines excluded). Of the point labels, 355 match heading text after normalization and 64 use shortened descriptions in the final batch. All target lines resolve. Checked eight main sections, nine package sections, required record fields, category entries, 456 distinct record-to-section references at the stated precision and qualified skill IDs. Sections 3.1–3.6 match the pre-batch text including all 111 records. Recounted nonexclusive labels from operations fields and compared index membership and package totals. No missing or duplicate inventory row found.

**Evidence checks.** A separate path check matched 86 package-local literal supporting paths by exact or suffix match (backtick-delimited paths with a directory and selected source extensions, excluding SKILL.md). This does not disambiguate every copy, validate all prose locators or prove claims. Targeted earlier semantic checks included ADDY-012 L188 review stop, KARP-001 L37–43 scope, ANTH-019 scripts/recalc.py L477 error status, ECC-004 scripts/hooks/evaluate-session.js L49–69 logging, MATT-019 L115 research dispatch and SUPER-004 scripts/task-done L32–57 failure path. Final-batch checks included IMP-001 setup and image calls, UIUX-007 fallback rules, UA-009 upload fields and UA-010 publication gates. Earlier findings were sampled, not independently re-derived.

**Classification and phase boundary.** UIUX-005 has identifiable chart execution despite uncertain recursive routing. UIUX-002 offers extraction guidance without establishing pixel analysis. UA-010 dispatch is prescribed while finalizer checks are implemented. These boundaries explain why U? is zero despite remaining uncertainty. No earlier label correction identified. Review of decision language and cumulative findings found no material selection, redundancy verdict, conflict resolution or baseline change. Package instructions remain attributed source behavior.

**Integrity and disposition.** Single-agent local text and metadata inspection only. Compare workspace path, size and modification-time snapshots outside .git, reference metadata digests, Git status and deliverable readback. This checks observable changes and the session action record, not machine-wide activity or changes preserving metadata. Only this analysis was edited. No reference execution, installation, delegation, server, background task or external request. Static coverage complete pending planning-LLM review and developer approval. The development cycle retains its existing validation status.
