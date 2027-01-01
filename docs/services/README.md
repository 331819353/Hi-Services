# 领域服务与通用能力索引

[文档首页](../README.md)　　[总体架构](../architecture/README.md) · [平台](../platform/README.md) · [Skills](../skills/README.md) · [专家组合](../agents/README.md) · [场景](../scenarios/README.md) · [建设计划](../roadmap/README.md) · [逐项评审清单](../architecture/capability-review.md#modules)

> **工程规格 v0.2**　配套[总架构 v0.4](../architecture/README.md)、[v0.4 修订决议](../architecture/revision-v0.4.md)、[业务服务详设](../README.md)与[专家 Agent 组合](../agents/README.md)。面向需要把通用能力拆为研发任务和产品验收用例的 [RDE](../roadmap/README.md#rde)，以及需要把它们配置成企业领域包的[现场交付工程师（FDE）](../roadmap/README.md#fde)。本套材料只交付设计，示例数据和回执均为模拟。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

**先做一件可以验证复用价值的事。** 用同一个 [`analytics.trend`](analytics/contracts/README.md#trend) 比较支付转化和门店缺货。两者当期都是 8%，前者从 10% 下降，后者从 4% 上升。数值算法相同，分母、风险方向、业务政策、受众和获准动作不同。只换定义与模板就能处理的部分由 FDE 在企业领域包里配置，需要新适配器类型或新增算法的部分[回流 RDE](../delivery/README.md#extension)。每一步都要能追溯谁有权使用什么结果。

**各服务页里的角色怎样读。** 十二个服务的验收页是产品验收，由 RDE 用示例领域包执行，文中的指标负责人、财务、政策负责人等在产品验收中由 RDE 产品团队按示例领域包扮演。到企业交付时，这些角色是企业协作方，定义的编写与回放由 FDE 承担，口径、政策和授权仍由企业负责人批准。方法实现、适配器类型和契约的维护始终归 RDE。

## 按手头任务选入口

| 想做的事 | 建议从哪里开始 | 读完可形成的交付物 |
| --- | --- | --- |
| 在自有 Agent 里调用领域能力 | [宿主接入](../agents/host-integration.md#paths) → [服务操作与协议映射](../agents/host-integration.md#service-api) → [领域目录](#services) | 获准操作、版本、业务参数和服务端检查，无须绑定指定 Agent |
| 确定一个服务的代码和部署边界 | [72 个模块的包路径](../engineering/service.md#layout) → [应用与领域分层](../engineering/service.md#layers) → [统一契约](../engineering/contracts.md#source) → [迁移演练](../engineering/service.md#split) | 依赖方向、注入端口、版本和唯一写入权 |
| 给团队排研发任务 | [建设顺序与责任](../roadmap/README.md#packages) → [逐工具追踪](../roadmap/traceability.md) | 工作范围、先决依赖、交付标准与验收用例 |
| 负责某个服务 | 在[服务目录](#services)选择模块、数据模型、处理流程、契约与验收 | 内部端口、业务键、状态、配置、失败恢复、可替换适配器 |
| 接入内部或外部 Agent | [调用和身份](../platform/capabilities/authorization.md#identity) → [六步字段绑定](../platform/capabilities/orchestration.md#binding) → [MCP 契约](../platform/contracts/README.md) → [24 个 Skill](../skills/README.md#skills) | 宿主可见工具、业务参数、返回与错误、强制检查和停止条件 |
| 跑一次跨服务设计评审 | [三条业务链](../scenarios/README.md) → [16 个跨域反例](../scenarios/README.md#negative) → [故障注入](../platform/acceptance.md#acceptance) | 精确输入、预期输出、禁止触发的动作和恢复方式 |
| 为一家企业配置这些能力（FDE） | [交付手册](../delivery/README.md#playbook) → [领域包内容与登记类别](../delivery/README.md#pack) → [扩展点与产品变更的界线](../delivery/README.md#extension) | 企业领域包、接入配置和交付验收记录 |
| 判断新需求要不要开发 | [客服首次响应接入卡](../roadmap/README.md#intake) → [迁移示例](../scenarios/README.md#reuse) | 判断是业务定义、服务配置、来源适配、方法扩展还是新增外部效果 |

<a id="services"></a>

## 十二个服务，七十二个可分工模块

原业务详设与工程规格已按服务合并。每个 `services/<service>/` 目录采用相同分工。

| 目录内的位置 | 查什么 | 以数据服务为例 |
| --- | --- | --- |
| `README.md` | 服务责任、业务专题与六个模块的分工 | [数据服务](data/README.md) |
| `architecture.md` | 业务样本、跨模块时序和复算过程 | [从查询到对账](data/architecture.md#walkthrough) |
| `capabilities/` | 每项通用能力的输入、处理、停止条件及验收 | [DATA-02 物理规划与编译](data/capabilities/query-planner.md) |
| `data-model.md` | 对象、业务键、存储约束及使用模块 | [`data_plan`](data/data-model.md#table-data-plan) |
| `contracts/` | MCP 调用边界、任务分支和可校验的 YAML | [`data.query`](data/contracts/README.md#query) · [字段与报文](data/contracts/data.yaml) |
| `acceptance.md` | 建设阶段、领域测试与故障恢复 | [D03](data/acceptance.md#check-d03) 提交超时 |

每个领域有 6 个主模块。编号用于定位设计责任，不要求独立部署。各服务的契约 YAML 均包含工具所属主模块、契约版本、阶段、操作类型、输入输出 JSON Schema、正例和领域错误码。按[契约目录 v0.2](../architecture/revision-v0.4.md#catalog)，目录顶层增加 `error_catalog` 与 `events`，每个工具增加执行模式 `mode`、是否可挂起 `execution` 和引用来源 `refs`。平台通用错误码对所有工具隐含适用，工具的 `errors` 只列领域码。领域内端口与受限管理接口保持在受信边界内，管理接口不进入 MCP 目录，在各服务契约页的“管理接口”一节列出。

[数据](#data) · [语义](#semantic) · [规则](#rule) · [数据加工](#processing) · [分析](#analytics) · [展示](#visualization) · [知识](#knowledge) · [质量](#quality) · [监控](#monitoring) · [决策](#decision) · [交付与执行](#action) · [记忆与反馈](#memory)

合计 **76 个领域工具、77 组领域契约，另有 5 个平台工具**。77 组领域契约中有 20 组读、42 组计算、9 组持久写入、6 组外部执行。差额来自 [`analytics.trend`](analytics/contracts/README.md#trend) 的日比率版与扩展版。各工具首次支持的阶段和使用方式见[完整追踪表](../roadmap/traceability.md)。

**执行模式**　77 组领域契约中 65 组为自主模式，获准宿主可以直接调用。12 组为托管模式，只由托管任务中的受信步骤调用，包括 6 组外部执行和 6 组影响共享对象的写入，即 `monitoring.create_monitor`、`monitoring.subscribe_event`、`monitoring.disable_monitor`、`knowledge.publish_case`、`processing.create_dataset` 和 `memory.save_verified_case`。5 个平台工具是 2 组读、3 组写，契约在[平台目录](../platform/contracts/platform.yaml)。

**主责对象**　下面每个服务的主责对象已按 v0.4 [对象主责的裁决](../architecture/revision-v0.4.md#owners)改正。一个对象只有一个主人，其他服务只保存引用。

<a id="data"></a>

## [数据服务](data/README.md)

**主责对象**　数据源与资产目录、物理结构、取数模板 `query_template_ref`、物理计划与 `query_ref` 的签发和保存、授权读取结果、快照与查询记录、Dataset 版本登记与生命周期、数据域内的来源与字段依赖。跨域血缘索引归 CP06，访问记录归 CP07。[分工与边界](../architecture/README.md#data) · [对象主责 O1–O5](../architecture/revision-v0.4.md#owners)

谁编译 SQL，什么结果要登记，何时可重用或回收。

[DATA-01 来源与资产目录](data/capabilities/catalog.md) · [DATA-02 物理规划与编译](data/capabilities/query-planner.md) · [DATA-03 读取执行与快照](data/capabilities/query-executor.md) · [DATA-04 文件读取与受限探查](data/capabilities/file-reader.md) · [DATA-05 数据集登记与生命周期](data/capabilities/dataset.md) · [DATA-06 血缘与影响查找](data/capabilities/lineage.md)

[架构与流程](data/architecture.md) · [数据模型](data/data-model.md) · [MCP 契约](data/contracts/README.md) · [契约 YAML](data/contracts/data.yaml) · [建设与验收](data/acceptance.md)

<a id="semantic"></a>

## [语义服务](semantic/README.md)

**主责对象**　指标、维度、实体及其定义规则、定义内容的评审状态、语义映射、逻辑计划 `logical_plan_ref` 及其与 `query_ref` 的关联。语义不保存物理计划状态，映射单向引用数据资产，定义的生效状态读自 CP01。[分工与边界](../architecture/README.md#semantic) · [对象主责 O1–O3、O9](../architecture/revision-v0.4.md#owners)

业务含义如何绑定事实与维度，哪些汇总可以替代明细。

[SEMANTIC-01 定义目录与发布](semantic/capabilities/definition-registry.md) · [SEMANTIC-02 术语检索与角色解析](semantic/capabilities/term-resolution.md) · [SEMANTIC-03 关系与时点推导](semantic/capabilities/inference.md) · [SEMANTIC-04 粒度与度量分解](semantic/capabilities/measure-planning.md) · [SEMANTIC-05 映射匹配](semantic/capabilities/mapping.md) · [SEMANTIC-06 逻辑计划与解释](semantic/capabilities/logical-plan.md)

[架构与流程](semantic/architecture.md) · [数据模型](semantic/data-model.md) · [MCP 契约](semantic/contracts/README.md) · [契约 YAML](semantic/contracts/semantic.yaml) · [建设与验收](semantic/acceptance.md)

<a id="rule"></a>

## [规则服务](rule/README.md)

**主责对象**　业务策略、适用条件、例外、优先级、事实包 `facts_ref`、判定记录和约束集 `constraint_set_ref`。监控和决策单向依赖规则，规则不回调。[分工与边界](../architecture/README.md#rule) · [对象主责 O7、O13](../architecture/revision-v0.4.md#owners)

同一事实如何得到可解释政策结论，试算为何不能直接执行。

[RUL-01 政策编译与静态检查](rule/capabilities/compiler.md) · [RUL-02 版本解析](rule/capabilities/version-selection.md) · [RUL-03 事实核验与绑定](rule/capabilities/fact-binding.md) · [RUL-04 条款求值与裁决](rule/capabilities/evaluation.md) · [RUL-05 评分与约束交付](rule/capabilities/scoring.md) · [RUL-06 试算、回放与差异报告](rule/capabilities/replay.md)

[架构与流程](rule/architecture.md) · [数据模型](rule/data-model.md) · [MCP 契约](rule/contracts/README.md) · [契约 YAML](rule/contracts/rule.yaml) · [建设与验收](rule/acceptance.md)

<a id="processing"></a>

## [数据加工服务](processing/README.md)

**主责对象**　变换计划与运行记录，含目标粒度、键约束和控制量。派生数据集的版本由数据服务 DATA-05 登记，血缘在提交后登记到 CP06。[分工与边界](../architecture/README.md#processing) · [对象主责 O4、O5](../architecture/revision-v0.4.md#owners)

新变换如何改变粒度，如何避免丢人群或重复金额。

[PROCESSING-01 样本契约与计划校验](processing/capabilities/plan-validation.md) · [PROCESSING-02 单表转换与去重](processing/capabilities/transform.md) · [PROCESSING-03 关系匹配](processing/capabilities/join.md) · [PROCESSING-04 聚合与透视](processing/capabilities/aggregate.md) · [PROCESSING-05 控制量、提交与保存](processing/capabilities/result-registration.md) · [PROCESSING-06 受控代码转换](processing/capabilities/sandbox.md)

[架构与流程](processing/architecture.md) · [数据模型](processing/data-model.md) · [MCP 契约](processing/contracts/README.md) · [契约 YAML](processing/contracts/processing.yaml) · [建设与验收](processing/acceptance.md)

<a id="analytics"></a>

## [分析服务](analytics/README.md)

**主责对象**　分析方法目录与统计方法版本，含监控引用的检测方法。研究设计 `study_ref`、比较与估计结果 `analysis_ref`、分析证据和适用条件。[分工与边界](../architecture/README.md#analytics) · [对象主责 O14](../architecture/revision-v0.4.md#owners)

如何确定可比样本、估计方法、计算依据和结论限制。

[ANA-01 方法目录](analytics/capabilities/method-registry.md) · [ANA-02 绑定与检查](analytics/capabilities/sample-binding.md) · [ANA-03 描述与路径计算](analytics/capabilities/descriptive.md) · [ANA-04 估计与推断](analytics/capabilities/inference.md) · [ANA-05 模型执行](analytics/capabilities/model-execution.md) · [ANA-06 结果与证据](analytics/capabilities/evidence.md)

[架构与流程](analytics/architecture.md) · [数据模型](analytics/data-model.md) · [MCP 契约](analytics/contracts/README.md) · [契约 YAML](analytics/contracts/analytics.yaml) · [建设与验收](analytics/acceptance.md)

<a id="visualization"></a>

## [展示服务](visualization/README.md)

**主责对象**　模板、论断集 `claims_ref` 与论断清单、图表、报表、看板及其内容版本和产物访问。[分工与边界](../architecture/README.md#visualization) · [对象主责 O9、O10](../architecture/revision-v0.4.md#owners)

谁保证显示单位和原始依据一致，改模板后要重查哪些对象。

[VIS-01 模板目录](visualization/capabilities/template-registry.md) · [VIS-02 内容绑定](visualization/capabilities/evidence-binding.md) · [VIS-03 图表与表格](visualization/capabilities/components.md) · [VIS-04 内容组合](visualization/capabilities/composition.md) · [VIS-05 文件适配与检查](visualization/capabilities/export.md) · [VIS-06 产物与访问](visualization/capabilities/artifact-access.md)

[架构与流程](visualization/architecture.md) · [数据模型](visualization/data-model.md) · [MCP 契约](visualization/contracts/README.md) · [契约 YAML](visualization/contracts/visualization.yaml) · [建设与验收](visualization/acceptance.md)

<a id="knowledge"></a>

## [知识服务](knowledge/README.md)

**主责对象**　有出处的业务事实、文档索引与已发布案例的发布版本。知识依赖记忆，反向不调用。案例撤回经事件 `memory.case.withdrawn` 到达。[分工与边界](../architecture/README.md#knowledge) · [对象主责 O10](../architecture/revision-v0.4.md#owners)

如何还原当时可知材料、披露冲突和撤回共享副本。

[KNOW-01 来源同步](knowledge/capabilities/source-sync.md) · [KNOW-02 内容解析与索引](knowledge/capabilities/indexing.md) · [KNOW-03 可见候选检索](knowledge/capabilities/retrieval.md) · [KNOW-04 引用解析](knowledge/capabilities/citations.md) · [KNOW-05 事实与事件](knowledge/capabilities/timeline.md) · [KNOW-06 案例发布与撤回](knowledge/capabilities/publication.md)

[架构与流程](knowledge/architecture.md) · [数据模型](knowledge/data-model.md) · [MCP 契约](knowledge/contracts/README.md) · [契约 YAML](knowledge/contracts/knowledge.yaml) · [建设与验收](knowledge/acceptance.md)

<a id="quality"></a>

## [质量服务](quality/README.md)

**主责对象**　检查要求、质量结论的签发与撤销、问题定位。质量服务只签发结论并经 `GetAttestation` 供读取，强制由消费入口调用 CP02 的 `CheckUse` 完成。[分工与边界](../architecture/README.md#quality) · [控制权 C1、C2](../architecture/revision-v0.4.md#control)

哪些证据能使这个版本用于本次任务，什么情况必须阻断。

[QUALITY-01 检查集选择](quality/capabilities/requirements.md) · [QUALITY-02 来源就绪](quality/capabilities/readiness.md) · [QUALITY-03 结构、键和覆盖](quality/capabilities/dataset-validation.md) · [QUALITY-04 独立复算与对账](quality/capabilities/reconciliation.md) · [QUALITY-05 成品证据与受众](quality/capabilities/evidence-review.md) · [QUALITY-06 判定、适用性与撤销](quality/capabilities/validity.md)

[架构与流程](quality/architecture.md) · [数据模型](quality/data-model.md) · [MCP 契约](quality/contracts/README.md) · [契约 YAML](quality/contracts/quality.yaml) · [建设与验收](quality/acceptance.md)

<a id="monitoring"></a>

## [监控服务](monitoring/README.md)

**主责对象**　监控定义与窗口、观测、检测运行记录、事故与告警状态、订阅。检测方法版本归分析服务，分级政策归规则服务，监控只保存引用。[分工与边界](../architecture/README.md#monitoring) · [对象主责 O13、O14](../architecture/revision-v0.4.md#owners)

数据延迟、业务异常、恢复和迟到更正怎样分开处理。

[MON-01 定义与窗口](monitoring/capabilities/window.md) · [MON-02 观测与完整性](monitoring/capabilities/observation.md) · [MON-03 检测与分级](monitoring/capabilities/detection.md) · [MON-04 事故与恢复](monitoring/capabilities/incident.md) · [MON-05 订阅与路由](monitoring/capabilities/subscription.md) · [MON-06 补数与更正](monitoring/capabilities/corrections.md)

[架构与流程](monitoring/architecture.md) · [数据模型](monitoring/data-model.md) · [MCP 契约](monitoring/contracts/README.md) · [契约 YAML](monitoring/contracts/monitoring.yaml) · [建设与验收](monitoring/acceptance.md)

<a id="decision"></a>

## [决策服务](decision/README.md)

**主责对象**　问题版本 `problem_ref`、情景、搜索结果 `search_ref`、风险与财务评估、建议 `decision_ref` 和业务选择 `choice_ref`。约束集归规则服务，决策只做求解器投影。[分工与边界](../architecture/README.md#decision) · [对象主责 O7、O8](../architecture/revision-v0.4.md#owners)

如何判断可行、无解、未知或已证最优，谁作最后选择。

[DEC-01 问题登记和绑定](decision/capabilities/problem.md) · [DEC-02 约束与判定](decision/capabilities/constraints.md) · [DEC-03 情景计算](decision/capabilities/simulation.md) · [DEC-04 候选生成与优化](decision/capabilities/optimization.md) · [DEC-05 财务、风险与比较](decision/capabilities/assessment.md) · [DEC-06 方案登记与复核](decision/capabilities/decision-record.md)

[架构与流程](decision/architecture.md) · [数据模型](decision/data-model.md) · [MCP 契约](decision/contracts/README.md) · [契约 YAML](decision/contracts/decision.yaml) · [建设与验收](decision/acceptance.md)

<a id="action"></a>

## [交付与执行服务](action/README.md)

**主责对象**　目标能力目录、交付意图 `intent_ref` 的登记与保存、操作账与一次性批准的占用入口、外部操作和回执。编排器只是意图的提交方。[分工与边界](../architecture/README.md#action) · [对象主责 O6](../architecture/revision-v0.4.md#owners)

如何避免重复生效，受理、送达、建单和预算配置分别证明什么。

[ACT-01 目标能力目录](action/capabilities/target-registry.md) · [ACT-02 意图与授权核验](action/capabilities/command-validation.md) · [ACT-03 操作登记与并发](action/capabilities/operation-ledger.md) · [ACT-04 目标提交](action/capabilities/dispatch.md) · [ACT-05 回执与对账](action/capabilities/reconciliation.md) · [ACT-06 撤权与补救](action/capabilities/remediation.md)

[架构与流程](action/architecture.md) · [数据模型](action/data-model.md) · [MCP 契约](action/contracts/README.md) · [契约 YAML](action/contracts/action.yaml) · [建设与验收](action/acceptance.md)

<a id="memory"></a>

## [记忆与反馈服务](memory/README.md)

**主责对象**　授权范围内的任务经验、偏好、反馈、效果记录、案例候选和撤回事件的发布。评测集归 CP08，删除与撤回的受理入口是平台治理流程。[分工与边界](../architecture/README.md#memory) · [对象主责 O10–O12](../architecture/revision-v0.4.md#owners)

哪些内容可跨任务保留，何时可以成为共享案例。

[MEM-01 留存与复用许可](memory/capabilities/retention.md) · [MEM-02 摘要与显式偏好](memory/capabilities/context.md) · [MEM-03 召回与历史索引](memory/capabilities/recall.md) · [MEM-04 反馈与处置](memory/capabilities/feedback.md) · [MEM-05 措施复盘](memory/capabilities/outcome.md) · [MEM-06 候选与撤回](memory/capabilities/case-governance.md)

[架构与流程](memory/architecture.md) · [数据模型](memory/data-model.md) · [MCP 契约](memory/contracts/README.md) · [契约 YAML](memory/contracts/memory.yaml) · [建设与验收](memory/acceptance.md)

身份、编排、预算、审计与版本等共用机制见[平台模块索引](../platform/README.md#modules)。定义的生效状态、跨域血缘索引、访问与调用记录、评测集分别归 CP01、CP06、CP07 和 CP08。全部 80 个模块的工作包与阶段归属见[模块追踪](../roadmap/traceability.md#module-map)。
