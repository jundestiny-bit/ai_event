# 📋 附录 A：OpenKodo 全量模型价目

![Snapshot](https://img.shields.io/badge/快照日期-2026--11--28-blue)
![API Updated](https://img.shields.io/badge/接口更新-2026--11--26%2012:58Z-informational)
![Models](https://img.shields.io/badge/模型总数-79%20款-brightgreen)

> **快速跳转**：[1. 聊天模型（40）](#1-聊天模型40-款) · [2. 图像模型（4）](#2-图像模型4-款) · [3. 视频模型（33）](#3-视频模型33-款) · [4. 嵌入模型（2）](#4-嵌入模型2-款) · [5. 更新与巡检提示](#5-更新与巡检提示) · [↩ 返回主总纲](./AI_PRICING_MASTER.md#29-openkodoopenkododev全模型订阅按官方刊例价扣额度)

> [!NOTE]
> **数据源与读法**
> - **数据源**：`https://api.openkodo.dev/api/public/plans`（官网定价页自身调用的公开接口；页面表格为 JS 渲染、HTML 为空，一切数值以接口为准）。
> - **聊天价格**：标准时段 `输入 / 输出（USD / 1M token）`。**仅 DeepSeek 三款**在峰时（工作日 UTC 01:00–04:00、06:00–10:00）翻倍（×2），其余模型全天同价。
> - **缓存与限额**：`cache 读` / `cache 写` 单独计价（`—` 表示不单独收费）；`月上限` / `5h 次` 均为 **Go** 档，**Pro 全部 ×2**。
> - **目录构成**：合计 **79 款** = 40 聊天 + 33 视频 + 4 图像 + 2 嵌入。

---

## 1. 聊天模型（40 款）

| 模型 ID | 厂商 | 输入/输出 ($/M) | cache 读 | cache 写 | 上下文 | Go 月上限 | Go 5h 次 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `claude-fable-5-1` | Claude | 10 / 50 | 0.25 | 12.5 | 1,000,000 | 10 | 700 |
| `claude-fable-5-2` | Claude | 8 / 40 | 0.2 | 10 | 1,000,000 | 10 | 700 |
| `claude-haiku-4-5-20251001` | Claude | 1 / 5 | 0.1 | 1.25 | 500,000 | 50 | 4,000 |
| `claude-haiku-5-5` | Claude | 0.1 / 0.5 | 0.01 | 0.125 | 1,000,000 | 50 | 5,000 |
| `claude-opus-4-6` | Claude | 5 / 25 | 0.5 | 6.25 | 1,000,000 | 17 | 900 |
| `claude-opus-4-7` | Claude | 5 / 25 | 0.5 | 6.25 | 1,000,000 | 17 | 900 |
| `claude-opus-4-8` | Claude | 5 / 25 | 0.5 | 6.25 | 1,000,000 | 17 | 900 |
| `claude-opus-5` | Claude | 5 / 25 | 0.5 | 6.25 | 1,000,000 | 17 | 900 |
| `claude-opus-5-5` | Claude | 4 / 20 | 0.2 | 5 | 1,000,000 | 17 | 1,100 |
| `claude-sonnet-4-6` | Claude | 3 / 15 | 0.3 | 3.75 | 1,000,000 | 17 | 1,200 |
| `claude-sonnet-5` | Claude | 2 / 10 | 0.2 | 2.5 | 1,000,000 | 17 | 1,200 |
| `claude-sonnet-5-5` | Claude | 2 / 10 | 0.1 | 2.5 | 1,000,000 | 17 | 1,200 |
| `deepseek-v4-pro-0813` | DeepSeek | 0.66 / 1.98 | 0.044 | — | 1,000,000 | 17 | 1,210 |
| `deepseek-v4.1-flash-1017` | DeepSeek | 0.15 / 0.6 | 0.006 | — | 1,000,000 | 100 | 56,400 |
| `deepseek-v4.1-flash-economy` | DeepSeek | 0.12 / 0.48 | 0.0048 | — | 1,000,000 | 100 | 56,400 |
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
| `hy4` | Hunyuan | 0.834 / 2.501 | 0.042 | — | 262,144 | 60 | 2,400 |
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

> **厂商分布**：Claude 12 / GPT 8 / Qwen 5 / GLM 4 / MiniMax 4 / DeepSeek 3 / Kimi 3 / 混元 1。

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
> - **当前状态**：本表为 `2026-11-28` 快照，接口 `updated_at` 未变（`2026-11-26T12:58Z`）。
> - **近期下架**：`claude-fable-5`、`claude-opus-4-5-20251101`、`claude-sonnet-4-5-20250929`（11/26 下架，目录 82→79）。
> - **快捷复核**：定时巡检时直接拉取 `api.openkodo.dev/api/public/plans`，比对 `updated_at` 与 `models[].id` 集合即可，不必逐行人工核价。