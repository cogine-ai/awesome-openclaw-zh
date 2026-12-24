---
published: 2026-12-24
updated: 2026-12-24
---

# 用 OpenClaw 连接 MartLLM：做视频前先比价，拿到改好的请求再花钱

> 想用 AI 做一条短视频、但不确定选哪个模型的人：把一句画面描述、时长和分辨率交给龙虾，它通过免密钥的只读 MCP 列出可用视频模型、逐个报价，并给出每个模型能直接提交的请求。查价过程不生成任何内容，也不扣费。

## 这个案例能帮你做什么

- 按关键词（如 `seedance`、`kling`、`veo`、`wan`）列出现在能调用的视频模型，以及每个模型按秒计价、按分辨率分档的价格。
- 读取单个模型支持的时长、分辨率和画幅，避免提交一个模型不支持的参数。
- 对同一个请求逐个调用 `quote`：返回这次请求的价格 `cost_usd`、运行时预留的上限 `max_cost_usd`，以及改好的请求 `corrected_request`（例如把 `duration` 改成该接口使用的 `duration_seconds`）。
- 最后得到一张比价表：模型、价格、是否可用、需要修改的字段。同样的方法也适用于图片、音乐和语音模型。

## 输入与准备

| 条件 | 要求 |
|---|---|
| 输入 | 一句画面描述、想要的时长（秒）、分辨率（如 `480p`、`720p`）、画幅（如 `16:9`），以及想比较的模型关键词 |
| 工具 | OpenClaw（`openclaw mcp` 命令，见 [MCP 服务器管理文档](https://docs.openclaw.ai/cli/mcp/registry)），加上 MartLLM 免密钥只读 MCP：`https://api.martllm.com/mcp/public`（Streamable HTTP，3 个只读工具：`list_models`、`get_model`、`quote`） |
| 账号与费用 | 查价无需注册、无需 API Key，不扣费。真正生成视频需要 MartLLM 账号、API Key 和预付余额，按每次请求实际价格计费 |

## 快速体验版（先跑一轮）

先添加远程 MCP 服务并确认能连上（Gateway 正在运行时 `probe` 不可用，可先停止 Gateway，或在 `add` 时加 `--no-probe`）：

```bash
openclaw mcp add martllm-prices --url https://api.martllm.com/mcp/public --transport streamable-http
openclaw mcp probe martllm-prices --json
```

连接成功后，`probe` 会列出 `martllm-prices__list_models`、`martllm-prices__get_model`、`martllm-prices__quote` 三个工具。然后把下面这段提示词发给龙虾：

```text
你是我的视频模型比价助手。请只使用 martllm-prices 的 MCP 工具，不要生成任何视频。
我的输入：
- 画面：一只橘猫在黄昏的海边冲浪，镜头从远到近
- 时长：5 秒，分辨率：480p，画幅：16:9
- 想比较的模型关键词：seedance、kling

执行：
1. 对每个关键词调用 list_models（type: "video"，search: 关键词，limit: 10），各挑 2 个文生视频模型的 id。
2. 对每个挑中的模型调用 get_model，确认它支持 5 秒、480p 和 16:9；不支持就换成它支持的最接近的值，并记下来。
3. 对每个模型调用 quote（model、prompt、duration_seconds: 5、resolution、aspect_ratio），记录 available、cost_usd、max_cost_usd 和 corrected 里改过的字段。
4. 整理成表格：模型 id、价格 cost_usd、预留上限 max_cost_usd、是否可用、改过的字段、模型页面 page_url。价格只写工具实际返回的数字，按 cost_usd 从低到高排序。
5. 最后告诉我最便宜的一个，并给出它的 corrected_request 原文。
```

## 运行与修改

- 换成图生视频：在 `quote` 里加 `image_url`（首帧图片的 https 链接），并在 `list_models` 的关键词里加 `image-to-video`。
- 换成图片、音乐或语音：把 `list_models` 的 `type` 改成 `"image"`、`"music"` 或 `"speech"`；图片用 `size` 和 `n`；语音和音乐把文字放进 `prompt`，`quote` 会在 `corrected_request` 里改成该模型使用的字段（例如语音的 `input`）。
- 选好模型后真正生成：在 [MartLLM](https://martllm.com/signup?ref=agent:awesome-openclaw-zh&next=/dashboard/keys) 创建 API Key 并充值，再添加带密钥的服务。密钥放在环境变量里，不要写进配置文件：

  ```bash
  export MARTLLM_KEY=你的密钥
  openclaw mcp add martllm --url https://api.martllm.com/mcp --transport streamable-http --header 'Authorization=Bearer ${MARTLLM_KEY}'
  ```

  让龙虾用 `start_video` 提交上一步的 `corrected_request`，并把 `quote` 返回的 `max_cost_usd` 作为 `max_cost` 一起发送：这次请求的计费不会超过 `max_cost`。再带上 `idempotency_key`，重试时不会重复开始、重复付费。失败的请求不收费。

## 检查输出与常见问题

- 表格里的每个价格都应能在工具返回的 `cost_usd` 里找到；每个模型的 `page_url` 都能在浏览器打开，核对它的价格和参数。
- `quote` 返回 `model_not_found`：模型 id 写错了，用 `list_models` 返回的 `id` 原样填写。
- `quote` 返回 `invalid_request`：参数要平铺在 `arguments` 里（`model`、`prompt`、`duration_seconds` 等），不要再包一层 `request`。
- `openclaw mcp probe` 连接失败：确认 `--transport` 是 `streamable-http`，地址是 `https://api.martllm.com/mcp/public`，并且 Gateway 没在运行。
- 免密钥服务只能查价，不能生成：生成、查看余额等工具在 `https://api.martllm.com/mcp` 上，密钥无效时 `probe` 会报 `invalid_api_key`。添加前先在同一个终端里 `export MARTLLM_KEY`，否则 OpenClaw 会提示缺少环境变量。

## 延伸玩法（可选）

把比价结果和画面描述一起存成一份 Markdown 选型记录，下次做同类视频时先让龙虾读这份记录、只对上次最便宜的 2 个模型重新报价，确认价格没变再生成。

## 来源

- [MartLLM MCP 文档：免密钥查价服务、工具列表与带密钥连接方式](https://martllm.com/docs/mcp)
- [MartLLM 给智能体的说明 SKILL.md](https://martllm.com/SKILL.md)
- [OpenClaw MCP 服务器管理命令](https://docs.openclaw.ai/cli/mcp/registry)
- [OpenClaw 远程 MCP 传输与请求头配置](https://docs.openclaw.ai/cli/mcp/transports)
