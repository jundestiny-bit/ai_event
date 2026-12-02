<div align="center">

# 📝 变更记录（Changelog）

**只记录每次复核中真实发生变动的定价、额度、窗口与口径；最新状态以主总纲为准**

[![Last Reviewed](https://img.shields.io/badge/最新复核-2026--12--02-2563eb?style=flat-square)](./changelog.md)
[![PR Synced](https://img.shields.io/badge/PR%20同步-PR%20%231~%235%20+%2012%2F02%20实测-16a34a?style=flat-square)](#2026-12-02-复核)
[![Archive](https://img.shields.io/badge/历史归档-附录%20B-64748b?style=flat-square)](./AI_PRICING_MASTER.md#附录-b历史变更记录)

[🏠 仓库首页](./README.md) · [📘 主总纲](./AI_PRICING_MASTER.md) · [📋 OpenKodo 价目表](./openkodo-models.md) · [🧭 活动时间线](./AI_PRICING_MASTER.md#九黑五--网一活动时间线)

</div>

> [!NOTE]
> **记录约定**
> 本页仅追加**真实变动或口径修正**的平台，未变动项目不刷屏。历史大版本变更见 [总纲 · 附录 B](./AI_PRICING_MASTER.md#附录-b历史变更记录)，完整历史快照可通过 Git Tag 回溯。

---

## 2026-12-02 复核

> 覆盖：AWS re:Invent 2026 新模型 **Amazon Ergo** 与 **AWS Kiro** 收录 · 12 月初新优惠排查 · OpenKodo 接口 `12/01 17:09Z` 精简 & `23:15Z` 复核 · `12/01–12/02 02:00` 窗口结转

| 状态 | 平台 / 主题 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| ✅ | **评分体系与 13 家订阅双向同步（ai-subscription）** | 与 [ai-subscription](https://github.com/jundestiny-bit/ai-subscription) 完成双向对齐：主库引入 **5 维度 100 分制评分体系**（杠杆 30 / 透明 20 / 稳定 20 / 模型 15 / 生态隐私 15）、新增 **Synthetic**（85 / 4.3★）、**NanoGPT Pro**（82 / 4.1★）、**Kilo Pass**（78 / 3.9★）、**Chutes.ai**（77 / 3.9★）使订阅制扩至 **13 家**，并嵌入 **10 秒选型 Mermaid 决策树** | 两库评分、排名与选型结论 100% 一致 |
| 🆕 | **Amazon Ergo & Bedrock（re:Invent 2026）** | 12/01 AWS re:Invent 正式发布开源权重前沿推理/编码模型 **Amazon Ergo**（1.1T 总参 / 55B 激活 MoE，1M 上下文 / 128K 输出）：Bedrock 按量 **`$1.00` 输入 / `$0.03` 缓存输入 / `$3.00` 输出**（per 1M tokens），Trainium3 实测 **`400+ tok/s`**（另有 Trainium3SR Turbo 档），权重同步开源至 Hugging Face（支持 vLLM / SGLang / SageMaker）；同步收录 **Bedrock Gateway**（Okta/Entra ID 预算硬上限与智能路由）、**Amazon Nova**（Micro 约 `$0.035/$0.14`、Nova Act 约 `$4.75/agent-hour`）及 Standard / Flex / Priority / Batch（5 折）计费体系 | 补充 1M 长上下文开源权重高性价比选项（`$1/$3` + `$0.03` 缓存）与官方预算管控能力 |
| 🟢 | **AWS Kiro & TypingMind（12 月新福利）** | [kiro.dev/pricing](https://kiro.dev/pricing/) 实测收录 **AWS Kiro** 完整档位：永久免费 `$0`（**50 credits/月**，免绑卡）、Pro `$20`（1,000 credits）、Pro+ `$40`（2,000）、Pro Max `$100`（5,000）、Power `$200`（10,000）、Teams `$20/席·月`（500 共享 credits/席，加购 `$0.04/credit`），且**首升 Pro 赠当月剩余免费 + 500 trial credits（12 个月内有效）**；补录 **TypingMind**（纯 BYOK 客户端，官网现标买断 50% off / Cyber Week 码 `BLACKFRIDAY2026` 6 折约 `$79`，非 API token 折扣） | Amazon Q IDE 停新注册后新用户明确承接方案；TypingMind 仅适用于自带 API Key 的前端买断 |
| ✅ | **OpenDesign Go（额度口径修正）** | [官方计费说明](https://open-design.ai/help/billing/)：Go 同时有 5 小时和 7 天用量窗口，常规 Flash 1017 最高 $10 / 5h、$30 / 7d，Flash Eco 最高 $18 / 5h、$55 / 7d；站内和 API 共用额度 | 原表只写 7 天窗口；比较短时集中用量时也要看 5 小时上限，不额外增加月额度 |
| ⚠️ | **OpenKodo（接口精简 68 → 37）** | `api.openkodo.dev/api/public/plans` 最新模型更新推进至 `2026-12-01T23:15:44Z`：在售总数 **68 → 37 款（-31）**。聊天 `29 → 19`（下架全部 5 款 Qwen、全部 3 款 Kimi、`deepseek-v4.1-flash-economy` 与 `MiniMax-M3.1-Flash`）；图像 `4 → 0`（全部下架）；嵌入 `2 → 0`（全部下架）；视频 `33 → 18`（下架全部 4 款 Seedance、全部 7 款 HappyHorse、全部 4 款 MiniMax-H3）。`glm-5.3-flashx` 涨价至 `0.3944 / 1.3803`（cache 读 `0.1124`）；单模型月上限由 8 档缩为 6 档（取消 `$33 / $22` 档）。Go/Pro 计划价格与并发（Go `20` / Pro `40`）不变 | 不再推荐用于 Qwen / Kimi / 图像 / 嵌入需求；仅余 5 家聊天厂商（GPT/GLM/MiniMax/DeepSeek/Hunyuan）与 3 家视频厂商（Vidu/Kling/Wan）；`23:15Z` 复核目录与单价无再变 |
| ✅ | **OpenKodo（官网目录补回 Flash Eco）** | 12/02 [官网模型目录](https://openkodo.dev/models)显示 **38 款（20 聊天 + 18 视频）**；`deepseek-v4.1-flash-economy` 标准输入 / 输出 **$0.12 / $0.48**、峰时 **$0.24 / $0.96**（每百万 token）；[Go 定价表](https://openkodo.dev/pricing)列 Go 单模型月上限 $100 | 保留 37 款接口快照；新版接口和实际调用未核验，单模型上限不额外增加共享月度 / 7 天 / 5h 池 |
| 🆕 | **Fireworks Spot** | [12/01 官方更新](https://docs.fireworks.ai/updates/changelog)：[Spot](https://docs.fireworks.ai/guides/spot-serverless)新增 Kimi K3、DeepSeek V4.1 Flash 与 Flash 1017；Flash 两款每百万未缓存输入 $0.15 / 缓存输入 $0.003 / 输出 $0.60 | 5 折但限 Tier 3 或 Enterprise，容量无保障且不自动回退；12K 输入（99% 缓存命中）+ 600 输出，估算 $4.14/万次 |
| ✅ | **Vercel AI Gateway（BYOK 回退计费）** | [12/01 官方更新](https://vercel.com/changelog/byok-teams-on-ai-gateway-can-now-use-their-own-keys-for-fallback)：[关闭 Vercel 自有密钥回退](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok#turn-off-fallback-to-vercel-keys)后仍可使用其他可用 BYOK 提供商或备用模型；每千次成功 BYOK / 私有推理 $0.20 | 费用不以触发回退为前提，上游单独计费；网关 Web Search 不可用 |
| ✅ | **Cloudflare AI Gateway（Workers Logs）** | 首个网关于 09/24 起创建的账户，按 [Workers Logs 计费](https://developers.cloudflare.com/observability/pricing/)计费；较早账户仍用 Legacy Logs。现有 Free / Pro / Business 自 12/01 生效，Enterprise 在续约时生效 | 核心网关功能仍免费；日志 Paid 含 50 GB 写入和 10 GB-month 存储，超出另计 |
| 🔴 | **今日（12/02）截止窗口** | **LinkModel**（`12/02 23:59 PST` = 北京 `12/03 15:59`，8 款模型降价 + Build Fund）；**Swarms Cloud**（`12/02 PT` 兑换截止，`SWARMSFLASH` `$15+$5`） | LinkModel 与 Swarms 今日为最后截止日 |
| ⚫ | **12/01 – 12/02 02:00 已结束结转** | **AppSumo**（`12/01 12:00 CT` = 北京 `12/02 02:00` 已收官）；**HiAPI** 官网标题已显式标出 **`（已结束）`**（`12/01 15:59` 北京截止，图像/视频/音频消费返利预计 `12/03` 到账）；**Magnific**（`12/01 08:00 CET` 已结束）；**ElevenLabs**（`12/01` 首月试用窗口收官） | 以上四家均已移入时间线「已结束归档」 |
| 🔍 | **12/02 实时页面核验补充** | 实测 `deepai.org/pricing` 仍保留 `BLACKFRIDAY`（`data-ends=2026-12-03T23:59:00Z`）；`open-design.ai/pricing` 仍保留 HTML 常量 `blackFridayEnd="2026-12-05T00:00:00+08:00"`；`opencode.ai/pricing` 仍未渲染 Gemini 4 Argon 50% off；`linkmodel.ai` 与 `cometapi.com` 黑五专题页保持正常在线 | 维持 DeepAI 明日（12/03Z）截止、OpenDesign 可见文案待核、OpenCode 50% off 待核的严谨口径 |

---

## 2026-12-01 复核

> 覆盖：PR #1–#3 官方口径纠偏同步 · `11/30` 网一到期批量结转 · `12/01` OpenKodo 接口与核心厂商实时复核

| 状态 | 平台 / 主题 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| ✅ | **OpenKodo（接口实测 + PR #3）** | Pro 计划接口 `updated_at` 推进至 `2026-11-30T16:34:16Z`，`max_concurrency` 由 `20` 升为 **`40`**（5h `140,000` 次 / `300` RPM），与官网定价页一致；`deepseek-v4.1-flash-1017`（`15:17:28Z`）`offpeak_*` 字段清零，仅余 `deepseek-v4-pro-0813`、`deepseek-v4.1-flash-economy` 与 `hy4-flash` 保留非零谷价；[官方新手指南](https://openkodo.dev/docs/getting-started)写明新账号不再赠送体验额度，API 需订阅 Go/Pro | 消除 Pro 并发 `20/40` 分歧；无长期免费层，勿按免费体验金预算；68 款在售目录及基准价未变 |
| ⚫ | **Google Gemini 4 Argon API** | 促销期 `$2/$10` 及消费 50% 返积分已于 **11/30 结束**；自 **12/01 起恢复标准价 `$4 / $20`**（per 1M tokens）；Google 计划页仍显示 AI Plus `$9.99/月·$99.99/年`、AI Pro `$19.99/月·$199.99/年`（`$99.99` 首年 Pro 仍 🔍 待核） | 按量调用成本自今日起翻倍；`Gemini 3.8/3.7/3.6 Flash` 50% 返积分仍继续至 12/31 |
| ⚫ | **OpenAI ChatGPT Business（PR #1）** | `11/23–11/30` 新建工作区窗口**已于 11/30 截止**；此前窗口内新建并符合条件的 Standard/Premium 席位至 `12/31` 仍享 2× Work/Codex 每周额度；另有**独立 Fast mode 优惠**（至 `12/31`，支持模型按标准速度计用量，适用新建/现有/重激活工作区） | 12/01 起新开工作区不再享 2× 每周加量，但现有及新工作区仍可使用 Fast mode 按标准计费优惠至年底 |
| ✅ | **Grok Build（原 Cursor，PR #3）** | [11/30 官宣](https://grok.com/news/cursor-is-now-grok-build)品牌统一为 **Grok Build**；**12/07 起** GitHub、Slack、Linear、Jira 等集成提及由 `@Cursor` 改用 `@Build`；CLI/API 调用 `agent` 保持可用 | 自动化流水线与 Bot 触发规则需在 12/07 前完成切换；X Subscription 价格仍 🔍 待核 |
| ✅ | **Amazon Q Developer（PR #3）** | 解除「停售传闻」待核（#12）：并非整体停售，而是**分功能生命周期**——IDE 插件 `2026-05-15` 停新注册、`2027-04-30` 停支持；GitHub App `2026-11-18` 停新安装、`2027-01-30` 停支持 | 新团队勿再将 Amazon Q IDE 插件列为首选，10.3 编程助手首选调整为 **Cline / Kiro** |
| ✅ | **Microsoft Azure 初创（PR #2）** | 解除额度门槛待核（#14）：[Microsoft for Startups](https://learn.microsoft.com/en-us/startups/microsoft-for-startups/application) 无投资方推荐码起步 `$200`、有推荐码 `$1,000`，最高 `$150K` Startup credits；`$350K` 为历史累计获赠免费 Azure credits 的申请资格上限 | 明确区分「可获额度上限 $150K」与「历史累计门槛 $350K」，避免预算误判 |
| ✅ | **GitHub Copilot / LinkModel / OpenCode（PR #1 & #3）** | Copilot 付费方案使用 Fusion 模型费 `30% off`（已延至 `12/31`）；LinkModel `DS V4.1 Flash 1017` 精确口径为**较 DeepSeek 直连峰时省 32%、较谷时贵 36%**；OpenCode Console 免费模型**仅限 OpenCode 客户端**（其他客户端调用返回 `403`） | 明确适用边界：LinkModel 仅在峰时具性价比；OpenCode 免费额度不可当作通用 API 中转 |
| ✅ | **Wafer Serverless** | [直连公开价](https://app.wafer.ai/pricing)：Flash 1017 每百万 token 未缓存输入 $0.13 / 缓存输入 $0.008 / 输出 $0.50；预充值按量、无需订阅 | 按总纲负载约 $4.11 / 万次（标价估算） |
| ✅ | **Vercel Token Pass / Cloudflare AI Gateway** | [Token Pass](https://vercel.com/changelog/vercel-token-pass-now-includes-one-hundred-fifty-dollars-of-monthly-tokens) 为 Pro 团队抢先体验附加项，自 11/13 起 $30/团队/月，含 $150 指定模型额度、不结转；[Unified Billing / x402 关日志仍记元数据和账单信息，不含正文](https://developers.cloudflare.com/ai-gateway/observability/logging/)；另行启用的 [Logpush 任务](https://developers.cloudflare.com/ai-gateway/observability/logging/logpush/) 仍可导出加密的请求与响应正文 | [Token Pass 用尽后专用 Key 停止，普通 Key / OIDC 转扣团队余额且按团队留存设置路由](https://vercel.com/changelog/token-pass-credit-now-applies-automatically-across-ai-gateway) |
| ✅ | **阿里云百炼（Qwen4-Max）** | [旧预览 ID 仍可调用](https://help.aliyun.com/zh/model-studio/token-plan-product-updates)，11/25 10:00（北京时间）起自动路由正式版并按标准价计费 | 更正「旧 ID 调用失败」；勿按预览折扣估价 |
| 🟡 | **Claude 额外用量点数** | 自 12/07 起[新购额外用量点数](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans)通常于购买 12 个月后到期（含用量点数包与自动充值，部分地区例外） | 与 12/10 免费额度重置、套餐内额度分开记录 |
| 🔴 | **今日（12/01）最后截止窗口** | **HiAPI**（12/01 `15:59` 北京，充值加赠 + 消费返还仅图像/视频/音频封顶 `$100`）；**Magnific**（12/01 `08:00` CET，年付 up to 62%）；**AppSumo**（12/01 `12:00` CT，10% off） | 今日为上述三家最后窗口，决策前注意时区换算 |
| ⚫ | **11/30 & 12/01 00:00Z 已结束活动** | 下列窗口均已过期并移入时间线「已结束」区：**Muapi**（11/30 23:59Z）、**Autom**（11/30）、**PoYo**（11/30 UTC）、**Atlas Seedance 2.5 Flash 35% off**（11/30）、**Fireworks Muse Glimmer 训练免费**（11/30）、**Swarms 免费 token 日**（11/27 & 11/30，兑换截止 12/02 PT）、**SCNet 客户端不限量**（11/30，MaaS 仍至 12/31）、**百度千帆闲时 2 折**（11/30 23:59）、**腾讯云 Token Plan 活动 1/4/5**（11/30 12:00）、**InVideo**（11/30 08:00Z）、**Higgsfield**（12/01 00:00Z） | 不再按黑五/网一促销价估算成本；12 月重心转往 LinkModel（12/02）、CometAPI（12/03）、DeepAI（12/03 23:59Z）、OpenDesign（HTML 常量 12/05）及国内双 12 / 年终档 |
| 🔍 | **12/01 实时页面核验补充** | 实测 `deepai.org/pricing` 仍保留 `BLACKFRIDAY`（`data-ends=2026-12-03T23:59:00Z`）；`open-design.ai/pricing` 仍存在 HTML 常量 `blackFridayEnd=2026-12-05T00:00:00+08:00`；`opencode.ai/pricing` 仍未渲染 Gemini 4 Argon 50% off 文案 | 维持 DeepAI 已确认至 12/03Z、OpenDesign 可见文案待核、OpenCode 50% off 待核的严谨口径 |

---

## 2026-11-30 复核

| 平台 | 本轮变化 | 影响 |
| :--- | :--- | :--- |
| **OpenKodo** | 快照 11-30、接口 `plans[].updated_at=2026-11-30T01:50:42Z`、模型最新 `2026-11-29T09:39:52Z`；目录 **71 → 68**（聊天 32 → **29**），下架 Fable 5.2 / Haiku 5.5 / Opus 5.5 / Sonnet 5.5，新增 `hy4-flash`（0.5/2、cache 0.02、Go 30/3,500）；`hy4` **0.834/2.501 → 6/18**、cache 读 0.042 → 0.3、Pro **$150/6,000（×2.5）**，其余 Pro ×2；DeepSeek 三款表内改 API 基准价 1.32/3.96、0.3/1.2、0.24/0.96（offpeak 为基准 50%） | 峰谷时段定义接口未返回，标历史参考/待核；计划金额未变 |
| **OpenDesign** | 官方 HTML 常量 `blackFridayEnd=2026-12-05T00:00:00+08:00`，可见层仍未渲染；年付首年折扣矛盾仍在 | 12/05 由历史/第三方升为官方 HTML 证据，可见文案仍待核 |
| **OpenCode / CommandCode / DeepAI / Atlas / FreeBuff** | OpenCode Go Gemini 4 Argon 50% off 官方 pricing 页无促销/日期 → 待核；CommandCode GO `$1` 官方含 API access with credits，独立 Provider API `$15` 页消失、现行 MOAT `$10/月·$60/年` 待核；DeepAI `BLACKFRIDAY` 官方 `data-ends=2026-12-03T23:59:00Z`（北京 12/04 07:59）；Atlas Seedance 2.5 Flash 35% off 官方明确 ends Nov 30，页面仍 `$0.167→$0.109`；FreeBuff 补「11/3 前创建账号保留其他模型至下线」 | 价格 / 额度 / 并发无实质变化；DeepAI「无截止」口径作废 |
| **阿里 / 百度 / 腾讯云 / 智谱** | `qwen4-max-preview` 实际 **11/25 10:00** 下线并路由 `qwen4-max`（产品文档仍写 24:00，保留差异）；千帆闲时 2 折非长期、10/12–11/30 23:59 到期，双十二新客 5 折 + 老客首续 6 折 11/23–12/21、Mini ¥4.9 5 折至 12/31；腾讯云 Token Plan 活动1 实为 11/04–11/30 12:00、TokenHub 按量 5 折才到 12/31、活动4/5 11/30 12:00 到期、Hy4-preview 12/07 下线；智谱 Coding Plan 季付 8 折 / 年付 7 折官方确认（待核 #4 解除），GLM-5.4 已向 Coding Plan 全量开放（1.5× GLM-5.3 额度），API 仍待评估 | 国内窗口改为双 12 / 年终；GLM-5.3 ¥8/¥28、Flash ¥0.8/¥2.8、FlashX ¥2/¥7 无变化，缓存存储限时免费、Batch 5 折 |
| **Google / OpenAI / Anthropic / Continue.dev** | Google 计划页 AI Plus **$9.99/月 / $99.99/年**、AI Pro $19.99/月 / $199.99/年；Pro 首年 $99.99 未显示、待核（$99.99 为 AI Plus 年付价）；Gemini 4 Argon API $2/$10 至 11/30、12/01 起 $4/$20，Gemini 3.8/3.7/3.6 Flash 50% 返积分至 12/31；ChatGPT Business 注册 11/30 截止，fast mode 11/25 起扩至符合条件的 Standard/Premium（非「所有席位」）；Anthropic 全量重置 12/10 14:00 PT 前领取；Continue.dev 已被 Cursor 收购、开源 agent 仍免费 | 老用户抢先、qwen4-max-preview、MiniMax M Plan 首月 5 折、Kimi K2 停新注册、火山 kimi-k3 折扣均已结束并显式标注 |
| **API 中转（6.1 / 6.2）** | OpenRouter DS V4-Pro 无 `$1.28/$2.56` 档，改 provider 分档 `$0.0999–$2.00 / $1.98–$5.94`（官方 $0.66/$1.98、Wafer $0.111/$4.44、主流 $1.32/$3.96）；Fireworks Muse Glimmer 为 30B SFT 训练免费至 11/30、推理不免费；Swarms 兑换截止 12/02（PT），免费 token 仅 11/27 与 11/30，五项优惠含 `$15`+`$5`、前 3 个月半价、年付再 10%、充值 +20%；Muapi 11/13–11/30 最高 89%、补 Seedance 2.5 720p `$0.27/秒`、Wan 3.0/Prime 11/23 已结束；HiAPI 返还仅图像/视频/音频、封顶 $100、12/03 到账、注册送 200 积分；302.AI 由 5 款扩到 9 款（新增 GLM-5.3 -30%）；SCNet 拆客户端/ MaaS 两场；DMXAPI 多数 7.9 折（仅企业）、Agnes Video 2.5 五折至 12/09 12:00；lmuai 国际站 156/35、国内站 29/17；PoYo `-bf` 仅 nano-banana；AppSumo 10% off 至 12/01 12:00 CT、Plus 19%、VIP 待核；CometAPI 日常折扣改 10%–20%，PrimeRouter「1–3 折」为宣传口径，Groq 价格表撤下，GlobalGPT 折扣窗口未找到 | 第三方活动口径老化，新增/缩窄项已按官方页更新；未证实项保留待核 |
| **推理云 / GPU / 语音 / 图像** | Cerebras 公开价 GPT OSS 120B `$0.35/$0.75`、Qwen 3.8 27B `$0.99/$1.49`，删 Llama 3.1 8B/70B；SambaNova 删 Llama 3.3 70B、补 cached GLM-5.3 0.14 / MiniMax 0.03；Nebius 改 Nemotron 3.5 Super VL `$0.30/$0.90`、Lightning `$0.06/$0.24`，gpt-oss output $0.60 待核；Hyperbolic 推理目录无 Llama，GPU H100 SXM $3.19 / H200 $3.99 / B200 $5.99；Parasail 已有公开 serverless 价，Portkey 无公开价，Wafer/Lepton/STACKIT 拆开待核；DigitalOcean H100 on-demand $4.41、12 月 reserved $1.91、Jev 推理最低 $0.042/M；Scaleway 改逐模型价；GreenPT Starter/Pro/Teams 14 天试用、Pro Max 无试用；Cartesia STT Scale $0.40/hr、Speechmatics Enhanced 预录 $0.75 / 实时 $0.80；Higgsfield up to 75% 至 12/01 00:00 UTC、Magnific 年付 up to 62% 至 12/01 08:00 CET、InVideo up to 60% 至 11/30 08:00 UTC | 10.2 改用 GPT OSS 120B / GLM-5.3 Flash / DS V4.1 Flash 锚点；待核 #9 缩为 Nebius output / Leonardo / Lambda Inference |
| **待核口径** | 新增/保留 Amazon Q 停售传闻（官方仍售卖，直接影响 10.3 首选结论）、Cursor/X Subscription 价格、Azure 初创额度 $150K vs $350K、Together 注册 credit、硅基流动生图价、火山 DS V4.1 口径、OpenCode Gemini 50% off、CommandCode Provider API、GlobalGPT 窗口、AppSumo VIP、Adobe Firefly 403、OVH Batch 5 折、Rev AI 30 天保留 | 冲突处保留官方口径差异，不把第三方转述写成官方事实 |

---

<details>
<summary><b>📦 展开查看：2026-11-29 复核存档</b></summary>

| 平台 | 本轮变化 | 影响 |
| :--- | :--- | :--- |
| **OpenKodo** | **Pro 月度池 $200 → $250**（接口 `updated_at` = 11-28 07:48Z）；**聊天模型 40 → 32**、目录 **79 → 71**（下架 Fable 5.1、Haiku 4.5、Opus 4.6/4.7/4.8、Opus 5、Sonnet 4.6、Sonnet 5） | 价格 / 单模型月上限 / 并发不变；**Pro 的杠杆从 10.05× 升到 12.6×** |
| **CommandCode** | 版本 v1.93.4 → **v1.93.5**（441 个版本） | 价格 / 额度不变 |
| **CodingPass** | Claude 线旗舰估算改为双档：Studio **51,300 Opus / 30,500 Fable**、Ultra **103,000 / 61,000** | 早鸟价与 12/26 涨价不变 |
| **DeepAI** | **新增黑五**：码 `BLACKFRIDAY` 30% off，首月 Pro $6.99 / Mega $20.99 / Giga $69.99 | 无明确截止（倒计时显示 `00:00:00:00`） |
| **FreeBuff** | 「Unlimited」区确认为 **5 款**：Beam 1.0 / Nemotron 3.5 Lightning / Glyph Cluster / Solar Pro 4 / Solar Mini 4 | 昨日「疑为轮换」的待核解除 |
| **GitHub Copilot** | Fusion 模型费 30% off **延长至 12/31**（原记 11/30） | 决策窗口变宽 |
| **Google** | 计划页显示 AI Pro **$19.99/月、$199.99/年**、AI Plus **$9.99/月**；**未见 $99.99 首年黑五价** | 新用户折扣转「待核」 |
| **硅基流动** | Qwen-Image / MOSS-Image 由 ¥0.15/张 → **¥0.30/张**；Z-Image-Turbo ¥0.10 | 此前「5 折标识已撤」的判断成立 |
| **APIXO** | 截止确认为 **2026-12-31 07:59 PT** | 11.28 的「口径不一」待核解除 |
| **其余** | OpenDesign / OpenCode / Atlas Cloud / Charm Hyper / OpenRouter / DeepSeek / Together / Fireworks / 智谱 / Z.ai / CometAPI / HiAPI / LinkModel / PoYo / 302.AI 逐项核对**无变化**；第七节（推理云 / 语音）与本轮未列平台沿用 11-28 数据 | — |

</details>
