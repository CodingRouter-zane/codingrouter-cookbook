# 模型明明存在，网关为什么报 invalid_model？先查 Live 路由，再换模型

面向用 AI SDK 接入语音助手的开发者：WebSocket 已连上，却马上收到 `invalid_model`，要换模型、换密钥，还是换路由？本文给出不靠反复付费重试的排查顺序。场景为编辑假设，不是真实客户故障。*Check the route, not just the model ID.*

资料核实：2026-11-30（北京时间）。案例来自北京时间 11 月 21 日发布的 `ai@7.0.179`，不是今天的新消息，也不是推荐锁定旧版。

## 已核实：同一个模型名，可能走错会话协议

Vercel 的发布记录及固定提交说明：旧 Gateway provider 把 `openai/gpt-live-1.1` 送到 realtime 路由，连接打开后返回 `invalid_model` 并关闭。此次变更为已知 Live ID 选择 continuous Live 模型，并支持显式 `api: 'live'`；`api: 'realtime'` 则强制旧类路由。[1][2]

因此，模型在目录里存在，不证明当前路由接受它；WebSocket 打开，也不证明会话启动成功。按名称含有“live”就统一改路由同样不可靠：上游明确保留部分其他厂商模型原有路由。[2]

## 第一步：先记录一份脱敏连接合同

记录实际安装的 `ai`、`@ai-sdk/gateway` 版本、完整 provider/model ID、选定 api、请求路径、token 签发路径、首个错误及关闭码。只记凭据类型，绝不记录密钥、完整 token、音频或客户消息。

对照下表判断下一步；它是工程建议，不是所有错误码的唯一原因。

| 观察结果 | 优先检查 | 不应立即做什么 |
| --- | --- | --- |
| 连接打开后 invalid_model | 模型与路由是否匹配 | 循环重连或随机换模型 |
| token 获取阶段失败 | 签发端权限、响应与有效期 | 将长期密钥放进浏览器 |
| 本地报不支持会话参数 | 当前适配器的能力声明 | 把旧会话配置整包复制 |
| 已有音频但关闭无最终确认 | 结束事件、usage 与关闭原因 | 直接记为完整成功 |

## 第二步：路由与 token 一起核对

固定提交中的 Live 连接使用 `/v4/ai/live-model`，按 `session-start` 启动、`session-close` 结束；token helper 对 Live 模型签发匹配的客户端凭据。[2]

只改模型选择、不核对签发端，仍可能留下协议不一致。浏览器直连还要求模型明确声明 `client-secret-websocket` 能力，不能从“支持 WebSocket”推断所有模型都支持短期 token 直连。先核对所用版本文档，再决定保留应用中继还是使用支持的直连路径。

## 第三步：给修复设清楚的通过条件

以一次合成语音会话为验收单元，分别记录：路由匹配、会话已启动、输入被接受、输出可播放、结束已确认、最终 usage。预期是一条完整证据链，不是仅看到握手成功。

例如，改路由后错误消失，却没有最终结束事件，应保留“不完整”状态，继续查关闭流程；不要直接宣称业务可用。每次只改一个层次，保留成对的模型、路由与签发配置，方便回滚。线上会话可能计费，实施方须先设预算；本文没有调用它来验证。

## 验证状态与边界

本次只交叉核对官方 release、固定提交及其文档／测试差异，未运行 SDK、浏览器音频或线上 API。上游作者的测试报告不等于 CodingRouter 实测。本文不提供已验证接入代码，不证明 CodingRouter 支持该协议、型号、价格或性能。

与[重试预算](retry-budget.md)不同，本文先查确定性的协议错配；与 SSE 半截结果不同，它处理 WebSocket 会话启动和收尾。后续若补工具，仍须独立技术交付与免费隔离证据，不能用文档冒充代码验收。

## 官方来源

1. [AI SDK 7.0.179 release](https://github.com/vercel/ai/releases/tag/ai%407.0.179)
2. [固定变更 7e55599：Live 路由、能力与测试](https://github.com/vercel/ai/commit/7e55599fc74f33525233d62cc9153cac38352d5a)
3. [该提交的 Gateway 文档](https://github.com/vercel/ai/blob/7e55599fc74f33525233d62cc9153cac38352d5a/content/providers/01-ai-sdk-providers/00-ai-gateway.mdx)
