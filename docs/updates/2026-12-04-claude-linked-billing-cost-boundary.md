# 客户自己付 Claude 账单，为什么应用仍可能承担费用？

资料核实：2026-12-04（北京时间）。Linked billing 于 2026-11-17 公测发布；本文是基于当前文档的常青决策指南，不是今日新闻。

面向服务已有 Claude API 客户的 SaaS 团队：客户愿意自付模型费，应用却想在额度不足时继续服务。读完可确定每次请求由谁付款、失败后何时停止、何时允许垫付。以下场景是编辑假设，不是真实客户反馈。

## 关联成功，不等于每次都由客户付款

官方 Linked billing 仍为 beta。应用方和客户组织须符合 Anthropic 直付 API 计费资格；只有订阅、没有 API 访问权，或经云市场结算的组织不能据此使用客户计费。关联状态也不能证明下一次请求可计费。[概览][1]、[客户管理][3]

使用应用 operator service account 时，请求体的 `billing_policy.bill_to` 为 `user_profile` 才指定客户付款；省略策略或设为 `self` 则由应用付款。客户自己的 OAuth access token 只能向该客户计费，不能把两种凭据路径混为一谈。[概览][1]

关键边界是：指定客户付款却无法计费，API 会拒绝，**不会自动改扣应用账户**。应用若选择以 `self` 重新发送，才产生新的自费选择。我的建议是把“服务是否继续”与“付款方是否改变”分开审批，别把兜底藏在通用重试中。

## 先定失败动作，再承诺连续服务

| 现场 | 建议动作 | 验收判断 |
| --- | --- | --- |
| 客户计费请求完成 | 按原策略交付 | 付款意图与完整结果分别留证 |
| 客户计费被拒绝 | 提示恢复；没有批准就暂停 | 不自动切为应用自费 |
| 已批准应用垫付 | 检查预算后显式发起自费请求 | 记录批准依据及新请求 ID |
| 输出中途收到计费错误 | 标记不完整并停止当作成功交付 | HTTP 200 不等于任务完成 |

拒绝原因持续时，重复同一请求不能解决 402/403；新关联最初约十秒的传播延迟是例外。先查凭据、关联与计费原因，不是一律要求重新授权。Messages 与兼容端点的错误细节不同，应按官方各端点说明处理。[错误说明][2]

流式计费错误可能发生在 HTTP 200 之后。被截断的回复本身不收费，但此前已完成的步骤可能收费；不能把整项任务标成“失败所以零费用”。[错误说明][2]

## 用一张记录表检查成本归属

建议每次保留：内部任务 ID、供应商 request ID、预期付款方、错误阶段、结果是否完整、自费批准与预算。只留排错必要元数据，不留密钥、access token 或客户原文。

例如假设客户额度不足：未批准垫付，就展示恢复入口并暂停；已批准，也先过应用侧预算门槛，再显式自费重发。预期结果是付款变化可追溯，而不是保证不中断。

不要用 Console 的统计做即时预算闸门：客户付款请求仍增加 Requests/Tokens，但不增加 Your spend；该页不显示客户实际价格，统计也有延迟。[客户管理][3] 预算控制与业务结果检查应独立设计。

## 验证与限制

本篇只完成官方资料核对和处置规则审读，未实现或运行接入代码，未访问客户账户、发起收费调用或证明节省比例。后续可用虚构记录演练正常、拒绝、流中断与未获准垫付四条路径，再按真实端点验收。beta 行为及资格可能变化；本文不表示 CodingRouter 已支持该计费模式。

English: Choose the payer per request; make self-funded fallback explicit and audit incomplete results separately.

[1]: https://platform.claude.com/docs/en/manage-claude/oauth-apps/linked-billing
[2]: https://platform.claude.com/docs/en/manage-claude/oauth-apps/linked-billing/errors
[3]: https://platform.claude.com/docs/en/manage-claude/oauth-apps/linked-billing/manage-customers

原始事件：[2026-11-17 官方发布记录](https://platform.claude.com/docs/en/release-notes/overview#november-17-2026)。
