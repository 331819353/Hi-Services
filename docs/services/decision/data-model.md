# 决策服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [决策服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/decision.yaml)

## 业务对象与版本

- **决策问题**固定决策主体、权限范围、目标人群、期间、变量域、目标优先级、政策版本、情景集合及比较口径。缺少任何会影响排序的关键条件时，先并列备选及其差异。
- **情景 `scenario_ref`** 固定一个候选动作、它所依赖的问题版本、完整环境假设及计算结果。例中 `sc_budget_aug_s5_f3@1` 包含搜索 5 万与信息流 3 万在三种环境下的试算。更改预算或承压条件须生成新版本。
- **方案 `decision_ref`** 固定备选范围、可行性、推荐项、目标值、风险、没有采用其他项的理由、证据和有效期。不可行的求解也保留记录且不输出推荐项。运行 `run_id` 关联一次工作流的多个步骤。
- **授权与执行**另用 `intent_ref`、`approval_ref`、`operation_id`、`receipt_ref` 关联。一个建议可能从未获批，也可能有多次撤销、修订或不同范围的实施，不能在原方案上覆盖执行历史。

以上引用遵循[共享对象约定](../../platform/contracts/README.md#contracts)。证据链按输入、计算、建议、授权、回执、效果的先后顺序追加，引用不能自证，也不能替代鉴权。

<a id="storage"></a>

## 问题模板、冻结实例和证据

先由[DEC-01 问题登记和绑定](capabilities/problem.md)固定求解时采用的需求版本、审批范围和输入。后续候选与复核记录都必须能反查同一份冻结实例。

## 最小对象结构

| 对象 | 字段与数据类型 | 核验原则 |
| --- | --- | --- |
| `ProblemSnapshot` | 模板版本、业务窗口与时区、主体范围、账户版本、替换或追加范围、占用及可配置上限、单位字典、变量数组、环境集合、目标序列、依赖版本、用途、截止与期限 | 区分模型参考对照、旧计划和可行替代项。实际事实和当时可见时间独立登记 |
| `VariableSpec` | 稳定键、单位、整数档位上下界、每档单位量、可选集合及适用条件 | 输入的档数乘单位量后进入同单位约束。授权范围只能缩小可选域。引用单位不得由调用者覆盖 |
| `ConstraintSet` | 每项有 `constraint_id`、`rule_ref`、条款、比较运算、阈值、单位、依赖变量、适用环境与来源事实 | 硬约束按原精度验证，阈值必须带单位。顺序偏好或罚分不能替代硬约束 |
| `ResponseBinding` | 响应版本、目标指标、干预与对照、输入单位、适用范围、交互结构、误差与校准限制 | 需求预测与干预效果分别绑定。仅有相关性时限制为明确假设的试算 |
| `ScenarioResult` | `scenario_ref`、问题版本、规范化动作、按环境的数值与单位、假设、诊断与依据 | 动作和外部条件分开。单个候选在多个环境下计算可形成一条情景记录 |
| `SolveRecord` | 方法、停止原因、搜索域、候选计数、可行项、冲突集、目标界、误差约定、复算依据 | 只有完整枚举或已核验的求解证明才可宣称最优或无解 |
| `Assessment` | 评价版本、方案和对照、期间、投入、收益、风险指标、来源、偏好与比较结论 | 同一模型、范围、成本、基准和可知时点下比较，未定义值保留原因 |
| `DecisionRecord` | `decision_ref`、`problem_ref`、候选集与选中依据、`scenario_ref`、`evaluation_ref`、质量记录、状态与限制 | 求解记录、比较结果及修订有独立版本。选择、批准、生效与实绩由下游单独留证 |

## 存储键和事务范围

所有表均以 `tenant_id` 为首键。平台登记模板发布状态，下表保存服务私有计算及复核记录。受限响应、客户明细与原始训练数据不复制到方案库。

| 逻辑表 | 主键与唯一性 | 索引及事务约束 |
| --- | --- | --- |
| <a id="table-decision-problem"></a>`decision_problem`<br>[DEC-01](capabilities/problem.md) · [DEC-02](capabilities/constraints.md) | `problem_ref`，创建请求键唯一，另存规范化摘要 | 按模板版本、用途、状态、到期时间查找。冻结时同事务登记变量、约束和依赖 |
| <a id="table-decision-constraint"></a>`decision_constraint`<br>[DEC-02](capabilities/constraints.md) · [DEC-04](capabilities/optimization.md) | `(problem_ref, constraint_id)` | 按政策版本反查影响范围。保存单位、环境、运算类型与条款出处 |
| <a id="table-decision-scenario"></a>`decision_scenario`<br>[DEC-03](capabilities/simulation.md) · [DEC-04](capabilities/optimization.md) · [DEC-05](capabilities/assessment.md) | `scenario_ref`，同问题、规范动作、模型、环境与抽样版本唯一 | 按问题和动作摘要查询。内容冲突必须逐项比较，不能用请求数组下标作为身份 |
| <a id="table-decision-search"></a>`decision_search`<br>[DEC-04](capabilities/optimization.md) | `search_id`，运行步骤和输入修订唯一 | 按执行状态及租约到期查找。分片记录搜索范围、已完成集合、可行界与求解环境 |
| <a id="table-decision-assessment"></a>`decision_assessment`<br>[DEC-05](capabilities/assessment.md) · [DEC-06](capabilities/decision-record.md) | `assessment_ref`，同授权范围内评价请求键唯一，同键异摘要拒绝 | 按问题、候选、对照、方法与评价口径查询，不同版本分开 |
| <a id="table-decision-record"></a>`decision_record`<br>[DEC-06](capabilities/decision-record.md) | `decision_ref`，同一方案的修订号唯一 | 按问题、业务范围和有效期查询。历史内容只读，状态和停用原因单独追加 |
| <a id="table-decision-choice"></a>`decision_choice`<br>[DEC-06](capabilities/decision-record.md) | 账户、业务期、变更单、选择代次唯一。另按选择请求键核对内容 | 锁定原建议、获选项、选择人及理由。按预期代次采用一个当前选择，保留替代沿革。意图、批准及操作仅存关联 |
| <a id="table-decision-dependency"></a>`decision_dependency`<br>[DEC-01](capabilities/problem.md) · [DEC-03](capabilities/simulation.md) · [DEC-06](capabilities/decision-record.md) | `(target_type, target_ref, role, upstream_type, upstream_ref)` | 对 `upstream_ref` 建反向索引。按受影响版本定位问题、候选、评价及建议 |

外部数据集的登记和本地方案提交分开。先按步骤键登记候选表及检查，确认完整版本和授权，再提交本地建议、依赖与待发事件。提交后响应丢失时查回原记录。临时表已生成而建议登记失败时，保留待恢复的受控引用，到期仍未接管则按数据生命周期清理。
