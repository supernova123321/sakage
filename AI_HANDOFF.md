# AI Handoff — Sakage

**Purpose:** This file is the continuity contract for any AI assistant, coding agent, or developer taking over Sakage.

## 1. First instruction

Before answering a task or changing files:

1. Read this file completely.
2. Read `PROJECT_STATUS.md`.
3. Read `README.md`.
4. Read the relevant documents under `docs/`.
5. Inspect the actual repository tree and current Git history.
6. Treat committed code and assets as the source of truth for implementation status.
7. If this file conflicts with the actual code, report the discrepancy and update the documentation only after verifying the code.

Do not assume that previous chat history is available. This repository is intended to contain the durable project context.

## 2. What Sakage is

Sakage is a browser-first, fast-paced, endless arcade survival game based on Rock-Paper-Scissors. The player repeatedly sees an opponent gesture and must quickly select the gesture that defeats it. A reaction timer drains continuously. Correct and fast answers help sustain the run; mistakes create pressure and can cost lives. Difficulty escalates over time.

The fiction: the player is caught between Heaven and Hell and is challenged by a mischievous Devil. God and the Devil can appear as playful characters and influence gameplay through clearly signaled special events.

The tone is funny, energetic, mischievous and slightly chaotic — not horror.

## 3. Product-owner profile and collaboration

The product owner is an experienced full-stack developer, but is new to game development, game animation, visual asset production and game audio implementation.

Collaboration expectations:

- Explain game-development concepts in practical language without talking down to the owner.
- Work incrementally. Prefer a playable vertical slice over a large speculative framework.
- Ask focused questions when a decision genuinely blocks implementation.
- Do not ask the owner to repeat decisions already recorded here.
- Do not silently turn suggestions into requirements.
- When multiple viable approaches exist, recommend one and explain the trade-off.
- Keep the art ambition; simplify the asset-production workflow rather than replacing the desired art direction with generic placeholders.
- Provide commands and file paths that can be followed directly.
- After each meaningful task, update `PROJECT_STATUS.md`, `CHANGELOG.md`, and relevant decision or design documents.

## 4. Confirmed project decisions

The following are established baseline decisions:

- Project / working game name: **Sakage**.
- Repository name: **sakage**.
- Repository visibility: **Public**.
- Initial target: browser-based game, designed to work offline.
- Planned stack: **Next.js + Phaser + TypeScript**.
- React/Next.js owns app-level UI; Phaser owns the actual gameplay canvas and game loop.
- Gameplay rules and state should be independent of Phaser rendering where practical.
- Art direction: **2D hand-drawn cartoon/comic**, not 3D and not clay.
- Cuphead-era / vintage cartoon energy is an inspiration reference only. Do not copy Cuphead characters, assets, logos, or distinctive protected designs.
- Heaven-versus-Hell bridge setting.
- AI-assisted generation is the preferred starting point for visual and audio assets.
- MVP first; backend, online multiplayer and server leaderboards are deferred.

See `docs/08-DECISIONS.md` for rationale and status labels.

## 5. Core gameplay currently defined

- The opponent presents Rock, Paper or Scissors.
- The player must press the counter-gesture:
  - Opponent Rock → player Paper.
  - Opponent Paper → player Scissors.
  - Opponent Scissors → player Rock.
- A horizontal timer bar drains while the player decides.
- A correct answer replenishes some timer according to response speed.
- A wrong answer removes a significant amount of timer.
- When the timer empties, the player loses one life and the timer is restored for the next attempt.
- The initial concept uses three lives.
- The run gets harder over time.
- Potential special mechanics include Double Attack, Devil Rule and God Shield. Their exact rule definitions and tuning remain open; do not implement ambiguous versions without clarifying or documenting the chosen behavior.
- Score, coins and a shop are planned for a later phase, not the first playable prototype.

Read `docs/02-GAME-DESIGN.md` and `docs/03-GAME-MECHANICS.md` for details.

## 6. Visual and audio direction

Visuals:
- Entirely 2D, hand-drawn cartoon/comic feel.
- Expressive character poses, clean ink-like outlines, flat colors and optional subtle paper texture.
- Devil is mischievous rather than frightening.
- Player-side hand can emerge from a blue sleeve; Devil-side hand has restrained red/dark details.
- Three large illustrated gesture buttons at the bottom.
- Timer at the top and three hearts/lives near the top-right.
- Background evokes a bridge between Heaven and Hell, with atmospheric but understated scenery.
- Gameplay layout is landscape 16:9 initially.

Audio:
- Playful cartoon energy, not horror.
- The music should feel more intense as difficulty increases.
- Preferred technical direction is adaptive layers or multiple matching intensity/BPM versions with transitions at musical boundaries; simply increasing playback rate is not the preferred final solution because it raises pitch.
- The exact music genre has not been selected.

## 7. Planned architecture

- Next.js/React: menus, intro/comic panels, settings, shop, results and shell.
- Phaser: gameplay scene, game rendering, input, tweens, particles and in-game audio playback.
- TypeScript game core: RPS rules, timer, lives, score, combo, difficulty progression and special-event state.
- Persistence adapter: local browser persistence for offline MVP.
- No backend until a feature requires it.

Do not overengineer this. A small, well-separated game core is enough at first.

## 8. Immediate next task

At the time this handoff was created, the repository is being initialized with documentation. There is no verified application code.

After the documentation is committed:

1. Confirm the repository contains the handoff and design documents.
2. Create the initial Next.js + TypeScript application using a stable, current project setup.
3. Add Phaser and verify that a Phaser scene can render inside a Next.js client component.
4. Add a minimal game shell with a landscape gameplay viewport.
5. Implement the pure TypeScript RPS rules and unit tests before adding complex art.
6. Build a playable core loop with temporary geometric/placeholder visuals only if necessary to validate mechanics; replace them with generated art as soon as the asset pipeline is ready.
7. Keep each milestone small and update the status files.

The next concrete milestone is **M1 — a bootable Next.js + Phaser shell**, followed by **M2 — a playable core RPS loop**. See `docs/07-ROADMAP.md`.

## 9. Working rules

- Do not claim a feature is implemented unless it exists in the repository and has been verified.
- Mark ideas as `Proposed`, `Open`, or `Deferred`; mark decisions as `Confirmed`.
- Do not invent player-facing mechanics to fill gaps.
- Do not introduce a backend, online multiplayer, accounts, or cloud saves into the MVP without explicit approval.
- Do not replace Phaser with Unity or another engine without a documented proposal and product-owner approval.
- Do not replace the 2D comic direction with 3D, clay, pixel art, or generic vector art.
- Avoid committing generated assets with unclear usage rights or provenance. Track prompts, source files, and licenses where possible.
- Keep secrets, API keys, private credentials and personal data out of this public repository.
- Keep documentation synchronized with code. If code changes a mechanic, update the corresponding design document.
- Before a large refactor, explain why it is needed and what behavior must remain unchanged.

## 10. Required handoff update after every work session

Update `PROJECT_STATUS.md` with:
- Current phase and milestone.
- What changed in this session.
- Files created or modified.
- Commands/tests run and their outcomes.
- Known bugs or limitations.
- Exact next task.

Update `CHANGELOG.md` with user-visible or structural changes. Add a decision record to `docs/08-DECISIONS.md` when a meaningful architectural or product decision is made.

## 11. How to resume in a new AI chat

Paste this instruction:

> We are continuing the Sakage project. Read `AI_HANDOFF.md` first, then `PROJECT_STATUS.md`, `README.md`, and the relevant docs. Inspect the actual repository and current Git history. Do not assume anything is implemented unless the repository proves it. Continue from the exact next task in `PROJECT_STATUS.md`. Preserve confirmed decisions and update the handoff/status/changelog after making changes. Ask me only for decisions that are genuinely unresolved and block progress.
