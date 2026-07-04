---
name: feature-port
description: Implement a feature ported from another platform, described by a platform-neutral business spec. Use when the input is a business "feature-port" spec, optionally with source-UI screenshots, that must be turned into a native target-platform implementation — covering discovery, an ambiguity interview, a platform plan, implementation, and verification.
---

# Feature Port

Use this skill when implementing a feature that originated on another platform and arrives as a **business-level spec** or platform-neutral feature-port spec, optionally accompanied by screenshots of the source UI.

This skill is the target-platform orchestrator for that work. It should compose with the local project skills and documentation instead of repeating them.

## Workflow

1. Read `references/port-workflow.md`.
2. **Discovery** — map the affected target-platform area before planning (see references for efficient explorer orchestration).
3. **Interview** — surface spec contradictions and behavior the spec/screenshots can't settle; ask the user one question at a time, before writing code.
4. **Plan** — produce a plan in target-platform terms with an explicit verification section; start from the closest existing module or feature.
5. **Implement** — reuse existing components; thread any new field through every place that constructs/serializes the affected model.
6. **Verify** — run the project's tiered verification; check runtime/UI scenarios on the target platform when relevant.

## Rules

- The business spec describes intent. Verify field shapes, paths, versions, and requiredness against the actual backend API contract, not the spec alone.
- Source-UI screenshots are an optional oracle for layout, copy, and element presence. The user may not provide them; rely on the spec plus the interview. Screenshots do not convey interactivity or data shapes, so confirm those by asking.
- Keep the target-platform implementation faithful to existing app patterns rather than to a literal 1:1 copy of the source platform.

## Guardrails

- Do not silently resolve an ambiguous or contradictory requirement — ask.
- Do not invent new module structure; follow the nearest existing module or feature.
- Do not read raw build logs when a filtered project-specific verification command exists.
