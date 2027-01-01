# MON-01　定义与窗口

[文档首页](../../../README.md) / [全部服务](../../README.md) / [监控服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/monitoring.yaml)

## 调度重试什么时候仍是同一观察窗？

按逻辑监控 ID、稳定对象键和业务窗起止时刻登记唯一窗口。责任版本、日历修订、首查、迟到判定和允许追赶的时限随窗口冻结。调度器只负责触发，监控服务负责确定所观察的业务日。

同时到达的定时和补跑请求按同一窗口核对。修改定义时验证生效区间。恢复旧窗口保留历史业务版本，重新检查当前权限及是否允许对外动作。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用者与内部入口 | 配置入口、调度消费者调用 `PlanWindow` |
| 输入 → 输出 | `MonitorDefinition`、业务日历、对象范围 → `WindowSpec` 集合 |
| 配置来源及职责 | 绑定监控版本、指标、政策、基线、时区、错过触发策略和预算。平台负责唤醒 |
| 核对记录 | [`monitor_definition`](../data-model.md#table-monitor-definition) · [`monitor_window`](../data-model.md#table-monitor-window) |
| 协作模块 | [CP04 调度与事件](../../../platform/capabilities/events.md) · [MON-02 观测与完整性](observation.md) |
| 主责入口 | [`monitoring.create_monitor`](../contracts/README.md#create_monitor) · [`monitoring.disable_monitor`](../contracts/README.md#disable_monitor) |

## 日监控的批准配置节选

```yaml
monitor_ref: mon_paid_day@1
owner: 经营值班团队
object_key: all_valid_visitors
metric_ref: paid_conversion@3
rule_ref: paid_drop@1
business_clock:
  time_zone: Asia/Shanghai
  grain: business_day
  baseline_offset_days: -7
  first_check_next_day: "08:00"
  readiness_deadline_next_day: "08:20"
  retry_interval_minutes: 5
  automatic_catchup_hours_after_deadline: 24
coverage:
  channels: [A, B]
  require_visits_and_payments: true
  require_baseline: true
  require_effective_quality: PASS
incident:
  open_on: [WARNING, CRITICAL]
  consecutive_to_open: 1
  consecutive_normal_to_resolve: 2
  reminder_cooldown_hours: 24
  escalate_on_higher_level: true
  no_ack_escalation_minutes: 30
  correction_review_days: 7
```

以上配置示例只保存政策返回的等级和处理节奏。下降多少属于严重、最小业务样本量是多少，统一在 `paid_drop@1` 管理。配置还需要关联数据服务的查询模板引用 `query_template_ref`、获准访问主体、成本上限、订阅、依赖清单和操作审计。取数模板由数据服务持有，监控定义只保存引用。

## 修改、停用与恢复

- **创建或变更**　新定义先在隔离环境回放，比较新旧版本预计事故数、被抑制事件和漏报，再经[管理接口](../contracts/README.md#admin)送审，批准后由 CP01 激活。[`monitoring.create_monitor`](../contracts/README.md#create_monitor) 可登记新版本，引用预期前版和切换窗口，避免两个版本同时负责同一天。配置写入、激活和订阅分别核权。
- **窗口归属**　按业务窗口开始时点选择负责版本。6 月 9 日开始生效的新定义不能接管 6 月 8 日重跑。若指标或分组发生不可比变化，明确旧事故交接、剩余责任人与新基线预热，禁止默认为恢复。
- **订阅变化**　受众、模板、时间范围、外发权限单独版本化。暂停订阅仅阻止通知，监控仍工作。订阅撤销、改版、静默及事故确认经[管理接口](../contracts/README.md#admin)完成并审计，不增加通用 Agent 写入口。
- **停用**　[`monitoring.disable_monitor`](../contracts/README.md#disable_monitor) 按 `disposition` 区分退役和撤销。`RETIRE` 只适用于 `ACTIVE` 的版本，结果为 `RETIRED`。`REVOKE` 适用于 `IN_REVIEW`、`APPROVED` 或 `ACTIVE`，结果为 `REVOKED`。写入原因、截止点、操作者和内联的交接安排，拒绝新的正式观测及外发。已入队任务需检查有效版本，已产生的未发意图请求取消，已在途的操作继续查回执。未结事故交接或人工关闭，不自动写成恢复。
- **恢复运行**　从指定生效窗建立经复核的新版本，列出停用期缺口。历史补跑默认只读，若确需通知，先由负责人确认时效、受众和批准范围。

<a id="boundary"></a>

### 版本切换不能制造第二个窗口

`PlanWindow` 先根据生效日历和预期业务日计算边界，与[平台触发记录](../../../platform/capabilities/events.md#schedule)核对，再按业务窗口键获取或新建记录。调度计划版本、执行代次和触发目的均不能另建生产窗口。重新领取时先读已登记的责任版本和截止，旧执行者即使迟到，也不能按新定义提交原窗口。

1. 同一日历下改阈值，按业务窗口起点确定责任版本。6 月 9 日零时切版，6 月 9 日 08:00 的检查仍负责 6 月 8 日，首个用新版的是 6 月 10 日对 9 日的检查。
2. 若业务日改为早上 6 点换日，只比较起止时间是否相等会漏掉交叉区间。激活前按同一时区把旧版末窗、新版首窗对齐，检查重叠和空档。无法无缝衔接时，先登记过渡区间、单独负责人及不可比原因。未经核准不得切换，过渡窗不能混入完整日的连续计数。
3. 例如旧版负责至 6 月 9 日 00:00，新版拟从 6 月 8 日 06:00 开始，重叠 18 小时。应拒绝该切换。改为从 6 月 9 日 06:00 生效，还有 6 小时空档，未明确处理前仍不能按完整覆盖发布。

<a id="config"></a>

## 一份观测定义，两种处置

### 试点店群缺货率

以下为监控定义、检测配置和事件订阅三份独立记录的展示。检测配置引用分析服务方法目录中的 `median_mad@1`，方法本身不在监控服务登记。负责人通过配置管理入口提交，发布后只能通过新版本改变内容。示例均在评审环境，交付目标使用模拟适配器。

```yaml
definition:
  definition_ref: def_stock_day@1
  monitor_ref: mon_stock_day@1
  owner_ref: inventory_operations
  object_key: pilot_stores@1
  metric_ref: stockout_rate@1
  method_ref: rate_difference@1
  rule_ref: stockout_high@1
  scenario: stockout_warning
  purpose: operations_review
  time_zone: Asia/Shanghai
  clock:
    grain: business_day
    baseline_offset_days: -7
    first_check_next_day: "08:55"
    readiness_deadline_next_day: "09:00"
    retry_interval_minutes: 5
    automatic_catchup_hours_after_deadline: 24
  coverage:
    group_key: store_group
    expected_groups: [urban, county]
    required_checks: [stock_source@1, stock_pairs@1, stock_calc@1]
    required_result: PASS
  detector_ref: comparable_weekdays@1
  incident:
    open_on: [WARNING]
    consecutive_to_open: 1
    consecutive_normal_to_resolve: 2
    correction_review_days: 7
detector:
  detector_ref: comparable_weekdays@1
  method_ref: median_mad@1
  role: DIAGNOSTIC_ONLY
  minimum_points: 8
  scale_factor: 1.4826
  threshold: 3
  comparison: ABS_GE
  exclude_current: true
subscription:
  subscription_ref: sub_stock_ops@1
  route_ref: route_stock_ticket@1
  monitor_ref: mon_stock_day@1
  event_types: [OPENED]
  severities: [WARNING]
  action: action.create_ticket
  target_ref: queue_stock_review
  audience_ref: aud_stock_ops@1
  template_ref: stock_ticket@1
  authorization_ref: sub_auth_stock@1
  valid_from: "2026-06-01T00:00:00+08:00"
  valid_until: "2026-07-01T00:00:00+08:00"
```

`purpose` 是配置允许的使用目的，实际调用用途来自受信上下文并取交集。`definition_ref` 固定提交的内容，`monitor_ref` 是登记后的版本。`expected_monitor_ref` 或 `expected_subscription_ref` 为显式空值表示首次创建，变更时须指定实际前版。配置版本从业务窗口开始时点选择。订阅按事件发生时的有效区间选择，提交前再核对当下授权和停用状态。`route_ref` 绑定模板、动作、目标、等级与受众范围。`authorization_ref` 只证明这项订阅获准匹配候选。工单必须另经实际内容、目标队列和审批核验。改变路由不应迫使整个指标重算。仅改模板也需要新的订阅绑定和正文核验。

## 验收方法

让两个任务同时检查 6 月 8 日支付。只建一份业务窗口。08:20 缺分区与 08:45 补齐作为该窗不同观测，不能分别计为两天。

**关联检查**　[MON-T01](../acceptance.md#check-mon-t01) · [MON-T06](../acceptance.md#check-mon-t06) · [MON-T08](../acceptance.md#check-mon-t08)
