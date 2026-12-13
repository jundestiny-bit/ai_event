<div align="center">

# 🏷️ ai_event — AI 厂商定价、订阅与促销追踪库

**定时巡检并复核 AI 大模型厂商、Coding Plan 订阅、推理云及 API 聚合平台的真实定价、优惠窗口与避坑情报**

[![Last Updated](https://img.shields.io/badge/数据复核-2026--12--13-2563eb?style=for-the-badge)](./changelog.md#review-2026-12-13)
[![Update Cadence](https://img.shields.io/badge/更新机制-定时巡检-16a34a?style=for-the-badge)](#-定时更新与维护约定)
[![Window](https://img.shields.io/badge/当前窗口-双12%20%2F%20年底延续-dc2626?style=for-the-badge)](./AI_PRICING_MASTER.md#九黑五--网一活动时间线)
[![PRs Welcome](https://img.shields.io/badge/社区纠错-PRs%20Welcome-ea580c?style=for-the-badge)](https://github.com/jundestiny-bit/ai_event/pulls)

[📘 2026 总纲](./AI_PRICING_MASTER.md) · [📝 变更记录](./changelog.md) · [📋 OpenKodo 价目快照](./openkodo-models.md) · [🧭 活动时间线](./AI_PRICING_MASTER.md#九黑五--网一活动时间线) · [🛡️ 避坑与风控](./AI_PRICING_MASTER.md#十一风险与核实建议)

</div>

> [!IMPORTANT]
> **2026-12-13 晚间复核**（详情见 [12/13 变更记录](./changelog.md#review-2026-12-13)）
> - 🆕 **全网新活动补充**：**Anthropic Claude Security** 企业促销至 `12/31`（连续 2 月每月最高 `$25K`）；**Google AI** 高校学生 1 年免费（美区 Pro / 海外 Plus，申领至 `12/31`）及 AI Studio 月度额度；**ElevenLabs** 首月试用（Starter `$1` / Creator `$11`）在售；**Runway** 合作码 `MORNINGBREW` 首月 75 折（至 `12/31`）；**Cuddler** Kling 4.0 Flash 首发半价至 `12/20 07:59`。
> - 🆕 **网关与免费额度**：OpenKodo GPT-6.3 Astra 首发半价 **$4 / $20**（每百万输入 / 输出 tokens），[Max / Ultra 可锁价](./openkodo-models.md)，Ultra **$500/月**，Go 能否使用 Astra 仍待核；新增 Zro 和 dl.new 免费入口。[Gemini 4 缓存写入](https://aistudio.google.com/docs/caching#gemini-4-caching-pricing-changes)自 `2027/01/12` 起按基础输入价 `1.25×` 计费，仅限实际写入的合格输入。
> - ✅ **待核集中解除**：智谱 **GLM-5.4** 国内 API 确认 `¥8 / ¥28 / ¥2`；**Grok X Subscription** 确认 5 档（`$0/$8/$30/$100/$200`）；**Groq** `12/14` 起免费层大幅收紧至 `10 RPM / 100 RPD / 8K TPM / 200K TPD`。
> - 🌍 **海外 Coding Plan（暂无 S 级）**：`OpenCode Go (85, 30款)` > `Ollama (82)` = `Atlas (82)` = `Kilo (82)` > `Synthetic (80)` > `OpenDesign (78, B)` > `NanoGPT (76, B)` > `CodingPass (73, B · 扩容至 15/22/28 款)` > `CommandCode (63, C)`；**OpenKodo（公开目录 `38` 款 / 接口快照 `46` 款 · 🚫 不推荐）** 历史实测出现 **`4.96×–10.00×` 阴阳账单**。
> - 🇨🇳 **国内 9 家独立体系（含 IDE 配套加分）**：`智谱 GLM (85)` > `阿里云百炼 (84)` = `小米 MiMo (84)` > `腾讯云 (79)` = `阶跃 Step (79)` > `Kimi Code (78)` > `火山方舟 (77)` > `MiniMax (75)` > `百度千帆 (70)`。
> - ⏰ **近期关键节点**：⚫ **`12/13` 已过窗口** Qoder M4（00:00）/ CommandCode `subq-savant-1.4:free`（08:00）/ EvoLink（13:00）· 🔴 **`12/13`** SubQ Savant 1.4 直连 · 🟡 **`12/14`** Groq 免费层收紧 & Copilot 下线 6 模型 · 🟡 **`12/15`** 腾讯云折抵(12:00) / Argon 转 Carbon / Perplexity / CommandCode、Vercel Ember 1.1 / OpenKodo Astra 半价 / 硅基 Xing4.1 / OpenAI 自助微调关闭 · `12/20` Cuddler 可灵首发价 · `12/21` 千帆 & 火山 M4 AFP · `12/24` 智谱 Flash · `12/25` CodingPass · `12/31` Claude Security / Google 学生 / Runway / Copilot / Hy4 / SCNet。

<details>
<summary><b>🔎 展开查看：12/05 补充核验、12/03 技术细节 &amp; 已截止归档</b></summary>

- **12/05 补充与全网增量**：Google Cloud Agent Platform Deferred 按 Standard 5 折但强制保存交互状态 7 天（不支持 ZDR）；OpenDesign 旗舰扩至 `22` 款；OpenCode Go 实采 `31` 款（新增 `GLM-5.4` / `MiniMax M4`，`Kimi K3.1 Pro` 调至 `$60/$120`）；CodingPass `24` 款（`DS 1017` Plus 5h 翻倍至 `17,700`）；Atlas Cloud `qwen3.8-max` 上调 `3.96/11.88`；避坑新增 **Wilco / OpusClaude** 转售代理预警（不进 13 家评分）。
- **OpenKodo 12/03 历史技术细节**：`00:13Z` 接口曾 36 款、`02:44Z/03:05Z` 32 款 vs 官网 `/models` 36 行（多 `glm-5.2` 与 3 款 `MiniMax`）；JS `index-DucM56XJ.js` 可见 `round(基准 × credit_multiplier)` 公式。
- **已截止归档（勿再按旧价预算）**：OpenDesign 黑五（`12/05 00:00`）；DeepAI `BLACKFRIDAY`（`12/04 07:59`）；LinkModel（`12/03 15:59`）；CometAPI（`12/03 13:00`）；Swarms Cloud（`12/02 PT`）；AppSumo（`12/02 02:00`）；HiAPI / Magnific / ElevenLabs / Higgsfield；Google Gemini 4 Argon API 恢复 `$4/$20`。

</details>

### 🔥 12 月优惠窗口 & 截止雷达

![12 月高性价比优惠窗口与截止雷达](./assets/deals-timeline.svg)

---

## 📂 文档索引

> 采用**固定文件名原地更新**，确保社区转发链接长期有效；历史快照可通过 Git Tag（如 `v2026.11.30`）回溯。

| 文档 | 最后复核 | 核心内容 |
| :--- | :---: | :--- |
| **[📘 AI_PRICING_MASTER.md](./AI_PRICING_MASTER.md)** | `2026-12-13（晚间复核 + 新活动）` | **主总纲**：本轮变更入口 · **12 家在售 + 2 家停售/避坑 Coding Plan（6 维重评 + 10 秒决策树）** · 编程工具 · 大厂官方订阅 · 国内平台 · API 中转 · 推理云 / GPU / 语音 / 图像 · 免费额度 · 活动时间线 · 选型与风控 · 待核清单 · 历史变更 |
| **[📝 changelog.md](./changelog.md)** | `2026-12-13（12/13 窗口与晚间增补）` | **变更记录**：每期只登记真实发生变化的数据与口径修正，标注复核时间；最新状态以总纲为准 |
| **[📋 openkodo-models.md](./openkodo-models.md)** | `2026-12-13（公示与接口对照 · 🚫 不推荐）` | **附录 A**：`12/13` 公开目录与套餐接口差异、Ultra 分模型上限与 Astra 锁价规则；保留 `12/11` 接口快照、硬限额与实测倍率表 |

### 🏆 12 家在售 Coding Plan 6 维度评分 & 主体合规象限（+ 2 家停售/避坑）

![12 家 Coding Plan 6 维度评分与主体合规象限](./assets/coding-plan-scores.svg)

<details>
<summary><b>📊 展开对比图：为什么 OpenCode Go 排第一（85 分）而 OpenKodo 明确不推荐购买？（含 11/26–12/07 每日变动详单）</b></summary>

![OpenCode Go vs OpenKodo 变更频率与透明度全景对比](./assets/opencode-vs-openkodo.svg)

![OpenKodo 11/26–12/07 每日变动详单](./assets/openkodo-timeline-1126-1206.svg)

</details>

---

## 🧭 按需求快速直达

| 你的需求 | 推荐入口 |
| :--- | :--- |
| **只看本期变了什么** | [changelog.md · 2026-12-12 复核](./changelog.md#review-2026-12-12)（带复核时间，只列真实变动） |
| **只想看结论 / 值不值得买** | [总纲 · 一、快速结论（TL;DR）](./AI_PRICING_MASTER.md#一快速结论tldr) + [10.5 选型结论](./AI_PRICING_MASTER.md#selection-summary-105) |
| **查 12+2 家 Coding Plan 评分与对比** | [总纲 · 二、订阅制 Coding Plan](./AI_PRICING_MASTER.md#二订阅制-coding-plan12-家在售--2-家避坑停售归档) · [2.14 6 维度评分总表](./AI_PRICING_MASTER.md#214-订阅制横向推荐与-6-维度评分总表) · [10 秒决策树](./AI_PRICING_MASTER.md#101-横向选型订阅制) |
| **查某个官方 / 中转 / 国内平台价格** | [三、编程工具](./AI_PRICING_MASTER.md#三编程工具--国内-coding-plan) · [四、大厂官方](./AI_PRICING_MASTER.md#四大厂官方订阅与-api) · [五、国内平台](./AI_PRICING_MASTER.md#五国内大模型平台) · [六、API 中转](./AI_PRICING_MASTER.md#六api-中转--聚合平台) |
| **盯紧哪些活动今日 / 本周到期** | [总纲 · 9.1 近期截止与活跃窗口](./AI_PRICING_MASTER.md#91-近期截止与活跃窗口) |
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
