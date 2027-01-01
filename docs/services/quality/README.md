# 质量服务

[文档首页](../../README.md) / [全部服务](../README.md)　　[架构与流程](architecture.md) · [数据模型](data-model.md) · [MCP 契约](contracts/README.md) · [建设与验收](acceptance.md) · [契约 YAML](contracts/quality.yaml) · [本服务逐项评审](../../architecture/capability-review.md#quality)

> **版本**　v0.1 设计提案，配套 [Hi-Services 架构设计 v0.3 · 质量服务](../../architecture/README.md#quality)。面向业务负责人、分析师、数据治理与平台工程师、RDE 和 Agent 接入方。数据、阈值、检查记录和接口报文均为设计示例。本目录已按 [v0.4 修订决议](../../architecture/revision-v0.4.md#control) 修订，契约为目录 v0.2。

> **示例说明**　文中的“澄川零售”及支付、退款、领券、缺货、投放等电商内容属于[示例领域包](../../delivery/README.md#pack)，只用于说明和产品验收。产品核心与行业无关，落地企业的内容由现场交付工程师（FDE）在企业领域包中定义。

质量服务回答**这份数据或结论，能否在当前时间、指定用途和受众范围内使用，有什么证据**。它出具绑定确切对象的核验记录 `quality_ref`，写明预期、观测、依据、有效条件和限制。任何工具执行成功、Dataset 写完、文件存在或业务负责人已经审批，都不能单独证明内容可用。

**质量服务只签发结论，不负责强制。** Skill 或流程请求检查，质量服务签发 `quality_ref`，强制只在消费入口由服务端调用 CP02 `CheckUse` 完成，CP02 经只读接口 `GetAttestation` 读取已签发的结论。同一对象、用途和时效内，工具复用已有记录。

**一次检查只对已声明的对象、范围和用途负责。** 消费入口把检查记录作为使用条件之一。源就绪、结果结构、计算正确性、报告或工单正文各自有核验对象，不能用一条“通过”覆盖整次任务。

**业务专题**　[一次日报](architecture.md#case) · [责任分工](#boundaries) · [记录与判定](data-model.md#model) · [源就绪](capabilities/readiness.md#readiness) · [数据与计算](capabilities/dataset-validation.md#calculation) · [差异对账](capabilities/reconciliation.md#reconcile) · [产物检查](capabilities/evidence-review.md#release) · [重检与传播](capabilities/validity.md#recheck) · [Skills](contracts/README.md#skills)

<a id="modules"></a>

## 按问题选择能力模块

| 详细设计 | 本模块回答的问题 | 主责 MCP 工具 |
| --- | --- | --- |
| [QUALITY-01 检查集选择](capabilities/requirements.md) | 谁决定这一版必须通过哪些检查？ | 内部协作 |
| [QUALITY-02 来源就绪](capabilities/readiness.md) | 水位到了为何仍然缺数据？ | [`quality.check_readiness`](contracts/README.md#check_readiness) |
| [QUALITY-03 结构、键和覆盖](capabilities/dataset-validation.md) | 同样四行是否覆盖了同样的业务键？ | [`quality.validate_dataset`](contracts/README.md#validate_dataset) |
| [QUALITY-04 独立复算与对账](capabilities/reconciliation.md) | 两边数值相同是否足以对账？ | [`quality.validate_calculation`](contracts/README.md#validate_calculation) · [`quality.reconcile_metrics`](contracts/README.md#reconcile_metrics) |
| [QUALITY-05 成品证据与受众](capabilities/evidence-review.md) | 交给谁、交付哪份内容会改变结论吗？ | [`quality.verify_evidence`](contracts/README.md#verify_evidence) |
| [QUALITY-06 判定、适用性与撤销](capabilities/validity.md) | 昨日的通过记录今天是否仍可使用？ | 内部协作 |

**联调与验收**　[内部流程](architecture.md#flow) · [工作包与业务用例](../../roadmap/traceability.md#quality) · [故障与边界检查](acceptance.md#acceptance)

<a id="boundaries"></a>

## 质量判断与谁协作

| 职责方 | 提供什么 | 质量服务处理到哪一步 |
| --- | --- | --- |
| 业务负责人、语义服务 | 口径、粒度、分组可加性、业务日历、归属与成熟定义 | 对照批准版本检查是否遵守，不临时改定义来消除差额 |
| 数据服务 | 实际快照、结构、完整读取证据、控制量、版本和血缘 | 判断来源与数据集能否用于指定任务，报告缺失对象，不修改数仓记录 |
| 加工服务 | 逐步输入输出、样本进出、聚合、关联和去重依据 | 独立核验原始键集和金额，发现问题后要求修订变换和重算，不选择任意一行修复 |
| 分析服务 | 方法、输入、统计单位、分母、结果、适用前提与限制 | 复算结果，核对前提与证据强度。无法自动判断的实验设计、模型或因果识别问题转专业复核 |
| 规则、监控服务 | 政策阈值、触发条件、检测计划和事故处理 | 质量阈值决定事实可用性。指标异常但证据充分时可通过质量检查，另由规则与监控处理经营风险 |
| 展示、交付服务 | 固定产物、逐项主张、格式、受众、交付意图与回执 | 验证内容、引用和披露范围。执行身份、收件人权限、审批和实际发送由交付链路确认 |
| 消费入口与 CP02 | 用途、风险等级、权限、受众、消费动作 | 质量服务经 `GetAttestation` 提供已签发的结论和限制。各消费入口的服务端在每次交接与交付时调用 `CheckUse` 强制，处理等待、拒绝与复核。宿主和 Skill 只负责请求检查 |

例子中，A 渠道支付人数从 600 降至 360，数值变化很大。确认覆盖、口径、事件与独立控制量一致后，结果完全可能通过质量复核。相反，把数据补到“看起来合理”的平均转化率，即使不再触发经营预警，也缺少事实依据。

## 同一组模块如何在两条业务路径中复用

| 模块 | 经营转化率 | 试点门店日末缺货率 |
| --- | --- | --- |
| [QUALITY-01](capabilities/requirements.md) | 选择访客日、支付子集与首渠道归属要求 | 选择营业在售清单、权威日末状态和门店组要求 |
| [QUALITY-02](capabilities/readiness.md) | 两个业务日分别核查 A、B 渠道发布与水位 | 核查两日门店在售清单、分组版本、库存快照和闭合标志 |
| [QUALITY-03](capabilities/dataset-validation.md) | 访客日键唯一，支付人数不超过访客数 | 应有的每个门店商品对恰好一条状态，负量、缺量、冲突均阻断 |
| [QUALITY-04](capabilities/reconciliation.md) | 1,000/10,000 变为 800/10,000，核对下降 2 个百分点 | 4/100 变为 8/100，核对上升 4 个百分点，相对上升 100% |
| [QUALITY-05](capabilities/evidence-review.md) | 检查报告、文件和群消息中的数值、引文、单位与受众 | 核对补货排查工单正文。不得把异常或工单创建写成已补货 |
| [QUALITY-06](capabilities/validity.md) | 补齐 B 渠道后按新快照复检，旧缺数记录继续可追溯 | 更正门店在售资格时复核对应日期、分组、总计、告警和工单依据 |

缺货率更高代表经营风险更高。真实而严重的缺货完全可能通过质量检查。预警等级由规则服务按政策求值，质量服务无需复制预警阈值或改变已确认的数值。
