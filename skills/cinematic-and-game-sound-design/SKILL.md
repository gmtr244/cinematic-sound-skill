---
name: cinematic-and-game-sound-design
description: Helps compose cinematic music and design layered soundscapes for film and games. Covers score, vocals, ambience, foley, and sound effects; audio generation or mixing depends on available tools, which must be reported honestly.
---

# Cinematic & Game Sound Design Skill (Vocal + Ambience + Foley + SFX + Tone)

When this skill is invoked, design both the **musical score** and the **soundscape** when requested. A score may include a memorable theme, harmony, rhythm, orchestration, and timed transitions; the soundscape covers human vocals (dialogue, breathing, non-verbal reactions), environmental ambience, physical contact sounds (foley), and cinematic impacts/transitions (SFX). Generate or render audio only if the required tools are actually available.

## Honest Production Reporting
Never claim to have generated, tested, installed, or mixed something unless that action actually happened. Do not invent tools, sources, parameters, or commands. In the production notes, separate:
- Tools, models, sources, and commands actually used.
- Suggested tools or commands that were not run.
- Parameters that were specified, measured, or merely proposed.

Do not install software, download models/assets, or call external services unless the user has asked for it or the environment explicitly authorizes it. When no audio tools are available, say so plainly and provide a sound-design plan; offer runnable code only for the parts it can actually implement. Procedural synthesis can create simple effects and ambience, but is not a substitute for natural human speech.

## Workflow Steps

### Step 1: Scene, Genre, and Tone Analysis
Analyze the user's scene across the following dimensions and present the plan:
- **Medium:** Film/game cinematic (timeline-driven) or interactive gameplay (event-driven/loopable).
- **Genre, Mood & Music Direction:** Adapt to any user-specified film or game genre, including hybrids and invented settings. Horror/thriller, epic battle/action, sci-fi/cyberpunk, dark fantasy, drama, and stealth are examples, not a closed list. Do not force a preset; ask about musical style, energy, and whether the user wants score, sound effects, or both when unclear.
- **5-Layer Audio Architecture:**
  1. **Music / Score:** Theme or motif, harmony, rhythm, instrumentation, dynamics, and transitions.
  2. **Human Vocal Layer (Vocal/Dialogue):** Dialogue, whispers, ragged breathing, gulps, pain/effort grunts, distant crowd murmurs.
  3. **Environmental Layer (Ambience/Room Tone):** Wind, rain, enclosed room hum, distant forest/city noise, mechanical drone.
  4. **Physical Layer (Foley):** Footsteps (matched to surface material), cloth rustling, armor/gear clinks, creaking doors.
  5. **Cinematic Accent Layer (SFX/Braam/Riser):** Tension risers, sudden impacts, metallic resonances, sub-bass heartbeat pulses.

### Step 2: Humanized Script & Timeline Blueprint
Break the scene down second-by-second (`00:00 - 00:03`) or by game events (`OnTriggerEnter`). If the duration or timing is unspecified, label the proposed timeline as an assumption and ask for details when precision matters. For the music, include a score cue with the musical choices that are useful for the brief:
- **Musical identity:** Motif/theme, instrumentation, tempo or pulse, and harmonic/modal direction when specified or proposed.
- **Arrangement:** Build, transitions, rests, hits, and how the score supports or leaves room for dialogue and key SFX.
- **Interactive music:** For gameplay, describe loop points, layers/stems, and transition triggers rather than assuming a fixed timeline.
- Write human vocal scripts with natural pauses (`...`), cut-off breaths (`-`), and emotion tags (`[whisper]`, `[panting]`, `[trembling voice]`) to eliminate robotic cadence.
- Specify exact entry/exit timestamps and volume automation for every layer.

### Step 3: Production Method Selection & Execution
First check which relevant tools are actually available; do not assume that a named model, package, API, or audio file exists.
- **Music Generation / Composition:** If an audio-generation, DAW, MIDI, or notation tool is available, use it only as supported by the environment and user's request. Otherwise provide a score brief, cue sheet, or arrangement guidance; do not describe that as a rendered soundtrack.
- **Human Vocal Generation:** If a compatible TTS/voice model is available and its use is appropriate, identify it. Use a user-provided API only when the user has authorized its use. Do not imply that procedural noise synthesis creates realistic speech.
- **SFX / Ambience / Foley Generation:** Use an available procedural-audio tool or audio model. For external assets, identify the exact source and check its license and attribution requirements before use.
- **If No Audio Engine Is Available:** Provide the design plan and, if useful, a clearly scoped script for the layers it can synthesize. State which steps still require a TTS engine, assets, or other dependencies; do not promise a complete self-contained vocal pipeline.

### Step 4: Cinematic Mixing & Tonal Post-Production
If a suitable mixing tool is available, combine the score and sound layers using **FFmpeg** or Python:
- Carve `1kHz - 4kHz` slightly out of ambience/SFX layers so human voice stays clear.
- Keep score dynamics and low frequencies intentional; duck or thin the score under dialogue when it improves intelligibility, and leave space for important impacts.
- For a 48 kHz, 24-bit stereo WAV, explicitly select a 24-bit PCM codec (for FFmpeg, `-c:a pcm_s24le`); sample rate and channel count alone do not set bit depth.
- Export separate stems (`music.wav`, `vocal.wav`, `ambience.wav`, `foley.wav`, `sfx.wav`) for game engines when the tools and source layers support it. Do not claim a format or stem was produced unless verified.

## Output Template
1. **Scene Tone, Music Direction & 5-Layer Sound Design Plan**
2. **Score Cue / Timeline / Event Cue Sheet & Humanized Vocal Script**
3. **Audio Files (if actually rendered) or Runnable Synthesis/Mixing Code**, with required tools and unimplemented steps identified
4. **Production Notes:** What was actually generated or run, the tools and sources actually used, and any unverified details or remaining steps. If no audio was rendered, say so.
