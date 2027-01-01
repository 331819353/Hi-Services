# Service 工程架构详细设计

[文档首页](../README.md) · [工程总览](README.md) · [服务目录](../services/README.md#services) · [统一契约](contracts.md) · [控制端口](control.md#ports) · [业务边界](../architecture/README.md#data-boundaries)

**设计范围**　服务团队维护本域的应用层用例、业务规则、状态和迁移。一个领域可以独立测试、打包和发布。应用决定如何加载它。以下以语义、数据、分析三个服务说明“6 月华东新客支付为什么少了 70 元”，并把相同分层应用到所有领域。

[领域位置](#layout) · [分层](#layers) · [月报基准](#month) · [语义](#semantic) · [数据](#data) · [分析](#analytics) · [调用矩阵](#calls) · [退款核账](#finance) · [恢复](#recovery) · [部署形态](#deployment) · [写入权移交](#split) · [存储](#storage) · [验收](#acceptance)

<a id="layout"></a>

## 包边界和 72 个能力的位置

路径规则为 `services/<domain>/src/hi_<domain>/domain/<capability>/`。例如 `analytics` 在 `services/analytics/` 构建 `hi-analytics`，在 Python 中导入 `hi_analytics`。表内每个子目录都链接到已有的模块规格。目录可先用同名文件实现。每个服务的 `pyproject.toml`、`migrations/`、`tests/{unit,contract,integration}/` 和变更记录由本域维护。

| 领域与包后缀 | 六个能力的位置，依次为 01–06 | 名称 / 契约 | 与 Control 的交接 |
| --- | --- | --- | --- |
| [语义](../services/semantic/README.md)<br>`semantic` | [`definitions`](../services/semantic/capabilities/definition-registry.md) · [`terms`](../services/semantic/capabilities/term-resolution.md) · [`inference`](../services/semantic/capabilities/inference.md)<br>[`measures`](../services/semantic/capabilities/measure-planning.md) · [`mappings`](../services/semantic/capabilities/mapping.md) · [`plans`](../services/semantic/capabilities/logical-plan.md) | 6 / 6 | CP01 登记核准版本，CP02 限用途。首付月判定仍归语义 |
| [数据](../services/data/README.md)<br>`data` | [`catalog`](../services/data/capabilities/catalog.md) · [`planning`](../services/data/capabilities/query-planner.md) · [`execution`](../services/data/capabilities/query-executor.md)<br>[`files`](../services/data/capabilities/file-reader.md) · [`datasets`](../services/data/capabilities/dataset.md) · [`lineage`](../services/data/capabilities/lineage.md) | 7 / 7 | CP05 预留扫描，CP06 索引依赖。索引端无权直接读文件 |
| [数据加工](../services/processing/README.md)<br>`processing` | [`plan_validation`](../services/processing/capabilities/plan-validation.md) · [`transform`](../services/processing/capabilities/transform.md) · [`join`](../services/processing/capabilities/join.md)<br>[`aggregate`](../services/processing/capabilities/aggregate.md) · [`result_registration`](../services/processing/capabilities/result-registration.md) · [`sandbox`](../services/processing/capabilities/sandbox.md) | 6 / 6 | CP03 安排步骤，CP06 记真实依赖。加工逻辑在服务内 |
| [分析](../services/analytics/README.md)<br>`analytics` | [`methods`](../services/analytics/capabilities/method-registry.md) · [`samples`](../services/analytics/capabilities/sample-binding.md) · [`descriptive`](../services/analytics/capabilities/descriptive.md)<br>[`inference`](../services/analytics/capabilities/inference.md) · [`models`](../services/analytics/capabilities/model-execution.md) · [`evidence`](../services/analytics/capabilities/evidence.md) | 11 / 12 | CP01 选 v2，CP08 测基准。差额公式只由分析用例实现 |
| [展示](../services/visualization/README.md)<br>`visualization` | [`template_registry`](../services/visualization/capabilities/template-registry.md) · [`evidence_binding`](../services/visualization/capabilities/evidence-binding.md) · [`components`](../services/visualization/capabilities/components.md)<br>[`composition`](../services/visualization/capabilities/composition.md) · [`export`](../services/visualization/capabilities/export.md) · [`artifact_access`](../services/visualization/capabilities/artifact-access.md) | 5 / 5 | CP02 核受众，CP06 关联精确版本。草稿不能自动外发 |
| [质量](../services/quality/README.md)<br>`quality` | [`requirements`](../services/quality/capabilities/requirements.md) · [`readiness`](../services/quality/capabilities/readiness.md) · [`dataset_validation`](../services/quality/capabilities/dataset-validation.md)<br>[`reconciliation`](../services/quality/capabilities/reconciliation.md) · [`evidence_review`](../services/quality/capabilities/evidence-review.md) · [`validity`](../services/quality/capabilities/validity.md) | 5 / 5 | CP02 只核对使用，CP08 评候选。不能互借通过结论 |
| [规则](../services/rule/README.md)<br>`rule` | [`compiler`](../services/rule/capabilities/compiler.md) · [`version_selection`](../services/rule/capabilities/version-selection.md) · [`fact_binding`](../services/rule/capabilities/fact-binding.md)<br>[`evaluation`](../services/rule/capabilities/evaluation.md) · [`scoring`](../services/rule/capabilities/scoring.md) · [`replay`](../services/rule/capabilities/replay.md) | 5 / 5 | CP01 绑规则版，CP02 管操作资格。警戒命中不等于可发 |
| [监控](../services/monitoring/README.md)<br>`monitoring` | [`window`](../services/monitoring/capabilities/window.md) · [`observation`](../services/monitoring/capabilities/observation.md) · [`detection`](../services/monitoring/capabilities/detection.md)<br>[`incident`](../services/monitoring/capabilities/incident.md) · [`subscription`](../services/monitoring/capabilities/subscription.md) · [`corrections`](../services/monitoring/capabilities/corrections.md) | 7 / 7 | CP04 可靠转交，CP07 观察运行。订阅暂停要阻止新通知 |
| [交付与执行](../services/action/README.md)<br>`action` | [`target_registry`](../services/action/capabilities/target-registry.md) · [`command_validation`](../services/action/capabilities/command-validation.md) · [`operation_ledger`](../services/action/capabilities/operation-ledger.md)<br>[`dispatch`](../services/action/capabilities/dispatch.md) · [`reconciliation`](../services/action/capabilities/reconciliation.md) · [`remediation`](../services/action/capabilities/remediation.md) | 7 / 7 | CP02 核批准，CP03 追踪进度。未知结果查原操作 |
| [知识](../services/knowledge/README.md)<br>`knowledge` | [`source_sync`](../services/knowledge/capabilities/source-sync.md) · [`indexing`](../services/knowledge/capabilities/indexing.md) · [`retrieval`](../services/knowledge/capabilities/retrieval.md)<br>[`citations`](../services/knowledge/capabilities/citations.md) · [`timeline`](../services/knowledge/capabilities/timeline.md) · [`publication`](../services/knowledge/capabilities/publication.md) | 5 / 5 | CP06 传播撤销，CP02 限可见。文档内容不能下达动作 |
| [决策](../services/decision/README.md)<br>`decision` | [`problem`](../services/decision/capabilities/problem.md) · [`constraints`](../services/decision/capabilities/constraints.md) · [`simulation`](../services/decision/capabilities/simulation.md)<br>[`optimization`](../services/decision/capabilities/optimization.md) · [`assessment`](../services/decision/capabilities/assessment.md) · [`decision_record`](../services/decision/capabilities/decision-record.md) | 5 / 5 | CP05 限计算，CP07 记过程。业务金额需另批 |
| [记忆与反馈](../services/memory/README.md)<br>`memory` | [`retention`](../services/memory/capabilities/retention.md) · [`context`](../services/memory/capabilities/context.md) · [`recall`](../services/memory/capabilities/recall.md)<br>[`feedback`](../services/memory/capabilities/feedback.md) · [`outcome`](../services/memory/capabilities/outcome.md) · [`case_governance`](../services/memory/capabilities/case-governance.md) | 7 / 7 | CP06 核保留与撤销，CP08 另验评测许可 |

按[主责字段](../roadmap/traceability.md)统计，47 个业务模块负责至少一组公开操作，另 25 个在服务内部或协作端口参与。总计 76 个逻辑名称、77 组操作主版本。工具数量不决定包、进程或表的数量。只有通过准入的分支才开放给相应客户端。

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

对外主入口为 `semantic.generate_query`。它负责保证业务上算得通，请数据服务确认物理上做得到，成功后才把 `query_ref` 交给调用方。这一步尚未读取支付结果。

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

**两条写入路径**　管理端审核发版，写 `semantic_release` 等定义表。取数用例只读已发布版本，另存 `semantic_plan`。本体、分析、推理与映射共用一个语义发布单位。

**断线怎么办**　先保存 `logical_plan_ref`、分支、共同范围摘要和参数，再请求绑定。若回复丢失，按同一身份查原绑定。数据服务持有 `data_plan`，语义只保存对应引用及期限。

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
| DATA-02 `planning/` | 等价性、物理绑定与成本。方言适配器编译参数化 SQL | 不把华东筛选提前到全域首付推导。绑定后不暗换表 |
| DATA-03 `execution/` | 预留、提交、取消、确认终态和实际快照 | 两次查询逐项核对输入清单。失联先反查后端 |
| DATA-04 `files/` | 登记文件的受限解析、抽样与截断 | 月报不走此分支。预览不得用作完整样本 |
| DATA-05 `datasets/` | 版本、存放方式、使用限制、读取租约与回收 | 交付 2 行与 4 行两份版本。`READY` 只说明技术上已完整登记 |
| DATA-06 `lineage/` | 来源、字段和版本依赖，提供影响查询 | 从月报反查来源及分区，向 CP06 登记依赖边 |

**编译到哪一层**　语义交付逻辑节点与限制。数据域选物理来源和执行位置，编译器实现目标方言。数仓再决定索引、扫描、Join 算法和并行度。SQL 细节留在受管环境。

**何时登记**　对外交付的正式 `data.query` 结果有版本。内部聚合中间量不逐步建 Dataset。优先用可精确重读的版本，来源无法稳定重读且须复用时，在授权与预算内物化。无法保证一致性就停止跨表比较。

[算子、IR 与物理编译](../services/data/capabilities/query-planner.md#compute)归数据服务承载。语义服务提供已经解析的度量、分组和角色，数据加工服务定义衍生粒度、关联、清洗和控制量。允许两者复用同一计算端口。没有额外样本变换时省略加工步骤，禁止出现“数据服务再发起同一次口径解析”的回调循环。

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
| 业务操作 | Agent 经 `hi-mcp`、应用经 HTTP，或 CP03 经受控分派，抵达同一 `public` 入口 | 从已发布清单选版与路由。三者应用同一授权、预算、质量与审计 |
| 服务内部协作 | 消费方用例 → 本域端口 → 本地桥接或远端客户端 → 提供方受限入口 | 使用服务身份与限域委托。内部端口不出现在 `tools/list`，服务不绕经 MCP |
| 事后通知 | 领域提交结果与待投事件 → CP04 投递 → 索引、审计或失效处理 | 可重送、可去重。需立刻判断的权限、撤销或实际快照仍查权威来源 |

### 建议的跨服务端口

下表用建议名称说明责任。这些端口不列为公开工具。已存在的 `Authorize`、`CheckUse` 及 `ResolveRef` 沿用平台协议。

| 调用方向 | 内部操作与输入 | 返回与限制 |
| --- | --- | --- |
| 语义 → 数据 | `DescribeAssets` 接收可发现范围、粒度和必要能力 | 授权资产版本、结构与来源能力。查目录不等于可读明细 |
| 语义 → 数据 | `BindPlan` 接收 `LogicalPlan`、`CandidateSet`、`ExecutionBounds`。`FindBinding` 按原计划查询 | 提供方持有 `BoundPlan`。只返回引用、限制、成本、期限与可见理由 |
| 分析 → 语义 | `ReadBinding` 按已固定的发布包、指标、分组及方法需要的角色解析 | 量纲、角色、可加性、允许的分解。可用经核准的版本投影，拒绝漂移 |
| 分析 → 数据 | `OpenDataset` 携带版本、允许的列、用途与预期粒度 | 短期读取租约。少量以受限批次交付，大量用受控读取或下推计算。读毕释放 |
| 质量 → 数据或分析 | `ReadForCheck` 按检查任务、目标和依据取得最小投影 | 限定待检对象，避免要求对象先取得自身通过证明。不能借此一般阅览 |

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
    D-->>S: 绑定结果与限制
    S-->>A: 两份 query_ref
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

以 `run_east_07` 示范 P1 的平台托管月报。S01 组织取数，S03 安排比较，S07 选分解。CP03 持有本次流程的步骤、等待与恢复权。对话宿主提交需求后无须一直在线。

**若由外部 Agent 自行组合**　各次操作独立校验权限。需要共同快照时仍须有平台可核实的分支绑定。外部宿主没有可用的绑定方式，可申请核准的具名流程，不能凭数字相近合并。

一次 `run_east_07` 的[14 次公开操作及样例入参](contracts.md#month)按 8 个操作名计数。受信端口、检查权限、登记记录都不另算公开调用。工作流怎样处理并行、部分结果与撤权见[月报汇合条件](workflow.md#month)。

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

- **业务参数**只包含操作契约声明的字段。`CallContext` 由受信入口另行建立，包含租户、主体、宿主、委托、用途、运行、步骤、尝试、策略代次、期限、预算及追踪引用。
- **下一跳委托**限定提供方、操作、资源、用途及期限。远端以服务身份验证来源，本地同样核对权限和当前撤销状态。接收方不可沿用上游凭据提升权限。`Authorize` 判断有无权限，`CheckUse` 根据有效质量记录判断 `ALLOW / WAIT / DENY`。
- **执行账本**保存稳定提交键、规范化参数摘要、版本和执行代次。键沿用已确认的主体、用途和步骤身份。`attempt_id`、HTTP 请求号及 JSON-RPC id 不能代替该键。相同键异内容返回 `IDEMPOTENCY_CONFLICT`。

### 每个服务只提交自己的事务

| 故障点 | 先持久化什么 | 如何恢复 |
| --- | --- | --- |
| 语义绑定回复丢失 | `semantic_plan` 的请求与分支。数据另存 `data_plan` | 按原计划反查，核对摘要及有效期。已过期重新规划，不延长旧许可 |
| 数仓已受理，网络中断 | `data_execution`、`data_attempt`、后端提交标识和预留引用 | 查原后端任务。状态未知保留预留，按 `EXECUTION_UNKNOWN` 对账，不再提交 |
| 数据写完但最后一页未确认 | 隔离对象、页码、游标和摘要 | 从最后已确认位置续读。完整后一次提交版本、快照、依赖、结算依据与事件 |
| 分析已提交，调用方超时 | `analysis_record`、`analysis_dependency` 与待投事件在同一事务内提交 | 原步骤查结果，重验授权才返回。只有现行代次可提交。事件按业务键去重 |

**区分两种未通过**　清单证实缺分区时，质量服务记 `BLOCK`。核验接口超时时尚无新结论，先恢复检查。两者都不能当作零。`WARN` 只有在已核准例外范围内才可使用。

**等待时间不占数据库事务**　短调用在剩余期限内执行，确定可重试才有限退避。耗时任务先选托管方式，CP03 持久化步骤，`hi-worker` 驱动受控操作。缺分区可等待新快照，超时结果不以临时 `job_id` 冒充完整的 `dataset_ref`。

消息重投、批准占用和结构迁移见[迁移不变条件](README.md#migration)。领域服务是作业真相的所有者。CP03 只采纳可核实的结果，进程断线不会自行改变真实现业的状态。

<a id="deployment"></a>

## 从合并到独立，业务路径保持稳定

先看清哪个进程持有服务，再决定哪些连接跨网络。`hi-mcp` 只处理协议。`hi-api` 保留对外授权与分派。`hi-worker` 领取托管任务并调用受控入口，不直接修改领域表。

```text
A　合并             hi-api [语义｜数据｜分析]       域间走本地端口
B　先拆分析         hi-api [语义｜数据]     ⇄    hi-analytics
C　三域独立         hi-api  →  hi-semantic、hi-data、hi-analytics
                    hi-semantic → hi-data
                    hi-analytics → hi-data、hi-semantic
```

| 一次月报中的调用 | A　合并 | B　分析独立 | C　三域独立 |
| --- | --- | --- | --- |
| 入口 → 分析用例 | 同一进程 | 远端分析 | 远端分析 |
| 语义 → 数据绑定计划 | 同一进程 | 同一进程 | 远端数据 |
| 分析 → 数据取样本 | 同一进程 | 调用合并端受限接口 | 远端数据 |
| 分析 → 语义读绑定 | 进程内调用或版本投影 | 受限接口或版本投影 | 远端语义或版本投影 |
| 只更新分析算法 | 重建 `hi-api` | 更新分析镜像 | 更新分析镜像 |

### 一次读取如何更换调用方式

**合并时**　`compare_periods.py` 依赖本域 `SampleReader`。`apps/api/` 注入本地桥接器，将请求转交数据的 `public/consumption.py`。照样执行输入输出、使用条件、限时与错误检查，各自建立事务，不互传连接或可变对象。

**拆分后**　`apps/service-host/` 为分析注入 HTTP 适配器。数据端仍由相同入口受理。两边都限制请求大小、剩余时间和并发。B 阶段内部读取路由与对外分派分开，保留独立资源，避免入口等分析、分析又排队等同一批入口线程。

**隔离的限度**　B、C 仍共用对外入口与部分平台能力。域能独立部署不代表所有故障都可隔离。对流量、连接池、计算资源和控制面另设保护。

<a id="split"></a>

## 分析服务移交唯一写入权

选分析作第一个演练，是因为它可用固定输入验算，常有独立的 CPU、内存及依赖需求。先保持分析数据表与引用不变，只迁移服务进程。若数据安全的隔离要求更迫切，优先按[存储与迁移](#storage)拆分。

### 两个部署各自需要改什么

| 位置 | 要改的配置或产物 | 必须维持的约定 |
| --- | --- | --- |
| `apps/api/` | 将核准范围的分析路由从本地工厂切至受信分析端点。保留数据及语义内部入口 | 对外操作名、版本选择、错误与请求身份 |
| `apps/service-host/` | 只组装分析包、必要协议与适配器。独立镜像、锁文件、网络、服务身份、并发与回退 | `compare` 和 `attribute` 用例、结果引用与精度 |
| `deploy/`、`releases/` | 保存路由修订、兼容清单、旧版镜像与交接记录。同步更新 Worker 进程的路由 | 活跃步骤使用已核准的版本，安全撤销立即生效 |

### 一次可回退的切换

1. **准备**　清点公开入口、内部复核、后台任务与事件消费。先让旧版也检查写入权，新增兼容字段，验证双方能读取已存状态。优先维持同一个分析 schema，避免同时搬库。
2. **离线比对**　在隔离区回放固定样本和错误分支，对照金额、人数、证据范围与拒绝原因。比对流量不得生成正式记录、重复扣额或外发。
3. **限定试点**　以可完整隔离的租户为单位。暂停该范围新提交，清点执行中作业。能结束的先排空，未决作业逐笔交接原计划、租约和后端任务号，禁止随机逐请求切流。
4. **交接写入权**　由分析域在本地事务内锁定范围所有权记录，更新持有方与代次。提交结果也须在同一事务核对所有权、作业代次与唯一键。先阻止旧端写入，再开新路由。旧端只能上报回执。
5. **扩大或回退**　对比失败率、排队、尾延迟、重复提交和业务差异。新端已写入时先暂停收件，确认旧版可读新状态，按更高代次交还权限再切路由。无法安全读取时维持隔离并向前修复。

**移交单位**　先在 `apps/service-host/targets/analytics/` 固定专用依赖和身份。若存储端不能按租户或分区拒绝旧写者，就暂停全部相关写入后整体移交。仅把 5% 流量转到新进程无法防止重复提交。

**故障演练**　假设旧端以第 7 代提交 `an_east_month@1`，响应丢失后改由第 8 代接管。新端依原步骤查到已提交记录，按当前权限取回，不能再算一份。若第 7 代此时才送达提交，应因代次过期被拒。即使回退到旧进程，也要发第 9 代。

**移除的条件**　所有试点移交、待投事件可恢复且旧端无未决提交后，从 `hi-api` 镜像移除分析包和数据库角色。保留核准的回退镜像与兼容数据结构到回退期结束。

<a id="storage"></a>

## 数据访问、迁移和下一次拆分

服务独立部署、凭证隔离、数据库迁移是三个决策。若企业规定数仓凭证只能由专区工作负载持有，从试点开始即单独部署数据执行能力。单进程内的角色约定无法提供这种隔离。

### 从合并的第一天确立数据所有权

| 所有者 | 写入范围 | 其他服务如何使用 |
| --- | --- | --- |
| 语义 | `semantic_release`、`semantic_mapping`、`semantic_plan` | 读具体发布版本与受控绑定。禁止沿用“最新”覆盖原计划 |
| 数据 | `data_plan`、`data_execution`、`data_snapshot`、`data_dataset`、`data_read_lease` | 持引用请求读取。凭证只在授权执行环境解析 |
| 分析 | `analysis_method`、`analysis_plan`、`analysis_job`、`analysis_record` | 经批准的结果或复核端口取得内容与依据 |

同一 PostgreSQL 集群可分设 `semantic`、`data`、`analytics` 三个 schema，配独立角色、连接池与迁移历史。运行角色只能存取本域，迁移角色限发布流程。禁止跨域外键、跨域 ORM 关联与直接读表。引用解析由所有者校验权限。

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
| 契约版本 | 把月金额交给 v1，再切已核准 v2 | v1 拒绝。v2 返回 `delta_absolute` 为 −70、`unit` 为 CNY、相对变化 −0.175 |
| 计划与快照 | 渠道支线只查 App，或同名批次被覆盖 | 前者共同范围不符，后者核对版本失败。禁止跨结果分解 |
| 退款关联 | 一笔支付两笔退款、无退款、右端点退款 | 支付键仍有 9 个，7 人净额 695 元，C5 为 150 元 |
| 权限与证据 | 换租户重放引用、撤权、检查过期、略过 MCP 直调 | 仍会拒绝或等候补检。旧租约、缓存及宿主不能放宽限制 |
| 失联与交接 | 提交后断线、旧进程晚回、事件重送 | 原作业可查、已采纳结果唯一、无重复结算，旧代次不能覆盖 |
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
