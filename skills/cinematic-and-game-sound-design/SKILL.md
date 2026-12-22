---
name: cinematic-and-game-sound-design
description: Designs and produces multi-layered realistic human voices (dialogue, breathing, reactions), ambient environments, physical foley, and cinematic sound effects (SFX) instead of music for film cinematics and video games based on genre and tone, while transparently reporting every source, tool, and method to the user.
---

# Cinematic & Game Sound Design Skill (Vocal + Ambience + Foley + SFX + Tone)

When this skill is invoked, do not generate music; treat the scene as a **realistic, multi-layered soundscape**. Combine realistic human vocals (dialogue, breathing, non-verbal reactions) with environmental ambience, physical contact sounds (foley), and cinematic impacts/transitions (SFX) tailored to the requested genre and tone.

## Mandatory Transparency Rule (Never Skip)
Never perform hidden background actions or use undisclosed sources that the user cannot verify. At the end of every response, include a **"Where & How Was This Made?"** section that explicitly reports:
1. **Tools / Models / Libraries Used:** Which engine, model, or local tool was chosen for vocals, SFX, and mixing, and why.
2. **Installation & Exact Source:** The exact name, package, CLI command, or web source used and where it comes from.
3. **Layer & Tone Parameters:** Decibel (dB) balance, frequency cuts (EQ), reverb/spatial settings, and vocal emotion tags applied to each layer (Vocal, Ambience, Foley, SFX).
4. **Executed Commands / Code:** The exact scripts and terminal commands (e.g., FFmpeg or Python) used to synthesize and mix the audio.

## Workflow Steps

### Step 1: Scene, Genre, and Tone Analysis
Analyze the user's scene across 5 dimensions and present the plan:
- **Medium:** Film/game cinematic (timeline-driven) or interactive gameplay (event-driven/loopable).
- **Genre & Tonal Atmosphere:** Horror/thriller, epic battle/action, sci-fi/cyberpunk, dark fantasy, drama, or stealth.
- **4-Layer Sound Architecture:**
  1. **Human Vocal Layer (Vocal/Dialogue):** Dialogue, whispers, ragged breathing, gulps, pain/effort grunts, distant crowd murmurs.
  2. **Environmental Layer (Ambience/Room Tone):** Wind, rain, enclosed room hum, distant forest/city noise, mechanical drone.
  3. **Physical Layer (Foley):** Footsteps (matched to surface material), cloth rustling, armor/gear clinks, creaking doors.
  4. **Cinematic Accent Layer (SFX/Braam/Riser):** Tension risers, sudden impacts, metallic resonances, sub-bass heartbeat pulses.

### Step 2: Humanized Script & Timeline Blueprint
Break the scene down second-by-second (`00:00 - 00:03`) or by game events (`OnTriggerEnter`):
- Write human vocal scripts with natural pauses (`...`), cut-off breaths (`-`), and emotion tags (`[whisper]`, `[panting]`, `[trembling voice]`) to eliminate robotic cadence.
- Specify exact entry/exit timestamps and volume automation for every layer.

### Step 3: Production Method Selection & Execution
Execute generation transparently based on the user's available environment:
- **Human Vocal Generation:** Use local open-source TTS/voice models (Kokoro, Bark, XTTS, Piper) or a user-provided API only with explicit visibility.
- **SFX / Ambience / Foley Generation:** Use local procedural audio synthesis (Python `numpy`/`scipy`) or local open-source models (AudioLDM, Stable Audio Open) if installed, or cite exact open sources (Freesound API, Sonniss GDC bundles).
- **If No Local Engine Is Installed:** Provide a complete, self-contained Python script that synthesizes both procedural SFX/ambience and the vocal pipeline.

### Step 4: Cinematic Mixing & Tonal Post-Production
Combine all layers using **FFmpeg** or Python:
- Carve `1kHz - 4kHz` slightly out of ambience/SFX layers so human voice stays clear.
- Output `48kHz 24-bit Stereo WAV` for cinematics and separate stems (`vocal.wav`, `ambience.wav`, `foley.wav`, `sfx.wav`) for game engines.

## Output Template
1. **Scene Tone & 4-Layer Sound Design Plan**
2. **Timeline / Event Cue Sheet & Humanized Vocal Script**
3. **Generated Files or Runnable Synthesis/Mixing Code**
4. **Where & How Was This Made? (Full Transparency Report)**
