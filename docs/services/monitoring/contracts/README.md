# 监控服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [监控服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](monitoring.yaml) · [版本追踪](../../../roadmap/traceability.md#monitoring)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](monitoring.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#monitoring)

[create_monitor](#create_monitor) · [subscribe_event](#subscribe_event) · [disable_monitor](#disable_monitor) · [detect_anomaly](#detect_anomaly) · [get_alerts](#get_alerts) · [get_metric_status](#get_metric_status) · [detect_change_point](#detect_change_point)

[七项 v1 契约](monitoring.yaml)只列业务参数，按[目录 v0.2](../../../architecture/revision-v0.4.md#catalog)登记 `mode`、`execution`、`refs`、领域错误码和事件。创建、订阅和停用三个写工具是 `managed`，只能在托管任务的受信步骤内调用，须带 `idempotency_key`，`approval_ref` 是 `authorization` 类引用，由企业审批系统签发并在提交前重查。两个检测工具和两个读工具是 `autonomous`，可直调，输出里的 `run_id` 一律可选。状态与事件读接口不触发任何确认、发送或停用。

<a id="create_monitor"></a>

### `monitoring.create_monitor`

P1 v1 · 写 · [MON-01 定义与窗口](../capabilities/window.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.create_monitor-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 已登记的定义 `definition_ref`、预期前版 `expected_monitor_ref`（首次为 `null`）、首个业务日 `first_business_date`、批准 `approval_ref` 与幂等键。对象、口径、范围、负责人、日历、基线、政策引用和恢复策略都在定义里，不在本工具另传 |
| 正常结果 | `monitor_ref`、首个业务日、内容状态 `content_state`。生效状态 `release_state` 读自 CP01，尚未激活时不返回 |
| 失败、限制与恢复 | 日历重叠、依赖无权限、缺负责人或成本超限时拒绝。重试同一变更返回原版 |
| 使用方式和交付 | [`monitor-setup`](../../../skills/README.md#S14) 登记定义与预期前版，返回版本、待审或待激活状态 |
| 服务端检查 | 解析定义引用中[MON-01 定义与窗口](../capabilities/window.md)的完整配置、负责人、切换日、预算和依赖。不能用创建返回值声称已运行 |

<a id="subscribe_event"></a>

### `monitoring.subscribe_event`

P1 v1 · 写 · [MON-05 订阅与路由](../capabilities/subscription.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.subscribe_event-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 监控 `monitor_ref`、预期前版 `expected_subscription_ref`（首次为 `null`）、事件类型 `event_types`、路由 `route_ref`、受众 `audience_ref`、模板 `template_ref`、有效期 `valid_from` 与 `valid_until`、批准 `approval_ref` 和幂等键 |
| 正常结果 | `subscription_ref`、允许事件、有效期、内容状态 `content_state` 和读自 CP01 的 `release_state` |
| 失败、限制与恢复 | 受众越界、审批失效、模板不匹配或订阅重复时拒绝或返回原记录，不发送测试消息 |
| 使用方式和交付 | [`monitor-setup`](../../../skills/README.md#S14) 分别登记获准事件、受众与模板 |
| 服务端检查 | 只锁定订阅。重复请求只返回同一登记，目标变更重新审核 |

<a id="disable_monitor"></a>

### `monitoring.disable_monitor`

P1 v1 · 写 · [MON-01 定义与窗口](../capabilities/window.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.disable_monitor-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 精确版本 `monitor_ref`、预期状态 `expected_state`、处置 `disposition`、停用原因 `reason`、内联交接安排 `handoff`、批准 `approval_ref` 和幂等键 |
| 正常结果 | 生效状态 `release_state`（`RETIRED` 或 `REVOKED`）、登记后的 `handoff_ref`、截止点、未结事故与在途操作数 |
| 失败、限制与恢复 | 并发修改时刷新版本。重复停用返回确证结果，不关闭未结事故 |
| 使用方式和交付 | 直接按精确版本停用，或由 [`monitor-setup`](../../../skills/README.md#S14) 处理复杂交接 |
| 服务端检查 | `disposition=RETIRE` 只适用于 `ACTIVE`，结果为 `RETIRED`。`disposition=REVOKE` 适用于 `IN_REVIEW`、`APPROVED` 或 `ACTIVE`，结果为 `REVOKED`。`expected_state` 与当前状态不符时返回 `VERSION_CONFLICT`。预期状态、负责人、批准和未结事项齐备。版本已变时拒绝覆盖 |

<a id="detect_anomaly"></a>

### `monitoring.detect_anomaly`

P1 v1 · 算 · [MON-03 检测与分级](../capabilities/detection.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.detect_anomaly-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 序列 `dataset_ref`、指标 `metric_ref`、检测配置 `detector_ref`、对象 `object_key`、历史截止点 `history_end_exclusive`、当期 `current_date` 和时区 `time_zone`。基线范围和参数由检测配置固定 |
| 正常结果 | `detection_ref`、所用方法版本 `method_ref`、得分、参考带、方向、适用性和证据 |
| 失败、限制与恢复 | 数据缺失或尺度退化时无有效得分，质量阻断时拒绝，不产生生产事件 |
| 使用方式和交付 | [`alert-triage`](../../../skills/README.md#S15) 或已知参数下的独立检测 |
| 服务端检查 | `detector_ref` 绑定分析服务[方法目录](../../analytics/capabilities/method-registry.md#detection)中的方法版本和参数。方法与序列版本相容。样本不足或零尺度时返回原因，不编造分数。每次调用写一条[检测运行记录](../data-model.md#table-monitor-detection-run) |

<a id="get_alerts"></a>

### `monitoring.get_alerts`

P1 v1 · 读 · [MON-04 事故与恢复](../capabilities/incident.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.get_alerts-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 监控 `monitor_ref`、对象 `object_key`、时间范围 `from_at` 与 `to_exclusive`。可选状态 `state`、分页 `limit` 与 `cursor` |
| 正常结果 | 事故修订、状态、事件摘要、证据引用和下一页 |
| 失败、限制与恢复 | 依调用者权限裁剪，不通过空结果泄露不可见事故，不隐式确认事故 |
| 使用方式和交付 | 直接查看获准事故或为 [`alert-triage`](../../../skills/README.md#S15) 取得修订 |
| 服务端检查 | 按修订观测时间 `observed_at` 取左闭右开区间。按时间、事故标识和修订稳定分页，游标绑定查询快照和可见范围。不得披露受限事故数量 |

<a id="get_metric_status"></a>

### `monitoring.get_metric_status`

P1 v1 · 读 · [MON-02 观测与完整性](../capabilities/observation.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.get_metric_status-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 监控 `monitor_ref`、对象 `object_key`、业务日 `business_date`，可选历史可知时刻 `as_of` |
| 正常结果 | 当前完整性、最近有效观测、度量类型 `measure_kind`、两期值与差额、判定、事故及滞后说明 |
| 失败、限制与恢复 | 未运行、受阻、历史不可重现或不可比均有原因，严禁默认正常 |
| 使用方式和交付 | 查看指定对象在该业务日及可知时刻的完整性、等级和关联事件 |
| 服务端检查 | 按[观测时点及状态映射](../capabilities/observation.md#window)读取。非 `EVALUATED` 时不披露两期数值、差额或等级。查询 08:20 不得返回 08:45 后才可知的数值 |

<a id="detect_change_point"></a>

### `monitoring.detect_change_point`

P2 v1 · 算 · [MON-03 检测与分级](../capabilities/detection.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.detect_change_point-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 序列 `dataset_ref`、指标 `metric_ref`、对象 `object_key`、方法 `method_ref`、`start_date`、`end_exclusive`、`time_zone`、最短分段 `min_segment_days` 和惩罚 `penalty`。季节处理由方法版本固定 |
| 正常结果 | 候选变化位置、前后差异、持续长度、证据和限制 |
| 失败、限制与恢复 | 样本不足或口径断裂时停止，未发现候选与无法判断分别表达 |
| 使用方式和交付 | 在 [`alert-triage`](../../../skills/README.md#S15) 中选择长期检测，返回变化点和适用性 |
| 服务端检查 | `method_ref` 取自分析服务的方法目录。最短分段、惩罚单位和数据连续性相符。候选不是事故确认。本工具为 `async_capable`，长序列返回挂起结果 |

## 跨入口约束与错误处理

**没有公开工具的步骤**　事故接手、静默、复核归档和重建历史经[管理接口](#admin)完成，事件分发由平台工作流推进。[MON-06](../capabilities/corrections.md) 只经内部接口使用。调查任务若需要进一步拆分或查同期资料，分别转入 [`attribution-analysis`](../../../skills/README.md#S07)、[`knowledge-lookup`](../../../skills/README.md#S12)，禁止借调查权限修改订阅。

| 错误码或业务状态 | 调用者处理 |
| --- | --- |
| `ACCESS_DENIED`、`APPROVAL_INVALID` | 拒绝变更或读取，隐藏受限详情。不能改用服务账号继续。`APPROVAL_INVALID` 由交付服务登记，本域三个写工具引用 |
| `VERSION_CONFLICT`、`IDEMPOTENCY_CONFLICT` | 只会出现在三个写工具。加载精确现状。恢复同一请求时比较内容摘要，不能重放过时变更 |
| `INVALID_DEFINITION`、`REFERENCE_EXPIRED`、`SERIES_INCOMPATIBLE` | 修正定义、窗口、单位或引用，重新核验受影响版本 |
| `QUALITY_BLOCKED`、`BUDGET_EXCEEDED` | 计算请求停止。读状态工具仍可按权限描述来源受阻，不把诊断当成业务异常 |
| `CURSOR_INVALID` | `monitoring.get_alerts` 的游标失效或与查询条件不符，从第一页重新读取 |
| `INSUFFICIENT_HISTORY`、`ZERO_SCALE` | 合法的算法适用性结论，不以技术错误重试。缺历史时先补可比样本 |

本域拥有的领域码是 `INVALID_DEFINITION` 和 `SERIES_INCOMPATIBLE`，登记在 YAML 的 `error_catalog`。其余为[平台通用码](../../../architecture/revision-v0.4.md#protocol)，对所有工具隐含适用，工具的 `errors` 不再重复列出。两个读工具不修改任何版本，不会返回 `VERSION_CONFLICT`。

<a id="refs"></a>

### 引用从哪里来

| 字段 | 类别 | 来源与登记 |
| --- | --- | --- |
| `definition_ref` | `definition` | [`monitor_definition`](../data-model.md#table-monitor-definition) 的候选内容，类别 `monitoring.definition`。经[管理接口](#admin) `SubmitDefinition` 登记 |
| `monitor_ref` | `result` | `monitoring.create_monitor` 的输出 |
| `expected_monitor_ref`、`expected_subscription_ref` | `context` | 调用方读到的当前版本，服务端核对，首次登记为 `null` |
| `approval_ref` | `authorization` | 企业审批系统针对本次变更签发，只在托管任务内使用 |
| `route_ref` | `definition` | [`monitor_route_definition`](../data-model.md#table-monitor-route-definition)，类别 `monitoring.route` |
| `audience_ref` | `definition` | 平台受众目录，类别 `platform.audience` |
| `template_ref` | `definition` | 交付服务的模板目录，类别 `action.template` |
| `detector_ref` | `definition` | [`monitor_detector`](../data-model.md#table-monitor-detector)，类别 `monitoring.detector`，绑定一个分析方法版本和参数 |
| `method_ref` | `definition` | 分析服务的方法目录，类别 `analytics.method` |
| `metric_ref` | `definition` | 语义服务的指标版本，类别 `semantic.metric` |
| `dataset_ref` | `result` | 数据或加工服务登记的数据集版本 |

`definition` 类引用用 `platform.list_refs` 按类别发现获准版本。交接安排不是引用输入。`monitoring.disable_monitor` 接受内联 `handoff`，登记后在输出返回 `handoff_ref`。

<a id="money"></a>

### 金额与单位

`monitoring.get_metric_status` 用 `measure_kind` 说明度量类型。比率返回 `baseline`、`current` 和百分点差 `delta_pp`。计数返回 `baseline`、`current` 和 `delta_absolute`。金额返回最小货币单位的整数 `baseline_minor`、`current_minor`、`delta_minor` 并带 ISO 4217 的 `currency`，不返回浮点金额。检测工具的 `unit` 为 `minor` 时同样须带 `currency`。

<a id="admin"></a>

## 管理接口

以下入口由 `hi-api` 的受限管理接口提供，不进入 MCP 目录，依据见[人工处置入口](../../../architecture/revision-v0.4.md#product)。每个接口都要求预期修订号并写审计。

| 接口 | 调用方 | 作用与状态迁移 |
| --- | --- | --- |
| `SubmitDefinition` | 监控负责人 | 提交定义候选并取得 `definition_ref`。内容状态 `DRAFT`，送审后 `IN_REVIEW`，企业审批通过后 `APPROVED` |
| `SubmitDefinition` 的检测配置与路由分支 | 获准作者提交，监控负责人评审，路由另经安全负责人核对 | 按类别分别交 MON-03、MON-05 校验 `monitoring.detector` 参数与 `monitoring.route` 允许的目标、模板和受众。支持[提交前预演](../../../delivery/README.md#preview)。发布仅使配置可选，不创建监控、订阅或发送通知 |
| `ActivateMonitor`、`ActivateSubscription` | 监控负责人 | 请求 CP01 按批准把 `APPROVED` 的版本激活为 `ACTIVE`，发布 `monitoring.definition.changed` 或 `monitoring.subscription.changed` |
| `PauseSubscription`、`ResumeSubscription`、`RevokeSubscription` | 订阅负责人 | 暂停只阻止通知，监控继续。撤销后生效状态为 `REVOKED` |
| `AcknowledgeIncident` | 获授权的值班处理人 | `OPEN → ACKNOWLEDGED`。以服务端提交时间为接手时间 |
| `ReassignIncident` | 值班主管 | 更换负责人。按策略需要重新确认时 `ACKNOWLEDGED → OPEN`，确认轮次加一并重新计时 |
| `SilenceIncident`、`LiftSilence` | 获授权的值班处理人 | 登记或解除静默。静默是事故的属性，不改变事故状态 |
| `CloseIncident` | 复核负责人 | `RESOLVED → CLOSED`（复核归档），或 `OPEN`、`ACKNOWLEDGED → CLOSED`（误报或人工提前关闭，须写关闭类型和复核期限） |
| `RetractIncident` | 复核负责人 | 确认 MON-06 提交的更正差异后追加 `RETRACTED` |
| `RebuildHistory` | 数据值班负责人 | 受理补数后的历史重算，范围和分支由 MON-06 控制，不触发对外动作 |
| `ApplyErasure` | 平台治理流程，经 CP06 分发 | 内部接口，由 MON-06 实现，不由人直接调用。按 `erasure_ref` 处置本域的观测、检测运行、事故修订和订阅中涉及的对象。不因此补发或撤回已送达通知，后者由交付服务处置。本服务不自行受理跨域删除，逐项回报 `DONE`、`RETAINED` 或 `PENDING`（[O12](../../../architecture/revision-v0.4.md#owners)）。见 [MON-06 的本域执行](../capabilities/corrections.md#erasure) |

托管流程停在“等待值班人接手”或“等待复核”时，处理人也可以用 `platform.resolve_task` 提交处置结论，受信步骤据此调用同名管理接口。`platform.resolve_task` 不能用来提供批准。激活、订阅生效和停用的批准由企业审批系统给出。

<a id="events"></a>

## 发布的事件

| 事件 | 订阅事件类型 | 发布模块 | 排序键 | 已知订阅方 |
| --- | --- | --- | --- | --- |
| `monitoring.incident.opened` | `OPENED` | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.acknowledged` | `ACKNOWLEDGED` | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.escalated` | `ESCALATED` | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.reminded` | `REMINDED` | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.recovered` | `RESOLVED` | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.closed` | `CLOSED` | MON-04 | `incident_key` | CP03 |
| `monitoring.incident.corrected` | `CORRECTED` | MON-04 | `incident_key` | CP03、ACT-06、CP06 |
| `monitoring.incident.retracted` | `RETRACTED` | MON-04 | `incident_key` | CP03、ACT-06、CP06 |
| `monitoring.definition.changed` | 不可订阅为通知 | MON-01 | `monitor_id` | ACT-06 |
| `monitoring.subscription.changed` | 不可订阅为通知 | MON-05 | `subscription_id` | ACT-06 |

`incident_key` 由逻辑监控、对象和事故类型组成，同一事故的事件严格有序。本服务订阅的事件及处理见[订阅的事件](#subscriptions)。载荷结构见 [YAML 的 `events`](monitoring.yaml)。

<a id="subscriptions"></a>

## 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `analytics.method.changed` | ANA-01 | MON-03 | 标记引用该方法版本的检测器配置。停用或撤销时停止新的检测运行，受影响窗口交 MON-06 重算 | 事件标识。排序键 `definition_id` | 重试，超限入隔离转人工 | 无 |
| `analytics.record.invalidated` | ANA-06 | MON-06 | 以失效的分析记录为起点调用 `RebuildTimeline`，重算受影响窗口并登记差异 | 事件标识。排序键 `analysis_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `monitoring.incident.corrected`、`monitoring.incident.retracted` |
| `quality.attestation.issued` | QUALITY-06 | MON-02 | `require_effective_quality` 的窗口在结论到达后继续生成观测。结论不满足要求时保持待补 | 事件标识。排序键 `quality_ref` | 重试，超限入隔离转人工 | 无 |
| `quality.attestation.revoked` | QUALITY-06 | MON-06 | 把以该结论为质量依据的窗口标为待重算并调用 `RebuildTimeline` | 事件标识。排序键 `quality_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `monitoring.incident.corrected`、`monitoring.incident.retracted` |
| `rule.definition.changed` | RUL-02 | MON-03 | 按新的生效日历标记引用该政策或评分卡的分级配置。撤销或停用时停止新的分级，受影响窗口交 MON-06 重算 | 事件标识。排序键 `rule_id` | 重试，超限入隔离转人工 | 无 |
| `rule.evaluation.invalidated` | RUL-04 | MON-06 | 把以该判定定级的窗口标为待重算并调用 `RebuildTimeline` | 事件标识。排序键 `evaluation_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `monitoring.incident.corrected`、`monitoring.incident.retracted` |
| `semantic.definition.changed` | SEMANTIC-01 | MON-06 | 把引用 `changed_refs` 的监控定义标为待复核，回滚或撤销时重算受影响窗口 | 事件标识。排序键 `scope_id` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `monitoring.incident.corrected`、`monitoring.incident.retracted` |
| `platform.task.status_changed` | CP03 | MON-05 | 把告警交付流程的终态写回 `monitor_route` 的路由结果，供提醒与升级判断。不产生新的观测 | 事件标识。排序键 `task_ref` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.activated` | CP01 | MON-01 | `owner_service` 为本服务时，把监控定义、检测器与路由的新版本加入本域的可选版本索引，生效状态仍读自 CP01，并发布本域的定义变更事件 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | `monitoring.definition.changed` |
| `platform.definition.retired` | CP01 | MON-01 | `owner_service` 为本服务时，把监控定义、检测器与路由的该版本移出默认选择，不再给新请求绑定。在途请求按兼容范围继续，并发布本域的定义变更事件 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | `monitoring.definition.changed` |
| `platform.definition.revoked` | CP01 | MON-01 | `owner_service` 为本服务或本域引用了该版本时，停止按该定义、检测器或路由生成窗口与路由 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `monitoring.definition.changed` |
| `platform.grant.revoked` | CP02 | MON-05 | 暂停以该主体或受众为接收范围的订阅与路由 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `monitoring.subscription.changed` |
| `platform.resource.invalidated` | CP06 | MON-06 | 按本域依赖清单找出由 `resource_ref` 派生的对象：受影响窗口重算。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `monitoring.incident.corrected`、`monitoring.incident.retracted` |
| `platform.erasure.requested` | CP06 | MON-06 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置观测、检测运行、事故修订和订阅 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | `monitoring.incident.corrected`、`monitoring.incident.retracted` |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

## 业务调用与返回示例

工具描述、输入输出 Schema、版本、权限和预算按[共享契约](../../../platform/contracts/README.md#contracts)登记。读操作重新验证可见范围。计算入口只登记检测运行记录，不得把一次手工检测写成正式事故。配置写入要求服务端核验审批、预期版本和幂等性，禁用后检查排队任务。业务状态迁移由受信监控工作流和[管理接口](#admin)上的获准人工操作完成。

### 一次只读查询

```json
{
  "jsonrpc": "2.0",
  "id": 18,
  "method": "tools/call",
  "params": {
    "name": "monitoring.get_metric_status",
    "arguments": {
      "monitor_ref": "mon_paid_day@1",
      "object_key": "all_valid_visitors",
      "business_date": "2026-06-08",
      "as_of": "2026-06-09T08:47:00+08:00"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 18,
  "result": {
    "isError": false,
    "content": [
      {"type": "text", "text": "完整窗口的正式判定为严重异常，尚未确认接手。"}
    ],
    "structuredContent": {
      "monitor_ref": "mon_paid_day@1",
      "business_date": "2026-06-08",
      "time_zone": "Asia/Shanghai",
      "observation_ref": "obs_paid_0608@2",
      "window_status": "EVALUATED",
      "metric_ref": "paid_conversion@3",
      "measure_kind": "rate",
      "snapshot_ref": "snap_paid_42",
      "baseline": 0.10,
      "current": 0.08,
      "delta_pp": -2,
      "relative_change": -0.20,
      "evaluation_ref": "eval_paid_0608_01",
      "severity": "CRITICAL",
      "alert_ref": "alert_paid_0608@1",
      "alert_state": "OPEN",
      "event_id": "evt_paid_0608_open_01",
      "evidence_refs": ["calc_42", "qr_paid_source_42", "qr_paid_keys_42", "qr_paid_calc_42"]
    }
  }
}
```

同一请求若将 `as_of` 改为 08:20，返回当时已知的 `obs_paid_0608@1`、`window_status=QUALITY_BLOCKED` 和 `qr_paid_source_41`。当期值、差异和业务等级均为空，数据延迟事件另列。不能把 08:45 之后的证据倒填到 08:20。`EVALUATED` 中未获准披露的数值字段直接省略。若展示的基期比率为零，不能返回数值型相对变化。显式返回 `relative_change=null` 时一并说明 `reason_code`。

查询得到“暂无窗口”或“待补数据”可以是成功响应。无权读取、参数错误、版本冲突或访问依赖失败时按协议或工具错误返回可披露原因和追踪标识。历史归档已到期时明确不可重现。不能因为知道 `alert_ref` 而直接读取个人明细或受众名单。

<a id="skills"></a>

## 两个任务型 Skills

### `monitor-setup` 监控配置

1. 明确异常对象、责任团队、可采取的处置和停止条件。若业务方只要一次分析，直接交给 [`metric-query`](../../../skills/README.md#S01) 或 [`metric-analysis`](../../../skills/README.md#S03)。
2. 固定业务日历、指标与基线、最低覆盖、水位和迟到规则，关联正式政策。约定缺口、确认、升级、静默、恢复、订阅和停用时的处置。
3. 回放已标注的正常、异常和延迟窗口。比较收益与告警负担，交付候选定义、样例事件、漏报及误报清单和审批要求。
4. 已获写权时才调用创建与订阅工具。没有授权则止于方案。停用请求先核对负责人、未结事故和待发动作，再使用精确版本操作并返回停用记录。

### `alert-triage` 调查告警

1. 用 `monitoring.get_alerts` 和 `monitoring.get_metric_status` 锁定窗口、事故、修订和数据完备性。责任人从获准的事故记录另行核实，读工具未返回负责人时不推测接手人。若证据已经失效，优先处理补数和既发结论。
2. 先区分延迟、口径变化、样本不足和有效偏差。可比历史充足时按需调用异常检测，P2 再检查持续变化。禁止由于告警已经存在就跳过质量重查。
3. 需要拆分变化时转入 [`attribution-analysis`](../../../skills/README.md#S07)，调查同期信息时调用 [`knowledge-lookup`](../../../skills/README.md#S12)。交付变动量、可验证的线索、未证实的假设、后续动作和负责人建议。
4. 需要通知或建立工单时另外完成意图、授权及审批。已有通知仅查回执。单纯读取状态直接使用读工具，无需启动调查流程。

两项 Skill 都不能自行解除静默、改写政策、确认人工接手或将事故设为恢复，这些动作只能由获权人员经[管理接口](#admin)完成。不同宿主可共用检查步骤，按会话授予不同工具范围。
