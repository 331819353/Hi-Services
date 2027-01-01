# Service 工程架构详细设计

[文档首页](../README.md) · [工程总览](README.md) · [服务目录](../services/README.md#services) · [统一契约](contracts.md) · [控制端口](control.md#ports) · [业务边界](../architecture/README.md#data-boundaries)

**设计范围**　服务团队维护本域的应用层用例、业务规则、状态和迁移。一个领域可以独立测试、打包和发布。应用决定如何加载它。以下以语义、数据、分析三个服务说明“6 月华东新客支付为什么少了 70 元”，并把相同分层应用到所有领域。

> **v0.4 修订**　本篇已按[v0.4 修订决议](../architecture/revision-v0.4.md)同步对象主责（[O1–O14](../architecture/revision-v0.4.md#owners)）、质量结论的只读接口（[C2](../architecture/revision-v0.4.md#control)）、拆分形态（[E6](../architecture/revision-v0.4.md#engineering)）、租户（[P5](../architecture/revision-v0.4.md#protocol)）和存储所有权（[E7](../architecture/revision-v0.4.md#engineering)）。

[领域位置](#layout) · [分层](#layers) · [逐模块检查](#handoffs) · [月报基准](#month) · [语义](#semantic) · [数据](#data) · [跨域登记](#registration) · [分析](#analytics) · [调用矩阵](#calls) · [退款核账](#finance) · [恢复](#recovery) · [部署形态](#deployment) · [写入权移交](#split) · [存储](#storage) · [验收](#acceptance)

<a id="layout"></a>

## 包边界和 72 个能力的位置

路径规则为 `services/<domain>/src/hi_<domain>/domain/<capability>/`。例如 `analytics` 在 `services/analytics/` 构建 `hi-analytics`，在 Python 中导入 `hi_analytics`。表内每个子目录都链接到已有的模块规格。目录可先用同名文件实现。每个服务的 `pyproject.toml`、`migrations/`、`tests/{unit,contract,integration}/` 和变更记录由本域维护。

| 领域与包后缀 | 六个能力的位置，依次为 01–06 | 名称 / 契约 | 与 Control 的交接 |
| --- | --- | --- | --- |
| [语义](../services/semantic/README.md)<br>`semantic` | [`definitions`](../services/semantic/capabilities/definition-registry.md) · [`terms`](../services/semantic/capabilities/term-resolution.md) · [`inference`](../services/semantic/capabilities/inference.md)<br>[`measures`](../services/semantic/capabilities/measure-planning.md) · [`mappings`](../services/semantic/capabilities/mapping.md) · [`plans`](../services/semantic/capabilities/logical-plan.md) | 6 / 6 | CP01 登记核准版本，CP02 限用途。首付月判定仍归语义 |
| [数据](../services/data/README.md)<br>`data` | [`catalog`](../services/data/capabilities/catalog.md) · [`planning`](../services/data/capabilities/query-planner.md) · [`execution`](../services/data/capabilities/query-executor.md)<br>[`files`](../services/data/capabilities/file-reader.md) · [`datasets`](../services/data/capabilities/dataset.md) · [`lineage`](../services/data/capabilities/lineage.md) | 7 / 7 | CP05 预留扫描，CP06 索引依赖。索引端无权直接读文件 |
| [数据加工](../services/processing/README.md)<br>`processing` | [`plan_validation`](../services/processing/capabilities/plan-validation.md) · [`transform`](../services/processing/capabilities/transform.md) · [`join`](../services/processing/capabilities/join.md)<br>[`aggregate`](../services/processing/capabilities/aggregate.md) · [`result_registration`](../services/processing/capabilities/result-registration.md) · [`sandbox`](../services/processing/capabilities/sandbox.md) | 6 / 6 | CP03 安排步骤，CP06 记真实依赖。加工逻辑在服务内 |
| [分析](../services/analytics/README.md)<br>`analytics` | [`methods`](../services/analytics/capabilities/method-registry.md) · [`samples`](../services/analytics/capabilities/sample-binding.md) · [`descriptive`](../services/analytics/capabilities/descriptive.md)<br>[`inference`](../services/analytics/capabilities/inference.md) · [`models`](../services/analytics/capabilities/model-execution.md) · [`evidence`](../services/analytics/capabilities/evidence.md) | 11 / 12 | CP01 按分支选版，CP08 测基准。分析方法负责计算，质量按独立依据复算 |
| [展示](../services/visualization/README.md)<br>`visualization` | [`template_registry`](../services/visualization/capabilities/template-registry.md) · [`evidence_binding`](../services/visualization/capabilities/evidence-binding.md) · [`components`](../services/visualization/capabilities/components.md)<br>[`composition`](../services/visualization/capabilities/composition.md) · [`export`](../services/visualization/capabilities/export.md) · [`artifact_access`](../services/visualization/capabilities/artifact-access.md) | 5 / 5 | CP02 核受众，CP06 关联精确版本。草稿不能自动外发 |
| [质量](../services/quality/README.md)<br>`quality` | [`requirements`](../services/quality/capabilities/requirements.md) · [`readiness`](../services/quality/capabilities/readiness.md) · [`dataset_validation`](../services/quality/capabilities/dataset-validation.md)<br>[`reconciliation`](../services/quality/capabilities/reconciliation.md) · [`evidence_review`](../services/quality/capabilities/evidence-review.md) · [`validity`](../services/quality/capabilities/validity.md) | 5 / 5 | CP02 只核对使用，CP08 评候选。不能互借通过结论 |
| [规则](../services/rule/README.md)<br>`rule` | [`compiler`](../services/rule/capabilities/compiler.md) · [`version_selection`](../services/rule/capabilities/version-selection.md) · [`fact_binding`](../services/rule/capabilities/fact-binding.md)<br>[`evaluation`](../services/rule/capabilities/evaluation.md) · [`scoring`](../services/rule/capabilities/scoring.md) · [`replay`](../services/rule/capabilities/replay.md) | 5 / 5 | CP01 绑规则版，CP02 管操作资格。警戒命中不等于可发 |
| [监控](../services/monitoring/README.md)<br>`monitoring` | [`window`](../services/monitoring/capabilities/window.md) · [`observation`](../services/monitoring/capabilities/observation.md) · [`detection`](../services/monitoring/capabilities/detection.md)<br>[`incident`](../services/monitoring/capabilities/incident.md) · [`subscription`](../services/monitoring/capabilities/subscription.md) · [`corrections`](../services/monitoring/capabilities/corrections.md) | 7 / 7 | CP04 可靠转交，CP07 观察运行。订阅暂停要阻止新通知 |
| [交付与执行](../services/action/README.md)<br>`action` | [`target_registry`](../services/action/capabilities/target-registry.md) · [`command_validation`](../services/action/capabilities/command-validation.md) · [`operation_ledger`](../services/action/capabilities/operation-ledger.md)<br>[`dispatch`](../services/action/capabilities/dispatch.md) · [`reconciliation`](../services/action/capabilities/reconciliation.md) · [`remediation`](../services/action/capabilities/remediation.md) | 7 / 7 | CP02 核批准，CP03 追踪进度。未知结果查原操作 |
| [知识](../services/knowledge/README.md)<br>`knowledge` | [`source_sync`](../services/knowledge/capabilities/source-sync.md) · [`indexing`](../services/knowledge/capabilities/indexing.md) · [`retrieval`](../services/knowledge/capabilities/retrieval.md)<br>[`citations`](../services/knowledge/capabilities/citations.md) · [`timeline`](../services/knowledge/capabilities/timeline.md) · [`publication`](../services/knowledge/capabilities/publication.md) | 5 / 5 | CP06 传播撤销，CP02 限可见。文档内容不能下达动作 |
| [决策](../services/decision/README.md)<br>`decision` | [`problem`](../services/decision/capabilities/problem.md) · [`constraints`](../services/decision/capabilities/constraints.md) · [`simulation`](../services/decision/capabilities/simulation.md)<br>[`optimization`](../services/decision/capabilities/optimization.md) · [`assessment`](../services/decision/capabilities/assessment.md) · [`decision_record`](../services/decision/capabilities/decision-record.md) | 5 / 5 | CP05 限计算，CP07 记过程。业务金额需另批 |
| [记忆与反馈](../services/memory/README.md)<br>`memory` | [`retention`](../services/memory/capabilities/retention.md) · [`context`](../services/memory/capabilities/context.md) · [`recall`](../services/memory/capabilities/recall.md)<br>[`feedback`](../services/memory/capabilities/feedback.md) · [`outcome`](../services/memory/capabilities/outcome.md) · [`case_governance`](../services/memory/capabilities/case-governance.md) | 7 / 7 | MEM-01 核保留，CP06 追踪撤回，CP08 另验评测许可 |

按[主责字段](../roadmap/traceability.md)统计，47 个业务模块负责至少一组公开操作，另 25 个在服务内部或协作端口参与。总计 76 个领域工具、77 组领域契约，另有 5 个平台工具归平台目录，不属于任何领域包。工具数量不决定包、进程或表的数量。只有通过准入的分支才开放给相应客户端。

<a id="layers"></a>

## 分层与依赖注入

判断代码应放在哪一层时，先问换了 Web 框架、数据库或远端连接方式，这段业务判断是否还应成立？若答案是肯定的，优先放进领域模型或应用层用例。

```text
执行方向   入站适配 → public → application → domain
                               └→ ports → 已注入的 adapters → 外部依赖
源代码     public → application → domain
                      └→ ports ← adapters
组装       apps 在启动时加载工厂，选择实现并注入。domain 不回头找 apps
```

| 位置 | 需要放什么 | 以“比较月支付总额”为例 |
| --- | --- | --- |
| `apps/` | 程序入口、协议路由、配置、组装、生命周期 | HTTP 验证请求，找出所选版本，建立可信调用上下文 |
| `public/` | 本域给其他模块的正式入口。公开操作与服务专用接口分开授权 | `trend` v2 转为月比较命令。验证契约和调用资格，不写公式 |
| `application/` | 一项业务用例的步骤、权限与质量检查、事务、恢复点 | 选方法、固定样本、调用计算、登记结果与依赖 |
| `domain/` | 本域概念、单位、前提、不可违反的规则与纯计算 | 检查日历和币种，算 330 − 400。基期为零时相对变化无定义 |
| `ports/` | 使用方需要的抽象接口，用业务输入与返回值表达能力 | 样本读取、质量确认、分析记录存储。接口不传 ORM 或 HTTP 对象 |
| `adapters/` | 实现上述接口，转换外部协议、数据格式和错误 | 受控读取客户端、PostgreSQL 存储、计算工作池适配 |

**端口的归属**　分析用例定义自己要读哪些样本。数据服务拥有如何合法交付的契约。中间适配器做转换。两边可共用版本化的交换结构，各自保留内部模型。

**避免空层**　查指标定义只走一个查询用例和目录读取端口。已有清楚的函数边界就可以测试，无需为每个字段都建一组控制器、工厂和存储类别。

独立安装时只允许声明过的协议包和驱动。用内存替身测领域公式，用契约样例测 `public/`，以受控数据库、计算和客户身份验证 `adapters/`。最后从 `apps/api/` 和 `apps/service-host/` 运行同一批本地及远程用例。锁定策略见[应用锁文件](README.md#stack)。

<a id="handoffs"></a>

## 72 个领域模块的调用路径与拒绝条件

[包路径](#layout)决定代码所有者。下表把每个模块放到一条可验收的业务路径中。点击模块可核对原边界，点击操作可查对应主版本、阶段和验收。操作名省略同组服务前缀。**内部协作**表示没有主责的公开操作，既包括包内函数，也包括按需开放的受信服务端口。拆分时按消费方和授权区划分，禁止自动生成 25 个新工具。

**如何读依赖**　能力文档中的“协作模块”同时包含上游、下游、发布期校验和异步通知。只有当前用例必须同步读取的依赖才注入请求路径。两边互相引用不能据此互相导入。控制层的公共核验、资源与审计见[八个控制包的调用限制](control.md#scopes)。

<details>
<summary>semantic · 语义定义 → 双分支逻辑计划</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [SEMANTIC-01 定义目录与发布](../services/semantic/capabilities/definition-registry.md#boundary) | [`get_metric_definition@1`](../roadmap/traceability.md#semantic.get_metric_definition-v1) | 语义维护定义包及内容状态 `DRAFT`、`IN_REVIEW`、`APPROVED`。CP01 拥有生效状态并绑定被准入的精确修订，工具返回的生效状态读自 CP01 | 在历史业务日补发修订，原可知截止仍解析旧包。缺任一依赖则不向计划器交付 |
| [SEMANTIC-02 术语检索与角色解析](../services/semantic/capabilities/term-resolution.md#boundary) | [`search_metrics@1`](../roadmap/traceability.md#semantic.search_metrics-v1)<br>[`resolve_dimension@1`](../roadmap/traceability.md#semantic.resolve_dimension-v1)<br>[`resolve_entity@1`](../roadmap/traceability.md#semantic.resolve_entity-v1) | 术语解析只给可见的角色和成员，歧义交回需求方 | 把“华东”从收货地换成注册地，旧解析不能复用。分组字段不能当成员码 |
| [SEMANTIC-03 关系与时点推导](../services/semantic/capabilities/inference.md#boundary) | 内部协作 | 定义有效区间，数据域按可知截止和事件时点实测命中，留 `PathProof` | 同一支付命中两条有效身份边时停止。不得把多条候选传给 SQL 任取一条 |
| [SEMANTIC-04 粒度与度量分解](../services/semantic/capabilities/measure-planning.md#boundary) | [`get_metric_relationship@1`](../roadmap/traceability.md#semantic.get_metric_relationship-v1) | 度量计划规定分母、可加性与分解关系，分析选择适用方法。分解关系补充返回 `path_ref`，供 `analytics.attribution` 使用 | C5 跨渠道，渠道人数不可合计。关系的 `target_refs` 不能当分解路径 |
| [SEMANTIC-05 映射匹配](../services/semantic/capabilities/mapping.md#boundary) | 内部协作 | 映射单向引用 DATA-01 的 `asset_ref`，给 DATA-02 等价候选。数据资产不内嵌 `mapping_ref`，从资产反查映射经 CP06 索引 | 汇总表总额相同但丢失去重键或首付月，拒绝该候选。不得靠补写元数据通过 |
| [SEMANTIC-06 逻辑计划与解释](../services/semantic/capabilities/logical-plan.md#boundary) | [`generate_query@1`](../roadmap/traceability.md#semantic.generate_query-v1) | 语义保存 `logical_plan_ref`、共同范围及其与 `query_ref` 的关联，不保存计划状态。`query_ref` 由 DATA-02 签发并保存，`generate_query` 只转交 | 第二支规划超时先按原逻辑计划查绑定。找不到同组证明时禁止拼表 |

</details>

<details>
<summary>data · 数据访问 → 可重读的版本</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [DATA-01 来源与资产目录](../services/data/capabilities/catalog.md#boundary) | [`list_sources@1`](../roadmap/traceability.md#data.list_sources-v1)<br>[`search_tables@1`](../roadmap/traceability.md#data.search_tables-v1)<br>[`get_schema@1`](../roadmap/traceability.md#data.get_schema-v1) | 分开登记物理对象代次与用途绑定，按可发现范围给语义提供结构 | 同名表重建，原授权不能跟随表名转移。发现后另验读取权 |
| [DATA-02 物理规划与编译](../services/data/capabilities/query-planner.md#boundary) | 内部协作 | 签发并保存 `query_ref`，吊销和到期只在数据侧。将获准计划编译到后端，固定来源、预算和版本条件。登记取数模板 `query_template_ref`。订阅 `semantic.definition.changed`，使相关计划失效 | 退款出现在原支付前，必须能保留异常键。使异常消失的下推方案不得签发 |
| [DATA-03 读取执行与快照](../services/data/capabilities/query-executor.md#boundary) | [`query@1`](../roadmap/traceability.md#data.query-v1) | 提交后端作业并存实读快照、页清单与游标，CP05 按实耗结算 | 页数满足预估但缺源端结束凭证，保留暂存。失联查原作业 |
| [DATA-04 文件读取与受限探查](../services/data/capabilities/file-reader.md#boundary) | [`read_file@1`](../roadmap/traceability.md#data.read_file-v1) | 受限解析器按文件版本和解析配置生成读取凭证 | 区分文本前导零和数字显示格式。截断预览禁止进入完整性计算 |
| [DATA-05 数据集登记与生命周期](../services/data/capabilities/dataset.md#boundary) | [`get_dataset@1`](../roadmap/traceability.md#data.get_dataset-v1) | 数据集版本的唯一登记方。登记后为 `REGISTERING`，生产方清单提交后才进入 `READY`，异常登记进 `QUARANTINED`。租约和回收统一裁决，质量另签检查 | 到期关新读，旧租约按撤权及到期规则处理。迟到的清理指令不得删除新代次 |
| [DATA-06 血缘与影响查找](../services/data/capabilities/lineage.md#boundary) | [`get_lineage@1`](../roadmap/traceability.md#data.get_lineage-v1) | 只维护数据域内的来源、字段和快照依赖，并作为生产方向 CP06 提供。跨域血缘的唯一索引是 CP06，`get_lineage` 读取该索引。访问记录归 CP07 | 更正被过滤记录时按新旧范围反查。无匹配也要保存读取范围 |

</details>

<details>
<summary>processing · 加工定义 → 变换 → 受限登记</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [PROCESSING-01 样本契约与计划校验](../services/processing/capabilities/plan-validation.md#boundary) | 内部协作 | 加工入口绑定输入角色、样本契约与检查点，交 DATA-02/03 执行 | 缺一侧应有键集或对应时点，停止关联。禁止让执行器猜缺失值 |
| [PROCESSING-02 单表转换与去重](../services/processing/capabilities/transform.md#boundary) | [`transform@1`](../roadmap/traceability.md#processing.transform-v1) | 变换器按顺序给每条记录保留去向及原因 | 重投同键异值先隔离，核对排除、折叠与剩余数。不能先筛掉冲突 |
| [PROCESSING-03 关系匹配](../services/processing/capabilities/join.md#boundary) | [`join@1`](../roadmap/traceability.md#processing.join-v1) | 关联模块声明保留侧和基数，数据服务执行物理连接 | 多笔退款先按原支付键归并，核对未匹配与放大倍数。保留零退款支付 |
| [PROCESSING-04 聚合与透视](../services/processing/capabilities/aggregate.md#boundary) | [`aggregate@1`](../roadmap/traceability.md#processing.aggregate-v1)<br>[`pivot@1`](../roadmap/traceability.md#processing.pivot-v1) | 聚合或透视固定可加性和列映射，交付计算控制量 | 缺一格明细与整组无人要分开，反查原键验证透视，不能统一填零 |
| [PROCESSING-05 控制量、提交与保存](../services/processing/capabilities/result-registration.md#boundary) | [`create_dataset@1`](../roadmap/traceability.md#processing.create_dataset-v1) | 加工拥有变换计划和运行记录，变换回执与显式保存分账。DATA-05 才能签发数据集版本。提交后由加工向 CP06 登记依赖边 | 保存回执丢失按原 `idempotency_key` 查。更改期限是新意图，不可改写母本 |
| [PROCESSING-06 受控代码转换](../services/processing/capabilities/sandbox.md#boundary) | [`run_python@1`](../roadmap/traceability.md#processing.run_python-v1) | 隔离执行器只交暂存与环境摘要，独立进程复算后再登记 | 执行中撤销包许可时阻止采纳。脚本拿不到目录写权限或新委托 |

</details>

<details>
<summary>analytics · 方法 → 样本 → 结果证据</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [ANA-01 方法目录](../services/analytics/capabilities/method-registry.md#boundary) | 内部协作 | 按契约版本、口径和用途解析 `MethodSpec`。统计方法版本只在这里登记，监控的检测方法引用它。接受内联 `study` 并登记 `study_ref` | 日比率结果未直接返回方法时要有受信绑定。缺精确版本不得复核 |
| [ANA-02 绑定与检查](../services/analytics/capabilities/sample-binding.md#boundary) | 内部协作 | 绑定统计单位、窗口、样本角色和逐项核验证据 | 同为 8/100 但店品重复或错组时拒绝旧凭据。新宽表交加工 |
| [ANA-03 描述与路径计算](../services/analytics/capabilities/descriptive.md#boundary) | [`trend@1`](../roadmap/traceability.md#analytics.trend-v1)<br>[`trend@2`](../roadmap/traceability.md#analytics.trend-v2)<br>[`attribution@1`](../roadmap/traceability.md#analytics.attribution-v1)<br>[`funnel@1`](../roadmap/traceability.md#analytics.funnel-v1)<br>[`retention@1`](../roadmap/traceability.md#analytics.retention-v1) | 比较、分解、漏斗、留存各自从 `SamplePlan` 计算 | 多订单不能串成一次成功。不同分解分别核回同一差额 |
| [ANA-04 估计与推断](../services/analytics/capabilities/inference.md#boundary) | [`correlation@1`](../roadmap/traceability.md#analytics.correlation-v1)<br>[`regression@1`](../roadmap/traceability.md#analytics.regression-v1)<br>[`hypothesis_test@1`](../roadmap/traceability.md#analytics.hypothesis_test-v1)<br>[`causal_inference@1`](../roadmap/traceability.md#analytics.causal_inference-v1) | 按研究设计估计效应和区间，保留识别限制 | 处理组与对照组调换后须重算方向。相关结果不升级为干预效果 |
| [ANA-05 模型执行](../services/analytics/capabilities/model-execution.md#boundary) | [`forecast@1`](../roadmap/traceability.md#analytics.forecast-v1)<br>[`segment@1`](../roadmap/traceability.md#analytics.segment-v1)<br>[`text_topics@1`](../roadmap/traceability.md#analytics.text_topics-v1) | 冻结模型、可见特征与回测原点，分别产出预测和验证明细 | 用后来修正值替代预测时特征应被拒绝。缺验证明细不得报完整成功 |
| [ANA-06 结果与证据](../services/analytics/capabilities/evidence.md#boundary) | 内部协作 | 以 `recordAnalysis` 提交结果清单，DATA-05 管理跨域明细 | 第二个输出登记失败，第一份不可单独对外。新执行代次不得混用旧槽位 |

</details>

<details>
<summary>visualization · 组件与论断 → 冻结成品</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [VIS-01 模板目录](../services/visualization/capabilities/template-registry.md#boundary) | 内部协作 | 模板解析按输出媒介、用途和受众选择版本 | 基期分子为零与分母为零分开显示。无法表达无定义值时换获准模板或停止 |
| [VIS-02 内容绑定](../services/visualization/capabilities/evidence-binding.md#boundary) | 内部协作 | 内容绑定核实位置、字段角色、来源版本与单位 | 表格换序后重算位置映射。旧位置有数字也不能自动沿用原引用 |
| [VIS-03 图表与表格](../services/visualization/capabilities/components.md#boundary) | [`create_chart@1`](../roadmap/traceability.md#visualization.create_chart-v1)<br>[`create_table@1`](../roadmap/traceability.md#visualization.create_table-v1) | 组件生成按原业务键和系列键固定排序、总计来源 | 同键两值先拒绝，禁止图表后台直接覆盖或重算非可加总计 |
| [VIS-04 内容组合](../services/visualization/capabilities/composition.md#boundary) | [`render_report@1`](../roadmap/traceability.md#visualization.render_report-v1)<br>[`create_dashboard@1`](../roadmap/traceability.md#visualization.create_dashboard-v1) | 组合器仅在获准任务内使用待核组件，消息正文另走 `renderBody`。`render_report` 接受内联 `claims`，核验后登记论断集并返回 `claims_ref` 与 `claim_manifest_ref` | 报告与正文分别冻结。附件通过后改一句正文仍要按新清单复核 |
| [VIS-05 文件适配与检查](../services/visualization/capabilities/export.md#boundary) | [`export@1`](../roadmap/traceability.md#visualization.export-v1) | 格式适配与成品检查覆盖真实字节、原值与显示 | 分转元多乘一次或导出丢失单位，阻断该文件。源报告的审核不覆盖新文件 |
| [VIS-06 产物与访问](../services/visualization/capabilities/artifact-access.md#boundary) | 内部协作 | 冻结、受控读取与失效处置均经产物入口，交付另查批准 | 旧链接在撤权后失效。已送达副本转逐目标处置，不能只删索引 |

</details>

<details>
<summary>quality · 检查事实 → 可核查的使用依据</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [QUALITY-01 检查集选择](../services/quality/capabilities/requirements.md#boundary) | 内部协作 | 按对象、用途和风险合并强制要求，返回检查计划 | 新增受众要求时只复用覆盖该范围的检查，禁止由调用方下调阈值 |
| [QUALITY-02 来源就绪](../services/quality/capabilities/readiness.md#boundary) | [`check_readiness@1`](../roadmap/traceability.md#quality.check_readiness-v1) | 对实际快照核对水位、清单、分区及闭合证据 | 支付快照 41 水位合格仍缺一组，不能交付。通知补数后复查 42 |
| [QUALITY-03 结构、键和覆盖](../services/quality/capabilities/dataset-validation.md#boundary) | [`validate_dataset@1`](../roadmap/traceability.md#quality.validate_dataset-v1) | 核对真实键、角色、单位和独立控制量 | 门店样本行数未变但一键替另一键时要列缺键和重键。来源通过不能替代此项 |
| [QUALITY-04 独立复算与对账](../services/quality/capabilities/reconciliation.md#boundary) | [`validate_calculation@1`](../roadmap/traceability.md#quality.validate_calculation-v1)<br>[`reconcile_metrics@1`](../roadmap/traceability.md#quality.reconcile_metrics-v1) | 复算精确分析或数据集，保留独立基准与可验证范围 | 只给自己输出的合计不能证明来源。金额差符号颠倒应在入稿前被拦截 |
| [QUALITY-05 成品证据与受众](../services/quality/capabilities/evidence-review.md#boundary) | [`verify_evidence@1`](../roadmap/traceability.md#quality.verify_evidence-v1) | 冻结后复核每处主张、组件、渠道呈现与实际受众 | 同一内容换群或消息被裁剪，旧复核不足。通知交付方停发 |
| [QUALITY-06 判定、适用性与撤销](../services/quality/capabilities/validity.md#boundary) | 内部协作 | 只签发或失效检查事实，并提供只读内部接口 `GetAttestation`。CP02 的 `CheckUse` 在消费入口读取它并核对用途和例外。质量服务不调用 `CheckUse` | 撤销先于索引同步到达，旧 PASS 不得复活。补检应另留版本 |

</details>

<details>
<summary>rule · 政策定义 → 正式判定</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [RUL-01 政策编译与静态检查](../services/rule/capabilities/compiler.md#boundary) | 内部协作 | 编译器冻结条款顺序、事实类型与运算符版本 | 重排覆盖条款令后项不可达，候选不能沿用原评测 |
| [RUL-02 版本解析](../services/rule/capabilities/version-selection.md#boundary) | [`get@1`](../roadmap/traceability.md#rule.get-v1) | 按政策、时点、适用范围和用途选中唯一版本 | 回放时不得取当前默认政策。多个同优先级匹配无法消歧就停止 |
| [RUL-03 事实核验与绑定](../services/rule/capabilities/fact-binding.md#boundary) | 内部协作 | 事实绑定核实主体、区间和来源范围，保留缺项。接受内联 `fact_bindings`，登记事实包并返回 `facts_ref` | 没有领券记录但查询只覆盖一个渠道时，不能判定全域未领取 |
| [RUL-04 条款求值与裁决](../services/rule/capabilities/evaluation.md#boundary) | [`match@1`](../roadmap/traceability.md#rule.match-v1)<br>[`evaluate@1`](../roadmap/traceability.md#rule.evaluate-v1) | 匹配给出轨迹，正式求值另留裁决、模式与证据。公开工具 `rule.evaluate` 与内部接口 `EvaluateBatch` 是同一用例的两个投影。规则不回调监控 | 可能推翻结论的例外事实未知时不能确认符合，也不能自动批准 |
| [RUL-05 评分与约束交付](../services/rule/capabilities/scoring.md#boundary) | [`calculate_score@1`](../roadmap/traceability.md#rule.calculate_score-v1) | 按原精度输出分项，并产出约束集 `constraint_set_ref`。决策端只把它投影为求解器形式，不另建约束 | 页面四舍五入跨过阈值仍按原值计算。评分不生成执行意图 |
| [RUL-06 试算、回放与差异报告](../services/rule/capabilities/replay.md#boundary) | [`validate@1`](../roadmap/traceability.md#rule.validate-v1) | 试算和回放使用隔离样本，结果交审核与差异分析 | 对照样本缺一侧，拒绝完整差异矩阵。试算禁止进入正式外发 |

</details>

<details>
<summary>monitoring · 业务窗口 → 事故与订阅</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [MON-01 定义与窗口](../services/monitoring/capabilities/window.md#boundary) | [`create_monitor@1`](../roadmap/traceability.md#monitoring.create_monitor-v1)<br>[`disable_monitor@1`](../roadmap/traceability.md#monitoring.disable_monitor-v1) | 业务日历与对象范围产生监控窗口，CP04 管计划触发 | 换班次日历后先查重叠和空档，同一业务窗不因调度换版重复判定 |
| [MON-02 观测与完整性](../services/monitoring/capabilities/observation.md#boundary) | [`get_metric_status@1`](../roadmap/traceability.md#monitoring.get_metric_status-v1) | 观测器绑定快照、质量与窗口，区分来源缺失和经营结果 | 截止时尚未补数，状态只报数据问题，不能用后来观测改写当时答复 |
| [MON-03 检测与分级](../services/monitoring/capabilities/detection.md#boundary) | [`detect_anomaly@1`](../roadmap/traceability.md#monitoring.detect_anomaly-v1)<br>[`detect_change_point@1`](../roadmap/traceability.md#monitoring.detect_change_point-v1) | 检测器只保存方法引用和检测运行记录，统计方法版本归分析的方法目录。分级经 `EvaluateBatch` 单向调用规则，检测结果作为事实包内容进入 | 百分点改比率，平方损失和惩罚都除以 10,000。仅换残差会漏报 |
| [MON-04 事故与恢复](../services/monitoring/capabilities/incident.md#boundary) | [`get_alerts@1`](../roadmap/traceability.md#monitoring.get_alerts-v1) | 事故流按前一修订推进，保留值班人接手证据 | P11 只关闭来源事故。旧修订的升级通知不得覆盖已接手状态 |
| [MON-05 订阅与路由](../services/monitoring/capabilities/subscription.md#boundary) | [`subscribe_event@1`](../roadmap/traceability.md#monitoring.subscribe_event-v1) | 匹配订阅生成派发候选，ACT-02 重核交付意图 | 同号异文隔离。停订后到达的旧候选不得靠旧授权发送 |
| [MON-06 补数与更正](../services/monitoring/capabilities/corrections.md#boundary) | 内部协作 | 更正器按受影响窗口重算并比较事故代次 | 重算期间事故已更新，先重读后裁决。更正已发消息另建操作 |

</details>

<details>
<summary>knowledge · 可见原文 → 引用与团队发布</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [KNOW-01 来源同步](../services/knowledge/capabilities/source-sync.md#boundary) | 内部协作 | 来源同步单独跟踪内容进度与权限修订 | 内容队列积压时收紧权限仍要立即生效，不能继续命中旧缓存 |
| [KNOW-02 内容解析与索引](../services/knowledge/capabilities/indexing.md#boundary) | 内部协作 | 按原文和权限版本隔离构建索引批次 | 必需检索通道未齐不切换，旧版已撤权则停止对应读取 |
| [KNOW-03 可见候选检索](../services/knowledge/capabilities/retrieval.md#boundary) | [`search@1`](../roadmap/traceability.md#knowledge.search-v1) | 只检索获准候选，附覆盖与截断说明 | 返回零条不能直接推断没有改版。缺原文或覆盖证明需保留限制 |
| [KNOW-04 引用解析](../services/knowledge/capabilities/citations.md#boundary) | [`retrieve_document@1`](../roadmap/traceability.md#knowledge.retrieve_document-v1) | 定位器复核精确原文、选择器与整次引用额度 | 原文被替换或多次切片累计超限，不得返回可拼接的新片段 |
| [KNOW-05 事实与事件](../services/knowledge/capabilities/timeline.md#boundary) | [`get_business_context@1`](../roadmap/traceability.md#knowledge.get_business_context-v1)<br>[`get_event_history@1`](../roadmap/traceability.md#knowledge.get_event_history-v1) | 按可知时点先解析修订，再判业务时间 | 后补的发布记录不进入原时点答复。计划日期不能证明当时已上线 |
| [KNOW-06 案例发布与撤回](../services/knowledge/capabilities/publication.md#boundary) | [`publish_case@1`](../roadmap/traceability.md#knowledge.publish_case-v1) | 以候选摘要、受众、有效期和发布批准登记团队知识。知识单向依赖记忆，按候选引用读取。订阅 `memory.case.withdrawn` 并回报处理进度 | 候选撤回时查索引、在途发布和副本，不能让迟到完成事件重新上架 |

</details>

<details>
<summary>decision · 经营约束 → 候选与复核</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [DEC-01 问题登记和绑定](../services/decision/capabilities/problem.md#boundary) | 内部协作 | 经授权绑定问题模板和台账版本，CP05 只管计算资源。接受内联 `problem`，登记问题版本并返回 `problem_ref` | 若既有占用不能原子替换，不可将占用额加回可用余额 |
| [DEC-02 约束与判定](../services/decision/capabilities/constraints.md#boundary) | 内部协作 | 把规则服务产出的 `constraint_set_ref` 投影为求解器形式，不另建约束。按候选构造事实，正式执行重取规则裁决 | 账户版本变化时试算仍可存档，旧判定禁止用于新目标 |
| [DEC-03 情景计算](../services/decision/capabilities/simulation.md#boundary) | [`simulate@1`](../roadmap/traceability.md#decision.simulate-v1) | 对固定候选与环境逐项模拟，保留情景与原请求键的对应 | 数值相同可复用计算，仍要能逐项解释，不漏回一个请求 |
| [DEC-04 候选生成与优化](../services/decision/capabilities/optimization.md#boundary) | [`optimize@1`](../roadmap/traceability.md#decision.optimize-v1) | 求解器记录搜索域、排除依据和最优性证明，返回 `search_ref` | 只遍历候选子集或提前耗尽预算，不能承诺全局最优 |
| [DEC-05 财务、风险与比较](../services/decision/capabilities/assessment.md#boundary) | [`evaluate_roi@1`](../roadmap/traceability.md#decision.evaluate_roi-v1)<br>[`evaluate_risk@1`](../roadmap/traceability.md#decision.evaluate_risk-v1)<br>[`compare_strategies@1`](../roadmap/traceability.md#decision.compare_strategies-v1) | 财务、风险和比较核同一问题下的对照与口径。`compare_strategies` 返回 `decision_ref`，表示建议。承压余量只在 `evaluate_risk` 计算一次 | 多项风险同时发生按样本并集计。缺共同对照不输出确定排名 |
| [DEC-06 方案登记与复核](../services/decision/capabilities/decision-record.md#boundary) | 内部协作 | 方案登记保存前版、获选项、核验与限制。业务选择登记为 `choice_ref`，执行入口只接受它，执行仍需新意图 | 两次选案竞争只接受一个预期前版。推荐完成不能记为已生效 |

</details>

<details>
<summary>action · 交付意图 → 真实外部效果</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [ACT-01 目标能力目录](../services/action/capabilities/target-registry.md#boundary) | 内部协作 | 按渠道和成功目标解析目标能力，隔离适配器凭证 | 目标只能证实接收却要求送达，不启用该承诺。链接内容也要可核查 |
| [ACT-02 意图与授权核验](../services/action/capabilities/command-validation.md#boundary) | 内部协作 | 登记和保存交付意图 `intent_ref`，受信步骤经内部接口 `RegisterIntent` 提交，编排器只是提交方。核对冻结内容、目标、受众和批准，CP02 提供准入依据 | 受众版本或内容摘要变化，旧命令停止在登记或临发复核前 |
| [ACT-03 操作登记与并发](../services/action/capabilities/operation-ledger.md#boundary) | 内部协作 | 双键登记命令，确认唯一占用后另行原子登记操作、分项及待发项 | 同一业务换技术键拒绝，换宿主同键要重验读取权。批准占用回复丢失不能二次消费 |
| [ACT-04 目标提交](../services/action/capabilities/dispatch.md#boundary) | [`send_message@1`](../roadmap/traceability.md#action.send_message-v1)<br>[`publish_report@1`](../roadmap/traceability.md#action.publish_report-v1)<br>[`create_ticket@1`](../roadmap/traceability.md#action.create_ticket-v1)<br>[`create_task@1`](../roadmap/traceability.md#action.create_task-v1)<br>[`update_document@1`](../roadmap/traceability.md#action.update_document-v1)<br>[`trigger_workflow@1`](../roadmap/traceability.md#action.trigger_workflow-v1) | 六个工具都是 `managed`，只由托管流程中的受信步骤调用。同一执行权下向目标条件提交，保存尝试和原生回执。涉及选案的入口只接受 `choice_ref` | 双渠道整组变更不能拆成两次提交。超时按原键查实 |
| [ACT-05 回执与对账](../services/action/capabilities/reconciliation.md#boundary) | [`get_task_status@1`](../roadmap/traceability.md#action.get_task_status-v1) | 按原操作和目标核实回调与轮询，分别更新分项与总状态 | P24 只证实受理。P25 确认送达后才完成，不能推断已读 |
| [ACT-06 撤权与补救](../services/action/capabilities/remediation.md#boundary) | 内部协作 | 按纠错版本和目标登记冻结、查证与补救建议 | 撤权不抹去既有外部事实。补发或反向动作须有独立授权和意图 |

</details>

<details>
<summary>memory · 许可 → 复盘、反馈和候选</summary>

| 主责模块 | 本域操作 | 交接点 | 拆开部署后要验证什么 |
| --- | --- | --- | --- |
| [MEM-01 留存与复用许可](../services/memory/capabilities/retention.md#boundary) | 内部协作 | 按字段、用途和来源计算保留与复用范围 | 可查看不代表可留存。多个来源取最早适用截止，缺许可不落长期记忆 |
| [MEM-02 摘要与显式偏好](../services/memory/capabilities/context.md#boundary) | [`save_context@1`](../roadmap/traceability.md#memory.save_context-v1) | 按字段版本保存经许可的偏好或摘要，保留预期前版 | 客户端重试先查原请求。并发更新不能覆盖另一字段 |
| [MEM-03 召回与历史索引](../services/memory/capabilities/recall.md#boundary) | [`retrieve_context@1`](../roadmap/traceability.md#memory.retrieve_context-v1)<br>[`get_analysis_history@1`](../roadmap/traceability.md#memory.get_analysis_history-v1)<br>[`get_user_preference@1`](../roadmap/traceability.md#memory.get_user_preference-v1) | 历史召回同时核对当时可知与当前可见范围 | 翻页间撤权必须重新过滤，旧游标不得恢复敏感记录 |
| [MEM-04 反馈与处置](../services/memory/capabilities/feedback.md#boundary) | [`record_feedback@1`](../roadmap/traceability.md#memory.record_feedback-v1) | 登记反馈并分派给原责任域，通知另走交付意图 | 多人指出同一数字时可合并核查，各自反馈独立追踪。不得直接修改权威结论 |
| [MEM-05 措施复盘](../services/memory/capabilities/outcome.md#boundary) | [`track_outcome@1`](../roadmap/traceability.md#memory.track_outcome-v1) | 按操作、实际生效范围和观察期登记复盘 | 归属新客不能直接减模型增量当误差。未成熟结果保留限制 |
| [MEM-06 候选与撤回](../services/memory/capabilities/case-governance.md#boundary) | [`save_verified_case@1`](../roadmap/traceability.md#memory.save_verified_case-v1) | 审核脱敏候选与复用许可。发布由 KNOW-06 另行决定，记忆不调用知识。撤回发事件 `memory.case.withdrawn`，知识、展示和 CP08 订阅并回报 | 已保存的候选尚不可全员检索。撤回逐订阅方收回执，不以发出事件结案 |

</details>

<a id="month"></a>

## 月报的两种粒度与两个独立答案

澄川零售为虚构案例。比较 2026 年 5 月与 6 月两个完整自然月。企业内部经营复盘采上海时区，事实与身份数据截至 7 月 8 日零时。金额为人民币支付毛额，退款另计。

| 服务 | 这次必须做对的判断 | 可以单独结束的地方 |
| --- | --- | --- |
| 语义 | 新客按全企业首付月识别。华东取支付时的收货地。跨渠道的人数要重新去重 | 只问定义就交付口径。要取数才交付已绑定的查询引用 |
| 数据 | 哪份授权资产能保留必要的客户键。两个结果是否真的读到同一批数据 | 核准取数或财务对账可以直接交付经检查的版本 |
| 分析 | 基期是否可比。怎样把差额分给人数、人均及渠道。证据支持什么结论 | 输出带方法、限制与证据的分析记录。正式使用另经复核 |

### 用客户 C5 和 C8 验证“新客”

- **C5** 在 6 月 1 日于华南首次有效支付。3 日在华东 App 支付 100 元，8 日在华东小程序支付 80 元。6 月整体计 180 元、1 人，分渠道各计 1 人。
- **C8** 在 4 月于华南已有有效支付。6 月首次在华东支付的 200 元属于老客。若先限华东再找首付，当月新客金额会错成 530 元，连升降方向都变了。
- **处理顺序**　语义定义全域首付条件，数据选获准的首付标签或完整历史，再筛华东的计入交易。缺少两种合法依据时返回 `FIRST_PAYMENT_UNKNOWN`。分析不能用“首次看见”填补。

### 一份月整体与一份月渠道结果

| 交付粒度 | 5 月金额／人数 | 6 月金额／人数 | 金额变化 |
| --- | --- | --- | --- |
| 月整体 | 400 元／4 人 | 330 元／3 人 | −70 元 |
| 月 × App | 260 元／3 人 | 150 元／2 人 | −110 元 |
| 月 × 小程序 | 140 元／2 人 | 180 元／2 人 | +40 元 |

同一笔支付只属一个下单入口，金额可加。人会跨入口，两张表各自在目标粒度去重。6 月整体人均为 330 ÷ 3 = 110 元。错用渠道合计的 4 人会得到 82.50 元。

### 两种分解各自核回 −70 元

| 角度 | 计算 | 可以说到哪里 |
| --- | --- | --- |
| 人数与人均 | 人数贡献为 (3 − 4) × 105 = −105 元。人均贡献为 (110 − 100) × 3.5 = +35 元 | 两期平均值作权重，人数下降的影响被人均上升部分抵消 |
| 下单入口 | App −110 元，小程序 +40 元 | 差额集中于 App。无法由此推出人员流失、迁移或改版因果 |

两种分解的残差各为零，四项不能再相加。**整月金额下降 17.5%**。5 月 31 天、6 月 30 天，换成日均金额降幅为 14.75%。若改问日均，需要明确切换比较口径。

样本可用[原始流水及复算 SQL](../services/semantic/architecture.md#walkthrough)核对。跨渠道人数、业务时点和分组决定能否比较。同一份口径经过下面三个包，首先成为查询计划，然后成为有使用限制的数据集，最后成为可以独立复核的分析记录。

<a id="semantic"></a>

## 语义服务将业务意图绑定为计划

对外主入口为 `semantic.generate_query`。它负责保证业务上算得通，请数据服务确认物理上做得到，成功后把数据侧签发的 `query_ref` 转交给调用方。这一步尚未读取支付结果。

```text
services/semantic/
├── pyproject.toml
├── src/hi_semantic/
│   ├── public/          operations.py  collaboration.py  factory.py
│   ├── application/     resolve_term.py  generate_query.py  publish.py
│   ├── domain/          definitions/  terms/  inference/
│   │                    measures/  mappings/  plans/
│   ├── ports/           catalog.py  physical_plan.py  repositories.py
│   └── adapters/        postgres/  data_client/  release_reader/
├── migrations/          定义、发布、计划三类结构
└── tests/               定义反例、双分支计划、绑定恢复
```

### 六个能力如何协作

| 能力与位置 | 本次处理 | 留给后续的依据 |
| --- | --- | --- |
| SEMANTIC-01 `definitions/` | 从已核准的发布包取当时有效的对象、口径、日历与映射 | `ReleaseManifest` 锁定 `retail@2026.05.1` |
| SEMANTIC-02 `terms/` | 确认新客主体是付款人，华东是支付时收货大区 | `Resolution` 保留角色、成员与歧义。未解歧义先澄清 |
| SEMANTIC-03 `inference/` | 验证全域首付、统一身份、支付时间与区划对应 | `PathProof` 指明事件时点、可见截止及关系基数 |
| SEMANTIC-04 `measures/` | 产生月整体、月渠道两种目标键。人数各自去重 | `MeasurePlan` 保留金额和人数单位、分解限制 |
| SEMANTIC-05 `mappings/` | 比对可见资产契约，要求客户键、首付月与下单入口 | `CandidateSet` 列等价候选及拒绝理由 |
| SEMANTIC-06 `plans/` | 组合有类型的逻辑计划，由应用层请数据服务绑定 | `LogicalPlan` 与返回的 `QueryReceipt` |

**定义发布与运行选版**　[SEMANTIC-01](../services/semantic/capabilities/definition-registry.md#boundary) 在语义域内提交 `semantic_release`，拥有内容及其 `DRAFT`、`IN_REVIEW`、`APPROVED` 状态。CP01 拥有生效状态 `ACTIVE`、`RETIRED`、`REVOKED`，维护哪组精确修订可由哪个环境、主体和任务使用。内容获批不自动开通调用，CP01 不能改写语义内容。语义工具返回的生效状态读自 CP01。规划时先按可知时间定位激活代次，再核业务日和平台准入清单，取交集中的唯一有效版本。无解、歧义或精确引用冲突时停止。`semantic_plan` 固定这次解析的结果。

**断线怎么办**　先保存 `logical_plan_ref`、分支、共同范围摘要和参数，再请求绑定。若回复丢失，按同一身份查原绑定。数据服务持有 `data_plan`，签发并保存 `query_ref`。语义只保存 `logical_plan_ref` 与 `query_ref` 的关联，不保存计划状态。吊销和到期只在数据侧。

**定义变更后**　语义发布事件 `semantic.definition.changed`。数据服务订阅后使相关计划失效，已签发的 `query_ref` 再次使用时返回 `REFERENCE_EXPIRED`。语义不直接改数据侧的计划。

<a id="data"></a>

## 数据服务从受限计划交付到 Dataset

规划与执行分两步。受限规划入口把有类型的计划绑到允许的资产。公开 `data.query` 只接收已绑定的 `query_ref` 与可收紧的 `limits`，重新鉴权后才执行。

```text
services/data/
├── pyproject.toml
├── src/hi_data/
│   ├── public/          operations.py  planning.py  consumption.py  factory.py
│   ├── application/     bind_plan.py  execute_query.py  open_dataset.py
│   ├── domain/          catalog/  planning/  execution/
│   │                    files/  datasets/  lineage/
│   ├── ports/           engines.py  result_store.py  repositories.py
│   └── adapters/        dialects/  warehouse/  objects/  postgres/
├── migrations/          资产、计划、执行、快照、结果与读取租约
└── tests/               方言等价、快照漂移、缺页、重试与撤权
```

| 能力与位置 | 它决定什么 | 月报中的工程检查 |
| --- | --- | --- |
| DATA-01 `catalog/` | 版本、字段、粒度、资产认证与来源能力 | 可见的客户日汇总保留统一客户键与首付月 |
| DATA-02 `planning/` | 在语义等价候选内核实引擎表达能力、物理绑定与成本。方言适配器编译参数化 SQL。签发 `query_ref`，登记取数模板 `query_template_ref` | 不把华东筛选提前到全域首付推导。绑定后不暗换表 |
| DATA-03 `execution/` | 预留、提交、取消、确认终态和实际快照 | 两次查询逐项核对输入清单。失联先反查后端 |
| DATA-04 `files/` | 登记文件的受限解析、抽样与截断 | 月报不走此分支。预览不得用作完整样本 |
| DATA-05 `datasets/` | 版本、状态、存放方式、使用限制、读取租约与回收 | 交付 2 行与 4 行两份版本。`READY` 只说明登记完整且生产方已提交 |
| DATA-06 `lineage/` | 数据域内的来源、字段和快照依赖 | 把本域依赖提供给 CP06。从月报反查来源及分区时读 CP06 的索引 |

**编译到哪一层**　语义交付逻辑节点与限制。数据域选物理来源和执行位置，编译器实现目标方言。数仓再决定索引、扫描、Join 算法和并行度。SQL 细节留在受管环境。

**取数模板**　取数模板由 DATA-02 登记为 `definition` 类引用 `query_template_ref`，调用方用 `platform.list_refs` 发现获准版本。语义只负责绑定。走明细模板路径时，`release` 与 `mapping_ref` 不是必填。

**何时登记**　对外交付的正式 `data.query` 结果有版本。内部聚合中间量不逐步建 Dataset。优先用可精确重读的版本，来源无法稳定重读且须复用时，在授权与预算内物化。无法保证一致性就停止跨表比较。

[算子、IR 与物理编译](../services/data/capabilities/query-planner.md#compute)归数据服务承载。语义服务提供已经解析的度量、分组和角色，数据加工服务定义衍生粒度、关联、清洗和控制量。允许两者复用同一计算端口。没有额外样本变换时省略加工步骤，禁止出现“数据服务再发起同一次口径解析”的回调循环。

<a id="registration"></a>

## 跨服务交付一份或一组 Dataset

[DATA-05](../services/data/capabilities/dataset.md#boundary) 是数据集版本与读取租约的唯一登记方。产生数据的服务持有业务证据和提交清单，加工服务拥有变换计划和运行记录。数据集状态增加 `REGISTERING` 与 `QUARANTINED`。派生表已写完、生产方已提交、获准用于分析，是三个可单独失败的事实。

| 生产路径 | 生产方先持久化 | 交给数据服务的登记身份 | 何时允许进入下一步 |
| --- | --- | --- | --- |
| 查询或文件解析 | DATA-03/04 的执行、实读版本、列、页及结束依据 | 数据域内按原执行和输出槽位登记 | 完整版本才可送检。预览、限行或截断结果不能充当完整表 |
| 加工自动登记 | PROCESSING-05 写入 `transform_ref`、输入、控制量和输出摘要 | `transform:tr_order_7d@1`、`main` | 补齐变换与目录回执，交独立检查后再按用途消费 |
| 财务显式保存 | PROCESSING-05 先冻结母本、目标空间、策略、期限，再分配独立保存号 | `save:save_order_7d_01`、`main` | 生成新逻辑版本，单独核验范围及期限，血缘仍可回查原变换 |
| 预测、分群和预算候选 | ANA-06 或 DEC-06 先固定计划、输入、算法、获准执行代次和输出角色 | 生产方按相应计划与代次派生请求键，每个角色占一个槽位 | 全部必需引用同批且对应同一有效执行，生产方才一次提交结果清单。候选表不授予执行资格 |

### 提交协议和故障点

1. **准备**　生产方用本地事务保存待登记清单，写入目标键、摘要、暂存引用和待处理记录。经受信适配器调用 DATA-05，提供方协议放在 `contracts/internal/data/`。只传受限引用，网络调用在事务外。
2. **登记与查询**　数据服务按租户、生产方、请求键、输出槽位唯一登记并比较清单摘要。同键同内容查原版本，异内容冲突。应答丢失先查该键，不以路径是否存在推断成功。保存操作的稳定身份是请求中的 `idempotency_key`，见[写入契约](contracts.md#mutations)。登记成功后版本处于 `REGISTERING`。
3. **采纳**　生产方拿齐回执，复核有效执行代次、实读快照和权限，在本域事务提交不可变清单、依赖和待投记录。生产方把提交结果回报 DATA-05，版本才从 `REGISTERING` 进入 `READY`。`REGISTERING` 的版本只允许受限核查。生产方随后向 CP06 调用 `RegisterEdges` 登记依赖边，失败由待投事件补登。托管流程中 CP03 只采纳该清单。提交结果丢失按原步骤取回，禁止重复发布。
4. **清理**　失效或孤立的登记项先转入 `QUARANTINED`，核实后端已终止、无已提交引用、无有效占用和合法持有，再由 DATA-05 对精确副本代次回收。不能用本地超时直接删对象或退还 CP05 预留。

**两个回放**　[财务保存](../services/processing/capabilities/result-registration.md#boundary)在登记成功、回执丢失后仍只有一个母本和一个复核版。同键改期限应冲突。[预测结果](../services/analytics/capabilities/evidence.md#boundary)只登记预测表、未登记回测表即中断时，同一有效生产代次可查原槽位续办。新生产代次不得拼旧结果，未齐时不返回成功的 `analytics.forecast` 结果。

<a id="analytics"></a>

## 分析服务从合格样本生成结论

应用层决定用哪一版方法、哪些合格数据和什么执行环境。领域方法只接收已绑定的样本或受控统计量。把“人均是否增长”交给不读网络、不查数据库的计算函数就能测试。

```text
services/analytics/
├── pyproject.toml
├── src/hi_analytics/
│   ├── public/          operations.py  review.py  factory.py
│   ├── application/     compare_periods.py  attribute.py  record.py
│   ├── domain/          methods/  samples/  descriptive/
│   │                    inference/  models/  evidence/
│   ├── ports/           definitions.py  sample_reader.py  checks.py  storage.py
│   └── adapters/        clients/  postgres/  compute_pool/
├── migrations/          方法、样本计划、作业、分析与依赖
└── tests/               已知答案、不可加维度、错版与撤权
```

| 能力与位置 | 内部接口 | 这一题的动作或退出条件 |
| --- | --- | --- |
| ANA-01 `methods/` | `resolveMethod` | 按契约、指标和用途选 `amount_difference@1`。日比率 v1 无法接月金额 |
| ANA-02 `samples/` | `bindSample` | 以 `BindingSpec` 对应角色和实际字段，冻结 `SamplePlan`。缺分母或质量依据就停 |
| ANA-03 `descriptive/` | `summarize` | 比较月总额、按对称法及渠道分解。每次都核对单位和残差 |
| ANA-04 `inference/` | `estimate` | 本题跳过。判断改版效果需要有效研究设计与独立对照依据 |
| ANA-05 `models/` | `runModel` | 本题跳过。预测或分群才加载核准模型及隔离环境 |
| ANA-06 `evidence/` | `recordAnalysis` | 一起记录结果、样本、方法、诊断、限制与依赖。交质量服务独立复算 |

**正常路径**　01 → 02 → 03 → 06。`analytics.trend` v2 产生 `an_east_month@1`。分解另走两次 `analytics.attribution`，各有自己的结果引用。人均按原精度从金额和人数重算，元／人不填入百分点字段。

**什么时候需要回到上游**　只有渠道汇总就无法还原全域人数，要补取月整体。要建立可复用的客户宽表，交由加工服务。只交付差额与分解时保存 `analysis_ref`，无须新建明细表。

<a id="calls"></a>

## 从业务顺序到实际服务调用

区分“业务流程先做什么”与“服务实现依赖谁”。每个用例只向完成本次操作所需的提供方发请求。月报的下一步由获准宿主或托管流程决定，数据服务取完数不会自动触发分析。

### 三种调用方式

| 场景 | 路径 | 必须守住的边界 |
| --- | --- | --- |
| 业务操作 | Agent 经 `hi-mcp`、应用经 HTTP，或 CP03 经受控分派，都走 `hi-api` 装配的入口流水线，抵达同一 `public` 入口 | 从已发布清单选版与路由。三者应用同一授权、预算、质量与审计。直调只留 CP07 的调用记录，不建运行 |
| 服务内部协作 | 消费方用例 → 本域端口 → 本地桥接或远端客户端 → 提供方受限入口 | 使用服务身份与限域委托。内部端口不出现在 `tools/list`，服务不绕经 MCP |
| 事后通知 | 领域在本域库提交结果与待投事件 → 投递器转交 → 订阅方处理失效、撤回或补登 | 可重送、可去重。需立刻判断的权限、撤销或实际快照仍查权威来源 |

### 建议的跨服务端口

下表用建议名称说明责任。这些端口不列为公开工具。已存在的 `Authorize`、`CheckUse` 及 `ResolveRef` 沿用平台协议。

| 调用方向 | 内部操作与输入 | 返回与限制 |
| --- | --- | --- |
| 语义 → 数据 | `DescribeAssets` 接收可发现范围、粒度和必要能力 | 授权资产版本、结构与来源能力。查目录不等于可读明细 |
| 语义 → 数据 | `BindPlan` 接收 `LogicalPlan`、`CandidateSet`、`ExecutionBounds`。`FindBinding` 按原计划查询 | 提供方持有 `BoundPlan`。只返回引用、限制、成本、期限与可见理由 |
| 分析 → 语义 | `ReadBinding` 按已固定的发布包、指标、分组及方法需要的角色解析 | 量纲、角色、可加性、允许的分解。可用经核准的版本投影，拒绝漂移 |
| 分析 → 数据 | `OpenDataset` 携带版本、允许的列、用途与预期粒度 | 短期读取租约。少量以受限批次交付，大量用受控读取或下推计算。读毕释放 |
| 质量 → 数据或分析 | `ReadForCheck` 按检查任务、目标和依据取得最小投影 | 限定待检对象，避免要求对象先取得自身通过证明。只经 `Authorize`，不经 `CheckUse`。不能借此一般阅览 |
| CP02 → 质量 | `GetAttestation` 按精确对象、用途和检查集读取 | 结论、适用范围、时效与撤销代次。只读，不启动检查。读不到时 `CheckUse` 不放行 |
| 监控、决策 → 规则 | `EvaluateBatch` 提交事实包与政策版本 | 与公开工具 `rule.evaluate` 是同一用例的两个投影。规则不回调监控或决策 |
| 决策 → 规则 | 读取 `constraint_set_ref` | 决策只把约束集投影为求解器形式，不另建约束 |
| 监控、决策 → 分析 | 按 `method_ref` 或 `model_ref` 读取已登记版本 | 统计方法与模型版本只在分析域登记。监控只保存引用和检测运行记录 |
| 知识 → 记忆 | 按候选引用读取已核候选与复用许可 | 单向依赖。记忆不调用知识，撤回经事件 `memory.case.withdrawn` 传播 |
| 受信步骤 → 交付 | `RegisterIntent` 提交冻结内容、目标、受众与成功条件 | ACT-02 登记并返回 `intent_ref`。只在托管运行中可用 |
| 各生产方 → CP06 | `RegisterEdges` 提交输出版本与完整输入 | 生产方在本域提交之后登记。DATA-06 只为数据域内的依赖登记 |

**同步调用只有一个方向**　上表的箭头就是允许的同步依赖方向，反方向只能用事件。语义调数据，数据不回调语义。分析调数据和语义，数据不回调分析。监控和决策调规则，规则不回调。知识调记忆，记忆不回调。CP02 读质量结论，质量不经过 `CheckUse`。这几对在 v0.3 里是成环的，已按[对象主责的裁决](../architecture/revision-v0.4.md#owners)解开。

分析读取已登记的比较记录可直接走本域存储端口。数据绑定只使用已核准的计划与映射材料，不在同一条调用链中回调语义重做规划。跨域查询应按批次取齐，避免每个客户发一次请求。

### 一次查询的前后两次校验

```mermaid
sequenceDiagram
    participant A as 受控入口
    participant S as 语义
    participant D as 数据
    participant Q as 质量
    participant N as 分析
    A->>S: 生成月整体与月渠道计划
    S->>D: BindPlan 固定范围与资产
    D-->>S: 签发的 query_ref 与限制
    S-->>A: 转交两份 query_ref
    A->>D: 逐支 data.query
    D-->>A: 结果版本与实读快照
    A->>Q: 核来源、键及控制量
    Q->>D: ReadForCheck 受限读取
    Q-->>A: 质量记录
    alt 核验和使用权限均满足
      A->>N: 选定的比较或分解
      N->>D: OpenDataset 并按租约取样
      N-->>A: 分析引用、证据与限制
      A->>Q: 复算各自的分析结果
    else 缺证或范围变化
      A-->>A: 停止依赖该输入的步骤
    end
```

以 `run_east_07` 示范 P1 的平台托管月报。S01 组织取数，S03 安排比较，S07 选分解。CP03 持有本次流程的步骤、等待与恢复权。运行时按已编译步骤调用领域用例，S01、S03、S07 说明方法来源，不另行启动三个调度器。对话宿主提交需求后无须一直在线。

**若由外部 Agent 自行组合**　各次操作独立校验权限。需要共同快照时仍须有平台可核实的分支绑定。外部宿主没有可用的绑定方式，可用 `platform.submit_task` 提交核准的具名流程，不能凭数字相近合并。

一次 `run_east_07` 的[14 次公开操作及样例入参](contracts.md#month)按 8 个操作名计数。这里计数的是业务操作。托管时由 Worker 受控分派，不能据此再由 Agent 发 14 次 MCP 请求。受信端口、检查权限、登记记录都不另算公开调用。工作流怎样处理并行、部分结果与撤权见[月报汇合条件](workflow.md#month)。

<a id="finance"></a>

## 90 天退款核账为何不需要分析方法

财务要看“截至 6 月 30 日，过去 90 天华东新客的首次支付时间、支付、退款和净额，每位客户一行”。这是取数与对账。若已有核准定义，无需先做趋势分析或另建加工任务。

### 同样 730 元，为什么无法直接复用月报

| 比对条件 | 经营月报 | 财务对账 |
| --- | --- | --- |
| 窗口与批次 | 5 月 1 日至 7 月 1 日前，7 月 8 日批次 | 4 月 2 日至 7 月 1 日前，7 月 1 日批次 |
| 交付粒度 | 月整体、月 × 渠道 | 每位统一付款人一行，需全域首付时刻与原支付键作计算依据 |
| 语义与候选 | 客户日汇总保留首付月与客户键，可按月重算 | `east_new_asof@1`。本例用 DIM 首付标签与两份 DWD 支付、退款明细 |
| 选源结论 | 月度 ADS 可作整体控制，不能还原渠道去重 | 本例的 DWS 与 ADS 都缺原支付键。日后若有经认证等价资产，可以重新评估 |

### 从一对多退款看清服务责任

1. **语义定义集合**　上海时区。成功、非测试、正额支付，限首付自然月内且在窗口内的华东支付。按原支付键绑定退款，仅纳入支付成功起至 7 月 1 日零时前的成功退款。这与七日净额不同。
2. **数据绑定与执行**　`logical_east90_01` → `q_east90_01` → `exec_east90_01`。以可验证的全域首付事实筛出 9 笔支付。核验退款键、时间、币种与金额，3 笔退款先按 2 个原支付键汇总，再左连接并按付款人合计。整数分运算。
3. **质量核对**　锁定 `snap_east90_01`。关联后仍为 9 笔、支付 730 元，`ds_east90_customer@1` 为 7 人、退款 35 元、净额 695 元。退款分区不全，停止净额交付。只有来源完整且确认没有匹配时才可补零。
4. **决定是否继续**　获准财务人员取结果后可以结案。若要按新规则生产客户分层样本，由加工服务拥有变换，仍交数据运行时执行。再问“比上期少多少”才引入分析。

**反例**　C5 的 P07 支付 100 元，两次退款共 30 元，P08 另付 80 元。直接连接会把 100 元复制一次，净额变成 250 元。先按原支付汇总才能得到 180 − 30 = 150 元。

**补数后**　若后续批次证实 C6 曾于 3 月付款，6 月的 50 元不再计入。修订版 `ds_east90_customer@2` 的净额为 645 元。原版仍保留 695 元与当时依据，不能用新批次覆盖。

[数据服务核账场景](../services/data/architecture.md#case)定义窗口、付款人粒度和截止时刻。此处的 P07、P08 表示退款样本中的支付键，区别于 [payment.yaml](../scenarios/payment.yaml) 中的步骤号。

<a id="recovery"></a>

## 本地与远程共用的恢复约定

每次跨服务调用都可能在对方提交后丢失回复。合并部署时就把同一操作的重试、跨任务复用、业务重新计算分开，切成 HTTP 后才不会重算或重复扣减预算。

### 三份信息分开传递

- **业务参数**只包含操作契约声明的字段。`CallContext` 由受信入口另行建立，必填 `call_id`、`tenant_id`、主体、用途和截止时间。`run_id`、`step_id`、`attempt_id`、`delegation_ref`、`budget_ref` 可选，只在托管运行或确有委托、预算时出现。
- **下一跳委托**限定提供方、操作、资源、用途及期限。远端以服务身份验证来源，本地同样核对权限和当前撤销状态。接收方不可沿用上游凭据提升权限。`Authorize` 判断有无权限，`CheckUse` 根据有效质量记录判断 `ALLOW / WAIT / DENY`。
- **执行账本**保存稳定提交键、规范化参数摘要、版本和执行代次。键沿用已确认的主体、用途和步骤身份。`attempt_id`、HTTP 请求号及 JSON-RPC id 不能代替该键。相同键异内容返回 `IDEMPOTENCY_CONFLICT`。

### 每个服务只提交自己的事务

| 故障点 | 先持久化什么 | 如何恢复 |
| --- | --- | --- |
| 语义绑定回复丢失 | `semantic_plan` 的请求与分支。数据另存 `data_plan` | 按原计划反查，核对摘要及有效期。已过期重新规划，不延长旧许可 |
| 数仓已受理，网络中断 | `data_execution`、`data_attempt`、后端提交标识和预留引用 | 查原后端任务。状态未知保留预留并对账，不再提交。结果未知用成功响应中的 `UNKNOWN` 状态表达，不再是错误码 |
| 数据写完但最后一页未确认 | 隔离对象、页码、游标和摘要 | 从最后已确认位置续读。完整后一次提交版本、快照、依赖、结算依据与事件 |
| 分析已提交，调用方超时 | `analysis_record`、`analysis_dependency` 与待投事件在同一事务内提交 | 原步骤查结果，重验授权才返回。只有现行代次可提交。事件按业务键去重 |

**区分两种未通过**　清单证实缺分区时，质量服务记 `BLOCK`。核验接口超时时尚无新结论，先恢复检查。两者都不能当作零。`WARN` 只有在已核准例外范围内才可使用。

**等待时间不占数据库事务**　短调用在剩余期限内执行，确定可重试才有限退避。声明为 `async_capable` 的工具可以返回挂起结果，由领域入口经 CP03 的 `OpenOperation` 建一条单操作任务记录，调用方用 `platform.get_task` 取终态。多步的耗时任务选托管方式，CP03 持久化步骤，`hi-worker` 驱动受控操作。缺分区可等待新快照，超时结果不以临时 `job_id` 冒充完整的 `dataset_ref`。

消息重投、批准占用和结构迁移见[迁移不变条件](README.md#migration)。领域服务是作业真相的所有者。CP03 只采纳可核实的结果，进程断线不会自行改变后端作业的状态。

<a id="deployment"></a>

## 从合并到独立，业务路径保持稳定

先看清哪个进程持有服务，再决定哪些连接跨网络。`hi-mcp` 只处理协议。`hi-api` 保留对外授权与分派。`hi-worker` 领取托管任务并调用受控入口，不直接修改领域表。

```text
A　合并             hi-api [语义｜数据｜分析]       域间走本地端口
B　先拆分析         hi-api [语义｜数据规划与执行]  →  hi-analytics  →  hi-data-read
                    hi-api  →  hi-data-read [数据消费面]
C　三域独立         hi-api  →  hi-semantic、hi-data、hi-analytics
                    hi-semantic → hi-data
                    hi-analytics → hi-data
```

三种形态里进程间的同步调用都是单向的，没有环。`hi-data-read` 是数据包的只读消费面，只装 `public/consumption.py` 的 `OpenDataset`、`ReadBatch`、`CloseRead` 和 `ReadForCheck`，不调用任何其他服务。C 形态下它并回 `hi-data`，也可以继续单独伸缩。

| 一次月报中的调用 | A　合并 | B　分析独立 | C　三域独立 |
| --- | --- | --- | --- |
| 入口 → 分析用例 | 同一进程 | 远端分析 | 远端分析 |
| 语义 → 数据绑定计划 | 同一进程 | 同一进程 | 远端数据 |
| 分析 → 数据取样本 | 同一进程 | 凭数据集引用调用 `hi-data-read` | 远端数据 |
| 分析 → 语义读绑定 | 进程内调用或版本投影 | 只用随发布下发的版本投影，不回调合并端 | 版本投影。确需在线读取时调远端语义 |
| 只更新分析算法 | 重建 `hi-api` | 更新分析镜像 | 更新分析镜像 |

### 一次读取如何更换调用方式

**合并时**　`compare_periods.py` 依赖本域 `SampleReader`。`apps/api/` 注入本地桥接器，将请求转交数据的 `public/consumption.py`。照样执行输入输出、使用条件、限时与错误检查，各自建立事务，不互传连接或可变对象。

**拆分后**　`apps/service-host/` 为分析注入 HTTP 适配器。数据端仍由相同入口受理。两边都限制请求大小、剩余时间和并发。

**隔离的限度**　B、C 仍共用对外入口与部分平台能力。域能独立部署不代表所有故障都可隔离。对流量、连接池、计算资源和控制面另设保护。

**B 形态为什么不让分析回调合并端**　v0.3 的 B 形态是 `hi-api ⇄ hi-analytics`。`hi-api` 把比较请求发往 `hi-analytics`，后者再回到 `hi-api` 取样本和读绑定，构成进程间的同步回调环。外层请求占着 `hi-api` 的工作槽等分析，分析又要 `hi-api` 的工作槽才能取到数据，满负荷时双方互等。两个进程也因此无法各自发版和回退，任何一方的故障都会扩散到另一方。按[E6](../architecture/revision-v0.4.md#engineering)，拆分形态不得引入进程间同步回调环。

修订后的 B 形态做三件事。第一，把数据包的只读消费面单独部署为 `hi-data-read`，分析只凭 `dataset_ref` 向它取样本。第二，分析读语义绑定改用随发布下发的版本投影，投影与发布清单的摘要不符即拒绝，不在线回调。第三，数据服务不回调分析服务。调用图变成 `hi-api → hi-analytics → hi-data-read` 和 `hi-api → hi-data-read`，是有向无环的。

`hi-data-read` 与 `hi-api` 里的数据规划和执行属于同一个数据域，用同一个 schema 和同一套迁移，数据库角色不同。前者只读数据集、快照和副本清单，只写读取租约。它没有数仓写入凭证，也不能登记新版本。用满负荷比较加一次普通读取演练，`hi-data-read` 容量不足时应有界排队或拒绝，不影响 `hi-api` 受理新请求。

<a id="split"></a>

## 分析服务移交唯一写入权

选分析作第一个演练，是因为它可用固定输入验算，常有独立的 CPU、内存及依赖需求。先保持分析数据表与引用不变，只迁移服务进程。若数据安全的隔离要求更迫切，优先按[存储与迁移](#storage)拆分。

### 两个部署各自需要改什么

| 位置 | 要改的配置或产物 | 必须维持的约定 |
| --- | --- | --- |
| `apps/api/` | 将核准范围的分析路由从本地工厂切至受信分析端点。保留语义及数据规划、执行入口。不为分析开放回调入口 | 对外操作名、版本选择、错误与请求身份 |
| `apps/service-host/` | `targets/analytics/` 只组装分析包、必要协议与适配器。`targets/data-read/` 只组装数据包的消费入口。各有独立镜像、锁文件、网络、服务身份、并发与回退 | `compare` 和 `attribute` 用例、结果引用与精度。样本读取协议不变 |
| `deploy/`、`releases/` | 保存路由修订、兼容清单、旧版镜像与交接记录。同步更新 Worker 进程的路由 | 活跃步骤使用已核准的版本，安全撤销立即生效 |

### 一次可回退的切换

1. **准备**　清点公开入口、内部复核、后台任务与事件消费。先让旧版也检查写入权，新增兼容字段，验证双方能读取已存状态。优先维持同一个分析 schema，避免同时搬库。
2. **离线比对**　在隔离区回放固定样本和错误分支，对照金额、人数、证据范围与拒绝原因。比对流量不得生成正式记录、重复扣额或外发。
3. **限定试点**　本方案单租户部署，以可完整隔离的业务范围或存储分区为单位，例如一个试点团队的用途。暂停该范围新提交，清点执行中作业。能结束的先排空，未决作业逐笔交接原计划、租约和后端任务号，禁止随机逐请求切流。
4. **交接写入权**　由分析域在本地事务内锁定范围所有权记录，更新持有方与代次。提交结果也须在同一事务核对所有权、作业代次与唯一键。先阻止旧端写入，再开新路由。旧端只能上报回执。
5. **扩大或回退**　对比失败率、排队、尾延迟、重复提交和业务差异。新端已写入时先暂停收件，确认旧版可读新状态，按更高代次交还权限再切路由。无法安全读取时维持隔离并向前修复。

**移交单位**　先在 `apps/service-host/targets/analytics/` 固定专用依赖和身份。若存储端不能按范围或分区拒绝旧写者，就暂停全部相关写入后整体移交。仅把 5% 流量转到新进程无法防止重复提交。

**故障演练**　假设旧端以第 7 代提交 `an_east_month@1`，响应丢失后改由第 8 代接管。新端依原步骤查到已提交记录，按当前权限取回，不能再算一份。若第 7 代此时才送达提交，应因代次过期被拒。即使回退到旧进程，也要发第 9 代。

**移除的条件**　所有试点移交、待投事件可恢复且旧端无未决提交后，从 `hi-api` 镜像移除分析包和数据库角色。保留核准的回退镜像与兼容数据结构到回退期结束。

<a id="storage"></a>

## 数据访问、迁移和下一次拆分

服务独立部署、凭证隔离、数据库迁移是三个决策。若企业规定数仓凭证只能由专区工作负载持有，从试点开始即单独部署数据执行能力。单进程内的角色约定无法提供这种隔离。

### 从合并的第一天确立数据所有权

十二个领域和八个控制模块各有自己的 schema、数据库角色和迁移历史（[E7](../architecture/revision-v0.4.md#engineering)）。下表的表族只列代表，精确的表与键以各服务的数据模型页和[控制层记录表](control.md#storage)为准。检索、向量索引和对象存储优先复用企业现有设施，表中写的是没有可复用设施时的落位。

| 所有者与 schema | 主要表族 | 检索或向量索引 | 对象存储 | 谁可读写 |
| --- | --- | --- | --- | --- |
| 语义 `semantic` | `semantic_object`、`semantic_release`、`semantic_mapping`、`semantic_plan` | 术语与指标的全文索引，可选向量索引 | 无 | 只有语义运行角色读写。其他服务读具体发布版本与受控绑定，禁止沿用“最新”覆盖原计划 |
| 数据 `data` | `data_asset`、`data_plan`、`data_execution`、`data_snapshot`、`data_dataset`、`data_read_lease`、`data_lineage_edge` | 资产目录的全文索引 | 数据集副本、结果页与暂存区 | 数据运行角色读写。消费面角色只读数据集并写读取租约。其他服务持引用请求读取，数仓凭证只在授权执行环境解析 |
| 加工 `processing` | `processing_spec`、`processing_run`、`processing_step`、`processing_output`、`processing_save` | 无 | 沙箱暂存区，采纳后交数据域登记 | 加工运行角色读写。沙箱进程没有库权限 |
| 分析 `analytics` | `analysis_method`、`analysis_study`、`analysis_plan`、`analysis_job`、`analysis_record`、`analysis_model_release` | 无 | 模型制品与回测明细，明细数据集交数据域登记 | 分析运行角色读写。其他服务经批准的结果或复核端口取得内容与依据 |
| 展示 `visualization` | `visualization_artifact`、`visualization_binding`、论断集与模板版本 | 无 | 冻结的报告、图表和导出文件 | 展示运行角色读写。读取成品一律经产物入口核对受众 |
| 质量 `quality` | `quality_requirement`、`quality_check_spec`、`quality_run`、`quality_record`、`quality_validity` | 无 | 大体积的复算明细 | 质量运行角色读写。CP02 只经 `GetAttestation` 读结论 |
| 规则 `rule` | `rule_version`、`rule_fact_binding`、`rule_evaluation`、`rule_validation_report` | 无 | 无 | 规则运行角色读写。监控和决策经 `EvaluateBatch` 使用 |
| 监控 `monitoring` | `monitor_definition`、`monitor_window`、`monitor_observation`、`monitor_incident`、`monitor_subscription` | 无 | 无 | 监控运行角色读写。订阅方只收事件 |
| 交付与执行 `action` | `action_command`、`action_operation`、`action_item`、`action_attempt`、`action_receipt` | 无 | 已冻结的外发正文与附件引用，内容仍在展示域 | 交付运行角色读写。目标凭证只下发到对应执行器 |
| 知识 `knowledge` | `know_source`、`know_document`、`know_passage`、`know_index_batch`、`know_publication` | 全文索引与向量索引，按原文和权限版本分批构建 | 原文副本与解析产物 | 知识运行角色读写。索引构建角色只写索引批次 |
| 决策 `decision` | `decision_problem`、`decision_scenario`、`decision_search`、`decision_assessment`、`decision_record`、`decision_choice` | 无 | 求解器的输入输出文件 | 决策运行角色读写。约束集只读自规则域 |
| 记忆与反馈 `memory` | `mem_record`、`mem_feedback`、`mem_outcome`、`mem_case_candidate`、`mem_erasure_item` | 召回用的全文索引与向量索引，按许可版本过滤 | 无 | 记忆运行角色读写。知识按候选引用单向读取 |
| CP01 `cp_registry` | `cp_kind`、`cp_definition`、`cp_revision`、`cp_dependency`、`cp_release_approval`、`cp_release`、`cp_binding` | 无 | 发布清单与制品摘要的归档 | 发布角色写，入口与服务只读 |
| CP02 `cp_authz` | 授权判定的 `cp_authz_policy`、`cp_audience_version`、`cp_access_policy_version`、`cp_delegation`、`cp_authz_decision`，使用许可的 `cp_use_requirement`、`cp_use_decision`，审批占用的 `cp_approval_claim`。三组各用独立角色 | 无 | 无 | 三个子包各写各的表，互不读写 |
| CP03 `cp_orchestration` | 运行、步骤、尝试、等待、检查点等九类记录 | 无 | 大体积检查点 | 只有 CP03 写。Worker 经端口领取和提交，不连库 |
| CP04 `cp_events` | `cp_schedule`、`cp_trigger`、`cp_quarantine`，`cp_inbox` 的结构与规则 | 无 | 无 | CP04 运行角色读写。投递器角色只读取和标记各域的待投视图 |
| CP05 `cp_resources` | `cp_budget`、`cp_reservation`、`cp_usage` | 无 | 无 | 只有 CP05 写，同一父预算由一个分区提交 |
| CP06 `cp_lineage` | `cp_resource`、`cp_edge`、`cp_attestation`、`cp_hold`、`cp_invalidation`、`cp_erasure`、`cp_erasure_item` | 依赖边的双向索引。规模超出关系库时评估图存储 | 无 | 只有 CP06 写。生产方经 `RegisterEdges` 登记 |
| CP07 `cp_audit` | `cp_audit`、`cp_call`、`cp_access`、`cp_disclosure_ledger` | 无 | 链头锚点放在独立存储域 | 追加角色只能追加。独立核对角色只读。业务运行角色不能连接 |
| CP08 `cp_evaluation` | `cp_eval_set`、`cp_eval_sample`、`cp_evaluation`、`cp_evaluation_result` | 无 | 评测样本快照与回放产物 | 评测角色读写，隔离于生产数据 |

**租户**　本方案按每家企业单租户部署设计（[P5](../architecture/revision-v0.4.md#protocol)）。`tenant_id` 仍是每张表的必备分区字段，所有唯一键都以它开头。它的取值来自部署配置，入口与通道封套核对后写入 `CallContext`，服务不采信业务参数里的租户。多租户共享部署不在本方案范围内。

**角色与待投表**　同一 PostgreSQL 集群可按上表分设二十个 schema，各配运行角色、迁移角色、连接池与迁移历史。运行角色只能存取本域，迁移角色限发布流程。每个领域 schema 内有一张本域的待投表 `<域>_outbox` 和一个待投视图 `<域>_outbox_pending`。投递器使用专用数据库角色，只能读取和标记各域的待投视图，不能访问领域表。禁止跨域外键、跨域 ORM 关联与直接读表。引用解析由所有者校验权限。首期只启用 M0 用到的 schema，其余随工作包建立。

### 迁移时多做的检查

**拆数据**　除 `data.query` 外，一起切换绑定、查原任务、取消、质量读取、样本读取和清理入口。接管时比对提交令牌、作业号、快照组、分页游标、租约、预留及暂存清单。已有结果用原引用解析，未知提交只对账。确认旧进程停止领取工作后撤销多余的数仓凭证。

**拆语义**　当多个团队共用指标目录、定义发版需独立回退，或检索负载干扰取数时，再独立管理定义发布、规划及说明。固定新旧发布包、启用时间表、身份版本及授权缓存范围。已签发的查询依原绑定和有效期执行，仍要查现行授权与撤销。缺少必需依据便暂停，不能自动改用新口径。

**确实需要搬库时**　先复制一致快照，再追增量。暂停新写、排空并封锁旧写入者。核对最后位点、主键与版本、状态、依赖和未投事件后才开新写。切换后已有新数据，回退前必须反向同步并核对，禁止直接指向旧库。服务拆分本身不要求搬库。

<a id="acceptance"></a>

## 如何验证两种调用方式等价

先冻结一份独立的业务答案，再比较本地与远端。两套程序算出相同的错误数字，仍然不能通过验收。以下为设计验收条件，尚未执行服务联调。

| 验收项目 | 输入或故障 | 通过条件 |
| --- | --- | --- |
| 首期可行性 | `paid_conversion@3`，6 月 1 日与 8 日，P0 的 6 项操作 | 1,000/10,000 → 800/10,000。`delta_pp` 为 −2，相对 −20%。只收到 3/4 发布单元时阻断 |
| 口径和去重 | 月报含 C5 跨渠道、C8 跨区历史 | 400 → 330 元，4 → 3 人。避免错算 530 元或人均 82.50 元 |
| 契约版本 | 把月金额交给 v1，再切已核准 v2 | v1 拒绝。v2 返回 `delta_minor` 为 −7000、`currency` 为 CNY，即少 70 元，相对变化 −0.175 |
| 计划与快照 | 渠道支线只查 App，或同名批次被覆盖 | 前者共同范围不符，后者核对版本失败。禁止跨结果分解 |
| 退款关联 | 一笔支付两笔退款、无退款、右端点退款 | 支付键仍有 9 个，7 人净额 695 元，C5 为 150 元 |
| 权限与证据 | 换主体或伪造租户重放引用、撤权、检查过期、略过 MCP 直调 | 仍会拒绝或等候补检。旧租约、缓存及宿主不能放宽限制 |
| 失联与交接 | 提交后断线、旧进程晚回、事件重送 | 原作业可查、已采纳结果唯一、无重复结算，旧代次不能覆盖 |
| 拆分无环 | B 形态下让分析满负荷，同时发起普通读取 | 分析只调用 `hi-data-read`，调用图中没有指回 `hi-api` 的同步边。`hi-api` 仍能受理新请求 |
| 对象主责 | 语义定义变更后重用旧 `query_ref`。`REGISTERING` 的数据集被送去分析 | 前者由数据侧返回 `REFERENCE_EXPIRED`。后者被拒，生产方提交后才可消费 |
| 降级与退出 | 停用 DeerFlow 或分析服务 | 外部授权入口仍可查口径和执行独立取数。分析失效时明示缺项，禁止臆造结论 |

**首期最小回放**　沿用 `payment.yaml` 的 P07 → P08 → P09 → P10 → P12 → P13。次序为语义规划、数据查询、来源就绪、数据集核验、比率比较及计算复核。P11 是独立的监控支线。

### 新需求由谁接手

| 需求变更 | 谁先接手 | 什么应保持稳定 |
| --- | --- | --- |
| 改成“华东首次购买” | 语义负责人建立新定义并核准映射，数据重新绑定与取数 | 原全域首付定义、旧版结果及其证据 |
| 仓库新增等价汇总 | 数据登记资产及能力，语义补等价映射与反例 | 原指标口径。新计划标明实际选源 |
| 换一种贡献分摊法 | 分析发布新方法和独立基准，确认分解路径与角色仍合法 | 合格样本可以复用，原分析记录不覆盖 |
| 分析库版本冲突 | 分析单独构建和部署，回放本节案例 | 语义定义、数据计划、MCP 名称与其他宿主 |
| 新增一种 Agent | 接入团队登记客户端、版本与委托 | 域模型、部署方式与数据权限边界 |

### 领域证据

- **语义**　[月报与模拟流水](../services/semantic/architecture.md#walkthrough)　·　[同组计划限制](../services/semantic/capabilities/logical-plan.md#boundary)　·　[操作字段](../services/semantic/contracts/semantic.yaml)
- **数据**　[90 天对账与流水](../services/data/architecture.md#walkthrough)　·　[计算框架](../services/data/capabilities/query-planner.md#compute)　·　[Dataset](../services/data/capabilities/dataset.md#lifecycle)　·　[操作字段](../services/data/contracts/data.yaml)
- **分析**　[方法与样本](../services/analytics/data-model.md#storage)　·　[变化与分解](../services/analytics/capabilities/descriptive.md#trend)　·　[版本契约](../services/analytics/contracts/analytics.yaml)
- **平台**　[授权与使用](../platform/capabilities/authorization.md#checks-and-approval)　·　[调用协议](../platform/contracts/README.md#dispatch)　·　[恢复控制](../platform/capabilities/orchestration.md#control)　·　[部署](../platform/README.md#deployment)　·　[支付样例](../scenarios/payment.yaml)
