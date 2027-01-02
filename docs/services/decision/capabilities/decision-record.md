# DEC-06　方案登记与复核

[文档首页](../../../README.md) / [全部服务](../../README.md) / [决策服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/decision.yaml)

## 一份推荐如何进入受控执行？

冻结问题版本、候选身份、约束判定、比较依据和求解证明。另行记录业务选择及其理由。将已选方案、质量记录和限制交给审批流程。

目标账户、额度或政策变化时保留原建议，停止旧执行链。需要重算则创建关联版本。试算通过、批准、配置生效和真实产出分别查证。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 谁调用，内部端口 | 比较流程调用 `recordDecision`。[管理接口](../contracts/README.md#admin) `RegisterChoice` 调用 `recordChoice` |
| 输入 → 输出 | 搜索记录 `search_ref`、候选、排除项、评价、独立核验、限制 → 建议 `decision_ref`。建议与获权人员的选择 → `choice_ref` |
| 退出条件 | 结果版本、权限和前提均有效时方可提出建议。对外生效须另行审批 |
| 核对记录 | [`decision_record`](../data-model.md#table-decision-record) · [`decision_dependency`](../data-model.md#table-decision-dependency) · [`decision_assessment`](../data-model.md#table-decision-assessment) · [`decision_choice`](../data-model.md#table-decision-choice) |
| 协作模块 | [ACT-02 意图与授权核验](../../action/capabilities/command-validation.md) · [MEM-05 措施复盘](../../memory/capabilities/outcome.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

<a id="record"></a>

## 如何让另一位分析师复核同一方案

### 方案记录示例

以下展示正式选择和执行前的一版建议。`problem_ref` 是决策服务内部的版本化问题定义，绑定本次使用的口径、环境、参考方案、可选范围及成本边界。展示金额按元阅读，`_minor` 结尾的字段是最小货币单位的整数，币种见 `currency`。

```yaml
decision_ref: dec_budget_aug@1
call_id: call_budget_compare_01
problem_ref: budget_aug_plan@1
window:
  time_zone: Asia/Shanghai
  start: "2026-08-01"
  end_exclusive: "2026-09-01"
question:
  metric_ref: new_paying_customer_count@1
  effect: incremental_vs_no_intervention
  objective: maximize_base_incremental_people
  tie_break: [higher_stress_people, lower_allocated_amount, retain_ties]
  scope: enterprise
policy:
  rule_ref: acq_budget@1
  constraint_set_ref: cs_acq_budget_aug@1
  evaluation_ref: eval_budget_aug_01
  mode: SIMULATE
  planning_facts_ref: facts_budget_aug_plan@1
  facts_ref: facts_budget_aug_candidates@1
  currency: CNY
  total_cap_minor: 8000000
  channel_step_minor: 1000000
  channel_min_steps: 2
  channel_max_steps: 6
  stress_min_people: 900
inputs:
  demand_analysis_ref: an_demand_aug@1
  response_analysis_ref: an_response_aug@1
  search_multipliers: {stress: 0.6, base: 1, upside: 1.1}
  margin_period_hours: 720
  margin_per_incremental_person_minor: 10000
  cost_assumption: full_spend
solver:
  search_ref: search_budget_aug@1
  solver_ref: bounded_enumeration@1
  status: OPTIMAL
  candidate_count: 25
  over_cap_count: 10
  below_stress_within_cap_count: 11
  feasible_count: 4
  best_bound_people: 1250
selection:
  comparator_scenario_ref: sc_budget_aug_s4_f4@1
  recommended_scenario_ref: sc_budget_aug_s5_f3@1
  allocated_minor: {S: 5000000, F: 3000000}
  incremental_people: {stress: 930, base: 1250, upside: 1330}
  risk_assessment_ref: assess_risk_s5f3@1
  roi_assessment_ref: assess_roi_s5f3@1
  estimated_base_net_contribution_minor: 4500000
  estimated_base_roi: 0.5625
limitations:
  - ADDITIVE_CHANNEL_RESPONSE_ASSUMED
  - NO_PROBABILITIES_FOR_STRESS_SCENARIOS
  - FULL_SPEND_AND_CONSTANT_MARGIN_ASSUMED
evidence_refs:
  - facts_budget_aug_plan@1
  - facts_budget_aug_candidates@1
  - ds_budget_aug_candidates@1
  - search_budget_aug@1
  - proof_budget_aug@1
  - an_demand_aug@1
  - an_response_aug@1
  - acq_budget@1
  - eval_budget_aug_01
  - sc_budget_aug_s4_f4@1
  - sc_budget_aug_s5_f3@1
```

上面只列主字段。承压余量 30 人不在建议里重算，取自 `assess_risk_s5f3@1`。完整底稿还要保留候选明细、排除条件、模型评审、参数来源、方案有效期、计算环境、独立校验和可披露范围。`eval_budget_aug_01` 是对候选事实的试算判定，不能作为外部执行许可。实际决策记录可引用此判断，判断输入不能回指尚未生成的决策记录。

### 复核顺序

1. 对齐业务月、全域去重口径、金额单位、账户、基线和当时可见资料。根据 `analysis_ref` 找到响应表、地区覆盖、适用档位、识别依据、限制和失效时间。
2. 对需要独立复核的底稿，决策服务负责内容，由[数据集管理器](../../data/capabilities/dataset.md#dataset)登记候选结果 `ds_budget_aug_candidates@1`。本例每个 S、F 档位组合一行，分别记录模型估计、约束余量、成本和排除原因。超额项可省略估计，但必须保留违反的约束。
3. 核实输入和底稿的来源。[`quality.validate_dataset`](../../quality/contracts/README.md#validate_dataset) 检查 25 行及 S、F 档位组合键的唯一性和全量覆盖。[计算复核](../../quality/capabilities/dataset-validation.md#calculation)中，[`quality.validate_calculation`](../../quality/contracts/README.md#validate_calculation) 按确切 `dataset_ref` 与独立依据重建允许的动作集合，核对 25 个组合、额度及承压排除数量，复算目标、差距、成本和净贡献。对于需要正式推荐的高影响方案，关键数据和计算检查需取得 `PASS`。
4. 将 `qr_budget_candidates_01`、`qr_budget_solver_01` 关联至核验过的候选事实。按同一政策投影复核全域，另用 [`rule.evaluate`](../../rule/contracts/README.md#evaluate) 对推荐项取得单项试算判定。无法准确下推的条款必须回到规则服务按候选核查，可用[批量复核](constraints.md)减少往返。求解结果与权威规则不一致时，阻止交付，检查遗漏约束或精度转换。登记建议后，[`quality.verify_evidence`](../../quality/contracts/README.md#verify_evidence) 按 `artifact_ref` 检查冻结后的建议书。数字核对通过后仍需业务方确认模型假设和风险。
5. 出现新的预算占用、政策变更、响应失准或授权撤回时，标记受影响建议不可继续执行。历史回放按原版本和[规则回放约定](../../rule/capabilities/version-selection.md#versions)处理，使用新条件重新求解须生成新记录。

<a id="boundary"></a>

### 选择备选时如何避免沿用推荐项的审批

三个引用各有所指。`search_budget_aug@1` 是 `decision.optimize` 返回的搜索记录 `search_ref`，只是证据。`dec_budget_aug@1` 是 `decision.compare_strategies` 返回的建议 `decision_ref`。业务选择登记为 `choice_ref`，本例为 `choice_budget_aug@1`，执行入口只接受它。冻结建议时保存可选范围、推荐项以及允许人工另选的条件。业务选择由获权人员单独登记。托管流程等待选择时，负责人用 `platform.resolve_task` 提交，受信步骤调用[管理接口](../contracts/README.md#admin) `RegisterChoice`。没有托管任务时在管理界面直接调用同一接口。选择记录保存原建议、选中的精确 `scenario_ref`、理由、目标账户、有效期和前一选择代次，登记后发布 `decision.choice.recorded`。选择既不修改历史推荐，也不直接向渠道下发。

若政策授权在可行集合内优先保留风险余量，负责人可选择 4 / 4，记录放弃基准 30 人以增加 26 人承压余量，余量取自两个方案各自的风险评价。须对 `sc_budget_aug_s4_f4@1` 另取单项判定，不能引用 5 / 3 的 `eval_budget_aug_01`。若硬性要求执行最优推荐，就必须按新目标重新求解。

对同一账户、业务期和变更单，并发选择 5 / 3 与 4 / 4 时用预期代次条件写入，只接受一个有效选择。后一项需重读并明确替代。已经送审的意图暂停，原 5 / 3 的批准不能绑定 4 / 4。若旧操作已提交但效果未明，先完成[交付对账](../../action/capabilities/reconciliation.md#reconciliation)，不得启动冲突的新操作。

## 并发、重算和权限

| 场景 | 处理设计 |
| --- | --- |
| 同一候选在两个并行批次出现 | 规范化变量键、档位、问题、响应、环境和抽样设计。唯一约束消除重复提交，按本次请求键分别返回。同一键指不同输入时拒绝 |
| 批内失败或搜索分片迟到 | 保留每项结果和来源。缺失项影响排序时停止完整推荐。执行代次由平台任务的引擎适配端口防护，没有当前提交资格的代次不能覆盖已提交结果，分片需核对覆盖、边界与重复 |
| 政策刚修订或台账被占用 | 以新事实重新核实影响。停止沿用旧建议和授权，按变更重绑或求解。决策计算不锁客户预算，提交时仍需权威系统校验占用 |
| 执行超时但下游可能已生效 | 由[交付服务](../../action/capabilities/reconciliation.md#reconciliation)按原操作对账。这时不能把重算当作修正动作 |
| 跨主体复用 | 问题、模型、事实、成本、候选和比较结果逐项核实账户、用途、保留期和可见范围。外部 Agent 获准看摘要也不能由重复试算反推合同条款或小群体 |

样本级估计、合同和模型参数只进入获准的受控执行环境。运行预算按最大候选、并行数、模拟次数、模型费用和总时限控制。需要提高限额时另获授权。可恢复检查点包含问题版本、完整分片清单、抽样计划、算法版本、当前已验证解和剩余预算，禁止重新启动后重复占用全部预算。

<a id="erasure"></a>

## 删除与撤回的本域执行

删除与撤回由平台治理流程受理，本服务不自行受理。DEC-06 实现本域的 `ApplyErasure`，入口是事件 `platform.erasure.requested`，按 `erasure_ref` 与目标对象幂等，重复到达返回原处置结果。

| 事项 | 约定 |
| --- | --- |
| 删什么 | 问题版本、情景、搜索记录、评价与建议中涉及目标对象的内容。先停读，再清理 |
| 保留什么 | 建议与业务选择的登记事实，即谁在何时依据哪一版作了什么选择及其审批引用，回报 `RETAINED` 并写明依据。已进入执行的选择不因删除而改写 |
| 怎样回报 | 逐项向 CP06 的[处置项](../../../platform/capabilities/lineage.md#erasure)回报 `DONE`、`RETAINED` 或 `PENDING`。`RETAINED` 给出合法保留依据与隔离方式，`PENDING` 给出预计完成时间。处置事实经 `AppendAudit` 留证 |
| 下游派生 | 受影响的建议置为失效并发布 `decision.recommendation.invalidated`，交付服务据此冻结未发分项。跨域的派生对象由 CP06 沿依赖边展开处置项，本模块不直接通知下游服务 |

## 验收方法

审批后账户版本变化，使用旧判定提交应停止。复盘只认落到实际目标的有效分项，不能照抄建议中的预计增量。

**关联检查**　[DEC-T02](../acceptance.md#check-dec-t02) · [DEC-T08](../acceptance.md#check-dec-t08)
