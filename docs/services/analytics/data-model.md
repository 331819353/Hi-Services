# 分析服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [分析服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/analytics.yaml)

<a id="storage"></a>

## 方法、样本和输出模型

### 发布方法与绑定数据分开

| 类型 | 必需字段与类型 | 配置来源及校验 |
| --- | --- | --- |
| `MethodSpec` | `method_ref`，支持的工具契约集合，`input_roles[]`，允许的粒度与类型，方法参数声明，诊断清单，输出类型，运行环境版本，资源档 | 分析师发布，RDE 验证执行适配与正反例。按契约、方法、用途选版，多版冲突停止 |
| `BindingSpec` | 口径版本、逻辑角色到列或受控表达式的映射、单位、身份键、业务时间、允许分组、聚合路径及覆盖证明要求 | 语义发布包提供含义，数据或加工结果提供真实列、粒度与版本。校验列类型、可见性和单位，禁止只按同名列匹配 |
| `SamplePlan` | 输入角色与 `dataset_ref` 对照，快照清单，目标粒度，统计单位与相关单位，时区与窗口，排除、缺失、删失策略和质量引用 | 服务按请求与前两项生成并冻结。每个输入都有独立检查记录，关联后粒度也要验证 |
| `StudyDesign` | 估计对象、分配单元、干预、对照、结果与时间、协变量、检验设计、分层或聚类、权重、方法前提、预定停止规则 | 调用方传 `study_ref`，或在三个推断工具中内联 `study`，由 ANA-01 校验后登记并返回引用。按方法区分必填，不能用默认独立观测替代未知分配单位。需要响应曲线时写明 `dose` 的角色、单位、对照点和档位 |
| `ModelSpec` | 任务类型、模型版本、特征与标签时点、训练和评分范围、种子、验证基线、适用区间、失效门槛、运行许可 | 来自模型登记与评审，属 `definition` 类引用。训练与发布走治理流程和[管理接口](contracts/README.md#admin)，不属于工具范围。已训练模型绑定训练批次、特征变换与评估记录。阈值按用途核准 |
| `ResultSet` | 结果种类、列定义、唯一行键、值或明细引用、适用范围、诊断、允许表述、限制和输入依据 | 受控执行器生成。按方法核查类型、唯一性、单位、一致性和数据分级后提交 |

工具版本、方法版本、口径版本和输入版本分别固定。兼容工具可以调用不同的已发布方法。只要方法、样本或口径改变，结果都要重新登记。已冻结的设计与当前请求不一致时返回差异，不允许自动改成更易得到显著结论的参数。

## 逻辑存储约束

以下主键、关联、唯一约束和索引均以 `tenant_id` 为前缀。只存受控引用和必要摘要，行级数据由相应数据集与模型存储管理。表名用于说明持久化边界。

| 逻辑表 | 主键或唯一约束 | 查询索引与生命周期 |
| --- | --- | --- |
| <a id="table-analysis-method"></a>`analysis_method`<br>[ANA-01](capabilities/method-registry.md) | `(method_id, revision)`，`method_ref` 唯一，已发布内容不可改 | 按工具、版本、类型、适用期及状态解析，发布事务校验覆盖冲突。`contracts` 可列本服务和监控服务的检测工具，类别 `analytics.method` |
| <a id="table-analysis-plan"></a>`analysis_plan`<br>[ANA-02](capabilities/sample-binding.md) · [ANA-03](capabilities/descriptive.md) · [ANA-04](capabilities/inference.md) | `plan_id`，同一规范化输入摘要及已冻结输入修订只生成一个有效计划 | 直调按 `call_id` 与输入摘要查重，托管任务另按可选的 `run_id, step_id` 查恢复点。保存方法、绑定和设计摘要 |
| <a id="table-analysis-job"></a>`analysis_job`<br>[ANA-04](capabilities/inference.md) · [ANA-05](capabilities/model-execution.md) · [ANA-06](capabilities/evidence.md) | `job_id`，同一 `plan_id` 只允许一个可提交的执行代次 | 按状态、租约到期和资源档查待恢复工作，追加尝试记录 |
| <a id="table-analysis-record"></a>`analysis_record`<br>[ANA-03](capabilities/descriptive.md) · [ANA-04](capabilities/inference.md) · [ANA-06](capabilities/evidence.md) | `analysis_ref`，同一计划的同一结果角色只允许一份已提交记录。一次复合输出绑定唯一提交清单和执行代次，清单内每个明细角色只对应一个版本 | 按方法、指标、时间范围和输入摘要找复用候选，复用前再鉴权 |
| <a id="table-analysis-dependency"></a>`analysis_dependency`<br>[ANA-02](capabilities/sample-binding.md) · [ANA-05](capabilities/model-execution.md) · [ANA-06](capabilities/evidence.md) | `(analysis_ref, input_role, upstream_type, upstream_ref)`，区分同名的样本、模型、设计和方法引用 | 反向索引来源版本，供补数、撤回和失效传播 |
| <a id="table-analysis-model-release"></a>`analysis_model_release`<br>[ANA-01](capabilities/method-registry.md) · [ANA-05](capabilities/model-execution.md) | `(model_id, revision)`，`model_ref` 唯一，每版绑定训练与验证依据 | 按适用范围和有效期解析，训练完成不可直接用于生产评分。内容状态在本表，生效状态读自 CP01，类别 `analytics.model` |
| <a id="table-analysis-study"></a>`analysis_study`<br>[ANA-01](capabilities/method-registry.md) · [ANA-04](capabilities/inference.md) | `study_ref`，同一规范化设计摘要只登记一次 | 保存估计对象、分配与分析单位、设计类别、协变量、检验方向、停止规则、剂量档位和假设。内容不可改，变更生成新版本。按登记人、用途和有效期检索 |
| <a id="table-analysis-definition"></a>`analysis_definition`<br>[ANA-01](capabilities/method-registry.md) | `(category, definition_id, revision)`，引用唯一 | 保存步骤路径与观察窗、同期群、回测方案、分类体系和抽样方案。类别为 `analytics.path`、`analytics.cohort`、`analytics.backtest_plan`、`analytics.taxonomy`、`analytics.sampling_plan`。经[管理接口](contracts/README.md#admin)登记，生效状态读自 CP01 |

结果记录、输入依赖和待通知事项在同一本地事务内提交。跨服务产生的大表先写入隔离位置并由数据集管理器确认为完整版本。提交前再次检查执行代次与授权。若大表已登记而本地提交失败，按原步骤查询登记结果，合法时续接，否则标记待回收，禁止把无归属临时表交给用户。

### 定义类引用的发现

`method_ref`、`model_ref` 和 `analysis_definition` 中的各类引用都在 CP01 登记类别。调用方用 `platform.list_refs` 按类别列出获准版本，本域表只保存内容和内容状态。研究设计 `study_ref` 是 `result` 类引用，由内联登记产生，不经发布流程，也不出现在 `platform.list_refs` 中。
