# 01 — Development Cycle Baseline

Status: consolidated interview baseline, pending developer validation. This document describes existing practices, stated requirements and desired improvements; it is not the final agent instruction framework. No external skill practices are adopted here.

The developer approved DEC-001 through DEC-006 on 2026-12-26. These requirements govern their specific subjects. The rest of the interview baseline retains its validation status.

## 1. Project Initiation

### 1.1. Project Origins

The developer primarily undertakes projects involving:

- Research.
- Automation.
- Web applications.
- Personal utilities.

Projects generally originate from personal needs, academic research or experimentation.

Development typically begins with a broad idea rather than a formally defined problem. A generally consistent development cycle is employed across different project types, sizes and levels of complexity.

### 1.2. Initial Interaction with the Planning LLM

The developer introduces a project through a broad description of the intended outcome, potentially supplemented by written examples, images or other illustrative material.

Project understanding is progressively developed through multiple conversational exchanges rather than through a comprehensive initial specification.

The planning LLM is expected to:

- Understand and help realize the developer's vision.
- Question assumptions.
- Challenge project feasibility when appropriate.
- Assist in refining the initial idea.
- Establish a sufficiently convincing direction before implementation.

Explicit professional role assignments and preliminary research are employed conditionally rather than as mandatory practices.

### 1.3. Objectives, Feasibility and Scope

Formal problem statements are not routinely established.

Success is primarily evaluated according to whether the general project objective has been accomplished and whether the resulting implementation operates without apparent failures.

Intended users, use cases and operating conditions are explicitly identified only when considered necessary.

Technical feasibility, implementation complexity, costs and risks are not systematically evaluated before project commitment.

Projects operate under a strict zero-cost resource constraint. Existing solutions are considered when they are available free of charge.

Project scope evolves organically. The developer generally favors establishing a minimum viable product before pursuing additional functionality.

### 1.4. Initial Project Artifacts

Formal project specifications are not routinely produced before implementation. Instead, the developer relies on conversational interaction to establish the planning LLM's understanding of the project.

The planning LLM dynamically determines subsequent development steps and is generally responsible for establishing milestones, development phases and task sequencing when needed.

The canonical project context document holds stable information. A separate decision register holds explicitly approved decisions. Comprehensive Markdown handoffs convey both along with changing progress.

The developer explicitly approves the proposed project direction before authorizing implementation by the coding agent.

### 1.5. Adaptation and Strategic Reassessment

Even small or experimental projects undergo conversational planning. The developer expects the planning LLM to establish a convincing justification for proceeding.

When significant changes to project understanding occur, the developer may temporarily suspend progress, reconsider the situation and resume discussion until satisfied with the revised direction.

Projects may be abandoned, redesigned or suspended because of:

- Scope creep.
- Insufficient resources.
- Excessive execution-time requirements.

The primary reported difficulty during project initiation is token management.

Initial planning is considered sufficiently complete when the developer judges the proposed project direction to be sound.

### 1.6. Practice Classification

**Established practices**

- Conversational project exploration.
- Human approval before implementation.
- MVP-first development.
- Dynamic LLM-driven planning.
- Markdown-based handoffs.
- Strategic reassessment when significant changes arise.
- Strict zero-cost resource requirement.

**Conditional practices**

- Explicit LLM role assignment.
- Preliminary research.
- Identification of intended users and operating conditions.
- Consideration of existing free solutions.

**Informal practices**

- Project feasibility assessment.
- Scope management.
- Evaluation of project readiness.
- Definition of project success.

**Absent or non-systematic practices**

- Formal initial problem statements.
- Comprehensive project specifications.
- Systematic feasibility and risk assessment.
- Exhaustive measurable criteria at the initial idea stage. Once defined, all criteria enter the register in §2.6.
- Predetermined project roadmaps.

**Desired improvements explicitly identified by the developer**

- Systematic evaluation of technical feasibility.
- Assessment of implementation complexity.
- Assessment of costs and risks.
- Improved token management.

### 1.7. Unresolved Baseline Details

The following aspects require further clarification:

- The criteria used to judge whether a project direction is sound.
- The specific causes of token-management difficulties.
- The practical execution-time limits for individual computations; the overall project threshold is approximately one month of calendar time.
- The timing, structure and frequency of Markdown handoffs.
- Whether the MVP boundary is explicitly communicated to the planning LLM.

## 2. Requirements Engineering

### 2.1. Requirements Elicitation

Requirements are primarily established through conversational interaction with the planning LLM.

Active requirements elicitation is generally requested during the initial project discussion. During subsequent development, the developer intervenes whenever the proposed direction appears inconsistent with the intended outcome.

When ambiguity arises, the planning LLM is expected to request clarification rather than silently resolve significant uncertainties through assumptions.

The planning LLM is expected to identify potentially relevant requirements that the developer has not considered.

Distinctions between mandatory requirements, preferences and optional functionality emerge progressively throughout development rather than being comprehensively established upfront.

Negative requirements and scope restrictions are generally communicated during initial planning or when the proposed project scope becomes excessively broad.

Examples of expected inputs and outputs are provided conditionally.

For web applications, detailed visual references, screenshots, mockups and interface descriptions are generally introduced when the MVP is nearly complete or has already been completed.

### 2.2. Requirements Ownership and Agent Autonomy

The developer retains final authority over project direction.

Additional functionality proposed by the planning LLM is evaluated before adoption.

The planning LLM may independently make minor product decisions, provided that those decisions do not:

- Introduce unnecessary codebase verbosity.
- Cause excessive token consumption.
- Require paid resources.

Continuation of the proposed development plan requires explicit developer approval.

The planning LLM is expected to disclose assumptions and decisions made without explicit developer guidance.

The coding agent may improve upon assigned requirements when appropriate, provided that such deviations or improvements are disclosed to the developer.

When a requirement is impractical, infeasible or impossible to implement, the coding agent is expected to report the issue directly.

### 2.3. Requirements Preservation

The planning LLM is expected to retain previously established requirements throughout a conversation.

The developer reports occasional instances of forgotten, contradicted or silently modified requirements, estimated to occur less than 10% of the time. This estimate is subjective and has not been formally measured.

When context limitations require transitioning to a new conversation, the planning LLM is instructed to produce explicit Markdown handoff documents.

Handoffs preserve both established requirements and project progress.

The original handoff remains historical evidence. Under DEC-002 only an explicitly approved decision can supersede another approved decision. Recency alone grants no authority. Reconcile handoffs against the canonical context and decision register and disclose conflicts to the developer.

Subsequent requirement changes are generally communicated through the active conversation rather than through retroactive modification of previous documentation.

### 2.4. Resource and Technology Constraints

Projects are subject to a strict zero-cost resource requirement.

The developer does not currently apply a formal distinction between:

- Free software.
- Open-source software.
- Free-tier services.
- Locally executable solutions.

Preferred development technologies include:

- Python.
- JavaScript.
- React.

Preferred development environments include:

- PyCharm.
- WebStorm.
- Visual Studio Code, when appropriate.

Hardware, memory, storage and computational constraints are not systematically established before implementation.

A total calendar project duration exceeding approximately one month is generally considered excessive.

Security, privacy, maintainability and performance requirements are explicitly communicated to the planning LLM, but their dedicated evaluation and improvement generally occur after most MVP functionality has been implemented.

### 2.5. MVP and Scope Management

MVP functionality is determined collaboratively through initial planning with the planning LLM.

The developer explicitly discourages:

- Overengineering.
- Premature optimization.

New functionality identified during development is evaluated before implementation.

Deferred functionality stays explicit in handoffs and the unified acceptance register with its required milestone. Deferral does not mean completion or removal.

The developer has not reported unnecessary scope expansion by the planning LLM but has experienced instances of the coding agent implementing more functionality than requested.

When excessive scope expansion occurs, the developer intervenes through direct communication with the LLM.

### 2.6. Acceptance Criteria and Validation

Before an implementation task begins, the developer generally possesses a conceptual understanding of the intended successful outcome.

The planning LLM is expected to translate that understanding into task-specific acceptance criteria. Under DEC-004 maintain one acceptance register. Assign each criterion to its required milestone and track outstanding, deferred and satisfied criteria against evidence. The developer retains final acceptance.

For conventional software development, successful execution and automated tests produced by the coding agent generally constitute sufficient evidence of correctness.

For research projects, successful execution alone is insufficient.

Research validation additionally requires:

- Scrutiny of the hypotheses.
- Scrutiny of the research methodology.
- Identification and resolution of open methodological issues wherever possible.
- Manual verification of results.
- Debugging and inspection of relevant code.

For web applications, visual acceptance may involve comparison against reference material. Research validation also includes comparison with external references when appropriate.

Final acceptance decisions are made by the developer, informed by the planning LLM's interpretation of the available evidence.

### 2.7. Requirements-Related Difficulties

The developer reports occasional misunderstandings arising from insufficiently detailed initial explanations.

The developer also expects the planning LLM to understand that ChatGPT and Codex participate in a shared development workflow rather than behave as unrelated participants.

No significant misunderstandings between the planning LLM and coding agent have been reported.

The developer has not reported substantial reimplementation caused by misunderstood original requirements.

A recurring difficulty is unexpected increases in coding agent token consumption despite apparently specific implementation prompts.

The causes of these increases have not yet been established.

### 2.8. Practice Classification

**Established practices**

- Conversational requirements elicitation.
- Clarification of significant ambiguities.
- Progressive refinement of requirements.
- Conditional agent autonomy.
- Disclosure of assumptions and deviations.
- Explicit human approval of plan continuation.
- Strict zero-cost resource requirements.
- Markdown-based requirements preservation.
- Evaluation of proposed functionality before adoption.
- Tracking deferred work in the unified acceptance register and reflecting it in comprehensive handoffs.
- Avoidance of overengineering and premature optimization.
- Domain-specific validation standards.

**Conditional practices**

- Active requirements interviews.
- Explicit negative requirements.
- Input and output examples.
- Visual reference material.
- Independent minor agent decisions.
- Agent-initiated implementation improvements.

**Informal practices**

- Requirements prioritization.
- MVP boundary definition.
- Task acceptance criteria from the developer's perspective.
- Project duration assessment.
- Requirements change management.

**Absent or non-systematic practices**

- Formal requirements traceability.
- Systematic requirements versioning.
- Upfront computational resource assessment.
- Formal classification of free resource models.
- Early systematic quality-attribute assessment.
- Systematic diagnosis of token consumption.

**Desired improvements explicitly identified by the developer**

- Understanding and controlling unexpected coding agent token consumption.

### 2.9. Unresolved Baseline Details

- The precise boundary between acceptable minor agent decisions and decisions requiring explicit approval.
- The storage format and synchronization method for canonical records and handoffs.
- The causes and measurable characteristics of unexpected token consumption.

## 3. Technology Selection and Architecture

### 3.1. Technology Selection

The developer retains authority over programming language selection.

Default technologies include:

- Python for research, automation and personal utilities.
- JavaScript and React for web applications.

The developer is proficient in JavaScript but recognizes the additional type-safety benefits of TypeScript.

Technical suitability is prioritized over familiarity when evaluating technologies. However, unfamiliar programming languages and frameworks are generally adopted only when suitable alternatives are unavailable.

The planning LLM is expected to:

- Compare relevant technological alternatives.
- Explain technology selection decisions.
- Justify recommendations according to project requirements.
- Respect the developer's preferred technologies and resource constraints.

### 3.2. Libraries and Dependencies

The developer generally prefers established libraries over independently implementing equivalent functionality, provided that the libraries have no known vulnerabilities.

External dependencies should be minimized, particularly for cybersecurity reasons.

The use of an external dependency for functionality available through the standard library is not categorically prohibited.

The following dependency characteristics are not currently evaluated through a systematic process:

- Maintenance status.
- Popularity.
- Documentation quality.
- Reliability.
- Licensing.
- Version reproducibility.

The planning LLM is expected to verify that proposed dependencies are genuinely free to use and identify relevant usage restrictions.

Installation of new dependencies by the coding agent requires explicit developer approval.

Dependency version pinning is not currently an established requirement.

The developer has not reported substantial project disruption caused by dependency conflicts, abandoned libraries or incompatibilities.

### 3.3. Architecture and Software Design

The overall software architecture is discussed with the planning LLM before implementation begins.

A complete directory structure is not necessarily established during initial planning.

Architectural decisions are application-dependent. The developer does not impose a universally monolithic or distributed architectural approach.

Cloud deployment requirements and extensive API usage are among the factors considered when evaluating architectural suitability.

Modularity and separation of concerns are explicitly requested.

The planning LLM is expected to explain architectural trade-offs and justify its recommendations.

The proposed architecture requires explicit developer approval.

The coding agent is expected to respect the approved architecture rather than independently restructure the project.

Substantial architectural changes require a separate planning discussion before implementation.

Architectural diagrams, component diagrams and data-flow diagrams are not currently employed systematically, although the developer considers them potentially useful.

The developer has not reported substantial refactoring caused by an unsuitable initial architecture.

### 3.4. Data Architecture and Persistence

Persistent storage mechanisms are selected collaboratively with the planning LLM.

Local storage mechanisms, including local files and lightweight databases such as SQLite, are generally preferred over external databases and cloud services.

Data schemas are generally designed by the planning LLM using the established project requirements and available information.

Data pipeline design explicitly considers:

- Data validation.
- Data integrity.
- Error handling.

Research projects require separation between:

- Raw data.
- Processed data.
- Generated results.

Experiments and data-processing operations are expected to be reproducible.

Backup, recovery and migration strategies have not been systematically established because previous projects have not reached a scale at which the developer considered these mechanisms necessary.

### 3.5. Computational Feasibility

The developer prefers local computation over external computing services.

Project scope may be reduced within acceptable limits to accommodate available hardware.

Small-scale experiments are preferred before committing to computationally expensive approaches.

The following computational planning practices are not currently established:

- Algorithmic complexity estimation.
- Preliminary execution-time estimation.
- Explicit computational resource budgets.
- Time limits for long-running computations.
- Formal stopping conditions.

The developer has encountered algorithms that were theoretically suitable but practically infeasible because of execution-time or resource requirements.

### 3.6. Architectural Documentation

Approved architectural decisions belong in the decision register and are summarized in comprehensive handoffs.

Handoffs include explanations of why particular technologies and architectural approaches were selected.

Rejected technological and architectural alternatives are not systematically documented.

The planning LLM is expected to maintain an understanding of the overall project architecture throughout development.

When transitioning to a new conversation, the developer generally provides the comprehensive handoff as the transfer document. The canonical context and approved decision register govern discrepancies.

Additional contextual information may be provided during the initial conversational exchanges when necessary.

Repository trees, selected source files and separate architectural overviews are not routinely provided during conversation transitions.

### 3.7. Technology-Related Difficulties and Desired Capabilities

The developer has not reported recurring problems involving:

- Unnecessarily complicated technology stacks.
- Recommendations of paid services contrary to project constraints.
- Unnecessary abstractions or dependencies.
- Outdated or incompatible technologies.
- Difficulty evaluating architectural recommendations.

The developer would like to incorporate workflow automation capabilities comparable to those provided by platforms such as n8n, subject to the strict zero-cost resource requirement.

The specific workflows to be automated and the preferred implementation mechanisms have not yet been established.

### 3.8. Practice Classification

**Established practices**

- Human-controlled programming language selection.
- Comparative technology evaluation.
- Technology selection justification.
- Dependency minimization.
- Explicit approval of dependency installation.
- Verification of free resource availability and restrictions.
- Collaborative architectural planning.
- Explicit architectural approval.
- Modularity and separation of concerns.
- Architectural change control.
- Local-first data persistence.
- Data validation and integrity considerations.
- Separation of raw data, processed data and generated results.
- Research reproducibility requirements.
- Architectural decisions in the register and handoffs.

**Conditional practices**

- Adoption of unfamiliar technologies.
- Use of external dependencies.
- Distributed or more complex architectures.
- Scope reduction to accommodate hardware limitations.
- Small-scale computational experiments.
- Additional context during conversation transitions.

**Informal practices**

- Dependency security evaluation.
- Computational feasibility assessment.
- Architectural complexity assessment.
- Data storage selection.
- Evaluation of hardware limitations.

**Absent or non-systematic practices**

- Dependency maintenance assessment.
- Dependency license verification.
- Dependency version pinning.
- Algorithmic complexity estimation.
- Execution-time estimation.
- Computational resource budgeting.
- Formal stopping conditions.
- Backup, recovery and migration planning.
- Documentation of rejected architectural alternatives.
- Architectural visualization.

**Desired improvements explicitly identified by the developer**

- Architectural, component and data-flow visualization.
- Zero-cost workflow automation.

### 3.9. Unresolved Baseline Details

- The process currently used to determine whether a dependency has known vulnerabilities.
- The practical criteria for adopting unfamiliar technologies.
- The acceptable limits of hardware-driven scope reduction.
- The mechanisms currently used to achieve research reproducibility.
- The specific workflows targeted for automation.
- Whether documenting rejected architectural approaches would provide sufficient value relative to its context and maintenance costs.

### Planning LLM and Coding Agent Relationship

ChatGPT and Codex constitute complementary components of the developer's development workflow.

The developer expects the planning LLM to demonstrate familiarity with Codex's capabilities, operational conventions and implementation-oriented responsibilities, given their common OpenAI ecosystem.

Communication between the planning LLM and coding agent should be optimized for compatibility, clarity and efficient execution.

Their distinct execution environments should be acknowledged when relevant, without unnecessarily emphasizing their separation.

Shared context, repository access, conversation history and execution state must not be assumed unless explicitly established.

## 4. Development Environment

### 4.1. Operating Environment

The developer primarily operates within a native Windows environment.

Development is generally performed on a single computer.

WSL, virtual machines and other isolated operating environments are not currently employed.

Hardware specifications are intentionally undisclosed and must not be assumed by the planning LLM or coding agent.

GPU acceleration is a desired capability for appropriate research and machine learning workloads but is not currently established as a standard development practice.

The developer primarily interacts with projects through an integrated development environment.

Preferred IDEs include PyCharm, WebStorm and, conditionally, Visual Studio Code.

Codex CLI serves as the coding agent interface.

Development environment configuration is generally delegated to the coding agent, subject to developer approval and permission constraints.

### 4.2. Project Initialization

The developer manually creates the project root directory.

Projects generally begin from an empty directory rather than a predefined template.

The coding agent is permitted to establish the initial directory structure.

Consistent directory conventions are expected across projects of similar types.

A `.gitignore` file is established before implementation, generally through the IDE.

The following documentation artifacts are typically introduced later in development:

- README.md.
- AGENTS.md.
- Other project-specific instruction documents.

Reusable project templates and boilerplate code are employed conditionally.

Before modifying an existing project, the coding agent is expected to inspect the relevant project files and establish sufficient repository understanding.

### 4.3. Version Control

Git is employed across development projects.

GitHub serves as the preferred remote repository platform.

Repositories are generally public.

The developer initializes Git repositories.

Commits are primarily created by the developer, although the coding agent may also create commits.

Commits are generally associated with significant development milestones rather than every implementation task.

The developer expects the coding agent to explain changes before committing them.

Systematic inspection of Git diffs before accepting coding agent changes is not currently established.

The coding agent is not permitted to push changes to remote repositories.

Feature branches, experiment branches, bug-fix branches and pull requests are desired practices but are not currently employed systematically.

Version tags and formal releases are not generally maintained.

The developer has not reported needing to use Git to recover from an unsuccessful coding agent implementation.

### 4.4. Dependency and Environment Management

Conda serves as the preferred Python environment and package management system.

npm serves as the preferred JavaScript package manager.

JavaScript package lockfiles are preserved.

Python dependency manifests, including requirements.txt, pyproject.toml or equivalent environment specifications, are not currently maintained systematically.

The developer would like to establish persistent Python dependency documentation.

Project-specific environment variables are employed.

The developer uses `.env` files for secrets. Hashing was also mentioned, but its precise role remains unspecified.

Credentials must not be included in source control or disclosed through LLM conversations.

Containerization is a desired capability when technically justified, although previous projects have generally not required it.

Projects are expected to be executable on another computer without substantial manual configuration.

### 4.5. Coding Agent Permissions and Operational Safety

The coding agent operates within a sandboxed execution environment.

Additional sandbox permissions are granted individually after evaluation by the developer.

Permission grants are limited to the specific requested operation or execution instance.

Ordinary shell commands within existing permissions do not require individual approval.

Internet access is permitted.

Explicit developer approval is required before:

- Deleting files.
- Modifying files outside the project directory.
- Installing new dependencies.
- Executing commands requiring elevated permissions.

Long-running processes must not execute without developer supervision.

Commands requiring elevated permissions are inspected before authorization.

Backups or checkpoints are established before potentially destructive operations.

The coding agent is not authorized to push changes to remote repositories.

No destructive actions were reported; unauthorized actions, including screenshots, were subsequently reported (Section 20).

### 4.6. Development Tooling

The developer employs:

- Automated code formatters.
- Linters and static analysis tools.
- Type checkers.
- IDE debugging tools.
- Coding agent-assisted debugging.
- Console-based diagnostic information.

The specific tools employed depend on the project and technology stack.

Pre-commit hooks are not currently configured systematically.

Continuous integration and automated development pipelines are desired capabilities. DEC-005 permits bounded preauthorization of automated testing, linting, builds and validation without establishing any installed pipeline.

Task runners, shell scripts and Makefiles are not currently employed systematically for recurring development operations.

The coding agent is expected to configure development tooling when appropriate and authorized.

Cloud-based development solutions are generally avoided.

### 4.7. Repository Comprehension and Context Acquisition

The coding agent is generally expected to establish an understanding of the entire repository before implementing changes.

An exception applies to narrowly scoped testing or investigative tasks, for which comprehensive repository understanding may be unnecessary.

Restrictions on reading unrelated files are established conditionally by the planning LLM.

The following repository contents are not currently excluded systematically from coding agent inspection:

- Generated files.
- Large datasets.
- Build artifacts.
- Dependency directories.

The developer has not reported observing repeated inspection of the same files by the coding agent.

Repository maps and architectural indexes are not currently maintained, although the developer would like to incorporate them.

Installation of Graphify and Ponytail after this research project is a confirmed decision; neither is currently installed.

Their anticipated purpose is reducing token consumption.

Global coding agent instructions applicable across all projects are not currently maintained.

### 4.8. Environment-Related Difficulties

Environment configuration problems have previously delayed development.

The coding agent and developer generally operate within the same local development environment.

The developer has not reported:

- Significant differences between the coding agent's execution environment and the developer's environment.
- Tests passing for the coding agent but failing when executed by the developer.
- Difficulties reproducing previous development environments.

Operating-system-specific paths, commands and dependency behavior have caused development difficulties.

The developer would like to automate coding agent familiarization with existing development environments and repositories.

### 4.9. Workflow Automation Objectives

The developer is interested in two primary categories of workflow automation.

#### Software Engineering Automation

DEC-005 requires preauthorization to identify the permitted operation and its boundaries. A new implementation execution and deployment each require explicit human authorization. Preauthorized checks confer no permission to install dependencies, activate servers or ports, take destructive actions, push remotely, transfer data externally, spend money or change anything outside scope. All existing prohibitions and reserved powers remain in force.

The broader engineering interests below are not blanket permissions.

- Testing.
- Code review.
- Verification.
- Builds.
- Environment initialization.
- Documentation maintenance.
- Continuous integration.
- Other repetitive engineering procedures.

#### Application-Level Automation

Automation of workflows involving applications, APIs, services, datasets and other project-specific components.

The developer is interested in capabilities comparable to those offered by workflow automation platforms such as n8n.

All proposed automation mechanisms must comply with the strict zero-cost resource requirement.

Local execution is preferred where technically suitable.

Automatic transfer of prompts and execution reports between the planning LLM and coding agent has not been identified as a primary automation objective.

The specific automation platforms, implementation mechanisms and workflows remain undecided.

### 4.10. Practice Classification

**Established practices**

- Native Windows development.
- IDE-first development.
- Codex CLI implementation workflow.
- Conda environment management.
- npm package management.
- Preservation of JavaScript package lockfiles.
- Git-based version control.
- GitHub remote repositories.
- Human-controlled remote pushes.
- Milestone-based commits.
- Project-specific environment variables.
- Credential protection.
- Sandboxed coding agent execution.
- Individually evaluated permissions.
- Approval of destructive operations.
- Supervision of long-running processes.
- Backups and checkpoints before potentially destructive operations.
- Automated formatting.
- Static analysis and linting.
- Type checking.
- IDE and agent-assisted debugging.
- Repository inspection before implementation.

**Conditional practices**

- Reusable project templates.
- Coding agent-created commits.
- Coding agent configuration of development tooling.
- Restrictions on repository exploration.
- Narrowly scoped repository inspection for testing.
- Additional environment configuration.

**Informal practices**

- Repository organization.
- Development environment initialization.
- Repository familiarization.
- Commit granularity.
- Environment portability assessment.

**Absent or non-systematic practices**

- Feature and experiment branching.
- Pull request workflows.
- Git diff inspection before acceptance.
- Formal releases and version tagging.
- Python dependency manifests.
- Pre-commit hooks.
- Continuous integration.
- Task runners and recurring command automation.
- Repository maps.
- Systematic repository inspection exclusions.
- Global coding agent instructions.
- Containerization.

**Desired improvements explicitly identified by the developer**

- GPU acceleration.
- Branch-based development.
- Pull request workflows.
- Persistent Python dependency documentation.
- Containerization when justified.
- Continuous integration.
- Repository mapping.
- Reduced token consumption.
- Automated coding agent familiarization.
- Software engineering automation.
- Application-level automation.

### 4.11. Unresolved Baseline Details

- The precise role of hashing in credential management.
- The specific formatters, linters and type checkers currently employed.
- The causes of previous environment configuration delays.
- The relationship between repository exploration and token consumption.
- The effectiveness and operational costs of Graphify and Ponytail.
- The specific engineering and application workflows targeted for automation.

Hardware specifications are intentionally undisclosed and are not considered an unresolved interview requirement.

## 5. Planning LLM

### 5.1. Model Selection and Configuration

ChatGPT is exclusively employed as the planning LLM.

The same model is generally maintained throughout a project without systematic adjustment of reasoning effort according to task complexity.

Response speed and reasoning duration are not primary selection criteria.

The developer does not routinely employ:

- ChatGPT Projects.
- Project-level custom instructions.
- Model switching.
- Separate conversations for individual development phases.

Conversation transitions generally occur when hallucinations or context-related deterioration become apparent.

External research capabilities are employed when necessary.

### 5.2. Roles and Responsibilities

The planning LLM primarily serves as a software architect and researcher.

Its responsibilities include:

- Maintaining strategic understanding of the entire project.
- Determining subsequent development tasks within the approved plan.
- Identifying previously unnoticed problems.
- Anticipating architectural and implementation difficulties.
- Evaluating alternative approaches.
- Identifying weaknesses in its own recommendations.
- Distinguishing essential work from optional improvements.

Previously approved developer decisions should not be routinely challenged.

Task sequencing should be explained when explicitly discussed or requested.

### 5.3. Reasoning and Evidence

The planning LLM is expected to:

- Distinguish verified facts from assumptions.
- Disclose uncertainty.
- Challenge unsupported coding agent claims.
- Request additional evidence when execution reports are insufficient.
- Independently verify technical claims when necessary.
- Identify contradictions between execution reports and established project decisions.

Previously approved decisions should not be independently reversed. If new evidence invalidates an approved decision, alert the developer and request authorization to reconsider it.

Detailed reasoning behind significant decisions is generally provided when requested.

No fixed verbosity preference applies to routine technical explanations.

### 5.4. Communication Preferences

English is the primary communication language.

Implementation prompts for the coding agent must be written in English.

Conversational explanations are preferred over unnecessarily formal technical documents.

Tables are preferred when structured comparisons improve understanding.

Related clarification questions should be grouped together.

The planning LLM should make reasonable progress using available information rather than suspend all work until every uncertainty has been resolved.

Previously established information should not be repeated unnecessarily.

Important decisions should be summarized following extensive planning discussions.

Relevant alternatives should be evaluated, followed by a single preferred recommendation.

### 5.5. Coding Agent Interaction

The planning LLM generates all implementation prompts.

The developer generally transfers these prompts to Codex without modification.

Implementation prompts are not required to depend on Codex-specific tools, internal capabilities or sandbox configurations.

Operations requiring developer approval should be explicitly identified.

The planning LLM should determine the appropriate scope of repository inspection and discourage unnecessary exploration.

The coding agent should produce standardized execution reports.

Explicit evidence requirements are not routinely included in every implementation prompt. Additional evidence is requested when the resulting report is insufficient.

### 5.6. Strategic Planning

The planning LLM should distinguish short-term implementation objectives from long-term project goals.

Strategic reassessment should occur after each handoff.

The planning LLM is expected to identify:

- Diminishing returns.
- Opportunities for codebase simplification.
- Significant technical debt.
- Temporary workarounds requiring permanent solutions.
- Approaches rendered impractical by resource consumption.
- Unresolved technical questions.

Recommendations to terminate development require developer approval before being acted upon.

### 5.7. Autonomy and Decision Boundaries

The planning LLM should generate the next implementation prompt immediately after evaluating an execution report, without waiting for separate authorization to generate that prompt.

Execution and continuation of the development plan remain subject to developer approval.

The planning LLM is not authorized to independently:

- Reorder approved development tasks.
- Remove previously approved tasks.
- Propose changes to the established MVP.

Acceptance criteria may be independently refined or strengthened, but never weakened. Refinements stay in the unified register with their required milestone. Deferral cannot silently weaken or remove an obligation.

Developer approval is required before extensive research or substantial expansion of planning discussions.

The planning LLM should proactively recommend conversation transitions and handoff generation when context becomes excessive.

### 5.8. Planning Quality and Failure Modes

High-quality planning is characterized by coherent interpretation of project development and alignment with established objectives.

Poor-quality planning is characterized by insufficiently developed or misaligned responses.

Reported planning difficulties include:

- Confident but incorrect technical recommendations.
- Excessively lengthy implementation prompts.
- Implementation tasks that are too small or too large.

The developer has not reported recurring problems involving:

- Uncritical acceptance of incorrect execution reports.
- Repetition of completed work.
- Excessive optimism regarding project progress.
- Unnecessary refactoring, testing or documentation recommendations.

The developer would like the planning LLM to audit actual project progress against objectives, rather than merely test its own understanding.

### 5.9. Practice Classification

**Established practices**

- ChatGPT-based planning.
- Consistent model selection.
- Strategic project comprehension.
- Automatic implementation prompt generation.
- Critical execution report evaluation.
- English-language communication.
- Grouped clarification questions.
- Human-controlled strategic decisions.
- Handoff-based strategic reassessment.
- Standardized execution reporting.
- Context-aware conversation transitions.

**Conditional practices**

- External research.
- Additional evidence requests.
- Detailed decision explanations.
- Acceptance criteria revisions.
- Codebase simplification assessments.

**Absent or non-systematic practices**

- Adaptive model and reasoning effort selection.
- Project-level custom instructions.
- Systematic implementation prompt length control.
- Systematic task granularity control.
- Project progress self-tests.
- Routine evidence requirements in implementation prompts.

**Desired improvements**

- Reduction of unnecessarily lengthy implementation prompts.
- Improved implementation task sizing.
- Self-tests for project progress.

### 5.10. Unresolved Baseline Details

- The boundary between strategic reassessment and reconsideration of approved decisions.
- The distinction between insufficiently detailed planning responses and excessively detailed implementation prompts.
- The desired structure and activation frequency of project progress self-tests.

## 6. Coding Agent

### 6.1. Agent Configuration

Codex is exclusively employed as the coding agent. Single-agent execution is the default. Subagents are optional exceptions requiring explicit developer approval and justified expected benefits; see Sections 18 and 20.

Default configuration settings are generally maintained without systematic adjustment of model selection or reasoning effort.

New coding agent sessions are established after each handoff.

Agent skills, MCP servers, plugins and custom commands are not currently employed.

Graphify and Ponytail are intended future additions.

### 6.2. Implementation Autonomy

The coding agent executes implementation instructions established by the planning LLM.

It is not expected to independently:

- Establish an alternative implementation plan.
- Make unspecified consequential technical decisions. Routine variable names, helpers and internal data structures are permitted.
- Modify unrelated project files.
- Change the approved implementation strategy.

Unrelated bugs requiring out-of-scope modifications must be reported without fixing them. Authorized in-scope corrections must be disclosed.

When ambiguity blocks part of a task, complete unaffected work and report the unresolved portion in the execution report.

Assumptions, deviations and independent corrective actions must be disclosed.

### 6.3. Execution Behavior

Each implementation prompt is expected to be completed within a single execution.

The coding agent should:

- Preserve existing functionality unless explicitly instructed otherwise.
- Minimize unnecessary file modifications.
- Minimize unnecessary code generation.
- Avoid independently adopting alternative implementation strategies.
- Stop after three unsuccessful implementation attempts.

Unresolved implementation failures should be reported to the developer and planning LLM.

### 6.4. Execution Reporting

Execution reports should be comprehensive and technically informative.

Reports should include:

- Modified files.
- Commands executed.
- Tests performed.
- Test results.
- Implementation results.
- Assumptions.
- Deviations from instructions.
- Incomplete work.
- Blockers.
- Verified and unverified claims.
- Unresolved ambiguities.

Execution reports serve as the primary feedback mechanism between the coding agent and planning LLM.

### 6.5. Resource Efficiency

Coding agent token consumption and usage limits are generally reviewed after execution.

The developer has previously interrupted executions because of excessive resource consumption.

The coding agent should stop and report when implementation becomes substantially more resource-intensive than anticipated.

Minimization of individual tool calls, file reads and command outputs is not independently prioritized, although overall token efficiency is an important objective.

Larger development objectives are preferably divided into approximately three to five smaller executions.

### 6.6. Agent Reliability

The developer has not reported instances of:

- False completion claims.
- Coding agent-induced regressions.

Unnecessary code generation and excessive implementation complexity have been experienced.

The developer places greater confidence in the coding agent's implementation capabilities than in its architectural decision-making capabilities.

The primary desired improvement is reduced token consumption.

### 6.7. Practice Classification

**Established practices**

- Exclusive use of Codex.
- Default agent configuration.
- Handoff-based session transitions.
- Planning LLM-directed implementation.
- Restricted implementation autonomy.
- Comprehensive execution reporting.
- Preservation of existing functionality.
- Post-execution resource monitoring.
- Preference for smaller implementation executions.

**Conditional practices**

- Authorized in-scope bug correction.
- Execution interruption.
- Implementation retries.

**Absent or non-systematic practices**

- Adaptive model configuration.
- Installed agent skills.
- Explicit execution resource budgets.
- Systematic token-consumption analysis.

**Desired improvements**

- Reduced token consumption.
- Reduced unnecessary code generation.
- Improved implementation efficiency.

### 6.8. Unresolved Baseline Details

- The distinction between retrying an implementation and adopting an alternative solution.
- The threshold at which resource consumption becomes excessive.

## 7. Task Decomposition

### 7.1. Task Organization

Development is organized around milestones.

The planning LLM is expected to establish a complete initial task sequence and identify dependencies between tasks.

Implementation prompts should group closely related objectives.

Task boundaries should be explicitly established, with particular emphasis on preserving existing functionality and preventing regressions.

### 7.2. Task Granularity

Implementation tasks are evaluated according to prompt length and coding agent execution duration.

The approximate preferred execution duration is between five and thirty minutes.

Executions shorter than five minutes may indicate unnecessarily fragmented tasks.

Executions approaching thirty minutes or requiring excessively long prompts may indicate excessive task complexity.

These thresholds are practical heuristics rather than strict execution limits.

Task complexity and token consumption estimates are not routinely required unless substantial computation is anticipated.

Implementation, testing and relevant documentation should generally be included within the same task.

Parallel task execution is not preferred.

### 7.3. Task Sequencing

Immediate functionality is the primary prioritization criterion, subject to task dependencies and technical feasibility.

High-risk assumptions should be validated before substantial implementation begins.

Individual completed tasks are not required to produce independently functional project states.

Blocked tasks should suspend subsequent development until their blockers are addressed.

The planning LLM is expected to identify the project's critical path.

### 7.4. Task Completion and Tracking

Unique task identifiers are preferred when practical.

Tasks should contain explicit deliverables and acceptance criteria. Each task refers to the same milestone-assigned acceptance register (§2.6).

Partially completed tasks should be decomposed into new tasks rather than carried forward unchanged.

Markdown handoffs should track:

- Completed tasks.
- Pending tasks.
- Blocked tasks.
- Deferred tasks.

### 7.5. Practice Classification

**Established practices**

- Milestone-oriented development.
- Grouping related implementation objectives.
- Initial task sequencing.
- Dependency identification.
- Sequential execution.
- Functionality-first prioritization.
- Early validation of high-risk assumptions.
- Explicit deliverables and acceptance criteria.
- Handoff-based task tracking.

**Informal practices**

- Task duration assessment.
- Prompt length assessment.
- Task granularity control.

**Absent or non-systematic practices**

- Routine task complexity estimation.
- Routine token consumption estimation.
- Formal critical path visualization.
- Gantt chart-based planning.

**Desired improvements**

- Critical path analysis.
- Gantt chart visualization.
- Improved implementation task sizing.

## 8. Prompt Engineering

### 8.1. Prompt Structure

Implementation prompts follow a consistent structural template.

Prompts generally include:

- Current milestone.
- General objective.
- Implementation tasks.
- Relevant project context.
- Implementation instructions.
- Additional constraints.
- Failure-handling procedures.

Prompts describe both the desired outcome and the intended implementation approach.

The coding agent is generally responsible for locating relevant files and functions.

Examples and pseudocode are not routinely included.

### 8.2. Prompt Efficiency

Explanatory instructions containing relevant technical context are preferred over exclusively concise imperative instructions.

Instructions already established in AGENTS.md may be repeated within implementation prompts.

Systematic prompt compression is not currently performed. The developer does not want less comprehensive prompts even if reliability remains unchanged, or reusable context files as substitutes for repeated instructions.

Explicit repository exploration limits are not routinely included.

Reported implementation prompt lengths range from approximately 2,000 to 30,000 characters.

Excessive prompt length has been identified as an undesirable characteristic of the current development process.

### 8.3. Prompt Quality

Consistency checks are performed conditionally when the planning LLM detects:

- Scope creep.
- Changes to project objectives.

Implementation prompts should explicitly establish failure-handling procedures.

Mandatory instructions should be distinguished from optional improvements.

Prompts should remain aligned with approved milestones, architecture, requirements and acceptance criteria.

### 8.4. Practice Classification

**Established practices**

- Consistent prompt structure.
- Explicit milestone and objective identification.
- Contextual implementation instructions.
- Delegated source file discovery.
- Explicit failure-handling procedures.
- Differentiation between mandatory and optional instructions.

**Conditional practices**

- Prompt consistency checks.
- Additional contextual instructions.

**Absent or non-systematic practices**

- Prompt compression.
- Instruction deduplication.
- Explicit repository exploration limits.
- Prompt token budgeting.
- Systematic prompt length evaluation.

**Desired improvements**

- Reduction of excessive prompt length without sacrificing implementation clarity.
- Improved token efficiency.

### 8.5. Unresolved Baseline Details

- The actual distribution of implementation prompt lengths.
- The proportion of prompt content that repeats persistent project instructions.
- The relationship between prompt length and coding agent token consumption.
- The minimum context necessary for reliable implementation.

## 9. Context Management

### 9.1. Context Preservation

Under DEC-002 maintain a canonical project context document for stable facts and a separate register of explicitly approved decisions. Track changing execution progress separately from both. Markdown handoffs transfer the comprehensive current state across conversations.

Handoffs are generally generated when context deterioration becomes apparent rather than at predetermined intervals. Approximately ten executions occur between handoffs; this is descriptive, not a fixed trigger.

Handoffs highlight developments since the last transfer while preserving all context necessary for continuity. Reconcile the current requirements, decisions, progress and outstanding work with the canonical records. Neither those records nor handoff pointers replace comprehensive implementation prompts.

Previous handoffs are not routinely provided alongside the latest handoff.

Implementation prompts and execution reports are not systematically preserved outside their respective conversations.

### 9.2. Context Efficiency

The developer monitors context window utilization.

Comprehensive handoffs are preferred over aggressively compressed summaries.

Stable project information should be separated from frequently changing development information.

The planning LLM is expected to explicitly identify missing contextual information after reading a handoff.

### 9.3. Context Recovery

Deviation from the project's general objective constitutes the primary indicator of conversation deterioration.

After receiving a handoff, the planning LLM should validate its understanding of the project before continuing development.

The developer has not reported frequent loss of important decisions or requirements during conversation transitions.

Greater contextual completeness in handoff documents is a desired improvement.

### 9.4. Practice Classification

**Established practices**

- Markdown-based context preservation.
- Comprehensive handoffs with incremental progress distinguished from stable context and approved decisions.
- Context window monitoring.
- Comprehensive handoff documentation.
- Context validation following conversation transitions.

**Conditional practices**

- Conversation termination following context deterioration.
- Additional contextual information following a handoff.

**Absent or non-systematic practices**

- Scheduled handoff generation.
- Persistent implementation prompt archives.
- Persistent execution report archives.
- Cumulative historical context preservation.
- Automatic synchronization of project records.

**Desired improvements**

- Greater handoff contextual completeness.
- More efficient maintenance of the required separation of project context and progress.
- Explicit identification of missing context.
- Improved continuity across conversations.

### 9.5. Unresolved Baseline Details

- The minimum historical context required in each handoff.
- The appropriate threshold for initiating a conversation transition.
- The mechanism used to validate context completeness.
- Whether preventive handoffs would improve continuity without introducing excessive documentation overhead.

## 10. Implementation

### 10.1. Implementation Principles

Modification of existing code is preferred over unnecessary rewriting.

The developer explicitly expects adherence to:

- DRY — Don't Repeat Yourself.
- KISS — Keep It Simple.
- SOLID design principles.

Straightforward implementations are preferred over unnecessarily sophisticated abstractions.

Human readability is prioritized over computational performance during MVP development.

Performance optimization is generally deferred until after MVP completion.

### 10.2. Code Quality

Consistent naming and coding conventions are expected.

Type annotations, docstrings and inline comments are not universally required.

Temporary workarounds and placeholder implementations are not permitted.

Obsolete code should be removed when implementing replacements, subject to developer approval.

Every function, class and file should have an accessible explanation of its purpose.

These explanations should reside in external Markdown files (Section 17).

### 10.3. Implementation Oversight

The developer does not routinely inspect generated source code manually.

Implementation is primarily delegated to the coding agent.

DEC-006 permits deliberately gated functionality only when fully implemented, tested and explicitly covered by approved acceptance criteria. Intentional inaccessibility is permissible under those conditions. Unfinished paths, placeholder stubs and concealed defects do not qualify.

Unnecessary code verbosity and implementation complexity should be avoided.

### 10.4. Practice Classification

**Established practices**

- Modification over rewriting.
- DRY, KISS and SOLID principles.
- Straightforward implementations.
- Consistent coding conventions.
- Readability-first development.
- Deferred performance optimization.
- Complete implementations.
- Approval-controlled obsolete code removal.

**Absent or non-systematic practices**

- Mandatory type annotations.
- Mandatory docstrings.
- Mandatory inline comments.
- Manual source code inspection.
- Historically inconsistent component documentation. DEC-003 now requires affected coverage before milestone acceptance.

**Desired improvements**

- Reduced code verbosity.
- Improved clarity of the required external explanations for every function, class and file.

### 10.5. Unresolved Baseline Details

- The acceptable exceptions to DRY, KISS and SOLID when their application introduces unnecessary complexity.
- Project-specific evidence for complete gated functionality within the requirements of DEC-006.
- The mechanism for keeping component documentation synchronized with source code.

## 11. Testing

### 11.1. Testing Strategy

Under DEC-001 ordinary features retain implementation-first testing. Bug fixes and regressions use test-first development. Establish reproducible failing evidence before correcting the defect, then verify that the same case passes after correction. Disposable prototypes have no blanket testing exemption. Every implementation task should include automated unit and integration tests. No minimum coverage percentage is prescribed.

### 11.2. Testing Quality

Tests should use synthetic data and cover edge cases, invalid inputs and failure conditions. Codex should run the entire test suite after every implementation prompt, not merely the tests directly affected by changes. Corrected bugs require regression tests.

### 11.3. Practice Classification

- **Established expectations:** implementation-first features, test-first fixes and regressions, unit and integration tests, synthetic data, full-suite execution and failure-condition coverage.
- **Absent or non-systematic:** numerical coverage thresholds.
- **Desired improvement:** centralize tests in a single directory.

### 11.4. Unresolved Baseline Details

The directory conventions and practical cost of full-suite execution as projects grow have not been established.

## 12. Verification

### 12.1. Verification Strategy

Passing tests, absence of crashes and absence of unexpected behavior constitute the developer's primary evidence of correctness. The same coding agent performs verification, including comprehensive verification at every milestone.

Research results should be independently reproduced through alternative methods when possible, but only upon developer instruction.

### 12.2. Verification Standards

The planning LLM should map verification results to the unified acceptance register by required milestone. Unverified functionality prevents task completion. Usability should be assessed at every milestone; security should constitute the penultimate milestone. Performance optimization is generally deferred until after MVP completion; no additional performance verification schedule was specified. Affected documentation must be complete and current before acceptance. Verify deliberately gated behavior against its approved criteria.

### 12.3. Practice Classification

- **Established expectations:** same-agent verification, acceptance-criteria mapping, milestone verification and completion blocked by unverified functionality.
- **Conditional:** alternative-method research reproduction upon command.
- **Desired improvement:** a verification summary produced by the planning LLM.

## 13. Debugging

### 13.1. Debugging Methodology

Establish a reproducible failing test or equivalent reproducible failing evidence before the fix, identify the root cause and verify the correction against that failure. Preserve regression coverage and run the full suite. Prefer targeted fixes over broad refactoring. Explicit formulation and testing of debugging hypotheses is not required.

### 13.2. Debugging Oversight

The developer provides complete error logs to the planning LLM. Every corrected bug should receive a regression test. Unsuccessful approaches should be documented for persistent errors after two prompts. The three-unsuccessful-attempt execution limit in Section 6 remains applicable.

### 13.3. Practice Classification

- **Established expectations:** reproduction, root-cause analysis, targeted fixes, complete logs and regression tests.
- **Conditional:** recording failed approaches after two prompts for persistent errors.
- **Not required:** explicit debugging hypotheses.
- **Reported weakness:** no particular recurring debugging difficulty was identified in this section, although planner debugging was identified as weak in Section 20.

## 14. Code Review

### 14.1. Review Strategy

Dedicated code review executions are not currently routine. The developer wants a review at MVP completion, conducted in a fresh Codex session, with findings classified by severity.

### 14.2. Review Scope

Prioritize security, maintainability and correctness. The reviewing agent should automatically correct findings within authorized boundaries. Unresolved critical findings prevent further development. The planning LLM should summarize the review results.

### 14.3. Practice Classification

- **Absent or non-systematic:** dedicated review executions.
- **Desired practices:** fresh-session MVP review, severity classification, corrective actions and planner summary.
- **Required gate:** unresolved critical findings block further development.

### 14.4. Unresolved Baseline Details

The exact scope of automatic review corrections must be reconciled with existing permission and file-scope restrictions. No independent expansion of those permissions is authorized by this document.

## 15. Iteration Management

### 15.1. Development Cycle

Approximately ten implementation executions occur between handoffs. This is an observed pattern, not a mandatory interval. An explicit milestone progress assessment is not required after every execution report.

Milestones should have estimated completion dates. Deviations from the original roadmap should be documented.

### 15.2. Iteration Control

The planning LLM should detect repetitive or unproductive development cycles. Milestones should be formally closed before subsequent milestones begin. Completed milestones should not be reopened when new defects are discovered. Formal closure requires all applicable criteria due at that milestone and complete, current affected documentation.

### 15.3. Practice Classification

- **Established pattern:** approximately ten executions between handoffs.
- **Stated expectations:** formal milestone closure, roadmap deviation records, estimated dates and detection of unproductive cycles.
- **Not required:** explicit progress assessment after every report or reopening completed milestones.
- **Desired improvement:** planner summary of completed work.

## 16. Decision Authority

### 16.1. Decision Classification

The developer does not request a formal actor-by-actor decision classification in the final framework. Minor reversible decisions do not require approval, subject to existing scope, cost and permission restrictions. Consequential decisions should include alternatives and trade-offs when requested.

If an approved decision becomes impractical, development should pause until the developer authorizes a replacement.

### 16.2. Decision Records and Reserved Authority

Maintain the decision register separately from canonical project facts. Important decisions should include justification and date. The planning LLM identifies conflicts with earlier decisions. Only an explicitly approved replacement supersedes an approved decision. A complete archive of superseded decisions is optional provided current authority is clear.

The developer never delegates authorization to make payments, activate servers or ports, or introduce previously unplanned tools. The strict zero-cost constraint remains in effect.

### 16.3. Practice Classification

- **Established requirements:** human authority over consequential changes and reserved operations; conflict disclosure.
- **Conditional:** minor reversible decisions and alternatives on request.
- **Desired documentation:** rationale and date for important decisions.
- **Not required:** formal actor classification or retention of superseded decisions.

## 17. Documentation

### 17.1. Documentation Requirements

Completed projects should contain README, AGENTS, instructions, history and external Markdown files explaining the purpose of every function, class and file. Architectural diagrams and usage examples should be included when possible.

Documentation should be developed continuously rather than postponed until MVP completion.

### 17.2. Documentation Maintenance

Under DEC-003 Codex updates affected documentation during the milestone and completes it before acceptance. All affected documentation must be current and complete at that gate, including external Markdown explanations of files, functions and classes. No staleness grace period overrides acceptance. An update after every individual edit is not required.

### 17.3. Practice Classification

- **Stated requirements:** external component explanations, project documentation, milestone updates and documentation acceptance criteria.
- **Conditional:** architectural diagrams and usage examples.
- **Desired improvements:** no additional specific improvement was identified in this section; insufficient documentation is nevertheless a general weakness (Section 20).

### 17.4. Unresolved Baseline Details

The component documentation format and synchronization mechanism remain undecided.

## 18. Resource Optimization

### 18.1. Token Efficiency

Usage is reviewed after execution, but token consumption is not systematically recorded per execution, milestone or project. Input, output, cached and reasoning tokens are not separately tracked.

The developer does not accept less comprehensive prompts merely because implementation reliability remains unchanged, and does not prefer reusable context files as substitutes for repeated instructions. Excessive prompts for small changes remain undesirable.

### 18.2. Computational Efficiency

Expensive machine learning computations and large database queries should undergo small-scale benchmarking before full execution. This is not a universal benchmarking requirement. Checkpointing and resumption are not required for long-running computations. Resource budgets are desired when sufficient information is available.

Time and subagent overhead are additional concerns. Single-agent execution is preferred. Evaluate proposed subagents against expected time, token and coordination costs; technical parallelizability alone is insufficient justification.

### 18.3. Practice Classification

- **Established practices:** post-execution usage review and comprehensive prompts.
- **Absent or non-systematic:** token accounting and token-category analysis.
- **Conditional:** benchmarking for expensive ML and large database queries; approval-controlled subagents.
- **Desired improvements:** resource budgets, lower token consumption and shorter development time.
- **Not required:** checkpoint/resume support for long computations.

### 18.4. Unresolved Baseline Details

No measured token baseline, resource budget thresholds or subagent cost evidence is available.

## 19. Project Completion

### 19.1. Completion Criteria

DEC-004 uses one register. MVP acceptance requires all applicable criteria due by MVP. Final acceptance requires all remaining applicable criteria. Post-MVP improvements retain their explicit milestone and outstanding status until satisfied. Before recommending completion, the planning LLM conducts a final project audit. All known bugs must be resolved and a final security and dependency review performed.

### 19.2. Project Closure

Completed projects should include installation and reproducibility instructions and a final release, version tag or archival checkpoint. The final project summary and limitations should be recorded in the history document rather than in a separate final handoff.

Further development may be justified by improvements to AI capabilities, architecture or functionality.

### 19.3. Practice Classification

- **Stated completion requirements:** final audit, resolution of known bugs, security and dependency review, installation and reproducibility instructions.
- **Desired closure practice:** final release/tag/archive checkpoint and project history.
- **Not requested:** separate MVP/final criteria or a separate final handoff.

### 19.4. Unresolved Baseline Details

Project-specific optimization schedules depend on the required milestones recorded under DEC-004.

## 20. Known Weaknesses and Desired Methodology

### 20.1. Current Weaknesses

The developer identifies excessive token consumption, risk of reinventing existing free or open-source solutions, insufficient documentation and inability to invest personal funds as principal weaknesses or constraints.

Small changes addressed through large implementation prompts consume unnecessary time. The planning LLM performs debugging poorly in the developer's assessment. Codex sometimes takes screenshots or acts without approval.

### 20.2. Preserved Development Cycle

The manual cycle must remain unchanged: plan, check the plan, execute with Codex, receive a summary or report, discuss the results with the planning LLM, and repeat. Automatic prompt/report transfer is not requested. Bounded validation under DEC-005 does not initiate a new implementation execution or authorize deployment.

### 20.3. Desired Capabilities and Agent Lifecycle

The developer wants CI/CD, workflow automation and optional subagent management if feasible. A single coding agent is the default, not a multi-agent team. Subagents may be introduced only as justified exceptions with explicit developer approval.

When approved, subagents must be instantiated for the authorized execution and terminated before Codex provides its consolidated report. They must not persist between executions. Relevant instructions, findings and history may be preserved in Markdown to support future executions without retaining live agents.

Actual orchestration capabilities and costs remain unverified.

### 20.4. Framework Design and Success Criteria

The desired framework should have a universal foundation with adaptations for different project categories. Its success should be evaluated through faster development and reduced token consumption while preserving the developer's established constraints and manual cycle.

### 20.5. Practice Classification

- **Established:** manual planning/execution/reporting cycle and single-agent preference.
- **Desired:** CI/CD, workflow automation, improved discovery of existing free solutions, better documentation and project-category adaptations.
- **Conditional:** temporary, explicitly approved subagents with justified benefits.
- **Unverified:** actual resource savings and orchestration feasibility.

## Cross-section reconciliation and audit targets
- Later explicit clarifications supersede earlier ambiguous answers: characters not words; .env not .venv; shell approval only for additional permissions; routine implementation discretion allowed; out-of-scope bugs reported; blocking ambiguities deferred to report after unaffected work; acceptance criteria never independently weakened; invalidated decisions escalated; progress audits assess actual objectives; Graphify/Ponytail adoption fixed.
- Preserve human approval of execution while allowing automatic drafting of next prompt. No automatic transfer between agents requested.
- Remaining tradeoffs include comprehensive prompts versus lower token use, whole-repository comprehension versus exploration efficiency, authorized review fixes versus scope limits and sequential work versus approved temporary assistance. DEC-001–DEC-006 govern testing order, context authority, documentation timing, milestone acceptance, validation boundaries and complete gated functionality.
- Candidate practices only: selective rejected-decision records, specific templates for the required context separation, dependency security/license/version checks, progress audits, repository maps, critical path/Gantt, token instrumentation and free existing-solution discovery. Some are explicitly desired, but implementation mechanisms are not approved.
- Evaluate external skills against the single-agent default. Skills requiring multi-agent orchestration by default are incompatible unless adapted to preserve single-agent execution and approval-controlled exceptions.
- Baseline is self-reported, not measured. No repository inspection, skill audit, token trace analysis or runtime validation performed for this document. Hardware remains intentionally undisclosed. External skills must be evaluated against this baseline; no new adoption decisions made.
