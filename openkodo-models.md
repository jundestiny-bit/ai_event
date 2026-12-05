<div align="center">

# 📋 附录 A：OpenKodo 全量模型价目表

**OpenKodo 接口历史价格快照与当前目录差异记录**

[![Snapshot](https://img.shields.io/badge/快照日期-2026--12--03（字段核查）-2563eb?style=flat-square)](./openkodo-models.md)
[![API Updated](https://img.shields.io/badge/接口更新-2026--12--01%2023%3A15Z-0891b2?style=flat-square)](https://api.openkodo.dev/api/public/plans)
[![Models](https://img.shields.io/badge/接口快照模型-37%20款-16a34a?style=flat-square)](#1-聊天模型19-款)
[![Concurrency](https://img.shields.io/badge/并发配额-Go%2020%20%2F%20Pro%2040-7c3aed?style=flat-square)](#5-更新与巡检提示)

[🏠 仓库首页](./README.md) · [📘 主总纲](./AI_PRICING_MASTER.md) · [📝 变更记录](./changelog.md) · [↩️ 返回 OpenKodo 专节](./AI_PRICING_MASTER.md#29-openkodoopenkododev共享池按模型倍率扣-credits-89--45)

---

**本页目录**：[1. 聊天模型（19）](#1-聊天模型19-款) · [2. 图像模型（0）](#2-图像模型0-款1201-已全部下架) · [3. 视频模型（18）](#3-视频模型18-款) · [4. 嵌入模型（0）](#4-嵌入模型0-款1201-已全部下架) · [5. 更新与巡检提示](#5-更新与巡检提示)

</div>

> [!NOTE]
> **数据源与口径摘要（2026-12-03）**
> - **页面定位**：下方逐模型表为 `12/01 23:15Z` 的 **37 款历史接口快照**（19 聊天 + 18 视频）；`12/03` 实时 API 为 **32 款**（14 chat + 18 video），官网 `/models` 为 36 行。
> - **计划级配额**：Go `$9.9/月`（`$99/年` · 池 `$100` · 5h `$25` / 70k req · 周 `$50` · **20 并发** · 150 RPM · 3 Key）；Pro `$19.9/月`（`$199/年` · 池 `$250` · 5h `$50` / 140k req · 周 `$100` · **40 并发** · 300 RPM · 6 Key）。
> - **12/05 官网补充**：[官网 Pricing](https://openkodo.dev/pricing) 与 [Billing](https://openkodo.dev/docs/billing) 当前均列 Go **3** / Pro **20** 个 API Key；12/03 的 Pro **6** 个为旧快照，不代表当前公开规格。定价页仍写共用额度池、不按模型分别限流；[官方 X 预告](https://x.com/OpenKodo/status/2128923662036410426)将采用固定模型额度，但实际生效时间与扣减规则本轮未验证。
> - **计价与倍率**：官网取消单模型月上限、改为共用池 + `credit_multiplier`（`round(基准费用 × credit_multiplier)`）；下表基准价取 `*_price_micros_per_mtok`（视频取 `per_second_micros` / `per_second_tiers`），`—` 表示 `0` 或不单独收费；GPT 8 款超 `272,000` token 按 `high_*` 计价。
> - **来源与冲突**：数据源 [`api.openkodo.dev/api/public/plans`](https://api.openkodo.dev/api/public/plans)；`deepseek-v4.1-flash-economy` 12/02 官网与 API 峰谷价相反，详见 [12/03 changelog](./changelog.md#review-2026-12-03)。

<details>
<summary><b>📋 展开查看：数据源字段说明、峰谷口径与 12/01–12/03 历史边界明细</b></summary>

- **目录边界明细（12/01–12/03）**：本页逐模型表是 `12/01 23:15Z` 复核的 37 款历史接口快照（原 4 款图像与 2 款嵌入已于 12/01 下架）；较早 12/03 API 快照曾为 36 款；两次 API 读取（`02:44:52–02:44:54 UTC`）与 `03:05:06Z` 再读均为 32 款（14 chat + 18 video）；官网 `/models` HTML（`02:44:54–02:44:55 UTC`）为 36 个唯一模型行。网页有而两次 API 均无：`glm-5.2`、`MiniMax-M2.7`、`MiniMax-M2.7-highspeed`、`MiniMax-M3`（不据此推断下线）。
- **12/02 官网补充**：[官网模型目录](https://openkodo.dev/models)曾列 **38 款（20 聊天 + 18 视频）**，重列 `deepseek-v4.1-flash-economy`（标准 `$0.12 / $0.48`、峰时 `$0.24 / $0.96`），[Go 定价表](https://openkodo.dev/pricing)列其单模型月上限 `$100`；新版接口与实际调用未核验，未并入下表。
- **峰谷价字段（12-01 / 12-02 复核）**：12/01 接口快照中仅 `deepseek-v4-pro-0813`（`0.66 / 1.98`，cache 读 `0.022`）与 `hy4-flash`（`0.18 / 0.72`，cache 读 `0.004`）保留非零 `offpeak_*` 字段（`deepseek-v4.1-flash-1017` 的 `offpeak_*` 已于 `11-30 15:17Z` 清零，`deepseek-v4.1-flash-economy` 不在 12/01 快照内）。接口仍未返回峰谷时段定义（此前工作日 `UTC 01:00–04:00`、`06:00–10:00` 仅作历史参考 / 🔍 待核）。
- **历史单模型限额**：下表 `Go 月上限` / `Go 5h 次` 均为 **Go** 档历史配额；Pro 档以 `model_limits_detail.pro` 为准——除 `hy4` 为 **×2.5**（`$150` / `6,000 次`）外，其余模型均为 **×2**。当前 API `model_limits` 与 `model_limits_detail` 均为空对象。

</details>

### 2026-12-03 当前目录与价格补充（不覆盖历史表）

- **实时口径**：API 返回 **32 款（14 chat + 18 video）**，官网 `/models` 为 36 行；`model_limits` 均为空对象，官网 [Pricing](https://openkodo.dev/pricing) 写明共用池、取消单模型上限（实际调用未测）。Max `$99/月` / `$1,250` 仅官网列出，API `plans` 未返回、结账可用性待核。
- **计价公式**：官方 JS bundle [`index-DucM56XJ.js`](https://openkodo.dev/assets/index-DucM56XJ.js) 扣 credits 公式为 `round(基准费用 × credit_multiplier)`（缺失或非正回退 `1.0`；套餐耗尽转钱包是否乘倍率待核）。下方有效单价为公式推导，非实际账单验证。

<details>
<summary><b>🔍 展开查看：12/03 API vs 官网目录差异与 JS Bundle 审计说明</b></summary>

- **抓取时间戳**：[API plans](https://api.openkodo.dev/api/public/plans) 于 `02:44:52–02:44:54 UTC` 两次读取及 `03:05:06Z` 再读均为 32 款；[官网模型目录](https://openkodo.dev/models) 于 `02:44:54–02:44:55 UTC` 抓取为 36 行；JS bundle 于 `2026-12-03T03:05:05Z` 直接读取官网所得（并非上游 compare patch 文件）。
- **目录差异与 MiniMax 口径**：网页有而 API 无：`glm-5.2`、`MiniMax-M2.7`、`MiniMax-M2.7-highspeed`、`MiniMax-M3`（仅来源与时间快照差异，不据此推断下架）。上游 patch 曾称 MiniMax 倍率 `1.0`，本次 API 14 个 chat 倍率为 `1.2–4.3` 且不含 MiniMax，JS 通用 fallback 亦不证明特定模型当前倍率。
- **完整差异与边界**：见 [2026-12-03 changelog](./changelog.md#review-2026-12-03)。

</details>

**本轮模型级交叉核验（$/百万 token；API 与官网目录当前列价）**：

| 模型 ID | 输入 / 输出 | 备注 |
| :--- | ---: | :--- |
| `gpt-6.1-terra` | `$0.138889 / $0.694444` | 历史快照 `$1 / $5`，现价下调 |
| `gpt-6.2-sol` | `$0.277778 / $1.388889` | 历史快照 `$2 / $10`，现价下调 |
| `gpt-6.2-astra` | `$1.111111 / $5.555556` | 历史快照 `$8 / $40`，现价下调 |
| `claude-fable-5-2` | `$8 / $40` | 12/03 当前 API 目录存在 |
| `claude-opus-5-5` | `$4 / $20` | 12/03 当前 API 目录存在 |
| `claude-sonnet-5-5` | `$2 / $10` | 12/03 当前 API 目录存在 |
| `hy4` | `$0.833333 / $2.50` | 较 12/01 表价 `$6 / $18` 下调 |
| `hy4-flash` | `$0.069444 / $0.277778` | 较 12/01 表价 `$0.50 / $2` 下调 |

### 2026-12-03 `credit_multiplier` 字段与推导单价（API 03:05:06Z；JS 03:05:05Z）

| 模型 ID | API 基准输入/输出 ($/M) | API `credit_multiplier` | 推导有效输入/输出 (credits/M) |
| :--- | ---: | ---: | ---: |
| `claude-fable-5-2` | `8.0000 / 40.0000` | `1.2×` | `9.6000 / 48.0000` |
| `claude-opus-5-5` | `4.0000 / 20.0000` | `1.2×` | `4.8000 / 24.0000` |
| `claude-sonnet-5-5` | `2.0000 / 10.0000` | `1.2×` | `2.4000 / 12.0000` |
| `deepseek-v4-pro-0813` | `1.3200 / 3.9600` | `1.4×` | `1.8480 / 5.5440` |
| `deepseek-v4.1-flash-1017` | `0.3000 / 1.2000` | `1.4×` | `0.4200 / 1.6800` |
| `deepseek-v4.1-flash-economy` | `0.2400 / 0.9600` | `3.2×` | `0.7680 / 3.0720` |
| `glm-5.3` | `1.4000 / 4.4000` | `1.5×` | `2.1000 / 6.6000` |
| `glm-5.3-flash` | `0.1500 / 0.5000` | `1.5×` | `0.2250 / 0.7500` |
| `glm-5.3-flashx` | `0.3944 / 1.3803` | `1.5×` | `0.5915 / 2.0704` |
| `hy4` | `0.8333 / 2.5000` | `1.5×` | `1.2500 / 3.7500` |
| `hy4-flash` | `0.0694 / 0.2778` | `1.5×` | `0.1042 / 0.4167` |
| `gpt-6.1-terra` | `0.1389 / 0.6944` | `4.3×` | `0.5972 / 2.9861` |
| `gpt-6.2-astra` | `1.1111 / 5.5556` | `4.3×` | `4.7778 / 23.8889` |
| `gpt-6.2-sol` | `0.2778 / 1.3889` | `4.3×` | `1.1944 / 5.9722` |

---

## 1. 聊天模型（19 款；12/01 接口历史快照）

| 模型 ID | 厂商 | 输入 / 输出 ($/M) | cache 读 | cache 写 | 上下文 | Go 月上限 ($) | Go 5h 次 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `deepseek-v4-pro-0813` | DeepSeek | `1.32 / 3.96` | 0.044 | — | 1,000,000 | 17 | 1,210 |
| `deepseek-v4.1-flash-1017` | DeepSeek | `0.30 / 1.20` | 0.006 | — | 1,000,000 | 100 | 56,400 |
| `glm-5.2` | GLM | `1.40 / 4.40` | 0.26 | — | 1,000,000 | 66 | 957 |
| `glm-5.3` | GLM | `1.40 / 4.40` | 0.26 | — | 1,000,000 | 100 | 1,450 |
| `glm-5.3-flash` | GLM | `0.15 / 0.50` | 0.03 | — | 1,000,000 | 66 | 7,700 |
| `glm-5.3-flashx` | GLM | `0.3944 / 1.3803` | 0.1124 | — | 131,072 | 66 | 7,700 |
| `gpt-5.6-sol` | GPT | `4.00 / 20.00` | 0.40 | 5.00 | 1,052,672 | 17 | 900 |
| `gpt-5.6-terra` | GPT | `2.00 / 12.00` | 0.20 | 2.50 | 1,052,672 | 17 | 1,200 |
| `gpt-6-astra` | GPT | `10.00 / 50.00` | 1.00 | 12.50 | 1,052,672 | 10 | 700 |
| `gpt-6-sol` | GPT | `2.00 / 10.00` | 0.20 | 2.50 | 1,052,672 | 17 | 1,200 |
| `gpt-6.1-sol` | GPT | `2.00 / 10.00` | 0.10 | 2.50 | 1,052,672 | 17 | 1,200 |
| `gpt-6.1-terra` | GPT | `1.00 / 5.00` | 0.05 | 1.25 | 1,050,000 | 17 | 1,200 |
| `gpt-6.2-astra` | GPT | `8.00 / 40.00` | 0.40 | 10.00 | 1,052,672 | 10 | 700 |
| `gpt-6.2-sol` | GPT | `2.00 / 10.00` | 0.10 | 2.50 | 1,052,672 | 17 | 1,200 |
| `hy4` | Hunyuan | `6.00 / 18.00` | 0.30 | — | 262,144 | 60 | 2,400 |
| `hy4-flash` | Hunyuan | `0.50 / 2.00` | 0.02 | — | 1,000,000 | 30 | 3,500 |
| `MiniMax-M2.7` | MiniMax | `0.30 / 1.20` | 0.06 | — | 1,000,000 | 17 | 726 |
| `MiniMax-M2.7-highspeed` | MiniMax | `0.60 / 2.40` | 0.06 | — | 1,000,000 | 17 | 363 |
| `MiniMax-M3` | MiniMax | `0.60 / 2.40` | 0.12 | — | 1,000,000 | 66 | 3,850 |

> **厂商分布**：GPT `8` / GLM `4` / MiniMax `3` / DeepSeek `2` / Hunyuan `2`（合计 **19** 款；原 Qwen `5` 款、Kimi `3` 款、`deepseek-v4.1-flash-economy`、`MiniMax-M3.1-Flash` 已于 `12-01` 下架）。注：`glm-5.3-flashx` 接口精确值为 `394,366 / 1,380,280` micros（cache 读 `112,394` micros）。

---

## 2. 图像模型（0 款，12/01 已全部下架）

> 原 `wan2.7-image`、`wan2.7-image-pro`、`qwen-image-3.0`、`qwen-image-3.0-pro`（4 款）已于 `2026-12-01` 从 `api/public/plans` 目录移除，当前图像模型在售数为 `0`。

---

## 3. 视频模型（18 款；12/01 接口历史快照）

> 美元 / 秒（USD/s）；`分档` 为对应分辨率单价；`soundExtra` 为加音效附加费。

<details open>
<summary><b>🎬 展开 / 收起：18 款视频模型明细表（Vidu 10 · Kling 6 · Alibaba 2）</b></summary>

| 模型 ID | 厂商 | 基准 ($/s) | 分档 ($/s) |
| :--- | :--- | ---: | :--- |
| `wan3.0-video` | Alibaba | 0.090 | `1080P` 0.180 · `480P` 0.045 · `720P` 0.090 |
| `wan3.0-video-prime` | Alibaba | 0.135 | `1080P` 0.270 · `480P` 0.067 · `720P` 0.135 |
| `kling-3.0` | Kling | 0.090 | `1080P` 0.120 · `4K` 0.450 · `720P` 0.090 · `soundExtra` 0.045 |
| `kling-3.0-i2v` | Kling | 0.090 | `1080P` 0.120 · `4K` 0.450 · `720P` 0.090 · `soundExtra` 0.045 |
| `kling-3.0-motion-control` | Kling | 0.135 | `1080P` 0.180 · `720P` 0.135 |
| `kling-3.0-omni` | Kling | 0.090 | `1080P` 0.120 · `4K` 0.450 · `720P` 0.090 · `soundExtra` 0.045 |
| `kling-3.0-turbo` | Kling | 0.120 | `1080P` 0.150 · `720P` 0.120 |
| `kling-3.0-turbo-i2v` | Kling | 0.120 | `1080P` 0.150 · `720P` 0.120 |
| `viduq3` | Vidu | 0.034 | `1080P` 0.042 · `540P` 0.020 · `720P` 0.034 |
| `viduq3-mix` | Vidu | 0.067 | `1080P` 0.082 · `720P` 0.067 |
| `viduq3-pro` | Vidu | 0.056 | `1080P` 0.067 · `540P` 0.025 · `720P` 0.056 |
| `viduq3-pro-fast` | Vidu | 0.034 | `1080P` 0.042 · `720P` 0.034 |
| `viduq3-pro-i2v` | Vidu | 0.056 | `1080P` 0.067 · `540P` 0.025 · `720P` 0.056 |
| `viduq3-pro-start-end` | Vidu | 0.056 | `1080P` 0.067 · `540P` 0.025 · `720P` 0.056 |
| `viduq3-turbo` | Vidu | 0.034 | `1080P` 0.037 · `540P` 0.020 · `720P` 0.034 |
| `viduq3-turbo-i2v` | Vidu | 0.034 | `1080P` 0.037 · `540P` 0.020 · `720P` 0.034 |
| `viduq3-turbo-r2v` | Vidu | 0.028 | `1080P` 0.037 · `540P` 0.011 · `720P` 0.028 |
| `viduq3-turbo-start-end` | Vidu | 0.034 | `1080P` 0.037 · `540P` 0.020 · `720P` 0.034 |

</details>

> **厂商分布**：Vidu `10` / Kling `6` / Alibaba `2`（合计 **18** 款；原 Seedance `4` 款、HappyHorse `7` 款、MiniMax-H3 `4` 款共 15 款已于 `12-01` 下架）。

---

## 4. 嵌入模型（0 款，12/01 已全部下架）

> 原 `qwen3-vl-embedding`、`qwen3.7-text-embedding`（2 款）已于 `2026-12-01` 从 `api/public/plans` 目录移除，当前嵌入模型在售数为 `0`。

---

## 5. 更新与巡检提示

> [!TIP]
> **巡检边界（2026-12-03）**
> - **快捷巡检**：定时巡检直接拉取 `api.openkodo.dev/api/public/plans`，比对 `plans[].updated_at`、`models[].updated_at` 与 `models[].code` 集合即可。

> - **当前时间戳**：12/03 API 中 Go `updated_at = 2026-12-03T00:13:21Z`，Pro `updated_at = 2026-11-30T16:34:16Z`，最新模型 `2026-12-02T15:00:59Z`；12/01 历史表基准为 `2026-12-01T23:15:44Z`。
> - **计划档位**：Go `$9.9/月`（`$99/年`，pool `$100`，5h `$25`，周 `$50`，**20 并发**，70k req/5h）；Pro `$19.9/月`（`$199/年`，pool `$250`，5h `$50`，周 `$100`，**40 并发**，140k req/5h）。

<details>
<summary><b>🗂️ 展开查看：11/26–12/02 历史下架与调价记录（含残留在 0 用量列表中的旧模型）</b></summary>

- **12-01 / 12-02 目录精简（68 → 37 款，-31）**：
  - **聊天（29 → 19）**：下架全系 Qwen（`qwen3.6-plus`、`qwen3.7-max`、`qwen3.7-plus`、`qwen3.8-flash`、`qwen3.8-max`）、全系 Kimi（`kimi-k2.7-code`、`kimi-k3`、`kimi-k3.1-pro`）、`deepseek-v4.1-flash-economy` 与 `MiniMax-M3.1-Flash`。
  - **单价上调**：`glm-5.3-flashx`（`2026-12-01T16:06:10Z`）输入/输出由 `0.37 / 1.25` 调为 **`0.3944 / 1.3803`**，cache 读由 `0.075` 调为 **`0.1124`**。
  - **多模态与嵌入（33+4+2 → 18+0+0）**：下架全部 4 款图像模型、全部 2 款嵌入模型，以及 15 款视频模型（全部 4 款 ByteDance Seedance、全部 7 款 HappyHorse、全部 4 款 MiniMax-H3）。
- **早前下架（曾残留在 `model_limits` 中为 0 用量，切勿据此判断在售）**：`claude-fable-5-2`、`claude-haiku-5-5`、`claude-opus-5-5`、`claude-sonnet-5-5`（11-30）；`claude-fable-5-1`、`claude-haiku-4-5-20251001`、`claude-opus-4-6/4-7/4-8/5`、`claude-sonnet-4-6/5`（11-28）；`claude-fable-5`、`claude-opus-4-5-20251101`、`claude-sonnet-4-5-20250929`（11-26）。

</details>

### 2026-12-05 API 重新拉取（40 款；12/05 09:48 实测真实倍率）

> 2026-12-05 重新拉取 [`api/public/plans`](https://api.openkodo.dev/api/public/plans) 返回 **40 款（16 chat + 24 video）**：**回归 `claude-haiku-5-5`（`$0.1/$0.5`）**、**新增 `gpt-6-luna`（`$0.0139/$0.0694`）** → 聊天 16 款；**新增视频 `HappyHorse 1.1`（i2v/r2v/t2v 各 `$0.18/$0.72`）与 `MiniMax-H3`（`Highspeed`/`Max`）共 6 款** → 视频 24 款。12/03 起公开接口已隐藏 `credit_multiplier` 字段，但 **12/05 09:48 真实 API 扣费实测（`X-OpenKodo-Credits-Used-Micros` 与 `Remaining-Micros` 实扣 1:1 一致）** 证实服务端仍执行暗倍率：

| 模型 | 12/05 实测倍率 | 真实扣费单价 ($/M) | 备注 |
| :--- | :---: | ---: | :--- |
| `gpt-6.2-astra` | **`3.33×`** | **`$3.70 / $18.50`** | 约常规刊例 4.6 折 |
| `gpt-6.2-sol` | **`3.33×`** | **`$0.93 / $4.63`** | 约常规刊例 4.6 折 |
| `gpt-6.1-terra` | **`3.28×`** | **`$0.46 / $2.28`** | 较 12/03 的 4.3× 下调 |
| `deepseek-v4.1-flash-economy` | **`2.38×`** | **`$0.57 / $2.29`** | 仍比 `1017` 贵约 4 倍，避坑 |
| `glm-5.3-flashx` | **`1.23×`** | **`$0.49 / $1.70`** | — |
| `glm-5.3-flash` | **`~1.00×`** | **`~$0.15 / $0.50`** | — |
| `MiniMax-M4` | **`~0.92×`** | **`~$0.74 / $2.85`** | 新增 |
| `deepseek-v4.1-flash-1017` | **`0.48×`**（谷时） | **`$0.14 / $0.58`** | 实测触发谷时半价 |
| `hy4-flash` | **`0.55×`**（谷时） | **`~$0.04 / $0.15`** | 实测触发谷时半价 |

> `claude-opus-5-5` / `claude-sonnet-5-5` 在 Go 档仍返回 `HTTP 403 model_not_in_plan`（限 `Pro / Max`）。高频变动延续，维持画中线暂不参与评分；真实计费链路已透明化，但后端仍执行分组暗倍率。

