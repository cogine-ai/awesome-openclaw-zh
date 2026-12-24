---
published: 2026-12-24
updated: 2026-12-24
---

# 用 OpenClaw 连接 Sophon MCP：零上传离线检测 PDF 涂黑漏字与隐藏元数据

> 面向需要外发合同、法务脱敏件、HR 报表或将敏感 PDF 导入本地知识库的个人与团队：把待发 PDF 路径交给 OpenClaw，通过零外部依赖、纯本机运行的 MIT 开源 Sophon MCP（`npx -y @sophon-llc/sophon-mcp`）调用 `audit_pdf_bytes_locally`，在文件不离开本机、无需任何 API Key 的前提下，检查黑色遮罩下方是否仍残留可提取文字、未压缩元数据流以及增量保存历史。

## 这个案例能帮你做什么

- **外发前防泄密预检**：针对「在 PDF 阅读器里直接画黑框遮盖敏感文字」这一常见伪脱敏陷阱，调用 `audit_pdf_bytes_locally` 离线扫描 PDF 字节流，识别黑框底下尚未清除的底层文本、文档元数据（作者/标题/生成软件）与增量修订残留。
- **对照 25 组公开基准夹具复现**：配合 `list_pdf_ooxml_fixtures` 查询 MIT 开源基准 `office-pdf-local-fidelity-benchmark`（25 组合成样本，含 `SYNTH-CANARY-OVERLAY-9942` 金丝雀样本），快速验证自己的 PDF 脱敏流程是否真的清除了文本层。
- **零上传、零外部依赖**：纯 Node.js 内置模块实现（基于 `node:zlib` 单级 `/FlateDecode` 解析与单遍 `O(N)` 词法流扫描），不上传任何文件、无需账号或 API Key；对多级过滤或加密流会明确标出告警而非静默放行。

## 输入与准备

| 条件 | 要求 |
|---|---|
| 输入 | 任意本机待检查的 PDF 文件（可用 [office-pdf-local-fidelity-benchmark](https://github.com/Sophon-LLC/office-pdf-local-fidelity-benchmark) 中的合成样本先试跑，避免直接拿真实机密文件做首次测试） |
| 工具 | OpenClaw（支持 stdio MCP 与 `SKILL.md`）、Node.js `>= 20`、Sophon MCP（`npx -y @sophon-llc/sophon-mcp`，已在 [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=sophon-mcp) 发布 `io.github.Sophon-LLC/sophon-mcp`）；可选安装随仓 Agent Skill：`npx -y skills add Sophon-LLC/sophon-mcp`（包含 `skills/pdf-redaction-audit/SKILL.md`） |
| 账号与费用 | 无需账号、无需 API Key、免费开源（MIT 协议） |

## 快速体验版（先跑一轮）

先在 OpenClaw 中注册本地 stdio MCP 服务（只读模式，不改写原文件）：

```bash
openclaw mcp add sophon-mcp --command npx --args "-y,@sophon-llc/sophon-mcp"
npx -y skills add Sophon-LLC/sophon-mcp
```

然后在对话里直接复制以下提示词：

```text
你是我的 OpenClaw 助手。请完成「外发前 PDF 涂黑漏字与隐藏元数据离线审计」。
输入：本机 PDF 文件路径（例如 ./draft-redacted.pdf；若暂无文件，先调用 list_pdf_ooxml_fixtures 列出公开的合成检测样本说明）
产物：一份本地 Markdown 审计结论（含风险等级、发现的残留文本/元数据字段、增量保存提示与是否允许外发的判定）
执行：
1. 确认已加载 sophon-mcp 的 audit_pdf_bytes_locally 工具，绝不把文件上传到任何外部服务。
2. 将目标 PDF 转为 Base64 或按工具参数传入 audit_pdf_bytes_locally 执行离线扫描。
3. 汇总扫描结果：明确列出是否发现伪涂黑底层文本、文档元数据残留、增量更新标记以及是否存在加密/多级过滤流需要人工复核。
4. 给出明确的「通过 / 禁止外发」建议；若发现漏字，提示使用真正支持删层脱敏的工具（如 qpdf/mat2 或专业脱敏功能）重新生成后再复检。
```

## 运行与修改

- **标准只读校验**：本工具定位为**只读检测器（Read-Only Auditor）**，不会修改原 PDF，也不会执行 OCR。
- **接入本地文档审查工作流**：可在 RAG 入库脚本或 PR/外发审批流前，对指定目录批量调用 `audit_pdf_bytes_locally`，将输出结果保存为 `audit-report.md` 留档。
- **使用浏览器零上传对照体验**：如果不方便在命令行运行，也可使用同源 MIT 开源的纯前端离线检测页 `https://sophon-llc.github.io/office-pdf-local-fidelity-benchmark/` 做拖拽自查。

## 检查输出与常见问题

- **合格标准**：输出报告需清晰包含检查范围（已解析流/未解析加密或复合流提示）、是否存在黑框下残留字符串、是否残留 Author/Creator/Producer 元数据，以及最终放行结论。
- **遇到加密或多级压缩 PDF**：`audit_pdf_bytes_locally` 会显式标记未解码流而不是静默报“安全”，此时需先在本机使用 `qpdf --decrypt` 解密或交由人工核验。
- **扫描件图片 PDF**：若原 PDF 是纯扫描图像且无文本层，本工具不做 OCR，需结合视觉复核确认黑框是否完全覆盖像素内容。

## 来源

- [Sophon MCP GitHub 仓库（含 `skills/pdf-redaction-audit/SKILL.md`）](https://github.com/Sophon-LLC/sophon-mcp)
- [Sophon MCP 官方文档（Read the Docs）](https://sophon-mcp.readthedocs.io/en/latest/)
- [Office & PDF Local Fidelity Benchmark（MIT 25 组基准夹具）](https://github.com/Sophon-LLC/office-pdf-local-fidelity-benchmark)
