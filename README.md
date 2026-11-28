# 🏷️ ai_event — AI 厂商定价、订阅与促销追踪库

![Last Updated](https://img.shields.io/badge/最后复核-2026--11--29-blue)
![Update Cadence](https://img.shields.io/badge/更新机制-定时巡检-brightgreen)
![Black Friday / CM](https://img.shields.io/badge/促销窗口-黑五%20%2F%20网一-red)
![PRs Welcome](https://img.shields.io/badge/社区纠错-Issue%20%2F%20PR%20Welcome-orange)

定时扫描并复核各大 AI 模型厂商、Coding Plan 订阅、推理云及第三方聚合平台的**真实定价、优惠活动与避坑情报**。

> [!IMPORTANT]
> **近期最紧急窗口（2026-11-30 网一截止密集，就在明天）**
> - **大厂官方**：OpenAI ChatGPT Business 双倍用量（**11/30** 前注册，最后一天）；Copilot Fusion 模型费 **30% off**（**已延长至 12/31**）；Anthropic 免费全量额度重置（**12/10 14:00 PT** 前领取）。Google AI Pro 首年 `$99.99` **计划页已看不到、只剩标价 $19.99/月**，需看结算页。
> - **即将到期（11/30）**：Gemini 4 Argon 50% 返积分、Muapi、Autom、PoYo、SCNet、千帆券包、腾讯云活动 2、Atlas Seedance；HiAPI 延到 **12/01 15:59（北京）**。
> - **新增**：DeepAI 上线黑五，码 `BLACKFRIDAY` 全场 30% off（首月 Pro $6.99）。
> - **防踩坑提示**：OpenAI / Anthropic / xAI 均**无公开黑五优惠码**；但 DeepAI 的 `BLACKFRIDAY` 是官方活动，别一并当假码；APIXO「66% off」是对市场参考价而非自有常规价。

---

## 📂 文档索引

> 采用**固定文件名原地更新**，确保社区转发链接长期有效；历史快照可通过 Git Tag（如 `v2026.11.28`）回溯。

| 文档 | 最后复核 | 核心内容 |
| :--- | :---: | :--- |
| **[AI_PRICING_MASTER.md](./AI_PRICING_MASTER.md)** | `2026-11-29` | **主总纲**：本轮变更入口 · 9 家订阅制 Coding Plan · 编程工具 · 大厂官方订阅 · 国内平台 · API 中转 · 推理云 / GPU / 语音 / 图像 · 免费额度 · 黑五时间线 · 选型与风控 · 待核清单 · 历史变更 |
| **[changelog.md](./changelog.md)** | `2026-11-29` | **变更记录**：每期只登记真实发生变化的数据，标注复核时间；本页最新状态以总纲为准 |
| **[openkodo-models.md](./openkodo-models.md)** | `2026-11-29` | **附录 A**：OpenKodo 71 款全量模型价目表（32 聊天 / 33 视频 / 4 图像 / 2 嵌入），数据直取官方公开接口 |

---

## 🧭 按需求快速直达

| 你的需求 | 推荐入口 |
| :--- | :--- |
| **只看本期变了什么** | [changelog.md](./changelog.md)（带复核时间，只列真实变动） |
| **只想看结论 / 值不值得买** | [总纲 · 一、快速结论](./AI_PRICING_MASTER.md#一快速结论tldr) + [十、按预算 / 用途选型](./AI_PRICING_MASTER.md#十按预算--用途选型) |
| **查某个平台具体价格与额度** | [总纲 · 第二至七节](./AI_PRICING_MASTER.md#二订阅制-coding-plan9-家) |
| **盯紧哪些活动马上过期** | [总纲 · 九、黑五 / 网一活动时间线](./AI_PRICING_MASTER.md#九黑五--网一活动时间线) |
| **年付前查平台有没有「缩水黑历史」** | [总纲 · 附录 B：历史变更记录](./AI_PRICING_MASTER.md#附录-b历史变更记录) |
| **查 OpenKodo 逐模型单价与 5h 上限** | [openkodo-models.md](./openkodo-models.md) |

---

## 🔄 定时更新与维护约定

- **增量高亮**：每期只在 [changelog.md](./changelog.md) 按复核时间追加**本轮真实发生变动**的平台，没变的不刷屏；总纲「〇、本次变更」只保留指向入口。
- **分节复核**：各节标题后标注 `复核 YYYY-MM-DD`，改动哪节同步更新对应日期。
- **历史沉淀**：平台涨价、缩水、下架等历史变动统一追加至「附录 B」，不堆积在正文里。
- **口径严谨**：能抓到官方结构化数据以最新一轮为准；遇到 JS 空壳保留旧值并标「待核」，冲突口径记入「十二、待核清单」。
- **附表分离**：全量模型价目拆至 `openkodo-models.md` 等附表，总纲只保留决策级汇总表。