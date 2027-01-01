# DEC-01　问题登记和绑定

[文档首页](../../../README.md) / [全部服务](../../README.md) / [决策服务 · 模块索引](../README.md#modules)　　[业务案例](../architecture.md#case) · [数据模型](../data-model.md) · [MCP 契约](../contracts/README.md) · [建设与验收](../acceptance.md) · [契约 YAML](../contracts/decision.yaml)

## 怎样把“预算降到八万”变成可求解问题？

把干预对象、可选档位、单位、期限、参考方案、目标顺序、预测响应和政策冻结到问题版本。区分现行计划、比较基准与可行候选。

允许调用者在已批准范围内收紧限制。更换目标、业务单位或响应模型须重新登记问题，不能将同一数字在万元和元间隐式转换。

## 接口与依赖

| 交接项 | 设计约定 |
| --- | --- |
| 谁调用，内部端口 | `decision.simulate`、`decision.optimize` 收到内联 `problem` 时，以及获准工作流，调用 `bindProblem` |
| 输入 → 输出 | 已发布问题模板、获准参数、业务窗口、事实包、规则约束集、响应分析记录 → `ProblemSnapshot` 与 `problem_ref` |
| 退出条件 | 单位不相容、目标或授权不明确、模型缺失时不冻结可推荐问题 |
| 核对记录 | [`decision_problem`](../data-model.md#table-decision-problem) · [`decision_dependency`](../data-model.md#table-decision-dependency) |
| 协作模块 | [RUL-02 版本解析](../../rule/capabilities/version-selection.md) · [DEC-02 约束与判定](constraints.md) |
| 调用范围 | 由受信流程或服务内部调用。[查看对外入口与依赖](../contracts/README.md) |

<a id="model"></a>

## 决策前先固定口径、政策和响应

### 决策问题

| 项目 | 本例约定 | 负责确认 |
| --- | --- | --- |
| 时间 | 上海时区 `[2026-08-01, 2026-09-01)`，分配在生效前确认。模型与事实按本次决策时可见的版本冻结 | 业务负责人、数据负责人 |
| 人群与事件 | 企业范围统一客户首次有效支付落在 8 月。一个人在全企业仅计一次。沿用 `new_paying_customer_count@1` 的身份与首次有效支付月定义 | 语义负责人 |
| 干预与对照 | 改变搜索 S、信息流 F 的预算配置，与同月不投两渠道的反事实比。其他获客措施、核算范围与时间固定 | 分析负责人 |
| 决策变量 | `x` 为 S、`y` 为 F 的额度档数。每档 10,000 元，`x, y` 为整数，各取 2 到 6。总额上限 80,000 元，允许节余 | 业务、规则与财务负责人 |
| 主目标 | 在可行集合内，最大化基准条件下预计新增的首次支付人数 | 增长负责人 |
| 并列约定 | 主目标相同则选择承压人数更高者，再选额度更低者。仍相同则并列提交业务选择 | 业务负责人 |
| 风险限制 | 以指定压力测试下的模型估计值为准，增量至少 900 人。与实际人数保障、置信下限和达标概率分别表述 | 政策负责人 |
| 财务视角 | 比较获取这些新客后的 30 天贡献与获客成本，作为附加说明。本次不按 ROI 排序 | 财务负责人 |

语义服务给出[客户去重与首次支付口径](../../semantic/capabilities/measure-planning.md#analytical)。本例范围为全企业。下单入口 App、小程序，访客首次访问渠道 A、B，以及广告预算渠道 S、F 分属不同维度。不能把渠道 A 对整体转化率的 −2.4 个百分点贡献直接换算为搜索投放损失。

### 哪些值能交给 Agent 调整

| 输入类别 | 例子 | 变更方式 |
| --- | --- | --- |
| 已生效的硬约束 | 合作承诺、账户限额、最低承压值、投放资格 | 读取[已生效政策](../../rule/capabilities/scoring.md#policies)与当前事实。变更需走政策流程。假设另一个阈值只用于独立试算 |
| 业务偏好 | 优先增量、优先利润、并列时优先抗风险 | 业务负责人明确后形成新问题版本。不得自行给多个目标加权 |
| 可控变量 | 两个渠道的额度档数 | 在允许范围内生成候选，不能修改人群定义、费用归属或审批人 |
| 预测与响应参数 | 需求环境、S 与 F 的预算响应表、模型适用条件 | 引用 [`analytics.causal_inference`](../../analytics/contracts/README.md#response-curve) 带响应曲线的 `analysis_ref`。人工假设另列来源、理由、时效和使用限制 |
| 环境假设 | 搜索响应为基准的 60%、100% 或 110% | 登记为问题的 `environments`。保留设定者和压力测试版本。支撑硬约束的假设必须与政策一致 |
| 外部事实 | 生效账户、剩余可配置额度、已占用预算、合同周期 | 读取权威事实包 `facts_ref`，执行前重验。模型不能直接修改 |

金额示例按人民币元展示，接口用最小货币单位的整数并带 ISO 4217 币种，字段以 `_minor` 结尾。渠道配置步长是 1 万元，实际消耗无需满足档位步长，但不能超过各自上限。总额控制需核对同账户、同期间已占用与待提交额度。若额度来自受限专项资金，还要逐项校验可用范围。

<a id="boundary"></a>

### 台账可用额与本次可配置上限

冻结 `facts_ref` 时记录账户、业务期、总上限、现有占用、在途占用和替换范围。先按业务变更单去重，已纳入占用的预留不能再扣一次。本次额度取政策上限、已授权上限与台账可配置上限中的最小值。若余额已扣除旧配置，只把本次确能原子替换的原额度加回一次。历史草案没有生效或占用证据，不能加回。口径不清或在途占用无法确认时停止冻结，交权威台账核实。

例如账户上限 8 万，现有两渠道共占 6 万，其他业务占 1 万，未分配 1 万。本次若能整体替换两渠道的 6 万元配置，最多可配 `1 + 6 = 7` 万，不能按余额 1 万或原始上限 8 万求解。[预算枚举](optimization.md#optimize)显示 7 万最高承压 866 人，未达 900。若仅能追加，1 万是新增额度，不能继续套用以最终配置总额为变量的替换问题。主例假定本次可配额度完整为 8 万。

<a id="owner"></a>

## 谁创建 `problem_ref`

1. 业务负责人定义目标、时间、资源、基线和风险偏好。政策负责人提供适用规则及有效期。分析师登记响应方法、需求预测、样本支持域与限制。财务确认币种、费用边界和评价窗口。
2. FDE 在领域包中通过[平台定义发布流程](../../../platform/capabilities/registry.md#registry)登记模板、引用类型、可调整字段和允许方法。模板经评审后，获准的规划流程可以选择模板并绑定本次已验证事实。用户给的预算只能在权限和适用政策范围内取值。
3. 调用方在 `decision.simulate` 或 `decision.optimize` 中内联 `problem`，给出模板、窗口、事实包、规则约束集、变量、响应、环境和目标。DEC-01 核验依赖、截止时间、时间窗、单位及用途，解析全部版本，保存不可变实例并在输出返回 `problem_ref`。相同内容再次提交返回原引用。已有引用时直接传 `problem_ref`，两种写法互斥。其余三个工具只接受已登记的引用。四项必须分别留证的数据为业务目标、可控变量、外部假设和硬约束。目标或约束变更产生新实例。
4. 宿主只将可见的精确引用交给决策工具。新 Agent 接管时需重新鉴权并检查时效。问题可脱离某次对话存续，但上游撤回、用途变化、事实迁移和保留期均可终止复用。

模板的发布批准只代表定义可被选用。假设性政策可以绑定为隔离的试算问题，必须在结果上保留限制，不能形成可提交执行的建议。历史回放固定当时可见的版本，不恢复旧执行权。

## 配置示例

使用[预算规划算例](#model)演示一份冻结后的配置摘要。除 `problem_ref` 和 `constraint_projection` 由服务端生成外，其余就是内联 `problem` 的内容。环境系数是已指定的压力假设，不含发生概率。响应表由 `analysis_ref` 的响应曲线解析，问题里不重抄数值。台账口径在 `facts_ref` 中固定。

```yaml
problem_ref: budget_aug_plan@1
template_ref: discrete_capacity_allocation@1
window:
  start: "2026-08-01"
  end_exclusive: "2026-09-01"
  time_zone: Asia/Shanghai
facts_ref: facts_budget_aug_plan@1
allocation_basis:
  operation: replace
  available_minor: 8000000
  currency: CNY
constraint_set_ref: cs_acq_budget_aug@1
variables:
  - {key: S, unit: minor, currency: CNY, step: 1000000, min_steps: 2, max_steps: 6}
  - {key: F, unit: minor, currency: CNY, step: 1000000, min_steps: 2, max_steps: 6}
response:
  analysis_ref: an_response_aug@1
  demand_analysis_ref: an_demand_aug@1
  metric_ref: new_paying_customer_count@1
  effect: incremental_vs_no_intervention
  unit: person
  interaction: additive_assumed
  basis: identified_response
environments:
  - {key: stress, factors: [{component_key: S, factor: 0.6}, {component_key: F, factor: 1}]}
  - {key: base, factors: [{component_key: S, factor: 1}, {component_key: F, factor: 1}]}
  - {key: upside, factors: [{component_key: S, factor: 1.1}, {component_key: F, factor: 1}]}
constraint_projection:
  - {constraint_id: total_cap, measure: allocated, op: le, threshold_minor: 8000000, currency: CNY}
  - {constraint_id: stress_min, measure: response, environment: stress, op: ge, threshold: 900, unit: person}
objectives:
  - {measure: response, environment: base, direction: max}
  - {measure: response, environment: stress, direction: max}
  - {measure: allocated, direction: min}
tie_policy: retain_all
cost_basis_ref: acquisition_margin_30d@1
```

本例金额以最小货币单位的整数表示，币种 CNY 的最小单位是分，单档 1,000,000 分即 1 万元。禁止用浮点金额直接检查额度。每个渠道 2 至 6 档的域限制与两条总约束共同来自 `acq_budget@1`。以计划事实对该政策调用 [`rule.evaluate`](../../rule/contracts/README.md#evaluate)，得到 `DECIDED / CONSTRAINTS` 和 `constraint_set_ref = cs_acq_budget_aug@1`。问题只引用这个约束集，`constraint_projection` 由 [DEC-02](constraints.md) 从它逐项生成，调用方不能提交或改写。变量域超出约束集允许的范围时返回 `MISSING_CONSTRAINT`。若条款只能逐项调用规则服务核查，标注为不可下推，保留权威判定步骤。

## 验收方法

把搜索与信息流的预算更换为白晚班容量。变量与单位必须重新绑定，不能把渠道响应或人均贡献沿用到排班。旧问题仍能回放。

**关联检查**　[DEC-T01](../acceptance.md#check-dec-t01) · [DEC-T07](../acceptance.md#check-dec-t07)
