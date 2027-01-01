# 数据加工服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [数据加工服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/processing.yaml)

<a id="contract"></a>

## 变换说明、结果和过程记录

### 一次变换至少记录什么

| 对象 | 固定内容 | 维护方 |
| --- | --- | --- |
| 输入契约 | 精确数据集版本、实际快照、定义与结构版本、时间窗、粒度、候选键、单位、空值和可用性依据 | 数据服务登记，加工服务在入口校验。输入的使用许可由入口经 `CheckUse` 核对 |
| 变换说明 | 操作类型、版本化规则或一次性内联规则、类型化参数、字段映射、两侧粒度与预期基数、可加性依据、排序、时区、输出键、允许的样本变化 | 加工服务维护，引用业务负责人的口径 |
| 变换执行记录 | `transform_ref`、输入输出引用、实际执行环境、计划版本、逐步控制量、异常及限制。托管任务另记运行与步骤 | 加工服务记录，并在提交后把输出与输入的边登记到 CP06 |
| 派生数据集 | `dataset_ref`、`kind=derived`、内容和结构、适用场景、保留期、访问策略、上游引用与变换依据 | **DATA-05 是唯一登记方**，统一分配引用、登记和回收。加工服务负责内容正确性，本域只保存它的引用 |
| 校验记录 | 每项核验的对象、预期、观察值、责任方、适用范围与有效期 | 质量服务单独出具，不能由加工结果自行证明 |

同一份变换说明可以执行多次。换了实际输入或执行了新逻辑，就记录新的执行事实和结果版本。`transform_ref` 与 `dataset_ref` 的对应关系保存在统一目录。血缘边沿“输出数据集 → 变换 → 输入数据集”追溯，变换记录中的输出字段仅用于索引，不形成对自身的证明。

<a id="storage"></a>

## 存储、版本和运行事务

### 逻辑表

所有逻辑主键与唯一约束前置 `tenant_id`。托管任务中涉及执行、控制量、保存和登记操作的记录另记[运行与步骤身份](../../platform/capabilities/orchestration.md#execution) `run_id + step_id`，直调只有 `call_id`，下表省略。原始行、排除样本和敏感冲突键仅保留在受控数据区。控制表记录计数、金额、范围、原因与必要引用。

| 逻辑表 | 主键与主要字段 | 唯一约束、索引与保留要求 |
| --- | --- | --- |
| <a id="table-processing-spec"></a>`processing_spec`<br>[PROCESSING-01](capabilities/plan-validation.md) | `spec_ref`，目标键、有序步骤、公式、检查项、来源契约和批准范围 | `(spec_id, version)` 唯一。按语义定义和输入契约版本反查依赖。在 CP01 登记为类别 `processing.spec` |
| <a id="table-processing-definition"></a>`processing_definition`<br>[PROCESSING-01](capabilities/plan-validation.md) · [PROCESSING-02](capabilities/transform.md) | `definition_ref`，种类、规范化表达式树或参数、输入输出类型与单位、负责人、批准记录。种类有 `predicate`、`formula`、`missing_policy`、`retention_rule`、`exclusion_rule`、`output_contract`、`parameter_set`、`environment`、`adhoc_expression` | `(kind, definition_id, version)` 唯一，版本不可变。前八种在 CP01 登记为 `processing.<种类>`，供 `platform.list_refs` 发现。`adhoc_expression` 由工具调用内联产生，按内容摘要去重，只被产生它的变换记录引用，不进 CP01，不可跨调用复用 |
| <a id="table-processing-step"></a>`processing_step`<br>[PROCESSING-01](capabilities/plan-validation.md) · [PROCESSING-02](capabilities/transform.md) · [PROCESSING-04](capabilities/aggregate.md) | `(spec_ref, node_id)`，操作、输入角色、依赖节点、字段类型、空值行为与控制量要求 | 同一输出内字段别名唯一。节点依赖无环，不允许隐式跨步骤取列 |
| <a id="table-processing-run"></a>`processing_run`<br>[PROCESSING-05](capabilities/result-registration.md) · [PROCESSING-06](capabilities/sandbox.md) | `transform_ref`，工具、`spec_ref`（适用时）、所用定义版本、规范化入参摘要、环境、受控包及批准代次（适用时）、挂起时的 `task_ref`、状态、当前尝试与租约 | `(调用者范围, 入参摘要)` 唯一。按后端执行号对账，按状态和租约到期时间恢复。状态见[状态与迁移入口](#states) |
| <a id="table-processing-input"></a>`processing_input`<br>[PROCESSING-01](capabilities/plan-validation.md) · [PROCESSING-03](capabilities/join.md) | `(transform_ref, role, ordinal)`，原始 `dataset_ref`、实际快照、身份策略、业务窗口、可知截止、适用范围及闭合依据 | 按输入版本和快照反向追踪。不因同一数据集承担两个角色而删除一条关系 |
| <a id="table-processing-control"></a>`processing_control`<br>[PROCESSING-02](capabilities/transform.md) · [PROCESSING-03](capabilities/join.md) · [PROCESSING-04](capabilities/aggregate.md) · [PROCESSING-05](capabilities/result-registration.md) | `(transform_ref, attempt_id, node_id, check_id, scope_key)`，期望、观测、差额、排除原因和诊断引用 | 分别保存各次尝试。只有已确认的尝试可成为交付依据。按节点、异常类型定位 |
| <a id="table-processing-output"></a>`processing_output`<br>[PROCESSING-04](capabilities/aggregate.md) · [PROCESSING-05](capabilities/result-registration.md) · [PROCESSING-06](capabilities/sandbox.md) | `(transform_ref, output_slot)`，DATA-05 预留的数据集引用、内容摘要、登记操作和登记阶段 | 输出 `dataset_ref` 唯一。这里只存引用和提交进度，数据集版本本身在 [`data_dataset`](../data/data-model.md#table-data-dataset)。按登记操作查提交结果，禁止重复登记 |
| <a id="table-processing-save"></a>`processing_save`<br>[PROCESSING-05](capabilities/result-registration.md) | `save_operation_ref`，`idempotency_key`、母本版本、目标空间、用途、策略、期限、请求摘要、保存版本、状态与回执 | `(调用者范围, idempotency_key)` 唯一，保存版本唯一。按母本反查副本，禁止复用母本的自动登记键 |
| <a id="table-processing-package"></a>`processing_package`<br>[PROCESSING-06](capabilities/sandbox.md) | `package_ref`，代码包摘要、环境、依赖清单、参数结构、有序输入角色、输出契约、审核记录与撤销代次 | `(package_id, version)` 唯一。加载与登记前均核验审核状态，按包版本反查受影响运行 |

<a id="states"></a>

## 状态与迁移入口

每条迁移的触发入口只能是公开工具、管理接口、事件或计时器。管理接口见[契约页](contracts/README.md#admin)。

### 变换运行 `processing_run`

| 迁移 | 触发入口 |
| --- | --- |
| 新建 → `ACCEPTED` | 五个算类公开工具之一。本地事务写入运行、输入清单和预算预留，并经 `ReserveDataset` 预留输出 |
| `ACCEPTED` → `RUNNING` | 同一次工具调用，提交令牌持久化后交数据运行时执行 |
| `RUNNING` → `VERIFYING` | 后端终态回执，由轮询计时器取得 |
| `VERIFYING` → `REGISTERING` | 同一恢复或工具流程，控制量满足约束后经 `SubmitManifest` 提交清单 |
| `REGISTERING` → `COMMITTED` | 同一流程。本地事务先写入变换记录，`CommitDataset` 成功后再以本地事务置终态并写入 `processing.transform.completed` |
| `RUNNING`、`VERIFYING` → `FAILED` | 后端失败回执，或控制量不满足约束。调用 `AbortDataset` |
| `ACCEPTED`、`RUNNING` → `CANCELLED` | 公开工具 `platform.cancel_task`，或事件 `data.dataset.state_changed` 表明输入被隔离或失效 |
| `RUNNING`、`REGISTERING` → `UNKNOWN` | 计时器，租约到期而后端状态或登记确认不可核实 |
| `UNKNOWN` → `COMMITTED`、`FAILED` | 对账计时器按提交身份核实后端与 DATA-05。超过期限由管理接口 `ResolveRun` 落定 |
| `REGISTERING` → `FAILED` | 事件 `processing.package.revoked` 命中本次运行所用的包 |

`COMMITTED`、`FAILED`、`CANCELLED` 是终态。只有 `COMMITTED` 的运行对应一个 `READY` 的数据集版本。工具在 `COMMITTED` 之前不返回 `dataset_ref`，期限内到不了终态时返回挂起结果。

### 保存操作 `processing_save`

| 迁移 | 触发入口 |
| --- | --- |
| 新建 → `REQUESTED` | 公开工具 `processing.create_dataset`，持久化 `idempotency_key` 与请求摘要 |
| `REQUESTED` → `REGISTERING` | 同一次调用，复核母本后经 `ReserveDataset`、`SubmitManifest` 提交 |
| `REGISTERING` → `COMMITTED` | 同一次调用，本地事务写入回执后 `CommitDataset` 成功 |
| `REQUESTED`、`REGISTERING` → `REJECTED` | 同一次调用，保留期、用途或母本核验未通过 |
| `REGISTERING` → `UNKNOWN` | 计时器，登记确认不可核实 |
| `UNKNOWN` → `COMMITTED`、`REJECTED` | 对账计时器按保存标识核实。超过期限由管理接口 `ResolveSave` 落定 |

### 受审转换包 `processing_package`

内容状态 `DRAFT`、`IN_REVIEW`、`APPROVED` 归加工服务，经管理接口 `RegisterPackage` 与评审流程推进。生效状态 `ACTIVE`、`RETIRED`、`REVOKED` 读自 CP01。管理接口 `RevokePackage` 置 `REVOKED` 并发布 `processing.package.revoked`。其余定义类别沿用同一划分。
