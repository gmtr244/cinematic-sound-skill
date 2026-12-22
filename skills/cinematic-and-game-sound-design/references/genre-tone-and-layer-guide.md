# Sound Layer & Tone Guide by Film and Game Genre

The genres below are illustrative starting points, not an exhaustive list. Adapt the musical and sonic choices to any requested genre, subgenre, hybrid, or original setting instead of forcing a listed preset.

## 1. Horror / Psychological Thriller
- **Tone:** Cold, claustrophobic, intimate.
- **Music:** Sparse drones, unstable intervals, slow pulses, and deliberate silence; avoid constant loudness.
- **Human Voice:** Breathy whispers, irregular breathing, swallowing.
- **Ambience & Foley:** Low room hum (`40-80Hz`), floorboard creaks, water drips.
- **Cinematic SFX:** Slow metallic riser, `55Hz` sub-bass heartbeat.

## 2. Epic Battle / Dark Fantasy / Action
- **Tone:** Heavy, visceral, high dynamic range.
- **Music:** A clear rhythmic drive or recurring theme, with orchestral/percussive weight shaped around action beats.
- **Human Voice:** Diaphragm commands, effort grunts, ragged breathing.
- **Ambience & Foley:** Howling wind, armor friction, gravel footsteps.
- **Cinematic SFX:** Deep sub-drop impacts, resonant steel clashes.

## 3. Sci-Fi / Cyberpunk
- **Tone:** Synthetic, metallic, sterile.
- **Music:** Synth textures, evolving pulses, and a distinct motif; keep tonal effects separate from dialogue-critical frequencies.
- **Human Voice:** Radio bandpass (`300Hz - 3400Hz`), calm tactical delivery.
- **Ambience & Foley:** Reactor drone, hydraulic door hiss, telemetry beeps.
- **Cinematic SFX:** Low brassy synth swell (braam), energy charge sweep.

## 4. Dramatic / Emotional Cinematic
- **Tone:** Warm, organic, spacious.
- **Music:** A restrained melodic motif, sparse harmony, and dynamic space for performance and silence.
- **Human Voice:** Heavy sighs, hesitant pauses, trembling breath.
- **Ambience & Foley:** Soft rain/breeze, cloth movement, silence gaps.
- **Cinematic SFX:** Minimal low-end room tone bed.

## Example FFmpeg Multi-Layer Mixing Command
```bash
ffmpeg -i music.wav -i vocal.wav -i ambience.wav -i foley.wav -i sfx_impact.wav \
  -filter_complex "[0:a]volume=0.30[m];[1:a]volume=1.0[v];[2:a]volume=0.25[a];[3:a]volume=0.55[f];[4:a]volume=0.80[s];[m][v][a][f][s]amix=inputs=5:duration=longest:normalize=0[mix]" \
  -map "[mix]" -ar 48000 -ac 2 -c:a pcm_s24le final_cinematic_scene.wav
```

The gain values are starting points, not a loudness target; listen for clipping and adjust them for the source material. The example uses a fixed score gain, not dialogue ducking or sidechain compression. `pcm_s24le` explicitly selects 24-bit PCM.
