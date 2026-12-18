# 04 — Art and Visual Direction

## Non-negotiable direction

**2D hand-drawn cartoon / comic illustration.**

The project owner explicitly rejected 3D and clay-like visuals. Do not drift toward realistic 3D, claymation, generic glossy 3D icons, or a pixel-art aesthetic.

## Reference mood

Vintage theatrical cartoon energy, expressive poses, bold readable silhouettes, and a playful slightly mischievous tone. Cuphead is a mood/reference for old-cartoon energy only; all Sakage characters, poses, assets and designs must be original.

## Visual language

- 2D illustrated assets.
- Strong, clean, consistent outlines.
- Flat, limited color palettes with selective shading.
- Expressive faces and hands.
- Optional subtle paper/print texture.
- Exaggerated squash, stretch, anticipation and recoil.
- Clear silhouettes and strong contrast at gameplay scale.

## Main setting

A bridge between Heaven and Hell:
- Heaven side: clouds, warm golden light, distant gate or celestial architecture.
- Hell side: dark red landscape, distant mountains and restrained flames.
- Bridge: central stage for the duel.
- Background must remain subdued; it must not compete with the hands, buttons, timer or lives.

## Characters and hands

- Devil: mischievous, expressive, not frightening.
- God: bright, composed, possibly playful.
- Player-side hand: ordinary human hand with a blue sleeve in the initial visual concept.
- Devil-side hand: subtle red/dark styling.
- Gesture poses must be unambiguous at small sizes.

## Gameplay UI composition

- Landscape 16:9 starting point.
- Timer across the top.
- Three lives at top-right.
- Opposing hands/characters around the center.
- Three large gesture buttons along the bottom.
- Maintain safe margins and clear touch targets.

## Animation philosophy

Do not attempt full hand-drawn animation for every object initially. Combine:
1. AI-generated pose assets.
2. Phaser tweens for movement, bounce, rotation, shake, fade and squash/stretch approximations.
3. Small frame-based animations for selected effects.
4. Particles for impact, smoke, sparks and shield effects.

Keep character proportions, outlines, palette, lighting and camera consistent between generated poses.

## Asset quality checklist

- Transparent background where appropriate.
- Consistent canvas dimensions and anchor/pivot positions.
- No unintended text, watermarks or extra fingers.
- Gesture silhouette reads instantly.
- No clipped outlines or limbs.
- Same character design across poses.
- Correct export size and file format.
- Source prompt and generation/edit history recorded.

## Production tools

Possible tools (not mandated):
- AI image generation for concept and production assets.
- Krita or Photopea for cleanup and transparent exports.
- Aseprite or another frame editor for frame animation.
- Phaser for runtime animation.
- Spine only if skeletal animation becomes necessary later.

The asset pipeline is described in `docs/10-ASSET-PIPELINE.md`.
