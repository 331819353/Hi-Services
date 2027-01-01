# 监控服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/monitoring.yaml) · [本服务逐项评审](../../architecture/capability-review.md#monitoring)

> **版本**　v0.1 设计提案，配套 [Hi-Services 架构设计 v0.3 · 监控服务](../../architecture/README.md#monitoring)。面向 RDE、FDE，以及企业的经营负责人、数据值班团队和分析师。日期、阈值、时限与告警均为虚构案例，未配置监控或发送通知。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

> **v0.4 修订**　本目录已按[v0.4 修订决议](../../architecture/revision-v0.4.md)更新。三个写工具改为托管模式，事故状态机补全了每条迁移的入口，人工处置列入[管理接口](contracts/README.md#admin)，统计方法版本归分析服务，事实包由规则服务登记。

监控服务负责**在正确的业务窗口确认是否出现了需要持续跟进的变化，保存每一次判断及其后续状态**。它必须能分别回答“数据来齐了吗”“业务真的下降了吗”“同一个问题有没有人在处理”“上次通知所依据的数字还成立吗”。用户看到的一个红点不足以回答这四个问题。

**首个研发目标**　让一组监控模块同时处理“支付转化率下降”和“试点店群缺货率上升”。两者复用窗口、完整性、判定引用、事故与订阅逻辑。一个事件可以只用于调查，也可以在授权流程下触发通知或排查工单。

**业务专题**　[支付转化案例](architecture.md#case) · [服务边界](#scope) · [配置与身份](data-model.md#model) · [时间和完整性](capabilities/observation.md#window) · [检测与分级](capabilities/detection.md#detection) · [事故和事件](capabilities/incident.md#lifecycle) · [重试与更正](capabilities/corrections.md#recovery) · [Skills](contracts/README.md#skills)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [MON-01 定义与窗口](capabilities/window.md) | 调度重试什么时候仍是同一观察窗？ | [`monitoring.create_monitor`](contracts/README.md#create_monitor) · [`monitoring.disable_monitor`](contracts/README.md#disable_monitor) |
| [MON-02 观测与完整性](capabilities/observation.md) | 空值、迟到和真实缺货如何区分？ | [`monitoring.get_metric_status`](contracts/README.md#get_metric_status) |
| [MON-03 检测与分级](capabilities/detection.md) | 统计异常与经营等级能否相互代替？ | [`monitoring.detect_anomaly`](contracts/README.md#detect_anomaly) · [`monitoring.detect_change_point`](contracts/README.md#detect_change_point) |
| [MON-04 事故与恢复](capabilities/incident.md) | 一次事故的恢复需要几个窗口？ | [`monitoring.get_alerts`](contracts/README.md#get_alerts) |
| [MON-05 订阅与路由](capabilities/subscription.md) | 从开启事件到工单候选要经过哪些判断？ | [`monitoring.subscribe_event`](contracts/README.md#subscribe_event) |
| [MON-06 补数与更正](capabilities/corrections.md) | 迟到更正从哪个业务窗开始重算？ | 内部协作 |

**联调与验收**　[内部流程](architecture.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#monitoring) · [故障与边界检查](acceptance.md#acceptance)

<a id="scope"></a>

## 监控与相邻能力的分工

| 业务问题 | 主管方与交付物 | 监控服务的处理 |
| --- | --- | --- |
| 哪天算支付，访客如何去重 | 语义服务提供指标版本、时间角色、分母和维度 | 固定版本，拒绝跨口径比较 |
| 怎样取得可比较的两天 | 数据与加工服务提供查询模板和有快照、血缘的 Dataset | 监控定义只保存 `query_template_ref`，按计划索取引用，不保存取数模板或第二套取数 SQL |
| 是否可以使用这一版数据 | 质量服务核对水位、覆盖、键、口径与计算 | 执行阻断和重查，跟踪迟到问题的持续时间 |
| 变化多大，哪一部分贡献最大 | 分析服务产出两期差异、分解、限制和证据 | 引用可核验结果，不再维护一套指标公式 |
| 这次偏离历史常态吗 | 分析服务的方法目录持有统计方法版本。监控服务管理基线范围、检测配置、时间窗和异常得分 | 保存方法引用、参数绑定和检测运行记录，标明样本不足 |
| 哪个偏差需要业务处理 | [规则服务](../rule/capabilities/scoring.md#policies)发布政策、登记事实包并给出正式判定 | 单向调用规则并引用版本，处理持续性、合并、升级、抑制与恢复 |
| 什么时候唤醒任务，失败后谁重试 | 平台调度与编排器维护调度、运行身份和预算 | 定义应查的业务窗口、去重和缺口追赶，再将任务交给调度器 |
| 谁收到什么，收到没有 | [交付与执行服务](../action/architecture.md#case)检查权限、审批和目标回执 | 只发布业务状态变化和证据，关联交付记录 |
| 已经找到根因了吗 | 业务负责人、分析与知识服务给出处置和验证结果 | 可关联分析或工单，不能把时间重合写成因果结论 |

```mermaid
flowchart TB
    C["已批准监控定义和日历"] --> T["调度器唤醒具体业务窗"]
    T --> D["取得快照与基期"]
    D --> G{"来源与粒度通过检查"}
    G -->|否| H["等待或记录数据问题"]
    H -->|补齐后另取新快照| D
    G -->|是| A["分析并复核变化<br/>按需做统计检测"]
    A --> P{"有效的正式政策判定"}
    P -->|证据缺失或冲突| X["暂停业务判断并转调查"]
    P -->|有效| R["按业务时间更新事故和事件"]
    R --> S["核对订阅、意图与审批"]
    S -->|只需建议| V["受控返回调查建议"]
    S -->|允许外发| E["交付服务核对与执行"]
    E --> O["独立保存操作与回执"]
```

数据质量事件可以独立监控，例如订单分区延迟或对账失衡。此时观测对象是获准读取的质量记录和来源状态，依赖的最小证据要单独校验。禁止用质量告警绕过 `BLOCK`，把受阻数据或业务结论带出服务。

## 这六个模块如何复用

监控定义需要固定观测对象和统计责任。支付转化的对象是全站有效访客，缺货率的对象是试点店群。两者都能由 [MON-01](capabilities/window.md) 生成昨天与上周同日的窗口。[MON-02](capabilities/observation.md) 接收各自的必需来源清单。[MON-03](capabilities/detection.md) 调用同一两期比较方法，绑定不同分级政策。[MON-04](capabilities/incident.md) 依据政策结果维护事故。[MON-05](capabilities/subscription.md) 的订阅可独立变更。[MON-06](capabilities/corrections.md) 对两条路径均按证据版本寻找受影响窗口。

需要监控供数质量时，[MON-02](capabilities/observation.md) 直接读取质量服务的有效来源结论和缺失范围。按获准的来源责任约定建立数据问题，禁止用部分业务数字生成经营事故。若引入新的检测方法或无法按现有日历描述的班次，则属于产品变更，由 FDE 走[产品需求回流](../../delivery/README.md#extension)，RDE 在分析服务的方法目录登记有版本的方法，或登记日历模块，另附边界、回放和成本测试。
