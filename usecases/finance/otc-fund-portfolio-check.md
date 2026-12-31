---
published: 2026-12-31
updated: 2026-12-31
---

# 中国场外基金只读持仓体检与 7 天惩罚费排雷

> 用 OpenClaw + 同花顺官方开源 `ThsFund-Skill` 自动盘点场外基金真实持仓、核查 `<7 天 1.5%` 短期赎回费雷区，并可选接入零依赖开源定投模板。

## 这个案例能帮你做什么

- 告别手动截屏喂给 AI：通过官方 CLI 直接以只读方式拉取真实场外基金持仓份额、收益与钱包余额。
- 自动拆解每只基金的持有天数与赎回费档位，在准备调仓或赎回前标出未满 7 天（`1.5%` 惩罚性赎回费）的份额，避免白白踩费率坑。
- 支持叠加同花顺钱包 0 折申购费通道与开源社区零依赖实盘规则模板（[`cp3hxc/daily-100-fund`](https://github.com/cp3hxc/daily-100-fund)），实现“只读体检先行 + 人工二次确认下单”的纪律化管理。

## 输入与准备

| 条件 | 要求 |
|---|---|
| 输入 | 你的自然语言体检需求（例如“查当前持仓结构、标出未满 7 天赎回份额与单赛道超仓提示”） |
| 工具 | [`Hithink-Tech-Org/ThsFund-Skill`](https://github.com/Hithink-Tech-Org/ThsFund-Skill)（内置 `SKILL.md` 与 `aijijin-sdk >= 0.3.0` Python CLI）；可选配合 [`cp3hxc/daily-100-fund`](https://github.com/cp3hxc/daily-100-fund) 跑零依赖本地演练与静态看板 |
| 账号与费用 | 只读持仓体检需同花顺爱基金账号扫码授权（本地 CLI 官方通道，不存明文密码）；仅查看演练策略与看板无需账号与 API Key |

## 快速体验版（先跑一轮）

```text
你是我的 OpenClaw 场外基金体检助手。请严格按「纯只读模式」执行，不要触发任何买入、赎回或撤单操作。
输入：调用已安装的 thsfund Skill 读取我的真实场外基金持仓与钱包余额。
产物：一份结构化的《场外基金持仓体检与赎回费排雷清单》。
执行：
1. 汇总当前总资产、各只基金持有金额、累计盈亏与当日盈亏。
2. 逐只检查持有天数与赎回费档位，高亮所有未满 7 天（1.5% 惩罚性赎回费）的份额。
3. 统计单只基金与单赛道占总持仓比例，标出超过 25% 的集中度风险。
4. 仅输出体检报告与核查项，明确不提交任何真实订单。
```

## 运行与修改

1. 安装官方 Skill（任选你的 Agent Skill 目录，例如 `~/.openclaw/skills/thsfund` 或 `~/.claude/skills/thsfund`）：

```bash
git clone https://github.com/Hithink-Tech-Org/ThsFund-Skill ~/.openclaw/skills/thsfund
```

2. 按仓库 `README.md` 完成 `aijijin-sdk` 安装与扫码授权后，在 OpenClaw 中直接发送上方「快速体验版」提示词即可获得只读体检报告。
3. 如希望叠加“每天 14:15 估值水位 + 盘中急拉防追高 + 静态 8 卡看板”的社区零依赖实盘参考，可先纯演练试跑（默认 `live_enabled: false`，不下单）：

```bash
git clone https://github.com/cp3hxc/daily-100-fund && cd daily-100-fund
python3 workflows/cli.py init
python3 workflows/cli.py run --dry-run
python3 workflows/cli.py serve --port 8230
```

## 检查输出与常见问题

- **可检查产物**：输出包含“总资产/持仓明细表 + `<7 天` 赎回费预警列表 + 赛道集中度统计”，且终端日志无任何 `subscribe` / `redeem` 写入调用。
- **授权过期**：若 CLI 返回未登录提示，重新执行一次扫码登录命令即可，切勿在提示词中明文粘贴账号密码。
- **写入安全边界**：任何真实申购、赎回或撤单动作均应保持人工二次确认与单笔金额上限护栏，遇到下单超时须先查单核对，严禁自动重试。

## 延伸玩法（可选）

- 搭配同花顺官方开源数据服务 [`Hithink-Tech-Org/Financial-API`](https://github.com/Hithink-Tech-Org/Financial-API) 拉取近 5 年指数 PE 分位与 60 日均线，将每周例行持仓体检升级为“估值水位 + 持仓穿透”双维度周报。

## 来源

- 官方开源 Skill：[Hithink-Tech-Org/ThsFund-Skill](https://github.com/Hithink-Tech-Org/ThsFund-Skill)
- 社区公开实盘参考：[cp3hxc/daily-100-fund](https://github.com/cp3hxc/daily-100-fund)
