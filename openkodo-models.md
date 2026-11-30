# 📋 附录 A：OpenKodo 全量模型价目

![Snapshot](https://img.shields.io/badge/快照日期-2026--11--30-blue)
![API Updated](https://img.shields.io/badge/接口更新-2026--11--30%2001:50Z-informational)
![Models](https://img.shields.io/badge/模型总数-68%20款-brightgreen)

> **快速跳转**：[1. 聊天模型（29）](#1-聊天模型29-款) · [2. 图像模型（4）](#2-图像模型4-款) · [3. 视频模型（33）](#3-视频模型33-款) · [4. 嵌入模型（2）](#4-嵌入模型2-款) · [5. 更新与巡检提示](#5-更新与巡检提示) · [↩ 返回主总纲](./AI_PRICING_MASTER.md#29-openkodoopenkododev全模型订阅按官方刊例价扣额度)

> [!NOTE]
> **数据源与读法**
> - **数据源**：`https://api.openkodo.dev/api/public/plans`（官网定价页自身调用的公开接口；页面表格为 JS 渲染、HTML 为空，一切数值以接口为准）。
> - **价格口径**：表内聊天输入/输出与 cache 读/写取 API 基准字段（`*_price_micros_per_mtok`）；图像取 `per_image_micros` / `per_image_2k_micros` / `per_input_image_micros`，视频取 `per_second_micros` / `per_second_tiers`。`—` 表示接口值为 0 / 不单独收费。
> - **峰时/谷时**：API 另返回 `offpeak_*` 字段：DeepSeek 三款为基准价的 50%（例：`deepseek-v4-pro-0813` offpeak 0.66 / 1.98、cache 读 0.022），`hy4-flash` 为 0.18 / 0.72、cache 读 0.004；其余聊天模型 `offpeak_*` 为 0，图像/视频的 offpeak 与基准一致，嵌入模型的 offpeak 为接口默认字段（0.18 / 0.72 / 0.004）。接口未返回峰谷时段定义；此前记录的工作日 UTC 01:00–04:00、06:00–10:00 本轮未能从接口复核，仅作历史参考。
> - **长上下文**：GPT 8 款 `high_rate_threshold_tokens` = 272,000，超过阈值按 `high_*` 字段计价，表内仍为基准价。
> - **缓存与限额**：`月上限` / `5h 次` 均为 **Go** 档；Pro 档以 `model_limits_detail.pro` 为准：除 `hy4` 为 ×2.5（`$150` / `6,000`）外，其余均 ×2。计划级 Go $100 / Pro $250、5h $25 / $50、周 $50 / $100。
> - **目录构成**：合计 **68 款** = 29 聊天 + 33 视频 + 4 图像 + 2 嵌入。

---

## 1. 聊天模型（29 款）

| 模型 ID | 厂商 | 输入/输出 ($/M) | cache 读 | cache 写 | 上下文 | Go 月上限 | Go 5h 次 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `deepseek-v4-pro-0813` | DeepSeek | 1.32 / 3.96 | 0.044 | — | 1,000,000 | 17 | 1,210 |
| `deepseek-v4.1-flash-1017` | DeepSeek | 0.3 / 1.2 | 0.006 | — | 1,000,000 | 100 | 56,400 |
| `deepseek-v4.1-flash-economy` | DeepSeek | 0.24 / 0.96 | 0.0048 | — | 1,000,000 | 100 | 56,400 |
| `glm-5.2` | GLM | 1.4 / 4.4 | 0.26 | — | 1,000,000 | 66 | 957 |
| `glm-5.3` | GLM | 1.4 / 4.4 | 0.26 | — | 1,000,000 | 100 | 1,450 |
| `glm-5.3-flash` | GLM | 0.15 / 0.5 | 0.03 | — | 1,000,000 | 66 | 7,700 |
| `glm-5.3-flashx` | GLM | 0.37 / 1.25 | 0.075 | — | 131,072 | 66 | 7,700 |
| `gpt-5.6-sol` | GPT | 4 / 20 | 0.4 | 5 | 1,052,672 | 17 | 900 |
| `gpt-5.6-terra` | GPT | 2 / 12 | 0.2 | 2.5 | 1,052,672 | 17 | 1,200 |
| `gpt-6-astra` | GPT | 10 / 50 | 1 | 12.5 | 1,052,672 | 10 | 700 |
| `gpt-6-sol` | GPT | 2 / 10 | 0.2 | 2.5 | 1,052,672 | 17 | 1,200 |
| `gpt-6.1-sol` | GPT | 2 / 10 | 0.1 | 2.5 | 1,052,672 | 17 | 1,200 |
| `gpt-6.1-terra` | GPT | 1 / 5 | 0.05 | 1.25 | 1,050,000 | 17 | 1,200 |
| `gpt-6.2-astra` | GPT | 8 / 40 | 0.4 | 10 | 1,052,672 | 10 | 700 |
| `gpt-6.2-sol` | GPT | 2 / 10 | 0.1 | 2.5 | 1,052,672 | 17 | 1,200 |
| `hy4` | Hunyuan | 6 / 18 | 0.3 | — | 262,144 | 60 | 2,400 |
| `hy4-flash` | Hunyuan | 0.5 / 2 | 0.02 | — | 1,000,000 | 30 | 3,500 |
| `kimi-k2.7-code` | Kimi | 0.95 / 4 | 0.19 | — | 1,000,000 | 66 | 1,210 |
| `kimi-k3` | Kimi | 3 / 15 | 0.3 | — | 1,000,000 | 17 | 121 |
| `kimi-k3.1-pro` | Kimi | 2 / 10 | 0.2 | — | 1,000,000 | 17 | 176 |
| `MiniMax-M2.7` | MiniMax | 0.3 / 1.2 | 0.06 | — | 1,000,000 | 17 | 726 |
| `MiniMax-M2.7-highspeed` | MiniMax | 0.6 / 2.4 | 0.06 | — | 1,000,000 | 17 | 363 |
| `MiniMax-M3` | MiniMax | 0.6 / 2.4 | 0.12 | — | 1,000,000 | 66 | 3,850 |
| `MiniMax-M3.1-Flash` | MiniMax | 0.15 / 0.6 | 0.015 | — | 1,000,000 | 22 | 4,730 |
| `qwen3.6-plus` | Qwen | 0.5 / 3 | 0.1 | — | 1,000,000 | 17 | 726 |
| `qwen3.7-max` | Qwen | 2.5 / 7.5 | 0.5 | — | 1,000,000 | 17 | 198 |
| `qwen3.7-plus` | Qwen | 0.4 / 1.6 | 0.08 | — | 1,000,000 | 66 | 5,170 |
| `qwen3.8-flash` | Qwen | 0.16 / 0.47 | 0.016 | — | 1,000,000 | 33 | 6,490 |
| `qwen3.8-max` | Qwen | 2 / 6 | 0.25 | — | 1,000,000 | 17 | 198 |

> **厂商分布**：GPT 8 / Qwen 5 / GLM 4 / MiniMax 4 / DeepSeek 3 / Kimi 3 / Hunyuan 2（合计 29 款）。

---

## 2. 图像模型（4 款）

> 每张 USD；`输入图` 为以图生图时的输入图附加费；`2K 增强` 为开启 2K 输出时的单价。

| 模型 ID | 厂商 | 每张 | 2K 增强 | 输入图 | 文本输入 ($/M) |
| :--- | :--- | ---: | ---: | ---: | ---: |
| `wan2.7-image` | Alibaba | $0.030 | — | — | 0.18 |
| `wan2.7-image-pro` | Alibaba | $0.075 | — | — | 0.18 |
| `qwen-image-3.0` | Qwen | $0.027 | — | $0.003 | 0.18 |
| `qwen-image-3.0-pro` | Qwen | $0.037 | $0.075 | $0.003 | 0.18 |

---

## 3. 视频模型（33 款）

> USD / 秒；`分档` 为对应分辨率单价；`soundExtra` 为加音效附加费。

| 模型 ID | 厂商 | 基准 ($/s) | 分档 ($/s) |
| :--- | :--- | ---: | :--- |
| `wan3.0-video` | Alibaba | 0.090 | 1080P 0.180, 480P 0.045, 720P 0.090 |
| `wan3.0-video-prime` | Alibaba | 0.135 | 1080P 0.270, 480P 0.067, 720P 0.135 |
| `doubao-seedance-2-0-260128` | ByteDance | 0.149 | 1080P 0.372, 480P 0.067, 4K 0.758, 720P 0.149 |
| `doubao-seedance-2-0-fast-260128` | ByteDance | 0.120 | 480P 0.054, 720P 0.120 |
| `doubao-seedance-2-0-mini-260615` | ByteDance | 0.074 | 480P 0.034, 720P 0.074 |
| `doubao-seedance-2-5-260628` | ByteDance | 0.227 | 1080P 0.561, 480P 0.102, 720P 0.227 |
| `happyhorse-1.0-i2v` | HappyHorse | 0.067 | 1080P 0.120, 720P 0.067 |
| `happyhorse-1.0-r2v` | HappyHorse | 0.067 | 1080P 0.120, 720P 0.067 |
| `happyhorse-1.0-t2v` | HappyHorse | 0.067 | 1080P 0.120, 720P 0.067 |
| `happyhorse-1.0-video-edit` | HappyHorse | 0.067 | 1080P 0.120, 720P 0.067 |
| `happyhorse-1.1-i2v` | HappyHorse | 0.067 | 1080P 0.090, 480P 0.034, 720P 0.067 |
| `happyhorse-1.1-r2v` | HappyHorse | 0.067 | 1080P 0.090, 480P 0.034, 720P 0.067 |
| `happyhorse-1.1-t2v` | HappyHorse | 0.067 | 1080P 0.090, 480P 0.034, 720P 0.067 |
| `kling-3.0` | Kling | 0.090 | 1080P 0.120, 4K 0.450, 720P 0.090, soundExtra 0.045 |
| `kling-3.0-i2v` | Kling | 0.090 | 1080P 0.120, 4K 0.450, 720P 0.090, soundExtra 0.045 |
| `kling-3.0-motion-control` | Kling | 0.135 | 1080P 0.180, 720P 0.135 |
| `kling-3.0-omni` | Kling | 0.090 | 1080P 0.120, 4K 0.450, 720P 0.090, soundExtra 0.045 |
| `kling-3.0-turbo` | Kling | 0.120 | 1080P 0.150, 720P 0.120 |
| `kling-3.0-turbo-i2v` | Kling | 0.120 | 1080P 0.150, 720P 0.120 |
| `MiniMax-H3` | MiniMax | 0.075 | 1080P 0.120, 720P 0.075 |
| `MiniMax-H3-Highspeed` | MiniMax | 0.060 | 1080P 0.060, 720P 0.060 |
| `MiniMax-H3-Lite` | MiniMax | 0.039 | 1080P 0.039, 480P 0.024, 720P 0.039 |
| `MiniMax-H3-Max` | MiniMax | 0.066 | 1080P 0.066, 480P 0.044, 720P 0.066 |
| `viduq3` | Vidu | 0.034 | 1080P 0.042, 540P 0.020, 720P 0.034 |
| `viduq3-mix` | Vidu | 0.067 | 1080P 0.082, 720P 0.067 |
| `viduq3-pro` | Vidu | 0.056 | 1080P 0.067, 540P 0.025, 720P 0.056 |
| `viduq3-pro-fast` | Vidu | 0.034 | 1080P 0.042, 720P 0.034 |
| `viduq3-pro-i2v` | Vidu | 0.056 | 1080P 0.067, 540P 0.025, 720P 0.056 |
| `viduq3-pro-start-end` | Vidu | 0.056 | 1080P 0.067, 540P 0.025, 720P 0.056 |
| `viduq3-turbo` | Vidu | 0.034 | 1080P 0.037, 540P 0.020, 720P 0.034 |
| `viduq3-turbo-i2v` | Vidu | 0.034 | 1080P 0.037, 540P 0.020, 720P 0.034 |
| `viduq3-turbo-r2v` | Vidu | 0.028 | 1080P 0.037, 540P 0.011, 720P 0.028 |
| `viduq3-turbo-start-end` | Vidu | 0.034 | 1080P 0.037, 540P 0.020, 720P 0.034 |

> **厂商分布**：Vidu 10 / HappyHorse 7 / Kling 6 / ByteDance Seedance 4 / MiniMax 4 / Alibaba 2（合计 33 款）。

---

## 4. 嵌入模型（2 款）

> USD / 1M token。

| 模型 ID | 厂商 | 输入 | 输出 |
| :--- | :--- | ---: | ---: |
| `qwen3-vl-embedding` | Qwen | 0.105 | 0.720 |
| `qwen3.7-text-embedding` | Qwen | 0.075 | 0.720 |

---

## 5. 更新与巡检提示

> [!TIP]
> - **当前状态**：本表为 `2026-11-30` 快照；Go / Pro 计划 `updated_at` = `2026-11-30T01:50:42Z`，模型最新 = `2026-11-29T09:39:52Z`（`hy4` / `hy4-flash`）。本轮已按接口全量复核。
> - **2026-11-30 变更**：聊天模型 32 → **29**、目录 71 → **68**；下架 `claude-fable-5-2`、`claude-haiku-5-5`、`claude-opus-5-5`、`claude-sonnet-5-5`；新增 `hy4-flash`（0.5 / 2，cache 读 0.02，Go 30 / 3,500）。`hy4` 输入/输出 0.834 / 2.501 → **6 / 18**、cache 读 0.042 → **0.3**，Go 上限 60 / 2,400 不变，Pro 由按 ×2 推算的 120 / 4,800 改为接口实际 **150 / 6,000（×2.5）**。DeepSeek 三款表内口径由 offpeak 价改为 API 基准价（1.32 / 3.96、0.3 / 1.2、0.24 / 0.96），offpeak 仍为基准 50%；接口价格字段未变。
> - **计划档位**：Go $100 / Pro $250、5h $25 / $50、周 $50 / $100、5h 请求 70,000 / 140,000；本轮计划 `updated_at` 更新至 2026-11-30T01:50:42Z，金额未变。
> - **早前下架**：`claude-fable-5-1`、`claude-haiku-4-5-20251001`、`claude-opus-4-6`、`claude-opus-4-7`、`claude-opus-4-8`、`claude-opus-5`、`claude-sonnet-4-6`、`claude-sonnet-5`（2026-11-28）；`claude-fable-5`、`claude-opus-4-5-20251101`、`claude-sonnet-4-5-20250929`（2026-11-26，仍以 0 用量形式残留在 `model_limits` 里，勿据此判断在售）。
> - **未能确认**：接口未返回峰谷时段定义（此前记录的工作日 UTC 01:00–04:00、06:00–10:00 本轮无法从接口复核）；`hy4-flash` 的 `offpeak_*` 与接口默认字段一致，是否刻意启用需以官网页面/客服进一步确认。
> - **快捷复核**：定时巡检时直接拉取 `api.openkodo.dev/api/public/plans`，比对 `plans[].updated_at` 与 `models[].code` 集合即可，不必逐行人工核价。
