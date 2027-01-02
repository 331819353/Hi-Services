# 任务型 Skill 与工具边界

[文档首页](../README.md)　　[总体架构](../architecture/README.md) · [平台](../platform/README.md) · [服务](../services/README.md) · [专家组合](../agents/README.md) · [场景](../scenarios/README.md) · [建设计划](../roadmap/README.md)

**工程对应**　24 个包的版本和引用写法见 [Skill 登记表](#registry)。[方法包目录](../engineering/skills.md#layout)和[依赖清单](../engineering/skills.md#manifest)说明任务如何独立交付。[包与操作对照](../engineering/skills.md#catalog)区分表中明列的工具关系与建议补充的检查分支。

**修订依据**　本页已按 [v0.4 修订决议](../architecture/revision-v0.4.md)修订。工具分为 `autonomous` 与 `managed` 两种[执行模式](../agents/README.md#modes)，方法的前置与核验要求以 `manifest.yaml` 为唯一来源，质量门只在服务端消费入口强制。与决议冲突的表述以决议为准。

<a id="skills"></a>

## 24 个任务型 Skill 的业务契约

**24 个 Skill 是产品的通用方法**，由 [RDE](../roadmap/README.md#rde) 随产品核心维护，正文不含行业内容。行业细节通过语义、规则和模板的定义引用进入，企业的方法变体由现场交付工程师（FDE）在[企业领域包](../delivery/README.md#pack)中提供。表中带“示例”字样的内容取自示例领域包。按[目录评审](#skill-review)沿用现有名称。编号便于评审追踪，不是新的调用入口。各表列出典型可用分支，不能把同一行的工具全部设为每次必调。所有任务共用[平台的身份、质量、证据和状态管理](../platform/capabilities/authorization.md#gates)。

**编号与模式**　本页的 S01–S24 一律指 Skill。[门店缺货样本](../scenarios/stockout.yaml)的步骤号也用 S 开头，引用时写成“缺货步骤 S06”，两者不通用。工具分支里标注“经托管流程”的是 `managed` 工具，不向宿主的工具发现暴露，只能经 [`platform.submit_task`](../platform/contracts/README.md#platform-tools) 提交具名流程后由受信步骤调用。没有标注的分支在自主模式下可由获准宿主直接调用。只装 Skill 的宿主做到草稿为止。具体模式以各工具契约的 `mode` 字段为准。

### P0　从取数到可审核草稿

| 编号与 Skill | 接收与判断 | 工具分支 | 验收和停止条件 |
| --- | --- | --- | --- |
| <a id="S01"></a>S01 `metric-query` | 业务词、日期、角色、目标粒度和用途。先检查是否有可复用结果 | 未知口径用 [`semantic.search_metrics`](../services/semantic/contracts/README.md#search_metrics)，再用 [`semantic.get_metric_definition`](../services/semantic/contracts/README.md#get_metric_definition)、[`semantic.resolve_dimension`](../services/semantic/contracts/README.md#resolve_dimension)、[`semantic.generate_query`](../services/semantic/contracts/README.md#generate_query)、[`data.query`](../services/data/contracts/README.md#query)。已有引用可用 [`data.get_dataset`](../services/data/contracts/README.md#get_dataset) | 输出已检查的口径、快照、数据集和范围。缺少全局首次事件依据时拒绝用局部范围的首次事件代替（示例：不用区域首次支付代替全局首次支付） |
| <a id="S02"></a>S02 `dataset-preparation` | 输入版本、目标键、保留顺序与业务控制量。先判断目标是否已存在 | [`processing.transform`](../services/processing/contracts/README.md#transform)、[`processing.aggregate`](../services/processing/contracts/README.md#aggregate)。P1 需要时加 [`processing.join`](../services/processing/contracts/README.md#join) 或 [`processing.pivot`](../services/processing/contracts/README.md#pivot) | 交付派生版本及变换记录。关联复制度量值或意外丢失分母时停止 |
| <a id="S03"></a>S03 `metric-analysis` | 同口径可比期、单位、样本与基准。区分百分点和相对变化 | [`analytics.trend`](../services/analytics/contracts/README.md#trend) 及有效的 [`quality.validate_calculation`](../services/quality/contracts/README.md#validate_calculation) 记录 | 交付变化、限制和证据。基期为零时相对变化留空，缺分母时退回取数 |
| <a id="S04"></a>S04 `report-generation` | 通过检查的数值、证据、受众和用途。按阅读任务组织结论 | [`visualization.create_table`](../services/visualization/contracts/README.md#create_table)、[`visualization.create_chart`](../services/visualization/contracts/README.md#create_chart)、[`visualization.render_report`](../services/visualization/contracts/README.md#render_report)，P1 可用 [`visualization.create_dashboard`](../services/visualization/contracts/README.md#create_dashboard)。没有现成 `claims_ref` 时向 `render_report` 传内联 `claims` 登记论断 | 草稿明确数据截止时间、版本和限制。缺关键依据只给问题说明，禁止自动发布 |
| <a id="S05"></a>S05 `report-review` | 既有报告及证据。逐项识别事实、解释、假设和建议 | [`quality.validate_calculation`](../services/quality/contracts/README.md#validate_calculation)、[`quality.verify_evidence`](../services/quality/contracts/README.md#verify_evidence)，必要时回查原始定义 | 对应到原句和原版本出具审稿意见，指出因果表述缺失的证据（示例：“改版导致下降”）。改稿后重审 |

### P1　复盘、政策和持续运营

| 编号与 Skill | 接收与判断 | 工具分支 | 验收和停止条件 |
| --- | --- | --- | --- |
| <a id="S06"></a>S06 `rule-validation` | 两版政策、同版事实、场景、边界和例外 | [`rule.get`](../services/rule/contracts/README.md#get)、[`rule.validate`](../services/rule/contracts/README.md#validate)、[`rule.evaluate`](../services/rule/contracts/README.md#evaluate)，按需 [`rule.match`](../services/rule/contracts/README.md#match) | 出具命中项和翻转原因，未知单列。试算无权触发动作 |
| <a id="S07"></a>S07 `attribution-analysis` | 已验证变化、候选维度和分解关系。选能与总差额对齐的路径 | [`semantic.get_metric_relationship`](../services/semantic/contracts/README.md#get_metric_relationship)、[`analytics.attribution`](../services/analytics/contracts/README.md#attribution)，需背景时追加 [S12](#S12) | 核对贡献与残差，区分结构和组内变化。禁止把分解写成因果 |
| <a id="S08"></a>S08 `funnel-analysis` | 事件顺序、主体、转换时限、重入与去重策略 | [`analytics.funnel`](../services/analytics/contracts/README.md#funnel) | 输出逐步风险集合、完成和流失。只有不同人群的环节总数时停止顺序漏斗 |
| <a id="S09"></a>S09 `retention-analysis` | 入组定义、日历、回访事件、观察期和真实分母 | [`analytics.retention`](../services/analytics/contracts/README.md#retention) | 成熟同期群给留存矩阵，未成熟窗口留空。没有回访事件的成熟成员保留在分母 |
| <a id="S10"></a>S10 `relationship-analysis` | 变量类型、样本单位、偏差和可能的混杂 | [`analytics.correlation`](../services/analytics/contracts/README.md#correlation) 或 [`analytics.regression`](../services/analytics/contracts/README.md#regression) | 输出条件关联、模型诊断与范围。非独立样本和外推风险需说明，不把系数当政策增量 |
| <a id="S11"></a>S11 `experiment-evaluation` | 分流证据、随机化单位、预设主指标、分析时点与保护指标 | [`analytics.hypothesis_test`](../services/analytics/contracts/README.md#hypothesis_test) | 核实样本比例、区间、实际意义和限制。只有前后时间对比时不作随机实验结论 |
| <a id="S12"></a>S12 `knowledge-lookup` | 问题、业务时间、可见时间和授权范围 | [`knowledge.search`](../services/knowledge/contracts/README.md#search)、[`knowledge.retrieve_document`](../services/knowledge/contracts/README.md#retrieve_document)、[`knowledge.get_business_context`](../services/knowledge/contracts/README.md#get_business_context)、[`knowledge.get_event_history`](../services/knowledge/contracts/README.md#get_event_history) | 输出可定位原文和适用范围，冲突并列，无依据时说明未知 |
| <a id="S13"></a>S13 `metric-reconciliation` | 两份结果及其定义、归属期和快照。先排除不可比 | [`data.get_lineage`](../services/data/contracts/README.md#get_lineage)、[`quality.reconcile_metrics`](../services/quality/contracts/README.md#reconcile_metrics)，需要新核对表时加 [S02](#S02) | 定位首个差异步骤及受影响范围。不同窗口先解释口径，不能直接认定错账 |
| <a id="S14"></a>S14 `monitor-setup` | 已核准指标、适用规则、业务窗口、负责人和拟通知范围。订阅时核验授权 | [`monitoring.create_monitor`](../services/monitoring/contracts/README.md#create_monitor)、[`monitoring.subscribe_event`](../services/monitoring/contracts/README.md#subscribe_event)、[`monitoring.disable_monitor`](../services/monitoring/contracts/README.md#disable_monitor) 分别授权，三项都经托管流程。自主模式只交监控设计稿 | 交付配置版本、试演证据和停用方式。缺负责人或未批准时保留设计，不改配置 |
| <a id="S15"></a>S15 `alert-triage` | 告警修订、基准和数据状态。先区分缺数与业务异常 | [`monitoring.get_alerts`](../services/monitoring/contracts/README.md#get_alerts)、[`monitoring.get_metric_status`](../services/monitoring/contracts/README.md#get_metric_status)、[`monitoring.detect_anomaly`](../services/monitoring/contracts/README.md#detect_anomaly)，P2 可用 [`monitoring.detect_change_point`](../services/monitoring/contracts/README.md#detect_change_point) | 给出分流依据、责任人和调查记录。补数后在同一事故下追加修订，区分数据与经营恢复，另行核准更正通知 |
| <a id="S16"></a>S16 `report-delivery` | 已核准内容、接收范围、明确意图和有效授权 | 按目标选择 [`action.send_message`](../services/action/contracts/README.md#send_message) 或 [`action.publish_report`](../services/action/contracts/README.md#publish_report)，两项都经托管流程，交付意图与批准在流程内取得。用 [`action.get_task_status`](../services/action/contracts/README.md#get_task_status) 对账，这一项可自主调用 | 按目标记录回执与已证实的效果。未知暂停重试，受众改变需复审 |

### P2　研究、决策及反馈

| 编号与 Skill | 接收与判断 | 工具分支 | 验收和停止条件 |
| --- | --- | --- | --- |
| <a id="S17"></a>S17 `causal-evaluation` | 干预、估计对象、对照构造、识别假设与反例 | [`analytics.causal_inference`](../services/analytics/contracts/README.md#causal_inference) | 给出效应估计、敏感性与适用人群。缺有效对照时只描述观察差异 |
| <a id="S18"></a>S18 `demand-forecasting` | 时间序列、可用信息截止、预测时距和业务日历 | [`analytics.forecast`](../services/analytics/contracts/README.md#forecast) | 输出区间、朴素基线和滚动回测。预测结果不能单独决定资源投入的边际收益（示例：需求预测不决定广告预算） |
| <a id="S19"></a>S19 `user-segmentation` | 对象样本、允许使用的特征、时间窗、最小群体规模 | [`analytics.segment`](../services/analytics/contracts/README.md#segment) | 输出稳定性、群组特征和适用范围。探索标签不自动进入生产分层和触达名单 |
| <a id="S20"></a>S20 `text-analysis` | 授权语料、采样框、可见范围与脱敏规则 | [`analytics.text_topics`](../services/analytics/contracts/README.md#text_topics) | 输出主题、分母、核验样本和偏差，保护原文与小群体。反馈数不代表总体故障率 |
| <a id="S21"></a>S21 `scenario-analysis` | 基线、备选、响应关系与风险偏好 | [`decision.simulate`](../services/decision/contracts/README.md#simulate) 试算，按需 [`decision.evaluate_roi`](../services/decision/contracts/README.md#evaluate_roi)、[`decision.evaluate_risk`](../services/decision/contracts/README.md#evaluate_risk)、[`decision.compare_strategies`](../services/decision/contracts/README.md#compare_strategies) | 共同单位和成本边界下比较。假设不可比或情景失败时分开说明 |
| <a id="S22"></a>S22 `strategy-optimization` | 已批准目标、硬约束、预测、响应、决策粒度 | [`rule.evaluate`](../services/rule/contracts/README.md#evaluate)、[`decision.optimize`](../services/decision/contracts/README.md#optimize)，与 [S21](#S21) 迭代 | 输出 `search_ref`、可行方案与代价，缺约束或无解则停止，禁止自动放宽硬约束或直接执行。执行入口只接受业务选择登记的 `choice_ref` |
| <a id="S23"></a>S23 `outcome-review` | 决策、回执、实际实施事实和完整观察期。先查真实实施范围 | [`action.get_task_status`](../services/action/contracts/README.md#get_task_status) 和已核验实绩。同窗额度与实际按登记模板取数，单期汇总用 v2 的 `comparison=NONE`，跨期可比时才做比较。两种分支按需选 [`analytics.trend`](../services/analytics/contracts/README.md#trend)。有识别条件时加 [S11](#S11) 或 [S17](#S17)。获准后用 [`memory.track_outcome`](../services/memory/contracts/README.md#track_outcome) 登记成效，它按契约是 `autonomous` 写入，必带 `idempotency_key`。被复盘的执行动作本身和转入 [S24](#S24) 的案例登记经托管流程 | 区分推荐、配置、生效、实绩和增量。只有受理回执时等待对账 |
| <a id="S24"></a>S24 `case-curation` | 取得复用许可的分析记录、失败反例和修正依据 | [`memory.save_verified_case`](../services/memory/contracts/README.md#save_verified_case) 仅登记候选，团队审核后由独立权限调用 [`knowledge.publish_case`](../services/knowledge/contracts/README.md#publish_case)。两项都经托管流程。自主模式只整理候选稿 | 发布有来源、适用边界、期限和撤回方式的案例。个人偏好和待核实反馈不得发布 |

### 哪些能力保留为工具或平台检查

资源发现、文件读取、结构查看、实体消歧、策略读取、评分、办公格式导出、状态查询和只写本人范围的单项写入，可以在目标与参数明确时直接调用。保存共享数据集和全部对外动作属于 `managed` 工具，经托管流程执行。直接执行不等于降低风险。具体对应关系沿用[原目录的 18 个候选去向](#skill-review)。

| 示例请求 | 入口 | 防止误选 |
| --- | --- | --- |
| “看看客户表有哪些字段” | [`data.search_tables`](../services/data/contracts/README.md#search_tables)、[`data.get_schema`](../services/data/contracts/README.md#get_schema) | 无须生成指标、读取客户行或新建分析任务 |
| “发布已审批的周报到指定空间” | 目标、版本和受众完全确定时提交具名交付流程，由托管步骤执行 [`action.publish_report`](../services/action/contracts/README.md#publish_report) | 需要判断版本、受众变化或处理交付异常时启用 [S16](#S16) |
| “把上一次结果改成 PPT” | [`visualization.export`](../services/visualization/contracts/README.md#export) | 先确认源版本和下载权限。增删结论要复核，新发给别人要走审批 |
| “判断这个人是否能领券” | 明确事实和场景时 [`rule.evaluate`](../services/rule/contracts/README.md#evaluate) | 多政策验证才使用 [S06](#S06)，获准资格不能替代实际发券授权 |
| “把这次纠正记下来” | [`memory.record_feedback`](../services/memory/contracts/README.md#record_feedback) | 反馈保留原结论、出处和适用范围，需要成为团队案例时才进入 [S24](#S24) |

<a id="registry"></a>

## Skill 登记表

下表是 CP01 登记的 24 个 Skill 包，登记类别为 [`platform.skill`](../platform/capabilities/registry.md#kinds)。24 个包全部归属**产品核心**，是行业无关的通用方法。`demand-forecasting` 指对任意时间序列的预测，`user-segmentation` 指对任意分析对象的分群，两个机器名沿用旧称，不限于需求和用户。企业 Skill 由 FDE 在企业领域包中登记，类别同为 `platform.skill`，只能引用已有工具，且不得放宽所派生通用 Skill 的前置与停止条件。场景、专家模板和具名流程里的 `skill_refs` 都要能在这里解析。未在此登记的标识不能通过场景校验，也不能写入流程或模板。

| 编号 | 机器名 | `package_version` | 引用写法 | 阶段 | 所需工具主版本范围 | 登记类别 |
| --- | --- | --- | --- | --- | --- | --- |
| [S01](#S01) | `metric-query` | `1.0.0` | `metric-query@1` | P0 | `semantic.search_metrics`、`semantic.get_metric_definition`、`semantic.resolve_dimension`、`semantic.generate_query`、`data.query`、`data.get_dataset`、`quality.check_readiness`、`quality.validate_dataset` 均为 1 | `platform.skill` |
| [S02](#S02) | `dataset-preparation` | `1.0.0` | `dataset-preparation@1` | P0 | `processing.transform`、`processing.aggregate` 为 1。新结果按需 `quality.validate_dataset` 为 1。P1 分支的 `processing.join`、`processing.pivot` 为 1 | `platform.skill` |
| [S03](#S03) | `metric-analysis` | `1.1.0` | `metric-analysis@1` | P0 | `analytics.trend` 1–2，日比率用 1，月金额用 2，后者属 P1。`quality.validate_calculation` 为 1 | `platform.skill` |
| [S04](#S04) | `report-generation` | `1.0.0` | `report-generation@1` | P0 | `visualization.create_table`、`visualization.create_chart`、`visualization.render_report` 为 1。P1 分支的 `visualization.create_dashboard` 为 1 | `platform.skill` |
| [S05](#S05) | `report-review` | `1.0.0` | `report-review@1` | P0 | `quality.validate_calculation`、`quality.verify_evidence` 为 1 | `platform.skill` |
| [S06](#S06) | `rule-validation` | `1.0.0` | `rule-validation@1` | P1 | `rule.get`、`rule.validate`、`rule.evaluate`、`rule.match` 为 1 | `platform.skill` |
| [S07](#S07) | `attribution-analysis` | `1.0.0` | `attribution-analysis@1` | P1 | `semantic.get_metric_relationship`、`analytics.attribution`、`quality.validate_calculation` 为 1 | `platform.skill` |
| [S08](#S08) | `funnel-analysis` | `1.0.0` | `funnel-analysis@1` | P1 | `analytics.funnel` 为 1 | `platform.skill` |
| [S09](#S09) | `retention-analysis` | `1.0.0` | `retention-analysis@1` | P1 | `analytics.retention` 为 1 | `platform.skill` |
| [S10](#S10) | `relationship-analysis` | `1.0.0` | `relationship-analysis@1` | P1 | `analytics.correlation`、`analytics.regression` 为 1 | `platform.skill` |
| [S11](#S11) | `experiment-evaluation` | `1.0.0` | `experiment-evaluation@1` | P1 | `analytics.hypothesis_test` 为 1 | `platform.skill` |
| [S12](#S12) | `knowledge-lookup` | `1.0.0` | `knowledge-lookup@1` | P1 | `knowledge.search`、`knowledge.retrieve_document`、`knowledge.get_business_context`、`knowledge.get_event_history` 为 1 | `platform.skill` |
| [S13](#S13) | `metric-reconciliation` | `1.0.0` | `metric-reconciliation@1` | P1 | `data.get_lineage`、`quality.reconcile_metrics` 为 1 | `platform.skill` |
| [S14](#S14) | `monitor-setup` | `1.0.0` | `monitor-setup@1` | P1 | `monitoring.create_monitor`、`monitoring.subscribe_event`、`monitoring.disable_monitor` 为 1，都经托管流程 | `platform.skill` |
| [S15](#S15) | `alert-triage` | `1.0.0` | `alert-triage@1` | P1 | `monitoring.get_alerts`、`monitoring.get_metric_status`、`monitoring.detect_anomaly` 为 1。P2 分支的 `monitoring.detect_change_point` 为 1 | `platform.skill` |
| [S16](#S16) | `report-delivery` | `1.0.0` | `report-delivery@1` | P1 | `action.send_message`、`action.publish_report` 为 1，经托管流程。`action.get_task_status` 为 1 | `platform.skill` |
| [S17](#S17) | `causal-evaluation` | `1.0.0` | `causal-evaluation@1` | P2 | `analytics.causal_inference` 为 1 | `platform.skill` |
| [S18](#S18) | `demand-forecasting` | `1.0.0` | `demand-forecasting@1` | P2 | `analytics.forecast` 为 1 | `platform.skill` |
| [S19](#S19) | `user-segmentation` | `1.0.0` | `user-segmentation@1` | P2 | `analytics.segment` 为 1 | `platform.skill` |
| [S20](#S20) | `text-analysis` | `1.0.0` | `text-analysis@1` | P2 | `analytics.text_topics` 为 1 | `platform.skill` |
| [S21](#S21) | `scenario-analysis` | `1.0.0` | `scenario-analysis@1` | P2 | `decision.simulate`、`decision.evaluate_roi`、`decision.evaluate_risk`、`decision.compare_strategies` 为 1 | `platform.skill` |
| [S22](#S22) | `strategy-optimization` | `1.0.0` | `strategy-optimization@1` | P2 | `rule.evaluate`、`decision.optimize` 为 1。候选表核验用 `quality.validate_dataset`、`quality.validate_calculation` 为 1 | `platform.skill` |
| [S23](#S23) | `outcome-review` | `1.0.0` | `outcome-review@1` | P2 | `action.get_task_status`、`quality.validate_calculation`、`memory.track_outcome` 为 1。`analytics.trend` 1–2 | `platform.skill` |
| [S24](#S24) | `case-curation` | `1.0.0` | `case-curation@1` | P2 | `memory.save_verified_case`、`knowledge.publish_case` 为 1，都经托管流程 | `platform.skill` |

**版本从哪里来**　`package_version` 的唯一位置是各包 `manifest.yaml`，本表只是它的登记投影，规则见[版本与发布](../engineering/skills.md#release)。初版统一为 `1.0.0`。S03 因加入月金额分支已到 `1.1.0`，见[依赖清单](../engineering/skills.md#manifest)。工具范围取自[包与操作对照](../engineering/skills.md#catalog)，含按需请求的核验分支，阶段以首次计划交付为准。

**两种引用写法**

| 写法 | 例子 | 用在哪里 | 含义 |
| --- | --- | --- | --- |
| 主版本引用 `机器名@主版本` | `metric-query@1` | 场景的 `skill_refs`、[专家模板登记](../agents/README.md#templates)、[具名流程登记表](../engineering/workflow.md#registry)、[追踪表](../roadmap/traceability.md#workflows) | 主版本取自 `package_version` 的第一段。表示“该主版本下当前生效的那一个包版本” |
| 精确引用 `机器名@包版本` | `metric-analysis@1.1.0` | 已发布的 `workflow.yaml`、流程片段节点的 `skill_ref`、发布清单和反向索引 | 发布时冻结的包版本，不随新版本漂移 |

**`@1` 怎样解析到包版本**

1. 调用方不解析。`platform.skill` 不是工具入参，不经 `platform.list_refs` 向模型暴露。
2. CP01 的 `ResolveRelease` 按环境、用途和业务时点查[生效绑定](../platform/capabilities/registry.md#registry)，在主版本 1 下取唯一 `ACTIVE` 且对该用途获准的包版本。例如 `metric-analysis@1` 现在解析到 `1.1.0`。
3. 同一主版本同一作用域只有一个生效版本，不按“取最大号”猜。没有唯一生效版本就不绑定，任务不开放。
4. 运行开始时把解析结果写入 `release_ref` 并锁定。在途运行不随升级换版。
5. 流程与模板发布时，编译器把主版本引用解析成精确引用写进发布清单。PATCH 和 MINOR 升级后重新解析并回放，引用写法不变。MAJOR 升级发布 `@2`，引用方逐个改写并迁移。

<a id="portable"></a>

## Skill 的最小交付单元

建议按可单独评测的业务任务组织 Skill。简单 Skill 可只维护 `SKILL.md` 和评测用例。有复杂公式、模板或长篇背景时，再按需加载对应资源。

**跨宿主交付**　通用 Skill 的方法正文、获准参考材料、任务反例和版本依赖由 RDE 统一维护，企业 Skill 由 FDE 在企业领域包中维护。发布清单用任务名、修订号、内容摘要、许可范围、必需与可选的标准操作及兼容主版本定位一个包。外部团队可单独领取有分发许可的包，无须取得平台内部账户凭据或某个 Agent 的工作区。

- 正文引用领域操作的标准名称和业务对象，文件使用包内相对路径。厂商的配置键、工具前缀、会话号、模型、绝对路径、私有凭据与宿主插件放在包外。脚本是可选辅助材料，执行须另获许可。
- 宿主能读 `SKILL.md` 时直接装载，只有文本指令时交付保留前提、分支及停止条件的版本。仅支持工具调用时可按[接入能力](../agents/host-integration.md#paths)选择单项调用或托管流程。
- 工具依赖表达执行条件，授权由服务端判定。外部复用方法并换用自有实现时，按同一组输入和反例验证。已分发的方法本身不提供运行授权，也不能代替平台质量凭据。

```text
skills/metric-analysis/
├── SKILL.md                       适用问题、步骤与停止条件
├── manifest.yaml                  分支、操作版本及交接要求
├── references/metric-comparison.md 长篇方法和边界
├── templates/comparison.md        交付样式
├── scripts/                       可选、经审核的本地辅助
├── evals/                         分支选择、数字和反例
└── CHANGELOG.md                   版本、兼容和迁移说明
```

目录布局与[工程设计](../engineering/skills.md#layout)一致，以工程设计为准。简单 Skill 进入治理目录时也要补齐 `manifest.yaml` 与 `CHANGELOG.md`。`SKILL.md` 的正文样稿只维护一份，见[一个能跨宿主阅读的正文](../engineering/skills.md#layout)，本页不再另写一份。

- **版本只写一处**　包版本写在 `manifest.yaml` 的 `package_version`。`SKILL.md` 页首只有 `name` 与 `description`，发布清单引用 `package_version` 并记录内容摘要，不另设第二个版本号。
- **方法只有一个来源**　`manifest.yaml` 是方法前置条件与核验要求的来源。流程片段的 `requires` 由它生成并校验，`workflow.yaml` 用 `skill_refs` 列出所依赖的 Skill 及版本，专家模板的失败处理只能收紧。见[依赖清单](../engineering/skills.md#manifest)。
- **宿主怎样读**　宿主适配器解析依赖，实际访问由受信入口和服务端控制。正文里“缺少有效记录时调用质量工具”是请求检查，结论由质量服务签发，强制在服务端消费入口完成。

**发布与兼容性**

- 每个 Skill 指定负责人、技术维护人、适用场景、必需和可选工具、可见范围、评测集及支持的工具契约版本。注册前检查依赖能否解析，缺少必需工具时不开放对应任务。
- 运行开始时锁定本次适用的任务范围、Skill、工具契约、指标和规则版本。使用专家模板时另锁定模板版本。新增可选字段需要通过旧消费者兼容测试。删除字段、改变单位或更改默认口径应发布新版本，保留旧版回放能力或记录迁移限制。
- 每次发布保留变更记录与回滚版本。回滚后对未完成任务逐个判断能否安全续跑。已经生效的外部操作按目标系统的补偿流程处理。
- Skill 升级时，沿 `workflow.yaml` 的 `skill_refs` 和模板登记的 `skill_refs` 反查受影响的流程与模板，重新生成 `requires` 并回放，见[版本与发布](../engineering/skills.md#release)。

<a id="skill-review"></a>

## 逐项评审 59 个候选 Skill

**保留独立入口的标准是能验收一项完整任务。** 以下三个阶段的“候选来源”列覆盖 41 个旧名称。其中 13 个保留为独立任务，另 28 个按共同交付物整合为 11 个任务，合计 24 个。其余 18 个转为直接调用或公共检查，见[未独立发布的候选](#retired)。旧名称仅用于对照，不再额外注册入口。

点击任务编号查看[当前工具分支与停止条件](#skills)。下表只维护整合原因和历史名称，阶段以首次计划交付为准。例如样本准备在 P0 只规划清洗与聚合，P1 再增加多表关联与透视。P2 的变化点检测也只扩展既有告警调查流程。某个工具出现在多个任务中时，由同一个服务维护实现。

### P0 基础分析

| 正式任务 | v0.1 候选来源 | 整合依据和交付边界 |
| --- | --- | --- |
| **按口径取数** [S01](#S01) | `metric-resolution`<br>`metric-query-planning`<br>`safe-query` | 确认指标歧义、粒度和时区，决定能否复用现有数据。交付口径与数据集，未到齐时返回缺项。 |
| **准备分析样本** [S02](#S02) | `dataset-preparation`<br>`metric-aggregation`<br>`dataset-joining`<br>`table-reshaping` | 确认每行代表什么，安排先聚合还是先关联，复核留存人数或金额。输出派生表与血缘。 |
| **指标变化分析** [S03](#S03) | `metric-analysis` | 选可比基期，处理零分母和跨期口径变化。输出变化量、单位与解释边界。 |
| **生成报告草稿** [S04](#S04) | `report-generation`<br>`result-presentation`<br>`dashboard-design` | 按受众选重点、图表或看板，标清数据截止时间和证据。缺少依据时生成诊断说明。 |
| **独立审稿** [S05](#S05) | `calculation-review`<br>`evidence-review` | 从已有报告反查口径、计算和引文，识别数值正确但推断过强的表述。交付逐项复核意见。 |

### P1 业务专家

| 正式任务 | v0.1 候选来源 | 整合依据和交付边界 |
| --- | --- | --- |
| **验证政策变更** [S06](#S06) | `rule-validation` | 选择边界和冲突样本，对比新旧政策并解释影响范围。只作试算。 |
| **贡献分解** [S07](#S07) | `attribution-analysis`<br>`metric-decomposition` | 选择可加的拆解路径，核对残差，区分贡献、同期事件和待验证原因。 补充背景时通过 [S12](#S12) 查询 [`knowledge.get_event_history`](../services/knowledge/contracts/README.md#get_event_history)。 |
| **漏斗诊断** [S08](#S08) | `funnel-analysis` | 确定事件顺序、重入和转化窗口，验证流失发生在哪个步骤。 |
| **留存分析** [S09](#S09) | `retention-analysis` | 定义同期群和成熟观察窗，保留未回访成员，说明哪些同期群可比较。 |
| **关联研究** [S10](#S10) | `relationship-analysis` | 根据变量类型、混杂因素和诊断结果选择方法，交付关联强度与局限。 |
| **随机实验评估** [S11](#S11) | `experiment-evaluation` | 检查分流、样本比例、观察期和检验时点，判断效应及不确定性。前提失败时停止推断。 |
| **业务背景核查** [S12](#S12) | `knowledge-lookup`<br>`business-context`<br>`case-retrieval` | 对齐事件与指标时间，核查资料时效、来源冲突和案例适用范围，交付带引用的回答。 |
| **差异对账** [S13](#S13) | `metric-reconciliation`<br>`lineage-tracing` | 先对齐归属期和口径，再追溯首个出现差异的环节。交付差额、证据和复核结果。 |
| **监控配置** [S14](#S14) | `monitor-setup` | 确定水位、频率、抑制和恢复条件，演练迟到与重复事件。配置变更须单独授权，经托管流程执行。 |
| **告警调查** [S15](#S15) | `alert-triage`<br>`anomaly-detection`<br>`change-point-analysis` | 区分缺数、瞬时波动与持续变化，选择补数、业务调查或恢复路径。 |
| **报告交付** [S16](#S16) | `report-delivery`<br>`delivery-verification` | 核对获批受众与内容，按交付意图选渠道。发送与发布经托管流程。回执未知时先对账，交付送达或待处理状态。 |

### P2 决策与反馈

| 正式任务 | v0.1 候选来源 | 整合依据和交付边界 |
| --- | --- | --- |
| **因果评估** [S17](#S17) | `causal-evaluation` | 论证对照构造与识别假设，检查敏感性。条件不足时降低结论强度。 |
| **时间序列预测** [S18](#S18) | `demand-forecasting` | 选择预测时距、基线和滚动回测区间，说明误差与适用范围。 |
| **对象分群** [S19](#S19) | `user-segmentation` | 选特征、检查稳定性和可解释性。未经确认的分群只作为探索结果。 |
| **文本分析** [S20](#S20) | `text-analysis` | 抽样核验主题与代表性，披露脱敏和选择偏差。 |
| **情景比较** [S21](#S21) | `scenario-analysis`<br>`strategy-comparison` | 以共同基线设置情景，统一成本、收益和风险口径，解释排序对假设的敏感性。 |
| **策略优化** [S22](#S22) | `strategy-optimization` | 区分硬约束和偏好，复核可行性。无解时返回冲突约束并停止。 |
| **措施复盘** [S23](#S23) | `outcome-review` | 先确认执行回执和观察期，区分预测、实绩和可归因增量。同窗实绩用趋势工具 v2 的单期汇总取得，跨期可比时才做两期比较。 |
| **案例整理与发布** [S24](#S24) | `case-curation`<br>`case-publication` | 核验事实、脱敏、确定可复用范围，先交付候选。团队审核通过后由获权步骤发布。登记候选与发布都经托管流程。 |

<a id="retired"></a>

## 不单独发布的 18 个候选

| 处理 | v0.1 候选来源 | 处理依据 | 保留的工具 |
| --- | --- | --- | --- |
| 直调 | `data-discovery`<br>`dataset-inspection`<br>`file-ingestion`<br>`entity-resolution` | 查找表、核对已有数据、读登记文件、解析实体。若多个定义冲突，再由取数流程澄清。 | [`data.list_sources`](../services/data/contracts/README.md#list_sources)<br>[`data.search_tables`](../services/data/contracts/README.md#search_tables)<br>[`data.get_schema`](../services/data/contracts/README.md#get_schema)<br>[`data.get_dataset`](../services/data/contracts/README.md#get_dataset)<br>[`data.read_file`](../services/data/contracts/README.md#read_file)<br>[`semantic.resolve_entity`](../services/semantic/contracts/README.md#resolve_entity) |
| 直调 | `rule-explanation`<br>`rule-evaluation`<br>`business-scoring` | 读取政策、对既定事实求值或按固定评分卡计算。变更影响评估交给 `rule-validation`。 | [`rule.get`](../services/rule/contracts/README.md#get)<br>[`rule.match`](../services/rule/contracts/README.md#match)<br>[`rule.evaluate`](../services/rule/contracts/README.md#evaluate)<br>[`rule.calculate_score`](../services/rule/contracts/README.md#calculate_score) |
| 直调 | `dataset-materialization`<br>`sandbox-computation`<br>`office-export` | 保存指定数据集、按已审核代码变换、按指定格式导出。三个操作各自鉴权，普通取数模板默认不开放。保存共享数据集经托管流程。 | [`processing.create_dataset`](../services/processing/contracts/README.md#create_dataset)<br>[`processing.run_python`](../services/processing/contracts/README.md#run_python)<br>[`visualization.export`](../services/visualization/contracts/README.md#export) |
| 直调 | `task-handoff`<br>`document-update`<br>`workflow-execution` | 目标和参数明确后创建任务、更新文档或启动获批的外部流程。四项都是 `execute`，经托管流程调用。审批、幂等和对账由服务端执行。`action.trigger_workflow` 的目标用 `target_workflow_ref` 表示，与平台具名流程的 `workflow_ref` 分开。 | [`action.create_ticket`](../services/action/contracts/README.md#create_ticket)<br>[`action.create_task`](../services/action/contracts/README.md#create_task)<br>[`action.update_document`](../services/action/contracts/README.md#update_document)<br>[`action.trigger_workflow`](../services/action/contracts/README.md#trigger_workflow) |
| 直调 | `context-retention`<br>`context-recall`<br>`feedback-collection` | 按授权保存或读取上下文、记录修正。只写调用者本人范围，必带 `idempotency_key`。长期经验是否可共享交给 `case-curation`。 | [`memory.save_context`](../services/memory/contracts/README.md#save_context)<br>[`memory.retrieve_context`](../services/memory/contracts/README.md#retrieve_context)<br>[`memory.get_analysis_history`](../services/memory/contracts/README.md#get_analysis_history)<br>[`memory.get_user_preference`](../services/memory/contracts/README.md#get_user_preference)<br>[`memory.record_feedback`](../services/memory/contracts/README.md#record_feedback) |
| 共用检查 | `data-readiness`<br>`dataset-validation` | 检查源数据是否到齐，再校验结构和粒度。上游缺数时阻断后续正式结论。 | [`quality.check_readiness`](../services/quality/contracts/README.md#check_readiness)<br>[`quality.validate_dataset`](../services/quality/contracts/README.md#validate_dataset) |

16 个候选直接使用工具，2 个转为公共检查。“直接调用”仍要通过接入鉴权、服务校验和审计，其中的 `managed` 工具只在托管流程内调用。代码运行只在获批的专用模板中开放。公共检查的三个动作分开。请求检查在自主模式下由 Agent 按 Skill 发起，在托管模式下由编排器发起。结论只由质量服务签发，有效记录可复用。强制只在消费入口由服务端经 CP02 的 `CheckUse` 完成。普通分析任务无需再发现和加载一份只转述检查参数的 Skill。

**复用检查的条件**　当授权范围、用途、输入快照、目标版本、检查项和规则版本均一致，且检查结果仍在有效期内时，可复用已有 `quality_ref`。重新加工、变更口径或刷新数据后，重新执行受影响的检查。仅核对过数值不能替代对新报告正文的证据核验。

<a id="tool-review"></a>

## 逐项评审 83 个 MCP 工具

原目录中没有同名重复工具。按操作目标、输入输出、权限、成本及失败处理审查，建议保留 69 个独立契约，将另外 14 个工具按 7 组归并。[工具版本追踪表](../roadmap/traceability.md)收录调整后的全部 76 个领域工具。目录规模统一表述为 76 个领域工具、77 组领域契约，另有 5 个平台工具。平台工具的契约在[平台目录](../platform/contracts/README.md#platform-tools)，不计入本节的评审。下表列出所有变动，其余 69 个名称、服务归属与阶段不变。

| 阶段 | v0.1 的两个入口 | 建议入口 | 合并条件与调用方改动 |
| --- | --- | --- | --- |
| P0 | `processing.clean`<br>[`processing.transform`](../services/processing/contracts/README.md#transform) | [`processing.transform`](../services/processing/contracts/README.md#transform) | 同一个输入数据集、同一类派生结果。通过有类型的 `steps` 声明清洗、类型转换和缺失处理，保留逐步行数与异常。关联、聚合和任意代码不放入步骤列表。 |
| P0 | `quality.check_freshness`<br>`quality.check_completeness` | [`quality.check_readiness`](../services/quality/contracts/README.md#check_readiness) | 针对同一快照检查时效和分区覆盖，分别返回预期、实际、状态与证据。平台规定必检项，缺一项不得判为通过。 |
| P1 | `visualization.export_excel`<br>`visualization.export_ppt` | [`visualization.export`](../services/visualization/contracts/README.md#export) | 都将已有产物导出为受控文件。`format` 限定为 `xlsx` 或 `pptx`，按格式校验模板与内容，保留下载权限检查。发送文件另行授权。 |
| P1 | [`knowledge.search`](../services/knowledge/contracts/README.md#search)<br>`knowledge.search_cases` | [`knowledge.search`](../services/knowledge/contracts/README.md#search) | 在同一检索索引中按 `kind` 过滤普通资料、已审核案例或方法。先按主体和用途过滤，不能通过切换类型扩大可见范围。 |
| P1 | [`knowledge.retrieve_document`](../services/knowledge/contracts/README.md#retrieve_document)<br>`knowledge.get_methodology` | [`knowledge.retrieve_document`](../services/knowledge/contracts/README.md#retrieve_document) | 方法论按版本化文档读取，返回来源、原文与适用条件。只有问题描述时先检索取得引用。若未来需要执行方法，交由对应分析工具。 |
| P1 | `quality.check_consistency`<br>[`quality.reconcile_metrics`](../services/quality/contracts/README.md#reconcile_metrics) | [`quality.reconcile_metrics`](../services/quality/contracts/README.md#reconcile_metrics) | 原两项都面向同口径跨源比较。共享容差和对齐逻辑，`detail` 选择摘要或差异分区，明细权限另校验。单数据集的键与结构检查保留在 [`quality.validate_dataset`](../services/quality/contracts/README.md#validate_dataset)。 |
| P2 | `decision.what_if`<br>[`decision.simulate`](../services/decision/contracts/README.md#simulate) | [`decision.simulate`](../services/decision/contracts/README.md#simulate) | 用非空 `scenarios` 数组表达单个或多个情景，每项独立返回结果或失败原因。限制情景数量和总成本，固定模型与基线，单情景结果应与同一批次中该项一致。 |

**以下相似工具保留独立契约。**

| 看似相近的工具 | 分开的原因 |
| --- | --- |
| [`semantic.generate_query`](../services/semantic/contracts/README.md#generate_query) 与 [`data.query`](../services/data/contracts/README.md#query) | 生成计划可以只查看定义和预估范围，真正读取数据要重新鉴权并消耗查询预算。 |
| [`processing.transform`](../services/processing/contracts/README.md#transform)、[`processing.join`](../services/processing/contracts/README.md#join) 与 [`processing.run_python`](../services/processing/contracts/README.md#run_python) | 单表清洗、多表关联和隔离代码执行的输入约束、资源风险和授权不同。 |
| [`quality.check_readiness`](../services/quality/contracts/README.md#check_readiness)、[`quality.validate_dataset`](../services/quality/contracts/README.md#validate_dataset) 与 [`quality.validate_calculation`](../services/quality/contracts/README.md#validate_calculation) | 检查源快照、派生表和最终计算分别发生在不同时间，失败后重做的步骤也不同。 |
| [`rule.match`](../services/rule/contracts/README.md#match) 与 [`rule.evaluate`](../services/rule/contracts/README.md#evaluate) | 前者供政策人员核对候选命中，后者处理例外和优先级。普通调用方可直接取得最终判定，无需先调候选匹配。 |
| [`analytics.retention`](../services/analytics/contracts/README.md#retention) 与 [`analytics.hypothesis_test`](../services/analytics/contracts/README.md#hypothesis_test) | 留存矩阵用于描述同期群，实验检验需要随机化单元和检验设计。相同的比例不代表相同的证据。 |
| [`action.create_ticket`](../services/action/contracts/README.md#create_ticket) 与 [`action.create_task`](../services/action/contracts/README.md#create_task) | 以对接不同系统、审批和回执为前提保留。若试点证实只差对象类型且处理完全相同，再合成一个受限参数。 |
| [`action.send_message`](../services/action/contracts/README.md#send_message)、[`action.publish_report`](../services/action/contracts/README.md#publish_report) 与 [`action.get_task_status`](../services/action/contracts/README.md#get_task_status) | 消息和共享报告的受众、撤回能力可能不同。回执查询必须能在不授予外发权限时独立使用。 |

**落地与回退**　合并以同一权限边界、相容的返回结构、相同副作用和可控资源消耗为前提。若某种格式、资料类型或批处理需要单独授权、独立失败恢复或不同的执行时限，就保留分开的工具。避免用一个接受任意 `operation` 的通用入口代替领域契约。

先盘点宿主模板和已发布调用方。仍在设计期的接口直接采用新名。若有旧调用方，依次增加参数适配、回放历史样本、更新权限清单和模板、观察旧名使用情况，再按版本退役。兼容别名不和新名同时向同一 Agent 展示。对外写入使用隔离目标验证，禁止为了比对结果重复发送。
