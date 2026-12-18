# 10 — Asset Pipeline

## Objective

Use AI-assisted generation to create a cohesive original 2D cartoon world, then clean, standardize and integrate the assets into Phaser.

## Workflow

1. **Define the asset brief:** role, visual style, pose, view angle, expression, target size and background requirements.
2. **Create a character reference:** establish a canonical design sheet before generating many poses.
3. **Generate variants:** use the same reference and prompt structure to preserve identity.
4. **Curate:** reject inconsistent anatomy, silhouette, line weight, palette or proportions.
5. **Clean:** remove backgrounds, fix artifacts and crop consistently in an image editor.
6. **Normalize:** standardize dimensions, pivot/anchor and naming.
7. **Integrate:** load assets through Phaser's preload flow.
8. **Verify:** inspect at actual gameplay scale and on target aspect ratios.
9. **Record provenance:** save prompts, generation source, edits and licensing notes.

## Initial asset groups

```text
public/
  assets/
    backgrounds/
    characters/
      devil/
      god/
      player/
    gestures/
      rock/
      paper/
      scissors/
    ui/
    effects/
    audio/
```

This is a suggested organization; refine it when actual assets are created.

## Naming conventions

Use lowercase kebab-case and include character/state/gesture when relevant:
- `devil-idle.png`
- `devil-rock.png`
- `player-hand-paper.png`
- `gesture-scissors.png`
- `ui-life-full.png`
- `effect-shield-burst.png`

Avoid names like `final2-new-fixed.png`.

## Consistency rules

- Reuse character reference images.
- Keep camera angle and proportions stable.
- Keep outline thickness consistent.
- Ensure hands have anatomically plausible fingers.
- Gesture poses must be distinguishable at small scale.
- Keep transparent padding consistent so tweens do not jump.
- Prefer individual pose assets initially over AI-generated sprite sheets if frame consistency is poor.

## Suggested tooling

AI image generation, Krita or Photopea for cleanup, Aseprite or equivalent for frame editing, Phaser for runtime animation. These are options, not mandatory dependencies.

## Asset metadata

For each important asset, record:
- File name.
- Purpose.
- Source / generation tool.
- Prompt or brief.
- Reference images used.
- Editing performed.
- License / usage-rights status.
- Target dimensions and pivot.

Do not commit assets if their provenance or usage rights are unclear.
