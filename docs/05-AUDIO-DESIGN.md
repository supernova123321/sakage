# 05 — Audio Design

## Tone

Playful, cartoonish, energetic and increasingly chaotic. Avoid horror ambience. Audio should reinforce the comedy and pressure of the Heaven-versus-Hell contest.

## Adaptive music concept

The music should feel more intense as the run becomes harder. Simply increasing the playback rate is not the preferred final solution because it also raises pitch and can make the track sound unnatural.

Preferred options, in order of exploration:
1. **Layered stems:** begin with a sparse musical bed, then add percussion, bass, brass or other rhythmic layers as difficulty rises.
2. **Matching intensity versions:** create several versions of the same theme at different tempos/intensities and crossfade at musically safe boundaries.
3. **Tempo/time-stretch processing:** use only if the result sounds clean and transitions are controlled.

A rough illustrative intensity ladder previously discussed was 90, 110, 130 and 150 BPM. These are starting examples, not approved final tempo values.

## Music style

Still open. Styles discussed:
- Cartoon jazz: piano, upright bass, trumpet/sax, mischievous swing.
- Epic orchestral.
- Electronic arcade.
- Hybrid: playful jazz at the beginning, gradually becoming more chaotic and tense.

Do not assume a final genre has been selected.

## Sound-effect categories

Potential SFX:
- Button click / pop.
- Correct answer chime.
- Wrong answer cartoon bonk.
- Timer warning.
- Life lost.
- Shield activation.
- Devil laugh or taunt.
- God / heavenly shimmer.
- Combo buildup.
- Game over punctuation.

## Implementation notes

- Start audio only after a user gesture such as pressing Start, because browsers commonly restrict autoplay.
- Use Phaser's sound system for ordinary playback; consider Web Audio only when more precise synchronized stem/tempo control is needed.
- Use short fades/crossfades to avoid abrupt changes.
- Align musical changes to bar/beat boundaries when feasible.
- Provide mute and volume controls in a later UI pass.
- Test on actual browsers and mobile devices; audio policies differ.

## Asset provenance

Record whether an audio asset is AI-generated, licensed, purchased, public-domain or original. Do not commit copyrighted commercial tracks without permission.
