# RUL-05　评分与约束交付

[文档首页](../../../README.md) / [全部服务](../../README.md) / [规则服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/rule.yaml)

## 哪些评分分项能变成硬约束？

锁定量表方向、标准化方法、权重精度、缺项政策和总分显示规则。按原精度记录每项贡献，最后才舍入。给求解器的硬约束单独注明条款和单位。

某项未定义不能自动把权重分给其他项。仅在政策明确允许替代且依据可查时重新计算。额度、资格和硬门槛始终独立检查。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 调用者 | 评分卡使用者、决策求解器 |
| 输入 → 输出 | 已绑定分项或获准政策参数 → `ScoreBreakdown` 或 `ConstraintSet` |
| 配置与边界 | 固定权重、边界、单位和精度。分项贡献与总分可复算。`ConstraintSet` 只在本模块产出并登记为 `constraint_set_ref`，约束对应原条款，求解、余量计算和资源占用归下游 |
| 核对记录 | [`rule_version`](../data-model.md#table-rule-version) · [`rule_evaluation_item`](../data-model.md#table-rule-evaluation-item) · [`rule_constraint_set`](../data-model.md#table-rule-constraint-set) |
| 协作模块 | [RUL-04 条款求值与裁决](evaluation.md) · [DEC-02 约束与判定](../../decision/capabilities/constraints.md) |
| 主责入口 | [`rule.calculate_score`](../contracts/README.md#calculate_score) |

<a id="policies"></a>

## 预警、评分和预算如何复用规则服务

### 经营预警分级

沿用[总架构支付转化率案例](../../../scenarios/analysis.md#example)。`paid_conversion@3` 在上海业务日 6 月 1 日为 1,000 / 10,000，6 月 8 日为 800 / 10,000。分析服务计算的绝对变化 `delta_pp = −2`，相对变化 `relative_change = −0.20`。

示例政策 `paid_drop@1` 只比较上周同一自然日，作用于整体有效访客。两期分母都需至少 5,000。使用未舍入的百分点差，禁止将 `−0.20` 直接送入百分点阈值。审计时可根据原始整数分子、分母交叉相乘核验边界。

| 条件 | 判定 | 后续行为 |
| --- | --- | --- |
| 分母为零、必要事实未知或口径无法比较 | `UNKNOWN`，无等级 | 暂停业务判定，检查数据前提。来源质量阻断时应更早停止 |
| 两期分母均为正，至少一个小于 5,000 | `DECIDED`，`INSUFFICIENT_BASE` | 标记样本不足，不能记为正常或恢复 |
| `delta_pp ≤ −2.0` | `DECIDED`，`CRITICAL` | 交监控处理严重异常 |
| `−2.0 < delta_pp ≤ −1.0` | `DECIDED`，`WARNING` | 交监控处理预警 |
| `−1.0 < delta_pp < −0.5` | `DECIDED`，`WATCH` | 观察区间，不新开异常，不作为恢复样本 |
| `delta_pp ≥ −0.5` | `DECIDED`，`NORMAL` | 可作为监控的恢复依据 |

本例先检查前两行，再判断阈值。`facts_paid_0608@1` 引用分析记录 `calc_42` 和完成复核的两期事实，正式判定 `eval_paid_0608_01` 为 `CRITICAL`。这条示例政策不影响任何其他场景中的月度环比阈值。[监控服务](../../monitoring/architecture.md#case)另行判断是否生成事件和何时恢复。本例 `qr_paid_calc_42` 只覆盖经营复盘下的变化计算。用于预警还须核实相同用途、样本、规则要求和证据有效期。

### 固定权重评分卡

示例 `review_score@1` 用于确定业务复核顺序。经批准的分项映射把履约风险、资金暴露分别映射到 0 至 100 分，权重 0.60、0.40。分项为 80 和 50 时，分项贡献为 48 和 20，总分 68。采用未舍入总分比较门槛，达到 65 分要求人工复核。

- 先验证输入字段定义、单位、时间和有效范围，并确认各项权重合计为 1。缺失关键分项时返回未知，不能擅自重分配权重。
- [`rule.calculate_score`](../contracts/README.md#calculate_score) 返回分项、权重和总分。若需要决定处理级别，由 [`rule.evaluate`](../contracts/README.md#evaluate) 引用该分值和适用门槛，保留两份依据。
- 评分卡调整需走版本审批。学习模型的训练、验证、漂移与预测值由分析服务负责。规则可以引用经验证的模型输出，但要记录模型版本和适用人群。

<a id="boundary"></a>

### 从评分凭据到复核决定

每个评分项按评分卡中的唯一项名核对。权重合计恰为 1 仍可能出现重复项或漏项。逐项验证后按声明精度计算贡献，总分只汇总一次。分值、贡献和权重的运算采用定点数，避免把传输中的小数解析误差带入门槛。

这里让履约风险为 74.99 分，资金暴露为 50 分。两项贡献为 44.994 和 20，原始总分 64.994，显示一位小数时为 65.0。复核规则仍未命中。将第一项改为 75 分，原始总分恰为 65 才触发复核。

评分记录按 `score_ref` 绑定主体、评分卡版本、原始事实引用、贡献和未舍入总分。后续政策使用时，把这个引用作为 `fact_bindings` 中 `source_type=SCORE` 的来源，由 RUL-03 登记派生事实包并返回新的 `facts_ref`。原始事实和评分不得互相依赖。直接传显示分值、沿用另一位客户的分数或拼接新版权重都应在绑定阶段拒绝。

### 预算约束

澄川零售评估 2026 年 8 月获客预算。`acq_budget@1` 要求搜索 S、信息流 F 各渠道预算上限设为 2 万至 6 万元，每档 1 万元，上限合计不超过 8 万元。允许不分完，实际花费不受档位限制但不能超过各渠道上限。承压情景的首次支付新客增量（模型估计）至少为 900 人。

| 方案 | 额度约束 | 承压预测（人） | 判断 |
| --- | --- | ---: | --- |
| S 4 万、F 4 万 | 8 万，满足单渠道上下限和步长 | 956 | 可行 |
| S 5 万、F 3 万 | 8 万，满足单渠道上下限和步长 | 930 | 可行 |
| S 6 万、F 2 万 | 8 万，满足单渠道上下限和步长 | 854 | 违反承压要求 |
| S 6 万、F 3 万 | 9 万，超过总上限 | 无需继续 | 拒绝超额 |

规则以结构化约束集和版本供给[决策服务](../../decision/architecture.md#case)。取约束的做法是以计划事实对 `acq_budget@1` 调用 `rule.evaluate`，得到 `DECIDED / CONSTRAINTS` 和 `constraint_set_ref`，决策问题直接引用它。决策服务只把约束集投影为求解器形式，不另写约束。上表的承压预测和判断一列用于阅读，规则对候选只返回 `SATISFIED` 或 `VIOLATED` 及理由码，**余量数值只由 `decision.evaluate_risk` 计算一次**。[投放案例](../../../scenarios/campaign.yaml)将计划、试算和执行分开留证。

计划事实 `facts_budget_aug_plan@1` 只描述问题和边界。候选形成后，从已核验的 `ds_budget_aug_candidates@1` 和计划事实派生 `facts_budget_aug_candidates@1`。`eval_budget_aug_01` 是其中 `sc_budget_aug_s5_f3@1` 的单项试算，供 `dec_budget_aug@1` 引用。

若另核对全域 25 项，`eval_budget_aug_grid_01` 使用 `subject_set_ref`，通过 `item_results_ref` 查各项结论，整批没有共同的 `outcome`。先核对确定性上限。已知超额的 10 项可直接标为 `VIOLATED` 并标注承压未求值，其余 15 项再逐项核对承压条件。不能把尚未核实的模型值写成 0。

只有当业务方选择方案、取得执行授权且实际执行前完成新一轮约束与事实复核，才可能取得 `eval_budget_aug_live_01`。不得把 930 当成已经发生的获客数，亦不得由模拟结论直接改写渠道预算。

### 约束投影的单位核对

`ConstraintSet` 保留变量、单位、上下界、步长、联合约束、适用时间、适用环境及条款来源。预算按最小货币单位的整数校验并带币种，字段以 `_minor` 结尾，一档为 1,000,000 分。每个渠道先核对步长整除和单项区间，再看总额和承压估计。即便 50,001 元加 29,999 元正好为 8 万元，两项步长都不合规。不得把两项先舍入到万再送求解器。

## 验收方法

80 分占六成、50 分占四成应得 68 分。缺失第二项不应返回 80。即使综合分合格也不得覆盖超预算结论。

**关联检查**　[RUL-T07](../acceptance.md#check-rul-t07) · [RUL-T03](../acceptance.md#check-rul-t03)
