# 交付与执行服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [交付与执行服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](action.yaml) · [版本追踪](../../../roadmap/traceability.md#action)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](action.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#action)

[send_message](#send_message) · [publish_report](#publish_report) · [create_ticket](#create_ticket) · [create_task](#create_task) · [update_document](#update_document) · [get_task_status](#get_task_status) · [trigger_workflow](#trigger_workflow)

工具契约、渠道适配器、回执映射和业务工作流分别版本化。改变成功条件、授权范围、单位或目标效果需明确升级并验证旧请求的对账方式。旧操作按原声明核实，不用新版本降低原成功标准。

所有执行入口都需 `intent_ref`、`approval_ref`、业务幂等键及已登记的精确参数。执行凭据、用户与租户身份来自受信上下文。登记成功后每个执行结果返回 `operation_id`、当前状态、待处理目标和已获准披露的效果证据。待占用命令尚无操作号，按[原命令](../capabilities/operation-ledger.md#idempotency)恢复。表中列出各工具独有的字段。

[七个 v1 工具](action.yaml)通过输入输出 Schema 限定字段、互斥条件与状态。所有执行工具先走 [ACT-01](../capabilities/target-registry.md) 至 [ACT-03](../capabilities/operation-ledger.md)，由 [ACT-04](../capabilities/dispatch.md) 提交，[ACT-05](../capabilities/reconciliation.md) 核实。[ACT-06](../capabilities/remediation.md) 只对授权管理流程开放。实际身份、目的、批准来源、时限和预算来自[受信上下文](../../../platform/capabilities/authorization.md#identity)。工具中保留的意图、审批和幂等参数只是对受控对象的引用，需要逐项核实。各工具契约的示例是独立演练。一次群发授权不含发布共享报告、创建任务或改写文档的批准。

<a id="send_message"></a>

### `action.send_message`

P1 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.send_message-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 确切正文、模板、附件或产物引用，目标会话、受众快照和送达条件 |
| 结果和停止条件 | 外部消息编号和送达证据。未核实目标或正文变动时拒绝。提交超时先对账 |
| 入口与适用条件 | [`report-delivery`](../../../skills/README.md#S16) 或固定订阅。查验实际正文和附件，不允许临时加收件人 |
| 独立证据或约束 | 指定会话的送达回执。群发与成员已读分开 |

<a id="publish_report"></a>

### `action.publish_report`

P1 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.publish_report-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 产物、目标空间、访问策略、版本策略及公开范围 |
| 结果和停止条件 | 发布版本、受控地址和实际权限。继承权限过宽时阻断，发布后发现偏差立即止损 |
| 入口与适用条件 | [`report-delivery`](../../../skills/README.md#S16) 或明确批准的直接发布 |
| 独立证据或约束 | 空间、访问策略、版本必须相符。已发消息不能替代报告已发布 |

<a id="create_ticket"></a>

### `action.create_ticket`

P1 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.create_ticket-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 获准项目、事件引用、标题、级别、队列、负责人及处置期限 |
| 结果和停止条件 | 工单编号和登记状态。相同事件重复建单需核对原映射，受限证据不得复制到公开描述 |
| 入口与适用条件 | 已核准的排查流程直调。[`alert-triage`](../../../skills/README.md#S15) 给出依据后交专用执行步骤 |
| 独立证据或约束 | 工单必须有获准的事件或请求来源、项目、队列、正文、优先级、责任人和期限 |

<a id="create_task"></a>

### `action.create_task`

P1 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.create_task-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 工作区、工作项、负责人、到期时刻、依赖及允许附带的材料 |
| 结果和停止条件 | 任务引用、负责人和期限。负责人失效、无权接收材料时退回 |
| 入口与适用条件 | 人员和目标明确的工作项直调 |
| 独立证据或约束 | 工作区、负责人、期限、任务引用和允许附带的材料 |

<a id="update_document"></a>

### `action.update_document`

P1 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.update_document-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 文档稳定 ID、预期旧版本、获准变更范围和内容摘要 |
| 结果和停止条件 | 新版本与差异证据。旧版本不匹配时拒绝覆盖，重新审查差异 |
| 入口与适用条件 | 明确授权的文档变更直调 |
| 独立证据或约束 | 校验预期旧版本、修订内容和访问范围。冲突时不得静默覆盖 |

<a id="get_task_status"></a>

### `action.get_task_status`

P1 v1 · 读 · [ACT-05 回执与对账](../capabilities/reconciliation.md) · [工作包与用例](../../../roadmap/traceability.md#action.get_task_status-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | `operation_id` 或同授权范围内的业务幂等键，按需指定分项 |
| 结果和停止条件 | 返回操作、已知效果、未定项、回执与核实时间。不可查证时保留不确定性，不触发写入 |
| 入口与适用条件 | 获权后独立查证，也可供 [`report-delivery`](../../../skills/README.md#S16) 和 [`outcome-review`](../../../skills/README.md#S23) 使用 |
| 独立证据或约束 | 原操作 ID 或业务幂等键二选一。可用 `item_ref` 缩小明细范围。只读查询不要求写入权，也不能重新提交 |

<a id="trigger_workflow"></a>

### `action.trigger_workflow`

P2 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.trigger_workflow-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 获准流程与版本、目标账户、`decision_ref`、选中情景、正式判定、金额与条件 |
| 结果和停止条件 | 流程实例、受理回执及后续生效证据。试算、审批不符、额度过期、任意流程或无条件写入均拒绝 |
| 入口与适用条件 | 受控业务流程直调。[`strategy-optimization`](../../../skills/README.md#S22) 只给出候选及约束 |
| 独立证据或约束 | 精确获选情景、决策、正式判定、参数集、账户旧版本和批准范围，回执须证实实际业务效果 |

## 跨入口约束与错误处理

**参数集的内部结构。** `parameter_set_ref` 绑定工作流版本、批准账户、目标期间、参数类型、允许范围、调用次数、预期旧配置、业务金额和币种。预算场景另冻结渠道上限清单，每条包含渠道键和整数分，渠道键不重叠。实际传入的投影必须与该引用一致。`details_ref` 仅供获准排错人核对每个分项的目标、实际状态、证据、最后查证、处理期限和责任人。按 `item_ref` 查询时校验分项属于该操作，再返回只包含该项的 `details_ref`。顶层状态仍为整个操作，单渠道生效不能提前报告双渠道生效。`item_ref` 只限制明细，读取者仍须获准查看整个操作的状态和待处理目标。若无权查看完整目标投影，拒绝查询，不能删去未授权分项后返回空列表。

**回执的具体字段。** `REGISTERED` 表示尚无提交尝试，不得附远端回执编号或工作流实例。`receipt_ref` 指向与操作和分项绑定的渠道证据。消息保留经查证的外部消息号与会话，发布保留受控入口和实际访问策略，工单或任务保留负责人、期限及项目，文档保留变更前后版本及差异摘要。凭据与私密字段只允许受控解引用。`intent_ref` 已冻结正文、模板和送达条件时，工具可以省略 `body_ref`，不允许用另一个版本覆盖批准。

| 返回或错误 | 处理 |
| --- | --- |
| `ACCESS_DENIED`、`APPROVAL_INVALID`、`AUDIENCE_CHANGED`、`QUALITY_BLOCKED` | 未提交时先阻止执行，身份或批准失效不自动延期。受众变化需重建范围并核验发布证据 |
| `TARGET_UNSUPPORTED`、`VERSION_CONFLICT`、`POLICY_CHANGED` | 更换受审能力、重新取目标旧版或重新判定。不得用现有批准临时改写业务选择 |
| `IDEMPOTENCY_CONFLICT`、`COMMAND_MISMATCH` | 查原记录。禁止既有请求键换内容、换目标或用新键重复同一请求 |
| `REFERENCE_EXPIRED`、`BUDGET_EXCEEDED`、`STATUS_UNAVAILABLE` | 恢复后重查引用和资源。状态读取失败不改变已存在的操作事实 |
| `UNKNOWN` 与 `DELIVERY_UNKNOWN` | 已有操作时返回结构化业务状态与下一步。未收到 MCP 响应时用受信原键查账，不能用新键重试 |

**撤权与补救**　批准或来源失效后按依赖索引暂停排队操作。有权的对账身份继续核实在途动作。对已经生效的操作，[ACT-06](../capabilities/remediation.md) 只提出补救选项，后续执行需要目标允许的管理流程和新授权。工单关闭请求、报告停止共享、预算恢复和另发更正说明的风险不同。没有安全补偿能力时转人工。不能把旧工单、已下载文件或实际费用从账本中删除。

## 业务调用与返回示例

组装调用参数时可直接引用已批准的清单。若载荷、目标等字段同时在清单和调用中出现，服务端做一致性检查，不能让后来字段覆盖审批。创建工单与任务的业务系统、约束和回执不同才分别保留。若试点证实二者只有对象类型差异，后续可按契约兼容性另行评估。

### 发送日报后结果未知

以下使用 MCP `tools/call`，字段为 v1 示例。操作记录已登记，超时出现在适配器向目标提交之后。

```json
{
  "jsonrpc": "2.0",
  "id": 31,
  "method": "tools/call",
  "params": {
    "name": "action.send_message",
    "arguments": {
      "intent_ref": "int_paid_report@1",
      "approval_ref": "apr_paid_report_01",
      "idempotency_key": "idem_paid_report_0608",
      "artifact_ref": "rpt_paid_0608@1",
      "target_ref": "chat_ops_daily",
      "audience_ref": "aud_ops_daily@7"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 31,
  "result": {
    "isError": false,
    "content": [
      {"type": "text", "text": "提交后的远端结果未知，已暂停重发，等待对账。"}
    ],
    "structuredContent": {
      "run_id": "run_paid_delivery_01",
      "intent_ref": "int_paid_report@1",
      "operation_id": "op_paid_report_01",
      "status": "UNKNOWN",
      "reason_code": "DELIVERY_UNKNOWN",
      "receipt_ref": null,
      "pending_targets": ["chat_ops_daily"],
      "next_step": "RECONCILE",
      "resubmit_allowed": false
    }
  }
}
```

这里的 `isError=false` 仅表示服务成功返回了已登记操作的可信状态。若客户端连这次 MCP 响应都未收到，使用已知业务幂等键查原操作。不能因为缺少 `operation_id` 就创建新的意图。

### 按原操作查询送达证据

```json
{
  "jsonrpc": "2.0",
  "id": 32,
  "method": "tools/call",
  "params": {
    "name": "action.get_task_status",
    "arguments": {"operation_id": "op_paid_report_01"}
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": {
    "isError": false,
    "content": [
      {"type": "text", "text": "渠道确认已进入经营群会话，未核实个人阅读。"}
    ],
    "structuredContent": {
      "run_id": "run_paid_receipt_01",
      "operation_id": "op_paid_report_01",
      "status": "SUCCEEDED",
      "effect": "DELIVERED_TO_APPROVED_CHAT",
      "target_ref": "chat_ops_daily",
      "artifact_ref": "rpt_paid_0608@1",
      "receipt_ref": "rcpt_paid_report_delivered_01",
      "confirmed_at": "2026-06-09T09:01:00+08:00",
      "pending_targets": []
    }
  }
}
```

### 工具错误和外部状态分别解释

- 请求结构无效按协议错误处理。权限不足、意图摘要不符、审批过期、质量受阻或幂等冲突，在确认未提交时返回可披露的工具错误和追踪号。
- 已建立操作且外部拒绝或结果不明，必须保留并返回操作引用、状态和证据。调用者同时检查协议、`isError`、结构化状态和成功条件，不能依据响应文本推断成功。
- 状态查询失败只说明本次未能核实，不改变原操作的权威状态。跨租户或无权访问的查询不暴露该操作是否存在。查询结果只含获准的目标摘要，不能返回受众明细、凭据或完整敏感回调。

<a id="skills"></a>

## Skills 与受控工作流

### `report-delivery` 报告交付

1. 确认用户要的是下载、发布、通知还是查询。若内容需要改写或复核，先返回 [`report-generation`](../../../skills/README.md#S04)、[`report-review`](../../../skills/README.md#S05)，暂不进入执行。
2. 确定精确内容、实际受众、交付时限和成功证据。必要时选择先发布再通知的两项操作，列明每项外部影响。
3. 对照可信授权和摘要。未获准时停在待审申请。条件满足后调用 `action.publish_report` 或 `action.send_message`，保存每个操作引用。
4. 使用 `action.get_task_status` 对账，交付已送达、已发布、待核实及失败的目标清单。受众漂移、回执冲突和外部错误交给指定责任人。

### `outcome-review` 措施复盘

先查 `action.get_task_status` 与各项 `receipt_ref`，确认生效时间和实际范围。若只有受理证据，等待对账。按约定观察期读取实投与实绩，使用获准的分析方法核对变化及可归因部分。同月额度使用率用登记的描述性模板核对，保留 `an_budget_aug_observed@1`。只有跨期可比时才调用 [`analytics.trend`](../../analytics/contracts/README.md#trend)。关联 `decision_ref`、真实操作和分析依据后，由 [`memory.track_outcome`](../../memory/contracts/README.md#track_outcome) 记录结果、限制和后续复核责任。不能把未实施的建议写成已验证案例。

### 哪些请求不需要再包一层 Skill

目标、参数和授权都明确的建单、建任务、更新文档和启动获批流程可以直接使用对应的受控工具。已有操作只查回执时直接调用读工具。固定订阅的参数和异常处理均确定时由调度与工作流执行。需要跨版本或受众判断时才使用任务型 Skill。工具直调同样受授权、审批、幂等和对账约束。
