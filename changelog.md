# 📝 变更记录（Changelog）

> 本页只记录**每期复核时真实发生变化的数据**，并标注复核时间；未变化的数据不重复登记。最新状态与部分带记录的结果以 [AI_PRICING_MASTER.md](./AI_PRICING_MASTER.md) 为准，更早的历史变更见总纲「附录 B」。

---

## 2026-11-30 复核

| 平台 | 本轮变化 | 影响 |
| :--- | :--- | :--- |
| **OpenKodo** | 快照 11-30、接口 `plans[].updated_at=2026-11-30T01:50:42Z`、模型最新 `2026-11-29T09:39:52Z`；目录 **71 → 68**（聊天 32 → **29**），下架 Fable 5.2 / Haiku 5.5 / Opus 5.5 / Sonnet 5.5，新增 `hy4-flash`（0.5/2、cache 0.02、Go 30/3,500）；`hy4` **0.834/2.501 → 6/18**、cache 读 0.042 → 0.3、Pro **$150/6,000（×2.5）**，其余 Pro ×2；DeepSeek 三款表内改 API 基准价 1.32/3.96、0.3/1.2、0.24/0.96（offpeak 为基准 50%） | 峰谷时段定义接口未返回，标历史参考/待核；计划金额未变 |
| **OpenDesign** | 官方 HTML 常量 `blackFridayEnd=2026-12-05T00:00:00+08:00`，可见层仍未渲染；年付首年折扣矛盾仍在 | 12/05 由历史/第三方升为官方 HTML 证据，可见文案仍待核 |
| **OpenCode / CommandCode / DeepAI / Atlas / FreeBuff** | OpenCode Go Gemini 4 Argon 50% off 官方 pricing 页无促销/日期 → 待核；CommandCode GO `$1` 官方含 API access with credits，独立 Provider API `$15` 页消失、现行 MOAT `$10/月·$60/年` 待核；DeepAI `BLACKFRIDAY` 官方 `data-ends=2026-12-03T23:59:00Z`（北京 12/04 07:59）；Atlas Seedance 2.5 Flash 35% off 官方明确 ends Nov 30，页面仍 `$0.167→$0.109`；FreeBuff 补「11/3 前创建账号保留其他模型至下线」 | 价格 / 额度 / 并发无实质变化；DeepAI「无截止」口径作废 |
| **阿里 / 百度 / 腾讯云 / 智谱** | `qwen4-max-preview` 实际 **11/25 10:00** 下线并路由 `qwen4-max`（产品文档仍写 24:00，保留差异）；千帆闲时 2 折非长期、10/12–11/30 23:59 今日到期，双十二新客 5 折 + 老客首续 6 折 11/23–12/21、Mini ¥4.9 5 折至 12/31；腾讯云 Token Plan 活动1 实为 11/04–11/30 12:00、TokenHub 按量 5 折才到 12/31、活动4/5 今日 12:00 到期、Hy4-preview 12/07 下线；智谱 Coding Plan 季付 8 折 / 年付 7 折官方确认（待核 #4 解除），GLM-5.4 已向 Coding Plan 全量开放（1.5× GLM-5.3 额度），API 仍待评估 | 国内窗口改为双 12 / 年终；GLM-5.3 ¥8/¥28、Flash ¥0.8/¥2.8、FlashX ¥2/¥7 无变化，缓存存储限时免费、Batch 5 折 |
| **Google / OpenAI / Anthropic / Continue.dev** | Google 计划页 AI Plus **$9.99/月 / $99.99/年**、AI Pro $19.99/月 / $199.99/年；Pro 首年 $99.99 未显示、待核（$99.99 为 AI Plus 年付价）；Gemini 4 Argon API $2/$10 今日最后一天、12/01 起 $4/$20，Gemini 3.8/3.7/3.6 Flash 50% 返积分至 12/31；ChatGPT Business 注册今日截止，fast mode 11/25 起扩至符合条件的 Standard/Premium（非「所有席位」）；Anthropic 全量重置 12/10 14:00 PT 前领取；Continue.dev 已被 Cursor 收购、开源 agent 仍免费 | 老用户抢先、qwen4-max-preview、MiniMax M Plan 首月 5 折、Kimi K2 停新注册、火山 kimi-k3 折扣均已结束并显式标注 |
| **API 中转（6.1 / 6.2）** | OpenRouter DS V4-Pro 无 `$1.28/$2.56` 档，改 provider 分档 `$0.0999–$2.00 / $1.98–$5.94`（官方 $0.66/$1.98、Wafer $0.111/$4.44、主流 $1.32/$3.96）；Fireworks Muse Glimmer 为 30B SFT 训练免费至 11/30、推理不免费；Swarms 兑换截止 12/02（PT），免费 token 仅 11/27 与 11/30，五项优惠含 `$15`+`$5`、前 3 个月半价、年付再 10%、充值 +20%；Muapi 11/13–11/30 最高 89%、补 Seedance 2.5 720p `$0.27/秒`、Wan 3.0/Prime 11/23 已结束；HiAPI 返还仅图像/视频/音频、封顶 $100、12/03 到账、注册送 200 积分；302.AI 由 5 款扩到 9 款（新增 GLM-5.3 -30%）；SCNet 拆客户端/ MaaS 两场；DMXAPI 多数 7.9 折（仅企业）、Agnes Video 2.5 五折至 12/09 12:00；lmuai 国际站 156/35、国内站 29/17；PoYo `-bf` 仅 nano-banana；AppSumo 10% off 至 12/01 12:00 CT、Plus 19%、VIP 待核；CometAPI 日常折扣改 10%–20%，PrimeRouter「1–3 折」为宣传口径，Groq 价格表撤下，GlobalGPT 折扣窗口未找到 | 第三方活动口径老化，新增/缩窄项已按官方页更新；未证实项保留待核 |
| **推理云 / GPU / 语音 / 图像** | Cerebras 公开价 GPT OSS 120B `$0.35/$0.75`、Qwen 3.8 27B `$0.99/$1.49`，删 Llama 3.1 8B/70B；SambaNova 删 Llama 3.3 70B、补 cached GLM-5.3 0.14 / MiniMax 0.03；Nebius 改 Nemotron 3.5 Super VL `$0.30/$0.90`、Lightning `$0.06/$0.24`，gpt-oss output $0.60 待核；Hyperbolic 推理目录无 Llama，GPU H100 SXM $3.19 / H200 $3.99 / B200 $5.99；Parasail 已有公开 serverless 价，Portkey 无公开价，Wafer/Lepton/STACKIT 拆开待核；DigitalOcean H100 on-demand $4.41、12 月 reserved $1.91、Jev 推理最低 $0.042/M；Scaleway 改逐模型价；GreenPT Starter/Pro/Teams 14 天试用、Pro Max 无试用；Cartesia STT Scale $0.40/hr、Speechmatics Enhanced 预录 $0.75 / 实时 $0.80；Higgsfield up to 75% 至 12/01 00:00 UTC、Magnific 年付 up to 62% 至 12/01 08:00 CET、InVideo up to 60% 至 11/30 08:00 UTC | 10.2 改用 GPT OSS 120B / GLM-5.3 Flash / DS V4.1 Flash 锚点；待核 #9 缩为 Nebius output / Leonardo / Lambda Inference |
| **待核口径** | 新增/保留 Amazon Q 停售传闻（官方仍售卖，直接影响 10.3 首选结论）、Cursor/X Subscription 价格、Azure 初创额度 $150K vs $350K、Together 注册 credit、硅基流动生图价、火山 DS V4.1 口径、OpenCode Gemini 50% off、CommandCode Provider API、GlobalGPT 窗口、AppSumo VIP、Adobe Firefly 403、OVH Batch 5 折、Rev AI 30 天保留 | 冲突处保留官方口径差异，不把第三方转述写成官方事实 |

---

## 2026-11-29 复核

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

---

> [!NOTE]
> 后续每期复核后，在本页顶部追加一个 `## YYYY-MM-DD 复核` 小节，只写本轮真实变动；同时更新总纲顶部「本次变更」的指向日期。完整历史链路：本页 → 总纲「附录 B」→ Git Tag 快照。
