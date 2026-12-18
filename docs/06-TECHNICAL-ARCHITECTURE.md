# 06 — Technical Architecture

## Architecture goals

- Browser-first and offline-capable.
- Fast iteration for a full-stack developer new to game development.
- Clear separation between game rules and rendering.
- Keep the initial system small.
- Support future menus, shop and modes without rewriting the core loop.

## Planned stack

| Concern | Planned technology | Responsibility |
|---|---|---|
| App shell | Next.js + React | Routes, menus, intro, settings, results, shop |
| Game renderer/runtime | Phaser | Canvas, scenes, rendering, input, tweens, particles |
| Language | TypeScript | App and game logic |
| Game rules | Plain TypeScript modules | RPS mapping, round evaluation, timer, lives, difficulty |
| Persistence | Browser storage adapter | Local settings and initial progress |
| Tests | To be selected during scaffold | Pure game logic and integration checks |

## High-level boundaries

### React / Next.js
Owns:
- Application routes and page-level layout.
- Start screen and comic intro.
- Settings and menus.
- Shop and result screens.
- Hosting the Phaser canvas in a client-side component.

React should not drive per-frame gameplay updates.

### Phaser
Owns:
- Gameplay scene lifecycle.
- Drawing and animating game entities.
- Pointer/keyboard input inside the game.
- Tweening, particles and in-game effects.
- Playback of in-game audio assets.

### Game core (plain TypeScript)
Owns:
- Gesture types and counter rules.
- Round generation.
- Round evaluation.
- Timer and life calculations.
- Score/combo calculations.
- Difficulty progression.
- Special event state and rule evaluation.

The game core should be testable without creating a Phaser game instance.

### Persistence adapter
Owns:
- Reading and writing local progress/settings.
- Versioning stored data.
- Handling invalid or unavailable storage safely.

Avoid spreading `localStorage` calls across gameplay code.

## Suggested future folder layout

This is a target proposal, not an existing tree:

```text
src/
  app/
    page.tsx
    layout.tsx
  components/
    game/
      PhaserGame.tsx
    ui/
  game/
    core/
      types.ts
      rules.ts
      round.ts
      timer.ts
      lives.ts
      difficulty.ts
      events.ts
    phaser/
      config.ts
      scenes/
        BootScene.ts
        PreloadScene.ts
        GameplayScene.ts
      entities/
      effects/
      audio/
  lib/
    persistence/
      storage.ts
      save-schema.ts
  styles/
```

Adjust this after inspecting the actual scaffold and current Next.js conventions. Do not create every proposed file in advance without a need.

## Phaser integration

Phaser should be initialized from a client component because it depends on browser APIs and canvas rendering. Ensure the Phaser instance is destroyed when the component unmounts to avoid duplicate canvases and event handlers during development hot reload.

Keep Phaser imports out of server-only modules. Check the current framework version's client-component and dynamic-loading conventions at implementation time.

## Timing and determinism

- Use elapsed time rather than frame counts for timers.
- Make the core round evaluation deterministic.
- Inject random generation where tests need repeatable outcomes.
- Ensure one round can only be resolved once.
- Handle tab inactivity and pause/resume deliberately.

## Offline-first

The initial game should not require an account or server to play. Cache/build strategy and service-worker behavior can be selected once the basic app works. Do not promise full offline support until tested after a cold load with network disabled.

## Deferred concerns

- Backend API.
- Authentication.
- Online multiplayer.
- Server leaderboard.
- Cloud saves.
- Analytics and monetization.

These are explicitly outside the first implementation unless the product owner changes scope.
