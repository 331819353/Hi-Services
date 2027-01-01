# 监控服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [监控服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](monitoring.yaml) · [版本追踪](../../../roadmap/traceability.md#monitoring)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](monitoring.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#monitoring)

[create_monitor](#create_monitor) · [subscribe_event](#subscribe_event) · [disable_monitor](#disable_monitor) · [detect_anomaly](#detect_anomaly) · [get_alerts](#get_alerts) · [get_metric_status](#get_metric_status) · [detect_change_point](#detect_change_point)

[七项 v1 契约](monitoring.yaml)只列业务参数。创建和订阅使用已登记配置与批准变更单，提交前重查当前授权。工具参数中的审批和幂等标识必须与受信记录逐项一致。状态与事件读接口不触发任何确认、发送或停用。

<a id="create_monitor"></a>

### `monitoring.create_monitor`

P1 v1 · 写 · [MON-01 定义与窗口](../capabilities/window.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.create_monitor-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 对象、口径、范围、负责人、日历、基线、政策引用、恢复策略、变更授权、预期前版与幂等键 |
| 正常结果 | `monitor_ref`、生效范围、登记或待激活状态 |
| 失败、限制与恢复 | 日历重叠、依赖无权限、缺负责人或成本超限时拒绝。重试同一变更返回原版 |
| 使用方式和交付 | [`monitor-setup`](../../../skills/README.md#S14) 登记定义与预期前版，返回版本、待审或待激活状态 |
| 服务端检查 | 解析定义引用中[MON-01 定义与窗口](../capabilities/window.md)的完整配置、负责人、切换日、预算和依赖。不能用创建返回值声称已运行 |

<a id="subscribe_event"></a>

### `monitoring.subscribe_event`

P1 v1 · 写 · [MON-05 订阅与路由](../capabilities/subscription.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.subscribe_event-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 指定监控、事件类型、受众与模板引用、有效期、审批和幂等键 |
| 正常结果 | `subscription_ref`、允许事件和生效状态 |
| 失败、限制与恢复 | 受众越界、审批失效、模板不匹配或订阅重复时拒绝或返回原记录，不发送测试消息 |
| 使用方式和交付 | [`monitor-setup`](../../../skills/README.md#S14) 分别登记获准事件、受众与模板 |
| 服务端检查 | 只锁定订阅。重复请求只返回同一登记，目标变更重新审核 |

<a id="disable_monitor"></a>

### `monitoring.disable_monitor`

P1 v1 · 写 · [MON-01 定义与窗口](../capabilities/window.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.disable_monitor-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 精确版本、预期状态、停用原因、交接安排、授权和幂等键 |
| 正常结果 | 停用记录、截止点、未结事故与在途操作摘要 |
| 失败、限制与恢复 | 并发修改时刷新版本。重复停用返回确证结果，不关闭未结事故 |
| 使用方式和交付 | 直接按精确版本停用，或由 [`monitor-setup`](../../../skills/README.md#S14) 处理复杂交接 |
| 服务端检查 | 预期状态、负责人、批准和未结事项齐备。版本已变时拒绝覆盖 |

<a id="detect_anomaly"></a>

### `monitoring.detect_anomaly`

P1 v1 · 算 · [MON-03 检测与分级](../capabilities/detection.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.detect_anomaly-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 可用序列和当前窗、检测版本、历史截止点、业务日历、基线范围 |
| 正常结果 | 得分、参考带、方向、适用性、异常依据和证据 |
| 失败、限制与恢复 | 数据缺失或尺度退化时无有效得分，质量阻断时拒绝，不产生生产事件 |
| 使用方式和交付 | [`alert-triage`](../../../skills/README.md#S15) 或已知参数下的独立检测 |
| 服务端检查 | 方法与序列版本相容。样本不足或零尺度时返回原因，不编造分数 |

<a id="get_alerts"></a>

### `monitoring.get_alerts`

P1 v1 · 读 · [MON-04 事故与恢复](../capabilities/incident.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.get_alerts-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 允许查看的监控、对象或事故，时间范围、状态、分页位置 |
| 正常结果 | 事故修订、状态、事件摘要、证据引用和下一页 |
| 失败、限制与恢复 | 依调用者权限裁剪，不通过空结果泄露不可见事故，不隐式确认事故 |
| 使用方式和交付 | 直接查看获准事故或为 [`alert-triage`](../../../skills/README.md#S15) 取得修订 |
| 服务端检查 | 按修订观测时间 `observed_at` 取左闭右开区间。按时间、事故标识和修订稳定分页，游标绑定查询快照和可见范围。不得披露受限事故数量 |

<a id="get_metric_status"></a>

### `monitoring.get_metric_status`

P1 v1 · 读 · [MON-02 观测与完整性](../capabilities/observation.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.get_metric_status-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 精确监控、对象、目标业务窗，可选历史可知时刻 |
| 正常结果 | 当前完整性、最近有效观测、判定、事故及滞后说明 |
| 失败、限制与恢复 | 未运行、受阻、历史不可重现或不可比均有原因，严禁默认正常 |
| 使用方式和交付 | 查看指定对象在该业务日及可知时刻的完整性、等级和关联事件 |
| 服务端检查 | 按[观测时点及状态映射](../capabilities/observation.md#window)读取。非 `EVALUATED` 时不披露两期数值、差额或等级。查询 08:20 不得返回 08:45 后才可知的数值 |

<a id="detect_change_point"></a>

### `monitoring.detect_change_point`

P2 v1 · 算 · [MON-03 检测与分级](../capabilities/detection.md) · [工作包与用例](../../../roadmap/traceability.md#monitoring.detect_change_point-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必要输入 | 可比长期序列、时间范围、季节处理、算法版本、最短分段和惩罚参数 |
| 正常结果 | 候选变化位置、前后差异、持续长度、证据和限制 |
| 失败、限制与恢复 | 样本不足或口径断裂时停止，未发现候选与无法判断分别表达 |
| 使用方式和交付 | 在 [`alert-triage`](../../../skills/README.md#S15) 中选择长期检测，返回变化点和适用性 |
| 服务端检查 | 最短分段、惩罚单位和数据连续性相符。候选不是事故确认 |

## 跨入口约束与错误处理

**没有公开工具的步骤**　事故接手、静默、复核归档、重建历史和事件分发由已授权控制面或平台工作流推进。[MON-06](../capabilities/corrections.md) 只经内部接口使用。调查任务若需要进一步拆分或查同期资料，分别转入 [`attribution-analysis`](../../../skills/README.md#S07)、[`knowledge-lookup`](../../../skills/README.md#S12)，禁止借调查权限修改订阅。

| 错误码或业务状态 | 调用者处理 |
| --- | --- |
| `ACCESS_DENIED`、`APPROVAL_INVALID` | 拒绝变更或读取，隐藏受限详情。不能改用服务账号继续 |
| `VERSION_CONFLICT`、`IDEMPOTENCY_CONFLICT` | 加载精确现状。恢复同一请求时比较内容摘要，不能重放过时变更 |
| `INVALID_DEFINITION`、`REFERENCE_EXPIRED`、`SERIES_INCOMPATIBLE` | 修正定义、窗口、单位或引用，重新核验受影响版本 |
| `QUALITY_BLOCKED`、`BUDGET_EXCEEDED` | 计算请求停止。读状态工具仍可按权限描述来源受阻，不把诊断当成业务异常 |
| `INSUFFICIENT_HISTORY`、`ZERO_SCALE` | 合法的算法适用性结论，不以技术错误重试。缺历史时先补可比样本 |

## 业务调用与返回示例

工具描述、输入输出 Schema、版本、权限和预算按[共享契约](../../../platform/contracts/README.md#contracts)登记。读操作重新验证可见范围。计算入口不得把一次手工检测写成正式事故。配置写入要求服务端核验审批、预期版本和幂等性，禁用后检查排队任务。业务状态迁移由受信监控工作流和获准人工操作完成。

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
      "run_id": "run_monitor_lookup_01",
      "monitor_ref": "mon_paid_day@1",
      "business_date": "2026-06-08",
      "time_zone": "Asia/Shanghai",
      "observation_ref": "obs_paid_0608@2",
      "window_status": "EVALUATED",
      "metric_ref": "paid_conversion@3",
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

### `monitor-setup` 设计监控

1. 明确异常对象、责任团队、可采取的处置和停止条件。若业务方只要一次分析，直接交给 [`metric-query`](../../../skills/README.md#S01) 或 [`metric-analysis`](../../../skills/README.md#S03)。
2. 固定业务日历、指标与基线、最低覆盖、水位和迟到规则，关联正式政策。约定缺口、确认、升级、静默、恢复、订阅和停用时的处置。
3. 回放已标注的正常、异常和延迟窗口。比较收益与告警负担，交付候选定义、样例事件、漏报及误报清单和审批要求。
4. 已获写权时才调用创建与订阅工具。没有授权则止于方案。停用请求先核对负责人、未结事故和待发动作，再使用精确版本操作并返回停用记录。

### `alert-triage` 调查告警

1. 用 `monitoring.get_alerts` 和 `monitoring.get_metric_status` 锁定窗口、事故、修订和数据完备性。责任人从获准的事故记录另行核实，读工具未返回负责人时不推测接手人。若证据已经失效，优先处理补数和既发结论。
2. 先区分延迟、口径变化、样本不足和有效偏差。可比历史充足时按需调用异常检测，P2 再检查持续变化。禁止由于告警已经存在就跳过质量重查。
3. 需要拆分变化时转入 [`attribution-analysis`](../../../skills/README.md#S07)，调查同期信息时调用 [`knowledge-lookup`](../../../skills/README.md#S12)。交付变动量、可验证的线索、未证实的假设、后续动作和负责人建议。
4. 需要通知或建立工单时另外完成意图、授权及审批。已有通知仅查回执。单纯读取状态直接使用读工具，无需启动调查流程。

两项 Skill 都不能自行解除静默、改写政策、确认人工接手或将事故设为恢复。不同宿主可共用检查步骤，按会话授予不同工具范围。
