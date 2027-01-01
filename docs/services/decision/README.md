# 决策服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/decision.yaml) · [本服务逐项评审](../../architecture/capability-review.md#decision)

> **版本**　v0.1 设计提案，配套 [Hi-Services 架构设计 v0.3 · 决策服务](../../architecture/README.md#decision)。面向 RDE、FDE、Agent 接入方，以及企业的业务负责人、财务和分析师。本文的政策、模型、授权编号、回执和实绩均为模拟数据，用于方案评审与手算。没有实际下发预算、开展实验或取得业务审批。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

决策服务回答“在这些条件下，有哪些方案可选，为什么推荐其中一个，条件变了怎么办”。交付内容包括备选、约束、预测、取舍、证据和失效条件。**业务负责人选择方案，审批系统授予执行权限，交付服务查证实际效果。** 三者分别留证。

> **v0.4 修订**　本目录已按[v0.4 修订决议](../../architecture/revision-v0.4.md)更新。问题改为内联登记，约束集只来自规则服务，搜索记录、建议和业务选择拆为 `search_ref`、`decision_ref`、`choice_ref`，响应表由分析服务的响应曲线交付。文中**候选方案**指一个可选动作，**环境**指基准、承压等外部条件。

预算分配与排班都要求在有限资源下比较备选。两者可共用问题登记、约束核对、情景计算、搜索、风险比较和建议留证。资源、计量单位、允许动作、政策、响应和目标来自不同的问题定义。分析服务提供可复核的估计，规则服务负责适用政策，执行审批和外部操作另行授权。

**业务专题**　[预算案例](architecture.md#case) · [职责与对象](#scope) · [输入与模型](capabilities/problem.md#model) · [求解与反例](capabilities/optimization.md#optimize) · [财务与风险](capabilities/assessment.md#risk) · [方案记录](capabilities/decision-record.md#record) · [Skills 与授权](contracts/README.md#skills) · [执行与复盘](architecture.md#review)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [DEC-01 问题登记和绑定](capabilities/problem.md) | 怎样把“预算降到八万”变成可求解问题？ | 内部协作。登记 `decision.simulate`、`decision.optimize` 内联的问题 |
| [DEC-02 约束与判定](capabilities/constraints.md) | 一条政策如何变成可复核的可行性判断？ | 内部协作 |
| [DEC-03 情景计算](capabilities/simulation.md) | 如何分开动作变化和环境变化？ | [`decision.simulate`](contracts/README.md#simulate) |
| [DEC-04 候选生成与优化](capabilities/optimization.md) | 为何可以声称最优或无解？ | [`decision.optimize`](contracts/README.md#optimize) |
| [DEC-05 财务、风险与比较](capabilities/assessment.md) | 同样的投入怎样比较增量和风险？ | [`decision.evaluate_roi`](contracts/README.md#evaluate_roi) · [`decision.evaluate_risk`](contracts/README.md#evaluate_risk) · [`decision.compare_strategies`](contracts/README.md#compare_strategies) |
| [DEC-06 方案登记与复核](capabilities/decision-record.md) | 一份推荐如何进入受控执行？ | 内部协作。业务选择经[管理接口](contracts/README.md#admin)登记 |

**联调与验收**　[内部流程](architecture.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#decision) · [故障与边界检查](acceptance.md#acceptance)

<a id="scope"></a>

## 每个服务负责哪一段判断

| 责任方 | 交付给决策服务的依据或从中接收的对象 | 责任边界 |
| --- | --- | --- |
| 业务与财务负责人 | 目标、人群、业务期间、可支配额度、成本定义、风险承受度与决策权限 | 指定必须满足的条件和可接受的取舍，保留最终选择权 |
| 语义服务 | 新客、首次支付、业务月、广告归属及利润指标定义 | 定义事实怎样计量。额度阈值交给规则服务维护 |
| 数据与加工服务 | 同版快照、可用预算台账、历史投放和对照样本、归属及退款事实 | 提供去重、对账和时间一致的数据，不能凭历史归属替代反事实 |
| 分析服务 | 需求预测、带按档位响应曲线的投放响应研究、识别限制、区间与适用范围 | 估计关系和不确定性。把可选动作代入关系并比较收益由决策服务负责 |
| 规则服务 | 适用政策及版本、事实包、约束集 `constraint_set_ref`、事实判定、冲突和生效条件 | 约束集的唯一产出方。判定给定事实是否合规，不替业务方挑选收益更高的方案。决策单向依赖规则 |
| 决策服务 | 变量、备选、试算、优化、财务与风险比较、可行性和建议版本 | 仅执行获准模型和求解方法。不得私改指标、规则、预算占用或审批 |
| 质量、展示与知识服务 | 独立复算、证据检查、可审核建议书及政策原文 | 校验数字、适用范围与出处。政策原文有分歧时交政策负责人处理 |
| 监控、交付与记忆服务 | 风险变化、目标系统回执和效果记录 | 监控可发起重新评估，交付服务查证动作，记忆服务登记复盘和撤回 |

这些端口均为内部设计。[DEC-01](capabilities/problem.md) 由 `decision.simulate`、`decision.optimize` 在收到内联问题时调用，也可以由受信的策略规划模板在启动时调用。当前五个 MCP 工具都不接受调用方自造的政策、响应代码、审批状态或预算台账写入请求。

## 业务方可改什么，工程团队需要扩展什么

| 变更 | 维护位置 | 是否需要新增算法或适配 |
| --- | --- | --- |
| 活动改期、约束数值改变、渠道增减或排班时段调整 | 问题模板、政策和事实版本 | 若仍属已有变量和运算类型，重新绑定和评审即可 |
| 新增风险指标、效用函数或外部性的估计方式 | 受控方法登记及分析模型 | 需补充估计与验证方法，证明支持域、单位、依赖和敏感性 |
| 从独立档位改为按多仓库存与交期跨日联动 | 变量关系、约束表达、求解适配器 | 先评估已有求解器可否精确表达。缺库存转移或时间约束能力时新增适配并用小规模穷举核验 |
| 负责人要求把获批方案下发到新系统 | 交付服务的授权目标与回执适配 | 复用只读决策结果。没有目标系统核验和幂等依据时保留建议 |
