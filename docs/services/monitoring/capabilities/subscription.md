# MON-05　订阅与路由

[文档首页](../../../README.md) / [全部服务](../../README.md) / [监控服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/monitoring.yaml)

## 从开启事件到工单候选要经过哪些判断？

解析事件版本及对应事故修订，匹配事件发生时有效的订阅、范围和路由。按事件、订阅、目标保留候选身份，结合静默条件判断是否转交。

登记候选后仍须在提交前复核事故、订阅、接收范围和实际内容。订阅已撤销时停止未发项，已提交项交执行服务查证，禁止另行补发。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用者与内部入口 | 订阅管理、正式事件消费者调用 `MatchSubscription` |
| 输入 → 输出 | 业务事件、已批准订阅和现行授权 → `DispatchCandidate` 或抑制原因 |
| 配置来源及职责 | 选择受众规则、动作和模板，记录冷却与静默。编排器和[交付服务](../../action/architecture.md#flow)另行绑定实际意图、审批及回执 |
| 核对记录 | [`monitor_subscription`](../data-model.md#table-monitor-subscription) · [`monitor_event`](../data-model.md#table-monitor-event) · [`monitor_route`](../data-model.md#table-monitor-route) |
| 协作模块 | [VIS-04 内容组合](../../visualization/capabilities/composition.md) · [ACT-02 意图与授权核验](../../action/capabilities/command-validation.md) |
| 主责入口 | [`monitoring.subscribe_event`](../contracts/README.md#subscribe_event) |

## 一个事件如何走到通知

监控服务把事故修订、应发事件和待投递记录作为一次一致的持久化变更。事件消费者按事件与逻辑订阅去重。对同一事故按修订序号消费，乱序时回查当前修订和缺失事件，已经失效的开启通知不能晚于撤销通知再发出。

以下为获准内部订阅可接收的 v1 事件节选。事件格式版本独立于监控定义、事故修订和检测算法。消费者无法理解新等级或事件时，暂停自动投递并转交核对。业务载荷保留引用，向其他受众发送时另外生成可披露的内容版本。

```yaml
event_version: 1
event_id: evt_paid_0608_open_01
event_type: OPENED
monitor_ref: mon_paid_day@1
alert_ref: alert_paid_0608@1
revision: 1
state: OPEN
severity: CRITICAL
object_key: all_valid_visitors
time_zone: Asia/Shanghai
window_start: "2026-06-08T00:00:00+08:00"
window_end_exclusive: "2026-06-09T00:00:00+08:00"
observed_at: "2026-06-09T08:46:30+08:00"
observation_ref: obs_paid_0608@2
facts_ref: facts_paid_0608@1
rule_ref: paid_drop@1
evaluation_ref: eval_paid_0608_01
evidence_refs: [calc_42, qr_paid_source_42, qr_paid_keys_42, qr_paid_calc_42]
```

若 `sub_paid_ops@1` 覆盖此类事件，编排器仍需核验订阅、当前事件有效性、受众、模板、内容和审批。对通知正文 `notice_paid_0608@1` 另做 `qr_paid_alert_42` 复核。获准后以 `int_paid_alert@1`、`apr_paid_alert_01` 登记交付，`op_paid_alert_01` 关联送达回执 `rcpt_paid_delivered_01`。事故本身不因此自动改为 `ACKNOWLEDGED`。

## 验收方法

同一开启事件投递三次只形成一个目标候选。排队期间停用订阅，观察继续且不创建新工单。

**关联检查**　[MON-T02](../acceptance.md#check-mon-t02) · [MON-T05](../acceptance.md#check-mon-t05) · [MON-T06](../acceptance.md#check-mon-t06)
