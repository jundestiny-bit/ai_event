<div align="center">

# 📝 变更记录（Changelog）

**只记录每次复核中真实发生变动的定价、额度、窗口与口径；最新状态以主总纲为准**

[![Last Reviewed](https://img.shields.io/badge/最新复核-2026--12--24-2563eb?style=flat-square)](./changelog.md#review-2026-12-24)
[![PR Synced](https://img.shields.io/badge/PR%20同步-12%2F24%20定向复核-16a34a?style=flat-square)](#review-2026-12-24)
[![Archive](https://img.shields.io/badge/历史归档-附录%20B-64748b?style=flat-square)](./AI_PRICING_MASTER.md#附录-b历史变更记录)
[![Status](https://img.shields.io/badge/维护状态-不再更新%20%2F%20停止维护-dc2626?style=flat-square)](#archive-2026-12-25)

[🏠 仓库首页](./README.md) · [📘 主总纲](./AI_PRICING_MASTER.md) · [📋 OpenKodo 价目表](./openkodo-models.md) · [🧭 活动时间线](./AI_PRICING_MASTER.md#九黑五--网一活动时间线)

</div>

> [!NOTE]
> **记录约定**
> 本页仅追加**真实变动或口径修正**的平台，未变动项目不刷屏。历史大版本变更见 [总纲 · 附录 B](./AI_PRICING_MASTER.md#附录-b历史变更记录)，完整历史快照可通过 Git Tag 回溯。

---

<a id="archive-2026-12-25"></a>

## 2026-12-25 停止维护公告

> [!CAUTION]
> 本仓库自 **2026-12-25** 起**不再更新、停止维护**。最后一期数据复核停留在 `2026-12-24`，后续不再追踪或修订定价、订阅与活动变更。

---

<a id="review-2026-12-24"></a>

## 2026-12-24 定向复核：语音限免、Go 模型与服务状态

下列时刻为官方账号发帖的北京时间（UTC+8），不等于每个账号收到更新的时间。

| 北京时间 | 已确认的变化 | 不能据此推定 |
| :--- | :--- | :--- |
| 01:13、01:17；12:23:46 | OpenKodo 披露 1214 上游容量用尽，部分请求变慢；同供应商的 Eco、HY、视频等一度不可用。官方称已将 1214 改道并恢复，随后宣布自部署 1214 开始小范围灰度。[容量公告](https://x.com/OpenKodo/status/2135785774461382846) · [改道说明](https://x.com/OpenKodo/status/2135786899457679662) · [灰度公告](https://x.com/OpenKodo/status/2135954561810698272) | 降低套餐并发是计划，未给新值或生效日；[价目页](https://openkodo.ai/pricing)仍列 Lite / Go / Pro 为 5 / 15 / 30。灰度不是全量切换，也不证明所有路由现已稳定。 |
| 04:10 | OpenRouter：Inworld 的 TTS-2、TTS-2 Flash（语音合成）及 STT-1.5（语音转写）实时路由至 12/31 限免。[活动公告](https://x.com/OpenRouter/status/2135830319697899806) · [免费端点及限制](https://openrouter.ai/inworld/inworld-tts-2-realtime:free) | 免费模型限流，实时接口仍为公开 alpha；未公布精确截止时刻或时区。不是常规付费 ID 永久降价，也不是零留存承诺。 |
| 04:47 | OpenCode [发布说明](https://x.com/opencode/status/2135839794999496852)解释为何准备将 Code Mode 设为默认。 | 这是默认设置变更的预告，不是已经全面启用，更不代表订阅提额或用户任务已节省同样数量的 token。 |
| 08:02 | OpenCode Go [公告](https://x.com/opencode/status/2135888736705753373)及[目录](https://opencode.ai/console/go)列出 SubQ Savant 1.4 / 1.5，均有地区限制。若整月只用其中一款，Go / Go Plus 的标价等值分别为 $30 / $120。 | 两版本和其他模型共用套餐额度，不能叠加。[隐私表](https://opencode.ai/docs/console/go/#privacy)注明不用于训练，但保留 30 天，安全审查可更久。 |
| 08:21 | OpenAI [公告](https://x.com/OpenAIDevs/status/2135893530501685493)与[发布说明](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)确认 ChatGPT / Codex 可生成并叠加音效、环境声、器乐与语音。面向付费 ChatGPT 套餐的网页及桌面端分批推出；ChatGPT 需较高推理档，暂不提供 API。 | 08:24 [Tibo 的 reset button 帖](https://x.com/thsottiaux/status/2135894450614550969)是在给按钮配音，不是 Codex 重置公告。历史公开重置记录也不能证明单个账号的额度。 |

**未计为新优惠**：04:14 的 [Antigravity 年度回顾](https://antigravity.google/year-in-antigravity/)及其[公告](https://x.com/antigravity/status/2135831337936265483)回顾既有手机、桌面及 CLI 产品；没有宣布新的套餐、价格或重置。

<a id="review-2026-12-23"></a>

## 2026-12-23 定向复核

| 平台 | 变动与证据 | 边界 |
| :--- | :--- | :--- |
| [OpenDesign Router 标准 1214](https://router.open-design.ai/models/deepseek-v4-1-flash-1214/)、[Eco 1214](https://router.open-design.ai/models/deepseek-v4-1-flash-eco-1214/)、[未标版本 Eco](https://router.open-design.ai/models/deepseek-v4-1-flash-eco/) | 每百万未缓存输入 / 缓存读 / 输出分别为 $0.06/$0.0012/$0.24、$0.30/$0.006/$1.20、$0.105/$0.0021/$0.42 | 按 95M/855M/50M 估算 $18.726/$93.63/$32.7705 每 10 亿 token；不继承套餐倍率或实扣 |
| [OpenDesign 计费](https://open-design.ai/help/billing/#when-do-credit-limits-reset) | 适用套餐额度及赠额耗尽后自动消耗现有 API Wallet，即使 Auto top-up 关闭 | 仍受模型与接入路径资格约束；仅钱包无可用余额或模型不可用才暂停 |
| [Kimi Code 公告](https://www.kimi.com/code/docs/en/kimi-code/whats-new.html)、[会员规则](https://www.kimi.com/code/docs/en/kimi-code/membership.html)、[公共 API](https://platform.kimi.ai/docs/pricing/chat) | 12/21 发布 `k3.2-flash`，旧 Andante / 新 Plus 及以上可用 Kimi Code Key 接入 Codex、OpenCode；新旧档均取消周限 | 共享 5h / 月额度，新 Go 无 Code 额度；公共 `kimi-k3.2-flash` 自助按量尚未开放 |
| [INTELLECT-4](https://openrouter.ai/prime-intellect/intellect-4)、[免费 ID](https://openrouter.ai/prime-intellect/intellect-4:free)、[公告](https://x.com/OpenRouter/status/2134146781516882116) | 12/19 上架；每百万未缓存输入 / 缓存读 / 输出 $0.10/$0.01/$0.40；免费版留存用于改进 | 付费 ZDR 选项非 Verified ZDR；非 1017 / 1214 |
| [Tinfoil 1214](https://tinfoil.sh/models/deepseek-v4-1-flash-1214)、[OpenRouter TEE](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214:tee) | Tinfoil 直连与 TEE Tinfoil 路由同价 $0.60/$0.01/$1.45 | 直连 SDK / Proxy 客户端验证 enclave，OpenRouter 由网关验证；勿以 TEE 等同端到端零留存 |

<a id="review-2026-12-22"></a>

## 2026-12-22 定向复核

| 平台 | 变动与证据 | 边界 |
| :--- | :--- | :--- |
| [CodingPass 定价](https://codingpass.ai/pricing) | Go 首月 $10、续 $15；Plus / Pro 常规 $40 / $110。年付依次 $150 / $400 / $1,100；个人档累计 18 / 27 / 33 款 | Plus / Pro 活动价 $30 / $100：页面价格卡称首月优惠，FAQ 称连续订阅锁价；不推定个人续费 |
| [CodingPass 公告](https://codingpass.ai/changelog)、[额度表](https://codingpass.ai/usage-limits) | Sonnet 5.6 从 Go 起，Opus 5.6 从 Plus 起；订阅与付款新增支付宝 | 公告仅列 Plus / Pro / 团队，Go 以现行目录和额度表交叉核实；是共享额度，不是额外赠送 |
| [OpenKodo Sonnet](https://x.com/OpenKodo/status/2135290998188372368)、[Opus](https://x.com/OpenKodo/status/2135232989382803815) | Sonnet 5.6 全套餐可访问；Opus 5.6 单独八折至 12/25，输入 / 输出 $3.20 / $16 每百万 token | Sonnet 是否套餐抵扣、Opus 截止时刻及缓存价未确认；保留历史接口快照与评分 |

<a id="review-2026-12-21"></a>

## 2026-12-21 定向复核

| 平台 | 变动与证据 | 边界 |
| :--- | :--- | :--- |
| [OpenKodo 官方首页](https://openkodo.ai/) | 12/21 页面当前将目录标为 **48 models**，并列出 DeepSeek V4.1 Flash 1214 为 “New”；这是官网当前目录计数的新快照 | 仓库已有的机器可读套餐接口快照仍是 12/16 的 46 款；公开 `/models` 页由前端动态填充，无法从静态抓取取得逐模型差异。48 与 46 的采样时点/范围不同，暂不补写两个未识别模型，也不把首页计数当作账户可用性证明 |
| [OpenCode v2.6.6](https://github.com/anomalyco/opencode/releases/tag/v2.6.6) | 12/20 发布：Web / 远程服务器支持实验性 GUI 插件，并改进桌面侧栏与工作区分组 | 客户端功能更新，不是 Go 额度、价格或模型权益扩容；不调整现有评分与额度表 |
| [CodingPass 官方定价](https://codingpass.ai/pricing) | 12/18 原早鸟结束；新订 Go 首月 $10、随后 $20/月，Plus / Pro 分别为 $30 / $100 限时锁价、$50 / $130 常规定价。[官方更新日志](https://codingpass.ai/changelog)确认滚动 ID `deepseek-v4.1-flash` 在 Go / Plus / Pro / Team 已运行 1214；12/21 新增 Ember、Hy4 Flash 与 Helium | 12/18 是公告日，不是实际切换时刻。Go 的 $40/月单模型上限不叠加 $60 共享池；不以 1017 旧跑分推断 1214 表现 |

详细边界与来源见 [OpenKodo 目录复核](./openkodo-models.md#openkodo-2026-12-21)。

---

<a id="review-2026-12-20"></a>

## 2026-12-20 定向复核

| 平台 | 变动与证据 | 边界 |
| :--- | :--- | :--- |
| [OpenCode 2.6.4](https://github.com/anomalyco/opencode/releases/tag/v2.6.4) | 桌面恢复会话侧栏，Web 支持 iOS 17.4+ Safari，CLI 默认保留长工具输出头尾 | 客户端更新，不是 Go 额度扩容；不要求改现有 RTK/hooks |
| [Command Code Session ID](https://commandcode.ai/docs/provider#session-id) | GOAT/Pro/Max 自北京时间 12/23 08:00 起缺少 Session ID 返回 400 | Decision 与图片生成例外；未接入其自定义网关则不影响现有路由 |
| [OpenKodo](https://x.com/OpenKodo/status/2134276856732143948) | 12/19 DDoS 中断后官方宣布恢复 | 未逐模型确认恢复，不推断 Go/Ultra Fast 权益 |
| [NextReset](https://nextreset.org/) | 12/20 06:21 标记 Codex 公开重置完成 | 不是账户级证明，仍需 Codex Usage 实测 |
| [OpenAI Developers](https://x.com/OpenAIDevs/status/213404880952961449) | 展示 Mac 菜单栏呼出 Dot 的快捷操作 | 客户端能力展示，不涉及额度重置 |

详细证据与未证实项见 [定向审计](./audits/2026-12-20-targeted-audit.md)。

---

<a id="review-2026-12-19"></a>

## 2026-12-19 上午复核（截至北京时间 08:43）

| 时间（北京） | 平台与变动 | 使用边界 |
| :--- | :--- | :--- |
| 12/18（官网发布日期） | [Vercel Token Pass](https://vercel.com/docs/ai-gateway/token-pass#plans-and-multipliers) 改为 Hobby / Pro 均可购买的 $5、$20 两档；普通 Flash 1214 分别折合 $50、$100 / 完整账期 | 不是每个模型各领一份。基础档每个固定 5 小时窗口可用月额的 20%，Plus 不限 5 小时；首期按比例。见[总纲](./AI_PRICING_MASTER.md#vercel-pass-2026-12-19) |
| 12/19 00:05 | [OpenKodo](https://x.com/OpenKodo/status/2133956895669194965) 宣布 Flash 1214 Ultra Fast 已向随机选中用户开放，不另收费 | 未承诺全量上线时间或保底速度；不调整套餐计价表 |
| 12/19 00:19 | [OpenDesign](https://x.com/OpenDesignHQ/status/2133960314031087701) 说明 Seedance 2.6 宣传的最低有效价 $0.0253/秒：Ultra 档、首发 7 天五折，且用足 $2,000 额外点数 | 不是 Go 单价、无条件现金价，也不外推给 Flash 版 |
| 12/19 00:21 | [OpenAI 公告](https://x.com/OpenAI/status/2133960979360985268)发布 GPT-Live-1.2：支持边说边听、同时看实时画面；ChatGPT 新增 15 种语音 | [适用范围](https://openai.com/index/introducing-gpt-live-1-2/)：Plus / Pro / Business / Enterprise 默认语音模型，iOS / Android 支持摄像头和共享屏幕；Free / Go 默认 Quip。API 单独计费 |
| 12/19 01:44 / 02:17 | [Antigravity 负责人](https://x.com/_mohansolo/status/2133981701261189459)称 Helium 相对 Hydrogen 单任务最多少耗 30% 配额；[官方账号](https://x.com/antigravity/status/2133990061561553301)确认向全部用户逐步开放 | [官方模型文档](https://antigravity.google/docs/models/)列为全档可用。30% 不是保证每次节省，更不是增加或重置账户配额 |
| 12/19 04:55 | [ChatGPT](https://x.com/ChatGPT/status/2134029835479499198) 宣布 Windows 版 Skydive 与桌面节日试用。合资格 Plus、Business Standard 默认速度每周最多 60 分钟 | [活动条款](https://help.openai.com/en/articles/20001753-skydive-holiday-promo)：从首次使用起每 7 天重置，与 Codex 额度独立；Plus 不含 EEA、英国、瑞士，Business Standard 以服务地区为准。分批开放，北京 2027/01/03 02:00 截止 |
| 12/19 05:30 起 | [Vercel 节日组合](https://vercel.com/docs/plans/pro-plan/holiday-bundle)：符合条件的团队首月 Pro + 基础 Token Pass 合计 $10；保持两项订阅会自动续费 $25/月，另计用量与税 | 每个用户一次；已付费 Pro 的现有团队、已有 Token Pass 的 Hobby 团队不合格。北京 2027/01/04 15:59 截止；Hobby 可单买 $5 Token Pass，无须升级 Pro |

<a id="review-2026-12-18"></a>

## 2026-12-18 上午复核（北京时间）

| 平台 | 变动 | 使用边界 |
| :--- | :--- | :--- |
| [Mistral](https://mistral.ai/news/mistral-5/) / [OpenRouter](https://openrouter.ai/mistralai/mistral-5-flash) | 原厂发布 Nano、Flash 预览；OpenRouter 标准路由 Flash 输入 / 输出 $0.105 / $0.30 每百万 token，为原厂 Flash 的五折 | 欧洲区域端点价格不同，促销结束日未公布。[原厂 / 聚合 / 缓存价格](./AI_PRICING_MASTER.md#mistral-5-preview) |
| [CommandCode](https://commandcode.ai/models) | SubQ 免费窗口已结束；旧免费页现转至目录，常规版输入 / 输出 $0.10 / $0.50 | Crux Alpha 仍单列 Free 至北京 12/22 08:00；不推断旧免费 ID 的回退行为 |
| [Vercel AI Gateway](https://vercel.com/changelog/audited-zdr-is-now-live-on-ai-gateway) | 12/17 上线 Audited ZDR。首批独立审计服务商为 Baseten 和 Modal；Strict 的故障转移也不能跳出已审计范围 | Standard 不是“全供应商均经独立审计”；不由公告推定账户已开启 |
| [Google Antigravity](https://x.com/antigravity/status/2133725794681725145) | 网页远程会话新增语音、文件预览和旁问；[Remote Agents 文档](https://antigravity.google/docs/remote-agents/)列出个人 AI Pro / Ultra 等适用方案 | 个人账号分批开放；线上云会话不是对整台电脑的远程控制，不代表 Google AI Pro 重置额度 |
| [OpenCode 2.6.0](https://github.com/anomalyco/opencode/releases/tag/v2.6.0) / [2.6.3](https://github.com/anomalyco/opencode/releases/tag/v2.6.3) | 2.6.0 支持默认两层子代理委派，终端可看子代理花费；2.6.3 恢复桌面 Home 会话列表及实验性 MCP Apps | 桌面会话数据库升级前应备份；升级客户端不增加 Go 额度 |
| [Claude Code 2.1.352](https://github.com/anthropics/claude-code/releases/tag/v2.1.352) | 修复工作流代理在用量恢复后从头执行的问题，现可接续原进度 | 修复的是恢复行为，不是一次全体用户额度重置 |
| [Vercel Agent Plugins 1.1](https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents) | 12/16 公布可移植 hooks，首批客户端包括 Codex、Copilot、Antigravity 等 | 仅针对兼容客户端和插件；不表示既有本地 hooks 已迁移 |

<a id="review-2026-12-17"></a>

## 2026-12-17 增量复核（北京时间）

### 下午补核

| 平台 | 新口径 | 影响 |
| :--- | :--- | :--- |
| OpenKodo | [13:00 暂停 Amex 支付](https://x.com/OpenKodo/status/2133426976715325825)；[14:28 预告将暂停接收来自中国的新用户](https://x.com/OpenKodo/status/2133449284045713689) | 新用户限制未列生效时刻，官方称现有用户不受该限制；支付暂停另计。[附录](./openkodo-models.md#openkodo-access-2026-12-17)另列延迟反馈与钱包实测 |
| [OpenScale](https://openscale.so/changelog) | 补录 12/16 14:30 的 Flash 0910 / 1017 固定 ID 退役。普通版、Fast 分别转至各自的滚动 ID | [版本表](https://openscale.so/models/deepseek-v4.1-flash)分别标为 1214、1017。旧配置即使调用成功，也不能保证复现旧版本 |
| Jev 1.16 | [Vercel](https://vercel.com/changelog/typesafe-ais-jev-1-16-now-available-on-ai-gateway) 半价至 12/31；[OpenRouter](https://openrouter.ai/typesafe/jev-1.16) 同样展示半价，但服务商表仍列原价 | 两站活动标价均为每百万输入 $0.021、输出 $0；截止日期不跨平台套用 |
| [OpenRouter · Sage 2](https://openrouter.ai/levanto/sage2) | 12/17 上架文本决策模型，每百万输入 / 输出 $0.10 / $1 | 返回选项、概率或分数，不用于生成聊天回复 |

### 上午复核

| 平台 | 新口径 | 影响 |
| :--- | :--- | :--- |
| [Cline](https://cline.bot/) · [Replit 收购公告](https://x.com/pirroh/status/2133232238393503949) | 12/16 停止新注册，下月不自动续费；已有 Credits / ClinePass 可用至 **2027/01/15**，未公布具体时刻与时区 | 原 $9.99/月不再作为新订阅推荐。退款按控制台政策；ClinePass 用户将获 1 个月 Replit Pro 免费券，开源本地客户端仍可用 |
| [Codex 桌面版](https://x.com/OpenAIDevs/status/2133268232807358505) | 未指定审批设置时默认 **Approve for me**；保留用户及 Business / Enterprise 管理员已选设置 | 使用 ChatGPT 登录时，不占用量的是自动审核本身，不是整个任务 |
| [Claude Code 2.1.349](https://github.com/anthropics/claude-code/releases/tag/v2.1.349) / [2.1.350](https://github.com/anthropics/claude-code/releases/tag/v2.1.350) | 2.1.349 向 Pro / Max / Ultra 开放 MCP 事件订阅测试，须主动启用；支持单独指定搜索模型。2.1.350 修复可靠性问题 | 权限与版本更新，未见加量公告 |
| [Gemini Live 发布](https://x.com/OfficialLoganK/status/2133291819282886742) | [Live 1](https://aistudio.google.com/docs/pricing#gemini-live-1) 音频按输入 / 输出 token 计；[Duplex 1](https://aistudio.google.com/docs/pricing#gemini-live-duplex-1) 纯音频 $0.09/分、带视频 $0.105/分，思考 token 另计 | Duplex 连接后静音也计时。两款均有免费层，不能据此推定零留存。另：[Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) 仅向获批的 Fairwind Beacon 防御合作伙伴开放 |
| [OpenDesign TV 发布](https://x.com/OpenDesignHQ/status/2133171311048589313) | [开源工作流](https://github.com/nexu-io/opendesign-tv) 的 HappyWan / MAGI-2 标准组合，60 秒示例预算约 $3.00–5.10 | 不等于远程生成免费，也不等于订阅包含全部模型 |
| [OpenRouter · Meta](https://openrouter.ai/meta/) | Muse Image 2 为 $0.01/张，Muse Video 2 为 $0.08/秒起 | 单独按图像与视频计费；与 Ember 文字模型不同 |
| [OpenRouter · Raven 1](https://openrouter.ai/langchain/raven-1:free) | OpenRouter 在 X 宣布免费至 **12/31**，未公布截止时刻 / 时区 | 使用 `langchain/raven-1:free` 评估代理记录，不是免费聊天模型 |
| [Vercel AI Gateway](https://vercel.com/changelog/quiverai-arrow-2-5-and-arrow-2-5-telos-now-available-on-ai-gateway-for-free) | [Arrow 2.5](https://vercel.com/ai-gateway/models/quiverai/arrow-2.5) 限免至 **12/18**，未列时区；[Telos](https://vercel.com/ai-gateway/models/quiverai/arrow-2.5-telos) 价目页显示 $6 / $30 每百万输入 / 输出 token | 只将普通版纳入免费预算 |
| [Meta 直连](https://dev.meta.ai/docs/pricing-rate-limits.md) · [CommandCode](https://commandcode.ai/models/subq-savant-1-4-free) | 北京 00:00 Spark 1.2 / 1.3 Contributor 按量 ID 已停用；16:00 SubQ Savant 1.4 本轮限免到期 | 前者需手动迁移至标准 ID，后者仅适用 CommandCode。本轮未发起付费调用 |

[返回总纲](./AI_PRICING_MASTER.md#latest-change-2026-12-17) · [查看截止时间线](./AI_PRICING_MASTER.md#91-近期截止与活跃窗口)

---

<a id="review-2026-12-16"></a>

## 2026-12-16 增量复核（北京时间）

### 晚间补核

| 平台 | 新口径 | 影响 |
| :--- | :--- | :--- |
| [OpenKodo](https://openkodo.ai/docs/billing) | [套餐公告](https://openkodo.ai/announcements/plan-upgrade-2026-12)与计费文档现统一为 5 小时 15%、7 天 30%。Lite、Go、Pro 分别为 $9 / $18、**$18 / $36**、$37.50 / $75 | Go 上午的 $20 / $30 已被替代。1017、1214 共享 $120 月等值，切换时短窗口仅在剩余月额度内重算；[隐私条款](https://openkodo.ai/docs/privacy)已分别列明两版内容零留存 |
| [OpenDesign](https://open-design.ai/zh/pricing/) | Flash 1214 的 Go / Go Plus 月等值 **$140 / $190**，谷价活动周 **$71.43 / $95.24** | 非赠额，不改变重置时间。常规窗口见下方上午记录，Eco 不代指 1214 |
| Ember 1.1 | [Meta 直连](https://dev.meta.ai/docs/pricing-rate-limits.md)北京 15:59 限免结束；[OpenRouter 免费 ID](https://openrouter.ai/meta/muse-ember-1.1:free)下午曾提示 12/16 退役，晚间只见免费标价，实际可用性未核 | 不共用截止时刻。[OpenKodo](./openkodo-models.md#openkodo-catalog-2026-12-16) 期后按钱包计费，未作付费调用 |
| [Vercel Token Pass](https://vercel.com/changelog/deepseek-v4-1-flash-1214-is-now-available-in-token-pass) · [B.AI](https://docs.b.ai/zh-Hans/llmservice/models/deepseek-v4-1-flash/) | 补录 12/15 Vercel Flash 别名已转 1214；B.AI 无后缀仍为 1017，两版均列[限时 5 折](https://docs.b.ai/zh-Hans/llmservice/promotions-and-pricing-notices/) | 同一模型别名不可跨平台推断版本；B.AI 优惠余额不足可按原价计费 |
| [腾讯云个人版](https://cloud.tencent.com/document/product/1823/140042) | 托管 1017 三折已于 12:00 结束 | 托管 1214 三折至 12/31 12:00 |

### 上午复核（历史快照，OpenKodo 短窗口以晚间为准）

| 状态 | 平台 / 模块 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| ⚠️ | **OpenKodo** | [套餐新规](https://openkodo.ai/announcements/plan-upgrade-2026-12)：Lite / Go / Pro 月上限 $60 / $120 / $250；Go 的 5h / 7d 上限 $25 / $50 → **$20 / $30**。Max / Ultra 停新购，老客可续费，含到期后 7 天宽限 | 前三档旧订户可提前整体切换，否则下次月度重置生效。[10:12 公开接口](./openkodo-models.md#openkodo-catalog-2026-12-16) 47 → 46 款，Ember 1.1 已标仅钱包，实扣待核 |
| 🆕 | **OpenCode Go** | [展示页](https://opencode.ai/console/go) 30 → 31 款；[接口](https://opencode.ai/inference/go/v1/models)另列 Flash 1214 Fast。普通 / Fast 月等值：Go **$100 / $20**，Plus **$200 / $80**，Teams 每人 **$105 / $25** | Fast 同时段单价为普通版 2 倍。相同用量下，三档消耗的共享额度占比分别约为普通版的 10 / 5 / 8.4 倍 |
| ✅ | **OpenCode Console** | [映射](https://models.opencode.ai/providers/opencode/)和[价目](https://opencode.ai/docs/console/models/#pricing)已列 1214 普通、Fast、Ultra Fast 与 Free | 普通 4 折，Free 仅限客户端；按量路由不与 Go 叠加。Ember / SubQ 仍标限地区、限时，另有每日请求上限 |
| ✅ | **OpenDesign** | [计费说明](https://open-design.ai/help/billing/#when-do-credit-limits-reset)明确 Go 标准 Flash **$10 / 5h、$30 / 7d**，Eco **$18 / 5h、$55 / 7d** | $220 取 Eco 上限；Plus、Pro、Max 在 Coding Plan 耗尽后自动使用剩余旗舰额度。[年末活动](https://open-design.ai/model-credits/)补续订资格、旗舰折扣与 API 充值赠额 |
| ⏰ | **腾讯云** | [个人版活动](https://cloud.tencent.com/document/product/1823/140042)托管 1017 的 3 折改至 **12/16 12:00**；托管 1214 的 3 折与 Kimi K2.8 Preview 的 8 折至 **12/31 12:00**（北京） | [峰谷表](https://cloud.tencent.com/document/product/1823/133811)分列两版托管与原厂直供；原厂直供无此 3 折。原 12/15 切换示例不再适用 |
| 🆕 | **阿里云百炼** | [Token Plan 个人及团队版](https://help.aliyun.com/zh/model-studio/token-plan-product-updates)均已上架独立 1214，限时 22:00–次日 08:00 五折 | [个人版](https://help.aliyun.com/zh/model-studio/token-plan-personal-overview) Lite / Essential 新客价 ¥19.5 / ¥39.5 至北京 2027/01/01 00:00，关联账号均须未购过个人版 |
| ⏰ | **CommandCode** | [活动表](https://commandcode.ai/docs/resources/pricing-limits)：SubQ 1,000 次/日，至北京 12/17 16:00；Crux Alpha 500 次/日，至北京 12/22 08:00。Ember 原限免日期已过 | [Go 不含 Provider API](https://commandcode.ai/docs/provider#errors)，额外点数也不解锁。[1214 卡片](https://commandcode.ai/models/deepseek-v4-1-flash-1214)显示的仍是无版本后缀 ID |
| 🆕 | **ClinePass** | [官方说明](https://docs.cline.bot/getting-started/clinepass)列 $9.99/月，支持 IDE、CLI 和外部 API，限额按滚动 5 小时、自然周、自然月计算 | 与免费客户端、按量和 BYOK 分开，未公布固定美元额度，1017 和无版本 ID 并列，不推定已切 1214 |
| ✅ | **Flash 1214 按量 API** | 每百万输入 / 缓存读 / 输出：[Together](https://www.together.ai/pricing) $0.24 / $0.0048 / $0.96；[Fireworks](https://fireworks.ai/models/deepseek-ai/deepseek-v4p1-flash-1214) $0.15 / $0.003 / $0.60；[Modal](https://modal.com/library/deepseek/deepseek-v4-1-flash-1214) $0.25 / $0.005 / $1，[Fast](https://modal.com/library/deepseek/deepseek-v4-1-flash-1214-fast) 翻倍 | [Perplexity](https://docs.perplexity.ai/docs/orchestrator/models)独立 1214 收 $0.30 / $0.006 / $1.20，不能套用旧 ID 限免。均为公布价格，非实扣 |

---

<a id="review-2026-12-15"></a>

## 2026-12-15 复核（Flash 1214 迁移、Groq 限流与用量窗口）

| 状态 | 平台 / 模块 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| 🆕 | **OpenKodo** | [早间仅钱包](https://x.com/OpenKodo/status/2132540763829657913) → [09:00 更新](https://x.com/OpenKodo/status/2132642004568051967)：1214 已开放套餐，Lite / Go / Pro 单模型月等值 **$40 / $100 / $250**；较早的[公开目录](https://openkodo.ai/models)快照为 39 款 | 混用共享，不是赠金。[Max / Ultra 计划停售](https://x.com/OpenKodo/status/2132486061305831505)，现有订户据称不受影响；两档续订规则及跨账户适用性待核，不调整评分 |
| ⚠️ | **OpenKodo（`46 → 47` 款 · 维持 `42 / 2.1★`）** | `12/15 10:35` 实测：① **`08:52` 新上 `deepseek-v4.1-flash-1214`**（`$0.30 / $1.20`，谷时 `$0.15/$0.60`，实测非谷时 `0.98×`）；② **`gpt-6.3-astra` 从 `5.24×` 翻倍涨回 `10.00×`**（等效 `$80/$400`）；③ **`plan_promo`（原 Max 20% off）接口变为 `None`** | 同步两仓 [openkodo-models.md](./openkodo-models.md)，维持 `42 / 2.1★` 避坑观察 |
| ✅ | **DeepSeek / OpenCode** | [官方 API](https://api-docs.deepseek.com/updates/#deepseek-v41-flash-1214-update) 同名同价升级 1214。[Go 普通版](https://models.opencode.ai/providers/opencode-go/) 和 [Console Fast](https://models.opencode.ai/providers/opencode/) 指向 1214，后者每百万输入 / 缓存读 / 输出 **$0.60 / $0.012 / $2.40** | 基础 Go 月等值 $100；Console 普通、Free、Ultra Fast 仍标 1017 |
| 🆕 | **OpenDesign** | [额度规则](https://open-design.ai/model-credits/)确认 1214 标准版按 **0.5×**，含在符合条件的年末限时不限量活动中 | Eco **0.27×** 不等于已升级；[API 2 折](https://go.open-design.ai/models/deepseek-v4-1-flash-1214/)单列，实扣待核 |
| ✅ | **腾讯云 / 千帆** | [TokenHub 原厂直供](https://cloud.tencent.com/document/product/1823/130051)已列 1214，托管 1017 另列；[千帆](https://cloud.baidu.com/doc/qianfan/s/Kmh4stnjp)公布 1214 文本生成 API V2 | 不将腾讯云托管 1017 的 3 折套到原厂；不推定千帆订阅同步 |
| ⏰ | **Cloudflare / Vercel** | [Workers AI](https://developers.cloudflare.com/changelog/post/2026-12-14-deepseek-v4.1-flash-1214-workers-ai/) 1214 同价，默认 20 / 50 RPM；12/28 起旧 1017 ID 自动转 1214 | Workers Paid / 预付网关点数；[Vercel 1214](https://vercel.com/ai-gateway/models/deepseek/deepseek-v4.1-flash-1214) 不适用免费点数 |
| ✅ | **Groq 免费层 · 解除 #20** | [官方表](https://console.groq.com/docs/rate-limits)已改：GPT OSS 20B / 120B、Qwen3.8 27B 各 **10 RPM / 100 RPD**，仍为 8K TPM / 200K TPD；Whisper Large v3 / Turbo 各 10 RPM / 100 RPD | 音频各 **30 分钟/小时、2 小时/日**；实际以组织 Limits 为准 |
| 🧾 | **OpenAI** | [共享额度](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)自 12/14 分批推出：Plus / Business Standard 同时看 5 小时与周限，Pro / Business Premium 只看周限 | Instant 纯文字和 Dot 自行处理不扣此池，另行启动的 ChatGPT / Codex 任务计入 |
| ⏰ | **Meta** | [直连限免与切换](https://dev.meta.ai/docs/pricing-rate-limits.md)：Ember 1.1 限免期 150 RPM / 3M TPM，至北京 12/16 15:59；北京 12/17 00:00 起 Spark 1.3 / 1.2 Contributor 按量 ID 停用 | Model API 与 Muse Code 按量须手动换标准 ID，费用不同；Muse Code 订阅不受此次停用影响 |

---

<a id="review-2026-12-14"></a>

## 2026-12-14 复核（OpenKodo 中立恢复评分 `42 / 2.1★` + 周一实测 + 13:54 北京时间补核）

| 状态 | 平台 / 模块 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| ⚠️ | **OpenKodo（恢复 `42 / 2.1★` · 避坑观察）** | `12/14 09:32` 周一实测：`DS Flash` 恢复非谷时 `0.98×`、`hy4-flash` `1.00×`、`glm-5.3-flash` `1.27×`、`muse-ember-1.1` 仍 `0 micros`；但 `gpt-6.2-astra` 仍 **`10.00×`**、`gpt-6.3-astra` **`5.24×`**、`gpt-6-luna` 仍 **`404`**。结合目录稳于 `46` 款及新增 `Lite/Ultra`，按海外 6 维标尺中立恢复 **`42 / 100`（`2.1★`）** | 量化呈现在 [ai-subscription](https://github.com/jundestiny-bit/ai-subscription) 与 [AI_PRICING_MASTER.md](./AI_PRICING_MASTER.md#openkodo-review)，保留完整风险提示 |
| 🆕 | **OpenDesign 年末活动** | [Go 活动与 FAQ](https://go.open-design.ai/#faq)：Pro / Max 首年 `$720 / $1,200`，续费 `$1,200 / $2,400`；Ultra 三档促销月付 `$300 / $450 / $600`，首年年付折合每月 `$200 / $300 / $400` | 年费一次扣；10 款指定模型限时不限量，只有最高档年付 365 天，Claude / GPT 仅折扣 |
| ✅ | **MiniMax M Plan · 补核** | [套餐说明](https://platform.minimax.io/docs/m-plan/intro)：DeepSeek V4.1 Flash 在 Go / Explore / Build 只计周额度，Scale 仍是全模型仅周限；[错峰规则](https://platform.minimax.io/docs/m-plan/off-peak-offer#offer-rules)：按 DeepSeek 闲时半额扣减 | MiniMax Code 或 Plan API Key；覆盖 M Plan / Token Plan 和购买的 Credits。自家模型另有时段，且仅限 MiniMax Code 内订阅额度。 |
| ✅ | **CodingPass 退款** | [官方条款](https://codingpass.ai/refund-policy)：每笔订阅付款后 14 天内申请且用量 ≤ 该笔覆盖首月额度的 5% | 年付不按全年额度算；重置卡、团队额外用量除外 |
| 🔍 | **Groq 免费层 · 更正 12/13 记录** | 三款文本模型[官方表](https://console.groq.com/docs/rate-limits)仍列 `30 RPM / 1K RPD`；[收件人转述](https://note.com/zeroyen_ai_lab/n/nf81f8fd74194?hl=en)称 `12/14` 调整为 `10 RPM / 100 RPD`，未说明 token 上限 | 重新列为待核 #20；以组织 Limits 为准，不能拼接为已生效的四项上限 |
| 🟡 | **腾讯云个人 Token Plan** | `12/15 12:00` 北京时间，[积分折扣](https://cloud.tencent.com/document/product/1823/140042)与[高峰时段](https://cloud.tencent.com/document/product/1823/133811)同时结束；托管 1017 在 §五示例中为 `3,745.2 → 6,242 → 12,484` 积分 / 十亿 tokens | 中午先转常规空闲价，14:00 进入常规高峰。非现金价格，不适用于原厂直供 |
| ✅ | **火山方舟个人版** | `kimi-k2.8-preview` 列为长期：[Coding Plan](https://console.volcengine.com/ark/region%3Acn-beijing/docs/coding-plan-personal-model-discount) 可用量等效 6 折，[Agent Plan](https://docs.volcengine.com/docs/ark/agent-plan-personal-model-discount?lang=zh) 系数 `4.8` | 不把模型抵扣写成订阅降价；另补 Flash 与 Economy 的口径差异 |
| 🟡 | **Gemini Developer API / SubQ** | [Argon 转 Carbon](https://aistudio.google.com/docs/whats-new-gemini-4-carbon#migrate-from-gemini-4-argon)同价但不支持显式缓存；[SubQ 直连](https://subq.ai/)标注免费日期 `12/13` 已过，[模型表](https://docs.subq.ai/using-the-api/models/#subq-savant-14)仍标 Free | Gemini 迁移前排查显式缓存引用；SubQ 期后收费或延期均待核 |
| ✅ | **OpenKodo 并发与状态页** | [Ember 1.1 单并发](https://x.com/OpenKodo/status/2132175400457617774)；[状态页](https://openkodo.ai/status)展示分档性能中位数，详见[附录 A](./openkodo-models.md) | 不据速度反馈推断 Hy4 Flash 已解除限流，保留上午评分与实测 |

---

<a id="review-2026-12-13"></a>

## 2026-12-13 复核（12/13 窗口推进、6 项待核解除与全网新活动补充）

| 状态 | 平台 / 模块 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| 🆕 | **OpenKodo Ultra（晚间补核）** | [官方上线](https://x.com/OpenKodo/status/2132033814168023445) · [定价](https://openkodo.ai/pricing) `$500/月`，最高 `$6,250`，500 并发、250 Key；Astra 订阅期锁价扩至 Max / Ultra。[Ember 1.1](https://x.com/OpenKodo/status/2132038351289201058) 目前免费，积分制尚在设计 | [附录 A](./openkodo-models.md)区分 Flash 1017 / Eco / GLM-5.3；不把 Max 的 Astra `$250` 或首月 8 折套用至 Ultra |
| ✅ | **OpenAI（晚间补核）** | [Tibo](https://x.com/thsottiaux/status/2131981965352116608)说明 Astra 3 倍用量并非限时；[付费重置](https://help.openai.com/en/articles/20001507-paid-weekly-work-and-codex-rate-limit-resets)仅限符合条件的个人 Plus / Pro | 付费重置不叠加，非 Business 权益；[Enterprise Dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot#how-are-dots-priced) 自 `2027/01/14` 起计费，委托 Work / Codex 另计 |
| ✅ | **Gemini 4（晚间补核）** | [Argon → Carbon](https://aistudio.google.com/docs/whats-new-gemini-4-carbon#migrate-from-gemini-4-argon) `12/15` 自动迁移，四个服务档单价各自不变 | 思考 token 也计费；Interactions API 关闭缓存写入须逐轮设置 |
| 🆕 | **开发工具与免费层（晚间补核）** | [Factory Droid](https://factory.com/pricing) 个人四档，Free 可连 [Vercel 网关](https://vercel.com/changelog/use-your-ai-gateway-credits-in-factory)；[Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/set-session-limit) 预览会话预算最低 30 点 | 免费连接不等于免费推理；Vercel 的 [Flash 1017](https://vercel.com/ai-gateway/models/deepseek/deepseek-v4.1-flash-1017) 和 [Fast](https://vercel.com/ai-gateway/models/deepseek/deepseek-v4.1-flash-1017-fast) 均须用已购点数；CLI 预算不是硬性止付 |
| 🔄 | **OpenCode Go / Console** | [Go 目录](https://opencode.ai/console/go) `31 → 30` 款；[Go 文档](https://opencode.ai/docs/console/go/)也未再列 Flash Fast。另有 [Muse Ember 1.1 Free](https://opencode.ai/docs/console/models/) 限地区、有独立日限，不训练但留存 30 天 | 不再按旧 Fast 额度预算；未据目录变化判定接口停用 |
| 🆕 | **OpenKodo** | [Astra 半价](https://x.com/OpenKodo/status/2131745336968561129)输入 / 输出 `$4 / $20` 每百万 tokens，[官网](https://openkodo.ai/pricing)标至 `12/15`，首发公告列 Max 锁价（晚间扩至 Ultra）；[公开目录](https://openkodo.ai/models) 38 款，Ember 标 `Free [Dec 16, 2026]` | [接口快照](https://github.com/jundestiny-bit/ai-subscription/blob/7fbae9a26725f5a69dc248decc9d222653664787/openkodo-models.md#L31-L32) 46 款，Go 估算与旗舰限制不一致；不推断账户权限或实扣 |
| 🔄 | **CommandCode / Vercel** | [CommandCode](https://commandcode.ai/docs/resources/pricing-limits) Ember 用 `:free` ID，启动会话需有 `$1` 点数；[Vercel](https://vercel.com/changelog/muse-ember-1-1-now-available-on-ai-gateway-for-free) 用普通 ID，均标至 `12/15`。CommandCode [GPT-6.3 Astra](https://commandcode.ai/models/gpt-6-3-astra) 订阅需 Max 起 | Vercel 随后自动计费；[CommandCode Go](https://commandcode.ai/docs/provider#errors) 内含额度不能抵 Provider API |
| 🆕 | **DeepSeek V4.1 Flash 免费入口** | [Zro](https://zro.moonmath.ai/pricing) 有免费日额度，数值未公开；[dl.new](https://dl.new/pricing) 标约 `10M/周`（假设 95.5% 缓存），[条款](https://dl.new/terms)另列一次性试用 | Zro 免费请求可留存，dl.new 以账户重置规则为准；不纳入评分 |
| 🟡 | **Gemini 4 Developer API** | [2027/01/12 隐式缓存新规](https://aistudio.google.com/docs/caching#gemini-4-caching-pricing-changes)：新写入的合格输入总价 `1.25×`，命中仍 `0.05×`，默认最短 5 分钟 | 单次请求可关闭新写入；不把所有未命中都当成写入，Batch 暂不变 |
| ⚫ | **12/13 已过时刻窗口** | **Qoder 国际版 M4 每日免费**（`12/13 00:00` 北京止；`0.16×` 为活动期超额价，期后待核）、**CommandCode `subq-savant-1.4:free`**（`12/13 08:00` 北京止）、**EvoLink Seed Audio 1.5 4.7 折**（`12/13 13:00` 北京止）按期结束；**SubQ Savant 1.4 直连**标免费至 `12/13`（时刻/时区未公布，标 `🔴 今日截止`） | 勿再按 0 费率/4.7 折预算；`muse-ember-1.1:free` 仍至 `12/15` |
| 🟡 | **Groq 免费层收紧（12/14 生效）** | `12/14` 起免费层由 1,000 RPD 降至 **10 RPM / 100 RPD / 8K TPM / 200K TPD**（Whisper 100 RPD / 30 min·h / 2 h·d）；按量价 `gpt-oss-20b` `$0.075/$0.30`、`120b` `$0.15/$0.60`、`qwen3.8-27b` `$0.80/$4.00` | 解除待核 #20；免费开发测试需控制并发与日调用量。**此项已由 [12/14 复核](#review-2026-12-14)更正，非已确认的统一限额** |
| ✅ | **第十二章待核解除（#11/#13/#15/#17/#18/#21）** | **智谱 GLM-5.4** 国内 API 确认 `¥8 / ¥28 / ¥2`（输入/输出/缓存，1M 上下文）；**Grok X Subscription** 确认 5 档（Free `$0`/Plus `$8`/Premium `$30`/Super `$100`/Ultra `$200`）；**Together** 旧赠额结束最低预付 `$5`；**OpenCode Go Argon** 月上限 `$15/$60`；**CommandCode MOAT** `$10/月·$60/年`；**OVHcloud Batch** 确认 Base 价 5 折（无 SLA） | 共解除 6 项 + 1 项部分解除，仅剩 GlobalGPT（#19）与 Rev AI（#21 局部）等 |
| 🆕 | **Anthropic Claude Security 企业促销** | 符合条件的 Claude Enterprise 组织（含 AWS Marketplace）启用后连续 2 个月每月最高 **$25,000**（总计最高 **$50,000**）免费用量额度，**至 `2026-12-31 UTC`** 结束（未用完不结转） | 仅限连续代码扫描，不覆盖普通 Claude 对话、Claude Code 或常规 API |
| 🆕 | **Google AI 学生 12 月免费 & AI Studio 额度** | 高校学生（18+，SheerID + 个人 `@gmail.com`）美国可领 **1 年免费 AI Pro**、海外 140+ 市场领 **1 年免费 AI Plus**（申领至 `12/31`，到期自动续订）；AI Pro / Ultra 可在 AI Studio 绑定项目月领 Cloud / Gemini API 额度（Pro 约 `$10/月`、Ultra 最高 `$40–$100/月`） | 需注意自动续费节点；开发者可通过 AI Studio 账单绑定激活月度额度 |
| 🟢 | **ElevenLabs / Runway / 硅基流动 / 火山方舟** | **ElevenLabs** `elevenlabs.io/pricing` 仍对新订户开放 Starter 首月 `$1` / Creator 首月 `$11`（限 1 次）；**Runway** 合作码 `MORNINGBREW` 月付首月 **75 折**（至 `12/31`）+ 教育 25% off；**硅基流动**新人实名领 ¥16+ 代金券（至 `12/31`）；**火山方舟个人 Agent Plan** M4 AFP 8 折（`12/08–12/21`）补入时间线 | 更正 ElevenLabs 归档状态，补全年末图像/视频与国内算力活动 |

---

<a id="review-2026-12-12"></a>

## 2026-12-12 复核（GPT-6.3 Astra、API 口径与 Go 赠送）

| 状态 | 平台 / 模块 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| 🆕 | **OpenAI GPT-6.3 Astra** | [官方发布](https://openai.com/index/introducing-gpt-6-3-astra/) Work / Codex 分批开放；[Business 额度说明](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits)同套餐标准速度约 3× 6.2 Astra 内含用量，但付费积分每 token 同价。[官方模型卡](https://developers.openai.com/api/docs/models/gpt-6.3-astra)直连 Standard $8/$0.40/$40 每百万（输入 / 缓存读 / 输出）；超过 272,000 输入时整笔按 $16/$0.80/$60 | 区分内含用量、工作区积分和直接 API；缓存写入另计 |
| ⚫ | **OpenAI API 退役** | [OpenAI API 下线表](https://developers.openai.com/api/docs/deprecations#upcoming-deprecations)列 12/11 下线原版 GPT-5、mini、nano、pro、o3、o3-pro 和所列快照 | 迁移按官方替代型号；网关日程另查 |
| ✅ | **Google 开发者 API / Cloud** | [Gemini Developer API 价目](https://aistudio.google.com/docs/pricing#gemini-3.8-flash) 3.8 Flash 付费标准价 2027-01-01 起翻倍；[Google Cloud PT 活动](https://cloud.google.com/model-garden/pricing)仅按 3.8/3.7/3.6 Flash 合格 PT 支出返 50%，至 12/31 | 按量可抵扣不等于按量产生返积分 |
| ✅ | **OpenDesign Go** | [官方价目](https://open-design.ai/pricing/#coding-plan-usage) Go 常规 Flash 1017 约 145,600 次 / 7 天；291,200 是活动估算。[活动条款](https://open-design.ai/model-credits/)披露旧活动时段 | 不把活动估算当普通周额度 |
| ✅ | **DeepSeek** | [人民币价目](https://api-docs.deepseek.com/zh-cn/quick_start/pricing/)、[美元价目](https://api-docs.deepseek.com/quick_start/pricing/) 模型触发搜索 / 抓取免工具调用费，返回结果计模型 token；独立 Search / Fetch 各 ¥5 或 $0.75 / 千次成功请求 | 不是所有搜索 API 免费 |
| 🆕 | **OpenCode Go 赠送** | [官方赠送条款](https://opencode.ai/docs/console/go/#gift-go) 仅基础 Go，1 / 3 / 6 / 12 个月 $10 / $28.50 / $55.50 / $108 未税，逐步开放 | 赠送不自动续费；未领取满 30 天自动退款 |
| 🟢 | **七牛云 / Fireworks** | [七牛云活动条款](https://www.qiniu.com/ai/free-models/conatus-2026)合格实名账号 1 亿 token/日，12/31 23:59 北京停止；[Fireworks 公告](https://fireworks.ai/blog/train-inkling-2-small-and-glm-5.3-flash-for-free) Inkling 2 Small / GLM-5.3-Flash 免费训练至 2027-01-07 | 七牛用尽不转付费；Fireworks 免费训练不含推理 |
| 🆕 | **OpenCode Go / Console** | [Go 目录](https://opencode.ai/console/go) 31 款，限时 Flash Fast 月等价上限 $20 / $80；[Console](https://opencode.ai/docs/console/models/#pricing) 按量新增 GPT-6.3 Astra；[Go Teams](https://opencode.ai/docs/console/go/#how-it-works) $20/人·月，1 席起 | Fast 与普通 Flash 共享额度；Astra 未列入 Go |
| 🆕 | **CodingPass / Copilot** | [CodingPass](https://codingpass.ai/changelog) 新增 GPT-6.3 Astra，个人三档累计 15 / 22 / 28 款；[Copilot](https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/) 已正式开放 | 个人最低档分别为 Pro 和 Pro+；企业权限另看管理设置 |
| ✅ | **Vercel / OpenRouter** | Vercel [Astra 标准](https://vercel.com/ai-gateway/models/openai/gpt-6.3-astra)与 [Fast](https://vercel.com/ai-gateway/models/openai/gpt-6.3-astra-fast) 分列；[OpenRouter](https://openrouter.ai/docs/faq) Standard 刷卡 5.5%（最低 $0.80），加密货币 5%（无最低） | 充值费非逐请求加收；补录 Muse Ember 1.1 免费 ID |
| 🟢 | **Cuddler Platform** | [Kling 4.0 Flash](https://platform.cuddler.ai/docs/changelog) 首发半价 $0.0705/秒，至 12/20 07:59 北京 | 每组织每 UTC 日限 600 秒，预算用完即止 |
| ✅ | **Google / Together AI** | [Omni 1.1 Flash](https://aistudio.google.com/docs/changelog#12-10-2026) 旧 ID 转 1.2 生效日更正为 12/10；[Together 退役表](https://docs.together.ai/docs/deprecations#deprecation-history) Pro 0813 不支持按需专用端点 | 同步标注原记录的更正，不改历史实测 |
| 🟡 | **12/15 下线** | [OpenAI 自助微调](https://developers.openai.com/api/docs/deprecations)新任务截止提前；[Google Lyria RealTime](https://aistudio.google.com/docs/changelog) 与 Live Music API 下线 | 提前保存微调任务记录；Lyria 不自动转发 |
| ✅ | **首页时间轴** | `deals-timeline.svg` 复核日期更新为 12/12（北京时间），12/11 退役保留为已生效记录 | 图示为重点提醒，完整活动与到期条件见主总纲时间线 |

---

<a id="review-2026-12-11"></a>

## 2026-12-11 复核（OpenKodo `subq` 改标收费 & `gpt-6-luna` 恢复 `4.96×` · Qoder `12/11` 退役落地）

| 状态 | 平台 / 模块 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| 🚫 | **OpenKodo（维持 `46` 款 · `12/11` 实测）** | ① **`subq-savant-1.4`** 接口标价已从 `0/0/0` 改为 **`$0.10 / $0.50 / $0.01`**（实测 `123 tokens` 暂仍 `used=0`）；② **`gpt-6-luna`** 从 `404` 恢复可用，实测 **`315 μ$`（`4.96×` 暗倍率）**；③ **`muse-ember-1.1`** 实测仍 `0 micros` | 同步两仓 [openkodo-models.md](./openkodo-models.md)，标价与扣费持续脱节 |
| ⚫ | **Qoder International** | 今日（`12/11`）[Service Accounts 旧档及模型](https://docs.qoder.com/release-notes/model-retirement-notice)按期退役，不自动切换 | 需手动切换至可用新模型 |
| ✅ | **首页、时间线与 `deals-timeline.svg` 对齐 `12/11`** | 刷新 `README.md` 速报、归档 `12/09–12/10` 到期项（Together/DMXAPI、腾讯云旧 Flash、Anthropic 免费重置）及 `OpenDesign` 历史 `Motion Week` 残留横幅，重绘 `deals-timeline.svg` 至 `12/11→12/31` | 首页与时间轴全面对齐 `2026-12-11` 最新窗口 |
| 🔍 | **4 家重点平台逐项实价复核（Synthetic / NanoGPT / Z.ai / CommandCode）** | ① **Synthetic**：补全官网 `Big $90/月` 与 `Bigger $300/月` 两档；② **Z.ai**：纠偏积分半价窗口为**非高峰时段（高峰为工作日 `14:00–18:00 UTC+8`）**并补齐海外 V3 **`Lite $18 / Pro $80 / Max $168`**；③ **CommandCode**：核实 `MOAT` 为 PAYG 折扣会员（`GLM-5.3 Flash 70% off` / `5.3 65% off` / `DS V4.1 Flash 60% off`）；④ **NanoGPT Pro**：`$12/月`、`60M/周` 与 `17` 款 `2×` 核实无变动 | 两仓主表与国际/国内专题价目、时段规则完全对齐官网实时口径 |
| 🟡 | **CommandCode Provider API 限免** | [官方](https://commandcode.ai/docs/provider) Ember 1.1 至 `12/15`（未公布时刻、时区），不扣点数、未设每日请求上限；SubQ Savant 1.4 至 `12/13 08:00`（北京），上限 `2,000 次/日` | 免费 ID 和窗口不同，不代表 Go 内含额度或无速率限制 |
| 🟡 | **Kimi Code Plan 模型迁移** | [官方](https://www.kimi.com/code/docs/kimi-code/models.html) `k3`、`k3-256k` 于 `12/18 20:00`（北京）下线 | 提前切到 `k3.1-pro` 或其他可用模型；不外推到公共 API |
| ✅ | **Gemini Developer API 语音转写** | [官方价目](https://aistudio.google.com/docs/pricing#gemini-transcribe-1)预录、实时各有免费层，付费官估约 `$0.19`、`$0.38` / 音频小时 | 实际按音频输入及文本输出 token 计，不是订阅额度 |
| ✅ | **OpenKodo 钱包生效日** | [官方条款](https://openkodo.ai/docs/billing#changes-in-december-2026)：视频 `12/06` 起所有账户仅扣钱包；图片及指定模型月上限调整对老订户是 `12/12`（含）以后第一次续费 | 不把老订户续费规则套到视频，也不把公开条款覆盖到原账户实测 |
| 🟢 | **火山方舟个人计划** | [Coding Plan](https://console.volcengine.com/ark/region:cn-beijing/docs/coding-plan-personal-model-discount) GLM-5.4 等效可用量优惠延至 `2027-01-31`；[Agent Plan](https://docs.volcengine.com/docs/ark/agent-plan-personal-model-discount?lang=zh) GLM-5.4 AFP 系数 `3.6` 同期延长，M4 输入 / 输出 `2 → 1.6` 至 `12/21` | 两个计划的计量口径分开；M4 是个人 Agent Plan 的 AFP 活动，不降月费 |
| ✅ | **Claude Duet 订阅内用量** | [官方说明](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) 自动晨报及定期检查占共享周额度，不占 5 小时额度；支持地区 Claude Team `12/17` 默认开启，所有者可保持关闭，部分组织例外 | 无单独费用，不等于有额外用量余额 |

---

<a id="review-2026-12-10"></a>

## 2026-12-10 复核（限免窗口、独立额度与模型迁移）

| 状态 | 平台 / 模块 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| 🟢 | Qoder / SubQ | [M4 活动](https://docs.qoder.com/events/minimax-m4-discount)至北京时间 12/13 零点；[SubQ 直连](https://subq.ai/)限免至 12/13，未标时区 | Qoder 免费额有资格和每日上限，两家的截止不可混用 |
| 🆕 | OpenCode / Google | [Ultra Fast](https://opencode.ai/docs/console/models/#pricing)单独按量；[Google Ultra 试点](https://aistudio.google.com/docs/google-ai-plan-in-other-apps)至 2027-01-09 | 不视为 OpenCode Go 权益 |
| ✅ | Meta / OpenDesign | [Meta](https://dev.meta.ai/resources/blog/build-with-muse-ember-1-1)补 Ember 直连常规价及合作活动时区；[OpenDesign](https://x.com/OpenDesignHQ/status/2130610822896562319)补已有订户权益与 API 范围 | 第三方扣费不等于直连报价；开放 API 不代表 API 不限量 |
| 🚫 | **OpenKodo（`45 → 46` 款 · GPT 下放 Go + 阴阳账单复发）** | `12/10 18:01` 实测：`gpt-6.2-astra`（Go `$10/70次`）与 `sol`（`$15/440次`）下放 Go，但**控制台显示 `$0.003731`/`$0.001058` 实扣却达 `37,310`/`6,223 μ$`（`10.00×`/`5.88×` 阴阳账单，标价 `10.57×`/`6.32×`）**；`terra` 仍 `402`、`luna` `404` | 同步两仓 [openkodo-models.md](./openkodo-models.md)，维持 🚫 不推荐购买 |
| 🚫 | **OpenKodo（`44 → 45` 款 · `12/10` 实测）** | 接口新增 **`subq-savant-1.4`**（`4M/4M`，标价 `0/0/0`，日限 `1,000` 次，限免至 `12/13`）；**`muse-ember-1.1`** 于 `12/10 09:52` 再次实测仍 **`0 micros`**；`glm-5.3` / `-flash` 刷新时间戳 | 同步两仓 [openkodo-models.md](./openkodo-models.md)，核心砍额与暗倍率未松动 |
| 🟡 | 腾讯云 | [三平台 Kimi 退役公告](https://cloud.tencent.com/announce/detail/2607)：2027-01-07 00:00（北京）起 | 提前核对目标模型价格及自动切换条件 |

---

<a id="review-2026-12-09"></a>

## 2026-12-09 复核（CodingPass 扩容 `15/22/27` 款 · OpenKodo `43` 款 · `12/09` 窗口）

| 状态 | 平台 / 模块 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| 🚫 | **OpenKodo（`43 → 44` 款 · `muse-ember-1.1` 实测 `0 micros`）** | `12/09 15:29` 新上 Meta **`muse-ember-1.1`**（`1M/512K`，四档可用）；官网与接口标价 `$0.07/$0.35/$0.002`，但**`18:00` 真实 Key 实测 `14` & `165` tokens 返回 `x-openkodo-credits-used-micros: 0`**（隐藏限免，随时可能恢复扣费） | 同步至两仓 `openkodo-models.md`，维持 🚫 不推荐购买 |
| 🆕 | **CodingPass（维持 `73 / 3.7★` · B 级）** | Go/Plus/Pro 在售模型数全线 `+3`（`12/19/24 → 15/22/27`）：[官网 12/08](https://codingpass.ai/changelog)新增 **`GLM-5.4` · `MiniMax-M4` · `Qwen4 Max`**；既有 `Qwen3.8 Flash` [改列较低子帽](https://codingpass.ai/zh/usage-limits)（`Hy4` 归入 `$40/$125/$300` 档），这 `4` 款分别适用较低的单模型子上限：**Go `$24/月 · $24/周 · $4/5h`**、Plus `$75/$75/$12.50`、Pro `$180/$180/$30` | 扩大覆盖；既有账号生效时点未核，子帽仍扣共享池，总分维持 `73 / 3.7★`（SVG 注释微调为 `开源$24-40帽`） |
| 🚫 | **OpenKodo（`40 → 43` 款 · 维持不推荐）** | `12/07 23:44` 回架 `3` 款图像（`qwen-image-3.0` / `wan2.7-image` / `wan2.7-image-pro`）全部 `wallet_only: true`；DS Flash 两款恢复 `offpeak`（`$0.15/$0.003/$0.60`）；`12/09 00:03` `glm-5.3` 系及 `hy4-flash` 加 `vision` 标签；`M4` `09:50` 刷新 | `allowances_enforced: true` 及 Go 踢出 GPT+FlashX、Pro 暴砍 `67%–88%`、24 视频 `wallet_only` 均无松动 |
| 🆕 | **国内 9 家独立体系（含小米 MiMo & WorkBuddy + IDE 加分）** | ① 新增 **小米 MiMo Token Plan**（`¥39–¥659` 不设 5h 限流、夜间 `0.8×`、`ultraspeed` 仅 Pro/Max 可用，与百炼并列第 2 `84` 分）；② 将 **自研 IDE / WorkBuddy** 纳入第 6 维「生态/IDE 配套」加分（[ai-subscription 国内榜](https://github.com/jundestiny-bit/ai-subscription/blob/main/docs/ide-and-domestic.md#2-国内-coding-plan-订阅独立-6-维评判体系--9-家主力)：`智谱 85` > `阿里云百炼 84` = `小米 MiMo 84` > `腾讯云 79` = `阶跃 Step 79` > `Kimi Code 78` > `火山方舟 77` > `MiniMax 75` > `百度千帆 70`）；③ 同步腾讯 **WorkBuddy + CodeBuddy** 统一积分与各 Plan 旗舰/主力/实惠三层限制 | 完整覆盖国内 9 家主力与 IDE 配套联动加分 |
| ✅ | **OpenKodo `model_requests` 补录（`12/09 11:03`）** | 接口直出各模型 5h/月请求硬上限（Go `glm-5.3` `630/2,500`、`Haiku` `9,300`、`M4` `1,000`；Pro `Opus` `360`、`astra` `180`；Max `Fable` `1,000`）；`plan_promo` Max 20% off 至 `12/31`；Together / OpenCode / CodingPass / OpenDesign / DeepAI / Atlas 与上午记录一致 | 仅补充硬上限细节，不改变不推荐结论 |
| ⚫ | **`12/09` 时间线推进** | `12/07` 窗口（OpenAI Business 新建、火山 GLM-5.4 8 折、腾讯云 `Hy4-preview`）归档；今日（`12/09`）Together AI 下线 Serverless `DS V4 Pro 0813` 与 `gpt-oss-120b`，DMXAPI `12:00` 结束 | 明日（`12/10`）关注腾讯云旧版 Flash 4 ID 下线与 Anthropic 免费重置截止 |
| 🆕 | **OpenDesign / OpenCode** | [Nano Banana 3 活动](https://banana3.live/)新注册赠 100 张 Lite，Pro / Max 年付卡面分别为 7 天 1K / 30 天 2K 不限量；[Muse Ember 1.1 Free](https://opencode.ai/docs/console/models/) 有独立日上限，[官宣](https://x.com/opencode/status/2130354508513657010)截至 12/15 午夜（时区未标）。[Console Batch](https://opencode.ai/docs/console/api/batches)折扣依模型和缓存类型 | OpenDesign 活动与标准价、OpenCode 免费预览与 Go / 付费 Batch 分开计 |
| ✅ | **Devin / 腾讯云 TokenHub** | [SWE-2.1](https://docs.devin.ai/desktop/chat/models) 标准版在付费 Desktop / CLI 免费，试用改按 token 计；[腾讯云](https://cloud.tencent.com/document/product/1823/133811)原厂直供 Flash 迁移由旧文本平价积分改为输入 / 输出 / 缓存读及峰谷计量 | 核对调用端、实际计量与对应套餐；评分不变 |
| ✅ | **Google / Modal / Together** | Nano Banana 3 直连 API 单列输出价、免费 Gemini App 单列；Modal Flash 1017 Model APIs 与算力赠额分开；Together 旧注册赠额已结束，最低预付 $5 | 按实际产品与入口预算，不并入既有优惠或赠额 |

---

<a id="review-2026-12-08"></a>

## 2026-12-08 复核（OpenDesign 降级 `78` · 全库 14 家隐私与计费暗坑深挖重算）

| 状态 | 平台 / 模块 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| 🔍 | **OpenCode / CommandCode / CodingPass 黑历史与条款重算（方案 A）** | ① **OpenCode Go（`88→85 / 4.3★` · A 级）**：补录 `2026-10-16` Console 旧系统遭入侵致约 `1.4%` 用户托管 API Key 泄露、`2026-01` Anthropic OAuth 封号下线、`DeepSeek Harness`/`Copilot`/`Kimi Code` 缺 `x-opencode-session` 缓存失效、误封 Go 仍自动扣费、免费层 `HTTP 429/403` 动态限流及 DeepSeek ZDR 月续签；② **CommandCode（`72→63 / 3.2★` · 降 C 级）**：[Terms](https://commandcode.ai/terms)（`10-29` 版）明文写“最多保 `1:1`、Additional Credits 随时无通知撤销、未用不结转、`non-refundable`、严禁多号、JAMS 仲裁、可向执法上报 Inputs/Outputs”，另存 `/internal/usage` 失真、`#392` 缓存暴扣与数周售后延迟；③ **CodingPass（`75→73 / 3.7★` · B 级）**：官网 Company 栏仍空白、`SOC 2: not yet`、无大陆 `fapiao`；非欧盟区默认启 OpenAI 广告像素 `oaiq.min.js` 回传套餐/金额及邮箱 SHA-256 哈希；Go 开源单帽 `$40/月`（`$6.66/5h`）且并发计入 Subagent | **全场暂空 S 级**；**OpenCode Go (`85`)** 领跑 A 级；**CommandCode (`63`)** 降入 C 级；**CodingPass (`73`)** 微调；重绘 SVG 并同步双库 |
| 🔍 | **全库 14 家隐私/计费深挖 & 6 维重算** | ① **Chutes.ai**（原 `75`）：`chutes.ai/pricing` 已停售全部月付订阅，改为 *Pay per token* + GPU 按秒；② **FreeBuff**（`68→58 / 2.9★`）：[Privacy](https://freebuff.com/privacy-policy) / [ToS](https://freebuff.com/terms-of-service) 明确将 Prompt+击键/焦点用于广告、`GitHub` 仓库含人工审查、VPN 切 `AI Training` 模型且可授权/出售第三方、Didit 人脸核验；③ **DeepAI**（`64→56 / 2.8★`）：[Privacy](https://deepai.org/privacy-policy) 允许授权第三方训练 AI 与定向广告/出售、`Code` 不含 API、超额另计费且 `Non-refundable`；④ **NanoGPT Pro**（`81→76 / 3.8★`）：`Cached input counts in full`、`17` 款模型按 `2×` 计费、指定节点自动切回 PAYG；⑤ **Synthetic**（`83→80 / 4.0★`）：隐私页实为最长 `14 天`留存（非 strict 0s ZDR）、`~202 分钟 +2%` 慢速再生；⑥ **CommandCode**（初核 `+ processing fee` 与 GO `Limited usage analytics` 24h 窗）；⑦ **Atlas / Kilo / CodingPass**：补齐 BF 下线、周一零点双帽、5% 手续费、赠额月过期与无个人 PAYG 边界 | **FreeBuff / DeepAI** 降至 **`⚠️ 避坑`**；**Chutes.ai** 移出订阅榜留档 §7.1；**Ollama Cloud（`82`）**升至并列第二；同步重绘 `coding-plan-scores.svg` 并全库对齐 |
| ⚠️ | **OpenDesign（`87/4.4★ → 78/3.9★` · B 级）** | 实查 [corouter 模型页](https://corouter.open-design.ai/zh/models/deepseek-v4-1-flash/) 写明“闲时美元单价再降 50%（`$0.033/$0.132`）”，但官方 [FAQ](https://open-design.ai/zh/help/faq/) 明确“**日常采用全天统一固定费率，不区分高峰与闲时**”；Go `$220` 月额度仅针对 `Eco`，标准版 `DS V4.1 Flash` 周上限仅 **`$30`（`5h $10`，全月 `$120`）**；子域仍挂黑五假倒计时条幅，社区曝光 4 位小数向上进一（待核） | 6 维度扣杠杆 `-4`、透明度 `-4`、稳定性 `-1`，总分 **`87 → 78 / 3.9★`（降级至 B 级）**；同步更新 `coding-plan-scores.svg`、总纲 `§2.1/2.14/10.1` 与首页 |
| ✅ | **OpenCode Go / Go Plus** | Console 现列 30 款（12/05 快照 31）。[OpenCode 官号转发公告](https://x.com/alan__rice/status/2130157379740377522)：个人 Go / Go Plus 订 3 / 6 / 12 个月分别优惠 **5% / 7.5% / 10%**，月付 $10 / $40 不变；实际扣款及续费以结账页为准。[Go 额度表](https://opencode.ai/console/go)：Step 5 的 Go / Plus 单模型月等价上限 **$60 / $180**，5h 估算 **1,700 / 5,110 次**，仍扣共享池。[StepFun 公告](https://x.com/StepFun_ai/status/2129999710362718286)窗口为 **12/08 00:00–12/22 00:00（北京时间）**，活动后额度未公布。 | 不把活动上限计入常规额度。 |
| 🟡 | **Together AI Serverless** | [退役表](https://docs.together.ai/docs/deprecations#scheduled-deprecations)：12/09 同日退役旧 Inkling、Tev1-4B-experimental；12/18 `reflection/Beam-1.0-501B-A23B` 退出 Serverless，仍支持按需专用端点，建议换 `thinkingmachines/Inkling-2-Small`。 | Inkling 建议换 Inkling 2 Small，仍支持按需专用端点；Tev1 未列替代，不支持按需专用端点。 |

---

<a id="review-2026-12-07"></a>

## 2026-12-07 复核（OpenKodo 硬限额回滚 · 🚫 明确不推荐购买 · 12/07 到期窗口）

| 状态 | 平台 / 模块 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| 🆕 | **新增 Ollama Cloud Plans（`82 / 4.1★` · A 级，主榜扩至 `14` 家）** | 实采 [ollama.com/pricing](https://ollama.com/pricing)：`Pay as you go $0`（3 并发、本地无限）、**`Pro $20/月`（`$200/年` · 含 `$60` 月度云端额度、`3×` 杠杆、`3` 并发）**、`Max $100/月`（`$300` 额度、`10` 并发）、`Team $500/月`（`$1,000` 共享额度、无限成员）及 `Enterprise`；美欧 NCP 托管 + **严格 ZDR（不记录不训练）**；覆盖 `GLM-5.4`、`DS 4.1 Flash / V4 Pro`（含 `Off-Peak` 半价）、`Kimi K3.1 Pro`、`Ergo` 等 `26` 款开源模型 | 6 维度总分 `82 / 4.1★`（与 Atlas / Kilo 并列 A 级）；同步更新 `coding-plan-scores.svg`、总纲 `§2.13a/2.14/10.1` 与首页 |
| 🚫 | **OpenKodo（清空所有评分并移入避坑专区）** | 清空 `AI_PRICING_MASTER.md` §2.14 及 `coding-plan-scores.svg` 中 OpenKodo 历史分（`89 / 4.5★`），将详表从 `§2.9` 移入 **`§11.1 风险与避坑专区`**，并从 10 秒推荐决策树移除 | 彻底清理主推区与历史分，避坑警示与 SVG 看板完全一致 |
| 🚫 | **OpenKodo `12/07 01:13` 实时接口与实测（明确不推荐购买）** | [`api/public/plans`](https://api.openkodo.dev/api/public/plans) 新增 `"allowances_enforced": true`（推翻 `12/03` “无单模型上限”承诺）；**Go 档踢出 `gpt-6.2-astra` / `sol` / `gpt-6.1-terra` / `glm-5.3-flashx`**（实测 `HTTP 402 wallet_required`），GPT 三款恢复 `7.2×` 原价标价；**Pro 档主力上限暴砍 `67%–88%`**（`Opus/Sonnet 5.5` `$210→$25`、`M4` `$250→$30`、`FlashX` `$175→$25`、`Astra` `$75→$25`）；重新上架 `claude-haiku-5-5` 即实测 **`4.69×`**（`$0.47/$2.34`）、`MiniMax-M4` **`1.44×`**（`$1.15/$4.46`）且 Go/Pro 上限砍 `85%–88%`；`claude-fable-5-2` 仅限 `Max`（`$125`）；`Flash Eco` 涨至 `$0.30/$1.20`（谷时 `0.47×`）；**全部 `24` 款视频模型转为 `wallet_only: true`**；新增 `Lite $4.99`、`Max $99`（200 并发、`coming_soon: false`、首促 8 折至 `12/31`） | Go 档残废、Pro 旗舰大幅缩水且暗倍率反弹、视频全数踢出套餐，**明确不推荐购买**（维持画中线暂不评分）。 |
| ✅ | **5 大主流官网复核 & `12/07` 截止雷达更新** | `12/07`（含 `21:15` 二次复核）确认 **OpenDesign / OpenCode Go / CodingPass / DeepAI** 无新增调价或目录变动；**Atlas Cloud** 原 `20% extra credits` 充值加赠文案已从官网撤下；OpenKodo `Lite/Go/Pro/Max` 4 档（`coming_soon: false`）与 `40` 款目录保持 `07:23Z` 快照。同步补齐 `openkodo-timeline-1126-1206.svg` 的 `12/07` 避坑实测行。 | 两库 SVG 看板与主总纲结论保持 100% 同步。 |
| 🆕 | **Bedrock GLM 5.4** | 12/04 上线，仅 Global / US Geo 跨区；[GLM 5.4 官方模型卡](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-zai-glm-5-4.html)列 Global Standard 为 `$1.40 / $0.26 / $4.40 / $1.75`（未缓存输入 / 缓存读取 / 输出 / 30 分钟缓存写入，每百万 tokens），US Geo 加 10%；[AWS 官方定价](https://aws.amazon.com/bedrock/pricing/)列 Flex / Batch 五折。 | 95% 输入（其中 90% 命中缓存）/ 5% 输出时，Global Flex 约 `$287.65/10 亿 tokens`，Ergo Global 约 `$270.65`，均未计缓存写入，不是实测。 |
| 🔍 | **SubQ Savant 1.4 直连预览** | [直连模型表](https://docs.subq.ai/using-the-api/models/#subq-savant-14)标为 Free，[12/02 发布公告](https://subq.ai/introducing-subq-savant#pricing)列有按量价（`$0.10 / $0.01 / $0.50` 每百万 tokens）。 | 实际扣费与限免结束时间未验证；不套用 OpenCode 免费路由的规则。 |
| 🟡 | **Together AI / Nebius** | [Together](https://docs.together.ai/docs/deprecations#scheduled-deprecations) 将于 12/09 下线 Serverless Pro 0813 和 gpt-oss-120b；建议迁至 Flash 1017 / GLM-5.3 Flash。**12/12 更正：**[退役历史](https://docs.together.ai/docs/deprecations#deprecation-history)列 gpt-oss-120b 仍支持按需专用端点、Pro 0813 不支持。 | 迁移需选定替代型号；[Nebius gpt-oss-120b](https://nebius.com/models/openai/gpt-oss-120b) 输出 `$0.60/百万 tokens` 已确认，[Pro 0813](https://nebius.com/models/deepseek-ai/DeepSeek-V4-Pro-0813) 也仍列原 ID。 |
| 🟡 | **GitHub Copilot 模型下线** | [12/14 下线](https://blog.github.com/changelog/2026-11-13-upcoming-deprecation-of-selected-github-copilot-models-in-december/) Fable 5、Haiku 4.5、Gemini 3.8 Flash、Gemini 4 Argon、Grok 4.6、Kimi K3；个人年付保留 Haiku 4.5，Kimi K3 替代待官宣。 | Copilot Argon 推荐改用 Carbon；与 Gemini Developer API 12/15 自动路由为不同变更。GPT-6 Luna 不在此次名单。 |
| ✅ | **硅基流动国内站** | [Xing4.1-Preview](https://www.siliconflow.cn/news/aa52fbe4-3577-4929-8934-b4f3d4981e91) 免费至 12/15，12/16–12/20 两折；[模型卡](https://www.siliconflow.cn/models/XingChenAGI%2FXing4.1-Preview)当前输入、输出、缓存命中均标免费。 | 折扣基准价及切换时刻未公布；[生图价目表](https://www.siliconflow.cn/pricing)确认 Qwen-Image、Edit、Edit-2509、MOSS-Image ¥0.30/张，Z-Image-Turbo ¥0.10/张。此处仅核当前价。 |
| 🟡 | **Qoder Service Accounts** | [12/11 退役](https://docs.qoder.com/release-notes/model-retirement-notice) Performance、Qwen3.7-Max / Flash / Plus、GLM-5.2、MiniMax-M2.7 / M3；客户端已先下线。 | 服务账号集成须明确改用可用模型，不自动切换。 |
| ✅ | **MiniMax M Plan** | [周额度口径](https://platform.minimax.io/docs/m-plan/intro)：Go / Explore / Build 的 M4、图像和视频只计周额度，其余同时计 5 小时和周额度；Scale 所有模型只计周额度。 | 按套餐及模型区分，不外推至直接 API。 |
| 🟢 | **EvoLink 豆包** | [12/05（UTC+8）起](https://evolink.ai/changelog)，Seed 2.1 Pro / Turbo / Lite 和 Seed Evolving 指定 token 价格较官价低约 10%；搜索与缓存存储不变。 | 四款 Seed Audio 1.5 另享官价 4.7 折，至北京时间 12/13 13:00（05:00 UTC）。 |

---

<a id="review-2026-12-06"></a>

## 2026-12-06 复核（腾讯云个人 Token Plan · OpenKodo 实时复测 · Coding Plan 重点纠偏）

| 状态 | 平台 / 主题 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| ✅ | **腾讯云个人 Token Plan 12 月活动** | [官方活动](https://cloud.tencent.com/document/product/1823/140042)为北京时间 `12/04 00:00–12/15 12:00`；通用版与 Hy 版的 Hy4 **5 折**、Hy4 Flash **8.8 折**；通用版的托管 `deepseek-v4.1-flash-1017` **3 折**、Kimi K3.1 Pro **6.5 折**、Step 5 **5.5 折**。 | 原厂直供 `deepseek/deepseek-flash` 仍按[标准积分](https://cloud.tencent.com/document/product/1823/133811)抵扣；月底 [TokenHub 按量 5 折](https://cloud.tencent.com/document/product/1823/130055/)仅限旗舰 `hy4`，不等同于套餐优惠。 |
| ⚠️ | **OpenKodo `12/06 09:56` 实时接口与实测** | 重拉 [`api/public/plans`](https://api.openkodo.dev/api/public/plans) 由 `40 → 38` 款：移出 `claude-haiku-5-5` 与 `gpt-6-luna`（实测 `HTTP 404`），但官网 Pricing/Billing 页面尚未删净；**`gpt-6.2-astra` 实测 `2.80×–2.89×`**（`$3.11–$3.21/$15.56–$16.06`）、`Sol` **`2.67×–2.84×`**、`gpt-6.1-terra` 注入 `~5,225` 系统 token（含缓存 `1.63×`，短请求反扣 `843` micros 高于 `Astra`）；`DS Eco`/`1017` 触发谷时 `0.46×`/`0.47×`、`GLM-5.3-Flash/X` `1.31×/1.33×`、`hy4-flash` 峰时 `1.05×`、`MiniMax-M4` 两次 `HTTP 503`；Pro 同步 `20` Key、当时接口 `Max` 仍 `coming_soon`。 | `Haiku/Luna` 下架且文档多处冲突；`Terra` 隐藏提示词拉高短请求成本；维持画中线暂不评分。 |
| ⚠️ | **OpenKodo 官网套餐 / 混用 / 邀请规则** | [Pricing](https://openkodo.dev/pricing) 列 Lite `$4.99/月`、Max `$99/月` 可选；[Billing](https://openkodo.dev/docs/billing#usage-allowance) 与 [FAQ](https://openkodo.dev/docs/faq#how-much-of-each-model-does-a-plan-include) 改为按各模型额度占比扣减。Go 的 `$10` Haiku 用去半档，Flash 1017 最多剩 `$50`，单用 `$15` M4 即占满全月。[邀请规则](https://openkodo.dev/docs/billing#invites)为新客原价，月付进入第二个月（年付满 `30` 天）后邀请方获对方档位一个月标价抵扣。 | 官网文档单列，不覆盖上午接口与实测快照；官网计算器文字未完全对齐，结账与后台扣费待实测。 |
| ✅ | **OpenCode Go vs OpenKodo 对比 & OpenKodo 变动看板接入** | 同步 `ai-subscription` 新增两张 SVG 看板至 `assets/`（`opencode-vs-openkodo.svg` 基于 GitHub `anomalyco/opencode` 上线首 10 天审计；`openkodo-timeline-1126-1206.svg` 汇总 `11/26–12/06` 每日变动），已分别嵌入 `README.md` 折叠对比区、`AI_PRICING_MASTER.md` §2.9/附录 B 及 `openkodo-models.md`。 | 两库可视化对比看板与 `12/06` 审计证据完全对齐。 |
| ✅ | **OpenDesign / CodingPass / DeepAI / 评分与看板对齐** | 同步 `ai-subscription` `12/06` 官网复核（`10:20` 二次实采确认）与 **6 维度评分体系**（`OpenCode Go 88` > `OpenDesign 87` > `Synthetic 83` > `Atlas 82 = Kilo 82` > `NanoGPT 81`，OpenKodo 暂不评分）：OpenDesign 转为 `Motion Week`（DS 1017 全日谷价一周，`blackFridayEnd=""`）+ 首月 8 折 / 年付卡面 7 折；CodingPass 官网确认 Go/Plus/Pro 为 `12/19/24` 款（`12/26` Plus 涨幅 `33.3%`）；DeepAI 明确标准年付 **75 折**（省 `25%`）；OpenCode Go `31` 款 / Atlas `17` 款（`qwen3.8-max 3.96/11.88`）保持。首页 3 张 SVG 看板统一深色主题并清理总纲 TL;DR / §2.9 / §12 过时口径。 | 两库 6 维评分、3 张 SVG 看板（含 `budget-matrix` / `deals-timeline` / `coding-plan-scores`）与最新活动口径保持 100% 一致。 |

---

<a id="review-2026-12-05"></a>

## 2026-12-05 复核（同步 ai-subscription 全网增量 & 补充官方核验）

> 本轮汇总上游 `ai-subscription` 于 `12/05` 的全网增量复核、下午 `17:08–17:46` OpenKodo 补测及指定官方来源核验。

| 状态 | 平台 / 主题 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| ⚠️ | **OpenKodo（`38 → 40` 款 & `17:08/17:46` 复测）** | 目录曾短暂扩至 **40 款（`16 chat + 24 video`）**：上架 `claude-haiku-5-5` / `gpt-6-luna`（实测 `503 provider_not_configured`）；新增 `HappyHorse 1.1` ×3（`$0.067/s`）与 `MiniMax-H3` ×3（`$0.060–$0.075/s`）仅钱包 `wallet_only` 视频（修正此前 `$0.18/$0.72` 笔误）；修复「阴阳账单」，**`Flash Eco` 从 `09:48` 的 `2.38×` 修复为峰时 `1.00×` / 谷时 `0.46×`**；**`MiniMax-M4` 由 `$0.80/$3.10` 上调至 `$1.05/$4.05`**；`Astra` `3.25×`、`Sol` `3.16×`、`Terra` `2.84×`。 | `Flash Eco` 高倍率坑填平；`M4` 涨价约 31%；维持画中线暂不参与评分。 |
| ✅ | **OpenDesign（旗舰池 18 → 22 款）** | 编码计划新增 `MiniMax M4`（`$60/$80/$180/$300`）与 `Hunyuan 4 Flash`；旗舰池新增 `GPT-6.2 Astra`/`GPT-6.2 Sol`、`Gemini 4 Carbon`、`Hunyuan 4 Flash` → 22 款。官方 HTML 常量已清空为 `blackFridayEnd=""`（黑五窗口正式结束）。 | 旗舰 Claude/GPT/Gemini 覆盖更全；黑五已结束，勿再按促销价预算。 |
| ✅ | **OpenCode Go（实采 31 款）** | 新增 `GLM-5.4`（`New`，Go `$15/$60`、5h `198/792`）与 `MiniMax M4`（`New`，`790/3,160`）；`Kimi K3.1 Pro` 月额度由 `$15/$60` 上调为 `$60/$120`（5h `588/1,180`）。 | 主力 GLM 系列补齐 5.4；K3.1 Pro 额度口径修正。 |
| ✅ | **CodingPass（27 → 24 款）** | `Gemini 3.8 Flash` / `Gemini 4 Argon` / `Gemini 4 Carbon` 三款已下架；`DeepSeek V4.1 Flash 1017` Plus 月额度由 `$125 (7,060/5h)` 上调为 `$125 (17,700/5h)`；价格与并发不变。 | Gemini 线收缩；DS 1017 Plus 额度翻倍。 |
| ✅ | **Atlas Cloud（qwen3.8-max 调价）** | `qwen/qwen3.8-max` 由 `1.19/5.94`（省 40%）调为 `3.96/11.88`（cache 写 `4.95`/读 `0.5`，省 40% 不变）；`Doubao Seed 2.1 Turbo` 补录 `1.19/5.94`；其余 15 款倍率不变。 | Qwen 主力档价格上调，杠杆下降。 |
| ✅ | **DeepAI 黑五下线** | `BLACKFRIDAY` 码已从 pricing 页下线（`data-ends` 字段消失）；回归标准年付口径（Pro `$7.5/月`·年付 `$89.99`、Mega `$22.5/月`·年付 `$269.99`、Giga `$75/月`·年付 `$899.99`）。 | 黑五结束后回归标准年付 75 折（省 25%）口径。 |
| ✅ | **腾讯云 TokenHub / CloudBase 旧版 Flash 下线** | [腾讯云公告](https://cloud.tencent.com/announce/detail/2568)：北京时间 `2026-12-10 00:00`（UTC `12-09 16:00`）起，TokenHub / CloudBase 下线 `deepseek-v4-flash-202605`、`deepseek/deepseek-v4-flash-0731`、`deepseek/deepseek-v4-flash`、`deepseek/deepseek-v4-flash-vision-exp` 四个原厂直供 ID；推荐迁移至 `deepseek/deepseek-flash`（DeepSeek V4.1 Flash 1017）。 | TokenHub 后付费需先启用新模型按量付费；Token Plan 需用对应 API Key 调用旧模型。未满足条件的旧 ID 请求会报错；CloudBase 公告说明未完成迁移的将自动升级。 |
| ✅ | **Google Cloud Agent Platform Deferred** | [官方 Deferred 文档](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/deferred-tier)：受支持 Gemini 模型的全球异步 Interactions 请求按 Standard 按量费率 **5 折**（输入 / 输出 / 思考 token），可叠加隐式上下文缓存及合同折扣，不回退按标准价收费。 | 该档强制保存交互状态 **7 天**；`store=false` 或组织禁用 API 存储时返回 HTTP `400`，不支持 ZDR；不等同通用 Batch 或 Gemini Developer API。 |

---

<a id="review-2026-12-03"></a>

## 2026-12-03 复核（OpenKodo 与指定官方来源）

> 本轮抽查 OpenKodo 与指定官方来源，并按指定提交同步 `ai-subscription` README 中与评分 / 排序、OpenKodo 相关的内容；其他供应商内容及上游详表未全面核验。当前 API 返回结构、官网模型行数与价格字段可能不同步，不能视为全量价格复核。

| 状态 | 平台 / 主题 | 本轮变动与官方口径 | 对选型与预算的影响 |
| :---: | :--- | :--- | :--- |
| ⚠️ | **OpenKodo API 目录** | 本条保存的是 12/03 较早一次观察：API 曾返回 **36 款（18 chat + 18 video）**，`plans` 为 Go `$9.90/月`、Pro `$19.90/月`；Go `updated_at=2026-12-03T00:13:21.19768Z`，Pro `2026-11-30T16:34:16.954129Z`，模型最新 `2026-12-02T15:00:59.381437Z`。当时 `/models` HTML 表格也曾计得 36 行；该次抓取精确时分未记录。 | 12/01 的 37 款表及这次较早的 36 款记录均作为历史快照；截至下方 02:44Z 新读，API 与网页目录有差异。 |
| ⚠️ | **OpenKodo API / 官网目录差异（12/03 02:44 UTC 复核）** | API `https://api.openkodo.dev/api/public/plans` 两次读取：`02:44:52–02:44:53 UTC` 与 `02:44:53–02:44:54 UTC`，均为 **32 款（14 chat + 18 video）**；两次 `model_limits={}`、`model_limits_detail={}`，计划档位相同。官网 [`/models`](https://openkodo.dev/models) 于 `02:44:54–02:44:55 UTC` 抓取的 HTML 有 **36 个唯一模型行**。官网有、两次 API 均无：`glm-5.2`、`MiniMax-M2.7`、`MiniMax-M2.7-highspeed`、`MiniMax-M3`。 | 保留更早 12/03 记录的 API 36 款快照；本次仅记录响应差异，不据此断言四款模型已下线。API 目录和网页行数应按各自来源及观察时间引用。 |
| ⚠️ | **OpenKodo 价格字段差异** | `deepseek-v4.1-flash-economy` API 字段为标准 `$0.24/$0.96`、offpeak `$0.12/$0.48`（每百万 token，模型 `updated_at=2026-12-02T05:50:11Z`）；12/02 官网目录曾记录标准 `$0.12/$0.48`、峰时 `$0.24/$0.96`。两者对标准/峰时标注相反；API 未提供峰谷时段定义，本轮未能调和。`glm-5.3-flashx` API 当前为 `$0.394366/$1.380282`、cache `$0.112394`，对应 12/01 `16:06:10Z` 更新。 | 不将接口字段当作当前完整目录，也不把 offpeak 自动换算成可执行时段；采购前需以实际结算/服务说明确认。 |
| ✅ | **OpenAI ChatGPT Business** | [官方帮助页](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits)现列：新建工作区窗口为 `2026-11-23` 至 `2026-12-07`；符合条件的 Standard / Premium 席位在 Work / Codex 获双倍每周内含额度至 `12/31`（Standard 仍受 5 小时限额）；Fast mode 支持模型按 Standard 速度额度计用至 `12/31`，适用 Standard / Premium。 | 基线原记新建窗口 `11/30` 截止，已按官方当前条款修正；现有/重启工作区不适用双倍周额度。 |
| ✅ | **Google Gemini API** | [官方价格页](https://ai.google.dev/gemini-api/docs/pricing)列 Gemini 4 Argon Standard `$4/$20`（每百万 token；隐式缓存 `$0.20`），并公告自 `2026-12-15` 起 `gemini-4-argon` 将不再可在 AI Studio 选择，API 请求自动路由到 Gemini 4 Carbon、按 Carbon 价格计费；未将 Carbon 费率等同 Argon 当前 `$4/$20`。 | 12/01 起恢复 `$4/$20` 的现有记录补上 Argon 迁移截止；未改写 11/30 已结束的返积分活动。 |
| ✅ | **腾讯云 TokenHub** | [官方模型价格文档](https://cloud.tencent.com/document/product/1823/130055)（页面标注更新时间未作为本次核验依据）写明 Hy4 调用费用按目录价 50% 结算至 `2026-12-31 23:59:59`（北京时间）；Hy4 Flash 折扣则已于 `11/30 12:00` 结束。 | 补足 Hy4 活动截止，区分已过期的 Hy4 Flash 优惠。 |
| ✅ | **DigitalOcean GPU Droplets** | [官方 GPU 定价页](https://www.digitalocean.com/pricing/gpu-droplets)列 NVIDIA HGX H100 12 个月预留价 `$3.26/GPU/hour`，on-demand `$4.41/GPU/hour`。 | 修正此前笼统写作“12 月 reserved `$1.91`”的当前价表述；`$1.91` 未在本次页面复核，保留为待核历史值，不当作现价。 |
| ✅ | **Deepgram Flux TTS** | [官方定价页](https://deepgram.com/pricing)列 Flux TTS `$0.045/1,000` 字符，并写明 Flux TTS 消费每 `$1` 赠 `$1` credits、每个合格项目最多 `$500`、至 `2026-12-31`；[活动条款](https://deepgram.com/promotions/2026-09/flux-tts-promo-terms-and-conditions)限定为符合条件的 Pay-As-You-Go / Growth 项目中使用付费 credits 的 Flux TTS 用量（Enterprise 项目不适用）。 | 区分常规单价与限时赠额；其它 Deepgram 价格本轮未复核。 |
| ✅ | **OpenKodo（上游 ai-subscription 9ac8ca5d 对照）** | 指定上游 [README](https://github.com/jundestiny-bit/ai-subscription/blob/9ac8ca5bd37f2e1ae2cf76132903c043d1d96087/README.md)的 12/03 版写 OpenKodo 36 款、Claude Fable 5.2 / Opus 5.5 / Sonnet 5.5 回归、GPT 三款与价格下调、模型限额对象清空；较早一次 API 观察记录 36 款；截至 02:44Z 的两次新读均为 32 款，官网 `/models` 同时有 36 个行。相关 Claude 模型仍在 API 与官网目录，`model_limits` 与 `model_limits_detail` 均为空对象，官网 Pricing 文案写明共用额度池且无单模型 ceiling。 | API 当前仅返回 Go / Pro 套餐对象（Go `$9.90/月`、`$99/年` / 20 并发；Pro `$19.90/月`、`$199/年` / 40 并发）；官网 Pricing 同时列 Max `$99/月`、`$1,250` 额度，但该 Max 档未出现在 API `plans` 响应。页面/接口陈述已核，实际调用是否无任何模型级执行上限未做请求验证。 |
| ✅ | **OpenKodo GPT / Claude 价格更新** | API 与官网模型表中 GPT 当前为 `gpt-6.1-terra` `$0.138889/$0.694444`、`gpt-6.2-sol` `$0.277778/$1.388889`、`gpt-6.2-astra` `$1.111111/$5.555556`；相较本库 12/01 历史表对应 `$1/$5`、`$2/$10`、`$8/$40` 已下调。Claude Fable 5.2 / Opus 5.5 / Sonnet 5.5 当前在目录，API 价格分别 `$8/$40`、`$4/$20`、`$2/$10`。 | 指定的较早上游基线 `9ac8ca5d` 自评 OpenKodo `86/4.3★`，并非官方评分；该基线评分不同于本轮指定提交；本条作为历史口径保留，现行分数以本期评分口径更正为准。 |
| ✅ | **ai-subscription 指定提交 `85b6834`** | 对照基线 `9ac8ca5` 的完整五文件 patch；本库四份范围文档同步 OpenKodo API `credit_multiplier` 字段及公式推导价说明、上游 README 的 OpenKodo `89/4.5★` 与 CodingPass `83/4.2★` 主观评分（当时记录本库评分不变，现已由下方评分口径更正替换），并将 OpenKodo 专节和摘要调整为共享池/倍率口径。API 当前 14 chat 的 multiplier 为 `1.2–4.3`；上游关于 MiniMax `1.0` 的说法与当前 API 样本分开。公式推导价不是账单实测。 | 不把上游评分当官方事实；API 目录/API plans 与官网 Max、模型网页目录按来源和观察时间分别列示。 |
| ✅ | **评分口径更正（2026-12-03）** | 现行 13 家 Coding Plan 的评分、排序、专题分数、决策树和推荐统一按指定提交 `85b6834d614f49a6f2f04a653f2a6b1f14e20b09` README 原表：OpenKodo `89/4.5★`、CodingPass `83/4.2★`，完整排名见总纲 §2.14。此前 12/02 记录的「双向同步」及本库独立五维自评分数只保留为历史记录，现行口径已由本更正替换。原表边界与个别分值不一致处照录，不自行重算；评分为上游主观评分，不是官方评级。 | 不改变价格、额度或历史核查事实；本轮仅统一评分口径。 |
| ⚠️ | **OpenCode Go 上游目录/Argon 变更已独立复核** | 上游 patch 声称目录 `31→29`、移除 `GLM-5.2` 与 `Kimi K2.7 Code`，并将 Gemini 4 Argon Go/Go Plus 月限额 `$30/$120→$15/$60`（5h `142/566`）；OpenCode 官方 [Go 页面](https://opencode.ai/console/go)于 `2026-12-03T03:05:04Z` 独立复读，显示 **29 款**，Argon `$15/$60`、估算 `142/566` 次每 5h，目录不含 `GLM-5.2` 与 `Kimi K2.7 Code`，与上游 patch 说法一致。官方文档的 Argon 50% 优惠截止 `2026-11-30`；这与 03:05 页面额度分别记录，不推断折扣期间/价格机制。 | 本库先前记载的 **32 款、Argon `$30/$120`** 定位为 `2026-12-01` 历史观察，不再作为当前值。 |
| ✅ | **OpenCode Go 共享额度** | [Go 额度文档](https://opencode.ai/docs/console/go/#usage-limits)明确付费模型共用一池，各模型美元值是单模型月用量等价示例；5h 是月额度 20%（首次使用起算），周额度 50%（周一 00:00 UTC 重置），月额度按新付费周期重置。 | 切换模型不会增加总额度；12/01 的 $12/$30/$60 仅适用于当时月等价上限 $60 的模型。 |
| ✅ | **GLM-5.4 国际 API** | [Z.ai 国际 API](https://docs.z.ai/guides/overview/pricing) GLM-5.4：`$1.40 / $0.26 / $4.40`（未缓存输入 / 缓存命中 / 输出，每百万 token），缓存存储限时免费；智谱国内 API 人民币价格待核。 | 不把国际美元价套到国内 API 或 Coding Plan。 |
| ✅ | **Gemini Omni Flash** | [官方变更日志](https://aistudio.google.com/docs/changelog#12-10-2026)确认 12/10 起 1.1 旧 ID 自动路由至 [Gemini Omni 1.2 Flash](https://ai.google.dev/gemini-api/docs/pricing#gemini-omni-1.2-flash)；Standard 视频输出 $17.50 → $12.00 / 百万 token（720p 约 $0.10 → $0.07 / 秒）。 | 旧 ID 也按 1.2 费率结算；**12/12 更正：**本表原记 12/03，实际迁移生效日为 12/10（未公布具体时刻）；1.2 于 11/05 GA。 |
| ✅ | **Amazon Ergo 计费** | [Ergo 官方模型卡](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)明确 Standard / Flex / Batch 同价；有 Global 和 US Geo 跨区路由，无区内路由。 | 按推理配置选费率，不给 Ergo 套通用 Batch 五折。 |
| ✅ | **CometAPI / LinkModel 截止口径** | [CometAPI](https://www.cometapi.com/campaigns/black-friday/) 12/03 05:00 UTC（北京 13:00）；[LinkModel](https://www.linkmodel.ai/blog/deepseek-v4-1-flash-vs-glm-5-3-flash) 12/02 23:59 PST，即 12/03 07:59 UTC（北京 15:59）。 | 统一首页、活动表和时间线，不把 PST 的 12/02 当作北京时间。 |
| ✅ | **Perplexity Orchestrator 免费窗口** | [官方目录](https://docs.perplexity.ai/docs/orchestrator/models)确认 DeepSeek V4.1 Flash、GLM-5.3 Flash 的输入、输出及缓存读取免费至 12/15；[官方限额](https://docs.perplexity.ai/docs/admin/rate-limits-usage-tiers)为每组织每模型 100 万 token/分钟、500 万 token/小时，缓存输入计入。 | 不等同 Pro 订阅或 ZDR；DeepSeek 未确认是 1017。 |
| ✅ | **CodingPass Go 单模型额度** | [官方额度表](https://codingpass.ai/usage-limits)列 Flash 1017 在 Go 的月 / 周 / 5h 上限为 $40 / $30 / $6.66，共享池仍为 $60 / $30 / $10；目录的 $125 对应 Plus。 | 单模型和共享窗口同时生效；周窗口从账单日开始。 |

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
| ⚫ | **OpenAI ChatGPT Business（PR #1）** | `11/23–12/07` 新建工作区窗口（旧记录曾误记为 11/30 截止，该日期已更正）**；此前窗口内新建并符合条件的 Standard/Premium 席位至 `12/31` 仍享 2× Work/Codex 每周额度；另有**独立 Fast mode 优惠**（至 `12/31`，支持模型按标准速度计用量，适用新建/现有/重激活工作区） | 此历史判断已于 12/03 按官方条款更正：新建窗口至 12/07；Fast mode 条款独立适用至 12/31 |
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
