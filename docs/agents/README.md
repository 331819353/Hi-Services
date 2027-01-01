# 专家 Agent 组合与协作

[文档首页](../README.md)　　[总体架构](../architecture/README.md) · [平台](../platform/README.md) · [服务](../services/README.md) · [Skills](../skills/README.md) · [场景](../scenarios/README.md) · [建设计划](../roadmap/README.md)

> **版本**　v0.1 设计提案，配套[总架构 v0.3](../architecture/README.md)。面向负责沉淀方法的分析师、组装新专家的 RDE 和宿主接入方。本文描述方法与授权设计，不包含可安装的 Skill、可运行的 Agent 或已注册的工具。

目标是让团队把一次可靠的分析方法交给不同成员复用。新专家从“为谁交付什么”开始定义。用户只要一张表时，查询到表就能结束。用户追问原因时，才根据证据选择分解、相关研究或因果评估。用户问是否应该发消息时，回答建议即可。

[选入口](#routing) · [24 项任务](../skills/README.md#skills) · [专家组合](#recipes) · [完整示例](#example) · [多专家协作](#coordination) · [发布与评测](#review)

## 先选业务任务，再选运行它的宿主

**专家模板定义谁要完成什么，宿主决定怎样与人和模型交互。** 团队可以用 [DeerFlow 可选模块](deerflow.md)承载下列专家。已有 Agent 的团队可以复用整套模板、自行组合 Skills 与 MCP，也可只使用一个领域操作。外部接入无须经过内部宿主。

| 接入目标 | 设计入口 |
| --- | --- |
| 把分析方法移植到现有 Agent | [能力分发与版本](host-integration.md#distribution) · [Skill 包](../skills/README.md#portable) |
| 只用 MCP 或现有函数调用接口 | [客户端选择](host-integration.md#paths) · [同一服务操作的两种调用](host-integration.md#service-api) |
| 处理长任务、切换宿主或撤销访问 | [运行和接管边界](host-integration.md#runs) · [故障验收](../platform/acceptance.md#hosts) |
| 评估 DeerFlow 在团队内的适用性 | [只读绑定样例](deerflow.md#binding) · [上线与退出条件](deerflow.md#rollout) |

把专家组合交给宿主时，先解析[方法包及工具依赖](../engineering/skills.md#dependencies)，再核对[专家模板与宿主投影](../engineering/deerflow.md#experts)。需要定时触发、等待或接管的任务另见[托管条件](../engineering/workflow.md#boundary)。

<a id="routing"></a>

## 从需求到专家模板

### 六个必须明确的设计问题

| 设计问题 | 应记录的答案 | 经营分析示例 |
| --- | --- | --- |
| 谁使用、允许向谁披露？ | 主体、用途、数据域、受众、模型和宿主 | 区域经营负责人，仅获准本区域汇总 |
| 什么结果可以验收？ | 交付类型、单位、粒度、时间、证据和时限 | 两个可比日的转化率、变化量与分母 |
| 什么信息会改变业务答案？ | 必需输入、可从上下文取得的参数、需澄清的选项 | 支付转化或注册转化、访客或会话、同期或滚动基准 |
| 使用哪种专业方法？ | Skill、前置条件、可选分支和拒绝理由 | 先核分母与渠道互斥，再比较趋势，原因问题追加调查 |
| 最少需要哪些操作？ | 任务工具、平台强制检查、只读与执行权限分离 | 允许读取认证指标、计算和制图，关闭发消息 |
| 如何证明做对了？ | 业务基准、失败反例、复核责任、变更和回滚 | 10% 降到 8%，变化 −2 个百分点。缺 B 渠道时不报告正式降幅 |

### 入口选择与失败退出

```mermaid
flowchart TB
    A["任务目标与受众"] --> B{"单次操作已明确？"}
    B -->|是| C["选定单项工具"]
    B -->|否| D["匹配可验收的 Skill"]
    C --> E{"输入与授权足够？"}
    D --> E
    E -->|歧义| F["展示差异，确认后续跑"]
    E -->|权限不足| G["停止受限步骤"]
    E -->|满足| H["执行只读步骤或准备动作并复核"]
    F --> E
    H --> I{"需要写入或对外生效？"}
    I -->|否| J["交付已验证的结果"]
    I -->|是| K["复核意图、权限和适用的审批"]
    K --> L["由获准服务执行并核实结果"]
```

直接调用同样经过主体授权、服务校验和审计。持久写入由对应领域服务按许可完成。影响外部系统的步骤统一交付给执行服务，核对实际效果和回执。模板中的所有工具构成权限上限。复用已有结果可省去部分计算，但不能跳过有效性核验。可选工具不可用时，交付能独立成立的部分并说明未完成目标。必需方法不可用时，禁止用语言模型猜测计算结果。

<a id="recipes"></a>

## 按交付边界组合专家

每行表示一种可选的业务入口，编号对应[任务目录](../skills/README.md#skills)。只读入口、配置入口和外部动作入口分别授权。预置模板可以共用服务与检查，不能因为模板复用就继承更高权限。

| 业务入口 | 默认方法与可选分支 | 有效交付 | 必须另行授权或转交 |
| --- | --- | --- | --- |
| 智能取数 | [S01 `metric-query`](../skills/README.md#S01)，需要重组明细或样本时加 [S02 `dataset-preparation`](../skills/README.md#S02) | 交付数据表、粒度、快照和口径说明，按需用 [`data.get_dataset`](../services/data/contracts/README.md#get_dataset) 预览 | 跨域关联、长期保存、受限明细 |
| 指标分析 | [S01 `metric-query`](../skills/README.md#S01) → [S03 `metric-analysis`](../skills/README.md#S03)，已有合格序列时直接 [S03 `metric-analysis`](../skills/README.md#S03) | 两期可比变化与证据，按需调用图表工具 | 归因、预测和外发 |
| 自动报告 | [S03 `metric-analysis`](../skills/README.md#S03) → [S04 `report-generation`](../skills/README.md#S04)，独立审稿用 [S05 `report-review`](../skills/README.md#S05) | P0 生成草稿，保留审核版本和问题清单 | P1 单独授权 [S16](../skills/README.md#S16) 交付，自动触发还需订阅 |
| 经营监控 | [S14 `monitor-setup`](../skills/README.md#S14) 配置，[S15 `alert-triage`](../skills/README.md#S15) 值班 | 监控版本、事故与归因入口，运行时用 [`rule.evaluate`](../services/rule/contracts/README.md#evaluate) 判定预警等级 | 配置、值班、通知目标分别授权 |
| 异常归因 | [S15 `alert-triage`](../skills/README.md#S15) → [S07 `attribution-analysis`](../skills/README.md#S07)，需背景时加 [S12 `knowledge-lookup`](../skills/README.md#S12) | 变化贡献、残差、同期事件、待验证的解释与验证建议 | 研究因果要重新明确识别条件 |
| 用户增长 | [S08 `funnel-analysis`](../skills/README.md#S08)、[S09 `retention-analysis`](../skills/README.md#S09) 或 [S11 `experiment-evaluation`](../skills/README.md#S11)，目标群探索可加 [S19 `user-segmentation`](../skills/README.md#S19) | 漏斗、同期群留存、实验结论或受控分群 | 上线、触达及正式标签发布 |
| 风险分析 | [S15 `alert-triage`](../skills/README.md#S15) 分流，策略调整用 [S06 `rule-validation`](../skills/README.md#S06) | 分类事实、政策试算与风险提示，获批后可用 [`action.create_ticket`](../services/action/contracts/README.md#create_ticket) 跟进 | 创建工单需要专用权限 |
| 数据质量 | [S13 `metric-reconciliation`](../skills/README.md#S13)、[S15 `alert-triage`](../skills/README.md#S15) | 异常分区、差异、问题版本、责任人和影响范围 | 直接修库、静默删除冲突记录 |
| 实验分析 | [S11 `experiment-evaluation`](../skills/README.md#S11) → [S04 `report-generation`](../skills/README.md#S04)，非随机干预单独评估 [S17 `causal-evaluation`](../skills/README.md#S17) | 效应值、置信区间、前提与推广限制 | 发布或改变实验流量 |
| 业务知识 | [S12 `knowledge-lookup`](../skills/README.md#S12) | 有时点和出处的答复，按需查 [`semantic.get_metric_definition`](../services/semantic/contracts/README.md#get_metric_definition) 与业务文档 | 原始明细、发布案例 |
| 报告审核 | [S05 `report-review`](../skills/README.md#S05)，核查资料时加 [S12 `knowledge-lookup`](../skills/README.md#S12) | 逐项给出修改依据，按需用 [`rule.get`](../services/rule/contracts/README.md#get) 核对政策，保留原报告 | 修改原件或发给外部 |
| 营销策略 | [S18 `demand-forecasting`](../skills/README.md#S18) → [S21 `scenario-analysis`](../skills/README.md#S21)、[S22 `strategy-optimization`](../skills/README.md#S22) | 多组预算方案、情景风险和适用范围 | 调整实际预算 |
| 管理决策 | [S21 `scenario-analysis`](../skills/README.md#S21) → [S04 `report-generation`](../skills/README.md#S04)，区分建议与审批 | 方案对比、成本与不可行条件 | 由专门执行流程调用 [`action.trigger_workflow`](../services/action/contracts/README.md#trigger_workflow) |
| 业务复盘 | [S23 `outcome-review`](../skills/README.md#S23) → 经确认后 [S24 `case-curation`](../skills/README.md#S24) | 真实执行、实绩、经验和待发布案例，按需用 [`memory.record_feedback`](../services/memory/contracts/README.md#record_feedback) 收集修正 | 因果宣称和团队发布分别复核 |
| 专题研究 | [S10 `relationship-analysis`](../skills/README.md#S10) 研究关联，[S17 `causal-evaluation`](../skills/README.md#S17) 评估干预，[S20 `text-analysis`](../skills/README.md#S20) 归纳授权反馈 | 回归诊断、因果估计或可复核的主题分布，分别说明证据限制与偏差 | 分支按研究问题选择。相关、文本和因果结论分别陈述 |

原有专家可以按需复用这些分支。例如，用户增长专家处理已脱敏客服反馈时可以选 [S20](../skills/README.md#S20)，无需建立一个拥有所有工具的新专家。任何使用研究分支的任务都要重新检查目标人群与许可用途。

<a id="agents"></a>

## 只读指标分析专家模板

### 如何从现有 Skills 组装新专家

先按用户需要的交付物选择 Skill，再为实际分支配置工具。已知目标表且只查结构时，直接调用 [`data.get_schema`](../services/data/contracts/README.md#get_schema)。需要澄清指标并取数时使用 [`metric-query`](../skills/README.md#S01)。已有满足口径、快照、权限和时效要求的数据集时，从分析任务开始。

编排器在读取实际快照、生成源查询或派生数据集、形成数值结论以及生成报告、文件或消息正文时，分别验证对应的质量记录。缺少有效记录时，调用 [`quality.check_readiness`](../services/quality/contracts/README.md#check_readiness)、[`quality.validate_dataset`](../services/quality/contracts/README.md#validate_dataset)、[`quality.validate_calculation`](../services/quality/contracts/README.md#validate_calculation) 或 [`quality.verify_evidence`](../services/quality/contracts/README.md#verify_evidence)。收到 `BLOCK` 时停止依赖该结果的步骤。`WARN` 只允许在预先批准的范围内带提示使用，其余情况转人工或受限诊断。

**示例模板**采用 Hi-Services 的业务模板草案。宿主适配器按需转换为本地设置，模板不引用厂商配置、线程或私有工作区。下面的只读指标分析专家直接使用查询返回的两期汇总数据，没有开放加工工具。若输入只有明细，工作流须先取得满足要求的数据集或交给获准的加工步骤处理。维护者可以从该模板派生自动报告专家，增加报告生成及证据检查能力。

```yaml
name: metric-analyst
version: "0.2.0"
skills:
  - metric-query
  - metric-analysis
allowed_tools:
  - semantic.search_metrics
  - semantic.get_metric_definition
  - semantic.resolve_dimension
  - semantic.generate_query
  - data.query
  - quality.check_readiness
  - quality.validate_dataset
  - analytics.trend
  - quality.validate_calculation
  - visualization.create_chart
  - visualization.create_table
policy:
  identity: delegated_user
  data_access: read_only
  external_delivery: deny
  on_quality_block: stop
```

这份模板从原来的 8 个 Skill、12 个工具调整为 **2 个 Skill、11 个工具**。11 个工具包括 5 个口径解析与取数工具、3 个质量工具、1 个趋势工具和 2 个可选展示工具。可选的图表仅供当前工作区的授权用户预览。成稿或对外使用时转入具备 [`quality.verify_evidence`](../services/quality/contracts/README.md#verify_evidence) 的受控流程，发布另行授权。任务只需数字时跳过展示，口径已确定时可跳过搜索。减少 Skill 入口不会自动降低调用次数。

模板列出允许调用的最大范围。实际工具集取模板、主体权限、数据分级和接入策略的交集。发布者应逐条检查任务分支依赖的工具及兜底路径。必需检查没有可用工具或有效记录时停止。只生成草稿的专家仅需读取与计算权限。

<a id="example"></a>

## 组装一个能交付新客经营复盘的专家

### 一句话拆成四种交付

> 帮我看看华东 6 月新客支付为什么下降，能不能把结论给渠道负责人？

| 用户确认的范围 | 选择步骤 | 何时结束 |
| --- | --- | --- |
| 只需数字 | [S01](../skills/README.md#S01)，已有合格汇总时直接读取 | 交付 400 元与 330 元及定义。没有月金额比较能力时到此结束 |
| 需要解释 | 补齐人数、渠道并锁同一快照，[S03](../skills/README.md#S03) → [S07](../skills/README.md#S07) | 交付 −70 元和两套独立的贡献分解，不能将它们相加或宣称因果 |
| 需要可复核报告 | [S04](../skills/README.md#S04) → [S05](../skills/README.md#S05) | 先交付明确受众的草稿，核对“少了 1 人”“App 减少 110 元”各自的证据 |
| 明确要求发出 | 新的受控交付步骤 [S16](../skills/README.md#S16) | 确认具体接收人、内容和授权。任何一项不明确则等待，回执未知时对账 |

“能不能给渠道负责人”可以表示询问适宜性。先解释可交付范围和数据限制，未获得明确行动指令前保持只读。

### 内部复盘模板示意

以下为平台的模板契约草案，供集成评审。只使用认证月汇总与获准的渠道汇总，明确排除客户级查询和发送，适用于支持月度金额的宿主。示例未开启背景检索。

```yaml
name: east-new-customer-review
version: "1.0"
purpose: regional_operations
skills: [metric-query, metric-analysis, attribution-analysis, report-generation, report-review]
required_contracts:
  - analytics.trend@2
allowed_tools:
  - semantic.search_metrics
  - semantic.get_metric_definition
  - semantic.resolve_dimension
  - semantic.generate_query
  - semantic.get_metric_relationship
  - data.query
  - data.get_dataset
  - analytics.trend
  - analytics.attribution
  - quality.check_readiness
  - quality.validate_dataset
  - quality.validate_calculation
  - quality.verify_evidence
  - visualization.create_table
  - visualization.render_report
policy:
  identity: delegated_user
  data_scope: approved_east_aggregates
  output_grains: [month, month_by_channel]
  external_delivery: deny
  missing_background: omit_hypothesis
  on_quality_block: stop_affected_branch
```

本模板与[只读指标模板](#agents)使用同一套策略字段。`external_delivery: deny` 禁止外发。`on_quality_block` 取 `stop` 时停止整个任务，取 `stop_affected_branch` 时仅保留可独立成立的合格分支。未知字段、未知取值或缺少强制策略均拒绝注册。授权缺失默认拒绝。

模板将 `analytics.trend@2` 作为工具版本要求，MCP 调用仍使用 [`analytics.trend`](../services/analytics/contracts/README.md#trend)。这里的有效工具集只覆盖示例路径。没有 [`processing.join`](../services/processing/contracts/README.md#join) 时不能自行重建客户样本，没有 [`knowledge.get_event_history`](../services/knowledge/contracts/README.md#get_event_history) 时不推测同期改版，更不能在运行时自行增补发送工具。

### 独立检查与复用

1. 复用[语义服务示例](../services/semantic/architecture.md#walkthrough)的月整体与月渠道两个精确版本，复核两份结果实际来自同一输入快照。6 月按渠道人数相加为 4 人，不能替代当月整体去重后的 3 人。
2. 金额下降 70 元，人数与人均贡献分别为 −105 元、+35 元。App 和小程序分别为 −110 元、+40 元。两种分解各自残差为零。
3. [S05](../skills/README.md#S05) 从产物版本反向核对原始证据。若由同一模型自检，应标明自动检查能力。需要独立审核的场景另指定复核身份和审批人。
4. 下月报表可以复用方法、口径和模板。时间窗、实际数据版本、校验、受众与批准需要重新核实。不能把历史结论当作新月的解释。

<a id="coordination"></a>

### 多个专家如何只交付一份可信的方案

**任务**　管理层要求在总额 8 万元内提出 8 月获客投放建议，说明压力情景下的风险，并准备一页内部审阅稿。主流程登记比较对象、目标、币种、有效政策、假设版本、数据可见时点、审阅人、截止时间和总资源上限。本次请求到内部审阅稿为止。

| 步骤 | 专家及委派范围 | 返回给主流程的内容 | 冲突或超时怎么处理 |
| --- | --- | --- | --- |
| A　确认经营前提 | 预测专家仅获准读历史汇总，按 [S18](../skills/README.md#S18) 核查需求、回测与外推边界 | `an_demand_aug@1`、误差、适用市场和样本截止 | 预测未完成时说明容量约束未验证。若它是本轮必需前提，停止推荐 |
| B　核对政策与风险 | 风险专家读取 `acq_budget@1`、获批的约束解释，按需用 [S06](../skills/README.md#S06) 做独立边界试算 | 政策生效期、步长、限额、承压口径及边界样例。此时尚无本轮候选判定 | 试算不明或有冲突则退回责任人。历史政策不能替代将来适用版本 |
| C　验证投放响应 | 研究专家核实 `an_response_aug@1` 的对照与适用域，需要新研究时另选 [S11](../skills/README.md#S11) 或 [S17](../skills/README.md#S17) | 各档投入的预期增量、承压情景和交互假设 | 只有相关性时允许明确的假设试算。拒绝声称已证明增量 |
| D　合并与求解 | A、B、C 可独立核验。锁定相容输入，[S21](../skills/README.md#S21) 与 [S22](../skills/README.md#S22) 组织候选事实，按 [`rule.evaluate`](../services/rule/contracts/README.md#evaluate) 核实所选候选的约束，再比较有依据的方案 | 候选表 `ds_budget_aug_candidates@1`、单项试算 `eval_budget_aug_01`、独立核实的全域可行性、敏感性及 `dec_budget_aug@1` | 只有可行且有最优性证明、已复核的方案方可称为最优。部分求解保留已知范围 |
| E　成稿与核查 | 报告专家 [S04](../skills/README.md#S04) 只取已审核的汇总和限制。复核者 [S05](../skills/README.md#S05) 独立检查逻辑和展示 | 带证据的内部草稿与审稿意见 | 缺关键依据时退回责任分支。未核验稿禁止进入发布流程 |

**怎样分配资源**　父运行在提交子任务前预留预算和截止余量。例如 100 个计算额度中，A、B、C 分别最多使用 25、10、25 个，D 保留 25 个，E 保留 15 个。额度是演算单位，真实运行分别限制扫描、执行时间和模型费用。对同一预算的再分配先核销已用和未决占用，不能把未结束分支的余额再次授权。

**主流程合并时的四个判定**

1. **是否同一道题。** A 返回的市场需求、C 返回的投放增量属于不同量。C 使用的基准增量与 B 要求的承压下限也不能交叉比较。按 `5 万 + 3 万` 组合，基准 1,250 人、承压 930 人。若误把基准与 950 的新门槛比较，会放行不合格方案。
2. **是否同一组前提。** 在独立变体中，若承压门槛由 900 改为 950 且已获批准，先核实 A、C 仍适用，重做 B 的政策核对，再按新问题生成 D 的情景、判定与方案版本，重做 E 的审阅稿。此前 5 万加 3 万的建议保留为旧假设结果。详见[敏感性与约束](../services/decision/capabilities/optimization.md#optimize)。
3. **是否允许部分交付。** 核心约束、风险依据、输入范围和质量检查任一缺失，只交付缺口清单与获准的独立事实。可选的历史案例检索失败时，去掉相关背景并披露缺口。迟到子任务不得覆盖已冻结稿件。
4. **谁能作最后决定。** 各专家交回证据，不按多数答案决定数值。冲突先查来源、窗口、单位和口径，再交指定业务负责人裁决。任何一个子专家都没有投放或发送权限。只有新的明确指令、合格版本和有效授权才能启动[独立执行流程](../services/action/architecture.md#budget)。主流程只创建一次业务意图，结果未知先对账。

同一套任务也可以在单个宿主中串行执行。只有需要独立授权、专业核查、并行缩短耗时或隔离风险时，才值得拆成多个专家。

<a id="review"></a>

## RDE 如何判断一项新需求需要增加什么

| 变化 | 优先修改 | 通过条件 |
| --- | --- | --- |
| 从华东改为获准的华南 | 参数与授权范围 | 不能复用华东结果，方法保持一致 |
| 从累计净额改为七日净额 | 语义定义与成熟窗口 | 两套指标可区分，未满窗口不会被当作零 |
| 需要临时合并多份样本 | [S02](../skills/README.md#S02) 的变换分支 | 粒度、关联基数、异常去向和核对量齐备 |
| 需要在新数据源执行同一计算 | 连接器和编译适配 | 同输入下单位、时区、空值和结果通过等价验证 |
| 新分析方法有独立前提和评测集 | 评审独立 Skill | 现有任务无法表达新的专业分支或验收目标 |
| 目标系统出现独立权限和回执 | 评审独立工具或适配器 | 操作效果、权限、失败恢复和责任边界可独立描述 |

发布前由分析师给出标准答案与反例，RDE 验证依赖与最小权限，业务负责人确认交付边界，平台团队按[跨域检查](../platform/acceptance.md#checks)验证撤权、重试、版本变化和故障恢复。新增一个专家优先复用既有任务和工具。评估成本时同时记录人工准备工时、复用比例、错误放行、额外调用与减少的返工。
