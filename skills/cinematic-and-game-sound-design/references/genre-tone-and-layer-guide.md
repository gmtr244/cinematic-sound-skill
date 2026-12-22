# Sound Layer & Tone Guide by Film and Game Genre

## 1. Horror / Psychological Thriller
- **Tone:** Cold, claustrophobic, intimate.
- **Human Voice:** Breathy whispers, irregular breathing, swallowing.
- **Ambience & Foley:** Low room hum (`40-80Hz`), floorboard creaks, water drips.
- **Cinematic SFX:** Slow metallic riser, `55Hz` sub-bass heartbeat.

## 2. Epic Battle / Dark Fantasy / Action
- **Tone:** Heavy, visceral, high dynamic range.
- **Human Voice:** Diaphragm commands, effort grunts, ragged breathing.
- **Ambience & Foley:** Howling wind, armor friction, gravel footsteps.
- **Cinematic SFX:** Deep sub-drop impacts, resonant steel clashes.

## 3. Sci-Fi / Cyberpunk
- **Tone:** Synthetic, metallic, sterile.
- **Human Voice:** Radio bandpass (`300Hz - 3400Hz`), calm tactical delivery.
- **Ambience & Foley:** Reactor drone, hydraulic door hiss, telemetry beeps.
- **Cinematic SFX:** Low brassy synth swell (braam), energy charge sweep.

## 4. Dramatic / Emotional Cinematic
- **Tone:** Warm, organic, spacious.
- **Human Voice:** Heavy sighs, hesitant pauses, trembling breath.
- **Ambience & Foley:** Soft rain/breeze, cloth movement, silence gaps.
- **Cinematic SFX:** Minimal low-end room tone bed.

## Example FFmpeg Multi-Layer Mixing Command
```bash
ffmpeg -i vocal.wav -i ambience.wav -i foley.wav -i sfx_impact.wav \
  -filter_complex "[0:a]volume=1.0[v];[1:a]volume=0.25[a];[2:a]volume=0.55[f];[3:a]volume=0.80[s];[v][a][f][s]amix=inputs=4:duration=longest:normalize=0" \
  -ar 48000 -ac 2 final_cinematic_scene.wav
```
