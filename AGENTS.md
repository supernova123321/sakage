# Agent Instructions — Sakage

Read `AI_HANDOFF.md` and `PROJECT_STATUS.md` before working.

## Non-negotiable project constraints

- Preserve the confirmed stack: Next.js + Phaser + TypeScript unless the product owner approves a change.
- Preserve the 2D hand-drawn cartoon/comic art direction.
- Keep the first milestone small and playable.
- Do not add a backend, online multiplayer, authentication or cloud persistence to the MVP without approval.
- Keep game rules independent of rendering where practical.
- Never claim unverified implementation or tests.

## Workflow

1. Inspect the current repository and git status.
2. Identify the exact task and relevant docs.
3. Make the smallest coherent change.
4. Run relevant checks and report exact outcomes.
5. Update `PROJECT_STATUS.md`, `CHANGELOG.md`, and design/decision docs when applicable.
6. Summarize changed files, commands, results, risks and the next step.

## Decision hygiene

Use these labels:
- **Confirmed:** explicitly selected by the product owner.
- **Proposed:** recommended but not approved.
- **Open:** requires a decision.
- **Deferred:** intentionally postponed.

If requirements conflict, do not silently choose. Explain the conflict and ask one focused question if it blocks progress.
