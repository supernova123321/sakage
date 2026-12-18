# 07 — Roadmap

The roadmap is milestone-based. Dates are intentionally not estimated until the implementation pace and asset workflow are known.

## M0 — Project definition and handoff
**Goal:** preserve context and establish a reliable project home.

Deliverables:
- Public GitHub repository.
- README, AI handoff and project status.
- Game design and mechanics baseline.
- Architecture and production documents.

Exit criteria: another AI can understand the project and identify the next task from repository files alone.

## M1 — Bootable application shell
**Goal:** prove Next.js and Phaser work together.

Tasks:
- Scaffold Next.js + TypeScript.
- Add Phaser.
- Create a client-side Phaser host component.
- Render a simple scene.
- Verify clean mount/unmount and development hot reload.
- Verify production build.

Exit criteria: app starts locally and displays a Phaser canvas reliably.

## M2 — Playable core loop
**Goal:** make the game playable before polishing art.

Tasks:
- Define typed RPS model.
- Implement and test counter rules.
- Implement opponent gesture generation.
- Implement timer and lives.
- Implement response-speed refill and wrong-answer penalty.
- Add pointer and keyboard input.
- Add round progression and game over/restart.

Exit criteria: complete run from start to game over, with clear correct/wrong feedback.

## M3 — Visual foundation
**Goal:** establish Sakage's recognizable look.

Tasks:
- Character design sheets.
- Gesture pose assets.
- Heaven/Hell background.
- UI elements and buttons.
- Integrate assets and tune scale/anchors.
- Add essential tweens and impact feedback.

Exit criteria: core loop uses coherent original art and remains readable.

## M4 — Audio and difficulty
**Goal:** make runs feel progressively more intense.

Tasks:
- Add SFX.
- Add music loop.
- Define difficulty tiers.
- Implement adaptive music.
- Test audio transitions and browser behavior.

Exit criteria: difficulty and music intensity rise in a controlled, fair way.

## M5 — Special mechanics and meta-game
**Goal:** add personality and replay incentives.

Tasks:
- Approve exact special mechanic rules.
- Implement Devil Rule / Double Attack / God Shield as specified.
- Add score summary.
- Add local coins and shop.
- Add balanced power-ups and cosmetics.
- Persist local settings/progress.

Exit criteria: special events are understandable and progression is balanced.

## M6 — Presentation and release candidate
**Goal:** polish and prepare a shareable build.

Tasks:
- Comic intro and skip behavior.
- Responsive layouts and touch targets.
- Accessibility and reduced-motion considerations.
- Browser/device testing.
- Asset optimization and loading.
- Deployment and release checklist.

Exit criteria: stable build with documented known limitations.

## Scope guard

Do not begin M5 or M6 while the M2 core loop is still unreliable. Art and audio exploration can happen in parallel, but they must not block a playable mechanics prototype.
