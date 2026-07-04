# Feature Port — Detailed Workflow

## Inputs

- A platform-neutral **business spec** (the "feature-port" spec) describing intent in business terms.
- Optionally, **screenshots** of the source-platform UI per state. Treat them as a layout/copy/presence oracle only; they do not show interactivity or data shapes. If they are absent, rely on the spec plus the interview — that is a normal, supported case.

## 1. Discovery (efficient exploration)

Map the affected target-platform area before planning, and orchestrate sub-agents to minimize token cost and overlap:

- Partition explorer scope **by directory/layer, not by theme**, with explicit "do not read other areas" boundaries, so the agents' file sets don't overlap.
- Use the **fewest agents** that cover the area: 1–2 when the zone is known, more only for genuinely uncertain scope.
- Prefer a shallow "locate files" sweep first, then deep reads by the orchestrator on the shortlist — avoid the agent-reads-then-orchestrator-re-reads duplication.
- Cap explorer output: "return file paths + a one-line role each, no code dumps."
- Check the real backend API contract for every request/response field the feature touches — paths, versions, requiredness, and shapes.

## 2. Interview (before coding)

Actively hunt for, and ask the user about (one question at a time):

- Contradictions inside the spec.
- Behavior the spec/screenshots can't settle: interactivity (clickable vs read-only), edge states (empty, pickup, error), exact data shapes, and version/endpoint choices.

Do this during planning, before implementation — these gaps are the main source of late rework in ports.

## 3. Plan

- Express the plan in target-platform terms: modules, models, dependency wiring, routing, screens, and state.
- **Start from the closest existing module or feature** and follow its local conventions.
- Include an explicit **verification section** referencing the project's local build, lint, test, and runtime checks.
- Identify every place that constructs or serializes a model you are extending; a new field must be threaded through all of them, or editing one area will silently drop it.

## 4. Implement

- Reuse existing design-system components and UI patterns.
- Use the project's local module, UI, and localization guidance for their respective parts.
- Response DTOs follow the backend API contract — make a field optional only where the contract marks it optional.

## 5. Verify

- Run the project's normal tiered verification: focused build/test for the changed area first, then broader lint/test/build checks as the final gate.
- Runtime and visual parity should be verified on the target platform using the project's normal QA path.
