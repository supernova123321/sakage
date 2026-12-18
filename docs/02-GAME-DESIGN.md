# 02 — Game Design

## Core loop

1. Start a run.
2. The opponent reveals a gesture.
3. The timer drains while the player chooses a counter-gesture.
4. The player selects Rock, Paper or Scissors.
5. The game evaluates the answer.
6. A fast correct answer restores more timer; a slow correct answer restores less.
7. A wrong answer causes a substantial timer penalty.
8. If the timer reaches zero, the player loses a life and the timer is restored.
9. The next round begins, with difficulty gradually increasing.
10. The run ends when no lives remain.

## Standard RPS rules

| Opponent shows | Correct player input | Reason |
|---|---|---|
| Rock | Paper | Paper covers Rock |
| Paper | Scissors | Scissors cut Paper |
| Scissors | Rock | Rock crushes Scissors |

The player is always asked to **beat** the opponent in the normal mode, not to copy the gesture or intentionally lose.

## Screen composition

Initial target is a 16:9 landscape gameplay screen:

- Top: horizontal timer bar.
- Top-right: three life indicators.
- Center: opponent and player-side hands / characters.
- Bottom: three large illustrated buttons for Rock, Paper and Scissors.
- Background: a bridge between Heaven and Hell, atmospheric and visually quiet enough to preserve readability.

The composition must adapt to smaller viewports without making buttons too small or gestures hard to read.

## Run structure and scoring

The initial mode is endless survival / high-score oriented. The exact score formula is open. Candidate metrics:
- Number of successful rounds.
- Survival time.
- Combo / consecutive correct answers.
- Difficulty reached.

For the first prototype, choose one transparent score metric and avoid adding multiple currencies or progression systems prematurely.

## Difficulty

Difficulty should not be represented only by faster rounds. Potential dimensions:
- Shorter decision window.
- Less timer restored after a correct answer.
- More aggressive penalty for wrong answers.
- Gesture presentation variation.
- Carefully controlled button layout changes.
- Special events with clear visual telegraphing.
- Rhythm or distraction elements only after the core loop is fair.

Difficulty must be tested for readability and fairness. Avoid random changes that feel like the game cheated.

## Intro

A comic-panel intro is planned: the player is about to go to Hell, the Devil offers one last game, and winning grants another chance. The intro should be skippable. This is not part of the first playable prototype.

## Economy and shop — later

Coins may be earned through play and spent on temporary power-ups or cosmetics. Potential items discussed:
- Extra Life.
- Shield.
- Slow Motion.
- Super Rock.
- Coin Magnet.
- Second Chance.

These are concepts, not final approved item specifications. Avoid pay-to-win assumptions. If a leaderboard is introduced, purchasable power-ups must not make competitive scores incomparable.

## Modes — future ideas

Ranked, bots, speed, competitive, strategic and real-time modes have been discussed as possible future directions. They are not MVP scope and need separate design specifications.
