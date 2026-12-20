# AtlasPad Agent Skills

[English](./README.md) | **简体中文**

[![License: MIT](https://img.shields.io/badge/License-MIT-ffdc4a.svg)](./LICENSE) [![官网](https://img.shields.io/badge/AtlasPad-atlaspad.ai-1f4d3a)](https://atlaspad.ai) [![Discord](https://img.shields.io/badge/Discord-加入社区-5865F2)](https://discord.gg/yRRkJKAUc)

**[AtlasPad](https://atlaspad.ai)**（放在 AI 旁边的 Live 草稿纸）的官方 Agent Skills 仓库。

本仓库由主仓通过 CI 自动单向同步，确保与最新 MCP Server 及 Canvas Composer 协议始终保持一致。

## 包含的 Skills

| Skill | 路径 | 作用 |
| --- | --- | --- |
| **`$atlas`** | [`skills/atlas/SKILL.md`](./skills/atlas/SKILL.md) | 打开或新建 AtlasPad 白板、将混乱长对话整理成结构化空间画布、锚定黄色决策评论钉并与人类编辑双向同步。 |
| **Canvas Composer 设计规范** | [`skills/canvas-composer/design.md`](./skills/canvas-composer/design.md) | **Bright Paper** 视觉编排指南——配色体系、字号阶梯、间距规范与原生组件路由原则。 |
| **Execute Flow** | [`skills/execute-flow/SKILL.md`](./skills/execute-flow/SKILL.md) | 发现、冻结（`flow_prepare`）并提交（`flow_submit`）可复用白板 Flow 步骤，带范围校验与冲突检测。 |

## 快速开始

一行命令在本地安装 AtlasPad（含本地引擎、MCP Server 与 `$atlas` Skill）：

```bash
npx -y atlaspad@latest setup
```

或直接将 `skills/` 下的任意目录复制到你的 Agent 客户端 Skills 目录（例如 `~/.codex/skills/`）。

## 相关链接

- **产品首页与在线演示**：[atlaspad.ai](https://atlaspad.ai)
- **模板市场 Marketplace**：[atlaspad.ai/marketplace](https://atlaspad.ai/marketplace)
- **社区与问题反馈**：[atlas-pad/community](https://github.com/atlas-pad/community)
- **Discord 实时社区**：[discord.gg/yRRkJKAUc](https://discord.gg/yRRkJKAUc)
