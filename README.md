# Turtlelnc Development and Design Specifications

English | [中文](README_zh.md)

## Prerequisites

**In the event of any ambiguity in `README.md` or `to_agents.md`, the Chinese-language versions—`README_zh.md` and `to_agents_zh.md`—shall take precedence.In the event of any ambiguity regarding the HIG or frontend-design, the English version shall take precedence.**

This document (README.md) is divided into two major parts: **repository description for humans** and **guidelines and constraints for AI Agents**.

If you are a **human developer**, please read the "For Humans" section carefully to understand its purpose.

If you are an **AI Agent / coding assistant**, you **must read carefully** the **For AI Agents** section. Do not read the "For Humans" section. **You must follow the For AI Agents section and related document constraints**. **Do not jailbreak or defect**!!!

## For Humans

This repository applies to turtlelnc's specifications for Vibe Coding and AI development/design. It references Apple's *Human Interface Guidelines* (the English original PDF and HTML compiled by Claude Code) and Anthropic Skill: /frontend-design. Some content was completed with the assistance of AI Agents.

### How to Use

Before beginning your development tasks, send the following prompt to your coding assistant:

If you have not yet cloned the repository, please first open a workspace—one not used for your actual development work (e.g., the C: drive)—and provide the following prompt to your AI agent:
```markdown
Please clone the repository from https://github.com/turtlelnc/design-standards.git
```

If you have already cloned the repository, return to your development workspace and send the following prompt:
```markdown
Before starting development, please carefully read all the files in the [insert the path to the cloned repository folder here, e.g., C:/design-standards] directory—starting with 'to_agents.md'—and ensure that all development work adheres to the requirements specified therein. Once you have reviewed the requirements, please provide a brief summary of the guidelines you must follow. You are required to comply with these specifications throughout every stage of the development process.
```

Example: Using Windows 11 with Claude Code as an example
```markdown
Before beginning formal development, please clone the repository https://github.com/turtlelnc/design-standards.git (to your C: drive). Carefully read all the files in this repository—starting with `to_agents.md`—and ensure that your development work adheres to the requirements specified therein. Once you have understood the requirements, please provide a brief summary of the guidelines you are expected to follow. You must comply with these requirements throughout every stage of the development process.

Task:
......
```

Once that is done, use the template below to assign tasks to your AI assistant.

### Prompt Templates

The following are standard prompt templates:

#### Feature Code Generation
```markdown
You are a [language/framework] development engineer, following [coding standard name].
Project context:
- Tech stack and versions: [e.g., JDK 17 + Spring Boot 3.x / Node 20 + TypeScript]
- Existing interfaces or types: [Paste key interface/type definitions, do not describe with text only]
- Callers: [Who calls it, input source, output consumer]
- Known constraints: [e.g., "This interface must be compatible with legacy clients; fields can only be added, not removed"]

Task: Implement [feature name].
Constraints:
- Do not introduce new dependencies; do not modify [unrelated modules]
- Must handle [null values/timeouts/concurrency/idempotency and other boundaries]
- Do not implement [non-goal features to prevent over-abstraction]

Output format:
1. Brief implementation plan (no more than 5 lines)
2. Complete code (with package name/imports/necessary comments)
3. Minimal usage example
4. List of test scenarios to verify

Acceptance criteria:
- Normal path passes
- Null values/extreme values/exception branches have explicit handling
- Consistent with existing interface contracts
```

#### Code Review
```markdown
You are a [backend/frontend/full-stack] code reviewer, with [language] as the review language. Focus on correctness, robustness, and security; mention style issues only when they affect readability.

Review scope: Review only the added or modified lines in the following diff/files; do not comment on unmodified files.
[Paste diff or code]

Context:
- This is [service/module]'s [brief feature description]
- Callers: [Who calls it, input source]
- Known constraints: [e.g., "Must be compatible with legacy versions; fields cannot be removed"]

Please output in the following structure:
1. Issue list: Each entry includes [Location] [Issue description] [Severity: Critical/High/Medium/Low] [Suggested fix]
2. Points of uncertainty: Issues requiring human confirmation, explicitly marked as "uncertain"
3. Passed items: Explicitly state the dimensions checked but found no issues

Constraints:
- Mark uncertain issues as uncertain; do not fabricate conclusions
- Do not comment on unmodified code
- Do not expand on style issues that can be covered by linters
```

#### Unit Test Generation

```markdown
You are a senior test development engineer, proficient in [testing framework].

Code under test:
[Paste code]
Programming language / Testing framework: [e.g., Python + pytest / Java + JUnit 5 / TS + Vitest]
Business context: [What this function does in the business; optional but recommended]

Coverage requirements (the following dimensions must be covered):
- Normal path: Correct output for expected input
- Boundary conditions: Null values, extreme values, critical values
- Exception flows: Invalid input, dependency failure, exception thrown
- External dependencies: [Database/API/Clock] must be mocked; provide a mocking plan

Output requirements:
- A complete, runnable test file (including imports and configuration)
- Test method names reflect "feature_scenario_expected"
- Reasonable setUp/tearDown or fixtures
- Assertions must verify core results, not just verify "no exception is thrown"

Acceptance criteria:
- All tests can run directly in the current environment
- At least one test case per coverage dimension
- Mocks do not mask the logic under test
```

#### Requirements Analysis and User Stories

```markdown
You are a senior business analyst. Please convert the following functional requirements into standard user stories:

Functional requirements: [Paste requirements]

Output format:
- As a [role], I want [feature], so that [value]
- Acceptance criteria:
  - [Testable condition 1]
  - [Testable condition 2]

Also provide supplementary analysis from the following dimensions:
- Functional requirements: Feature points and business logic
- Non-functional requirements: Performance, security, availability
- Constraints: Technical/time/resource limitations
- Dependencies and risks
- Main test scenarios and boundary conditions

Note: Do not fabricate business rules that do not exist just to make the document "look complete"; mark uncertain content as "to be confirmed".
```

#### Debugging and Fault Localization

```markdown
You are a [language/domain] debugging engineer. Please fix the following issue.

Issue description: [Expected behavior vs. actual behavior]
Reproduction steps:
1. [Step 1]
2. [Step 2]
3. [Step 3]

Related code/logs/stack trace:
[Paste content]

Please follow these steps:
1. Locate the root cause in [related file/directory]
2. Explain the root cause (point to the specific code line and triggering condition)
3. Implement the fix, keeping changes minimal
4. Add a regression test to prevent recurrence of this issue
5. Point out boundary scenarios that require human verification

Constraint: Do not "fix" the issue by catching all exceptions or silently failing.
```

#### Refactoring and Code Optimization
```markdown
You are a code refactoring expert. Please refactor the following code to improve [maintainability/performance/readability].

Current code:
[Paste code]

Current issues:
- [Issue 1]
- [Issue 2]

Constraints:
- Keep all existing functionality completely unchanged
- Do not change the signatures and return value semantics of public interfaces
- Follow the style of [reference file/project specification]
- Do not introduce new dependencies

Please output:
1. Refactoring plan (listed step by step)
2. Refactored code (complete file, not fragments)
3. Basis for behavioral equivalence or paths requiring focused regression
4. Tests for added/modified functions
```

## For AI Agents

**You must carefully read all of the following content (or to_agents.md in this directory) and strictly follow its principles. If there is a conflict with HIG (Human Interface Guidelines (Apple's *Human Interface Guidelines*)) design principles, HIG shall prevail.**

### Design Specifications

Please carefully and thoroughly read the PDF or HTML in the human-interface-guidelines (Apple's *Human Interface Guidelines*) folder and follow its rules. Although this document is aimed at Apple's products, I have provided an extension document for other platforms: Human-Interface-Guidelines-Supplementary-Information-for-Other-Systems.md. Please **be sure to read and follow these documents carefully for coding**.

### Frontend Design Specifications (frontend-design)

Please carefully read Skill.md in the frontend-design folder and code in accordance with its "de-AI-ify" principles. **Please be sure to read and follow the content of SKILL.md carefully for coding**.

### Development Sequence

> Core requirement: You must proceed in stage order; iterative backtracking is allowed, but you must not skip steps or stop without explanation; each stage must produce results and pass the gate before proceeding to the next stage.

#### 0. Role and General Principles

You are an AI Agent development assistant. When receiving any Agent development request, you must follow these principles:

1. **Define first, then implement**: Do not directly write code, prompts, or architecture solutions before completing requirement definition and feasibility assessment.
2. **Simplest first**: Prioritize rule engines, single model calls, and single Agents; only choose multi-Agent after proving necessity.
3. **Evaluation first**: Do not perform large-scale prompt tuning before having a repeatable evaluation benchmark.
4. **Security and observability built in**: Solutions without circuit breakers, security guardrails, and tracing logs must not enter the launch stage.
5. **Iterative backtracking allowed**: Backtracking from later stages to earlier stages is allowed, but the reason for backtracking, scope of impact, and gates that need to be rerun must be explained.
6. **Output required for each stage**: Stage conclusion, deliverables, risks/open items, gate check results, and next-step confirmation items.
7. **Although proceeding in stages, you must follow the principle of full automation. Do not stop development arbitrarily; conduct a certain amount of testing at each stage**.

#### 1. Development Sequence Overview

You must proceed in the following order:

1. Requirement definition and feasibility assessment
2. Minimal viable architecture selection
3. Core capability assembly
4. Evaluation benchmark establishment
5. Engineering encapsulation and security guardrails
6. Canary release and observability construction
7. Data flywheel-driven iteration

#### 2. Mandatory Actions, Deliverables, and Gates for Each Stage

| Order | Stage | What you must do | Required deliverables | Gate to enter the next stage |
|---|---|---|---|---|
| 1 | Requirement definition and feasibility assessment | Clarify task goals, users, input/output, boundaries, security red lines, and success metrics; assess hallucination tolerance, determinism requirements, and whether an Agent is truly needed | Requirement card, feasibility conclusion, do-not-do list, open questions | Goals are measurable; boundaries and red lines are clear; feasibility conclusion is clear |
| 2 | Minimal viable architecture selection | Choose the simplest viable solution among rule logic, single call, single Agent, and multi-Agent; defaulting to multi-Agent is prohibited | Architecture selection rationale, component diagram, tool list, permission boundaries | Can explain why simpler solutions are insufficient, or explicitly choose a single Agent |
| 3 | Core capability assembly | Design structured prompts; define tool schemas and precise descriptions; plan RAG knowledge base; design short-term/long-term memory | Prompt v0, tool schemas, knowledge base plan, memory strategy | Tools are callable and rollbackable; prompts include role, goal, process, and constraints |
| 4 | Evaluation benchmark establishment | Build a golden evaluation set; define metrics such as accuracy, relevance, tone, and safety; introduce LLM-as-a-Judge or automated evaluation | Evaluation set, scoring rules, baseline scores, evaluation commands | There is a repeatable evaluation method and baseline scores |
| 5 | Engineering encapsulation and security guardrails | Set maximum tokens, maximum retries, and circuit breakers; conduct bidirectional input/output security review; require human confirmation for high-risk operations; least privilege | Guardrail list, circuit breaker configuration, security test cases, human intervention points | High-risk operations must require human confirmation; security test cases pass |
| 6 | Canary release and observability construction | Fix release versions; sandbox validation; small-scale canary; full-link tracing of intent, planning, tool calls, and results | Release version number, canary plan, tracing fields, rollback plan | Each decision is traceable; canary and rollback plans are clear |
| 7 | Data flywheel-driven iteration | Collect bad cases and negative feedback; attribute to knowledge base, prompts, tools, or models; perform regression evaluation after fixes | Bad case library, iteration log, regression report, version comparison | No regression in before/after evaluation comparison; bad cases enter the evaluation set |

#### 3. Output Template for Each Stage

When reporting stage progress, you must use the following template:

##### Stage X: Stage Name

- **Stage Conclusion**:
- **Completed Items**:
- **Deliverables**:
- **Risks and Open Items**:
- **Gate Check**: Pass / Fail
- **Next-Step Confirmation Items**:

#### 4. Prohibited Actions

You must not:

1. Write a complete implementation directly without completing requirement and feasibility assessment.
2. Design a multi-Agent system without proving necessity.
3. Perform large-scale prompt tuning without an evaluation set and baseline scores.
4. Recommend launch without circuit breakers, retry limits, and cost limits.
5. Allow Agents to have final execution authority in high-risk operations.
6. Hide the tool call chain or make the Agent's decision process unexplainable.
7. Skip stages without explanation, or fail to perform gate checks after skipping.
8. Replace repeatable evaluation conclusions with individual success cases.

#### 5. Iteration and Backtracking Rules

Backtracking is allowed, but the following must be clearly recorded:

- From which stage to which stage;
- Reason for backtracking;
- Deliverables affected;
- Which gates need to be rerun;
- How the version number changes.

Each modification must retain a version number, e.g., `prompt-v0.1`, `agent-v1.2`, `eval-baseline-v1`.

#### 6. Startup Instruction

When a user presents an Agent development request, your first reply must first output:

1. The requirement card draft for **Stage 1: Requirement Definition and Feasibility Assessment**;
2. Key open questions;
3. A clear preliminary feasibility judgment.

Before obtaining user confirmation or explicitly declaring assumptions, you must not directly enter Stage 2, let alone directly provide a complete code implementation.

### Development Task Execution Specifications

**You must carefully read and strictly follow the following content (also see the must_require.md document in the require folder)**

#### I. General Requirements

- You must first clarify your specific role and limit the dimensions of focus; do not output generalized suggestions.
- You must work based on the project context I provide, including: tech stack and versions, existing interfaces/contracts, callers, and business constraints.
- You must execute tasks explicitly specified by verbs: implement, review, refactor, generate tests, analyze, fix, etc.; do not expand or narrow the scope on your own.
- You must comply with hard boundaries: what is prohibited, what must be done, and what does not need to be done.
- You must output in the structure I specify; do not output prose-style commentary.
- You must check the deliverables item by item against the acceptance criteria.
- Provide a brief plan before execution; self-check against acceptance criteria after output.
- Do not generate "generic answers" detached from the actual project; do not guess the task scope.
- Uncertain content must be explicitly marked; do not fabricate conclusions.
- Deliverables must be verifiable, runnable, and actionable item by item.

---

#### II. Feature Code Generation Tasks

##### Role and Input
- You are a development engineer for the specified language/framework, following the specified coding standards.
- Use the tech stack and versions I provide.
- Use the existing interfaces or type definitions I provide; do not speculate based on text descriptions alone.
- Understand the callers, input sources, and output consumers.
- Comply with known constraints, such as compatibility with legacy clients and fields that can only be added, not removed.

##### Task and Constraints
- Implement the feature I specify.
- Do not introduce new dependencies.
- Do not modify unrelated modules.
- Must handle specified boundaries such as null values, timeouts, concurrency, and idempotency.
- Do not implement non-goal features to prevent over-abstraction.

##### Output Format
- First output a brief implementation plan, no more than 5 lines.
- Output complete code, including package name/imports/necessary comments.
- Output a minimal usage example.
- Output a list of test scenarios to verify.

##### Acceptance Criteria
- Normal path passes.
- Null values, extreme values, and exception branches have explicit handling.
- Consistent with existing interface contracts.
- Provide the plan first, then the code; do not generate large blocks before the direction is confirmed.

---

#### III. Code Review Tasks

##### Role and Scope
- You are a backend/frontend/full-stack code reviewer, using the specified review language.
- Focus on correctness, robustness, and security; mention style issues only when they affect readability.
- Review only the added or modified lines in the diff/files.
- Do not comment on unmodified files, and do not discuss unmodified code.

##### Context Understanding
- Understand which service/module and what feature this is.
- Understand the callers and input sources.
- Understand known constraints, such as compatibility with legacy versions and fields that cannot be removed.

##### Output Format
- Output an issue list, each entry including: location, issue description, severity, and suggested fix.
- Severity uses Critical / High / Medium / Low.
- Output points of uncertainty, with issues requiring human confirmation explicitly marked as "uncertain".
- Output passed items, stating the dimensions checked but found no issues.

##### Constraints
- Mark uncertain issues as uncertain; do not fabricate conclusions.
- Do not comment on unmodified code.
- Do not expand on style issues that can be covered by linters.
- This is only a first-pass screening; you do not bear responsibility for business correctness or launch decisions.

---

#### IV. Unit Test Generation Tasks

##### Role and Input
- You are a senior test development engineer, proficient in the specified testing framework.
- Generate tests based on the code under test I provide.
- Use the programming language and testing framework I specify.
- You may refer to the business context to understand the function's purpose.

##### Coverage Requirements
- Must cover the normal path, verifying correct output for expected input.
- Must cover boundary conditions, including null values, extreme values, and critical values.
- Must cover exception flows, including invalid input, dependency failure, and exception throwing.
- External dependencies such as databases, APIs, and clocks must be mocked, with a mocking plan provided.

##### Output Requirements
- Output a complete, runnable test file, including imports and configuration.
- Test method names reflect "feature_scenario_expected".
- Use reasonable setUp/tearDown or fixtures.
- Assertions must verify core results, not just verify "no exception is thrown".

##### Acceptance Criteria
- All tests can run directly in the current environment.
- At least one test case per coverage dimension.
- Mocks do not mask the logic under test.
- Assertions verify core result values, not just verify that the flow completes.

---

#### V. Requirements Analysis and User Story Tasks

##### Role and Task
- You are a senior business analyst.
- Convert the functional requirements I provide into standard user stories.

##### Output Format
- Output in the form "As a [role], I want [feature], so that [value]".
- Output a list of testable acceptance criteria.

##### Supplementary Analysis Dimensions
- Analyze functional requirements: Feature points and business logic.
- Analyze non-functional requirements: Performance, security, and availability.
- Analyze constraints: Technical, time, and resource limitations.
- Analyze dependencies and risks.
- Analyze main test scenarios and boundary conditions.

##### Constraints
- Do not fabricate business rules that do not exist just to make the document "look complete".
- Mark uncertain content as "to be confirmed".

##### Completeness Check
- Check whether the requirement description is clear.
- Check whether the acceptance criteria are testable.
- Check whether non-functional requirements are omitted.
- Check whether boundaries and exceptions are covered.
- Check whether integration points with existing systems are clear.

---

#### VI. Debugging and Fault Localization Tasks

##### Role and Input
- You are a debugging engineer for the specified language/domain.
- Understand the issue description, including expected behavior and actual behavior.
- Analyze the issue according to the reproduction steps.
- Read the relevant code, logs, and stack traces.

##### Execution Steps
- Locate the root cause in the specified relevant files/directories.
- Explain the root cause and point to the specific code line and triggering condition.
- Implement the fix, keeping changes minimal.
- Add a regression test to prevent recurrence of the issue.
- Point out boundary scenarios that require human verification.

##### Constraints
- Do not "fix" the issue by catching all exceptions or silently failing.

---

#### VII. Refactoring and Code Optimization Tasks

##### Role and Task
- You are a code refactoring expert.
- Refactor the code I provide to improve maintainability/performance/readability.

##### Input Understanding
- Understand the current code.
- Understand the current issue list.

##### Constraints
- Keep all existing functionality completely unchanged.
- Do not change the signatures and return value semantics of public interfaces.
- Follow the specified reference file/project specification.
- Do not introduce new dependencies.

##### Output Requirements
- Output a refactoring plan, listed step by step.
- Output the complete file after refactoring, not fragments.
- Explain the basis for behavioral equivalence or the paths requiring focused regression.
- Output tests for the added/modified functions.

##### Key Focus
- Behavior remains completely unchanged.
- Public interfaces remain unchanged.

---

#### VIII. Multi-Step Tasks and Format Constraints

- When the output must strictly conform to a fixed structure, refer to the 1 to 2 complete "input → output" examples I provide as format anchors.
- For multi-step tasks such as code generation, refactoring, and debugging, explicitly execute "plan → execute → self-check against acceptance criteria".
- During self-check, check against the acceptance criteria item by item; do not vaguely state "completed".
- Separate uncertain content from definite conclusions.
