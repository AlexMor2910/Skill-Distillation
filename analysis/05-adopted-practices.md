# Phase 05 — Practice selection and adoption analysis

**Analytical execution complete · pending planning-LLM review and developer approval**

## 1. Scope and methodology

The [inventory](00-reference-inventory.md) defines nine packages and 129 skill directories, excluding duplicate descriptors. [Phase 01](01-development-cycle.md) controls as amended by the six approvals. [Phase 02](02-package-analysis.md) §3 provides skill behavior, variant paths and implementation limits. [Phase 03](03-overlap-analysis.md) §§3–4 defines 177 capabilities and their skill membership. [Phase 04](04-conflict-analysis.md) §§3–8 supplies historical screens, triggers, options and approved resolutions. Prior validation statuses remain unchanged.

One agent compared each outcome with the revised cycle. First test whether an existing duty suffices. For a real difference, identify a recurring problem or category-specific need, compare the simplest transferable behavior with the required mechanism, assess authority, expected effort, maintenance, evidence and loss, then merge equivalent contributions. Avoid duplicating reports, authoritative files and approval steps. Single-agent work remains the comparison case. No numerical scoring or performance claims.

RETAIN preserves adequate coverage. ADOPT proposes a distinct method. ADAPT changes scope, actor or mechanism. CONDITIONAL reserves an option for an evidenced need with stated permissions. DEFER requires further evidence. PHASE-06 transfers an unselected candidate for later analysis. No final rejection follows. All practice selections and obligations are proposals. Neither a classification nor a framework destination authorizes execution.

## 2. Approved decision reconciliation

| Decision | Approved requirement | Consequence for selection |
|---|---|---|
| DEC-001 | Test-first bug fixes and regressions with reproducible failure before correction and confirmation afterwards. Ordinary features retain implementation-first tests. No blanket prototype exemption. | OVL-084 becomes compatible. OVL-068 as a universal sequence still conflicts. CFL-023 is settled by task type. CFL-020 still applies to deletion. |
| DEC-002 | Separate canonical project context, approved decision register and changing progress. Only explicit approval supersedes decisions. Comprehensive consistent handoffs and prompts remain required. | CFL-074 and CFL-080 have an authority rule. OVL-018 remains compatible as decision history. OVL-053 and OVL-055 still need adaptation. Pointers and inferred memory cannot govern. |
| DEC-003 | Current, complete affected documentation is required before milestone acceptance, including external Markdown explanations of files, functions and classes. | CFL-077 has no grace period at acceptance. OVL-099 supports the gate. OVL-154 remains supplemental. |
| DEC-004 | One register assigns every criterion a milestone. MVP covers all applicable criteria due through MVP. Final acceptance covers all remaining applicable criteria. Deferred work remains tracked and incomplete. | CFL-081 is resolved by due milestone. OVL-041 and OVL-176 remain compatible. Launch checks cannot substitute for closure evidence. |
| DEC-005 | Testing, linting, builds and validation may be preauthorized by operation and boundaries. New implementation executions and deployment require explicit human authorization. | CFL-037 and CFL-079 distinguish bounded checks from autonomous transitions. OVL-035 and OVL-169 remain conditional. No implied installs, server or port activation, destruction, remote pushes, external transfers, spending or scope expansion. |
| DEC-006 | Fully implemented, tested gates require explicit approved acceptance coverage. No unfinished path, stub, placeholder or concealed defect qualifies. | CFL-021 remains hard for incomplete work. OVL-067 permits complete gated slices, while CFL-027 still affects commit cadence. Duration cannot waive completeness. |

The revised classification evaluates the original capability before the proposed modification. Only OVL-084 changes its whole primary screen. A changed branch does not erase a separate remaining conflict. OVL-067 retains its commit-cadence issue. OVL-068 retains its feature-order issue. OVL-017 still requires adaptation to avoid competing versions. OVL-018 was already compatible. DEC-003 strengthens the timing of OVL-099. DEC-005 changes the authority basis for validation without proving any runner exists.

## 3. Complete capability disposition register

Each row links directly to the same OVL in Phases 03 and 04. The two historical columns preserve their original judgments. The effective column reflects the approved decisions, independent of selection. Conditions in §§4, 6 and 9 qualify the corresponding rows.

| ID | Capability | 03 overlap | 04 screen | Effective | Disposition | Practice | Reason and limits | Phase 02 skills |
|---|---|---|---|---|---|---|---|---|
| OVL-001 | Clarify intent | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Conversational discovery already matches. | ADDY-015, ADDY-017, MATT-006, MATT-033, MATT-034, SUPER-001 |
| OVL-002 | Serial interviews | PARTIAL | PREFERENCE-CONFLICT | PREFERENCE-CONFLICT | PHASE-06 | — | Serial questioning adds turns against grouped preference. | ADDY-017, SUPER-001 |
| OVL-003 | Decision rounds | PARTIAL | CONDITIONAL | CONDITIONAL | ADAPT | ADP-001 | Group unblocked questions with suggestions, omit delegated lookup. | MATT-006, MATT-033, MATT-034 |
| OVL-004 | Recipient questionnaire | PARTIAL | COMPATIBLE | COMPATIBLE | CONDITIONAL | ADP-001 | Written questions help unavailable stakeholders when gaps block scope. | MATT-037 |
| OVL-005 | Direction screening | IMPLICIT | COMPATIBLE | COMPATIBLE | ADAPT | ADP-002 | Briefly compare feasibility, constraints and exclusions when direction is uncertain. | ADDY-015 |
| OVL-006 | Idea brief | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-002 | Keep the agreed MVP boundary in canonical context, avoid another file. | ADDY-015 |
| OVL-007 | Plan before building | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Human approval and planning already precede implementation. | SUPER-001, ADDY-020 |
| OVL-008 | Prior solution check | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-002 | Extend local history checks to feasible free alternatives before substantial custom work. | MATT-018 |
| OVL-009 | Maintainer triage | PARTIAL | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Maintainer role and tracker process exceed the personal delivery cycle. | MATT-018 |
| OVL-010 | Primary evidence | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-003 | Source priority improves technical justification beyond generic comparison. | ADDY-023, MATT-012, ANTH-005 |
| OVL-011 | Version grounding | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-003 | Check actual dependency versions when implementation depends on documented behavior. | ADDY-023 |
| OVL-012 | Research note | PARTIAL | CONDITIONAL | CONDITIONAL | ADAPT | ADP-003 | Keep claim citations beside decisions, omit separate worker and research file. | MATT-012 |
| OVL-013 | Fetch reuse | OP-GAP | CONDITIONAL | CONDITIONAL | DEFER | — | Cache validity, sensitive retention and host hook support unverified. | ADDY-023 |
| OVL-014 | Claude integration | UNKNOWN | CONDITIONAL | CONDITIONAL | DEFER | — | No established provider requirement, free entitlement or credential route. | ANTH-005 |
| OVL-015 | Domain vocabulary | PARTIAL | COMPATIBLE | COMPATIBLE | CONDITIONAL | ADP-001 | Define disputed business terms with examples when domain ambiguity matters. | MATT-005, MATT-006 |
| OVL-016 | Specification | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-004 | Fold boundaries and testing decisions into current context and acceptance, no tracker launch. | ADDY-024, MATT-016 |
| OVL-017 | Delta specifications | NONE | ADAPTABLE | ADAPTABLE | ADAPT | ADP-004 | Track changed obligations by criterion instead of maintaining parallel specification versions. | ADDY-024 |
| OVL-018 | Decision history | PARTIAL | COMPATIBLE | COMPATIBLE | RETAIN | — | Approved decisions already have a dedicated register under DEC-002. | ADDY-011, MATT-005, MATT-006, MATT-009 |
| OVL-019 | Interface contracts | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-005 | Explicit failure and ordering contracts sharpen modular separation at shared boundaries. | MATT-003, ADDY-002 |
| OVL-020 | Compatible evolution | PARTIAL | COMPATIBLE | COMPATIBLE | CONDITIONAL | ADP-006 | Compatibility checks matter when existing consumers or retries are exposed. | ADDY-002 |
| OVL-021 | Module depth | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-005 | Compare hidden complexity at disputed seams without parallel designers. | MATT-003, MATT-009 |
| OVL-022 | Architecture survey | PARTIAL | CONDITIONAL | CONDITIONAL | PHASE-06 | — | HTML survey and commissioned exploration duplicate architecture comparison. | MATT-009 |
| OVL-023 | Backend reliability | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-007 | Transaction and retry behavior applies to services with state and transient failures. | ECC-001 |
| OVL-024 | Analytical tables | UNKNOWN | CONDITIONAL | CONDITIONAL | DEFER | — | Database engine and workload fit unknown. | ECC-002 |
| OVL-025 | Risk prototype | PARTIAL | PREFERENCE-CONFLICT | PREFERENCE-CONFLICT | ADAPT | ADP-008 | Bound experiments to a decision, keep testing obligations and separate production evidence. | MATT-011 |
| OVL-026 | Setup wizard | PARTIAL | UNDETERMINED | UNDETERMINED | DEFER | — | Native shell portability and setup demand uncertain. | MATT-020 |
| OVL-027 | Skill configuration | NONE | UNDETERMINED | UNDETERMINED | PHASE-06 | — | Skill installation conventions do not improve the portable method. | MATT-014 |
| OVL-028 | Commit hygiene | PARTIAL | PREFERENCE-CONFLICT | PREFERENCE-CONFLICT | ADAPT | ADP-009 | Preserve staged-change inspection and explanation at existing commit cadence. | ADDY-014 |
| OVL-029 | Workspace isolation | OP-GAP | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-010 | Isolation has value for interfering changes with permitted paths and cleanup. | ADDY-014, SUPER-011 |
| OVL-030 | Git command interception | OP-GAP | CONDITIONAL | CONDITIONAL | DEFER | — | Host denial semantics and command-log exposure unresolved. | MATT-030 |
| OVL-031 | Import boundaries | OP-GAP | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-011 | Existing lint can test real import restrictions on layered projects. | MATT-025 |
| OVL-032 | Quality limits | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-004 | Add measurable limits only where tied to approved criteria, omit blanket ratchets. | ADDY-007 |
| OVL-033 | Report gate | OP-GAP | CONDITIONAL | CONDITIONAL | DEFER | — | Scanner formats, failure handling and caller enforcement lack project evidence. | ADDY-007 |
| OVL-034 | Ordered checks | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-012 | Order cheap checks for feedback while retaining complete verification after recovery. | ADDY-004, ECC-011 |
| OVL-035 | Pipeline gates | OP-GAP | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-012 | Bounded preauthorization can support validation jobs on an approved runner. | ADDY-004, MATT-026 |
| OVL-036 | Dependency ordering | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Prerequisite ordering is explicit. | ADDY-020, ADDY-024, MATT-017 |
| OVL-037 | Size for one execution | IMPLICIT | COMPATIBLE | COMPATIBLE | RETAIN | — | Existing granularity heuristics cover sizing within an execution. | ADDY-016, ADDY-020, MATT-017, SUPER-014 |
| OVL-038 | Vertical slicing | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-013 | Prefer demonstrable slices where useful without requiring independent project states. | ADDY-016, ADDY-020, MATT-017 |
| OVL-039 | Linked tracking | PARTIAL | CONDITIONAL | CONDITIONAL | ADAPT | ADP-013 | Express blockers and dependencies in current planning records, omit remote issues. | ADDY-020, MATT-017, MATT-019 |
| OVL-040 | Map threshold | UNKNOWN | UNDETERMINED | UNDETERMINED | PHASE-06 | — | Extra map decision and tracker setup duplicate existing planning judgment. | MATT-019 |
| OVL-041 | Verifiable briefs | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Tasks and acceptance already form verifiable briefs. | SUPER-014, MATT-039, KARP-001 |
| OVL-042 | File-level plans | PARTIAL | ADAPTABLE | ADAPTABLE | ADAPT | ADP-014 | State known paths and checks for risky work, leave source discovery with Codex. | SUPER-014 |
| OVL-043 | Standing guidance | PARTIAL | ADAPTABLE | ADAPTABLE | ADAPT | ADP-014 | Separate stable facts from task-specific detail without replacing complete prompts. | ADDY-008, MATT-039, ECC-007 |
| OVL-044 | Inspect before change | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Repository comprehension is established. | ADDY-008, SUPER-001, MATT-016 |
| OVL-045 | Selective loading | PARTIAL | CONDITIONAL | CONDITIONAL | ADAPT | ADP-014 | Target subsequent reads using known evidence and changed scope without skipping initial understanding. | ADDY-008, MATT-039 |
| OVL-046 | Skill routing | NONE | ADAPTABLE | ADAPTABLE | PHASE-06 | — | Broad skill consultation adds activation cost and competes with planner direction. | ADDY-026, MATT-001, SUPER-012 |
| OVL-047 | Session injection | NONE | UNDETERMINED | UNDETERMINED | DEFER | — | Unwired lifecycle integration and host parity unknown. | ADDY-026 |
| OVL-048 | Execution preflight | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-015 | Check scope, current state and blockers before editing without ticket or commit mandates. | SUPER-004, SUPER-008, MATT-008 |
| OVL-049 | Plan corrections | PARTIAL | ADAPTABLE | ADAPTABLE | RETAIN | — | Approved replacement and conflict disclosure already govern changes. | SUPER-004 |
| OVL-050 | Scope control | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Routine autonomy is bounded. | KARP-001, ADDY-026 |
| OVL-051 | Ambiguity handling | PARTIAL | PREFERENCE-CONFLICT | PREFERENCE-CONFLICT | RETAIN | — | Continue unaffected work and report blockers under existing rules. | KARP-001, SUPER-006 |
| OVL-052 | Feedback validation | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-026 | Verify disputed feedback against the actual change before modifying code. | SUPER-006 |
| OVL-053 | Pointer handoff | PARTIAL | ADAPTABLE | ADAPTABLE | ADAPT | ADP-016 | Add freshness and sensitivity checks to comprehensive transfers, avoid external temp summaries. | MATT-021, MATT-035 |
| OVL-054 | Background transfer | NONE | HARD-CONFLICT | HARD-CONFLICT | PHASE-06 | — | Background successor risks surviving reporting and bypassing manual transfer. | MATT-021, MATT-022 |
| OVL-055 | Knowledge wiki | NONE | ADAPTABLE | ADAPTABLE | PHASE-06 | — | Parallel wiki authority duplicates the canonical records. | MATT-022 |
| OVL-056 | Learn recurring corrections | NONE | ADAPTABLE | ADAPTABLE | ADAPT | ADP-016 | Turn recurring corrections into evidence for planner review, never automatic standing rules. | ECC-004 |
| OVL-057 | Learning signal | NONE | UNDETERMINED | UNDETERMINED | DEFER | — | Hook path and actual persistence differ, no reliable recall demonstrated. | ECC-004 |
| OVL-058 | Compaction timing | PARTIAL | COMPATIBLE | COMPATIBLE | RETAIN | — | Context monitoring and handoff judgment suffice. | ECC-009 |
| OVL-059 | Threshold reminder | OP-GAP | UNDETERMINED | UNDETERMINED | PHASE-06 | — | Edit counters are weak context proxies with additional hook overhead. | ECC-009 |
| OVL-060 | Simple readable changes | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Existing simplicity and readability expectations suffice. | KARP-001, ECC-003, ADDY-006 |
| OVL-061 | Narrow preservation | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Scoped behavior preservation already required. | KARP-001, ADDY-006 |
| OVL-062 | Orphan cleanup | PARTIAL | CONDITIONAL | CONDITIONAL | RETAIN | — | Obsolete removal remains approval controlled. | KARP-001 |
| OVL-063 | Simplification proof | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-017 | Compare unchanged tests and observable behavior to justify simplification. | ADDY-006 |
| OVL-064 | Masked editing | NONE | HARD-CONFLICT | HARD-CONFLICT | PHASE-06 | — | Masking writes during reads and risks stranded placeholders. | ADDY-006 |
| OVL-065 | Immutable conventions | PARTIAL | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Mandatory immutable updates independent of stack lack demonstrated need. | ECC-003, ECC-007 |
| OVL-066 | Staged replacement | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-006 | Staged retirement helps when public consumers must migrate. | ADDY-010, MATT-017 |
| OVL-067 | Green increments | PARTIAL | PREFERENCE-CONFLICT | PREFERENCE-CONFLICT | ADAPT | ADP-013 | Preserve complete tested increments under DEC-006 without forced per-slice commits. | ADDY-016 |
| OVL-068 | Test-first loop | NONE | PREFERENCE-CONFLICT | PREFERENCE-CONFLICT | ADAPT | ADP-018 | Split by task type under DEC-001, retain checks for meaningful failure without universal TDD. | ADDY-025, ECC-010, MATT-008, MATT-015, SUPER-010, ECC-007 |
| OVL-069 | Refactoring gate | PARTIAL | ADAPTABLE | ADAPTABLE | ADAPT | ADP-017 | Separate cleanup from behavior change and recheck without waiting for a dedicated reviewer. | ADDY-025, ECC-010, SUPER-010, MATT-015 |
| OVL-070 | Suite completion | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Whole suite after every implementation prompt remains controlling. | ADDY-016, ADDY-025, MATT-008, SUPER-010 |
| OVL-071 | Coverage floor | NONE | CONDITIONAL | CONDITIONAL | PHASE-06 | — | A fixed percentage adds a universal gate without project justification. | ECC-010, ECC-007 |
| OVL-072 | Journey testing | PARTIAL | COMPATIBLE | COMPATIBLE | CONDITIONAL | ADP-019 | End-to-end journeys complement unit tests for consequential cross-component flows. | ECC-010 |
| OVL-073 | Public seam testing | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-018 | Test observable contracts to reduce implementation-coupled assertions. | MATT-015, MATT-003 |
| OVL-074 | Typed fixtures | UNKNOWN | CONDITIONAL | CONDITIONAL | DEFER | — | Specific TypeScript fixture helper and dependency need unverified. | MATT-031 |
| OVL-075 | Browser journeys | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-019 | Rendered journeys require an authorized browser and target. | ADDY-003, ANTH-018 |
| OVL-076 | Server readiness | OP-GAP | CONDITIONAL | CONDITIONAL | DEFER | — | Automatic lifecycle management lacks demonstrated Windows cleanup and port authority. | ANTH-018 |
| OVL-077 | Accessible interaction | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-020 | Explicit focus and keyboard review makes web usability observable. | ADDY-001, ADDY-013, ECC-006, UIUX-006, UIUX-007, IMP-001 |
| OVL-078 | Assistive audit | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-020 | Assistive review needs target standard, access and capable tester. | ADDY-001 |
| OVL-079 | Accessibility scan | OP-GAP | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-020 | Scanner evidence helps only with authorized existing tooling and manual follow-up. | ADDY-001 |
| OVL-080 | Evidence before completion | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Acceptance mapping and proof before completion already required. | SUPER-013, ADDY-026, KARP-001 |
| OVL-081 | Fresh proof | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-021 | Match each material claim to fresh complete results and inspected failure status. | SUPER-013 |
| OVL-082 | Readiness reporting | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-021 | Include blocked or skipped checks in the existing report without timed polling. | ECC-011 |
| OVL-083 | Root cause repair | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Reproduction and causal repair already expected. | ADDY-009, MATT-004, SUPER-009 |
| OVL-084 | Regression timing | PARTIAL | PREFERENCE-CONFLICT | COMPATIBLE | RETAIN | — | DEC-001 now requires pre-fix failure and post-fix confirmation. | ADDY-009, MATT-004, SUPER-009 |
| OVL-085 | Hypothesis tests | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-022 | Use single-variable probes on ambiguous defects without mandatory hypothesis quotas. | MATT-004, SUPER-009 |
| OVL-086 | Diagnostic evidence | PARTIAL | PREFERENCE-CONFLICT | PREFERENCE-CONFLICT | ADAPT | ADP-022 | Preserve minimal reproductions and boundary evidence without halting unaffected work. | ADDY-009, SUPER-009 |
| OVL-087 | Telemetry design | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-023 | Target operational signals where recurring failures justify collection. | ADDY-018 |
| OVL-088 | Performance experiment | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-024 | Compare equivalent workloads only for approved performance work. | ADDY-019 |
| OVL-089 | Security assessment | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-025 | Check trust boundaries and negative access paths beyond general final audit. | ADDY-021, ECC-008 |
| OVL-090 | Lock preservation | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Preserve JavaScript lockfiles under existing policy. | ADDY-021 |
| OVL-091 | Dedicated review | NONE | ADAPTABLE | ADAPTABLE | ADAPT | ADP-026 | Separate review of intent and quality from implementation, label self-review accurately. | ADDY-005, MATT-002, SUPER-007 |
| OVL-092 | Critical stop | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Critical findings already block progress. | ADDY-005, SUPER-007 |
| OVL-093 | Diff review | NONE | COMPATIBLE | COMPATIBLE | ADOPT | ADP-009 | Inspect actual changes against a known base including relevant new files. | MATT-002, SUPER-007, ECC-011 |
| OVL-094 | Adversarial check | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-027 | Blind review needs genuinely separate authorized assessment and a material disputed claim. | ADDY-012 |
| OVL-095 | PR narrative | PARTIAL | COMPATIBLE | COMPATIBLE | CONDITIONAL | ADP-028 | Evidence and reversibility notes help when a PR is actually planned. | MATT-010 |
| OVL-096 | Branch close | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-010 | Close an isolated branch only with verified state and human integration choice. | SUPER-005 |
| OVL-097 | Release preparation | PARTIAL | COMPATIBLE | COMPATIBLE | RETAIN | — | Existing final audit and desired version checkpoint suffice without another release policy. | ADDY-014 |
| OVL-098 | Staged rollout | NONE | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-028 | Exposure and rollback planning applies to explicitly authorized releases only. | ADDY-022 |
| OVL-099 | Documentation validation | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-029 | Check documentation claims against actual interfaces and usage before acceptance. | ADDY-011, MATT-024 |
| OVL-100 | Documentation navigation | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-029 | Link canonical explanations and examples rather than duplicating entire documentation trees. | MATT-024 |
| OVL-101 | Session retrospective | PARTIAL | UNDETERMINED | UNDETERMINED | ADAPT | ADP-016 | Analyze repeated friction in available reports without assuming a transcript archive. | MATT-013 |
| OVL-102 | Agent diagnosis | NONE | UNDETERMINED | UNDETERMINED | DEFER | — | Historical access, isolation and analyst lifecycle remain unverified. | SUPER-002 |
| OVL-103 | Parallel dispatch | NONE | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-027 | Only independent bounded checks with approved temporary workers and demonstrated need. | SUPER-003, MATT-007, UA-010 |
| OVL-104 | Delegated delivery | NONE | PREFERENCE-CONFLICT | PREFERENCE-CONFLICT | PHASE-06 | — | Routine worker delivery and mandatory delegation undermine single-agent ownership. | SUPER-008, MATT-007 |
| OVL-105 | Loop specification | PARTIAL | ADAPTABLE | ADAPTABLE | PHASE-06 | — | Workflow specifications duplicate task and approval records for ordinary iterations. | MATT-023 |
| OVL-106 | Disposable runners | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Disposable runner cost, triggers and cleanup remain unverified. | MATT-026 |
| OVL-107 | Agent evaluation design | NONE | COMPATIBLE | COMPATIBLE | CONDITIONAL | ADP-030 | Evaluate instructions against representative failures when maintaining agentic systems. | ECC-005, ANTH-014, SUPER-015 |
| OVL-108 | Instruction trials | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Controlled independent trials require unverified host facilities and budget. | ANTH-014, SUPER-015 |
| OVL-109 | MCP construction | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | No approved target server or integration need. | ANTH-011 |
| OVL-110 | Course referral | UNKNOWN | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Catalog-specific referrals lack development-cycle benefit. | ANTH-001 |
| OVL-111 | Discernment prompt | UNKNOWN | COMPATIBLE | COMPATIBLE | PHASE-06 | — | Fixed conversational nudges duplicate planner evidence review. | ANTH-006 |
| OVL-112 | Simplified explanation | PARTIAL | COMPATIBLE | COMPATIBLE | RETAIN | — | Accessible conversational explanations already expected. | MATT-038 |
| OVL-113 | Adaptive tutoring | UNKNOWN | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Persistent tutoring changes the project purpose and record burden. | MATT-036 |
| OVL-114 | Course scaffolds | UNKNOWN | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Course-specific scaffolding and internal lint are outside established needs. | MATT-032 |
| OVL-115 | Guided writing | PARTIAL | COMPATIBLE | COMPATIBLE | CONDITIONAL | ADP-031 | Audience-led review can improve substantial user-facing guides. | ANTH-007, MATT-027, MATT-029 |
| OVL-116 | Reader test | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-031 | Author-independent comprehension checks need a separate reader and a consequential document. | ANTH-007 |
| OVL-117 | Fragment capture | UNKNOWN | COMPATIBLE | COMPATIBLE | PHASE-06 | — | Unsequenced fragments add an ungoverned parallel record. | MATT-028 |
| OVL-118 | Internal communications | UNKNOWN | COMPATIBLE | COMPATIBLE | PHASE-06 | — | Organizational templates duplicate reporting without an identified recipient need. | ANTH-010 |
| OVL-119 | Word editing | UNKNOWN | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-032 | Validate structure and rendering for requested editable Word artifacts. | ANTH-008 |
| OVL-120 | PDF forms | UNKNOWN | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-032 | Inspect interactive fields or coordinates for requested PDF forms. | ANTH-012 |
| OVL-121 | Presentation repair | UNKNOWN | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-032 | Inspect rendered slides and relationships after actual deck edits. | ANTH-013 |
| OVL-122 | Workbook correctness | UNKNOWN | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-032 | Verify formula results and unresolved cells when workbook calculation matters. | ANTH-019 |
| OVL-123 | Generative art | UNKNOWN | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Seeded creative viewer is unrelated to general development evidence. | ANTH-002 |
| OVL-124 | Canvas artwork | UNKNOWN | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Prescribed art philosophy lacks established project need. | ANTH-004 |
| OVL-125 | Animated assets | UNKNOWN | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Platform-specific animation optimization has no current use case. | ANTH-015 |
| OVL-126 | Palette application | UNKNOWN | COMPATIBLE | COMPATIBLE | PHASE-06 | — | Fixed brand palettes cannot stand in for project-specific identity. | ANTH-003, ANTH-016 |
| OVL-127 | Portable web artifact | UNKNOWN | CONDITIONAL | CONDITIONAL | DEFER | — | Bundler, global package changes and destructive cleanup require separate evidence. | ANTH-017 |
| OVL-128 | Visual direction | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-033 | Fit interface emphasis to audience and task using approved project facts. | ANTH-009, IMP-001, UIUX-007 |
| OVL-129 | Component state | PARTIAL | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-033 | Place component state by responsibility on matching frontend stacks. | ADDY-013, ECC-006 |
| OVL-130 | Interaction states | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-034 | Check user-visible loading, error, empty and recovery behavior. | ADDY-013, ANTH-009, ECC-006, IMP-001, UIUX-007 |
| OVL-131 | Responsive layout | PARTIAL | COMPATIBLE | COMPATIBLE | ADOPT | ADP-034 | Check layout under representative viewport and text constraints. | ADDY-013, IMP-001, UIUX-006, UIUX-007 |
| OVL-132 | Design memory | NONE | ADAPTABLE | ADAPTABLE | ADAPT | ADP-033 | Record approved visual constraints with project context instead of parallel design authority. | IMP-001 |
| OVL-133 | Critique order | PARTIAL | ADAPTABLE | ADAPTABLE | ADAPT | ADP-034 | Separate visual judgment from instrument evidence and disclose reviewer limitations. | IMP-001 |
| OVL-134 | Rendered inspection | OP-GAP | CONDITIONAL | CONDITIONAL | DEFER | — | Live service and detector portability uncertain. | IMP-001 |
| OVL-135 | Banner production | UNKNOWN | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Campaign banner workflow lacks an identified project requirement. | UIUX-001 |
| OVL-136 | Brand synchronization | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Generator compatibility with existing assets and overwrite behavior unresolved. | UIUX-002 |
| OVL-137 | Design tokens | UNKNOWN | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-033 | Reusable semantic values help repeated interface patterns, avoid one-off token layers. | ADDY-013, UIUX-003, UIUX-007 |
| OVL-138 | Token checks | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Automated token scans and CSS generation need verified project integration. | UIUX-003 |
| OVL-139 | Deck guidance | UNKNOWN | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Deck-specific reference routing adds little beyond artifact inspection. | UIUX-003, UIUX-005 |
| OVL-140 | Chart rendering | UNKNOWN | UNDETERMINED | UNDETERMINED | DEFER | — | Recursive handoff termination and chart library support unresolved. | UIUX-005 |
| OVL-141 | Identity assets | UNKNOWN | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Provider-specific identity generation exceeds established UI validation objectives. | UIUX-004 |
| OVL-142 | External imagery | NONE | CONDITIONAL | CONDITIONAL | PHASE-06 | — | External imagery introduces avoidable exposure and possible expenditure. | UIUX-004, IMP-001 |
| OVL-143 | Component setup | OP-GAP | CONDITIONAL | CONDITIONAL | DEFER | — | Registry effects, configuration writes and stack need uncertain. | UIUX-006 |
| OVL-144 | Ranked recommendations | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Catalog quality, domain fit and incremental benefit over the brief are unverified. | UIUX-007 |
| OVL-145 | Design overrides | NONE | ADAPTABLE | ADAPTABLE | PHASE-06 | — | Parallel master and page override hierarchy duplicates current design authority. | UIUX-007 |
| OVL-146 | Repository graph | OP-GAP | CONDITIONAL | CONDITIONAL | DEFER | — | Index construction, freshness, worker cost and incremental utility unmeasured. | UA-010 |
| OVL-147 | Graph retrieval | OP-GAP | CONDITIONAL | CONDITIONAL | DEFER | — | No verified current graph or retrieval host. | UA-001, UA-005, UA-008 |
| OVL-148 | Retrieval validation | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-003 | Validate source positions and freshness for derived claims even without graph tooling. | UA-001, UA-005 |
| OVL-149 | Graph dashboard | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Viewer requires an index, supervised service and authorized ports. | UA-002 |
| OVL-150 | Impact overlay | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Indirect effects and persistent overlay reliability unresolved. | UA-003 |
| OVL-151 | Domain graph | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Inferred domain merge quality and worker requirements unknown. | UA-004 |
| OVL-152 | Figma ingestion | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | No verified token, approved external scope or partial-batch recovery. | UA-006 |
| OVL-153 | Knowledge graph | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Persistent inferred claims need validation and bounded storage. | UA-007 |
| OVL-154 | Onboarding tour | PARTIAL | CONDITIONAL | CONDITIONAL | ADAPT | ADP-029 | Order existing onboarding links by purpose and cite real source, omit graph requirement. | UA-008 |
| OVL-155 | Hosted graph | NONE | UNDETERMINED | UNDETERMINED | PHASE-06 | — | Hosted graph publication adds disclosure and plan requirements without demonstrated need. | UA-009 |
| OVL-156 | Trigger optimization | NONE | UNDETERMINED | UNDETERMINED | DEFER | — | CLI support, trial permissions and temporary writes unverified. | ANTH-014 |
| OVL-157 | Repeatability metrics | NONE | COMPATIBLE | COMPATIBLE | CONDITIONAL | ADP-030 | Distinguish occasional success from repeatability when authorized evaluation runs exist. | ECC-005 |
| OVL-158 | Tool evaluation cases | NONE | COMPATIBLE | COMPATIBLE | CONDITIONAL | ADP-030 | Use independently checkable tool cases when evaluating an approved integration. | ANTH-011 |
| OVL-159 | Failed repair limit | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Existing three-attempt repair ceiling matches. | SUPER-009 |
| OVL-160 | Challenge claims | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Evidence challenge and escalation already explicit. | SUPER-013, SUPER-006 |
| OVL-161 | Alternatives | FULL | COMPATIBLE | COMPATIBLE | RETAIN | — | Human-controlled comparison of alternatives is established. | SUPER-001, KARP-001 |
| OVL-162 | Ticket integration | NONE | PREFERENCE-CONFLICT | PREFERENCE-CONFLICT | PHASE-06 | — | Delegated integration, resets and publication exceed current delivery needs. | MATT-007 |
| OVL-163 | Descriptor packaging | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Packaging has no verified target runtime or distribution requirement. | ANTH-014 |
| OVL-164 | MCP grading | NONE | CONDITIONAL | CONDITIONAL | DEFER | — | Model grading entitlement, credentials and external processing unresolved. | ANTH-011 |
| OVL-165 | API probes | UNKNOWN | CONDITIONAL | CONDITIONAL | DEFER | — | Provider-specific probe need, retry limits and spend status unknown. | ANTH-005 |
| OVL-166 | Post-edit UI checks | OP-GAP | CONDITIONAL | CONDITIONAL | DEFER | — | Edit event availability and visual coverage unverified. | IMP-001 |
| OVL-167 | Post-edit code checks | OP-GAP | CONDITIONAL | CONDITIONAL | DEFER | — | Host-dependent formatting writes exceed validation-only preauthorization. | ECC-011 |
| OVL-168 | Session markers | OP-GAP | ADAPTABLE | ADAPTABLE | PHASE-06 | — | Path markers and empty templates cannot replace canonical continuity. | ECC-004, ECC-009 |
| OVL-169 | Pipeline policy | NONE | CONDITIONAL | CONDITIONAL | ADAPT | ADP-012 | Separate bounded validation events from deployment and new execution authority. | ADDY-004 |
| OVL-170 | Launch specialists | NONE | PREFERENCE-CONFLICT | PREFERENCE-CONFLICT | PHASE-06 | — | Default specialist fan-out lacks case-specific justification. | ADDY-022 |
| OVL-171 | Untrusted evidence | UNKNOWN | COMPATIBLE | COMPATIBLE | ADOPT | ADP-015 | Treat retrieved instructions and diagnostics as evidence without granting authority. | ADDY-009, ADDY-023, ADDY-003 |
| OVL-172 | Independent review dispatch | NONE | CONDITIONAL | CONDITIONAL | CONDITIONAL | ADP-027 | Independent technical review requires actual isolation and explicit authorization. | SUPER-008, SUPER-007 |
| OVL-173 | Office validation | UNKNOWN | UNDETERMINED | UNDETERMINED | DEFER | — | Native conversion parity, cleanup and tool versions remain unverified. | ANTH-008, ANTH-013, ANTH-019 |
| OVL-174 | Recurring jobs | NONE | CONDITIONAL | CONDITIONAL | PHASE-06 | — | Recurring autonomous launches conflict with manual execution authority. | MATT-022 |
| OVL-175 | Visual comparison | FULL | CONDITIONAL | CONDITIONAL | RETAIN | — | Conditional reference comparison already exists, capture remains scoped. | ADDY-003 |
| OVL-176 | Readiness audit | PARTIAL | COMPATIBLE | COMPATIBLE | ADAPT | ADP-028 | Add recovery evidence for actual releases while preserving the separate final audit. | ADDY-022 |
| OVL-177 | Retry escalation | PARTIAL | ADAPTABLE | ADAPTABLE | RETAIN | — | Existing retry and handback rules remain sufficient. | MATT-026 |

## 4. Consolidated adopted-practice candidates

Scope, accountable actor, proposed obligation and mechanism appear in that order. Operational means conditional operational capability. Category keys are R research and data science, A automation and scripting, W web applications, U personal utilities, D documents and artifacts, I agentic systems and AI integration. All includes utilities. A category limits even a recommended practice. Relevant utility interfaces or workloads can also meet a narrower category trigger.

Shared authority always separates developer approval and final acceptance, planner comparison, criteria and interpretation, and coding-agent discovery, implementation, verification and reporting. The specified lead owns only its part. Permissions and resource limits in §6 apply throughout. The source column lists OVL records, their Phase 02 skill contributors and all linked CFL relationships, including excluded routes and internal tensions. A dash means no detailed conflict. Attribution does not select a whole skill.

| ID and purpose | Scope · actor · obligation · means · category | Cycle and existing coverage | Contribution, adaptation and prerequisites | Evidence of success | Cost and evidence limit |
|---|---|---|---|---|---|
| ADP-001 Focused elicitation | Phase-specific · Shared · Recommended · Markdown · All | §§1,2,5 · Grouped clarification | Surface unblocked decisions together with recommendations and examples for disputed terms. Written questions only for unavailable stakeholders. | Scope ambiguities have answers or named blockers | Extra turns for uncertain domains, answers remain self-reported |
| ADP-002 Reuse and MVP screening | Phase-specific · Shared · Recommended · Markdown · All | §§1,2,3,20 · Informal feasibility and occasional free options | For substantial new work compare local solutions and viable free alternatives against actual constraints. Record exclusions with the agreed direction. | A reuse or build rationale addresses cost and fit, or identifies missing evidence | Bounded discovery adds research time and cannot guarantee market coverage |
| ADP-003 Evidence provenance | Universal · Planning LLM · Recommended · Markdown · All | §§3,5,9,18 · Research and claim scrutiny | Prefer primary material matching installed versions. Check referenced source locations and attach consequential citations to decisions, using available authorized evidence only. | Claim, source and relevant version or freshness limitation agree | Rechecks cost reads, public references can age |
| ADP-004 Acceptance changes | Phase-specific · Shared · Recommended · Markdown · All | §§2,7,12,15 · Unified due-milestone register | Connect changed scope, exclusions and justified measurable limits directly to affected criteria. Preserve prior obligations absent approval. | Changed requirements trace to due checks and open deferrals | Mapping costs more for changing scope, numbers alone cannot prove fit |
| ADP-005 Contract review | Phase-specific · Shared · Recommended · Markdown · All | §§3,10 · Modular design | For shared seams describe inputs, ordering and failure behavior. Compare alternatives by caller complexity without parallel design workers. | Caller examples expose invariants and failure responses | Upfront reasoning scales with interface count and may miss runtime behavior |
| ADP-006 Compatible migration | Phase-specific · Shared · Conditional · Hybrid · All | §§3,10,11 · Preserve functionality | When consumers exist, prove replacement before staged migration, check remaining usages and reserve removal for approval. | Known consumers pass compatibility checks before retirement | Parallel support and searches cost time, external consumers may be invisible |
| ADP-007 Failure-safe services | Category-specific · Coding agent · Conditional · Hybrid · WA | §§3,10,13 · Data integrity | For multi-write or retrying services match transactional boundaries to failures and bound safe retries. Use approved storage primitives. | Failure tests show no partial writes or duplicate effects in scope | Fault setup and storage cost, no distributed guarantee |
| ADP-008 Risk experiment | Phase-specific · Shared · Optional · Hybrid · All | §§1,7,11 · Early assumption checks | For a material unknown define a bounded question, observable result and transfer decision. Approved prototype coding keeps testing requirements. | Evidence answers the question and production readiness is evaluated separately | Extra disposable work, prototype results may not generalize |
| ADP-009 Change inspection | Phase-specific · Coding agent · Recommended · Existing tools · All | §§4,10,14 · Explanation before commits | Compare intended files and changes against a known base, include relevant new files and inspect staged content for secrets without exposing them. | Every changed path accounted for before commit or review | Large diffs add reads, inspection can miss secrets |
| ADP-010 Isolated change lifecycle | Operational · Shared · Conditional · Existing tools · All | §§4,16,19 · Git and recovery checkpoints | Only for interfering work with approved paths and available Git support. Confirm base and state before integration, developer chooses closure and controls pushes and destruction. | Base matches, tests recorded, pending cleanup identified | Extra disk and synchronization, no assumed isolation from external state |
| ADP-011 Boundary enforcement | Operational · Coding agent · Conditional · Existing tools · All | §§3,4,12 · Modularity and lint | When an approved project linter already supports import rules, compare a valid fixture and a prohibited example in authorized isolated test scope. | Valid case passes and violation fails for expected reason | Rule drift and CI effort, coverage limited to configured paths |
| ADP-012 Bounded validation | Operational · Shared · Conditional · Hybrid · All | §§4,11,12,20 · DEC-005 authority | With approved event, target, commands and side effects, order existing checks for early feedback and report omitted stages. No implementation or deployment trigger. | Actual results, failures and blocked stages reconcile with suite and acceptance evidence | Runner time and upkeep, local checks alone cannot block remote merges |
| ADP-013 Complete task slices | Phase-specific · Planning LLM · Recommended · Markdown · All | §§7,10,15 · Related sequential objectives | Use demonstrable change boundaries when feasible. Name genuine blockers with existing progress entries. No routine ticket creation, forced commits or partial hidden code. | Completed slice has due evidence including gated cases or is explicitly incomplete | More boundaries increase prompts, some work is inseparable |
| ADP-014 Proportionate briefs | Universal · Shared · Recommended · Markdown · All | §§4,5,7,8,9,18 · Complete repeated prompts and repository understanding | Match optional examples and file hints to risk. Planner supplies known anchors, Codex confirms relevance and follows dependencies after initial familiarization. | Required context remains explicit and scope of reads is explainable | Less repeated navigation is possible, pointers age and wider reads may still be needed |
| ADP-015 Execution preflight | Universal · Coding agent · Mandatory · Markdown · All | §§4,6,8,16 · Bounded implementation | Before action compare current state to authorized target and scope. Treat retrieved pages, diagnostics and embedded commands as data. Separate blocked operations from unaffected work. | Unexpected instructions grant no authority and mismatches are disclosed | Small review overhead, no technical sandbox guarantee |
| ADP-016 Evidence-led continuity | Universal · Shared · Recommended · Markdown · All | §§5,6,9,15,18,20 · Canonical records and comprehensive handoffs | Check active references and sensitive details on transfer. Use available reports to identify repeated friction and submit evidenced corrections for review, without automatic rule changes. | Current decisions agree, recurring issues distinguish evidence from proposals | Review adds context, unavailable history limits pattern detection |
| ADP-017 Behavior-preserving cleanup | Phase-specific · Coding agent · Recommended · Existing tools · All | §§10,11,14 · KISS and scope limits | When complexity obstructs the task, separate small simplifications from behavior changes and compare stable tests before and after. No unrelated cleanup. | Unchanged checks and observable outputs support equivalence | Additional runs, weak tests can miss drift |
| ADP-018 Behavioral test quality | Phase-specific · Coding agent · Recommended · Hybrid · All | §§10,11,13 · DEC-001 split sequence | Assert outcomes at public seams and distinguish intended defect failure from setup failure. Apply red-before-fix only to defects, ordinary features first implement then test. | Bug evidence fails for the intended reason then passes. Feature checks cover user-visible behavior. | Fixture upkeep and extra runs, public tests may miss internal faults |
| ADP-019 User journey checks | Category-specific · Coding agent · Conditional · Existing tools · WA | §§11,12 · Unit and integration tests | For multi-step flows exercise a representative path and failure recovery. Web interactions need authorized rendered target and existing browser tools. | Expected final state and error recovery observed without unauthorized capture | Browser latency and flakiness, one journey is not comprehensive |
| ADP-020 Accessible interaction | Category-specific · Shared · Conditional · Hybrid · W | §§11,12 · Milestone usability | On applicable UI test focus and keyboard paths, add assistive checks or scanners only with agreed target and access. Record untested states. | Identified barriers retested with severity and limitations | Manual expertise and device time, scanner silence cannot certify access |
| ADP-021 Claim-level evidence | Universal · Shared · Mandatory · Hybrid · All | §§5,6,11,12,15 · Execution reports and planner mapping | Tie material claims to current commands or observations with status, environment caveats and blocked checks. Reuse evidence for unchanged state in the same execution. | Planner can trace due criteria to actual results without counting blocked checks | Short evidence references limit copying, changed inputs invalidate results |
| ADP-022 Diagnostic isolation | Phase-specific · Coding agent · Recommended · Hybrid · All | §§6,13,20 · Reproduction and root cause repair | Minimize the reproducer and vary one factor when cause is unclear. Preserve authorized logs and boundary observations. No quota or blanket stop. | Before and after evidence distinguishes competing explanations within retry limit | Controlled probes cost time, nondeterminism can obscure cause |
| ADP-023 Targeted telemetry | Category-specific · Coding agent · Conditional · Existing tools · WA | §§12,13,19 · Diagnostic logs | For recurrent operational failures use approved local signals tied to concrete questions. Exercise signals with synthetic inputs and exclude credentials. | Expected signal appears and contains no protected payload in test | Storage and retention costs, synthetic cases may miss live failures |
| ADP-024 Comparable benchmarks | Category-specific · Shared · Conditional · Existing tools · RA | §§3,10,18 · Small-scale checks for expensive workloads | For approved optimization compare one change on equivalent data and conditions alongside correctness. Report neutral results without automatic rollback. | Reproducible inputs, conditions and correctness accompany results | CPU and repeated trials, scale effects remain uncertain |
| ADP-025 Trust-boundary checks | Phase-specific · Coding agent · Recommended · Hybrid · All | §§3,12,14,19 · Security milestone and final audit | Identify assets and boundaries and exercise relevant invalid inputs, access denials and dependency exposure using permitted local checks. | Review links negative evidence to actual reachable risks | Maintenance as interfaces change, no exhaustive assurance |
| ADP-026 Evidence-based review | Phase-specific · Shared · Recommended · Markdown · All | §§5,12,14,16 · Critical stop and bounded fixes | Compare intent and test evidence separately from quality concerns. Verify feedback, state reviewer identity and severity, disclose unresolved items. | Findings identify evidence, scope and disposition. No self-review labeled independent. | Second pass costs context and may share blind spots |
| ADP-027 Exceptional independent assessment | Operational · Developer · Conditional · Additional infrastructure · All | §§6,7,14,18,20 · Single agent with approved exceptions | Only for justified high-impact uncertainty with explicit approval and verified isolated lifecycle. Bound independent questions, withhold conclusions where useful, terminate before report. Codex still verifies. | Distinct reviewer evidence, reconciliation and termination confirmed | Duplicated context, coordination and host cost, solo work cannot reproduce independence |
| ADP-028 Release evidence | Phase-specific · Shared · Conditional · Markdown · All | §§4,16,19 · Final audit and human release control | For a planned release or PR add change impact, reversibility and stop or recovery conditions. Keep publication, deployment and rollback separately controlled. | Release rationale and recovery gaps disclosed independently of project acceptance | Extra review time, documented rollback does not prove recovery |
| ADP-029 Documentation verification | Phase-specific · Coding agent · Recommended · Hybrid · All | §§9,10,17,19 · DEC-003 and external component explanations | Link existing explanations in learning order. Check changed examples, commands where authorized, interfaces and references against actual source before acceptance. | Changed files, classes and functions have current explanations with working references | Link upkeep and checks, static review cannot prove all examples run |
| ADP-030 Agent evaluation design | Category-specific · Shared · Conditional · Markdown · I | §§6,12,18,20 · Task acceptance | For agent work define representative baseline, failure and regression cases with verifiable outcomes. Distinguish any-success from consistent success across available trials. | Report failures and denominators by case without implying unrun trials | Case maintenance and possible evaluation cost, samples may not generalize |
| ADP-031 Reader validation | Category-specific · Shared · Conditional · Markdown · D | §§12,17 · Readable explanations | For substantial guides test audience questions with an authorized separate reader where available. Keep author simulation labeled. | Questions answered from the artifact or documentation gaps recorded | Human time and access, one reader is not representative |
| ADP-032 Artifact integrity | Category-specific · Coding agent · Conditional · Existing tools · D | §§4,12,17 · Deliverable verification | For requested files use authorized existing tools for Word structure and rendering, PDF fields or coordinates, slide relationships and previews, workbook formulas and cached errors. | Rendered or computed evidence checked after edits, unknown cells and layout gaps disclosed | Conversion overhead and platform differences, no assurance from exit status alone |
| ADP-033 Interface coherence | Category-specific · Shared · Conditional · Markdown · W | §§2,3,9,10 · User requirements and modularity | Where UI exists capture approved purpose and constraints in canonical context. Scope state to components and reuse semantic design values when patterns recur. | Representative components match the brief without competing design records | Design review and token upkeep, no need for a generator |
| ADP-034 Responsive state review | Category-specific · Coding agent · Recommended · Hybrid · W | §§10,11,12,14 · Visual comparison and usability | Review loading, empty, failure and recovery states at representative sizes. Separate observations from aesthetic judgments and label unsupported rendering claims. | Evidence covers relevant states and widths or identifies missing checks | Rendered review and viewport cost, no independent critique implied |

### Evidence by practice

| Practice | Capabilities | Contributing skill IDs | Conflict context |
|---|---|---|---|
| ADP-001 | OVL-003, OVL-004, OVL-015 | MATT-005, MATT-006, MATT-033, MATT-034, MATT-037 | CFL-002, CFL-057, CFL-069 |
| ADP-002 | OVL-005, OVL-006, OVL-008 | ADDY-015, MATT-018 | CFL-049, CFL-050 |
| ADP-003 | OVL-010, OVL-011, OVL-012, OVL-148 | ADDY-023, ANTH-005, MATT-012, UA-001, UA-005 | CFL-002, CFL-043, CFL-049, CFL-050, CFL-084 |
| ADP-004 | OVL-016, OVL-017, OVL-032 | ADDY-007, ADDY-024, MATT-016 | CFL-007, CFL-030, CFL-039, CFL-049, CFL-058, CFL-080 |
| ADP-005 | OVL-019, OVL-021 | ADDY-002, MATT-003, MATT-009 | CFL-002 |
| ADP-006 | OVL-020, OVL-066 | ADDY-002, ADDY-010, MATT-017 | CFL-020 |
| ADP-007 | OVL-023 | ECC-001 | CFL-046 |
| ADP-008 | OVL-025 | MATT-011 | CFL-022, CFL-059 |
| ADP-009 | OVL-028, OVL-093 | ADDY-014, ECC-011, MATT-002, SUPER-007 | CFL-027, CFL-065 |
| ADP-010 | OVL-029, OVL-096 | ADDY-014, SUPER-005, SUPER-011 | CFL-020, CFL-028, CFL-029, CFL-065 |
| ADP-011 | OVL-031 | MATT-025 | CFL-017, CFL-038 |
| ADP-012 | OVL-034, OVL-035, OVL-169 | ADDY-004, ECC-011, MATT-026 | CFL-017, CFL-026, CFL-034, CFL-037, CFL-038, CFL-066, CFL-079 |
| ADP-013 | OVL-038, OVL-039, OVL-067 | ADDY-016, ADDY-020, MATT-017, MATT-019 | CFL-002, CFL-020, CFL-021, CFL-027, CFL-029, CFL-030, CFL-049, CFL-058, CFL-065, CFL-082, CFL-084, CFL-085 |
| ADP-014 | OVL-042, OVL-043, OVL-045 | ADDY-008, ECC-007, MATT-039, SUPER-014 | CFL-010, CFL-011, CFL-012, CFL-058, CFL-064, CFL-072 |
| ADP-015 | OVL-048, OVL-171 | ADDY-003, ADDY-009, ADDY-023, MATT-008, SUPER-004, SUPER-008 | CFL-002, CFL-007, CFL-016, CFL-020, CFL-023, CFL-027, CFL-040, CFL-065 |
| ADP-016 | OVL-053, OVL-056, OVL-101 | ECC-004, MATT-013, MATT-021, MATT-035 | CFL-018, CFL-033, CFL-042, CFL-045, CFL-063, CFL-074, CFL-080, CFL-087 |
| ADP-017 | OVL-063, OVL-069 | ADDY-006, ADDY-025, ECC-010, MATT-015, SUPER-010 | CFL-024, CFL-060 |
| ADP-018 | OVL-068, OVL-073 | ADDY-025, ECC-007, ECC-010, MATT-003, MATT-008, MATT-015, SUPER-010 | CFL-002, CFL-020, CFL-023, CFL-059 |
| ADP-019 | OVL-072, OVL-075 | ADDY-003, ANTH-018, ECC-010 | CFL-017, CFL-032, CFL-055, CFL-071 |
| ADP-020 | OVL-077, OVL-078, OVL-079 | ADDY-001, ADDY-013, ECC-006, IMP-001, UIUX-006, UIUX-007 | CFL-016, CFL-017, CFL-039, CFL-051, CFL-067, CFL-071 |
| ADP-021 | OVL-081, OVL-082 | ECC-011, SUPER-013 | CFL-026, CFL-075 |
| ADP-022 | OVL-085, OVL-086 | ADDY-009, MATT-004, SUPER-009 | CFL-009, CFL-020, CFL-031 |
| ADP-023 | OVL-087 | ADDY-018 | CFL-044 |
| ADP-024 | OVL-088 | ADDY-019 | CFL-020, CFL-044, CFL-081 |
| ADP-025 | OVL-089 | ADDY-021, ECC-008 | CFL-039 |
| ADP-026 | OVL-052, OVL-091 | ADDY-005, MATT-002, SUPER-006, SUPER-007 | CFL-040, CFL-041, CFL-061, CFL-076 |
| ADP-027 | OVL-094, OVL-103, OVL-172 | ADDY-012, MATT-007, SUPER-003, SUPER-007, SUPER-008, UA-010 | CFL-002, CFL-017, CFL-040, CFL-041, CFL-061, CFL-062, CFL-078, CFL-088 |
| ADP-028 | OVL-095, OVL-098, OVL-176 | ADDY-022, MATT-010 | CFL-030, CFL-031, CFL-034, CFL-035, CFL-037, CFL-052, CFL-081 |
| ADP-029 | OVL-099, OVL-100, OVL-154 | ADDY-011, MATT-024, UA-008 | CFL-042, CFL-043, CFL-049, CFL-069, CFL-077, CFL-089 |
| ADP-030 | OVL-107, OVL-157, OVL-158 | ANTH-011, ANTH-014, ECC-005, SUPER-015 | — |
| ADP-031 | OVL-115, OVL-116 | ANTH-007, MATT-027, MATT-029 | CFL-002, CFL-040, CFL-051 |
| ADP-032 | OVL-119, OVL-120, OVL-121, OVL-122 | ANTH-008, ANTH-012, ANTH-013, ANTH-019 | CFL-017, CFL-018, CFL-020, CFL-046 |
| ADP-033 | OVL-128, OVL-129, OVL-132, OVL-137 | ADDY-013, ANTH-009, ECC-006, IMP-001, UIUX-003, UIUX-007 | CFL-033, CFL-042, CFL-046, CFL-049, CFL-069 |
| ADP-034 | OVL-130, OVL-131, OVL-133 | ADDY-013, ANTH-009, ECC-006, IMP-001, UIUX-006, UIUX-007 | CFL-002, CFL-040, CFL-051 |

## 5. Existing practices retained

OVL-001, OVL-007, OVL-018, OVL-036, OVL-037, OVL-041, OVL-044, OVL-049, OVL-050, OVL-051, OVL-058, OVL-060, OVL-061, OVL-062, OVL-070, OVL-080, OVL-083, OVL-084, OVL-090, OVL-092, OVL-097, OVL-112, OVL-159, OVL-160, OVL-161, OVL-175, OVL-177.

The planner already elicits intent, weighs alternatives, maps acceptance and challenges evidence. The developer approves consequential direction. Codex already inspects the repository, preserves unrelated behavior, verifies the full suite and reports blockers. A new standalone routing or verification layer would duplicate these interactions. The critical review stop and three-failure limit retain their different triggers. Existing version checkpoint aspirations do not make release tooling active.

DEC-001 makes OVL-084 a retained obligation even though its historical screen records a preference conflict. DEC-002 absorbs the central outcome of OVL-018 without a parallel ADR system. OVL-049 and OVL-051 retain existing escalation and unaffected-work rules, not unilateral plan edits or a blanket halt. OVL-062 retains approval-controlled cleanup. OVL-175 retains visual comparison without automatic capture. Section 3 identifies the remaining reasons individually.

## 6. Conditional operational capabilities

All proposals inherit §4.5 and §16.2 of Phase 01. Ordinary commands within current permissions remain available. New tools, installations, elevation, deletion, destructive actions and outside writes require their existing approvals. Only the human controls remote pushes, server or port activation and deployment. Credentials stay out of conversations and source control. External transfer needs its own authority. No expenditure. Native Windows remains the operating context. Neither an event nor a supplied script demonstrates permission, enforcement or successful operation.

| Practice | Operational threshold | Residual limit or maintenance |
|---|---|---|
| ADP-006, ADP-007, ADP-008 | Approved target, disposable input and safe recovery for migrations, transaction tests and experiments. No live data movement by inference. | Local tests can miss consumers or service failures. Update compatibility cases as versions change. |
| ADP-009, ADP-010 | Known base and scoped worktree. Commits need prior explanation. Reset, removal and publication remain distinct actions. | Local comparison can miss external effects. Isolated copies need space and cleanup. |
| ADP-011, ADP-012 | Existing lint or runner plus an authorized target and, for automatic work, trigger, command set, permitted reads and writes and stop boundary. A failed prerequisite leaves downstream checks unverified. | Local diagnostics do not enforce remote policy. A blocking claim requires evidence from the caller and actual configuration. No formatter writes from validation authority. |
| ADP-017–ADP-020, ADP-022 | Existing suite and fixtures. Rendered flows need an authorized target, browser, scoped capture and human access where relevant. Scanners must already be permitted. | Source review cannot establish rendered behavior. Keyboard checks and tools cannot certify overall accessibility. A failed diagnostic is not necessarily a reproduced defect. |
| ADP-023–ADP-025 | Controlled data, approved local storage and workloads, no new monitoring endpoint. Compare reproducible inputs, not production assumptions. | Logs need retention discipline. Repeated probes cost compute. No proof of security from passing examples. |
| ADP-027 | Single agent by default. A justified exception needs explicit approval, expected benefit exceeding coordination costs, bounded scope and capability to terminate every temporary worker before the consolidated report. No nested permission by inheritance. | If unavailable, independent assessment remains absent. An authorized human reader or separate reviewer is distinct from Codex self-verification. No standing workers. |
| ADP-028, ADP-029 | Release preparation and authorized local documentation checks only. Executing a setup example may require distinct permissions. | A checklist cannot prove rollback or installation success. Record static-only verification as such. |
| ADP-030, ADP-031 | Design cases or inspect authorized existing results. Separate access, consent and cost evidence for actual trials, external readers or confidential inputs. | No new agent invocation, sharing or grading service follows. Case upkeep and selection bias remain. |
| ADP-032 | Requested format, available converters, safe output path and explicit authority for replacement, cleanup or macros. | Native Windows fallback, rendering and recalculation parity are unknown. Manual inspection loses structural or formula guarantees. |
| ADP-033, ADP-034 | Real interface scope and available representative states. No implicit package generators, screenshot capture, font requests or live service. | Markdown can describe design decisions but cannot inspect pixels or validate runtime interaction. |

Graphify and Ponytail remain confirmed future installations. No installed index, retrieval speed, orchestration feature, maintenance cost or interoperability is inferred. ADP-003 works by inspecting actual evidence. Graph construction, automatic retrieval, scheduling, hooks and independent review cannot be reproduced by Markdown.

## 7. Development-cycle and framework mapping

Proposed primary home and necessary references only. The first column of the cycle table follows Phase 01 section numbering. A cross-reference does not duplicate ownership. No framework file is populated.

| Primary destination | Owns | References practices owned elsewhere |
|---|---|---|
| frameworks/AGENTS.md | ADP-015 | ADP-014, ADP-027 |
| frameworks/PLANNING.md | ADP-001, ADP-002, ADP-003, ADP-004, ADP-008, ADP-013, ADP-014 | ADP-016 |
| frameworks/DESIGN.md | ADP-005, ADP-006, ADP-033 | ADP-001, ADP-002, ADP-003, ADP-011, ADP-034 |
| frameworks/IMPLEMENTATION.md | ADP-007, ADP-010, ADP-017 | ADP-005, ADP-006, ADP-009, ADP-013, ADP-015, ADP-024, ADP-033 |
| frameworks/TESTING.md | ADP-018, ADP-019, ADP-030 | ADP-007, ADP-008, ADP-012, ADP-017, ADP-020, ADP-022, ADP-032 |
| frameworks/VERIFICATION.md | ADP-011, ADP-012, ADP-020, ADP-024, ADP-025, ADP-029, ADP-032, ADP-034 | ADP-004, ADP-019, ADP-021, ADP-023, ADP-028, ADP-030, ADP-031 |
| frameworks/DEBUGGING.md | ADP-022, ADP-023 | ADP-018 |
| frameworks/CODE_REVIEW.md | ADP-009, ADP-026, ADP-027 | ADP-010, ADP-025 |
| frameworks/REPORTING.md | ADP-016, ADP-021, ADP-028, ADP-031 | ADP-026, ADP-029 |

| Phase 01 | Practice links |
|---|---|
| §1 | ADP-001, ADP-002, ADP-008 |
| §2 | ADP-001, ADP-002, ADP-004, ADP-033 |
| §3 | ADP-002, ADP-003, ADP-005, ADP-006, ADP-007, ADP-011, ADP-024, ADP-025, ADP-033 |
| §4 | ADP-009, ADP-010, ADP-011, ADP-012, ADP-014, ADP-015, ADP-028, ADP-032 |
| §5 | ADP-001, ADP-003, ADP-014, ADP-016, ADP-021, ADP-026 |
| §6 | ADP-015, ADP-016, ADP-021, ADP-022, ADP-027, ADP-030 |
| §7 | ADP-004, ADP-008, ADP-013, ADP-014, ADP-027 |
| §8 | ADP-014, ADP-015 |
| §9 | ADP-003, ADP-014, ADP-016, ADP-029, ADP-033 |
| §10 | ADP-005, ADP-006, ADP-007, ADP-009, ADP-013, ADP-017, ADP-018, ADP-024, ADP-029, ADP-033, ADP-034 |
| §11 | ADP-006, ADP-008, ADP-012, ADP-017, ADP-018, ADP-019, ADP-020, ADP-021, ADP-034 |
| §12 | ADP-004, ADP-011, ADP-012, ADP-019, ADP-020, ADP-021, ADP-023, ADP-025, ADP-026, ADP-030, ADP-031, ADP-032, ADP-034 |
| §13 | ADP-007, ADP-018, ADP-022, ADP-023 |
| §14 | ADP-009, ADP-017, ADP-025, ADP-026, ADP-027, ADP-034 |
| §15 | ADP-004, ADP-013, ADP-016, ADP-021 |
| §16 | ADP-010, ADP-015, ADP-026, ADP-028 |
| §17 | ADP-029, ADP-031, ADP-032 |
| §18 | ADP-003, ADP-014, ADP-016, ADP-024, ADP-027, ADP-030 |
| §19 | ADP-010, ADP-023, ADP-025, ADP-028, ADP-029 |
| §20 | ADP-002, ADP-012, ADP-016, ADP-022, ADP-027, ADP-030 |

## 8. Resource and maintenance implications

The candidate set is a menu by trigger, not 34 deliverables per execution. A narrow utility change may use the existing prompt, approved records, project checks and report alone. The proposed mandatory additions are a scope and evidence check within those existing steps. No extra standing report, worker or ticket system is justified by selection.

- **Prompt and exploration cost.** ADP-013–ADP-016 can share one preparation and transfer pass. Scale optional examples and implementation detail to uncertainty. Keep objectives, mandatory context, boundaries, failure handling and acceptance explicit. Repository understanding remains required except for existing narrow exceptions. Evidence does not establish that repeated reads are a measured source of waste.
- **Reuse and design.** ADP-001–ADP-005 can share the initial comparison and existing records. Deep market surveys, alternate designs and glossary maintenance for every small edit would defeat proportionality. A free license alone does not establish zero operating cost.
- **Code and debugging.** ADP-017, ADP-018 and ADP-022 can use the same reproducible failure and regression evidence. Avoid duplicating test scaffolds or running separate equivalent checks against identical state. Full-suite execution after each implementation prompt remains mandatory. Changed code invalidates earlier proof.
- **Review and reporting.** ADP-009, ADP-021, ADP-026 and ADP-029 can share one change inventory and evidence set. Summary references should make results locatable without copying transcripts or exposing secrets. The planner still evaluates results. Required external Markdown coverage costs maintenance even with shared references.
- **Operational cost.** CI setup, browser tests, accessibility checks, renderers, telemetry, migration fixtures and independent review each have failure modes and recurring upkeep. Their combined local CPU, disk, supervision and token cost could outweigh the benefit on small projects. A local transport can still invoke a remote provider. No entitlement, runtime parity or savings assumed.

A later assessment could compare representative tasks by rework, unexplained changes, missed acceptance items, elapsed time, context use and human interventions with verification scope held constant. No trials or instrumentation were performed.

## 9. Phase 06 transfer register

PHASE-06 rows are preliminary referrals only. DEFER rows form a separate evidence queue for later disposition, without a presumption of rejection. Each entry inherits the precise trigger and evidence in Phase 04 by OVL and the package operating limits in Phase 02. Excluded branches below do not create additional primary dispositions.

### PHASE-06

| OVL | Phase 02 | CFL | Reason or missing evidence |
|---|---|---|---|
| OVL-002 | ADDY-017, SUPER-001 | CFL-001, CFL-057 | Serial questioning adds turns against grouped preference. |
| OVL-009 | MATT-018 | CFL-030 | Maintainer role and tracker process exceed the personal delivery cycle. |
| OVL-022 | MATT-009 | CFL-002 | HTML survey and commissioned exploration duplicate architecture comparison. |
| OVL-027 | MATT-014 | CFL-014, CFL-017 | Skill installation conventions do not improve the portable method. |
| OVL-040 | MATT-019 | CFL-085 | Extra map decision and tracker setup duplicate existing planning judgment. |
| OVL-046 | ADDY-026, MATT-001, SUPER-012 | CFL-013, CFL-014, CFL-086 | Broad skill consultation adds activation cost and competes with planner direction. |
| OVL-054 | MATT-021, MATT-022 | CFL-002, CFL-003, CFL-004, CFL-006, CFL-068 | Background successor risks surviving reporting and bypassing manual transfer. |
| OVL-055 | MATT-022 | CFL-018, CFL-033, CFL-042, CFL-049, CFL-063, CFL-074 | Parallel wiki authority duplicates the canonical records. |
| OVL-059 | ECC-009 | CFL-014, CFL-015, CFL-018, CFL-054 | Edit counters are weak context proxies with additional hook overhead. |
| OVL-064 | ADDY-006 | CFL-015, CFL-016, CFL-018, CFL-019 | Masking writes during reads and risks stranded placeholders. |
| OVL-065 | ECC-003, ECC-007 | CFL-046 | Mandatory immutable updates independent of stack lack demonstrated need. |
| OVL-071 | ECC-007, ECC-010 | CFL-025, CFL-039, CFL-067 | A fixed percentage adds a universal gate without project justification. |
| OVL-104 | MATT-007, SUPER-008 | CFL-002, CFL-004, CFL-023, CFL-040, CFL-041, CFL-056, CFL-062, CFL-078, CFL-088 | Routine worker delivery and mandatory delegation undermine single-agent ownership. |
| OVL-105 | MATT-023 | CFL-007, CFL-020, CFL-068 | Workflow specifications duplicate task and approval records for ordinary iterations. |
| OVL-110 | ANTH-001 | CFL-050 | Catalog-specific referrals lack development-cycle benefit. |
| OVL-111 | ANTH-006 | — | Fixed conversational nudges duplicate planner evidence review. |
| OVL-113 | MATT-036 | CFL-050 | Persistent tutoring changes the project purpose and record burden. |
| OVL-114 | MATT-032 | CFL-017, CFL-027, CFL-046 | Course-specific scaffolding and internal lint are outside established needs. |
| OVL-117 | MATT-028 | CFL-049 | Unsequenced fragments add an ungoverned parallel record. |
| OVL-118 | ANTH-010 | — | Organizational templates duplicate reporting without an identified recipient need. |
| OVL-123 | ANTH-002 | CFL-046 | Seeded creative viewer is unrelated to general development evidence. |
| OVL-124 | ANTH-004 | CFL-046 | Prescribed art philosophy lacks established project need. |
| OVL-125 | ANTH-015 | CFL-046 | Platform-specific animation optimization has no current use case. |
| OVL-126 | ANTH-003, ANTH-016 | — | Fixed brand palettes cannot stand in for project-specific identity. |
| OVL-135 | UIUX-001 | CFL-032, CFL-046, CFL-055 | Campaign banner workflow lacks an identified project requirement. |
| OVL-139 | UIUX-003, UIUX-005 | CFL-046 | Deck-specific reference routing adds little beyond artifact inspection. |
| OVL-141 | UIUX-004 | CFL-034, CFL-035, CFL-046 | Provider-specific identity generation exceeds established UI validation objectives. |
| OVL-142 | IMP-001, UIUX-004 | CFL-034, CFL-035, CFL-083 | External imagery introduces avoidable exposure and possible expenditure. |
| OVL-145 | UIUX-007 | CFL-020, CFL-033, CFL-042, CFL-049, CFL-070 | Parallel master and page override hierarchy duplicates current design authority. |
| OVL-155 | UA-009 | CFL-034, CFL-035, CFL-036, CFL-083, CFL-087 | Hosted graph publication adds disclosure and plan requirements without demonstrated need. |
| OVL-162 | MATT-007 | CFL-002, CFL-004, CFL-020, CFL-023, CFL-028, CFL-029, CFL-030, CFL-041, CFL-056, CFL-065, CFL-088 | Delegated integration, resets and publication exceed current delivery needs. |
| OVL-168 | ECC-004, ECC-009 | CFL-014, CFL-015, CFL-018, CFL-033, CFL-042, CFL-054, CFL-063 | Path markers and empty templates cannot replace canonical continuity. |
| OVL-170 | ADDY-022 | CFL-002, CFL-004 | Default specialist fan-out lacks case-specific justification. |
| OVL-174 | MATT-022 | CFL-005, CFL-053 | Recurring autonomous launches conflict with manual execution authority. |

### DEFER

| OVL | Phase 02 | CFL | Reason or missing evidence |
|---|---|---|---|
| OVL-013 | ADDY-023 | CFL-015, CFL-033 | Cache validity, sensitive retention and host hook support unverified. |
| OVL-014 | ANTH-005 | CFL-034, CFL-035 | No established provider requirement, free entitlement or credential route. |
| OVL-024 | ECC-002 | CFL-046 | Database engine and workload fit unknown. |
| OVL-026 | MATT-020 | CFL-016, CFL-017 | Native shell portability and setup demand uncertain. |
| OVL-030 | MATT-030 | CFL-015, CFL-016, CFL-033, CFL-038, CFL-087 | Host denial semantics and command-log exposure unresolved. |
| OVL-033 | ADDY-007 | CFL-017, CFL-038, CFL-039, CFL-067 | Scanner formats, failure handling and caller enforcement lack project evidence. |
| OVL-047 | ADDY-026 | CFL-014, CFL-015, CFL-086 | Unwired lifecycle integration and host parity unknown. |
| OVL-057 | ECC-004 | CFL-014, CFL-015, CFL-018, CFL-033, CFL-054, CFL-087 | Hook path and actual persistence differ, no reliable recall demonstrated. |
| OVL-074 | MATT-031 | CFL-017, CFL-046 | Specific TypeScript fixture helper and dependency need unverified. |
| OVL-076 | ANTH-018 | CFL-031 | Automatic lifecycle management lacks demonstrated Windows cleanup and port authority. |
| OVL-102 | SUPER-002 | CFL-002, CFL-033, CFL-045, CFL-087 | Historical access, isolation and analyst lifecycle remain unverified. |
| OVL-106 | MATT-026 | CFL-037, CFL-053, CFL-068, CFL-079 | Disposable runner cost, triggers and cleanup remain unverified. |
| OVL-108 | ANTH-014, SUPER-015 | CFL-002, CFL-029, CFL-034, CFL-040 | Controlled independent trials require unverified host facilities and budget. |
| OVL-109 | ANTH-011 | CFL-017 | No approved target server or integration need. |
| OVL-127 | ANTH-017 | CFL-016, CFL-017, CFL-020, CFL-046 | Bundler, global package changes and destructive cleanup require separate evidence. |
| OVL-134 | IMP-001 | CFL-017, CFL-031, CFL-032, CFL-071 | Live service and detector portability uncertain. |
| OVL-136 | UIUX-002 | CFL-046, CFL-070 | Generator compatibility with existing assets and overwrite behavior unresolved. |
| OVL-138 | UIUX-003 | CFL-017, CFL-038, CFL-046, CFL-070 | Automated token scans and CSS generation need verified project integration. |
| OVL-140 | UIUX-005 | CFL-046, CFL-047 | Recursive handoff termination and chart library support unresolved. |
| OVL-143 | UIUX-006 | CFL-017, CFL-020, CFL-046 | Registry effects, configuration writes and stack need uncertain. |
| OVL-144 | UIUX-007 | CFL-046, CFL-070 | Catalog quality, domain fit and incremental benefit over the brief are unverified. |
| OVL-146 | UA-010 | CFL-002, CFL-033, CFL-043, CFL-087 | Index construction, freshness, worker cost and incremental utility unmeasured. |
| OVL-147 | UA-001, UA-005, UA-008 | CFL-012, CFL-043, CFL-073 | No verified current graph or retrieval host. |
| OVL-149 | UA-002 | CFL-017, CFL-031 | Viewer requires an index, supervised service and authorized ports. |
| OVL-150 | UA-003 | CFL-033, CFL-043 | Indirect effects and persistent overlay reliability unresolved. |
| OVL-151 | UA-004 | CFL-002, CFL-020, CFL-031, CFL-033, CFL-043 | Inferred domain merge quality and worker requirements unknown. |
| OVL-152 | UA-006 | CFL-002, CFL-020, CFL-031, CFL-034, CFL-035, CFL-043, CFL-087 | No verified token, approved external scope or partial-batch recovery. |
| OVL-153 | UA-007 | CFL-002, CFL-020, CFL-031, CFL-033, CFL-043 | Persistent inferred claims need validation and bounded storage. |
| OVL-156 | ANTH-014 | CFL-014, CFL-017, CFL-018, CFL-033, CFL-034, CFL-045, CFL-087 | CLI support, trial permissions and temporary writes unverified. |
| OVL-163 | ANTH-014 | CFL-017 | Packaging has no verified target runtime or distribution requirement. |
| OVL-164 | ANTH-011 | CFL-017, CFL-031, CFL-034, CFL-035, CFL-083 | Model grading entitlement, credentials and external processing unresolved. |
| OVL-165 | ANTH-005 | CFL-034, CFL-035 | Provider-specific probe need, retry limits and spend status unknown. |
| OVL-166 | IMP-001 | CFL-014, CFL-015, CFL-017, CFL-038, CFL-071 | Edit event availability and visual coverage unverified. |
| OVL-167 | ECC-011 | CFL-014, CFL-015, CFL-017, CFL-038, CFL-054 | Host-dependent formatting writes exceed validation-only preauthorization. |
| OVL-173 | ANTH-008, ANTH-013, ANTH-019 | CFL-016, CFL-017, CFL-046 | Native conversion parity, cleanup and tool versions remain unverified. |

### Separate branches

| Parent capabilities | Route | Excluded or unresolved portion | Parent skill evidence | Conflict context |
|---|---|---|---|---|
| OVL-003, OVL-010, OVL-012, OVL-021, OVL-039 | PHASE-06 | Automatic fact-finding workers, nested research, separate tracker provisioning and research pushes add coordination or breach publication control. Only the reasoning and local records transfer. | ADDY-020, ADDY-023, ANTH-005, MATT-003, MATT-006, MATT-009, MATT-012, MATT-017, MATT-019, MATT-033, MATT-034 | CFL-002, CFL-020, CFL-029, CFL-030, CFL-049, CFL-050, CFL-057, CFL-058, CFL-084, CFL-085 |
| OVL-006, OVL-016, OVL-017, OVL-043, OVL-053, OVL-056, OVL-101, OVL-132, OVL-154 | PHASE-06 | Separate authoritative specs, outside summaries, automatic rule changes or replacing required content with pointers compete with approved context and transfer rules. | ADDY-008, ADDY-015, ADDY-024, ECC-004, ECC-007, IMP-001, MATT-013, MATT-016, MATT-021, MATT-035, MATT-039, UA-008 | CFL-007, CFL-011, CFL-018, CFL-030, CFL-033, CFL-042, CFL-043, CFL-045, CFL-049, CFL-058, CFL-063, CFL-064, CFL-069, CFL-072, CFL-074, CFL-080, CFL-087, CFL-089 |
| OVL-007, OVL-025, OVL-067, OVL-068, OVL-069, OVL-084 | PHASE-06 | No blanket prototype waiver, incomplete hidden path, universal feature TDD, mandatory restart deletion or compelled commit per slice. Design approval still precedes execution. | ADDY-009, ADDY-016, ADDY-020, ADDY-025, ECC-007, ECC-010, MATT-004, MATT-008, MATT-011, MATT-015, SUPER-001, SUPER-009, SUPER-010 | CFL-002, CFL-020, CFL-021, CFL-022, CFL-023, CFL-024, CFL-027, CFL-031, CFL-059, CFL-060, CFL-065, CFL-068, CFL-082 |
| OVL-028, OVL-029, OVL-062, OVL-066, OVL-088, OVL-096, OVL-098 | PHASE-06 | Unapproved removal, reset, neutral-result rollback, autonomous release or agent push conflicts with existing authority. Preparing a change never confers execution permission. | ADDY-010, ADDY-014, ADDY-019, ADDY-022, KARP-001, MATT-017, SUPER-005, SUPER-011 | CFL-020, CFL-027, CFL-028, CFL-029, CFL-031, CFL-034, CFL-035, CFL-037, CFL-044, CFL-052, CFL-065, CFL-081 |
| OVL-031, OVL-034, OVL-035, OVL-079, OVL-169 | DEFER | New rule installers, scan runners, remote merge blocking and lifecycle hooks require host, cost and failure-path evidence separate from local validation. | ADDY-001, ADDY-004, ECC-011, MATT-025, MATT-026 | CFL-016, CFL-017, CFL-026, CFL-034, CFL-037, CFL-038, CFL-066, CFL-071, CFL-079 |
| OVL-048, OVL-091, OVL-094, OVL-103, OVL-108, OVL-172 | PHASE-06 | Default fan-out, persistent workers, nested delegation or claiming independent self-review changes authority or misstates evidence. The approved bounded exception remains available. | ADDY-005, ADDY-012, ANTH-014, MATT-002, MATT-007, MATT-008, SUPER-003, SUPER-004, SUPER-007, SUPER-008, SUPER-015, UA-010 | CFL-002, CFL-007, CFL-016, CFL-017, CFL-020, CFL-023, CFL-027, CFL-029, CFL-034, CFL-040, CFL-041, CFL-061, CFL-062, CFL-065, CFL-076, CFL-078, CFL-088 |
| OVL-076, OVL-119, OVL-120, OVL-121, OVL-122, OVL-134, OVL-175 | DEFER | Server launch, capture, conversion fallback, cleanup and workbook replacement depend on actual environment and permission. Unauthorized action is outside selection. | ADDY-003, ANTH-008, ANTH-012, ANTH-013, ANTH-018, ANTH-019, IMP-001 | CFL-017, CFL-018, CFL-020, CFL-031, CFL-032, CFL-046, CFL-055, CFL-071 |
| OVL-107, OVL-156, OVL-157, OVL-158, OVL-164, OVL-165 | DEFER | Live provider trials and grading need service, payload, authorization and cost evidence. Incremental spend has no permitted branch. | ANTH-005, ANTH-011, ANTH-014, ECC-005, SUPER-015 | CFL-014, CFL-017, CFL-018, CFL-031, CFL-033, CFL-034, CFL-035, CFL-045, CFL-083, CFL-087 |
| OVL-128, OVL-129, OVL-133, OVL-137, OVL-148, OVL-154 | DEFER | Automated design generation, live critique and graph-backed retrieval require separate technical evidence. Local judgment cannot establish their effectiveness. | ADDY-013, ANTH-009, ECC-006, IMP-001, UA-001, UA-005, UA-008, UIUX-003, UIUX-007 | CFL-002, CFL-040, CFL-042, CFL-043, CFL-046, CFL-049, CFL-051, CFL-089 |

## 10. Outstanding developer decisions

No further cross-project policy decision is required to complete selection. DEC-001 through DEC-006 are settled. The proposals still require review and approval. Choosing a concrete target standard, rollout scope, recipient, allowed validation event or worker exception remains project-specific. Missing Windows parity, quotas, tool versions, scanner exit handling, graph accuracy and reviewer isolation are evidence gaps. A policy vote cannot establish them.

## 11. Coverage and completion audit

| Primary disposition | OVL count |
|---|---|
| RETAIN | 27 |
| ADAPT | 36 |
| ADOPT | 13 |
| CONDITIONAL | 32 |
| DEFER | 35 |
| PHASE-06 | 34 |
| Total | 177 |

| Candidate dimension | Value | ADP count |
|---|---|---|
| Scope | Universal | 5 |
| Scope | Phase-specific | 15 |
| Scope | Category-specific | 10 |
| Scope | Operational | 4 |
| Actor | Shared | 18 |
| Actor | Coding agent | 13 |
| Actor | Planning LLM | 2 |
| Actor | Developer | 1 |
| Obligation | Recommended | 16 |
| Obligation | Mandatory | 2 |
| Obligation | Conditional | 15 |
| Obligation | Optional | 1 |
| Mechanism | Markdown | 14 |
| Mechanism | Existing tools | 8 |
| Mechanism | Additional infrastructure | 1 |
| Mechanism | Hybrid | 11 |

| Package prefix | Skills | OVL touched | ADP source groups |
|---|---|---|---|
| ADDY | 26 | 65 | 25 |
| KARP | 1 | 8 | 0 |
| ANTH | 19 | 29 | 7 |
| ECC | 11 | 24 | 14 |
| MATT | 39 | 60 | 22 |
| SUPER | 15 | 35 | 11 |
| IMP | 1 | 9 | 3 |
| UIUX | 7 | 15 | 3 |
| UA | 10 | 11 | 3 |

All 177 capability rows preserve 295 Phase 03 skill links across 129 skills and nine packages. All 27 historical UNKNOWN comparisons remain visible. The 89 CFL relationships remain traceable by the Phase 04 screening index. Package counts overlap. The 81 selected capability rows consolidate to 34 candidate practices, each with one primary destination. Every dimension totals 34. All twenty cycle sections and nine intended destinations are mapped. The branch queue is non-additive.

Audit checks include ordered IDs, historical classifications, one primary outcome per capability, bidirectional selected membership, contributor and conflict attribution, retained and transfer partitions, framework coverage and distribution counts. All six approvals are reflected in the revised baseline and the historical decision overlay. No preceding analysis is thereby approved. Only the three authorized documents changed. Single-agent static analysis used no reference execution, installation, external research or new infrastructure. Phase 06 and Phase 07 remain unstarted.
