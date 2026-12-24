---
published: 2026-12-24
updated: 2026-12-24
---

# 用 OpenClaw 连接 PostTab MCP：免平台 API Key 一键预检并分发 11 个海外社媒平台

> 面向需要同步运营 X、LinkedIn、Reddit、Substack、Medium、Threads、Bluesky 等海外平台的开发者与创作者：把一份本地 Markdown 笔记或发布摘要交给 OpenClaw，通过本地优先的 PostTab MCP（`npx -y posttab-mcp`）先做全平台字数/规则预检，再按平台差异化改写并写入真实浏览器标签页草稿或直接发布，无需申请 X API、Substack API 或 Medium API。

## 这个案例能帮你做什么

- 用同一份素材一次性适配 **11 个海外社媒平台**：短贴支持 X、LinkedIn、Reddit、Substack Notes、Threads、Bluesky、Instagram、Facebook；长文支持 X Articles、LinkedIn Articles、Substack、Medium（保留 `canonicalUrl`）；本地短视频支持 YouTube Shorts、TikTok、Instagram、Facebook、X、LinkedIn（最高 2 GB）。
- 在发布前调用 `check_post_preflight` 自动检查字数上限、Thread 分段、首评（First Comment）和平台格式规则，避免发出去才发现被截断。
- 直接复用本机已登录的浏览器标签页完成预填与发布（支持 Chrome、Arc、Brave、Edge、Vivaldi、Dia），Cookie、草稿和本地台账（`~/.posttab/posttab.db`）保留在本机，支持随时传入 `mode: "draft"` 先在浏览器人工核对再点发布。

## 输入与准备

| 条件 | 要求 |
|---|---|
| 输入 | 一份本地 Markdown 笔记、版本更新说明，或一段要同步分发的主题文案（可选配图或本地视频路径） |
| 工具 | OpenClaw（支持 stdio MCP 与 Agent Skills）、Node.js `>= 22.13`、PostTab MCP（`npx -y posttab-mcp`）以及 PostTab 浏览器扩展（[Chrome Web Store](https://chromewebstore.google.com/detail/posttab/ojocbpdkpjdgldocigehjodijopkifba) 或 [官网独立多浏览器安装包](https://posttab.app/download)）；可选通过 `npx -y skills add posttab/posttab-mcp` 安装现成 Skill |
| 账号与费用 | 目标社媒平台需在本机浏览器中保持已登录状态。PostTab Free 档免登录、免绑卡，支持全部 11 平台无限量发布、预检与草稿预填（含 7 天本地发布历史）；如需全 11 平台数据回流（`get_post_metrics`）、5 平台原生排期（X/LinkedIn/Substack/YouTube/TikTok 的 `scheduleAt`，其余 6 平台为本地排期队列提醒）、X/LinkedIn/Reddit/Substack 社媒监听与评论回复，以及多 Brand Voice，需升级 Pro（$19/月、$159/年）或 Early Bird Lifetime（$79 一次性买断，14 天退款保障） |

## 快速体验版（先跑一轮）

先确认本机浏览器已安装 PostTab 扩展并登录目标平台，再向 OpenClaw 注册本地 stdio MCP（仅监听本机回环 `ws://127.0.0.1:19428`）：

```bash
openclaw mcp add posttab --command npx --args "-y,posttab-mcp"
npx -y skills add posttab/posttab-mcp
```

接入完成后，把下面这段提示词发给 OpenClaw（首次建议显式使用 `mode: "draft"` 在浏览器预览确认）：

```text
你是我的多平台内容分发助手，请只使用 posttab MCP 工具完成预检与草稿预填，不要跳过核对直接发布。
我的输入：
- 主题：我刚开源了一个本地 Markdown 整理脚本，支持自动提取 frontmatter 并生成目录
- 链接：https://example.com/markdown-toc

执行：
1. 先调用 list_platforms，确认浏览器扩展已连接，并列出当前已登录的平台。
2. 针对已登录的 X、LinkedIn、Bluesky，分别改写成符合各平台语气的版本（X 控制在 280 字符内，链接放到 firstComment；LinkedIn 分段清晰；Bluesky 简洁直接）。
3. 对改写后的多平台 variants 调用 check_post_preflight，确认没有字数超限或格式告警。
4. 调用 publish_post，显式传 mode: "draft"，把对应内容预填到各平台真实浏览器标签页中。
5. 汇总返回结果表格：平台、预检状态、草稿标签页状态、以及下一步需要我人工确认的事项。
```

## 运行与修改

- **长文跨平台同步**：如果有本地长文（如 `docs/release.md`），可改调 `publish_article` 同时预填到 Substack、Medium（传入 `canonicalUrl` 保护原站权重）与 X Articles，保持 `mode: "draft"` 检查排版后再发布。
- **确认流程稳定后切直接发布**：核对无误后，可将 `publish_post` / `publish_article` 的 `mode` 切换为 `"auto_publish"`；互动类工具（`draft_reply`、`draft_first_comment`、`quote_post`）默认保持 `"draft"` 预览模式，避免误发。
- **使用命令行快速检查**：除 MCP 外，也可直接运行 `npx posttab preflight` 或 `npx posttab ledger` 查看本地 SQLite 发布台账。

## 检查输出与常见问题

- **结果核对**：`list_platforms` 应返回 `extensionConnected: true` 及已登录平台列表；`publish_post` 返回的 `deliveries` 数组中每个平台应有明确状态（`draft_ready` 或 `published`）且 `warnings` 为空。
- **`EXTENSION_OFFLINE` 或未检测到已登录平台**：确认浏览器处于打开状态且 PostTab 扩展已启用；在对应平台网页刷新一次确认登录态有效后重试 `list_platforms`。
- **Node.js 版本报错**：`posttab-mcp` 要求 Node.js `>= 22.13`，运行 `node -v` 检查版本后再通过 `npx -y posttab-mcp` 启动。
- **排期能力差异**：X、LinkedIn、Substack、YouTube Shorts、TikTok 支持平台原生定时发布（`scheduleAt`）；Reddit、Medium、Threads、Bluesky、Instagram、Facebook 为本地队列提醒，需在到点时触发投递。

## 延伸玩法（可选）

结合仓库的 `git diff main..HEAD` 触发内置 Prompt `launch_from_git_diff`，每次发布新版本时自动把更新日志拆成 X 串文（Thread）+ LinkedIn 更新贴 + Substack Notes，先全部以 `mode: "draft"` 打开供人工审阅，再按节奏发布。

## 来源

- [PostTab MCP 开源分发仓库与 4 个内置 Skill（posttab/posttab-mcp）](https://github.com/posttab/posttab-mcp)
- [PostTab MCP 官方文档与 22 工具说明](https://posttab.app/mcp)
- [PostTab Agent Skills 源文档（SKILL.md）](https://posttab.app/SKILL.md)
- [OpenClaw MCP 服务器管理文档](https://docs.openclaw.ai/cli/mcp/registry)
