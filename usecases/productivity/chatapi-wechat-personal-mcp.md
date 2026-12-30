---
published: 2026-12-30
updated: 2026-12-30
---

# 用远程 MCP 把个人微信接入 OpenClaw：群聊早报与未读消息分拣

> 不需要在本地挂桌面外挂，通过标准 Streamable HTTP + OAuth 2.1 远程 MCP 端点，让 OpenClaw 直接读取个人微信未读群聊、生成早报摘要，并在人工确认后回复指定联系人。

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
| 鉴权方式 | OAuth 2.1（支持 PKCE S256 与动态客户端注册，浏览器一键授权）或 Bearer API Key |
| 客户端 | OpenClaw（支持 Remote MCP / `openclaw mcp login`）、Claude Code / Desktop、Cursor 等 |
| 微信绑定 | 在控制台或通过 `start_qr_login` / `get_login_qr` 工具扫码绑定个人微信 |

## 客户端配置示例

```json
{
  "mcpServers": {
    "chatapi-wechat": {
      "type": "http",
      "url": "https://chatapi.site/mcp"
    }
  }
}
```

如果客户端使用 API Key 方式，可在请求头中传入 `Authorization: Bearer <YOUR_API_KEY>`。

## 快速体验版（先跑只读早报）

先从纯只读任务开始，验证工具连通性与信息提取质量，避免误发消息：

```text
你是我的个人微信信息整理助手。请通过 chatapi-wechat MCP 完成以下只读巡检，不要发送任何微信消息：

1. 先调用 list_accounts 确认当前在线的微信账号；
2. 调用 list_conversations 获取最近活跃的 15 个会话（含群聊与单聊）；
3. 对有未读消息的重点会话调用 list_messages 拉取最近 30 条记录；
4. 按「需要我今天回复」「群聊重要结论」「可忽略通知」三类输出一份 Markdown 摘要，每条标注会话名、发送人和核心诉求；
5. 对「需要我今天回复」的条目，各拟一条简短礼貌的回复草稿，等我确认后再决定是否发送。
```

## 进阶用法：定时巡检 + 人工确认再发送

- **定时早报 / 晚报**：在 OpenClaw 里配合定时任务（每天 09:00、18:00）自动跑上面的只读巡检，把汇总发到你的工作台或指定文件。
- **回复保护边界**：凡是调用 `send_text_message`、`send_image_message`、`send_file_message` 之前，在提示词中硬性规定「先展示目标对象与完整正文，收到我明确回复『确认发送』后再调用发送工具」。
- **事件驱动**：需要低延迟响应时，可结合 `upsert_webhook` 订阅入站消息推送，减少无效轮询。

## 验收标准

1. `list_accounts` 返回在线微信账号，且 `list_conversations` 能正确列出最近会话；
2. 输出的早报摘要准确区分「需回复」「重要结论」「可忽略」，不编造不存在的聊天内容；
3. 未经人工明确确认前，Agent 严格只读，不触发任何外发消息工具。
