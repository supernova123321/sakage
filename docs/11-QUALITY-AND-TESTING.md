# 11 — Quality and Testing

## Testing principles

The core rules should be testable without rendering a game. Visual and interaction tests should then verify that the Phaser presentation matches the core state.

## Core logic tests

At minimum:
- Rock is beaten by Paper.
- Paper is beaten by Scissors.
- Scissors is beaten by Rock.
- Each wrong counter is rejected.
- Response-time refill is monotonic (faster response must not restore less than slower response, within the configured range).
- Timer and life values are clamped.
- A round resolves only once.
- Timeout and input race conditions have deterministic behavior.
- Difficulty progression follows configured thresholds.
- Special mechanics have exhaustive tests before release.

## Integration checks

- Phaser scene initializes in a Next.js client component.
- Component unmount destroys the Phaser instance.
- Hot reload does not create duplicate canvases.
- Pointer input works on buttons.
- Keyboard input does not trigger browser shortcuts unexpectedly.
- Resizing does not break the game layout.
- Restart resets all run-scoped state.

## Browser / device checks

Test at least:
- Desktop Chromium-based browser.
- Firefox or another independent desktop engine.
- Safari/WebKit where available.
- Touch input on a real mobile device.
- Landscape and smaller viewport sizes.
- Audio after user interaction.
- Background tab / tab resume behavior.

## Accessibility and usability

- Gesture buttons have clear labels or accessible names.
- Color is not the only signal for a special rule.
- Touch targets are large enough.
- Important feedback is not conveyed by sound alone.
- Consider reduced-motion settings for intense screen shake and flashes.
- Avoid rapid flashing effects.

## Performance

- Avoid unnecessary per-frame React updates.
- Reuse frequently spawned Phaser objects where profiling shows a need.
- Optimize large background and sprite assets.
- Measure before introducing complex optimization.
