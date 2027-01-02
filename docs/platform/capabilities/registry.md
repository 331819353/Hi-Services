# CP01　能力目录与发布

[文档首页](../../README.md) / [平台设计](../README.md)　　[平台模块](../README.md#modules) · [跨服务契约](../contracts/README.md) · [平台验收](../acceptance.md) · [领域服务](../../services/README.md) · [CP01 工程边界](../../engineering/control.md#cp01)

## 如何在同一业务日选中唯一的定义和依赖？

按业务时点选有效发布，再锁定整组依赖。对支付日报重跑时，保留原计划版本和当时的口径。若月度金额在目标宿主上只匹配日比率 v1，停止比较，仅返回已通过相应用途检查的获准月度汇总。领域完成内容评审并批准后，把精确版本登记到本模块。[CP08](evaluation.md)提交针对候选清单的发布评测结论。发布批准完成后，目录服务复核条件并切换生效绑定。

| 交接项 | 约定 |
| --- | --- |
| 权威对象与主要入口 | 登记类别、领域已批准版本的登记、工具契约、依赖清单、生效状态与生效选择。内部 `ResolveRelease`，公开工具 [`platform.list_refs`](../contracts/README.md#platform-tools) |
| 不归本模块的内容 | 定义的内容及其 `DRAFT`、`IN_REVIEW`、`APPROVED` 归各领域。本模块不提供草稿和内容评审命令 |
| 领域必须提供的内容 | 已批准的精确版本及内容摘要、校验配置、服务兼容范围、业务生效时间和迁移办法 |
| 失效时怎样处理 | 无唯一有效版本就不绑定 |
| 产品侧（RDE）需要提供的接口或机制 | 工具和 Skill 版本、归属、输入输出、依赖、权限、退役状态 |
| 首期可用的实现方式 | 代码库清单与自动校验，后续增加搜索及自助接入 |

按 [v0.4 修订决议](../../architecture/revision-v0.4.md#owners)的 O9、[R3–R4](../../architecture/revision-v0.4.md#closure)、[C5](../../architecture/revision-v0.4.md#control) 和 [P9](../../architecture/revision-v0.4.md#protocol) 修订。[领域包](#packs)与[行业中立检查](#neutrality)按 [D3、D4、D7](../../architecture/revision-v0.4.md#delivery) 增补。

**协作模块**　[CP08 评测与变更](evaluation.md) · [CP03 任务编排](orchestration.md)

<a id="registry"></a>

## 版本清单与发布选择

版本清单在本模块登记。变更前选取哪些回放样本、何时阻断放行以及回滚后处置哪些运行，见[CP08 评测与变更](evaluation.md)。

<a id="states"></a>

### 内容状态与生效状态各有一个主人

| 状态 | 主人 | 取值 | 谁能改 |
| --- | --- | --- | --- |
| 内容状态 | 定义所属的**领域** | `DRAFT`、`IN_REVIEW`、`APPROVED` | 领域的受限管理接口。作者、评审人和批准人都在领域内登记 |
| 生效状态 | **CP01** | `ACTIVE`、`RETIRED`、`REVOKED` | CP01 的受限管理接口 `ActivateRelease`、`RetireOrRevoke`、`RollbackBinding` |

领域只把 `APPROVED` 的精确版本登记到 CP01。已登记而尚未生效的版本在 CP01 只是“已登记”，不是一个生效状态，也不对调用方可见。领域工具需要返回生效状态时读自 CP01，不在本域另存一份。CP01 不保存可编辑的定义内容，只保存内容引用与摘要。

<a id="kinds"></a>

### 登记类别

每个 `definition` 类引用都要有登记类别。类别在 `cp_kind` 登记主人服务和对应的领域表。类别一律写作 `主人服务.类别`，小写加下划线，与各服务目录 `refs` 中的 `source` 逐字相同。

下表是完整清单，共 56 个类别。前 54 个出现在十三份目录的 `refs` 中，后 2 个只由平台内部和令牌声明使用。主人服务保存内容和内容状态，CP01 只保存登记与生效状态。

<a id="discoverability"></a>

**可发现性规则。** 类别能否经 `platform.list_refs` 发现，按下面三档登记在 `cp_kind`，表的最后一列逐类别给出。三档之外没有第四种。

| 档 | 规则 | 适用类别 |
| --- | --- | --- |
| 是 | 返回调用者当前用途获准、生效状态为 `ACTIVE` 的版本。已登记未生效、`RETIRED` 和 `REVOKED` 的版本不返回 | 不含敏感范围的定义，如口径、方法、检查要求、模板 |
| 受限 | 在“是”的基础上，只返回调用者有权**使用**的条目，并且只给出引用、名称、版本、标题和限制码。成员名单、接收人、连接信息、目标地址、凭据引用和策略规则正文一律不返回，也不能用过滤条件探测 | 含敏感范围的类别：`platform.audience`、`platform.access_policy`、`data.source`、`data.dataset_space`、`knowledge.source`、`action.target`、`action.target_workflow`、`action.template`、`monitoring.route`、`decision.choice` |
| 否 | 纯内部类别，不是工具入参，`platform.list_refs` 对它返回 `REF_KIND_UNKNOWN`，不向模型暴露 | `platform.skill`、`platform.expert_template` |

消费方是 `managed` 工具的类别，只对流程配置人和受信步骤返回。每次调用都经 `Authorize` 判定并按调用者的用途过滤，结果不缓存到其他主体。


| 类别 | 主人 | 对应的领域表或对象 | 常见引用字段 | `platform.list_refs` 可发现 |
| --- | --- | --- | --- | --- |
| `semantic.metric`、`semantic.dimension`、`semantic.entity`、`semantic.domain`、`semantic.topic`、`semantic.population`、`semantic.relation`、`semantic.time_window` | semantic | [`semantic_object`](../../services/semantic/data-model.md#table-semantic-object)，按类型区分 | `metric_ref`、`dimension_refs`、`object_ref`、`domain_ref`、`topic_ref`、`population_ref`、`time_condition_ref`、`expansion_ref`、`window_ref` | 是 |
| `data.source`、`data.asset` | data | [`data_source`、`data_asset`](../../services/data/data-model.md#table-data-source) | `source_ref`、`asset_ref` | 受限。`data.source` 只返回调用者有权使用的来源的名称与版本，不返回连接信息、账户和库表清单。`data.asset` 按资产的读策略过滤 |
| `data.object`、`data.file` | data | [`data_object_version`](../../services/data/data-model.md#table-data-object-version)。登记文件版本是其中一种 | `object_ref`、`file_ref` | 是 |
| `data.query_template`、`data.parse_profile` | data | [`data_query_template`、`data_parse_profile`](../../services/data/data-model.md#table-data-query-template)。取数模板归 DATA-02 | `query_template_ref`、`parse_profile_ref` | 是 |
| `data.dataset_space` | data | [`data_dataset`](../../services/data/data-model.md#table-data-dataset) 登记的保存目标空间 | `target_space_ref` | 受限。只返回调用者有权写入的目标空间，不返回空间成员 |
| `processing.spec` | processing | [`processing_spec`](../../services/processing/data-model.md#table-processing-spec) | `spec_ref` | 是 |
| `processing.exclusion_rule`、`processing.output_contract`、`processing.parameter_set`、`processing.environment` | processing | [`processing_definition`](../../services/processing/data-model.md#table-processing-definition)，按种类区分 | `exclusion_ref`、`output_contract_ref`、`parameter_set_ref`、`environment_ref` | 是 |
| `processing.predicate`、`processing.formula`、`processing.missing_policy`、`processing.retention_rule` | processing | [`processing_definition`](../../services/processing/data-model.md#table-processing-definition) 的四种可复用规则。一次性表达式不登记 | `steps[].predicate_ref`、`steps[].formula_ref`、`steps[].policy_ref`、`steps[].retention_rule_ref` | 是 |
| `processing.package` | processing | [`processing_package`](../../services/processing/data-model.md#table-processing-package) | `package_ref` | 是 |
| `quality.requirement` | quality | [`quality_requirement`](../../services/quality/data-model.md#table-quality-requirement) | `requirement_ref` | 是 |
| `quality.alignment`、`quality.tolerance` | quality | [`quality_alignment`、`quality_tolerance`](../../services/quality/data-model.md#table-quality-alignment) | `alignment_ref`、`tolerance_ref` | 是 |
| `analytics.method` | analytics | [`analysis_method`](../../services/analytics/data-model.md#table-analysis-method)。监控、质量和记忆引用同一类别 | `method_ref` | 是 |
| `analytics.model` | analytics | [`analysis_model_release`](../../services/analytics/data-model.md#table-analysis-model-release)。训练与发布走治理流程 | `model_ref` | 是 |
| `analytics.path`、`analytics.cohort`、`analytics.backtest_plan`、`analytics.taxonomy`、`analytics.sampling_plan` | analytics | [`analysis_definition`](../../services/analytics/data-model.md#table-analysis-definition)，按类别区分。`analytics.path` 只指漏斗的步骤路径 | `path_ref`（仅 `analytics.funnel`）、`cohort_ref`、`backtest_ref`、`taxonomy_ref`、`sampling_ref` | 是 |
| `rule.policy`、`rule.scorecard` | rule | [`rule_version`](../../services/rule/data-model.md) | `rule_ref`、`rule_id`、`candidate_rule_ref`、`baseline_rule_ref`、`scorecard_ref` | 是 |
| `visualization.template` | visualization | [`visualization_template`](../../services/visualization/data-model.md#table-visualization-template)。缺省时由服务端按产物类型选默认模板 | 展示工具入参的 `template_ref` | 是 |
| `visualization.filter_contract` | visualization | 展示数据模型的 `FilterContract` 版本对象 | `filter_contract_ref` | 是 |
| `knowledge.source` | knowledge | [`know_source`](../../services/knowledge/data-model.md#table-know-source) | `source_refs` | 受限。只返回调用者可检索的来源，不返回同步凭据与目录结构 |
| `monitoring.definition` | monitoring | [`monitor_definition`](../../services/monitoring/data-model.md#table-monitor-definition) 的候选内容版本 | `definition_ref` | 是。消费它的工具是 `managed`，只对流程配置人和受信步骤返回 |
| `monitoring.detector` | monitoring | [`monitor_detector`](../../services/monitoring/data-model.md#table-monitor-detector) | `detector_ref` | 是 |
| `monitoring.route` | monitoring | [`monitor_route_definition`](../../services/monitoring/data-model.md#table-monitor-route-definition) | `route_ref` | 受限。只对流程配置人和受信步骤返回其有权使用的路由，给出名称与版本，不返回接收人和成员明细 |
| `decision.solver` | decision | [`decision_solver`](../../services/decision/data-model.md#table-decision-solver) | `solver_ref` | 是 |
| `decision.problem_template` | decision | [`decision_problem_template`](../../services/decision/data-model.md#table-decision-template)，只发布模板，问题实例由 DEC-01 绑定 | `problem.template_ref` | 是 |
| `decision.cost_basis`、`decision.risk_profile` | decision | [`decision_cost_basis`](../../services/decision/data-model.md#table-decision-cost-basis)、[`decision_risk_profile`](../../services/decision/data-model.md#table-decision-risk-profile) | `cost_basis_ref`、`risk_profile_ref` | 是 |
| `decision.choice` | decision | [`decision_choice`](../../services/decision/data-model.md#table-decision-choice)。由 DEC-06 经 `RegisterChoice` 登记。`platform.resolve_task` 仅回传人工选择 | `choice_ref` | 受限。只列调用者有权查看的选择。执行入口只接受它 |
| `action.target`、`action.target_workflow` | action | [`action_target_version`](../../services/action/data-model.md#table-action-target-version) | `target_ref`、`project_ref`、`target_workflow_ref` | 受限。只对流程配置人和受信步骤返回其有权使用的目标，给出名称与版本，不返回目标地址、成员和凭据引用 |
| `action.template` | action | [`action_template_version`](../../services/action/data-model.md#table-action-template-version)，归属某个目标能力版本。由监控订阅引用 | 订阅入参的 `template_ref` | 受限。只返回调用者有权使用的目标名下的模板 |
| `platform.audience`、`platform.access_policy` | platform，CP02 | [`cp_audience_version`、`cp_access_policy_version`](authorization.md#definition-tables)，归 CP02 授权判定组。成员与规则正文只在 CP02 内解析 | `audience_ref`、`proposed_audience_ref`、`access_policy_ref` | 受限。只返回调用者获准使用的受众与策略的名称、版本和标题，不返回成员名单与策略规则正文 |
| `platform.workflow` | platform，CP01 | `cp_definition` 与 `cp_revision`。清单见[具名流程登记表](../../engineering/workflow.md#registry)，共 11 个。具名流程必须列出 `skill_refs` 及版本 | `platform.submit_task` 的 `workflow_ref` | 是，只向接入绑定登记了可提交该流程的调用者列出。版本经 CP01 生效绑定解析 |
| `platform.skill` | platform，CP01 | `cp_definition` 与 `cp_revision`。清单见 [Skill 登记表](../../skills/README.md#registry)，共 24 个。内容是 Skill 的 `manifest.yaml` | 流程、模板与场景里的 `skill_refs` | 否。不是工具入参，不向模型暴露。主版本引用经 CP01 生效绑定解析到包版本 |
| `platform.expert_template` | platform，CP01 | `cp_definition` 与 `cp_revision`。清单见[专家模板登记](../../agents/README.md#templates) | 委托令牌声明、流程定义和场景里的 `template_ref` | 否。由授权端写入令牌，不是工具入参，不向模型暴露。经 CP01 生效绑定解析 |

**选择记录的例外。** `decision.choice` 登记的是受限引用类别。具体选择由 [DEC-06](../../services/decision/contracts/README.md#admin)在建议范围内登记、替换和撤回，不由 FDE 写进领域包，不经过产品版本发布。CP01 的 `ListRefs` 只投影 DEC-06 确认可用、当前且获准的选择为 `ACTIVE`。托管执行从受信选择步骤取确切引用，按目标、业务期、代次和撤回状态重验，不能用列表首项代选。历史复盘按原记录另行授权。

**四种模板互不通用。** 委托令牌声明里的 `template_ref` 指专家模板，类别 `platform.expert_template`。展示工具入参的 `template_ref` 指报告或图表模板，类别 `visualization.template`。监控订阅入参的 `template_ref` 指交付模板，类别 `action.template`。内联决策问题的 `problem.template_ref` 指 `decision.problem_template`。令牌的 `purpose` 与 `template_ref` 声明由 [CP02 入口流水线](authorization.md#entry-claims)取交集，工具入参不能改写它们。

`path_ref` 有两种来历。`analytics.attribution` 的 `path_ref` 是 `result` 类，由 `semantic.get_metric_relationship` 的输出提供，不登记类别。`analytics.funnel` 的 `path_ref` 是已发布的漏斗步骤路径，类别 `analytics.path`。

各目录 `refs` 中所有 `definition` 类的 `source` 都须逐字匹配 `cp_kind` 中的类别名。调用方用 `platform.list_refs` 按类别发现获准版本，只返回 `ACTIVE` 且对调用者当前用途获准的版本。标为“受限”的类别只返回调用者有权使用的条目且不暴露成员明细，标为“否”的两个类别不是工具入参，不经 `platform.list_refs` 列出，规则见[可发现性规则](#discoverability)。

**三张平台登记表**　`platform.skill`、`platform.workflow` 和 `platform.expert_template` 的条目分别登记在 [Skill 登记表](../../skills/README.md#registry)、[具名流程登记表](../../engineering/workflow.md#registry)和[专家模板登记](../../agents/README.md#templates)。三者都由 `ResolveRelease` 按环境、用途和业务时点经生效绑定解析成精确版本，运行开始时锁定。Skill 与专家模板不经 `platform.list_refs` 向模型暴露。具名流程是 `platform.submit_task` 的入参，获准提交者可以用 `platform.list_refs` 发现，与[平台目录](../contracts/platform.yaml)里 `workflow_ref` 的 `refs` 声明一致。流程的 `template_ref` 与 `skill_refs` 必须分别在另两张表登记，否则不能发布。

<a id="packs"></a>

### 领域包是一组登记类别下的版本集合

按[产品与交付分层裁决](../../architecture/revision-v0.4.md#delivery)的 D3、D4 和 D7 增补。领域包的结构、工具链和交付流程见[交付与领域包](../../delivery/README.md#pack)。以下机制为设计，尚未实现。

**领域包不是新的登记类别。** 它是上表已有类别下一组精确版本的集合，外加一份清单 `pack.yaml`。包内每一项的内容和内容状态仍归该类别的主人服务，生效状态仍归本模块。包里出现 `cp_kind` 中不存在的类别时拒绝登记。新增类别是产品变更，由 RDE 完成，FDE 不能在现场新增。

**经同一发布流程生效。** 领域包没有单独的发布通道。包内各项先在所属领域走完 `DRAFT → IN_REVIEW → APPROVED`，再逐项经 `RegisterApproved` 登记。包清单经 `SubmitPackRelease` 形成一份候选清单，此后与其他候选清单一样，经 CP08 评测、`RecordReleaseApproval` 和 `ActivateRelease` 生效，经 `RollbackBinding` 回退。作者与批准人分离的要求不变，FDE 只能作为作者提交。

| 对象 | 本模块保存什么 | 校验 |
| --- | --- | --- |
| 包清单 | `cp_pack`：`pack_ref`、包类型（`sample` 或 `enterprise`）、包版本、`product_compat`、依赖声明、所有者、允许的环境、逐项清单及其摘要、清单摘要 | 清单摘要与逐项摘要一致。同名同版本异摘要拒绝。`sample` 类型只能激活到非生产环境 |
| 兼容范围 | `product_compat` 与[产品发布清单的版本](../../engineering/README.md#release) | 登记、激活和产品升级前各比对一次。不满足时分别拒绝登记、把候选留在待启用、不开始升级 |
| 依赖声明 | 包用到的登记类别、工具及主版本、适配器类型、引用的产品自带定义 | 类别在 `cp_kind` 存在。工具主版本可用且未退役。产品自带定义能解析到 `ACTIVE` 版本 |
| 来源标记 | `cp_definition` 的来源，取 `product` 或某个 `pack_ref` 的名称 | 领域包不得登记或覆盖来源为 `product` 的定义，也不得覆盖其他包的定义。只能引用它们 |

包级操作有三个，都是 `hi-api` 的受限管理接口，不进入 MCP 目录，由[领域包工具链](../../delivery/README.md#toolchain)调用。

| 操作 | 输入与约束 | 成功结果或失败处理 |
| --- | --- | --- |
| `ValidatePack` | 包清单与逐项摘要 | 校验清单结构、`product_compat`、依赖声明、来源标记和命名空间。返回逐项错误路径，不登记 |
| `PlanPackRelease` | 包清单、内容摘要与受控读取位置、目标环境、预期绑定代次 | 预演。按[预演约定](../../delivery/README.md#preview)调用内容所属方的只读校验，再按 `ValidateRegistration` 的校验规则检查候选依赖，返回将登记的版本、将切换的绑定、受影响的流程与模板、所需的批准角色。不登记、不生效 |
| `SubmitPackRelease` | 包清单、已登记的各项 `revision_ref`、目标环境、请求键 | 核对包内各项均已登记且摘要一致后生成候选清单，返回 `release_ref`。有任一项未登记或摘要不符时拒绝。按部署、环境、范围和请求键防重。相同候选摘要的同次重试返回原引用，同键异摘要拒绝。仅包摘要相同不能跨环境复用候选 |

**升级兼容。** [版本、修订与弃用](#compat)的规则同样保护领域包。产品升级不得使已生效的领域包失效。破坏性变更只随产品主版本出现，并且必须带迁移说明和可执行的迁移检查。升级前检查读取部署中全部已生效的包，任一包的 `product_compat` 不覆盖目标版本时升级不开始，步骤见[升级与兼容](../../delivery/README.md#upgrade)。

<a id="neutrality"></a>

**行业中立规则是目录检查项。** 产品核心的工具名、字段名、枚举、错误码、事件、登记类别、通用 Skill 和产品级专家原型不得出现行业词。行业内容只能出现在示例值、示例领域包和企业领域包里。目录检查按下表执行，任一项不通过即检查失败。

| 检查 | 对象 | 不通过的例子 |
| --- | --- | --- |
| 类别名中立 | `cp_kind` 的全部类别名 | 出现以某个行业的业务对象命名的类别 |
| 契约标识中立 | 十三份目录中的工具名、字段名、枚举值、错误码和事件类型 | 规则入参以某个行业的活动名称作字段名 |
| 产品自带定义中立 | 来源为 `product` 的 Skill、专家原型、方法和默认模板的名称与正文 | 通用 Skill 正文写死某个行业的指标名 |
| 包不进入产品命名空间 | 领域包清单与逐项内容 | 包声明新的工具名、登记类别、错误码、事件类型，或覆盖来源为 `product` 的定义 |

行业词表由 RDE 维护，随契约检查执行。示例值、`packs/` 下的示例领域包和企业领域包不在前三项的检查范围内。

### 定义、发布、运行和结果分开存

一项指标可以有多个定义版本。它的一次发布绑定兼容的映射、方法、工具和检查集。每次运行引用确定的发布清单，并补录当时读到的真实快照。发布清单不提前假定未来数据都已到齐。

以下为关系模型建议。所有业务键、唯一性和外键都带 `tenant_id`。`ref` 代表精确版本，允许外部标识为不透明字符串。逻辑键不依赖展示名或 URL。时间字段用带时区的时间戳，业务日历另存 IANA 时区。

| 逻辑表 | 主键与常用字段 | 唯一性、索引及写入约束 |
| --- | --- | --- |
| `cp_kind` | 登记类别 `主人服务.类别`、主人服务、对应的领域表、可发现性档位（是、受限、否）及受限时可返回的字段 | 类别名唯一。新增类别是管理操作，不由领域运行时创建 |
| `cp_definition` | `definition_id`，登记类别、稳定名称、所属域、所有者、敏感级别、来源（`product` 或所属领域包的名称） | 域内类别和稳定名称唯一，另建别名表处理重名与歧义。来源登记后只读，[领域包](#packs)不得覆盖来源为 `product` 的定义 |
| `cp_pack` | `pack_ref`，包类型、包版本、`product_compat`、依赖声明、所有者、允许的环境、逐项清单与清单摘要 | 包名称与版本唯一，清单登记后只读。只保存清单与摘要，不保存定义内容。见[领域包](#packs) |
| `cp_revision` | `revision_ref`，定义 ID、序号、Schema 版本、内容引用及摘要、领域批准记录的引用、生效状态、有效区间、记录时间、`row_version` | 同一定义和序号唯一。只接受领域已批准的版本，登记后内容摘要只读。不保存内容状态。生效状态变化附加审计 |
| `cp_dependency` | 使用方版本、依赖角色、被依赖版本、是否必需、兼容约束 | 同一来源、角色和目标唯一，按目标反查。发布前验证无非法环 |
| `cp_release_approval` | `approval_ref`，发布清单与摘要、批准角色、批准人、结论、理由、时间、到期 | 只记录“是否让这份清单生效”的发布批准，不记录定义内容的评审。按清单、冻结摘要、角色和批准人去重。作者与发布批准人分离 |
| `cp_release` | `release_ref`，环境、兼容矩阵、清单摘要、变更单、发布评测结论 `release_eval_ref` 与回滚点 | 同一清单与作用范围重复登记返回既有引用。已发布清单不可改写 |
| `cp_binding` | 作用域、对象、契约主版本、流量组、业务有效区间、记录有效区间、发布引用、代次 | 同一记录时点内，按完整选择键锁定并排除业务区间重叠。保存旧代次供历史核对 |

领域表保存领域定义的真实内容和内容状态。平台索引保存版本、发布批准、依赖的引用和生效状态。若领域已有发布系统，接入时复用其版本和内容状态，平台只登记已批准的精确版本，避免双写两个可编辑事实来源。

### 一次定义变更的内部操作

| 操作 | 输入与约束 | 成功结果或失败处理 |
| --- | --- | --- |
| `RegisterApproved` | 登记类别、稳定名称、精确版本、内容引用与摘要、Schema 版本、领域批准记录的引用、适用范围、请求键 | 向领域回查该版本确为 `APPROVED` 且摘要一致后登记，返回 `revision_ref` 和 `row_version`。内容状态不是 `APPROVED`、类别未登记或同版本异摘要时拒绝。重复同摘要返回原登记 |
| `ValidateRegistration` | 已登记版本、依赖图、权限模板和标准样例 | 验证类型、单位、时效、依赖、输入输出及反例。返回逐项错误路径，不激活 |
| `RecordReleaseApproval` | 独立的发布批准身份、清单摘要、结论与期限 | 只决定清单能否生效。驳回保留原记录，清单变化须重新批准 |
| `ActivateRelease` | 精确清单、环境、范围、有效区间、预期绑定代次 | 锁定同一绑定，复核依赖、领域批准、发布批准与 `release_eval_ref`，事务内更新绑定代次，把清单中的版本置为 `ACTIVE` 并登记 `platform.definition.activated` 事件。冲突不覆盖 |
| `ListRefs` | 登记类别、可选过滤、`limit` 与 `cursor` | 公开为 `platform.list_refs`。只列调用者获准选择的 `ACTIVE` 版本。类别未登记返回 `REF_KIND_UNKNOWN` |
| `ResolveRelease` | 主体与用途、登记类别与稳定名称、环境、业务时点、可知截止、客户端契约集合 | 请求与响应见[控制端口目录](../contracts/README.md#ports)。返回唯一适用且获准的版本清单和限制。业务角色有歧义时澄清。绑定冲突或无兼容版本时停止，由发布负责人修正 |
| `RetireOrRevoke` | 版本、原因、受影响范围、预期代次及补救要求 | 退役阻止新绑定，撤销立即阻止相关消费和执行。登记待复核依赖清单，发布 `platform.definition.retired` 或 `platform.definition.revoked` |
| `RollbackBinding` | 前一稳定版本、兼容性结果、撤权清单和当前代次 | 重新验证旧版适用且未被撤销后建立新绑定记录。历史运行与已生效操作不倒退 |

<a id="transitions"></a>

一个版本先在领域内走完 `DRAFT → IN_REVIEW → APPROVED`，再在 CP01 走 `ACTIVE → RETIRED`，任一生效状态都可进入 `REVOKED`。前半段的每条迁移由领域在自己的数据模型页写明入口。后半段的入口如下，没有列出的迁移不存在。

| 迁移 | 入口 | 条件 |
| --- | --- | --- |
| 领域 `APPROVED` → CP01 已登记 | 管理接口 `RegisterApproved` | 领域发布负责人调用。CP01 回查内容状态与摘要 |
| 已登记 → `ACTIVE` | 管理接口 `ActivateRelease`。追溯生效时同一接口 | 依赖、领域批准、发布批准和 `release_eval_ref` 均有效，绑定代次匹配 |
| `ACTIVE` → `RETIRED` | 管理接口 `RetireOrRevoke`。计时器，有效区间到期或弃用并存窗口结束 | 不再给新任务绑定，在途运行按兼容范围核实 |
| `ACTIVE`、`RETIRED` → `REVOKED` | 管理接口 `RetireOrRevoke`，含 CP08 的关键回归冻结请求。事件 `processing.package.revoked`，领域撤回受审转换包的批准 | 立即阻止相关消费和执行，提高失效代次 |
| 绑定回到前一稳定版本 | 管理接口 `RollbackBinding` | 建立新绑定记录，不改写历史。被撤销的版本不能借此恢复 |
| 已登记 → 注销 | 管理接口 `RetireOrRevoke` | 尚未生效的登记被领域撤回批准时注销，不产生生效事件 |

曾经退役的版本若需再启用，应由领域对不可变内容重新批准并形成新的登记与发布。`REVOKED` 是终态。领域内容被改回草稿不会改变已登记版本，因为登记的是不可变的精确版本。此流程只约束平台生效资格。领域内规则的业务生效、Dataset 的 `READY` 和操作的 `SUCCEEDED` 分别判断。

<a id="boundary"></a>

### 追溯生效与历史重放

`ResolveRelease` 同时接收业务时点和当时可知截止。先按当前权限限定环境和可选契约，再按稳定对象、明确的适用域和预分配流量组检索两段左闭右开区间。灰度归组在首个步骤前按获批规则确定并记入运行清单，不能在每次重试时抽取。仅当策略显式允许并且没有专属绑定，才查默认组。同优先级多解、依赖失效或图中出现未允许的环，一律停止自动选择。

追溯修订时，在同一事务中关闭旧绑定的记录区间、分割受影响的业务区间并追加下一代绑定和失效事件。只替换绑定，不改动旧清单。重放原答复固定原清单与快照，按新口径回算另建运行，记录两者差异。审计可说明旧版当时为何入选，当前撤销仍禁止取数。

`ActivateRelease` 同时核验绑定代次、[评测证据](evaluation.md#boundary)、发布批准与依赖现状。若校验后依赖切换，本地按依赖代次条件提交。分库场景使用版本所有者提供的有效期和撤销校验，无法证明仍有效时将候选留在待启用状态。

### 方法发布和宿主绑定独立变更

[方法包](../../skills/README.md#portable)登记标准操作依赖。Skill 的 `manifest.yaml` 是方法前置条件与核验要求的唯一来源，按 `platform.skill` 类别登记版本。具名流程按 `platform.workflow` 类别登记，它的 `workflow.yaml` 必须列出 `skill_refs` 及精确版本，发布前校验流程片段的 `requires` 与这些清单[生成的结果一致](orchestration.md#method-source)。平台单独登记宿主及环境、受信客户端、业务模板或指定操作、允许的版本集合、输出范围、接入适配修订、审核和有效期。每个部署使用独立绑定。适配器按绑定解析宿主本地名称，标准契约的身份始终由领域操作名和版本决定。

禁用某宿主时停用相应绑定，撤销该宿主的访问并核对在途操作。其他绑定与方法发布版本不随之失效。若撤销的是公共方法本身，则按实际依赖反查受影响的所有宿主。启用新宿主前以[跨宿主验收](../acceptance.md#hosts)核对相同契约及拒绝路径。

### 清单示例与兼容检查

```yaml
release_ref: release_stock_review@1
environment: evaluation
scope_ref: pilot_stores@1
owner_ref: inventory_operations
effective_from: "2026-06-01T00:00:00+08:00"
metric_ref: stockout_rate@1
mapping_ref: stock_daily_mapping@1
input_grain: [business_date, store_group]
method_ref: rate_difference@1
required_checks: [stock_source@1, stock_pairs@1, stock_calc@1]
required_contracts:
  - {name: semantic.generate_query, version: 1}
  - {name: data.query, version: 1}
  - {name: analytics.trend, version: 1}
  - {name: quality.check_readiness, version: 1}
  - {name: quality.validate_dataset, version: 1}
  - {name: quality.validate_calculation, version: 1}
external_delivery: deny
```

这里绑定的是**指标和分组都已确定**的比较步骤，允许展示两个核准日期的数字。可按[六步字段绑定](orchestration.md#binding)把检查集分别交给来源、结果键与计算复核。交付报告还需加载展示与证据复核。配置订阅和创建工单需要独立的授权流程。`evaluation` 环境只接受模拟外部目标。清单里的时间是演示的业务生效下界，不表示何时完成真实评审。

| 变更 | 发布策略与验证 |
| --- | --- |
| 修正展示文案 | 使用新模板版本，复用仍相容的计算，对新内容做证据与受众核验 |
| 增加可选返回字段 | 兼容变更，记入工具的 `revision`。消费方应忽略未知输出字段。旧宿主确实拒绝额外字段时，在其绑定上继续提供原投影 |
| 缺货定义从库存等于零改成低于安全线 | 新指标或定义版本，重新确定时间、门店选择、样本、对账和预警范围。旧版报告仍可解释 |
| 从按日比例扩展到月度金额 | 宿主选择 [`analytics.trend`](../../services/analytics/contracts/README.md#trend) 的版本 2，旧版比较保留。金额差用最小货币单位的 `delta_minor` |
| 新增供应商接口 | 连接器完成类型、快照、超时、成本和权限对照测试后登记。语义映射重新证明可比性 |
| 需要写入补货系统 | 新动作单独评审目标能力、审批、幂等和确认标准。登记工单的许可不覆盖采购 |

发布时保存环境、版本、宿主与契约兼容矩阵、样例基准、例外及批准时间。先隔离回放，再启用只读范围，之后才考虑有外部效果的分支。回滚先冻结新增影响，再逐笔核对未决操作。

<a id="compat"></a>

### 版本、修订与弃用

| 规则 | 内容 |
| --- | --- |
| 输入严格 | 服务端拒绝未知字段、未登记的枚举值和类型不符的入参，返回 `INVALID_ARGUMENT`。不猜测、不静默丢弃 |
| 输出宽容 | 消费方忽略不认识的输出字段。遇到不认识的枚举值按不可用处理 |
| 兼容变更 | 新增可选输出字段、放宽输出的可选性说明、补充描述。主版本不变，工具的 `revision` 加一，缺省为 1 |
| 破坏性变更 | 删除或改名字段、收紧输入、新增必填输入、改变语义、单位、空值含义、错误处理或副作用。需要新的主版本 `version` |
| 弃用通知 | 先在 CP01 把旧版本标为弃用并写明替代版本与截止日，向已绑定的宿主和流程负责人发通知 |
| 并存窗口 | 新旧主版本并存不少于一个发布周期且不少于 90 天，取较长者 |
| 退役 | 旧版本调用量归零或并存窗口到期后进入 `RETIRED`。安全原因的撤销不受窗口限制，直接 `REVOKED` |

**首个生产激活之前**　在 CP01 出现首个生产环境的激活记录之前，各工具的 v1 可以就地修订，不为未上线的 v1 保留兼容，也不累加 `revision`。`analytics.trend` 的 v1 与 v2 并存关系保留。首个生产激活之后，一律按上表执行。`evaluation` 等非生产环境的激活不算首个生产激活。

<a id="subscriptions"></a>

### 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../contracts/README.md#event-catalog)。“事件标识”指按生产者与 `event_id` 去重，“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃。处理失败按退避重试，超过上限进入 `cp_quarantine` 转人工。处理只写本模块的表，不在消费事务内同步调用事件的生产方。继续发出的事件带 `parent_event_id`，`chain_depth` 加一，超过[上限 16](events.md#catalog)时隔离。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `processing.package.revoked` | PROCESSING-06 | CP01 | 把该包版本的生效状态置为 `REVOKED`，登记待复核依赖清单 | 事件标识。排序键 `package_ref` | 重试，超限入隔离转人工 | `platform.definition.revoked` |

本模块发布的三类生效事件由各域的定义主人模块订阅，见各服务契约页的“订阅的事件”。`semantic.definition.changed`、`rule.definition.changed`、`analytics.method.changed` 和 `monitoring.definition.changed` 都在本模块的生效状态变化之后由领域发布，本模块不订阅它们。

## 验收与故障注入

7 月 3 日登记追溯到 6 月 1 日的新定义 B。以 6 月 8 日为业务时点，按 6 月 9 日已知信息仍选 A，按 7 月 4 日回算选 B。随后撤销 A，重放只能查获准的历史依据。并发启用同一旧代次的两个候选，至多一个成功。

再验证状态主责。领域把一个仍在 `IN_REVIEW` 的版本交给 `RegisterApproved`，应被拒绝。领域把已生效版本的工作稿改回草稿，CP01 的 `ACTIVE` 版本不受影响。

[P-09](../acceptance.md#P-09) · [P-13](../acceptance.md#P-13) · [P-16](../acceptance.md#P-16) · [RT01](../acceptance.md#RT01)。
