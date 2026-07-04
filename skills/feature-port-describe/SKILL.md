---
name: feature-port-describe
description: Second stage of the feature-port pipeline. Create a concrete platform-independent change specification from a previously collected source change package. Use when given a ticket id and asked to translate source-platform implementation changes into a detailed cross-platform roadmap for target-platform planning. Read specs/<ticket-id>/feature-port-collect.md, stop if it is missing, and save the result to specs/<ticket-id>/feature-port-describe.md. Preserve concrete API contract, domain model, UI flow, validation, analytics, availability, and verification changes while removing source-platform implementation details.
---

# Feature Port: Describe

Create a concrete platform-independent change specification from the previous pipeline artifact:

```text
specs/<ticket-id>/feature-port-collect.md
```

Save the result to:

```text
specs/<ticket-id>/feature-port-describe.md
```

This skill converts a complete source diff package into a concrete roadmap of changes that another platform agent can turn into an implementation plan. It must preserve product, API, data, UI, validation, analytics, and testing specifics while removing source-platform implementation details. Because a diff package can lack surrounding code context, this stage must explicitly mark incomplete or not-proven details for the next clarification stage instead of guessing.

## Trigger And Input

Use this skill when given a ticket id and asked to create the cross-platform or platform-independent specification for transferring source-platform functionality to another platform.

Given ticket id `<ticket-id>`:

1. Check that `specs/<ticket-id>/feature-port-collect.md` exists.
2. If it does not exist, stop and tell the user that the source change package is missing and the previous stage must run first.
3. If it exists, read it as the source of truth.
4. Save the final specification to `specs/<ticket-id>/feature-port-describe.md`.

Do not collect Git history. Do not query GitHub, pull request APIs, issue trackers, deleted branch refs, or remote metadata.

## Core Responsibility

Produce a concrete, exhaustive, platform-independent list of changes introduced by the task based only on the source package.

The output should be as specific as the source package allows. If the source package does not contain enough context for a precise statement, write the most specific supported statement and record the missing detail in `Open Questions And Clarifications`.

Platform-independent does not mean abstract. Include concrete product behavior such as screens, sections, user actions, labels, API fields, domain fields, validation rules, error states, and test scenarios.

## What To Preserve

Preserve concrete details that matter for transfer:

- Screen/page names and user journey steps in product terms, for example item details, data entry step, confirmation section, summary section.
- User actions and outcomes, for example tapping an edit row, checking a reuse-existing-data option, submitting a form.
- UI copy and labels when present in the source package.
- API contract changes: exact endpoint/operation names, HTTP methods when present, request fields, response fields, object shapes, optional/required status when inferable, and backend validation fields.
- Domain model changes: new entities, fields, relationships, derived/default values, and state transitions.
- Validation rules and user-facing errors.
- Availability conditions, feature flags, rollout/eligibility rules, device/form-factor differences when they change product behavior.
- Analytics/tracking changes when actual analytics events or analytics event properties are added, removed, or changed. Field identifiers, input IDs, accessibility IDs, and form field tracking attributes are not analytics events and must not be reported as analytics unless the source package shows an emitted analytics event/payload.
- Tests or verification scenarios implied by source changes.
- Unclear or possibly collateral source-package changes that may affect target implementation.
- Any concrete change that does not fit the predefined categories; place it in `Other Platform-Independent Changes` instead of omitting it.
- Platform-neutral code snippets where prose or tables cannot capture a rule precisely (regex, JSON request/response example, pseudocode for derivation/fallback, framework-free type definition). See `Platform-Neutral Code Examples`.

## What To Remove

Remove source-platform implementation details:

- Framework/library names, language names, component/hook/function/class/file names, CSS/layout implementation names, generated-client filenames, commit SHAs, PR numbers, and raw diffs.
- Source-specific state-management mechanics unless they represent a platform-independent state requirement.
- Source-specific validation library names or implementation internals.

Allowed exception: API/domain field names and endpoint paths from the backend contract must be preserved exactly when they are part of the cross-platform contract, for example `/v1/checkout`, `billingInfo`, `zipCode`, or `comment`.

## Interpretation Rules

Use the full source change package as evidence.

- Convert source implementation mechanics into concrete platform-independent changes.
- Do not collapse concrete API/model/UI changes into vague business goals.
- Do not decide that OpenAPI/generated/API changes are unimportant; translate them into API contract sections.
- For API changes, recover the most specific endpoint or operation name available from the source package. Do not write generic labels such as `Checkout POST request bodies` when exact endpoints like `/v1/checkout` or `/v3/checkout` are present.
- If the source package does not contain enough context to identify an endpoint, mark the endpoint as `unknown from source package`, explain what context is missing, and add an item to `Open Questions And Clarifications`. Do not inspect Git history or source files from this stage.
- If the source package includes complete diffs, use them to recover exact field names, labels, validation behavior, and flow changes.
- Distinguish API contract evidence from client/flow evidence: if a field is visible only in local flow assembly or state preparation but not in API contract/spec/request-body evidence, describe it under state/flow changes and add an open clarification item before claiming a backend endpoint accepts it.
- If a relevant change does not fit an existing category, include it in `Other Platform-Independent Changes` instead of dropping it.
- If a change looks unrelated but is included in the matched commit, include it in `Potentially Collateral Changes` instead of dropping it.
- Use `Not found in source package` for absent categories such as analytics or tests.
- Mark uncertainty explicitly; do not invent missing behavior.
- If two source-package-supported observations appear to conflict or create ambiguous target behavior, record that tension in `Open Questions And Clarifications`.
- Distinguish `not found` from `needs clarification`: use `Not found in source package` when the diff shows no evidence for a category, and add an `Open Questions And Clarifications` item when the diff shows a change but lacks enough context to describe it precisely.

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

If a rule cannot be expressed without forbidden constructs, describe it in prose and add an `Open Questions And Clarifications` item instead of including a leaky snippet.

## Output Contract

The output must:

- Be saved as `specs/<ticket-id>/feature-port-describe.md`.
- Be concrete and implementation-ready for a target-platform planner.
- Be platform-independent, not source-platform-specific.
- Cover all meaningful changed categories from the source package.
- Include exact API endpoints, HTTP methods, operation names, and API/domain field names where they are part of the cross-platform contract.
- Include all unresolved questions and clarification needs in one flat `Open Questions And Clarifications` section, separate from confirmed changes and assumptions.
- Include a catch-all section for concrete changes that do not fit the main categories.
- Avoid template guidance sentences in the final artifact; write only filled sections.

The output must not:

- Read like a generic business-goal document.
- Drop API/spec/generated contract changes.
- Use generic API operation labels when exact endpoint names are available.
- Treat field identifiers, input IDs, or form field tracking attributes as analytics events.
- Drop UI flow details because they came from a specific source platform.
- Include raw diffs, source file paths, component names, hooks, commits, PRs, or source-framework terminology. Code snippets are allowed only under `Platform-Neutral Code Examples`.

## Output Format

Use this exact top-level Markdown structure. Do not copy explanatory guidance from this skill into the final artifact.

~~~md
# Feature Port Describe: <ticket-id>

## Metadata

- Ticket: <ticket-id>
- Input artifact: `specs/<ticket-id>/feature-port-collect.md`
- Output artifact: `specs/<ticket-id>/feature-port-describe.md`
- Source package completeness: complete | partial | unknown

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
| Not found in source package | Not found in source package | Not found in source package | Not found in source package |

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
| ... | Present in matched source package | ... |

## Other Platform-Independent Changes

| Change | Why it does not fit the main categories | Target-platform relevance |
|---|---|---|
| Not found in source package | Not found in source package | Not found in source package |

## Open Questions And Clarifications

- [Area] Question or clarification needed. Known from source package: ... Missing: ... Why it matters: ... Suggested lookup for next stage: ...

## Assumptions For Target-Platform Planning

- ...
~~~

## Section Guidance

Use sections as follows:

- Tables are not mandatory. Use a table only when 4+ rows share the same set of columns. For shorter or heterogeneous content, use bullet lists. Mixed-content sections do not require a table.
- `TL;DR`: three to five sentences in plain prose covering what user-visible behavior changes, what API or domain shape changes, and any non-obvious constraints. No tables.
- `API Contract Changes`: include exact endpoint/operation names and methods whenever recoverable, plus contract-level fields even when they came from generated/spec files. API rows must not use generic operation labels if exact endpoint paths are present in the source package.
- `Domain Model Changes`: define new or changed domain objects and fields.
- `Flows And Interactions`: four subsections. `Screens And Sections` lists static UI elements and visible copy. `User Actions` lists what the user does and the resulting state. `System Behavior` lists state transitions or data mapping changes that are not directly triggered by the user (for example response fallback). `Device Or Form-Factor Differences` includes only behavior differences, not layout details. Do not duplicate the same change across subsections.
- `Validation And Error Handling Changes`: include field-level rules and user-facing outcomes.
- `Copy And Localization Changes`: include exact user-visible copy when present.
- `Analytics And Tracking Changes`: include only actual analytics events or analytics event property changes. Field identifiers, input IDs, accessibility IDs, and form field tracking attributes are platform/source implementation details, not analytics. Write `Not found in source package` when no emitted analytics event/payload is present.
- `Feature Flags, Availability, Permissions`: include flags or eligibility conditions only as product behavior controls.
- `Tests And Verification Scenarios`: include source tests if present and propose target verification scenarios directly implied by the source package.
- `Potentially Collateral Changes`: include matched-commit changes whose transfer relevance is unclear instead of dropping them.
- `Other Platform-Independent Changes`: include concrete transfer-relevant changes that do not fit API, domain, UI, validation, copy, analytics, availability, or tests. Use `Not found in source package` only when every source-package change is already covered elsewhere.
- `Open Questions And Clarifications`: one flat bullet list for all unresolved items, including incomplete details caused by source-package/diff limits, product/behavior questions, and contradictions between supported observations. Each bullet should include enough context for the next clarification stage to know what to inspect.
- `Assumptions For Target-Platform Planning`: explicit assumptions needed to proceed.

## Final Checks

Before finishing, verify that:

- `specs/<ticket-id>/feature-port-describe.md` exists.
- The input source package path is referenced in `Metadata`.
- API contract changes are concrete and not omitted.
- API contract rows use exact endpoint/operation names and methods whenever those are recoverable from the source package.
- UI/user-flow changes are concrete and not reduced to generic business rules.
- Source-platform implementation details are removed.
- No source file paths, component names, hooks, commits, PRs, raw diffs, or framework-specific code remain in the final spec. Any code snippets follow `Platform-Neutral Code Examples`.
- Analytics contains only emitted analytics events/properties; field identifiers or input IDs are not listed as analytics.
- Missing categories are marked `Not found in source package`, not invented.
- Diff-context limitations, unresolved product questions, and contradictions between supported observations are all marked in `Open Questions And Clarifications`, not hidden or guessed.
- Potentially collateral changes from the matched source package are represented.
- No source-package change is omitted merely because it does not fit a predefined category; such changes are represented in `Other Platform-Independent Changes`.
- The final artifact has a single flat `Open Questions And Clarifications` section and no separate `Needs Clarification` section.
- The final artifact does not contain template guidance sentences from this skill.
