# Hi-Services 分析团队通用能力设计

> **v0.4 方案评审稿**　Hi-Services 是一个产品，由产品研发方 [RDE](roadmap/README.md#rde) 研发，由[现场交付工程师（FDE）](roadmap/README.md#fde)带到企业现场交付。本文档集面向 RDE、FDE，以及企业侧与 FDE 协作的业务负责人、分析师、数据与安全负责人。本文档集只描述目标架构、业务规则、接口契约与验收方法。v0.4 按[修订决议](architecture/revision-v0.4.md)改正 v0.3 全量评审发现的问题，只改设计，不代表任何系统已实现或通过验收。澄川零售及所有业务数据均为虚构样例。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

**目标是让每家企业用同一套业务定义和可信结果，组合出不同职责的专家 Agent。** 产品核心与行业无关，企业的口径、政策、模板和专家组合由 FDE 写进[企业领域包](delivery/README.md#pack)。以示例领域包为例，一次支付转化率查询，经营人员只需要看数字，分析师要解释差异，值班人员需要判断是否告警，主管还要决定是否采取措施。四种工作可以复用同一份合格数据，却需要不同的方法、证据和权限。

**Agent 基座可替换。** 团队可以选用 [DeerFlow](agents/deerflow.md) 作为内部对话和专家协作模块。外部 Agent 可[按自身能力接入](agents/host-integration.md)，独立获取 Skill 包、调用 MCP 工具或使用获准的服务 API。平台独立提供这些能力，不要求任何接入方安装或经过 DeerFlow。

## 文档导航

**准备审阅工程实施方案时，从[实施审阅单](implementation/README.md)开始。** 依次核对 [W00 证据](implementation/README.md#w00)、[技术选型](implementation/technology.md)、[协同开发](implementation/collaboration.md)、[MVP 任务](implementation/mvp.md)和[自动化验收设计](implementation/checks.md)。当前仍在审阅阶段，未实施项目代码。

| 工作目标 | 从这里开始 |
| --- | --- |
| 了解产品与交付的分工和设计取舍 | [总体架构](architecture/README.md) · [评审与风险](architecture/review.md) · [v0.4 修订决议](architecture/revision-v0.4.md) |
| 规划产品仓库和独立发布 | [工程架构总体设计](engineering/README.md) · [Service](engineering/service.md) · [统一契约](engineering/contracts.md) · [MCP Server](engineering/mcp.md) |
| 用 Claude Code 和 Codex 开发产品 | [共同指引](../AGENTS.md) · [Claude Code 入口](../CLAUDE.md) · [交接卡](implementation/collaboration.md#handoff) · [首批任务与排期依据](roadmap/README.md#assumptions) |
| 组织专家和长任务 | [Skills](engineering/skills.md) · [DeerFlow 与专家 Agent](engineering/deerflow.md) · [托管工作流](engineering/workflow.md) · [Control](engineering/control.md) |
| 逐项审查职责和落地风险 | [80 个模块的评审清单](architecture/capability-review.md#modules) · [六个业务交接试验](architecture/capability-review.md#gates) · [试点限制](architecture/capability-review.md#readiness) |
| 查找一个服务的完整设计 | [12 个服务和 72 个领域模块](services/README.md#services)，每个模块可追到接口、数据和验收 |
| 核对各服务共同依赖的机制 | [8 个平台模块](platform/README.md#modules) · [公共对象与调用协议](platform/contracts/README.md) · [故障演练](platform/acceptance.md) |
| 查 v0.4 新增的公共约定 | [引用四类与签发方标识](platform/contracts/README.md#ref-classes) · [登记类别总表](platform/capabilities/registry.md#kinds) · [通用错误码](platform/contracts/README.md#error-codes) · [5 个平台工具与挂起结果](platform/contracts/README.md#platform-tools) · [控制端口目录](platform/contracts/README.md#ports) · [事件目录与总表](platform/contracts/README.md#event-catalog) · [租户](platform/README.md#tenant) · [状态迁移入口](platform/README.md#transitions) · [人工处置入口](platform/README.md#manual) |
| 到企业现场交付（FDE） | [交付与领域包](delivery/README.md) · [领域包](delivery/README.md#pack) · [交付手册](delivery/README.md#playbook) · [扩展点与产品变更的界线](delivery/README.md#extension) · [工具链](delivery/README.md#toolchain) · [交付验收](delivery/README.md#acceptance) |
| 把工作方法交给 Agent | [24 个任务型 Skill](skills/README.md#skills) · [15 种专家组合](agents/README.md#recipes) |
| 接入自有 Agent 或评估内部基座 | [接入方式与权限](agents/host-integration.md#paths) · [DeerFlow 模块设计](agents/deerflow.md) · [停用和替换验收](platform/acceptance.md#hosts) |
| 沿业务案例核对上下游 | [门店缺货、支付日报、投放复盘](scenarios/README.md) · [经营分析与交付案例](scenarios/analysis.md) |
| 拆解产品路线图并验证范围（RDE） | [产品需求校准、分期和工作包](roadmap/README.md) · [规划假设与止损条件](roadmap/README.md#assumptions) · [76 个领域工具、77 组领域契约与 5 个平台工具](roadmap/traceability.md) · [80 个模块的归属](roadmap/traceability.md#module-map) · [候选工具](roadmap/traceability.md#candidates) · [按渠道放行](roadmap/acceptance.md#channels) · [产品验收](roadmap/acceptance.md) · [核验记录](roadmap/verification.md) |

**维护规则**　每个服务的首页说明职责与模块划分。跨模块流程写在架构页，具体步骤、异常恢复和验证方法写在各自的能力页。共享表与约束由数据模型页维护，工具字段和示例以所属服务的契约 YAML 为准。身份、调度、审批等公共约束由平台目录统一维护。[工程设计](engineering/README.md#topics)维护源码分层、投影生成、发布和部署边界，拟议路径以工程总览为准。改动接口时，同步检查任务分支、追踪表和联调样例。

**示例路径**　核对华东新客 90 天净支付额，先看[对账范围](services/data/architecture.md#case)，再看[SEMANTIC-06 逻辑计划与解释](services/semantic/capabilities/logical-plan.md)怎样把口径交给[DATA-02 物理规划与编译](services/data/capabilities/query-planner.md)。对照[`data.query`](services/data/contracts/README.md#query)和[`data_snapshot`](services/data/data-model.md#table-data-snapshot)确认读取版本，用[SQL 样本](services/data/architecture.md#fixture)复算，最后按[D05](services/data/acceptance.md#check-d05)核对 7 位付款人的 69,500 分净额。

<a id="start"></a>

## 先看一次经营问题如何接力

**“昨天支付转化率从 10% 降到 8%，是支付页改版造成的吗？要不要通知渠道同事？”**

| 追问 | 应交付的答案 | 在哪里停止 |
| --- | --- | --- |
| 8% 可以相信吗 | 两个完整周一各有 10,000 名有效访客，支付人数从 1,000 降至 800。[查口径和分母](services/analytics/architecture.md#case) | 若 B 渠道还没到齐，先处理[数据质量问题](services/quality/architecture.md#case) |
| 主要变化来自哪里 | 整体下降 2 个百分点，相对下降 20%。A 贡献 −2.4 个百分点，B 抵消 0.4 个百分点。[查拆解方法](services/analytics/capabilities/descriptive.md#attribution) | 两日贡献只能定位差额。不能解释持续趋势或确认原因 |
| 是否由改版导致 | [核对发布台账和简报](services/knowledge/architecture.md#case)，再查实际曝光和对照 | 配置覆盖不等于真实曝光。无法识别因果时报告待验假设 |
| 是否值得通知 | 按[预警政策](services/rule/capabilities/scoring.md#policies)和[监控窗口](services/monitoring/architecture.md#case)判断，给出处置建议 | “要不要通知”只授权建议。既有订阅另按既定范围执行 |
| 要求把日报发到经营群 | 先核对[最终报告](services/visualization/architecture.md#case)和消息正文，再检查受众、授权、回执 | [发送超时](services/action/architecture.md#case)先查原操作。渠道受理和消息送达分别报告 |

最小试点做到**经核验的两期比较和内部草稿**即可，对应[里程碑 M0 的一条垂直切片](roadmap/README.md#sequence)。后续增加归因、监控和发送时，保留原有口径和质量检查，按任务补充必要能力。对外发送一律走平台托管流程，只装 Skill 或只直调工具的宿主做到草稿为止。

<a id="routes"></a>

## 按评审目标选择阅读路径

| 读者要决定的事 | 建议顺序 |
| --- | --- |
| 企业业务负责人要判断范围与投入 | [需求覆盖与边界](architecture/README.md#scope) → [审查与待决项](architecture/review.md) → [阶段放行](roadmap/acceptance.md#gates) |
| RDE 要研发产品核心并判断一次变更影响 | [产品与交付分层](architecture/revision-v0.4.md#delivery) → [产品路线图](roadmap/README.md#sequence) → [统一契约](engineering/contracts.md) → [产品验收](roadmap/acceptance.md) |
| 研发和运维要判断一次变更影响 | [工程目录](engineering/README.md#layout) → [依赖方向](engineering/README.md#dependencies) → [变更影响](engineering/README.md#changes) → [发布和回退](engineering/README.md#release) |
| FDE 要为一家企业建立领域包 | [交付手册](delivery/README.md#playbook) → [领域包内容](delivery/README.md#pack) → [工具链](delivery/README.md#toolchain) → [交付验收](delivery/README.md#acceptance) → [升级兼容](delivery/README.md#upgrade) |
| FDE 要组装一个专家 | [先判断能否用领域包解决](agents/README.md#additions) → [15 种产品原型组合](agents/README.md#recipes) → [示例模板（华东新客）](agents/README.md#example) → [多专家协作](agents/README.md#coordination) |
| 企业指标与数仓负责人要厘清谁生成 SQL | [四个语义模型](services/semantic/architecture.md#models) → [取数规划](services/data/capabilities/query-planner.md#planning) → [统一计算框架](services/data/capabilities/query-planner.md#compute) → [数据集生命周期](services/data/capabilities/dataset.md#lifecycle) |
| 分析师要解释一个数字 | [月报复盘](services/semantic/architecture.md#walkthrough) → [截止日对账](services/data/architecture.md#walkthrough) → [退款关联反例](services/processing/architecture.md#case) → [解释和推断](services/analytics/architecture.md#case) |
| 安全与平台团队要审外部接入 | [身份与隔离](platform/capabilities/authorization.md#trust) → [状态与恢复](platform/capabilities/orchestration.md#runtime) → [最终放行](services/quality/capabilities/evidence-review.md#release) → [外部对账](services/action/capabilities/reconciliation.md#reconciliation) → [撤回与删除](services/memory/capabilities/case-governance.md#deletion) |
| 管理层要评估经营决策 | [预算可行性](services/decision/architecture.md#case) → [受控执行](services/action/architecture.md#budget) → [实绩与增量](services/memory/architecture.md#case) → [案例共享](services/knowledge/capabilities/publication.md#publish) |

<a id="services"></a>

## 十二个服务各自负责什么

阶段列为**首次纳入该阶段的领域工具数**，横向相加是服务合计。每个服务目录都包含业务场景、上游依赖、输出、停止条件、Skills、工具和验收用例。工具的正式名称与归属以[工具版本追踪表](roadmap/traceability.md)为准。

| 服务与详设 | 由该服务负责的业务结果 | P0 | P1 | P2 | 合计 |
| --- | --- | ---: | ---: | ---: | ---: |
| 01 [数据](services/data/README.md) | 授权查询、物理计划与 `query_ref`、快照、资产目录、数据集版本登记 | 5 | 2 | 0 | 7 |
| 02 [语义](services/semantic/README.md) | 对象、指标、维度、推理依据、映射与逻辑计划 | 4 | 2 | 0 | 6 |
| 03 [规则](services/rule/README.md) | 一版政策对一组事实的判定、理由与约束集 | 0 | 4 | 1 | 5 |
| 04 [数据加工](services/processing/README.md) | 新样本的变换计划、运行记录、粒度变换与控制量 | 2 | 3 | 1 | 6 |
| 05 [分析](services/analytics/README.md) | 比较、归因、实验、研究、预测和证据边界 | 1 | 6 | 4 | 11 |
| 06 [展示](services/visualization/README.md) | 可核验的图、表、报告、看板与办公文件版本 | 3 | 2 | 0 | 5 |
| 07 [知识](services/knowledge/README.md) | 可定位的资料与业务事件、冲突、获准共享的案例 | 0 | 4 | 1 | 5 |
| 08 [质量](services/quality/README.md) | 绑定实际对象和使用目的的就绪、数据、计算与证据检查 | 4 | 1 | 0 | 5 |
| 09 [监控](services/monitoring/README.md) | 连续观测、异常识别、事故状态、补数与恢复 | 0 | 6 | 1 | 7 |
| 10 [决策](services/decision/README.md) | 情景、候选方案、风险、建议与不可行原因 | 0 | 0 | 5 | 5 |
| 11 [交付与执行](services/action/README.md) | 交付意图、对外操作、真实生效范围、回执与补救依据 | 0 | 6 | 1 | 7 |
| 12 [记忆与反馈](services/memory/README.md) | 获准复用的摘要、修正、效果记录与待审案例 | 0 | 0 | 7 | 7 |
| **合计** | **12 个逻辑服务** | **19** | **36** | **21** | **76** |

**平台工具另计 5 个**，不计入上表的 76 个领域工具。P0 有 3 个，`platform.list_refs` 列出获准选择的定义版本，`platform.get_task` 查询任务或挂起操作，`platform.cancel_task` 请求取消。P1 有 2 个，`platform.submit_task` 提交已登记的具名流程，`platform.resolve_task` 为等待中的任务补充澄清、选择或人工处置结论。契约在[平台目录](platform/contracts/platform.yaml)，说明见[平台契约页](platform/contracts/README.md#platform-tools)。目录规模统一表述为 **76 个领域工具、77 组领域契约，另有 5 个平台工具**。各对象由谁唯一负责见[对象主责的裁决](architecture/revision-v0.4.md#owners)。

最初提出的数据、规则、数据加工、语义、分析与展示覆盖按需分析的主要工作。另六项来自不同的交付责任。**质量**判断证据够不够，**知识**核实外部背景，**监控**识别持续异常，**决策**在约束下比较方案，**交付与执行**确认外部影响，**记忆与反馈**管理可复用的经验。

[平台层](platform/README.md)统一处理身份、运行状态、工具注册、编排、审批占用、成本、审计与恢复。计算框架先由数据服务承载。十二项是逻辑责任，部署数量按隔离和负载决定。初期可采用模块化部署并沿用现有数仓、审批和调度系统。语义层、质量、规则引擎、工作流、血缘、检索、求解器和报表先做[建买评估](roadmap/README.md#build-buy)，企业已有或成熟产品可用时只做适配。本方案按每家企业单租户部署设计。

<a id="vocabulary"></a>

## 将能力交给不同 Agent 时的共同语言

| 概念 | 判断方法 | 例子 |
| --- | --- | --- |
| Agent 宿主 | 由什么应用承载对话、模型和交互 | 同一指标分析专家可在多个获准宿主运行，宿主不决定数据权限 |
| 专家 Agent | 为谁达成什么目标，可用到哪些步骤 | 示例领域包的经营分析专家能解释渠道变化，默认不能发群消息 |
| Skill | 哪个任务需要可复用的专业判断与退出条件 | 贡献分解（S07）要选可加维度、验残差、限制因果表述 |
| MCP 工具 | 哪一步有清晰的输入、输出、权限和失败语义 | [`analytics.attribution`](services/analytics/contracts/README.md#attribution) 返回贡献和残差，[`action.send_message`](services/action/contracts/README.md#send_message) 提交外部消息 |
| 领域服务 | 谁维护业务对象、版本和决策依据 | 语义服务维护口径，规则服务维护政策，质量服务记录可用性 |
| 引用 | 哪一版对象、哪一份证据可以传给下一步 | `query_ref` 锁定计划，`dataset_ref` 锁定数据，`analysis_ref` 锁定计算，`artifact_ref` 锁定产物。每个引用都有公开的来源，见[引用闭合规则](architecture/revision-v0.4.md#closure) |
| 执行模式 | 这一步能否由宿主直接调用 | 读、算和只写本人范围的操作为自主模式。影响共享对象的写入和全部对外动作为托管模式，只由托管任务中的受信步骤调用，见[两种执行模式](architecture/revision-v0.4.md#modes) |
| 平台控制 | 谁强制实施边界并追踪一次任务 | 服务端在消费入口强制权限与质量使用许可，企业审批系统提供批准。宿主、Skill 和模板不承担强制责任。引用或模型输出不能自行授权 |

[59 个候选 Skill 的去向](skills/README.md#skill-review)和[83 个候选工具的合并依据](skills/README.md#tool-review)收录在任务目录。当前建议 **24 个任务型 Skill、76 个领域工具**，另有 5 个平台工具。一项任务可以组合多个工具，目标与参数明确的简单请求可以直接调用。每个专家只开放完成其获准分支所需的工具。

<a id="phases"></a>

## 分三阶段验证价值

| 阶段 | 本阶段新增 Skill / 工具 | 首要成果 | 进入下一阶段前应拿到的证据 |
| --- | ---: | --- | --- |
| P0 可信分析 | 5 / 19 | 一个只读源、一个核心指标，智能取数、指标分析、自动报告共用。先交付 M0 垂直切片 | 数字对得上，能解释来源和去重，缺数与越权可阻断 |
| P1 业务专家 | 11 / 36 | 政策验证、经营监控、贡献分解、对账、实验与受控交付 | 数据迟到与经营异常分离，回执可追踪，第二种宿主不扩大权限 |
| P2 决策复盘 | 8 / 21 | 预测、约束求解、受控执行、效果复盘和知识复用 | 无解会停止，实绩有依据，未识别增量不冒充收益，经验可撤回 |

工具列只计领域工具。平台工具 P0 另有 3 个，P1 另有 2 个。三阶段是 RDE 的产品路线图，每家企业的交付节奏见[交付手册](delivery/README.md#playbook)。按[工程落地顺序](roadmap/README.md#execution-plan)，进入 P0 建设前先完成[产品需求校准 W00](roadmap/README.md#W00)。W00 通过前，P1 与 P2 的详设是候选，不投入建设。各阶段的[初始目标值和项目级止损条件](roadmap/README.md#targets)待真实基线校准。

**评审边界**　仓库里的图、契约示例、可复算 SQL 与验收样本服务于方案评审。当前没有注册工具、启动服务或连接企业系统。设计内已经核验的事项和仍须真实业务、治理及工程验证的事项分别列在[审查记录](architecture/review.md#verification)和[验收计划](roadmap/acceptance.md)。
