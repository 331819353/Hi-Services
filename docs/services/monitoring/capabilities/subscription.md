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

监控服务把事故修订、应发事件和待投递记录作为一次一致的持久化变更。消费者先确认[平台事件封套](../../../platform/capabilities/events.md#schedule)与事故修订一致，再按事件发生时的订阅版本和目标分项处理。读取时使用当下授权。订阅只覆盖开启时，不要求收到每条确认或恢复消息，但必须核实它们是否已经使开启候选失效。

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

<a id="boundary"></a>

### 订阅只选部分事件时怎样判断乱序

先按生产方与 `event_id` 核对不可变的事件摘要。同号、同内容、同处理范围重投时复用原结果。同号却换了 `alert_ref`、等级或载荷时隔离冲突副本并冻结待发候选，不得按普通重投确认。审批重查和内容生成在消费事务外进行，候选记录与消费位置在本地事务中一起提交。

以仅订阅 `OPENED` 的试点店群为例。修订 1 开启，修订 2 接手，修订 3 因数据更正撤销。若先收到修订 1 的迟到副本，按事故记录和选中的订阅范围核实后续变动。

1. 核实修订 2 和 3 都不属于原订阅的投递集合，不能无限等待它们进入本队列。当前修订已撤销，抑制旧开启，工单创建次数为 0。
2. 若权威记录无法证明跳过的范围，或某条本应处理的事件缺失，只暂停该事故下受影响的路由，补查后再推进。一个修订可以有不同类型事件，不能因同修订已有一条就认为全部处理完。
3. 若另一订阅随后获批，不把原事件转给新受众。两条订阅确实指向同一已批准业务意图时，各自保留匹配记录，由[交付账本](../../action/capabilities/operation-ledger.md)核对是否已有该操作。

## 验收方法

同一开启事件投递三次只形成一个目标候选。排队期间停用订阅，观察继续且不创建新工单。

**关联检查**　[MON-T02](../acceptance.md#check-mon-t02) · [MON-T05](../acceptance.md#check-mon-t05) · [MON-T06](../acceptance.md#check-mon-t06)
