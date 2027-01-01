# 交付与执行服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/action.yaml) · [本服务逐项评审](../../architecture/capability-review.md#action)

> **版本**　v0.1 设计提案，配套 [Hi-Services 架构设计 v0.3 · 交付与执行服务](../../architecture/README.md#action)。面向运营、业务审批人、财务、值班团队和 RDE。本文使用虚构审批、操作和回执说明设计，未发送消息、创建任务或变更预算。契约与入口已按 [v0.4 修订决议](../../architecture/revision-v0.4.md)更新。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

交付与执行服务负责**把一次已获准的业务意图转成范围明确的外部操作，并能证明哪些效果已经发生、哪些尚未确认**。收到日报、读完日报、接手调查、调好渠道额度、产生实际花费，分别需要不同证据。用一条“执行成功”概括它们会让后续复盘失去依据。

**首个研发目标**　经营群日报、缺货排查工单、渠道预算调整共用一套授权检查、业务幂等、提交、回执和补救流程。目标系统适配器只处理它能够证明的动作。服务必须能明确区分渠道接单、消息到达、工单创建和配置实际生效。

**业务专题**　[经营日报](architecture.md#case) · [边界与成功条件](#scope) · [意图与审批](data-model.md#model) · [外发前检查](capabilities/command-validation.md#authorization) · [登记和幂等](capabilities/operation-ledger.md#idempotency) · [状态与对账](capabilities/reconciliation.md#reconciliation) · [撤权和补偿](capabilities/remediation.md#correction) · [预算动作](architecture.md#budget) · [Skills](contracts/README.md#skills)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [ACT-01 目标能力目录](capabilities/target-registry.md) | 怎样判断一个目标适合自动执行？ | 内部协作 |
| [ACT-02 意图与授权核验](capabilities/command-validation.md) | “发给运营”在执行前还缺什么？ | 内部接口 [`RegisterIntent`](contracts/README.md#internal) |
| [ACT-03 操作登记与并发](capabilities/operation-ledger.md) | 同一业务动作换了请求键还能去重吗？ | 内部协作 |
| [ACT-04 目标提交](capabilities/dispatch.md) | 切断连接时怎样确定下一步？ | [`action.send_message`](contracts/README.md#send_message) · [`action.publish_report`](contracts/README.md#publish_report) · [`action.create_ticket`](contracts/README.md#create_ticket) · [`action.create_task`](contracts/README.md#create_task) · [`action.update_document`](contracts/README.md#update_document) · [`action.trigger_workflow`](contracts/README.md#trigger_workflow) |
| [ACT-05 回执与对账](capabilities/reconciliation.md) | 一张回执到底证明了什么？ | [`action.get_task_status`](contracts/README.md#get_task_status) |
| [ACT-06 撤权与补救](capabilities/remediation.md) | 失效通知到达后能撤回哪些影响？ | 事件订阅与[管理接口](contracts/README.md#admin) |

**执行模式**　六个执行工具全部为 `managed`，只由托管任务中的受信步骤调用，不向宿主的工具发现暴露。宿主要触发对外动作时提交对应的具名流程，只装 Skill 的宿主做到草稿为止。`action.get_task_status` 为只读，保持 `autonomous`。交付意图由编排器经 `RegisterIntent` 提交，ACT-02 登记并保存。批准经企业审批系统取得，由 ACT-03 经 `ApprovalClaimPort` 占用。

**联调与验收**　[内部流程](architecture.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#action) · [故障与边界检查](acceptance.md#acceptance)

<a id="scope"></a>

## 哪个服务决定内容、权限和结果

| 环节 | 负责人或服务 | 交付边界 |
| --- | --- | --- |
| 定义、取数、加工和分析 | 语义、数据、加工与分析服务 | 提供可追踪事实和结论，不决定谁可以接收 |
| 报告、摘要、导出文件、预览 | 展示服务 | 固定内容和访问要求。受控导出不自动扩大可见范围 |
| 证据检查 | 质量服务和专业复核人 | 核对目标版本、数据、数值、引文和限制。通过质量检查仍需单独外发授权 |
| 日程和业务事件 | 调度器、监控和编排器 | 识别本次业务窗或事件与是否仍需发送，向 ACT-02 提交交付意图。定时日报由调度器触发对应的具名流程 |
| 资格、金额限制与方案 | 规则、决策和业务负责人 | 规则提供约束，决策提供建议 `decision_ref`，业务方的选择登记为 `choice_ref`。执行入口只接受 `choice_ref`，未获执行批准不能变更生产设置 |
| 身份与批准 | 身份、授权和审批平台 | 验证操作者、代理、目的、受众、金额、有效期、风险和职责分离 |
| 提交、核实和补救 | 交付与执行服务、受控目标系统 | 只按已批准的范围执行。保存目标回执与待核查项，不自行审批 |
| 实绩与效果 | 数据、分析、记忆与业务团队 | 按实际生效范围和观察期核对，区分目标系统动作、实绩与可归因增量 |

## 四份不可混用的材料

- `TargetCapabilities` 说明目标能做什么、是否支持条件更新、可以查到何种证据及其有效期限。由适配器维护方提交，业务与安全负责人认可可用场景。
- `VerifiedCommand` 固定业务请求、精确内容、目标分项、受众、期望效果、执行约束与授权引用。只代表本次核验时成立，排队后必须重查。
- `AttemptResult` 描述一次远端调用的直接结果。它可能只有请求编号、可能给出完成凭据，也可能在提交后完全失去响应。
- `Receipt` 是经校验的目标事实，包含匹配的操作、分项、证据类别、发生与记录时刻、外部对象和实际效果。服务依据回执更新状态，普通调用者没有写回执权限。

## 换业务和换目标系统的工作量

同一工单系统已有获准项目、队列、受众和回执语义时，增加“缺货排查”通常只需登记模板、字段映射、处置期限和权限。切换到另一个工单系统时，先验证目标身份、去重窗口、对象查询、权限继承、回调和失败语义。现有端口无法表达新的成功条件时新增受审适配器或契约版本。禁止将外部 URL、脚本、任意账号和自由流程名放进配置。
