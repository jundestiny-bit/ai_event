<div align="center">

# 🏷️ ai_event — AI 厂商定价、订阅与促销追踪库

**定时巡检并复核 AI 大模型厂商、Coding Plan 订阅、推理云及 API 聚合平台的真实定价、优惠窗口与避坑情报**

[![Last Updated](https://img.shields.io/badge/最后复核-2026--12--03-2563eb?style=for-the-badge)](./changelog.md#review-2026-12-03)
[![Update Cadence](https://img.shields.io/badge/更新机制-定时巡检-16a34a?style=for-the-badge)](#-定时更新与维护约定)
[![Window](https://img.shields.io/badge/当前窗口-12月初收尾%20%2F%20年底延续-dc2626?style=for-the-badge)](./AI_PRICING_MASTER.md#九黑五--网一活动时间线)
[![PRs Welcome](https://img.shields.io/badge/社区纠错-PRs%20Welcome-ea580c?style=for-the-badge)](https://github.com/jundestiny-bit/ai_event/pulls)

[📘 2026 总纲](./AI_PRICING_MASTER.md) · [📝 变更记录](./changelog.md) · [📋 OpenKodo 接口价目快照](./openkodo-models.md) · [🧭 活动时间线](./AI_PRICING_MASTER.md#九黑五--网一活动时间线) · [🛡️ 避坑与风控](./AI_PRICING_MASTER.md#十一风险与核实建议)

</div>

> [!IMPORTANT]
> **2026-12-03 核心速报**（详情见 [12/03 变更记录](./changelog.md#review-2026-12-03)）
> - 🔴 **本周紧迫截止**：**LinkModel**（`12/03 15:59` 北京）· **DeepAI** `BLACKFRIDAY` 30% off（`12/04 07:59` 北京）· **OpenDesign** 黑五（`12/05 00:00` 北京，可见文案待核）· **OpenAI Business** 新工作区活动（`12/07`）· **CometAPI**（`12/03 13:00` 北京）已到点。
> - 🆕 **AWS re:Invent 上新**：**Amazon Ergo** 开源权重 MoE 上线 Bedrock（1M 上下文、`400+ tok/s`，Global 按量 **`$1.00 / $3.00`**、缓存 **`$0.03`**）+ **Bedrock Gateway**；**AWS Kiro** 永久免费 `50 credits/月` + 首升 Pro 赠 `500 trial credits`；**TypingMind** BYOK 买断 50% off / `BLACKFRIDAY2026` 6 折。
> - ⚠️ **OpenKodo & OpenCode 变动**：OpenKodo 12/03 实测 API `32` 款（官网 `36` 行，含 `1.2–4.3×` 暗倍率；Claude 3 剑客回归、官网列 Max `$99`）；OpenCode Go 现显示 `29` 款、Gemini 4 Argon 月限额 `$15/$60`。
> - 🟢 **12 月中下旬仍活跃**：Anthropic 免费重置（`12/10 PT`）· 百度双 12（`12/21`）· 智谱 Flash 5 折（`12/24`）· CodingPass 早鸟（`12/25`）· Copilot Fusion 30% / OpenAI Fast mode / 腾讯云 Hy4 5 折 / Deepgram 返赠 / APIXO / SCNet MaaS（`12/31`）。

<details>
<summary><b>🔎 展开查看：12/03 接口核验技术细节 &amp; 已截止归档（OpenKodo / OpenCode / 已过期窗口）</b></summary>

- **OpenKodo（12/03 复核）**：较早 12/03 API 快照曾为 36 款；`02:44:52–02:44:54 UTC` 与 `03:05:06Z` 读取均为 **32 款**（14 chat + 18 video），官网 `/models` 为 **36 行**（官网有而 API 无：`glm-5.2`、`MiniMax-M2.7`、`MiniMax-M2.7-highspeed`、`MiniMax-M3`，仅记录差异不推断下线）。GPT 三款降价；官网称共享池且无单模型上限（实际执行未测）；Max `$99/月` / `$1,250` 额度仅官网列出、API `plans` 未返回；API 14 个 chat 的 `credit_multiplier` 为 `1.2–4.3`（官方 JS `index-DucM56XJ.js` 可见公式及缺值回退 `1.0`，钱包是否套倍率待核）。13 家 Coding Plan 现行评分沿用 `ai-subscription` 指定提交 `85b6834d614f49a6f2f04a653f2a6b1f14e20b09` 原表。
- **OpenCode Go（官网 12/03 03:05:04Z）**：当前 29 款，仅用 Gemini 4 Argon 时 Go/Go Plus 月等价上限 `$15/$60`、5h 估算 `142/566`；`GLM-5.2`、`Kimi K2.7 Code` 不在当前目录；付费模型共享额度池（[Go 额度文档](https://opencode.ai/docs/console/go/#usage-limits)）；50% 优惠已于 11/30 结束。
- **其余 12/03 核查**：Gemini 4 Argon `12/15` 起转按 Carbon 计费；DigitalOcean HGX H100 12 个月预留 `$3.26/GPU/hour`；Deepgram Flux TTS 消费返赠 1:1 封顶 `$500` 至 `12/31`。
- **已截止归档（勿再按旧价预算）**：**Swarms Cloud**（`12/02 PT`）；**AppSumo**（北京 `12/02 02:00`）；**HiAPI**（`12/01 15:59` 北京，返利预计 12/03 到账）；**Magnific**（`12/01 08:00 CET`）；**ElevenLabs** 首月试用；**Higgsfield**（`12/01 00:00Z`）；**Google Gemini 4 Argon API** 已恢复 `$4/$20`。

</details>

### 🔥 12 月优惠窗口 & 截止雷达

![12 月高性价比优惠窗口与截止雷达](./assets/deals-timeline.svg)

---

## 📂 文档索引

> 采用**固定文件名原地更新**，确保社区转发链接长期有效；历史快照可通过 Git Tag（如 `v2026.11.30`）回溯。

| 文档 | 最后复核 | 核心内容 |
| :--- | :---: | :--- |
| **[📘 AI_PRICING_MASTER.md](./AI_PRICING_MASTER.md)** | `2026-12-03（指定来源抽查及 OpenKodo 更新）` | **主总纲**：本轮变更入口 · **13 家订阅制 Coding Plan（5 维度 100 分制评分 + 10 秒决策树）** · 编程工具 · 大厂官方订阅 · 国内平台 · API 中转 · 推理云 / GPU / 语音 / 图像 · 免费额度 · 活动时间线 · 选型与风控 · 待核清单 · 历史变更 |
| **[📝 changelog.md](./changelog.md)** | `2026-12-03（来源核验与上游对照）` | **变更记录**：每期只登记真实发生变化的数据与口径修正，标注复核时间；最新状态以总纲为准 |
| **[📋 openkodo-models.md](./openkodo-models.md)** | `2026-12-03（目录与字段核查）` | **附录 A**：保留 12/01 的 37 款历史价格表，并记录 12/03 API 较早 36 款快照与 02:44Z 两次及 03:05:06Z 再读均为 32 款、官网 36 行及差异 |

### 🏆 13 家 Coding Plan 5 维度评分 & 价格象限

![13 家 Coding Plan 5 维度评分与价格象限](./assets/coding-plan-scores.svg)

---

## 🧭 按需求快速直达

| 你的需求 | 推荐入口 |
| :--- | :--- |
| **只看本期变了什么** | [changelog.md · 2026-12-03 复核](./changelog.md#review-2026-12-03)（带复核时间，只列真实变动） |
| **只想看结论 / 值不值得买** | [总纲 · 一、快速结论（TL;DR）](./AI_PRICING_MASTER.md#一快速结论tldr) + [10.5 选型结论](./AI_PRICING_MASTER.md#selection-summary-105) |
| **查 13 家 Coding Plan 评分与对比** | [总纲 · 二、订阅制 Coding Plan](./AI_PRICING_MASTER.md#二订阅制-coding-plan13-家) · [2.14 5 维度评分总表](./AI_PRICING_MASTER.md#214-订阅制横向推荐与-5-维度评分总表) · [10 秒决策树](./AI_PRICING_MASTER.md#101-横向选型订阅制) |
| **查某个官方 / 中转 / 国内平台价格** | [三、编程工具](./AI_PRICING_MASTER.md#三编程工具--国内-coding-plan) · [四、大厂官方](./AI_PRICING_MASTER.md#四大厂官方订阅与-api) · [五、国内平台](./AI_PRICING_MASTER.md#五国内大模型平台) · [六、API 中转](./AI_PRICING_MASTER.md#六api-中转--聚合平台) |
| **盯紧哪些活动今日 / 本周到期** | [总纲 · 9.1 今日截止与近期活跃窗口](./AI_PRICING_MASTER.md#91-今日截止与近期活跃窗口) |
| **年付前查平台有没有「缩水黑历史」** | [总纲 · 附录 B：历史变更记录](./AI_PRICING_MASTER.md#附录-b历史变更记录) |
| **查 OpenKodo 逐模型单价与 5h 上限** | [openkodo-models.md](./openkodo-models.md) |

### 💰 四档预算 × 全栈 AI 选型与避坑红线

![四档预算全栈 AI 选型与避坑红线](./assets/budget-matrix.svg)

---

## 🔄 定时更新与维护约定

- **增量高亮**：每期只在 [changelog.md](./changelog.md) 按复核时间追加**本轮真实发生变动**的平台，未变项目不刷屏；总纲「〇、本次变更」只保留指向入口。
- **状态标签统一**：全库统一使用 `🟢 进行中` / `🔴 今日截止` / `🟡 即将截止` / `⚫ 已结束` / `🔍 待核` / `✅ 已确认`，方便快速扫描窗口状态。
- **历史沉淀**：平台涨价、缩水、下架等历史变动统一追加至总纲「附录 B」，长归档区采用折叠区块（details），保持正文清爽可读。
- **口径严谨**：能抓到官方结构化数据以最新一轮为准；遇到 JS 空壳或访问受限保留旧值并标 `🔍 待核`，冲突口径集中记入「十二、待核清单」。
- **附表分离**：全量模型价目拆至 `openkodo-models.md` 等附表，总纲只保留决策级汇总表。
