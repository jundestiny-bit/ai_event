<div align="center">

# 🏷️ ai_event — AI 厂商定价、订阅与促销追踪库

**定时巡检并复核 AI 大模型厂商、Coding Plan 订阅、推理云及 API 聚合平台的真实定价、优惠窗口与避坑情报**

[![Last Updated](https://img.shields.io/badge/数据复核-2026--12--24-2563eb?style=for-the-badge)](./changelog.md#review-2026-12-24)
[![Status](https://img.shields.io/badge/维护状态-已停止维护-64748b?style=for-the-badge)](#-停止维护说明原更新与维护约定)
[![Window](https://img.shields.io/badge/当前窗口-双12%20%2F%20年底延续-dc2626?style=for-the-badge)](./AI_PRICING_MASTER.md#九黑五--网一活动时间线)
[![Archived](https://img.shields.io/badge/仓库状态-不再更新-dc2626?style=for-the-badge)](./changelog.md#archive-2026-12-25)

[📘 2026 总纲](./AI_PRICING_MASTER.md) · [📝 变更记录](./changelog.md) · [📋 OpenKodo 价目快照](./openkodo-models.md) · [🧭 活动时间线](./AI_PRICING_MASTER.md#九黑五--网一活动时间线) · [🛡️ 避坑与风控](./AI_PRICING_MASTER.md#十一风险与核实建议)

</div>

> [!CAUTION]
> **停止维护公告（2026-12-25）**
> 本仓库已正式**不再更新、停止维护**。库内所有定价、订阅额度与活动窗口数据均停留在 `2026-12-24` 快照，仅供历史参考，最新价格与条款请以各厂商官网为准。

> [!IMPORTANT]
> **2026-12-24 · [本次定向复核](./changelog.md#review-2026-12-24)**（北京时间）
>
> - **语音**：OpenRouter 三款 Inworld 实时模型限免至 12/31；OpenAI 声音生成功能分批面向付费网页和桌面用户，尚无 API。
> - **编码订阅**：OpenCode Go 两款 Savant 共用额度；OpenKodo 1214 已改道并启动自部署灰度，拟降并发尚无新数值。

> **2026-12-23 · [本次定向复核](./changelog.md#review-2026-12-23)**（北京时间）
>
> - **OpenDesign**：Router 新 Eco 1214 牌价是标准 1214 的 5 倍，旧 Eco 分列；关闭自动充值仍会消耗现有 API Wallet。[牌价与钱包规则](./AI_PRICING_MASTER.md#21-opendesignopen-designai设计-agent--编码混合-78--39)
> - **Kimi Code**：旧 Andante / 新 Plus 起开放 `k3.2-flash`，可接入 Codex / OpenCode 并共享会员额度；新旧档均取消周限，公共按量 API 尚未开放。
> - **INTELLECT-4 / Tinfoil**：付费与免费的数据边界、TEE 与直连价格分列。[本次证据](./changelog.md#review-2026-12-23)

> **2026-12-22 · [本次定向复核](./changelog.md#review-2026-12-22)**（北京时间）
>
> - **CodingPass**：Go 首月 $10，续费 $15/月；Go 起可用 Sonnet 5.6，Plus 起可用 Opus 5.6。Plus / Pro 优惠是否持续，定价卡和 FAQ 写法不一，付款前核对续费金额。[套餐与额度](./AI_PRICING_MASTER.md#23-codingpasscodingpassaiclaude-旗舰中心-73--37)
> - **OpenKodo**：Sonnet 5.6 全套餐可访问，不等于费用全包。Opus 5.6 至 12/25 的八折是独立活动。[公告与适用范围](./openkodo-models.md#openkodo-2026-12-22)

> **2026-12-21 · [本次定向复核](./changelog.md#review-2026-12-21)**（北京时间；只写官方当前可回溯口径）
>
> - **OpenKodo 目录计数**：官网首页当前显示 **48 models**，但仓库现有机器可读接口快照是 12/16 的 **46 款**；公开模型页动态加载，两个新增模型身份尚未得到逐模型证据。保留 46 款历史表，不用占位符推算套餐/额度。
> - **OpenCode v2.6.6**：官方发布说明新增 Web / 远程服务器实验性 GUI 插件支持并改进桌面分组。这是客户端更新，不是 Go 额度扩容。

> **2026-12-19 · [本次复核](./changelog.md#review-2026-12-19)**（北京时间 08:43 截止）
>
> - **Vercel Token Pass**：基础档每月 $5。只用普通 Flash 1214 时，完整账期折合 **$50/月、$10/5 小时**；“最高 $100”指 GLM 5.3，不可叠加。另有首月 $10 的 Pro 组合，次月起两项合计 $25，另计用量与税。[额度与活动截止](./AI_PRICING_MASTER.md#vercel-pass-2026-12-19)
> - **ChatGPT Skydive**：合资格 Plus / Business Standard 可每周试用最多 60 分钟，不占常规 Codex 用量。**Antigravity** 的 Helium 是单任务最高少耗 30% 配额，不是重置。[适用条件及原文](./changelog.md#review-2026-12-19)
> - **[OpenKodo Ultra Fast](./openkodo-models.md#openkodo-2026-12-19)** 随机开放、不加价，不保证每个账号可选。OpenDesign 的 Seedance 2.6 活动底价也不是 Go 通用单价。
>
> **2026-12-18 上午 · [本次复核](./changelog.md#review-2026-12-18)**
>
> - **Mistral 5 Flash 预览**：[OpenRouter 标准路由](https://openrouter.ai/mistralai/mistral-5-flash)输入 / 输出每百万 token 为 **$0.105 / $0.30**，比[原厂](https://mistral.ai/news/mistral-5/)低一半；未公布结束时间，区域路由另计。
> - **限免到期**：[CommandCode](https://commandcode.ai/models) 的 SubQ 免费窗口已过，当前常规版标价 **$0.10 / $0.50**；Crux Alpha 是另一项活动，至北京 **12/22 08:00**。Arrow 2.5 的官方截止日是 **12/18**，没有精确时刻。
> - **Vercel 网关**：[Strict](https://vercel.com/changelog/audited-zdr-is-now-live-on-ai-gateway) 将正常请求和故障转移都限于独立审计过的供应商；Standard 范围更广。本轮客户端更新不是订阅提额公告。
>
> **2026-12-17 增量复核**（北京时间下午补核 · [本次变更](./changelog.md#review-2026-12-17)）
>
> - **[OpenKodo](./openkodo-models.md#openkodo-access-2026-12-17)**：官方称即将暂停接收来自中国的新用户，未公布生效时间，现有用户不受这项限制。Amex 支付已临时暂停。
> - **[API 路由与折扣](./AI_PRICING_MASTER.md#71-推理云--gpu-云--ai-网关--图像)**：OpenScale 的 Flash 0910 / 1017 旧 ID 已不能锁定版本。Vercel 的 Jev 1.16 输入半价至 **12/31**，输出免费。
> - **[Cline 加入 Replit](https://cline.bot/)**：12/16 起停止新注册，订阅下月不自动续费。已有 Credits / ClinePass 可用至 **2027/01/15**，退款政策见个人控制台。开源客户端仍可用。
> - **[Codex 桌面版](https://x.com/OpenAIDevs/status/2133268232807358505)**：未自行指定审批设置时默认使用「Approve for me」。ChatGPT 登录时，自动审核本身不占用量，实际任务仍按原规则计量。
> - **[Gemini 实时语音](./AI_PRICING_MASTER.md#72-语音--音频)**：Live 1 按 token 计费；Duplex 1 按连接时长另加思考 token，静音不等于免费。另见 [OpenDesign TV 成本](./AI_PRICING_MASTER.md#71-推理云--gpu-云--ai-网关--图像)。
>
> **12/16 订阅与路由快照**（[历史记录](./changelog.md#review-2026-12-16)）
> - 🆕 **[OpenCode Go](https://opencode.ai/inference/go/v1/models)**：Flash 1214 普通 / Fast 共用额度，基础 Go 分别折合 `$100 / $20` 每月。Fast 同时段单价翻倍，同样用量消耗的额度占比约为普通版的 **10 倍**。
> - ⚠️ **[OpenKodo](./openkodo-models.md#openkodo-catalog-2026-12-16)**：新规下 Go 的 Flash 1017 / 1214 共享月等值上限 `$120`，5 小时 / 7 天改为 **`$18 / $36`**。旧订户未主动切换则本期沿用旧规。Max / Ultra 停新购，老订户可续费。
> - **[OpenDesign](https://open-design.ai/zh/pricing/)**：Flash 1214 的 Go / Go Plus 月等值为 **`$140 / $190`**；活动周谷价折合 `$71.43 / $95.24`，不另赠、不重置。Go 的 `$220` 是 Eco 口径。
> - **Ember 1.1**：[Meta 直连](https://dev.meta.ai/docs/pricing-rate-limits.md)限免已于北京 `12/16 15:59` 结束；[OpenRouter](https://openrouter.ai/meta/muse-ember-1.1:free) 免费 ID 有 12/16 退役提示，时刻待核；[OpenKodo](https://openkodo.ai/announcements/plan-upgrade-2026-12) 限免后只扣钱包。
> - ✅ **[腾讯云个人通用 Token Plan](https://cloud.tencent.com/document/product/1823/140042)**：托管 Flash 1017 的 3 折已于北京 12/16 中午结束，1214 的 3 折持续至 **12/31 12:00**；原厂直供不享此折扣。[百炼](https://help.aliyun.com/zh/model-studio/token-plan-product-updates)个人版、团队版均已上线 1214，夜间限时 5 折。
> - 🌍 **海外 Coding Plan（暂无 S 级）**：`OpenCode Go (85, 31 款)` > `Ollama (82)` = `Atlas (82)` = `Kilo (82)` > `Synthetic (80)` > `OpenDesign (78, B)` > `NanoGPT (76, B)` > `CodingPass (73, B · 18/27/33 款)` > `CommandCode (63, C)`；**OpenKodo（42 / 2.1★ · ⚠️ 避坑观察）** 历史实测出现 **`4.96×–10.00×` 阴阳账单**。
> - 🇨🇳 **国内 9 家独立体系（含 IDE 配套加分）**：`智谱 GLM (85)` > `阿里云百炼 (84)` = `小米 MiMo (84)` > `腾讯云 (79)` = `阶跃 Step (79)` > `Kimi Code (78)` > `火山方舟 (77)` > `MiniMax (75)` > `百度千帆 (70)`。
> - ⏰ **近期关键节点（时刻按北京）**：⚫ `12/17 00:00` Spark Contributor 按量 ID 已停用 · ⚫ `12/17 16:00` CommandCode SubQ 限免已结束 · `12/18` Vercel Arrow 2.5 限免截止（时区未公布） · `12/20` 硅基 Xing4.1 两折 · `12/21` 千帆及火山 M4 AFP · `12/22 08:00` Crux Alpha · `12/24` 智谱 Flash · `12/25` CodingPass。更多见[活动时间线](./AI_PRICING_MASTER.md#91-近期截止与活跃窗口)。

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
| **[📘 AI_PRICING_MASTER.md](./AI_PRICING_MASTER.md)** | `2026-12-24` | **主总纲**：本轮变更入口 · **12 家在售 + 2 家停售/避坑 Coding Plan（6 维重评 + 10 秒决策树）** · 编程工具 · 大厂官方订阅 · 国内平台 · API 中转 · 推理云 / GPU / 语音 / 图像 · 免费额度 · 活动时间线 · 选型与风控 · 待核清单 · 历史变更 |
| **[📝 changelog.md](./changelog.md)** | `2026-12-24` | **变更记录**：每期只登记真实发生变化的数据与口径修正，标注复核时间；最新状态以总纲为准 |
| **[📋 openkodo-models.md](./openkodo-models.md)** | `2026-12-24` | **附录 A**：46 款接口目录、各档月与短时上限、Max / Ultra 续费及 Ember 钱包规则；保留 `12/11–12/15` 接口快照与实测倍率表 |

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
| **只看本期变了什么** | [changelog.md · 2026-12-24 复核](./changelog.md#review-2026-12-24)（带复核时间，只列真实变动） |
| **只想看结论 / 值不值得买** | [总纲 · 一、快速结论（TL;DR）](./AI_PRICING_MASTER.md#一快速结论tldr) + [10.5 选型结论](./AI_PRICING_MASTER.md#selection-summary-105) |
| **查 12+2 家 Coding Plan 评分与对比** | [总纲 · 二、订阅制 Coding Plan](./AI_PRICING_MASTER.md#二订阅制-coding-plan12-家在售--2-家避坑停售归档) · [2.14 6 维度评分总表](./AI_PRICING_MASTER.md#214-订阅制横向推荐与-6-维度评分总表) · [10 秒决策树](./AI_PRICING_MASTER.md#101-横向选型订阅制) |
| **查某个官方 / 中转 / 国内平台价格** | [三、编程工具](./AI_PRICING_MASTER.md#三编程工具--国内-coding-plan) · [四、大厂官方](./AI_PRICING_MASTER.md#四大厂官方订阅与-api) · [五、国内平台](./AI_PRICING_MASTER.md#五国内大模型平台) · [六、API 中转](./AI_PRICING_MASTER.md#六api-中转--聚合平台) |
| **盯紧哪些活动今日 / 本周到期** | [总纲 · 9.1 近期截止与活跃窗口](./AI_PRICING_MASTER.md#91-近期截止与活跃窗口) |
| **年付前查平台有没有「缩水黑历史」** | [总纲 · 附录 B：历史变更记录](./AI_PRICING_MASTER.md#附录-b历史变更记录) |
| **查 OpenKodo 逐模型单价与 5h 上限** | [openkodo-models.md](./openkodo-models.md) |

### 💰 四档预算 × 全栈 AI 选型与避坑红线

![四档预算全栈 AI 选型与避坑红线](./assets/budget-matrix.svg)

---

## 🛑 停止维护说明（原更新与维护约定）

> 本仓库已于 **2026-12-25** 停止维护并归档，以下为历史维护约定留档。

- **增量高亮**：每期只在 [changelog.md](./changelog.md) 按复核时间追加**本轮真实发生变动**的平台，未变项目不刷屏；总纲「〇、本次变更」只保留指向入口。
- **状态标签统一**：全库统一使用 `🟢 进行中` / `🔴 今日截止` / `🟡 即将截止` / `⚫ 已结束` / `🔍 待核` / `✅ 已确认`，方便快速扫描窗口状态。
- **历史沉淀**：平台涨价、缩水、下架等历史变动统一追加至总纲「附录 B」，长归档区采用折叠区块（details），保持正文清爽可读。
- **口径严谨**：能抓到官方结构化数据以最新一轮为准；遇到 JS 空壳或访问受限保留旧值并标 `🔍 待核`，冲突口径集中记入「十二、待核清单」。
- **附表分离**：全量模型价目拆至 `openkodo-models.md` 等附表，总纲只保留决策级汇总表。
