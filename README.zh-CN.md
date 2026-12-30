# JOBY Hub Card Skill

[English](README.md) · **简体中文**

**JOBY Hub / DD05 信息工作台自定义卡片 Lua 插件开发 Skill 与协议文档**。

让 AI 助手（Claude Code、Codex、Cursor 等）严格按照 JOBY Hub Lua 插件宿主 v2 与 DD05 `0x25 SET_DASHBOARD` 显示协议，帮你完成自定义卡片插件的设计、编码、校验、`.zip` 打包与导入试运行。

## 仓库内容

| 文件 | 说明 |
| --- | --- |
| [SKILL.md](SKILL.md) | Agent Skill 默认英文入口：插件开发工作流、`manifest.json` 规范、Lua 5.4 沙箱 v2 API、返回值约束与交付检查清单 |
| [SKILL.zh-CN.md](SKILL.zh-CN.md) | Agent Skill 简体中文版 |
| [references/lua-plugin-card-protocol.md](references/lua-plugin-card-protocol.md) | DD05 `0x25 SET_DASHBOARD` 卡片显示协议详解（默认英文版） |
| [references/lua-plugin-card-protocol.zh-CN.md](references/lua-plugin-card-protocol.zh-CN.md) | DD05 `0x25 SET_DASHBOARD` 卡片显示协议详解（简体中文版） |

## 快速使用

### 方式一：安装为 AI 助手 Skill

- **Codex / Claude Code**：直接告诉助手安装本仓库 Skill：
  > 安装这个 Skill：https://github.com/UlanziTechnology/joby-hub-card-skill
- **手动安装**：将本仓库克隆或复制到对应工具的 skills 目录（如 `~/.claude/skills/joby-hub-card-skill/` 或 `~/.codex/skills/joby-hub-card-skill/`）。
- **Cursor 或其他助手**：打开仓库，让助手先阅读 `SKILL.zh-CN.md`（或英文版 `SKILL.md`）和对应协议文档，再描述你想做的卡片插件。

### 方式二：在网页控制台一键复制 Skill

1. 打开 [JOBY Hub 网页控制台](https://vibebar.ulanzistudio.com/)，进入 **信息工作台**；
2. 点击 **添加卡片 → 自定义**，点击 **复制 Skill**，粘贴给任意 AI 助手并补充你的需求；
3. 按 AI 给出的命令打包 `.zip`，在 **管理插件** 中导入并点击 **试运行** 预览效果。
