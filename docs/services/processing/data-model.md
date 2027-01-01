# 数据加工服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [数据加工服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/processing.yaml)

<a id="contract"></a>

## 变换说明、结果和过程记录

### 一次变换至少记录什么

| 对象 | 固定内容 | 维护方 |
| --- | --- | --- |
| 输入契约 | 精确数据集版本、实际快照、定义与结构版本、时间窗、粒度、候选键、单位、空值和可用性依据 | 数据服务登记，宿主与加工服务双重校验 |
| 变换说明 | 操作类型、版本化规则、类型化参数、字段映射、预期基数、排序、时区、输出键、允许的样本变化 | 加工服务维护，引用业务负责人的口径 |
| 变换执行记录 | `transform_ref`、运行与步骤、输入输出引用、实际执行环境、计划版本、逐步控制量、异常及限制 | 加工服务记录，数据服务提供受限血缘索引 |
| 派生数据集 | `dataset_ref`、`kind=derived`、内容和结构、适用场景、保留期、访问策略、上游引用与变换依据 | 数据集管理器统一登记和回收，加工服务负责内容正确性 |
| 校验记录 | 每项核验的对象、预期、观察值、责任方、适用范围与有效期 | 质量服务单独出具，不能由加工结果自行证明 |

同一份变换说明可以执行多次。换了实际输入或执行了新逻辑，就记录新的执行事实和结果版本。`transform_ref` 与 `dataset_ref` 的对应关系保存在统一目录。血缘边沿“输出数据集 → 变换 → 输入数据集”追溯，变换记录中的输出字段仅用于索引，不形成对自身的证明。

<a id="storage"></a>

## 存储、版本和运行事务

### 逻辑表

所有逻辑主键与唯一约束前置 `tenant_id`。涉及执行、控制量、保存和登记操作的键还绑定[运行与步骤身份](../../platform/capabilities/orchestration.md#execution) `run_id + step_id`，下表省略。原始行、排除样本和敏感冲突键仅保留在受控数据区。控制表记录计数、金额、范围、原因与必要引用。

| 逻辑表 | 主键与主要字段 | 唯一约束、索引与保留要求 |
| --- | --- | --- |
| <a id="table-processing-spec"></a>`processing_spec`<br>[PROCESSING-01](capabilities/plan-validation.md) | `spec_ref`，目标键、有序步骤、公式、检查项、来源契约和批准范围 | `(spec_id, version)` 唯一。按语义定义和输入契约版本反查依赖 |
| <a id="table-processing-step"></a>`processing_step`<br>[PROCESSING-01](capabilities/plan-validation.md) · [PROCESSING-02](capabilities/transform.md) · [PROCESSING-04](capabilities/aggregate.md) | `(spec_ref, node_id)`，操作、输入角色、依赖节点、字段类型、空值行为与控制量要求 | 同一输出内字段别名唯一。节点依赖无环，不允许隐式跨步骤取列 |
| <a id="table-processing-run"></a>`processing_run`<br>[PROCESSING-05](capabilities/result-registration.md) · [PROCESSING-06](capabilities/sandbox.md) | `transform_ref`，执行步骤、定义、参数摘要、环境、受控包及批准代次（适用时）、状态、当前尝试与租约 | `(run_id, step_id, request_key)` 唯一。按后端执行号对账，按状态和租约到期时间恢复 |
| <a id="table-processing-input"></a>`processing_input`<br>[PROCESSING-01](capabilities/plan-validation.md) · [PROCESSING-03](capabilities/join.md) | `(transform_ref, role, ordinal)`，原始 `dataset_ref`、实际快照、身份策略、业务窗口、可知截止、适用范围及闭合依据 | 按输入版本和快照反向追踪。不因同一数据集承担两个角色而删除一条关系 |
| <a id="table-processing-control"></a>`processing_control`<br>[PROCESSING-02](capabilities/transform.md) · [PROCESSING-03](capabilities/join.md) · [PROCESSING-04](capabilities/aggregate.md) · [PROCESSING-05](capabilities/result-registration.md) | `(transform_ref, attempt_id, node_id, check_id, scope_key)`，期望、观测、差额、排除原因和诊断引用 | 分别保存各次尝试。只有已确认的尝试可成为交付依据。按节点、异常类型定位 |
| <a id="table-processing-output"></a>`processing_output`<br>[PROCESSING-04](capabilities/aggregate.md) · [PROCESSING-05](capabilities/result-registration.md) · [PROCESSING-06](capabilities/sandbox.md) | `(transform_ref, output_slot)`，自动登记的数据集引用、内容摘要、登记操作和状态 | 输出 `dataset_ref` 唯一。按登记操作查提交结果，禁止重复登记 |
| <a id="table-processing-save"></a>`processing_save`<br>[PROCESSING-05](capabilities/result-registration.md) | `save_operation_ref`，母本版本、目标空间、用途、策略、期限、请求摘要、保存版本与回执 | 同一步内保存请求键唯一，保存版本唯一。按母本反查副本，禁止复用母本的自动登记键 |
| <a id="table-processing-package"></a>`processing_package`<br>[PROCESSING-06](capabilities/sandbox.md) | `package_ref`，代码包摘要、环境、依赖清单、参数结构、有序输入角色、输出契约、审核记录与撤销代次 | `(package_id, version)` 唯一。加载与登记前均核验审核状态，按包版本反查受影响运行 |
