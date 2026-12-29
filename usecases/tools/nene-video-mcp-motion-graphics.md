---
published: 2026-12-29
updated: 2026-12-29
---

# 用远程 MCP 在对话助手里快速规划 60fps 动效视频分镜

> 创作者与独立开发者可以用一段产品文案或功能清单，通过零鉴权远程 MCP 服务端直接生成结构化 60fps 动效视频分镜、预览图方案与可直接粘贴的客户端配置。

## 这个案例能帮你做什么

在发布新产品、更新文档或制作 15–30 秒演示短片时，传统方式往往要在对话工具与视频软件之间来回搬运脚本和分镜。接入 NENE Video 远程 MCP 后，可以在 Claude、Cursor 或兼容 Streamable HTTP MCP 的助手里直接完成分镜规划与动效预览草稿，减少重复整理提示词的时间。

- 官方配置指南与示例：[https://nene.video/can-claude-make-videos](https://nene.video/can-claude-make-videos)
- 开源连接器与说明：[tengbot/nene-video-mcp](https://github.com/tengbot/nene-video-mcp)（MIT）

## 输入与准备

| 条件 | 要求 |
|---|---|
| 输入 | 一段 2–3 句的产品简介（如核心功能、目标受众、期望时长 15s/30s、画幅 16:9 或 9:16） |
| 工具 | 支持 Streamable HTTP 的远程 MCP 客户端（Claude Code / Claude Desktop / Cursor / 兼容 MCP 的 OpenClaw 助手） |
| 账号与费用 | 远程 MCP 端点 `https://mcp.nene.video/mcp` 无需 API Key 即可试用握手与分镜能力；重度云端成片渲染按官网规则计费 |

## 快速体验版（先跑一轮）

```text
你是我的 OpenClaw 助手。请完成「15 秒产品发布动效视频分镜规划」。
输入：一款面向独立开发者的浏览器端 JSON 格式化工具，主打本地离线处理、零广告、一键对比差异。画幅 16:9，时长 15 秒，节奏轻快。
产物：按时间轴（0-3s / 3-8s / 8-12s / 12-15s）拆分的结构化分镜表、屏幕主文案、镜头动效描述和预览图提示词。
执行：
1. 读取输入信息，确认 MCP 端点 https://mcp.nene.video/mcp 可连接。
2. 按四段节奏生成分镜，确保每段文案不超过 12 个字。
3. 检查时间轴总时长是否等于 15 秒、画幅是否统一为 16:9，并输出可直接复制的 Markdown 分镜表。
```

## 运行与修改

在支持 `mcpServers` JSON 的客户端中加入远程端点配置：

```json
{
  "mcpServers": {
    "nene-video": {
      "url": "https://mcp.nene.video/mcp"
    }
  }
}
```

将「输入」中的产品名称、目标画幅（`16:9` / `9:16`）和时长（如 `15s` 或 `30s`）替换为自己的产品信息即可复用。

## 检查输出与常见问题

- **检查标准**：时间轴覆盖完整且无重叠、每段只突出一个视觉焦点、文案简短适合 60fps 动效阅读。
- **常见问题**：若客户端只支持 `stdio` 而不直接支持 `url` 远程 MCP，可参考开源仓库 [tengbot/claude-motion-mcp](https://github.com/tengbot/claude-motion-mcp) 使用本地 `stdio` 桥接。

## 延伸玩法（可选）

- 把更新日志（`CHANGELOG.md`）粘贴给助手，快速生成 20 秒版本更新短片分镜。
- 输出 `9:16` 竖屏分镜与前 3 秒钩子标题，用于短视频发布前的快速 A/B 脚本测试。

## 来源

- [NENE Video — Can Claude Make Videos](https://nene.video/can-claude-make-videos)
- [tengbot/nene-video-mcp](https://github.com/tengbot/nene-video-mcp)
