# DEC-02　约束与判定

[文档首页](../../../README.md) / [全部服务](../../README.md) / [决策服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/decision.yaml)

## 一条政策如何变成可复核的可行性判断？

将每项硬约束映射回原政策条款、比较方向、单位、适用环境和生效事实。求解器用同一表达式裁剪候选，选中后按权威事实独立复算。

未获得完整权威输入时将可行性标为未知，不得把缺项解释为约束已通过。更改门槛生成新问题和新判定，原建议不得带入新审批。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 谁调用，内部端口 | 绑定器、求解器和复核流程调用 `checkConstraints` |
| 输入 → 输出 | 变量域、适用政策、事实和候选值 → `ConstraintSet`、逐条校验与 `evaluation_ref` |
| 退出条件 | 条款冲突、未知、无法安全表达或权威复核不一致，不得据此放行 |
| 核对记录 | [`decision_problem`](../data-model.md#table-decision-problem) · [`decision_constraint`](../data-model.md#table-decision-constraint) |
| 协作模块 | [RUL-05 评分与约束交付](../../rule/capabilities/scoring.md) · [DEC-04 候选生成与优化](optimization.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

## 把自然语言写成可复核的条件

先由 [`rule.get`](../../rule/contracts/README.md#get) 取得适用于 8 月计划的 `acq_budget@1`，再由 [`rule.evaluate`](../../rule/contracts/README.md#evaluate) 在模拟模式下处理同版事实和约束。求解输入须能逐条映射到规则条款，保留单位和精度。展示时可用万元，进入求解时只保留整数档位。

| 类别 | 条件或计算 | 验证方法 |
| --- | --- | --- |
| 变量域 | `x, y ∈ {2, 3, 4, 5, 6}` | 单渠道上下限及整数步长 |
| 额度 | `x + y ≤ 8` | 逐项按分汇总并与可用总额核对 |
| 承压 | `0.6 × S[x] + F[y] ≥ 900` | 原始精度复核，可等价写为 `3 × S[x] + 5 × F[y] ≥ 4,500` |
| 目标 | 最大化 `S[x] + F[y]` | 只在通过所有条件的方案中排序 |

政策同时限制总预算和单个渠道。先检查范围、步长和上限，额度超限可以直接说明原因。满足额度仍需核对承压下限。不能靠给违规方案降低分数来替代硬约束。

规则输出的 `status` 与业务字段 `outcome` 分开判断。`DECIDED` 表明规则已得出判定，仍需核查业务结果是否允许。`UNKNOWN`、`CONFLICT` 或必要政策为 `NOT_APPLICABLE` 时停止正式推荐，补事实或交政策负责人处理。`SIMULATE` 用于试算，`REPLAY` 用于回看历史，执行前另取 `OFFICIAL` 判定。

## 验收方法

承压门槛从 900 调至 950 时，原方案承压 930 不再合格。核对失败原因指向承压约束，而非总额或目标排序。

**关联检查**　[DEC-T02](../acceptance.md#check-dec-t02) · [DEC-T03](../acceptance.md#check-dec-t03) · [DEC-T08](../acceptance.md#check-dec-t08)
