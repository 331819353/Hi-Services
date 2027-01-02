# v0.4 修订决议

[文档首页](../README.md)　　[总体架构](README.md) · [评审与风险](review.md) · [平台](../platform/README.md) · [服务](../services/README.md) · [工程总体设计](../engineering/README.md) · [建设计划](../roadmap/README.md)

> **状态**　v0.4 设计修订。本页记录对 v0.3 全量评审后作出的裁决，是各目录修订的统一依据。与本页冲突的旧表述以本页为准，并应在所属文档中改正。本页只改设计，不代表任何系统已实现或通过验收。

[评审发现](#findings) · [引用闭合](#closure) · [执行模式](#modes) · [对象主责](#owners) · [控制权](#control) · [公共协议](#protocol) · [工程落位](#engineering) · [产品与计划](#product) · [契约目录 v0.2](#catalog) · [修订后的核对](#checks) · [补充裁决 v0.4.1](#addendum) · [产品与交付分层 v0.5](#delivery)

<a id="findings"></a>

## 评审发现了什么

v0.3 的领域分工、确定性计算下沉和引用追溯可以保留。需要修订的问题集中在五类。

| 类别 | v0.3 的问题 | 本页裁决 |
| --- | --- | --- |
| 契约不闭合 | `claims_ref`、`intent_ref`、`facts_ref`、`problem_ref`、`study_ref` 等必填引用没有公开生产者，托管任务入口未入契约，长操作没有异步出口 | [R1–R4](#closure)、[M1–M4](#modes) |
| 控制权未定 | 质量检查由谁安排有四种说法，编排引擎未选，CP03 压在直调路径上，方法在三处重复定义 | [C1–C6](#control) |
| 主责重叠与成环 | `query_ref`、数据集与血缘、约束集、`decision_ref`、发布状态、案例撤回各有两个主人 | [O1–O14](#owners) |
| 公共协议过薄 | 错误码三套词表，事件无目录，运行前上下文无法表达，租户无定义，幂等、分页、金额不统一 | [P1–P10](#protocol) |
| 范围超出证据 | 没有需求校准、人力、成功指标和止损条件，最小闭环过重，未做建买评估，人工处置没有入口 | [G1–G9](#product) |

<a id="closure"></a>

## 引用闭合规则

**R1　每个引用字段必须归入四类之一。** 契约里凡以 `_ref`、`_refs`、`_id`、`_ids` 结尾的输入字段，都要在工具的 `refs` 中声明类别和来源。嵌套字段带完整路径，数组用 `[]`，逐项检查。没有声明或来源不存在时，契约检查失败。

| 类别 | 含义 | 来源要求 | 例子 |
| --- | --- | --- | --- |
| `result` | 某次操作产生的结果 | `source` 写出产生它的公开工具，来源输出字段与本字段不同名时写作 `工具名#字段`，多个来源用逗号分隔。写 `inline:<字段>` 表示本工具接受内联内容并登记。公共挂起结果和限定的受信步骤按[来源表](../platform/contracts/README.md#ref-classes)标注。首次调用不能依赖自己的输出。重放可显式引用先前结果 | `dataset_ref`、`analysis_ref`、`claims_ref`、`facts_ref`、`problem_ref` |
| `definition` | 经治理流程发布的定义或配置版本 | `source` 写登记类别。调用方通过 [`platform.list_refs`](../platform/contracts/README.md#platform-tools) 按类别发现获准版本 | `requirement_ref`、`method_ref`、`template_ref`、`solver_ref`、`route_ref` |
| `authorization` | 授权、批准、许可或交付意图 | 只由受信步骤在托管运行中取得。模型和宿主不能填写。需要它的工具 `mode` 必为 `managed` | `intent_ref`、`approval_ref`、`permit_ref` |
| `context` | 调用上下文已有的标识 | 服务端从受信上下文取得或核对 | `run_id`、`operation_id` |

**R2　结果引用的内联登记。** 下列 v0.3 缺少生产者的结果引用，改为由消费它的首个工具接受内联内容，服务端校验后登记并在输出中返回引用。已有合格引用时继续直接传引用。两种写法互斥。

| 引用 | 接受内联内容的工具 | 内联字段与登记方 |
| --- | --- | --- |
| `claims_ref` | `visualization.render_report` | `claims`，由 VIS-04 登记论断集。输出返回 `claims_ref` 与 `claim_manifest_ref` |
| `facts_ref` | `rule.match`、`rule.evaluate`、`rule.calculate_score` | `fact_bindings`，由 RUL-03 登记事实包。输出返回 `facts_ref` |
| `problem_ref` | `decision.simulate`、`decision.optimize` | `problem`，由 DEC-01 登记问题版本。输出返回 `problem_ref` |
| `study_ref` | `analytics.hypothesis_test`、`analytics.regression`、`analytics.causal_inference` | `study`，由 ANA-01 登记研究设计。输出返回 `study_ref` |
| `path_ref` | `analytics.attribution` | 由 `semantic.get_metric_relationship` 的输出提供。该工具补充返回 `path_ref` |

**R3　定义引用必须有登记表和发现入口。** `definition` 类引用在所属服务的数据模型页要有对应的表或版本对象，并在 CP01 登记类别。`model_ref` 指已登记的模型版本，训练与发布走治理流程，不属于工具范围。`template_ref` 在展示服务缺省时由服务端按产物类型选默认模板。

**R4　不再为未上线的 v1 保留兼容。** 在 CP01 出现首个生产激活记录之前，各工具的 v1 可以就地修订。`analytics.trend` 的 v1 与 v2 并存关系保留。首个生产激活之后按 [P9](#protocol) 的兼容规则执行。

<a id="modes"></a>

## 两种执行模式

**M1　每个工具声明 `mode`。** `autonomous` 表示获准宿主可以直接调用。`managed` 表示只能由托管任务中的受信步骤调用，不向宿主的工具发现暴露。

| 操作类别 | 模式 | 说明 |
| --- | --- | --- |
| `read`、`compute` | `autonomous` | 服务端仍逐次鉴权并核验质量使用许可 |
| `write`，只写调用者本人范围 | `autonomous` | 必带 `idempotency_key`。留存许可由服务端按策略判定，不要求调用方提供 `permit_ref` |
| `write`，影响共享对象 | `managed` | 创建监控、订阅、发布案例、保存共享数据集、登记共享案例候选 |
| `execute` | `managed` | 全部对外动作。`action.get_task_status` 为只读，保持 `autonomous` |

**M2　平台任务工具进入正式契约。** 新增[平台目录](../platform/contracts/platform.yaml)，包含五个平台工具。它们不计入 76 个领域工具。

| 工具 | 操作 | 阶段 | 作用 |
| --- | --- | --- | --- |
| `platform.list_refs` | read | P0 | 按类别列出调用者获准选择的定义版本 |
| `platform.get_task` | read | P0 | 查询任务或挂起操作的状态、等待原因和结果引用 |
| `platform.cancel_task` | write | P0 | 请求取消。已发生的外部动作不随之撤销 |
| `platform.submit_task` | write | P1 | 提交已登记的具名流程，返回 `task_ref` |
| `platform.resolve_task` | write | P1 | 为等待中的任务补充澄清、选择或人工处置结论。不能用来提供批准 |

目录规模表述统一为**76 个领域工具、77 组领域契约，另有 5 个平台工具**。

**M3　长操作统一用挂起结果。** 工具声明 `execution: async_capable` 时，可以不返回领域结果，改为返回公共的挂起结果，包含 `status: PENDING`、`task_ref` 和 `poll_after`。调用方用 `platform.get_task` 取得终态，终态结果仍按该工具的输出结构校验。声明为 `sync` 的工具必须在期限内返回结果或错误。P0 的任务记录只覆盖单个操作，不含多步流程。

**M4　写入与执行的前置对象在托管流程内产生。** 交付意图由受信步骤调用 ACT-02 的内部接口 `RegisterIntent` 登记。批准由流程进入等待后经企业审批系统取得。外部宿主想触发对外动作时，提交对应的具名流程，不直接调用执行工具。自主模式下只装 Skill 的宿主做到草稿为止。

<a id="owners"></a>

## 对象主责的裁决

| 编号 | 对象 | 唯一主人与规则 |
| --- | --- | --- |
| O1 | `query_ref` | **数据服务 DATA-02 签发并保存**，吊销和到期只在数据侧。语义服务保存 `logical_plan_ref` 及其与 `query_ref` 的关联，不保存计划状态。`semantic.generate_query` 转交数据侧返回的 `query_ref`。语义定义变更通过事件 `semantic.definition.changed` 通知数据侧使相关计划失效 |
| O2 | 语义映射与数据资产 | **单向引用**。语义映射引用 `asset_ref`。数据资产不内嵌 `mapping_ref` 或 `semantic_refs`，反查经 CP06 索引 |
| O3 | 取数模板 | **数据服务 DATA-02** 登记为 `definition` 类引用 `query_template_ref`。语义只负责绑定。明细模板路径下 `release`、`mapping_ref` 不是必填 |
| O4 | 数据集版本 | **数据服务 DATA-05** 是唯一登记方。加工服务拥有变换计划和运行记录。数据集增加 `REGISTERING` 与 `QUARANTINED` 状态，生产方清单提交后才进入 `READY` |
| O5 | 血缘 | **CP06 是唯一跨域索引**，由生产方在提交后登记。DATA-06 只维护数据域内的来源、字段和快照依赖，并向 CP06 提供。`data.get_lineage` 读取 CP06 索引。访问记录归 CP07 |
| O6 | 交付意图 `intent_ref` | **交付服务 ACT-02** 登记和保存。编排器是提交方 |
| O7 | 约束集 | **规则服务**产出 `constraint_set_ref`。决策服务只把它投影为求解器形式，不另建约束。承压余量只在 `decision.evaluate_risk` 计算一次 |
| O8 | 决策结果 | `decision.optimize` 返回 `search_ref`。`decision.compare_strategies` 返回 `decision_ref`，表示建议。业务选择登记为 `choice_ref`。执行入口只接受 `choice_ref` |
| O9 | 定义的发布状态 | **领域**拥有内容的 `DRAFT`、`IN_REVIEW`、`APPROVED`。**CP01** 拥有生效状态 `ACTIVE`、`RETIRED`、`REVOKED`。领域工具返回的生效状态读自 CP01 |
| O10 | 案例 | 知识服务依赖记忆服务，反向不调用。撤回经事件 `memory.case.withdrawn` 传播，知识、展示和 CP08 订阅并回报处理进度 |
| O11 | 评测集 | **CP08** 拥有评测集及样本处置。记忆服务只发撤回事件 |
| O12 | 删除与撤回受理 | 入口是平台治理流程。各领域实现本域的 `ApplyErasure` 端口并回报 |
| O13 | 规则判定调用 | 公开工具 `rule.evaluate` 与内部接口 `EvaluateBatch` 是同一用例的两个投影。监控和决策单向依赖规则。规则不回调监控，检测结果只能作为事实包内容进入 |
| O14 | 检测方法 | 统计方法版本归分析服务的方法目录。监控只保存引用和检测运行记录 |

<a id="control"></a>

## 控制权的裁决

**C1　质量门的三个动作分开。** 请求检查可以由 Agent 按 Skill 发起，托管流程中由编排器发起。签发结论只由质量服务完成，相同对象、用途和时效内复用已有记录。**强制只在消费入口一处完成**，由服务端调用 CP02 的 `CheckUse`。宿主、Skill 和模板都不承担强制责任。

**C2　CP02 与质量服务单向依赖。** `CheckUse` 通过质量服务提供的只读内部接口 `GetAttestation` 读取结论。质量服务自身的调用只使用 `Authorize`，不经过 `CheckUse`。

**C3　直调不经过 CP03。** 单项直调由 CP07 记录一条调用记录，服务端生成 `call_id`。只有托管任务和挂起操作才在 CP03 建立记录。领域输出里的 `run_id` 一律可选。

**C4　编排引擎选型。** 首期基线为 PostgreSQL 任务表、事务型 Outbox 和独立 Worker。CP03 的端口分为两组。业务语义端口负责受理、采纳检查点、等待、恢复和接管，换引擎时保持不变。引擎适配端口负责领取、续租和代次防护，只属于自建适配器。企业现有调度只承担日历触发。出现跨日人工等待超过约定规模、流程版本并存或计时器数量超出自建能力时，评估持久工作流引擎。

**C5　方法只有一个来源。** Skill 的 `manifest.yaml` 是方法前置条件与核验要求的来源。流程片段的 `requires` 由它生成并校验。`workflow.yaml` 必须列出 `skill_refs` 及版本。专家模板的失败处理只能收紧。

**C6　一次性批准的占用方。** 因执行全部走托管流程，所有消费入口汇聚到 ACT-03。首期由 CP02 的审批占用账原子占用。企业审批系统提供原子占用能力时，经同一端口 `ApprovalClaimPort` 切换适配器。CP02 内部分为授权判定、使用许可和审批占用三组独立的表与端口。组合披露台账移到 CP07。

<a id="protocol"></a>

## 公共协议的补充

**P1　错误码登记。** 平台通用码如下，对所有工具隐含适用，工具的 `errors` 不再重复列出。

| 通用码 | 含义 |
| --- | --- |
| `ACCESS_DENIED` | 无权、已撤销、不存在或不可公开区分 |
| `INVALID_ARGUMENT` | 入参不符合契约或业务约束 |
| `CONTRACT_MISMATCH` | 引用对象的版本、类别或来源与本操作要求不符 |
| `REFERENCE_EXPIRED` | 调用者有权访问的引用已到期或失效。鉴权未通过时只返回 `ACCESS_DENIED` |
| `REFERENCE_UNAVAILABLE` | 引用对象暂不可读 |
| `QUALITY_BLOCKED` | 消费入口的使用许可未通过 |
| `VERSION_CONFLICT` | 条件写的预期版本不符 |
| `IDEMPOTENCY_CONFLICT` | 同一幂等键携带不同内容 |
| `BUDGET_EXCEEDED` | 超出预算、配额或资源上限 |
| `DEADLINE_EXCEEDED` | 超过调用期限 |
| `TEMPORARILY_UNAVAILABLE` | 依赖暂不可用或上游超时，可稍后重试 |
| `OUTPUT_INVALID` | 结果未通过输出校验 |
| `CURSOR_INVALID` | 游标失效或不属于本次查询 |

下列旧码合并。`UPSTREAM_TIMEOUT` 并入 `TEMPORARILY_UNAVAILABLE`。`RESOURCE_LIMIT_EXCEEDED` 并入 `BUDGET_EXCEEDED`。`CURSOR_EXPIRED` 并入 `CURSOR_INVALID`。`INPUT_EXPIRED`、`DATASET_EXPIRED` 并入 `REFERENCE_EXPIRED`。`FACT_CONTRACT_MISMATCH` 并入 `CONTRACT_MISMATCH`。`EXECUTION_UNKNOWN` 不再是错误，结果未知用成功响应中的 `UNKNOWN` 状态表达。总览里的 `METRIC_AMBIGUOUS` 对应状态 `NEEDS_CLARIFICATION`，`DATA_NOT_READY` 对应质量结论 `BLOCK` 及其原因，`DELIVERY_UNKNOWN` 对应操作状态 `UNKNOWN`。

领域码写在所属服务目录的 `error_catalog`。一个码只有一个含义和一个主人。两个服务需要同一含义时使用下列共享领域码，主人如表。

| 共享领域码 | 主人 | 使用方 |
| --- | --- | --- |
| `GRAIN_UNSUPPORTED`、`UNSAFE_JOIN`、`SNAPSHOT_UNAVAILABLE`、`SNAPSHOT_MISMATCH` | data | semantic、processing |
| `WINDOW_MISMATCH`、`MODEL_NOT_APPROVED`、`OUT_OF_SUPPORT` | analytics | knowledge、decision |
| `APPROVAL_INVALID` | action | monitoring、knowledge |
| `RETENTION_DENIED` | memory | processing |

**P2　事件目录。** 每个服务目录增加 `events`，登记本服务发布的事件类型、版本、排序键、载荷结构和已知订阅方。事件封套增加 `tenant_id`、`payload_digest`、`parent_event_id` 和 `chain_depth`。投递语义为至少一次，同一排序键内按修订号有序，消费方按事件标识去重。

**P3　调用上下文。** `CallContext` 必填 `call_id`、`tenant_id`、主体、用途和截止时间。`run_id`、`step_id`、`attempt_id`、`delegation_ref`、`budget_ref` 改为可选，运行前的授权调用和直调可以不带。`budget_ref` 统一指预算额度，预留记录改称 `reservation_ref`。

**P4　控制端口目录。** 平台契约页增加端口目录，列出领域服务会调用的控制端口及其请求与响应要点，包括 `Authorize`、`CheckUse`、`CheckApproval`、`Reserve`、`Settle`、`ResolveRelease`、`RegisterEdges`、`AppendAudit`。`UseDecision` 增加决定标识、签发者、主体、受众和策略代次。公共对象都带自身版本字段。

**P5　租户。** 本方案按**每家企业单租户部署**设计。`tenant_id` 保留为所有键的必备分区字段，取值来自部署配置并与通道封套核对。多租户共享部署不在本方案范围内。

**P6　幂等与分页。** 所有 `write` 和 `execute` 工具必带 `idempotency_key`。落库的 `compute` 工具按规范化输入摘要去重，不声明 `IDEMPOTENCY_CONFLICT`。分页统一用 `limit` 与 `cursor`。状态枚举统一大写。

**P7　金额与单位。** 金额一律用最小货币单位的整数表示，字段以 `_minor` 结尾，并带 ISO 4217 的 `currency`。比率差用 `delta_pp`，金额差用 `delta_minor`。通用契约不出现示例业务的列名，控制量用通用的名称、单位和值三元组表达。

**P8　状态迁移入口。** 每个状态机的每条迁移都要写明触发入口，入口只能是公开工具、管理接口、事件或计时器之一。没有入口的迁移不得出现在设计中。人工处置的入口见 [G8](#product)。

**P9　版本与弃用。** 输入严格，拒绝未知字段。输出对消费方宽容，新增可选输出字段是兼容变更，记入工具的 `revision`。删除字段、收紧输入或改变语义需要新的主版本。弃用先发通知，新旧版本并存不少于一个发布周期且不少于 90 天，调用量归零或到期后退役。

**P10　审计、密钥与本地环境。** 审计记录按生产者建立哈希链，定期把链头锚定到独立存储域，写入角色与业务库分离，由独立核对角色抽查。密钥只来自企业密钥管理系统和工作负载身份，执行凭据只下发到对应执行器。本地开发用三进程、PostgreSQL、嵌入式数仓替身和模拟身份源的组合启动。

<a id="engineering"></a>

## 工程落位

| 编号 | 裁决 |
| --- | --- |
| E1 | **接入层**是 CP02 提供的入口流水线，放在 `control/authorization/entry/`，由 `apps/api` 装配。它不是第九个控制模块。`hi-mcp` 只做协议转换并把请求交给 `hi-api` |
| E2 | **MCP Server 形态**统一表述为一个纯协议层的 `hi-mcp` 加一个承载领域模块的 `hi-api` |
| E3 | **Outbox** 由各域在本域库内持有。投递器使用专用数据库角色，只能读取和标记各域的待投视图，不能访问领域表。CP04 拥有投递协议与收件去重，不拥有各域的待投表 |
| E4 | **契约真源**在设计阶段为 `docs/services/<domain>/contracts/*.yaml` 与 `docs/platform/contracts/`。建仓时一次性迁到 `contracts/`，迁移后文档目录只保留说明 |
| E5 | **跨操作绑定**用机器可读的 `refs` 声明，编译检查以它为依据 |
| E6 | **拆分形态**不得引入进程间同步回调环。分析服务只通过数据集引用取样本，数据服务不回调分析服务 |
| E7 | **存储所有权**对十二个领域和八个控制模块逐一列出 |

<a id="product"></a>

## 产品与计划

**G1　先校准需求再加深设计。** 增加前置工作包 W00，包含真实工单复盘和现有平台差距分析。W00 通过前，P1 与 P2 的详设标为候选，不投入建设。

**G2　建买评估。** 对语义层、数据质量、规则引擎、工作流、血缘、检索、求解器和报表逐项评估企业现有系统与成熟产品。Hi-Services 只在没有可复用能力时自建，其余做适配。

**G3　最小闭环 M0 收窄。** M0 只交付一条垂直切片，即一个只读源上的口径解析、受控取数、质量检查和两期比较，以内部草稿为终点。平台侧只需要 CP01 的静态清单、CP02、CP07 和 CP05 的静态限额。

**G4　人力与工期用规划假设表达。** 计划页给出基线团队和各里程碑的工期区间，明确标为假设，拿到真实团队和平台条件后替换。

**G5　成功指标与止损。** 每个阶段给出采用率、正确率、节省工时和事故数的初始目标，并给出项目级止损条件。

**G6　放行范围与工作包一致。** P1 的交付类验收按已启用的渠道逐项放行，未启用的渠道不阻塞。

**G7　全部 80 个模块有归属。** 追踪页增加模块到工作包和阶段的映射，覆盖内部协作模块和平台模块。

**G8　人工处置入口。** 审批发起、事故接手与静默、业务选案、未知结果对账、定义发布和删除受理，各自写明是经 `platform.resolve_task`、受限管理接口还是企业审批系统完成。受限管理接口由 `hi-api` 提供，不进入 MCP 目录，在各服务契约页的“管理接口”一节列出。

**G9　场景可解析。** 场景引用的专家模板全部在专家组合页登记机器可读标识。场景结构增加 `skill_refs`。P0 的裁剪场景不依赖 P1 对象。

<a id="catalog"></a>

## 契约目录 v0.2 的字段

| 位置 | 字段 | 要求 |
| --- | --- | --- |
| 目录顶层 | `error_catalog` | 必填。本服务拥有的领域码及含义、是否可重试 |
| 目录顶层 | `events` | 必填，可为空数组。本服务发布的事件 |
| 工具 | `mode` | 必填。`autonomous` 或 `managed` |
| 工具 | `execution` | 必填。`sync` 或 `async_capable` |
| 工具 | `refs` | 必填，可为空对象。每个引用类输入字段的类别与来源 |
| 工具 | `revision` | 可选，缺省为 1 |
| 工具 | `errors` | 只列领域码，可为空数组 |

<a id="checks"></a>

## 修订后要通过的核对

1. 十二份领域目录和平台目录符合 `catalog.schema.json` v0.2，所有示例通过各自的输入输出结构。
2. 每个引用类输入字段都在 `refs` 中声明。`result` 类逐项核对上游输出、内联字段或受限的协议与内部来源。`authorization` 类只出现在 `managed` 工具。
3. 工具 `errors` 中的每个码都能在本服务或共享主人的 `error_catalog` 找到，不含通用码和已合并的旧码。
4. 所有 `write` 与 `execute` 工具的输入必填 `idempotency_key`。
5. Markdown 相对链接与锚点无断链。

实际执行的核对结果记录在[核验记录](../roadmap/verification.md)。

<a id="addendum"></a>

## 补充裁决（v0.4.1）

本节记录 v0.4 落地后补齐的裁决。它们把此前没有写明的归属定为正式设计，与上文冲突时以本节为准。

| 编号 | 事项 | 裁决 | 落在哪里 |
| --- | --- | --- | --- |
| A1 | 事件订阅登记规则 | 对 [P2](#protocol) 的补充。订阅方一律写处理模块编号，登记在生产方目录的 `events[].consumers`。订阅方所在服务的契约页或平台模块的能力页必须有“订阅的事件”表，必备项为事件类型、来自、处理模块、处理动作、幂等依据、处理失败与回报、继续发出的事件。两处双向一致，核对不过不得合入。没有落到本模块表或状态的处理动作就不登记订阅，审计事实只经 `AppendAudit` 追加。处理不得同步回调生产方，经 CP06 的失效传播按根事件与目标去重，`chain_depth` 上限 16。全平台 42 个事件类型，189 条订阅关系。对外动作只经托管流程，事故的开启、升级与提醒只由 CP03 订阅 | [订阅登记规则](../platform/contracts/README.md#subscription-rules) · [事件总表](../platform/contracts/README.md#event-table) · 各服务契约页与各 CP 能力页的 `#subscriptions` |
| A2 | `ApplyErasure` 各域实现模块 | 对 [O12](#owners) 的补充。入口是事件 `platform.erasure.requested`，实现模块即该事件的订阅方：DATA-05、SEMANTIC-01、RUL-04、PROCESSING-05、ANA-06、VIS-06、KNOW-06、QUALITY-06、MON-06、DEC-06、ACT-06、MEM-06。平台侧 CP08 处置评测样本，CP07 对审计事实回报 `RETAINED`。各模块能力页写明删什么、保留什么、怎样回报和下游派生如何失效。跨域派生对象只由 CP06 沿依赖边展开，实现模块不直接通知下游服务 | [各域的实现模块](../platform/capabilities/lineage.md#erasure-modules) · 各模块能力页的 `#erasure` |
| A3 | 类别对应表与可发现性 | 对 [R3](#closure) 的补充。`action.template` 的对应表是独立的 `action_template_version`，由 ACT-01 写入。`platform.audience` 与 `platform.access_policy` 的对应表是 CP02 授权判定组的 `cp_audience_version` 与 `cp_access_policy_version`，内容状态归 CP02，生效状态归 CP01。可发现性分三档并登记在 `cp_kind`。“是”只返回调用者当前用途获准的 `ACTIVE` 版本。“受限”另外只返回调用者有权使用的条目且不暴露成员明细。“否”为纯内部类别 | [可发现性规则](../platform/capabilities/registry.md#discoverability) · [受众与访问策略表](../platform/capabilities/authorization.md#definition-tables) · [交付模板表](../services/action/data-model.md#table-action-template-version) |
| A4 | 引用来源写法 | 对 [R1](#closure) 的补充。`result` 类来源写 `工具名#字段`，重放类自引用同样写明字段，首次调用不能依赖自己的输出。重放可显式引用先前结果。工具来源按输出结构核对，公共结果和受信步骤按来源表逐项核对 | [引用类别](../platform/contracts/README.md#ref-classes)、[统一契约](../engineering/contracts.md) |
| A5 | Skill、具名流程与专家模板登记 | 对 [C5](#control)、[G9](#product) 的补充。三者各有一张登记表，类别为 `platform.skill`、`platform.workflow`、`platform.expert_template`。引用写 `名称@主版本`，由 CP01 生效绑定解析到精确版本。流程必须列出 `template_ref` 与 `skill_refs`，并与模板登记双向一致 | [Skill 登记表](../skills/README.md#registry)、[具名流程登记表](../engineering/workflow.md#registry)、[模板登记](../agents/README.md#templates) |
| A6 | 独立控制量、已确认范围与单期汇总 | 对 [R2](#closure) 的补充。`data.query` 按控制量用途的取数模板返回源表控制总量 `controls_ref`，质量服务按来源类别和 CP06 依赖边判断独立性。`action.get_task_status` 返回 `confirmed_scope_ref`。`analytics.trend` v2 支持无基期的单期汇总，取代内部步骤 `summarize` | [数据契约](../services/data/contracts/README.md#source-controls)、[质量契约](../services/quality/capabilities/reconciliation.md#independence)、[交付契约](../services/action/capabilities/reconciliation.md#confirmed-scope)、[分析契约](../services/analytics/contracts/README.md#trend-single) |
| A7 | 批准撤销不设事件 | 对 [C6](#control) 的补充。批准撤销不进入事件目录。批准只在占用时生效，执行入口每次经 `CheckApproval` 向审批占用账和审批系统核对现行状态，撤销后的占用一律被拒。已占用并提交的操作不因撤销而回滚，按交付服务的补救流程处理 | [CP02 审批占用](../platform/capabilities/authorization.md) |

<a id="delivery"></a>

## 产品与交付分层（v0.5）

本节按产品定位的澄清修订。**Hi-Services 是一个由 RDE 研发、由 FDE 带到企业现场交付的产品。** 文档里的电商内容只是帮助理解的示例，落地企业没有电商业务。与上文冲突时以本节为准。

| 编号 | 事项 | 裁决 |
| --- | --- | --- |
| D1 | 两个角色 | **RDE** 是产品研发方，负责产品核心，包括平台、十二个领域服务、契约、通用方法、领域包工具链、示例领域包和产品验收。**FDE** 是产品的使用者，在企业现场用产品完成交付，负责企业领域包、接入配置、专家组合和交付验收。企业的业务负责人、分析师、数据与安全负责人是 FDE 的协作方，提供口径、政策、标准答案和授权。v0.4 中“把分析方法沉淀为 Skill、组装专家 Agent”的职责按此拆分，通用方法归 RDE，企业内的方法变体和专家组合归 FDE |
| D2 | 三层内容 | **产品核心**与行业无关，由 RDE 按版本发布。**示例领域包**是电商样例“澄川零售”，由 RDE 维护，只用于文档、测试和演示，不随产品部署到企业。**企业领域包**由 FDE 为每家企业建立和维护 |
| D3 | 行业中立规则 | 产品核心的工具名、字段名、枚举、错误码、事件、登记类别、通用 Skill 和产品级专家原型不得出现行业词。行业内容只能出现在示例值、示例领域包和企业领域包里。契约检查增加行业词检查。现有残留改名，`incremental_vs_no_campaign` 改为 `incremental_vs_no_intervention`，`FIRST_PAYMENT_UNKNOWN` 改为 `FIRST_EVENT_UNKNOWN`，规则入参中的 `campaign` 改为 `program` |
| D4 | 领域包 | 领域包是一组按配置即代码管理的定义，包含清单、数据源与资产登记、语义定义与映射、规则与政策、质量要求、监控定义与路由、展示与消息模板、交付目标、受众与访问策略、企业 Skill、专家模板、具名流程、标准答案与反例。领域包里的每一项都是已有登记类别下的一个版本，经 CP01 的发布流程生效。FDE 不能绕过发布、授权和质量门 |
| D5 | 扩展点与产品变更的界线 | FDE 可以做的是在已有登记类别下登记定义，用产品支持的适配器类型接入数据源和目标系统，用已有工具组合 Skill、专家模板和具名流程。需要 RDE 做的是新增或修改工具与契约字段、新增登记类别、新增适配器类型、新增分析或求解方法的实现、新增对外动作类型。FDE 遇到后一类需求时走产品需求回流，不在现场改产品 |
| D6 | 通用方法与样例的归属 | 24 个 Skill 是产品的通用方法，正文不含行业内容，行业细节通过语义、规则和模板的定义引用。以电商命名的专家模板和具名流程属于示例领域包。产品只提供与行业无关的专家原型 |
| D7 | 升级兼容 | 领域包在清单中声明兼容的产品版本范围。[P9](#protocol) 的兼容规则同样保护领域包，产品升级不得使已生效的领域包失效。破坏性变更必须提供迁移说明和迁移检查 |
| D8 | 两类验收 | **产品验收**由 RDE 负责，用示例领域包回放，并且至少用第二个非电商的示例领域包证明行业中立。**交付验收**由 FDE 负责，用企业的标准答案与反例回放。产品验收通过不代表某家企业可以上线 |
| D9 | 两条计划线 | 产品路线图由 RDE 执行，即 v0.4 的 W00 至 W20。交付手册由 FDE 在每家企业执行，包含现场调研、领域包建设、交付验收和移交。v0.4 的“真实工单复盘”拆成两处，产品侧收集 FDE 与首批企业的需求，交付侧由 FDE 在现场复盘该企业的工单 |
| D10 | 面向 FDE 的产品面 | 产品必须提供领域包工具链（校验、差异、预演、发布、回退）、管理接口与处置台、诊断与运行观测、交付文档和产品需求回流渠道。这些是产品范围，纳入产品路线图和产品验收 |

面向 FDE 的设计见[交付与领域包](../delivery/README.md)。
