# CodingRouter Cookbook

Practical guides for evaluating and integrating AI model APIs.

面向开发者与 AI 团队的模型 API 接入、成本分析和应用实践资料库。由 CodingRouter 整理，帮助你把模型能力转化为可检查、可维护的应用。

## 从这里开始

| 教程 | 解决的问题 |
| --- | --- |
| [Grok Voice latest 与版本控制](docs/troubleshooting/grok-voice-latest-version-control.md) | 接口没变时，怎样记录别名变化并验收模型升级？ |
| [语音待机与恢复成本](docs/updates/2026-12-25-live-standby-recovery-cost.md) | 用户不说话时，怎样比较 active、standby 与断线重建？ |
| [审批续跑与服务端工具上下文](docs/troubleshooting/ai-sdk-approval-continuation-context.md) | 第一次审批正确，恢复执行时怎样核对当前定义、输入与权限？ |
| [后台窗口与按期交付成本](docs/updates/2026-12-18-background-window-task-cost.md) | 模型 Token 有折扣，为什么每个按期合格结果仍可能更贵？ |
| [AI SDK 遥测与应用日志边界](docs/troubleshooting/ai-sdk-telemetry-content-boundaries.md) | 关闭内容记录后，如何逐层检查原文是否仍进入诊断链？ |
| [Agent 自托管部署与责任清单](docs/updates/2026-12-11-claude-self-hosted-deployment-boundary.md) | 服务搬进内网后，推理去向、身份和隔离预算怎样验收？ |
| [Claude 线程失效与断流恢复](docs/troubleshooting/claude-message-threads-recovery.md) | 少传历史后，404、断流与进程重启该续接还是重建？ |
| [Live 路由 invalid_model 排错](docs/troubleshooting/ai-sdk-live-route-invalid-model.md) | WebSocket 连上后仍失败，怎样区分模型名、路由和会话状态？ |
| [API 接入前的验收清单](docs/api-acceptance.md) | 接口能返回内容，是否足够上线？ |
| [重试、停止与回退](docs/troubleshooting/retry-budget.md) | API 失败后，怎样避免越重试越慢？ |
| [工具禁用的执行边界](docs/troubleshooting/tool-choice-none.md) | 写了 `toolChoice: 'none'`，怎样确认工具真的不会执行？ |
| [自动拒绝后的签名与密钥轮换](docs/troubleshooting/ai-sdk-auto-denial-signature.md) | 升级 AI SDK 后，怎样撤销旧审批签名并恢复合法审批？ |
| [流式 JSON 片段与最终值](docs/troubleshooting/partial-json-streaming.md) | 一个片段暂时不是合法 JSON，何时才算真正失败？ |
| [Claude IP 白名单边界与锁死检查](docs/troubleshooting/claude-ip-allowlist-boundaries.md) | 限制密钥来源时，怎样避免漏掉运行环境或锁死管理员？ |
| [Claude API 2026-10-21 代理鉴权迁移](docs/troubleshooting/claude-api-2026-10-21-proxy-auth-migration.md) | SDK 改发 Authorization 后，怎样避免旧代理和双凭据配置失效？ |
| [Claude EFS 选型与完整成本](docs/updates/2026-11-27-claude-efs-selection-cost.md) | 零留存不另收费，为什么仍要评估云账单和功能改造？ |
| [每个有效任务究竟花了多少钱](docs/effective-task-cost.md) | 如何比较不同接口的实际成本？ |
| [用 CSV 离线复算有效任务成本](examples/effective-task-cost/README.md) | 如何把失败、返工和零合格结果计入单位成本？ |
| [Claude Sonnet 4.5 退役迁移检查](docs/updates/2026-11-20-claude-sonnet-4-5-retirement.md) | 官方已确认退役后，怎样清理旧路由并验收替代配置？ |
| [Claude Opus 4.8 fast 迁移与成本检查](docs/updates/2026-11-13-claude-opus-4-8-fast-migration.md) | fast 已移除，怎样清理 speed 与回退配置并比较迁移成本？ |
| [给 Agent 的搜索和抓取设费用边界](docs/updates/2026-10-23-deepseek-search-fetch-cost.md) | 固定订阅如何处理按次增长的联网工具费？ |
| [LiteLLM Enterprise 安全升级检查](docs/updates/2026-10-30-litellm-enterprise-master-key-security.md) | Release 页写“无需行动”，为什么安全公告仍要求判断版本？ |
| [Grok Imagine 旧 slug 迁移检查](docs/updates/2026-11-06-grok-imagine-image-quality-migration.md) | 接口仍成功，怎样确认画质档和成本没有悄悄变化？ |
| [Claude 客户计费与垫付边界](docs/updates/2026-12-04-claude-linked-billing-cost-boundary.md) | 客户自付失败后，怎样避免无意垫付或把半截结果当成功？ |
| [理解用户自带额度的应用模式](docs/user-funded-apps.md) | 如何区分授权、额度与应用接入？ |

## 阅读说明

各篇正文标明资料核实日期与适用范围。首批三篇核实于 2026-10-15；常青教程中的历史案例不作为当天新发布消息。文章明确区分官方能力、分析建议和示意数据；没有进行付费 API 调用或线上性能实测。第三方产品能力不代表 CodingRouter 已支持同一功能。

后续更新关注模型/API 变化、接入教程和实际应用案例。已有内容会随官方接口变化修订，修改记录通过 Git 提交保留。

## 如何提出问题

欢迎提交文档纠错、兼容性问题和教程建议。描述问题时，请提供所需模型、应用场景、接入工具与预计调用量。报错示例请先脱敏，勿公开 API 密钥或客户数据。

商务需求可通过本仓库所有者 GitHub 个人主页中自行公开的联系方式沟通。本仓库不作模型官方授权、服务可用性、性能或收益承诺。

## 来源与使用

各文章列出官方参考来源。本文档以自己的结构和应用分析编写，不包含第三方项目源代码；第三方代码与素材的使用应遵循各自许可证。本仓库许可证尚未选定，不代表自动授予第三方素材许可。
