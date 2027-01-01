# DEC-02　约束与判定

[文档首页](../../../README.md) / [全部服务](../../README.md) / [决策服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/decision.yaml)

## 一条政策如何变成可复核的可行性判断？

将每项硬约束映射回原政策条款、比较方向、单位、适用环境和生效事实。求解器用同一表达式裁剪候选，选中后按权威事实独立复算。

未获得完整权威输入时将可行性标为未知，不得把缺项解释为约束已通过。更改门槛生成新问题和新判定，原建议不得带入新审批。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 谁调用，内部端口 | 绑定器、求解器和复核流程调用 `checkConstraints` |
| 输入 → 输出 | 规则服务产出的 `constraint_set_ref`、变量域、事实和候选值 → 求解器投影 `ConstraintProjection`、逐条校验与 `evaluation_ref` |
| 退出条件 | 条款冲突、未知、无法安全表达或权威复核不一致，不得据此放行。本模块不新增、不改写、不放宽约束，也不计算承压余量 |
| 核对记录 | [`decision_problem`](../data-model.md#table-decision-problem) · [`decision_constraint`](../data-model.md#table-decision-constraint) |
| 协作模块 | [RUL-05 评分与约束交付](../../rule/capabilities/scoring.md) · [DEC-04 候选生成与优化](optimization.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

## 把自然语言写成可复核的条件

约束集只有一个产出方。先由 [`rule.get`](../../rule/contracts/README.md#get) 取得适用于 8 月计划的 `acq_budget@1`，再由 [`rule.evaluate`](../../rule/contracts/README.md#evaluate) 以计划事实取得 `DECIDED / CONSTRAINTS` 和 `constraint_set_ref`。决策问题引用这个约束集，本模块只把它逐项投影为求解器能用的表达式，投影与原约束集一一对应并保留单位和精度。对具体候选的判定由本服务的受信步骤经内部接口 `EvaluateBatch` 取得，它与 `rule.evaluate` 是[同一用例的两个投影](../../rule/architecture.md#dependency)。决策单向依赖规则，规则不回调决策。展示时可用万元，进入求解时只保留整数档位。

| 类别 | 条件或计算 | 验证方法 |
| --- | --- | --- |
| 变量域 | `x, y ∈ {2, 3, 4, 5, 6}` | 单渠道上下限及整数步长 |
| 额度 | `x + y ≤ 8` | 逐项按分汇总并与可用总额核对 |
| 承压 | `0.6 × S[x] + F[y] ≥ 900` | 原始精度复核，可等价写为 `3 × S[x] + 5 × F[y] ≥ 4,500` |
| 目标 | 最大化 `S[x] + F[y]` | 只在通过所有条件的方案中排序 |

政策同时限制总预算和单个渠道。先检查范围、步长和上限，额度超限可以直接说明原因。满足额度仍需核对承压下限。不能靠给违规方案降低分数来替代硬约束。

<a id="boundary"></a>

### 先取得条款，再证明候选满足条款

| 时点 | 事实和结果 | 消费方的校验 |
| --- | --- | --- |
| 绑定问题 | [预算场景 C01](../../../scenarios/campaign.yaml) 固定 `facts_budget_aug_plan@1`，经规则判定取得 `DECIDED / CONSTRAINTS` 及 `constraint_set_ref = cs_acq_budget_aug@1`，再生成投影 | 只允许解析条款、单位和适用域。此时尚未判定具体候选的可行性 |
| 候选复核 | 合并计划事实、`ds_budget_aug_candidates@1` 及其结构与计算复核凭据，派生 `facts_budget_aug_candidates@1`，以 `sc_budget_aug_s5_f3@1` 为单项取得 `eval_budget_aug_01` | 该项为 `SIMULATE`、`DECIDED / SATISFIED`，仅证实该组合在本次试算条件下达标，不能据此证明 25 项的排序 |
| 可选批量复核 | 同一候选事实另用 `subject_set_ref` 指定 25 个组合，取得独立的 `eval_budget_aug_grid_01` | 按 `item_results_ref` 逐项核对键、状态与理由。规则判定只给 `SATISFIED` 或 `VIOLATED`，不含余量。批次响应没有统一的 `outcome`，不得把批次完成视为逐项通过 |
| 执行前 | 根据业务选择和最新账户事实 `facts_budget_aug_live@1` 取得单项 `eval_budget_aug_live_01` | 本例要求 `OFFICIAL`、`DECIDED / SATISFIED`、候选与批准内容完全相符，且具备进入执行审查的资格。仍须独立核验批准和执行权 |

在政策允许短路且额度证据已足以判定时，超额候选保留 `VIOLATED` 和额度理由，其余无需计算的条款标为未求值，不能把缺失响应当成零。若对照结果把 6 / 2 错标为可行，复核应发现 `3 × 890 + 5 × 320 = 4,270`，比所需 4,500 低 230，对应少 46 人。中止建议登记并查明模型投影或规则版本差异，不能仅剔除该行继续发布。这里的差额只用于定位投影错误。对外交付的承压余量只有一个来源，即 [`decision.evaluate_risk`](../contracts/README.md#evaluate_risk) 的 `stress_margins`，规则判定、候选表和建议记录都引用它的 `assessment_ref`，不各算一遍。

规则输出的 `status` 与业务字段 `outcome` 分开判断。`DECIDED` 表明规则已得出判定，仍需核查业务结果是否允许。`UNKNOWN`、`CONFLICT` 或必要政策为 `NOT_APPLICABLE` 时停止正式推荐，补事实或交政策负责人处理。`SIMULATE` 用于试算，`REPLAY` 用于回看历史，执行前另取 `OFFICIAL` 判定。

## 验收方法

承压门槛从 900 调至 950 时，原方案承压 930 不再合格。核对失败原因指向承压约束，而非总额或目标排序。

**关联检查**　[DEC-T02](../acceptance.md#check-dec-t02) · [DEC-T03](../acceptance.md#check-dec-t03) · [DEC-T08](../acceptance.md#check-dec-t08)
