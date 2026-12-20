# AtlasPad Skills

**English** | [简体中文](./README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-ffdc4a.svg)](./LICENSE) [![Homepage](https://img.shields.io/badge/AtlasPad-atlaspad.ai-1f4d3a)](https://atlaspad.ai) [![Discord](https://img.shields.io/badge/Discord-Join-5865F2)](https://discord.gg/yRRkJKAUc)

Official Agent Skills for **[AtlasPad](https://atlaspad.ai)** — *a scratchpad next to your AI*.

This repository is automatically mirrored from AtlasPad core so these skills always stay in sync with the latest MCP server and Canvas Composer protocol.

## Included Skills

| Skill | Path | What it teaches your agent |
| --- | --- | --- |
| **`$atlas`** | [`skills/atlas/SKILL.md`](./skills/atlas/SKILL.md) | Open or create a live AtlasPad whiteboard, synthesize linear chats into structured spatial boards, anchor yellow decision comments, and sync edits both ways. |
| **Canvas Composer Design** | [`skills/canvas-composer/design.md`](./skills/canvas-composer/design.md) | The **Bright Paper** visual composition guide — pigment families, typography ramp, spacing scale, widget routing, and layout rules for clean agent-authored boards. |
| **Execute Flow** | [`skills/execute-flow/SKILL.md`](./skills/execute-flow/SKILL.md) | Discover, freeze (`flow_prepare`), and submit (`flow_submit`) reusable board Flow steps with conflict checking and scoped writes. |

## Quick Start

Install AtlasPad locally (includes the local engine, MCP server, and `$atlas` skill):

```bash
npx -y atlaspad@latest setup
```

Or copy any skill folder under `skills/` into your agent client's skills directory (e.g. `~/.codex/skills/`).

## Links

- **Homepage & Live Demo**: [atlaspad.ai](https://atlaspad.ai)
- **Template Marketplace**: [atlaspad.ai/marketplace](https://atlaspad.ai/marketplace)
- **Community & Issues**: [atlas-pad/community](https://github.com/atlas-pad/community)
- **Discord**: [discord.gg/yRRkJKAUc](https://discord.gg/yRRkJKAUc)
