# 交付与执行服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [交付与执行服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](action.yaml) · [版本追踪](../../../roadmap/traceability.md#action)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](action.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#action)

[send_message](#send_message) · [publish_report](#publish_report) · [create_ticket](#create_ticket) · [create_task](#create_task) · [update_document](#update_document) · [get_task_status](#get_task_status) · [trigger_workflow](#trigger_workflow) · [内部接口](#internal) · [管理接口](#admin) · [事件](#events) · [状态迁移入口](#transitions)

工具契约、渠道适配器、回执映射和业务工作流分别版本化。改变成功条件、授权范围、单位或目标效果需明确升级并验证旧请求的对账方式。旧操作按原声明核实，不用新版本降低原成功标准。

目录按[契约目录 v0.2](../../../architecture/revision-v0.4.md#catalog)声明 `error_catalog`、`events` 和每个工具的 `mode`、`execution`、`refs`。六个执行工具都是 `mode: managed`、`execution: sync`，只由托管任务中的受信步骤调用，不向宿主的工具发现暴露。宿主要触发对外动作时提交对应的具名流程。`action.get_task_status` 为只读，保持 `autonomous`。

所有执行入口都必填 `intent_ref`、`approval_ref`、`idempotency_key` 及已登记的精确参数。`intent_ref` 由受信步骤经 [`RegisterIntent`](#internal) 取得，`approval_ref` 由流程等待后经企业审批系统取得，两者都是 `authorization` 类引用，模型和宿主不能填写。执行凭据、用户与租户身份来自受信上下文。登记成功后每个执行结果返回 `operation_id`、当前状态、待处理目标和已获准披露的效果证据。命令已登记、批准占用未决时返回 `status: PENDING_CLAIM` 和 `command_ref`，此时没有 `operation_id`，按[原命令](../capabilities/operation-ledger.md#idempotency)恢复。表中列出各工具独有的字段。

[七个 v1 工具](action.yaml)通过输入输出 Schema 限定字段、互斥条件与状态。在 CP01 出现首个生产激活记录之前，v1 按修订决议就地修订。所有执行工具先走 [ACT-01](../capabilities/target-registry.md) 至 [ACT-03](../capabilities/operation-ledger.md)，由 [ACT-04](../capabilities/dispatch.md) 提交，[ACT-05](../capabilities/reconciliation.md) 核实。[ACT-06](../capabilities/remediation.md) 由事件触发，人工决定经[管理接口](#admin)写入。实际身份、目的、批准来源、时限和预算来自[受信上下文](../../../platform/capabilities/authorization.md#identity)。工具中保留的意图、审批和幂等参数只是对受控对象的引用，需要逐项核实。`refs` 把每个引用字段归入四类。目标、目标流程、受众和访问策略是 `definition` 类，经 `platform.list_refs` 发现。产物与正文是 `result` 类，来自展示服务。随意图清单冻结的预期旧版本、变更、参数集和证据链接与意图同属 `authorization` 类。各工具契约的示例是独立演练。一次群发授权不含发布共享报告、创建任务或改写文档的批准。

<a id="send_message"></a>

### `action.send_message`

P1 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.send_message-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 产物 `artifact_ref`、正文 `body_ref`、目标会话、受众快照。正文来自 [`visualization.render_report`](../../visualization/contracts/README.md#render_report) 的消息正文渲染 |
| 结果和停止条件 | 外部消息编号和送达证据。未核实目标或正文变动时拒绝。提交超时先对账 |
| 入口与适用条件 | 托管的报告交付流程或固定订阅流程中的受信步骤。[`report-delivery`](../../../skills/README.md#S16) 只准备内容并提交流程。查验实际正文和附件，不允许临时加收件人 |
| 独立证据或约束 | 指定会话的送达回执。群发与成员已读分开 |

<a id="publish_report"></a>

### `action.publish_report`

P1 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.publish_report-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 产物、目标空间、访问策略、版本策略及公开范围 |
| 结果和停止条件 | 发布版本、受控地址和实际权限。继承权限过宽时阻断，发布后发现偏差立即止损 |
| 入口与适用条件 | 托管的报告发布流程中的受信步骤。发布对象是看板视图时，结案事件触发展示服务更新默认视图指针，见[展示契约](../../visualization/contracts/README.md#create_dashboard) |
| 独立证据或约束 | 空间、访问策略、版本必须相符。已发消息不能替代报告已发布 |

<a id="create_ticket"></a>

### `action.create_ticket`

P1 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.create_ticket-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 获准项目、事件或业务请求引用、标题 `title`、受控证据链接 `evidence_link_ref`、级别、队列、负责人及处置期限。正文 `artifact_ref` 来自 `visualization.render_report` 的工单正文渲染 |
| 结果和停止条件 | 工单编号和登记状态。相同事件重复建单需核对原映射，受限证据不得复制到公开描述 |
| 入口与适用条件 | 已核准的排查流程中的受信步骤。[`alert-triage`](../../../skills/README.md#S15) 给出依据后提交该流程 |
| 独立证据或约束 | 工单必须有获准的事件或请求来源、项目、队列、标题、正文、证据链接、优先级、责任人和期限。`title` 与意图清单冻结的标题不一致时返回 `COMMAND_MISMATCH`。`evidence_link_ref` 指向受控资源的精确版本，不接受任意地址 |

<a id="create_task"></a>

### `action.create_task`

P1 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.create_task-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 工作区、工作项、负责人、到期时刻、依赖及允许附带的材料 |
| 结果和停止条件 | 目标系统的任务引用 `target_task_ref`、负责人和期限。负责人失效、无权接收材料时退回 |
| 入口与适用条件 | 人员和目标明确的建任务流程中的受信步骤 |
| 独立证据或约束 | 工作区、负责人、期限、任务引用和允许附带的材料。输出字段不叫 `task_ref`，避免与平台任务引用重名 |

<a id="update_document"></a>

### `action.update_document`

P1 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.update_document-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 文档稳定 ID、预期旧版本 `expected_target_document_ref`、获准变更 `change_ref` |
| 结果和停止条件 | 新版本 `target_document_ref` 与差异证据。旧版本不匹配时拒绝覆盖，重新审查差异 |
| 入口与适用条件 | 明确授权的文档变更流程中的受信步骤 |
| 独立证据或约束 | 校验预期旧版本、修订内容和访问范围。冲突时不得静默覆盖。`target_document_ref` 指目标系统里的文档版本，与知识服务的 `document_ref` 不是同一对象 |

<a id="get_task_status"></a>

### `action.get_task_status`

P1 v1 · 读 · [ACT-05 回执与对账](../capabilities/reconciliation.md) · [工作包与用例](../../../roadmap/traceability.md#action.get_task_status-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | `operation_id`、`command_ref` 或同授权范围内的业务幂等键，三选一，按需指定分项 |
| 结果和停止条件 | 返回操作、已知效果、未定项、回执与核实时间。状态为 `SUCCEEDED` 或 `PARTIAL` 时可返回已确认生效范围 `confirmed_scope_ref`，其他状态不返回。命令待占用时返回 `PENDING_CLAIM` 与 `command_ref`。不可查证时保留不确定性，不触发写入 |
| 入口与适用条件 | 获权后独立查证，也可供 [`report-delivery`](../../../skills/README.md#S16) 和 [`outcome-review`](../../../skills/README.md#S23) 使用 |
| 已确认生效范围 | `confirmed_scope_ref` 指向 [`action_confirmed_scope`](../data-model.md#table-action-confirmed-scope) 的一个版本，列出已证实生效的目标分项、生效期间和实际参数。[ACT-04](../capabilities/dispatch.md) 记下逐项实际效果，[ACT-05](../capabilities/reconciliation.md#confirmed-scope) 对账结案时登记。它是 [`memory.track_outcome`](../../memory/contracts/README.md#track_outcome) 的 `confirmed_scope_ref` 的公开来源 |
| 独立证据或约束 | 三个查账键互斥。可用 `item_ref` 缩小明细范围。只读查询不要求写入权，也不能重新提交。托管任务的整体进度另用 `platform.get_task` 查询 |

<a id="trigger_workflow"></a>

### `action.trigger_workflow`

P2 v1 · 执行 · [ACT-04 目标提交](../capabilities/dispatch.md) · [工作包与用例](../../../roadmap/traceability.md#action.trigger_workflow-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 特有输入 | 获准的目标流程版本 `target_workflow_ref`、目标账户、业务选择 `choice_ref`、选中情景、正式判定、参数集 |
| 结果和停止条件 | 流程实例、受理回执及后续生效证据。试算、审批不符、额度过期、任意流程或无条件写入均拒绝 |
| 入口与适用条件 | 受控业务流程中的受信步骤。[`strategy-optimization`](../../../skills/README.md#S22) 只给出建议 `decision_ref` 及约束。业务方的选择登记为 `choice_ref` 后才能进入执行 |
| 独立证据或约束 | 精确获选情景、业务选择、正式判定、参数集、账户旧版本和批准范围，回执须证实实际业务效果。入参不叫 `workflow_ref`，避免与平台流程引用重名 |

## 跨入口约束与错误处理

**参数集的内部结构。** `parameter_set_ref` 随意图清单冻结，绑定目标流程版本、批准账户、目标期间、参数类型、允许范围、调用次数、预期旧配置、业务金额和币种。金额用最小货币单位的整数，字段以 `_minor` 结尾并带 ISO 4217 的 `currency`。预算场景另冻结渠道上限清单，每条包含渠道键和 `limit_minor`，渠道键不重叠。实际传入的投影必须与该引用一致。`details_ref` 仅供获准排错人核对每个分项的目标、实际状态、证据、最后查证、处理期限和责任人。按 `item_ref` 查询时校验分项属于该操作，再返回只包含该项的 `details_ref`。顶层状态仍为整个操作，单渠道生效不能提前报告双渠道生效。`item_ref` 只限制明细，读取者仍须获准查看整个操作的状态和待处理目标。若无权查看完整目标投影，拒绝查询，不能删去未授权分项后返回空列表。

**回执的具体字段。** `PENDING_CLAIM` 表示命令已登记、批准占用尚未确认，只返回 `command_ref`，不得附 `operation_id`、回执或效果。`REGISTERED` 表示尚无提交尝试，不得附远端回执编号或工作流实例。`receipt_ref` 指向与操作和分项绑定的渠道证据。消息保留经查证的外部消息号与会话，发布保留受控入口和实际访问策略，工单或任务保留负责人、期限及项目，文档保留变更前后版本及差异摘要。凭据与私密字段只允许受控解引用。`intent_ref` 已冻结正文、模板和送达条件时，工具可以省略 `body_ref`，不允许用另一个版本覆盖批准。`body_ref` 只接受展示服务消息正文渲染返回的引用。

| 返回或错误 | 处理 |
| --- | --- |
| `APPROVAL_INVALID`、`AUDIENCE_CHANGED` | 未提交时先阻止执行，批准失效不自动延期。受众变化需重建范围并核验发布证据。`APPROVAL_INVALID` 是共享领域码，主人是本服务 |
| `TARGET_UNSUPPORTED`、`POLICY_CHANGED` | 更换受审能力或重新判定。不得用现有批准临时改写业务选择 |
| `COMMAND_MISMATCH` | 入参与意图清单不一致。查原清单，禁止用调用参数覆盖批准 |
| `DUPLICATE_INTENT` | 业务键相同、技术键不同。按原键查账，新键不作为别名登记。平台通用码 `IDEMPOTENCY_CONFLICT` 只表示同一幂等键携带不同内容 |
| `STATUS_UNAVAILABLE` | 只出现在 `action.get_task_status`。账本或目标暂不可查证，稍后原样重查，不改变已存在的操作事实 |
| `PENDING_CLAIM` 状态 | 成功响应。命令已登记，占用未决。按 `command_ref` 或原幂等键查询，不换键重提 |
| `UNKNOWN` 状态 | 成功响应。已有操作时返回结构化业务状态与下一步，`reason_code` 说明原因，例如 `OUTCOME_UNCONFIRMED`。未收到 MCP 响应时用受信原键查账，不能用新键重试 |

平台通用码对所有工具隐含适用，目录的 `errors` 不再列出。`ACCESS_DENIED`、`QUALITY_BLOCKED`、`REFERENCE_EXPIRED`、`VERSION_CONFLICT`、`BUDGET_EXCEEDED` 和 `IDEMPOTENCY_CONFLICT` 按[公共错误规则](../../../platform/contracts/README.md#errors)处理。预期旧版本不符返回 `VERSION_CONFLICT`，重新取目标旧版并复核。旧的 `DELIVERY_UNKNOWN` 不再是错误码，对应操作状态 `UNKNOWN`。

**撤权与补救**　批准或来源失效后按依赖索引暂停排队操作。有权的对账身份继续核实在途动作。对已经生效的操作，[ACT-06](../capabilities/remediation.md) 只提出补救提案并发布 `action.remedy.proposed`。负责人经[管理接口](#admin)决定，获准的补救由具名补救流程经 `RegisterIntent` 登记带原操作关系的新意图，再取得新批准。工单关闭请求、报告停止共享、预算恢复和另发更正说明的风险不同。没有安全补偿能力时转人工。不能把旧工单、已下载文件或实际费用从账本中删除。

<a id="internal"></a>

## 内部接口

内部接口只供受信步骤和服务间调用，不进入 MCP 目录，也不向宿主暴露。

| 接口 | 提供方与调用方 | 输入要点 | 输出要点 |
| --- | --- | --- | --- |
| `RegisterIntent` | ACT-02 提供。托管任务中的编排器受信步骤调用 | 提交方身份与 `CallContext`、`business_request_ref`、目的、动作（六个执行工具之一）、`target_ref`、`audience_ref`、载荷清单、成功条件、业务时间范围、提交方幂等键。补救或更正另带 `relation`，含 `remedy_of` 或 `correction_of` 与原 `operation_id` | `intent_ref`（带版本）、清单摘要 `digest_ref`、供审批系统绑定的待批摘要、登记时间 |
| `CheckCommand` | ACT-02 提供。执行入口调用 | `intent_ref`、`approval_ref`、工具入参 | `VerifiedCommand` 或可披露的缺口 |
| `RegisterOperation` | ACT-03 提供。执行入口调用 | 核验后的命令、两把请求键 | `command_ref` 与 `PENDING_CLAIM`，或 `operation_id` 与分项 |
| `ApprovalClaimPort` | CP02 提供首期适配器。ACT-03 调用 | 签发方、`approval_ref`、获批分项、`intent_ref`、清单摘要、`command_ref` | 占用凭据、拒绝原因或未决 |
| `CancelOperation` | ACT-03 提供。CP03 在收到 `platform.cancel_task` 后调用 | `operation_id` 或 `command_ref`、取消原因 | 已取消、不可取消（转对账）或命令已作废 |
| `GetOperationFacts` | ACT-05 提供，只读。MEM-05 调用 | `operation_id` 列表 | 各操作的状态、已证实范围和回执引用 |

**`RegisterIntent` 的规则。** ACT-02 是意图的唯一登记和保存方，编排器只是提交方。载荷清单只接受受控引用，包括展示服务的 `artifact_ref` 与 `body_ref`、`choice_ref`、`evidence_link_ref`、`change_ref`、`parameter_set_ref`、预期旧版本和工单标题。清单不接受自由正文、任意地址和凭据。同一业务请求、动作、逻辑目标和用途重复提交返回原 `intent_ref`。内容、受众、金额或目标条件变化形成新版本，旧批准不随之转移。登记意图不代表获准，也不占用批准。

<a id="admin"></a>

## 管理接口

管理接口由 `hi-api` 提供，不进入 MCP 目录。每次调用都经 CP02 鉴权并写审计，调用人不能是原操作的发起人或批准人。

| 管理接口 | 使用人 | 作用 | 约束 |
| --- | --- | --- | --- |
| `SubmitReconciliation` | 目标登记的对账责任人 | 为 `UNKNOWN` 或超时的 `ACCEPTED` 分项回写人工对账结论 | 必带权威证据引用、分项、结论（已生效、确认无效果、错误效果）和预期行版本。证据经 `VerifyReceipt` 登记为回执后才推进状态。口头判断和截图不能单独结案 |
| `DecideRemedy` | 补救负责人 | 对 `action.remedy.proposed` 的提案作出批准、驳回或转人工处置的决定 | 批准只放行具名补救流程，新意图与新批准仍要分别取得。驳回保留剩余暴露说明 |
| `FreezeTarget` | 目标负责人、安全负责人 | 冻结或恢复某目标能力版本的新提交 | 冻结不影响在途操作的只读对账路径 |
| `SubmitTargetCapability`、`ReviewTargetCapability` | 适配器维护方、业务与安全负责人 | 提交和评审 `action.target`、`action.target_workflow`、`action.template` 定义版本 | 内容状态 `DRAFT`、`IN_REVIEW`、`APPROVED` 归本服务。生效状态 `ACTIVE`、`RETIRED`、`REVOKED` 归 CP01 |
| `ApplyErasure` | 平台治理流程，经 CP06 分发 | 按 `erasure_ref` 处置本域的意图、载荷清单、回执与证据副本。外部已生效的动作不随之撤销，需要时另提补救提案 | 内部接口，由 ACT-06 实现，不由人直接调用。本服务不自行受理跨域删除，逐项回报 `DONE`、`RETAINED` 或 `PENDING`（[O12](../../../architecture/revision-v0.4.md#owners)）。见 [ACT-06 的本域执行](../capabilities/remediation.md#erasure) |

审批发起与批准不在本服务，经企业审批系统完成。取消经 `platform.cancel_task`。`platform.resolve_task` 不能用来提供批准，也不用来回写对账结论。

<a id="events"></a>

## 事件

本服务发布的事件登记在[契约目录](action.yaml)的 `events`。投递至少一次，同一 `operation_id` 内按修订号有序，消费方按事件标识去重。

| 事件 | 何时发布 | 已知订阅方 |
| --- | --- | --- |
| `action.operation.settled` | 操作进入 `SUCCEEDED`、`PARTIAL`、`FAILED` 或 `CANCELLED`。迟到证据引发的纠正以更高修订号再发 | CP03、CP07、VIS-06 |
| `action.operation.escalated` | 停在 `ACCEPTED` 或 `UNKNOWN` 超过目标登记的自动对账时限 | CP03 |
| `action.remedy.proposed` | 撤权、撤回或更正事件命中已生效或在途的操作 | CP03 |

本服务订阅的事件及处理见[订阅的事件](#subscriptions)。

<a id="subscriptions"></a>

### 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `decision.recommendation.invalidated` | DEC-06 | ACT-06 | 按 `affected_choice_refs` 找出在途与已生效的操作。未发分项冻结，已生效分项登记补救提案 | 事件标识。排序键 `decision_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `action.remedy.proposed` |
| `decision.choice.recorded` | DEC-06 | ACT-06 | 选择被新代次替代时，冻结绑定旧 `choice_ref` 且尚未提交的分项，已提交的登记补救提案。首次登记不处理 | 事件标识。排序键 `choice_scope_key` | 重试，超限入隔离转人工 | `action.remedy.proposed` |
| `monitoring.incident.corrected` | MON-04 | ACT-06 | 核查依据被更正修订已送达的通知与工单，登记更正或补发的补救提案 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `action.remedy.proposed` |
| `monitoring.incident.retracted` | MON-04 | ACT-06 | 核查依据该事故已送达的通知与工单，登记撤回或更正的补救提案 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `action.remedy.proposed` |
| `monitoring.definition.changed` | MON-01 | ACT-06 | 监控停用或撤销时，冻结该监控名下尚未派发的分项。登记与激活不处理 | 事件标识。排序键 `monitor_id` | 重试，超限入隔离转人工 | 无 |
| `monitoring.subscription.changed` | MON-05 | ACT-06 | 订阅暂停、到期或撤销时，冻结该订阅名下尚未派发的分项，已送达的不撤回。登记与恢复不处理 | 事件标识。排序键 `subscription_id` | 重试，超限入隔离转人工 | 无 |
| `quality.attestation.revoked` | QUALITY-06 | ACT-06 | 凭该结论放行的操作中，未发分项冻结，已生效分项登记补救提案 | 事件标识。排序键 `quality_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `action.remedy.proposed` |
| `rule.evaluation.invalidated` | RUL-04 | ACT-06 | 凭该 `evaluation_ref` 放行的操作中，未发分项冻结，已生效分项登记补救提案 | 事件标识。排序键 `evaluation_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `action.remedy.proposed` |
| `visualization.artifact.withdrawn` | VIS-06 | ACT-06 | 核查该产物版本已对外交付的副本。未发分项冻结，已送达分项登记补救提案 | 事件标识。排序键 `artifact_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `action.remedy.proposed` |
| `platform.task.status_changed` | CP03 | ACT-02 | 任务进入 `CANCELLED`、`FAILED` 或 `BLOCKED` 时，把该任务名下尚未进入操作登记的交付意图标为作废。已登记的操作不受影响 | 事件标识。排序键 `task_ref` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.activated` | CP01 | ACT-01 | `owner_service` 为本服务时，把目标、目标流程与交付模板的新版本加入本域的可选版本索引，生效状态仍读自 CP01 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.retired` | CP01 | ACT-01 | `owner_service` 为本服务时，把目标、目标流程与交付模板的该版本移出默认选择，不再给新请求绑定。在途请求按兼容范围继续 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.revoked` | CP01 | ACT-01 | `owner_service` 为本服务或本域引用了该版本时，停止向该目标或按该模板派发，转交 ACT-06 冻结未发分项 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `action.remedy.proposed` |
| `platform.grant.revoked` | CP02 | ACT-06 | 该授权名下未发分项冻结，已生效分项登记补救提案。不把本地停用记作远端删除 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `action.remedy.proposed` |
| `platform.resource.invalidated` | CP06 | ACT-06 | 按本域依赖清单找出由 `resource_ref` 派生的对象：未发分项冻结，已生效分项登记补救提案。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `action.remedy.proposed` |
| `platform.erasure.requested` | CP06 | ACT-06 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置意图、载荷清单、回执与证据副本 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | `action.remedy.proposed` |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

<a id="transitions"></a>

## 状态迁移入口

每条迁移只有下表列出的入口。没有入口的迁移不存在。

| 迁移 | 入口 | 说明 |
| --- | --- | --- |
| 无 → `PENDING_CLAIM` | 公开工具：任一执行工具 | 命令已登记，占用请求已发出 |
| `PENDING_CLAIM` → `REGISTERED` | 同一执行工具按原键重试，或计时器复查占用 | 取得占用凭据后同一事务建立操作、分项和待发记录 |
| `PENDING_CLAIM` → 作废 | `ApprovalClaimPort` 返回拒绝，或 `platform.cancel_task` | 不建操作。按原键重试返回 `APPROVAL_INVALID` |
| `REGISTERED` → `DISPATCHING` | 计时器：Worker 领取待发记录 | 领取前重验授权 |
| `DISPATCHING` → `ACCEPTED`、`SUCCEEDED`、`FAILED`、`UNKNOWN` | 适配器同步响应，属于同一次提交 | 超时且不能排除外部效果时记 `UNKNOWN` |
| `ACCEPTED`、`UNKNOWN` → 其他状态 | 事件：目标回调经回调接收器认证。计时器：对账任务。公开工具：`action.get_task_status` 从权威目标刷新证据 | 读工具只刷新证据，不发起提交 |
| `ACCEPTED`、`UNKNOWN` 超时 | 计时器到达 `max_automatic_minutes`，发布 `action.operation.escalated` | 状态不变，只改变跟进责任 |
| 超时后的 `UNKNOWN`、`ACCEPTED` → `SUCCEEDED`、`PARTIAL`、`FAILED` | 管理接口 `SubmitReconciliation` | 结论带权威证据，登记为回执后推进 |
| `REGISTERED` → `CANCELLED` | 公开工具 `platform.cancel_task`，经 CP03 调用 `CancelOperation`。事件：批准或授权撤销 | 只有能证明未提交才取消。已可能提交的转对账，已发生的外部动作不随之撤销 |
| 任一终态 → 纠正记录 | 事件：迟到的权威回执。管理接口 `SubmitReconciliation` | 追加纠正并以更高修订号重发 `action.operation.settled`，不改写历史 |
| 已生效操作 → 补救提案 | 事件：撤权、撤回、更正、停订 | ACT-06 登记提案，发布 `action.remedy.proposed` |
| 补救提案 → 已决定 | 管理接口 `DecideRemedy` | 批准后由具名补救流程经 `RegisterIntent` 登记新意图 |

## 业务调用与返回示例

组装调用参数时可直接引用已批准的清单。若载荷、目标等字段同时在清单和调用中出现，服务端做一致性检查，不一致返回 `COMMAND_MISMATCH`，不能让后来字段覆盖审批。创建工单与任务的业务系统、约束和回执不同才分别保留。若试点证实二者只有对象类型差异，后续可按契约兼容性另行评估。

### 发送日报后结果未知

以下使用 MCP `tools/call`，字段为 v1 示例。调用方是托管流程中的受信步骤，宿主看不到这个工具。操作记录已登记，超时出现在适配器向目标提交之后。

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
      "reason_code": "OUTCOME_UNCONFIRMED",
      "receipt_ref": null,
      "pending_targets": ["chat_ops_daily"],
      "next_step": "RECONCILE",
      "resubmit_allowed": false
    }
  }
}
```

这里的 `isError=false` 仅表示服务成功返回了已登记操作的可信状态。若客户端连这次 MCP 响应都未收到，使用已知业务幂等键查原操作。不能因为缺少 `operation_id` 就创建新的意图。

若批准占用尚未确认，同一调用返回下面的结果。它没有 `operation_id`，也没有任何提交。

```json
{
  "intent_ref": "int_paid_report@1",
  "command_ref": "cmd_paid_report_01",
  "status": "PENDING_CLAIM",
  "pending_targets": ["chat_ops_daily"],
  "next_step": "WAIT"
}
```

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

- 请求结构无效按协议错误处理。权限不足、意图摘要不符、审批过期、质量受阻、同键异文或业务请求重复，在确认未提交时返回可披露的工具错误和追踪号。
- 已建立操作且外部拒绝或结果不明，必须保留并返回操作引用、状态和证据。调用者同时检查协议、`isError`、结构化状态和成功条件，不能依据响应文本推断成功。
- 状态查询失败只说明本次未能核实，不改变原操作的权威状态。跨租户或无权访问的查询不暴露该操作是否存在。查询结果只含获准的目标摘要，不能返回受众明细、凭据或完整敏感回调。

<a id="skills"></a>

## Skills 与受控工作流

### `report-delivery` 报告交付

1. 确认用户要的是下载、发布、通知还是查询。若内容需要改写或复核，先返回 [`report-generation`](../../../skills/README.md#S04)、[`report-review`](../../../skills/README.md#S05)，暂不进入执行。
2. 确定精确内容、实际受众、交付时限和成功证据。必要时选择先发布再通知的两项操作，列明每项外部影响。
3. 自主模式下做到草稿为止。需要外发时提交具名交付流程。流程内的受信步骤经 `RegisterIntent` 登记意图，等待企业审批，条件满足后调用 `action.publish_report` 或 `action.send_message`，保存每个操作引用。未获准时停在待审申请。
4. 使用 `action.get_task_status` 对账，交付已送达、已发布、待核实及失败的目标清单。受众漂移、回执冲突和外部错误交给指定责任人。

### `outcome-review` 措施复盘

先查 `action.get_task_status` 与各项 `receipt_ref`，确认生效时间和实际范围。若只有受理证据，等待对账。按约定观察期读取实投与实绩，使用获准的分析方法核对变化及可归因部分。同月额度使用率用 [`analytics.trend` v2 的单期汇总](../../analytics/contracts/README.md#trend-single)按登记的描述性方法核对，`scope_ref` 传本工具返回的 `confirmed_scope_ref`，保留 `an_budget_aug_observed@1`。只有跨期可比时才做两期比较。关联 `choice_ref`、真实操作清单 `operation_ids` 和分析依据后，由 [`memory.track_outcome`](../../memory/contracts/README.md#track_outcome) 记录结果、限制和后续复核责任。尚未提交或在平台外人工执行的选择也能登记，执行状况如实填写。不能把未实施的建议写成已验证案例。

### 哪些请求不需要再包一层 Skill

目标、参数和授权都明确的建单、建任务、更新文档和启动获批流程不需要任务型 Skill，直接提交对应的具名流程，由流程内的受信步骤调用执行工具。宿主不能直接调用执行工具。已有操作只查回执时直接调用读工具。固定订阅的参数和异常处理均确定时由调度与工作流执行。需要跨版本或受众判断时才使用任务型 Skill。无论哪条路径，执行都受授权、审批、幂等和对账约束。
