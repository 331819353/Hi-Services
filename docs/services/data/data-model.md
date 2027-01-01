# 数据服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [数据服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/data.yaml)

<a id="catalog"></a>

## 数据源、物理对象、元数据、数据资产和 Dataset

### 用一笔支付区分五个概念

| 概念 | 回答的问题 | 以 P07 为例 |
| --- | --- | --- |
| 数据源 Data Source | 通过哪个系统、协议和授权连接访问数据？ | `DS001` 企业离线数仓的只读连接 |
| 物理对象 Physical Object | 信息实际存放或暴露在哪里？ | `trade_dw.dwd_payment_success` 中有 P07。视图、API 端点、登记文件也可以是物理对象 |
| 元数据 Metadata | 如何描述、解释和管理这些对象？ | `payment_id` 唯一、`amount_minor` 按分存储、每天更新、交易团队维护 |
| 数据资产 Data Asset | 哪种数据资源由团队持续维护、授权并保证供给？ | `asset_payment_success@3` 提供支付级事实，声明认证范围、历史覆盖和刷新要求 |
| 数据集 Dataset | 本次实际交付了哪一份可供消费的数据？ | `ds_east90_customer@1` 中 C5 只有一行，金额含 P07、P08，已无法逐笔拆分 |

**资产是持续的供给承诺，数据集版本是一次确定的数据交付。** 同一资产可以产生多份数据集，多个资产也可以共同生成一份数据集。一张表可以提供不同字段范围的资产，一个逻辑资产也可以有数仓表、视图等多种经核验的实现。元数据贯穿上述对象。

```mermaid
flowchart TB
    S["数据源 DS001"] --> O["支付明细表"]
    O --> A["支付明细资产"]
    A --> Q["本次查询计划"]
    F["首付标签资产"] --> Q
    R["退款明细资产"] --> Q
    Q --> E["查询执行"]
    E --> V["客户净额数据集版本"]
    E --> B["实际来源快照清单"]
    V --> U["财务对账"]
    V --> T["授权汇总变换"]
    T --> W["区域汇总数据集版本"]
```

若客户净额表每月都被财务、经营和营销团队使用，可为稳定的结构、计算口径和生产流程指定负责人，补齐更新周期、质量阈值、权限、样例与回算规则，经评审登记为公共资产。旧数据集保留原范围和批次，新资产可按约定持续生产后续版本。单纯延长一张临时表的保留期无法提供这些保证。

### 目录和运行记录如何关联

| 对象与标识 | 最少需要保存的内容 | 变更或责任归属 |
| --- | --- | --- |
| `source_id`、`source_ref` | 来源标识及精确版本，登记连接器、方言、能力、网络区域、凭据引用、只读范围、源负责人 | 平台维护连接，凭据只在受控执行环境解析 |
| `object_ref` | 库表或文件版本、字段及类型、分区、键、结构版本、时间精度 | 元数据平台同步，结构漂移触发映射复核 |
| `asset_ref` | 资产 ID 和版本、可用实现、粒度、范围、更新承诺、认证状态、负责人 | 数据负责人批准可替换的物理实现。资产不内嵌 `mapping_ref` 或语义对象引用，语义映射单向引用资产，反查经 CP06 |
| `query_ref` | 口径、计划、映射与编译版本、参数类型和值、输出结构、预计成本、授权限制、状态及有效期 | **DATA-02 签发并保存，是唯一真源。** [`semantic.generate_query`](../semantic/contracts/README.md#generate_query) 只转交。到期、吊销和因定义变更失效都在数据侧判定，变更范围或来源需重新规划 |
| `query_template_ref` | 模板 ID 和版本、固定的资产与字段、键、过滤边界、参数结构、允许用途和批准记录 | **DATA-02 登记**，`definition` 类引用，经 `platform.list_refs` 发现。语义服务只绑定参数 |
| `controls_ref` | 源表控制总量。模板版本、绑定参数、实际快照、每个控制量的名称、单位和值、来源类别 `SOURCE` | **DATA-03 取数，DATA-05 登记。** 只在计划绑定控制量用途的取数模板时产生。加工侧控制量归加工服务，来源类别为 `TRANSFORM` |
| `execution_id` | 运行和步骤、实际主体、引擎任务 ID、尝试次数、用量、状态和错误摘要 | 每次真实提交可追踪，处理超时和取消 |
| `snapshot_ref` | 实际读取的各源版本、分区、水位、文件版本、读取时刻和重放期限 | 对多源查询可引用一份逐源快照清单 |
| `dataset_ref` | 数据集 ID 和版本、结构、粒度、快照、来源、存储、权限和生命周期 | **DATA-05 是唯一登记方**，引用由它分配。生产服务对内容负责，提交清单后版本才进入 `READY` |
| `transform_ref` | 输入输出版本、变换逻辑与参数、前后行数、键及控制总量 | 变换计划和运行记录归加工服务。跨域依赖由加工服务在提交后登记到 CP06 |

元数据按五个方面维护。技术元数据描述字段、分区与键，业务元数据指向术语和正式定义，运行元数据记录水位、任务与用量，治理元数据记录密级、负责人和保留规则，血缘元数据连接上下游。已有企业目录优先承担主数据维护，服务端保存必要索引及运行时使用的版本。

<a id="storage"></a>

## 数据对象、主键和一致性

### 核心逻辑表

以下键均以 `tenant_id` 为先导。托管任务中的执行、尝试和提交记录另记[运行与步骤身份](../../platform/capabilities/orchestration.md#execution) `run_id + step_id`，直调只有服务端生成的 `call_id`，表中省略。登记时按可信上下文校验租户一致，引用不可跨租户解析。大表文件、完整 SQL 和敏感绑定值只放在获准的存储区，表中留存受限引用、结构与摘要。

| 逻辑表 | 逻辑主键、内容 | 约束或访问索引 |
| --- | --- | --- |
| <a id="table-data-asset"></a><a id="table-data-source"></a>`data_source`、`data_asset`<br>[DATA-01](capabilities/catalog.md) · [DATA-02](capabilities/query-planner.md) · [DATA-04](capabilities/file-reader.md) | `source_ref`、`asset_ref`，连接器版本、物理对象标识、能力、结构、粒度、分类和所有者 | 按来源、域、类型和登记名称过滤。一个对象可经不同批准路径绑定多份资产 |
| <a id="table-data-object-version"></a><a id="table-data-asset-binding"></a>`data_object_version`、`data_asset_binding`<br>[DATA-01](capabilities/catalog.md) | `object_ref` 与 `(asset_ref, object_ref, binding_role)`，含原生对象键、创建代次、结构修订、投影、行限制及承诺证明 | 同一来源、原生对象键、创建代次与结构修订组合唯一。按对象反查全部资产及待重验的计划。物理对象版本在 CP01 的登记类别为 `data.object` |
| <a id="table-data-plan"></a>`data_plan`<br>[DATA-02](capabilities/query-planner.md) | `bound_plan_ref`，来源方的 `logical_plan_ref`、`query_template_ref` 或变换依据、候选映射、参数摘要、依赖的语义对象版本、编译环境、授权范围、资源、状态及期限 | 对外 `query_ref` 在有值时唯一，只在本表保存。按逻辑计划、语义对象版本与结构版本反向查找，可单独吊销。状态见[状态与迁移入口](#states) |
| <a id="table-data-query-template"></a><a id="table-data-parse-profile"></a>`data_query_template`、`data_parse_profile`<br>[DATA-02](capabilities/query-planner.md) · [DATA-04](capabilities/file-reader.md) | `query_template_ref` 与 `parse_profile_ref`。模板含固定资产、投影字段、键、过滤边界、类型化参数结构、允许用途、负责人和批准记录。用途为 `control_total` 的模板另列每个控制量的名称、单位和聚合表达式。解析契约含表头、字段位置、类型、编码和缺失值规则 | `(template_id, version)`、`(profile_id, version)` 唯一，版本不可变。内容状态归本域，生效状态读 CP01。在 CP01 登记为类别 `data.query_template`、`data.parse_profile`，供 `platform.list_refs` 发现 |
| <a id="table-data-snapshot-item"></a><a id="table-data-snapshot"></a>`data_snapshot`、`data_snapshot_item`<br>[DATA-03](capabilities/query-executor.md) · [DATA-06](capabilities/lineage.md) | `snapshot_ref` 和 `(snapshot_ref, source_ref, asset_ref, slice_id)`，原生版本、分区、可见截止、水位、清单摘要、重放能力 | 同一项只允许一个已确认版本。按资产和受影响分区查反向依赖 |
| <a id="table-data-snapshot-group"></a>`data_snapshot_group`<br>[DATA-03](capabilities/query-executor.md) | `snapshot_group_ref`，应满足的资产集与共享版本约束、锁定版本、状态 | 按修订号比较并更新。后续步骤只能确认同一组已固定的数据范围，不能重选最新批次。状态见[状态与迁移入口](#states) |
| <a id="table-data-attempt"></a><a id="table-data-execution"></a>`data_execution`、`data_attempt`<br>[DATA-03](capabilities/query-executor.md) · [DATA-04](capabilities/file-reader.md) | `execution_id` 和 `(execution_id, attempt_id)`，操作标识、请求摘要、后端令牌、任务号、挂起时的 `task_ref`、资源账本引用、状态、终态凭据 | 获准的操作标识在主体与用途范围内唯一，`data.query` 与 `data.read_file` 按规范化输入摘要去重。按来源和后端任务号对账，按运行状态、租约到期查待恢复任务 |
| <a id="table-data-result-page"></a>`data_result_page`<br>[DATA-03](capabilities/query-executor.md) | `(execution_id, result_revision, page_no)`，实际批次、输入游标摘要、受保护的续读引用、覆盖键、内容摘要、行数与结束证据 | 同一结果修订的输入游标摘要唯一。只在本页清单确认后推进续读点，冲突版本隔离 |
| <a id="table-data-copy"></a><a id="table-data-dataset"></a>`data_dataset`、`data_copy`<br>[DATA-04](capabilities/file-reader.md) · [DATA-05](capabilities/dataset.md) | `dataset_ref` 和 `(dataset_ref, copy_id)`，生产方、结构、口径、范围、上游、状态、隔离原因、提交期限、期限、内容清单、副本位置、原生对象代次、读取开关、目录修订号及清理代次 | `(dataset_id, version)` 与 `(producer, request_key, output_slot)` 分别唯一。所有生产方的版本都登记在这里，没有第二张数据集表。按保留策略、状态和到期时间回收。登记文件版本是 `data_object_version` 的一种，类别 `data.file`。保存目标空间登记为类别 `data.dataset_space` |
| <a id="table-data-control-set"></a>`data_control_set`<br>[DATA-03](capabilities/query-executor.md#source-controls) · [DATA-05](capabilities/dataset.md#source-controls) | `controls_ref`，`query_template_ref`、`query_ref`、`execution_id`、`snapshot_ref`、范围参数摘要、来源类别 `SOURCE`，以及逐项的 `(name, unit, value, currency)` | 与同一次执行的 `dataset_ref` 同事务登记，内容不可变。按快照和模板反查。到期与所属数据集版本一致。跨域读取时经 CP06 提供 `controls_ref → snapshot_ref` 的边，不含任何 `transform` 边 |
| <a id="table-data-read-lease"></a>`data_read_lease`<br>[DATA-05](capabilities/dataset.md) | `lease_ref`，对象、目的、允许列、消费者、策略版本、有效期与释放记录 | 按数据集和未终止租约检索。租约只保护读取一致性，不替代现行授权 |
| <a id="table-data-lineage-edge"></a>`data_lineage_edge`<br>[DATA-06](capabilities/lineage.md) | `(child_ref, parent_ref, edge_kind, field_path, scope_key)`，生产步骤、可见级别、覆盖区间及筛选和未命中依赖，另记向 CP06 提供的修订号 | 只存数据域内的来源、字段和快照依赖，不存变换、分析、报告等跨域边。父到子、子到父两个索引。对象级边用明确的全对象标识，避免空字段破坏唯一约束 |

**领域记录与平台索引。** [CP06](../../platform/capabilities/lineage.md#lineage) 是唯一的跨域血缘索引。[DATA-06](capabilities/lineage.md) 只维护数据域内的来源、字段和快照依赖，在数据集提交后经 `RegisterEdges` 提供给 CP06。加工、分析、展示等生产方各自在提交后登记自己的边，数据服务不代为登记。[`data.get_lineage`](contracts/README.md#get_lineage) 读取 CP06 索引并按当前权限裁剪，返回所依据的索引修订。访问记录归 CP07，不进血缘表。质量、审批等旁证经 `cp_attestation` 关联，不作为数据自身的上游内容，避免循环。

物理副本与逻辑版本分别维护。固定引用或可重放的虚拟结果可以没有自有副本。移动副本须先确认内容与访问政策相符。数据、语义定义、范围或业务逻辑变化需要新版本。

<a id="states"></a>

## 状态与迁移入口

每条迁移的触发入口只能是公开工具、管理接口、事件或计时器。管理接口见[契约页](contracts/README.md#admin)。没有列出的迁移不存在。

### 查询计划 `data_plan`

| 迁移 | 触发入口 |
| --- | --- |
| 新建 → `ACTIVE` | 公开工具 `semantic.generate_query` 经内部接口 `BindPlan` 请求绑定，DATA-02 签发 `query_ref` |
| `ACTIVE` → `EXPIRED` | 计时器，到达 `expires_at` |
| `ACTIVE` → `INVALIDATED` | 事件 `semantic.definition.changed` 命中计划依赖的语义对象版本，或事件 `data.asset.schema_changed` 命中所绑定的资产 |
| `ACTIVE` → `REVOKED` | 管理接口 `RevokePlan` |

三个终态互不转换。进入 `INVALIDATED` 或 `REVOKED` 时发布 `data.plan.invalidated`。`data.query` 对 `EXPIRED` 返回通用码 `REFERENCE_EXPIRED`，对另两个终态返回 `PLAN_EXPIRED`。`ACTIVE` 的计划可以多次执行，每次重验授权与预算。

### 执行 `data_execution`

| 迁移 | 触发入口 |
| --- | --- |
| 新建 → `RESERVED` | 公开工具 `data.query` 或 `data.read_file`，登记请求摘要和资源预留 |
| `RESERVED` → `SUBMITTED` | 同一次工具调用，提交令牌持久化后调用连接器 |
| `SUBMITTED` → `RUNNING` | 后端回执，由轮询计时器取得 |
| `RUNNING` → `SUCCEEDED`、`FAILED` | 后端终态回执，由轮询计时器取得。`SUCCEEDED` 时同事务提交数据集 |
| `SUBMITTED`、`RUNNING` → `UNKNOWN` | 计时器，租约到期而后端状态不可核实 |
| `UNKNOWN` → `SUCCEEDED`、`FAILED` | 对账计时器按提交令牌核实。超过对账期限仍不明时由管理接口 `ResolveExecution` 落定 |
| `RESERVED`、`SUBMITTED`、`RUNNING` → `CANCELLING` | 公开工具 `platform.cancel_task`，或硬上限计时器 |
| `CANCELLING` → `CANCELLED`、`SUCCEEDED`、`UNKNOWN` | 后端终态回执。取消到达前已完成的按 `SUCCEEDED` 处理 |

`UNKNOWN` 不是错误码。调用方拿到的是[挂起结果](contracts/README.md#async)，对应任务处于等待对账，确认终态前不重复提交。

### 快照组 `data_snapshot_group`

| 迁移 | 触发入口 |
| --- | --- |
| 新建 → `OPEN` | 公开工具 `semantic.generate_query` 绑定计划组的首个计划 |
| `OPEN` → `LOCKED` | 公开工具 `data.query`，首个分支按修订号固定实际版本清单 |
| `LOCKED` → `BROKEN` | 公开工具 `data.query`，后续分支核对出实际清单与锁定版本不一致，返回 `SNAPSHOT_MISMATCH` |
| `OPEN`、`LOCKED` → `RELEASED` | 计时器，组内计划全部到期。或管理接口 `ReleaseSnapshotGroup` |

`BROKEN` 的组不能再被确认，需要时按新组重做全部分支。

### 数据集版本 `data_dataset`

| 迁移 | 触发入口 |
| --- | --- |
| 新建 → `CREATING` | 公开工具 `data.query`、`data.read_file`，或生产方的公开工具经内部接口 `ReserveDataset` 预留版本 |
| `CREATING` → `REGISTERING` | 生产方公开工具的同一次运行经 `SubmitManifest` 提交输出清单。此时内容已写完，消费者不可读 |
| `REGISTERING` → `READY` | 生产方公开工具的同一次运行经 `CommitDataset` 确认本域记录已提交。数据服务自己的查询和文件读取在同一目录事务内连续完成前两步 |
| `CREATING`、`REGISTERING` → `FAILED` | 生产方经 `AbortDataset` 报告失败或取消。或计时器，预留超时 |
| `REGISTERING` → `QUARANTINED` | 计时器，超过提交期限仍未收到 `CommitDataset`。清单摘要与暂存内容不符时同样处理 |
| `READY` → `QUARANTINED` | 事件 `platform.erasure.requested`、`processing.package.revoked` 或上游数据集的 `data.dataset.state_changed` 命中。或管理接口 `QuarantineDataset` |
| `QUARANTINED` → `READY` | 生产方的恢复计时器补交 `CommitDataset` 且摘要一致，只适用于提交超时。其余原因经管理接口 `ReleaseDataset` 复核后放行 |
| `QUARANTINED` → `FAILED`、`DELETED` | 管理接口 `DiscardDataset`。`FAILED` 用于从未进入过 `READY` 的版本 |
| `READY` → `EXPIRED` | 计时器到期，或事件使必要依赖失效 |
| `READY`、`EXPIRED` → `ARCHIVED` | 管理接口 `ArchiveDataset`，或保留策略计时器 |
| `EXPIRED`、`ARCHIVED`、`FAILED` → `DELETED` | 清理计时器，依赖与保留义务解除后执行 |

每次迁移发布 `data.dataset.state_changed`。`REGISTERING` 与 `QUARANTINED` 的版本对业务消费者不可见，`data.get_dataset` 只在受限治理视图返回这两个状态。`READY` 只说明生产完成，能否消费由入口的 `CheckUse` 决定。
