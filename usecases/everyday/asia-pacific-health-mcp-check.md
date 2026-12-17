---
published: 2026-12-17
updated: 2026-12-17
---

# 用 OpenClaw 连接 Health Vietnam：做亚太标准体质评估与医学指南查询

> 输入身高、体重、化验指标或常见健康问题，让龙虾通过免密钥的远程只读 MCP 服务，按 WHO 亚太阈值计算指标并附带多语言医学参考链接。

## 这个案例能帮你做什么

- 按 **WHO 西太区亚太人群标准**（超重 `BMI >= 23.0`、肥胖 `BMI >= 25.0`）计算 BMI、BMR 与 TDEE，避免直接套用欧美切点产生偏差。
- 在同一对话里调用多套公开临床计算器（如 `HbA1c` 换算平均血糖 `eAG`、`CKD-EPI 2021 eGFR`、血脂 `Friedewald LDL`、腰高比 `WHtR` 等共 37 个无状态计算器），获取公式版本、医学审校日期与适用限制。
- 查询中文或英/越等 8 种语言（`vi`、`en`、`zh`、`th`、`id`、`lo`、`km`、`my`）的循证健康科普词条，并直接给出可点击打开的原站参考页面链接。

## 输入与准备

| 条件 | 要求 |
|---|---|
| 输入 | 性别、年龄、身高(cm)、体重(kg)、日常活动系数，或需要换算的检验指标（如 HbA1c %）、想查询的健康主题关键词 |
| 工具 | OpenClaw，加上 [Health Vietnam Remote MCP](https://github.com/healthvietnam/healthvietnam.com/blob/main/mcp/README.md)（远程 Streamable HTTP MCP 服务，地址 `https://healthvietnam.com/mcp`，全库共 5 个只读工具） |
| 账号与费用 | 公开只读接口，**无需注册、无需 API Key、完全免费**（受常规限流保护）；不上传或持久化个人隐私档案 |

> **医学边界提醒：** 本服务返回的结果和指南链接仅供日常健康参考，不能替代执业医师的当面诊断或处方。若对话涉及胸痛、急性呼吸困难、突发偏瘫/口齿不清或血压 `>= 180/120 mmHg` 等危险信号，应第一时间就医或拨打当地急救电话。

## 快速体验版（先跑一轮）

先连接远程 MCP 服务（文档参见 `mcp/README.md`）：

```bash
openclaw mcp set health-vietnam '{"url":"https://healthvietnam.com/mcp","transport":"streamable-http"}'
openclaw mcp probe health-vietnam --json
```

连接成功后，把下面这段提示词发给龙虾：

```text
你是我的日常健康信息查询助手。请调用 health-vietnam 的 MCP 工具完成两件事：
我的输入：
- 性别：male，年龄：34，身高：172 cm，体重：70 kg，活动系数：1.375
- 查询语言：zh
- 想了解的主题：脂肪肝饮食与体重管理

执行：
1. 调用 calculate_health_metric（tool: "bmi"，lang: "zh"）计算 WHO 亚太标准 BMI、BMR 与 TDEE。
2. 调用 get_clinical_methodology（tool: "bmi"，lang: "zh"）核对公式来源与局限说明。
3. 调用 search_medical_guides（lang: "zh"）检索相关医学指导词条，只输出工具实际返回的 canonical URL。
4. 按“计算结果摘要 + 指标边界说明 + 参考指南链接 + 非诊疗声明”整理回复，不自行编造剂量或处方建议。
```

## 运行与修改

- 换成血糖或血脂指标解释：把 `tool` 改成 `"hba1c"`、`"lipid"` 或 `"egfr"`，并让龙虾补充调用 `get_clinical_methodology` 确认适用限制（如贫血对 HbA1c 的影响、甘油三酯 `>= 400 mg/dL` 时 Friedewald 公式不适用）。
- 跨语言陪伴家人查询：把 `lang` 切换为 `"vi"`、`"en"`、`"th"`、`"id"` 等 8 种受支持语言之一，方便为越南或东南亚亲友检索对应语种的科普页面。
- 直接网页隐私计算：无需通过 AI 时，也可在 [Health Vietnam Tools](https://healthvietnam.com/en/tools) 浏览器本地完成全部 41 项计算器与筛查。

## 检查输出与常见问题

- 回复里给出的每条知识链接都应来自工具返回的 `https://healthvietnam.com/...` 规范 URL，可直接在浏览器点开核对原始医学参考文献。
- 回复须清楚标注所采用的临床标准与局限范围（例如儿童、孕妇及慢性肾脏病患者不能直接沿用成人通用切点）。
- `openclaw mcp probe` 返回失败：检查 `transport` 是否设置为 `streamable-http`、URL 是否为 `https://healthvietnam.com/mcp`，并避免使用爬虫默认 User-Agent 触发防护策略。

## 延伸玩法（可选）

如果日常同时使用 Codex、Claude Code、Cursor 等 AI 客户端，还可搭配官方仓库中的 5 个开放规范 `SKILL.md` 技能包（涵盖医学检索、化验单解读、亚太营养膳食、孕产家庭健康与 8 语种导航），用一条命令即可完成装配：`npx skills add healthvietnam/healthvietnam.com`。

## 来源

- [Health Vietnam Remote MCP 配置说明与只读工具列表](https://github.com/healthvietnam/healthvietnam.com/blob/main/mcp/README.md)
- [Health Vietnam 41 项临床健康计算器与循证依据文档](https://github.com/healthvietnam/healthvietnam.com/blob/main/HEALTH-CALCULATORS.md)
- [Health Vietnam Agent Skills 规范目录](https://github.com/healthvietnam/healthvietnam.com/blob/main/skills/README.md)
