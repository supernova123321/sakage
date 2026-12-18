# Project Status

**Last updated:** 2026-12-18  
**Project:** Sakage  
**Overall phase:** Pre-production / documentation baseline  
**Current milestone:** M0 — Project definition and handoff  
**Implementation status:** No application code verified or started

## Current state

| Area | Status | Notes |
|---|---|---|
| Game concept | Defined baseline | Endless RPS survival arcade |
| Core rules | Partially defined | Main counter-gesture loop defined; tuning open |
| Special mechanics | Proposed / incomplete | Double Attack, Devil Rule, God Shield need precise specs |
| Art direction | Defined baseline | 2D hand-drawn cartoon/comic |
| Audio direction | Partially defined | Adaptive intensity approach; genre open |
| Technology | Selected | Next.js + Phaser + TypeScript |
| Architecture | Planned | React shell + Phaser gameplay + TypeScript game core |
| Repository | Being initialized | Public repository named `sakage` |
| Documentation | Initial baseline prepared | This documentation package |
| Application code | Not started | No verified scaffold |
| Art assets | Not started | AI-assisted pipeline planned |
| Music / sound | Not started | No audio assets |
| Tests | Not started | Test strategy documented |

## Confirmed decisions

- Working title and repository name are Sakage / `sakage`.
- Repository is intended to be public.
- Browser-first, offline-capable MVP.
- Next.js + Phaser + TypeScript.
- 2D hand-drawn cartoon/comic visual identity.
- MVP before shop, backend and online features.

## Current milestone plan

### M0 — Project definition and handoff
- [x] Record concept and collaboration context.
- [x] Define initial technical direction.
- [x] Define visual and audio direction at a high level.
- [x] Prepare AI handoff and documentation baseline.
- [ ] Create empty public GitHub repository.
- [ ] Commit this documentation package.

### M1 — Bootable application shell
- [ ] Scaffold Next.js + TypeScript app.
- [ ] Add Phaser.
- [ ] Create a client-side Phaser host component.
- [ ] Render a simple Phaser scene inside the app.
- [ ] Verify development and production builds.
- [ ] Document exact local setup commands.

### M2 — Playable core loop
- [ ] Define typed gesture and round models.
- [ ] Implement pure RPS counter rules.
- [ ] Implement timer, lives and round progression.
- [ ] Implement response-speed-based timer refill.
- [ ] Add keyboard and pointer input.
- [ ] Add unit tests for rules and edge cases.
- [ ] Reach a complete playable run using simple visuals.

### M3 — Visual foundation
- [ ] Establish character and gesture design sheets.
- [ ] Generate and curate consistent character/hand assets.
- [ ] Build gameplay background and UI assets.
- [ ] Integrate assets into Phaser.
- [ ] Add core tweens and feedback effects.

### M4 — Audio and difficulty
- [ ] Add correct/wrong/timer/life sound effects.
- [ ] Add looping music.
- [ ] Add staged difficulty progression.
- [ ] Add adaptive music intensity.
- [ ] Test transitions and audio behavior in browsers.

### M5 — Meta-game and special events
- [ ] Finalize special mechanic specifications.
- [ ] Implement God Shield and Devil Rule only after rules are approved.
- [ ] Add score and run summary.
- [ ] Add coins and balanced shop.
- [ ] Add local persistence.

### M6 — Polish and release candidate
- [ ] Add comic intro and skippable flow.
- [ ] Add accessibility and input feedback.
- [ ] Test common desktop and mobile browsers.
- [ ] Optimize assets and loading.
- [ ] Add deployment instructions and release checklist.

## Immediate next action

Create the empty public GitHub repository named `sakage`, then upload/commit the documentation package. Once the first commit exists, begin M1.

## Session log

### 2026-12-18 — Documentation baseline
- Consolidated project context from prior design conversations.
- Recorded confirmed decisions separately from proposals and open questions.
- Prepared initial handoff, roadmap, architecture, design and production documents.
- No application code or game assets were created in this session.
