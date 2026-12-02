<div align="center">

# 🏷️ ai_event — AI 厂商定价、订阅与促销追踪库

**定时巡检并复核 AI 大模型厂商、Coding Plan 订阅、推理云及 API 聚合平台的真实定价、优惠窗口与避坑情报**

[![Last Updated](https://img.shields.io/badge/最后复核-2026--12--02-2563eb?style=for-the-badge)](./changelog.md#2026-12-02-复核)
[![Update Cadence](https://img.shields.io/badge/更新机制-定时巡检-16a34a?style=for-the-badge)](#-定时更新与维护约定)
[![Window](https://img.shields.io/badge/当前窗口-12月初收尾%20%2F%20年底延续-dc2626?style=for-the-badge)](./AI_PRICING_MASTER.md#九黑五--网一活动时间线)
[![PRs Welcome](https://img.shields.io/badge/社区纠错-PRs%20Welcome-ea580c?style=for-the-badge)](https://github.com/jundestiny-bit/ai_event/pulls)

[📘 2026 总纲](./AI_PRICING_MASTER.md) · [📝 变更记录](./changelog.md) · [📋 OpenKodo 37 款价目](./openkodo-models.md) · [🧭 活动时间线](./AI_PRICING_MASTER.md#九黑五--网一活动时间线) · [🛡️ 避坑与风控](./AI_PRICING_MASTER.md#十一风险与核实建议)

</div>

> [!IMPORTANT]
> **当前窗口速报（`2026-12-02` 午后实时复核）**
> - 🆕 **AWS re:Invent 2026 重磅上新（12/01 发布）**：**Amazon Ergo** 开源权重 MoE 推理/编码模型上线 Bedrock（1.1T/55B、1M 上下文、Trainium3 `400+ tok/s`，按量 **`$1.00 / $3.00`**、缓存 **`$0.03`**，权重同步开源至 Hugging Face）+ **Bedrock Gateway** 预算硬上限；**AWS Kiro** 永久免费 `50 credits/月` + 首升 Pro 赠当月剩余免费与 `500 trial credits`。另有 **TypingMind** BYOK 客户端买断优惠（官网 50% off / Cyber Week 码 `BLACKFRIDAY2026` 6 折约 `$79`）。
> - 🔴 **今日截止（12/02）**：**LinkModel**（**`12/02 23:59 PST`**，8 款模型降价 + Build Fund）；**Swarms Cloud** 兑换（**`12/02 PT`**，`SWARMSFLASH` `$15+$5`，免费 token 日已止）。
> - 🟡 **明日及本周截止（12/03–12/07）**：**CometAPI**（12/03 `05:00 UTC`）；**DeepAI** 官方码 `BLACKFRIDAY` 30% off（12/03 `23:59Z` / 北京 12/04 `07:59`）；**OpenDesign** 黑五（HTML 常量 `12/05 00:00` 北京，可见文案待核）；**Claude** 新购额外用量点数自 `12/07` 起通常 12 个月后到期；**Grok Build**（原 Cursor）`12/07` 起集成提及改用 `@Build`。
> - ⚠️ **重大平台变动（12/02 接口实测）**：**OpenKodo 在售目录由 68 款大幅精简至 37 款**（19 聊天 + 18 视频，图像 4 款与嵌入 2 款全清零；下架全部 Qwen/Kimi、`deepseek-v4.1-flash-economy`、`MiniMax-M3.1-Flash` 及 15 款视频模型）；`glm-5.3-flashx` 上调至 `0.3944 / 1.3803`。另已同步 PR #5（Wafer Serverless 公开价、Vercel Token Pass `$30` 含 `$150`、Cloudflare 日志/Logpush 边界、阿里 `qwen4-max-preview` 旧 ID 自动路由正式版）。
> - ⚫ **12/01 – 12/02 02:00 已截止（勿再按旧价预算）**：**AppSumo**（北京 `12/02 02:00` 已收官）；**HiAPI** 官网已标「已结束」（12/01 `15:59` 北京，图像/视频/音频消费返利预计 12/03 到账）；**Magnific**（12/01 `08:00 CET`）；**ElevenLabs** 首月试用；**Higgsfield**（12/01 `00:00Z`）；**Google Gemini 4 Argon API** 已恢复 `$4/$20`。
> - 🟢 **12 月中下旬仍活跃**：Anthropic 免费全量重置（`12/10 14:00 PT` 前领取）、百度千帆双 12（`12/21`）、智谱 GLM-5.3-Flash 5 折（`12/24`）、CodingPass 早鸟（`12/25`）、GitHub Copilot 付费方案 Fusion 30% off & OpenAI Fast mode 按标准计费 & APIXO & 腾讯云 TokenHub 5 折 & SCNet MaaS（`12/31`）。

---

## 📂 文档索引

> 采用**固定文件名原地更新**，确保社区转发链接长期有效；历史快照可通过 Git Tag（如 `v2026.11.30`）回溯。

| 文档 | 最后复核 | 核心内容 |
| :--- | :---: | :--- |
| **[📘 AI_PRICING_MASTER.md](./AI_PRICING_MASTER.md)** | `2026-12-02` | **主总纲**：本轮变更入口 · **13 家订阅制 Coding Plan（5 维度 100 分制评分 + 10 秒决策树）** · 编程工具 · 大厂官方订阅 · 国内平台 · API 中转 · 推理云 / GPU / 语音 / 图像 · 免费额度 · 活动时间线 · 选型与风控 · 待核清单 · 历史变更 |
| **[📝 changelog.md](./changelog.md)** | `2026-12-02` | **变更记录**：每期只登记真实发生变化的数据与口径修正，标注复核时间；最新状态以总纲为准 |
| **[📋 openkodo-models.md](./openkodo-models.md)** | `2026-12-02` | **附录 A**：OpenKodo **37 款**全量模型价目表（19 聊天 / 18 视频，图像与嵌入已于 12/01 清零），直取公开接口 `api/public/plans` |

---

## 🧭 按需求快速直达

| 你的需求 | 推荐入口 |
| :--- | :--- |
| **只看本期变了什么** | [changelog.md · 2026-12-02 复核](./changelog.md#2026-12-02-复核)（带复核时间，只列真实变动） |
| **只想看结论 / 值不值得买** | [总纲 · 一、快速结论（TL;DR）](./AI_PRICING_MASTER.md#一快速结论tldr) + [10.5 选型结论](./AI_PRICING_MASTER.md#105-选型结论--一句话判断1202) |
| **查 13 家 Coding Plan 评分与对比** | [总纲 · 二、订阅制 Coding Plan](./AI_PRICING_MASTER.md#二订阅制-coding-plan13-家) · [2.14 5 维度评分总表](./AI_PRICING_MASTER.md#214-订阅制横向推荐与-5-维度评分总表) · [10 秒决策树](./AI_PRICING_MASTER.md#101-横向选型订阅制) |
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
