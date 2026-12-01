<div align="center">

# 🏷️ ai_event — AI 厂商定价、订阅与促销追踪库

**定时巡检并复核 AI 大模型厂商、Coding Plan 订阅、推理云及 API 聚合平台的真实定价、优惠窗口与避坑情报**

[![Last Updated](https://img.shields.io/badge/最后复核-2026--12--01-2563eb?style=for-the-badge)](./changelog.md#2026-12-01-复核)
[![Update Cadence](https://img.shields.io/badge/更新机制-定时巡检-16a34a?style=for-the-badge)](#-定时更新与维护约定)
[![Window](https://img.shields.io/badge/当前窗口-网一收官%20%2F%2012月延续-dc2626?style=for-the-badge)](./AI_PRICING_MASTER.md#九黑五--网一活动时间线)
[![PRs Welcome](https://img.shields.io/badge/社区纠错-PRs%20Welcome-ea580c?style=for-the-badge)](https://github.com/jundestiny-bit/ai_event/pulls)

[📘 2026 总纲](./AI_PRICING_MASTER.md) · [📝 变更记录](./changelog.md) · [📋 OpenKodo 68 款价目](./openkodo-models.md) · [🧭 活动时间线](./AI_PRICING_MASTER.md#九黑五--网一活动时间线) · [🛡️ 避坑与风控](./AI_PRICING_MASTER.md#十一风险与核实建议)

</div>

> [!IMPORTANT]
> **当前窗口速报（`2026-12-01` 网一后首日，多批活动已切换或今日最后截止）**
> - 🔴 **今日最后几小时（12/01）**：**HiAPI**（**15:59 北京**，充值加赠 + 消费返还仅图像/视频/音频、封顶 `$100`）；**Magnific**（**08:00 CET**，年付 up to 62%）；**AppSumo**（**12:00 CT**，10% off / Plus 19%）；**ElevenLabs** 首月试用价（Starter `$1` / Creator `$11`）。
> - 🟢 **12 月仍活跃重点**：**LinkModel**（至 12/02 PST）；**Swarms Cloud** 兑换（至 12/02 PT，免费 token 日已止）；**CometAPI**（至 12/03 05:00 UTC）；**DeepAI** 官方码 `BLACKFRIDAY` 30% off（至 12/03 23:59Z / 北京 12/04 07:59）；**OpenDesign** 黑五（HTML 常量 12/05 00:00 北京，可见文案待核）；**Anthropic** 免费全量重置（12/10 14:00 PT 前领取）；**GitHub Copilot** 付费方案 Fusion 模型费 30% off（至 12/31）；**OpenAI** 已有/新工作区 Fast mode 按标准计费（至 12/31）；国内百度双 12（12/21）、智谱 GLM-5.3-Flash 5 折（12/24）、腾讯云 TokenHub 按量 5 折 & SCNet MaaS（12/31）。
> - ⚫ **11/30 已截止（切勿按旧价预算）**：**Google Gemini 4 Argon API `$2/$10` + 50% 返积分已于 11/30 结束，12/01 起恢复 `$4/$20`**；ChatGPT Business 2× 每周加量新建窗口（已建符合条件工作区仍享加量至 12/31）；Muapi、Autom、PoYo、SCNet 客户端不限量、百度千帆闲时 2 折、腾讯云 Token Plan 活动 1/4/5、Atlas Seedance 2.5 Flash 35% off、Fireworks Muse Glimmer 训练免费、InVideo、Higgsfield。
> - 🛡️ **最新口径纠偏（PR #1–#3 + 12/01 接口实测）**：Cursor 11/30 统一更名为 **Grok Build**（12/07 起 `@Cursor` → `@Build`）；Amazon Q Developer 并非整体停售，IDE 插件与 GitHub App 各自有停用日期（10.3 首选已调为 Cline / Kiro）；Microsoft for Startups 明确区分可获上限 `$150K` 与历史累计门槛 `$350K`；**OpenKodo** Pro 并发接口已同步为 `40`（与官网一致），且新账号不再赠送体验金。

---

## 📂 文档索引

> 采用**固定文件名原地更新**，确保社区转发链接长期有效；历史快照可通过 Git Tag（如 `v2026.11.30`）回溯。

| 文档 | 最后复核 | 核心内容 |
| :--- | :---: | :--- |
| **[📘 AI_PRICING_MASTER.md](./AI_PRICING_MASTER.md)** | `2026-12-01` | **主总纲**：本轮变更入口 · 9 家订阅制 Coding Plan · 编程工具 · 大厂官方订阅 · 国内平台 · API 中转 · 推理云 / GPU / 语音 / 图像 · 免费额度 · 活动时间线 · 选型与风控 · 待核清单 · 历史变更 |
| **[📝 changelog.md](./changelog.md)** | `2026-12-01` | **变更记录**：每期只登记真实发生变化的数据与口径修正，标注复核时间；最新状态以总纲为准 |
| **[📋 openkodo-models.md](./openkodo-models.md)** | `2026-12-01` | **附录 A**：OpenKodo 68 款全量模型价目表（29 聊天 / 33 视频 / 4 图像 / 2 嵌入），直取公开接口 `api/public/plans` |

---

## 🧭 按需求快速直达

| 你的需求 | 推荐入口 |
| :--- | :--- |
| **只看本期变了什么** | [changelog.md · 2026-12-01 复核](./changelog.md#2026-12-01-复核)（带复核时间，只列真实变动） |
| **只想看结论 / 值不值得买** | [总纲 · 一、快速结论（TL;DR）](./AI_PRICING_MASTER.md#一快速结论tldr) + [10.5 选型结论](./AI_PRICING_MASTER.md#105-选型结论--一句话判断1201) |
| **查 9 家 Coding Plan 横向对比** | [总纲 · 二、订阅制 Coding Plan](./AI_PRICING_MASTER.md#二订阅制-coding-plan9-家) · [2.10 横向推荐总表](./AI_PRICING_MASTER.md#210-订阅制横向推荐总表) |
| **查某个官方 / 中转 / 国内平台价格** | [三、编程工具](./AI_PRICING_MASTER.md#三编程工具--国内-coding-plan) · [四、大厂官方](./AI_PRICING_MASTER.md#四大厂官方订阅与-api) · [五、国内平台](./AI_PRICING_MASTER.md#五国内大模型平台) · [六、API 中转](./AI_PRICING_MASTER.md#六api-中转--聚合平台) |
| **盯紧哪些活动今日 / 本周到期** | [总纲 · 9.1 今日截止与近期活跃窗口](./AI_PRICING_MASTER.md#91-今日截止与近期活跃窗口) |
| **年付前查平台有没有「缩水黑历史」** | [总纲 · 附录 B：历史变更记录](./AI_PRICING_MASTER.md#附录-b历史变更记录) |
| **查 OpenKodo 逐模型单价与 5h 上限** | [openkodo-models.md](./openkodo-models.md) |

---

## 🔄 定时更新与维护约定

- **增量高亮**：每期只在 [changelog.md](./changelog.md) 按复核时间追加**本轮真实发生变动**的平台，未变项目不刷屏；总纲「〇、本次变更」只保留指向入口。
- **状态标签统一**：全库统一使用 `🟢 进行中` / `🔴 今日截止` / `🟡 即将截止` / `⚫ 已结束` / `🔍 待核` / `✅ 已确认`，方便快速扫描窗口状态。
- **历史沉淀**：平台涨价、缩水、下架等历史变动统一追加至总纲「附录 B」，长归档区采用折叠区块（details），保持正文清爽可读。
- **口径严谨**：能抓到官方结构化数据以最新一轮为准；遇到 JS 空壳或访问受限保留旧值并标 `🔍 待核`，冲突口径集中记入「十二、待核清单」。
- **附表分离**：全量模型价目拆至 `openkodo-models.md` 等附表，总纲只保留决策级汇总表。
