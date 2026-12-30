# JOBY Hub Card Skill

**English** · [简体中文](README.zh-CN.md)

**Custom Lua card plugin development skill and display protocol documentation for JOBY Hub / DD05 Information Workbench.**

Guide AI assistants (Claude Code, Codex, Cursor, etc.) to design, implement, validate, package (`.zip`), import, and dry-run custom workbench card plugins strictly following the JOBY Hub Lua Plugin Host v2 and DD05 `0x25 SET_DASHBOARD` display protocol.

## Repository Contents

| File | Description |
| --- | --- |
| [SKILL.md](SKILL.md) | Default English Agent Skill: end-to-end workflow, `manifest.json` schema, Lua 5.4 sandbox v2 host API, return-value rules, and delivery checklist |
| [SKILL.zh-CN.md](SKILL.zh-CN.md) | Simplified Chinese Agent Skill (`简体中文`) |
| [references/lua-plugin-card-protocol.md](references/lua-plugin-card-protocol.md) | Default English `0x25 SET_DASHBOARD` card display protocol reference (`context`, `event`, 5 card types, and schema validation troubleshooting) |
| [references/lua-plugin-card-protocol.zh-CN.md](references/lua-plugin-card-protocol.zh-CN.md) | Simplified Chinese card display protocol reference (`简体中文`) |

## Quick Start

### Option 1: Install as an AI Assistant Skill

- **Codex / Claude Code**: Ask your assistant to install the skill directly from this repository:
  > Install the skill at https://github.com/UlanziTechnology/joby-hub-card-skill
- **Manual install**: Clone or copy this repository into your assistant's skills directory (for example `~/.claude/skills/joby-hub-card-skill/` or `~/.codex/skills/joby-hub-card-skill/`).
- **Cursor or other assistants**: Open this repository, have the assistant read `SKILL.md` and `references/lua-plugin-card-protocol.md`, and describe the card plugin you want to build.

### Option 2: Copy Skill from the Web Console

1. Open the [JOBY Hub Web Console](https://vibebar.ulanzistudio.com/) and switch to the **Information Workbench**.
2. Go to **Add card → Custom**, click **Copy Skill**, paste it into any AI assistant, and append your card requirements.
3. Package the generated files into a `.zip` archive using the provided command, then upload it in **Manage plugins** and click **Test run** to preview the card.
