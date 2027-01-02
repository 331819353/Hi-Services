# 专家 Agent 组合与协作

[文档首页](../README.md)　　[总体架构](../architecture/README.md) · [平台](../platform/README.md) · [服务](../services/README.md) · [Skills](../skills/README.md) · [场景](../scenarios/README.md) · [建设计划](../roadmap/README.md)

> **版本**　v0.2 设计提案，已按 [v0.4 修订决议](../architecture/revision-v0.4.md)修订，配套[总架构](../architecture/README.md)。与决议冲突的表述以决议为准。面向研发通用方法与专家原型的 [RDE](../roadmap/README.md#rde)、在企业现场组合专家的[现场交付工程师（FDE）](../roadmap/README.md#fde)和宿主接入方。文中以电商命名的模板、流程和数字属于[示例领域包](../delivery/README.md#pack)。本文描述方法与授权设计，不包含可安装的 Skill、可运行的 Agent 或已注册的工具。

目标是让企业把一次可靠的分析方法交给不同成员复用。产品提供行业无关的方法和专家原型，FDE 在企业领域包里把它们组合成该企业的专家。新专家从“为谁交付什么”开始定义。用户只要一张表时，查询到表就能结束。用户追问原因时，才根据证据选择分解、相关研究或因果评估。用户问是否应该发消息时，回答建议即可。

[选入口](#routing) · [执行模式](#modes) · [权限载体](#carrier) · [24 项任务](../skills/README.md#skills) · [专家组合](#recipes) · [模板登记](#templates) · [完整示例](#example) · [多专家协作](#coordination) · [发布与评测](#review)

## 先选业务任务，再选运行它的宿主

**专家模板定义谁要完成什么，宿主决定怎样与人和模型交互。** 企业可以用 [DeerFlow 可选模块](deerflow.md)承载下列专家。已有 Agent 的团队可以复用整套模板、自行组合 Skills 与 MCP，也可只使用一个领域操作。外部接入无须经过内部宿主。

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

直接调用同样经过主体授权、服务校验和审计。单项直调不建立托管运行，由 CP07 记一条调用记录，服务端生成 `call_id`。只写调用者本人范围的写入由对应领域服务按策略判定留存许可。影响共享对象的写入和全部对外动作只在[托管流程](#modes)内由受信步骤调用，执行服务核对实际效果和回执。模板是权限上限，它的可验证载体见[权限载体](#carrier)。复用已有结果可省去部分计算，但不能跳过有效性核验。可选工具不可用时，交付能独立成立的部分并说明未完成目标。必需方法不可用时，禁止用语言模型猜测计算结果。

<a id="modes"></a>

### 两种执行模式

每个工具在契约里声明 `mode`，依据是[修订决议 M1–M4](../architecture/revision-v0.4.md#modes)。专家模板登记自己的模式，场景和宿主据此判断能做到哪一步。

| 模式 | 覆盖的操作 | 专家怎样使用 |
| --- | --- | --- |
| `autonomous` 自主 | 全部 `read` 与 `compute`，只写调用者本人范围的 `write`，以及只读的 [`action.get_task_status`](../services/action/contracts/README.md#get_task_status) | 获准宿主按 Skill 直接调用。服务端逐次鉴权，并在消费入口核验质量使用许可。写入必带 `idempotency_key` |
| `managed` 托管 | 全部 `execute`，以及影响共享对象的 `write`，例如创建或停用监控、订阅、发布案例、保存共享数据集、登记共享案例候选 | 不向宿主的工具发现暴露。专家经 [`platform.submit_task`](../platform/contracts/README.md#platform-tools) 提交已登记的具名流程，由流程内的受信步骤调用 |

- **缺少结果引用时用内联登记**　自主模式下没有现成的 `claims_ref`、`facts_ref`、`problem_ref` 或 `study_ref` 时，由消费它的首个工具接受内联内容并登记。例如 [`visualization.render_report`](../services/visualization/contracts/README.md#render_report) 接受内联 `claims`，返回 `claims_ref` 与 `claim_manifest_ref`。已有合格引用时直接传引用，两种写法互斥。
- **定义引用可以发现**　`requirement_ref`、`method_ref`、`template_ref` 等 `definition` 类引用经 [`platform.list_refs`](../platform/contracts/README.md#platform-tools) 按类别发现获准版本，缺省时由服务端选取。
- **授权类引用不可自填**　`intent_ref`、`approval_ref`、`verification_ref`、`derivation_permit_ref` 只由托管流程内的受信步骤取得。模型、Skill 和宿主都不能填写。本人范围写入的留存许可 `permit_ref` 不是入参，由服务端判定并在输出返回。
- **只装 Skill 的宿主做到草稿为止**　想触发对外动作或共享写入时，提交对应的具名流程，不直接调用执行工具。具体某个工具属于哪种模式，以其契约的 `mode` 字段为准。

<a id="carrier"></a>

### 模板作为权限上限的载体

“模板是权限上限”要落在服务端可验证的对象上，不能停在模板文件或提示词里。

1. **登记**　专家模板的标识与版本、所含 Skill、工具上限、模式及它绑定的用途登记在 [CP01](../platform/capabilities/registry.md)。登记内容见[模板登记](#templates)。
2. **声明**　委托令牌携带 `purpose` 与 `template_ref` 两项声明。授权端签发前核对主体是否获准以该用途使用该模板。模型上下文、Skill 正文和工具参数都不能改写这两项。
3. **取交集**　[CP02](../platform/capabilities/authorization.md#trust) 的入口流水线在每次发现和调用时，取模板工具上限、用途绑定、主体权限、宿主接入绑定和数据分级的交集。同一令牌内同名工具只解析到一个主版本。需要两版时换取另一组声明的令牌。
4. **不按用途膨胀客户端**　同一个 OAuth 客户端可以承载多个用途，每个用途换取各自声明的令牌，不为用途另建客户端或安装项。
5. **做不到声明传递时**　宿主无法在授权请求中携带并保持这两项声明的，在 CP01 把该接入绑定固定为单一用途和单一模板，只开放这一种用途。
6. **没有模板的单项直调**　`template_ref` 可以为空。平台按接入绑定登记的最小单项清单取交集，不要求外部导入专家模板。

<a id="recipes"></a>

## 按交付边界组合专家

每行表示一种可选的业务入口，编号对应[任务目录](../skills/README.md#skills)。这 15 种组合是产品提供的行业无关原型，由 RDE 维护。FDE 在企业领域包里选用、裁剪或派生，入口的中文名称可以按企业的叫法另起。只读入口、配置入口和外部动作入口分别授权。预置模板可以共用服务与检查，不能因为模板复用就继承更高权限。

| 业务入口 | 默认方法与可选分支 | 有效交付 | 必须另行授权或转交 |
| --- | --- | --- | --- |
| 智能取数 | [S01 `metric-query`](../skills/README.md#S01)，需要重组明细或样本时加 [S02 `dataset-preparation`](../skills/README.md#S02) | 交付数据表、粒度、快照和口径说明，按需用 [`data.get_dataset`](../services/data/contracts/README.md#get_dataset) 预览 | 跨域关联、长期保存、受限明细 |
| 指标分析 | [S01 `metric-query`](../skills/README.md#S01) → [S03 `metric-analysis`](../skills/README.md#S03)，已有合格序列时直接 [S03 `metric-analysis`](../skills/README.md#S03) | 两期可比变化与证据，按需调用图表工具 | 归因、预测和外发 |
| 自动报告 | [S03 `metric-analysis`](../skills/README.md#S03) → [S04 `report-generation`](../skills/README.md#S04)，独立审稿用 [S05 `report-review`](../skills/README.md#S05) | P0 生成草稿，保留审核版本和问题清单 | P1 的 [S16](../skills/README.md#S16) 交付经托管流程，自动触发还需订阅 |
| 经营监控 | [S14 `monitor-setup`](../skills/README.md#S14) 配置，[S15 `alert-triage`](../skills/README.md#S15) 值班 | 监控版本、事故与归因入口，运行时用 [`rule.evaluate`](../services/rule/contracts/README.md#evaluate) 判定预警等级 | 配置、值班、通知目标分别授权。配置与订阅经托管流程 |
| 异常归因 | [S15 `alert-triage`](../skills/README.md#S15) → [S07 `attribution-analysis`](../skills/README.md#S07)，需背景时加 [S12 `knowledge-lookup`](../skills/README.md#S12) | 变化贡献、残差、同期事件、待验证的解释与验证建议 | 研究因果要重新明确识别条件 |
| 用户增长 | [S08 `funnel-analysis`](../skills/README.md#S08)、[S09 `retention-analysis`](../skills/README.md#S09) 或 [S11 `experiment-evaluation`](../skills/README.md#S11)，目标群探索可加 [S19 `user-segmentation`](../skills/README.md#S19) | 漏斗、同期群留存、实验结论或受控分群 | 上线、触达及正式标签发布 |
| 风险分析 | [S15 `alert-triage`](../skills/README.md#S15) 分流，策略调整用 [S06 `rule-validation`](../skills/README.md#S06) | 分类事实、政策试算与风险提示，获批后经托管流程用 [`action.create_ticket`](../services/action/contracts/README.md#create_ticket) 跟进 | 创建工单需要专用权限，只在托管流程内执行 |
| 数据质量 | [S13 `metric-reconciliation`](../skills/README.md#S13)、[S15 `alert-triage`](../skills/README.md#S15) | 异常分区、差异、问题版本、责任人和影响范围 | 直接修库、静默删除冲突记录 |
| 实验分析 | [S11 `experiment-evaluation`](../skills/README.md#S11) → [S04 `report-generation`](../skills/README.md#S04)，非随机干预单独评估 [S17 `causal-evaluation`](../skills/README.md#S17) | 效应值、置信区间、前提与推广限制 | 发布或改变实验流量 |
| 业务知识 | [S12 `knowledge-lookup`](../skills/README.md#S12) | 有时点和出处的答复，按需查 [`semantic.get_metric_definition`](../services/semantic/contracts/README.md#get_metric_definition) 与业务文档 | 原始明细、发布案例 |
| 报告审核 | [S05 `report-review`](../skills/README.md#S05)，核查资料时加 [S12 `knowledge-lookup`](../skills/README.md#S12) | 逐项给出修改依据，按需用 [`rule.get`](../services/rule/contracts/README.md#get) 核对政策，保留原报告 | 修改原件或发给外部 |
| 营销策略 | [S18 `demand-forecasting`](../skills/README.md#S18) → [S21 `scenario-analysis`](../skills/README.md#S21)、[S22 `strategy-optimization`](../skills/README.md#S22) | 多组预算方案、情景风险和适用范围 | 调整实际预算 |
| 管理决策 | [S21 `scenario-analysis`](../skills/README.md#S21) → [S04 `report-generation`](../skills/README.md#S04)，区分建议与审批 | 方案对比、成本与不可行条件 | 由托管执行流程调用 [`action.trigger_workflow`](../services/action/contracts/README.md#trigger_workflow)，入口只接受已登记的 `choice_ref` |
| 业务复盘 | [S23 `outcome-review`](../skills/README.md#S23) → 经确认后 [S24 `case-curation`](../skills/README.md#S24) | 真实执行、实绩、经验和待发布案例，按需用 [`memory.record_feedback`](../services/memory/contracts/README.md#record_feedback) 收集修正 | 因果宣称和团队发布分别复核。保存候选与发布案例经托管流程 |
| 专题研究 | [S10 `relationship-analysis`](../skills/README.md#S10) 研究关联，[S17 `causal-evaluation`](../skills/README.md#S17) 评估干预，[S20 `text-analysis`](../skills/README.md#S20) 归纳授权反馈 | 回归诊断、因果估计或可复核的主题分布，分别说明证据限制与偏差 | 分支按研究问题选择。相关、文本和因果结论分别陈述 |

原有专家可以按需复用这些分支。例如，用户增长专家处理已脱敏客服反馈时可以选 [S20](../skills/README.md#S20)，无需建立一个拥有所有工具的新专家。任何使用研究分支的任务都要重新检查目标人群与许可用途。

<a id="templates"></a>

## 专家模板登记

下表是 CP01 登记的机器可读模板标识，登记类别为 [`platform.expert_template`](../platform/capabilities/registry.md#kinds)。场景的 `template_ref`、委托令牌的 `template_ref` 声明和宿主绑定都引用这里的标识，写法为 `<name>@<version>`，版本取模板的 `version` 字段。Skill 名称不能当模板名使用。每个模板登记 `template_ref`、`skill_refs`（带版本）、`allowed_tools`、`mode` 和 `purposes`。表中的 S 编号对应 [Skill 登记表](../skills/README.md#registry)的主版本引用，例如 S01 即 `metric-query@1`。未在此登记的标识不能通过场景校验，也不能写入令牌。

令牌声明和场景 `profiles` 里的 `template_ref` 指专家模板。展示服务工具入参里的 `template_ref` 指报告模板，属于 `visualization.template` 类别。监控订阅入参里的 `template_ref` 指交付模板，属于 `action.template` 类别。三者登记类别不同，互不通用。令牌的 `purpose` 与 `template_ref` 声明由 [CP02 入口流水线取交集](../platform/capabilities/authorization.md#entry-claims)。

### 15 种专家组合

下表 15 个模板全部是**产品原型**，随产品核心发布，正文和工具范围不含行业内容。`growth-analyst` 指对象群体的转化、留存与分群分析，`marketing-strategist` 指资源投入方案的预测、情景与优选，两个标识沿用旧名，不限于营销业务。“转”字后面提到的 `budget-operator@1` 属于示例领域包。

| 编号 | 业务入口 | 模板标识 | 所含 Skill | 模式 |
| --- | --- | --- | --- | --- |
| 01 | 智能取数 | `data-retrieval@1` | S01、S02 | 自主 |
| 02 | 指标分析 | `metric-analyst@0.2.0` | S01、S03 | 自主 |
| 03 | 自动报告 | `report-author@1` | S03、S04、S05 | 自主，做到草稿。交付转 `report-delivery-operator@1` |
| 04 | 经营监控 | `operations-monitor@1` | S14、S15 | 值班分支自主。配置、订阅与停用经托管流程 |
| 05 | 异常归因 | `anomaly-attribution@1` | S15、S07、S12 | 自主 |
| 06 | 用户增长 | `growth-analyst@1` | S08、S09、S11、S19 | 自主 |
| 07 | 风险分析 | `risk-analyst@1` | S15、S06 | 自主。建单经托管流程 |
| 08 | 数据质量 | `data-quality-analyst@1` | S13、S15 | 自主 |
| 09 | 实验分析 | `experiment-analyst@1` | S11、S04、S17 | 自主，做到草稿 |
| 10 | 业务知识 | `knowledge-assistant@1` | S12 | 自主 |
| 11 | 报告审核 | `report-reviewer@1` | S05、S12 | 自主 |
| 12 | 营销策略 | `marketing-strategist@1` | S18、S21、S22 | 自主。多专家协作经[托管父运行](#coordination) |
| 13 | 管理决策 | `decision-briefing@1` | S21、S04 | 自主，做到审阅稿。执行转 `budget-operator@1` 一类的托管模板 |
| 14 | 业务复盘 | `outcome-reviewer@1` | S23 | 自主，含登记成效。案例转 `case-curator@1` 经托管流程 |
| 15 | 专题研究 | `research-analyst@1` | S10、S17、S20 | 自主 |

S16 不在这 15 行内，由独立的 `report-delivery-operator@1` 承载。这 15 个模板里只有 `metric-analyst@0.2.0` 登记了可提交的具名流程，见下表末列。`marketing-strategist@1`、`risk-analyst@1`、`research-analyst@1`、`report-author@1` 和 `report-reviewer@1` 另作 `budget-joint-planning@1` 的子步骤模板。工具范围取各行 Skill 在[登记表](../skills/README.md#registry)中的工具分支和按需核验，加上[专家组合](#recipes)表里明列的直调工具，再按模式裁剪。

### 场景与示例用到的模板

末列“归属”按[产品与交付分层 D6](../architecture/revision-v0.4.md#delivery)划分。**产品原型**随产品核心发布，行业无关。**示例领域包**的模板以电商业务命名，只随示例领域包用于文档、测试和演示，不部署到企业。企业自己的模板由 FDE 在[企业领域包](../delivery/README.md#pack)中登记，登记类别同为 `platform.expert_template`。

| 模板标识 | 用在哪里 | 所含 Skill | 工具范围 | 模式 | 可提交的具名流程 | 归属 |
| --- | --- | --- | --- | --- | --- | --- |
| `metric-analyst@0.2.0` | [支付日报](../scenarios/payment.yaml) `review` | S01、S03 | 见[只读模板](#agents)的 11 个工具 | 自主。需要等待补数时托管 | `paid-daily-review@1` | 产品原型 |
| `east-new-customer-review@1.0` | [华东月报示例](#example) | S01、S03、S07、S04、S05 | 见[复盘模板](#example)的 15 个工具 | 自主，做到内部草稿 | `east-new-customer-review@1` | 示例领域包 |
| `payment-monitor@1` | 支付日报 `monitor` | S15 | `monitoring.get_metric_status`、`monitoring.get_alerts`、`rule.evaluate`。事故登记与事实绑定是受信内部步骤 | 托管 | `paid-daily-evaluation@1` | 示例领域包 |
| `daily-report@1` | 支付日报 `report` | S04、S05 | `visualization.create_table`、`visualization.render_report`、`quality.verify_evidence` | 自主，做到已核验的草稿与正文 | — | 示例领域包 |
| `report-delivery-operator@1` | 支付日报 `delivery` | S16 的发送与发布分支 | `action.send_message`、`action.publish_report`、`action.get_task_status` | 托管 | `approved-report-delivery@1` | 产品原型 |
| `receipt-review@1` | 支付日报 `receipt` | S16 的查账分支 | `action.get_task_status` | 自主，只读 | — | 产品原型 |
| `knowledge-assistant@1` | 支付日报 `research` | S12 | `knowledge.search`、`knowledge.retrieve_document`、`knowledge.get_business_context`、`knowledge.get_event_history`、`semantic.get_metric_definition` | 自主 | — | 产品原型 |
| `inventory-admin@1` | [门店缺货](../scenarios/stockout.yaml) `setup` | S14 | `monitoring.create_monitor`、`monitoring.subscribe_event`、`monitoring.disable_monitor` | 托管 | `stock-monitor-setup@1` | 示例领域包 |
| `inventory-review@1` | 门店缺货 `review` | S01、S03 的日比率分支 | `semantic.search_metrics`、`semantic.get_metric_definition`、`semantic.generate_query`、`data.query`、`data.get_dataset`、`quality.check_readiness`、`quality.validate_dataset`、`analytics.trend`、`quality.validate_calculation` | 自主 | — | 示例领域包 |
| `stock-monitor@1` | 门店缺货 `monitor` | S15 | `rule.get`、`rule.evaluate`、`monitoring.get_alerts`、`monitoring.get_metric_status`。使用许可、事实绑定、事故登记与订阅匹配是受信内部步骤 | 托管 | `stock-daily-evaluation@1` | 示例领域包 |
| `stock-investigation@1` | 门店缺货 `ticket` | S15 的调查记录。建单是场景步骤 | `visualization.render_report`（仅 `ticket_body`）、`quality.verify_evidence`、`action.create_ticket`、`action.get_task_status`、`monitoring.get_alerts` | 托管 | `stock-investigation-ticket@1` | 示例领域包 |
| `inventory-reconciliation@1` | 门店缺货 `audit` | S02、S13 | `processing.join`、`processing.transform`、`processing.aggregate`、`quality.validate_dataset`、`quality.reconcile_metrics` | 自主。样本按隔离验证运行，不保存共享数据集 | — | 示例领域包 |
| `campaign-planner@1` | [投放预算](../scenarios/campaign.yaml) `plan` | S21、S22 | `decision.simulate`、`decision.optimize`、`decision.evaluate_roi`、`decision.evaluate_risk`、`decision.compare_strategies`、`rule.evaluate`、`quality.validate_dataset`、`quality.validate_calculation` | 自主，只产出建议。由 `marketing-strategist@1` 去掉 S18 派生 | `budget-joint-planning@1`（仅提交与 D 步，子步骤分别授权） | 示例领域包 |
| `budget-operator@1` | 投放预算 `execute` | 无方法包，执行具名流程步骤 | `rule.evaluate`、`action.trigger_workflow`、`action.get_task_status`。入口只接受 `choice_ref` | 托管 | `budget-limit-apply@1` | 示例领域包 |
| `outcome-reviewer@1` | 投放预算 `review` | S23 | `action.get_task_status`、`analytics.trend`、`quality.validate_calculation`、`memory.track_outcome` | 自主。登记成效必带 `idempotency_key` | — | 产品原型 |
| `case-curator@1` | 投放预算 `curate` | S24 的候选分支 | `memory.save_verified_case` | 托管 | `case-candidate-curation@1` | 产品原型 |
| `knowledge-publisher@1` | 投放预算 `publish` | S24 的发布分支 | `knowledge.publish_case` | 托管 | `case-publication@1` | 产品原型 |

**与流程登记双向一致**　末列列出以该模板为 `template_ref` 的[具名流程](../engineering/workflow.md#registry)，每个流程只归一个模板。“—”表示该模板没有登记可提交的流程，它的运行由宿主直调。模式为托管的模板至少登记一个流程。`metric-analyst@0.2.0`、`east-new-customer-review@1.0` 和 `campaign-planner@1` 平时自主运行，需要等待、并行汇合或多专家协作时才提交所列流程，这些流程不含 `managed` 工具。能否提交由接入绑定登记的 `workflow_ref` 决定，不由模板单独决定。

### 场景旧引用的改正

场景里有四处把 Skill 名当成了模板名。场景文件按下表改用模板标识。

| 场景与运行 | 旧 `template_ref` | 登记的模板标识 |
| --- | --- | --- |
| 支付日报 `delivery` | `report-delivery@1` | `report-delivery-operator@1` |
| 支付日报 `research` | `knowledge-lookup@1` | `knowledge-assistant@1` |
| 投放预算 `review` | `outcome-review@1` | `outcome-reviewer@1` |
| 投放预算 `curate` | `case-curation@1` | `case-curator@1` |

<a id="agents"></a>

## 只读指标分析专家模板

### 如何从现有 Skills 组装新专家

先按用户需要的交付物选择 Skill，再为实际分支配置工具。已知目标表且只查结构时，直接调用 [`data.get_schema`](../services/data/contracts/README.md#get_schema)。需要澄清指标并取数时使用 [`metric-query`](../skills/README.md#S01)。已有满足口径、快照、权限和时效要求的数据集时，从分析任务开始。

质量门分成三个动作，各有一个责任方，依据是[修订决议 C1](../architecture/revision-v0.4.md#control)。

| 动作 | 谁来做 | 说明 |
| --- | --- | --- |
| 请求检查 | 自主模式由 Agent 按 Skill 发起，托管模式由编排器发起 | 在读取实际快照、生成源查询或派生数据集、形成数值结论以及生成报告、文件或消息正文之前，缺少有效记录时调用 [`quality.check_readiness`](../services/quality/contracts/README.md#check_readiness)、[`quality.validate_dataset`](../services/quality/contracts/README.md#validate_dataset)、[`quality.validate_calculation`](../services/quality/contracts/README.md#validate_calculation) 或 [`quality.verify_evidence`](../services/quality/contracts/README.md#verify_evidence) |
| 签发结论 | 只由质量服务完成 | 相同对象、用途和时效内复用已有记录，不重复检查 |
| 强制 | 只在消费入口一处，由服务端调用 CP02 的 `CheckUse` | 宿主、Skill 和模板都不承担强制责任。漏请求检查的调用在消费入口得到 `QUALITY_BLOCKED` |

收到 `BLOCK` 时停止依赖该结果的步骤。`WARN` 只允许在预先批准的范围内带提示使用，其余情况转人工或受限诊断。

**示例模板**采用 Hi-Services 的产品原型 `metric-analyst`。宿主适配器按需转换为本地设置，模板不引用厂商配置、线程或私有工作区。下面的只读指标分析专家直接使用查询返回的两期汇总数据，没有开放加工工具。若输入只有明细，工作流须先取得满足要求的数据集或交给获准的加工步骤处理。FDE 可以在企业领域包里从该模板派生自动报告专家，增加报告生成及证据检查能力。

```yaml
name: metric-analyst
version: "0.2.0"
mode: autonomous
purposes: [operations_review]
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

模板列出允许调用的最大范围。实际工具集由 CP02 入口流水线按令牌中的 `purpose` 与 `template_ref` 声明，取模板、用途绑定、主体权限、数据分级和接入策略的交集，见[权限载体](#carrier)。`mode: autonomous` 的模板不能列入 `managed` 工具。发布者应逐条检查任务分支依赖的工具及兜底路径。必需检查没有可用工具或有效记录时停止。只生成草稿的专家仅需读取与计算权限。

**失败处理只能收紧**　方法的前置条件与核验要求以 Skill 的 [`manifest.yaml`](../engineering/skills.md#manifest) 为唯一来源。它规定缺证时受影响分支必须停。模板的 `on_quality_block` 只能在这之上收紧，取 `stop_affected_branch` 与清单等同，取 `stop` 则停整个任务。模板不能把停止改成继续，也不能删减清单要求的证据。注册时按清单校验，放宽即拒绝。

<a id="example"></a>

## 组装一个能交付新客经营复盘的专家

本节是示例领域包里的一个模板，演示 FDE 怎样用产品原型和通用 Skill 组合出企业专家。华东、新客、支付和渠道都是示例内容。

### 一句话拆成四种交付

> 帮我看看华东 6 月新客支付为什么下降，能不能把结论给渠道负责人？

| 用户确认的范围 | 选择步骤 | 何时结束 |
| --- | --- | --- |
| 只需数字 | [S01](../skills/README.md#S01)，已有合格汇总时直接读取 | 交付 400 元与 330 元及定义。没有月金额比较能力时到此结束 |
| 需要解释 | 补齐人数、渠道并锁同一快照，[S03](../skills/README.md#S03) → [S07](../skills/README.md#S07) | 交付 −70 元和两套独立的贡献分解，不能将它们相加或宣称因果 |
| 需要可复核报告 | [S04](../skills/README.md#S04) → [S05](../skills/README.md#S05) | 先交付明确受众的草稿，核对“少了 1 人”“App 减少 110 元”各自的证据 |
| 明确要求发出 | 经 `platform.submit_task` 提交具名交付流程，由 `report-delivery-operator@1` 按 [S16](../skills/README.md#S16) 执行 | 确认具体接收人、内容和授权。交付意图与批准在流程内取得。任何一项不明确则等待，回执未知时对账 |

“能不能给渠道负责人”可以表示询问适宜性。先解释可交付范围和数据限制，未获得明确行动指令前保持只读。

### 内部复盘模板示意

以下为平台的模板契约草案，供集成评审。只使用认证月汇总与获准的渠道汇总，明确排除客户级查询和发送，适用于支持月度金额的宿主。示例未开启背景检索。

```yaml
name: east-new-customer-review
version: "1.0"
mode: autonomous
purposes: [regional_operations]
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

本模板与[只读指标模板](#agents)使用同一套字段。`mode` 与 `purposes` 登记到 CP01，作为令牌声明的核对依据。`external_delivery: deny` 禁止外发。`on_quality_block` 取 `stop` 时停止整个任务，取 `stop_affected_branch` 时仅保留可独立成立的合格分支，两者都不低于 Skill 清单的要求。未知字段、未知取值或缺少强制策略均拒绝注册。授权缺失默认拒绝。报告的作者论断用 `visualization.render_report` 的内联 `claims` 登记，不需要另一个登记入口。

模板将 `analytics.trend@2` 作为工具版本要求，MCP 调用仍使用 [`analytics.trend`](../services/analytics/contracts/README.md#trend)。这里的有效工具集只覆盖示例路径。没有 [`processing.join`](../services/processing/contracts/README.md#join) 时不能自行重建客户样本，没有 [`knowledge.get_event_history`](../services/knowledge/contracts/README.md#get_event_history) 时不推测同期改版，更不能在运行时自行增补发送工具。

### 独立检查与复用

1. 复用[语义服务示例](../services/semantic/architecture.md#walkthrough)的月整体与月渠道两个精确版本，复核两份结果实际来自同一输入快照。6 月按渠道人数相加为 4 人，不能替代当月整体去重后的 3 人。
2. 金额下降 70 元，人数与人均贡献分别为 −105 元、+35 元。App 和小程序分别为 −110 元、+40 元。两种分解各自残差为零。
3. [S05](../skills/README.md#S05) 从产物版本反向核对原始证据。若由同一模型自检，应标明自动检查能力。需要独立审核的场景另指定复核身份和审批人。
4. 下月报表可以复用方法、口径和模板。时间窗、实际数据版本、校验、受众与批准需要重新核实。不能把历史结论当作新月的解释。

<a id="coordination"></a>

### 多个专家如何只交付一份可信的方案

**任务**　管理层要求在总额 8 万元内提出 8 月获客投放建议，说明压力情景下的风险，并准备一页内部审阅稿。主流程登记比较对象、目标、币种、有效政策、假设版本、数据可见时点、审阅人、截止时间和总资源上限。本次请求到内部审阅稿为止。

**执行路径**　多专家协作走托管父运行，具名流程为 [`budget-joint-planning@1`](../engineering/workflow.md#joint)，经 `platform.submit_task` 提交。宿主的子 Agent 和后台运行不能携带个人委托直接调用平台，只能处理主 Agent 交给它的已核准摘录。下表的 A 到 E 是父运行里的五组受信步骤，各自绑定专家模板与 Skill 版本。

| 步骤 | 专家及委派范围 | 返回给主流程的内容 | 冲突或超时怎么处理 |
| --- | --- | --- | --- |
| A　确认经营前提 | 预测专家仅获准读历史汇总，按 [S18](../skills/README.md#S18) 核查需求、回测与外推边界 | `an_demand_aug@1`、误差、适用市场和样本截止 | 预测未完成时说明容量约束未验证。若它是本轮必需前提，停止推荐 |
| B　核对政策与风险 | 风险专家读取 `acq_budget@1`、获批的约束解释，按需用 [S06](../skills/README.md#S06) 做独立边界试算 | 政策生效期、步长、限额、承压口径及边界样例。此时尚无本轮候选判定 | 试算不明或有冲突则退回责任人。历史政策不能替代将来适用版本 |
| C　验证投放响应 | 研究专家核实 `an_response_aug@1` 的对照与适用域，本流程只核对现有分析证据。需要新研究时停止依赖分支，另行授权后选 [S11](../skills/README.md#S11) 或 [S17](../skills/README.md#S17) | 各档投入的预期增量、承压情景和交互假设 | 只有相关性时允许明确的假设试算。拒绝声称已证明增量 |
| D　合并与求解 | A、B、C 可独立核验。锁定相容输入，[S21](../skills/README.md#S21) 与 [S22](../skills/README.md#S22) 组织候选事实，按 [`rule.evaluate`](../services/rule/contracts/README.md#evaluate) 核实所选候选的约束，再比较有依据的方案 | 候选表 `ds_budget_aug_candidates@1`、单项试算 `eval_budget_aug_01`、独立核实的全域可行性、敏感性及 `dec_budget_aug@1` | 只有可行且有最优性证明、已复核的方案方可称为最优。部分求解保留已知范围 |
| E　成稿与核查 | 报告专家 [S04](../skills/README.md#S04) 只取已审核的汇总和限制。复核者 [S05](../skills/README.md#S05) 独立检查逻辑和展示 | 带证据的内部草稿与审稿意见 | 缺关键依据时退回责任分支。未核验稿禁止进入发布流程 |

**怎样分配资源**　父运行在提交子任务前预留预算和截止余量。例如 100 个计算额度中，A、B、C 分别最多使用 25、10、25 个，D 保留 25 个，E 保留 15 个。额度是演算单位。平台侧的扫描、执行时间和由平台步骤发起的模型调用由 [CP05](../platform/capabilities/resources.md) 预留和结算。宿主自己的模型费用由宿主限制，按 `task_ref` 申报用量，两者的对账方式见[预算与对账](../engineering/workflow.md#joint)。对同一预算的再分配先核销已用和未决占用，不能把未结束分支的余额再次授权。

**主流程合并时的四个判定**

1. **是否同一道题。** A 返回的市场需求、C 返回的投放增量属于不同量。C 使用的基准增量与 B 要求的承压下限也不能交叉比较。按 `5 万 + 3 万` 组合，基准 1,250 人、承压 930 人。若误把基准与 950 的新门槛比较，会放行不合格方案。
2. **是否同一组前提。** 在独立变体中，若承压门槛由 900 改为 950 且已获批准，先核实 A、C 仍适用，重做 B 的政策核对，再按新问题生成 D 的情景、判定与方案版本，重做 E 的审阅稿。此前 5 万加 3 万的建议保留为旧假设结果。详见[敏感性与约束](../services/decision/capabilities/optimization.md#optimize)。
3. **是否允许部分交付。** 核心约束、风险依据、输入范围和质量检查任一缺失，只交付缺口清单与获准的独立事实。可选的历史案例检索失败时，去掉相关背景并披露缺口。迟到子任务不得覆盖已冻结稿件。
4. **谁能作最后决定。** 各专家交回证据，不按多数答案决定数值。冲突先查来源、窗口、单位和口径，再交指定业务负责人裁决。任何一个子专家都没有投放或发送权限。只有新的明确指令、合格版本和有效授权才能启动[独立执行流程](../services/action/architecture.md#budget)。`decision.compare_strategies` 返回的 `decision_ref` 只是建议，业务选择登记为 `choice_ref`，执行入口只接受 `choice_ref`。主流程只创建一次业务意图，结果未知先对账。

同一套读算任务也可以在单个宿主的主 Agent 中按自主模式串行执行。只有需要独立授权、专业核查、并行缩短耗时或隔离风险时，才值得拆成多个专家，此时一律走托管父运行。

<a id="review"></a>
<a id="additions"></a>

## FDE 如何判断一项新需求需要增加什么

**先判断能不能用领域包解决。** 在已有登记类别下登记定义，用产品支持的适配器类型接入，用已有工具组合 Skill、专家模板和具名流程，这三类都由 FDE 在企业领域包里完成。需要新增或修改工具与契约字段、登记类别、适配器类型、分析或求解方法的实现、对外动作类型的，属于产品变更，FDE 走[产品需求回流](../delivery/README.md#extension)交给 RDE，不在现场改产品。下表的例子取自示例领域包。

| 变化 | 优先修改 | 谁来做 | 通过条件 |
| --- | --- | --- | --- |
| 从华东改为获准的华南 | 参数与授权范围 | FDE，领域包 | 不能复用华东结果，方法保持一致 |
| 从累计净额改为七日净额 | 语义定义与成熟窗口 | FDE，领域包 | 两套指标可区分，未满窗口不会被当作零 |
| 需要临时合并多份样本 | [S02](../skills/README.md#S02) 的变换分支 | FDE，领域包 | 粒度、关联基数、异常去向和核对量齐备 |
| 需要在新数据源执行同一计算 | 已支持的适配器类型只登记来源与映射。新的适配器类型要做连接器和编译适配 | 前者 FDE，后者回流 RDE | 同输入下单位、时区、空值和结果通过等价验证 |
| 现有方法要换参数、定义或步骤组合 | 企业 Skill 变体，只用已有工具 | FDE，领域包 | 变体的正反例回放通过，不放宽通用 Skill 的停止条件 |
| 新分析方法有独立前提和评测集 | 评审通用 Skill 或方法实现 | 回流 RDE | 现有任务无法表达新的专业分支或验收目标 |
| 目标系统出现独立权限和回执 | 已支持的适配器类型只登记目标。新的动作类型或适配器类型评审独立工具或适配器 | 前者 FDE，后者回流 RDE | 操作效果、权限、失败恢复和责任边界可独立描述 |

领域包内的变更发布前，由企业分析师给出标准答案与反例，FDE 用[领域包工具链](../delivery/README.md#toolchain)验证依赖与最小权限，企业业务负责人确认交付边界，安全负责人确认授权。产品变更由 RDE 按[跨域检查](../platform/acceptance.md#checks)验证撤权、重试、版本变化和故障恢复后随产品版本发布。新增一个专家优先复用既有任务和工具。评估成本时同时记录人工准备工时、复用比例、错误放行、额外调用与减少的返工。
