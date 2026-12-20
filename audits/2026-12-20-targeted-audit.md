# 2026-12-20 定向事件审计

> 复核时间：北京时间 2026-12-20；范围：OpenAI/Codex、OpenKodo、OpenCode、OpenDesign、Vercel、Command Code。
> 记录原则：只保留可回溯的公开来源；公开公告不等于本账户已获得对应权益。

## 已确认的新增或口径变化

| 时间（北京） | 事件 | 证据与边界 |
|---|---|---|
| 12/19 09:30 | OpenCode v2.6.4 发布：恢复桌面会话侧栏，Web 支持 iOS 17.4+ Safari，CLI 默认保留长工具输出头尾 | [官方 release](https://github.com/anomalyco/opencode/releases/tag/v2.6.4)。属于客户端功能更新，不是 Go 额度或模型权益扩容；与 RTK 的输出裁剪能力有重叠，但不要求改现有 hooks。 |
| 12/19 10:39 | Command Code 公布 Session ID 规则：GOAT/Pro/Max 请求自北京时间 12/23 08:00 起缺少 Session ID 将返回 400 | [官方文档](https://commandcode.ai/docs/provider#session-id)。Decision 和图片生成例外；若未接入 Command Code 自定义网关，不影响现有路由。 |
| 12/19 14:30 | OpenKodo 通报 DDoS 中断后恢复 | [中断](https://x.com/OpenKodo/status/2134276357291184423) · [恢复](https://x.com/OpenKodo/status/2134276856732143948)。官方未逐模型确认恢复，不据此判断 Go 或 Ultra Fast 权益。 |
| 12/20 06:21 | NextReset 标记 Codex 公开重置完成 | [NextReset](https://nextreset.org/)。这是公开追踪器状态，不是账户级证明；仍需在 Codex Usage 查看 5 小时/周额度，不能据此自动恢复高负载任务。 |
| 12/19 | OpenAI Developers 展示 Mac 菜单栏快捷键呼出 Dot | [原帖](https://x.com/OpenAIDevs/status/213404880952961449)。属于客户端能力展示，不涉及 Codex 用量重置。 |

## 已复核但不应重复写成“新增权益”

- OpenKodo DeepSeek 1214 Ultra Fast 仍是随机开放/宣传口径，未证明 Go 全量包含。
- OpenDesign DeepSeek 1214 Eco 的 0.27× 扣减与较低排队优先级已在 12/19 记录；本次没有新的价格或隐私保证。
- Vercel Token Pass、Skydive、GPT-Live 以及 OpenRouter Realtime 等已在 12/19 记录，本轮不重复追加。
- 未进行任何付费推理、登录、账户设置、路由切换或私有仓库测试。

## 结论

本轮新增可落档内容主要是 OpenCode 2.6.4、Command Code Session ID 兼容要求、OpenKodo 中断恢复，以及 Codex 公开重置状态。所有账户级额度和套餐归属保持 UNVERIFIED，后续如要改变本地配置，应先做账户/客户端实测。
