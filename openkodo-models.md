<div align="center">

# 📋 附录 A：OpenKodo 全量模型价目表

**OpenKodo 接口历史价格快照与当前目录差异记录**

[![Snapshot](https://img.shields.io/badge/快照日期-2026--12--03（字段核查）-2563eb?style=flat-square)](./openkodo-models.md)
[![API Updated](https://img.shields.io/badge/接口更新-2026--12--01%2023%3A15Z-0891b2?style=flat-square)](https://api.openkodo.dev/api/public/plans)
[![Models](https://img.shields.io/badge/接口快照模型-37%20款-16a34a?style=flat-square)](#1-聊天模型19-款)
[![Concurrency](https://img.shields.io/badge/并发配额-Go%2020%20%2F%20Pro%2040-7c3aed?style=flat-square)](#5-更新与巡检提示)

[🏠 仓库首页](./README.md) · [📘 主总纲](./AI_PRICING_MASTER.md) · [📝 变更记录](./changelog.md) · [↩️ 返回 OpenKodo 专节](./AI_PRICING_MASTER.md#29-openkodoopenkododev共享池按模型倍率扣-credits-80--40)

---

**本页目录**：[1. 聊天模型（19）](#1-聊天模型19-款) · [2. 图像模型（0）](#2-图像模型0-款1201-已全部下架) · [3. 视频模型（18）](#3-视频模型18-款) · [4. 嵌入模型（0）](#4-嵌入模型0-款1201-已全部下架) · [5. 更新与巡检提示](#5-更新与巡检提示)

</div>

> [!NOTE]
> **数据源与口径说明**
> - **当前边界（2026-12-03）**：本页逐模型表是 12/01 `23:15Z` 的 37 款历史接口快照，不是当前全量目录。较早 12/03 API 快照曾为 36 款。两次 API 读取（`02:44:52–02:44:54 UTC`）均为 32 款；`03:05:06Z` 再读仍为 32 款（14 chat + 18 video）；官网 `/models` HTML（`02:44:54–02:44:55 UTC`）为 36 个唯一模型行。网页有而两次 API 均无的 ID 为 `glm-5.2`、`MiniMax-M2.7`、`MiniMax-M2.7-highspeed`、`MiniMax-M3`；不据此推断下线。12/02 官网 38 款为更早历史差异。
> - **价格冲突**：`deepseek-v4.1-flash-economy` 的 API 标准价 `$0.24/$0.96`、offpeak `$0.12/$0.48`，与 12/02 官网记录的标准 `$0.12/$0.48`、峰时 `$0.24/$0.96` 相反；API 没有峰谷时段定义。未能核实的现价不补写到下方历史表。详见 [12/03 changelog](./changelog.md#review-2026-12-03)。
> - **数据来源**：[`https://api.openkodo.dev/api/public/plans`](https://api.openkodo.dev/api/public/plans)（下表保留 12/01 `23:15Z` 复核的 37 款接口快照）。
> - **12/02 官网补充**：[官网模型目录](https://openkodo.dev/models)已列 **38 款（20 聊天 + 18 视频）**，重新列出的 `deepseek-v4.1-flash-economy` 输入 / 输出标准价 $0.12 / $0.48、峰时价 $0.24 / $0.96（每百万 token），[Go 定价表](https://openkodo.dev/pricing)列其单模型月上限 $100，仍受 Go 共享额度约束。新版接口与实际调用未核验，未并入下表。
> - **计划级配额**：Go `$9.9/月`（`$99/年` · 月度池 `$100` · 5h `$25` / 70,000 次 · 周 `$50` · **并发 20** · 150 RPM · 3 Key）；Pro `$19.9/月`（`$199/年` · 月度池 `$250` · 5h `$50` / 140,000 次 · 周 `$100` · **并发 40（官网与接口一致）** · 300 RPM · 6 Key）。
> - **计价字段**：表内历史聊天输入/输出与 cache 读/写取 API 基准字段（`*_price_micros_per_mtok`）；视频取 `per_second_micros` / `per_second_tiers`。当前公开 API 模型对象还返回 `credit_multiplier`；本次 14 个 chat 的范围为 `1.2–4.3`。官方 JS bundle `https://openkodo.dev/assets/index-DucM56XJ.js` 于 `2026-12-03T03:05:05Z` 观察到套餐扣费公式 `round(基准费用 × credit_multiplier)`，倍率缺失或非正时 fallback 为 `1.0`。据此推导的有效单价仅供估算，不是实际账单验证；钱包余额接续是否应用倍率待核。`—` 表示接口值为 `0` 或不单独收费。
> - **峰谷价字段（12-01 / 12-02 复核）**：本接口快照中只有 `deepseek-v4-pro-0813`（`0.66 / 1.98`，cache 读 `0.022`）与 `hy4-flash`（`0.18 / 0.72`，cache 读 `0.004`）保留非零 `offpeak_*` 字段（`deepseek-v4.1-flash-1017` 的 `offpeak_*` 已于 11-30 15:17Z 清零，`deepseek-v4.1-flash-economy` 不在此接口快照）。接口仍未返回峰谷时段定义（此前工作日 `UTC 01:00–04:00`、`06:00–10:00` 仅作历史参考 / 🔍 待核）。
> - **长上下文**：GPT 8 款模型的 `high_rate_threshold_tokens` 为 `272,000`，超过阈值按 `high_*` 字段计价，下表展示基准价。
> - **单模型限额**：`Go 月上限` / `Go 5h 次` 均为 **Go** 档配额；Pro 档以 `model_limits_detail.pro` 为准——除 `hy4` 为 **×2.5**（`$150` / `6,000 次`）外，其余模型均为 **×2**。
> - **目录构成（`2026-12-01 23:15Z` API 历史快照）**：共计 **37 款** = `19` 聊天 + `18` 视频（原 4 款图像与 2 款嵌入模型已于 `2026-12-01` 接口更新中全部下架）。



### 2026-12-03 当前目录与价格补充（不覆盖历史表）

> [API plans](https://api.openkodo.dev/api/public/plans) 于 `02:44:52–02:44:53 UTC` 与 `02:44:53–02:44:54 UTC` 两次读取均为 32 款（14 chat + 18 video）；[官网模型目录](https://openkodo.dev/models) 于 `02:44:54–02:44:55 UTC` 抓取为 36 个唯一模型行。网页有而两次 API 均无：`glm-5.2`、`MiniMax-M2.7`、`MiniMax-M2.7-highspeed`、`MiniMax-M3`。较早 12/03 API 的 36 款记录及下方 37 款静态表（12/01）均作为历史快照保留；API 于 `03:05:06Z` 再读仍为 32 款（14 chat + 18 video）；不从目录差异推断模型下线。API 的 `model_limits` 与 `model_limits_detail` 当前均为空对象，官网 [Pricing](https://openkodo.dev/pricing) 文案写明共用额度池、不再设置单模型额度上限。实际请求是否均无模型级限额尚未通过调用验证。
>
> API 当前套餐对象：Go `$9.90/月` / `$99/年`、`$100` included credits、20 并发、70,000 req/5h、5h credits `$25`、周 credits `$50`；Pro `$19.90/月` / `$199/年`、`$250` included credits、40 并发、140,000 req/5h、5h credits `$50`、周 credits `$100`。套餐额度耗尽后钱包余额扣款是否乘 `credit_multiplier`，当前 API、Pricing 页面与本次 JS 观察均未明确，待核。官网 Pricing 另列 Max `$99/月`、`$1,250` 额度；Max 未出现在本次 API `plans` 列表，结账可用性待核。
>
> 本轮模型级交叉核验如下（$/百万 token；API 与官网目录当前列价）：
>
> | 模型 ID | 输入 / 输出 | 备注 |
> | :--- | ---: | :--- |
> | `gpt-6.1-terra` | `$0.138889 / $0.694444` | 历史快照 `$1 / $5`，现价下调 |
> | `gpt-6.2-sol` | `$0.277778 / $1.388889` | 历史快照 `$2 / $10`，现价下调 |
> | `gpt-6.2-astra` | `$1.111111 / $5.555556` | 历史快照 `$8 / $40`，现价下调 |
> | `claude-fable-5-2` | `$8 / $40` | 12/03 当前 API 目录存在 |
> | `claude-opus-5-5` | `$4 / $20` | 12/03 当前 API 目录存在 |
> | `claude-sonnet-5-5` | `$2 / $10` | 12/03 当前 API 目录存在 |
> | `hy4` | `$0.833333 / $2.50` | 较 12/01 表价 `$6 / $18` 下调 |
> | `hy4-flash` | `$0.069444 / $0.277778` | 较 12/01 表价 `$0.50 / $2` 下调 |
>
> 完整来源差异、更新时间和未核边界见 [2026-12-03 changelog](./changelog.md#review-2026-12-03)。

### 2026-12-03 `credit_multiplier` 字段与推导单价（API 03:05:06Z；JS 03:05:05Z）

> 2026-12-03T03:05:06Z 读取 [`api/public/plans`](https://api.openkodo.dev/api/public/plans)：响应共 **32 款（14 chat + 18 video）**；API 模型对象直接提供 `credit_multiplier`。官网当前 bundle [`index-DucM56XJ.js`](https://openkodo.dev/assets/index-DucM56XJ.js) 于 `2026-12-03T03:05:05Z` 观察到扣 credits 公式 `round(基准费用 × credit_multiplier)`，并在倍率缺失或非正时回退至 `1.0`；该代码是本轮直接读取官网所得，并非指定上游 compare patch 的文件内容。下表仅列 API 此次返回的聊天模型，单位为每百万 token；有效单价 = 基准价 × 倍率，四舍五入展示。它是字段和公式推导，不是实际结算/账单验证。当前 API 14 个 chat 的倍率范围是 `1.2–4.3`；上游 patch 中 MiniMax `1.0` 的说法单列为上游资料，本次 API 不含 MiniMax，不能视为当前 14 款 API 观察。API 当前只列 Go / Pro；官网 Pricing 另列 Max `$99/月`、`$1,250` credits，Max 未出现在 API `plans` 响应。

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

> 上述 API 读取时，`glm-5.2` 与三款 MiniMax 仍出现在官网模型目录但不在 API 响应中；这仅为来源与时间快照差异，不据此推断下架。上游 patch 曾称 MiniMax 倍率 `1.0`；本次 API 14 个 chat 的倍率为 `1.2–4.3`，该 `1.0` 不属于此 API 样本，JS 的通用 fallback 也不证明这些特定模型当前倍率。套餐 API 字段：Go `$9.90/月`、`$99/年`、`$100` credits、5h `$25`、周 `$50`、20 并发；Pro `$19.90/月`、`$199/年`、`$250` credits、5h `$50`、周 `$100`、40 并发。官网网页 Max 与 API 目录的差异以及 API/官网标价口径仍按各自来源记录。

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
> **历史快照及 2026-12-03 巡检边界**
> - **接口历史快照**：`2026-12-01T23:15:44Z`；Go 计划 `updated_at` = `2026-11-30T01:50:42Z`，Pro 计划 `updated_at` = `2026-11-30T16:34:16Z`，当时最新模型更新 = **`2026-12-01T23:15:44Z`**（当次 37 款历史表）。12/03 API 的 Go `updated_at` 为 `2026-12-03T00:13:21Z`，Pro 为 `2026-11-30T16:34:16Z`，模型最新为 `2026-12-02T15:00:59Z`；截至 12/03 `02:44Z` API 为 32 款、官网 HTML 为 36 行的来源差异及冲突字段见本页上方与 changelog。
> - **12-02 目录大幅精简（68 → 37 款，-31）**：
>   - **聊天（29 → 19）**：下架全系 Qwen（`qwen3.6-plus`、`qwen3.7-max`、`qwen3.7-plus`、`qwen3.8-flash`、`qwen3.8-max`）、全系 Kimi（`kimi-k2.7-code`、`kimi-k3`、`kimi-k3.1-pro`）、`deepseek-v4.1-flash-economy` 与 `MiniMax-M3.1-Flash`。
>   - **单价上调**：`glm-5.3-flashx`（`2026-12-01T16:06:10Z`）输入/输出由 `0.37 / 1.25` 调为 **`0.3944 / 1.3803`**，cache 读由 `0.075` 调为 **`0.1124`**。
>   - **多模态与嵌入（33+4+2 → 18+0+0）**：下架全部 4 款图像模型、全部 2 款嵌入模型，以及 15 款视频模型（全部 4 款 ByteDance Seedance、全部 7 款 HappyHorse、全部 4 款 MiniMax-H3）。
> - **计划档位**：Go `$9.9/月`（`$99/年`，pool `$100`，5h `$25`，周 `$50`，**20 并发**，70,000 req/5h）；Pro `$19.9/月`（`$199/年`，pool `$250`，5h `$50`，周 `$100`，**40 并发**，140,000 req/5h）。计划金额与并发无变化。
> - **早前下架（仍残留在 `model_limits` 中为 0 用量）**：`claude-fable-5-2`、`claude-haiku-5-5`、`claude-opus-5-5`、`claude-sonnet-5-5`（11-30）；`claude-fable-5-1`、`claude-haiku-4-5-20251001`、`claude-opus-4-6/4-7/4-8/5`、`claude-sonnet-4-6/5`（11-28）；`claude-fable-5`、`claude-opus-4-5-20251101`、`claude-sonnet-4-5-20250929`（11-26）。切勿据此判断在售。
> - **快捷巡检**：定时巡检直接拉取 `api.openkodo.dev/api/public/plans`，比对 `plans[].updated_at`、`models[].updated_at` 与 `models[].code` 集合即可。
