---
name: codex-brainstorm
description: Design-first planning for non-trivial coding tasks. Use when the user asks to brainstorm, clarify requirements, compare approaches, design architecture, plan a feature/refactor, create a spec, or think before implementation. Also use before ambiguous or high-risk code changes where coding immediately would require guessing. Do not use for tiny mechanical edits, simple command output, direct factual questions, or reviews/debugging tasks that have a narrower dedicated skill.
---

# Codex Brainstorm

Turn rough coding ideas into an approved design and an execution-ready plan before implementation. This adapts the useful parts of Superpowers brainstorming and writing-plans to Codex: context first, one blocking question at a time, alternatives with trade-offs, explicit design approval, then a concrete plan.

## Operating Rules

- Do not write code, scaffold files, install dependencies, or change behavior while brainstorming.
- Do not produce a full implementation inside the plan. For executor handoffs, do use short code-shaped contracts when they remove ambiguity: model fields, function/controller signatures, route contracts, response shapes, payload shapes, and test assertions.
- For executor handoffs, include skeletons or snippets for risky or ambiguous code paths, but do not paste full files unless the user asks for implementation-ready code.
- Keep the process proportional. A small task may need a short design and a 3-step plan; a risky feature may need a spec.
- Follow the user's instructions and local `AGENTS.md` above this skill.
- Separate facts, assumptions, and open questions.
- Ask one blocking question at a time. If not blocked, state the assumption and continue.
- Prefer exact local context over guesses. Read only the files/docs needed to plan responsibly.
- Verify framework classes, imports, settings, CLI flags, and third-party API fields from local source or official docs when they appear in an executor-grade plan. If verification is not possible, mark the item as unverified instead of presenting it as fact.
- Use subagents only when the user explicitly asks for agents, delegation, or parallel work.
- Do not commit files unless the user explicitly asks.

## Planning Modes

Choose the lightest mode that satisfies the request:

- **Design-only:** clarify requirements, compare approaches, define scope, and stop at design approval. Use when implementation is not imminent or the user is exploring options.
- **Executor handoff:** produce a plan another agent can execute without guessing. Use when the user wants a plan for implementation or the design will be handed off.
- **TDD handoff:** produce an executor handoff with test-first sequencing. Use when the codebase has tests, the change touches user-visible behavior, persistence, money, security, external APIs, or regressions would be costly.

## Workflow

### 0. Task Onboarding

Before planning, align on the task shape and the user's preferred direction.

Extract and state briefly:

- required deliverables: code, tests, docs/report, demo/screencast, deploy/hosting, submission format;
- user-visible success criteria and grading/evaluation criteria;
- stack/tool preferences and prohibited tools;
- constraints: time, compatibility, runtime, external services, budget, deployment, data/privacy, maintainability;
- non-goals and features that should stay out of Phase 1.

If implementation direction materially affects the plan, present 2-3 directions with trade-offs and a recommendation:

- **Fast MVP:** smallest working slice, lighter tests/docs.
- **Testable submission:** clean boundaries, focused tests, practical docs/demo.
- **Production-like delivery:** deploy/runtime hardening, operations notes, broader validation.

Ask one concise blocking question before planning when the user's preference changes the architecture, stack, deliverables, or validation strategy. Prefer a small decision menu. If the answer is not blocking, state pragmatic defaults and continue.

For assignment-like tasks, do not assume the user only wants code. Extract all submission deliverables first, and make sure every required deliverable maps to plan tasks, acceptance criteria, and verification.

### 1. Scope Triage

Classify the request before planning:

- **Tiny mechanical change:** answer or implement normally; this skill can collapse to a short note.
- **Single coherent task:** proceed through the brainstorm.
- **Multiple independent subsystems:** stop and propose decomposition first. Pick the first independently shippable slice with the user.
- **Unclear or high-risk task:** gather more context and require design approval before implementation.

For non-trivial requests, split scope explicitly:

- **Phase 1:** minimum demonstrable core.
- **Phase 2:** optional bonuses or polish.
- **Rejected for now:** features that add risk without serving the immediate goal.

Do not include Phase 2 implementation steps in the main executor plan unless the user asks.

### 2. Context Pass

Gather the minimum real context needed:

- Read obvious project docs: `README.md`, `docs/`, `ARCHITECTURE.md`, `CONTRIBUTING.md`, relevant `AGENTS.md`.
- Inspect likely files, tests, routes, schemas, config, or recent commands relevant to the task.
- Identify existing patterns, test commands, deployment/runtime constraints, and boundaries that must not be crossed.
- If the plan names dependency versions, runtime versions, package APIs, or external service methods, verify them from local lockfiles, installed packages, official docs, or package indexes. If not verified, mark them as unverified.

Output briefly:

- **Facts:** what the codebase/context actually shows.
- **Assumptions:** what is inferred but not proven.
- **Unknowns:** only the unknowns that materially affect the design.

### 3. Clarify

Ask at most one blocking question per message. Prefer multiple-choice when it reduces friction.

Good clarification targets:

- intended user/workflow;
- success criteria;
- compatibility and migration constraints;
- data ownership and persistence;
- non-goals;
- rollout and verification requirements.

If a question is not blocking, do not pause. State the assumption in the design.

### 4. Compare Approaches

Present 2-3 viable approaches when there is a real choice.

For each option include:

- summary;
- trade-offs;
- complexity/risk;
- what files or subsystems it likely touches.

Lead with the recommended option and explain why. Apply YAGNI: reject features, abstractions, and rewrites that are not needed for the stated goal.

When the stack, framework, data store, AI provider, deployment target, or testing tool is not predetermined, include stack/tool alternatives with trade-offs before committing to one. Do not silently pick a stack when the choice materially affects implementation, hosting, tests, or user workflow.

### 5. Present Design For Approval

Present a compact design scaled to the task.

Include the sections that matter:

- goal and non-goals;
- user/API behavior;
- architecture and component boundaries;
- data flow/state changes;
- user-visible behavior for UI changes;
- error handling and edge cases;
- testing/verification;
- rollout/rollback/deployment notes only when relevant to the chosen scope.

For substantial designs, ask for approval before moving to the implementation plan. For simple designs, a single "Looks right?" gate is enough.

### 6. Optional Spec File

Only write a spec file when the user asks, the task is large enough to benefit from durable documentation, or implementation will happen later/in another session.

Default path:

`docs/codex/specs/YYYY-MM-DD-<topic>-design.md`

Spec must include:

- objective;
- context/facts;
- approved design;
- decisions and rejected alternatives;
- acceptance criteria;
- validation plan;
- open questions, if any.

Before handing off, self-review the spec:

- remove `TODO`, `TBD`, placeholders, and vague requirements;
- check for contradictions;
- check that scope is one coherent implementation unit;
- make ambiguous requirements explicit.

Do not commit the spec unless the user explicitly asks.

### 7. Implementation Plan

After design approval, create an execution-ready plan. It may be inline or saved to:

`docs/codex/plans/YYYY-MM-DD-<topic>-plan.md`

Plan structure:

```markdown
# <Feature> Implementation Plan

**Goal:** <one sentence>
**Chosen approach:** <short rationale>
**Primary files:** <exact paths when known>

## File Map
- Create:
- Update:
- Read/verify:

## Deliverables
- Code:
- Tests:
- Docs/report:
- Demo/screencast:
- Deploy/hosting:
- Submission:

## Scope
- Phase 1:
- Phase 2:
- Rejected for now:

## Sequencing
- First: <task ids>
- Parallelizable: <task ids and why>
- Dependencies: <task id -> required task ids>
- Deferred: <task ids or scope items>

## Tasks
- [ ] T1: <working vertical slice named by behavior, not layer>
  - Outcome: <behavior or verified contract that works after this task>
  - Files: `<path>`, `<path>`
  - Depends on: <none or task ids>
  - Implementation notes: <contracts/snippets/commands, or "none needed because ...">
  - Steps: <small ordered actions>
  - Verify: `<exact command or manual check>`
  - Expected signal: <passing output/state>
  - Task-local assertions: setup/action/asserts for this slice
  - Layer-only justification: <only if this task is not a vertical slice>
- [ ] T2: <working vertical slice named by behavior, not layer>
  - Outcome: <behavior or verified contract that works after this task>
  - Files: `<path>`
  - Depends on: <none or task ids>
  - Implementation notes: <contracts/snippets/commands, or "none needed because ...">
  - Steps: <small ordered actions>
  - Verify: `<exact command or manual check>`
  - Expected signal: <passing output/state>
  - Task-local assertions: setup/action/asserts for this slice
  - Layer-only justification: <only if this task is not a vertical slice>

## Acceptance Criteria
- <verifiable result>

## Test Plan
- Test files:
- Cases with setup/action/asserts:
- Mocking/stubbing targets:
- Command:
- Expected signal:

## Contract Snippets
- Data model shape:
- Repository/store signatures:
- Service/use-case signatures:
- Route/controller signatures:
- Other function signatures:
- Response/payload shapes:
- User-visible wireframe:
- External SDK configuration:

## Chunked Execution Prompts
1. <self-contained prompt for the first independently verifiable implementation chunk>
2. <self-contained prompt for the next chunk, including dependencies and verification>

## Risks
- <risk and mitigation>
```

Plan quality rules:

- Use exact paths where they are known from context.
- For executor handoffs, include a file map of files to create, update, and read/verify. Keep it scoped to touched or directly relevant files, not the whole repository.
- For assignment-like tasks, include a deliverables map. Every required non-code deliverable must have tasks, acceptance criteria, and verification.
- Prefer vertical slices over layer-by-layer tasks for executor handoffs. Each task should produce a user-observable/API-observable behavior, an automated test that exercises that behavior through the public boundary, or a verified contract consumed by a later named slice.
- Treat repeated layer-by-layer task sequences such as repository -> service -> routes, provider -> prompts -> endpoint, schema -> API -> UI, or store -> hook -> component as a hard self-review failure. Rewrite them before presenting the plan unless each task has its own runnable behavior and exact verification.
- Build vertical tasks around behavior verbs, not layer nouns: "create task via POST and persist it", "filter task list by due=today", "decompose task into persisted subtasks through mock LLM", "render task list from API". Do not title executor tasks "Repository layer", "Service layer", "Routes", "Prompt engineering", or "Frontend foundation" unless that layer itself is the deliverable.
- If a feature spans schema, backend, and UI, prefer a thin end-to-end slice first, then follow-up vertical slices for additional behavior. Avoid completing all backend layers before any UI or acceptance-facing check when UI behavior is in scope.
- Layer-only tasks are allowed only for scaffolding, migrations, shared schemas/contracts, unavoidable setup, or when the layer itself is the deliverable. Every layer-only task must include: why it cannot be sliced vertically, the named future tasks that consume it, and a concrete verification command/check; otherwise merge it into the nearest vertical slice.
- For plans longer than 4 tasks, include sequencing with stable task IDs: first, parallelizable, explicit dependencies, and deferred work. The dependencies must be a graph/list, not prose only.
- For executor handoffs, include exact data model fields, field types, units, and ownership when data changes are involved.
- When generated or derived entities are planned, make their persistence relationship explicit. For example, if an LLM "decompose" endpoint creates subtasks, the Phase 1 data model must include the parent/child link or the endpoint must return unpersisted suggestions and say so.
- Include exact routes, HTTP methods, function/view/controller names, template names, env vars, and user-visible output when they are part of the change.
- For function/view/controller contracts, include code-shaped signatures plus inputs, return type or response type, response shape, template/context, and important side effects.
- Include code-shaped signatures for the main internal boundaries needed by the plan, not only external providers. For a typical backend feature, cover repository/store methods, service/use-case functions, route/controller handlers, and external provider interfaces when they exist.
- For UI changes, include a short text wireframe of the resulting screen or interaction, not only a prose description. Specify displayed formatting for values such as money, dates, statuses, units, and empty/error states.
- For environment variables, include whether each variable is required, its default if any, where it is used, and the failure mode when it is absent or invalid.
- For external SDKs, specify the configuration strategy: per-client/per-call configuration vs global mutable configuration, and why it is safe for the chosen scope.
- Include test/verification commands with expected signals for every task. Generic verification such as "run tests", "manual smoke", "verify UI", "test repository/API", or "unit/integration tests" is insufficient unless it names the exact command/check and observable pass/fail result.
- Keep steps small enough to execute in sequence.
- Every task must include implementation notes. Include task-local snippets/contracts for ambiguous or risky work; if none are needed, say why.
- Include a concrete test plan for every executor handoff. If automated tests are not appropriate, explicitly justify why and provide manual verification.
- If frontend behavior is in scope, include frontend verification proportional to risk as a task, acceptance criterion, or both: component/unit test, browser smoke, Playwright check, API-from-UI check, responsive/accessibility check, or explicit Phase 2 deferral. Do not mention frontend tests only in the tech stack. Do not write "if time" for in-scope frontend verification; either make it required or move it to Phase 2.
- Write test cases at assertion level: setup, exact mock/stub target when relevant, action, expected calls with key argument paths, expected response/state, and important negative cases.
- For each non-trivial behavior task, include at least one task-local assertion-level check. It may be a full test case, a curl/request expectation, a browser interaction expectation, or a CLI output expectation, but it must specify setup, action, and expected result. "Tests pass" is not an assertion; "POST /tasks returns 201 with generated id and createdAt" is.
- For ML, data pipeline, ranking, scoring, classification, or research tasks, include a calibration/measurement task in Phase 1: gold-sample annotation or fixture set, baseline metric, precision/recall or task-appropriate quality measure, threshold tuning when relevant, and a command/notebook/manual check that reports the metric. Do not ship scoring or classification behavior without a measurement step in the plan.
- For mocks, specify the exact patch/interception target as imported by the system under test, not just the external library name. If the exact import path is unknown, mark it as unverified and state how to verify it.
- Use TDD sequencing when the codebase has tests or the risk justifies it: failing test, implementation, verification.
- Flag interactive, network-dependent, or version-sensitive commands. Provide non-interactive alternatives or mark the command as requiring manual execution. Examples: prefer `npm create vite@latest my-app -- --template react-ts` over an interactive `npm create vite`; avoid `npx prisma migrate dev` in unattended handoffs unless the prompt says it is interactive/manual, and use a non-interactive migration command where the project supports it.
- Final verification must include at least one automated or command-based smoke check when the project type supports it. If final verification is manual-only, justify why and list exact observable pass/fail signals.
- For executor handoffs, include chunked execution prompts when the implementation is long, multi-module, or intended for another Codex run. Each prompt must be self-contained, reference exact tasks/files, preserve scope, include verification, and avoid horizontal layer chunks. A prompt chunk should normally implement one or more complete vertical task IDs.
- Do not include placeholders like `TODO`, `TBD`, "handle edge cases", or "write tests" without specifics.
- Do not add deployment/static/runtime hardening steps unless deploy, Docker, or production operation is in the chosen scope.
- Do not require commits in each task unless the user requested commit-level execution.
- Commit checkpoints, when included, must correspond to working vertical slices.

### Plan Self-Review

Before presenting the plan:

1. Check every design requirement maps to a task or acceptance criterion.
2. Search mentally for placeholders and vague steps; replace them.
3. Check names, paths, types, and commands for internal consistency.
4. Call out remaining risks and blockers explicitly.
5. Check that named framework classes, API fields, imports, and CLI flags were verified or marked as unverified.
6. Check that optional features are separated from the Phase 1 path.
7. Check that user-visible formatting, persistence units, currency/timezone handling, and external API mocking are specified when relevant.
8. Check that the plan avoids global mutable SDK state when per-call configuration is available.
9. Check that environment variables have required/default/failure-mode details when relevant.
10. Check that deployment work appears only when it belongs to the approved scope.
11. Check that executor handoffs contain code-shaped signatures for the main entry points and assert-level tests with exact mock targets when tests use mocks.
12. Check that UI changes include a wireframe or interaction sketch precise enough to prevent formatting and layout ambiguity.
13. Check that every required deliverable from the original request is covered by tasks, acceptance criteria, and verification.
14. Check that dependency/runtime/API versions and package methods are verified or marked unverified.
15. Check that executor tasks are vertical slices named by behavior unless a layer-only task is justified.
16. Check that every task has an outcome, dependencies, verification, expected signal, and task-local setup/action/asserts.
17. Check that interactive, network-dependent, and version-sensitive commands are flagged or replaced with non-interactive alternatives.
18. Check that plans longer than 4 tasks include stable task IDs, sequencing, dependency graph/list, and parallelizable work where it exists.
19. Check that frontend verification appears in tasks or acceptance criteria when frontend behavior is in scope.
20. Check that final verification is not manual-only unless clearly justified with observable pass/fail signals.
21. Check for horizontal task chains such as repository -> service -> routes, provider -> prompts -> endpoint, schema -> API -> UI, or store -> hook -> component; rewrite them into vertical slices unless explicitly justified.
22. Check that every verification step names an exact command/check and observable pass/fail signal.
23. Check that in-scope frontend verification is not phrased as "if time".
24. Check that long executor handoffs include chunked execution prompts.
25. Check that contract snippets cover main internal boundaries, not only external providers.
26. Check that generated/derived entities have a clear persistence relationship or are explicitly returned as unpersisted suggestions.
27. Check that chunked execution prompts map to vertical task IDs and do not recreate horizontal layer chunks.
28. Check that domain-specific verification is present: frontend smoke or component/browser check for UI tasks, integration or contract check for API tasks, and calibration/measurement loop for ML/data/scoring/classification tasks.
29. Check that no task uses "tests pass" or equivalent generic wording as its only assertion.

### Execution Handoff

Offer the next step in Codex terms:

- **Inline execution:** implement in this session with `update_plan` checkpoints.
- **Agent-assisted execution:** only if the user explicitly wants subagents/parallel work; split tasks by disjoint ownership and review outputs.
- **Plan only:** stop after the approved plan.

## Output Shapes

### Task Onboarding Response

```markdown
**Task Onboarding**
- Deliverables I see:
- Constraints:
- Unknowns that affect the plan:

**Direction Options**
1. Recommended: ...
2. Alternative: ...
3. Alternative: ...

**Question**
Which direction should I optimize for before I write the plan?
```

### Brainstorm Response

```markdown
**Context**
- Facts:
- Assumptions:
- Unknowns:

**Options**
1. Recommended: ...
2. Alternative: ...
3. Alternative: ...

**Design**
- Goal:
- Boundaries:
- Flow:
- Testing:

**Approval**
Does this direction look right before I turn it into an implementation plan?
```

### Executor Handoff Response

```markdown
**Scope**
- Phase 1:
- Phase 2:
- Rejected for now:

**Deliverables**
- Code:
- Tests:
- Docs/report:
- Demo/screencast:
- Deploy/hosting:
- Submission:

**Plan**
1. T1 <working vertical slice with exact files and behavior>
   - Outcome:
   - Depends on:
   - Implementation notes:
   - Verify:
   - Expected signal:
   - Task-local assertions:
   - Layer-only justification: <only if needed>
2. T2 <working vertical slice with exact files and behavior>
   - Outcome:
   - Depends on:
   - Implementation notes:
   - Verify:
   - Expected signal:
   - Task-local assertions:
   - Layer-only justification: <only if needed>

**Sequencing**
- First: <task ids>
- Parallelizable: <task ids and why>
- Dependencies: <task id -> required task ids>
- Deferred:

**Contracts**
- Data:
- Repository/store:
- Services/use-cases:
- Routes/controllers:
- Other functions:
- Environment:
- User-visible behavior:
  ```text
  [heading] ...
  [body] ...
  [value] ...
  [action] ...
  ```
- External SDK configuration:

**Test Plan**
- Files:
- Cases with setup/action/asserts:
  ```text
  test_<behavior>:
    mock: <exact patch/interception target, or unverified>
    setup: <records/state/config>
    action: <request/command/event>
    asserts:
      - <expected call and key args>
      - <expected response/state/output>
  ```
- Mocking targets:
- Command:

**Acceptance Criteria**
- <verifiable result>

**Risks**
- <risk and mitigation>

**Chunked Execution Prompts**
1. <prompt with scope, files, task ids, and verification>
2. <prompt with scope, files, task ids, and verification>
```

### Short Plan Response

```markdown
**Plan**
1. Inspect ...
2. Change ...
3. Verify ...

**Risk**
- ...
```

Use the shortest shape that still prevents guessing.
