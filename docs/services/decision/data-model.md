# 决策服务的数据模型与一致性

[文档首页](../../README.md) / [全部服务](../README.md) / [决策服务](README.md)　　[架构与流程](architecture.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/decision.yaml)

## 业务对象与版本

- **决策问题**固定决策主体、权限范围、目标人群、期间、变量域、目标优先级、政策版本、情景集合及比较口径。缺少任何会影响排序的关键条件时，先并列备选及其差异。
- **候选方案 `scenario_ref`** 固定一个候选动作、它所依赖的问题版本、问题登记的全部环境及各环境下的计算结果。字段名沿用 `scenario`，含义是候选方案，不是外部环境。例中 `sc_budget_aug_s5_f3@1` 包含搜索 5 万与信息流 3 万在三种环境下的试算。更改预算或承压条件须生成新版本。
- **环境 `environment`** 是问题里登记的一组外部条件，例如基准、承压和乐观。它不由候选方案决定，也不带发生概率。旧文中的“基准情景”“承压情景”都指环境。
- **搜索记录 `search_ref`** 由 `decision.optimize` 产生，固定搜索域、覆盖、界、停止原因和证明。不可行或未完成的搜索也保留记录，它不含推荐项。
- **建议 `decision_ref`** 由 `decision.compare_strategies` 产生，固定备选范围、可行性、推荐项、目标值、风险、没有采用其他项的理由、证据和有效期。
- **业务选择 `choice_ref`** 由获权人员经[管理接口](contracts/README.md#admin) `RegisterChoice` 登记，托管流程内经 `platform.resolve_task` 提交选择后由受信步骤调用同一接口。它指向一条建议和其中一个候选方案，在 CP01 的登记类别为 `decision.choice`。执行入口只接受 `choice_ref`。
- `run_id` 只在托管任务中出现，关联一次工作流的多个步骤，不是任何对象的业务主键。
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
| `ConstraintProjection` | `constraint_set_ref`，以及每项的 `constraint_id`、求解器表达式、单位和可否下推 | 约束集由[规则服务](../rule/data-model.md#table-rule-constraint-set)产出，本服务只做投影，不新增、不改写、不放宽。投影与原约束集逐项对应，无法准确表达的条款标为不可下推并回到规则服务逐项判定。顺序偏好或罚分不能替代硬约束 |
| `ResponseBinding` | `analysis_ref`、目标指标、干预与对照、输入单位、适用范围、交互结构、误差与校准限制 | 绑定 [`analytics.causal_inference`](../analytics/contracts/README.md#response-curve) 产出的响应曲线，数值不在本服务改写。档位须落在曲线的支持域内，超出即 `OUT_OF_SUPPORT`。需求预测与干预效果分别绑定。曲线缺失或未识别时 `basis` 记为 `stated_assumption`，只能做明确标注的假设试算，不能形成建议 |
| `ScenarioResult` | `scenario_ref`、问题版本、规范化动作、按环境的数值与单位、假设、诊断与依据 | 候选动作和外部环境分开。单个候选在多个环境下计算形成一条候选方案记录 |
| `SolveRecord` | 方法、停止原因、搜索域、候选计数、可行项、冲突集、目标界、误差约定、复算依据 | 只有完整枚举或已核验的求解证明才可宣称最优或无解 |
| `Assessment` | 评价版本、方案和对照、期间、投入、收益、风险指标、承压余量、来源、偏好与比较结论 | 同一模型、范围、成本、基准和可知时点下比较，未定义值保留原因。金额用最小货币单位整数并带币种。承压余量只由风险评价计算并保存在这里 |
| `DecisionRecord` | `decision_ref`、`problem_ref`、`search_ref`、候选集与选中依据、`scenario_ref`、`assessment_ref`、`evaluation_ref`、质量记录、状态与限制 | 搜索记录、建议及修订有独立版本和独立引用。业务选择另存为 `ChoiceRecord`，批准、生效与实绩由下游单独留证 |
| `ChoiceRecord` | `choice_ref`、`decision_ref`、选中的 `scenario_ref`、选择人、理由、目标账户、有效期、选择代次 | 只能在建议的可选范围内选择。同一账户、业务期和变更单只有一个当前选择 |

## 存储键和事务范围

所有表均以 `tenant_id` 为首键。四张定义表保存内容和内容状态，生效状态读自 CP01，调用方用 `platform.list_refs` 按类别发现获准版本。其余表保存服务私有计算及复核记录。受限响应、客户明细与原始训练数据不复制到方案库。

| 逻辑表 | 主键与唯一性 | 索引及事务约束 |
| --- | --- | --- |
| <a id="table-decision-problem"></a>`decision_problem`<br>[DEC-01](capabilities/problem.md) · [DEC-02](capabilities/constraints.md) | `problem_ref`，规范化内容摘要唯一，相同内联内容返回原引用 | 按模板版本、用途、状态、到期时间查找。冻结时同事务登记变量、约束集引用及其投影和依赖 |
| <a id="table-decision-constraint"></a>`decision_constraint`<br>[DEC-02](capabilities/constraints.md) · [DEC-04](capabilities/optimization.md) | `(problem_ref, constraint_id)` | 只保存规则约束集的求解器投影，另存 `constraint_set_ref`。按约束集和政策版本反查影响范围。不保存余量 |
| <a id="table-decision-scenario"></a>`decision_scenario`<br>[DEC-03](capabilities/simulation.md) · [DEC-04](capabilities/optimization.md) · [DEC-05](capabilities/assessment.md) | `scenario_ref`，同问题、规范动作、模型、环境与抽样版本唯一 | 按问题和动作摘要查询。内容冲突必须逐项比较，不能用请求数组下标作为身份 |
| <a id="table-decision-search"></a>`decision_search`<br>[DEC-04](capabilities/optimization.md) | `search_ref`，问题版本、求解方法和计算上限的规范化摘要唯一 | 分片记录搜索范围、已完成集合、可行界与求解环境。挂起的搜索在 CP03 有一条任务记录，本表保存 `task_ref`。领取、续租和执行代次防护属于平台的引擎适配端口，本表只按采纳的检查点推进 |
| <a id="table-decision-assessment"></a>`decision_assessment`<br>[DEC-05](capabilities/assessment.md) · [DEC-06](capabilities/decision-record.md) | `assessment_ref`，同授权范围内评价请求键唯一，同键异摘要拒绝 | 按问题、候选、对照、方法与评价口径查询，不同版本分开 |
| <a id="table-decision-record"></a>`decision_record`<br>[DEC-06](capabilities/decision-record.md) | `decision_ref`，同一建议的修订号唯一 | 只保存比较后的建议。按问题、业务范围和有效期查询。历史内容只读，状态和停用原因单独追加 |
| <a id="table-decision-choice"></a>`decision_choice`<br>[DEC-06](capabilities/decision-record.md) | `choice_ref`。账户、业务期、变更单、选择代次唯一。另按选择请求键核对内容 | 经[管理接口](contracts/README.md#admin) `RegisterChoice` 写入。锁定原建议、获选项、选择人及理由。按预期代次采用一个当前选择，保留替代沿革。意图、批准及操作仅存关联 |
| <a id="table-decision-dependency"></a>`decision_dependency`<br>[DEC-01](capabilities/problem.md) · [DEC-03](capabilities/simulation.md) · [DEC-06](capabilities/decision-record.md) | `(target_type, target_ref, role, upstream_type, upstream_ref)` | 对 `upstream_ref` 建反向索引。按受影响版本定位问题、候选、评价及建议 |
| <a id="table-decision-template"></a>`decision_problem_template`<br>[DEC-01](capabilities/problem.md) | `(template_id, revision)`，`template_ref` 唯一 | 允许的变量类型、可调字段、引用类型和方法。类别 `decision.problem_template` |
| <a id="table-decision-solver"></a>`decision_solver`<br>[DEC-04](capabilities/optimization.md) | `(solver_id, revision)`，`solver_ref` 唯一 | 适用变量类型、搜索策略、停止条件、证明形式和资源档。类别 `decision.solver` |
| <a id="table-decision-cost-basis"></a>`decision_cost_basis`<br>[DEC-05](capabilities/assessment.md) | `(cost_basis_id, revision)`，`cost_basis_ref` 唯一 | 成本范围、币种、贡献口径、评价窗口和获准对照。类别 `decision.cost_basis` |
| <a id="table-decision-risk-profile"></a>`decision_risk_profile`<br>[DEC-05](capabilities/assessment.md) | `(risk_profile_id, revision)`，`risk_profile_ref` 唯一 | 压力条件、风险阈值、所指事件、观察窗口和必需证据。类别 `decision.risk_profile` |

外部数据集的登记和本地方案提交分开。先按步骤键登记候选表及检查，确认完整版本和授权，再提交本地建议、依赖与待发事件。提交后响应丢失时查回原记录。临时表已生成而建议登记失败时，保留待恢复的受控引用，到期仍未接管则按数据生命周期清理。
