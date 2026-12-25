# 用户不说话，语音助手还在计费？待机与断线之间怎样选

面向语音 SaaS 和 Agent 应用团队：用户停下来查资料时，继续连接、进入待机，还是直接断开？本文帮助你同时检查空闲费用与恢复条件，而不是用“关麦”代替会话管理。

资料核实：2026-12-25（北京时间）。这是常青成本指南，不是今日新功能公告。以下客户场景为编辑假设；算例不是实测账单。

## 事实：静音不等于暂停推理

OpenAI [11月19日更新记录](https://developers.openai.com/api/docs/changelog)已介绍 GPT-Live 的 WebRTC standby；不能将今天的核实日期当发布日期。[当前定价](https://developers.openai.com/api/docs/pricing)与[模型页](https://developers.openai.com/api/docs/models/gpt-live-1.2)列出 `gpt-live-1.2` 音频 active 为0.05美元/分钟，standby 为0.02美元/分钟，按秒计费；分享视频时 active 总价为0.07美元/分钟。后台模型和工具另计。这些不是 CodingRouter 报价。

[成本指南](https://developers.openai.com/api/docs/guides/voice-latency-cost)明确：关麦仍可能保持 active，等待后台工作也可能继续计时。standby 的低费率要求 WebRTC 会话确实暂停推理，不是只要没人讲话就自动适用。

我们的判断是：**先确认状态，再比较单价；省掉的连接时间，不能以丢失首句或重复执行任务为代价。**

## 三种策略，不按一个固定秒数硬切

| 情况 | 优先评估 | 通过条件 |
| --- | --- | --- |
| 用户正在交互，或短暂停顿后仍需连贯响应 | 保持 active，或设置合适待机超时 | 允许用户思考，不因短暂停顿误关 |
| 用户暂时安静，但应继续听语音唤醒 | WebRTC standby | 收到真实暂停/恢复事件，并保留麦克风轨道 |
| 长时间离开，应用能主动恢复入口与状态 | 关闭后重建 | 首句不丢、上下文可恢复、未完操作可对账 |

[会话指南](https://developers.openai.com/api/docs/guides/live-conversations#managing-idle-sessions)要求配置 `wake_policy.type: speech`，并以5—60的整数秒设置 `idle_timeout_s`；省略超时后，首次唤醒后的推理会保持活跃。用 `session.paused`、`session.resumed` 判断切换，不能只看 UI 的“静音”字样。待机后短句的首次响应可能更慢，需由应用实测取舍。

关闭前还要确认播放结束、没有必须依赖当前会话的待办。先保存上下文与操作状态，等待 `session.closed`；断开的会话不能监听唤醒，重连入口及首段音频保全由应用负责。恢复时检查后台操作状态，避免再次提交已经完成的动作。

## 一笔虚构账：差额不是收益承诺

假设同样有2分钟音频 active，另有3分钟已经被正确归类的空闲时间，无视频：

- 空闲仍全部 active：5 × 0.05 = **0.25美元**。
- 3分钟确实进入 standby：2 × 0.05 + 3 × 0.02 = **0.16美元**。

差额0.09美元只展示计价逻辑，不代表真实节省率。切入待机前的等待仍须归入 active；后台、工具及其他服务费用未计入。关闭重建的实际代价未知，不能直接填零后宣布它最便宜。

默认 WebRTC 初始化计入15秒语音时长，该部分会抵扣后续运行时长，不能再额外加15秒。[初始化费用说明](https://developers.openai.com/api/docs/guides/voice-latency-cost#webrtc-initialization-charges)应与重连次数一起核对，不能简化为“每重连一次固定多收15秒”。

## 把判断留下证据，再决定上线

建议在同任务、同模型和同网络条件下，对照记录：状态切换时刻、最终 usage、用户说完到首个可播放回复的时间，以及恢复后的任务状态。保留脱敏会话/操作标识，不记录密钥或原始客户音频。

验收至少覆盖三件事：短暂停顿不误断；待机或重连后首句不丢；后台动作不会因恢复而重复。关闭未获最终确认时标记“收尾未确认”，不要把断网当完整结束。只有费用更低且体验、正确性满足业务门槛，才有理由采用新策略。

本文新增的是空闲策略与恢复成本的决策，不重复[Live 路由排错](../troubleshooting/ai-sdk-live-route-invalid-model.md)的模型/协议检查。本次只核文档并复算虚构算例，未运行 SDK、音频或线上 API；不证明 CodingRouter 支持这些参数，也不承诺延迟或成本收益。后续改进应基于合法脱敏的状态与账单记录，价格和限制在实施前重核。

English: Compare idle-session charges with recovery reliability, not just the standby rate.
