# 监控服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [监控服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/monitoring.yaml)

<a id="model"></a>

## 一条监控需要保存哪些对象

### 分开标识定义、观测、事故和通知

| 对象 | 必须保存的字段 | 不变量 |
| --- | --- | --- |
| 监控定义 `monitor_ref` | 逻辑监控 ID、版本、所属租户、负责人、对象、度量、规则、日历修订、周期、完整性和恢复策略、审批、生效范围 | 一版定义内容固定，同一逻辑监控对同一对象和业务窗只有一个正式负责版本。内容状态 `DRAFT`、`IN_REVIEW`、`APPROVED` 归本域，生效状态 `ACTIVE`、`RETIRED`、`REVOKED` 读自 CP01 |
| 检测配置 `detector_ref` | 分析服务的方法版本 `method_ref`、参数、最少样本、用途角色 | 统计方法的实现和版本归分析服务的方法目录，本域只保存引用和参数绑定 |
| 检测运行 `detection_ref` | 检测配置或方法版本、序列、对象、时间范围、状态、得分或候选、证据 | 每次检测一条，只追加。手工检测和正式任务用调用来源区分，都不直接生成事故 |
| 订阅 `subscription_ref` | 事件类型、对象范围、渠道、受众规则、模板、审批引用、有效期、暂停状态、负责人 | 单独授权和撤销，订阅登记本身不构成任意外发许可 |
| 窗口登记 | 定义、业务对象键、起止时刻、时区、基期、截止时间、最晚追赶时刻、缺失范围 | 区分预计窗口与实际调度尝试，发现漏跑时能补上缺口 |
| 观测 `observation_ref` | 窗口、输入修订、快照、数据与基线版本、质量记录、计算、检测及政策判定 | 新版本追加，记录前版、替代理由、业务时间和记录时间 |
| 事故修订 `alert_ref` | 稳定事故 ID、修订号、类型、对象、起始窗、最近有效窗、等级、状态、负责人、变更原因 | 同一问题可以跨多个窗口，历史修订只读，确认和更正不覆盖旧版 |
| 事件 `event_id` | 对应事故修订、事件类型、版本序号、发生与记录时刻、订阅选择依据、因果链接 | 每次需要传播的状态变化生成一个不可变事件，多次投递复用同一 ID |
| 交付关联 | `event_id`、获准订阅、`intent_ref`、`operation_id`、`receipt_ref` | 每项交付保留独立结果，多个受众的成功和失败不能互相覆盖 |

同一次任务可以处理多个对象，一次事故也可能跨越多次任务。`run_id` 只定位执行轨迹，不作为事故或消息的业务主键。数据源延迟和支付转化异常使用不同事故类型，即使它们在同一天发生。

<a id="storage"></a>

## 持久化模型和并发规则

### 对象键与索引

所有逻辑主键、唯一约束、关联和查询索引都以 `tenant_id` 为首列。以下省略该列。窗口用带时区的左闭右开区间，业务对象使用稳定键。配置版本、输入修订、事故修订、交付操作彼此独立。

| 记录 | 逻辑主键 | 唯一性与查询索引 | 内容和责任 |
| --- | --- | --- | --- |
| <a id="table-monitor-definition"></a>`monitor_definition`<br>[MON-01](capabilities/window.md) | 逻辑监控 ID、版本 | `monitor_ref` 唯一，`definition_ref` 固定候选内容，登记类别 `monitoring.definition`。按对象范围、日历和生效窗检索 | 指标、数据服务的查询模板引用 `query_template_ref`、覆盖、检测配置引用、规则、事故节奏和责任人。取数模板本身由数据服务持有，本表不保存查询文本。内容状态在本表，生效状态读自 CP01 |
| <a id="table-monitor-subscription"></a>`monitor_subscription`<br>[MON-05](capabilities/subscription.md) | 逻辑订阅 ID、版本 | `subscription_ref` 唯一。索引监控、事件类型、生效范围及暂停状态 | 路由范围、模板、受众约束、目标与授权依据。分离配置权和订阅权 |
| <a id="table-monitor-window"></a>`monitor_window`<br>[MON-01](capabilities/window.md) · [MON-02](capabilities/observation.md) | 逻辑监控、对象键、起止边界 | 同一窗口唯一正式负责版本。按下次检查、截止时刻和租约索引 | 负责版本、基期、应到来源、最新尝试、等待原因和下一次查证时间 |
| <a id="table-monitor-observation"></a>`monitor_observation`<br>[MON-02](capabilities/observation.md) · [MON-03](capabilities/detection.md) | 窗口键、责任版本、分支、输入修订 | 同一窗口、责任版本和分支内有效输入摘要唯一。按业务日和记录时间索引 | 快照、质量、计算、基线、`detection_ref`、规则服务登记的 `facts_ref`、判定及替代关系。历史重放单独标识 |
| <a id="table-monitor-dependency"></a>`monitor_dependency`<br>[MON-02](capabilities/observation.md) · [MON-03](capabilities/detection.md) · [MON-06](capabilities/corrections.md) | 依赖引用、观测引用、角色 | 按输入反查受影响窗口 | 角色区分当期、基期、滚动训练、政策及质量 |
| <a id="table-monitor-incident"></a>`monitor_incident`<br>[MON-04](capabilities/incident.md) | 稳定事故 ID | 对同一逻辑监控、对象、事故类型约束最多一个在途事故 | 当前修订号、阶段、首次和最近异常窗、连续计数、确认轮次、确认期限、接手人和提交时刻、静默区间与原因、关闭类型 |
| <a id="table-monitor-alert-revision"></a>`monitor_alert_revision`<br>[MON-04](capabilities/incident.md) · [MON-06](capabilities/corrections.md) | 事故 ID、修订号 | `alert_ref` 唯一。按观测、变更原因与业务时间查询 | 新旧状态、当前和峰值等级、触发依据、操作身份、必要的更正引用 |
| <a id="table-monitor-event"></a>`monitor_event`<br>[MON-04](capabilities/incident.md) · [MON-05](capabilities/subscription.md) · [MON-06](capabilities/corrections.md) | `event_id` | 事故修订、事件类型、提醒轮次唯一。索引事故和发布进度 | 不可变事件正文与修订顺序。与平台待投记录在同一可靠提交中产生 |
| <a id="table-monitor-route"></a>`monitor_route`<br>[MON-05](capabilities/subscription.md) | 生产方、事件 ID、逻辑订阅、动作、目标分项、用途 | 联合主键防重复，核验事件摘要。按事故、处理范围、交付意图和待处理原因查找 | 本次选中的订阅版本、抑制依据、交付关联。权威操作及回执仍归交付服务 |
| <a id="table-monitor-route-definition"></a>`monitor_route_definition`<br>[MON-05](capabilities/subscription.md) | 逻辑路由 ID、版本 | `route_ref` 唯一。类别 `monitoring.route` | 允许的动作、目标、模板、等级范围与去重键。由订阅引用 |
| <a id="table-monitor-detector"></a>`monitor_detector`<br>[MON-03](capabilities/detection.md) | 逻辑检测配置 ID、版本 | `detector_ref` 唯一。类别 `monitoring.detector`。按 `method_ref` 反查 | 分析方法版本 `method_ref`、参数、最少样本、比较方式和用途角色。方法版本被撤销时标记不可用 |
| <a id="table-monitor-detection-run"></a>`monitor_detection_run`<br>[MON-03](capabilities/detection.md) | `detection_ref` | 检测配置或方法、序列版本、对象和时间范围的规范化摘要唯一。按观测和对象查询 | 方法版本、输入序列、可用点数、状态、得分与参考带或候选分段、限制、证据和调用来源。只追加 |

### 写入顺序

1. **定义变更**分两段。本域维护内容状态 `DRAFT → IN_REVIEW → APPROVED`，CP01 维护生效状态 `ACTIVE → RETIRED`，受影响版本可在非终态撤销为 `REVOKED`。工具返回的 `release_state` 读自 CP01，本域不另存一份。创建工具只登记候选，经[管理接口](contracts/README.md#admin)授权激活时校验预期前版、首个生效窗口、负责人和预演证据。订阅单独审核。若切换时已有在途事故，先声明继续跟踪、交接或转人工的方案。
2. **窗口与观测**由平台 `ClaimTrigger` 领取调度工作。正式判定经规则服务的内部接口 `EvaluateBatch` 取得，它与 `rule.evaluate` 是同一用例，监控单向依赖规则。本域以窗口键登记责任版本。取数和分析在事务外完成，按租约和原输入修订提交。旧尝试晚到不得覆盖更新结果。原输入未变只重用既有观测，不累计次数。
3. **事故迁移**比较预期前一修订号，原子更新事故、追加修订、登记事件与待投记录。并发写失败后重读当前修订与有效窗口，不能把失败的开启改成第二个事故。
4. **订阅消费**按平台 `ConsumeEvent` 接收事件。登记去重结果和待办后才确认消费。等待审批、构建正文和对外提交均不持有事故事务。消费者中断时沿原事件和路由恢复。
5. **停用**确认变更权限、预期状态和生效点，把内联的交接安排登记为 `handoff_ref` 并随停用记录保存，停止新增正式任务与路由。缓存在途任务在提交和外发前重查。未发操作申请取消，已提交操作继续对账。事故交接或有依据地关闭，不能伪装恢复。恢复使用获准的新绑定，并登记停用期间的缺口。
