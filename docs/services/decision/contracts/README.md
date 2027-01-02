# 决策服务的 MCP 调用与任务分工

[文档首页](../../../README.md) / [全部服务](../../README.md) / [决策服务](../README.md)　　[架构与流程](../architecture.md) · [数据模型](../data-model.md) · [建设与验收](../acceptance.md) · [契约 YAML](decision.yaml) · [版本追踪](../../../roadmap/traceability.md#decision)

<a id="mcp"></a>

## 调用目录

[字段、示例和错误码（YAML）](decision.yaml) · [公共调用协议](../../../platform/contracts/README.md) · [工具与任务追踪](../../../roadmap/traceability.md#decision)

[simulate](#simulate) · [optimize](#optimize) · [evaluate_roi](#evaluate_roi) · [evaluate_risk](#evaluate_risk) · [compare_strategies](#compare_strategies)

五个入口均为 P2 的计算操作，`mode` 都是 `autonomous`，按[目录 v0.2](../../../architecture/revision-v0.4.md#catalog)登记 `execution`、`refs`、领域错误码和事件。使用主体、租户、用途、授权和资源限额来自可信调用上下文。输出里的 `run_id` 一律可选，只有托管任务才带。参数引用受控模型和问题定义，不能直接传入任意代码、审批标记、数据库凭据或由调用者自行声明的通过状态。

[五个工具](decision.yaml)均在 P2 首发。问题实例始终由 [DEC-01](../capabilities/problem.md) 解析和登记，`decision.simulate` 与 `decision.optimize` 接受 `problem_ref` 或内联 `problem`（二选一）并返回 `problem_ref`。[DEC-02](../capabilities/constraints.md) 只把规则服务产出的约束集投影为求解器形式，[DEC-06](../capabilities/decision-record.md) 保存结果与引用。目标和参数已固定时允许在授权范围内直调。比较需要补充基线、成本或风险偏好时由 Skill 决定何处停下。

<a id="simulate"></a>

### `decision.simulate`

P2 v1 · 算 · [DEC-03 情景计算](../capabilities/simulation.md) · [工作包与用例](../../../roadmap/traceability.md#decision.simulate-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必需输入与判断 | `problem_ref` 或内联 `problem`（二选一），以及非空候选方案数组 `scenarios`。基线、环境、响应和约束集都在问题里，不在本工具另传 |
| 成功输出及证据 | 每项返回输入键、`scenario_ref` 或失败原因、各条件的估计、单位、支持范围、不确定性类型与证据 |
| 需要拒绝或降级的情形 | 空数组、重复键、超出限额时拒绝。模型外推、单项参数越界按候选返回原因 |
| Skill 与内部主模块 | [`scenario-analysis`](../../../skills/README.md#S21) → [DEC-03](../capabilities/simulation.md) |
| 输入、交付和限制 | `request_key` 仅标识本批一项，`allocation_steps` 是变量名与整数档数的映射。按项返回 `COMPUTED` 或 `REJECTED`，顶层 `scenario_refs` 汇总本批已计算的候选方案引用。试算成功不代表合规。预估超出同步期限时返回挂起结果 |

<a id="optimize"></a>

### `decision.optimize`

P2 v1 · 算 · [DEC-04 候选生成与优化](../capabilities/optimization.md) · [工作包与用例](../../../roadmap/traceability.md#decision.optimize-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必需输入与判断 | `problem_ref` 或内联 `problem`（二选一）、求解方法 `solver_ref`、可选计算上限 `max_candidates`。目标及方向、变量及步长、事实、响应、约束集和并列处理都在问题里，停止标准和证明形式由 `solver_ref` 固定 |
| 成功输出及证据 | 搜索覆盖、可行性、目标与界、可行候选或无解证据、方法及条件版本 |
| 需要拒绝或降级的情形 | 硬约束不全、无权限或无响应依据不能求解。超时按证明程度返回，禁止擅自松弛 |
| Skill 与内部主模块 | [`strategy-optimization`](../../../skills/README.md#S22) → [DEC-04](../capabilities/optimization.md) |
| 输入、交付和限制 | 修改业务限制需新问题版本。返回求解状态、证据与搜索记录 `search_ref`，候选方案列在 `scenario_refs`。搜索记录不是建议，未获核实的候选不能据此执行。本工具为 `async_capable`，续跑由平台任务承接 |

<a id="evaluate_roi"></a>

### `decision.evaluate_roi`

P2 v1 · 算 · [DEC-05 财务、风险与比较](../capabilities/assessment.md) · [工作包与用例](../../../roadmap/traceability.md#decision.evaluate_roi-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必需输入与判断 | `problem_ref`、候选方案 `scenario_ref`、成本口径 `cost_basis_ref`、环境键 `environment`、对照方式 `comparator`，对照为另一方案时加 `comparator_scenario_ref`。增量归属、期间、币种、汇率与折现约定由成本口径固定 |
| 成功输出及证据 | 各项成本贡献、净值、比率、分母类型、假设与盈亏平衡点 |
| 需要拒绝或降级的情形 | 成本或基线不一致时拒绝比较，分母为零时只交付有定义的差额 |
| Skill 与内部主模块 | [`scenario-analysis`](../../../skills/README.md#S21) → [DEC-05](../capabilities/assessment.md) |
| 输入、交付和限制 | 输出同币种的最小货币单位整数金额（字段以 `_minor` 结尾并带 `currency`）、净贡献及比率或未定义原因 |

<a id="evaluate_risk"></a>

### `decision.evaluate_risk`

P2 v1 · 算 · [DEC-05 财务、风险与比较](../capabilities/assessment.md) · [工作包与用例](../../../roadmap/traceability.md#decision.evaluate_risk-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必需输入与判断 | `problem_ref`、候选方案 `scenario_ref`、风险画像 `risk_profile_ref`。损失定义、风险阈值、适用人群、概率依据和依赖结构由风险画像固定 |
| 成功输出及证据 | 承压余量、约束违反项、敏感性与适用范围。有校准依据时给风险概率或区间 |
| 需要拒绝或降级的情形 | 缺联合分布时不推断尾部概率，若概率是硬要求则停止推荐 |
| Skill 与内部主模块 | [`scenario-analysis`](../../../skills/README.md#S21) → [DEC-05](../capabilities/assessment.md) |
| 输入、交付和限制 | 输出各环境下的取值范围、每条约束的承压余量及获准的概率估计，缺资料时不编造概率。**承压余量只在本工具计算一次**，其他工具、规则判定和建议记录只引用 `assessment_ref` |

<a id="compare_strategies"></a>

### `decision.compare_strategies`

P2 v1 · 算 · [DEC-05 财务、风险与比较](../capabilities/assessment.md) · [工作包与用例](../../../roadmap/traceability.md#decision.compare_strategies-v1)

| 调用条件与交付 | 约定 |
| --- | --- |
| 必需输入与判断 | `problem_ref`、至少两个 `scenario_refs`、评价 `assessment_refs`，声称域内最优时加搜索记录 `search_ref`。共同基线、排序和并列规则来自问题 |
| 成功输出及证据 | 逐项对照、排除理由、取舍、条件变化点、建议和 `decision_ref` |
| 需要拒绝或降级的情形 | 不同口径、缺关键情景或必须权衡而偏好未定时，不给唯一排序 |
| Skill 与内部主模块 | [`scenario-analysis`](../../../skills/README.md#S21) → [DEC-05](../capabilities/assessment.md) |
| 输入、交付和限制 | 按预设目标与风险要求给出排序或无法排序的原因。建议登记为独立的 `decision_ref`。业务人员的选择另行登记为 `choice_ref`，见[管理接口](#admin) |

## 跨入口约束与错误处理

[`strategy-optimization`](../../../skills/README.md#S22) 使用 [`rule.get`](../../rule/contracts/README.md#get) 获取政策，[`rule.evaluate`](../../rule/contracts/README.md#evaluate) 核查事实和候选。[`scenario-analysis`](../../../skills/README.md#S21) 可进一步比较可行方案。只要求单一方案试算时无需进入求解和完整排名。执行后 [`outcome-review`](../../../skills/README.md#S23) 从真实回执、账单和已核验分析组织复盘，不能用预测填充实际效果。

### 受控配置与响应的逐项校验

- `solver_ref` 绑定适用变量类型、搜索策略、停止条件和证明形式。`proof_ref` 指向可核验的域和界、候选清单或冲突证据。求解结果中的 `scenario_refs` 按返回上限提供可见项，完整性以受控证明为准。若 `OPTIMAL` 还只是一项求解结果，须等候独立复核与政策判定。校验未通过时不得交付为正式建议。
- `decision.simulate` 单批最多 256 项，每项最多 64 个变量，输出每项至多 64 个环境值。变量和环境键使用字母开头、最长 32 个字符的英文标识，后续只接受字母、数字或下划线。`allocation_steps` 必须与问题定义的变量键精确匹配。额外字段、遗漏变量和重复请求键在批次入口拒绝，合法结构中的越界档位按项返回 `REJECTED`。每项的 `estimates` 须完整覆盖要求的环境。排班的 `effect=estimated_level` 是处理能力水平，预算例 `incremental_vs_no_intervention` 是相对无投放对照的增量。
- `cost_basis_ref` 绑定财务口径和获准对照，`risk_profile_ref` 绑定压力条件、风险阈值与必需证据。`assessment_ref` 标识一种情景评价，比较时核对每项要求的覆盖。`comparison_ref` 指向逐项表，保留冲突、不可比、排序与敏感性。未提供货币计量依据的排班问题可以只比较服务能力与风险。
- `REJECTED` 记录该候选无法试算的具体原因。`OUT_OF_SUPPORT` 表示响应研究没有覆盖，`INCOMPATIBLE_ALLOCATION` 表示与已登记域不相容，`UNAVAILABLE_INPUT` 和 `NUMERIC_FAILURE` 分别表示该项依赖缺失与数值失败。未完成试算不能当作已证明违反经营约束。
- 整体依赖失效时不进行部分排名。`PROBLEM_VERSION_MISMATCH` 先重新绑定条件，`MISSING_CONSTRAINT` 补齐政策，`COST_BASIS_MISMATCH` 和 `INCOMPATIBLE_COMPARATOR` 统一财务边界与对照。`INCOMPLETE_ASSESSMENT` 要补齐缺少的评价。结构错误和授权失败不自动重试。
- `decision.compare_strategies` 比较 2 至 128 个不同方案，`assessment_refs` 至多 128 项。必须按目标核全每个参与项的评价要求，引用超过上限不截断。只给自选集合时 `ranking_scope=supplied_set`。声称 `verified_domain` 时要求 `search_ref` 证明搜索域已核实，且比较依据、选中项、并列集合和域内证明完全一致。证据不足就退回给定集合内的比较或停止。`TIED` 至少给两项，`INCOMPARABLE`、`NEEDS_REVIEW` 和 `NO_FEASIBLE_PLAN` 不给选中项。`selected_scenario_refs` 仅表示系统推荐或并列集合，必须属于本次输入。比较两个已排除的备选时，即使返回 `NO_FEASIBLE_PLAN`，在 `supplied_set` 下也只能说明两者均不合格。业务人员的最终选择由[独立流程](../capabilities/decision-record.md#boundary)登记为 `choice_ref`。

<a id="refs"></a>

### 引用从哪里来

| 字段 | 类别 | 来源与登记 |
| --- | --- | --- |
| `problem_ref` | `result` | `decision.simulate`、`decision.optimize` 接受内联 `problem`，由 [DEC-01](../capabilities/problem.md#owner) 校验后登记并在输出返回。其余三个工具只接受已登记的引用 |
| `scenario_ref`、`scenario_refs`、`comparator_scenario_ref` | `result` | `decision.simulate` 与 `decision.optimize` 输出的 `scenario_refs`。`comparator_scenario_ref` 的字段名表示它在比较中的角色，YAML 里写作 `decision.simulate#scenario_refs, decision.optimize#scenario_refs` |
| `assessment_refs` | `result` | `decision.evaluate_roi`、`decision.evaluate_risk` 返回的 `assessment_ref` |
| `search_ref` | `result` | `decision.optimize` 返回的搜索记录 |
| `solver_ref` | `definition` | [`decision_solver`](../data-model.md#table-decision-solver)，类别 `decision.solver` |
| `cost_basis_ref` | `definition` | [`decision_cost_basis`](../data-model.md#table-decision-cost-basis)，类别 `decision.cost_basis` |
| `risk_profile_ref` | `definition` | [`decision_risk_profile`](../data-model.md#table-decision-risk-profile)，类别 `decision.risk_profile` |

内联 `problem` 里的引用同样受约束。`template_ref` 是 `definition` 类，类别 `decision.problem_template`。`facts_ref` 与 `constraint_set_ref` 来自 [`rule.evaluate`](../../rule/contracts/README.md#evaluate)。`response.analysis_ref` 来自 [`analytics.causal_inference`](../../analytics/contracts/README.md#response-curve)，须带响应曲线。`response.demand_analysis_ref` 取 `analytics.forecast` 的需求预测，不能代替响应曲线。`response.metric_ref` 与 `cost_basis_ref` 分别取 `semantic.metric` 和 `decision.cost_basis`。`definition` 类引用用 `platform.list_refs` 按类别发现获准版本。

<a id="three-refs"></a>

### 三个结果引用各指什么

| 引用 | 产生方 | 含义 | 能否进入执行 |
| --- | --- | --- | --- |
| `search_ref` | `decision.optimize` | 一次搜索的覆盖、界、停止原因和证明 | 不能。它只是证据 |
| `decision_ref` | `decision.compare_strategies` | 比较后的建议，含推荐项或并列集合 | 不能。建议可能从未被采纳 |
| `choice_ref` | [`RegisterChoice`](#admin)，或托管流程内经 `platform.resolve_task` | 获权人员在建议范围内作出的业务选择。`definition` 类，登记类别 `decision.choice` | 执行入口只接受它，仍须另取批准和执行前的正式判定 |

<a id="admin"></a>

## 管理接口

以下入口由 `hi-api` 的受限管理接口提供，不进入 MCP 目录，依据见[人工处置入口](../../../architecture/revision-v0.4.md#product)。

| 接口 | 调用方 | 作用 |
| --- | --- | --- |
| `RegisterChoice` | 获权的业务负责人 | 在一条有效建议的可选范围内选定一个 `scenario_ref`，写明理由、目标账户、有效期和预期选择代次，返回 `choice_ref` 并发布 `decision.choice.recorded`。托管流程停在“等待业务选择”时，负责人用 `platform.resolve_task` 提交选择，受信步骤据此调用本接口。没有托管任务时由负责人在管理界面直接调用 |
| `WithdrawChoice` | 原选择人或其上级 | 撤回尚未执行的选择，保留沿革 |
| `PublishTemplate`、`PublishSolver`、`PublishCostBasis`、`PublishRiskProfile` | 求解方法为 RDE。问题模板、成本口径和风险画像为 FDE 与企业财务、风险负责人 | 登记问题模板、求解方法、成本口径和风险画像的版本。求解方法的实现随产品发布，其余三类属于领域包内容。内容状态归本域，生效状态由 CP01 持有 |
| `ApplyErasure` | 平台治理流程，经 CP06 分发 | 内部接口，由 DEC-06 实现，不由人直接调用。按 `erasure_ref` 处置本域的问题版本、情景、搜索记录、评价、建议与业务选择中涉及的对象。受影响建议发布 `decision.recommendation.invalidated`。本服务不自行受理跨域删除，逐项回报 `DONE`、`RETAINED` 或 `PENDING`（[O12](../../../architecture/revision-v0.4.md#owners)）。见 [DEC-06 的本域执行](../capabilities/decision-record.md#erasure) |

`platform.resolve_task` 只能提交选择和澄清，不能用来提供批准。批准仍由企业审批系统在托管流程内取得。

<a id="events"></a>

## 发布的事件

| 事件 | 发布模块 | 排序键 | 已知订阅方 |
| --- | --- | --- | --- |
| `decision.recommendation.invalidated` | DEC-06 | `decision_ref` | ACT-06、MEM-05、VIS-06、CP06 |
| `decision.choice.recorded` | DEC-06 | `choice_scope_key`（账户、业务期和变更单） | ACT-06、MEM-05 |

本服务订阅的事件及处理见[订阅的事件](#subscriptions)。载荷结构见 [YAML 的 `events`](decision.yaml)。

<a id="subscriptions"></a>

## 订阅的事件

订阅关系与各生产方目录 `events[].consumers` 逐项一致，登记规则见[事件目录](../../../platform/contracts/README.md#event-catalog)。每条订阅都经 `ConsumeEvent` 在本地事务内登记收件、领域变更和待投事件。**幂等依据**一列的“事件标识”指按生产者与 `event_id` 去重，同标识不同摘要进入隔离。“排序键”指同一排序键内封套修订号不高于已处理值的事件直接丢弃，旧修订不恢复旧状态。处理失败按退避重试，超过上限进入 `cp_quarantine`，由负责人用原事件身份重投。标明向 CP06 回报的订阅，逐对象把处置结果登记到[失效处置项](../../../platform/capabilities/lineage.md#transitions)，未回报的对象不算处理完成。

| 事件类型 | 来自 | 处理模块 | 处理动作 | 幂等依据 | 处理失败与回报 | 继续发出的事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `analytics.method.changed` | ANA-01 | DEC-06 | 按 `decision_dependency` 标记引用该方法或模型的情景与建议，不可继续送审的建议置为失效 | 事件标识。排序键 `definition_id` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `decision.recommendation.invalidated` |
| `analytics.record.invalidated` | ANA-06 | DEC-06 | 标记引用该分析记录的问题、情景与建议，停止旧执行链 | 事件标识。排序键 `analysis_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `decision.recommendation.invalidated` |
| `rule.definition.changed` | RUL-02 | DEC-02 | 把引用该政策版本的约束投影标为失效，转交 DEC-06 处理依赖它的建议 | 事件标识。排序键 `rule_id` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `decision.recommendation.invalidated` |
| `rule.evaluation.invalidated` | RUL-04 | DEC-02 | 把由该判定或约束集投影的约束标为失效，转交 DEC-06 处理依赖它的建议 | 事件标识。排序键 `evaluation_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `decision.recommendation.invalidated` |
| `platform.definition.activated` | CP01 | DEC-01 | `owner_service` 为本服务时，把求解器、成本口径与风险画像的新版本加入本域的可选版本索引，生效状态仍读自 CP01 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.retired` | CP01 | DEC-01 | `owner_service` 为本服务时，把求解器、成本口径与风险画像的该版本移出默认选择，不再给新请求绑定。在途请求按兼容范围继续 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工 | 无 |
| `platform.definition.revoked` | CP01 | DEC-01 | `owner_service` 为本服务或本域引用了该版本时，拒绝引用该版本的新问题，转交 DEC-06 使依据它的建议失效 | 事件标识。排序键 `definition_key` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `decision.recommendation.invalidated` |
| `platform.grant.revoked` | CP02 | DEC-06 | 把依据该授权或账户形成的建议置为失效，业务选择停止送执行 | 事件标识。排序键 `grant_ref` | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `decision.recommendation.invalidated` |
| `platform.resource.invalidated` | CP06 | DEC-06 | 按本域依赖清单找出由 `resource_ref` 派生的对象：建议置为失效。已由所属服务的事件处理过的对象按 `root_event_id` 与目标去重，返回原处置结果 | 事件标识。排序键 `resource_ref`。另按 `root_event_id` 与目标对象 | 重试，超限入隔离转人工。逐对象向 CP06 回报失效进度 | `decision.recommendation.invalidated` |
| `platform.erasure.requested` | CP06 | DEC-06 | 执行本域的 `ApplyErasure`：按 `erasure_ref` 与 `target_refs` 先停读，再处置问题版本、情景、搜索记录、评价、建议与业务选择 | 事件标识。另按 `erasure_ref` 与目标对象 | 逐项回报 `DONE`、`RETAINED` 或 `PENDING`，逾期由 CP06 升级 | `decision.recommendation.invalidated` |

处理只写本域的表，不在消费事务内同步调用事件的生产方，所以订阅不形成同步回调环。继续发出的事件带 `parent_event_id`，`chain_depth` 为父事件深度加一，超过[上限 16](../../../platform/capabilities/events.md#catalog)或链路回到自身时由 CP04 隔离。

## 业务调用与返回示例

**何时只需一个工具**　业务方已指定“搜索调为 5 万后会怎样”，可以只试算该项。没有可比替代时只给条件结果。问“还有没有更好分配”则需要优化。问“为什么选它”才需要展示候选差异。只有一个可行项时，依据求解记录说明排除原因，保留该项与参考方案的差异，无须虚构第二个可行项。

求解器可以直接对获准变量域生成候选，调用方无须枚举全部格点。推荐记录由服务端在选项、约束、风险及必要复核齐备时登记。若只要求寻优，只保留 `search_ref` 对应的搜索记录并标注待复核，此时没有建议，也没有 `decision_ref`。之后追加比较或修订时生成新版本。未完成的建议不可进入执行链。

### 两个方案的一次模拟调用

本例 `budget_aug_plan@1` 已锁定原草案、等比例分配、无投放对照、政策、成本和三种环境。`request_key` 只用于把响应映射回本批次的输入项。`allocation_steps` 是整数档位，没有小数万元的隐式取整。

```json
{
  "jsonrpc": "2.0",
  "id": 61,
  "method": "tools/call",
  "params": {
    "name": "decision.simulate",
    "arguments": {
      "problem_ref": "budget_aug_plan@1",
      "scenarios": [
        {"request_key": "equal_cut", "allocation_steps": {"S": 4, "F": 4}},
        {"request_key": "rebalance", "allocation_steps": {"S": 5, "F": 3}}
      ]
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 61,
  "result": {
    "isError": false,
    "content": [
      {"type": "text", "text": "等比例方案基准估计增量为 1,220 人，重分配方案为 1,250 人。承压估计分别为 956 人和 930 人。"}
    ],
    "structuredContent": {
      "problem_ref": "budget_aug_plan@1",
      "metric_ref": "new_paying_customer_count@1",
      "effect": "incremental_vs_no_intervention",
      "unit": "person",
      "uncertainty_kind": "specified_scenarios_only",
      "scenario_refs": ["sc_budget_aug_s4_f4@1", "sc_budget_aug_s5_f3@1"],
      "items": [
        {
          "request_key": "equal_cut",
          "item_status": "COMPUTED",
          "scenario_ref": "sc_budget_aug_s4_f4@1",
          "estimates": {"stress": 956, "base": 1220, "upside": 1286}
        },
        {
          "request_key": "rebalance",
          "item_status": "COMPUTED",
          "scenario_ref": "sc_budget_aug_s5_f3@1",
          "estimates": {"stress": 930, "base": 1250, "upside": 1330}
        }
      ],
      "limitations": ["ADDITIVE_CHANNEL_RESPONSE_ASSUMED", "NO_PROBABILITY_MODEL"],
      "evidence_refs": ["facts_budget_aug_plan@1", "an_response_aug@1", "an_demand_aug@1", "acq_budget@1"]
    }
  }
}
```

结果可计算和政策可行分开判断。`COMPUTED` 仅表示模型已计算。例如 S 6 万、F 2 万也可以得到 854 人，但承压判定明确不通过。

### 批量、失败和重试

- **同一项单独或成批输入应得到相同的计算。** 服务校验 `scenarios` 非空、键唯一、档位类型、总计算成本、数量上限和共同输入版本。随机试算固定抽样设计、种子及情景标识，比较方案时对共享冲击使用相同抽样，不能因数组重排改变结果。
- **单项失败保留对应输入键。** 例如搜索 7 档超过响应范围，该项返回 `item_status = REJECTED` 和 `OUT_OF_SUPPORT`，不生成成功估计。其他合法项可交付。不能删掉失败项后宣称已比较全部候选。若失败项影响可行域或排序，停止正式推荐。
- **无解有业务含义。** 经过验证的 `INFEASIBLE` 可是一次成功的工具调用，附冲突集和 `NO_FEASIBLE_PLAN`。协议错误按 JSON-RPC 返回，执行失败则返回 `isError: true`、脱敏原因码、追踪标识和能否重试。未知状态保留原因，编排器不能只读 `isError`。
- **长任务用挂起结果。** `decision.simulate` 与 `decision.optimize` 为 `async_capable`。预估超出同步期限时返回 `status: PENDING`、`task_ref` 和 `poll_after`，调用方用 `platform.get_task` 取终态，终态仍按本工具的输出结构校验，用 `platform.cancel_task` 放弃。原 `RESOURCE_LIMIT_EXCEEDED` 已并入平台通用码 `BUDGET_EXCEEDED`。
- **重试要固定问题版本。** 仅瞬时故障在运行预算内有界重试。复用计算时重新鉴权并核对输入、模型、方法、随机性、质量证据与时效。换模型、改目标、增删约束或变更候选域产生新记录。任何重算都不能自动重复提交外部操作。

<a id="skills"></a>

## 专家 Agent 如何组合 Skills

### 本域主责与协作入口

| Skill | 接收什么 | 如何组织工具与交付证据 | 何时停止 |
| --- | --- | --- | --- |
| [`scenario-analysis`](../../../skills/README.md#S21) 情景比较 | 问题、固定基线、候选动作、可用响应、成本和风险偏好 | `decision.simulate` 试算，按需调用 `decision.evaluate_roi`、`decision.evaluate_risk`、`decision.compare_strategies`，交付共同口径的比较表、取舍和限制 | 基线不一致、响应缺失、必需情景失败或风险无依据时不排序 |
| [`strategy-optimization`](../../../skills/README.md#S22) 策略优化 | 已确认的目标、可控变量、适用政策、预算事实和获准模型 | 读取政策，用 [`rule.evaluate`](../../rule/contracts/README.md#evaluate) 核对适用性与候选，`decision.optimize` 求解，保留可行性证据。需要时复用情景比较 | 约束未知、无解、最优性达不到要求或模型过期时停止 |
| [`outcome-review`](../../../skills/README.md#S23) 措施复盘 | 决策和实际操作记录、成熟的观测期、效果事实 | [`action.get_task_status`](../../action/contracts/README.md#get_task_status) 查证范围，有可比时期时用 [`analytics.trend`](../../analytics/contracts/README.md#trend)，符合识别要求时转实验或因果评估，获准后用 [`memory.track_outcome`](../../memory/contracts/README.md#track_outcome) | 未核实生效、对账缺项、观察未满时只报告已知状态。无对照时不归因 |
| [`case-curation`](../../../skills/README.md#S24) 案例整理 | 已核验的效果、失败样例、适用范围和复用许可 | [`memory.save_verified_case`](../../memory/contracts/README.md#save_verified_case) 登记候选，完成业务复核、脱敏及审批后由独立权限调用 [`knowledge.publish_case`](../../knowledge/contracts/README.md#publish_case) | 个人偏好、未核实归因、过期或撤回资料不能发布 |

前两项是本域 Skill。后两项跨交付、分析、记忆和知识服务复用。具体组合见[专家 Agent 设计](../../../agents/README.md)。情景比较包含单一方案与多方案两种调用，不为改变数组长度新建 Skill。策略优化则额外承担生成候选、核实硬约束和证明搜索覆盖的责任。

### 两种容易越权的追问

**“新版 D7 留存高 2 个百分点，帮我算一下全量上线能多留多少人。”** [随机实验案例](../../analytics/capabilities/inference.md#experiment)的近似 95% 置信区间为 −1.57 至 +5.57 个百分点。若推广人群与实验人群可比，暂按同样的效应作用于 10,000 名合格新用户，点估计对应多 200 人，按原区间线性换算约为少 157 人至多 557 人。这里换算的是平均效应的不确定性，没有计入未来个体波动和推广环境变化。若政策要求区间下限大于零，本例不能推荐全量上线。可另行衡量扩大实验的成本、样本期和风险。

**“把高价值客户名单给我，发券数量越多越好。”** [规则服务](../../rule/architecture.md#case)筛出符合资格的群体，决策服务只能在获准范围内按目标、预算和库存比较方案。若没有有效的领券增量响应，最多核算成本上限和可覆盖人数，不把预测领取率当作增量支付。个人名单的读取和发券分别受权限策略控制，试算结果不能作为投递名单。

### 授权与成本边界

- 内部增长 Agent 可以读取限定账户的响应摘要并比较方案。外部 Agent 只获得获准的汇总区间、单位、限制及可见证据，不能因获得引用而读出用户级支付记录、敏感渠道条款或模型参数。
- 服务端校验每项引用的主体、用途、账户、时间、敏感级别、可见性与有效期。对小人群、多轮试算和差额反推采取合并、限次或拒绝。无法披露约束详情时返回经授权的冲突摘要。
- 区分业务预算和计算预算。前者约束渠道配置，后者约束候选数量、求解时长、内存、采样次数和收费推断。并行求解共享父任务预算。超出计算限额后记录求解程度，不能擅改业务约束节约计算量。
- 复算运行保留问题、版本、耗时、审计主体、敏感参数的受控引用和被排除理由。保留期按证据与用途分别执行。明细删除后只能在授权范围内提供存续的摘要，并声明哪些内容无法重放。
