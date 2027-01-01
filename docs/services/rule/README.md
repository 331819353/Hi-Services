# 规则服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/rule.yaml) · [本服务逐项评审](../../architecture/capability-review.md#rule)

> **版本**　v0.1 设计提案，配套 [Hi-Services 架构设计 v0.3 · 规则服务](../../architecture/README.md#rule)。面向活动运营、财务、值班负责人、分析师和 RDE。本文的政策、时间、样本、审批及工具报文用于设计评审，未发布生产规则或执行活动。

规则服务回答**在指定业务时点，按哪一版政策，这组已核验事实应得到什么判定，依据是什么**。同一位高价值客户在两次活动中可以得到不同的领券结果。回放时既要能解释当时为何拒绝，也要能估计改动冷却期会影响多少人。

**首个研发目标**　让同一套受控求值逻辑处理资格、等级和约束。业务负责人换一版条件，平台能用不变的输入解释哪些对象的结论翻转。调用方拿到的是有适用范围和版本的判定，执行授权仍由审批与交付流程另行核实。

**业务专题**　[领券场景](architecture.md#case) · [职责边界](#scope) · [政策与事实模型](data-model.md#model) · [求值和冲突](capabilities/evaluation.md#evaluation) · [版本与回放](capabilities/version-selection.md#versions) · [预警、评分和预算](capabilities/scoring.md#policies) · [Skills 与运行边界](contracts/README.md#skills)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [RUL-01 政策编译与静态检查](capabilities/compiler.md) | 政策什么时候可以送审？ | 内部协作 |
| [RUL-02 版本解析](capabilities/version-selection.md) | 今天审核昨天的判断该选哪一版？ | [`rule.get`](contracts/README.md#get) |
| [RUL-03 事实核验与绑定](capabilities/fact-binding.md) | 如何证明事实属于这次判断？ | 内部协作 |
| [RUL-04 条款求值与裁决](capabilities/evaluation.md) | 同时符合资格和禁发条件如何裁决？ | [`rule.match`](contracts/README.md#match) · [`rule.evaluate`](contracts/README.md#evaluate) |
| [RUL-05 评分与约束交付](capabilities/scoring.md) | 哪些评分分项能变成硬约束？ | [`rule.calculate_score`](contracts/README.md#calculate_score) |
| [RUL-06 试算、回放与差异报告](capabilities/replay.md) | 如何定位政策调整影响了谁？ | [`rule.validate`](contracts/README.md#validate) |

模块中的类型是服务内部的逻辑契约。配置、求值和审计可以共用一个服务进程。政策作者和审核人使用受控管理入口，普通 Agent 只使用[调用目录](contracts/README.md)的获准工具。

**联调与验收**　[内部流程](capabilities/evaluation.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#rule) · [故障与边界检查](acceptance.md#acceptance)

<a id="scope"></a>

## 哪些条件由规则服务负责

### 用变更影响确定归属

| 变更 | 主管方 | 验收依据 |
| --- | --- | --- |
| 更换高价值客户的净支付统计范围，或将高价值门槛从 10,000 元调整为 15,000 元 | [语义服务](../semantic/capabilities/inference.md#ontology) | 发布新分层定义，评估受影响的历史指标和依赖策略 |
| 对这次复购券活动新增“净支付额还需达到 15,000 元”的独立要求 | 活动规则负责人 | 新增活动条件，其他场景使用的高价值标签保持原值 |
| 将本次活动的领券间隔改为 7 天，风控禁发仍优先 | 规则服务 | 同一份事实下明确哪些客户改变资格，解释命中和覆盖关系 |
| 领取事实需要从多源流水生成、去重、归并 | 数据与加工服务 | 有完整范围、身份、事件时点、去重和血缘证据 |
| 领券记录的分区和水位是否到齐 | 质量服务 | 出具独立质量记录，区分来源缺失和个体未知 |
| 渠道下降多少、哪一部分贡献最大 | 分析服务 | 给出两期计算、变化单位和贡献核对 |
| 下降到哪个级别才要求值班团队处理 | 规则服务 | 输出等级、理由码、政策版本和事实依据 |
| 连续几次才通知、多久抑制一次、何时恢复 | [监控服务](../monitoring/architecture.md#case) | 监控配置管理窗口、状态和节奏，业务阈值引用政策 |
| 两个投放渠道各自的上限和最低效果要求 | 规则服务 | 输出结构化约束或违反项 |
| 在约束内选哪一组投放额度 | [决策服务](../decision/architecture.md#case) | 输出目标函数、可行性、方案和风险 |
| 谁能看名单、谁能批准发券、发了几张 | 身份与审批平台、[交付与执行服务](../action/architecture.md#case)、发券系统 | 当前授权、执行操作、逐人回执及实际业务记录 |

同一条件可以同时进入多个流程。判定归属时先确认**改变该条件是否会改变历史事实的统计定义**。业务分层、时间角色、指标归属由语义服务定义。政策引用这些事实，再给出特定活动、时间和对象下的处理要求。平台权限单独强制执行，不能用一条“业务允许”替代访问授权。

### 调用依赖与副作用边界

```mermaid
flowchart TB
    S["语义服务<br/>定义客户分层和时间口径"] --> F["有版本的事实包"]
    D["数据、加工或分析服务<br/>生成获准事实"] --> F
    Q["质量服务<br/>核验覆盖、版本和数值"] --> G["判定前置检查"]
    F --> G
    P["已发布政策或获准草案"] --> E["规则求值"]
    G --> E
    E --> R["判定、理由和依据"]
    R --> V["试算或历史回放<br/>只交付差异与证据"]
    R --> L["正式判定<br/>监控、决策或业务流程"]
    L --> A["重查授权、审批与当前条件"]
    A --> X["获准交付或转人工"]
```

事实提供方先生成输入，规则只消费授权引用。需要统计历史资格人数时，语义服务可以定义对已保存的正式判定记录的统计口径。禁止在同一次请求中让资格判定依赖“本次符合资格人数”，再反过来使用该人数决定本次资格。总额或配额分配应使用上一个确定的快照或单独的决策和预留步骤。

## 谁负责新增能力

新增活动或告警只涉及已登记的字段类型、运算符和裁决方式时，由业务方提交配置，RDE 复核依赖和回放。来自新系统的事实先由数据、语义或分析负责人提供可信版本。出现新的运算语义，例如从经过的小时切换为交易所工作日，需要经过评审的日历能力、边界样本和新版本。禁止把工作日算法藏在输入字符串或 Skill 说明中。
