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
> **截至 `2026-12-03` 的核查摘要（OpenKodo 与指定官方来源于 12/03 抽查；其他条目沿用原核查日期）**
> - 🆕 **AWS re:Invent 2026 重磅上新（12/01 发布）**：**Amazon Ergo** 开源权重 MoE 推理/编码模型上线 Bedrock（1.1T/55B、1M 上下文、Trainium3 `400+ tok/s`，Global 跨区推理按量 **`$1.00 / $3.00`**、缓存 **`$0.03`**，Standard / Flex / Batch 同价，权重同步开源至 Hugging Face）+ **Bedrock Gateway** 预算硬上限；**AWS Kiro** 永久免费 `50 credits/月` + 首升 Pro 赠当月剩余免费与 `500 trial credits`。另有 **TypingMind** BYOK 客户端买断优惠（官网 50% off / Cyber Week 码 `BLACKFRIDAY2026` 6 折约 `$79`）。
> - ⚫ **12/02 截止（归档）**：**Swarms Cloud** 兑换窗口为 `12/02 PT`；AppSumo 截止时间见下一条。
> - 🟡 **本周截止（12/03–12/07）**：**DeepAI** `BLACKFRIDAY` 30% off 至 `12/03 23:59Z`（北京 `12/04 07:59`）；**OpenDesign** 黑五至 `12/05 00:00`（北京，可见文案待核）；OpenAI Business 新工作区活动至 `12/07`。[CometAPI](https://www.cometapi.com/campaigns/black-friday/) 截止 `12/03 05:00 UTC`（北京 `13:00`），[LinkModel](https://www.linkmodel.ai/blog/deepseek-v4-1-flash-vs-glm-5-3-flash) 截止 `12/03 07:59 UTC`（北京 `15:59`）。
> - ⚠️ **OpenKodo（12/03 复核）**：较早 12/03 API 快照曾为 36 款；`02:44:52–02:44:54 UTC` 两次读取均为 **32 款**，`03:05:06Z` 再读仍为 32 款（14 chat + 18 video），随后官网 `/models`（`02:44:54–02:44:55 UTC`）为 **36 行**。官网有而 API 两次均无：`glm-5.2`、`MiniMax-M2.7`、`MiniMax-M2.7-highspeed`、`MiniMax-M3`；仅记录来源差异，不推断下线。Claude Fable 5.2 / Opus 5.5 / Sonnet 5.5 回归，GPT 三款降价；官网称共享池且无单模型额度上限（实际执行未测）。Max `$99/月` / `$1,250` 额度仅官网列出，API `plans` 未返回；13 家 Coding Plan 的现行评分与排序统一沿用 ai-subscription 指定提交 `85b6834d614f49a6f2f04a653f2a6b1f14e20b09` README 原表（主观评分，非官方评级；本库不自行重算）；API 14 个 chat 的 `credit_multiplier` 为 `1.2–4.3`；官方 JS bundle `index-DucM56XJ.js` 于 `03:05:05Z` 可见公式及缺值回退 `1.0`。上游提到的 MiniMax `1.0` 与本次 API 14 款数据分开；钱包是否套倍率待核。推导价不代表实际账单验证。API 与官网价格字段存在差异（见附录及 [12/03 changelog](./changelog.md#review-2026-12-03)）；OpenAI Business 新工作区优惠至 12/07、Fast mode 至 12/31；Gemini 4 Argon 12/15 起转按 Carbon 计费；腾讯云 Hy4 五折至 12/31；DigitalOcean HGX H100 12 个月预留 `$3.26/GPU/hour`；Deepgram Flux TTS 消费返赠 1:1、封顶 `$500` 至 12/31。只抽查上述来源，不代表全库复核。
> - **OpenCode Go（官网 12/03 03:05:04Z）**：当前显示 29 款，仅使用 Gemini 4 Argon 时 Go/Go Plus 月等价上限 `$15/$60`、5h 估算 `142/566`；`GLM-5.2`、`Kimi K2.7 Code` 不在当前目录。付费模型共享额度池（见 [Go 额度文档](https://opencode.ai/docs/console/go/#usage-limits)）。此前 32 款及 `$30/$120` 是 12/01 历史观察；官方文档所列 50% 优惠于 11/30 结束。详见 [本轮变更记录](./changelog.md#review-2026-12-03)。
> - ⚫ **12/01 – 12/02 02:00 已截止（勿再按旧价预算）**：**AppSumo**（北京 `12/02 02:00` 已收官）；**HiAPI** 官网已标「已结束」（12/01 `15:59` 北京，图像/视频/音频消费返利预计 12/03 到账）；**Magnific**（12/01 `08:00 CET`）；**ElevenLabs** 首月试用；**Higgsfield**（12/01 `00:00Z`）；**Google Gemini 4 Argon API** 已恢复 `$4/$20`。
> - 🟢 **12 月中下旬仍活跃**：Anthropic 免费全量重置（`12/10 14:00 PT` 前领取）、百度千帆双 12（`12/21`）、智谱 GLM-5.3-Flash 5 折（`12/24`）、CodingPass 早鸟（`12/25`）、GitHub Copilot 付费方案 Fusion 30% off & OpenAI Fast mode 按标准计费 & APIXO & 腾讯云 TokenHub 5 折 & SCNet MaaS（`12/31`）。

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
