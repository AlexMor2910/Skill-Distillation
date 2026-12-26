# Phase 03 — Development cycle and reference capability overlap

**Analytical execution complete · pending planning-LLM review and developer approval**

## 1. Scope and methodology

[Inventory](00-reference-inventory.md) supplies the 2026-12-24 local population. Count skill directories once, excluding 32 additional descriptors from the 161. [Cycle](01-development-cycle.md) remains a self-reported baseline pending developer validation, including its closing clarifications. [Package analysis](02-package-analysis.md) remains analytically complete pending planning-LLM review and developer approval. No reference instructions govern this work.

Single-agent static comparison. Read the consolidated texts, reconcile descriptor paths, compare each skill's method and operations against the cycle, separate independent gates, tools and outputs, then group only shared behavior. The unit is a consequential workflow decision or capability, not every flag, example or helper call. No original-source inspection needed. Phase 02 source anchors and package operating limits remain applicable. No execution tests, conflict resolution, adoption, rejection or instruction design.

The comparison spans planner proposal and prompt → developer approval and manual transfer → bounded Codex work, checks and report → planner critique and next draft. Drafting can be automatic. Execution authorization remains human. A match can span actors without implying that any one actor can implement a service.

## 2. Classification criteria

FULL requires explicit equivalent behavior at the named scope. PARTIAL requires a concrete shared step with material differences. IMPLICIT requires affirmative informal evidence. NONE means outside established practice on affirmative evidence of absence, exclusion or a different defined workflow. OP-GAP isolates a missing operational means to an existing objective. UNKNOWN preserves uncertainty where silence or project dependence prevents determination. Different tools alone do not establish additional value.

Cycle column gives § numbers and the focal status. E established expectation, C conditional, I informal, A absent or explicitly non-systematic, D desired, P prohibited under stated conditions, U unresolved. Mixed cases retain qualifications in prose. A does not exclude isolated use. Types are I instruction, H method requiring execution, E executable mechanism and R reference pattern. They describe the compared element only.

## 3. Capability overlap register

Each row cites Phase 02 §3 by exact skill ID (including inherited implementation registers) and Phase 01 by section. Existing and reference columns summarize evidence. The named outcome, verdict and reason express analytical judgment. Operations are in the last two prose columns. Unless specified, instructions need conversation or ordinary project artifacts, executable checks need the applicable project environment. Section 9 supplies resource implications by type and flag. Final column points to §8, dash means no specific tension identified. No effectiveness inferred.

| ID | Outcome | Phase 02 | Cycle | Existing | Reference behavior and means | Difference or equivalence | Type | Verdict | §8 |
|---|---|---|---|---|---|---|---|---|---|
| OVL-001 | Clarify intent | ADDY-015, ADDY-017, MATT-006, MATT-033, MATT-034, SUPER-001 | 1,2 E | Planner elicits needs with developer | Ask and refine before defining work | Same conversational discovery and correction | I | FULL | - |
| OVL-002 | Serial interviews | ADDY-017, SUPER-001 | 2,5 E | Planner groups questions | Ask singly and replay intent for confirmation | Clarification shared, cadence differs and Addy rates guesses | I | PARTIAL | H |
| OVL-003 | Decision rounds | MATT-006, MATT-033, MATT-034 | 2,5,20 E | Grouped clarification | Recompute unblocked branches with recommendations until confirmed | Tree exhaustion and delegated fact checks additional even through wrappers | I | PARTIAL | W |
| OVL-004 | Recipient questionnaire | MATT-037 | 2,17 E | Conversation resolves unknowns | Separate recipient discovery and themed priority questions in a saved file | No equivalent partial-response instrument | I | PARTIAL | - |
| OVL-005 | Direction screening | ADDY-015 | 1 I | Informal feasibility and scope discussion | Weigh alternatives for a plausible MVP direction | Same early viability judgment without a standard screen | I | IMPLICIT | - |
| OVL-006 | Idea brief | ADDY-015 | 1,2 E | Markdown preserves requirements | Confirm a page with assumptions, exclusions and questions | No fixed brief, Bash helper only prepares directory | I | PARTIAL | - |
| OVL-007 | Plan before building | SUPER-001, ADDY-020 | 1,5,16 E | Planner proposes, developer authorizes, Codex implements | Separate design or planning from implementation | Same separation of stages, explicit selection gate in Superpowers | I | FULL | - |
| OVL-008 | Prior solution check | MATT-018 | 1,20 C | Free options considered conditionally | Search project history for existing fixes and prior rejection | Shared reuse question, narrower local history and no general free-market survey | I | PARTIAL | - |
| OVL-009 | Maintainer triage | MATT-018 | 11,16 C | Developer decides, agent can reproduce | Classify role, wait, verify issue or check out PR before disposition | Tracker state and contributor process additional | H | PARTIAL | R |
| OVL-010 | Primary evidence | ADDY-023, MATT-012, ANTH-005 | 3,5 C | Planner can research technology and justify choices | Consult authoritative documentation for implementation claims | Source priority more specific, Anthropic constrains language and supported SDK | H | PARTIAL | N |
| OVL-011 | Version grounding | ADDY-023 | 3,17 C | Compare dependencies and document choices | Detect versions, fetch matching pages as data and cite decisions | No consistent version to source chain | H | PARTIAL | N |
| OVL-012 | Research note | MATT-012 | 5,17 C | Research conditional, Markdown available | One repository note sourcing each claim | Durable claim ledger additional | I | PARTIAL | - |
| OVL-013 | Fetch reuse | ADDY-023 | 4,9,18 A | Limit needless context work, no skill hooks | Optional WebFetch validators and local response cache | Bash, jq, curl and hashing needed, helper failure can bypass cache | E | OP-GAP | N |
| OVL-014 | Claude integration | ANTH-005 | 3,6,16 U | Codex implements, application providers unspecified | Select SDK or HTTP and check signatures against live docs | Project usage, credentials and free availability unknown | H | UNKNOWN | N |
| OVL-015 | Domain vocabulary | MATT-005, MATT-006 | 2,17 E | Clarify requirements in Markdown | Test terms against scenarios and persist settled definitions lazily | Explicit glossary maintenance additional | I | PARTIAL | - |
| OVL-016 | Specification | ADDY-024, MATT-016 | 2,7 E | Planner captures objectives and acceptance in handoffs | Record boundaries, testing decisions and exclusions before delivery | Addy validates modular deltas, Matt confirms seams and publishes tracker state | I | PARTIAL | - |
| OVL-017 | Delta specifications | ADDY-024 | 2,9 A | Incremental handoffs track progress | Maintain stable module identifiers and specification deltas | Latest progress narrative lacks versioned module contract | I | NONE | - |
| OVL-018 | Decision history | ADDY-011, MATT-005, MATT-006, MATT-009 | 3,16,17 D | Important decisions controlled, dated reasons desired | Record costly choices and consequences in ADRs | Decision capture overlaps, Addy includes alternatives, Matt filters for reversal cost or selected rejections | I | PARTIAL | - |
| OVL-019 | Interface contracts | MATT-003, ADDY-002 | 3,10 E | Modular separation and validation | Specify caller obligations and results up front | Ordering invariants or typed boundary contracts exceed general modularity | I | PARTIAL | - |
| OVL-020 | Compatible evolution | ADDY-002 | 3,10 E | Preserve data integrity and functionality | Normalize errors, prefer additive schemas, check safe retries | Schema comparison and idempotence testing additional | H | PARTIAL | - |
| OVL-021 | Module depth | MATT-003, MATT-009 | 3,10 E | Collaborative modular design | Compare interfaces by complexity hidden behind public seams | No explicit deletion thought experiment or candidate interview | I | PARTIAL | - |
| OVL-022 | Architecture survey | MATT-009 | 3,16,20 C | Developer selects architecture | Fresh exploration followed by selectable HTML problem report | Independent discovery and rendered comparison additional | H | PARTIAL | W |
| OVL-023 | Backend reliability | ECC-001 | 3,10 E | Separation and local data integrity | Layer handlers and transactions, avoid repeated queries, bound retries | Concrete storage and cache patterns depend on stack | R | PARTIAL | - |
| OVL-024 | Analytical tables | ECC-002 | 3,18 U | Large query benchmarking conditional | Choose MergeTree variants, order filters and inspect bulk ingestion | ClickHouse use and equivalent database practice unknown | R | UNKNOWN | - |
| OVL-025 | Risk prototype | MATT-011 | 7,10,11 E | Validate risky assumptions early | Run disposable logic or UI branch, transfer verdict without production tests | Executable experiment and test exemption distinct | H | PARTIAL | T |
| OVL-026 | Setup wizard | MATT-020 | 4,17,19 E | Conda/npm setup and installation guidance | Encode journeys in Bash, trace values, syntax check and link | Interactive bootstrap and optional ShellCheck beyond manual Windows setup | H | PARTIAL | B |
| OVL-027 | Skill configuration | MATT-014 | 4,6 A | No installed skills | Discover conventions, confirm tracker and labels, update steering block | Host configuration and possible remote checks absent | E | NONE | B |
| OVL-028 | Commit hygiene | ADDY-014 | 4 E | Milestone Git commits | Split logical changes and inspect staged secrets and tests | Different granularity and precommit evidence | H | PARTIAL | R |
| OVL-029 | Workspace isolation | ADDY-014, SUPER-011 | 4 D | Git checkpoints protect work, branches desired | Isolate changes in worktrees | Missing systematic checkout isolation, Super checks base, ignore state and divergence | H | OP-GAP | R |
| OVL-030 | Git command interception | MATT-030 | 4,16 E | Human destructive-action approval | Bash PreToolUse pattern denial with simulated exit check | Host hook adds limited command blocking, cannot infer complete protection | E | OP-GAP | B |
| OVL-031 | Import boundaries | MATT-025 | 3,4,12 E | Modularity and project lint | Merge TS rules and prove forbidden import fails between passes | Specific lint configuration and negative probe missing | E | OP-GAP | B |
| OVL-032 | Quality limits | ADDY-007 | 2,12,18 E | Explicit acceptance cannot be weakened | Elicit justified floor and measured ratchets in constraints file | Numerical ratchets and check protection additional | I | PARTIAL | - |
| OVL-033 | Report gate | ADDY-007 | 4,12 E | Verification blocks completion | Node reads axe or Semgrep JSON and distinguishes block from invalid input | No equivalent scanner exit gate, does not run scans or enforce merge alone | E | OP-GAP | B |
| OVL-034 | Ordered checks | ADDY-004, ECC-011 | 4,12 E | Project lint, types, tests and verification | Run build, static checks, tests and audit in defined order with failure evidence | ECC stops on build first and includes diff, Addy builds later | H | PARTIAL | - |
| OVL-035 | Pipeline gates | ADDY-004, MATT-026 | 4,12,20 D | Local checks established, CI desired | Automate checks around submissions | Addy PR and main triggers require runner and merge settings, Matt assumes automation before acceleration | E | OP-GAP | B |
| OVL-036 | Dependency ordering | ADDY-020, ADDY-024, MATT-017 | 7 E | Planner sequences dependent deliverables | Order tasks by prerequisites and blockers | Same prerequisite decision before execution | I | FULL | - |
| OVL-037 | Size for one execution | ADDY-016, ADDY-020, MATT-017, SUPER-014 | 7 I | Informal prompt length and duration heuristics group related work | Keep a deliverable manageable within one task | Common sizing judgment only, vertical structure in OVL-038 | I | IMPLICIT | - |
| OVL-038 | Vertical slicing | ADDY-016, ADDY-020, MATT-017 | 7,10 E | Functionality first with early risk checks | Deliver across layers with testable slices | Layer traversal additional, Matt allows preparatory refactors and Addy risk isolation | I | PARTIAL | - |
| OVL-039 | Linked tracking | ADDY-020, MATT-017, MATT-019 | 7,9 E | Handoffs track dependencies | Separate plan or map from actionable tasks | Dedicated files or linked issues additional, Matt map may stop before creation | I | PARTIAL | R |
| OVL-040 | Map threshold | MATT-019 | 1,7 U | Planning adapts to complexity | Explore breadth first and ask if map unnecessary | No evidence of equivalent stop threshold | I | UNKNOWN | - |
| OVL-041 | Verifiable briefs | SUPER-014, MATT-039, KARP-001 | 7,8,12 E | Planner pairs tasks with acceptance, Codex checks | Define actionable work and completion checks together | Same testable end condition across actors | I | FULL | - |
| OVL-042 | File-level plans | SUPER-014 | 7,8 E | Planner specifies approach, Codex locates files | Pre-map paths, commands, inputs and review focus | Discovery timing and prescription differ | I | PARTIAL | - |
| OVL-043 | Standing guidance | ADDY-008, MATT-039, ECC-007 | 4,8,9 E | Comprehensive prompts repeat relevant context | Supply conventions and conditional retrieval pointers | Persistent rules differ from repeated instructions, ECC offers sample only | I | PARTIAL | C |
| OVL-044 | Inspect before change | ADDY-008, SUPER-001, MATT-016 | 4,8 E | Codex develops repository understanding before implementation | Read relevant context before design or specification | Shared pre-change inspection only, whole-tree breadth differs | H | FULL | - |
| OVL-045 | Selective loading | ADDY-008, MATT-039 | 4,8,18 C | Planner may limit unrelated reads | Load examples and file pointers by task and verify fit | No systematic retrieval conditions, hiding later steps needs actual control | I | PARTIAL | C |
| OVL-046 | Skill routing | ADDY-026, MATT-001, SUPER-012 | 5,6 A | Planner directs next prompt without skills | Choose descriptors by phase, uncertainty or plausible relevance | Distinct activation thresholds, Super consults before replies and announces | I | NONE | C |
| OVL-047 | Session injection | ADDY-026 | 6,9 A | Manual prompt transfer | SessionStart shell reads routing context | Unwired hook with jq fallback, no active host equivalent | E | NONE | B |
| OVL-048 | Execution preflight | SUPER-004, SUPER-008, MATT-008 | 6,7,15 E | Codex follows approved sequential prompts | Check ticket or file brief, base and plan before coding | Ledger rulings, task review or commit protocol extra | I | PARTIAL | R |
| OVL-049 | Plan corrections | SUPER-004 | 6,15,16 E | Escalate invalidated decisions and disclose deviations | Record minimal rulings, provisional without reachable spec | Ledger status and discretion differ | I | PARTIAL | H |
| OVL-050 | Scope control | KARP-001, ADDY-026 | 2,6,10 E | Routine discretion bounded by request | Surface assumptions and resist speculative expansion | Same limit on added behavior | I | FULL | - |
| OVL-051 | Ambiguity handling | KARP-001, SUPER-006 | 6,16 E | Finish unaffected work then report blockers | Stop for confusion or discuss inconsistent feedback | Disclosure shared, interruption point differs | I | PARTIAL | H |
| OVL-052 | Feedback validation | SUPER-006 | 5,14,16 E | Planner evaluates reports and developer resolves conflict | Restate feedback and check merit against actual code and platform | Repository validation of external suggestions additional | I | PARTIAL | - |
| OVL-053 | Pointer handoff | MATT-021, MATT-035 | 4,9 E | Latest comprehensive Markdown, validate on transition | Write focused redacted summary outside project with artifact links | Matt 035 timestamps and flags stale branches, 021 prepares launch, neither implies full history | H | PARTIAL | B |
| OVL-054 | Background transfer | MATT-021, MATT-022 | 5,9,20 C | Human transfers work, persistent workers excluded | Launch named successor or fresh background workers with pointers | Host dispatch bypasses ordinary manual boundary and needs lifecycle control | E | NONE | W |
| OVL-055 | Knowledge wiki | MATT-022 | 9,17 A | Latest handoff lacks cumulative archive | Consult and update sourced dated pages with index | Durable cross-session retrieval and maintenance absent | H | NONE | C |
| OVL-056 | Learn recurring corrections | ECC-004 | 9,20 A | No systematic cumulative memory | Filter repeated workarounds into reusable guidance | Pattern extraction distinct from handoff | I | NONE | C |
| OVL-057 | Learning signal | ECC-004 | 6,9 A | No skill lifecycle integration | Stop shell or SessionEnd Node path signals review | Signal alone cannot prove saved guidance | E | NONE | B |
| OVL-058 | Compaction timing | ECC-009 | 9,15 E | Context deterioration triggers handoff | Prefer phase boundaries and avoid interrupting implementation | Human judgment shared, compaction differs from conversation replacement | I | PARTIAL | - |
| OVL-059 | Threshold reminder | ECC-009 | 9,18 E | Monitor context manually | Hook suggests compaction using activity count | Host counter missing and not token measurement | E | OP-GAP | B |
| OVL-060 | Simple readable changes | KARP-001, ECC-003, ADDY-006 | 10 E | KISS, readability and consistent conventions | Avoid unnecessary complexity and match project style | Same simplicity and readability standard | I | FULL | - |
| OVL-061 | Narrow preservation | KARP-001, ADDY-006 | 6,10 E | Prefer modification and preserve unrelated behavior | Confine cleanup to requested change | Same scope boundary, deletion authority separate | I | FULL | - |
| OVL-062 | Orphan cleanup | KARP-001 | 10,16 C | Approval controls obsolete removal | Remove newly orphaned code only | Narrow eligibility does not convey authorization | I | PARTIAL | T |
| OVL-063 | Simplification proof | ADDY-006 | 10,12 E | Preserve behavior and run tests | Compare unchanged tests, build and lint after small edits | Fixed comparison protocol additional | H | PARTIAL | - |
| OVL-064 | Masked editing | ADDY-006 | 4,10,18 A | Ordinary inspection, placeholders prohibited | Associated optional Bash hook masks on disk and restores on Stop | A4 association inferred, interrupted restoration risks real file changes | E | NONE | T |
| OVL-065 | Immutable conventions | ECC-003, ECC-007 | 10 E | Readable consistent code | Use immutable updates and explicit conventions | Specific update rule additional, ECC project example illustrative | R | PARTIAL | - |
| OVL-066 | Staged replacement | ADDY-010, MATT-017 | 3,10 E | Modify safely and approve removal | Expand, migrate consumers and retire old surface | Addy adds replacement proof, notices and usage checks before removal | H | PARTIAL | T |
| OVL-067 | Green increments | ADDY-016 | 4,10,11 E | Complete implementation and tests per prompt | Compile, test and commit each increment, possibly hide incomplete paths | Commit cadence and hidden paths differ from milestone commits | H | PARTIAL | T |
| OVL-068 | Test-first loop | ADDY-025, ECC-010, MATT-008, MATT-015, SUPER-010, ECC-007 | 11 A | Tests follow implementation | Observe red, implement minimally, rerun green | Opposite sequencing, Matt 008 conditional, ECC 007 example, Super requires exception discussion | H | NONE | T |
| OVL-069 | Refactoring gate | ADDY-025, ECC-010, SUPER-010, MATT-015 | 10,11 E | Keep changes simple and tested | Refactor after green or defer to review in Matt | Specific timing and observed transition additional | H | PARTIAL | T |
| OVL-070 | Suite completion | ADDY-016, ADDY-025, MATT-008, SUPER-010 | 11 E | Codex runs entire suite per implementation | Execute full suite before finishing | Same completion check, focused interim runs do not replace it | H | FULL | - |
| OVL-071 | Coverage floor | ECC-010, ECC-007 | 11 A | No minimum percentage | Check 80% threshold | Quantitative rule absent, example alone imposes nothing and no automatic block inferred | I | NONE | - |
| OVL-072 | Journey testing | ECC-010 | 11 E | Unit and integration including failures | Trace journeys through unit, integration and end-to-end cases | Explicit journey and end-to-end layer additional | H | PARTIAL | - |
| OVL-073 | Public seam testing | MATT-015, MATT-003 | 3,11 E | Test modular code and integrations | Exercise visible behavior through agreed module seams | Seam selection and mock drift checks more specific | H | PARTIAL | - |
| OVL-074 | Typed fixtures | MATT-031 | 10,11 U | Synthetic and invalid cases expected | Migrate test-only fixture casts to partial, invalid or exact helpers and typecheck | TypeScript fixture use and library presence unknown | H | UNKNOWN | B |
| OVL-075 | Browser journeys | ADDY-003, ANTH-018 | 2,11,12 E | Visual comparison conditional, milestone usability and automated tests | Inspect rendered state and exercise selectors with visual or console evidence | DevTools adds profile and network checks, Playwright distinguishes static and dynamic pages | H | PARTIAL | B |
| OVL-076 | Server readiness | ANTH-018 | 4,11 P | Testing required, server activation reserved | Python helper can manage server lifecycle and readiness for browser checks | Missing orchestration, permission independent of readiness | E | OP-GAP | B |
| OVL-077 | Accessible interaction | ADDY-001, ADDY-013, ECC-006, UIUX-006, UIUX-007, IMP-001 | 12 E | Assess usability at milestones | Inspect keyboard and focus behavior | Concrete barriers beyond general usability, framework patterns vary | H | PARTIAL | - |
| OVL-078 | Assistive audit | ADDY-001 | 11,12 E | Usability checks | Exercise assistive technology, repair by severity and recheck WCAG 2.2 AA | Human pass and zero serious or critical target additional | H | PARTIAL | - |
| OVL-079 | Accessibility scan | ADDY-001 | 4,12 E | Usability verification, general static tools | Bash and npx run axe and pa11y on URLs or pa11y on files | Special scanner missing, partial output and manual coverage matter | E | OP-GAP | B |
| OVL-080 | Evidence before completion | SUPER-013, ADDY-026, KARP-001 | 5,6,12 E | Codex verifies, planner maps criteria, gaps block completion | Check success against requirements before claiming done | Equivalent completion decision across actors | I | FULL | - |
| OVL-081 | Fresh proof | SUPER-013 | 6,12 E | Suite and report required, extra evidence on demand | Run specific proof command afresh and inspect every result | Freshness and output inspection for every claim stronger | H | PARTIAL | - |
| OVL-082 | Readiness reporting | ECC-011 | 6,12,15 E | Standard execution report reviewed by planner | Report phase failures and readiness with optional timed repetition | Phase ledger and continuous cadence additional | I | PARTIAL | - |
| OVL-083 | Root cause repair | ADDY-009, MATT-004, SUPER-009 | 13 E | Reproduce, investigate cause, target fix and regress | Reproduce and isolate underlying failure before repair | Same causal sequence at core | H | FULL | - |
| OVL-084 | Regression timing | ADDY-009, MATT-004, SUPER-009 | 11,13 E | Corrected bugs require regression tests | Prove failure before applying correction | Timing beyond regression obligation | H | PARTIAL | T |
| OVL-085 | Hypothesis tests | MATT-004, SUPER-009 | 13 E | Cause analysis without required hypotheses | Vary one factor against falsifiable prediction | Matt ranks several, Super tests one at a time | I | PARTIAL | - |
| OVL-086 | Diagnostic evidence | ADDY-009, SUPER-009 | 6,13 E | Complete logs and bounded fixes | Preserve errors, inspect boundaries or minimize before resuming | Addy suspends feature work, Super compares working examples | H | PARTIAL | H |
| OVL-087 | Telemetry design | ADDY-018 | 12,13,19 E | Debug logs and verification | Specify bounded metrics, traces and actionable alerts then exercise signals | Operational monitoring and signal tests exceed logs | H | PARTIAL | - |
| OVL-088 | Performance experiment | ADDY-019 | 10,18 C | Small-scale benchmark before expensive ML or large queries | Measure one change under equivalent conditions and revert neutral outcomes | Different trigger, neutral rollback and regression guard additional | H | PARTIAL | T |
| OVL-089 | Security assessment | ADDY-021, ECC-008 | 12,19 E | Security milestone and final dependency review | Inspect secrets, validation, authorization and dependency risks | Trust tiers and negative deployment checklist add specificity | H | PARTIAL | - |
| OVL-090 | Lock preservation | ADDY-021 | 3,4 E | Preserve JS lockfiles | Keep dependency locks during hardening | Equivalent for shared JavaScript scope | H | FULL | - |
| OVL-091 | Dedicated review | ADDY-005, MATT-002, SUPER-007 | 14 D | Fresh severity review desired, dedicated runs nonroutine | Perform separate review against change and intent | Addy reads tests first, Matt separates axes, Super delegates | I | NONE | - |
| OVL-092 | Critical stop | ADDY-005, SUPER-007 | 14 E | Critical findings block development | Resolve critical findings before proceeding | Same blocking severity, important item rules may differ | I | FULL | - |
| OVL-093 | Diff review | MATT-002, SUPER-007, ECC-011 | 4,14 A | Systematic diff inspection absent | Check change set against review scope | Matt requires verified fixed point and untracked files, Super base/head, ECC pipeline diff | H | NONE | - |
| OVL-094 | Adversarial check | ADDY-012 | 12,14,20 C | Same-agent verification and exceptional delegation | Blind fresh reviewer to conclusion, reconcile and cap at three rounds | Independent evidence protocol and stopping rules additional | H | PARTIAL | W |
| OVL-095 | PR narrative | MATT-010 | 4,14 D | Execution reports, PR workflow desired | Draft evidence, visual comparison and merge risk | Publication-oriented reversibility analysis additional | H | PARTIAL | R |
| OVL-096 | Branch close | SUPER-005 | 4,16,19 C | Developer controls pushes and destructive steps | Test before offering integration, retention or disposal by branch state | Explicit Git state menu and failure stop additional | H | PARTIAL | R |
| OVL-097 | Release preparation | ADDY-014 | 4,19 D | Final audit, tag desired | Version a release deliberately | Version policy beyond closure | I | PARTIAL | R |
| OVL-098 | Staged rollout | ADDY-022 | 19,20 A | Final audit without established pipeline | Gate exposure on monitoring and error budgets, define rollback | Operational rollout outside defined closure, flags conditional | H | NONE | B |
| OVL-099 | Documentation validation | ADDY-011, MATT-024 | 17,19 E | Milestone docs and reproducible installation | Check instructions and examples against implementation | Matt adds exports, links and redirects, Addy changelog and API checks | H | PARTIAL | - |
| OVL-100 | Documentation navigation | MATT-024 | 17 E | Project and component explanations | Separate learning paths, guides and reference with canonical homes | Information architecture and multiple quick starts additional | I | PARTIAL | - |
| OVL-101 | Session retrospective | MATT-013 | 5,15,20 E | Planner critiques reports and detects repetition | Inspect primary session evidence and propose severity-ranked guidance revisions | Reviewer standards and implementation steering separated, evidence archive uncertain | I | PARTIAL | C |
| OVL-102 | Agent diagnosis | SUPER-002 | 6,15,20 A | No installed skill workflow or session archive | Verify session identity, scope problem and dispatch seven-axis analysis | Transcript tools and multi-analyst diagnosis outside routine | H | NONE | W |
| OVL-103 | Parallel dispatch | SUPER-003, MATT-007, UA-010 | 7,18,20 C | Sequential default, exceptional temporary workers | Partition independent failures, ready tickets or graph batches and reconcile | No standing fan-out protocol, approval and termination unresolved | H | NONE | W |
| OVL-104 | Delegated delivery | SUPER-008, MATT-007 | 6,14,20 C | One Codex implements and verifies | Dispatch fresh implementers and integrate reviewed work | Super serial implementer plus reviewer, Matt integration branch and delegated debugging | H | NONE | W |
| OVL-105 | Loop specification | MATT-023 | 5,15,16 E | Manual iterations and human decisions | Model recurring workflow with named checkpoints and decision briefs | Persistent per-workflow spec and deferred checkpoint timing additional | I | PARTIAL | H |
| OVL-106 | Disposable runners | MATT-026 | 4,15,20 D | Automation desired, manual launch | Throttle triggers, bound retries and escalate after automated and human PR review | Runner infrastructure and recurring triggers absent | H | NONE | W |
| OVL-107 | Agent evaluation design | ECC-005, ANTH-014, SUPER-015 | 6,12,20 A | No skill practice, task verification only | Compare representative failures and outcomes with a baseline | ECC defines graders and repeated success, Anthropic separates triggering, Super combines pressures | I | NONE | - |
| OVL-108 | Instruction trials | ANTH-014, SUPER-015 | 6,18,20 A | No skill execution | Run controlled agent comparisons and inspect outputs | Anthropic utilities and host trials differ from Super pressure sessions, human judgment remains | E | NONE | W |
| OVL-109 | MCP construction | ANTH-011 | 3,6 A | MCP not employed | Research SDK and API, build and test schema tools | Protocol implementation and evaluation require runtime and target access | H | NONE | B |
| OVL-110 | Course referral | ANTH-001 | 5 U | Research conditional | Answer first and recommend only catalog matches or allowed fallback | Catalog access and equivalent referral practice unknown | I | UNKNOWN | N |
| OVL-111 | Discernment prompt | ANTH-006 | 5,12 U | Planner evaluates evidence | Optionally append limited self-check questions once with exclusions | No evidence about this conversational trigger | I | UNKNOWN | - |
| OVL-112 | Simplified explanation | MATT-038 | 5,17 E | Conversational English and accessible explanations | Pause and restate with glossary-consistent technical terms | Explicit comprehension recovery and glossary lookup additional | I | PARTIAL | - |
| OVL-113 | Adaptive tutoring | MATT-036 | 5,9 U | Conversation and handoffs | Assess learner, curate opened links and persist lesson feedback | Learning records outside documented project context | H | UNKNOWN | N |
| OVL-114 | Course scaffolds | MATT-032 | 4,17 U | Project docs and tools vary | Generate numbered variants, lint via internal command and commit | Course conventions and command availability unknown | H | UNKNOWN | B |
| OVL-115 | Guided writing | ANTH-007, MATT-027, MATT-029 | 5,17 E | Interactive clarification and ongoing documentation | Agree audience and refine selected sections with author | Matt negotiates openings and beats or reshapes whole input, Anthropic offers staged editing | I | PARTIAL | - |
| OVL-116 | Reader test | ANTH-007 | 12,17 C | Documentation acceptance required | Test likely questions without author context and revise | Independent reader simulation extra, host route conditional | H | PARTIAL | W |
| OVL-117 | Fragment capture | MATT-028 | 9,17 U | Incremental project handoffs | Append unsequenced ideas while preserving author edits | No reliable evidence on pre-draft notes | I | UNKNOWN | - |
| OVL-118 | Internal communications | ANTH-010 | 5,17 U | Standard execution reports | Select audience template and verify draft sources | Organizational formats unspecified | R | UNKNOWN | - |
| OVL-119 | Word editing | ANTH-008 | 4,17 U | External Markdown required for component explanations | Convert, edit OOXML, validate ranges and render pages | Office conversion and rendering environment unknown | H | UNKNOWN | B |
| OVL-120 | PDF forms | ANTH-012 | 4,17 U | Installation and project explanations | Detect interactive fields or place coordinates, inspect output | Form libraries and equivalent handling unspecified | H | UNKNOWN | B |
| OVL-121 | Presentation repair | ANTH-013 | 4,17 U | Documentation required | Maintain slide relationships and inspect regenerated previews | Deck tooling and rendered QA unknown | H | UNKNOWN | B |
| OVL-122 | Workbook correctness | ANTH-019 | 4,12 U | Verify computed results | Recalculate formulas and inspect cached errors even on clean exit | Spreadsheet engine and equivalent checks unknown | H | UNKNOWN | B |
| OVL-123 | Generative art | ANTH-002 | 10,12 U | General reproducibility expectation | Implement seeded interactive viewer and compare variants | Creative controls and browser workflow unspecified | H | UNKNOWN | - |
| OVL-124 | Canvas artwork | ANTH-004 | 10,17 U | Project artifacts documented | Translate visual philosophy to refined PDF or PNG | Design composition and rendering practice unknown | H | UNKNOWN | - |
| OVL-125 | Animated assets | ANTH-015 | 10,12 U | General validation | Optimize palette and verify GIF dimensions, timing and weight | Animation helpers and platform practice unspecified | H | UNKNOWN | - |
| OVL-126 | Palette application | ANTH-003, ANTH-016 | 10,12 U | Consistent coding style only | Apply color and type hierarchy, inspect legibility | Fixed brand with font fallback versus selected or approved custom theme, visual policy unknown | R | UNKNOWN | - |
| OVL-127 | Portable web artifact | ANTH-017 | 4,10 U | npm available by project | Scaffold React and bundle single HTML via scripts | Bundling route and package availability unknown | H | UNKNOWN | B |
| OVL-128 | Visual direction | ANTH-009, IMP-001, UIUX-007 | 2,12 E | User needs and milestone usability | Fit visual emphasis to product and audience | Anthropic derives expressive brief, Impeccable distinguishes reading from persuasion, UIUX uses product rules | I | PARTIAL | - |
| OVL-129 | Component state | ADDY-013, ECC-006 | 3,10 E | Modularity required | Compose components and scope state to owners | Frontend boundaries and React hook patterns beyond general rule | I | PARTIAL | - |
| OVL-130 | Interaction states | ADDY-013, ANTH-009, ECC-006, IMP-001, UIUX-007 | 11,12 E | Failures tested and usability assessed | Inspect meaningful loading, empty, error or feedback states | Shared visible recovery concern, state lists and copy requirements vary | H | PARTIAL | - |
| OVL-131 | Responsive layout | ADDY-013, IMP-001, UIUX-006, UIUX-007 | 10,12 E | Usability verification | Adapt spacing and layout to viewport | Breakpoints, text measure or native safe areas more specific | H | PARTIAL | - |
| OVL-132 | Design memory | IMP-001 | 9,17 A | No systematic stable and dynamic split | Load product and design files once, honor update stop and fallback | Dedicated product truth and replaceable design state outside latest handoff | H | NONE | C |
| OVL-133 | Critique order | IMP-001 | 12,14 E | Milestone usability check | Separate judgment from detector evidence, disclose degraded isolation | Independent first pass and possible extra agents additional | H | PARTIAL | W |
| OVL-134 | Rendered inspection | IMP-001 | 4,12 E | Usability review expected | Detector and capture tooling with live service options | No established skill runtime, native review differs from browser automation | E | OP-GAP | B |
| OVL-135 | Banner production | UIUX-001 | 10,12 U | Project UI needs vary | Compose safe-zone HTML, capture exact viewport or return pending source | Campaign dimensions and capture route unknown | H | UNKNOWN | B |
| OVL-136 | Brand synchronization | UIUX-002 | 10,17 A | No installed skill tools | Node reads guidance, validates assets and syncs JSON or CSS | Sibling generation writes tokens, extraction guidance does not establish pixel analysis | E | NONE | B |
| OVL-137 | Design tokens | ADDY-013, UIUX-003, UIUX-007 | 10,12 U | Coding conventions established | Coordinate styles through reusable design values | UIUX 003 layers primitive, semantic and component levels, current visual conventions unknown | I | UNKNOWN | - |
| OVL-138 | Token checks | UIUX-003 | 4,12 A | General lint without skill infrastructure | Node emits CSS and detects hardcoded values | No established token generator or scanner, cannot prove visual quality | E | NONE | B |
| OVL-139 | Deck guidance | UIUX-003, UIUX-005 | 10,17 U | Project documentation | Use slide role, layout and copy guidance | Python ranking and markup checks distinct from HTML references, existing deck practice unknown | R | UNKNOWN | - |
| OVL-140 | Chart rendering | UIUX-005 | 4,17 U | Environment project dependent | Browser executes Chart.js | Library availability and recursive routing unresolved despite identifiable execution | E | UNKNOWN | B |
| OVL-141 | Identity assets | UIUX-004 | 3,10 U | Free tooling required | Search design references and generate logo or icon assets | Local Python lookup differs from provider generation, actual design workflow unknown | H | UNKNOWN | N |
| OVL-142 | External imagery | UIUX-004, IMP-001 | 4,16,18 A | No delegated spending or unplanned tools | Optional provider calls may send prompts or assets | No authorized standing integration, credentials and possible charges require distinction from local work | E | NONE | N |
| OVL-143 | Component setup | UIUX-006 | 4,10 E | Authorized npm configuration | Python invokes component commands or writes Tailwind config | No established specialized wrapper, registry and overwrite exposure | E | OP-GAP | B |
| OVL-144 | Ranked recommendations | UIUX-007 | 3,12 A | No installed design skill | Python ranks local CSV domains via BM25 and category rules, refine empty results | Structured lookup and fallback absent, ranking does not validate UI | E | NONE | - |
| OVL-145 | Design overrides | UIUX-007 | 9,17 A | Incremental handoffs without formal stable split | Optionally persist protected master, page overrides and preview | Dedicated hierarchy missing, preview may fetch fonts | E | NONE | C |
| OVL-146 | Repository graph | UA-010 | 4,9,18 D | Whole-repository comprehension expected, maps desired | Scan exclusions and fingerprints, reconcile cache, dispatch analysis and finalize graph | Missing incremental index and recovery machinery, retry and partial inventory checks cannot prove completeness | E | OP-GAP | W |
| OVL-147 | Graph retrieval | UA-001, UA-005, UA-008 | 4,9,18 E | Codex locates files and validates context | Query Node graph modes, follow matches to source | Missing indexed lookup, chat refines sparse hits, explain resolves symbols, onboarding expands topics | E | OP-GAP | C |
| OVL-148 | Retrieval validation | UA-001, UA-005 | 4,12 E | Inspect real repository and verify claims | Check stale positions or warnings and cite files or functions | Explicit freshness and citation protocol extra | H | PARTIAL | - |
| OVL-149 | Graph dashboard | UA-002 | 4,16 D | Maps desired, server authority reserved | Require graph then serve viewer or build Vite and report stop instructions | Viewer and tokenized service absent | E | NONE | B |
| OVL-150 | Impact overlay | UA-003 | 4,14 A | No maintained index or routine diff | Git diff plus persistent one-hop graph overlay | No graph impact mechanism, indirect effects may escape | E | NONE | C |
| OVL-151 | Domain graph | UA-004 | 2,4,9 A | Conversational terms without architecture index | Analyze graph or scan, preserve curated decisions and flag duplicates | Delegated reconciliation and apply failure stop additional | H | NONE | W |
| OVL-152 | Figma ingestion | UA-006 | 4,9,16 A | No design graph or skill integration | Tokenized REST scan, concurrent analysis, merge and launch | Node and pnpm, remote access and partial batch risk distinct | H | NONE | N |
| OVL-153 | Knowledge graph | UA-007 | 9,17 A | No cumulative indexed history | Python parses explicit links, agents infer claims and merge batches | Alias normalization and inferred relationships require review | H | NONE | W |
| OVL-154 | Onboarding tour | UA-008 | 4,17 E | README and component explanations | Order hotspots and source citations, save guide on request | Graph-directed route differs from comprehensive external documentation | H | PARTIAL | C |
| OVL-155 | Hosted graph | UA-009 | 4,16,18 A | No payment delegation, local-first and human push control | Authenticate, select visibility and upload compressed graph and origin metadata | Hosted Pro or Team requirement, stored credentials and external disclosure outside baseline | E | NONE | N |
| OVL-156 | Trigger optimization | ANTH-014 | 6,8 A | No installed skills or systematic prompt evaluation | Compare description activation on realistic queries with CLI tooling | Separate from output correctness, host support varies | E | NONE | W |
| OVL-157 | Repeatability metrics | ECC-005 | 12,18 A | Task acceptance and usage review | Score success within attempts separately from all attempts with chosen graders | Repeated agent reliability measures outside current testing | I | NONE | - |
| OVL-158 | Tool evaluation cases | ANTH-011 | 6,12 A | No MCP practice | Define ten independent verifiable questions for tools | Protocol-specific evaluation set differs from ordinary integration suite | I | NONE | - |
| OVL-159 | Failed repair limit | SUPER-009 | 6,13 E | Stop and report after three unsuccessful implementation attempts | Stop after three failed fixes and discuss architecture | Same retry ceiling for repairs, architectural discussion extra | I | FULL | - |
| OVL-160 | Challenge claims | SUPER-013, SUPER-006 | 5,16 E | Planner challenges unsupported assertions and escalates conflicts | Check asserted work or feedback against evidence before acceptance | Same evidentiary decision, direct repository procedure varies | I | FULL | - |
| OVL-161 | Alternatives | SUPER-001, KARP-001 | 3,5,16 E | Planner weighs relevant options and human selects consequential direction | Surface viable alternatives before committing | Equivalent comparison at decision level, language authority stays human | I | FULL | - |
| OVL-162 | Ticket integration | MATT-007 | 4,7,16 C | No agent remote push, destructive changes gated | Reset wrong bases, merge via worker, conditionally open draft PR and clean up | Integration automation outside manual Git boundary | H | NONE | R |
| OVL-163 | Descriptor packaging | ANTH-014 | 4,6 A | No active skill lifecycle | Python checks metadata and packages archive | No established package validation, structure cannot establish behavior | E | NONE | B |
| OVL-164 | MCP grading | ANTH-011 | 6,12,18 A | No MCP evaluation | Python evaluator drives stdio or remote transport plus model calls | Even local transport can incur remote grading and credential costs | E | NONE | N |
| OVL-165 | API probes | ANTH-005 | 3,18 U | Conditional benchmarks on expensive workloads | Probe latency or retry authenticated requests, compare prefixes locally | No evidence of provider testing, local diff and live measurement differ | E | UNKNOWN | N |
| OVL-166 | Post-edit UI checks | IMP-001 | 4,12 E | Static tools and usability assessment | Registered hook can inspect edits under matching configuration | Missing automatic design checks, intent still needs judgment | E | OP-GAP | B |
| OVL-167 | Post-edit code checks | ECC-011 | 4,12 E | Formatting and type tools by stack | ECC C5 can invoke Prettier and tsc on matched edits | Package-level optional hook distinct from verification instructions, enforcement uncertain | E | OP-GAP | B |
| OVL-168 | Session markers | ECC-004, ECC-009 | 9 E | Manual context transfer | ECC C2 can create dated template, note compaction and list recent paths | Shared package hooks missing, placeholders and pointers cannot restore content | E | OP-GAP | C |
| OVL-169 | Pipeline policy | ADDY-004 | 4,12,19 D | Local verification, automated pipeline desired | Run on PR and main pushes with failed merges blocked | Event and integration policy absent independently of runner availability | I | NONE | B |
| OVL-170 | Launch specialists | ADDY-022 | 4,19,20 C | Single agent default with exceptional worker approval | Ship command requests parallel specialist checks | Command-specific fan-out beyond direct readiness instructions | H | NONE | W |
| OVL-171 | Untrusted evidence | ADDY-009, ADDY-023, ADDY-003 | 4,6 U | Sandbox and credential controls | Treat errors, fetched text or page content as data | No explicit equivalent instruction handling established by sandbox | I | UNKNOWN | - |
| OVL-172 | Independent review dispatch | SUPER-008, SUPER-007 | 12,14,20 C | Same-agent verification, fresh MVP review desired | Dispatch separate reviewer against brief or diff | Distinct host action beyond review method, task and final review differ | H | NONE | W |
| OVL-173 | Office validation | ANTH-008, ANTH-013, ANTH-019 | 4,12 U | Project checks depend on stack | Python validation and LibreOffice wrappers separate conversion from checks | Native Windows fallback parity unverified, workbook replacement and slide cleanup have write risks | E | UNKNOWN | B |
| OVL-174 | Recurring jobs | MATT-022 | 15,20 D | Manual execution cycle | Offer scheduled jobs on supporting hosts | No standing scheduler for agent work, launch authority remains human | E | NONE | W |
| OVL-175 | Visual comparison | ADDY-003 | 2,12 C | Web acceptance may use reference material | Compare screenshots with expected appearance | Same visual comparison when invoked, capture authorization and browser diagnostics separate | H | FULL | B |
| OVL-176 | Readiness audit | ADDY-022 | 12,19 E | Planner audits completion, requires all known bugs resolved | Check launch readiness and recovery evidence | Shared final review, operational launch evidence does not establish complete defect closure | I | PARTIAL | - |
| OVL-177 | Retry escalation | MATT-026 | 6,15,16 E | Codex stops after three failures and reports | Cap runner retries and return control to human | Similar limit principle but runner policy and trigger handling differ | I | PARTIAL | W |

## 4. Skill coverage index

| Phase 02 | Directory | Capability records |
|---|---|---|
| ADDY-001 | accessibility-engineering | OVL-077, OVL-078, OVL-079 |
| ADDY-002 | api-and-interface-design | OVL-019, OVL-020 |
| ADDY-003 | browser-testing-with-devtools | OVL-075, OVL-171, OVL-175 |
| ADDY-004 | ci-cd-and-automation | OVL-034, OVL-035, OVL-169 |
| ADDY-005 | code-review-and-quality | OVL-091, OVL-092 |
| ADDY-006 | code-simplification | OVL-060, OVL-061, OVL-063, OVL-064 |
| ADDY-007 | constraint-driven-development | OVL-032, OVL-033 |
| ADDY-008 | context-engineering | OVL-043, OVL-044, OVL-045 |
| ADDY-009 | debugging-and-error-recovery | OVL-083, OVL-084, OVL-086, OVL-171 |
| ADDY-010 | deprecation-and-migration | OVL-066 |
| ADDY-011 | documentation-and-adrs | OVL-018, OVL-099 |
| ADDY-012 | doubt-driven-development | OVL-094 |
| ADDY-013 | frontend-ui-engineering | OVL-077, OVL-129, OVL-130, OVL-131, OVL-137 |
| ADDY-014 | git-workflow-and-versioning | OVL-028, OVL-029, OVL-097 |
| ADDY-015 | idea-refine | OVL-001, OVL-005, OVL-006 |
| ADDY-016 | incremental-implementation | OVL-037, OVL-038, OVL-067, OVL-070 |
| ADDY-017 | interview-me | OVL-001, OVL-002 |
| ADDY-018 | observability-and-instrumentation | OVL-087 |
| ADDY-019 | performance-optimization | OVL-088 |
| ADDY-020 | planning-and-task-breakdown | OVL-007, OVL-036, OVL-037, OVL-038, OVL-039 |
| ADDY-021 | security-and-hardening | OVL-089, OVL-090 |
| ADDY-022 | shipping-and-launch | OVL-098, OVL-170, OVL-176 |
| ADDY-023 | source-driven-development | OVL-010, OVL-011, OVL-013, OVL-171 |
| ADDY-024 | spec-driven-development | OVL-016, OVL-017, OVL-036 |
| ADDY-025 | test-driven-development | OVL-068, OVL-069, OVL-070 |
| ADDY-026 | using-agent-skills | OVL-046, OVL-047, OVL-050, OVL-080 |
| KARP-001 | karpathy-guidelines | OVL-041, OVL-050, OVL-051, OVL-060, OVL-061, OVL-062, OVL-080, OVL-161 |
| ANTH-001 | academy-guide | OVL-110 |
| ANTH-002 | algorithmic-art | OVL-123 |
| ANTH-003 | brand-guidelines | OVL-126 |
| ANTH-004 | canvas-design | OVL-124 |
| ANTH-005 | claude-api | OVL-010, OVL-014, OVL-165 |
| ANTH-006 | discernment-nudge | OVL-111 |
| ANTH-007 | doc-coauthoring | OVL-115, OVL-116 |
| ANTH-008 | docx | OVL-119, OVL-173 |
| ANTH-009 | frontend-design | OVL-128, OVL-130 |
| ANTH-010 | internal-comms | OVL-118 |
| ANTH-011 | mcp-builder | OVL-109, OVL-158, OVL-164 |
| ANTH-012 | pdf | OVL-120 |
| ANTH-013 | pptx | OVL-121, OVL-173 |
| ANTH-014 | skill-creator | OVL-107, OVL-108, OVL-156, OVL-163 |
| ANTH-015 | slack-gif-creator | OVL-125 |
| ANTH-016 | theme-factory | OVL-126 |
| ANTH-017 | web-artifacts-builder | OVL-127 |
| ANTH-018 | webapp-testing | OVL-075, OVL-076 |
| ANTH-019 | xlsx | OVL-122, OVL-173 |
| ECC-001 | backend-patterns | OVL-023 |
| ECC-002 | clickhouse-io | OVL-024 |
| ECC-003 | coding-standards | OVL-060, OVL-065 |
| ECC-004 | continuous-learning | OVL-056, OVL-057, OVL-168 |
| ECC-005 | eval-harness | OVL-107, OVL-157 |
| ECC-006 | frontend-patterns | OVL-077, OVL-129, OVL-130 |
| ECC-007 | project-guidelines-example | OVL-043, OVL-065, OVL-068, OVL-071 |
| ECC-008 | security-review | OVL-089 |
| ECC-009 | strategic-compact | OVL-058, OVL-059, OVL-168 |
| ECC-010 | tdd-workflow | OVL-068, OVL-069, OVL-071, OVL-072 |
| ECC-011 | verification-loop | OVL-034, OVL-082, OVL-093, OVL-167 |
| MATT-001 | ask-matt | OVL-046 |
| MATT-002 | code-review | OVL-091, OVL-093 |
| MATT-003 | codebase-design | OVL-019, OVL-021, OVL-073 |
| MATT-004 | diagnosing-bugs | OVL-083, OVL-084, OVL-085 |
| MATT-005 | domain-modeling | OVL-015, OVL-018 |
| MATT-006 | grill-with-docs | OVL-001, OVL-003, OVL-015, OVL-018 |
| MATT-007 | implement-spec | OVL-103, OVL-104, OVL-162 |
| MATT-008 | implement | OVL-048, OVL-068, OVL-070 |
| MATT-009 | improve-codebase-architecture | OVL-018, OVL-021, OVL-022 |
| MATT-010 | pr | OVL-095 |
| MATT-011 | prototype | OVL-025 |
| MATT-012 | research | OVL-010, OVL-012 |
| MATT-013 | retro | OVL-101 |
| MATT-014 | setup-matt-pocock-skills | OVL-027 |
| MATT-015 | tdd | OVL-068, OVL-069, OVL-073 |
| MATT-016 | to-spec | OVL-016, OVL-044 |
| MATT-017 | to-tickets | OVL-036, OVL-037, OVL-038, OVL-039, OVL-066 |
| MATT-018 | triage | OVL-008, OVL-009 |
| MATT-019 | wayfinder | OVL-039, OVL-040 |
| MATT-020 | wizard | OVL-026 |
| MATT-021 | claude-handoff | OVL-053, OVL-054 |
| MATT-022 | ea | OVL-054, OVL-055, OVL-174 |
| MATT-023 | loop-me | OVL-105 |
| MATT-024 | perfect-docs | OVL-099, OVL-100 |
| MATT-025 | setup-ts-deep-modules | OVL-031 |
| MATT-026 | software-factory | OVL-035, OVL-106, OVL-177 |
| MATT-027 | writing-beats | OVL-115 |
| MATT-028 | writing-fragments | OVL-117 |
| MATT-029 | writing-shape | OVL-115 |
| MATT-030 | git-guardrails-claude-code | OVL-030 |
| MATT-031 | migrate-to-shoehorn | OVL-074 |
| MATT-032 | scaffold-exercises | OVL-114 |
| MATT-033 | grill-me | OVL-001, OVL-003 |
| MATT-034 | grilling | OVL-001, OVL-003 |
| MATT-035 | handoff | OVL-053 |
| MATT-036 | teach | OVL-113 |
| MATT-037 | to-questionnaire | OVL-004 |
| MATT-038 | wait-what | OVL-112 |
| MATT-039 | writing-for-agents | OVL-041, OVL-043, OVL-045 |
| SUPER-001 | brainstorming | OVL-001, OVL-002, OVL-007, OVL-044, OVL-161 |
| SUPER-002 | diagnosing-superpowers | OVL-102 |
| SUPER-003 | dispatching-parallel-agents | OVL-103 |
| SUPER-004 | executing-plans | OVL-048, OVL-049 |
| SUPER-005 | finishing-a-development-branch | OVL-096 |
| SUPER-006 | receiving-code-review | OVL-051, OVL-052, OVL-160 |
| SUPER-007 | requesting-code-review | OVL-091, OVL-092, OVL-093, OVL-172 |
| SUPER-008 | subagent-driven-development | OVL-048, OVL-104, OVL-172 |
| SUPER-009 | systematic-debugging | OVL-083, OVL-084, OVL-085, OVL-086, OVL-159 |
| SUPER-010 | test-driven-development | OVL-068, OVL-069, OVL-070 |
| SUPER-011 | using-git-worktrees | OVL-029 |
| SUPER-012 | using-superpowers | OVL-046 |
| SUPER-013 | verification-before-completion | OVL-080, OVL-081, OVL-160 |
| SUPER-014 | writing-plans | OVL-037, OVL-041, OVL-042 |
| SUPER-015 | writing-skills | OVL-107, OVL-108 |
| IMP-001 | impeccable | OVL-077, OVL-128, OVL-130, OVL-131, OVL-132, OVL-133, OVL-134, OVL-142, OVL-166 |
| UIUX-001 | banner-design | OVL-135 |
| UIUX-002 | brand | OVL-136 |
| UIUX-003 | design-system | OVL-137, OVL-138, OVL-139 |
| UIUX-004 | design | OVL-141, OVL-142 |
| UIUX-005 | slides | OVL-139, OVL-140 |
| UIUX-006 | ui-styling | OVL-077, OVL-131, OVL-143 |
| UIUX-007 | ui-ux-pro-max | OVL-077, OVL-128, OVL-130, OVL-131, OVL-137, OVL-144, OVL-145 |
| UA-001 | understand-chat | OVL-147, OVL-148 |
| UA-002 | understand-dashboard | OVL-149 |
| UA-003 | understand-diff | OVL-150 |
| UA-004 | understand-domain | OVL-151 |
| UA-005 | understand-explain | OVL-147, OVL-148 |
| UA-006 | understand-figma | OVL-152 |
| UA-007 | understand-knowledge | OVL-153 |
| UA-008 | understand-onboard | OVL-147, OVL-154 |
| UA-009 | understand-publish | OVL-155 |
| UA-010 | understand | OVL-103, OVL-146 |

## 5. Development cycle coverage

Counts follow FULL / PARTIAL / IMPLICIT / NONE / OP-GAP / UNKNOWN order. Rows overlap because a comparison can involve several sections. Filter §3 by cycle number for the complete evidence set.

| Phase 01 | Counts | Assessment |
|---|---|---|
| §1 | 2 / 2 / 1 / 0 / 0 / 1 | Conversational discovery and approval are established. Viability screening remains informal. Conditional reuse does not imply a comprehensive free-solution search. |
| §2 | 3 / 9 / 0 / 2 / 0 / 0 | Clarification and Markdown continuity coexist with organic scope. Explicit contracts, terminology and delta records differ. Acceptance may be strengthened, never weakened. Research also requires methodological scrutiny and manual verification. Developer acceptance is final. |
| §3 | 2 / 11 / 0 / 2 / 1 / 4 | The developer chooses language after comparison. Interface depth, storage recipes and version grounding add specificity. No general assurance of systematic license, security or version screening. |
| §4 | 2 / 12 / 0 / 15 / 14 / 9 | Windows, IDE, Conda, npm, .env protection and Git form the operating context. Shell permissions are evaluated for additional access. Worktrees, hooks, pipelines and graph services have distinct prerequisites. |
| §5 | 4 / 9 / 0 / 2 / 0 / 4 | The planner evaluates reports and drafts prompts. Comparison and evidentiary challenge match. Interview cadence, feedback checks and transfer automation differ. |
| §6 | 4 / 7 / 0 / 13 / 0 / 2 | Codex handles bounded implementation in one execution and reports results, commands, deviations and unknowns. Skill activation and evaluator infrastructure are absent. |
| §7 | 2 / 6 / 1 / 2 / 0 / 1 | Sequential milestones include dependencies and early risk checks. Duration and prompt size guide granularity informally. Linked issues do not establish critical path or Gantt analysis. |
| §8 | 2 / 3 / 0 / 1 / 0 / 0 | Comprehensive English prompts distinguish tasks, constraints and failure handling. Concrete path plans and persistent retrieval rules differ from delegated discovery. No established compression budget. |
| §9 | 0 / 4 / 0 / 11 / 5 / 2 | Incremental Markdown and transition validation are established. Approximately ten executions is descriptive. Pointers, counters, caches, historical wikis and graphs preserve different evidence. |
| §10 | 3 / 15 / 0 / 2 / 1 / 10 | Readability and minimal edits match. Approval controls obsolete removal. Hidden paths, migration staging and immutable conventions need separate comparison. |
| §11 | 1 / 10 / 0 / 2 / 1 / 1 | Unit, integration, synthetic failure cases and whole-suite checks are expected. Test-first order and coverage floors are distinct. Centralized test location remains desired. |
| §12 | 3 / 18 / 0 / 8 / 7 / 8 | Codex verifies and the planner maps acceptance. Usability is assessed each milestone. Fresh command evidence and accessibility instrumentation go further. Research reproduction remains conditional on instruction. |
| §13 | 2 / 4 / 0 / 0 / 0 / 0 | Causal repairs and retry limits align. Ranked hypotheses and operational telemetry extend the log requirement. Persistent failures after two prompts have a separate failed-approach recording condition. |
| §14 | 1 / 4 / 0 / 5 / 0 / 0 | Critical findings stop progress. Fresh MVP review and severity reporting remain desired. Neither diff inspection nor independent review dispatch follows from that stop rule. |
| §15 | 0 / 7 / 0 / 3 / 0 / 0 | The planner watches for unproductive cycles. Dates, deviation records and formal closure matter. Routine reports do not require a new milestone audit or reopening closed milestones. |
| §16 | 3 / 10 / 0 / 5 / 1 / 1 | Minor reversible decisions remain bounded. Consequential changes and invalidated approvals return to the developer. Dated rationale is desired. Recording a ruling cannot confer authority. |
| §17 | 0 / 12 / 0 / 5 / 0 / 9 | Continuous external Markdown, README, AGENTS, instructions and history are expected despite reported gaps. Graph tours and format-specific production do not establish comprehensive component documentation. |
| §18 | 0 / 3 / 0 / 7 / 4 / 2 | Post-execution usage review and conditional benchmarking exist. Counter reminders do not measure token categories. Budgets and shorter development time remain desired. |
| §19 | 0 / 7 / 0 / 3 / 0 / 0 | Final planner audit, known bug closure, dependency and security checks and reproducibility remain controlling. Security is the penultimate milestone. Tag or archive and history are desired closure practices, without a separate final handoff. |
| §20 | 0 / 5 / 0 / 12 / 1 / 0 | Manual iteration and single-agent default remain central. Excessive prompts, weak planner debugging and inadequate documentation are reported concerns. Automation, category adaptations and better discovery remain aims. |

## 6. Cross-package overlap

The 52 shared groups below reuse the register IDs. Each inherits its cited cycle, behavior, operations and rationale from §3. Shared steps stop at the named outcome. Adjacent variants retain separate records.

| Group | Common step | Contributors | Verdict |
|---|---|---|---|
| OVL-001 | Clarify intent | ADDY-015, ADDY-017, MATT-006, MATT-033, MATT-034, SUPER-001 | FULL |
| OVL-002 | Serial interviews | ADDY-017, SUPER-001 | PARTIAL |
| OVL-007 | Plan before building | SUPER-001, ADDY-020 | FULL |
| OVL-010 | Primary evidence | ADDY-023, MATT-012, ANTH-005 | PARTIAL |
| OVL-016 | Specification | ADDY-024, MATT-016 | PARTIAL |
| OVL-018 | Decision history | ADDY-011, MATT-005, MATT-006, MATT-009 | PARTIAL |
| OVL-019 | Interface contracts | MATT-003, ADDY-002 | PARTIAL |
| OVL-029 | Workspace isolation | ADDY-014, SUPER-011 | OP-GAP |
| OVL-034 | Ordered checks | ADDY-004, ECC-011 | PARTIAL |
| OVL-035 | Pipeline gates | ADDY-004, MATT-026 | OP-GAP |
| OVL-036 | Dependency ordering | ADDY-020, ADDY-024, MATT-017 | FULL |
| OVL-037 | Size for one execution | ADDY-016, ADDY-020, MATT-017, SUPER-014 | IMPLICIT |
| OVL-038 | Vertical slicing | ADDY-016, ADDY-020, MATT-017 | PARTIAL |
| OVL-039 | Linked tracking | ADDY-020, MATT-017, MATT-019 | PARTIAL |
| OVL-041 | Verifiable briefs | SUPER-014, MATT-039, KARP-001 | FULL |
| OVL-043 | Standing guidance | ADDY-008, MATT-039, ECC-007 | PARTIAL |
| OVL-044 | Inspect before change | ADDY-008, SUPER-001, MATT-016 | FULL |
| OVL-045 | Selective loading | ADDY-008, MATT-039 | PARTIAL |
| OVL-046 | Skill routing | ADDY-026, MATT-001, SUPER-012 | NONE |
| OVL-048 | Execution preflight | SUPER-004, SUPER-008, MATT-008 | PARTIAL |
| OVL-050 | Scope control | KARP-001, ADDY-026 | FULL |
| OVL-051 | Ambiguity handling | KARP-001, SUPER-006 | PARTIAL |
| OVL-060 | Simple readable changes | KARP-001, ECC-003, ADDY-006 | FULL |
| OVL-061 | Narrow preservation | KARP-001, ADDY-006 | FULL |
| OVL-066 | Staged replacement | ADDY-010, MATT-017 | PARTIAL |
| OVL-068 | Test-first loop | ADDY-025, ECC-010, MATT-008, MATT-015, SUPER-010, ECC-007 | NONE |
| OVL-069 | Refactoring gate | ADDY-025, ECC-010, SUPER-010, MATT-015 | PARTIAL |
| OVL-070 | Suite completion | ADDY-016, ADDY-025, MATT-008, SUPER-010 | FULL |
| OVL-075 | Browser journeys | ADDY-003, ANTH-018 | PARTIAL |
| OVL-077 | Accessible interaction | ADDY-001, ADDY-013, ECC-006, UIUX-006, UIUX-007, IMP-001 | PARTIAL |
| OVL-080 | Evidence before completion | SUPER-013, ADDY-026, KARP-001 | FULL |
| OVL-083 | Root cause repair | ADDY-009, MATT-004, SUPER-009 | FULL |
| OVL-084 | Regression timing | ADDY-009, MATT-004, SUPER-009 | PARTIAL |
| OVL-085 | Hypothesis tests | MATT-004, SUPER-009 | PARTIAL |
| OVL-086 | Diagnostic evidence | ADDY-009, SUPER-009 | PARTIAL |
| OVL-089 | Security assessment | ADDY-021, ECC-008 | PARTIAL |
| OVL-091 | Dedicated review | ADDY-005, MATT-002, SUPER-007 | NONE |
| OVL-092 | Critical stop | ADDY-005, SUPER-007 | FULL |
| OVL-093 | Diff review | MATT-002, SUPER-007, ECC-011 | NONE |
| OVL-099 | Documentation validation | ADDY-011, MATT-024 | PARTIAL |
| OVL-103 | Parallel dispatch | SUPER-003, MATT-007, UA-010 | NONE |
| OVL-104 | Delegated delivery | SUPER-008, MATT-007 | NONE |
| OVL-107 | Agent evaluation design | ECC-005, ANTH-014, SUPER-015 | NONE |
| OVL-108 | Instruction trials | ANTH-014, SUPER-015 | NONE |
| OVL-115 | Guided writing | ANTH-007, MATT-027, MATT-029 | PARTIAL |
| OVL-128 | Visual direction | ANTH-009, IMP-001, UIUX-007 | PARTIAL |
| OVL-129 | Component state | ADDY-013, ECC-006 | PARTIAL |
| OVL-130 | Interaction states | ADDY-013, ANTH-009, ECC-006, IMP-001, UIUX-007 | PARTIAL |
| OVL-131 | Responsive layout | ADDY-013, IMP-001, UIUX-006, UIUX-007 | PARTIAL |
| OVL-137 | Design tokens | ADDY-013, UIUX-003, UIUX-007 | UNKNOWN |
| OVL-142 | External imagery | UIUX-004, IMP-001 | NONE |
| OVL-161 | Alternatives | SUPER-001, KARP-001 | FULL |

**Variant boundaries**

- OVL-001–OVL-004 separate conversation from serial guessing, grouped decision trees and recipient questionnaires. A wrapper inherits the called interview. It supplies no additional proof of completion.
- OVL-016, OVL-036–OVL-042 distinguish modular specifications, dependencies, runnable slices, linked tickets and file-specific briefs. OVL-048 does not make a ticket executor equivalent to the planner. OVL-103 and OVL-104 also differ in concurrency and reviewer identity.
- OVL-034, OVL-035, OVL-167 and OVL-169 separate local verification, job automation, edit events and protected integration policy. ECC C5 is package context, not mandatory invocation by ECC-011. OVL-033 consumes reports, while OVL-079 produces scanner evidence.
- OVL-068–OVL-073 separate test order, refactoring, suite scope, coverage and test quality. Matt can reserve refactoring for review. OVL-083 and OVL-159 distinguish root cause from the number of repair attempts.
- OVL-091–OVL-094 and OVL-172 separate review scope, critical disposition, inspected revisions, blind challenge and dispatch. A fresh agent, separate human reviewer and new Codex conversation have different access and independence.
- OVL-043, OVL-055–OVL-059 and OVL-168 distinguish authored guidance, accumulated history, event signals and path markers. OVL-146–OVL-154 use derived indexes. A retrieved node, inferred relationship and authored decision have different evidentiary weight.
- OVL-077–OVL-079 and OVL-128–OVL-145 separate interaction quality from inspection, design lookup, visual judgment, token production and capture. ADDY-013 cites WCAG 2.1 AA for construction, ADDY-001 uses 2.2 AA for audits. Impeccable retains brief-specific judgment. UIUX-007 ranking and UIUX-003 validation answer different questions.
- OVL-107, OVL-108 and OVL-156–OVL-158 separate task behavior, subagent trials, activation, repeated success and tool cases. ANTH-014 describes weaker sequential self-testing on one host. SUPER-015 pressure trials do not establish an equivalent solo route. MCP grading in OVL-164 has a separate external dependency.

## 7. Additional capability and operational gap register

One principal difference per comparison for navigation. Secondary differences remain in §3. These 133 differences carry no presumption of value or approval.

| Difference | Class | Records |
|---|---|---|
| Missing method or decision rule | PARTIAL | OVL-002, OVL-003, OVL-008, OVL-009, OVL-010, OVL-011, OVL-019, OVL-020, OVL-021, OVL-022, OVL-023, OVL-025, OVL-028, OVL-038, OVL-045, OVL-048, OVL-049, OVL-051, OVL-052, OVL-058, OVL-062, OVL-065, OVL-066, OVL-067, OVL-088, OVL-096, OVL-097, OVL-112, OVL-128, OVL-129, OVL-131, OVL-176, OVL-177 |
| Missing method or decision rule | NONE | OVL-046, OVL-056, OVL-068 |
| Missing formalization | PARTIAL | OVL-004, OVL-006, OVL-012, OVL-015, OVL-016, OVL-018, OVL-039, OVL-042, OVL-053, OVL-095, OVL-100, OVL-101, OVL-105, OVL-115, OVL-154 |
| Missing formalization | IMPLICIT | OVL-005, OVL-037 |
| Verification or enforcement | PARTIAL | OVL-032, OVL-034, OVL-063, OVL-069, OVL-072, OVL-073, OVL-075, OVL-077, OVL-078, OVL-081, OVL-082, OVL-084, OVL-085, OVL-086, OVL-089, OVL-094, OVL-099, OVL-116, OVL-130, OVL-133, OVL-148 |
| Verification or enforcement | NONE | OVL-071, OVL-091, OVL-093, OVL-102, OVL-107, OVL-108, OVL-138, OVL-156, OVL-157, OVL-158, OVL-163, OVL-169, OVL-172 |
| Verification or enforcement | OP-GAP | OVL-030, OVL-031, OVL-033, OVL-035, OVL-079, OVL-134, OVL-166, OVL-167 |
| Automation | NONE | OVL-027, OVL-047, OVL-054, OVL-064, OVL-098, OVL-103, OVL-104, OVL-106, OVL-136, OVL-162, OVL-170, OVL-174 |
| Automation | OP-GAP | OVL-059, OVL-076, OVL-143 |
| Specialized functionality | PARTIAL | OVL-026, OVL-087 |
| Specialized functionality | NONE | OVL-109, OVL-142, OVL-144, OVL-149, OVL-152, OVL-155, OVL-164 |
| Specialized functionality | OP-GAP | OVL-029, OVL-147 |
| Persistent infrastructure | PARTIAL | OVL-043 |
| Persistent infrastructure | NONE | OVL-017, OVL-055, OVL-057, OVL-132, OVL-145, OVL-150, OVL-151, OVL-153 |
| Persistent infrastructure | OP-GAP | OVL-013, OVL-146, OVL-168 |

Unresolved and excluded from gap counts — OVL-014, OVL-024, OVL-040, OVL-074, OVL-110, OVL-111, OVL-113, OVL-114, OVL-117, OVL-118, OVL-119, OVL-120, OVL-121, OVL-122, OVL-123, OVL-124, OVL-125, OVL-126, OVL-127, OVL-135, OVL-137, OVL-139, OVL-140, OVL-141, OVL-165, OVL-171, OVL-173.

## 8. Potential conflict references

Questions for later analysis only. Section numbers include controlling constraints even when the comparison itself concerns another section. Flags identify primary tensions, with additional intersections below.

**H** · §§2, 5–6, 15–16 · Decision timing — grouped questions, unaffected work before reporting, approval of strategic changes and human checkpoints.

OVL-002, OVL-007, OVL-016, OVL-018, OVL-046, OVL-048, OVL-049, OVL-051, OVL-054, OVL-068, OVL-086, OVL-104, OVL-105, OVL-106, OVL-132.

Sources — ADDY-009, ADDY-011, ADDY-017, ADDY-020, ADDY-024, ADDY-025, ADDY-026, ECC-007, ECC-010, IMP-001, KARP-001, MATT-001, MATT-005, MATT-006, MATT-007, MATT-008, MATT-009, MATT-015, MATT-016, MATT-021, MATT-022, MATT-023, MATT-026, SUPER-001, SUPER-004, SUPER-006, SUPER-008, SUPER-009, SUPER-010, SUPER-012.

**W** · §§6–7, 12, 18, 20 · Worker lifecycle — manual transfer, same-agent checks, sequential work and approved temporary exceptions only. Examine independence, recurring work and termination before consolidated reporting.

OVL-003, OVL-022, OVL-054, OVL-068, OVL-094, OVL-102, OVL-103, OVL-104, OVL-106, OVL-108, OVL-116, OVL-133, OVL-146, OVL-151, OVL-152, OVL-153, OVL-156, OVL-170, OVL-172, OVL-174, OVL-177.

Sources — ADDY-012, ADDY-022, ADDY-025, ANTH-007, ANTH-014, ECC-007, ECC-010, IMP-001, MATT-006, MATT-007, MATT-008, MATT-009, MATT-015, MATT-021, MATT-022, MATT-026, MATT-033, MATT-034, SUPER-002, SUPER-003, SUPER-007, SUPER-008, SUPER-010, SUPER-015, UA-004, UA-006, UA-007, UA-010.

**R** · §§4, 16, 19 · Repository authority — milestone commits, resets, deletion, issue publication, PRs and human-only remote pushes. Local drafting and actual publication differ.

OVL-009, OVL-026, OVL-028, OVL-029, OVL-039, OVL-048, OVL-067, OVL-095, OVL-096, OVL-097, OVL-104, OVL-106, OVL-108, OVL-162, OVL-163.

Sources — ADDY-014, ADDY-016, ADDY-020, ANTH-014, MATT-007, MATT-008, MATT-010, MATT-017, MATT-018, MATT-019, MATT-020, MATT-026, SUPER-004, SUPER-005, SUPER-008, SUPER-011, SUPER-015.

**B** · §§3–4, 16, 20 · Environment and permission — new dependencies, unplanned tools, outside writes, destructive cleanup, host hooks, screenshots, supervised processes and reserved servers or ports.

OVL-006, OVL-013, OVL-026, OVL-027, OVL-029, OVL-030, OVL-031, OVL-033, OVL-035, OVL-039, OVL-047, OVL-053, OVL-054, OVL-057, OVL-059, OVL-064, OVL-074, OVL-075, OVL-076, OVL-079, OVL-095, OVL-098, OVL-108, OVL-109, OVL-114, OVL-119, OVL-120, OVL-121, OVL-122, OVL-127, OVL-134, OVL-135, OVL-136, OVL-138, OVL-140, OVL-143, OVL-145, OVL-149, OVL-150, OVL-152, OVL-155, OVL-156, OVL-162, OVL-163, OVL-166, OVL-167, OVL-168, OVL-169, OVL-173, OVL-175.

Sources — ADDY-001, ADDY-003, ADDY-004, ADDY-006, ADDY-007, ADDY-014, ADDY-015, ADDY-020, ADDY-022, ADDY-023, ADDY-026, ANTH-008, ANTH-011, ANTH-012, ANTH-013, ANTH-014, ANTH-017, ANTH-018, ANTH-019, ECC-004, ECC-009, ECC-011, IMP-001, MATT-007, MATT-010, MATT-014, MATT-017, MATT-019, MATT-020, MATT-021, MATT-022, MATT-025, MATT-026, MATT-030, MATT-031, MATT-032, MATT-035, SUPER-011, SUPER-015, UA-002, UA-003, UA-006, UA-009, UIUX-001, UIUX-002, UIUX-003, UIUX-005, UIUX-006, UIUX-007.

**C** · §§4, 8–9, 17–18 · Context authority — selective loading versus comprehensive repeated prompts, stale pointers, latest handoff versus conversation changes and retained private state.

OVL-013, OVL-043, OVL-045, OVL-046, OVL-053, OVL-055, OVL-056, OVL-057, OVL-059, OVL-101, OVL-132, OVL-145, OVL-146, OVL-147, OVL-150, OVL-152, OVL-154, OVL-155, OVL-156, OVL-168.

Sources — ADDY-008, ADDY-023, ADDY-026, ANTH-014, ECC-004, ECC-007, ECC-009, IMP-001, MATT-001, MATT-013, MATT-021, MATT-022, MATT-035, MATT-039, SUPER-012, UA-001, UA-003, UA-005, UA-006, UA-008, UA-009, UA-010, UIUX-007.

**T** · §§6, 10–11, 16 · Implementation boundaries — post-code tests, placeholder prohibition, controlled deletion, scope and timing of optimization or reversion.

OVL-025, OVL-049, OVL-062, OVL-064, OVL-066, OVL-067, OVL-068, OVL-069, OVL-076, OVL-084, OVL-088, OVL-096, OVL-127, OVL-162.

Sources — ADDY-006, ADDY-009, ADDY-010, ADDY-016, ADDY-019, ADDY-025, ANTH-017, ANTH-018, ECC-007, ECC-010, KARP-001, MATT-004, MATT-007, MATT-008, MATT-011, MATT-015, MATT-017, SUPER-004, SUPER-005, SUPER-009, SUPER-010.

**N** · §§1–4, 16, 18 · External processing — distinguish allowed internet use from credentials, data exposure, account rights, unplanned tools and strict zero expenditure.

OVL-010, OVL-011, OVL-013, OVL-014, OVL-035, OVL-075, OVL-079, OVL-108, OVL-110, OVL-113, OVL-127, OVL-134, OVL-141, OVL-142, OVL-143, OVL-145, OVL-146, OVL-149, OVL-152, OVL-155, OVL-156, OVL-164, OVL-165.

Sources — ADDY-001, ADDY-003, ADDY-004, ADDY-023, ANTH-001, ANTH-005, ANTH-011, ANTH-014, ANTH-017, ANTH-018, IMP-001, MATT-012, MATT-026, MATT-036, SUPER-015, UA-002, UA-006, UA-009, UA-010, UIUX-004, UIUX-006, UIUX-007.

## 9. Resource implications and limitations

Apply these qualitative profiles to the cited families and §3 types. Effects are plausible inferences, never measured savings. The baseline is one agent, zero expenditure and undisclosed hardware.

| Scope | Potential gain | Cost, reliability and maintenance exposure |
|---|---|---|
| I and R, especially OVL-001–OVL-024 and OVL-036–OVL-052 | Explicit decisions and examples may reduce rework | More prompt context, questions and human reading. Standing rules can become inconsistent with current decisions. No evidence that a smaller prompt preserves required completeness. |
| H and E, especially OVL-026–OVL-035 and OVL-166–OVL-169 | Repeatable checks can surface failures earlier | Windows shell compatibility, runtime installation, CI minutes, storage, process startup per edit, failed jobs and tool updates. A failing exit needs a caller that actually stops. |
| B and R flags | Reproducible environments and isolated changes may simplify recovery | Copies, disk use, setup latency, backup and cleanup, elevated access and supervision. A listening port does not prove health. Hooks may mutate data even on reads. |
| C flag and OVL-146–OVL-155 | Targeted retrieval might avoid repeated exploration | Repeated reads were not reported as observed waste. Initial scans, model batches, cache validation, index storage, citation checks and stale or incomplete graphs can add cost. Graphify and Ponytail are confirmed future installations only. Comparative savings and coexistence remain unknown. |
| OVL-063–OVL-099 | Regression and negative cases may improve fault detection | Full-suite runs, test fixtures, browser binaries, realistic targets, human accessibility checks, telemetry volume and flaky timing require maintenance. Coverage and a clean scan cannot prove correctness. |
| W and H flags, OVL-101–OVL-108 | Additional perspectives or concurrency may expose omissions or reduce elapsed time | Repeated context, model calls, synchronization, integration, transcript review, supervision and shutdown can raise total consumption. A retry cap limits one loop only. |
| OVL-110–OVL-145 and OVL-173 | Rendered review and local search may reduce manual lookup | Human visual review, fonts, temporary files, browser or office processes and catalog updates. Native fallback behavior and installed applications unknown. Optional previews may contact external services. |
| N flag and OVL-156–OVL-165 | Primary evidence or repeated trials may clarify reliability | Credentials, network delays, transmitted data, provider limits, account terms and possible fees. Local scripts can invoke paid endpoints. No available entitlement or zero-cost execution assumed. |

Phase 02 §3 package registers, §§4–8 and the inventory scope constrain interpretation. A supplied script, configured event, triggered operation, enforced decision and effective outcome are separate claims. Host availability, licenses for particular downstream uses, source freshness, user permissions, benchmark distributions and real project outcomes were not established. UNKNOWN often concerns specialist work outside the interview. NONE concerns the defined cycle or confirmed absence of skill infrastructure, never a machine-wide software inventory. Existing expectations are not compliance measurements.

## 10. Coverage and completion audit

| Package prefix | Skills | Distinct records touched |
|---|---|---|
| ADDY | 26 | 65 |
| KARP | 1 | 8 |
| ANTH | 19 | 29 |
| ECC | 11 | 24 |
| MATT | 39 | 60 |
| SUPER | 15 | 35 |
| IMP | 1 | 9 |
| UIUX | 7 | 15 |
| UA | 10 | 11 |

| Classification | Distinct records |
|---|---|
| FULL | 17 |
| PARTIAL | 72 |
| IMPLICIT | 2 |
| NONE | 43 |
| OP-GAP | 16 |
| UNKNOWN | 27 |
| Total | 177 |

129 skills across nine packages produce 295 unique skill–record links. Package and section counts overlap. Only the primary verdict totals are additive. 52 cross-package comparisons are counted once. All twenty cycle sections have mapped evidence.

Reconciliation checks cover inventory descriptor paths against Phase 02 headings, unique IDs and sequential register numbering, exact forward and reverse membership, valid section and conflict pointers, shared groups, difference partitions and verdict arithmetic. The 129 package-qualified paths include two occurrences of the relative path skills/test-driven-development/SKILL.md (ADDY-025 and SUPER-010). The action record limits writes to this document. Initial Git status already included staged IDE and changelog entries and untracked analysis, framework and reference directories. No other edit, dependency, reference operation, delegation or external lookup formed part of this analysis.

Acceptance scope includes the actor cycle, conditional and desired practices, reserved operations, potential conflicts, resource tradeoffs and unresolved evidence. Structural checks cannot validate interpretive judgments. Planning-LLM review and developer approval remain outstanding. No Phase 04 investigation or implementation decision has begun.
