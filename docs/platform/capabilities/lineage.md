# CP06　对象与血缘

[文档首页](../../README.md) / [平台设计](../README.md)　　[平台模块](../README.md#modules) · [跨服务契约](../contracts/README.md) · [平台验收](../acceptance.md) · [领域服务](../../services/README.md) · [CP06 工程边界](../../engineering/control.md#cp06)

## 源数据被撤回，哪些历史结果要停止复用？

由精确的源版本反查派生样本、报告、导出件与订阅。立即阻断不再获准的读取，再收集各服务的清理回执。恢复旧索引时须先核对撤销进度。

| 交接项 | 约定 |
| --- | --- |
| 权威对象与主要入口 | 唯一的跨域索引。对象定位、依赖边、失效进度，删除与撤回的受理。`ResolveRef`、`RegisterEdges`、`AcceptErasure` |
| 不归本模块的内容 | 访问记录归 [CP07](audit.md#calls)。数据集的生命周期属性归 DATA-05。数据域内的来源、字段和快照依赖归 DATA-06 |
| 领域必须提供的内容 | 提交后登记的依赖清单、内容、版本、来源、存储责任、用途，以及 `ApplyErasure` 的处理回执 |
| 失效时怎样处理 | 无法核实来源和可见性时禁止复用 |
| 产品侧（RDE）需要提供的接口或机制 | 报告、文件、快照的版本、授权、保留和回收 |
| 首期可用的实现方式 | 受控对象存储与元数据索引，保留每一步的输入输出关系 |

按 [v0.4 修订决议](../../architecture/revision-v0.4.md#owners)的 O5、O10、O12 修订。

**协作模块**　[DATA-06 血缘与影响查找](../../services/data/capabilities/lineage.md) · [QUALITY-06 判定、适用性与撤销](../../services/quality/capabilities/validity.md) · [MEM-06 候选与撤回](../../services/memory/capabilities/case-governance.md)

## 影响传播与撤回

当资产、口径、文档或审批变更时，事件包含目标对象的旧版与新版、生效时间、适用范围、修订原因和责任人。依赖索引找出相关数据集、分析、报告、订阅、批准和知识案例。技术性副本迁移经核实内容相同后可保持原引用。业务内容变化按影响范围处理。

- 尚未交付的结果暂停使用，选择新版本后重新做受影响计算、证据检查和授权。
- 已交付的历史版本保留当时依据，按政策标记失效或被替代。影响用户行动时启动更正或人工通报，记录不能撤回的副本。
- 因权限、隐私或保留期撤回的内容停止检索和下载，不能用历史重放承诺绕过现行访问政策。

<a id="lineage"></a>

## CP06　对象、血缘和撤销传播

### 谁是跨域血缘的主人

**CP06 是唯一的跨域索引。** 跨服务的“谁依赖谁”只在这里回答。

| 问题 | 主人 | 说明 |
| --- | --- | --- |
| 跨域依赖边与失效传播 | CP06 | 由生产方在本域提交后经 `RegisterEdges` 登记。别处不另建跨域索引 |
| 数据域内的来源、字段和快照依赖 | 数据服务 DATA-06 | 只维护数据域内的关系，并把跨域可见的部分提供给 CP06。公开工具 `data.get_lineage` 读取 CP06 索引，再由 DATA-06 做字段解释与可见性裁剪 |
| 语义映射与数据资产的反查 | CP06 | 语义映射单向引用 `asset_ref`，数据资产不内嵌映射引用，反查走本索引 |
| 数据集版本及其状态、保留期、敏感级别 | 数据服务 DATA-05 | CP06 不重复保存，需要时按定位回源 |
| 谁在何时读过什么 | CP07 | 访问记录是审计事实，不进入血缘图 |

### 资源索引的最小模型

| 表 | 关键字段与约束 | 典型查询 |
| --- | --- | --- |
| `cp_resource` | 主键为类型与精确引用。只存**定位**与**失效进度**，即所属服务、内容摘要、登记状态、失效代次和处置水位。粒度、敏感级别、保留策略、可用截止等生命周期属性不在这里保存，由所属服务回答。物理路径仅由所属服务解析 | 按类型和版本定位所有者，不能凭同名对象跨域解析。需要生命周期属性时回源 |
| `cp_edge` | 输入类型与引用、输出类型与引用、用途、字段角色、变换或方法版本。按正反两向索引 | 找上游证据、找依赖某个修订的计划、看板、模板或订阅 |
| `cp_attestation` | 目标类型与引用、核验或授权记录、作用范围摘要、有效期、状态 | 按使用目标检查证据，避免把检查记录当成内容依赖形成循环 |
| `cp_hold` | 持有关系、范围、原因、责任人、到期与解除状态。按对象和生效期检索 | 合法留存期间限制删除，但不会自动允许业务访问 |
| `cp_invalidation` | 来源修订、原因、失效代次、受影响对象、处置、回执 | 按事件、目标及处置范围幂等，补入更大范围时追加差额。按未完成处置和截止时间查积压 |

**写入顺序**　以下所有关联键均含租户。审批占用账由 [CP02](authorization.md#checks-and-approval) 或权威审批系统维护，本模块仅索引其受限引用。先将数据写入不可公开的临时位置并校验摘要和完整性。生产服务在一次本地事务内提交结果清单、依赖明细与待投事件。**提交之后**，生产方调用 `RegisterEdges` 登记依赖边，未提交的结果不登记。登记失败从本域待投记录重试。索引登记后，读取方按精确对象回源验证。缺依赖、索引滞后或版本不明时只允许受限对账。平台索引不托管原始数据，也不绕过 Dataset 管理器直接回收文件。

**读取顺序**　每次解引用的访问事实由所属服务经 `AppendAudit` 记入 CP07，本模块不保存访问记录。检查调用者、对象类型、业务用途和版本。核实当前源权利、受影响范围和失效代次，再验证消费动作所需的质量与批准。最后由所有者签发最小内容或受控预览。长分页读取在每页检查授权和固定快照，失效后停在上一个完整页面。不把分页截断结果当作全量。

<a id="boundary"></a>

### 晚到的依赖边也必须收到撤销

领域服务保存真实的输入输出清单与使用截止。数据服务的 [DATA-06](../../services/data/capabilities/lineage.md) 负责业务查询、字段解释与可见性裁剪。平台只登记跨域关系及失效进度，不能签发源对象的可读资格。

1. `RegisterEdges` 的请求与响应见[控制端口目录](../contracts/README.md#ports)。它以租户、生产者、输出类型和精确版本为唯一身份，校验清单摘要、必需输入及读到的上游代次。重复同摘要返回原登记结果，同版本异摘要隔离。先保存完整依赖并标为待核，再校验上游，从未发布状态转可查询。
2. 撤销时先由权威端提高失效代次。异步遍历已登记的边，新增边登记时也要反查未结和已结的撤销。登记与撤销并发时，按同一上游的代次条件认领，代次变化重新核对。索引暂不可用时按已签清单回源，不能确认当前有效就不放行。
3. `cp_invalidation` 保存根事件、传播至的精确版本、撤回范围与处置水位。多条路径汇合时合并受影响范围，只去重已经处理的部分。新路径带来额外字段、受众或副本时追加处置，不得因命中过同一个目标而跳过。恢复前核对生产者已提交水位和迟到补发，遗漏项重新打开。

`cp_attestation` 记录复核和授权关系，不参与内容图的递归。关联证据失效仍须重查消费资格。保留义务只限制清理，不允许继续对外查询。

<a id="erasure"></a>

### 删除与撤回的受理

删除与撤回的入口是平台治理流程，不是某个领域工具。受理在本模块登记，处理在各域完成。

| 步骤 | 谁做 | 入口 |
| --- | --- | --- |
| 受理 | 数据与安全负责人 | 受限管理接口 `AcceptErasure`。登记 `erasure_ref`、依据、目标对象、范围和答复期限 |
| 阻断 | CP06 | 同一事务提高目标的失效代次，发布 `platform.erasure.requested`。此后新读取即被拒绝 |
| 展开 | CP06 | 沿依赖边找出各域受影响的对象，按域生成处置项 |
| 处理 | 各领域服务 | 各域实现本域的 `ApplyErasure` 端口。入参为 `erasure_ref`、本域的目标对象和依据。处理内容库、缓存、索引、导出件和派生结果 |
| 回报 | 各领域服务 | `ApplyErasure` 返回 `DONE`、`RETAINED` 或 `PENDING`。`RETAINED` 必须给出合法保留依据与隔离方式，`PENDING` 给出预计完成时间 |
| 结案 | 数据与安全负责人 | 所有处置项为 `DONE` 或有依据的 `RETAINED` 后，经受限管理接口结案。超过答复期限的处置项升级 |

`cp_erasure` 保存受理记录，`cp_erasure_item` 按域和对象保存处置项与回执。两张表以 `erasure_ref` 关联到 `cp_invalidation`。各域不得自行受理跨域删除，收到用户请求时转交治理流程。

<a id="erasure-modules"></a>

**各域的实现模块。** `ApplyErasure` 的入口是事件 `platform.erasure.requested`，下表的模块就是该事件登记的订阅方。每个模块在自己的能力页写明删什么、保留什么、怎样回报和下游派生如何失效。

| 域 | 实现模块 | 本域处置的对象 |
| --- | --- | --- |
| 数据 | [DATA-05](../../services/data/capabilities/dataset.md#erasure) | 数据集版本及副本、结果页、快照清单、域内血缘边 |
| 语义 | [SEMANTIC-01](../../services/semantic/capabilities/definition-registry.md#erasure) | 逻辑计划与参数、术语条目、定义草稿中的示例值。已发布定义的撤销走 `RevokeRelease` |
| 规则 | [RUL-04](../../services/rule/capabilities/evaluation.md#erasure) | 事实包、判定轨迹、约束集、验证报告样例 |
| 加工 | [PROCESSING-05](../../services/processing/capabilities/result-registration.md#erasure) | 变换运行的暂存输出、控制量明细、输入输出登记和保存操作 |
| 分析 | [ANA-06](../../services/analytics/capabilities/evidence.md#erasure) | 分析记录、研究设计、模型输入引用和诊断件 |
| 展示 | [VIS-06](../../services/visualization/capabilities/artifact-access.md#erasure) | 产物版本、清单、论断集、导出件和查看器缓存 |
| 知识 | [KNOW-06](../../services/knowledge/capabilities/publication.md#erasure) | 文档版本、索引、摘要、引用副本、事实与事件修订 |
| 质量 | [QUALITY-06](../../services/quality/capabilities/validity.md#erasure) | 检查运行的复算明细、观测样例和论断副本 |
| 监控 | [MON-06](../../services/monitoring/capabilities/corrections.md#erasure) | 观测、检测运行、事故修订的证据引用和订阅的接收范围 |
| 决策 | [DEC-06](../../services/decision/capabilities/decision-record.md#erasure) | 问题版本、情景、搜索记录、评价和建议 |
| 交付 | [ACT-06](../../services/action/capabilities/remediation.md#erasure) | 意图、载荷清单、正文与附件副本、证据链接 |
| 记忆 | [MEM-06](../../services/memory/capabilities/case-governance.md#deletion) | 上下文、偏好、历史索引、反馈、复盘和案例候选 |
| 平台评测 | [CP08](evaluation.md#sample-withdrawal) | 评测样本及其快照、缓存和报告 |
| 平台审计 | [CP07](audit.md#subscriptions) | 审计事实、调用记录和访问记录按审计保留义务回报 `RETAINED`。另冻结组合披露台账中涉及目标的待披露占位 |

**案例撤回**　知识服务依赖记忆服务，反向不调用。记忆服务发布 `memory.case.withdrawn`，知识、展示和 [CP08](evaluation.md#sample-withdrawal) 订阅。订阅方处理本域副本后，经同一回报通道把进度登记为处置项。记忆服务不需要知道有哪些订阅方，也不等待它们。

### 失效传播决策

| 原因 | 先做什么 | 如何处理已派生结果 |
| --- | --- | --- |
| 有新批次 | 老版本仍说明当时已知事实 | 按任务新鲜度与水位决定是否重算。新批次不静默替换旧引用 |
| 虚拟依赖过期 | 停止重算该虚拟结果 | 独立留存且合法的物化副本可按原授权核对，注明重放能力下降 |
| 发现业务错误 | 标记受影响范围暂停交付，保留可审计历史 | 按依赖顺序重取、重算、复核，已发送内容走更正意图 |
| 撤权或合规删除 | 先拒绝相关主体或用途的新访问，禁止在传播队列完成前继续读取 | 按衍生许可检查缓存、向量、导出、知识与评测。合法独立保留需有批准依据 |
| 权威定义或模板退役 | 不给新任务默认绑定 | 在途运行核实兼容范围。若涉及安全撤销立即停止，不等待自然到期 |

**传播一致性**　撤销操作先提升权限或对象失效代次，可信决策点实时感知。异步消费者按受影响边遍历，按事件和目标去重并记录处理水位。依赖索引尚未覆盖的时段，消费者根据结果清单同步验证关键上游，无法证明有效就阻断。清理完成要求内容库、缓存、索引及消费者均有回执或有明确例外。备份恢复先重放失效清单再对外开放。

<a id="transitions"></a>

### 登记、失效与删除的迁移入口

| 对象 | 迁移 | 入口 |
| --- | --- | --- |
| 资源登记 | 无 → 待核 `PENDING_VERIFICATION` | 管理接口 `RegisterEdges`，生产方提交后调用 |
| 资源登记 | 待核 → `REGISTERED` | 管理接口 `RegisterEdges` 内的上游校验通过。滞后的校验由计时器重试 |
| 资源登记 | 任意 → `QUARANTINED` | 管理接口 `RegisterEdges`。同版本异摘要 |
| 失效代次 | 提高 | 事件。所属服务发布的撤回、更正或定义变更事件，以及 `platform.definition.revoked`、`platform.grant.revoked`。管理接口 `AcceptErasure` |
| 失效处置 `cp_invalidation` | 待处置 → 已处置 | 管理接口。消费方回报处理回执 |
| 失效处置 | 已处置 → 重新打开 | 管理接口 `RegisterEdges`。晚到的边命中已结的撤销 |
| 删除受理 `cp_erasure` | 无 → 已受理 | 管理接口 `AcceptErasure` |
| 删除处置项 | 待处理 → `DONE`、`RETAINED`、`PENDING` | 管理接口。各域 `ApplyErasure` 的回报 |
| 删除处置项 | `PENDING` → 已升级 | 计时器。答复期限到达 |
| 删除受理 | 已受理 → 已结案 | 管理接口。负责人经受限管理接口结案 |
| 持有 `cp_hold` | 建立、解除 | 管理接口。合规负责人经受限管理接口操作。到期由计时器提醒，不自动解除 |

<a id="subscriptions"></a>

### 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../contracts/README.md#event-catalog)。“事件标识”指按生产者与 `event_id` 去重，“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃。处理失败按退避重试，超过上限进入 `cp_quarantine` 转人工。处理只写本模块的表，不在消费事务内同步调用事件的生产方。继续发出的事件带 `parent_event_id`，`chain_depth` 加一，超过[上限 16](events.md#catalog)时隔离。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `analytics.record.invalidated` | ANA-06 | CP06 | 提高该分析记录的失效代次，沿依赖边登记处置项 | 事件标识。排序键 `analysis_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `data.dataset.state_changed` | DATA-05 | CP06 | 目标状态为 `QUARANTINED`、失效或销毁时提高失效代次，沿依赖边登记处置项 | 事件标识。排序键 `dataset_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `data.asset.schema_changed` | DATA-01 | CP06 | 提高旧对象代次的失效代次，经索引反查映射与派生结果并登记处置项 | 事件标识。排序键 `asset_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `decision.recommendation.invalidated` | DEC-06 | CP06 | 提高该建议的失效代次，沿依赖边登记处置项 | 事件标识。排序键 `decision_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `knowledge.case.withdrawn` | KNOW-06 | CP06 | 提高该案例文档的失效代次，沿依赖边登记处置项 | 事件标识。排序键 `case_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `knowledge.edition.withdrawn` | KNOW-01 | CP06 | 提高该文档版本的失效代次，沿依赖边登记处置项 | 事件标识。排序键 `document_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `knowledge.conflict.resolved` | KNOW-05 | CP06 | 对裁决中被否定的事实版本提高失效代次，沿依赖边登记处置项 | 事件标识。排序键 `conflict_group` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `memory.feedback.confirmed` | MEM-04 | CP06 | 为 `target_ref` 登记一条待更正的处置项，跟踪所属服务的修订回报。不自行提高失效代次 | 事件标识。排序键 `feedback_id` | 重试，超限入隔离转人工。处置项未结不算完成 | 无 |
| `memory.case.withdrawn` | MEM-06 | CP06 | 提高该案例的失效代次，登记 KNOW-06、VIS-06、CP08 三方的处置项并跟踪回报 | 事件标识。排序键 `case_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `monitoring.incident.corrected` | MON-04 | CP06 | 提高被更正的 `alert_ref` 修订的失效代次，沿依赖边登记处置项 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `monitoring.incident.retracted` | MON-04 | CP06 | 提高该事故全部 `alert_ref` 修订的失效代次，沿依赖边登记处置项 | 事件标识。排序键 `incident_key` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `processing.package.revoked` | PROCESSING-06 | CP06 | 提高该包版本的失效代次，沿依赖边登记处置项 | 事件标识。排序键 `package_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `quality.attestation.issued` | QUALITY-06 | CP06 | 在 `cp_attestation` 登记该结论的目标、作用范围、有效期与状态 | 事件标识。排序键 `quality_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | 无 |
| `quality.attestation.revoked` | QUALITY-06 | CP06 | 更新 `cp_attestation` 的状态，按目标找出已放行的消费并登记待重查的处置项 | 事件标识。排序键 `quality_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | 无 |
| `rule.evaluation.invalidated` | RUL-04 | CP06 | 提高该判定与约束集的失效代次，沿依赖边登记处置项 | 事件标识。排序键 `evaluation_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `semantic.definition.changed` | SEMANTIC-01 | CP06 | 回滚或撤销时提高被撤对象版本的失效代次，沿依赖边登记处置项 | 事件标识。排序键 `scope_id` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `visualization.artifact.withdrawn` | VIS-06 | CP06 | 提高该产物版本的失效代次，沿依赖边登记处置项 | 事件标识。排序键 `artifact_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `platform.definition.revoked` | CP01 | CP06 | 提高该定义版本的失效代次，沿依赖边登记处置项并跟踪各域回报 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |
| `platform.grant.revoked` | CP02 | CP06 | 提高 `scope_ref` 范围内对象的失效代次，沿依赖边登记处置项并跟踪各域回报 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。处置项未结不算完成 | `platform.resource.invalidated` |

**回路靠去重截断。** 所属服务的失效事件经本模块变成 `platform.resource.invalidated`，下游处理后又会发布自己的失效事件并回到本模块。本模块按 `root_event_id` 与目标对象去重，同一根事件对同一对象只登记一次处置项，已处置的对象不再发布新事件。`chain_depth` 达到[上限 16](events.md#catalog) 时停止传播并隔离，转负责人核对依赖图。

## 验收与故障注入

在源版本撤回并完成首轮遍历后，再登记引用它的历史报告和缩略图。两者均不得开放，须补发清理任务。经另一条路径发现第二组接收人时，只新增这组处置记录。

再验证主责。`cp_resource` 中查不到保留期和敏感级别字段，`data.get_lineage` 的跨域结果与 CP06 索引一致。受理一项删除后，任一域未回报前不得结案。

[P-02](../acceptance.md#P-02) · [P-03](../acceptance.md#P-03) · [P-12](../acceptance.md#P-12) · [P-20](../acceptance.md#P-20) · [RT08](../acceptance.md#RT08)。
