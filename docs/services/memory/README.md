# 记忆与反馈服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/memory.yaml) · [本服务逐项评审](../../architecture/capability-review.md#memory)

> **状态**　v0.1 设计提案，配套[总架构 v0.3](../../architecture/README.md#memory)。面向复盘负责人、分析师、数据治理人员和 RDE。文中的业务、权限和版本均为设计示例。契约与入口已按 [v0.4 修订决议](../../architecture/revision-v0.4.md)更新。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

团队需要避免两类损失。一类是每次复盘都从头追问口径与处理过程，另一类是把个人说法、过时经验或一次偶然结果当成团队事实。记忆服务只保留**经授权且对后续任务有明确定义用途**的摘要与证据关系。写入、再利用、评测和共享分别判断。

一次服务要处理三种很不一样的请求。**“下次请先给结论”**可以成为个人偏好。**“这笔新客净额可能多算了”**成为有待核实的异议。**“这次投放带来多少新增用户”**要求对账和识别条件。三者可共用许可、版本、索引和删除机制，只有最后一种需要真实实施范围和效果证据。

**业务专题**　[预算复盘](architecture.md#case) · [记忆边界](#boundary) · [对象和保留策略](data-model.md#objects) · [读取与纠正](capabilities/recall.md#recall) · [效果与案例](capabilities/outcome.md#outcome) · [撤回与删除](capabilities/case-governance.md#deletion)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [MEM-01 留存与复用许可](capabilities/retention.md) | 来源允许读取时能否跨任务保留？ | 内部协作 |
| [MEM-02 摘要与显式偏好](capabilities/context.md) | 临时要求可以覆盖已保存的偏好吗？ | [`memory.save_context`](contracts/README.md#save_context) |
| [MEM-03 召回与历史索引](capabilities/recall.md) | 如何复用历史分析而不泄漏其他人的记录？ | [`memory.retrieve_context`](contracts/README.md#retrieve_context) · [`memory.get_analysis_history`](contracts/README.md#get_analysis_history) · [`memory.get_user_preference`](contracts/README.md#get_user_preference) |
| [MEM-04 反馈与处置](capabilities/feedback.md) | 一句“数字不对”如何变成可核实的修正？ | [`memory.record_feedback`](contracts/README.md#record_feedback) |
| [MEM-05 措施复盘](capabilities/outcome.md) | 为什么已生效仍不能评价增量？ | [`memory.track_outcome`](contracts/README.md#track_outcome) |
| [MEM-06 候选与撤回](capabilities/case-governance.md) | 案例从个人复盘变成团队资料还差什么？ | [`memory.save_verified_case`](contracts/README.md#save_verified_case) |

**执行模式**　只写调用者本人范围的 `save_context`、`record_feedback`、`track_outcome` 为 `autonomous`，调用方不提供 `permit_ref`，留存许可由 MEM-01 按策略判定并在输出返回。登记共享案例候选的 `save_verified_case` 为 `managed`。反馈处置、案例撤回等人工动作走[管理接口](contracts/README.md#admin)。删除与撤回的受理入口是平台治理流程，本服务只实现本域的 `ApplyErasure`。

**联调与验收**　[内部流程](capabilities/feedback.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#memory) · [故障与边界检查](acceptance.md#acceptance)

<a id="boundary"></a>

## 六种“记住”由谁负责

| 用户语言 | 负责对象与服务 | 能否自动带入下一次对话 |
| --- | --- | --- |
| “查询超时了，接着上一步做” | 平台运行记录、检查点、步骤与幂等键 | 同一任务在授权仍有效时恢复。P0 就需具备 |
| “这是谁批准、什么时候发的” | 审批、执行账本、回执和必要审计 | 只通过受控查询回答，不作为偏好或经验 |
| “把上次的那张表再发我看看” | 数据或展示服务中的原始版本 | 检查用途、期限、口径和权限，记忆里只允许有受控线索 |
| “以后月报先讲结论，金额用万元” | 个人展示偏好，单位仅限等价格式转换 | 明确允许的用途和期限内可复用。跨币种转换需专门口径 |
| “上次复核过这个客户分组，记得有跨区重复” | 有证据的分析摘要、纠正记录和适用条件 | 提示再次验证。原数据变化时不能沿用旧结论 |
| “把这次成功或失败的经验教给全团队” | 记忆形成候选，知识服务审核发布。知识服务依赖记忆服务，记忆服务不调用知识服务 | 通过团队共享授权后按知识条目检索，原个人记录不随之公开 |

**P0 的可恢复性与 P2 的跨任务记忆独立。** 用户拒绝长期记忆后，仍可完成当次分析、查找已获授权的资产和追溯必要审计。平台不能借日志保留之名，把完整对话作为后续个性化素材。

如果停用本服务，仍应能跑完查询、审批、外部对账和审计。产品必须明确显示“本次使用”“保存为个人设置”“留作项目复盘”“申请团队可见”的差异，默认不把本次工作转为长期共享材料。
