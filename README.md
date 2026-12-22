# Cinematic & Game Sound Design Skill

An open-source AI agent skill that helps design **cinematic music and layered soundscapes** (human vocals, ambience, foley, and SFX) for film and games. It can help plan a score in any compatible agent; rendering audio depends on the tools available in that environment. The skill does not bundle audio models or guarantee that it can render files.

---

## ✨ Key Features

- **Music and Sound Design:** Covers original score concepts as well as human voices (dialogue, breathing, whispers, effort grunts), environmental ambience, physical foley, and cinematic impacts/risers.
- **5-Layer Audio Architecture:**
  1. **Music Layer:** Theme, harmony, rhythm, instrumentation, and transitions matched to the scene and picture.
  2. **Human Vocal Layer:** Natural delivery with pauses (`...`), cut-off breaths (`-`), and emotion tags (`[whisper]`, `[panting]`, `[trembling voice]`).
  3. **Environmental Layer (Ambience):** Wind, rain, enclosed room tone, and mechanical drones.
  4. **Physical Layer (Foley):** Surface-matched footsteps, armor/cloth friction, and door creaks.
  5. **Cinematic Accent Layer (SFX):** Tension risers, sub-bass impacts, heartbeats, and metallic resonances.
- **Genre-Agnostic:** Adapts the score and sound design to any game or film genre, including hybrids and user-defined styles. The reference guide's genre examples are starting points, not limits.
- **Honest Production Notes:** Outputs distinguish tools and commands actually used from suggestions, and identify unavailable or unverified details instead of inventing them.

---

## 🚀 Installation

### Option 1: Universal Skills CLI (`npx skills`)
Works with **Claude Code**, **OpenAI Codex**, **Cursor**, **Gemini CLI**, and other compatible agents:

```bash
# Install globally across all projects
npx skills add gmtr244/cinematic-sound-skill -g

# Or install in your current project only
npx skills add gmtr244/cinematic-sound-skill
```

### Option 2: Claude Code Plugin Marketplace
Inside Claude Code, run:

```bash
/plugin marketplace add gmtr244/cinematic-sound-skill
/plugin install cinematic-and-game-sound-design@cinematic-sound-marketplace
```

### Option 3: Manual Installation
Clone the repository and copy the skill folder into your local skills directory:

```bash
git clone https://github.com/gmtr244/cinematic-sound-skill.git
mkdir -p ~/.claude/skills
cp -r cinematic-sound-skill/skills/cinematic-and-game-sound-design ~/.claude/skills/
```

### Audio generation requirements

The skill contains guidance, not bundled music/audio models or a rendering program. To create audio files, the agent needs access to a compatible music or sound-generation tool and, for mixing, FFmpeg or an equivalent audio tool. Some models require substantial downloads, hardware, or separate licenses. If those tools are unavailable, the agent should provide a score/cue plan and only code it can reasonably make runnable; it must not claim to have generated audio.

---

## 💡 Usage Example

Once installed, invoke the skill in your AI agent prompt:

> *"Use the `cinematic-and-game-sound-design` skill: Design a 15-second dark-fantasy game intro with a tense low-string motif, wounded-knight breathing, rain, armor foley, and a final sub-impact. Give me a cue sheet and render audio only if your tools support it."*

---

## 📂 Repository Structure

```text
cinematic-sound-skill/
├── .claude-plugin/
│   └── marketplace.json
├── skills/
│   └── cinematic-and-game-sound-design/
│       ├── SKILL.md
│       └── references/
│           └── genre-tone-and-layer-guide.md
└── README.md
```

---

## 📜 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE).
