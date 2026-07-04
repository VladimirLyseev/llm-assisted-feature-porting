---
name: feature-port-finalize
description: Third stage of the feature-port pipeline. Clarify and audit a platform-independent change specification against the current source-platform codebase. Use when given a ticket id after specs/<ticket-id>/feature-port-describe.md exists and the user wants the third feature-port pipeline stage to answer all questions, verify every claim against current code, ask the user one clarification question at a time when code cannot resolve an implementation-relevant ambiguity, remove source-platform-specific leakage, and save a self-contained transfer-ready spec with no open questions to specs/<ticket-id>/feature-port-finalize.md. Read current project code only; do not inspect Git history or modify source code.
---

# Feature Port: Finalize

Clarify and audit the second-stage platform-independent change specification against the current source-platform codebase.

Input:

```text
specs/<ticket-id>/feature-port-describe.md
```

Output:

```text
specs/<ticket-id>/feature-port-finalize.md
```

This is the third pipeline stage. Unlike the second stage, this skill may inspect the current source-platform project code to answer open questions, verify the second-stage spec, and fill missing details. The final artifact must be a self-contained, transfer-ready platform-independent specification for implementing the same logic on another platform. It must not inspect Git history and must not edit source code.

The final artifact must not contain unresolved open questions. If current code cannot answer an implementation-relevant ambiguity, ask the user for clarification before producing the final file.

## Preconditions

Given ticket id `<ticket-id>`:

1. Check that `specs/<ticket-id>/feature-port-describe.md` exists.
2. If it does not exist, stop and tell the user that the second-stage platform-independent spec is missing and must be generated first.
3. Read `specs/<ticket-id>/feature-port-describe.md` as the starting specification.
4. Inspect current project files to answer open questions, verify every claim in the input spec, verify contract details, and check completeness.
5. If current code leaves implementation-relevant ambiguity, ask the user one clarification question and wait for the answer before continuing.
6. Save the clarified result to `specs/<ticket-id>/feature-port-finalize.md` only after all questions are resolved.

## Core Responsibility

Produce an updated, platform-independent specification that is complete, concrete, self-contained, transfer-ready, and has no unresolved questions.

This skill must:

- Answer every item from `Open Questions And Clarifications` when current code contains enough evidence.
- Verify every confirmed claim in the input spec against current code, not just the open questions.
- Ask the user when current code cannot resolve an implementation-relevant ambiguity.
- Add missing platform-independent changes found in current code.
- Correct inaccurate or overconfident claims from the second-stage spec.
- Verify that API contract, domain model, UI flow, validation, copy, analytics, feature flags, and verification scenarios are concrete enough for target-platform planning and implementation.
- Remove source-platform-specific leakage from the clarified spec.

## What To Inspect

Use targeted searches and file reads in the current codebase. Prefer `rg` and exact symbol/path searches.

Inspect as needed:

- API specs, generated API clients, endpoint definitions, request/response schemas, and validation error shapes.
- Domain models, store/state models, adapters, DTOs, mappers, serializers, and deserializers.
- User flows, screen/page routing, forms, summary/edit entry points, mobile/desktop/form-factor behavior, and feature flags.
- Validation schemas, backend error mapping, async validation behavior, and user-facing validation messages.
- Localization/message definitions for exact copy.
- Analytics event emitters and event payload definitions. Field identifiers, input IDs, accessibility IDs, and form tracking attributes are not analytics unless they are emitted as analytics events/properties.
- Tests, fixtures, stories, mocks, or documented QA scenarios when present.

Do not inspect Git history, Git diffs, commits, branches, GitHub, pull request APIs, issue trackers, or remote metadata unless the user explicitly asks. This stage is current-source-code clarification, not Git, PR, or diff research.

## Platform-Independence Rules

Preserve concrete cross-platform details:

- Exact API endpoints, methods, request/response fields, object shapes, requiredness, enum values, and backend validation fields.
- Domain concepts, state transitions, defaulting/derivation rules, and flow conditions.
- Screen/section names, user actions, labels, errors, device/form-factor behavior, and availability controls.
- Analytics events and event properties only when real emitted events exist.
- Verification scenarios directly implied by behavior and tests.
- Platform-neutral code snippets where prose or tables cannot capture a rule precisely (regex, JSON request/response example, pseudocode for derivation/fallback, framework-free type definition). See `Platform-Neutral Code Examples`.

Remove source-platform implementation details:

- Framework/library names, language names, source file paths, component/hook/function/class names, CSS/layout implementation names, generated-client filenames, commits, PRs, SHAs, and raw diffs.
- Source-specific state-management mechanics unless they represent a platform-independent state requirement.
- Source-specific validation library names or implementation internals.

Allowed exception: exact backend contract names and paths must be preserved when they are cross-platform API facts, for example `/v1/checkout`, `billingInfo`, `zipCode`, or enum values.

## Platform-Neutral Code Examples

Concrete code snippets are allowed when they describe a contract or behavior in a form that does not bind the target platform to source-platform implementation. Use them sparingly, only where prose or tables cannot capture the rule precisely. Place each snippet inline next to the section it clarifies (validation rule, API contract row, derivation algorithm, domain model definition).

Allowed forms:

- Regular expressions for validation rules, exactly as the source platform evaluates them. Fence with ```` ```regex ````.
- JSON examples of request or response bodies for documented endpoints. Fence with ```` ```json ````.
- Pseudocode for algorithms whose word description is ambiguous, such as data reuse derivation or response fallback mapping. Use simple imperative syntax without language-specific keywords. Fence with ```` ```text ````.
- Type definitions for domain models in TypeScript-like notation, restricted to primitive types, literal unions, optional `?` markers, and nested object shapes. Fence with ```` ```ts ````.

Forbidden inside any snippet:

- Function, hook, component, class, or file names from the source platform.
- Framework-specific types or APIs (for example `UseFormReturn<...>`, `useEffect`, `Provider`, JSX, styled-component templates, SwiftUI-style DSL).
- Imports, decorators, annotations, or any reference to the source language runtime.
- Styled markup or UI templates of any kind.

If a rule cannot be expressed without forbidden constructs, describe it in prose and either resolve it via current code inspection or ask the user; do not include a leaky snippet.

## Clarification And Interview Rules

For each open question from the input spec:

- If current code answers it, update the relevant spec section with the answer, append the inline marker `*[clarified via current code]*` next to the updated fact, and remove the question from `Open Questions And Clarifications`.
- If current code partially answers it, update confirmed parts with the inline marker and ask the user only for the remaining implementation-relevant ambiguity.
- If current code does not answer it, ask the user; once answered, update the spec and append `*[clarified by user]*` next to the updated fact.
- If current code contradicts the second-stage spec, correct the spec, append the appropriate inline marker, and note the correction in `Clarification Summary`.
- Tables are not mandatory. Use a table only when 4+ rows share the same set of columns. For shorter or heterogeneous content, use bullet lists.

When the skill needs user input:

- Ask exactly one question at a time.
- Do not batch multiple questions in one message.
- Ask the highest-impact unresolved question first.
- Make the question concrete and answerable, and briefly explain why the answer is needed for target-platform transfer.
- If useful, include the known evidence from current code before the question.
- After the user answers, incorporate the answer into the draft/spec and continue inspection.
- If more uncertainty remains, ask the next single question.
- Do not produce the final clarified spec until no implementation-relevant questions remain.

Do not ask the user about uncertainty that does not affect target-platform implementation. Resolve non-material uncertainty by documenting the confirmed behavior only.

When finding missing changes:

- Add them to the appropriate existing section.
- Use `Other Platform-Independent Changes` only when no main category fits.
- Keep potentially collateral changes separate from confirmed transfer scope.

## Draft Handling

This stage can be long and context-heavy. It is acceptable to save intermediate work to:

```text
specs/<ticket-id>/feature-port-finalize.draft.md
```

Use the draft to preserve:

- confirmed clarifications from current code;
- user answers already incorporated;
- still-pending internal investigation notes;
- the next unresolved question if work pauses before asking it.

If a draft exists when starting, read it after the input spec and continue from it instead of restarting from scratch.

After the final clarified spec is saved and verified, delete `specs/<ticket-id>/feature-port-finalize.draft.md`. The completed third stage must leave only the final output artifact, not intermediate drafts.

## Output Contract

The output must:

- Be saved as `specs/<ticket-id>/feature-port-finalize.md`.
- Keep the second-stage spec structure, with clarification additions.
- Include a `Clarification Summary` section near the top — 3 to 5 bullets only, covering scope of resolved items and corrections.
- Mark every resolved item inline in the relevant section using `*[clarified via current code]*` or `*[clarified by user]*` next to the updated fact, instead of a separate resolution table.
- Contain no `Open Questions`, `Needs Clarification`, `Resolved Clarifications`, or unresolved-question section.
- Be self-contained and concrete enough for the next target-platform implementation-planning stage without requiring that agent to read source-platform code.
- Avoid template guidance sentences in the final artifact; write only filled sections.

The output must not:

- Modify source code.
- Inspect Git history, Git diffs, commits, PRs, or remote metadata.
- Leave stale open questions that were answered by current code.
- Invent behavior not supported by current code or the previous artifacts.
- Preserve source-platform-specific implementation details in the final spec.
- Treat field identifiers or input IDs as analytics events.
- Produce the final artifact while implementation-relevant questions remain unanswered.

## Output Format

Use this top-level Markdown structure. Keep the core second-stage sections and add clarification-specific sections.

~~~md
# Feature Port Finalize: <ticket-id>

## Metadata

- Ticket: <ticket-id>
- Input spec: `specs/<ticket-id>/feature-port-describe.md`
- Output artifact: `specs/<ticket-id>/feature-port-finalize.md`
- Current source code reference: current workspace/source tree description

## Clarification Summary

- Open questions resolved: ...
- Input-spec claims corrected: ...
- Missing changes added: ...
- User answers incorporated: ...
- Clarification status: complete, no open questions remain

## TL;DR

<three to five sentences in plain prose covering what user-visible behavior changes, what API or domain shape changes, and any non-obvious constraints>

## API Contract Changes

### Request Changes

| Endpoint / operation | Method | Field | Required? | Type / shape | Meaning | Conditions |
|---|---|---|---|---|---|---|
| `/exact/path` | POST/GET/etc. | ... | yes/no/conditional/unknown | ... | ... | ... |

### Response Changes

| Endpoint / operation | Method | Field | Required? | Type / shape | Meaning | Conditions |
|---|---|---|---|---|---|---|
| `/exact/path` | POST/GET/etc. | ... | yes/no/conditional/unknown | ... | ... | ... |

### Backend Validation / Error Fields

| Field | Error condition | Expected client behavior |
|---|---|---|
| ... | ... | ... |

## Domain Model Changes

| Concept / object | Change | Fields / values | Defaulting or derivation rules |
|---|---|---|---|
| ... | ... | ... | ... |

## Flows And Interactions

### Screens And Sections

| Screen / section | Change | Visible copy | Conditions |
|---|---|---|---|
| ... | ... | ... | ... |

### User Actions

| Action | Entry point | Expected behavior | Resulting state / data |
|---|---|---|---|
| ... | ... | ... | ... |

### System Behavior

| Trigger | Change | Result |
|---|---|---|
| ... | ... | ... |

### Device Or Form-Factor Differences

| Context | Behavior |
|---|---|
| ... | ... |

## Validation And Error Handling Changes

| Data / field | Rule | Error message / outcome | Applies when |
|---|---|---|---|
| ... | ... | ... | ... |

## Copy And Localization Changes

| Copy / label | Usage |
|---|---|
| ... | ... |

## Analytics And Tracking Changes

| Analytics event | Event property | Change | Trigger |
|---|---|---|---|
| Not found in current source code | Not found in current source code | Not found in current source code | Not found in current source code |

## Feature Flags, Availability, Permissions

| Mechanism | Behavior controlled | Conditions |
|---|---|---|
| ... | ... | ... |

## Tests And Verification Scenarios

### Source Tests Found

- ...

### Required Target-Platform Verification

- ...

## Potentially Collateral Changes

| Change | Why it is included | Target-platform relevance |
|---|---|---|
| ... | ... | ... |

## Other Platform-Independent Changes

| Change | Why it does not fit the main categories | Target-platform relevance |
|---|---|---|
| Not found in current source code | Not found in current source code | Not found in current source code |

## Assumptions For Target-Platform Planning

- ...
~~~

## Final Checks

Before finishing, verify that:

- `specs/<ticket-id>/feature-port-finalize.md` exists.
- `specs/<ticket-id>/feature-port-finalize.draft.md` does not exist after successful finalization.
- Every previous open question is resolved by incorporating the answer into the relevant spec section with an inline `*[clarified via current code]*` or `*[clarified by user]*` marker. There is no separate `Resolved Clarifications` section.
- Every implementation-relevant ambiguity unresolved by code was asked to the user one question at a time and answered before finalization.
- Every confirmed claim from the input spec has been checked against current source code and corrected when needed.
- API contract rows use exact endpoint/operation names and methods whenever current code exposes them.
- Domain object shapes, requiredness, enum values, and defaulting rules are as concrete as current code allows.
- Analytics contains only emitted analytics events/properties; field identifiers or input IDs are not listed as analytics.
- Source-platform implementation details are removed from the final spec.
- Code snippets, if present, follow `Platform-Neutral Code Examples`: only regex, JSON, framework-free pseudocode, or framework-free type definitions, with no source-platform identifiers or framework-specific constructs.
- There are no `Open Questions`, `Needs Clarification`, or unresolved-question sections in the final artifact.
- The clarified spec is self-contained enough for a target-platform planning agent to use without reading source-platform code.
- The final artifact does not contain template guidance sentences from this skill.
