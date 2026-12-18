# Sakage

> A fast-paced, hand-drawn cartoon Rock-Paper-Scissors survival game.

**Project status:** Pre-production / documentation baseline  
**Working title:** Sakage  
**Repository:** `sakage`  
**Current implementation:** Not started

Sakage is an arcade survival game built around a deceptively simple challenge: read the opponent's gesture, choose the counter-gesture quickly, and survive as the pace and pressure increase.

The player is caught between Heaven and Hell and faces a mischievous Devil in a series of increasingly demanding Rock-Paper-Scissors encounters. God, the Devil, special rules, and power-ups can alter the rhythm of a run.

## Project goals

- Build a polished, replayable, browser-first 2D game.
- Make the core loop immediately understandable and satisfying.
- Create a distinctive hand-drawn cartoon/comic visual identity.
- Use AI-assisted asset creation while keeping assets organized and consistent.
- Keep gameplay rules independent from rendering so modes and mechanics can evolve safely.
- Make the game playable offline at first; online services are not part of the MVP.

## Planned technology

- **Next.js + React:** application shell, menus, settings, shop and non-game UI.
- **Phaser:** gameplay canvas, input, scenes, tweens, particles and game audio.
- **TypeScript:** application and game logic.
- **Local persistence:** browser storage for initial local progress.
- **Backend:** deliberately deferred until a concrete online requirement exists.

These are project decisions for the initial implementation, not evidence that the application has already been scaffolded.

## Start here

1. Read [`AI_HANDOFF.md`](AI_HANDOFF.md) before making changes.
2. Read [`PROJECT_STATUS.md`](PROJECT_STATUS.md) for the current state and next task.
3. Read [`docs/01-VISION.md`](docs/01-VISION.md) and [`docs/02-GAME-DESIGN.md`](docs/02-GAME-DESIGN.md).
4. Read [`docs/08-DECISIONS.md`](docs/08-DECISIONS.md) before proposing a change to an established decision.
5. Check [`docs/09-OPEN-QUESTIONS.md`](docs/09-OPEN-QUESTIONS.md) for unresolved choices.

## Documentation map

| Document | Purpose |
|---|---|
| `AI_HANDOFF.md` | How another AI should continue the project |
| `PROJECT_STATUS.md` | Current progress and immediate next steps |
| `CHANGELOG.md` | Meaningful project changes |
| `AGENTS.md` | Persistent working rules for coding agents |
| `docs/01-VISION.md` | Product vision and experience |
| `docs/02-GAME-DESIGN.md` | Core loop, scoring, run structure |
| `docs/03-GAME-MECHANICS.md` | Rules, timer, lives and special mechanics |
| `docs/04-ART-AND-VISUAL-DIRECTION.md` | Art direction and asset pipeline |
| `docs/05-AUDIO-DESIGN.md` | Music, adaptive intensity and sound effects |
| `docs/06-TECHNICAL-ARCHITECTURE.md` | Planned application and game architecture |
| `docs/07-ROADMAP.md` | Phased implementation plan |
| `docs/08-DECISIONS.md` | Confirmed decisions and rationale |
| `docs/09-OPEN-QUESTIONS.md` | Decisions still requiring product-owner input |
| `docs/10-ASSET-PIPELINE.md` | AI asset creation and integration workflow |
| `docs/11-QUALITY-AND-TESTING.md` | Test strategy and quality bar |

## Important status note

This repository begins as a product and technical documentation baseline. No gameplay, UI, assets, music, animation, or deployable application should be assumed to exist until committed and recorded in `PROJECT_STATUS.md`.

## License

No software or content license has been selected yet. Although this repository is public, that does not automatically grant permission to reuse its code, art, characters, or other content. See [`LICENSE-STATUS.md`](LICENSE-STATUS.md).
