# 数据服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [数据服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/data.yaml)

<a id="catalog"></a>

## 数据源、物理对象、元数据、数据资产和 Dataset

### 用一笔支付区分五个概念

| 概念 | 回答的问题 | 以 P07 为例 |
| --- | --- | --- |
| 数据源 Data Source | 通过哪个系统、协议和授权连接访问数据？ | `DS001` 企业离线数仓的只读连接 |
| 物理对象 Physical Object | 信息实际存放或暴露在哪里？ | `trade_dw.dwd_payment_success` 中有 P07。视图、API 端点、登记文件也可以是物理对象 |
| 元数据 Metadata | 如何描述、解释和管理这些对象？ | `payment_id` 唯一、`amount_fen` 按分存储、每天更新、交易团队维护 |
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
| `asset_ref` | 资产 ID 和版本、可用实现、粒度、范围、更新承诺、认证状态、负责人、语义引用 | 数据负责人批准可替换的物理实现 |
| `query_ref` | 口径、计划、映射与编译版本、参数类型和值、输出结构、预计成本、授权限制及有效期 | 语义入口由 [`semantic.generate_query`](../semantic/contracts/README.md#generate_query) 返回，物理取数模板由受信宿主发起。数据运行时负责绑定，变更范围或来源需重新规划 |
| `execution_id` | 运行和步骤、实际主体、引擎任务 ID、尝试次数、用量、状态和错误摘要 | 每次真实提交可追踪，处理超时和取消 |
| `snapshot_ref` | 实际读取的各源版本、分区、水位、文件版本、读取时刻和重放期限 | 对多源查询可引用一份逐源快照清单 |
| `dataset_ref` | 数据集 ID 和版本、结构、粒度、快照、来源、存储、权限和生命周期 | 由数据集管理器登记，生产服务对内容负责 |
| `transform_ref` | 输入输出版本、变换逻辑与参数、前后行数、键及控制总量 | 新变换由加工服务记录，血缘索引统一提供查询 |

元数据按五个方面维护。技术元数据描述字段、分区与键，业务元数据指向术语和正式定义，运行元数据记录水位、任务与用量，治理元数据记录密级、负责人和保留规则，血缘元数据连接上下游。已有企业目录优先承担主数据维护，服务端保存必要索引及运行时使用的版本。

<a id="storage"></a>

## 数据对象、主键和一致性

### 核心逻辑表

以下键均以 `tenant_id` 为先导。执行、尝试和提交记录还绑定[运行与步骤身份](../../platform/capabilities/orchestration.md#execution) `run_id + step_id`，表中省略。登记时按可信上下文校验租户一致，引用不可跨租户解析。大表文件、完整 SQL 和敏感绑定值只放在获准的存储区，表中留存受限引用、结构与摘要。

| 逻辑表 | 逻辑主键、内容 | 约束或访问索引 |
| --- | --- | --- |
| <a id="table-data-asset"></a><a id="table-data-source"></a>`data_source`、`data_asset`<br>[DATA-01](capabilities/catalog.md) · [DATA-02](capabilities/query-planner.md) · [DATA-04](capabilities/file-reader.md) | `source_ref`、`asset_ref`，连接器版本、物理对象标识、能力、结构、粒度、分类和所有者 | 按来源、域、类型和登记名称过滤。一个对象可经不同批准路径绑定多份资产 |
| <a id="table-data-object-version"></a><a id="table-data-asset-binding"></a>`data_object_version`、`data_asset_binding`<br>[DATA-01](capabilities/catalog.md) | `object_ref` 与 `(asset_ref, object_ref, binding_role)`，含原生对象键、创建代次、结构修订、投影、行限制及承诺证明 | 同一来源、原生对象键、创建代次与结构修订组合唯一。按对象反查全部资产及待重验的计划 |
| <a id="table-data-plan"></a>`data_plan`<br>[DATA-02](capabilities/query-planner.md) | `bound_plan_ref`，逻辑计划、模板或变换依据、候选映射、参数摘要、编译环境、授权范围、资源及期限 | 对外 `query_ref` 在有值时唯一。按逻辑计划版本与结构版本反向查找，可单独吊销 |
| <a id="table-data-snapshot-item"></a><a id="table-data-snapshot"></a>`data_snapshot`、`data_snapshot_item`<br>[DATA-03](capabilities/query-executor.md) · [DATA-06](capabilities/lineage.md) | `snapshot_ref` 和 `(snapshot_ref, source_ref, asset_ref, slice_id)`，原生版本、分区、可见截止、水位、清单摘要、重放能力 | 同一项只允许一个已确认版本。按资产和受影响分区查反向依赖 |
| <a id="table-data-snapshot-group"></a>`data_snapshot_group`<br>[DATA-03](capabilities/query-executor.md) | `snapshot_group_ref`，应满足的资产集与共享版本约束、锁定版本、状态 | 按修订号比较并更新。后续步骤只能确认同一组已固定的数据范围，不能重选最新批次 |
| <a id="table-data-attempt"></a><a id="table-data-execution"></a>`data_execution`、`data_attempt`<br>[DATA-03](capabilities/query-executor.md) · [DATA-04](capabilities/file-reader.md) | `execution_id` 和 `(execution_id, attempt_id)`，操作标识、请求摘要、后端令牌、任务号、资源账本引用、状态、终态凭据 | 获准的操作标识在主体与用途范围内唯一。按来源和后端任务号对账，按运行状态、租约到期查待恢复任务 |
| <a id="table-data-result-page"></a>`data_result_page`<br>[DATA-03](capabilities/query-executor.md) | `(execution_id, result_revision, page_no)`，实际批次、输入游标摘要、受保护的续读引用、覆盖键、内容摘要、行数与结束证据 | 同一结果修订的输入游标摘要唯一。只在本页清单确认后推进续读点，冲突版本隔离 |
| <a id="table-data-copy"></a><a id="table-data-dataset"></a>`data_dataset`、`data_copy`<br>[DATA-04](capabilities/file-reader.md) · [DATA-05](capabilities/dataset.md) | `dataset_ref` 和 `(dataset_ref, copy_id)`，生产方、结构、口径、范围、上游、状态、期限、内容清单、副本位置、原生对象代次、读取开关、目录修订号及清理代次 | `(dataset_id, version)` 与 `(producer, request_key, output_slot)` 分别唯一。按保留策略、状态和到期时间回收 |
| <a id="table-data-read-lease"></a>`data_read_lease`<br>[DATA-05](capabilities/dataset.md) | `lease_ref`，对象、目的、允许列、消费者、策略版本、有效期与释放记录 | 按数据集和未终止租约检索。租约只保护读取一致性，不替代现行授权 |
| <a id="table-data-lineage-edge"></a>`data_lineage_edge`<br>[DATA-06](capabilities/lineage.md) | `(child_ref, parent_ref, edge_kind, field_path, scope_key)`，生产步骤、可见级别、覆盖区间及筛选和未命中依赖 | 父到子、子到父两个索引。对象级边用明确的全对象标识，避免空字段破坏唯一约束 |

**领域记录与平台索引。** [DATA-06](capabilities/lineage.md) 保留本域权威的读取、字段、快照与变换依赖，生产服务仍是自身内容和方法的责任方。通过 [CP06 的 `RegisterEdges`](../../platform/capabilities/lineage.md#lineage) 发布对象关系，由公共索引支持跨域查找。[`data.get_lineage`](contracts/README.md#get_lineage) 结合索引与权威记录按当前权限返回结果。质量、审批等旁证经 `cp_attestation` 关联，不作为数据自身的上游内容，避免循环。

物理副本与逻辑版本分别维护。固定引用或可重放的虚拟结果可以没有自有副本。移动副本须先确认内容与访问政策相符。数据、语义定义、范围或业务逻辑变化需要新版本。
