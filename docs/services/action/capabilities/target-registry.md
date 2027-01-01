# ACT-01　目标能力目录

[文档首页](../../../README.md) / [全部服务](../../README.md) / [交付与执行服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/action.yaml)

## 怎样判断一个目标适合自动执行？

按账户、动作、环境和适配器版本登记原生请求身份、去重时限、查证方式、条件写能力与成功证据。把目标自带的通知和可见范围也纳入审查。

通过隔离目标验证回执的实际含义。若查证能力消失或目标被撤销，停止该类新动作。未决请求仍须保留获准对账路径。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用方与内部入口 | 适配器接入方经管理接口提交能力版本，ACT-02 与编排器调用 `ResolveTarget` |
| 输入 → 输出 | 操作、目标、环境、成功条件 → `TargetCapabilities` |
| 版本与约束 | 固定适配器、动作清单、参数契约、回执映射、去重和查询能力。禁止只看渠道名称猜测效果 |
| 核对记录 | [`action_target_version`](../data-model.md#table-action-target-version) |
| 协作模块 | [CP01 能力目录与发布](../../../platform/capabilities/registry.md) · [ACT-04 目标提交](dispatch.md) |
| 调用范围 | 由受信流程或服务内部调用。`target_ref` 与 `target_workflow_ref` 是 `definition` 类引用，登记类别为 `action.target` 与 `action.target_workflow`，经 `platform.list_refs` 发现。交付模板 `template_ref` 的登记类别为 `action.template`。[查看对外入口与依赖](../contracts/README.md) |

## 先约定成功条件

| 操作 | 示例成功条件 | 容易混淆的结果 |
| --- | --- | --- |
| 群消息 | 对应消息 ID 在指定群会话有可信送达证据 | HTTP 请求成功、队列收件、成员已读、负责人确认 |
| 发布报告 | 指定空间有确切产物版本，实际访问控制和批准范围一致 | 上传了一个文件、返回了链接、群成员收到提醒 |
| 创建工单 | 目标项目中存在对应工单，审批要求、队列和优先级正确 | 工单被分派、故障已解决 |
| 创建任务 | 目标工作区内登记了获准任务，负责人和截止期正确 | 负责人已同意、任务已完成 |
| 更新共享文档 | 预期旧版本被条件更新为指定新版本，内容及受众复核通过 | 获得编辑请求编号、覆盖其他人修改 |
| 调整预算 | 指定账户、期间、渠道与金额全部核实为已生效 | 流程已发起、预算已批准、已花完或带来预期新客 |

创建成功后的处理进度可继续通过目标业务对象查证。`operation_id` 记录“创建”这一动作，工单的后续流转单独保留。若一次交付要求先发布再发消息，两步分别取得授权、登记操作并核实结果，消息链接只能指向已核实的版本。

<a id="config"></a>

## 目标适配器与交付配置

### 一个模拟工单目标

以下为可供接入方审核的登记样例，去重时限和查询时延是假设值。必须在受控目标上验证实际行为后才能把相应能力用于真实流程。`route_ref` 由订阅固定目标，不能通过调用参数改路由。

```yaml
capability_ref: stock_ticket_target@1
environment: evaluation
target_ref: queue_stock_review
adapter_ref: ticket_adapter@1
action: action.create_ticket
route_ref: route_stock_ticket@1
project_ref: stock_operations
template_ref: stock_ticket@1
audience_ref: aud_stock_ops@1
allowed_priorities: [NORMAL, HIGH]
required_fields: [title, queue, assignee, priority, due_at, evidence_link_ref]
success_condition: TICKET_CREATED
evidence:
  accepted: REQUEST_RECORDED
  completed: VERIFIED_TICKET
  required_matches: [business_key, project, queue, title, body_digest, evidence_link_ref,
                     audience, assignee, priority, due_at]
deduplication:
  supported: true
  scope: account_and_action
  duration_hours: 72
reconciliation:
  lookup: BUSINESS_KEY
  visibility_delay_seconds: 90
  max_automatic_minutes: 15
  owner_ref: inventory_operations
remedy:
  allowed: [REQUEST_CLOSURE]
  approval_required: true
```

工单正文 `ticket_stock_0608@1` 来自[展示服务](../../visualization/architecture.md#flow)。模板只允许经核验的标题、两期缺货组合数与分母、缺货率和变化、正式预警结论、排查说明及获准的受控证据链接。工单正文由 [`visualization.render_report`](../../visualization/contracts/README.md#render_report) 以 `mode: ticket_body` 生成。`title` 与 `evidence_link_ref` 是 [`action.create_ticket`](../contracts/README.md#create_ticket) 的必填入参，随意图清单冻结。本例 `evidence_link_ref` 是命令中独立登记的受控证据字段，指向受控资源的精确版本，另核其访问范围，不能在核验后拼入正文。目标队列、项目、责任人、优先级和期限来自已批准的工单命令。获准建立排查工单不包含修改可用库存、创建采购单或给供应商发送消息。

<a id="boundary"></a>

### 什么情况下才能承诺自动建单

`ResolveTarget` 对照批准字段与目标实际可核实的字段。标题与正文按冻结版本核对。独立的 `evidence_link_ref` 按受控资源的精确版本和实际访问策略核对，不能只比较显示文字或一次性地址。上面的 `required_matches` 每项都要能从受信创建响应、目标对象或正式审计记录中得到证明。缺少查证途径时，不批准该成功条件下的自动提交。

例如通过业务键查到一张工单，队列、正文、优先级都一致，但证据链接被目标模板改为最新库存页。对象存在不能证明已按要求建单。影响未明时保持 `UNKNOWN`，核实错链和可见范围后记 `PARTIAL`，限制访问并交[补救流程](remediation.md#correction)处理。不得再建一张同名工单。

**把三个时限分开测试。** 90 秒是查询可见延迟，不是查空即可重提的承诺。15 分钟是自动对账时限，到点转人工。72 小时是此账户与动作下的防重保证，按最早可能提交时刻保守起算，并预留时钟误差和传输时间。提交时点难以确认或无法确保请求在有效期内到达时，停止自动重试。目标更换账户后同名业务键不再受原防重保证保护。

### 替换适配器要证明什么

| 场景 | 已受理证据 | 成功证据 | 必须测试的能力 |
| --- | --- | --- | --- |
| [`action.send_message`](../contracts/README.md#send_message) | 渠道已收件并返回消息编号 | `DELIVERED_TO_APPROVED_CHAT`，消息进入批准群会话 | 群成员变更、历史可见性、静态附件与受控链接、回执迟到 |
| [`action.publish_report`](../contracts/README.md#publish_report) | 发布任务已登记 | `REPORT_PUBLISHED`，指定空间存在确切版本且实际访问策略匹配 | 权限继承、重复发布、受众扩张和停止分享 |
| [`action.create_ticket`](../contracts/README.md#create_ticket) | 工单请求已排队 | `TICKET_CREATED`，按业务键查到项目、队列、字段与受众一致的对象 | 重复事件、工单号可查、系统自动通知及默认可见范围 |
| [`action.create_task`](../contracts/README.md#create_task) | 目标工作区收件 | `TASK_CREATED`，任务、负责人、期限和权限正确 | 负责人停用、依赖歧义、重复创建及提醒副作用 |
| [`action.update_document`](../contracts/README.md#update_document) | 文档服务收到更新 | `DOCUMENT_UPDATED`，预期旧版本按批准差异更新为可验证的新版本 | 条件写入冲突、他人并发编辑、历史版本与恢复限制 |
| [`action.trigger_workflow`](../contracts/README.md#trigger_workflow) | 目标流程实例创建 | `APPLIED`，对应账户、期间和各渠道配置均实际生效 | 并发额度占用、部分生效、目标幂等与原子切换约束 |

若渠道收到工单时自动发送邮件或拉群，这些附带效果也要进入授权范围和接入评估。无法关闭也不能获准时，不使用该渠道执行任务。仅支持受理的接口无法承担要求送达或实际生效的业务承诺。

### 适配器内部端口

适配器只接收服务端冻结的提交单元和受信上下文。该单元可以是独立消息，也可以是必须整体切换的预算分项组。调用者不能自行拆组、提供地址或凭据。

| 内部端口 | 输入 → 返回 | 失败处理 |
| --- | --- | --- |
| `DescribeTarget` | 精确适配器与环境 → 支持动作、受众限制、字段、原子提交范围、幂等时效、查证和补偿能力 | 未核验的特性按不支持处理 |
| `SubmitItem` | 冻结单元与成员清单、目标键、有效授权、预期旧版本 → 受理证据、完成证据、确认拒绝或提交未知 | 报错前必须区分能否排除外部效果，超时不得默认无效 |
| `LookupItem` | 原业务键、外部请求或对象编号 → 目标当前状态、可见时刻及实际字段 | 未超过可见延迟的一次查空不证明没发生 |
| `VerifyReceipt` | 渠道身份、事件号、对象版本、原始凭据、预期操作 → 可归属证据或隔离原因 | 非预期租户、目标、业务键、金额或摘要不匹配时转调查 |
| `DescribeRemedy` | 原始效果、当前对象与受影响范围 → 可以撤销、修订或需人工处理的项目 | 只输出补救能力与前提，不能自动恢复原值 |

新增适配器时先经管理接口 `SubmitTargetCapability` 登记能力，`ReviewTargetCapability` 评审。内容状态 `DRAFT`、`IN_REVIEW`、`APPROVED` 归本服务，生效状态 `ACTIVE`、`RETIRED`、`REVOKED` 归 CP01，本服务返回的生效状态读自 CP01。退役或撤销后禁止新提交。需要保留独立批准的只读查证路径，使用原成功标准核实在途操作。旧版本不得通过回滚重新获得已撤销的权限。

## 验收方法

工单目标可按业务键查证但创建后默认通知额外队列。若无法关闭或核准该通知，不能仅凭支持防重就允许自动建单。

**关联检查**　[ACT-T03](../acceptance.md#check-act-t03) · [ACT-T09](../acceptance.md#check-act-t09)
