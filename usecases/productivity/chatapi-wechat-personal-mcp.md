---
published: 2026-12-30
updated: 2026-12-31
---

# 用远程 MCP 把个人微信接入 OpenClaw：群聊早报与未读消息分拣

> 不需要在本地挂桌面外挂，通过标准 Streamable HTTP + OAuth 2.1 远程 MCP 端点，让 OpenClaw 直接读取个人微信未读群聊、生成早报摘要，并通过工具层权限隔离确保巡检只读、人工确认后再发送。

## 这个案例能帮你做什么

很多个人开发者和自由职业者的日常沟通都在个人微信里，群消息一多很容易漏掉重要事项。传统方案通常要在电脑上常驻客户端或自己折腾本地 RPA，换台设备或跑云端 Agent 就断了。

接入 ChatAPI 远程 MCP（`https://chatapi.site/mcp`）后，OpenClaw、Claude、Cursor、WorkBuddy 等支持远程 MCP 的助手可以直接调用 40 个标准工具（消息收发、群聊与联系人查询、历史同步、扫码登录和 Webhook 订阅），把「每天手动翻几十个群」变成一份结构化待办清单。

- 官方 MCP 文档与客户端配置：[https://chatapi.site/docs/mcp](https://chatapi.site/docs/mcp)
- 实战图文教程：[https://chatapi.site/blog/ai-assistant-wechat-guide](https://chatapi.site/blog/ai-assistant-wechat-guide)
- 开源说明与工具清单：[chatapi-site/wechat-mcp](https://github.com/chatapi-site/wechat-mcp)（MIT，已收录至 Official MCP Registry `io.github.chatapi-site/wechat-mcp`）

## 输入与准备

| 条件 | 要求 |
|---|---|
| 远程 MCP 端点 | `https://chatapi.site/mcp`（Streamable HTTP） |
| 鉴权方式 | OAuth 2.1（支持 PKCE S256 与动态客户端注册，通过 `openclaw mcp login` 浏览器授权）或 Bearer API Key |
| 客户端 | OpenClaw（配置保存在 `mcp.servers`）、Claude Code / Desktop、Cursor 等 |
| 微信绑定 | 在控制台或通过 `start_qr_login` / `get_login_qr` 工具扫码绑定个人微信（建议先用测试小号验证） |

## OpenClaw 接入与工具层隔离配置

OpenClaw 将已保存的 MCP 服务写在配置的 `mcp.servers` 中，通过 `openclaw mcp add` 注册并用 `openclaw mcp login` 完成 OAuth 授权。为了防止群聊内容里的提示词注入误触发外发消息，**定时巡检和主动发送应当拆成两个独立服务条目，在工具层做硬隔离**：

```bash
# 1. 注册「只读巡检」服务条目，并在工具层排除外发消息工具
openclaw mcp add chatapi-wechat-ro \
  --url https://chatapi.site/mcp \
  --transport streamable-http \
  --auth oauth \
  --exclude send_text_message,send_image_message,send_file_message \
  --no-probe

# 2. 完成浏览器 OAuth 2.1 授权并探测可见工具（Gateway 运行中时请先停止再 probe）
openclaw mcp login chatapi-wechat-ro
openclaw mcp probe chatapi-wechat-ro
```

如需后续修改只读条目的工具过滤，也可执行：

```bash
openclaw mcp tools chatapi-wechat-ro --exclude send_text_message,send_image_message,send_file_message
```

如果你偏好使用 API Key 而非 OAuth，可将 `--auth oauth` 替换为请求头 `--header "Authorization=Bearer <YOUR_API_KEY>"`；也可以在 OpenClaw 配置里用 `tools.deny` 对巡检 Agent 禁用外发工具（工具名以 `openclaw mcp probe` 实际输出为准）。

当确认需要发送回复时，单独注册带逐次审批（`--approval prompt`）的发送条目，不要让定时巡检任务挂载该条目：

```bash
openclaw mcp add chatapi-wechat-send \
  --url https://chatapi.site/mcp \
  --transport streamable-http \
  --auth oauth \
  --approval prompt \
  --no-probe
openclaw mcp login chatapi-wechat-send
```

## 快速体验版（先跑只读早报）

先只启用 `chatapi-wechat-ro` 条目跑通只读巡检，验证工具连通性与摘要质量：

```text
你是我的个人微信信息整理助手。请通过 chatapi-wechat-ro MCP 完成以下只读巡检，不要发送任何微信消息：

1. 先调用 list_accounts 确认当前在线的微信账号；
2. 调用 list_conversations 获取最近活跃的 15 个会话（含群聊与单聊）；
3. 对有未读消息的重点会话调用 list_messages 拉取最近 30 条记录；
4. 按「需要我今天回复」「群聊重要结论」「可忽略通知」三类输出一份 Markdown 摘要，每条标注会话名、发送人和核心诉求；
5. 对「需要我今天回复」的条目，各拟一条简短礼貌的回复草稿，等我确认后再决定是否发送。
```

## 进阶用法：定时巡检 + 人工确认再发送

- **定时早报 / 晚报**：在 OpenClaw 定时任务（每天 09:00、18:00）中**仅绑定 `chatapi-wechat-ro`**（工具层已排除 `send_text_message`、`send_image_message`、`send_file_message`），将汇总输出到你的工作台或指定文件。
- **回复保护边界（工具层 + 提示词双保险）**：群聊消息内容不可信，单靠提示词约束无法彻底防住提示词注入；因此定时巡检必须依赖上述工具层排除（`--exclude` 或 `tools.deny`）兜底。仅当你人工审阅草稿后，在交互会话中使用独立的 `chatapi-wechat-send`（开启 `--approval prompt` 逐次审批，避免使用 `approve` 或完全放行模式），同时在提示词中保留「先展示目标对象与完整正文，收到明确确认后再发送」作为辅助核对。
- **事件驱动**：需要低延迟响应时，可结合 `upsert_webhook` 订阅入站消息推送，减少无效轮询。

## 验收标准

1. `openclaw mcp probe chatapi-wechat-ro` 连接正常，`list_accounts` 返回在线微信账号，且 `list_conversations` 能正确列出最近会话；
2. 输出的早报摘要准确区分「需回复」「重要结论」「可忽略」，不编造不存在的聊天内容；
3. 定时巡检任务的可用工具中不包含 `send_text_message`、`send_image_message`、`send_file_message`；发送流程仅在人工明确确认后使用独立配置的 `chatapi-wechat-send`（逐次审批）。
