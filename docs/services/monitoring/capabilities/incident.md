# MON-04　事故与恢复

[文档首页](../../../README.md) / [全部服务](../../README.md) / [监控服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/monitoring.yaml)

## 一次事故的恢复需要几个窗口？

按逻辑监控、对象和事故类型定位当前事故，以预期修订号条件更新。政策变更需核对原事故的交接方案，不能仅因版本变化重开一次。每个有效业务窗最多推进一次连续计数。确认处理、经营恢复和人工关闭各自留证。

对需要连续正常的策略，未知或缺数中断连续性。重试已用窗口不累计。来源事故和经营事故分别建账，前者恢复不能关闭后者。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用者与内部入口 | 正式任务、计时器和[管理接口](../contracts/README.md#admin)调用 `AdvanceIncident` |
| 输入 → 输出 | 观测、正式等级、前一修订或接手凭据 → `AlertRevision`、待投事件 |
| 配置来源及职责 | 按对象和业务顺序合并异常、记录升级、恢复、确认和关闭。未完成的交付状态不推动事故恢复 |
| 核对记录 | [`monitor_incident`](../data-model.md#table-monitor-incident) · [`monitor_alert_revision`](../data-model.md#table-monitor-alert-revision) · [`monitor_event`](../data-model.md#table-monitor-event) |
| 协作模块 | [MON-02 观测与完整性](observation.md) · [CP04 调度与事件](../../../platform/capabilities/events.md) |
| 主责入口 | [`monitoring.get_alerts`](../contracts/README.md#get_alerts) |

<a id="lifecycle"></a>

## 事故、确认与事件投递

### 分别维护三类状态

**观测状态**描述某业务日是否可判断。等待、来源受阻、计算失败、不可比较、样本不足、已判定要分开记录。**事故状态**描述一段持续异常的处置情况。**交付状态**描述某一受众的某个动作发生了什么。三类状态通过引用关联，互不代填。

| 事故状态 | 开始条件 | 后续 |
| --- | --- | --- |
| `OPEN` | 第一个符合开启条件的有效窗口，无同类在途事故 | 记录首次发现时间、首个异常业务日、等级、责任团队和确认期限 |
| `ACKNOWLEDGED` | 获授权的处理人经管理接口 `AcknowledgeIncident` 确认接手 | 保持检测，允许升级。已读、已送达或自动建单不能代替人工确认 |
| `RESOLVED` | 满足已登记的恢复条件 | 记录恢复区间和证据，等待复核与未完事项交接 |
| `CLOSED` | 授权人员完成复核，或因停用、误报等原因按流程关闭 | 保留关闭类型。人工关闭不得伪造正常窗口 |
| `RETRACTED` | 复核确认原事故成立的事实已被有效更正推翻 | 关联替代证据，审查是否需要对先前通知更正 |

同一租户、逻辑监控、业务对象和事故类型下，连续异常关联同一在途事故。业务事实发生实质改变时新增修订，保留当前等级和峰值等级。已恢复后再次命中通常新开事故并关联上一次。人工提前关闭后的持续异常按确认过的复核期限处理，不能永久沉默。已归档事实被纠错时保留历史修订，追加更正记录。

### 合并、抑制、升级与恢复

1. 同窗相同输入反复执行，复用原观测，不累计连续次数。后续有效窗口继续异常只更新持续时间和等级。
2. 发生 `WARNING` 升为 `CRITICAL`、负责人变更或确认超时，按已批准的升级路径生成相应事件。示例开始后 30 分钟无人确认时提醒一次上级值班人，时限从事故首次有效开启时算起。
3. 同一等级的重复提醒最短间隔为 24 小时，且只在仍需跟进时触发。更高等级、事实更正和恢复采用各自策略，不能被常规冷却吞掉。
4. 维护静默必须有对象、起止时间、原因和负责人。静默期仍记录观测、状态和被抑制的通知。结束时重新判断当前状态，最多产生一项仍有意义的汇总提醒。
5. 连续恢复只统计相邻且可判定的业务窗口。`WATCH`、再次异常、缺口或样本不足打断连续计数。最新数据未齐时保留“上次有效判定”和“本次不可判定”，不能用缓存宣告今天正常。
6. 历史事故保留作出判断时的证据与时效。本次用于新计算、恢复或更正的历史事实须重查资格。若原质量凭据已到期，应按当前用途重新核验，不把历史通过当成永久有效。

<a id="boundary"></a>

### 接手与超时任务同时到达

确认期限从首次开启的实际时刻计算，按事故和本轮确认期限登记一次超时任务。普通观测修订或通知重投不重置期限。超时处理和接手都须核对当前状态、确认轮次与预期修订。以受信控制面完成接手的提交时间为准，不能用客户端补填的时间回写。

例中事故于 08:46:30 开启，首次确认期限为 09:16:30。09:10 已接手，即使定时器晚到也不产生超时提醒。另设一个并发试验。

- 接手先提交，超时任务按旧修订写入失败。重读已确认的记录后停止，不发事件。
- 超时先提交，最多产生一个本轮升级事件。接手者重读后仍可确认。尚未送出的“无人接手”提醒已不成立，[路由模块](subscription.md)应抑制并记原因。已提交的提醒继续查回执，不回删事件。
- 责任人改变需重新确认时，经管理接口 `ReassignIncident` 回到 `OPEN`，按批准策略另开确认轮次并关闭旧任务。旧轮次的计时器不能催办新负责人。

## 事故转移与纠错

| 当前情况 | 收到的有效输入 | 处理结果 |
| --- | --- | --- |
| 尚无事故 | 达到开启所需的连续数 | `OPEN`，登记首次异常业务窗及实际发现时间，生成开启事件 |
| `OPEN` | 值班人员通过鉴权并确认 | `ACKNOWLEDGED`。消息送达、工单生成不能代替接手 |
| `OPEN` 或 `ACKNOWLEDGED` | 连续异常或上升等级 | 维持同一事故。分别判断升级、确认超时、提醒间隔和静默，未订阅不生成交付 |
| 跟进中 | 合格正常窗 | 每个不同业务窗至多累计一次。业务指标连续两个正常窗后 `RESOLVED`，负责人复核后 `CLOSED` |
| 跟进中 | `WATCH`、样本不足、缺口或不可比较 | 中断连续正常计数，保留上次有效状态。单个受阻窗口不能消除异常 |
| 已恢复 | 后续独立窗口再次达到开启门槛 | 新建事故并关联旧事故。历史更正仍回到原事故轨迹复核 |
| `ACKNOWLEDGED` | 负责人变更且策略要求重新确认 | 回到 `OPEN`，另开确认轮次并重新计时，旧轮次的计时器作废 |
| `RESOLVED` | 复核负责人经管理接口归档 | `CLOSED`，关闭类型为复核归档 |
| `CLOSED` | 人工提前关闭的复核期限到期，或后续窗口再次命中 | 旧事故保持 `CLOSED`。仍异常时新建事故并关联旧事故 |
| `CLOSED` | 原唯一异常依据被有效更正推翻 | 经复核追加 `RETRACTED`，保留关闭记录 |
| 任一已有事故 | 原唯一异常依据被有效更正推翻 | 经复核追加 `RETRACTED`，关联旧状态、新证据、受影响事件和已执行操作 |

<a id="transitions"></a>

### 每条迁移的入口

状态只有 `OPEN`、`ACKNOWLEDGED`、`RESOLVED`、`CLOSED`、`RETRACTED` 五个。静默、升级、提醒和更正是事故的属性或事件，不是状态。下表列出全部迁移，表外的迁移不存在。入口只能是公开工具、管理接口、事件或计时器之一，本域没有能推进事故的公开工具。

| 起点 | 终点 | 入口 | 条件与发布的事件 |
| --- | --- | --- | --- |
| 无事故 | `OPEN` | 事件：正式观测提交 | 达到开启所需的连续数且无同类在途事故。`monitoring.incident.opened` |
| `OPEN` | `ACKNOWLEDGED` | 管理接口 `AcknowledgeIncident`，或 `platform.resolve_task` 转入同一接口 | 处理人获授权，确认轮次与预期修订一致。`monitoring.incident.acknowledged` |
| `ACKNOWLEDGED` | `OPEN` | 管理接口 `ReassignIncident` | 负责人变更且策略要求重新确认。这就是“重新待确认”，确认轮次加一，旧计时器作废。`monitoring.incident.acknowledged`，`change=REOPENED_FOR_ACK` |
| `OPEN`、`ACKNOWLEDGED` | 不变 | 事件：正式观测提交 | 等级上升。`monitoring.incident.escalated` |
| `OPEN` | 不变 | 计时器：确认期限 | 本轮仍无人确认，每轮至多一次。`monitoring.incident.escalated`，`escalation=ACK_TIMEOUT` |
| `OPEN`、`ACKNOWLEDGED` | 不变 | 计时器：提醒冷却 | 仍需跟进且未被静默。`monitoring.incident.reminded` |
| `OPEN`、`ACKNOWLEDGED` | 不变 | 管理接口 `SilenceIncident`、`LiftSilence`，计时器：静默到期 | 只改静默属性。到期或解除后重判，至多一项汇总提醒 |
| `OPEN`、`ACKNOWLEDGED` | `RESOLVED` | 事件：正式观测提交 | 满足已登记的恢复条件。`monitoring.incident.recovered` |
| `RESOLVED` | `CLOSED` | 管理接口 `CloseIncident` | 复核归档，关闭类型 `REVIEWED`。`monitoring.incident.closed` |
| `OPEN`、`ACKNOWLEDGED` | `CLOSED` | 管理接口 `CloseIncident` | 误报或人工提前关闭，须写关闭类型和复核期限，不伪造正常窗口。`monitoring.incident.closed` |
| `OPEN`、`ACKNOWLEDGED`、`RESOLVED` | 不变 | 公开工具 `monitoring.disable_monitor` | 停用不关闭事故。未结事故按 `handoff` 移交给接手人并保持原状态，之后仍只能按上两行关闭 |
| `OPEN`、`ACKNOWLEDGED`、`RESOLVED`、`CLOSED` | 不变 | 事件：MON-06 提交更正 | 事实或等级变化但事故仍成立。`monitoring.incident.corrected` |
| `OPEN`、`ACKNOWLEDGED`、`RESOLVED`、`CLOSED` | `RETRACTED` | 管理接口 `RetractIncident` | 复核确认唯一异常依据被推翻。`monitoring.incident.retracted` |
| `CLOSED` | 不变 | 计时器：复核期限 | 人工提前关闭后到期重判。仍异常则按第一行新开事故并关联旧事故 |
| `CLOSED`、`RETRACTED` | 无 | 无 | 终态。再次命中新开事故，不重开旧事故 |

更正由 [MON-06](corrections.md#recovery) 提交差异。新证据可以改变异常等级或推翻原事故，不能覆盖真实接手时间、人工操作及交付回执。

## 验收方法

按时间输入严重、正常、缺数、正常、正常。在倒数第二个窗口重复投递两次，仍应等到最后一个有效窗口才允许恢复。

**关联检查**　[MON-T01](../acceptance.md#check-mon-t01) · [MON-T04](../acceptance.md#check-mon-t04)
