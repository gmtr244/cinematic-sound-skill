# 🎬 Cinematic & Game Sound Design Skill

An open-source AI agent skill that designs and generates **multi-layered, realistic soundscapes** (human vocals, ambience, foley, and cinematic SFX)—instead of generic background music—for film cinematics and video games, with **100% source and method transparency**.

---

## ✨ Key Features

- **No Generic Music — Pure Soundscapes:** Focuses on realistic human voices (dialogue, breathing, whispers, effort grunts), environmental ambience, physical foley, and cinematic impacts/risers.
- **4-Layer Audio Architecture:**
  1. **Human Vocal Layer:** Natural delivery with pauses (`...`), cut-off breaths (`-`), and emotion tags (`[whisper]`, `[panting]`, `[trembling voice]`).
  2. **Environmental Layer (Ambience):** Wind, rain, enclosed room tone, and mechanical drones.
  3. **Physical Layer (Foley):** Surface-matched footsteps, armor/cloth friction, and door creaks.
  4. **Cinematic Accent Layer (SFX):** Tension risers, sub-bass impacts, heartbeats, and metallic resonances.
- **Genre & Tone Presets:** Tailored mixing and EQ guidelines for **Horror/Thriller**, **Epic Battle/Dark Fantasy**, **Sci-Fi/Cyberpunk**, and **Drama**.
- **Mandatory Transparency Report:** Every output ends with a **"Where & How Was This Made?"** breakdown detailing the exact tools, models, audio parameters, and commands used.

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
git clone https://github.com
mkdir -p ~/.claude/skills
cp -r cinematic-sound-skill/skills/cinematic-and-game-sound-design ~/.claude/skills/
```

---

## 💡 Usage Example

Once installed, invoke the skill in your AI agent prompt:

> *"Use the `cinematic-and-game-sound-design` skill: Create a 15-second opening cinematic soundscape for a dark fantasy game—a heavily wounded knight panting in the rain, distant thunder, armor clinking, ending with a deep cinematic sub-impact."*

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

This project is licensed under the **MIT License** — free to use, modify, and distribute for personal and commercial game/film projects.
