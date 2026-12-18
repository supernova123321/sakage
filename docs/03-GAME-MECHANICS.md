# 03 — Game Mechanics

This document separates defined behavior from mechanics that still need a precise specification.

## 1. Round state model

Suggested logical flow:

`Waiting → ShowOpponent → WaitingForPlayer → Evaluate → Feedback → NextRound`

A run-level state may include:
- `Ready`
- `Playing`
- `Paused`
- `GameOver`

Implementation should avoid coupling this state machine to individual Phaser sprites.

## 2. Timer

Established concept:
- A horizontal bar drains continuously while a response is expected.
- A correct answer restores part of the bar.
- Faster correct answers restore more than slower correct answers.
- A wrong answer removes a large chunk immediately.
- If the bar reaches zero, one life is lost and the timer is restored.

Open tuning values:
- Initial timer duration.
- Drain rate per difficulty tier.
- Minimum and maximum refill.
- Wrong-answer penalty.
- Whether timer refill can exceed the initial maximum.
- Whether a timeout and wrong input have identical penalties.

Suggested implementation model (not final tuning):
- Capture round start time.
- On player input, compute response duration.
- Convert response duration to a normalized speed score.
- Map that score to a refill amount within configured bounds.
- Apply penalties and clamp timer to valid bounds.

Use a monotonic elapsed-time source for game timing; do not rely on frame count.

## 3. Lives

Initial concept: three lives.
- Lives are visible in the top-right.
- Timer expiry costs one life.
- When lives reach zero, the run ends.

Open: whether a wrong answer directly costs a life or only reduces the timer. The current baseline says a wrong answer removes a large timer chunk; life loss occurs when the timer empties. Do not silently change this.

## 4. Double Attack — proposed

A special encounter involving two identical gestures in sequence or potentially at the same time was discussed. The exact interaction is not decided.

Questions:
- Does the player answer twice, once per gesture?
- Are both gestures visible simultaneously?
- Is there one shared timer or two separate windows?
- Does a partial success count?
- Is this a special round, a modifier, or a recurring pattern?

Do not implement until specified.

## 5. Devil Rule — proposed

A Devil-themed rule twist changes the standard counter relationship. An example discussed: when Scissors appears, the normal response Rock may become invalid, while Scissors or Paper might be permitted. This example is illustrative, not a final complete ruleset.

Requirements for any implementation:
- The rule must be communicated before input.
- Use a distinctive visual signal (e.g. Devil/red/flame cue).
- Show the currently valid response(s) clearly.
- Define behavior for all three opponent gestures.
- Define duration and reset behavior.
- Add tests for every combination.

Do not invent a partial mapping.

## 6. God Shield — proposed

A protective golden bubble around the player that absorbs one mistake. Exact trigger and duration remain open:
- Does it absorb one wrong input?
- Does it prevent one timer timeout?
- Is it consumed immediately on activation or only on a failure?
- Can shields stack?
- Is it earned, triggered by an event, or purchased?

The effect should be unmistakable and have clear feedback.

## 7. Future power-ups

Extra Life, Shield, Slow Motion, Super Rock, Coin Magnet and Second Chance were discussed as shop ideas. They need balancing, duration, stacking and availability rules before implementation.

## 8. Fairness and edge cases

Tests and design review should cover:
- Input after a round has already resolved.
- Multiple inputs during one round.
- Timer expiry on the same frame as input.
- Pausing and resuming.
- Browser tab becoming inactive.
- Repeated or dropped pointer events.
- Special-rule transitions.
- Device orientation or resize during a run.

The game must resolve each round exactly once.
