<div align="center">

# 📋 附录 A：OpenKodo 全量模型价目表

**基于 `openkodo.dev` 公开接口 `api/public/plans` 的全量模型定价、限额与倍率快照**

[![Snapshot](https://img.shields.io/badge/快照日期-2026--12--02-2563eb?style=flat-square)](./openkodo-models.md)
[![API Updated](https://img.shields.io/badge/接口更新-2026--12--01%2023%3A15Z-0891b2?style=flat-square)](https://api.openkodo.dev/api/public/plans)
[![Models](https://img.shields.io/badge/接口快照模型-37%20款-16a34a?style=flat-square)](#1-聊天模型19-款)
[![Concurrency](https://img.shields.io/badge/并发配额-Go%2020%20%2F%20Pro%2040-7c3aed?style=flat-square)](#5-更新与巡检提示)

[🏠 仓库首页](./README.md) · [📘 主总纲](./AI_PRICING_MASTER.md) · [📝 变更记录](./changelog.md) · [↩️ 返回 OpenKodo 专节](./AI_PRICING_MASTER.md#29-openkodoopenkododev全模型订阅按官方刊例价扣额度-80--40)

---

**本页目录**：[1. 聊天模型（19）](#1-聊天模型19-款) · [2. 图像模型（0）](#2-图像模型0-款1201-已全部下架) · [3. 视频模型（18）](#3-视频模型18-款) · [4. 嵌入模型（0）](#4-嵌入模型0-款1201-已全部下架) · [5. 更新与巡检提示](#5-更新与巡检提示)

</div>

> [!NOTE]
> **数据源与口径说明**
> - **数据来源**：[`https://api.openkodo.dev/api/public/plans`](https://api.openkodo.dev/api/public/plans)（下表保留 12/01 `23:15Z` 复核的 37 款接口快照）。
> - **12/02 官网补充**：[官网模型目录](https://openkodo.dev/models)已列 **38 款（20 聊天 + 18 视频）**，重新列出的 `deepseek-v4.1-flash-economy` 输入 / 输出标准价 $0.12 / $0.48、峰时价 $0.24 / $0.96（每百万 token），[Go 定价表](https://openkodo.dev/pricing)列其单模型月上限 $100，仍受 Go 共享额度约束。新版接口与实际调用未核验，未并入下表。
> - **计划级配额**：Go `$9.9/月`（`$99/年` · 月度池 `$100` · 5h `$25` / 70,000 次 · 周 `$50` · **并发 20** · 150 RPM · 3 Key）；Pro `$19.9/月`（`$199/年` · 月度池 `$250` · 5h `$50` / 140,000 次 · 周 `$100` · **并发 40（官网与接口一致）** · 300 RPM · 6 Key）。
> - **计价字段**：表内聊天输入/输出与 cache 读/写取 API 基准字段（`*_price_micros_per_mtok`）；视频取 `per_second_micros` / `per_second_tiers`。`—` 表示接口值为 `0` 或不单独收费。
> - **峰谷价字段（12-01 / 12-02 复核）**：本接口快照中只有 `deepseek-v4-pro-0813`（`0.66 / 1.98`，cache 读 `0.022`）与 `hy4-flash`（`0.18 / 0.72`，cache 读 `0.004`）保留非零 `offpeak_*` 字段（`deepseek-v4.1-flash-1017` 的 `offpeak_*` 已于 11-30 15:17Z 清零，`deepseek-v4.1-flash-economy` 不在此接口快照）。接口仍未返回峰谷时段定义（此前工作日 `UTC 01:00–04:00`、`06:00–10:00` 仅作历史参考 / 🔍 待核）。
> - **长上下文**：GPT 8 款模型的 `high_rate_threshold_tokens` 为 `272,000`，超过阈值按 `high_*` 字段计价，下表展示基准价。
> - **单模型限额**：`Go 月上限` / `Go 5h 次` 均为 **Go** 档配额；Pro 档以 `model_limits_detail.pro` 为准——除 `hy4` 为 **×2.5**（`$150` / `6,000 次`）外，其余模型均为 **×2**。
> - **目录构成（`2026-12-02` 快照）**：共计 **37 款** = `19` 聊天 + `18` 视频（原 4 款图像与 2 款嵌入模型已于 `2026-12-01` 接口更新中全部下架）。

---

## 1. 聊天模型（19 款）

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

## 3. 视频模型（18 款）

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
> **2026-12-02 复核状态与巡检要点**
> - **接口快照**：`2026-12-02`；Go 计划 `updated_at` = `2026-11-30T01:50:42Z`，Pro 计划 `updated_at` = `2026-11-30T16:34:16Z`，最新模型更新 = **`2026-12-01T23:15:44Z`**（`deepseek-v4.1-flash-1017` / `glm-5.3` / `glm-5.3-flash`，当次复核 37 款目录与单价无变化）。
> - **12-02 目录大幅精简（68 → 37 款，-31）**：
>   - **聊天（29 → 19）**：下架全系 Qwen（`qwen3.6-plus`、`qwen3.7-max`、`qwen3.7-plus`、`qwen3.8-flash`、`qwen3.8-max`）、全系 Kimi（`kimi-k2.7-code`、`kimi-k3`、`kimi-k3.1-pro`）、`deepseek-v4.1-flash-economy` 与 `MiniMax-M3.1-Flash`。
>   - **单价上调**：`glm-5.3-flashx`（`2026-12-01T16:06:10Z`）输入/输出由 `0.37 / 1.25` 调为 **`0.3944 / 1.3803`**，cache 读由 `0.075` 调为 **`0.1124`**。
>   - **多模态与嵌入（33+4+2 → 18+0+0）**：下架全部 4 款图像模型、全部 2 款嵌入模型，以及 15 款视频模型（全部 4 款 ByteDance Seedance、全部 7 款 HappyHorse、全部 4 款 MiniMax-H3）。
> - **计划档位**：Go `$9.9/月`（`$99/年`，pool `$100`，5h `$25`，周 `$50`，**20 并发**，70,000 req/5h）；Pro `$19.9/月`（`$199/年`，pool `$250`，5h `$50`，周 `$100`，**40 并发**，140,000 req/5h）。计划金额与并发无变化。
> - **早前下架（仍残留在 `model_limits` 中为 0 用量）**：`claude-fable-5-2`、`claude-haiku-5-5`、`claude-opus-5-5`、`claude-sonnet-5-5`（11-30）；`claude-fable-5-1`、`claude-haiku-4-5-20251001`、`claude-opus-4-6/4-7/4-8/5`、`claude-sonnet-4-6/5`（11-28）；`claude-fable-5`、`claude-opus-4-5-20251101`、`claude-sonnet-4-5-20250929`（11-26）。切勿据此判断在售。
> - **快捷巡检**：定时巡检直接拉取 `api.openkodo.dev/api/public/plans`，比对 `plans[].updated_at`、`models[].updated_at` 与 `models[].code` 集合即可。
